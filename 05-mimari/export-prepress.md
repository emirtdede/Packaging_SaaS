# Export ve baskı öncesi sözleşmesi

SVG: viewBox canonical mm, width/height `mm`, layer groups semantic IDs, optional legend/annotation, no scripts/external href, transforms resolved, curves maintained. DXF: seçilen version ve $INSUNITS, model space 1:1, separate layer names, LINE/ARC/POLYLINE; unsupported spline flatten with declared tolerance; parser roundtrip. PDF: physical page size, mm→pt 72/25.4, vector path, no accidental fit-to-page; page boxes for bleed/trim as applicable, production layer/spot handling verified with actual press workflow. PDF layers not guaranteed before validation. Çok parçalı output PDF pages, SVG ZIP veya selected combined layout, DXF ZIP; manifest names safe. JPG/PNG/MP4/GLB are visual exports, never CAD authority. Native AI format P2 decision: do not rename PDF as .ai; documented compatibility export acceptable.

## Export dialog
Format, part/all, unit (actual physical), technical layer selection, dimension/legend switch, bleed/safe included/excluded, artwork print layer, warning panel, revision hash, access rights, cost/credit, download. Cut must never be silently removed for production preset. Read-only geometry export separate from preview watermark. Watermark must not contaminate production path; free demo clearly marked as demo or separated overlay.

## Preflight checks
- Model version active or pinned, profile valid; no unsupported geometry, missing assets, open contour, duplicate cut, out-of-sheet, impossible folds. Distinguish errors vs warnings.
- Physical page and units, cut and crease separation, line type mapping, annotations excluded by default on production preset; bleed/safe from profile, dieline artwork not flattened into technical layer.
- Raster DPI effective at printed size; artwork clipping; missing fonts; image orientation; transparency/color profile; export limitations (RGB vs real CMYK/spot). Color fidelity not claimed without ICC/RIP tests.
- Multi-part count, unique names, metadata, checksum. Archive zip-slip safe paths and file limits.
- Import into at least two independent target CAD/graphics tools and measure; cut on actual stock, fold and inspect. Do not imply FEFCO/ECMA certification.

## Job API
Idempotency key + revision hash + format/options canonical hash; reservation before dispatch; worker verification after serialization; if fail or canceled release reservation; success consumes once. Signed artifact URL private, short TTL; reauthorize each new URL. Retention policy and user deletion. Export manifest: template/version, profile, original unit, physical bbox, warnings, geometry hash, generator version, output SHA256, createdAt, rights.
