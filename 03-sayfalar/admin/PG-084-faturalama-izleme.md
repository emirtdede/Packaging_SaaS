# PG-084 — Faturalama izleme

**Route:** `/admin/billing` · **Alan:** admin · **Öncelik:** P1 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Webhook ve kota uzlaştırması.

## Yerleşim ve içerik sırası
AdminShell; 240px sidebar, 64px header, yoğun tablo, detail drawer; mobil salt-okuma güvenli degrade.
1. Events.
2. mismatch queue.
3. reconciliation.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── App navigation ────────────┐
│ Events
│ mismatch queue
│ reconciliation
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Reprocess event, reconcile. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Invalid signature, duplicate. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
billing events, ledger. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Özel admin rolü, ayrı authorization; audit; noindex; veri minimizasyonu; yıkıcı eylem onayı. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Düşük hareket; async status, skeleton; kritik uyarılar dismiss edilmeden kalır.

## Kabul kriterleri
- İmzalı olay; no raw card; append-only ledger.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
