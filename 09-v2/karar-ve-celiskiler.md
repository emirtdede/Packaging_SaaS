# Karar kaydı ve çelişkiler

## Rakip kaynakları arasındaki farklar
- Packdroid [fiyat](https://packdroid.com/pricing) yeni ücretsiz hesapta ilk 5 gün, 4 demo indirmesi tarif ediyor. [Şartlar](https://packdroid.com/terms) aktif aboneliği olmayan hesabın markalı export yapmasını daha genel anlatıyor. Hangi durumun gerçekten uygulanacağı hesap içinden doğrulanmadı; iki metin eşdeğer değil. Bizim sistemde trialEligibility ve planEntitlement ayrı ve tek policy version'a bağlanır; checkout, API ve UI aynı kaynağı kullanır.
- Packdroid [haberleri](https://packdroid.com/news) Ağustos mockup işinin geliştirmede olduğunu söylerken güncel fiyat 2K/4K mockup kotası sunuyor. Eski duyuru güncel capability kanıtı değil; fiyat sayfası mevcut ticari iddia, gerçek render görülmedi.
- Pacdora [fiyat](https://www.pacdora.com/pricing) ekip/izin kavramlarını listelerken [sahne FAQ](https://www.pacdora.com/3d-creator) takım işbirliği olmadığını söyler. Koltuk ve ortak billing gerçek zamanlı co-edit değildir. Sürüm/sayfa bağlamı doğrulanana dek ayrı tut.
- Pacdora AI pazarlama sayfaları ticari kullanım iddiası taşırken fiyat sayfası kullanım lisansını plana göre ayırır. AI görsel lisansı, normal mockup lisansı, kaynak varlık lisansı ve ambalaj üretim hakkı aynı değildir. Kesin yorum için plan ve sözleşme incelemesi gerekli.
- DCT UI kredileri ve API kota mantığı farklı; [API pricing](https://www.diecuttemplates.com/docs/api/api_pricing) aynı konfigürasyonun formatlarını tek kota birimi sayıyor. [UI pricing](https://www.diecuttemplates.com/pricing) indirme bazlı kredi sunuyor. DCT toplam model sayısı aynı sayfada farklı ifadelerle geçebilir; kesin katalog adedi olarak kullanılmaz.

## FoldWorks kararları (öneri)
ADR-V2-01: P0 çekirdeğinde yalnız katalog parametrik geometrisi; harici çizim import P2 ve capability gate. ImportedGeometryDocument boyut parametrizasyonu içermez. Fiziksel QA yoksa preview only.
ADR-V2-02: API/UI ortak canonical parametre + template/material/algorithm version; ayrı entitlement metreleri. Para birimi, kota, render önceliği ve lisans kendi policy kayıtları; ticari fiyat belirlenmedi.
ADR-V2-03: Private-by-default AI ve paylaşım; kamuya açık AI galeri ancak explicit opt-in. Teknik çizim ve müşteri sanat dosyası dış sağlayıcıya onaysız gönderilmez.
ADR-V2-04: Locale fiziksel koordinatı değiştirmez. RTL toolbar akışını değiştirebilir fakat panel UV ve ölçü eksenlerini mirror etmez. TR/EN P0, diğer diller içerik QA sonrası.
ADR-V2-05: Statik family SEO sayfası ayrı sayfa içeriği, tek route component; model ID slug değişiminden bağımsız. Otomatik yüzlerce düşük değerli sayfa açılmaz.
ADR-V2-06: SVG/DXF teknik export resmi üretim iddiası ancak bağımsız CAD ve fiziksel numune sonrası. AI hiçbir zaman mühendislik doğrulamasının yerine geçmez.

## V1 tutarlılık düzeltmeleri
V1 PRD'deki 'ilk üç bağımsız örnek' ile geometri belgesindeki M0-M3 ifadesi: M0 eğitim fixture, M1-M3 üç aday üretim modeli; hak ve QA yoksa yalnız eğitim demo yayınlanır. P0 tamamlanması katalog sayısı değil gate ile ölçülür. V1 122 rota ve 22 görev sayılarını güncel README/INDEX esas alarak oku; tarihsel belgeler sayı değiştirmemiş olabilir. P0/P1/P2/P3, rakip parity değil ürün önceliğidir.
