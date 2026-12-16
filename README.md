# Jewellery Platform

A luxury jewellery e-commerce platform: a customer storefront, an independent admin application and a REST API, in two independent projects: `frontend/` and `backend/`.

> **Public brand: Ayrish Jewels.** Canonical website: https://ayrishjewels.com. The earlier working names SIGMA and Ayra remain only in historical notes and in technical identifiers that must not be renamed.

> **Status: Phase 00 APPROVED (technical). Phase 01 READY_FOR_REVIEW. Phase 02 approved to proceed. Phase 03 (homepage cinematic hero) READY_FOR_REVIEW technically; final cinematic approval waits for licensed campaign footage. Local commits deferred, remote CI not run.** The storefront at `/` shows the header and the cinematic hero. The admin application title is Ayrish Jewels Admin.

## Technology stack

| Layer          | Technology                                                                       |
| -------------- | -------------------------------------------------------------------------------- |
| Storefront     | React 19, Vite 8, React Router 8, plain CSS + CSS Modules, CSS custom properties |
| Admin          | React 19, Vite 8, React Router 8, plain CSS + CSS Modules (shared tokens)        |
| API            | Node.js 24, Express 5, Mongoose 9 (MongoDB), Zod 4, Helmet, CORS, Pino           |
| Shared package | Design tokens, self-hosted WOFF2 fonts (Marcellus, Inter), constants, API client |
| Testing        | Vitest, React Testing Library, Supertest, Playwright (Chromium)                  |
| Tooling        | ESLint 10 (flat config), Prettier, GitHub Actions                                |

No Tailwind, Bootstrap, Material UI, shadcn, Chakra, Next.js or TypeScript. See [docs/DECISIONS.md](frontend/docs/DECISIONS.md).

## Prerequisites

- **Node.js 24 LTS** (verified with 24.21.0; see `frontend/.nvmrc`) and **npm 11** (verified with 11.19.0).
- **MongoDB** (optional for local work): a local `mongod` or a MongoDB Atlas cluster. Without one, the API still runs and `/api/v1/ready` reports `503`.

## Installation

```bash
cd backend && npm install && cd ..
cd frontend && npm install            # client, admin and shared (npm workspaces)
npx playwright install chromium       # only needed for browser tests
```

## Environment configuration

Each application has its own tracked `.env.example`. Copy the ones you need; real `.env*` files are git-ignored.

```bash
cp backend/.env.example backend/.env
cp frontend/client/.env.example frontend/client/.env.local   # optional
cp frontend/admin/.env.example frontend/admin/.env.local     # optional
```

| File                         | Key variables                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| `backend/.env`               | `NODE_ENV`, `PORT` (5001), `MONGODB_URI`, `CLIENT_ORIGIN`, `ADMIN_ORIGIN`, `LOG_LEVEL` |
| `frontend/client/.env.local` | `VITE_APP_NAME`, `VITE_API_BASE_URL` (`/api/v1`), `API_PROXY_TARGET` (dev only)        |
| `frontend/admin/.env.local`  | same as client                                                                         |

`VITE_*` variables are compiled into public JavaScript. Never put secrets in them. The API validates its environment at start-up and exits with a list of invalid variable names (never their values).

## Development

```bash
# terminal 1
cd backend && npm run dev     # API (node --watch, loads backend/.env if present)

# terminal 2
cd frontend && npm run dev    # storefront + admin together
npm run dev:client            # or storefront only
npm run dev:admin             # or admin only
```

| Service       | URL                                                    |
| ------------- | ------------------------------------------------------ |
| Storefront    | http://localhost:5173                                  |
| Admin         | http://localhost:5174                                  |
| API liveness  | http://localhost:5001/api/v1/health                    |
| API readiness | http://localhost:5001/api/v1/ready                     |
| Design system | http://localhost:5173/design-system (development only) |

Both Vite servers use `strictPort` (they fail rather than silently move port) and proxy `/api` to the API, so the browser calls `/api/v1/...` on its own origin.

## Quality checks

Run these inside `frontend/` or `backend/` (each has its own lint, format and test scripts).

```bash
npm run lint           # ESLint
npm run format         # Prettier write
npm run format:check   # Prettier check (CI)
npm run test           # Vitest (frontend: shared, client, admin; backend: unit + API)
npm run test:e2e       # frontend only: Playwright at 390 / 768 / 1440 px (starts its own API, client, admin)

# frontend: run e2e on other ports while your own dev servers keep running
E2E_CLIENT_PORT=5273 E2E_ADMIN_PORT=5274 E2E_API_PORT=5201 npm run test:e2e
# frontend: capture design-system review screenshots into frontend/artifacts/ (git-ignored)
CAPTURE=1 npx playwright test design-system.capture --project=desktop-1440   # screenshots + motion WebM
CAPTURE=1 npx playwright test navigation.capture --project=desktop-1440      # header screenshots + recordings
CAPTURE=1 npx playwright test hero.capture --project=desktop-1440            # hero screenshots + recordings
npx playwright test a11y.spec      # axe accessibility and keyboard checks only
npm audit              # dependency vulnerability report

# backend only: opt-in live MongoDB tests (loopback host and a *_test database only)
MONGODB_TEST_URI=mongodb://127.0.0.1:27017/jewellery_test npm run test:db
```

## Builds

In `frontend/`:

```bash
npm run build          # both frontends
npm run build:client   # frontend/client/dist
npm run build:admin    # frontend/admin/dist
```

The API needs no build step: `cd backend && npm start`. The backend has no dependency on `frontend/`: it can be cloned, installed and run on its own (ADR-029).

The `/design-system` route is excluded from production builds. To include it in a protected review build, set `VITE_ENABLE_DESIGN_SYSTEM=true` at build time; never set it for production.

## Repository layout

```text
frontend/           npm project: workspaces root, ESLint, Prettier, Playwright
  client/           customer storefront (Vite + React)
  admin/            administration app (Vite + React), independent routes and component tree
  shared/           tokens.css, fonts.css, reset/accessibility CSS, fonts + licences, constants, API client
  client/src/components/  design-system primitives (layout, ui, forms, commerce, overlays, feedback, motion, media)
  tests/e2e/        Playwright smoke and design-system tests
  docs/             requirements, roadmap, architecture, design system, guidelines, decisions
backend/            npm project: Express API (app.js builds the app, server.js starts it)
  docs/             API contracts, database design, security, deployment
```

Details: [docs/ARCHITECTURE.md](frontend/docs/ARCHITECTURE.md).

## Troubleshooting

| Symptom                                             | Cause and fix                                                                                                                                                                                                               |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| API: `EADDRINUSE` on port 5000                      | macOS AirPlay Receiver listens on 5000. This project uses **5001** for that reason. If 5001 is busy too, set `PORT` in `backend/.env` and `API_PROXY_TARGET` in `frontend/client/.env.local` / `frontend/admin/.env.local`. |
| `Port 5173 is already in use`                       | `strictPort` is intentional. Stop the other process. Do not let Vite pick another port: CORS only allows the configured origins.                                                                                            |
| `/api/v1/ready` returns 503                         | Expected without MongoDB. Set `MONGODB_URI` in `backend/.env` and check the database is reachable.                                                                                                                          |
| API exits with `Invalid environment configuration`  | The message lists each invalid variable. Compare with `backend/.env.example`.                                                                                                                                               |
| `403 CORS_REJECTED` from the API                    | The browser origin is not `CLIENT_ORIGIN` or `ADMIN_ORIGIN`. Fix the origin variables (scheme + host + port, no trailing slash).                                                                                            |
| Playwright: `Executable doesn't exist`              | Run `npx playwright install chromium`.                                                                                                                                                                                      |
| Playwright: `http://localhost:5173 is already used` | Another process owns the port. Stop it if it is yours, or run with `PW_REUSE_SERVERS=1` to test against dev servers you started. Never kill processes by name.                                                              |
| Headings render in Georgia                          | The font files did not load. Check the network panel for `/assets/marcellus-*.woff2` and that `@jewellery/shared/styles/fonts.css` is imported first.                                                                       |

## Documentation

[Roadmap](frontend/docs/PROJECT_ROADMAP.md) · [Requirements](frontend/docs/PROJECT_REQUIREMENTS.md) · [Architecture](frontend/docs/ARCHITECTURE.md) · [Design system](frontend/docs/DESIGN_SYSTEM.md) · [API contracts](backend/docs/API_CONTRACTS.md) · [Database design](backend/docs/DATABASE_DESIGN.md) · [Development guidelines](frontend/docs/DEVELOPMENT_GUIDELINES.md) · [Security](backend/docs/SECURITY_GUIDELINES.md) · [Testing](frontend/docs/TESTING_STRATEGY.md) · [Deployment](backend/docs/DEPLOYMENT_PLAN.md) · [Phase tracker](frontend/docs/PHASE_TRACKER.md) · [Decisions](frontend/docs/DECISIONS.md) · [Changelog](frontend/docs/CHANGELOG.md)

## Licences

Marcellus and Inter are licensed under the SIL Open Font License 1.1. The licence texts ship with the font files in `frontend/shared/fonts/*/OFL.txt`.

## Process management

Stop only what you started: Ctrl+C in the terminal running `npm run dev`, or `kill -INT <the PID you started>`. Never use `pkill`/`killall` or name patterns. Playwright starts and stops its own servers and fails clearly if a port is taken. Set `PW_REUSE_SERVERS=1` to reuse dev servers you already started. Full rule: [DEVELOPMENT_GUIDELINES.md §9](frontend/docs/DEVELOPMENT_GUIDELINES.md).
