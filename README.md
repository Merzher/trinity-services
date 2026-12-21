### Overview

The backend coordinates Trinity's application data and integrations. It
authenticates users through wallet-signature challenges, stores deal and
evidence metadata, exposes APIs to the Next.js frontend, submits or
tracks Stellar transactions, reconciles application state with Soroban,
and provides AI-assisted agreement services.

### Product context

Trinity is a Stellar-based escrow and milestone-payment application.
This document is the implementation checklist for one subsystem; it
should be followed in order, with each task completed, tested, and
committed before moving on.

### Scope and responsibilities

Backend responsibilities: API orchestration, authentication,
authorization, persistence, validation, transaction monitoring, event
indexing, AI provider integration, rate limiting, and observability. The
backend must not claim a payment succeeded until verified from the
configured Stellar network. It must never store wallet secret keys or
bypass contract authorization.

### Technology

NestJS, TypeScript, npm, PostgreSQL, Prisma or TypeORM, Stellar SDK, a
background job queue, OpenAPI/Swagger, structured logging, and an AI
provider adapter.

### Prerequisites

Node.js LTS, npm, Git, Docker, PostgreSQL, Stellar Testnet
access, and credentials for any optional AI provider. A queue service
such as Redis may be introduced when background jobs are implemented.

### Local setup

``` bash
npm ci
npm run start:dev
```

The NestJS development server listens on port `3000` by default; set
`PORT` to use a different port. The starter `GET /` endpoint returns
`Hello World!`.

Run `npm run build` to compile the application, `npm test` for unit tests,
and `npm run test:e2e` for API end-to-end tests.

Add the database adapter, Stellar SDK, validation, authentication,
queue, and observability dependencies as architecture decisions are
finalized. Run PostgreSQL locally through Docker Compose.

### Environment configuration

Create `.env` from `.env.example`. Include `PORT`, `DATABASE_URL`, JWT
signing secret, CORS origins, Stellar network/passphrase, Stellar
RPC/Horizon endpoints, contract IDs, explorer base URL, queue
connection, and server-side AI provider credentials. Use a secret
manager in hosted environments. Never commit real values.

### Development workflow

1.  Pick the next unchecked task and create a focused branch.
2.  Implement only the task's stated scope and keep interfaces aligned
    with the other Trinity subsystems.
3.  Add or update tests before considering the task complete.
4.  Run formatting, linting, type checks, and relevant tests.
5.  Update documentation and `.env.example` when behavior or
    configuration changes.
6.  Commit the completed task with a descriptive message, then continue
    to the next task.

### Testing strategy

Use Jest unit tests for services and guards, integration tests against a
disposable database, API e2e tests for authorization and lifecycle
flows, and Stellar Testnet integration tests for transaction
reconciliation. Mock RPC and AI providers for deterministic failure-path
coverage.

### Testnet deployment

Deploy the API to a public HTTPS environment with managed PostgreSQL and
queue infrastructure. Keep testnet and mainnet configuration isolated.
Apply migrations as a controlled release step, configure backups, health
checks, logs, metrics, and rate limits, then publish OpenAPI docs and
setup instructions.

### Security and trust boundaries

Authenticate wallet ownership through expiring single-use signed
challenges. Enforce participant authorization on every deal/evidence
endpoint. Rate-limit public endpoints, validate all inputs, protect
uploads, redact secrets, and reconcile chain state. AI is advisory only
and must never authorize fund movement.

### Definition of done

-   The feature works in the documented environment.
-   Validation and authorization are enforced by the appropriate trusted
    layer, not only by the UI.
-   Automated tests cover normal, invalid, unauthorized, and failure
    paths where applicable.
-   Errors are actionable and do not leak secrets or sensitive data.
-   Documentation and examples reflect the implemented behavior.
-   No private keys, API secrets, or production credentials are
    committed.
