# BASLA — Her sohbetin başında

## Nasıl kullanılır
Yeni bir sohbet açınca ilk mesaj olarak şunu yaz (kopyala-yapıştır):

```
claude-beyin deposundaki BASLA.md'yi oku ve uygula.
```

Belli bir projeye başlayacaksan ad ekle:

```
claude-beyin deposundaki BASLA.md'yi oku ve uygula. Proje: iki-kapi
```

> `claude-beyin` deposunda açılan sohbetlerde gerek yok, kurallar (`CLAUDE.md`) zaten kendiliğinden okunur.

## Claude için: bu dosyayı okuyunca yap
1. `fehmikalmaoglu-svg/claude-beyin` deposunu (yoksa) klonla, `CLAUDE.md` ve `BEYIN.md`'yi oku.
   Kuralları bu sohbet boyunca uygula (Türkçe, sohbet sağlığı göstergesi, kaydedince commit + push).
2. Proje adı verildiyse `projeler/<proje>.md`'yi oku; o projenin deposu gerekiyorsa ekle/klonla
   ve deponun kendi `beyin.md` / `CLAUDE.md` dosyasına da bak. Diğer projelerin dosyalarını okuma.
3. Proje verilmediyse "Devam eden işler"i 3–5 maddede kısaca göster ve "Hangisiyle başlayalım?" diye sor.
4. Beyne yazılan her şey `claude-beyin` deposuna commit + push edilir (çalışılan proje deposuna değil).

## Komutlar
| Yaz | Ne olur |
|---|---|
| `devam et` | "Devam eden işler"deki en son işi alır ve sürdürür. |
| `devret` | O anki işi "Devam eden işler"e yazar (ne yapıldı, nerede kalındı, sıradaki adım), commit + push. Sonra yeni sohbette `devam et` yazman yeterli. |
| `hatırla: ...` | Verdiğin bilgiyi beyne ekler, commit + push. |
| `beyni göster` | `BEYIN.md`'nin kısa özetini verir. |
| `projeler` | Tüm projeleri tek satırlık durumlarıyla listeler. |
| `proje: <ad>` | O projenin notunu okur ve o projeye geçer (örn. `proje: ciftlik`). |
| `bekleyenler` | Tüm projelerdeki bekleyen işleri ve yaklaşan tarihleri (token süresi vb.) listeler. |
| `depoları kontrol et` | GitHub'daki depolarını beyindeki listeyle karşılaştırır, eksik olanı ekler. |

## Proje adları
`ciftlik` · `canli-oyun` · `kargola` · `gta-klipler` · `shorts` · `stickman` · `iki-kapi`
