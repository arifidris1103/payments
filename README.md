# Payments Backend
 
A payments backend in Go, built around a double-entry ledger. The goal is simple to say and hard to do: never lose money, never create it, and never charge anyone twice.
 
**Status: in progress.** Two services work today, `wallet` and `auth`. See [Planned](#planned) for what comes next.
 
## What works today
 
**Wallet service** (HTTP `:8081`, gRPC `:9081`)
 
- **Double-entry ledger.** Every transaction is a set of debits and credits that must balance. PostgreSQL itself rejects any transaction that doesn't.
- **Safe concurrent transfers.** Row locks are always taken in the same order, so transfers can't deadlock each other or overdraw a wallet.
- **Idempotent retries.** A client can safely retry a deposit or transfer. It runs only once per `Idempotency-Key`.
- **gRPC API for other services.** Get a wallet, get a balance and make a transfer, with a contract defined in protobuf. Every call needs a valid access token, except health checks.
- **Paginated history.** Entries are listed with keyset pagination, so later pages stay fast.
 
**Auth service** (HTTP `:8082`)
 
- **Passwords** are hashed with argon2id.
- **Access tokens** are JWTs signed with Ed25519, valid for 15 minutes.
- **Refresh tokens** rotate on every use. If an old one is used again, that whole login session is revoked.
 
**Both services** have health and readiness checks, request IDs, structured logs and graceful shutdown.
 
## Architecture
 
```mermaid
flowchart LR
    Client -->|HTTP :8082| Auth[Auth service]
    Client -->|HTTP :8081| Wallet[Wallet service]
    Other[Future services] -.->|gRPC :9081| Wallet
    Auth --> AuthDB[(Postgres: auth)]
    Wallet --> WalletDB[(Postgres: wallet)]
    Wallet --> Redis[(Redis)]
```
 
Each service owns its own database. The auth service signs access tokens with a private key, and the wallet checks them with the public key, so it doesn't have to call the auth service on every request.
 
**Known gaps:** no other service calls the gRPC API yet; only the tests do. The wallet's HTTP API doesn't check access tokens yet, and the gRPC API checks the token but not whether that user owns the wallet. Until both are fixed, the wallet shouldn't be exposed publicly.
 
## Design decisions
 
1. **Money is an `int64` in minor units, never a float.** RM10.50 is stored as `1050` sen. Floats can't represent most decimals exactly, so a ledger that must sum to exactly zero can't rely on them.
2. **Balances are calculated, not stored.** A balance is the sum of a wallet's entries, like the lines in a bank passbook. Entries can only be added: a trigger raises an error on any `UPDATE` or `DELETE`.
3. **The balance check runs at commit.** A transaction's entries are inserted one at a time, so it can't balance until the last one is in. A deferred constraint trigger checks it when the transaction commits, and rolls everything back if debits and credits differ.
4. **`READ COMMITTED` with explicit row locks, not `SERIALIZABLE`.** A transfer locks both accounts with `SELECT ... FOR UPDATE`, lowest ID first. Two opposite transfers can therefore never each hold the lock that the other needs.
5. **PostgreSQL is the source of truth for idempotency, and Redis is only a cache.** The key is completed in the same database transaction as the money. If Redis is down, requests fall back to PostgreSQL.
6. **Duplicates in progress are refused.** A retry after the first request finishes gets the original response. A duplicate sent while the first is still running gets `409 Conflict`, and the client can try again later.
 
## Running it
 
You need Go 1.27+, Docker, OpenSSL and the [golang-migrate](https://github.com/golang-migrate/migrate) command-line tool.
 
```bash
docker compose up -d              # PostgreSQL, Redis and NATS (NATS isn't used yet)
make migrate-up                   # wallet database
make migrate-up SERVICE=auth      # auth database
make keys                         # Ed25519 key pair for signing tokens
```
 
Then start each service in its own terminal:
 
```bash
make run-wallet                   # HTTP on :8081, gRPC on :9081
make run-auth                     # HTTP on :8082
```
 
## Trying it
 
Create two wallets. The `owner_id` can be any UUID:
 
```bash
curl -X POST localhost:8081/v1/wallets \
  -d '{"owner_id": "11111111-1111-4111-8111-111111111111", "currency": "MYR"}'
 
curl -X POST localhost:8081/v1/wallets \
  -d '{"owner_id": "22222222-2222-4222-8222-222222222222", "currency": "MYR"}'
```
 
Copy the two `id` values from the responses, then deposit RM50.00 and send RM10.50:
 
```bash
FROM=<first wallet id>
TO=<second wallet id>
 
curl -X POST localhost:8081/v1/wallets/$FROM/deposits \
  -H 'Idempotency-Key: deposit-1' \
  -d '{"amount": 5000, "currency": "MYR"}'
 
curl -i -X POST localhost:8081/v1/transfers \
  -H 'Idempotency-Key: transfer-1' \
  -d "{\"from\": \"$FROM\", \"to\": \"$TO\", \"amount\": 1050, \"currency\": \"MYR\"}"
 
curl localhost:8081/v1/wallets/$FROM/balance
```
 
Run the transfer again with the same key. You get the same response with an `Idempotent-Replayed: true` header, and the money doesn't move twice.
 
## API
 
| Service | Endpoint | What it does |
|---|---|---|
| Wallet | `POST /v1/wallets` | Create a wallet (one per owner and currency) |
| Wallet | `GET /v1/wallets/{id}` | Get a wallet |
| Wallet | `GET /v1/wallets/{id}/balance` | Get its balance |
| Wallet | `GET /v1/wallets/{id}/entries` | List its entries, with `limit` and `cursor` |
| Wallet | `POST /v1/wallets/{id}/deposits` | Deposit money (needs `Idempotency-Key`) |
| Wallet | `POST /v1/transfers` | Transfer money (needs `Idempotency-Key`) |
| Auth | `POST /v1/auth/register` | Create a user (password of 12 to 128 characters) |
| Auth | `POST /v1/auth/login` | Get an access token and a refresh token |
| Auth | `POST /v1/auth/refresh` | Swap a refresh token for a new pair |
| Auth | `POST /v1/auth/logout` | End the session |
| Auth | `GET /v1/auth/me` | Get the current user (needs an access token) |
| Both | `GET /healthz`, `GET /readyz` | Health and readiness |
 
The gRPC API is defined in [`proto/wallet/v1/wallet.proto`](proto/wallet/v1/wallet.proto): `GetWallet`, `GetBalance` and `Transfer`.
 
Supported currencies: EUR, GBP, JPY, MYR and USD.
 
## Tests
 
```bash
make test                         # needs the databases above
make test TESTFLAGS=-race         # with Go's race detector
```
 
Most of the important tests run against a real PostgreSQL database, not mocks. A few worth reading:
 
- **Concurrent transfers:** 200 simultaneous transfers between 4 wallets. No money is created or lost, and no wallet goes below zero.
- **Unbalanced transactions:** a debit of 1000 against a credit of 950 is rejected by PostgreSQL, and nothing is saved.
- **gRPC:** calls without a valid token are refused, and a retried transfer returns the first transaction instead of moving money again.
- **Refresh token reuse:** using an old refresh token revokes that session, while the user's other sessions keep working.
 
## Project layout
 
```
cmd/                  one main package per service: wallet, auth
db/                   migrations and SQL queries for each service
proto/                protobuf contract for the wallet's gRPC API
gen/                  Go code generated from it
internal/wallet/      ledger, transfers, and the HTTP and gRPC APIs
internal/auth/        users, passwords, tokens and the auth API
internal/platform/    shared code: config, logging, HTTP, gRPC, idempotency, PostgreSQL, Redis
```
 
The database code in `walletdb` and `authdb` is generated from the SQL queries by [sqlc](https://sqlc.dev), and the gRPC code from the `.proto` file by [buf](https://buf.build). To regenerate both, run `make generate`.
 
## Planned
 
- [ ] Check access tokens in the wallet's HTTP API
- [ ] Only let users see and move money in their own wallets
- [ ] A first service that calls the wallet over gRPC
- [ ] Events between services with NATS JetStream
- [ ] Tests on every push with GitHub Actions
- [ ] QR code payments to merchants
- [ ] Fraud scoring with my [fraud_detection](https://github.com/arifidris1103/fraud_detection) service
 
## Tech stack
 
Go, gRPC, Protocol Buffers, PostgreSQL, Redis, sqlc, pgx, Docker
 
## Credits
 
I started this project by following a video course from fiston.dev on building payments microservices in Go. I'm extending it with my own features, starting with the QR code payments and fraud scoring above.
 
