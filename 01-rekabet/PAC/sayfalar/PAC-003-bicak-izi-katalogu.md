# PAC-003 — Bıçak izi kataloğu

- Kaynak: https://www.pacdora.com/dielines
- İnceleme: 26 Kasım 2026; web aracının sunduğu indekslenmiş/kısmen güncel HTML metni ve bağlantılar.
- Durum: **PUBLIC**; PUBLIC herkese açık içeriğin bulunması, canlı UI testinin yapıldığı anlamına gelmez. SHELL yalnızca kabuk; REDIRECT anonim yönlendirme.
- Tür: catalog

## İçerik ve kullanıcı amacı
Ölçü/malzeme/kalınlık, AI/PDF/DXF/JPG/PNG olarak ilan edilen çıktılar.

## Gözlemlenebilir bilgi mimarisi
Katalog ve üç adımlı iş akışı.

## Ekran tasarımı ve davranış sınırı
Arama, filtre, kart, durum etiketleri ve sonuç sayfalama/sanal liste. Hover, skeleton, URL filtrelerinin davranışı gözlemlenmedi.
Renk kodları, font dosyaları, gerçek spacing, CSS breakpoint, animasyon eğrisi, klavye davranışı ve piksel koordinatları ölçülmedi. Bunlar tahminle doldurulmadı. Verilen bölüm sırası, erişilebilir metnin sırasına ve bağlantılarına dayanır; görsel yerleşim iddiası değildir.

## Kendi ürünümüze aktarılacak yaklaşım
Kod, geometri ve kullanım amacını aynı arama sisteminde birleştir; filtreleri URL ile paylaşılabilir yap.
