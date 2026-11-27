# PG-067 — 3D sahne stüdyosu

**Route:** `/scene/[id]` · **Alan:** advanced · **Öncelik:** P2 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Birden çok modeli ışık ve kamera ile kompoze et.

## Yerleşim ve içerik sırası
AppShell veya fullscreen stüdyo; public araçlarda 1280px container; dar ekranda inspector drawer.
1. Outliner.
2. viewport.
3. transform/material/camera.
4. timeline.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Outliner
│ viewport
│ transform/material/camera
│ timeline
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Add object; transform; group; render. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
GPU loss; missing asset; memory limit. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
scene graph, references, render settings. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Capability ve asset licence kontrolü; render job id; erişilebilir form, async status live region. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Sahne rAF; progress ve cancel; modal 160ms; reduced motion autoplay yok.

## Kabul kriterleri
- Model IDs stabil; undo; export deterministic.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: mesh capabilities, explicit no custom 3D import in P2, render snapshot, team != coedit. See V2 architecture and findings.
