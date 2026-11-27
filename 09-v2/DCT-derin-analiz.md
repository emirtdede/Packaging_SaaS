# Die Cut Templates — ileri özellikler

## Gözlem (public belgeler)
- [API navigasyonu](https://www.diecuttemplates.com/docs) kaynak işlemleri ile response nesnelerini ayırıyor. V2 ayrı alt sayfa dokümanları ekledi. Kullanıcıya SDK kodunu göstermeden önce model keşfi ve parametre şeması. [Auth](https://www.diecuttemplates.com/docs/api/authentication): bearer ve version header; sandbox anahtar paylaşımı açıklanıyor. Biz farklı ortam için ayrı anahtar öneriyoruz.
- [Model schema](https://www.diecuttemplates.com/docs/api/resources/dieline-templates) üst/alt ayrı kapak, toz kapağı, tuck, yapıştırma, askı, seçenek ilişkileri; uzunluk, integer, açı, boolean, hizalama; dependent çocuklar. Yaklaşık ECMA/FEFCO eşleşmesi ayrı işaretlenir. Aynı modelin varyant seçiminde başka template ID'ye geçiş bulunur.
- [Fiyat](https://www.diecuttemplates.com/pricing) çizim üstünde iki nokta mesafesi ve yay yarıçapı ölçümünü ve kaydedilen kullanıcı ölçüsünü tanıtıyor. UI ve API metrelerini birleştirme; kredi süresi 48 saat diye ilan edilen UI seçeneği, bizim politika değil.
- [Nesting walkthrough](https://www.diecuttemplates.com/help/nesting/how-nesting-and-imposition-works): solver/manuel adet, dönüş, verim, çıktı ve teklif. [Efficiencies](https://www.diecuttemplates.com/docs/api/resources/nesting-template-efficiencies) aday düzen ölçütlerini ayrı işlemde sunar. [Nestings](https://www.diecuttemplates.com/docs/api/resources/nestings) manuel X/Y çiftini birlikte bekler.
- [Mockup](https://www.diecuttemplates.com/help/three-d/create-render-and-share-a-3d-mockup): iç/dış artwork, substrate, sahne ve export, geri alınabilir link. [Mockup API](https://www.diecuttemplates.com/docs/api/resources/3d-mockups) parça malzeme override. Hosted link özel dosya erişimini güvenceye almalı.

## Önerilen editor yoğunluk haritası
Model seçenekleri → parametre grubu → gelişmiş seçenekler → teknik drawing → measure/snap → çıktı veya 3D veya nesting. Tek panelde tüm seçenekler varsayılan açık değil. Ölçü ve teknik tolerans tooltip'i ayrı, çizim üstü selection focus. Nesting aday karşılaştırması ve maliyet profili aynı snapshot'tan beslenir. Kullanıcı ölçü birimini değiştirirken geometriyi değiştirme. API referansında her endpoint için request/response, hata, example, scope ve quota note; canlı token input'u saklanmaz.

## Doğrulama sınırı
API anahtarı alınmadı; gerçek dosya yanıtı, form, animasyon ve CSS ölçülmedi. Dokümanlar gerçek algoritmayı veya lisans hakkını kanıtlamaz.
