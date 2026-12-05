# Web Review Checklist (`web/`)

- **Gatekeeper:** `tl-tien` (Web Team & Tech Lead) -> Final approval by User
- **References:** `docs/phases/<phase>/spec.md`, `docs/tech-decisions.md`, `docs/api-contract.md`

## 1. API Contract & Type Safety

- [ ] `web/src/types/` matches `docs/api-contract.md` 1:1 (exact field names, types, and nullability).
- [ ] `web/src/api/` functions map directly to documented endpoints and handle standard error payloads.
- [ ] Zero invented fields, hardcoded mock data, or silent workarounds for contract mismatches.

## 2. Architecture & Code Readability

- [ ] Only packages approved in `docs/tech-decisions.md` are imported.
- [ ] Directory structure remains flat (`api/`, `types/`, `components/`, `pages/`).
- [ ] Every created/modified file stays under ~200 lines with single, clear responsibility.
- [ ] Data flow is linear and easy for a human to review in minutes (no over-engineered abstractions).

## 3. Functional AC & UI States

- [ ] Every async view explicitly handles all 4 states: `Loading`, `Empty`, `Error`, and `Success`.
- [ ] Form inputs validate required fields and positive amounts before submission.
- [ ] Currency and date formatting match the rules in `docs/phases/<phase>/spec.md`.

## 4. Build & Self-Check

- [ ] Imports are optimized and 100% of `web/` files pass Prettier (`pnpm format:check` passes with zero unformatted files).
- [ ] TypeScript type-check and production build complete with zero errors/warnings.
- [ ] Local `web/` <-> `api/` smoke check passes when API is running (CORS, API base URL/proxy, and one end-to-end happy-path flow).
