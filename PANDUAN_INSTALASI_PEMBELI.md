# Panduan Instalasi, Demo 24 Jam & Aktivasi Lisensi — Cetakin ID (`.exe`)

Panduan ini khusus bagi **pembeli** yang menggunakan file installer tertutup **`Cetakin-ID-Setup.exe`** di komputer Windows 10/11 (tanpa perlu install Node.js atau coding manual).

---

## 1. Prasyarat
- **Windows 10 / 11** (64-bit).
- Browser **Google Chrome** atau **Microsoft Edge** terbaru.
- **Koneksi internet aktif hanya 1× saat aktivasi lisensi pertama kali.**
- **Kode Lisensi Resmi** yang Anda terima dari penjual:
  - `SEKOLAH-...` (*Paket Sekolah* — 1 instansi/sekolah, 1 perangkat)
  - `CETAK-...` (*Paket Jasa Cetak / Percetakan* — multi-klien, 2 perangkat)
  - `BERES-...` (*Paket Terima Beres* — multi-klien + bantuan instalasi remote, 2 perangkat)

---

## 2. Langkah Instalasi
1. Klik dua kali file **`Cetakin-ID-Setup.exe`** (berikon **Cetakin ID** hijau–emas).
   - Jika muncul peringatan Windows SmartScreen (*Windows protected your PC*), klik **More info → Run anyway** (normal untuk installer aplikasi lokal baru tanpa sertifikat berbayar).
2. Lokasi instalasi default: `%LOCALAPPDATA%\CetakinID\`.
3. Pastikan centang **"Jalankan Cetakin ID setelah instalasi selesai"** aktif, lalu klik **Install Sekarang**.
4. Tunggu hingga proses ekstraksi selesai. Shortcut berikon **Cetakin ID** otomatis dibuat di **Desktop** dan **Start Menu → Cetakin ID** (lengkap dengan menu **Uninstall Cetakin ID**).

---

## 3. Coba Demo Gratis (24 Jam) atau Aktivasi Lisensi (Wajib Online 1×)
1. Saat pertama kali terbuka, aplikasi menampilkan halaman **Aktivasi Lisensi**.
2. Pastikan komputer terhubung internet:
   - **Sudah punya kode lisensi:** masukkan kode (`SEKOLAH-...` / `CETAK-...` / `BERES-...`) lalu klik **Aktifkan Lisensi Sekarang**. Setelah aktif, aplikasi berjalan **100% offline**!
   - **Ingin coba dulu:** klik **Coba Demo Gratis (24 Jam)** *(1× per perangkat; batasan demo: maks **5 siswa**, **1 template**, cetak maks **2 kartu** 150 DPI ber-watermark, tanpa backup ZIP)*. Setelah 24 jam berakhir, masukkan kode lisensi resmi untuk melanjutkan — data percobaan Anda tetap aman!

---

## 4. Wizard Setup Awal & Penggunaan Harian
1. **Akun Admin Pertama:** buat nama, username, email, dan password kuat (minimal 8 karakter, huruf + angka).
2. **Identitas Sekolah:** isi nama sekolah, NPSN, alamat, kepala sekolah, NIP, serta unggah logo, TTD transparan, dan stempel (opsional).
   - *Pada Paket Sekolah, Nama Sekolah & NPSN dikunci setelah setup selesai sesuai lisensi 1 instansi.*
   - *Pada Paket Jasa Cetak & Terima Beres, identitas sekolah dapat diubah bebas untuk banyak klien.*
3. **Kunci ID Unik Siswa:** default `nis` (opsi `nisn` atau custom).
4. **Konfirmasi QR & DPI:** pilih mode default QR (`json_selected`, `url_column`, atau `off`), resolusi cetak (`300 DPI`), lalu selesai.
- Untuk membuka kembali aplikasi di hari berikutnya, cukup klik ikon **Cetakin ID** di Desktop atau Start Menu. Aplikasi berjalan diam di system tray (klik kanan ikon tray untuk *Buka Cetakin ID*, *Buka Folder Data & Backup*, *Uninstall Cetakin ID*, atau *Tutup Aplikasi*).

---

## 5. Orientasi Kartu (Landscape & Portrait), Cetak PDF & Backup
- **Desainer Kartu (`/designer`):** klik tombol **Landscape (`85.6 × 54 mm`)** untuk kartu pelajar/anggota, atau **Portrait (`54 × 85.6 mm`)** untuk **ID Card** kantor/panitia/event. Sistem otomatis menawarkan layout preset rapi sesuai orientasi!
- **Cetak CR80 (`/print`):** pilih orientasi (*Ikuti Template* / *Landscape* / *Portrait* — pada Portrait A4 otomatis muat **3×3 = 9 ID Card/lbr**), gunakan tombol **Media Cetak Sistem** atau **Simpan PDF (300 / 400 DPI)** agar ukuran terkunci presisi.
- Atur **Margin & Jarak Horizontal/Vertikal** sesuai kebutuhan gunting/laminasi (tersedia preset *Standar Rapi 10/lbr*, *Lega Mudah Gunting 8/lbr*, dan *Lipat Tengah Rapat 10/lbr*).
- Saat mencetak PDF, selalu pilih skala **Actual Size / 100%**.
- Lakukan backup rutin di menu **Backup & Restore** (simpan file `.zip` ke flashdisk/cloud pribadi).

---

## 6. Pemecahan Masalah & Ganti Perangkat
- **Gagal aktivasi (offline / timeout):** periksa koneksi internet/firewall, lalu coba klik ulang.
- **Kuota perangkat penuh (`DEVICE_LIMIT`):** hubungi penjual untuk mereset perangkat lama sebelum mengaktifkan di laptop baru.
- **Uninstall mudah & aman:** buka **Windows Settings → Apps → Cetakin ID → Uninstall**, atau lewat **Start Menu → Cetakin ID → Uninstall Cetakin ID**, atau klik kanan ikon tray. Folder `data/` (database siswa & arsip backup) **tidak ikut terhapus** demi keamanan data Anda.
