# F04 — İlk bağımsız model ve QA

Faz: P0 · Bağımlılıklar: F03 · Gate: G1

## Kapsam
One original demo model; then RSC-like, tuck and tray only with rights/QA. Parameter validation, layers, material version.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F04 görevini uygula: One original demo model; then RSC-like, tuck and tray only with rights/QA. Parameter validation, layers, material version. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-003, T-005, T-006, T-036; `06-kalite/test-stratejisi.md`.
- G1 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
