# Kargola (izometrik 3D depo ve kargo yönetim oyunu)

## Temel bilgiler
- Godot 4.7.2, GDScript. Yerel: `D:\e-ticaret`
- Depo: `fehmikalmaoglu-svg/kargola` (gizli), dal `main`.
- Testler: `godot --headless --path . --script res://tests/test_runner.gd` (99 test geçiyor).
- Şu anki sürüm: **v0.3.0** (GitHub Release, ön sürüm, kurulum 52,6 MB).
  Sürüm geçmişi: v0.1.0 ilk erken erişim; v0.2.0 grafik paketi (gök ışığı, SSIL, malzemeler,
  gölge mesafesi), Şimşek Ekspres, exe simgesi, ayrı geliştirme kayıt klasörü;
  v0.3.0 oyuncu profili (erkek/kadın, depo adı), öğretici, yeni logo/simge, akşam ışığı düzeltmesi.
  Depo gizli olduğu için sadece erişimi olanlar indirebilir.

## Görsel ve varlıklar
- Kenney CC0 paketleri (Factory, Car, Furniture); kendi karakter modelimiz korundu.
- Modern raf kartları; toplanacak ürün sadece raf kartında sarı işaretle.
- Tabela/etiket yazıları sığacak şekilde küçülür; okunaklı kargo etiketi
  (alıcı, şehir, firma, barkod).
- Paketleme: ürünler kutuya ızgara düzeninde, işçi masanın kamera tarafında.
- Işık: sis kapalı, AgX ton eşleme, gökten gelen ortam ışığı ve yansıma (ProceduralSky, gün ışığıyla
  renk değiştirir, arka plan düz renk), SSIL (Dengeli düşük / HD orta), kameraya göre değişen gölge
  mesafesi (22–75 m), renge göre malzeme (metal parlak, karton/kauçuk mat; `Props.SURFACES`).
  Maliyet ~+0,6 ms/kare. Zemine ışık düşüren spot lambalar,
  akşam ve alacakaranlık var. Güneş her karede biraz döner (gölgeler akıcı).
  Akşam iç mekân boğuklaşmaz: ortam ışığı ~0,26'da kalır, akşam gökün payı 0,65→0,3 düşer
  (sıcak lamba tonu ağır basar). Kontrol: `tools/daylight_shots.gd` (HD, 10:00–19:00 görüntüleri).
- Toplayıcı robot sabit hızla, akıcı yürür.

## Arayüz ve ayarlar
- Esc menüsü: devam, kaydet, görüntü/ses ayarları, yeni oyun (iki adımlı onay), çıkış.
- Ayarlar: tam ekran, grafik kalitesi (Dengeli/HD), arayüz boyutu (varsayılan %85), ses.
- Kodla üretilmiş ses efektleri, ortam sesi, lo-fi müzik.
- Üst barda TEDARİK kartı: en yakın tırın geliş saati ve geri sayım.
- Sipariş listesi sırası: üzerinde çalışılan → yeni → rampadakiler.

## Yeni oyuncu
- Yeni oyunda profil ekranı: ad, karakter (erkek/kadın; kadında saç + at kuyruğu), depo adı (boşsa "<Ad> Kargo").
  Depo adı duvar tabelasında ve üst barda. Profilsiz eski kayıtlarda da sorulur (öğreticisiz).
- Öğretici 7 adım (karşılama, kamera, sipariş seç, topla, masa, paketle/gönder, kamyon); sağ üstte kart, atlanabilir.
- Logo: "Hızlı kutu" (izometrik turuncu koli + hız çizgileri), `assets/logo/kargola_mark.svg`.
  Claude Design tuvali: https://claude.ai/artifact/RxPdR7g1KEZsXGud1xUjGq (A/B/C fikirleri + simge).
  Exe/kurulum simgesi de yeni logo (`tools/make_icons.gd` SVG'den icon.png + kargola.ico üretir).

## Oyun kuralları
- Kargo firmaları: Martı Kargo (sv. 1, mavi), Çınar Lojistik (sv. 2, yeşil),
  Şimşek Ekspres (sv. 5, mor; kod kimliği `yeni`, kayıt uyumu için değişmedi).
- Teslim saati = kargo alım saati: sipariş geldikten en az 90 dk
  (`order_prep_minutes`) sonraki ilk alım. Firma o gün kapandıysa ertesi
  güne kalır; gece gecikme sayılmaz.
- Siparişler 25–50 dakikada bir gelir. Müşteri sadece stoktakini, stok kadar ister.
- Tedarik: tek tır; yoldayken verilen yeni sipariş aynı tıra eklenir.
  Otomatik tedarik, stok + yoldaki 5 adede inince devreye girer.
- Yanlış/fazla ürün: kartta kırmızı "fazla" etiketi. Rafına tıkla, rafa sağ
  tıkla ya da "Fazlaları bırak" ile rafa geri konur.
- Kargo alımı: kamyon bantta yoldaki paketleri en fazla 10 dk bekler; rampa
  dolu diye bekleyenleri de alır. Bu bekleme gecikme sayılmaz.
- Kamyon sahnesi: sahada kapılarını açar, geri geri yanaşır, şoför kolileri
  taşır, kamyon uzaklaşıp kapılarını kapatır. Para mesajı yükleme bitince çıkar.

## Sürüm çıkarma
- "ERKEN ERİŞİM" etiketi; sürüm pencere başlığında ve Esc menüsünde
  (`src/core/build_info.gd`).
- Kurulum: Inno Setup (`installer/kargola.iss`): Türkçe, yönetici izni
  istemez, kısayol ekler, kaldırılabilir, başta erken erişim notu.
- Yeni sürüm: `project.godot` içinde `config/version` artır →
  `powershell -ExecutionPolicy Bypass -File tools\build_release.ps1`
  (testler → `build\windows\Kargola.exe` → `build\installer\...Kurulum.exe`)
  → yeni GitHub Release.

## Kayıt klasörleri ve exe
- Yayınlanan oyun: `%APPDATA%\Godot\app_userdata\Kargola`. Geliştirme (editör/komut satırı):
  `%APPDATA%\Kargola-Gelistirme` (`project.godot` > `config/*_user_dir*.editor`).
- Exe simgesi Godot'un kendisiyle yazılır (`application/modify_resources=true`, rcedit gerekmez).

## Doğrulama araçları (`tools/`)
- `verify_ui.gd`, `verify_save_flow.gd`, `verify_truck_load.gd`, `perf_probe.gd`

## Bekleyenler
- Kurulum imzasız (SmartScreen uyarısı).
