# Suraloka Zoo Yogyakarta — Website Profil & Informasi Wisata

Website informasi wisata edukasi **Suraloka Interactive Zoo** yang berlokasi di kawasan wisata Kaliurang, Kabupaten Sleman, Daerah Istimewa Yogyakarta. Proyek ini dikembangkan menggunakan **HTML5 dan CSS3 native** sebagai pemenuhan **Tugas Besar Mata Kuliah Pengembangan Web dan Mobile**.

---

## 1. Deskripsi Proyek

**Suraloka Zoo Yogyakarta** merupakan destinasi wisata keluarga yang memadukan konsep kebun binatang interaktif, edukasi satwa, serta wahana rekreasi alam di kaki Gunung Merapi. Website statis ini dirancang untuk menyajikan informasi terpadu kepada calon pengunjung mengenai profil tempat wisata, katalog kategori satwa, jadwal acara (*event*), rincian harga tiket, jam operasional, hingga panduan lokasi dan kontak.

Seluruh antarmuka dibangun murni menggunakan **HTML5 dan CSS3 native** tanpa bergantung pada *framework* CSS eksternal (seperti Bootstrap atau Tailwind CSS) untuk menguji pemahaman struktur dokumen web semantik, tata letak responsif, serta perancangan antarmuka dari nol.

---

## 2. Informasi Mata Kuliah & Anggota Kelompok

| Keterangan | Detail |
| :--- | :--- |
| **Mata Kuliah** | Pengembangan Web dan Mobile |
| **Jenis Proyek** | Tugas Besar |
| **Studi Kasus** | Suraloka Interactive Zoo, Kaliurang, Yogyakarta |
| **Teknologi Utama** | HTML5 Native & CSS3 Native |
| **Program Studi** | Informatika — Universitas Teknologi Yogyakarta |

### Anggota Kelompok
1. Muhammad Fauzan Habibie
2. Salwa Septiana Cahyani
3. Salma Mafatihur Rizqi
4. Bayur Alam Semeru
5. Sifa Rahmawati
6. Juan Pria Ramadhani
7. Aron Seven Taly
8. Ardiansyah Egy Saputro
9. Wahyu Widodo
10. William Anders Narahajaan
11. Muhammad Cavan Rijal Fawwaz
12. Pradipta Ady Raharja

---

## 3. Halaman & Fitur Utama Website

- **Beranda (`index.html`)**
  - *Hero section* dengan pengenalan singkat Suraloka Interactive Zoo Yogyakarta.
  - Navigasi utama antarhalaman yang responsif dan mudah diakses.
  - Sorotan keunggulan wisata edukasi keluarga, jam operasional, serta informasi tiket masuk di kawasan Kaliurang.
- **Katalog Satwa (`hewan.html` & Halaman Kategori)**
  - Halaman indeks satwa yang terhubung ke lima kategori spesifik: **Mamalia** (`mamalia.html`), **Unggas** (`unggas.html`), **Reptil** (`reptil.html`), **Amfibi** (`amfibi.html`), dan **Ikan** (`ikan.html`), lengkap dengan foto serta deskripsi tiap satwa.
- **Event & Wahana (`event.html`)**
  - Informasi kegiatan tematik, pertunjukan edukasi satwa, serta wahana rekreasi pengunjung di kawasan Suraloka Zoo.
- **Lokasi & Kontak (`kontak.html`)**
  - Alamat lengkap di **Jl. Boyong No. 97, Kaliurang, Hargobinangun, Kec. Pakem, Kabupaten Sleman, Daerah Istimewa Yogyakarta**.
  - Formulir pesan, panduan rute kunjungan, dan kontak layanan informasi reservasi.

---

## 4. Implementasi Teknis HTML & CSS Native

### Struktur HTML5 Semantik
- Memanfaatkan elemen semantik seperti `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, dan `<footer>` agar hierarki konten jelas, terstruktur rapi, dan mudah dipelihara.
- Penerapan atribut `alt` pada gambar serta hierarki judul (`<h1>` hingga `<h3>`) yang konsisten untuk mendukung aksesibilitas web.

### Tata Letak & Desain CSS3 Native (`main.css`)
- **CSS Flexbox & CSS Grid:** Mengatur bilah navigasi, susunan kartu kategori satwa, galeri foto wahana, serta tata letak informasi secara presisi tanpa pustaka tambahan.
- **Responsive Web Design (`@media` queries):** Menyesuaikan ukuran tipografi, susunan kolom, dan navigasi agar tetap nyaman diakses pada layar desktop, tablet, maupun perangkat *mobile*.
- **Kustomisasi Visual & Transisi:** Menggunakan palet warna bernuansa alam tropis yang dipadukan dengan efek `:hover`, `transition`, dan `box-shadow` untuk interaksi visual yang halus.

---

## 5. Struktur Direktori Repository

```text
tugas-besar-pwm/
├── Image/              # Aset gambar satwa, wahana, banner, dan ikon
├── index.html          # Halaman utama website Suraloka Zoo Yogyakarta
├── hewan.html          # Halaman pengantar dan navigasi kategori satwa
├── mamalia.html        # Halaman daftar koleksi satwa mamalia
├── unggas.html         # Halaman daftar koleksi satwa unggas (aves)
├── reptil.html         # Halaman daftar koleksi satwa reptil
├── amfibi.html         # Halaman daftar koleksi satwa amfibi
├── ikan.html           # Halaman daftar koleksi satwa ikan
├── event.html          # Halaman informasi acara dan kegiatan wisata
├── kontak.html         # Halaman lokasi, rute, dan kontak layanan
├── main.css            # Stylesheet utama CSS3 native untuk seluruh halaman
└── README.md           # Dokumentasi proyek Tugas Besar
```

---

## 6. Cara Menjalankan Proyek Secara Lokal

1. **Clone repository ini ke komputer lokal:**
   ```bash
   git clone [https://github.com/juanramadhani231-star/tugas-besar-pwm.git](https://github.com/juanramadhani231-star/tugas-besar-pwm.git)
   ```
2. **Masuk ke direktori proyek:**
   ```bash
   cd tugas-besar-pwm
   ```
3. **Jalankan di peramban:**
   - Klik dua kali file `index.html` untuk membukanya langsung menggunakan Google Chrome, Microsoft Edge, atau Mozilla Firefox; **atau**
   - Buka folder proyek di **Visual Studio Code**, lalu klik kanan pada `index.html` dan pilih **Open with Live Server**.
