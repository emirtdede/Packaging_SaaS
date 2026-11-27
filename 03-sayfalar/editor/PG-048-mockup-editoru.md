# PG-048 — Mockup editörü

**Route:** `/editor/[id]/mockup` · **Alan:** editor · **Öncelik:** P1 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Katlanmış kutuyu fotogerçekçi sun.

## Yerleşim ve içerik sırası
EditorShell; topbar 56px; sol 292px / canvas min 360px / sağ 304px; bottom 28px. Dar ekranda ayar drawer; 2D mobil okuma, karmaşık araçlar açık uyarı.
1. Sol material/artwork.
2. viewport.
3. sağ lighting/background/camera.
4. export.

### Wireframe (şematik, ölçekli değil)
```text
┌────────────── Topbar / komutlar ──────────────┐
│ Model / araçlar │ Viewport / iş alanı │ Inspector │
└────────────── Status / hata / ölçü ────────────┘
```

## Etkileşim sözleşmesi
Material, camera, orbit, light, preset, snapshot. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Asset loading; GPU fallback; unsupported material. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
scene, geometry hash, PBR, camera. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Project/anonymous capability; viewport klavye alternatifleri, fokus tuzağı yok; noindex; worker revision eşleştirme. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Pan/zoom requestAnimationFrame; fold timeline; sadece UI geçişleri 120–180ms; reduced motion autoplay kapalı.

## Kabul kriterleri
- Tekrar açıldığında scene deterministic; teknik geometri değişmez.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
