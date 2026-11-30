# Beyin

## Kullanıcı hakkında
- Türkçe konuşur, cevaplar Türkçe olmalı.
- GitHub hesabı: fehmikalmaoglu-svg

## Projeler
- **ciftlik** — Çiftliğim 3D: Godot 4.7.2 ile rahat bir 3D çiftlik oyunu. Şu an v0.25.0.
  Ayrıntılar, kurallar ve sürüm geçmişi: `projeler/ciftlik.md` (o projede çalışırken oku).
- **Canlı Oyun Atölyesi** — TikTok canlı yayın oyunları (Electron). Kaynak: `Canli-Game` (gizli),
  sürümler: `Game-Canli` Releases. Şu an v1.0.6.
  Ayrıntılar: `projeler/canli-oyun.md` (o projede çalışırken oku).
- **Kargola** — İzometrik 3D depo ve kargo yönetim oyunu (Godot 4.7.2). Depo `kargola` (gizli).
  Şu an v0.1.0 erken erişim. Ayrıntılar: `projeler/kargola.md`.
- **GTA 6 dublaj klipleri** — `D:\videolar` içindeki Türkçe dublaj bölümlerinden film tarzı kısa
  klipler (izinli). Depo yok. Ayrıntılar ve kullanıcının zevki: `projeler/gta-klipler.md`.
- **Discord benzeri uygulama** — `D:\dc`. Arkadaşlarla sesli/görüntülü görüşme, ekran paylaşımı,
  kanal/grup. Temel: Sharkord (MIT) üstüne geliştirme. Ayrıntılar: `projeler/discord.md`.
- **Jöle Blok** — Godot 4.7.2, özgün 8×8 blok bulmaca, yüzlü küpler, 9 tatlı teması. `D:\block`,
  depo `block` (dal: main). Ayrıntılar: `projeler/jole-blok.md`.

## Depolar (GitHub: fehmikalmaoglu-svg)
Bir projede çalışırken yalnızca o projenin deposunu `add_repo` ile oturuma ekle ve kullan.
| Depo | Görünürlük | Proje / amaç |
|---|---|---|
| `ciftlik` | açık | ciftlik (Çiftliğim 3D) |
| `Canli-Game` | gizli | Canlı Oyun Atölyesi — kaynak kod |
| `Game-Canli` | açık | Canlı Oyun Atölyesi — sürümler (Releases) |
| `kargola` | gizli | Kargola |
| `block` | açık | Jöle Blok |
| `claude-beyin` | açık | Bu beyin deposu |
| `shorts` | açık | Henüz tanımlanmadı (kısa video?) |
| `Video-MD-agents` | açık | Henüz tanımlanmadı (video ajanları?) |
| `Stickman-Story-Skill` | gizli | Henüz tanımlanmadı (çöp adam hikâye skill'i?) |
- GTA klipleri ve Discord (dc) için depo yok; dosyalar kullanıcının bilgisayarında (`D:\`).

## Yararlı dış depolar (araçlar, skill'ler)
Kullanıcının verdiği hazır araçlar. Gerektiğinde ilgili projede kullan.
| Depo | Ne işe yarar | Nerede kullanılır |
|---|---|---|
| `obra/superpowers` | Claude Code skill kütüphanesi: planlama, TDD, hata ayıklama akışları | Tüm kod projeleri |
| `upstash/context7` | Kütüphanelerin güncel belgelerini getiren MCP sunucusu | Godot (ciftlik, kargola), Electron (Canlı Oyun), dc |
| `anthropics/skills` | Anthropic'in resmi skill'leri (docx, pdf, pptx, xlsx, skill yazma vb.) | Belge işleri, yeni skill yazımı (Stickman-Story-Skill) |
| `microsoft/playwright-mcp` | Tarayıcıyı/arayüzü otomatik kullanma ve test etme MCP'si | Canlı Oyun (Electron arayüzü), dc (web arayüzü) |
| `mattpocock/skills` | Matt Pocock'un Claude skill'leri (TypeScript ağırlıklı) | dc (Sharkord, TypeScript), Canlı Oyun |
| `luongnv89/claude-howto` | Claude Code kullanım rehberi ve örnekleri | Kurulum/ayar soruları |
- Kurulu: `ciftlik`, `kargola`, `Canli-Game`, `block` depolarına superpowers (`.claude/settings.json`) ve context7 (`.mcp.json`, anahtarsız) eklendi; dal `claude/brave-shannon-tlllm6`, ana dala birleştirilmedi.

## Tercihler ve kararlar
- "Bir şey yapma" dediğinde hiçbir şeye dokunma.
- Büyük dosya/klasör silmeden önce boyutunu söyle ve onay al.
- Push'tan önce deponun gizli/açık durumunu ve diff'te gizli bilgi (anahtar, belirteç) olmadığını kontrol et.

## Devam eden işler
- ciftlik: v0.25.0 çıktı. Sıradaki adım henüz seçilmedi; seçenekler `projeler/ciftlik.md` > "Sıradaki fikirler".
- Canlı Oyun: v1.0.6 yayında. Gerçek yayında test, tam test koşusu ve lisans testleri bekliyor
  (`projeler/canli-oyun.md` > "Bekleyenler").
- Kargola: v0.1.0 çıktı. Bekleyenler: "Üçüncü Firma (TBD)" adı, exe simgesi, ayrı kayıt klasörü
  (`projeler/kargola.md` > "Bekleyenler").
- GTA klipleri: 2 iş yapıldı, 2. bölüm klibi onaylandı. Sıradaki: yeni videoda aynı film tarzıyla devam.
- Discord (dc): Repo araştırıldı, Sharkord seçildi. Sıradaki: Sharkord'u `D:\dc`'ye alıp yerelde çalıştırmak
  (`projeler/discord.md` > "Sıradaki işler").
- Jöle Blok: 4 arka plan bekleniyor (dondurma, makaron, donut, akide; promptlar verildi).
  Sonra: oyun içi kayıt, Android dışa aktarımı, zorluk eğrisi (`projeler/jole-blok.md` > "Durum").

## Tamamlananlar
- 2026-11-30: Beyin sistemi kuruldu (CLAUDE.md + BEYIN.md).
- 2026-11-30: ciftlik projesinin v0.23–v0.25 özeti beyne eklendi.
- 2026-11-30: Canlı Oyun Atölyesi özeti (v1.0.5–v1.0.6) beyne eklendi.
- 2026-11-30: Kargola özeti (v0.1.0) beyne eklendi.
- 2026-11-30: GTA 6 dublaj klipleri özeti beyne eklendi.
- 2026-11-30: Discord benzeri uygulama (dc) özeti beyne eklendi.
- 2026-11-30: GitHub depoları listesi beyne eklendi.
- 2026-11-30: Yararlı dış depolar (skill/MCP araçları) beyne eklendi.
- 2026-11-30: superpowers + context7 oyun depolarına (ciftlik, kargola, Canli-Game) eklendi.
- 2026-11-30: Jöle Blok projesi beyne eklendi.
- 2026-11-30: superpowers + context7 `block` deposuna da eklendi.
