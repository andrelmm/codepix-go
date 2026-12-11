# Codepix (Go)

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?logo=go&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-1.59-244C5A?logo=grpc&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-9.4-4169E1?logo=postgresql&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Kafka-Confluent-231F20?logo=apachekafka&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Codepix is a simulator of PIX, the Brazilian instant payment system, acting as the central hub that registers PIX keys and routes transfers between banks. This repository holds the Go service built during the Full Cycle "Imersão Full Stack & Full Cycle" immersion: a hexagonal-architecture domain for banks, accounts, PIX keys and transactions, a gRPC API for PIX keys, and a Docker Compose environment with PostgreSQL and Kafka.

**Status: work in progress.** The domain, use cases, repositories and gRPC server are implemented, but the repository does not yet contain a runnable entrypoint or the Kafka producer/consumer (see [Running](#running)).

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)

## Features

- Domain model for `Bank`, `Account`, `PixKey` and `Transaction`, validated with govalidator.
- PIX keys of kind `email` or `cpf`, with `active`/`inactive` status.
- Transactions with `pending`, `confirmed`, `completed` and `error` statuses; amount must be positive and source and destination accounts must differ.
- gRPC `PixService` with `RegisterPixKey` and `Find`, with server reflection enabled.
- Use cases for registering, confirming, completing and failing transactions (not exposed through an API yet).
- GORM repositories over PostgreSQL, with an in-memory SQLite option for the `test` environment and optional auto-migration.
- Docker Compose development environment: Go toolchain container (protoc, protoc-gen-go, protoc-gen-go-grpc, cobra-cli, Evans), PostgreSQL, Kafka with Zookeeper, topic creation, Confluent Control Center and pgAdmin.

## Tech Stack

- Go 1.21
- gRPC 1.59 and Protocol Buffers
- GORM v1 (`github.com/jinzhu/gorm`) with PostgreSQL (`lib/pq`) and SQLite
- govalidator, satori/go.uuid, godotenv
- Apache Kafka (Confluent images) with Zookeeper and Control Center
- Docker and Docker Compose, pgAdmin

## Architecture

The code follows a hexagonal (ports and adapters) layout: `domain` holds entities and repository interfaces, `application` holds use cases and the gRPC adapter, and `infrastructure` holds the GORM database connection and repository implementations. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details.

```mermaid
flowchart LR
    Client[gRPC client] --> G[application/grpc<br/>PixGrpcService]
    G --> U[application/usecase<br/>PixUseCase]
    U --> P[[domain/model<br/>PixKeyRepositoryInterface]]
    P -.implemented by.-> R[infrastructure/repository<br/>PixKeyRepositoryDb]
    R --> DB[(PostgreSQL)]
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Go 1.21+ with CGO enabled (only to build outside the container; the SQLite driver needs a C compiler)

### Configuration

`infrastructure/db` loads `.env` from the project root when the package is initialized and exits if the file is missing, so create it first:

```bash
cp .env.example .env
```

| Variable | Description | Default (`.env.example`) |
|---|---|---|
| `env` | Environment name passed to `db.ConnectDB`; `test` selects the test database | `dev` |
| `dbType` | GORM dialect for non-test environments | `postgres` |
| `dsn` | Connection string for non-test environments | `dbname=codepix sslmode=disable user=postgres password=root host=db` |
| `dbTypeTest` | GORM dialect when `env=test` | `sqlite3` |
| `dsnTest` | Connection string when `env=test` | `:memory:` |
| `debug` | `true` enables GORM SQL logging | `true` |
| `AutoMigrateDb` | `true` runs `AutoMigrate` for banks, accounts, PIX keys and transactions on connect | `true` |
| `kafkaBootstrapServers` | Kafka bootstrap servers (reserved, not read by the code yet) | `kafka:9092` |
| `kafkaConsumerGroupId` | Kafka consumer group (reserved) | `codepix` |
| `kafkaTransactionTopic` | Topic for transactions (reserved) | `transactions` |
| `kafkaTransactionConfirmationTopic` | Topic for transaction confirmations (reserved) | `transaction_confirmation` |

The database password `root` is the local default defined in `docker-compose.yaml`.

### Running

Start the development environment:

```bash
cp .env.example .env
docker compose up -d --build
```

| Service | Purpose | Host port |
|---|---|---|
| `app` | Go toolchain container with the source mounted at `/go/src` (idles with `tail -f /dev/null`) | none |
| `db` | PostgreSQL 9.4, database `codepix`, data in `./.pgdata` | `5432` |
| `zookeeper` | Zookeeper for Kafka | none |
| `kafka` | Kafka broker (`kafka:9092` inside the network, `host.docker.internal:9094` outside) | `9092`, `9094` |
| `kafka-topics-generator` | Creates topics `transactions`, `transaction-confirmation`, `bank001`, `bank002` | none |
| `control-center` | Confluent Control Center UI | `9021` |
| `pgadmin` | pgAdmin UI (login `admin@user.com` / `123456`, set in `docker-compose.yaml`) | `9000` |

Work inside the application container:

```bash
docker compose exec app bash
go build ./...
```

Regenerate the gRPC code after changing `pixkey.proto`:

```bash
protoc --proto_path=application/grpc/protofiles \
  --go_out=application/grpc/pb --go_opt=paths=source_relative \
  --go-grpc_out=application/grpc/pb --go-grpc_opt=paths=source_relative \
  application/grpc/protofiles/pixkey.proto
```

Entrypoint: the gRPC server is started by `grpc.StartGrpcServer(database, 50051)`, called from `cmd/main.go`. That file currently declares `package cmd` (it was prepared for a Cobra CLI that is not committed yet), so the repository has no `main` package and `go run ./cmd` fails with `is not a main package`. Starting the server requires adding a `main` package (or Cobra root command) that calls this code.

There are no automated tests yet.

## Usage

gRPC service `github.com.andrelmm.codepix.PixService`, listening on `0.0.0.0:50051` inside the `app` container (the port is not published by Compose). Server reflection is enabled, so it can be explored with [Evans](https://github.com/ktr0731/evans), which is installed in the `app` image.

| RPC | Request | Response |
|---|---|---|
| `RegisterPixKey` | `PixKeyRegistration { kind, key, accountId }` | `PixKeyCreatedResult { id, status, error }`; `status` is `created` or `not created` |
| `Find` | `PixKey { kind, key }` | `PixKeyInfo { id, kind, key, account { accountId, accountNumber, bankId, bankName, OwnerName, createdAt }, createdAt }` |

`kind` must be `email` or `cpf`, and `accountId` must reference an existing account (banks and accounts are not created through the API yet).

With the server running inside the `app` container:

```bash
docker compose exec app evans -r repl --host localhost --port 50051
# inside Evans:
#   service PixService
#   call RegisterPixKey
#   call Find
```

## Project Structure

```
.
├── application/
│   ├── grpc/
│   │   ├── protofiles/pixkey.proto   # gRPC contract (PixService)
│   │   ├── pb/                       # Generated protobuf and gRPC code
│   │   ├── pix.go                    # PixGrpcService: gRPC adapter over PixUseCase
│   │   └── server.go                 # StartGrpcServer: registers PixService and reflection
│   └── usecase/
│       ├── pix.go                    # Register and find PIX keys
│       └── transaction.go            # Register, confirm, complete and fail transactions
├── domain/model/                     # Entities (Bank, Account, PixKey, Transaction) and repository interfaces
├── infrastructure/
│   ├── db/db.go                      # Loads .env, opens the GORM connection, optional auto-migration
│   └── repository/                   # GORM implementations of the repository interfaces
├── cmd/main.go                       # Wires DB and gRPC server (not a main package yet)
├── Dockerfile                        # Go 1.21 dev image with protoc, plugins, cobra-cli and Evans
├── docker-compose.yaml               # app, Postgres, Kafka, Zookeeper, Control Center, pgAdmin
└── .env.example                      # Sample configuration
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
