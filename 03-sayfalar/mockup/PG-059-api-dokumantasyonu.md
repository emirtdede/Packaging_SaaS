# PG-059 — API dokümantasyonu

**Route:** `/developers/docs/[...path]` · **Alan:** mockup · **Öncelik:** P1 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Sürümlü endpoint belgeleri.

## Yerleşim ve içerik sırası
Katalogda PublicShell; geliştirici ve üretim yönetiminde AppShell. İçerik kartlarında görsel/teknik ayrımı.
1. Sidebar.
2. endpoint.
3. schema.
4. request/response.
5. hata örnekleri.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── Header / navigation ────────────┐
│ Sidebar
│ endpoint
│ schema
│ request/response
│ hata örnekleri
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Dil seç; kod kopyala; sandbox. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
404, version deprecated. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
OpenAPI schema, examples. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Public katalog SSR; özel üretim ve API sayfaları RBAC + noindex; erişim özelliğe göre. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Kart hover 140ms; filtre update için layout shift yok; ağ işleri progress.

## Kabul kriterleri
- OpenAPI ile belge uyumlu; gerçek secret yok.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.

## V2 ayrıntısı
V2: distinct auth, quota, resource and schema object pages; OpenAPI generated and drift checked. See V2 architecture and findings.
