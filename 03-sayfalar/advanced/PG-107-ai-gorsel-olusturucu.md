# PG-107 — AI görsel oluşturucu

**Route:** `/ai/create` · **Alan:** advanced · **Öncelik:** P3 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Tasarım katmanı için görsel alternatifleri üret.

## Yerleşim ve içerik sırası
AppShell veya fullscreen stüdyo; public araçlarda 1280px container; dar ekranda inspector drawer.
1. Prompt.
2. refs.
3. result grid.
4. asset library.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Prompt
│ refs
│ result grid
│ asset library
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Generate, regenerate, save. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Provider error, blocked, quota. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
AI job, generated assets. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Capability ve asset licence kontrolü; render job id; erişilebilir form, async status live region. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Sahne rAF; progress ve cancel; modal 160ms; reduced motion autoplay yok.

## Kabul kriterleri
- Private default; rights and credits visible.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
