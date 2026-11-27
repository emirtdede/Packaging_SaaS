# F23 — Katalog keşif ve onboarding

Phase P0 · Dependencies F05, F06 · Gate G0

## Scope
Family/industry facets, code aliases, compact/large, five-step tour, locale/RTL regression. New family public content P1.

## Required inputs
Read AGENTS.md, V2 decisions and relevant `05-mimari/v2-*`, page specs, V2 test matrix. Existing contracts and revisions are authoritative; do not duplicate engines.

## Implementation sequence
1. Write ADR and contracts, update schema migration and rollback. Confirm privacy, entitlements and capability flags.
2. Implement worker/server logic and independent fixtures; add typed UI integration and explicit error/empty states. Use existing packages and paths.
3. Run lint, typecheck, unit/integration/E2E and dependency security checks. Measure performance on target environment; no fake success.
4. Attach test outputs, migration verification, evidence, remaining blockers, and review diff. Stop at gate; no prod deployment.

## Acceptance
T-044, T-045, T-054 in `06-kalite/v2-test-matrisi.csv` must pass when implemented. Feature unavailable unless gate and policy pass. No production or competitor asset copying.
