# PG-124 — Teknik çizim yükleme

Route `/app/imports/new` · P2 · app · V2 öneri

## Amaç
Kullanıcının SVG/DXF dosyasını güvenle al.

## Sayfa düzeni / bileşenler
Stepper 1; drop zone + choose file; format/size rules; own demo; privacy notice.

## Kullanıcı eylemleri
Select, drop, upload cancel, demo, next. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Unsupported format, too large, scan failure, offline. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
asset upload, scan result, ImportJob. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Raw SVG DOM yok; başarılı scan olmadan ilerleme; keyboard drop alternative. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
