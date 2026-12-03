# Repository Instructions

## Stack and layout

- `frontend/` is a React 19, TypeScript, and Vite single-page application.
- `backend/` is a CommonJS Express 5 server using `mssql` for SQL Server.
- The Express process owns API routes, session authentication, Excel import/export, PIP card workflows, and production of the Vite build.
- In production, build `frontend/dist/` and run `backend/index.js`; Express serves `frontend/dist/` and falls back to `frontend/dist/index.html` for SPA routes.
- IIS deployment is configured by `web2.config` and `frontend/dist/web.config`; the backend has `backend/web.config`.

## Commands

Run from the repository root on Windows:

```bat
run-app.bat development
run-app.bat production
```

PowerShell equivalents:

```powershell
.\run-app.ps1 -Mode development
.\run-app.ps1 -Mode production
```

Frontend:

```bat
cd frontend
npm install
npm run dev
npm run build
npm run lint
npm run preview
```

The Vite dev server runs on port 5174 and proxies `/api` to `http://localhost:3001`.

Backend:

```bat
cd backend
npm install
npm run dev
npm start
node testsql.js
```

`npm start` builds the frontend first, sets `NODE_ENV=production`, and starts `backend/index.js`.
There is no automated test runner. `npm test` intentionally exits with a failure. Use `node testsql.js` to verify the SQL connection and a known `tblAreas` query only when SQL environment variables are configured.

## Environment

Backend `.env` must contain:

- `SESSION_SECRET`
- `MANAGER_PASSWORD`
- `AUDITOR_PASSWORD`
- `FINANCE_PASSWORD`
- `SQL_SERVER`
- `SQL_DATABASE`
- `SQL_USER`
- `SQL_PASSWORD`

`IIS_IDENTITY_SOURCE` is optional. The server reads it for Windows/IIS login behavior outside IIS production mode. Never print or commit password or SQL credential values.

The backend is also sensitive to `NODE_ENV`, `IISNODE_VERSION`, `HOST`, and `PORT`. Default listener settings are `127.0.0.1:3001`.

## Architecture

`backend/index.js` is the application assembly point and route implementation. Route groups cover login, SQL lookup, production areas and batches, PIP card counts and recounts, overview reporting, Excel inventory imports, and finance reconciliation.

`backend/sqlConnection.js` owns the shared `mssql` pool. `backend/mssql/queries.js` provides the reusable parameterized SQL methods and read-only query guard. Reuse these modules for SQL access instead of creating a second connection pattern.

Authentication is session-based through `express-session`. Middleware separates access with `requireLogin`, `requireManager`, and `requireFinance`. Finance access requires both the manager role and a separate finance password session flag.

The React UI is concentrated in `frontend/src/App.tsx`: login, manager tabs, PIP workflow, recounts, barcode printing, Excel uploads, and finance reconciliation are components in this file. `frontend/src/api/sqlApi.ts` contains typed SQL API helpers, but `App.tsx` primarily uses its local `api()` wrapper for `/api` calls.

The SPA uses `BrowserRouter` with `/login` and `/`. `credentials: "include"` is required on frontend API calls so the Express session cookie is maintained.

## Code conventions

- Backend modules use CommonJS (`require`/`module.exports`); frontend modules use ES modules.
- Storage locations are constrained by the backend `LOCATIONS` list and commonly represented in the UI as `1000`, `2000`, `3000`, and `5000`.
- SQL identifiers are domain-specific: `INV.*`, `tblAreas`, `PIPNum`, `PIP`, `Raw_Catalog`, `PartUniverse`, and finance tables. Match existing names and schema conventions when editing queries.
- Route JSON and SQL parameter names use camelCase at the API boundary, while SQL record fields vary and should be handled by their actual column names.
- Add `mssql` inputs before executing a query rather than interpolating API or request values into SQL text. The read-only SQL endpoint accepts only statements beginning with `SELECT` or `WITH`.
- Frontend API errors are exposed through the response `message` field. Preserve this pattern in new `/api` endpoints.
- Excel upload routes accept raw `application/octet-stream` bodies up to 15 MB. Preserve raw body parsing for those routes.
- Keep the production SPA fallback and `/api` proxy behavior aligned across Vite, Express, and IIS configuration.
