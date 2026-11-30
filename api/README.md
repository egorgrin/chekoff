# chekoff — api

[Русская версия](README.ru.md)

NestJS 12 service (ESM, TypeScript strict) for ChekOff: the mobile app API (`/app/v1/*`) and the back-office API (`/admin/*`) in one modular monolith.

## Commands

| Command | What it does |
| --- | --- |
| `npm ci` | Install dependencies from `package-lock.json` |
| `npm run start:dev` | Start in watch mode at http://localhost:3000 (port from `PORT`) |
| `npm run start:debug` | Start in watch mode with the debugger |
| `npm run build` | Compile into `dist/` |
| `npm run start:prod` | Run the compiled build |
| `npm run lint` | Lint with oxlint |
| `npm run format` | Format with Prettier |
| `npm test` | Unit tests (Vitest) |
| `npm run test:e2e` | End-to-end tests |
| `npm run test:cov` | Test coverage |

## Configuration

All configuration and secrets come from environment variables. Never commit `.env` files; document variables in `.env.example`.
