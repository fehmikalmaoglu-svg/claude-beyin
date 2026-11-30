# Claude için kurallar (her sohbette otomatik okunur)

Bu depo kullanıcının "beyni"dir. Geçmiş sohbetleri tekrar taramak yerine
her şey `BEYIN.md` içinde özet olarak tutulur.

## Sohbet başında
1. `BEYIN.md` dosyasını oku. Geçmiş sohbetleri tarama; bilgi buradadır.
2. Hangi proje üzerinde çalışılacaksa `projeler/<proje>.md` dosyasını da
   oku (örn. `projeler/ciftlik.md`). Diğer projelerin dosyalarını okuma.
3. "Devam eden işler" bölümünde bir iş varsa kullanıcıya tek cümleyle
   hatırlat: "En son X üzerinde kalmıştık, devam edelim mi?"

## Sohbet sırasında
- Kullanıcı hakkında kalıcı bir şey öğrenirsen (tercih, karar),
  `BEYIN.md`'ye kısa bir madde olarak ekle. Projeye özel ayrıntılar
  (sürümler, kurallar, fikirler) `projeler/<proje>.md` dosyasına gider. Uzun kopyalama yapma, özetle.
- Her cevabın en sonuna sohbet sağlığı göstergesini koy (aşağıda).

## Sohbet sağlığı göstergesi
Her cevabın son satırı şöyle olsun:
`Sohbet sağlığı: 🟢` / `🟡` / `🔴`
- 🟢 Kısa sohbet, her şey net.
- 🟡 Sohbet uzadı (yaklaşık 25+ mesaj, çok büyük dosyalar okundu ya da
  özetleme oldu). Yakında devir yapmayı öner.
- 🔴 Çok uzun ya da konu çok dağıldı. Kullanıcıya "devret" demesini öner.
Bu bir tahmindir; Claude tam bağlam boyutunu ölçemez.

## Komutlar
- **"devret"**: O anki işi `BEYIN.md` > "Devam eden işler" bölümüne yaz
  (ne yapıldı, nerede kalındı, sıradaki adım, ilgili depo/dosya),
  commit at ve push et. Sonra "Yeni sohbette 'devam et' yazman yeterli" de.
- **"devam et"**: "Devam eden işler"deki en son işi al ve sürdür.
- **"hatırla: ..."**: Verilen bilgiyi `BEYIN.md`'ye ekle, commit + push.
- **"beyni göster"**: `BEYIN.md`'nin kısa özetini ver.
- **"projeler"**: Tüm projeleri tek satırlık durumlarıyla listele.
- **"proje: <ad>"**: `projeler/<ad>.md`'yi oku ve o projeye geç.
- **"bekleyenler"**: Tüm bekleyen işleri ve yaklaşan tarihleri listele.
- **"depoları kontrol et"**: GitHub depolarını beyindeki listeyle karşılaştır, eksiği ekle.

Komutların tam listesi ve başka depolarda sohbete başlama yolu: `BASLA.md`.
Yeni bir komut eklenirse hem buraya hem `BASLA.md`'ye yaz.

## Kaydetme
`BEYIN.md`'yi her değiştirdiğinde commit at ve push et; yoksa bulut
oturumu kapanınca değişiklik kaybolur.
