# 📚 TIScriptBE Portal

[![Stars](https://img.shields.io/github/stars/rsvmusabb/TIScript-Web)](https://github.com/rsvmusabb/TIScript-Web/stargazers)
[![Forks](https://img.shields.io/github/forks/rsvmusabb/TIScript-Web)](https://github.com/rsvmusabb/TIScript-Web/network/members)

Portal dokumentasi script automasi dan bot. Dibangun dengan Astro dan Starlight, isinya panduan yang ditulis rapi supaya script bisa dipasang dan dijalankan tanpa menebak.

## ✨ Teknologi

- 🚀 **Astro 7** sebagai fondasi situs statis
- 🌟 **Starlight 0.41** untuk tema dokumentasi
- 📝 **MDX** untuk halaman panduan
- 🖼️ **Sharp** untuk olah gambar

## 📖 Isi Portal

- **Neural WA Bot** (`/guides/wabot/`): dokumentasi bot WhatsApp berbasis AI (Gemini dan ElevenLabs) dari repo [dhoells-wabot](https://github.com/rsvmusabb/dhoells-wabot).

Script yang didokumentasikan di sini memegang beberapa prinsip: tanpa hardcode API key, arsitektur modular, failover antar AI, dan pembatas laju supaya server aman dari spam.

## 🗂️ Struktur

```
.
├── public/            # aset statis (favicon, dll)
├── src/
│   ├── assets/        # gambar untuk halaman
│   ├── content/
│   │   └── docs/      # halaman dokumentasi (.mdx)
│   └── content.config.ts
├── astro.config.mjs   # judul, sidebar, link GitHub
├── package.json
└── tsconfig.json
```

Halaman baru tinggal ditambah sebagai file `.mdx` di `src/content/docs/`, lalu didaftarkan di `sidebar` pada `astro.config.mjs`.

## 🛠️ Perintah

| Perintah          | Fungsi                                      |
| :---------------- | :------------------------------------------ |
| `npm install`     | Install dependensi                          |
| `npm run dev`     | Jalankan dev server di `localhost:4321`     |
| `npm run build`   | Build situs statis ke `./dist/`             |
| `npm run preview` | Lihat hasil build sebelum deploy          |
| `npm run astro`   | Jalankan perintah Astro CLI                 |

Butuh Node.js minimal v20 untuk portal ini. Bot WhatsApp yang didokumentasikan butuh Node.js minimal v22 (lihat panduan Neural WA Bot).
