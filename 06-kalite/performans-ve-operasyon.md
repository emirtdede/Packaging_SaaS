# Performance, SRE ve operasyon

## Önerilen hedef bütçeler (ölçülmemiş)
| Metrik | Hedef | Ölçüm koşulu |
|---|---|---|
| Public LCP | p75 ≤2.5s | mobil gerçek trafik, sayfa ve ülke ayrımı |
| Public INP | p75 ≤200ms | gerçek kullanıcı ölçümü |
| CLS | ≤0.1 | p75 |
| Parametre commit → 2D | p95 ≤100ms basit model | tanımlı masaüstü referans cihaz, 100 örnek |
| Karmaşık preview | p95 ≤500ms | model karmaşıklığı ayrı |
| 3D orbit | 60 FPS hedef, ≥30 degrade | uygun GPU, 1K preview |
| Katalog search | p95 ≤300ms API | staging seeded 10k metadata (sentetik) |
| Geometry dimensions | p95 ≤250ms basit model | warm/cold ayrı, rate cap |
| Job enqueue | p95 ≤500ms | compute excluded |
| Uptime | 99.9% öneri | SLO bütçeye göre; ilan değil |
| RPO/RTO | 24h/4h başlangıç | restore drill ile doğrula |

## Teknik optimizasyon
SSR/ISR cache public pages; lazy import editor/Three.js; responsive thumbnails (AVIF/WebP with fallback), width/height reserved; no 3D hydration for inactive card; virtualized result list when necessary. Worker compute, cancellation/coalescing, transferable buffers, memoized canonical hash; LRU bounded by bytes; no unbounded cache, cache version keys. Debounced save 500–1000ms, pending state, network reconnect, stable command history (limit by memory). Use profiling before WASM, before splitting microservices. Renderer dispose geometry/material/texture on route, device max texture checks; LOD, dynamic DPR cap, idle demand rendering. Heavy render worker resource budget and job timeout; per-tenant fairness. Avoid CPU-intensive geometry on main thread. Accessibility no sacrifice.

## Observability
Structured logs with requestId, jobId, templateVersion, anonymized tenant identifier; no prompt/artwork/secret/payment data. Metrics: latency/error by route and model, queue lag, render failure, timeout, cancellation, quota mismatches, GPU fallback, storage growth. Trace export chain; alerts error rate, saturation, stuck reservations, backup failure, billing mismatch. Dashboard with SLO; alert escalation and incident runbook. Privacy-respecting analytics and opt-in where required.

## Deploy
Dev (local compose) → CI test → immutable artifact → staging migration dry run → smoke/QA → production canary/rolling deploy. Database expand/contract migrations, backwards compatible code; version worker inputs; maintain previous release; rollback code only if schema compatible. Secret manager and least privilege. Object store private, backups encrypted, periodic restore. Runbook: pause worker on bad export, disable model via feature flag, reconcile queue/usage, notify affected users, restore known version, postmortem. Budget alerts for storage/egress/render/AI; never set unbounded auto scale. Use synthetic data, sandbox billing; no real customer data in development.
