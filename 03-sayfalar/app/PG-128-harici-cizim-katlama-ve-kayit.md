# PG-128 — Harici çizim katlama ve kayıt

Route `/app/imports/[id]/fold` · P2 · app · V2 öneri

## Amaç
Root panel, menteşe ve yönleri tanımlayıp preview kaydet.

## Sayfa düzeni / bileşenler
Stepper 5; split 2D/3D; hinge inspector; timeline; material; review badge and save.

## Kullanıcı eylemleri
Choose root, reverse sign, angle, scrub, save draft. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
WebGL loss, collision, graph cycle, stale, save failure. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
hinges, imported revision, capability flags. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
No parametric resize; preview-only until QA; save once with idempotency. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
