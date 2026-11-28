# Liquid Glass Links

[English](README.md) | **Bahasa Indonesia** | [한국어](README.ko.md)

Halaman *link-in-bio* satu file tanpa dependensi dengan desain Liquid Glass yang terinspirasi dari iOS. Cukup ubah satu objek konfigurasi, unggah ke hosting statis mana pun, dan halaman Anda siap digunakan.

![Lisensi: MIT](https://img.shields.io/badge/license-MIT-blue)
![Single file](https://img.shields.io/badge/single-file-8a5bff)
![Tanpa build](https://img.shields.io/badge/no-build-21d4c4)

## Pratinjau

![Pratinjau](preview.png)

Demo langsung: `https://seozaeah.github.io/REPO`

## Fitur

- **Antarmuka Liquid Glass.** Permukaan kaca transparan dengan tepi berkilau, cahaya sorot yang mengikuti kursor atau titik sentuh, serta refraksi lensa yang sesungguhnya pada browser Chromium desktop.
- **Layar masuk (splash).** Satu layar "klik untuk masuk" memenuhi kebijakan autoplay browser agar musik latar dapat diputar dengan andal.
- **Pemutar musik bergaya Dynamic Island.** Tombol chevron membuka pil musik dengan animasi spring, lengkap dengan tumpukan kartu yang dapat digeser, bilah progres yang dapat digeser, tombol bisu, dan kontrol layar kunci melalui Media Session API. Pil menutup otomatis setelah 8 detik tanpa interaksi, dan tampilannya ringkas di perangkat seluler.
- **Latar belakang fleksibel.** Gunakan gambar, GIF, atau video berulang, atau pertahankan animasi aurora bawaan.
- **Kartu tautan yang dapat dikonfigurasi.** Setiap kartu dapat membuka URL di tab baru atau menyalin teks ke clipboard. Ikon dapat berupa ikon bawaan, SVG kustom, atau gambar dari URL.
- **Responsif dan mudah diakses.** Tata letak mobile-first, mendukung safe area, navigasi keyboard penuh, label ARIA, dan menghormati `prefers-reduced-motion`.
- **Tanpa dependensi.** Satu file HTML tanpa framework dan tanpa proses build. Satu-satunya permintaan eksternal adalah stylesheet Google Fonts (Plus Jakarta Sans).

## Memulai

1. Clone atau unduh repositori ini.
2. Buka `index.html` dan ubah objek `CONFIG`.
3. Buat file `music.json` (lihat bagian [Musik](#musik)).
4. Unggah ke hosting statis (lihat bagian [Deployment](#deployment)).

Struktur proyek minimal:

```
.
├── index.html
├── music.json
└── README.md
```

> **Catatan:** Browser memblokir permintaan `fetch` pada protokol `file://`, sehingga `music.json` tidak dapat dimuat jika halaman dibuka langsung dari disk. Jalankan server lokal dengan `npx serve` atau `python -m http.server`, lalu buka `http://localhost:8000`. Alternatif lain, tuliskan daftar lagu langsung pada `music.fallback`.

## Konfigurasi

Seluruh pengaturan berada dalam satu objek `CONFIG` di dalam `index.html`:

```js
const CONFIG = {
  name:   'Nama Anda',
  handle: '@username',
  avatar: '',                       // URL foto profil. Kosong = huruf inisial
  bio:    'Tagline Anda\nBaris kedua.',   // \n untuk pindah baris

  background: {
    src: '',                        // 'bg.mp4', 'bg.gif', 'bg.jpg' atau URL. Kosong = aurora
    poster: '',                     // Gambar sementara saat video dimuat
    dim: 0.35,                      // 0 sampai 1. Menggelapkan latar agar teks terbaca
    blur: 0                         // Blur tambahan dalam px
  },

  splash: { enabled: true, text: 'klik untuk masuk' },

  music: {
    autoplay: true,
    volume: 0.6,
    url: 'music.json',              // File lokal atau URL raw GitHub
    fallback: []                    // Digunakan jika music.json gagal dimuat
  },

  links: [ /* lihat di bawah */ ]
};
```

### Menambahkan kartu tautan

Salin salah satu blok di dalam `links`, tempel di bawahnya, dan pisahkan setiap blok dengan koma:

```js
{ label: 'TikTok', sub: '@username', action: 'open', value: 'https://tiktok.com/@username',
  icon: 'link', brand: 'linear-gradient(145deg,#25f4ee,#fe2c55)', glow: 'rgba(254,44,85,.5)' },
```

| Field    | Keterangan |
|----------|------------|
| `label`  | Judul kartu |
| `sub`    | Teks pendukung di bawah judul |
| `action` | `'open'` membuka URL di tab baru. `'copy'` menyalin `value` ke clipboard |
| `value`  | URL (untuk `open`) atau teks yang disalin (untuk `copy`) |
| `icon`   | Ikon bawaan: `discord`, `github`, `instagram`, `heart`, atau `link` |
| `img`    | Opsional. URL gambar pengganti ikon. Jika gagal dimuat, `icon` digunakan |
| `brand`  | Warna atau gradien CSS di belakang ikon |
| `glow`   | Warna cahaya saat kartu di-hover atau disentuh (`rgba`) |

Untuk menambahkan ikon SVG kustom, cari `const ICON = {` di `index.html`, tambahkan entri seperti `myicon: '<svg viewBox="0 0 24 24">…</svg>'`, lalu gunakan dengan `icon: 'myicon'`.

## Musik

Daftar putar dimuat dari `music.json`:

```json
[
  {
    "title": "Judul Lagu",
    "artist": "Nama Artis",
    "cover": "https://contoh.com/cover.jpg",
    "mp3": "https://contoh.com/lagu.mp3"
  }
]
```

- Format pembungkus `{ "tracks": [ ... ] }` juga didukung.
- Nama field alternatif didukung: `title`/`name`, `artist`/`artists`, `cover`/`photo`/`image`, dan `mp3`/`src`/`url`.
- `mp3` harus berupa tautan langsung ke file audio.
- File dapat berada di repositori yang sama, atau dirujuk melalui URL raw seperti `https://raw.githubusercontent.com/USERNAME/REPO/main/music.json`.
- Jika tidak ada lagu dari `music.json` maupun `fallback`, pemutar akan disembunyikan secara otomatis.

## Deployment

Karena proyek ini sepenuhnya statis, Anda dapat menghostingnya di mana saja.

**GitHub Pages**
1. Push proyek ke repositori GitHub.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**, lalu pilih `main` dengan folder `/ (root)`.
3. Buka `https://USERNAME.github.io/REPO`.

**Netlify, Cloudflare Pages, Vercel.** Hubungkan repositori atau seret dan lepas folder proyek. Tidak diperlukan perintah build, dan direktori output dapat dikosongkan atau diisi `/`.

## Kompatibilitas Browser

| Fitur | Dukungan |
|-------|----------|
| Kaca CSS (blur, sorotan, tepi berkilau) | Semua browser modern |
| Refraksi lensa pada tepi kaca | Chromium desktop (Chrome, Edge, Brave, dan lainnya) |
| Safari, iOS, Firefox | Kaca CSS standar tanpa refraksi |

Browser tanpa dukungan `backdrop-filter` akan menggunakan permukaan semi-transparan sebagai cadangan.

## Tanya Jawab

**Mengapa musik tidak diputar otomatis?**
Browser mewajibkan interaksi pengguna sebelum audio dapat diputar. Layar masuk (splash) disediakan untuk keperluan ini.

**Video latar tidak diputar di perangkat seluler.**
Gunakan file `.mp4` H.264 berukuran kecil. Video diatur `muted` dan `playsinline` sehingga dapat diputar otomatis di sebagian besar browser seluler.

**Mengapa efek refraksi tidak muncul di Safari?**
Safari belum mendukung filter SVG di dalam `backdrop-filter`, sehingga digunakan kaca CSS standar.

## Kontribusi

Issue dan pull request sangat diterima. Area yang dapat dikembangkan:

- Tema warna tambahan (mode terang, preset aurora)
- Lebih banyak ikon bawaan
- Dukungan multi-bahasa untuk halaman itu sendiri
- Opsi konfigurasi melalui `config.json` terpisah

Jika proyek ini bermanfaat, pertimbangkan untuk memberi bintang.

## Lisensi

Didistribusikan di bawah Lisensi MIT. Lihat file `LICENSE` untuk detailnya.

## Pembuat

Dibuat oleh [seozaeah](https://github.com/seozaeah) pada 28 November 2026.
