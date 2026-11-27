# PG-002 — Şablon kataloğu

**Route:** `/templates` · **Alan:** public · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Kodu veya kullanım amacını bilen kişiye doğru yapı buldur.

## Yerleşim ve içerik sırası
PublicShell; 1440px desktop max 1280px içerik, 12 kolon; 768px altında tek/iki kolon, header drawer.
1. Başlık + arama.
2. filtre rail.
3. sonuç sayısı/sıralama.
4. responsive grid.
5. pagination.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Başlık + arama
│ filtre rail
│ sonuç sayısı/sıralama
│ responsive grid
│ pagination
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
FEFCO/ECMA, malzeme, kapak, pencere, yapıştırma, parça, 3D filtrele; favori; editöre aç. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Skeleton; boş sonuçta filtre temizle; ağ hatasında retry. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
GET /v1/templates, facets, cursor, query. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
SSR/ISR; public data only; canonical/hreflang; focus görünür; header nav klavye. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Kart hover 120–160ms; bölüm girişleri zorunlu değil; reduced motion statik; yükseklik rezerve.

## Kabul kriterleri
- Filtre URL restore; aynı kod araması doğru; boş sonuç anlamlı.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: family/industry facets independent, compact/large preference and code alias. See V2 architecture and findings.
