# Verifikasi Petugas — Sensus Ekonomi 2026 (SOBAT BPS)

Halaman web statis untuk verifikasi petugas lapangan Sensus Ekonomi 2026.
Saat QR Code pada kartu tugas mitra di-scan, halaman terbuka dan menampilkan
data petugas yang bersangkutan.

URL publik: **https://bpsbuleleng.github.io/Petugas-SE2026/**

## Cara kerja

- `index.html` membaca parameter `?id=<TOKEN>` dari URL lalu menampilkan
  kartu verifikasi mitra terkait. `TOKEN` adalah string acak (bukan SOBAT ID).
- Tanpa `?id=`, halaman menampilkan daftar seluruh mitra (untuk pratinjau).
- Kartu hanya menampilkan **nama** dan **penugasan** — SOBAT ID, email, dan
  no. telp sengaja tidak ditampilkan.
- Data petugas tersimpan dalam satu tempat: blok
  `<script id="officers-data">` di dalam `index.html`.

## Generate QR Code (lokal, tidak di-push)

```bash
pip install "qrcode[pil]"
python generate_qr.py
```

Hasilnya berupa `qr/<TOKEN>.png` (satu per mitra). **Folder `qr/` inilah
yang di-push ke GitHub**, sedangkan `generate_qr.py` diabaikan oleh `.gitignore`.

Jika URL GitHub Pages berubah, ubah `BASE_URL` di `generate_qr.py` lalu
jalankan ulang, atau:

```bash
python generate_qr.py https://username.github.io/repo/
```

## Deploy ke GitHub Pages

1. Push `index.html` dan folder `qr/` ke repo.
2. Settings → Pages → Source: `main` / root.
3. Tunggu beberapa menit, situs aktif di URL di atas.

## Menambah / mengubah mitra

Edit blok `officers-data` di `index.html`, lalu jalankan ulang
`python generate_qr.py` untuk memperbarui QR Code.
