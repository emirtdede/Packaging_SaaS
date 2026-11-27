# Product Requirements Document — çalışma adı FoldWorks

**Durum:** öneri, marka adı geçici; alan adı ve marka araştırması yapılmadı. Hedef: tarayıcıda ambalaj yapısı → grafik → 3D → üretim dosyası → yerleşim/maliyet → paylaşım. Tek mühendislik modeli; görsel güzellik teknik doğruluğun yerine geçmez. İlk dil TR, EN eş zamanlı altyapı; satış bölgesi, bütçe, ekip ve ticari koşullar karara açık.

## Kullanıcılar ve işler
| Kullanıcı | İhtiyaç | Başarı ölçütü |
|---|---|---|
| Matbaa / kesim operatörü | Ölçekli, temiz, üretim çizgileri ayrılmış dosya | Numune ve CAD karşılaştırması geçer |
| Ambalaj mühendisi | Boyut değişiminde tutarlı yapı, kalınlık, tolerans | Model fixture ve katlama kontrolü |
| Grafik tasarımcı | Artwork'i doğru yüzeye oturtup müşteri onayı | 2D/3D tutarlı, görüntü dışa aktarılabilir |
| E-ticaret markası | Doğru yapı ve etkili ürün görseli | İlk oturumda demo, uygun model ve paylaşım |
| Üretim yöneticisi | Levha optimizasyonu ve maliyet | Kaynak fiyatlarla denetlenebilir teklif |
| Entegratör | Programatik ölçü ve üretim | Sürümlü API, tekrar deneme güvenliği |
| İç katalog yöneticisi | Denetimli yeni model yayınlama | Lisans + bağımsız fixture + review |

## Kapsam ve fazlar
P0: kimlik, katalog, ilk üç bağımsız örnek model, 2D, parametre, export, proje, temel SaaS altyapısı. P1: doğrulanmış 3D katlama, artwork, mockup, paylaşım, nesting/maliyet, API, admin. P2: sahne, ekip, entegrasyon, AI ve QR/barkod. P3: AI video/logo, gelişmiş render ve geniş mockup çeşitleri, kurumsal optimizasyon. Her faz bağımsız teslim ve gerçek kabul testi gerektirir. Binlerce model sayısı başarı ölçütü değildir; her yeni modelin doğruluk ve lisans maliyeti vardır.

## Başarı ve analitik
İlk geçerli geometriye ulaşma süresi, export başarı oranı, doğrulanmış model sayısı, hata/iptal/kota tutarlılığı, katalog aramasından editöre dönüşüm, demo→kayıt, yeniden kullanım. Kişisel artwork, ölçü, müşteri verisi ve prompt'u analitik sistemine göndermeden ölç. Hedefler performans belgesinde öneri olarak belirlenmiştir; gerçek ölçüm yok.

## Kritik farklar
- Tek GeometryDocument; 2D, 3D, nesting ve teknik export ortak doğruluk kaynağı.
- Üretim ve görsel mockup farklı modlar, aynı proje snapshot'ı; görsel sahne için ölçekli CAD sözü yok.
- Sürüm, malzeme ve tolerans açıkça gösterilir; doğrulanmamış modeller için üretime hazır etiketi yasak.
- Anonim deneme; gerçek veri açıkça kaydedilir; kullanıcı girişe zorlanınca taslağı kaybetmez.
- API ve UI aynı doğrulayıcı; haklar yalnız server tarafında.

## Kapsam dışı (ilk sürüm)
Tam CAD serbest çizim, gerçek prepress RIP/ICC sertifikasyonu, her FEFCO/ECMA kodu, tüm endüstri toleransları, gerçek zamanlı çoklu düzenleme, native mobil uygulama, sınırsız 8K render. Gelecek planı; taklit UI ve rakip asset veri tabanı hiçbir fazda kapsamda değil.

## Ürün ilkeleri
Teknik doğruluk, hız, keşfedilebilirlik, veri sahipliği, şeffaf fiyat, geriye uyum. Özellik kapalıysa doğru durum; sahte demo, sahte yorum ve placeholder fiyat yok. P0 dışındaki sayfa açılışları feature flag ile yönetilir. Kullanıcıyla doğrulanacak: marka, hedef ülke, model lisansı, iş modeli, barındırma ve bütçe.

## V2 güncellemesi
V2: ADR-V2-01..06 ve `../09-v2/bulgu-ve-karar-matrisi.csv` ekleri geçerlidir. P2 harici import ve AI yapı önerisi; parametrik resize yok; F22/F23/F24 derinleştirmeleri. P0 M0 eğitim + 3 aday model, yayın gate koşullu.
