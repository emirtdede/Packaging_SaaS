# PD-013 — ECMA önizleme

- Kaynak: https://packdroid.com/tr/preview?template=ECMA+A20.20.03.01
- İnceleme: 26 Kasım 2026; web aracının sunduğu indekslenmiş/kısmen güncel HTML metni ve bağlantılar.
- Durum: **PUBLIC**; PUBLIC herkese açık içeriğin bulunması, canlı UI testinin yapıldığı anlamına gelmez. SHELL yalnızca kabuk; REDIRECT anonim yönlendirme.
- Tür: editor

## İçerik ve kullanıcı amacı
Şablon query ile editör açılışı.

## Gözlemlenebilir bilgi mimarisi
Preview ile aynı ekran ailesi.

## Ekran tasarımı ve davranış sınırı
Editör veya demo akışı. Form değişimi, canvas render, kayıt, export ve erişim kontrolleri gerçek tarayıcı ve gerektiğinde hesapla test edilmeli.
Renk kodları, font dosyaları, gerçek spacing, CSS breakpoint, animasyon eğrisi, klavye davranışı ve piksel koordinatları ölçülmedi. Bunlar tahminle doldurulmadı. Verilen bölüm sırası, erişilebilir metnin sırasına ve bağlantılarına dayanır; görsel yerleşim iddiası değildir.

## Kendi ürünümüze aktarılacak yaklaşım
Kendi editor-shell, parametrik çekirdek ve erişim modelini kur; durumları test et.
