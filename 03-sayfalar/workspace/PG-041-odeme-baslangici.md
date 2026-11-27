# PG-041 — Ödeme başlangıcı

**Route:** `/checkout` · **Alan:** workspace · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Seçilen planı güvenli ödeme sağlayıcısına aktar.

## Yerleşim ve içerik sırası
AppShell; 240px sidebar + ana alan; header 64px; mobil drawer; tablolar yatay kayabilir.
1. Plan özeti.
2. vergi/ülke.
3. hukuki bilgi.
4. ödeme CTA.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── App navigation ────────────┐
│ Plan özeti
│ vergi/ülke
│ hukuki bilgi
│ ödeme CTA
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Provider checkout başlat. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Price changed; rejected; pending. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
server price, checkout id, consents. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Oturum + workspace rolü; noindex; optimistic yalnızca geri alınabilir işlemler; işlemlerde idempotency. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Panel 160ms, skeleton statik; toast 5 sn, kritik hata kalıcı; reduced motion.

## Kabul kriterleri
- Backend fiyat doğrular; idempotency; açık redirect yok.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
