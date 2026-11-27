# PG-126 — Kesim kırım eşleştirme

Route `/app/imports/[id]/layers` · P2 · app · V2 öneri

## Amaç
Çizgi rollerini güvenli semantiğe bağla.

## Sayfa düzeni / bileşenler
Stepper 3; left layer/color table counts; central drawing; right role legend.

## Kullanıcı eylemleri
Map CUT/CREASE/IGNORE, highlight, confirm, back. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Unknown stroke, conflicting layer, no cut, unsupported entity. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
layerRules, segments, issue codes. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Unmapped/ambiguous blocking; color+dashes; no raw external SVG. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
