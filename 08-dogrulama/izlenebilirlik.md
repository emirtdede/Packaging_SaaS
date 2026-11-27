# Gereksinim → tasarım → doğrulama

| Modül | Kaynak yaklaşımı | Önerilen route | Teknik belge | Görev / test |
|---|---|---|---|---|
| Katalog | DCT filtre, PD kod, PAC görsel keşif | /templates, /templates/[category]/[slug] | architecture, veri-ve-api | F05 / T-035 |
| 2D parametrik | DCT demo, PD preview | /editor/demo, /editor/[id] | geometri-ve-parametrik-motor | F03–F06 / T-001–006, T-012 |
| Teknik export | DCT, PD, PAC format | /editor/[id]/export | export-prepress | F08 / T-010–011, T-015–017 |
| Katlama | PD, DCT 3D | /editor/[id]/fold | geometri-ve-parametrik-motor | F11 / T-007–009 |
| Artwork | DCT inside/outside, PD, PAC | /editor/[id]/artwork | render-ve-artwork | F12 / T-007,T-019 |
| Mockup ve render | PAC, DCT, PD | /editor/[id]/mockup, /scene/[id] | render-ve-artwork | F12,F18 / T-029–030 |
| Paylaşım | DCT, PAC | /editor/[id]/share, /share/[token] | guvenlik-ve-saas | F13 / T-031 |
| Nesting | DCT | /editor/[id]/nesting | nesting-ve-maliyet | F14 / T-025–026 |
| Maliyet | DCT | /editor/[id]/cost, /app/production/quotes | nesting-ve-maliyet | F15 / T-027–028 |
| API | DCT, PD, PAC entegrasyon | /developers, /app/developers/keys | veri-ve-api | F16 / T-018,T-024 |
| Auth | DCT ve PD public formlar | /sign-in, /sign-up, /forgot-password | guvenlik-ve-saas | F02 / T-020–021 |
| Billing | Üç fiyat sayfası | /pricing, /checkout, /app/settings/billing | guvenlik-ve-saas | F09 / T-022–024 |
| AI | PAC | /ai/design, /ai/background, /ai/video | render-ve-artwork | F19,F21 / T-039 |
| Admin & lisans | Özgün gereksinim | /admin/templates/[id] | geometry + security | F10 / T-036 |

Her modül rakip içeriklerinden esinlenmiş iş akışına karşılık gelir; rakip özel algoritması veya UI kopyası değil. Sayfa detaylarında test ve bağımlılık bulunur. Testlerin tamamı gelecekte çalıştırılacak, bu paket test sonucu değildir.

## V2 bulgu → görev → test

`../09-v2/bulgu-ve-karar-matrisi.csv` maps V2-01..20 to tasks. `../06-kalite/v2-test-matrisi.csv` maps T-041..063 to tasks. New PG-123..134 route file links in routes.json. V2 tests not run on app.
