# Double Entry Ledger Payment System

This payment is made up of six microservices that make sure you never lost any cent of the money, never charge anyone twice and never lose the money when error occur during the transaction.

## Features

- Double-entry ledger. Every transaction is a set of debits and credits that must sum to zero. PostgreSQL itself rejects anything that doesn't balance.
- Safe concurrent transfers. Row locks taken in a fixed order:no overdrafts, no deadlocks.
- Idempotent retries. A client can retry a transfer as often as it likes but it only runs exactly once.
- Auth service. Short-lived JWT access tokens, plus rotating refresh tokens with reuse detection.
- gRPC between services, with a typed contract defined in protobuf.

## Architecture

```mermaid
flowchart LR
    Client -->|HTTP :8082| Auth[Auth service]
    Client -->|HTTP :8081| Wallet[Wallet service]
    Other[Other services] -->|gRPC :9081| Wallet
    Auth --> AuthDB[(Postgres: auth)]
    Wallet --> WalletDB[(Postgres: wallet)]
    Wallet --> Redis[(Redis)]
```

- Auth signs access tokens with an Ed25519 private key.
- Wallet checks them locally with the public key: no call to the auth service on each request
- Each services owns its own database.

## Design Decision

1. Money is int64 minor units, never floats. RM10.50 is stored as 1050 sen. Floats can't represent decimals correctly (0.1 = 0.1000000009), and ledger that must sum to exactly zero would never balance with the float amount.
2. The balance is calculated from entries, and every money movement is saved as a row in entries, like the lines in a bank passbook. Rows can only be added, never changed or deleted. Your trigger enforces this: if anyone runs UPDATE or DELETE on entries, Postgres raises an error.
3. The balance check runs at commit. The transaction entries is insert one at a time and are checked together when it commits. For example, one deposit insert two entry rows, but SQL inserts them one at a time. So SQL check if the "debit=credit" only after commit, and it would fail if the value is unbalanced.
4. READ COMMITED with explicit row locks, not SERIALIZABLE. A transfer locks both accounts(SELECT ... FOR UODATE), lowest ID first, so two opposite transfer can never wait on each other.
5. Postgres is the source of truth for idempotency and Redis is only a cache. The idempotency key commits in the same transaction as the money. Redis only holds completed response, which never change, so it can't go stale. If Redis is down, requests fall back to Postgres.

## Tech Stack

Go, PostgreSQL, Redis, gRPC, sqlc, pgx, Docker, NATS Jetstream.
