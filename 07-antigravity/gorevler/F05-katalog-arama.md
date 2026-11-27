# F05 — Katalog & arama

Faz: P0 · Bağımlılıklar: F01, F04 · Gate: G0

## Kapsam
Template listing, categories/details, normalized code search, metadata and thumbnails; no fake catalog.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F05 görevini uygula: Template listing, categories/details, normalized code search, metadata and thumbnails; no fake catalog. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-034, T-035; `06-kalite/test-stratejisi.md`.
- G0 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
