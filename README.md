<h1 align="center">Transaction Statistics API</h1>
<h3 align="center">NestJS REST API that records transactions and returns statistics for the last 60 seconds</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

A small NestJS exercise in Clean Architecture: post transactions, then read count, sum, average, minimum and maximum of those from the last 60 seconds. Data is kept in memory and is lost on restart. Logging uses Winston and validation uses class-validator.

## How it works

![Controllers call use cases, which read and write an in-memory store](.github/assets/layers.svg)

```
src/
  core/        domain entities and repository interfaces
  use-cases/   transactions and statistics
  infra/       NestJS controllers and modules, in-memory data, logger
  shared/      DTOs, utilities, exceptions
```

## Endpoints

| Method and path | Description |
| --- | --- |
| `POST /transactions` | Create a transaction: `{ "amount": number, "timestamp": string }` |
| `DELETE /transactions` | Delete all transactions |
| `GET /statistics` | `count`, `sum`, `avg`, `min`, `max` over the last 60 seconds |
| `GET /health` | Health check |

Swagger UI is served at `/`.

## Running

```bash
yarn install
yarn start:dev   # http://localhost:3000
```

With Docker: `docker-compose up -d` to start, `docker-compose down` to stop.

## Tests

```bash
yarn test
yarn test:e2e
```

## Known issues

- Rate limiting is configured but no guard is registered, so it is not applied.
- `yarn start:prod` points to `dist/main`; after `yarn build` the entry point is `dist/infra/framework/main` (the Dockerfile uses the correct path).
