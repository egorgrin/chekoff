# chekoff

[Русская версия](README.ru.md)

Backend and back-office for **ChekOff** — an Android app that reads car ECU data over OBD2 (ELM327 adapter) and explains it in plain language.

The back-office is the product owner's dashboard: funnel, unit economics, purchases and refunds, connection failure analysis. It is not visible to app users.

> **Status:** early development. The repository currently contains the project skeleton.

## Repository structure

```
chekoff/
  web/    Angular back-office UI
  api/    NestJS service: mobile app API (/app/v1/*) and back-office API (/admin/*)
```

## Stack

- **web:** Angular 22 (standalone, zoneless), Angular Material, Tailwind CSS v4
- **api:** NestJS 12 (ESM, TypeScript strict), Vitest
- **database:** PostgreSQL + TypeORM, schema changes via migrations only

The API is a modular monolith: one service, one database, separate route groups and guards for the mobile app and the back-office.

## Getting started

Requirements: Node.js and npm. Angular CLI and Nest CLI are optional (`npx` works too).

```bash
# back-office UI → http://localhost:4200
cd web
npm ci
npm start

# API → http://localhost:3000
cd api
npm ci
npm run start:dev
```

See `web/README.md` and `api/README.md` for build and test commands.

## Security

Secrets (database credentials, signing keys, store service accounts) live only in environment variables and are never committed. `.env` files are git-ignored; `.env.example` documents the required variables.

## Conventions

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `docs:`).
