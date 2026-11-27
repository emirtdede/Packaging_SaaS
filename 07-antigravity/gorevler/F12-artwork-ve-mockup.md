# F12 — Artwork ve mockup

Faz: P1 · Bağımlılıklar: F11 · Gate: G4

## Kapsam
Secure upload, artwork transforms, UV, PBR, camera, visual assets, inside/outside, 2K/4K rendering.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F12 görevini uygula: Secure upload, artwork transforms, UV, PBR, camera, visual assets, inside/outside, 2K/4K rendering. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-007, T-019, T-029, T-030; `06-kalite/test-stratejisi.md`.
- G4 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
