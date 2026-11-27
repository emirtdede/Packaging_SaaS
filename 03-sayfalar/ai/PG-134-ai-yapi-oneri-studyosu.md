# PG-134 — AI yapı öneri stüdyosu

Route `/ai/structural` · P2 · ai · V2 öneri

## Amaç
Brief üzerinden doğrulanmış katalog adayları öner.

## Sayfa düzeni / bileşenler
Brief form; suggested model cards with fit/warnings; parameter diff; confirm preview.

## Kullanıcı eylemleri
Describe, suggest, edit params, choose, open editor. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
No match, invalid model, rate limit, provider error. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
AI proposal job, template registry, validation. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
AI never writes arbitrary geometry; explicit consent for assets; credit handling. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
