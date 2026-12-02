# 🚨 SiagaKita — Layanan Informasi Darurat

> *"Tahu ke mana saat keadaan darurat"*

🔗 **Live Demo:** [https://siagakita-xi.vercel.app/](https://siagakita-xi.vercel.app/)

---

## 📖 Tentang SiagaKita

**SiagaKita** merupakan platform informasi darurat berbasis website yang dirancang untuk membantu masyarakat memperoleh informasi dan panduan ketika menghadapi situasi darurat.

Website ini menyediakan akses informasi layanan darurat, panduan pertolongan pertama, mitigasi bencana, serta informasi kesiapsiagaan. Pengguna dapat mempelajari tindakan yang tepat dalam menghadapi berbagai kondisi darurat, seperti banjir, gempa bumi, kebakaran, cedera, hingga gangguan kesehatan.

SiagaKita juga menyediakan informasi peta dan lokasi rumah sakit serta fasilitas kesehatan untuk membantu pengguna menemukan layanan terdekat.

### ✨ Fitur Utama

- 🏠 **Hero Section** — Halaman utama dengan tagline dan tombol navigasi untuk menjelajahi layanan SiagaKita.
- 📞 **Layanan Darurat** — Informasi layanan penting dan nomor kontak darurat.
  | Layanan | Kontak |
  |---|---|
  | Nomor Darurat | 112 |
  | Pemadam Kebakaran | 113 |
  | Ambulans | 118 |
  | Kepolisian | 110 |
  | BASARNAS | 115 |
  | Rumah Sakit | Berbasis lokasi |
- 🗺️ **Maps & Lokasi Rumah Sakit** — Menampilkan peta dan informasi lokasi rumah sakit di Kota Medan.
- 🩹 **Panduan Pertolongan Pertama** — Informasi penanganan awal untuk berbagai kondisi, seperti luka dan pendarahan, luka bakar, cedera, pingsan, tersedak, serta serangan jantung.
- 🌊 **Panduan Mitigasi Bencana** — Informasi kesiapsiagaan dan langkah penanganan banjir, evakuasi banjir, gempa bumi, dan kebakaran.
- 🎒 **Tas Siaga Bencana** — Informasi perlengkapan darurat yang perlu dipersiapkan untuk menghadapi bencana.
- 🔍 **Panduan Menu** — Navigasi kategori panduan agar pengguna lebih mudah menemukan informasi.
- 📝 **Formulir Ulasan** — Fitur bagi pengguna untuk memberikan penilaian, masukan, dan pengalaman setelah menggunakan website SiagaKita.
- 📢 **Safety Information** — Informasi dan pengingat mengenai pentingnya keselamatan serta kesiapsiagaan.
- 🧭 **Responsive Navigation** — Navbar responsif dengan menu desktop dan mobile.
- 📱 **Fully Responsive** — Tampilan menyesuaikan perangkat mobile, tablet, dan desktop.

---

## 🛠️ Tech Stack

| Teknologi | Keterangan |
|---|---|
| **HTML5** | Struktur dan konten halaman website |
| **CSS3** | Styling, layout, animasi, dan responsive design |
| **Bootstrap 5** | Grid system, utility, dan komponen antarmuka |
| **Iconify** | Library ikon berbasis Web Component |
| **Vanilla JavaScript** | Interaksi navbar, navigasi, dan fitur website |
| **Vercel** | Platform deployment dan hosting website |
| **Git & GitHub** | Version control dan pengelolaan repository |

---

## 📁 Struktur Project

Berikut struktur direktori project SiagaKita berdasarkan implementasi website:

```bash
siagakita/
│
├── images/
│   ├── balut-luka.webp
│   ├── banjir.webp
│   ├── banjir-evakuasi.webp
│   ├── cedera.webp
│   ├── favicon.webp
│   ├── gempa.webp
│   ├── hero.webp
│   ├── jantung.webp
│   ├── kebakaran.webp
│   ├── kebakaran-pemadam.webp
│   ├── logo.webp
│   ├── logo-merah.webp
│   ├── luka-bakar.webp
│   ├── meja.webp
│   ├── pertolongan-pertama.webp
│   ├── pingsan.webp
│   ├── SiagaKita-Identitas-kit-siaga.webp
│   ├── tas.webp
│   ├── tas-letak.webp
│   ├── tas-siaga.webp
│   └── tersedak.webp
│
├── styles/
│   ├── footer.css
│   ├── maps.css
│   ├── navbar.css
│   ├── panduan.css
│   ├── panduan-menu.css
│   ├── style.css
│   └── tas-siaga.css
│
├── index.html
├── layanan.html
├── maps.html
├── navbar.js
├── banjir.html
├── cedera.html
├── gempa.html
├── kebakaran-panduan.html
├── luka-bakar.html
├── luka-pendarahan.html
├── pertolongan-pertama.html
├── pingsan.html
├── serangan-jantung.html
├── tersedak.html
├── panduan.html
├── panduan-menu.html
├── tas-siaga.html
│
├── DESIGN-SYSTEM
├── README.md
└── [File dan konfigurasi pendukung lainnya]
```
---

## 📐 Struktur Halaman Website

Website SiagaKita memiliki beberapa bagian utama yang saling terhubung melalui navigasi.

```text
┌──────────────────────────────────────────┐
│              NAVBAR (Fixed)              │
│        Logo · Navigation · Search        │
├──────────────────────────────────────────┤
│              HERO SECTION                │
│       Tagline · Background · CTA         │
├──────────────────────────────────────────┤
│             LAYANAN DARURAT              │
│       Informasi Layanan dan Kontak       │
├──────────────────────────────────────────┤
│             MAPS & LOKASI                │
│       Peta dan Lokasi Rumah Sakit        │
├──────────────────────────────────────────┤
│             SAFETY BANNER                │
│         Pengingat Keselamatan            │
├──────────────────────────────────────────┤
│             PANDUAN DARURAT              │
│     Pertolongan Pertama & Mitigasi       │
├──────────────────────────────────────────┤
│             TAS SIAGA BENCANA            │
│       Informasi Perlengkapan Darurat     │
├──────────────────────────────────────────┤
│             FORMULIR ULASAN              │
│        Penilaian dan Masukan Pengguna    │
├──────────────────────────────────────────┤
│                 FOOTER                   │
│       Navigasi · Informasi · Copyright   │
└──────────────────────────────────────────┘
```

### 📄 Daftar Halaman Panduan

| Halaman | Konten |
|---|---|
| `banjir.html` | Panduan menghadapi banjir |
| `banjir-gempa.html` | Panduan banjir dan gempa |
| `cedera.html` | Penanganan cedera |
| `gempa.html` | Panduan menghadapi gempa bumi |
| `kebakaran-panduan.html` | Panduan menghadapi kebakaran |
| `luka-bakar.html` | Penanganan luka bakar |
| `luka-pendarahan.html` | Penanganan luka dan pendarahan |
| `pertolongan-pertama.html` | Informasi pertolongan pertama |
| `pingsan.html` | Penanganan kondisi pingsan |
| `serangan-jantung.html` | Informasi penanganan awal serangan jantung |
| `tersedak.html` | Penanganan kondisi tersedak |
| `tas-siaga.html` | Informasi tas siaga bencana |

---

## 🚀 Menjalankan Project Secara Lokal

### 1. Clone Repository

```bash
git clone https://github.com/username/siagakita.git
```

Ganti `username` dengan username atau alamat repository GitHub yang digunakan.

### 2. Masuk ke Folder Project

```bash
cd siagakita
```

### 3. Buka Project

Buka folder project menggunakan Visual Studio Code, kemudian jalankan file `index.html` menggunakan browser atau ekstensi Live Server.

**Tidak memerlukan instalasi backend atau database** untuk menjalankan halaman statis. Koneksi internet diperlukan untuk memuat library dan layanan eksternal melalui CDN.

---

## 🎨 Design System

SiagaKita menggunakan pendekatan desain modern, minimalis, dan profesional dengan dominasi warna maroon untuk membangun identitas visual yang konsisten.

### Color Palette

| Warna | Hex Code | Penggunaan |
|---|---|---|
| Maroon | `#970707` | Warna utama brand |
| Dark Maroon | `#650000` | Warna aksen dan elemen penting |
| White | `#FFFFFF` | Background dan teks kontras |
| Soft Pink | `#FCEEEE` | Background elemen pendukung |
| Light Gray | `#F7F8FA` | Background section |
| Gray Text | `#555555` | Teks sekunder |

### Typography

| Font | Penggunaan |
|---|---|
| **DM Sans** | Display dan Heading |
| **Inter** | Body text dan UI |

### Design Principles

- Clean and modern interface.
- Consistent visual hierarchy.
- User-friendly navigation.
- Responsive layout.
- Clear information presentation.
- Accessible and readable typography.

---

## 📱 Responsive Breakpoints

| Perangkat | Lebar Layar | Layout |
|---|---|---|
| Mobile | `< 576px` | Satu kolom dan navigasi mobile |
| Tablet | `≥ 576px` | Layout dua kolom |
| Desktop | `≥ 768px` | Layout lebih luas dan navigasi desktop |
| Large Desktop | `≥ 992px` | Tampilan desktop penuh |

---

## 👨‍💻 Development Team

**SiagaKita Development Team**

- **Kanaya Marshya** — Founder
- **Alya Mukhbita** — Team
- **Alya Dafany** — Team
- **Daffa AlKholik** — Team

**Program Studi:** Teknik Informatika  
**Universitas:** Universitas Sumatera Utara

### Credits

- **Icons:** [Iconify](https://iconify.design/)
- **Framework:** [Bootstrap 5](https://getbootstrap.com/)
- **Deployment:** [Vercel](https://vercel.com/)
- **Version Control:** [GitHub](https://github.com/)

---

## 📄 Lisensi

© 2026 **SiagaKita**. All Rights Reserved.

*SiagaKita — Tahu ke mana saat keadaan darurat.*
