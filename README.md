# Battleground Legends: Ultimate Royale

Game battle royale / arena shooter 3D yang seluruhnya ada dalam satu file: **`game.html`**. Dibuat dengan [Three.js](https://threejs.org) (dimuat dari CDN), tanpa build step, tanpa asset eksternal — model, tekstur, dan suara dibuat secara prosedural di dalam kode.

- 9 mode: BR, Solo/Duo/Squad, Ranked, TDM, Domination, Zombie, Training, Custom Room, Event
- 5 map: Erangel Mini, Desert Battleground, Snow Town, Warehouse, Cyber City
- Zona menyusut 5 tahap, airdrop, kendaraan, revive teman, loot, senjata, boss zombie
- Menu lengkap: locker, shop, rank, event & battle pass, friends & clan, settings
- Progress tersimpan otomatis di `localStorage` (`bgl_save_v2`)
- Kontrol keyboard + mouse, dan tombol sentuh untuk mobile

## Download & Install

Semua download lewat GitHub: **[github.com/tinzxahay-star/battleground-legends](https://github.com/tinzxahay-star/battleground-legends)**

| Platform | Cara |
|---|---|
| **Windows (PC)** | [Download ZIP](https://github.com/tinzxahay-star/battleground-legends/releases/latest/download/battleground-legends-windows.zip) → ekstrak → klik dua kali `Play Battleground Legends.bat` |
| **HP / Desktop (app)** | Buka https://tinzxahay-star.github.io/battleground-legends/ → tombol **⬇** / **DOWNLOAD GAME** di beranda → *Install sebagai App* (PWA, tampil di home screen) |
| **File tunggal** | [Download battleground-legends.html](https://github.com/tinzxahay-star/battleground-legends/releases/latest/download/battleground-legends.html) → buka di browser HP atau PC |
| **Semua file (repo)** | [Download ZIP repo](https://github.com/tinzxahay-star/battleground-legends/archive/refs/heads/main.zip) |

Semua paket download ada di halaman [Releases](https://github.com/tinzxahay-star/battleground-legends/releases). File game juga tersedia langsung di repo: [`battleground-legends.html`](https://github.com/tinzxahay-star/battleground-legends/blob/main/battleground-legends.html) (klik tombol download / Raw).

## Menjalankan

1. Buka `game.html` di browser (Chrome/Edge/Firefox).
2. Butuh koneksi internet saat pertama dibuka, karena Three.js di-load dari CDN (jsDelivr, fallback ke unpkg).

Tidak perlu install, server, atau build. Game juga jalan lewat `file://`.

Versi online yang sudah di-deploy: https://tinzxahay-star.github.io/battleground-legends/ (bisa di-install sebagai PWA di HP maupun desktop Chrome/Edge).

## Kontrol (PC)

| Tombol | Fungsi |
|---|---|
| `WASD` | Gerak |
| `Shift` | Lari (stamina) |
| `Space` | Lompat |
| Klik kiri / kanan | Tembak / aim (scope) |
| `F` | Interaksi: lompat dari pesawat, buka parasut, masuk/keluar kendaraan, revive, ambil loot |
| `W` / `S` / `A` / `D` + `Space` / `Shift` | Kendaraan: gas/rem/mundur, belok, naik/turun (heli) |
| `H` | Di kendaraan: klakson · Di darat: pakai medkit |
| `G` | Lempar grenade (senjata throwable yang sedang dipegang) |
| `1`–`4` | Ganti slot senjata |
| `5` | Ganti jenis grenade |
| `R` | Reload |
| `Q` | Quick swap senjata |
| `Y` | Ganti mode tembak (auto/burst/single) |
| `V` | Ganti kamera (TPS/FPS) |
| `Tab` | Inventory |
| `M` | Big map |
| `P` / `Esc` | Pause |
| `N` / `L` | Night vision / flashlight |
| `B` | Emote |
| `T` | Quick chat |

Di mobile tersedia joystick, tombol tembak, lompat, reload, grenade, dan tombol interaksi.

## Mode

| Mode | Deskripsi |
|---|---|
| Battle Royale | 31 pemain, drop parasut, loot, zona 5 tahap, airdrop, revive |
| Solo / Duo / Squad | BR dengan ukuran squad 1, 2, atau 4 (bot teman bisa revive kamu) |
| Ranked Royale | BR bot Master, MMR naik saat menang dan banyak kill |
| Team Deathmatch | 5 vs 5, respawn 3 detik, first to 50 kill |
| Domination | Rebut zona A/B/C, kuasai paling lama |
| Zombie Mode | 20 gelombang, boss tiap 5 wave, beli senjata di dinding |
| Training Ground | Target diam, bergerak, terbang; ammo tak terbatas |
| Custom Room | Pilih map, jumlah bot, mode, password; kode room bisa dibagikan |
| Event Harian | Misi harian, login 7 hari, battle pass, achievement |

## Struktur Proyek

```
game.html        # SELURUH game: HTML, CSS, dan JS (Three.js scene, AI bot,
                 #   fisika, zona, kendaraan, menu, HUD, audio, save system)
index.html       # salinan game.html untuk deploy (GitHub Pages)
manifest.json    # PWA manifest (nama, ikon, standalone) agar bisa di-install
sw.js            # service worker: cache game + Three.js CDN untuk offline
icon-192.png     # ikon PWA 192px
icon-512.png     # ikon PWA 512px
icon-maskable-512.png # ikon PWA maskable (Android adaptive)
cdp-test.mjs     # smoke test BR: pesawat, terjun/parasut, inventory, map, pause
cdp-test2.mjs    # menu & locker, training, TDM, zombie, end screen
cdp-test3.mjs    # settings, shop, friends/clan, event, custom room TDM
cdp-test4.mjs    # mekanik gameplay dengan assertion (17 check): grenade,
                 #   airdrop, kendaraan, damage, knock/revive, zona, menang
extract.mjs      # ekstrak blok <script> dari game.html -> check.mjs
check.mjs        # HASIL GENERATE extract.mjs (snapshot JS game, jangan diedit)
audit.mjs        # scan check.mjs: cari pemanggilan fungsi yang tidak didefinisikan
chrome-dom.html  # artefak debug dari percobaan sebelumnya (boleh dihapus)
chrome-err*.log  # log Chrome dari percobaan sebelumnya (boleh dihapus)
```

`game.html` disusun dalam section bernomor (0. Utilities, 1. Persistent Save, … 30. Renderer/Boot/Main Loop) supaya mudah dinavigasi.

## Menjalankan Test

Test memakai Chrome headless dan Chrome DevTools Protocol (CDP) langsung dari Node.js.

**Prasyarat:**
- Node.js 22+ (butuh `fetch` dan `WebSocket` global)
- Google Chrome terpasang di path default `C:\Program Files\Google\Chrome\Application\chrome.exe`
  (kalau beda lokasi, ubah konstanta `CHROME` di file test)

```powershell
node cdp-test.mjs    # port 9223
node cdp-test2.mjs   # port 9224
node cdp-test3.mjs   # port 9225
node cdp-test4.mjs   # port 9226
```

Setiap test membuat profil Chrome sementara (`.chrome-test*`), membuka `game.html`, menggerakkan game lewat `Runtime.evaluate`, lalu menutup Chrome dan menghapus profilnya. Test mengembalikan exit code `1` jika ada exception JS.

> Catatan: di Chrome headless dengan SwiftShader, game berjalan sangat lambat (beberapa FPS) karena `dt` di-cap 0.05 detik. Karena itu test gameplay memakai `__bglTest.tick(seconds)` untuk memajukan simulasi game secara deterministik, bukan `sleep` detik nyata.

## Test Hooks

Game mengekspos API kecil di `window` (hanya untuk testing, di bagian bawah `game.html`):

- `__bgl()` — snapshot state: mode, phase, HP, posisi, zona, senjata, kendaraan, airdrop, projectile, revive, dll.
- `__bglEnd(win)` — paksa match selesai (menang/kalah).
- `__bglTest.*`:
  - `tick(seconds, step = 0.05)` — majukan update game tanpa render
  - `land()` — paksa mendarat
  - `god(on = true)` — kebal damage
  - `grenade()` / `airdrop()` / `openAirdrop()`
  - `vehicle(type?)` / `exitVehicle()`
  - `zone()` — mempercepat penyusutan zona
  - `hurt(n)` 
  - `knockAlly()` / `reviveAlly()` / `ally()` 
  - `win()` — bunuh semua bot musuh

Contoh audit cepat:

```powershell
node extract.mjs   # game.html -> check.mjs
node audit.mjs     # daftar fungsi yang dipanggil tapi tidak terdefinisi
```

## Progress & Save

- Semua progress (coin, diamond, level, rank/MMR, skin, clan, battle pass) disimpan di `localStorage` dengan key `bgl_save_v2`.
- Reset progress: menu **Settings → Reset Save** (menghapus save lalu reload).

## Teknologi

- Three.js 0.160.0 (ES module dari CDN)
- HTML/CSS/JavaScript murni, tanpa framework dan tanpa build tool
- Web Audio API untuk semua musik dan SFX (prosedural, tanpa file audio)
- Chrome DevTools Protocol untuk automated testing
