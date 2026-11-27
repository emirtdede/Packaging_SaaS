# Repository agent rules

Read README, PRD, task backlog, relevant page spec, architecture and QA before coding. `01-rekabet` = evidence and research only; `03-sayfalar`, `04-tasarim`, `05-mimari` = proposed implementation contract; if conflict, engineering safety and current approved ADR win, document change. Do not assume competitor internals or clone their protected UI/content/assets.

- Do not start all phases at once. Use backlog task ID, bounded scope, test gate. No fake outputs, placeholder prices, fake render, or invented template counts. Feature flag unfinished pages and actions.
- Geometry deterministic, canonical mm, immutable version/hash, separate technical and visual paths. Never use AI-generated geometry as validated production. Verify CAD scale and material samples before production claims. All templates independently authored/licensed, reviewed and tested.
- UI is accessible, responsive, light/dark per design tokens; real empty/loading/error; no raw secrets or user files in logs. Public pages and private workspaces separate. Every mutation server-auth; tenant and capability verified; idempotent jobs and billing. Never hard-code credential.
- No new dependencies without reason, license check and pinned version. No destructive migration or production deploy without approval. Use sandbox. Avoid excessive refactors. Typecheck, lint, unit/integration/E2E as relevant; actual evidence in reports.
- For each task: plan, changed files, tests with command + observed result, limitations, rollback, next step. If test unavailable state it. Never assert production-ready without real gate evidence. Update route manifest and docs when behavior changes.

## V2 güncellemesi
V2: `09-v2/karar-ve-celiskiler.md` and `07-antigravity/v2-yurutme.md` read before implementation. Imported geometry preview-only unless explicit QA; AI private default and schema-limited. Actual runtime evidence required; no external asset copy.
