# PG-125 — Birim ve ölçek doğrulama

Route `/app/imports/[id]/units` · P2 · app · V2 öneri

## Amaç
Fiziksel mm ölçeğini açıkça onayla.

## Sayfa düzeni / bileşenler
Stepper 2; 2D canvas; bbox and reference measure; unit select; calibration panel.

## Kullanıcı eylemleri
Choose mm/in, reference length, confirm, back. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Unknown unit, anisotropic scale, invalid ref, stale. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
ImportReview unitTransform + issue list. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Unit belirsizken next kapalı; referans test 25.4mm; revision guard. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
