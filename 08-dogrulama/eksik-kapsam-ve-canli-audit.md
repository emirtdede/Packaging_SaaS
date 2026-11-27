# Araştırma kapsamı, açık noktalar ve canlı tarayıcı kontrol planı

## Doğrudan doğrulanamayanlar
- Üç XML sitemap ve robots.txt web aracında alınamadı; Pacdora sitemap 403. Container internet DNS erişimi yok; normal tarayıcıyla DOM/CSS/computed style veya DevTools network incelemesi yapılmadı. Başlık/HTML linkleri ve public ürün belgeleri esas alındı. Gerçek piksel, font, renk, animasyon, hover, breakpoint ve canvas davranışı ölçülmedi.
- Login/signup form içerikleri DCT ve Packdroid için görüldü. Hesap açılmadı, e-posta doğrulanmadı, OAuth, ödeme, reset gönderimi, gerçek export ve 3D canvas çalıştırılmadı. Packdroid profil redirect ve DCT 3D redirect görüldü. Pacdora kimlik popup/SPA rotaları ve kişisel workspace URL'leri doğrulanmadı; privacy policy Google auth kullanımından bahsediyor, giriş akışının test edildiğini göstermez.
- Katalog model alt sayfaları, varyasyon kombinasyonları, pagination, locale kopyaları, tüm blog/SEO kaynakları ve public olmayan admin/hesap rotaları tam envanter değildir. Pacdora araç dizininde yüzlerce konu linki var; hepsi takip edilmedi. Sayfaların bir kısmı eski arama indekslerinden döndü; sayaçlar ve fiyatlar farklı olabilir. `url-envanteri.csv` örnek ve keşfedilmiş rotaları listeler; toplam site sayısı olarak kullanma.
- Rakip backend, API credentials, algoritmalar, hosting, DB, özel source code, gerçek model geometrileri ve lisans hakları bilinmiyor. Bunlar taklit edilmedi. Rakip ürün iddiaları doğrudan çalıştırılmış test değil.

## Manuel audit matrisi (yetkili erişim ile)
Her URL için kayıt: audit ID, site, URL, redirect chain, HTTP status, locale, device/viewport, date, logged in role/plan, screenshot reference (private evidence), page type, observed components, actions and result, animation measurement, exact computed colors/font/spacing, network request category (no secret), accessibility, error, open question. Erişilmeyen sayfaya UNKNOWN ver. Kamuya açık URL keşfi için navigasyon, sitemap/robots erişilebilirliği ve arama; terms/rate limit saygısı. Hiçbir bot challenge/paywall veya auth kontrolü aşılmaz. Rakip ekran görüntüleri sadece analiz referansı ve izinli kullanım, kendi ürün asset'i değil.

| Öncelik | Akış | Kontrol |
|---|---|---|
| A1 | Her ana sayfa, katalog, detay | 360/768/1440; menu, filter, hover, responsive, keyboard, scroll |
| A2 | DCT demo/3D/nesting/cost | valid/invalid ölçü, tab, unit, preview, export gate, demo limits |
| A3 | PD preview | inner/crease/outer, mm/cm/in, 2D/3D, material, artwork, fold video, scene, onboarding |
| A4 | PAC mockup/dieline/AI | model selection, 2D/3D, artwork, light/camera, render, share, AI, errors |
| A5 | Auth | sign-up only if authorized; email verification, logout, forgot, OAuth, reset (own test account) |
| A6 | Billing | public plan compare; sandbox/authorized trial only; cancellation terms, rights, quota, no real payment without approval |
| A7 | Account | project, history, assets, download, profile, API key, team; record route only if observed |
| A8 | Export | authorized files only; measure actual output in CAD; report expected vs actual, no distribution |
| A9 | URL | public link graph, sitemap when accessible, canonical, hreflang, 404; dedupe aliases, instance versus family |
| A10 | Motion | use browser performance recorder for UI transitions; reduced-motion and focus; computed style, not guess |

## Kendi projemiz için kararlar / bloklar
Marka/ülke/bütçe/ödeme sağlayıcı seçilmedi. Next.js+TS öneri; kesin bağımlılık versiyonları ve Antigravity/Gemini model adı doğrulanmadı. Hukuk ve FEFCO/ECMA lisans/standart kaynağı, bağımsız mühendislik doğrulaması, gerçek karton numunesi, gerçek CAD import, load test, ödeme sandbox ve erişilebilirlik testleri gerekiyor. Kullanıcı onayı olmadan hesap/ödeme/ücretli API ve prod deploy yapılmaz. Docs ve wireframes öneridir, çalışan site değildir.

## V2 güncellemesi
V2: public docs and release notes deepening; no browser-based DOM or paid/login test; Pacdora plugin docs 400. New import and policy matrix tests are planned. See `../09-v2/karar-ve-celiskiler.md` for contradictions.
