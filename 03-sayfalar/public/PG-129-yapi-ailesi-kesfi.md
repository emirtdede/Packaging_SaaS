# PG-129 — Yapı ailesi keşfi

Route `/families/[slug]` · P1 · public · V2 öneri

## Amaç
Aynı kapanış/şekil ailesindeki seçenekleri karşılaştır.

## Sayfa düzeni / bileşenler
Breadcrumb; family description; construction comparison; cards and facet filters; guide and FAQ.

## Kullanıcı eylemleri
Filter, compare styles, detail, open editor. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Unknown family, no models, deprecated code. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
family registry, facets, template versions. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Only reviewed claims and published models; canonical and locale correct. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
