# Antigravity Project Instructions — CareerPivot AI

## Project architecture
- The frontend is in `client/` (React, Vite, TypeScript); the backend is in `server/` (Express, TypeScript).
- Keep private AI and Supabase operations on the server. Browser code must never receive Gemini API keys or Supabase service-role credentials.
- Respect the existing client/server separation and established module boundaries.

## Commands
- Frontend development: run `npm install` and `npm run dev` inside `client/`.
- Frontend production build: `npm run build` inside `client/`.
- Frontend lint: `npm run lint` inside `client/`. Investigate reported errors; do not suppress rules or exclude broad directories merely to make CI green.
- Backend development: run `npm install` and `npm run dev` inside `server/`.
- Backend TypeScript build: `npm run build` inside `server/`.
- Do not assume a root-level test command exists; inspect package scripts before running checks.

## Environment and security
- Treat `client/.env.example` values as public browser configuration only. Any `VITE_` variable is exposed to the browser bundle.
- Keep `GEMINI_API_KEY` and `SUPABASE_SERVICE_ROLE_KEY` exclusively in the server environment.
- Never commit, print, or copy real `.env` values, tokens, credentials, or personal data.
- Do not weaken Supabase RLS, authentication, authorization, upload validation/limits, rate limiting, or security headers.
- Treat resumes, uploaded documents, and user career data as private. Do not include real user data in tests, logs, or screenshots.

## Change workflow
- Start with a read-only audit. Report findings and the exact proposed file allowlist before editing.
- Wait for explicit approval before implementation. Modify only approved files; preserve unrelated user changes.
- Do not deploy, change hosting configuration, run migrations, or alter production data without separate explicit approval.
- After approved changes, report changed paths, commit/PR references, SHA-256 hashes where locally available, and tests/builds actually run. Never claim an unrun check passed.
- Prefer the smallest targeted change. Do not reformat or refactor unrelated code.
