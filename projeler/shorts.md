# Short Motoru (shorts)

- Kaynak: Furkan Cavlak'ın açık kaynak (MIT) projesi; kullanıcı üzerinde değişiklik yaptı.
  MIT gereği LICENSE'taki Furkan Cavlak adı ve lisans metni kalmalı (silme).
- Depo: `fehmikalmaoglu-svg/shorts` (AÇIK/public). Tek commit: "Short motoru: ilk yükleme" (2026-11-30).
- Ne: Ham oyun/yayın kaydından dikey Short ve klip kuran kurgu motoru. Görüntü üretmez;
  kurguyu kullanıcının Claude Code ajanı HyperFrames + GSAP ile kod olarak yazar,
  ffmpeg + yerel Whisper (large-v3-turbo) ile bilgisayarda videoya çevrilir.
- Yapı: `kod/` (motor, klip bulma, kamera bulma, Whisper), `alet/` (kurgu aletleri, `ALETLER.md`),
  `panel/` (127.0.0.1:4317 izleme sayfası, `AJAN-TALIMATI.md`), `TARZ.md` (tarz defteri, `tarzim/` gitignore'da).
- İş türleri: Klip (Sade / Editli), Short (Tek bilgi / Liste / Karşılaştırma).
- Gereken: Python 3.11+, Node 22+, ffmpeg, HyperFrames 0.8.140. Windows 10/11'de denendi.
- Ajan kuralları deponun kendi `CLAUDE.md`/`AGENTS.md`'sinde (ikisi aynı metin olmalı).

## Kontrol (2026-11-30)
- Tüm .py dosyaları derleniyor, tüm .js dosyaları sözdizimi kontrolünden geçti.
- Gizli anahtar/belirteç bulunmadı. `tarzim/`, `referans/`, `panel/isler/` gitignore'da.
- LICENSE/README'deki "Furkan Cavlak" adı doğru (asıl yapan). Commit e-postası herkese açık.
- Asıl depo: `furkancavlak/claude-shorts-editor`. Kullanıcının değişikliği: 4 Windows kurulum dosyası
  (`KUR.cmd`, `KUR2.cmd`, `kur.ps1`, `kur2.ps1`). Diğer farklar sadece satır sonu (CRLF).
  Not: KUR.cmd ve KUR2.cmd aynı (ikisi de kur2.ps1'i açıyor); kur.ps1'i açan .cmd yok.
- 2026-11-30: README'ye uyarlama notu + .gitignore'a kurulum günlükleri eklendi,
  `claude/laughing-keller-klnuhz` dalına push edildi (main'e henüz alınmadı).
