# Website Promosi Parasilva Technology

Prototype website promosi untuk 8 produk aplikasi Parasilva Technology. Seluruh kode (HTML, CSS, JavaScript) ada di satu file: `index.html`.

## 1. Spesifikasi Sistem
- Website statis satu halaman, tanpa backend dan tanpa database.
- Responsif (ponsel, tablet, desktop), mendukung `prefers-reduced-motion`.
- SEO: `title`, `meta description`, canonical, Open Graph, JSON-LD `Organization`, heading berurutan (h1 sampai h3), `alt` pada gambar, daftar produk cadangan di `<noscript>`.
- AI friendly: HTML semantik (`header`, `nav`, `main`, `section`, `article`, `footer`) dan data terstruktur JSON-LD.
- Halaman/fitur: Beranda, Produk & Servis, Harga, Testimoni, FAQ, Kontak & Lokasi, Ketentuan & Kebijakan Privasi (modal), Back to Top, Copyright.

## 2. Teknologi
HTML5 (struktur), CSS3 (tema Modern Flat Design, warna solid), JavaScript (render data, animasi, modal).

Font: Plus Jakarta Sans (judul), Inter (isi), Manrope (harga dan tombol).

Warna: primary `#7fbf07`, secondary `#ffffff`, default dan teks utama `#020202`, teks sekunder `#aaaaaa`.

## 3. Dependensi (CDN)
| Pustaka | Fungsi |
|---|---|
| Bootstrap 5.3.3 | Grid, navbar, modal, accordion |
| Bootstrap Icons 1.11.3 | Ikon |
| Swiper 11.1.4 | Slider testimoni |
| SweetAlert2 11.12.4 | Notifikasi form kontak |
| Google Fonts | Plus Jakarta Sans, Inter, Manrope |

MDB UI Kit tidak dimuat karena gaya CSS-nya menimpa Bootstrap 5 dan merusak tampilan flat. Fungsinya sudah tercakup oleh Bootstrap.

## 4. Cara Kerja Sistem
1. Data produk, paket, FAQ dan testimoni disimpan sebagai array JavaScript di bagian `/* ===== DATA ===== */`.
2. JavaScript membuat kartu produk, paket harga, FAQ dan slider dari data tersebut.
3. Klik kartu produk membuka modal (animasi pop in) berisi fungsi, teknologi, cara penggunaan dan harga.
4. Elemen `.fx` muncul dengan fade in saat masuk layar (IntersectionObserver). Jarak geser menyesuaikan tinggi komponen.
5. Gambar memakai rasio tetap 4:3 dengan `object-fit: cover`, dan hover zoom-in tanpa mengubah rasio.
6. Form kontak divalidasi, lalu membuka WhatsApp dengan pesan yang sudah terisi.

## 5. Cara Mengubah Tampilan dan Isi
| Bagian | Lokasi di `index.html` |
|---|---|
| Warna dan font | `:root{...}` di tag `<style>` |
| Kontak, alamat, nomor WA | `const CFG` |
| Produk (nama, deskripsi, gambar, fitur, harga) | `const P` (`p` = harga Basic dalam ribu rupiah) |
| Paket dan fiturnya | `const PL` (`m` = pengali harga) |
| FAQ | `const FAQ` |
| Testimoni | `const TM` |
| Teknologi dan cara penggunaan di modal | `const TECH`, `const STEP` |
| Teks hero (judul, paragraf) | blok `<header class="hero">` |
| Ketentuan dan Privasi | modal `id="lg"` |
| Judul, deskripsi, canonical, JSON-LD | tag `<head>` |

Harga di file ini hanya contoh. Ganti nilai `p` pada tiap produk dengan harga resmi.

## 6. Instalasi
**Lokal:** simpan `index.html`, buka dengan browser (klik dua kali). Butuh internet karena CDN dan gambar.

**Hosting:** unggah `index.html` ke folder `public_html` (cPanel) atau ke GitHub Pages / Netlify. Setelah domain aktif, ganti URL pada `canonical`, `og:` dan JSON-LD.

## 7. Referensi Aset
- Logo landscape: https://res.cloudinary.com/dweltjc1a/image/upload/v1796979543/logo_parasilva_land.png
- Logo/favicon: https://res.cloudinary.com/dweltjc1a/image/upload/v1796979310/logo-parasilva.png
- Foto contoh: Unsplash (https://unsplash.com), dipanggil langsung lewat URL. Untuk produksi, ganti dengan tangkapan layar asli tiap aplikasi.
- Ikon: Bootstrap Icons. Tidak ada gambar atau video yang dibuat otomatis.
- Data testimoni, harga dan FAQ: contoh untuk prototype.
