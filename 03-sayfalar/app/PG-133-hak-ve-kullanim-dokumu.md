# PG-133 — Hak ve kullanım dökümü

Route `/app/settings/billing/usage` · P1 · app · V2 öneri

## Amaç
Kota ve rezervasyonları şeffaf göster.

## Sayfa düzeni / bileşenler
Meter cards with reset; ledger table; policy version; pending/reversed states.

## Kullanıcı eylemleri
Filter period, inspect job, export own usage. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
No usage, stale, cancelled subscription. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
meter buckets, entries, entitlement policy. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Server numbers match ledger; timezone explicit; no other tenant data. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
