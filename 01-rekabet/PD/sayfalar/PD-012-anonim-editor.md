# PD-012 — Anonim editör

- Kaynak: https://packdroid.com/tr/preview
- İnceleme: 26 Kasım 2026; web aracının sunduğu indekslenmiş/kısmen güncel HTML metni ve bağlantılar.
- Durum: **PUBLIC**; PUBLIC herkese açık içeriğin bulunması, canlı UI testinin yapıldığı anlamına gelmez. SHELL yalnızca kabuk; REDIRECT anonim yönlendirme.
- Tür: editor

## İçerik ve kullanıcı amacı
Model seçimi; iç/kırım/dış ölçü; L/W/D ve karton; 2D/2D+3D/3D; baskı, yardımcılar, sahne, son kutular, kaydet, export.

## Gözlemlenebilir bilgi mimarisi
Üst komutlar, ayar grupları, viewport, sahne ve son kutu alanı; gerçek yerleşim test edilmedi.

## Ekran tasarımı ve davranış sınırı
Editör veya demo akışı. Form değişimi, canvas render, kayıt, export ve erişim kontrolleri gerçek tarayıcı ve gerektiğinde hesapla test edilmeli.
Renk kodları, font dosyaları, gerçek spacing, CSS breakpoint, animasyon eğrisi, klavye davranışı ve piksel koordinatları ölçülmedi. Bunlar tahminle doldurulmadı. Verilen bölüm sırası, erişilebilir metnin sırasına ve bağlantılarına dayanır; görsel yerleşim iddiası değildir.

## Kendi ürünümüze aktarılacak yaklaşım
Kendi editor-shell, parametrik çekirdek ve erişim modelini kur; durumları test et.
