# Fazlar ve bağımlılık haritası

Süre tahmini verilmedi; ekip ve doğrulama imkanları bilinmiyor. Öncelik doğruluk, sonra genişlik.

- **F00 Repo ve CI temeli** (P0) ← başlangıç; G0
- **F01 Tasarım sistemi + public shell** (P0) ← F00; G0
- **F02 Kimlik ve tenant** (P0) ← F00; G0
- **F03 Geometri sözleşmeleri** (P0) ← F00; G1
- **F04 İlk bağımsız model ve QA** (P0) ← F03; G1
- **F05 Katalog & arama** (P0) ← F01, F04; G0
- **F06 2D editör vertical slice** (P0) ← F02, F04, F05; G1
- **F07 Projeler ve revision** (P0) ← F02, F06; G1
- **F08 Teknik export** (P0) ← F07; G2
- **F09 SaaS billing ve haklar** (P0) ← F02, F08; G3
- **F10 Katalog admin ve yayın** (P1) ← F04, F02; G2
- **F11 3D fold motoru** (P1) ← F06, F07; G4
- **F12 Artwork ve mockup** (P1) ← F11; G4
- **F13 Paylaşım ve müşteri onayı** (P1) ← F12, F09; G3
- **F14 Nesting** (P1) ← F08; G2
- **F15 Üretim maliyeti** (P1) ← F14; G2
- **F16 Developer API** (P1) ← F08, F09; G3
- **F17 Hardening ve beta** (P1) ← F10, F12, F13, F15, F16; G5
- **F18 Sahne ve ileri render** (P2) ← F12, F17; G4
- **F19 AI ve araçlar** (P2) ← F12, F09, F17; G3
- **F20 Ekip, entegrasyon, embed** (P2) ← F13, F16, F17; G3
- **F21 Genişletme** (P3) ← F18, F19, F20; G5

## Release sequence
P0 çalışan 2D vertical slice, P1 üretim ve görsel doğrulama, P2 ileri araçlar, P3 ölçek. P0 sonunda bile gerçek model sample QA geçmeden ücretli üretim vaadi yok. Tüm P1/P2/P3 sayfaları feature flag ve capability registry ile gerçek erişime bağlanır.

## V2 güncellemesi
V2: F22–F27 in `backlog.json`; see `v2-yurutme.md` for ordering; F00 remains first.
