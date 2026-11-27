# PG-132 — Teknik ölçü kayıtları

Route `/editor/[id]/measurements` · P1 · editor · V2 öneri

## Amaç
Kullanıcı ölçülerini incele ve annotation yönet.

## Sayfa düzeni / bileşenler
Canvas + right list distance/radius; unit; status; stale labels; export checkbox.

## Kullanıcı eylemleri
Create, rename, delete, select, include annotation, undo. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Missing reference, stale after variant, zero length. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
Measurement[] revision anchors, export prefs. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
World mm correct at every zoom; annotation separate; stale never silently reused. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
