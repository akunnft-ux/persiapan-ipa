# BioLab SAS 2026/2027 — Persiapan IPA

Aplikasi web statis untuk persiapan **Sumatif Akhir Semester (SAS) IPA 2026/2027**. Seluruh konten berjalan di sisi klien (tanpa backend) dan progres belajar disimpan otomatis di `localStorage` peramban.

## Fitur

- **Dashboard** — peta 20 indikator kisi-kisi, progres penguasaan, dan target ≥ 90%.
- **Materi Interaktif** — 20 kartu topik dengan ilustrasi SVG, filter topik, dan pencarian kata kunci.
- **Laboratorium Simulasi** — simulator mikroskop (okuler/objektif/fokus), perbandingan sel tumbuhan vs sel hewan, dan perancang menu sarapan.
- **Kuis SAS** — bank soal dengan pembahasan, mode semua indikator / indikator lemah / 10 soal acak, serta ringkasan hasil.
- **Mode gelap/terang** dan tata letak responsif (mobile-first).
- **Tanpa build step** — satu file `index.html`, siap di-hosting statis.

## Menjalankan Secara Lokal

Tidak butuh Node.js atau proses build. Jalankan server statis dari folder ini:

```bash
cd persiapan-ipa
python3 -m http.server 8080
```

Buka <http://localhost:8080/>.

> Membuka `index.html` langsung lewat `file://` juga bisa, tetapi server lokal lebih mendekati kondisi hosting dan menghindari batasan peramban tertentu.

## Deploy ke GitHub Pages

### Opsi A — GitHub Actions (disarankan)

Workflow sudah tersedia di `.github/workflows/deploy.yml`.

1. Buat repository baru di GitHub, misalnya `persiapan-ipa`.
2. Push folder ini ke branch `main`.
3. Buka **Settings → Pages**, lalu pada **Build and deployment → Source** pilih **GitHub Actions**.
4. Setiap push ke `main`, workflow akan menerbitkan situs otomatis.
5. Situs tersedia di `https://<username>.github.io/persiapan-ipa/`.

### Opsi B — Deploy dari branch

1. Push folder ini ke branch `main`.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Situs tersedia di `https://<username>.github.io/persiapan-ipa/`.

File `.nojekyll` sudah disertakan agar GitHub Pages tidak memproses situs dengan Jekyll.

### Push pertama (contoh)

```bash
cd persiapan-ipa
git init -b main
git add .
git commit -m "Deploy BioLab SAS IPA 2026/2027"
git remote add origin https://github.com/<username>/persiapan-ipa.git
git push -u origin main
```

## Struktur Proyek

```
persiapan-ipa/
├── .github/workflows/deploy.yml   # deploy otomatis ke GitHub Pages
├── .nojekyll                      # matikan pemrosesan Jekyll
├── .gitignore
├── LICENSE
├── README.md
└── index.html                     # seluruh aplikasi (HTML + CSS + JS)
```

## Catatan Teknis

- Tailwind CSS dimuat dari CDN (`cdn.tailwindcss.com`) dan font dari Google Fonts, sehingga halaman memerlukan koneksi internet saat pertama kali dibuka.
- Semua data kisi-kisi, materi, dan soal tertanam di dalam `index.html`; tidak ada API atau database.
- Progres disimpan di `localStorage` dengan kunci `biolab_sas_2026_state_v1`. Menghapus data situs di peramban akan mengatur ulang progres.
- Semua aset inti bersifat relatif/inline, sehingga aman di-host pada sub-path seperti `/<nama-repo>/`.
