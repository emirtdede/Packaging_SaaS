# Editor UI, onboarding ve motion — özgün V2 önerileri

Rakip motion ölçümü değil. Packdroid 29 Ekim 2026 haberindeki 5 durak ve spotlight açıklaması ilham kaynağı. Hedef: editor profesyonel, tutorial isteğe bağlı, native tool hissi.

## Desktop düzen
1440×900 öneri: topbar 56px (project, save state, undo/redo, theme, help, export), tool rail 48px, param inspector 304px, workspace flex, sağ preview/properties 336px (collapse), status 28px. 1024px altında çift panel yerine tab; 768 altı viewer/parameter drawer, zorunlu desktop gerektiren işlemler açık uyarı. Panel drag resize 240–480px, double click reset; persist by workspace/device class. Canvas fit/zoom, viewport resize preserves center. Drawing contrast semantic CUT/CREASE distinct color + dash + label, high-contrast theme. Light default proposal, dark setting persists; no flicker before hydration. Theme affects UI only, materials unchanged.

## Tour 5 stops
1. Model seç: spotlight card opens demo, no account gate.
2. Boyut: focus first dimension; Enter commits valid preview; invalid state shows clear issue.
3. Katla: sample scrub control and original mini carton folds 0→30→65→90→100% across tour steps (visual only, not engineering timeline).
4. Malzeme/grafik: surface swatch and inside/outside explanation; no upload demanded.
5. Export: choose demo-supported format, explain permission and snapshot. Finish persists completion per tourVersion; replay from Help. Skip anytime, keyboard Esc, next/back, focus management and restore to trigger. Spotlight not trap unrelated canvas unless modal; clear accessible dialog label. Tour skips unavailable capability and shows reason. Progress saved locally until sign-in migration; no secret.

## Motion tokens (our design)
Micro hover 90–120ms, toggles 120–160ms, drawer 180–220ms, dialog 160ms, route crossfade max 120ms, tour illustration 300–450ms. Ease-out for entering, ease-in for exit; transform/opacity only; avoid layout thrash. Reduced motion 0ms except functional progress indicator, no auto rotating preview. Keep canvas RAF only on interaction/animation; visibilitychange pause. 2D updates debounce 100–180ms if necessary, request generation IDs; no animation of invalid geometry. Motion never delays button or focus. Render progress based on actual stages; no fabricated percentage. Screen reader status after commit, not every pointer event.

## Import wizard layout
Header stepper, left source/mapping/validation list, central 2D drawing with error highlights, right context inspector. Unit screen shows actual reference length and editable confirmation. Mapping rows show swatch/layer, count, role select, hover highlights. Topology review issue severity and repair preview; changes require explicit commit. Fold screen side-by-side 2D and 3D, root face selection, hinge direction/angle, timeline, collision alert. Final preview-only badge and save; export only per verified capability.

## QA
Keyboard complete tour and import; reduced motion; light/dark; screen reader landmark labels; 360/768/1440; 200% zoom; RTL UI not physical drawing mirror; context loss restore snapshot; panel resize and touch; no scroll trap; CPU idle after 3D preview; animation performance benchmark on real device. All design values proposed, not scraped CSS.
