<!-- Copilot instructions for contributors and AI coding agents -->
# Repository guidance for AI coding agents

This file gives focused, actionable context for editing and testing this repository. Keep suggestions constrained to discoverable patterns and files referenced here.

1) Big picture
- Frontend: `src/web` — React + Vite + Fluent UI. Runs via `vite` (dev) on port 3000 by default.
- Backend: `src/api` — Node.js Express written in TypeScript. Built with `tsc` to `dist/` and served on port 3100 by default.
- API contract: `openapi.yaml` at repo root. The API serves Swagger UI from `/` (see `src/api/src/app.ts`).
- Data: Azure Cosmos DB (Mongo API) accessed via `src/api/src/models/*` (see `cosmosClient.ts`, Mongoose usage).
- Infra & deploy: `infra/*.bicep` and `azure.yaml` — this project uses the Azure Developer CLI (`azd`) for provisioning and deployment.

2) Local developer workflows (exact commands)
- Start API: `cd src/api && npm ci && npm start` (prestart builds via `tsc`). API listens on `3100`.
- Start Web: `cd src/web && npm ci && npm run dev` (Vite). Ensure `VITE_API_BASE_URL=http://localhost:3100` in `.env`.
- VS Code tasks available: `Start API`, `Start Web`, and `Start API and Web` (use those to ensure env setup).
- Run API tests: `cd src/api && npm test` (Jest). Lint: `npm run lint`.
- E2E smoke tests: `cd tests && npm i && npx playwright install && npx playwright test`.

3) Important environment variables
- API: `AZURE_COSMOS_CONNECTION_STRING`, `AZURE_COSMOS_DATABASE_NAME`, `APPLICATIONINSIGHTS_CONNECTION_STRING`, `APPLICATIONINSIGHTS_ROLE_NAME`, `API_ALLOW_ORIGINS`.
- Web: `VITE_API_BASE_URL`, `VITE_APPLICATIONINSIGHTS_CONNECTION_STRING`.
- Port fallback: API uses `FUNCTIONS_CUSTOMHANDLER_PORT || PORT || 3100` (see `src/api/src/index.ts`).

4) Project-specific conventions & patterns
- Route layout: API routes live under `src/api/src/routes` (e.g., `lists.ts`, `items.ts`). When adding new endpoints, update `openapi.yaml` to keep the contract first-class.
- Swagger: The server loads `./openapi.yaml` directly in `createApp()` and serves it at `/` via `swagger-ui-express` (see `src/api/src/app.ts`).
- CORS behavior: Controlled by `API_ALLOW_ORIGINS` or `NODE_ENV=development` which disables origin checks (see `originList()` in `src/api/src/app.ts`).
- Observability: Application Insights and Winston are initialized in `src/api/src/config/observability.ts`; frontend telemetry wrappers live in `src/web/src/components/telemetry.tsx` and `telemetryWithAppInsights.tsx`.
- DB init: `configureCosmos(...)` is called during app startup; database connection and models are in `src/api/src/models`.
- Build step is enforced before start: `prestart` -> `build` (tsc) -> `start`. Keep TypeScript sources as the source-of-truth.

5) Integration points / external dependencies to be careful about
- Azure services: Cosmos DB (Mongo API), Key Vault for secrets, Application Insights for telemetry; infrastructure is expressed in `infra/*.bicep`.
- Contract-first API: `openapi.yaml` is authoritative. Changes to router implementations should be mirrored in `openapi.yaml`.
- When adding secrets for local dev, prefer `.env` files and mirror names used in `src/api/README.md` and `src/web/README.md`.

6) Editing guidance for AI agents (practical rules)
- Preserve `openapi.yaml` sync: if you add or change endpoints, update `openapi.yaml` and the corresponding route handler under `src/api/src/routes`.
- Run `npm run lint` and `npm run build` (in `src/api`) locally after edits; the CI enforces linting via `prebuild`.
- For frontend changes, validate `VITE_API_BASE_URL` and run `npm run dev` to confirm runtime integration with the API.
- Avoid changing infra files (`infra/*.bicep`) without an explicit deployment plan; these affect provisioning costs.
- Keep logging and observability intact: use existing logger and telemetry helpers (`src/api/src/config/observability.ts` and `src/web/src/components/telemetry*`).

7) Quick list of files to inspect when making changes
- API: `src/api/src/app.ts`, `src/api/src/index.ts`, `src/api/src/routes/*`, `src/api/src/models/*`, `src/api/package.json`.
- Web: `src/web/src/index.tsx`, `src/web/src/App.tsx`, `src/web/package.json`, `src/web/src/components/telemetry.tsx`.
- Contract / infra: `openapi.yaml`, `infra/main.bicep`, `azure.yaml`.

8) If something is unclear
- Ask for missing environment values, desired deployment target, or whether API contract changes should be backward-compatible. Provide proposed edits to `openapi.yaml` alongside code changes when altering endpoints.

If this update missed project-specific details you'd like emphasized, tell me which files or workflows to prioritize and I'll iterate.
