# F07 — Projeler ve revision

Faz: P0 · Bağımlılıklar: F02, F06 · Gate: G1

## Kapsam
CRUD, local draft transfer, autosave, ETag, history, assets metadata; immutable snapshots.

## Antigravity prompt
AGENTS.md ve ilgili şartnameyi oku. Önce bağımlılıkların gerçek test raporlarıyla tamamlandığını kontrol et. Yalnız F07 görevini uygula: CRUD, local draft transfer, autosave, ETag, history, assets metadata; immutable snapshots. Açık olmayan teknik seçimleri ADR olarak yaz. Mevcut dosyaları kontrol et, gerekli minimal değişikliği yap, güvenlik ve performans etkisini belirt. İlgili sayfaları route manifest'ten eşleştir. Aşağıdaki testleri gerçek ortamda çalıştır; başarısızsa çöz veya bloklayan nedeni yaz. Sahte veriyle gerçek üretim/ödeme iddiası yapma. Sonraki görevi otomatik başlatma.

## Kabul ve çıktı
- Test planı referansları: T-005, T-013, T-014, T-018; `06-kalite/test-stratejisi.md`.
- G1 gate kanıtı, ilgili route dokümanları ve actual diff.
- Komut, gerçek çıktı, başarısız test, risk, rollback ve kalan işler. Eksik feature flag kapalı.
- Kod, fixture/contract, doküman değişikliği ve PR özeti.
