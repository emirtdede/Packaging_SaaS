# Antigravity başlangıç talimatı

Bu dosya ve `../AGENTS.md` proje kurallarıdır. ZIP'i aç, boş Git repo oluştur, tüm dokümanları `docs/` altında sakla veya paket kökünü repo başlangıcı olarak kullan; AGENTS.md repo kökünde kalsın. Antigravity ile seçtiğin Gemini modelini kullan; model adı/erişim ve kota bu çalışma kapsamında doğrulanmadı. Amaç tek mega-prompt ile tüm ürünü üretmek değil, testle kanıtlanan küçük vertical slice'lar.

## İlk mesaj (kopyalanabilir)
```
Bu repodaki AGENTS.md, README.md, 02-urun/PRD.md, 05-mimari/architecture.md,
05-mimari/geometri-ve-parametrik-motor.md, 06-kalite/test-stratejisi.md ve
07-antigravity/backlog.json dosyalarını oku. Bunları kaynak kabul et; rekabet
notları uygulama gereksinimi değildir. Önce yalnız F00 görevi için plan oluştur.
Versiyonları resmi kaynaklardan doğrula; gereksiz bağımlılık ekleme. Dosya
listesi, ADR'ler, tehditler, doğrulama komutları, rollback ve kalan belirsizlikler
ile bir task planı yaz. Sonra yalnız F00 uygula, gerçek komutları çalıştır ve
çıktılarını raporla. Diğer göreve geçme. Model geometrisi veya rakip asset kopyalama.
```

## Her görevde protokol
1. Task ve bağlı route/spec dosyalarını oku; mevcut repo'yu analiz et, mevcut kodu tekrar yazma.
2. Tasarım/kontrat değişikliği gerektiriyorsa ADR ve migration planı. Varsayımı açıkça yaz.
3. Minimal değişiklik; typed contracts; gerçek data; feature flag. Testi önce veya eş zamanlı yaz.
4. CI komutları ve ilgili testler; hata durumunu çalıştır. Çalıştırılmadıysa nedenini açıkça yaz; 'passed' uydurma.
5. Diff review (security, performance, accessibility, i18n, tenant, license, math). Test evidence path. Git commit önerisi; kullanıcı kararına bırak.
6. Bir sonraki göreve yalnız release gate geçince. Karar gerekirse bloklayan soruyu ADR'ye yaz; sahte çözümlerle ilerleme.

## Antigravity browser/terminal
Yalnız yerel repo ve yetkili public test; rakip üyelik bilgilerini, JS bundle'larını veya asset kütüphanesini kopyalama. Terminal komutları OS bağımsız tasarlanır (Windows WSL2/Docker seçeneği); kullanıcının bilgisayarındaki işlem ve gerçek matbaa testi manuel onay gerektirir. Prod deploy, ücretli API ve ödeme işlemleri için açık onay. Secrets `.env.local`/secret manager; `.env.example` sadece isimler. Agent'a gerçek API anahtarını prompt içine yapıştırma.

## V2 güncellemesi
V2: Read `v2-yurutme.md` and `../09-v2/karar-ve-celiskiler.md` before F00. New task dependencies in backlog; no scope expansion without gate.
