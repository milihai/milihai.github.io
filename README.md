# Milih AI

Halaman utama (portal) untuk kumpulan tools AI — desain terinspirasi apple.com:
hero besar, grid kartu tools dengan efek tilt 3D mengikuti gerakan mouse, dan
tautan langsung ke tiap aplikasi (BahanAjarKu, dll).

Ini situs statis murni (1 file `index.html`, tanpa build step), jadi paling
gampang di-deploy pakai **GitHub Pages** — gratis, dan bisa langsung nempel
di domain `zulashary.github.io`.

## Cara Deploy (GitHub Pages)

1. Buka https://github.com/new. Nama repo **harus persis**: `zulashary.github.io`
   (huruf kecil semua, sesuai username GitHub kamu). Pilih **Public**.
2. Di halaman repo yang baru, klik **"uploading an existing file"**, drag
   `index.html` (dan `README.md` kalau mau) → **Commit changes**.
3. Buka **Settings → Pages** di repo itu. Pastikan **Source** diset ke
   **Deploy from a branch**, branch `main`, folder `/ (root)` → **Save**.
4. Tunggu 1-2 menit, lalu buka **https://zulashary.github.io** — halaman
   Milih AI sudah live.

## Menambah tool baru nanti

Cari 2 kartu "Segera Hadir" di `index.html` (dalam `<div class="grid">`),
ganti isinya jadi:

```html
<div class="card">
  <div class="card-panel panel-blue">🎯</div>
  <div class="card-body">
    <div class="card-title">Nama Tool Baru</div>
    <div class="card-desc">Deskripsi singkat tool ini.</div>
    <a class="card-link" href="https://link-ke-app-baru" target="_blank" rel="noopener">
      Buka App →
    </a>
  </div>
</div>
```

Upload ulang `index.html` yang sudah diedit ke repo, commit, selesai —
GitHub Pages otomatis redeploy dalam ~1 menit.
