# Ruang Belajar Ekonomi — Economy Pocket Learning

Media belajar mandiri berbasis web untuk siswa SMA kelas 10, 11, dan 12 yang mencakup materi Ekonomi, Akuntansi Dasar, hingga Perpajakan. Seluruh aplikasi dikemas dalam satu berkas `index.html` mandiri tanpa memerlukan backend atau API eksternal, sehingga sangat mudah dijalankan secara lokal maupun dipublikasikan melalui **GitHub Pages**.

---

## ✨ Fitur Utama

- **Dashboard Progress Belajar:** Menampilkan persentase penyelesaian materi secara keseluruhan dan per jenjang kelas, nilai evaluasi tertinggi, serta riwayat skor terakhir.
- **Penyimpanan Lokal Otomatis (`localStorage`):** Seluruh progres belajar (tanda selesai bab, riwayat nilai kuis, dan daftar soal yang masih salah) tersimpan otomatis di perangkat pengguna tanpa perlu login.
- **Materi Terstruktur (Kelas 10, 11, dan 12):** Dilengkapi ringkasan konsep, rumus penting (`formula-box`), tabel perbandingan, contoh perhitungan, serta tombol tandai selesai belajar.
- **Literasi HOTS (6 Studi Kasus):** Latihan bernalar kritis (level kognitif C4–C6) berbasis wacana dan tabel data ekonomi nyata lengkap dengan kunci jawaban dan pembahasan interaktif yang dapat dibuka/tutup.
- **Bank Soal & Simulasi Evaluasi (36 Soal):**
  - Pilihan cakupan materi: **Semua Kelas**, **Kelas 10**, **Kelas 11**, atau **Kelas 12** (masing-masing 12 soal).
  - Pilihan jumlah soal evaluasi: **10**, **20**, atau **30** butir soal.
  - Pengacakan urutan soal dan posisi pilihan jawaban (A–E) di setiap sesi menggunakan algoritma *Fisher-Yates Shuffle*.
  - Penilaian otomatis, predikat nilai, dan pembahasan lengkap untuk setiap nomor.
  - **Fitur Ulangi Soal Salah:** Mengumpulkan soal yang dijawab salah pada evaluasi sebelumnya untuk dilatih ulang secara khusus.
- **Antarmuka Modern & Responsif:** Nyaman diakses melalui ponsel, tablet, maupun desktop dengan navigasi yang rapi, notifikasi *toast*, dan modal konfirmasi kustom.

---

## 📚 Cakupan Materi

### 📘 Kelas 10 — Dasar Ilmu Ekonomi & Pasar (7 Bab)
1. Konsep Dasar Ilmu Ekonomi (Kelangkaan & Biaya Peluang)
2. Masalah dan Sistem Ekonomi
3. Pelaku dan Kegiatan Ekonomi (*Circular Flow*)
4. Permintaan, Penawaran, dan Keseimbangan Pasar
5. Lembaga Jasa Keuangan (OJK, Perbankan, Pasar Modal, IKNB)
6. Bank Sentral, Sistem dan Alat Pembayaran
7. Badan Usaha dalam Perekonomian (BUMN, BUMD, BUMS, Koperasi)

### 📗 Kelas 11 — Ekonomi Makro & Kebijakan (7 Bab)
1. Badan Usaha & Perhitungan SHU Koperasi
2. Pendapatan Nasional dan Kesenjangan Ekonomi (Kurva Lorenz & Koefisien Gini)
3. Pertumbuhan dan Pembangunan Ekonomi (IPM)
4. Ketenagakerjaan (TPAK, TPT, Jenis Pengangguran)
5. Indeks Harga dan Inflasi
6. Kebijakan Moneter dan Kebijakan Fiskal
7. Kerjasama Ekonomi Internasional

### 📙 Kelas 12 — Akuntansi, Fiskal & Global (4 Bab)
1. Persamaan Dasar Akuntansi & Laporan Keuangan
2. APBN dan APBD
3. Perpajakan (PPh Pasal 21, PBB, dan PPN)
4. Ekonomi Internasional (Teori Perdagangan & Kurs Valuta Asing)

---

## 🛠️ Teknologi yang Digunakan

- **HTML5** (Arsitektur *single-file* / satu berkas)
- **Tailwind CSS** (melalui CDN)
- **Vanilla JavaScript** (Manajemen state, pengacakan soal, dan `localStorage`)
- **Google Fonts** (`Inter`)
- **Custom Inline SVG** untuk logo aplikasi

---

## 🚀 Cara Menjalankan & Publikasi

### Menjalankan Secara Lokal
1. Clone atau unduh repository ini:
   ```bash
   git clone https://github.com/<username-anda>/<nama-repository>.git
   ```
2. Buka berkas `index.html` langsung menggunakan browser modern (Chrome, Edge, Firefox, atau Safari). Tidak diperlukan instalasi dependensi atau server lokal.

### Publikasi ke GitHub Pages
1. Unggah `index.html` dan `README.md` ke repository GitHub Anda.
2. Masuk ke menu **Settings** > **Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan GitHub Pages Anda aktif dan siap dibagikan.

---

## 📄 Lisensi

Silakan sesuaikan bagian ini dengan lisensi yang Anda inginkan (misalnya [MIT License](https://opensource.org/licenses/MIT)) jika repository bersifat terbuka untuk umum.