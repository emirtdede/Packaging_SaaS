# PG-037 — Profil

**Route:** `/app/settings/profile` · **Alan:** workspace · **Öncelik:** P0 · **Durum:** Önerilen tasarım / henüz uygulanmadı.

## Amaç
Ad, dil ve birim tercihleri.

## Yerleşim ve içerik sırası
AppShell; 240px sidebar + ana alan; header 64px; mobil drawer; tablolar yatay kayabilir.
1. Profil formu.
2. locale/unit.
3. kaydet.

### Wireframe (şematik, ölçekli değil)
```text
┌──────────── App navigation ────────────┐
│ Profil formu
│ locale/unit
│ kaydet
└───────────────────────────────────┘
```

## Etkileşim sözleşmesi
Güncelle. Başarılı eylem durum değişikliğini görünür kılmalı, geri alınabilir işlemler undo veya güvenli onay kullanmalı. İşlem sürerken tekrar gönderim engellenmeli; ağ isteği iptal edilse bile sunucu idempotency korunmalı.

## Durumlar ve hata tasarımı
Invalid, conflict, saved. Loading, empty, error, ready ve erişim kapalı durumları ayrı render edilmelidir. Hata, hangi alanın neden değişmesi gerektiğini açıklar; ekranı tamamen boşaltmaz. Yetkisiz veriyi hiçbir fallback sızdırmaz.

## Veri ve entegrasyon
user preferences. Veri kaynağı gerçek, sürümlü ve doğrulanmış olmalı; frontend placeholder sonuç üretim sonucu gibi gösterilmez. Client input sunucuda tekrar doğrulanır.

## Responsive, erişilebilirlik ve güvenlik
Oturum + workspace rolü; noindex; optimistic yalnızca geri alınabilir işlemler; işlemlerde idempotency. Mobilde ana eylem erişilebilir, en az 44px hedef alan tercih edilir; 200% zoom ve klavye testi yapılır. Teknik koordinat/ölçü formatı locale'den ayrı tutulur.

## Hareket
Panel 160ms, skeleton statik; toast 5 sn, kritik hata kalıcı; reduced motion.

## Kabul kriterleri
- Locale ve birim tercihleri persist; e-posta ayrı doğrulama.
- Yükleme, boşluk ve en az bir hata durumu test edilir.
- Klavye, 360/768/1440px ve reduced-motion kontrolü; route doğrudan açılır veya doğru HTTP yönlendirmesi yapar.
- UI'da görünen hak/işlem sonucu gerçek servis davranışıyla uyumlu; route'a özgü E2E senaryo yazılır.

## Bağımlılıklar
Ortak tasarım sistemi (`04-tasarim/tasarim-sistemi.md`), erişim modeli (`05-mimari/guvenlik-ve-saas.md`), veri/API sözleşmesi (`05-mimari/veri-ve-api.md`). P0 dışındaki sayfalar özellik bayrağıyla kapalı başlayabilir.
