# API Review Checklist (`api/`)

- **Gatekeeper:** `tl-hau` (API Team & Tech Lead — Coaching Mode)
- **References:** `docs/phases/<phase>/spec.md`, `docs/api-contract.md`

## 1. API Contract & Boundary Validation

- [ ] Endpoint paths, HTTP methods, status codes, and JSON payloads match `docs/api-contract.md` 100%.
- [ ] Boundary validation rejects missing or invalid inputs (`amount <= 0`, non-existent IDs, malformed dates) before executing core logic.
- [ ] Error responses follow the agreed standard error structure (no leaked stack traces or raw DB messages).

## 2. Data Integrity, Atomicity & Runtime Risks

- [ ] Exact numeric/decimal types are used for monetary values (zero floating-point types), reinforced by DB constraints (`NOT NULL`, `CHECK`, `FOREIGN KEY`, `UNIQUE`).
- [ ] Multi-step state mutations (e.g., creating/updating/deleting transactions and recalculating balances) run inside a single atomic DB transaction.
- [ ] Null & boundary safety: nullable fields, empty collections, and zero-value divisors are explicitly guarded against runtime failures (NPEs, index-out-of-bounds, unhandled exceptions).
- [ ] Key Edge Cases in `docs/phases/<phase>/spec.md` and agreed timezone rules are explicitly handled.

## 3. Memory & Resource Hygiene

- [ ] Read/list queries enforce explicit pagination, limits, or date-range bounds (no unbounded queries loading entire tables into memory).
- [ ] Database connections, result streams, and external I/O handles are deterministically closed on both success and error paths.

## 4. Readability, Maintainability & Unit Tests

- [ ] Control flow is explicit and linear with clear domain naming (no hidden framework magic or premature abstractions).
- [ ] HTTP handling, business rules, and SQL queries remain cleanly decoupled within each feature slice so changes stay localized.
- [ ] Unit tests cover core service logic across happy paths, null/boundary inputs, and domain failure cases.
