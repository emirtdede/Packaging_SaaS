# PG-113 — Kutular

**Route:** `/mockups/boxes` · **Alan:** mockup · **Öncelik:** P1 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Panel/kapak artwork, karton ve katlama destekli modeller.

## Yerleşim ve içerik sırası
Katalogda PublicShell; geliştirici ve üretim yönetiminde AppShell. İçerik kartlarında görsel/teknik ayrımı.
1. Kategori hero.
2. desteklenen yüzler.
3. model grid.
4. kullanım örneği.
5. ilgili kategoriler.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Kategori hero
│ desteklenen yüzler
│ model grid
│ kullanım örneği
│ ilgili kategoriler
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Filtre, detay, kullan. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Lisanslı model yok; empty; loading. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
mockup category boxes, UV slots, asset provenance. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Public katalog SSR; özel üretim ve API sayfaları RBAC + noindex; erişim özelliğe göre. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Kart hover 140ms; filtre update için layout shift yok; ağ işleri progress.

## Kabul kriterleri
- Teknik/visual model ayrımı; doğru kategori ve hak; no fake models.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
