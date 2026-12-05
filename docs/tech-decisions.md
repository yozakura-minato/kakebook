# Technical Architecture & Library Whitelist

- **Owner:** `tl-tien` (Tiên)
- **Deployment Target:** Static SPA on Cloudflare Pages Free (`web/`) + Hand-crafted API (`api/`)
- **Status:** Pending Architectural Proposal

## Approved Directory Structure (`web/`)

- `web/src/api/` — HTTP client functions mapped 1:1 to `docs/api-contract.md`
- `web/src/types/` — TypeScript interfaces matching API request/response payloads
- `web/src/components/` — Reusable flat UI components (< 200 lines/file)
- `web/src/pages/` — Top-level views managing `Loading`, `Empty`, `Error`, and `Success` states

## Approved Third-Party Library Whitelist

| Package                                             | Version  | Purpose                                                   | Approved By | Date       |
| :-------------------------------------------------- | :------- | :-------------------------------------------------------- | :---------- | :--------- |
| `prettier` _(devDependency)_                        | `^3.10.2` | 100% code formatting for `web/`                           | User        | 2026-12-05 |
| `prettier-plugin-organize-imports` _(devDependency)_ | `^4.3.0` | Auto-remove unused imports & sort imports on Prettier run | User        | 2026-12-05 |
