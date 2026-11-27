# PG-004 — Şablon detay

**Route:** `/templates/[category]/[slug]` · **Alan:** public · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Modelin fiziksel uygunluğunu editör öncesi değerlendir.

## Yerleşim ve içerik sırası
PublicShell; 1440px desktop max 1280px içerik, 12 kolon; 768px altında tek/iki kolon, header drawer.
1. Breadcrumb.
2. 2D/3D görsel sol / kod, açıklama ve CTA sağ.
3. parametre tablosu.
4. üretim notu.
5. varyasyonlar.
6. benzer modeller.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Breadcrumb
│ 2D/3D görsel sol / kod, açıklama ve CTA sağ
│ parametre tablosu
│ üretim notu
│ varyasyonlar
│ benzer modeller
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Önizleme değiştir; parametre schema incele; editöre başla; favori. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
3D desteklenmiyor; deprecated sürüm; model unavailable. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
templateVersion, parameters, materials, thumbnails, license, related. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
SSR/ISR; public data only; canonical/hreflang; focus görünür; header nav klavye. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Kart hover 120–160ms; bölüm girişleri zorunlu değil; reduced motion statik; yükseklik rezerve.

## Kabul kriterleri
- Parametre aralıkları gerçek schema ile aynı; CTA doğru sürümü açar.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: closure notes, 2D/3D comparison with zoom, standard approximation, capability badge and alias redirect. See V2 architecture and findings.
