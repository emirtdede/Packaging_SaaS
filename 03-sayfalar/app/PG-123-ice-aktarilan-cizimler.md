# PG-123 — İçe aktarılan çizimler

Route `/app/imports` · P2 · app · V2 öneri

## Amaç
Geçmiş importları ve durumlarını yönet.

## Sayfa düzeni / bileşenler
Header + new import CTA; tablo source, size, stage, revision, created; filters; delete confirm.

## Kullanıcı eylemleri
New, resume, cancel, delete, inspect issues. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
Empty, loading, failed job, revoked permission. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
ImportJob list cursor, tenant, stage. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
Sadece yetkili tenant işleri; cancel idempotent; expired resume disabled. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
