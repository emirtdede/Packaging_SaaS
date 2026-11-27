# PG-130 — Sektör kullanım sayfası

Route `/industries/[slug]` · P2 · public · V2 öneri

## Amaç
Ürün sektörüne uygun yapı adaylarını göster.

## Sayfa düzeni / bileşenler
Industry use cases; constraints caveat; curated models; guide; related tools.

## Kullanıcı eylemleri
Select use case, filter, template detail. Eylem sırasında pending/disabled ve gerçek hata durumları; kullanıcı veri kaybı olmadan geri gidebilir. Başarılı durum server revision ile doğrulanır.

## Durumlar ve responsive
No matching model, locale fallback. 1440px ana görünüm; 768px altı inspector drawer veya tab; klavye erişimi, focus restore, reduced motion. Mobil canvas desteklenemiyorsa açık viewer-only durum. `04-tasarim/v2-editor-motion-ve-ux.md` ortak motion kuralları.

## Veri / API / güvenlik
industry registry, capability, content version. Auth olan sayfalarda tenant/role her istekte server; public sayfalarda yalnız published content. Validasyon ve output capability API ile aynı; no secret in URL.

## Kabul kriterleri
No compliance claims or auto SEO thin pages; hidden models excluded. Testler `06-kalite/v2-test-matrisi.csv`; ilgili F22–F27 görevi. Ürün kodu henüz yazılmadı.
