# Jöle Blok — proje beyni (son güncelleme: 2026-11-30)

## Ne
Godot 4.7.2 ile yapılan özgün 8×8 blok bulmaca oyunu. Proje `D:\block`, depo
`fehmikalmaoglu-svg/block` (dal: main). Dikey 1080×1920, Mobile renderer, Rubik font,
arayüz Türkçe. Referans ekran görüntüsü yalnızca türü göstermek içindi; görünüm bize ait.

## Çalışma düzeni
- Bütün görseller ve 3D modeller Claude Design'da üretilir; promptları asistan yazar.
- Döngü: asistan prompt verir → kullanıcı üretip İndirilenler'e ya da `assets/` altına koyar →
  "kontrol" der → asistan ölçer, düzeltir, oyuna takar, test eder → "devam"/"sıradaki" ile yeni prompt.
- Modeller hafif: tek model en fazla ~150 KB.
- Kararlar çoktan seçmeli sorularla alınır.
- Commit ve push yalnızca kullanıcı isteyince. gh CLI oturumu yok; push, Windows'taki
  Git Credential Manager ile çalışıyor.

## Oyun
- **Sürükle-bırak:** Parça parmağın üstünde taşınır, tahtada gölgesi görünür, silinecek çizgiler önceden parlar.
- **Kamera:** Ortografik, 83° (neredeyse tepeden). Tahta animasyonu ve ekran sallanması yok.
- **Küpler:** Yüzlü karakterler: nefes alır, göz kırpar, etrafa bakar, uyuklar (12 sn hamle yoksa),
  tutulunca şaşırır, sevinir, oyun sonunda üzülür.
- **Puan:** hücre +1; çizgi 1→10, 2→30, 3→60; seri bonusu çizgi başına +10×(seri−1)
  (silmeden 3 hamle → seri sıfır); tahta tamamen boşalırsa +300.
- **Tema geçişi:** Seri her 10'a ulaşınca tema anında değişir, son temadan sonra başa döner.
  Sıra: Jöle → Kurabiye → Marshmallow → Çikolata → Gummy → Dondurma → Makaron → Donut → Akide.
  Küpler dalga halinde dönüşür; tahta/hücre renkleri değişir; arka plan 0,8 sn'de geçer.
  Marshmallow, gummy, dondurma, makaronda çerçeve pastel (`frame_painted`), diğerlerinde ahşap.
- **Arayüz:**
  - Ana menü: zıplayan harfli başlık, kıpırdanan küpler, Oyna, ses/müzik/titreşim düğmeleri.
  - Oyun: sol üst duraklat, ortada "EN İYİ" kapsülü, büyük skor, altında COMBO ×n rozeti
    (yanında kalan hamle hakkı için 3 nokta).
  - Uçan yazılar: "+120 ×3"; Süper/Harika/Muhteşem/Efsane/Tertemiz +300; renklenen "COMBO n!".
  - Duraklat: Devam Et, Tekrar Oyna, Ana Menü, ses düğmeleri.
  - Oyun sonu kartı: 3D küpler, sayarak yükselen skor, rekor rozeti, Tekrar Oyna, Ana Menü.
- **Sesler:** Hepsi `tests/tools/make_audio.py` ile sentezlenir (özgün, ~240 KB). Efektler + 20 sn
  marimba döngüsü; Music ve SFX kanalları ayrı. Silme sesi komboyla tizleşir; skor sayılırken tık sesi.
- **T tuşu:** Yalnızca geliştirme sürümünde sıradaki temaya geçer.

## Parça dağıtımı (`scripts/piece_shapes.gd`)
Kullanıcı "oyun çabuk bitiyor, uygun parça gelmiyor" dedi; kurallar:
1. Her parça geldiği anda tahtaya tek başına sığar.
2. Elin üç parçası bir sırayla konabilir (aradaki silmeler hesaba katılır). 64 bit maskeyle arama,
   en kötü ~2,5 ms.
3. Uyum puanı: satır tamamlayan / boşluğa tam oturan şekiller daha sık.
4. Kurtarıcı parça olasılığı dolulukla %15→%70; uzun süre silme yoksa artar (üst sınır %85).
   Tahta yarıdan doluysa elde bir kurtarıcı garanti.
5. İlk 2 elde 5+ hücreli parça yok; elde aynı şekil iki kez yok; dev parça iki el üst üste yok.

Ölçüm (`tests/tools/sim.gd`), medyan hamle: sıradan oyuncu 17 → 50; iyi oyuncu 107 → ~600.
Gerekirse skora bağlı zorluk eğrisi eklenebilir.

## Küp sözleşmesi (`docs/temalar.md`, her tema aynı)
- **Dosya:** glb, 1×1×1, orijin merkezde, ≤150 KB, ~1800 üçgen. İskelet/morph yok; yalnızca
  düğüm konum/dönme/ölçek animasyonu.
- **Yüz:** Üst yüzde (+Y), "yukarısı" −Z.
- **Düğümler:** Cube / Body / Face. Face altında: EyeL, EyeR (çocukları PupilL, PupilR), EyeL_Happy,
  EyeR_Happy, EyeL_Sleepy, EyeR_Sleepy, Mouth_Smile, Mouth_O, Mouth_Worried, Blush.
  İfadeler ölçek 0 ↔ 1 ile değişir.
- **Malzemeler:** `tint` (7 renge boyanır); `tint_accent` (isteğe bağlı, otomatik renklenir: açık
  renkte daha doygun/koyu, koyu renkte açık); `face_dark`, `face_white`, `blush`; sabit renkli serbest
  malzemeler (`biscuit`, `powder`, `deco`, `dough`, `filling`, `sugar`).
- **12 animasyon:** idle, idle_look, idle_sleepy, blink, spawn, pickup, held, place, invalid, happy, clear, sad.
- **Gelen her modelde:** sıfır ölçekler 0,001 yapılır ("Basis must be normalized" hatası olmasın);
  `cube_<tema_id>.glb` adıyla kaydedilir; orijinal dosya assets'ten silinir (çift içe aktarma hatası);
  `tests/tools/cube_render.gd` ile çizilip ekran görüntüsüyle kontrol edilir.
- **Renk dersleri:** Yüzün koyu rengine yakın tonlar (bitter çikolata) ve krem hücrede kaybolan tonlar
  (vanilya) paletten çıkarıldı. Pastel temalarda boş hücreler koyulaştırıldı.

## Dosyalar
- **scripts:** main.gd (akış, tema geçişi, arka plan), board_model.gd (tahta, puan), piece_shapes.gd
  (şekiller, dağıtım), cube.gd (küp, renk, ifade), themes.gd (9 tema), game_ui.gd, game_fx.gd,
  sound.gd, save_data.gd (rekor, ayarlar).
- **tests:** run_tests.gd (1185 mantık kontrolü), smoke_test.gd (gerçek dokunuşla uçtan uca),
  screenshot.gd. **tests/tools:** sim.gd, cube_render.gd, text_center.gd, make_audio.py.
- Testler gerçek kayda dokunmaz (`SaveData.enabled = false`). Smoke test menüyü atlar
  (`start_with_menu = false`) ve kapanmadan `main.queue_free()` yapar (ses sızıntısı uyarısı olmasın).
- **Godot konsol exe:**
  `%LOCALAPPDATA%\Microsoft\WinGet\Packages\GodotEngine.GodotEngine_Microsoft.Winget.Source_8wekyb3d8bbwe\Godot_v4.7.2-stable_win64_console.exe`
- **Dikkat:** glb kontrol betikleri (cubecheck.py, cubeanim.py, zeroscale.py) depoda değil, geçici
  klasördeydi; silinmiş olabilir. `tests/tools`'a taşınmaları iyi olur.

## Durum
- Tamam: 9 küp, 5 arka plan (jöle, kurabiye, marshmallow, çikolata, gummy), arayüz, sesler,
  dağıtım, GitHub'a ilk yükleme.
- Bekleyen: 4 arka plan — bg_icecream, bg_macaron, bg_donut, bg_hardcandy (.webp, `assets/ui`).
  Promptları verildi; gelene kadar bu temalar varsayılan dükkân arka planını kullanır.
- Yapılmadı: oyun ortasında kayıt, Android dışa aktarımı, zorluk eğrisi (isteğe bağlı).
