# QA, release ve doğrulama planı

**Bu paket bir şartnamedir; uygulama testi yapılmadı.** Testler çalıştırıldığında rapor ve kanıt saklanır. Örnek eşikler başlangıç hedefidir, üretim standardı değildir.

| Test ID | Katman | Senaryo | Beklenti |
|---|---|---|---|
| T-001 | unit | mm/in/pt round-trip | 25.4 exact conversion; display rounding only |
| T-002 | unit | 100×50 rectangle + 10×10 hole | bbox 100×50, area 4900, cut 340 |
| T-003 | property | random valid parameter | finite coords, no unintended overlap, deterministic hash |
| T-004 | property | invalid/unknown, NaN, huge | typed validation, no hang, no export |
| T-005 | integration | model version pinned | old revision same hash after publish |
| T-006 | integration | dimension mode switch | geometry unchanged for physical conversion |
| T-007 | integration | 2D ↔ 3D panel mapping | stable ids, correct UV orientation |
| T-008 | unit | fold 0/1 pose | expected vertices, hinge pivot, normals |
| T-009 | QA | collision and thick material | warning or supported tolerance rule |
| T-010 | round-trip | SVG/DXF/PDF | physical bbox target; layer semantics; parser independent |
| T-011 | manual | real CAD and sample cut | manufacturing expert sign-off per material/model |
| T-012 | worker | rapid input 10 changes | newest revision wins; stale results dropped |
| T-013 | E2E | demo→sign up→project | draft retained with consent, proper route |
| T-014 | E2E | 2 tabs editing | optimistic concurrency; conflict not overwrite |
| T-015 | integration | invalid export | no usage charge; typed error |
| T-016 | integration | duplicate job / worker retry | one artifact outcome and one charge |
| T-017 | integration | queue crash after artifact upload | reconcile orphan and reservation |
| T-018 | security | tenant B project/assets/jobs/API keys | no read/write or ID leak |
| T-019 | security | CSRF, XSS, SSRF, SVG script | blocked; sanitized outputs |
| T-020 | security | expired/reused reset token | reject; generic auth response |
| T-021 | security | OAuth callback invalid state | reject; safe returnTo |
| T-022 | security | fake billing webhook/checkout success | no entitlements granted |
| T-023 | billing | duplicate/out-of-order provider events | reconciled; correct state |
| T-024 | billing | concurrent quota reservations | atomic caps, no negative balance |
| T-025 | nesting | two parts overlapping / outside | invalid candidates rejected |
| T-026 | nesting | no fit/grain/timeout | explain; partial valid, no fake optimum |
| T-027 | cost | example 1000 qty, n=8 | 137 sheets; 442.50 as assumptions |
| T-028 | cost | missing price/yield 0/currency mix | invalid/incomplete not zero |
| T-029 | render | GPU context loss / asset missing | recover or 2D fallback |
| T-030 | render | 4K/8K/job cancel | honest progress; memory cap; release |
| T-031 | E2E | share revoked/expired/origin | reject; no private metadata |
| T-032 | accessibility | keyboard, reduced motion, SR | no trap, label, alternatives |
| T-033 | visual | 360/768/1440 and dark/light | no overflow, contrast, readable |
| T-034 | i18n | Turkish decimal and English input | canonical number, correct locale |
| T-035 | SEO | category and detail | canonical, sitemap, no private/noindex |
| T-036 | admin | publish with no fixture/rights | reject; reviewer distinct; audit |
| T-037 | resilience | DB restore and queue replay | restore tested, idempotent jobs |
| T-038 | privacy | delete/export account | policy and backups, audit |
| T-039 | AI | unsafe/personal asset no consent | blocked; no credit debit |
| T-040 | dependency | license/CVE/lockfile | no unapproved high risk |

## Automation strategy
Vitest/Jest (choose one) pure modules; property testing via fast-check or alternative; API integration with real disposable PostgreSQL/Redis; Playwright browser E2E (Chromium, Firefox, WebKit where supported), screenshot diffs with deterministic fonts/viewport, axe accessibility; geometry golden files own authored, independent parser. Render snapshots tolerant pixel difference plus numeric transform checks. Never replace geometry test with screenshot. Each page doc adds route-specific acceptance; generate one route manifest test and targeted flows.

## Gate definitions
G0: CI lint/typecheck/unit, env safe, no unapproved license, public/auth route smoke. G1: deterministic geometry + fixture suite + invalid input. G2: import CAD round-trip + real sample expert approval before production label. G3: tenant isolation, upload abuse, billing and quota race; private share checks. G4: 3D fold numeric/UV/asset review; performance budget. G5: release staging test, migrations backup/restore, rollback rehearsed, telemetry and support. CI pass does not substitute G2. All failures block relevant feature; mark unsupported models honestly.

## V2 güncellemesi
V2: `v2-test-matrisi.csv` adds T-041–063 (NOT_RUN_DESIGN_ONLY). These are acceptance specs, not passed product tests.
