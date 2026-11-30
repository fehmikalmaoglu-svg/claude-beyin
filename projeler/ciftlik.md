# Çiftliğim 3D (depo: fehmikalmaoglu-svg/ciftlik)

## Temel bilgiler
- Godot 4.7.2 ile yapılan özgün, rahat bir 3D çiftlik oyunu.
- Yerel klasör (kullanıcının bilgisayarı): D:\klonlama\ciftlik-godot
- Her sürüm GitHub'da Windows kurulum dosyası olarak çıkar. Sadece en son
  kurulumu kurmak yeterli; kayıtlar AppData'da kalır.
- Şu anki sürüm: **v0.25.0**

## Kesin kurallar
- Testler gerçek kariyerlere ASLA yazmaz: her zaman `--fresh` kullan.
  Gerçek kayıt sadece `$TEMP` içindeki bir kopyayla `--benchfile` ile açılır.
- Lisanslı ham modeller git'e girmez: assets/cozy, farm02, vehicles, npc,
  chars. Kontrol sonucu hep 0 olmalı.
- Sadece ücretsiz lisanslı modeller. Başka oyunların görselleri yalnızca
  fikir kaynağı.

## Kariyerler
- career_1: "nida-fehmi", seviye 10 (asıl kariyer)
- career_2: "NidaFehmi", seviye 1
- career_3: "Fehmi", seviye 3, farklı dünya tohumu, 1 parsel

## Sürüm geçmişi (özet)
- **v0.23.0**: Erkek/kız karakter (MAN-CUTIE / WOMAN-CUTIE), "Klasik"
  çiftçi seçenek olarak kaldı (yeni kariyer ekranı veya Ayarlar → Karakter;
  arkadaşlar da görür). Yeşilköy yeniden planlandı: asfalt yol, kaldırım,
  dönel kavşak, iki otopark. Arabalar geri gitmiyor, kavşakta sıra bekliyor.
  Ağaçlara gövde, uzak ağaçlar yuvarlak taçlı. Eski çiftlik otları azaldı.
- **v0.24.0**: Ağaçlar daha geniş alanda yükleniyor, yakın/uzak geçişi
  yumuşak. Parsel kendi ortalama yüksekliğinde düzleşiyor. Esc: pencere
  yokken ana menü (oyun kaydedilir), tekrar Esc oyuna döner.
- **v0.25.0**:
  - Sırt ve mavi su şeridi hatası giderildi (farklı tohumlu kariyerlerde
    ±100 m başlangıç bölgesi kenarı yanlış dünyaya göre çiziliyordu; zemin
    artık dünya tohumuna göre kuruluyor, kenara etek eklendi, sınır
    karoları ince çözünürlükte).
  - Parsel kenarları 16 m kıvrımlı geçişle çevreye bağlanıyor.
  - Binaların içinden geçilmiyor (engel tüm modeli kaplıyor, bölge sınırını
    aşan yapılar da engel; içine düşen karakter en yakın boş yere itilir).
  - Binaya değen ağaç/eşya konmuyor. Tuhaf dallı ağaçlar kaldırıldı
    (kasabada tree_02, 03, 07, 10; doğada huş).
  - Doğadaki çim tutamları kaldırıldı, çim sadece çiftlik arazisinde.
  - Değirmen 🏗️ Yapı menüsünde: seviye 2, 300 🪙, 3×3, tıklayınca öğütme.
    Eski kariyerlere bir değirmen hediye.
  - Olta ve yem: Kasaba Pazarı, Balıkçı Rıza'nın tezgâhı. Göl tezgâhı
    kaldırıldı, göle ahşap iskele.
  - Çiftlik → kasaba yolu taş döşeme oldu, göldeki dişli kum halka gitti.
  - Testler geçti. En yüksek kalitede evde 181 fps (önce 164).

## Sıradaki fikirler (başlanmadı)
- M tuşuyla harita ekranı
- Biyomlara göre rastgele üretilen köyler
- Pazar meydanını güzelleştirme: taş zemin, düzenli tezgâhlar
- Çiftlik arazisindeki çimi de kaldırmak (istenirse)
- v0.25'i kendi kariyerlerinde oynayarak kontrol etmek
