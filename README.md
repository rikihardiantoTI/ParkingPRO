<div align="center">

# ParkirPro

**Sistem manajemen parkir berbasis web.**

<img src="https://skillicons.dev/icons?i=html,css,js" alt="Tech stack" />

</div>

ParkirPro adalah aplikasi web untuk mengelola operasional parkir: memantau
slot kosong dan terisi secara real-time, mencatat kendaraan masuk dan keluar,
menghitung tarif otomatis, hingga membuat laporan pendapatan.

## Fitur utama

- **Dashboard monitoring** — total slot, slot kosong/terisi, occupancy rate,
  dan pendapatan hari ini
- **Grafik** occupancy harian dan pendapatan 7 hari terakhir (Chart.js)
- **Input kendaraan masuk** — nomor polisi, tipe kendaraan (motor/mobil),
  pemilihan slot, dan QR code
- **Checkout & pembayaran** — perhitungan durasi dan biaya otomatis,
  pembayaran QRIS, dan cetak struk
- **Manajemen lantai & slot** — tambah lantai khusus motor/mobil dan tambah
  baris slot sesuai kebutuhan
- **Riwayat transaksi** — filter tanggal, pencarian nomor polisi, ekspor
  CSV dan PDF
- **Pengaturan tarif** — tarif per jam motor/mobil dan biaya minimum

## Teknologi

- HTML, CSS, JavaScript (tanpa framework)
- Chart.js untuk grafik, qrcode untuk QR code
- Penyimpanan data lokal di browser (localStorage)

## Menjalankan

Tidak perlu instalasi atau build. Clone repository ini lalu buka `index.html`
di browser, atau jalankan server statis sederhana:

```bash
git clone https://github.com/rikihardiantoTI/ParkingPRO.git
cd ParkingPRO
# buka index.html, atau:
npx serve .
```

Login demo: username `admin`, password `admin123`.

## Struktur proyek

```text
ParkingPRO/
├── index.html      # Halaman utama aplikasi
├── css/            # Stylesheet
├── js/
│   ├── app.js          # Logika utama & navigasi
│   ├── parking.js      # Manajemen slot parkir
│   ├── transaction.js  # Transaksi & pembayaran
│   └── storage.js      # Penyimpanan data lokal
└── assets/         # Logo dan aset gambar
```

## Catatan

Proyek ini dibuat sebagai tugas UAS. Data tersimpan lokal di browser dan
belum terhubung ke backend, sehingga cocok sebagai prototipe dan bahan
pembelajaran sistem manajemen parkir.
