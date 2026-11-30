# Canlı Oyun Atölyesi (TikTok canlı yayın oyunları)

## Depolar
- Kaynak kod: `fehmikalmaoglu-svg/Canli-Game` (gizli görünüyor).
  Yerel: `D:\tiktok\tiktok-oyun-fabrikasi`
- Sürüm dosyaları: `fehmikalmaoglu-svg/Game-Canli` Releases
  (`.exe`, `.exe.blockmap`, `latest.yml`). Uygulama çıkışta kendini günceller.
- Şu anki sürüm: **v1.0.6** (yayında, dosyalar ve `latest.yml` doğrulandı)

## Yapı
- Electron uygulaması: launcher, lisans, yönetim paneli, TikTok köprüsü
  (`kopru.js`, yalnız okur).
- Oyunlar: Halay (Mendil Kimde?), Gelin Konvoyu, Gelin Konvoyu 3B,
  Vur Düzelsin, Piksel Portre (Pro).

## Lisans sistemi (Keygen bırakıldı)
- Cloudflare Worker + D1: `https://coa-lisans.canli-oyun.workers.dev`
  (kod: `lisans-sunucusu/`).
- Anahtar: `COA-XXXXX-XXXXX-XXXXX-XXXXX`. Pro 7/14/30/60/90 gün, tek PC.
- Kapsam: "Bütün Pro oyunlar" ya da tek oyun. Yeni oyunlar kapsama
  kendiliğinden girer.
- Çevrimdışı tolerans 7 gün, 6 saatte bir yenileme. Yönetim paneli
  uygulamanın içinde (belirteç gerekir).
- Eski Keygen lisansları geçersiz; yeni COA anahtarı gerekir.

## Yayın penceresi (1.0.5)
- "Yayına başla": panel ana pencerede kalır, ayrıca sadece sahneyi gösteren
  ikinci pencere açılır (LIVE Studio bunu yakalar).
- İki pencere kare kare eşlenir (`cekirdek/js/55-esle.js`): aynı olaylar,
  aynı rastgele sayılar, aynı panel ayarları.
- Ses yalnız panel penceresinden çıkar; LIVE Studio'da masaüstü/uygulama
  sesi eklenmeli. "Ses yayın penceresinde olsun" fikri ertelendi.

## Piksel Portre (1.0.6)
- En çok puanlının profil resmi büyük çerçevede 32×32 piksel piksel kurulur;
  ilk 6 kişi sağda küçük karolarda.
- Puan = beğeni + jeton (1 jeton = 1 puan). 150 puanda resim tamamlanır
  (`TAM_PUAN`, `JETON_PUAN` → `10-oyun.js`).
- Beğeni sahneye sokmaz: önce yorum/takip/hediye ile girilir, beğeni
  sahnedekine yazılır (çekirdek testlerinin şartı).
- Hediyeler: 1 parlat · 10 piksel yağmuru · 50 altın çerçeve ·
  200 tam resim · 1000 büyük ekran.
- Profil resmi: köprü TikTok resim sunucularından (tiktokcdn / ibyteimg /
  byteimg; https, en çok 90 KB) bir kez indirir, sayfaya data: adresiyle
  yollar. Resim yoksa kimlikten türeyen yedek yüz çizilir.
- Çekirdeğe sadece isteğe bağlı `oyunOlay(o, id, ad, gizli)` kancası eklendi;
  Halay ve Vur Düzelsin görüntüsü piksel piksel aynı kaldı.
- Müzik: `mac` takımı, iki özgün hava (Piksel Dizisi 108, Tuval 116 bpm).
- Testler: çekirdek 156/0, oyun 15/0, iki pencere eşleme geçti, müzik 42/0.

## Commit'ler (hepsi push edildi)
`715139c` lisans sunucusu · `f06ae70` yayın penceresi · `a2aa690` Sürüm 1.0.5 ·
`4777aa1` Piksel Portre · `81aaf34` Sürüm 1.0.6

## TikTok kısıtlaması
- LIVE erişimi 18.11.2026 02:17 – 25.11.2026 02:17 arası askıya alındı:
  "Bütünlük ve özgünlük ihlali". İtiraz sürüyordu, ayrıntı verilmedi.
- Olası kural: "Yapay / manipüle edilmiş etkileşim":
  - Madde 3: otomatik mini oyunlarla etkileşimi manipüle etmek; başka
    anlamlı etkileşim olmadan yorum/hediye/takip adı göstermek.
  - Madde 4: çok az çaba isteyen etkileşim (beğeni için sürekli dokunma).
- Bu uygulamanın sebep olduğu doğrulanmadı. Öneri: oyun tek başına akmasın,
  yayıncı izleyiciyle konuşsun, "beğeni at" çağrısı sürekli tekrarlanmasın.
- Yeni oyun tasarlarken bu kuralları göz önünde tut.

## Bekleyenler / denenmemişler
- Gerçek TikTok yayınında hiçbir oyun denenmedi (profil resimleri dahil).
- Müzik kulakla dinlenmedi (`test/cikti/piksel-portre/muzik-onizleme.wav`).
- İkinci PC cihaz sınırı testi, tek oyun lisansının gerçek sunucuda
  denenmesi, LIVE Studio yakalama testi.
- Sürümden önce tam test (`node araclar/test.js`) gerekir; son koşu
  Konvoy 3B'de yarıda kesildi.
- Kod imzası yok (SmartScreen uyarısı veriyor).

## Proje kuralları
- Geliştirirken sadece değişen/yeni oyunu test et, her seferinde bütün
  oyunları çalıştırma. Tam koşu yalnız sürüm çıkarmadan önce.
