# Uçtan uca kullanıcı akışları

## F01 — Keşiften üretim dosyasına
Ana → katalog → filtre/kod → detay → demo/editör → ölçü birimi, ölçü modu, kalınlık → valid geometry → ölçüm/layers → preflight → format → entitlement → export job → dosya. Invalid durumda son valid çizim gösterilebilir ancak STALE etiketi ve export kapalı. Konuk taslağı giriş sonrası açık onayla taşınır.

## F02 — Mockup ve müşteri onayı
Proje → artwork yükle → quarantine/scan → 2D yüz yerleştir → UV kontrol → fold 3D → malzeme/kamera → görüntü export veya revision paylaşımı. Müşterinin linki yalnız seçilen snapshot; canlı düzenleme hakkı yok. Link iptal ve süreli seçenekli. Sonraki revision eski linki otomatik değiştirmez.

## F03 — Üretim teklifi
Geçerli model → levha, grain, kenar payı, boşluk → nesting solver → aday doğrulama → malzeme/hat → adet ve operasyon → maliyet → snapshot teklif. Fiyat eksikse sıfır kabul edilmez; teklif taslak/eksik. Vergi ve kâr ayrı. Numune ve üretici doğrulaması gerekir.

## F04 — Hesap ve satın alma
Sign up → verify → personal workspace → onboarding → plan → checkout provider → imzalı webhook → entitlement → haklar. Ödeme success redirect tek başına hak açmaz. Pending görünüm + refresh, ödeme hata/iptal dönüşü. Downgrade mevcut dosyaları erişim politikasına göre salt-okuma tutar; veri silme otomatik değil.

## F05 — API
Docs → sandbox demo → key create (tek gösterim) → catalogue cursor → schema version → geometry/dimensions → export async → status → signed download. Hatalar: invalid param 422, auth 401, entitlement 403, quota 429 + Retry-After, conflict 409. Idempotency ve cache tenant scope; private asset API'de açık değil.

## F06 — Katalog yayınlama
Draft model → source provenance → param schema → geometry → fixture minimum/maximum/edge → 2D/3D/export QA → lisans → farklı reviewer → immutable publish → thumb/index → deprecate; pinned revision çalışmaya devam. Güvenlik düzeltmesinde kritik model revocation ve kullanıcı bildirimi.

## F07 — Hata/kurtarma
Offline → local draft (asset saklama sınırı) → online → server ETag kontrolü → conflict dialog (yerel kopya, server sürümü, manuel çöz) → yeni revision. Worker eski sonucu at. GPU context loss 2D fallback. Failed export quota reservation iade. İşler limitli ve cancel edilebilir.

## Erişim matrisi
| Aktör | Public | Özel proje | Paylaşılan revision | Fatura | Model yayınlama |
|---|---|---|---|---|---|
| Konuk | R | — | Token R | — | — |
| Viewer | R | R | İzinle | — | — |
| Editor | R | RW | İzinle paylaşım | — | — |
| Owner | R | RW | Yönetim | RW | — |
| Billing admin | R | Rolüne bağlı | Rolüne bağlı | RW | — |
| Catalog reviewer | R | — | — | — | Review |
| Platform admin | R | Varsayılan erişim yok | — | Kısıtlı destek | Yetkiyle |

R/RW yalnız ilgili tenant ve plan kapsamında. RBAC bir rolü tanımlar; entitlement özelliği tanımlar, ikisi ayrı kontrol. Support impersonation varsayılan kapalı; zorunluysa çift onay ve audit.
