# KOSKU Admin – Sistem Informasi Pembayaran Kos

Antarmuka web statis siap publikasi untuk sisi **Pemilik Kos (Admin)**.

## Struktur Folder

```
kosku-admin/
├── index.html              ← Entry point utama
├── assets/
│   ├── style.css           ← Semua CSS (variabel, komponen, layout)
│   ├── app.js              ← Semua logika JS & template halaman
│   └── img/
│       ├── logo.svg        ← Logo KOSKU
│       ├── favicon.svg     ← Ikon browser tab
│       └── login-illustration.svg  ← Ilustrasi halaman login
└── README.md
```

## 15 Halaman (Layer)

| # | ID | Nama Halaman |
|---|-----|--------------|
| 1 | login | Login Pemilik |
| 2 | dashboard | Dashboard |
| 3 | penghuni | Data Penghuni |
| 4 | kamar | Data Kamar |
| 5 | cash | Input Pembayaran Cash |
| 6 | transfer | Verifikasi Transfer |
| 7 | laporan | Laporan Pembayaran |
| 8 | tunggakan | Laporan Tunggakan |
| 9 | keluar | Data Penghuni Keluar |
| 10 | pindah | Keluar / Pindah Kamar |
| 11 | notif | Notifikasi |
| 12 | profil | Profil |
| 13 | pengaturan | Pengaturan |
| 14 | infobayar | Informasi Pembayaran |
| 15 | peraturan | Peraturan Kos |

## Cara Publikasi

### Opsi 1 – Buka Lokal
Cukup buka `index.html` di browser modern (Chrome, Firefox, Edge, Safari).

### Opsi 2 – GitHub Pages
1. Push seluruh folder ke repository GitHub
2. Aktifkan GitHub Pages → Settings → Pages → Source: `main` / `root`
3. Akses di `https://<username>.github.io/<repo>/`

### Opsi 3 – Netlify / Vercel
1. Drag & drop folder `kosku-admin/` ke [netlify.com/drop](https://netlify.com/drop)
2. Atau hubungkan Git repo ke Netlify/Vercel untuk auto-deploy

### Opsi 4 – Web Hosting Biasa
Upload semua file ke public_html / htdocs hosting Anda via FTP/cPanel.

## Dependensi Eksternal (CDN)
- **Google Fonts – Inter**: `fonts.googleapis.com`
- **Tabler Icons**: `cdn.jsdelivr.net/npm/@tabler/icons-webfont`

> Jika ingin offline penuh, unduh dan simpan kedua aset tersebut ke dalam folder `assets/`.

## Peraturan No. 1
Diubah menjadi: *"Pembayaran kos dilakukan pada tanggal pertama setiap bulan."*
