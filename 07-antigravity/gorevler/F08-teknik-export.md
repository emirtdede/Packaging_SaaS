# F08 — Teknik export

Faz: P0 · Bağımlılıklar: F07 · Gate: G2

## Kapsam
SVG/DXF/PDF writers, preflight, jobs/outbox, manifest, independent parser and test CAD process.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F08 görevini uygula: SVG/DXF/PDF writers, preflight, jobs/outbox, manifest, independent parser and test CAD process. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-010, T-011, T-015, T-016, T-017; `06-kalite/test-stratejisi.md`.
- G2 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
