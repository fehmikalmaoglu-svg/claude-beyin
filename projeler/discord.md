# beyin.md — Proje hafızası (Discord benzeri uygulama)

> Son güncelleme: 30.11.2026. Bu dosya sohbetlerde alınan kararların, öğrenilenlerin ve sıradaki işlerin özetidir.

---

## 1. Proje ne?
- **D:\dc**: Arkadaşlarla kullanılacak, Discord benzeri bir sohbet uygulaması.
- İstenen özellikler:
  - sunucu / grup açma;
  - yazı ve ses kanalları;
  - görüntülü görüşme;
  - ekran paylaşımı.
- Yaklaşım: hazır bir açık kaynak projeyi alıp üstüne geliştirmek. Sıfırdan yazılmayacak.

## 2. Repo araştırması (23.11.2026)
| Repo | Yıldız | Son güncelleme | Lisans | Karar |
|---|---|---|---|---|
| **Sharkord/sharkord** | 1592 | 23.11.2026 (aktif) | MIT | ✅ **Seçilen** |
| issam-seghir/discord-clone | 53 | 08.2026 | var | Yedek. Next.js 16 + LiveKit + Clerk + UploadThing kullanıyor, dış hizmetlere bağlı. |
| Yeasir0032/Discord-Clone | 57 | 08.2024 | MIT | ❌ Güncel değil, 26 açık hata var. |
| ayhan219, phlearning, ericaugusto, crossxr/yarn | 0–4 | 2024–2025 | çoğunda yok | ❌ Eğitim projeleri. |
| TsotnePharsenadze, DemonFiend/sgChat | – | – | – | ❌ Repo silinmiş. |
| Fluxer | ~10.9K | – | AGPL-3.0 | ❌ Çok büyük. AGPL lisansı yüzünden değiştirip yayınlarken kaynak kodu da açılmalı. |

## 3. Neden Sharkord?
- Ses kanallarında görüntülü görüşme ve ekran paylaşımı hazır. Görüntü ve ses kendi sunucusunda (**mediasoup SFU**) işleniyor.
- Kategorili yazı kanalları var: alt başlıklar, yanıtlar, tepkiler, sabitlemeler, arama.
- Bunlara ek olarak özel mesajlar, roller ve kanal bazlı izinler, davet linkleri, dosya yükleme, özel emoji ve eklenti SDK'sı (`packages/plugin-sdk`) var.
- Ücretli bir hizmete bağlı değil. LiveKit Cloud, Clerk ya da UploadThing gerekmiyor.
- Kullandığı teknolojiler:
  - **Bun** monorepo (`apps/client`, `apps/server`, `apps/desktop`, `packages/*`);
  - istemci: React 19, Vite 7, Tailwind 4, tRPC 11, mediasoup-client;
  - sunucu: Bun, tRPC, Drizzle ORM, mediasoup 3.32;
  - masaüstü: Electron 44.
- Repoda `CLAUDE.md`, `AGENTS.md` ve `DEVELOPMENT.md` var. Geliştirmeye başlamadan önce okunmalı.

## 4. Dikkat edilecekler
- Sharkord hâlâ **alfa** sürümünde. Hata çıkabilir, güncellemeler bazı şeyleri bozabilir.
- Portlar:
  - `4991/tcp`: web istemcisi ve API;
  - `40000/tcp+udp`: ses ve görüntü.
- Arkadaşların internetten bağlanabilmesi için ya bu portlar açılmalı ya da bir VPS'e kurulmalı.
- İlk açılışta konsola bir **gizli token** basılıyor. Bu token hem sahiplik yetkisi veriyor hem de oturumları imzalıyor.
  - **Asla sohbete, ekran görüntüsüne ya da loga yazılmaz.**
- Canlı demo: https://demo.sharkord.com

## 5. Sıradaki işler
1. Sharkord'u D:\dc'ye almak. Kendi fork'umuzu açıp upstream'i ayrı tutmak.
2. Bun'ı kurup projeyi yerelde çalıştırmak, ses, görüntü ve ekran paylaşımını denemek.
3. Uygulamaya yeni ad, renk ve logo vermek. Sharkord'un MIT telif satırı korunacak.
4. İstenen ek özellikleri belirleyip eklemek.
5. Arkadaşların bağlanabileceği şekilde yayına almak (port yönlendirme ya da VPS).
