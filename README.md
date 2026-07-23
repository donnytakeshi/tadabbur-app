# Tadabbur

Kartu kutipan ayat Al-Qur'an + murotal, dan fitur FQ untuk membuat quote card kustom. Progressive Web App — bisa dibuka langsung di browser atau di-install ke home screen (Add to Home Screen).

## Struktur

- `www/index.html` — halaman utama, generator kartu ayat (live dari api.alquran.cloud)
- `www/quran.html` — daftar surah + pemutar murotal
- `www/fq.html` — fitur FQ, quote card kustom manual
- `www/manifest.json` — manifest PWA
- `www/service-worker.js` — cache app shell, network-first untuk API

## Menjalankan lokal

```bash
cd www
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080`. Service worker & "Add to Home Screen" butuh HTTPS atau localhost.

## Deploy

Static hosting apa saja bisa (Netlify, Vercel, GitHub Pages, Cloudflare Pages) — arahkan root ke folder `www/`.
