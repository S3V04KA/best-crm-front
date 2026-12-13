# AGENTS.md — BEST CRM Frontend (`best-crm-front`)

## Overview

React SPA frontend for **BEST CRM** (deployed at `https://crm.urfubest.ru`).

This project uses a **polyrepo** layout:
- **Frontend (this repo):** `git@github.com:S3V04KA/best-crm-front.git`
- **Backend (separate repo):** `https://github.com/S3V04KA/best-crm.git`

The API client in `src/api/` is generated from the backend's OpenAPI schema ([openapi.json](./openapi.json)).

## Tech Stack

- **Framework / Build:** React 19, TypeScript 5.8, Vite 7 (`@vitejs/plugin-react-swc`)
- **Styling / UI:** Tailwind CSS 3 (`@tailwindcss/typography`), Radix UI primitives (`dialog`, `select`, `dropdown-menu`, `avatar`, `tooltip`), `lucide-react`, `@heroicons/react`
- **Routing / HTTP:** `react-router-dom` v6, `axios`, `openapi-typescript-codegen`
- **Other:** `pdfjs-dist` (PDF preview for commercial proposals)
- **Testing / Docs:** Vitest (`jsdom`, `@testing-library/react`), Storybook 8, ESLint 9

## Directory Layout

- `src/App.tsx` — Routes, `ProtectedRoute` / `PublicRoute`, `ThemeProvider`, `AuthProvider`.
  - Routes: `/login`, `/workspaces`, `/workspace/:workspaceId`, `/workspace/:workspaceId/leads`, `/workspace/:workspaceId/users`, `/:workspaceId/profile`.
- `src/pages/` — Top-level pages (`LoginPage`, `WorkspacesPage`, `WorkspacePage`, `LeadsPage`, `UsersPage`, `ProfilePage`).
- `src/components/`:
  - `ui/` — Reusable design-system primitives (Button, Card, Dialog, Input, Select, SearchableSelect, Table, etc.).
  - `dialogs/` — Feature modals (`AddCompanyDialog`, `EditCompanyDialog`, etc.).
  - `layout/` — `AppLayout` shell.
- `src/contexts/` — `AuthContext`, `useAuth`, `ThemeContext`.
- `src/api/`:
  - `config.ts` — Hand-maintained OpenAPI runtime config (`OpenAPI.BASE` from `VITE_API_BASE_URL`, `OpenAPI.TOKEN` from `localStorage.getItem("access_token")`, `OpenAPI.CREDENTIALS = "include"`).
  - `core/`, `models/`, `services/`, `index.ts` — **Auto-generated** from `openapi.json`.
- `src/types/` — Shared frontend enums/helpers (`lead.ts`, `permissions.ts`).
- `src/utils/` — Utilities (e.g. theme initialization).
- `src/stories/` & `src/__tests__/` — Storybook stories and Vitest tests.

Path alias: `@/*` resolves to `./src/*` (configured in `vite.config.ts` and `tsconfig.app.json`).

## Commands

```bash
# Install dependencies (Dockerfile uses --force due to React 19 peer deps)
npm install --force

# Dev server
npm run dev

# Type-check & production build
npm run build

# Lint & tests
npm run lint
npm test

# Storybook
npm run storybook

# Regenerate typed Axios API client from ./openapi.json
npm run generate:api
```

## Environment & Docker

See [example.env](./example.env):
- `VITE_API_BASE_URL` — Backend API base URL (e.g. `http://localhost:3000` in dev; empty or domain in prod when routed behind Traefik).
- `DOMAIN` — Used by `docker-compose.yml` Traefik router label.

**Production build & serving:**
- Multi-stage [Dockerfile](./Dockerfile): builds with Node 22 (`npm run build`), serves `dist/` via `nginx:1.27-alpine` on port `8080` using [nginx.conf](./nginx.conf) (SPA fallback `try_files $uri $uri/ /index.html`).
- **Live deployment (`ssh homeserver`):** `/home/best/best-crm-app/best-crm-front/docker-compose.yml` → container `best-crm-front-frontend-1` → Traefik route `Host('crm.urfubest.ru')` → port `8080`.

## Conventions & Gotchas

1. **Do not manually edit generated API files** (`src/api/core/`, `src/api/models/`, `src/api/services/`). Update `openapi.json` from the backend repo and re-run `npm run generate:api`. Keep custom runtime configuration in `src/api/config.ts`.
2. **`VITE_*` env vars are baked at build time:** Changing `VITE_API_BASE_URL` requires rebuilding the Docker image (`vite build`), not just restarting the container.
3. **Permissions:** UI visibility is gated via `checkPermissions(user?.permissions, [...])` using `PermissionCodes` in `src/types/permissions.ts`. Keep these codes aligned with backend `src/acl/enums/permission-codes.ts`.
4. **Error handling in dialogs:** Avoid silently swallowing API errors in `console.log` — surface actionable error messages in UI state when mutations fail.
5. **React 19 peer dependencies:** Some packages (e.g., Storybook / Radix) may require `npm install --force` or `--legacy-peer-deps`.
