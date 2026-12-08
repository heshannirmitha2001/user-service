# User Service

An Express API for account onboarding, role-specific profiles, and session management backed by PostgreSQL.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-404040?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

> **Startup status.** The checked-in [server entry point](src/server.ts) contains Markdown interleaved with TypeScript. This blocks compilation and the normal server startup commands. The route and workflow documentation below describes the implementation in the application modules.

## Overview

User Service manages the account lifecycle for students, teachers, and administrators. Its routes cover registration, email verification, completion of role-specific profiles, sign-in, teacher discovery, and authenticated account management. Admin routes allow user administration and access to student profiles.

## Architecture

```mermaid
flowchart LR
    Client["API client"] --> App["Express application"]
    App --> Routes["Routes, validation, and access middleware"]
    Routes --> Controllers["Account and profile controller"]
    Controllers --> Prisma["Prisma Client"]
    Prisma --> PG[("PostgreSQL")]
    Controllers --> Mail["Nodemailer"]
    Mail --> SMTP["SMTP provider"]
    Routes --> Uploads["Multer and local upload directory"]
    App --> Static["Static profile photo URLs"]
    Startup["Server startup code"] -.-> Producer["KafkaJS producer initialization"]
    Producer -.-> Kafka["Kafka broker"]
```

| Component | Responsibility |
| --- | --- |
| Routes and middleware | `express-validator` checks payload fields. Authentication middleware validates session codes and attaches the identity. Role middleware protects admin operations. |
| User controller | Implements onboarding, verification, login, token refresh, self-service, and admin actions. Uses Prisma transactions for profile completion and profile updates. |
| Mail and sessions | Nodemailer delivers verification mail. Passwords are hashed with bcryptjs. The custom session service creates expiring encrypted access codes. |
| Media | Multer handles profile photo uploads. The controller stores the image path in PostgreSQL, and Express serves the file under `/uploads`. |
| Kafka | KafkaJS provides producer, consumer, and admin helpers with typed event builders. Startup code attempts to connect the producer, while consumer startup is disabled and account controllers do not publish events. |
| Logging | Winston backs request, error, and service logs. |

### Account workflow

1. Registration stores a password hash and a time-limited verification code. The email service sends the code over SMTP.
2. Verification marks the email as verified. Profile completion creates or updates role-specific data in a transaction.
3. Login checks account state and password, then returns an access code and sets an HTTP-only refresh cookie. The refresh token is stored on the user record.
4. Protected routes read the access code from the bearer header or an accepted cookie. The refresh handler issues another access code, but it also replaces the refresh cookie with a value that it does not persist to the database. Repeated refresh is therefore incomplete.

## Database design

```mermaid
erDiagram
    USERS ||--o| STUDENTS : has
    USERS ||--o| TEACHERS : has
    USERS ||--o| ADMINS : has
```

The [Prisma schema](prisma/schema.prisma) stores credentials, roles, verification state, and session data on `users`. Each role table has a unique user foreign key and cascades on user deletion. The role tables hold profile fields specific to students, teachers, and administrators. [Versioned migrations](prisma/migrations) define the PostgreSQL schema changes.

## HTTP API

| Method | Endpoint | Purpose | Access |
| --- | --- | --- | --- |
| GET | `/`, `/health` | Service information and health | Public |
| POST | `/users/register` | Register an account and send a verification code | Public |
| POST | `/users/verify-email` | Verify an email code | Public |
| POST | `/users/resend-verification` | Request a new verification code | Public |
| POST | `/users/complete-profile/:userId` | Complete onboarding for a user | Public route with handler checks |
| POST | `/users/login` | Sign in and issue session credentials | Public |
| POST | `/users/refresh-token` | Request a new access code | Refresh cookie |
| GET | `/users/teachers`, `/users/teachers/:id` | Browse teacher profiles | Public |
| GET | `/users/me` | Read the current profile | Session code |
| PUT | `/users/me`, `/user/update-profile` | Update the current profile | Session code |
| DELETE | `/users/me` | Delete the current account | Session code |
| POST | `/users/logout` | End the refresh session and clear cookies | Session code |
| PUT | `/user/change-password` | Change the current password | Session code |
| POST | `/user/upload-photo` | Upload a profile photo | Session code |
| GET | `/users/students/:id`, `/users` | Read a student profile or list users | Admin |
| PUT | `/users/:id` | Update a user as an administrator | Admin |
| GET | `/uploads/:filename` | Retrieve a stored profile photo | Public static file |

## Local setup and verification

Use Node.js, pnpm, PostgreSQL, and an SMTP account for email verification. The [Dockerfile](Dockerfile) uses Node.js 18. Create a root `.env` with the settings below using [.env.example](.env.example) as a key reference. Use private development credentials. The configuration module currently logs the database URL during startup.

| Settings | Purpose |
| --- | --- |
| `DATABASE_URL` | Connection URI for the Prisma schema and migrations |
| `SECRET_KEY` | Secret consumed by the session-code implementation |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Mail transport configuration |
| `PORT`, `NODE_ENV`, `FRONTEND_URL` | HTTP port, runtime mode, and permitted frontend origin. The service defaults to port `4001`. |
| `KAFKA_BROKERS`, `KAFKA_CLIENT_ID`, `KAFKA_GROUP_ID` | Optional broker connection and client identifiers |
| `KAFKA_SSL`, `KAFKA_SASL_MECHANISM`, `KAFKA_SASL_USERNAME`, `KAFKA_SASL_PASSWORD`, `KAFKA_CONNECTION_TIMEOUT`, `KAFKA_REQUEST_TIMEOUT` | Optional broker transport, authentication, and timeout settings |

```sh
docker compose -f docker-compose.dev.yml up -d postgresql
pnpm install --frozen-lockfile
pnpm db:generate
pnpm exec prisma migrate deploy
```

Use the Compose database's host port `5433` in `DATABASE_URL`. Once the startup blocker is resolved, `pnpm dev` starts the watched TypeScript entry point. The build and compiled entry point use `pnpm build` and `pnpm start`. A running instance exposes `http://localhost:4001/health`.

The repository has a placeholder `pnpm test` script. To exercise Kafka separately from the HTTP server, configure a reachable broker and run `pnpm kafka:test`. The [Kafka Compose file](docker-compose.kafka.yml) defines a local broker stack. The [deployment notes](DEPLOYMENT.md) cover the service image and upload volume, and the [GitHub Actions workflow](.github/workflows/deploy-to-aws-ecr.yaml) targets Amazon ECR.

## Repository map

```text
src/
  api/controllers/  Account and profile workflows
  api/middlewares/  Session, role, and request logging middleware
  api/routes/       Route definitions and validators
  config/           Environment, Prisma, and logger configuration
  services/         Email, session codes, cleanup, and Kafka helpers
  scripts/          Kafka smoke script
prisma/
  migrations/      Versioned database changes
  schema.prisma    User and role profile models
```
