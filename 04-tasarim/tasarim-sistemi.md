# Özgün tasarım sistemi — Precision Studio

Bu, rakip sitelerin renk/font kopyası değildir. Teknik CAD netliği + modern yaratıcı stüdyo. WCAG 2.2 AA hedefi; tüm kombinasyonlar kontrast testi gerektirir. Çalışma adı ve tokenlar değişebilir.

## Görsel dil
Pazarlama: sıcak beyaz, koyu kömür metin, geniş alan, teknik diyagram ve özgün ürün render. Editör: düşük görsel gürültü, açık ve opsiyonel koyu tema; çizgi ve panel öncelikli. Katalog: teknik model görseli + 3D görsel arasında açık etiket; gereksiz gölge ve gradient yok. Başlık kısa, alt metin net, tek bir dominant CTA. Sayfa başına bir H1. Marka işaretleri, fotoğraflar, örnek kutu artwork ve ikonlar özgün/lisanslı olmalı.

| Token | Light | Dark |
|---|---|---|
| background | #F7F8FA | #11151C |
| surface | #FFFFFF | #1B222C |
| surface-subtle | #EEF1F5 | #252E3A |
| text | #17202A | #EDF2F7 |
| muted | #526171 | #A8B4C2 |
| border | #D6DDE5 | #3B4654 |
| primary | #145B55 | #70D6BD |
| on-primary | #FFFFFF | #10211D |
| danger | #B42318 | #FFB4AB |
| warning | #8A4D00 | #FFD18B |
| focus | #2563EB | #93C5FD |

Teknik çizgi semantik katmanı: cut #B42318 solid; crease #1456B8 dashed; perforation #8557A8 dash-dot; glue #536774 hatch; bleed #12805C dashed; safe #718096 dotted. Bunlar preview renkleri, matbaa spot renk/katman gereksinimi profile göre; kesim kırmızı zorunlu evrensel standart gibi sunulmaz. Çizgiler renk dışında pattern, legend ve metinle ayrılır. Export fiziksel ölçüleri UI line width ile değişmez.

## Tipografi ve grid
System UI veya lisanslı, kendi host edilen sans; teknik değerler tabular-nums, code mono. H1 48/52 desktop, 32/38 mobile; H2 32/40; H3 22/28; body 16/24; UI 14/20; caption 12/16. 4px spacing sistemi: 4,8,12,16,20,24,32,40,48,64,80,96. Radius 6 input, 10 card, 14 dialog. 12 kolon, max 1280px, 24px gutters desktop, 16px mobile. Breakpoints 480/768/1024/1280/1536. Navigation 64–72px; editor 56px. Buton 40–44px, minimum hedef 24px WCAG koşulları ve tercihen 44px; hit target görselden büyük olabilir.

## Bileşen sözlüğü
- Button: primary/secondary/ghost/danger, icon+label, loading, disabled reason; pending double submit yok.
- NumberField: unit suffix, min/max, step, decimal locale parsing, invalid message, committed value; typing sırasında caret sıçramasın. Model schema değişince reset onayı.
- ComboBox/Search: klavye, aria-activedescendant, debounced 150–250ms, stale request discard, URL sync.
- TemplateCard: image/SVG, code, name, material, capabilities, validation badge, favorite. Sadece lisanslı thumbnail, 4:3 ratio, hover önizleme isteğe bağlı.
- Tabs: 2D/Fold/Artwork/Mockup/Nesting/Cost; gerçek route veya state; roving tabindex ve aria-selected.
- CanvasToolbar: pan, select, zoom, fit, measure, grid, layers; tooltip + shortcut; toggle state. Teknik grid 1/5/10mm adaptif.
- Inspector: collapse, section persistence, inline validation; sağ panel resize 240–400px. Sol panel 260–380px. Min viewport 360px.
- Modal: focus trap, Esc (kritik işlemde koruma), scroll lock, restore focus; destructive confirmation explicit.
- Toast: noncritical live region; kritik hata inline; screen-reader tekrarı önlenir. Upload/JobProgress gerçek aşamalar, yüzde bilinmiyorsa indeterminate.
- DataTable: sort, cursor pagination, bulk selection, column label; mobil kart veya horizontal scroll; permission on row actions.
- EmptyState: gerçek boşluk, birincil eylem, filtre temizleme; error ile karıştırılmaz.

## Animasyon ve efekt sözleşmesi
120ms input/toggle, 160ms hover/menu, 180–220ms drawer/modal; easing cubic-bezier(.2,.8,.2,1); exit 120ms. Hero demo ancak görünürken rAF; page transition zorunlu değil. Folding fiziksel modelden; slider t∈[0,1], zaman tabanlı 3–5s preview, kullanıcı pause/scrub/step, reduced-motion varsayılan durak. Camera orbit damping 0.08 örnek başlangıç; drag sürekli ve FPS adaptif. Transform/opacity ile UI motion; layout thrash yok, parallax zorunlu değil, scroll-jacking yok. Skeleton statik veya düşük hareket; kullanıcı tercihi reduced-motion tüm autoplay'i kapatır. Ölçü değişiminde çizgiyi tween etmek yerine yeni doğrulanmış geometriyi atomik değiştir; teknik ara görüntü yanlış ölçü üretmesin.

## Accessibility ve responsive
WCAG AA contrast, focus 2px outline, keyboard route, label ve error id, canvas için metinsel ölçü/katman özeti; 3D'de keyboard orbit ve 2D eşdeğer. Dialog focus return. EN/TR glossary: dieline=bıçak izi, crease=kırım, bleed=taşma, grain=lif/oluk yönü, nesting=yerleştirme. URL locale prefix yapılandırılabilir; teknik sayı serialize locale-independent. RTL gelecek tasarım; TR uzun etiket test. Mobilde 3D ağır işleri kapatma kararı feature-specific, masaüstüye yönlendirme; tüm hesap, katalog ve paylaşım mobil çalışır.

## V2 güncellemesi
V2: `v2-editor-motion-ve-ux.md` motion, tour, measurements, import wizard, RTL; all pixel timings proposals.
