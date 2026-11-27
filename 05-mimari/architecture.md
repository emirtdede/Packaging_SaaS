# Sistem mimarisi ve ADR

## Önerilen başlangıç yığını (seçim, zorunluluk değil)
TypeScript monorepo, pnpm workspaces; Next.js/React public + app shell; ayrı Node API (Fastify veya Nest, ADR ile birini seç); PostgreSQL; Redis + durable queue (BullMQ veya managed eşdeğer, DB outbox ile); S3 uyumlu object storage; worker container. Geometry core pure TS ile başlanır, profil ölçümlerinden sonra Rust/WASM seçeneği; Three.js/WebGL2 ile renderer, Canvas2D/SVG teknik preview; WebGPU isteğe bağlı sonraki faz. OpenAPI, Zod/JSON Schema, SQL migration. Library versiyonları kurulum anında resmi dokümandan doğrulanıp lockfile'a pinlenmeli. Auth için bakımı olan OIDC/provider kütüphanesi; ödeme sağlayıcısı satış ülkesine göre belirlenir. İlk aşama tek deploy edilebilir modular monolith + ayrı iş worker; mikroservis parçalanması erken yapılmaz.

```mermaid
flowchart LR
 U[Browser] --> W[Web app]
 U --> G[Geometry worker]
 G --> V[2D and 3D views]
 W --> A[API and auth]
 A --> DB[(PostgreSQL)]
 A --> S[(Private object storage)]
 A --> O[Outbox and queue]
 O --> R[Export render nesting worker]
 R --> S
 R --> DB
 A --> B[Billing provider]
 B --> A
```

## Repo sınırları
```
apps/web             # routes, SSR, shells, editor, public CMS
apps/api             # auth, project, catalog, billing, API and jobs
apps/worker          # geometry export, render, nesting jobs
packages/contracts   # schemas, types, API, event envelopes
packages/geometry    # immutable model compiler, validation, units
packages/templates   # independently authored definitions + fixtures
packages/export      # SVG, PDF, DXF writers and verification
packages/fold        # panel triangulation, hinge graph, animation
packages/render      # scene, material, asset registry
packages/nesting     # packing constraints + verification
packages/cost        # decimal estimates and line constraints
packages/ui          # design tokens and accessible components
packages/i18n        # TR/EN localization and glossary
packages/test-data   # non-sensitive own fixtures
infra/               # local compose, IaC, deploy, monitoring
```

Dependency direction: contracts ← geometry/templates ← fold/export/nesting/cost; UI reads immutable outputs. No DOM in geometry, no billing in compiler. Browser and server compile same model version + algorithm version. Canonical hash stable; server never trusts client generated geometry for paid production. Render job pins inputs; template update cannot change past job. Pure deterministic math except renderer explicitly marked approximate.

## ADRs
ADR-001 shared geometry (accepted proposal): prevents 2D/3D/export drift. Alternative independent meshes rejected for structural boxes; standalone bottle/apparel mockups use a separate asset-backed pipeline.
ADR-002 mm internally: canonical numerical format; UI conversion only. Use decimal or fixed-point boundary and robust floating geometry predicates; coordinate quantization explicit, never round during repeated calculations.
ADR-003 immutable revision: content-addressed snapshot, DB optimistic concurrency, stable IDs; autosave doesn't silently overwrite.
ADR-004 async heavy jobs: export, nesting, 4K/8K render use queue, bounded concurrency and cancellation. 2D preview client worker latency; API dimensions can sync under size/time budget.
ADR-005 access: tenant scoped API, role + plan + resource check, private assets. Server-signed download and limited TTL.
ADR-006 template data: safe declarative DSL, no eval or user code; variant composition with valid combinations; publish gated.
ADR-007 search: Postgres full-text/trigram for initial catalogue; separate index if benchmarks demand; canonical code exact normalized search first.
ADR-008 localization: path `/tr/...` and `/en/...` or default locale root via explicit ADR; routes docs use locale-neutral logical route, canonical only one; 301 old aliases.
ADR-009 deployment: dev/staging/prod isolated, one region initial; data residency selected after target market. Backups restore drills; secrets manager, CI scoped credentials.

## Operational flow
Browser params → schema validation → worker compile → revision check → draw. Save uses `If-Match`; server validation and stored canonical snapshot. Export request → auth/entitlement/limits → transaction reservation + job/outbox → worker compile and preflight → artifact object + hash → transaction completion/ledger → signed download. If worker dies after upload, reconcile orphan objects; repeated job ID same snapshot, billing once. Public catalogue data cache invalidated by publish events. Private responses never shared CDN cache.
