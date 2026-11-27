# PG-127 — Topoloji ve onarım inceleme

Route `/app/imports/[id]/topology` · P2 · app · V2 öneri

## Amaç
Geometrinin yüz ve sınırlarını incele.

## Sayfa düzeni / bileşenler
Stepper 4; error list by severity; canvas with segment highlight; repair diff and area summary.

## Kullanıcı eylemleri
Select issue, inspect, accept/reject proposed snap, rerun. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Open cut, dangling crease, cycle, timeout, stale response. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
topology report, repairDecisions, face graph. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
No silent repair; unresolved fatal blocks fold; original unchanged. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
