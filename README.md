# Sistem Clocking Pekerja (PWA)

Pakej Progressive Web App (PWA) sedia dipasang pada telefon pintar (Android & iOS). Semua data disimpan secara tempatan (`localStorage`) pada peranti pengguna dan aplikasi boleh berfungsi **tanpa sambungan internet** selepas dipasang.

## Kandungan Fail
- `index.html` — Aplikasi utama Clocking System
- `manifest.json` — Konfigurasi pemasangan PWA (nama, ikon, warna tema)
- `sw.js` — Service Worker untuk sokongan luar talian (offline cache)
- `icons/icon-192.png` & `icons/icon-512.png` — Ikon skrin utama telefon

## Cara Host & Pasang di Telefon
Untuk membolehkan telefon memasang PWA, fail ini mesti dihoskan melalui **HTTPS** (contohnya GitHub Pages, Netlify Drop, atau Vercel):

1. Muat naik keseluruhan folder ini ke **Netlify Drop** (`https://app.netlify.com/drop`), **Vercel**, atau **GitHub Pages**.
2. Buka pautan HTTPS yang diberikan melalui pelayar telefon anda.
3. **Android (Chrome):** Tekan butang **"Pasang Aplikasi"** di bahagian atas atau menu `⋮` → **Add to Home screen / Install app**.
4. **iPhone (Safari):** Tekan ikon **Kongsi (Share)** → **Add to Home Screen**.

*Nota: Data dalam versi ini disimpan secara tempatan pada setiap telefon (tiada pelayan pangkalan data berpusat). Anda boleh eksport rekod ke CSV pada bila-bila masa melalui tab Rekod.*
