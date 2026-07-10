# Dokumentasi Teknis: Website Bengkel Las 999

## 1. Ikhtisar Proyek

Website ini merupakan _landing page_ profil bisnis dan portofolio untuk **Bengkel Las 999** yang berlokasi di Cibinong, Kabupaten Bogor. Website ini dirancang sebagai platform _company profile_ satu halaman (Single Page Application/Landing Page) yang dioptimalkan untuk konversi prospek melalui fitur panggilan darurat, integrasi WhatsApp, dan penunjuk arah Google Maps.

## 2. Spesifikasi Teknologi (Tech Stack)

Website dibangun menggunakan pendekatan _frontend_ statis tanpa _framework_ JavaScript berat, demi menjaga kecepatan muat (Load Time).

- **Struktur Utama**: HTML5
- **Styling Framework**: Tailwind CSS (dimuat via CDN `https://cdn.tailwindcss.com`)
- **Tipografi**: Google Fonts dengan _font-family_ "Inter"
- **Ikonografi**: FontAwesome 6.4.0 (via CDN) dan SVG _inline_
- **Interaktivitas**: Vanilla JavaScript murni (untuk _slider_, efek _scroll_, dan sistem pelacakan klik)

## 3. Konfigurasi Khusus Tailwind CSS

Dalam tag `<script>`, konfigurasi standar Tailwind diperluas (_extended_) untuk kebutuhan _branding_:

- **Warna Tema (Brand)**: Menambahkan palet `brand` khusus, terutama `brand-500` (#f59e0b - _Amber_) dan `brand-600` (#d97706).
- **Animasi Kustom**: Menambahkan animasi `blob` (untuk efek mengambang) dan `fade-in-up` (untuk transisi teks saat halaman dimuat).
- **Font**: Menyetel "Inter" sebagai font _sans-serif_ utama secara global.

## 4. Struktur Anatomi Halaman (Section Breakdown)

Website dibagi menjadi beberapa seksi utama:

### A. Meta Data & Local SEO

- Menggunakan meta tag khusus lokasi (Local SEO) seperti `geo.region`, `geo.placename` (Cibinong), dan `geo.position` (-6.595038;106.816635) untuk meningkatkan pencarian lokal.

### B. Top Bar & Navbar

- **Top Bar**: Menyediakan informasi operasional yang disembunyikan di layar kecil (`hidden lg:flex`), meliputi jam buka standar dan layanan jam darurat hingga 24:00 WIB.
- **Navbar**: Menerapkan gaya _Glassmorphism_ (`backdrop-filter: blur`) yang menempel di atas layar (`sticky top-0`). Terdapat tombol promosi pengembang (Developer).

### C. Hero Section

- Menampilkan _slider_ gambar otomatis (_auto-slide_ setiap 5 detik) di latar belakang.
- Menggunakan efek transisi gradien warna (`linear-gradient`) untuk menonjolkan teks utama.
- Dilengkapi _Call-to-Action_ (CTA) menuju bagian kontak dan layanan.

### D. Tentang Kami (Keunggulan)

- Menampilkan 4 kolom statistik pencapaian (15+ Tahun, 250+ Proyek, 100% Material, 24/7 Dukungan).

### E. Layanan (Spesialisasi Kami)

- Menampilkan tiga kartu layanan utama: Las & Pres Otomotif, Drat/Snai/Bubut, dan Konstruksi Umum.
- Dilengkapi dengan efek _hover_ yang mengangkat kartu (`translateY(-8px)`). dan mengubah warna ikon.

### F. Galeri Proyek (Our Projects)

- Memanfaatkan format _horizontal scroll_ (`overflow-x-auto`) yang mulus dengan properti `snap-x` dan `snap-mandatory` untuk galeri gambar di tampilan _mobile_.
- Menggunakan pembatasan lebar (`min-w-0` dan `w-full`) untuk mencegah _bug_ layout "Flexbox Blowout" pada layar kecil.
- Menyertakan kotak pengalaman 15+ tahun dengan gaya premium bergaya kartu gelap.

### G. Integrasi Peta (Click To Maps / CTM)

- Memiliki elemen antarmuka khusus yang terdiri dari alamat tertulis dan tombol _direct link_ ke Google Maps.
- Dilengkapi penyematan iframe Google Maps (Embed) untuk melihat lokasi tanpa meninggalkan halaman.

### H. Testimoni Klien

- Menggunakan _Masonry Layout_ bawaan Tailwind via properti CSS `columns` (`columns-1 md:columns-2 lg:columns-3`) untuk menyusun gambar _screenshot_ ulasan Google Maps agar rapi dan tidak terpotong (`break-inside-avoid`).

### I. Elemen Mengambang (Floating UI) & Footer

- **WhatsApp Button**: Selalu tampil di pojok kanan bawah dengan animasi _hover_ (pesan pop-up).
- **Scroll-to-Top**: Tombol di pojok kiri bawah yang muncul setelah halaman di-_scroll_ sejauh 300px.
- **Footer**: Menampilkan ulang informasi _brand_, hak cipta, alamat, serta detail kontak dan surel.

## 5. Dokumentasi Logika JavaScript

File HTML ini menyertakan _script_ kustom (_Vanilla JS_) di bagian akhir badan halaman.

1. **Logika Hero Slider (`goToSlide` & `setInterval`)**:
   - Mengatur pergantian _class_ `opacity-100` dan `opacity-0` pada tiga gambar latar.
   - Interval waktu disetel pada 5000ms (5 detik) untuk pergantian otomatis.
2. **Listener Scroll (`window.addEventListener("scroll")`)**:
   - **Navbar**: Menambah/menghapus _class_ efek _shadow_ dan ukuran _padding_ jika _scroll_ melewati titik 20px.
   - **Scroll-to-Top**: Mengatur properti _opacity_ dan visibilitas tombol jika _scroll_ melebihi 300px.
3. **Sistem Pelacakan Klik Sederhana (`trackDeveloperClick`)**:
   - Fungsi khusus untuk memantau klik pada tombol "Hubungi Developer".
   - Menyimpan metrik klik (lokasi klik, total, perangkat, dan riwayat klik berdasarkan _timestamp_) secara lokal ke dalam `localStorage` (dengan kunci `dev_click_analytics`).
   - Terdapat fungsi `checkAnalytics()` yang bisa dijalankan melalui _Developer Console (F12)_ untuk membaca data pelacakan tersebut.
