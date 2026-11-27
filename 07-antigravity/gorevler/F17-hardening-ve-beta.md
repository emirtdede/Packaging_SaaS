# F17 — Hardening ve beta

Faz: P1 · Bağımlılıklar: F10, F12, F13, F15, F16 · Gate: G5

## Kapsam
End-to-end flows, QA gate, accessibility, performance, backups, support, incident response.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F17 görevini uygula: End-to-end flows, QA gate, accessibility, performance, backups, support, incident response. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-032, T-033, T-037, T-038, T-040; `06-kalite/test-stratejisi.md`.
- G5 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
