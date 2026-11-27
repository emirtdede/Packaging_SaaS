# PD-016 — Parola sıfırlama isteği

- Kaynak: https://packdroid.com/tr/forgot-password
- İnceleme: 26 Kasım 2026; web aracının sunduğu indekslenmiş/kısmen güncel HTML metni ve bağlantılar.
- Durum: **PUBLIC**; PUBLIC herkese açık içeriğin bulunması, canlı UI testinin yapıldığı anlamına gelmez. SHELL yalnızca kabuk; REDIRECT anonim yönlendirme.
- Tür: auth

## İçerik ve kullanıcı amacı
Parola sıfırlama başlangıcı.

## Gözlemlenebilir bilgi mimarisi
Form düzeni; gönderim denenmedi.

## Ekran tasarımı ve davranış sınırı
Giriş/kayıt/reset formları veya giriş yönlendirmesi. Başarı, hata, OAuth, doğrulama ve oturum davranışı test edilmedi.
Renk kodları, font dosyaları, gerçek spacing, CSS breakpoint, animasyon eğrisi, klavye davranışı ve piksel koordinatları ölçülmedi. Bunlar tahminle doldurulmadı. Verilen bölüm sırası, erişilebilir metnin sırasına ve bağlantılarına dayanır; görsel yerleşim iddiası değildir.

## Kendi ürünümüze aktarılacak yaklaşım
Güvenli ve erişilebilir auth akışı; anonim taslağın güvenli aktarımı.
