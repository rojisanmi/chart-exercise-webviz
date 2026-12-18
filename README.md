# chart-pertamaku

Dashboard Chart.js (bar, line, pie) — HTML statis, siap deploy ke Vercel.

## Deploy (Cara A – Dashboard)
1. Buat repo GitHub `chart-pertamaku` → "uploading an existing file" → upload `index.html` dan `.gitignore` → Commit.
2. vercel.com → Continue with GitHub → Add New → Project → pilih repo → Deploy (tanpa build command).
3. Klik Visit, buka URL di smartphone, lalu share di grup kelas.

## Deploy (Cara B – Terminal)
    npm install -g vercel
    cd chart-pertamaku
    vercel login
    vercel --prod

## Environment Variables
Rahasia disimpan di `.env` (lokal, sudah ada di `.gitignore`) dan di Vercel:
Dashboard → Project → Settings → Environment Variables → Add → Save → Redeploy.
