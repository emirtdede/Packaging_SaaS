# Parametrik geometri, model DSL ve fiziksel doğruluk

## Temel model
TemplateDefinition(version, code, standardReference, provenance, parameters, materialRules, variants, parts, capabilities). Parametre tipi decimal/enum/bool, unit, default, min/max, step, dependent constraints. Ölçü modu: internal, crease-to-crease, external. Dönüşüm her modele ve malzeme profiline ait; `outside = inside + 2t` evrensel formül değildir. Karton lif yönü, flute, crease offset, bend allowance, slot, yapıştırma ve tolerans üreticiye göre değişir. Kullanıcı ölçü modunu değiştirince fiziksel yapı korunmalı; aynı sayıları yeni anlamla sessizce kullanma.

GeometryDocument(version, templateVersionId, algorithmVersion, canonicalParams, unit=mm, parts[], warnings[], hash). Part: id, outer contours, holes, layer paths, panel polygons, hinge graph, nominal material, boundingBox, area, cutLength, creaseLength. Path segment line, arc(center/radius/start/sweep), quadratic/cubic (export desteği), closed flag; holes winding explicit. Teknik katman: CUT, CREASE, PERF, HALF_CUT, V_CUT, GLUE, BLEED, SAFE, ANNOTATION, ARTWORK. Her katman capability ve production flag taşır. Face/panel stable ID; internal/external UV orientation; her hinge parent/child, axis, restAngle, targetAngle, fold order. Multi-part modelde assembly relations ayrı.

## Pipeline
1. Normalize units (1 inch = 25.4 mm exact), parse decimal, reject NaN/Infinity, missing/out of bounds, unknown parameter.
2. Resolve template version, material version, variant and dependency graph; cycle/ambiguous symbol reject. DSL whitelist operators +,-,*,/,min,max, condition, safe trig; recursion/iteration bounded; never eval. Validate every derived dimension.
3. Build exact 2D primitives; join and weld within explicit tolerance; preserve arc analytically when supported. Ensure closed cut contour, no unintended self-intersection, no zero-length, no duplicate overlapping cut lines, proper hole containment, valid hinge graph, no nonphysical dimensions.
4. Compute bounding box including extrema (curves); area via robust polygon/analytic integration with holes subtracted; distinguish material footprint vs nominal rectangular footprint; cut length separate from crease.
5. Triangulate valid panels with holes; export preview mesh and fold metadata; original curves authoritative, triangulation approximation with declared error budget.
6. Canonicalize ordering and decimal precision, hash (SHA-256) of model/version/parameters/algorithm/profile; store warnings. Deterministic same input same hash across client/server, tested.

## İlk model stratejisi
M0 bağımsız eğitim amaçlı dikdörtgen prizma şablonu, M1 RSC-benzeri oluklu kutu, M2 ters/düz geçmeli karton ailelerinden bir tanesi, M3 açık tepsi. Standart kod etiketi ancak yetkili standart kaynağı ve uzman incelemesi sonrası. Her modelde kapak ve glue geometrisi, kesim/kırım, slot, grain, internal/external, panel adjacency, export fixture, min/max test. Sonra varyant, otomatik dip, mailer, rigid multi-part, bags. FEFCO/ECMA standardının güncel lisans ve teknik çizim kullanım hakkını bağımsız edin; rakip model geometri veya formülünü kopyalama.

## Basit eğitim fixture (üretime uygunluk iddiası yok)
Dikdörtgen 100×50 mm, dikdörtgen alan 5000 mm², sınır çevresi 300mm, bbox 100×50; iç 10×10 kare delik eklenirse alan 4900mm², cut length 340mm. Birim 100mm ≈ 3.937007874in; 100mm PDF yaklaşık 283.4645669pt. Gerçek kutu modelinde kalınlık, kapak ve slot etkileri uzman tarafından belirlenir; bu örnek fiziksel üretim fixture değildir.

## Katlama
2D part koordinatından panel local transform; stable rest transform; hinge axis parent space; child matrix parent * translate(pivot) * rotate(axis, angle(t)) * translate(-pivot) * rest. Fold graph ağaç/orman; cycle varsa explicit constraint solver veya model reddi. Global pozisyon ve pivot işaretleri test; eş kenarların birleşmesi, normaller, kapak çakışması. Kalınlığı görselleştirmek için offset mesh; gerçek çarpışma ve kalınlık toleransı ayrı. Multi-part rigid için katlanma ve montaj aşaması ayrı keyframe; fiziksel fold animasyonu desteklenmiyorsa açık etiket. Texture 2D panel UV hash'e bağlı; inside/outside ayrı, mirrored yanlış baskı test.

## Ölçü ve validasyon kriterleri
Engineering acceptance: sayısal tolerans hedefleri (örn. export bbox 0.01mm, roundtrip 0.02mm) uzmanla onaylanacak; evrensel tolerans garantisi değil. Self-intersection robust predicates; offset/boolean için güvenilir lisanslı kütüphane seç, epsilon birimine bağlı. Property tests (min/max, random valid params, invariant area nonnegative, same hash, export units), golden vector fixtures independently authored, 3D closure fixtures, gerçek karton numune. Degenerate edge, zero-length, hole touching boundary, crease outside, negative dimension, overflow, unknown version → explicit validation errors. Model publish için fixture ve hak onayı; numune yoksa experimental.

## V2 güncellemesi
V2: `v2-variant-olcum-ve-katalog.md`, `v2-harici-dieline-import.md`. Typed parameter integer/angle/alignment, variant migration, imported origin farklı. Import üretim onayını devralmaz.
