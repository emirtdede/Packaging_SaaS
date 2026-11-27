# PG-069 — AI tasarım stüdyosu

**Route:** `/ai/design` · **Alan:** advanced · **Öncelik:** P2 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Tasarım taslakları üret; ölçü çekirdeğine karışma.

## Yerleşim ve içerik sırası
AppShell veya fullscreen stüdyo; public araçlarda 1280px container; dar ekranda inspector drawer.
1. Prompt.
2. brand/style refs.
3. results.
4. apply artwork.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Prompt
│ brand/style refs
│ results
│ apply artwork
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Generate, select, edit, accept. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Moderation, quota, provider failure. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
AI jobs, assets, provenance. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Capability ve asset licence kontrolü; render job id; erişilebilir form, async status live region. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Sahne rAF; progress ve cancel; modal 160ms; reduced motion autoplay yok.

## Kabul kriterleri
- AI çıktı teknik doğruluk iddiası taşımaz; consent.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: private by default; model and artwork generation separated; AI may propose only validated catalog. See V2 architecture and findings.
