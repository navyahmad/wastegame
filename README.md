# ♻️ CIRKULA - Sistem Gamifikasi Pengelolaan Sampah Digital Desa Kepulungan

CIRKULA (WasteGame) adalah sistem manajemen bank sampah digital berbasis web yang mengintegrasikan konsep **gamifikasi** untuk meningkatkan partisipasi warga dalam menjaga kebersihan lingkungan. Aplikasi ini dirancang khusus untuk kebutuhan pengelolaan sampah di tingkat desa, menggunakan studi kasus Desa Kepulungan, Kecamatan Gempol, Kabupaten Pasuruan.

Dengan CIRKULA, warga dapat menyetorkan sampah non-organik untuk dikonversi menjadi tabungan digital yang dapat digunakan untuk bayar iuran kesehatan (BPJS) atau dicairkan tunai, sementara pemerintah desa/admin dapat melacak dan menjual kembali data kemasan plastik ke produsen melalui inisiatif **EPR (Extended Producer Responsibility)**.

---

## 🚀 Fitur Utama Berdasarkan Peran (Role)

### 1. 👥 Dashboard Warga Desa
* **Gamifikasi Level & Progress**: Warga memiliki profil petualang lingkungan (misal: *Eco Warrior*) dengan indikator progres pengumpulan sampah untuk mendorong motivasi berkelanjutan.
* **Tabungan Sampah Digital**: Menampilkan riwayat saldo tabungan dari hasil penyetoran sampah secara transparan.
* **Integrasi BPJS Kesehatan**: Konversi saldo tabungan secara instan untuk membayar iuran BPJS Kesehatan (Kelas 3: Rp42.000/bulan) dengan paket pilihan 1, 3, 6, hingga 12 bulan.
* **Leaderboard Antar-Dusun**: Kompetisi sehat bulanan antar 5 dusun (Krajan, Sumberejo, Ngemplak, Tambakrejo, Kedungbanteng) dengan hadiah persentase bonus bunga tabungan bagi warga dusun pemenang.
* **Pencapaian & Badge**: Sistem penghargaan visual seperti lencana *"🌱 Pemula Hijau"*, *"🏆 Pengumpul Aktif"*, dan *"🦸 Pahlawan Plastik"*.
* **Informasi Harga Sampah**: Pemantauan harga sampah non-organik per kilogram yang diperbarui secara berkala.

### 2. 🏦 Dashboard Bank Sampah (Operator)
* **Kas Operasional**: Memantau ketersediaan dana tunai bank sampah untuk transaksi warga.
* **Pencatatan Setoran Elektronik**: Formulir input setoran sampah timbangan digital yang mendukung pencatatan untuk **Warga Terdaftar** (saldo masuk ke aplikasi) maupun **Tamu** (dibayar tunai di tempat).
* **Kelola Stok Gudang & Penjualan Industri**: Pencatatan inventaris sampah masuk-keluar dan pencatatan transaksi penjualan bulk sampah daur ulang ke mitra pabrik/industri besar.
* **Sistem Peringatan Kapasitas**: Notifikasi otomatis apabila stok sampah di gudang telah mencapai 80% dari total kapasitas tampung.

### 3. 👑 Dashboard Admin Platform (Super Admin)
* **Analisis Data & Pertumbuhan**: Statistik makro mengenai jumlah warga aktif, total sampah terkumpul, profitabilitas operasional, serta grafik pertumbuhan bulanan.
* **Manajemen Quest & Challenge**: Kontrol penuh untuk membuat, memperbarui, atau menonaktifkan tantangan berhadiah (misal: *"Kumpulkan 10kg Plastik dalam Seminggu"*) untuk meningkatkan keaktifan warga.
* **EPR (Extended Producer Responsibility) Management**:
  * Mengelompokkan dan mencatat berat sampah kemasan berdasarkan merek produsen (seperti Aqua, Unilever, Indofood, Mayora, Wings).
  * Menyediakan inventarisasi data kemasan bermerek yang siap dijual kembali kepada produsen terkait untuk membantu mereka memenuhi regulasi kepatuhan lingkungan pemerintah.
  * Dilengkapi simulator penawaran harga data dan formulir negosiasi bisnis.
* **System Log & Security**: Pemantauan aktivitas operator dan sistem secara real-time guna mencegah fraud.

---

## 🛠️ Tech Stack & Dependencies

* **Frontend Library**: [React 19](https://react.dev/)
* **Build Tool**: [Vite 7](https://vite.dev/)
* **Styling**: [Tailwind CSS v3](https://tailwindcss.com/)
* **Animations**: [Framer Motion](https://www.framer.com/motion/)
* **Routing**: [React Router DOM v7](https://reactrouter.com/)
* **Icons**: [React Icons](https://react-icons.github.io/react-icons/)

---

## 📁 Struktur Folder Project

```bash
src/
├── assets/          # Aset gambar, logo, dan file statis
├── components/      # Komponen UI modular
│   ├── Charts/      # Komponen visualisasi data
│   ├── Dashboard/   # Komponen pendukung dashboard (StatCard, dll.)
│   ├── Gamification/# Komponen level progres dan lencana reward
│   ├── Layout/      # Layout bersama seperti Header & Sidebar per role
│   └── UI/          # Komponen dasar (Card, Button, dll.)
├── data/            # Data dummy/mockup sistem (dummyData.js)
├── pages/           # Halaman utama aplikasi (Dashboards, Settings, Login)
├── App.css          # CSS global aplikasi
├── App.jsx          # Konfigurasi Router & Route Switch
├── index.css        # Konfigurasi Tailwind CSS
└── main.jsx         # Entry point aplikasi React
```

---

## 💻 Cara Menjalankan Project Secara Lokal

### Prerequisites
Pastikan Anda sudah menginstal **Node.js** (versi 18 ke atas disarankan) dan **npm** di komputer Anda.

### 1. Clone & Masuk ke Direktori
```bash
git clone <url-repo-anda>
cd wastegame
```

### 2. Install Dependencies
Instal semua modul pendukung yang terdaftar di `package.json`:
```bash
npm install
```

### 3. Jalankan Mode Development
Jalankan server lokal untuk melihat perubahan secara real-time:
```bash
npm run dev
```
Buka peramban (browser) Anda dan akses alamat default: `http://localhost:5173`

### 4. Build untuk Production
Untuk mengompilasi dan mengoptimalkan aplikasi sebelum dideploy ke server production:
```bash
npm run build
```

---

## 👤 Kredensial Login Demo
Aplikasi ini dilengkapi dengan data mockup bawaan untuk mempermudah demonstrasi tanpa memerlukan integrasi database nyata. Pada halaman login, Anda dapat mengklik tombol masuk instan pada masing-masing peran:

1. **Warga Desa**: Masuk sebagai **Budi Santoso**
2. **Bank Sampah**: Masuk sebagai operator **Bank Sampah Kepulungan**
3. **Admin Platform**: Masuk sebagai **Admin Utama**
