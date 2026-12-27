# Panduan Instalasi & Aktivasi Lisensi — Cetakin ID (Kartu Pelajar & ID Card `.exe`)

Panduan ini khusus bagi **pembeli** yang menggunakan file installer tertutup **`Cetakin-Kartu-Pelajar-Setup.exe`** di komputer Windows 10/11 (tanpa perlu install Node.js atau coding manual).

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
1. Klik dua kali file **`Cetakin-Kartu-Pelajar-Setup.exe`**.
   - Jika muncul peringatan Windows SmartScreen (*Windows protected your PC*), klik **More info → Run anyway** (normal untuk installer aplikasi lokal baru tanpa sertifikat berbayar).
2. Lokasi instalasi default: `%LOCALAPPDATA%\CetakinKartuPelajar\`.
3. Pastikan centang **"Jalankan aplikasi setelah instalasi selesai"** aktif, lalu klik **Install Sekarang**.
4. Tunggu hingga proses ekstraksi selesai. Shortcut **Cetakin Kartu Pelajar** otomatis dibuat di **Desktop** dan **Start Menu**.

---

## 3. Aktivasi Lisensi Pertama Kali (Wajib Online)
1. Saat pertama kali terbuka, aplikasi otomatis menampilkan halaman **Aktivasi Lisensi**.
2. Pastikan komputer terhubung ke internet.
3. Masukkan **Kode Lisensi** Anda (contoh: `SEKOLAH-2026-XXXXX` atau `CETAK-2026-XXXXX`), lalu klik **Aktifkan Lisensi Sekarang**.
4. Sistem memverifikasi kode lisensi & kuota perangkat ke server resmi.
5. Setelah berhasil, bukti aktivasi tersimpan terenkripsi secara lokal di komputer Anda. **Mulai saat itu, aplikasi berjalan 100% OFFLINE tanpa perlu internet lagi!**

---

## 4. Wizard Setup Awal & Penggunaan Harian
1. **Akun Admin Pertama:** buat nama, username, email, dan password kuat (minimal 8 karakter, huruf + angka).
2. **Identitas Sekolah:** isi nama sekolah, NPSN, alamat, kepala sekolah, NIP, serta unggah logo, TTD transparan, dan stempel (opsional).
   - *Pada Paket Sekolah, Nama Sekolah & NPSN dikunci setelah setup selesai sesuai lisensi 1 instansi.*
   - *Pada Paket Jasa Cetak & Terima Beres, identitas sekolah dapat diubah bebas untuk banyak klien.*
3. **Kunci ID Unik Siswa:** default `nis` (opsi `nisn` atau custom).
4. **Konfirmasi QR & DPI:** pilih mode default QR (`json_selected`, `url_column`, atau `off`), resolusi cetak (`300 DPI`), lalu selesai.
5. Untuk membuka kembali aplikasi di hari berikutnya, cukup klik shortcut **Cetakin Kartu Pelajar** di Desktop. Aplikasi berjalan diam di system tray (klik kanan ikon tray untuk *Buka Aplikasi*, *Buka Folder Data & Backup*, atau *Tutup Aplikasi*).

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
- **Uninstall aman:** jalankan `Uninstall.exe` di folder instalasi. Folder `data/` (database siswa & arsip backup) **tidak ikut terhapus** demi keamanan data Anda.
