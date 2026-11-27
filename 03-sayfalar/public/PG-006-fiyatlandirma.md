# PG-006 — Fiyatlandırma

**Route:** `/pricing` · **Alan:** public · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Plan, lisans ve hakları şeffaf karşılaştır.

## Yerleşim ve içerik sırası
PublicShell; 1440px desktop max 1280px içerik, 12 kolon; 768px altında tek/iki kolon, header drawer.
1. Aylık/yıllık.
2. plan kartları.
3. karşılaştırma.
4. kota açıklaması.
5. FAQ.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Aylık/yıllık
│ plan kartları
│ karşılaştırma
│ kota açıklaması
│ FAQ
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Dönem/para birimi; plan seç; satış talebi. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Pricing unavailable; giriş gerekti; mevcut plan. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
server price ids, entitlement matrix, tax display. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
SSR/ISR; public data only; canonical/hreflang; focus görünür; header nav klavye. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Kart hover 120–160ms; bölüm girişleri zorunlu değil; reduced motion statik; yükseklik rezerve.

## Kabul kriterleri
- Ücret sunucudan; hatalı fiyatla checkout yok; tüm plan farkları okunur.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: show policy version, trial conditions, credits, render priority, commercial usage and privacy separately. See V2 architecture and findings.
