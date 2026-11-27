# PG-131 — Harici çizimden 3D tanıtım

Route `/tools/dieline-to-3d` · P2 · public · V2 öneri

## Amaç
İçe aktarmanın kapsamını ve dosya koşullarını anlat.

## Sayfa düzeni / bileşenler
Hero + original example; supported entities; 5 steps; limits; FAQ; demo CTA.

## Kullanıcı eylemleri
Open demo or import, read format guide. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Feature disabled, unsupported viewport. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
published content, feature flag. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
No claim unsupported formats; no auto upload; sign-in return validated. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
