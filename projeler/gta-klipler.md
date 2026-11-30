# GTA 6 Türkçe dublaj klipleri (video kurgu)

## Temel bilgiler
- Kaynak videolar: `D:\videolar` ("GTA 6 TÜRKÇE DUBLAJ" bölümleri).
- Bu seri için klip izni alındı.
- Depo yok; işler kullanıcının bilgisayarında (`panel/isler/...`, `tarzim/...`).
- Bilgisayar: NVIDIA yok (AMD RX 6600). Yazıya dökme işlemcide:
  40 dk video ≈ 7–8 dk.

## Kullanıcının zevki (tarz defterinde de kayıtlı)
- BEĞENDİ: film dokulu kurgu.
  - Görüntü: grain, sıcak renk, siyah bantlar (letterbox), ışık sızması.
  - Yazı: Palatino başlık, içerikten çıkan kısa başlık.
  - Akış: her seferinde farklı geçişler.
- BİTİŞ: klip doruk anında biter. Kavgada son adam yere düşmeli, üç adam
  da yerde görünmeli, sonra geniş plan.
- İSTEMİYOR: yayıncının sesi ve altyazısı. Yayıncı konuşmaları kesilir
  ya da sesi kısılır.
- BEĞENMEDİ: "Sade" düz kesim, sayaç ve sansür şakalı kurgu, siyah-beyaz
  RGB efektli edit. ("İlk edit daha iyi.")

## Yapılan işler
- İş 1 (`panel/isler/261120-2009-qu`), 1. bölümden 3 klip:
  - klip-1 (deniz uçağı) beğenildi.
  - klip-2 ("ARABA KİMİN?") ve klip-3 (kafe/bebek) beğenilmedi.
- İş 2 (`panel/isler/261120-2148-gj`), 2. bölümden 1 klip:
  "Hesaplaşmaya geldiler, hesabı Jason kapattı".
  - Kaynak 1365.3–1403.1 sn, klip 30.3 sn. Jason pusuya düşüp üç kişiyi seriyor.
  - Son kontrolü geçti, onaylandı ("güzel").
  - Tarz örneği: `tarzim/ornekler/261120-2148-gj`.

## Teknik dersler
- Kaynak 59.94 fps, oyun 30 fps → yavaş çekim tekrar eden kare üretir.
  Gerçek ağır çekim yerine vuruş efekti (flaş, zoom) kullan.
- Tekrar eden kare sorununda parça başlangıcını 1/59.94 sn kaydır.
  Son kontrol en fazla 2 tekrara izin verir.
- Zaman haritası her değişince `sahne_baslat.py --yenile` çalıştır;
  yoksa eski zamanlar.js videoya çevirmeyi bozar.
- Son kontrolde kalan şeyler: 1–2 karelik siyah flaş (beyaz kullan),
  kesik son kelime, son ses ile video sonu arasında 0.1 sn'den fazla boşluk.
- Yayıncı sesi kesilince filtrelenmiş kelime listesini `zaman.py --kelimeler` ile ver.
- Tek ses izinde üst üste binen sesler ayrılamıyor (ayrıştırma programı kurulu değil).
- Windows'ta dosya yazarken: JSON için PowerShell Out-File kullanma (BOM
  ekler); Türkçe metni bash heredoc ile yazma (bozuluyor).

## Sonraki işler için
- Yeni videoda aynı film tarzıyla başla.
- Bitişte doruğu (son düşüşü) karede kendin doğrula. Bir kez üçüncü adamın
  düşüşü atlandı.
- İş klasörleri büyük (iş 1 ≈ 600 MB). Silmeden önce boyutu söyle, onay al.
