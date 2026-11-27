# PG-022 — Kayıt

**Route:** `/sign-up` · **Alan:** auth · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Hesap ve ilk workspace oluştur.

## Yerleşim ve içerik sırası
AuthShell; desktop 45/55 görsel/form; form 420px max; mobil görsel gizlenebilir, form tek kolon.
1. E-posta, ad, parola; sözleşme; giriş; isteğe bağlı pazarlama.

### Wireframe (şematik, ölçekli değil)
```text
┌────────────── Header ──────────────┐
│ Ürün anlatımı │ Kimlik formu       │
│               │ Hata / eylem       │
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Kayıt; OAuth; koşulları aç. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Duplicate generic; zayıf parola; email bekliyor. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
user, consent versions, onboarding state. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Server session, CSRF ve rate limit; noindex; autocomplete doğru; hatayı aria-describedby ile bağla. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Form hata alanında yer ayır; submit disabled + spinner; hareket 120ms; hiçbir animasyon login geciktirmesin.

## Kabul kriterleri
- İzin ayrımı; aynı e-posta ikinci workspace yanlışlıkla oluşturmaz.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
