# 🚨 SiagaKita — Layanan Informasi Darurat

> _"Tahu kemana saat keadaan darurat"_

---

## 📖 About SiagaKita

**SiagaKita** adalah website layanan informasi darurat yang membantu pengguna menemukan layanan penting dengan cepat, seperti nomor darurat, rumah sakit, pemadam kebakaran, kepolisian, dan fasilitas terdekat. Website ini juga menyediakan panduan pertolongan pertama serta informasi menghadapi situasi seperti banjir dan gempa, sehingga pengguna dapat mengetahui tindakan yang tepat saat keadaan darurat.

### ✨ Fitur Utama

- 🏠 **Hero Section** — Landing page dengan tagline & CTA "Jelajahi Layanan"
- 📞 **Layanan Utama** — 6 kartu layanan darurat:
  - Nomor Darurat (112)
  - Pemadam Kebakaran (113)
  - Ambulans 24 Jam (118)
  - Darurat Kepolisian (110)
  - BASARNAS (115)
  - Rumah Sakit (berbasis lokasi)
- 📖 **Panduan Darurat** — 3 kartu panduan:
  - Pertolongan Pertama
  - Banjir & Gempa
  - Kebakaran
- 📢 **Banner Safety** — Reminder keselamatan
- 🧭 **Navbar Responsif** — Menu desktop + drawer mobile
- 🔍 **Search Bar** — Pencarian layanan
- 📱 **Fully Responsive** — Mobile, tablet, dan desktop friendly

### 🛠️ Tech Stack

| Teknologi | Keterangan |
|---|---|
| **HTML5** | Struktur halaman |
| **CSS3 Native** | Styling & layout |
| **Bootstrap 5** | Utility grid & komponen dasar (via CDN) |
| **Iconify** | Icon library (via CDN, Web Component) |
| **Vanilla JavaScript** | Interaksi navbar, mobile drawer, scroll effect |

---

## 📁 Struktur Project

```
siagakita/
├── index.html              # File utama (HTML + CSS + JS)
├── README.md               # Dokumentasi
└── images/
    ├── logo.webp           # Logo SiagaKita
    ├── hero.webp           # Background hero section
    ├── pertolongan-pertama.webp
    ├── banjir.webp
    └── kebakaran.webp
```

### 📐 Struktur Section

```
┌─────────────────────────────────────┐
│  NAVBAR (Fixed)                     │  Logo · Nav · Search · Burger
├─────────────────────────────────────┤
│  HERO (#beranda)                    │  Background image + CTA
├─────────────────────────────────────┤
│  LAYANAN (#layanan)                 │  6 kartu layanan darurat
├─────────────────────────────────────┤
│  BANNER SAFETY                      │  Reminder keselamatan
├─────────────────────────────────────┤
│  PANDUAN (#panduan)                 │  3 kartu panduan
├─────────────────────────────────────┤
│  FOOTER (#tentang)                  │  Nav · Sosial · Copyright
└─────────────────────────────────────┘
```

---

## 🌐 Buka Project di URL

Project ini sudah di-deploy dan bisa langsung diakses tanpa setup apapun:

🔗 **Live Demo:** [https://siagakita-xi.vercel.app/](https://siagakita-xi.vercel.app/)

---

## 🚀 Cara Clone & Menjalankan Secara Lokal

### 1️⃣ Clone Repository

```bash
git clone https://github.com/username/siagakita.git
```

> Ganti `username` dengan username GitHub Anda.

### 2️⃣ Masuk ke Folder Project

```bash
cd siagakita
```

### 3️⃣ Buka Project

Cukup **double-click** file `index.html`, atau buka melalui browser:

```
file:///path/to/siagakita/index.html
```

✅ **Tidak perlu install apapun** — project langsung bisa dijalankan karena hanya menggunakan HTML, CSS, dan JavaScript native (semua dependency di-load via CDN).

---

## 🎨 Palet Warna

| Warna | Hex | Penggunaa |
|---|---|---|
| Maroon | `#800000` | Primary brand color |
| Maroon Dark | `#8B0000` | Footer & aksen |
| Maroon Deep | `#6b0000` | Hover state |
| Cream | `#FAF3EB` | Card background |
| Cream Border | `#F0E6DC` | Card border |

---

## 📱 Responsive Breakpoints

| Breakpoint | Lebar | Layout |
|---|---|---|
| Mobile | `< 576px` | 1 kolom, drawer menu |
| Tablet | `≥ 576px` | 2 kolom |
| Desktop | `≥ 768px` | 3 kolom, navbar tampil |
| Large Desktop | `≥ 992px` | Navbar desktop penuh |

---

## 👨‍💻 Credit

Project ini dibuat dan dikembangkan oleh:

- **Developer** — [SMAC Snack](#)
- **Icons** — [Iconify](https://iconify.design/)
- **Framework** — [Bootstrap 5](https://getbootstrap.com/)
- **Deployment** — [Vercel](https://vercel.com/)
- **Font** — System font stack (native)

---

## 📄 Lisensi

© 2026 **SIAGA KITA**. All rights reserved.
