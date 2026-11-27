# Ürün ve özellik matrisi

Durumlar: **E** = halka açık ürün metninde açıkça belirtilmiş; **?** = doğrulanmadı (yok anlamına gelmez). Fiyatlar yalnızca gözlem, ticari karar değil. Kaynaklar: [DCT ana](https://www.diecuttemplates.com/tr), [DCT fiyat](https://www.diecuttemplates.com/pricing), [DCT mockup](https://www.diecuttemplates.com/3d-mockups), [DCT nesting](https://www.diecuttemplates.com/nesting-imposition), [PD ana](https://packdroid.com/tr), [PD preview](https://packdroid.com/tr/preview), [PD API](https://packdroid.com/tr/developers), [PD fiyat](https://packdroid.com/tr/pricing), [PAC ana](https://www.pacdora.com/), [PAC fiyat](https://www.pacdora.com/pricing), [PAC mockups](https://www.pacdora.com/mockups), [PAC dielines](https://www.pacdora.com/dielines).

| Yetenek | DCT | PD | PAC | Kendi hedefimiz |
|---|---|---|---|---|
| Parametrik L/W/H + kalınlık | E | E | E | P0 |
| Standart kodu/katalog | E | E | E (standart referans düzeyi belirsiz) | P0 |
| Model varyasyonu ve gelişmiş kapak seçenekleri | E | E (model özgü) | ? | P1 |
| İç/kırım/dış ölçü modu | ? | E | ? | P0 |
| Ölçü birimi ve teknik çizim | E | E | E | P0 |
| SVG | E | E | ? | P0 |
| DXF, PDF | E | E | E | P0 |
| AI native export | ? | ? | E (format iddiası) | P2, lisans/format doğrulaması |
| 2D + 3D katlama | E (3D), animasyon E | E | E (3D mockup) | P1 |
| Artwork / doku | E | E | E | P1 |
| Sahne ve arka plan | E | E | E | P1 |
| 2K/4K render | E | E | E | P1 |
| 8K ve video | E | video E, 8K ? | E, plan/format koşullu | P2 |
| GLB/OBJ | E | 3D dosyaları mevcut değil olarak belirtiliyor | ? | P2 |
| Paylaşım/embed | E paylaşım | ? | E | P1 |
| Nesting/rotasyon/levha | E | ? | ? | P1 |
| Üretim maliyeti | E | ? | ? | P1 |
| Parça ölçüsü/alan API | E | ? | ? | P1 |
| Üretim API | E | E | API iş ortaklığı E, kapsam ? | P1 |
| Illustrator eklentisi | E | ? | E | P2 |
| AI arka plan/tasarım | ? | ? | E | P2 |
| AI video/logo | ? | ? | E (plan tablosu) | P3 |
| QR/barkod | ? | ? | E (araç bağlantıları) | P2 |
| Proje kayıt | ? | E (preview CTA) | E (plan tablosu) | P0 |
| Lisans/white label | E | marka kaldırma E | E | P1 |
| Çok kullanıcılı plan | E | ? | E | P2 |

## Konumlandırma
DCT: üretim, yerleştirme, maliyet ve çok sayıda varyasyon; yoğun teknik katalog. PD: aynı parametrik yapıyla 2D ve katlama, model kodu, anlaşılır iş akışı; erken prototip için iyi örnek. PAC: geniş görsel varlık ailesi, çıktı seçenekleri, sahne ve AI; üretim doğruluğu konusunda her model ayrıca doğrulanmalı. Model adetleri aynı ölçüt değildir: DCT varyasyonları, PD yapısal modelleri ve PAC mockupları birbirleriyle doğrudan kıyaslanamaz.

## Fiyat snapshot
DCT: Starter 29.90, Business 59.90, Business Plus 99.90 USD/ay; yıllık indirim, tek kredi 9.90 USD (48 saat). PD: Free 0, Bench 9, Workshop 12, Line 20 USD/ay; 45/90/sınırsız indirme ve plan bazlı 3D/mockup hakları. PAC: Free/Lite/Pro/Business; sayfa metnindeki fiyat placeholder'ları nedeniyle ücret teyit edilmedi. Pazarlama sayfalarındaki katalog adetleri farklı indeks tarihlerinde değişmektedir; hiçbiri kendi ürünümüz için vaat değildir.

## Tasarım ve hareket
DCT: teknik metadata, kategori ve özellik odaklı; demo ölçü girdileri, video ve nesting rotasyon anlatımı. PD: model seçimi, 2D/3D geçiş, katlama, sahne ve editör turu; açık tema sürüm notu. PAC: görsel model seçimi, üç adım anlatımı, materyal/ışık ve 3D sunum. Bunlar içerik/işlev düzeyinde; tam CSS ve animasyon ölçümü yok. Kendi tasarım sistemimiz özgün olarak tanımlandı.

## V2 güncellemesi
V2: `../09-v2/DCT-derin-analiz.md`, `PD-derin-analiz.md`, `PAC-derin-analiz.md` and finding register supersede broad V1 capability claims.
