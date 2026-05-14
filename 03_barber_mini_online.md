# BarberMini — Prompt Desain Demo Mini Online

> Paket: Mini Online — Rp99.000/tahun
> Fokus: profil online super sederhana untuk bisnis kecil.
> Batasan penting: subdomain Digytalab, tanpa domain custom, tanpa admin panel, tanpa form order/booking, tanpa update rutin, tanpa revisi desain custom.

## Tujuan Demo
Buat desain **landing page satu halaman** untuk contoh paket Mini Online Digytalab. Demo ini harus terasa sangat ringan, cepat dipahami, dan cocok untuk owner UMKM yang hanya butuh link online rapi untuk dibagikan ke WhatsApp, Instagram bio, Google Maps, atau kartu nama digital.

Demo untuk: **Barbershop kecil**  
Nama bisnis contoh: **Rapiin Barbershop**

## Framing Paket
Desain ini harus menunjukkan bahwa Mini Online bukan website full custom. Ini adalah **profil online super sederhana** yang membantu calon customer melihat info dasar bisnis dan langsung menghubungi owner.

Gunakan positioning pendek:

> Profil online simpel agar customer mudah menemukan info, lokasi, jam buka, dan WhatsApp bisnis kamu.

## Scope Yang Harus Terlihat di UI
Wajib ada:
- Nama bisnis dan kategori usaha.
- Foto/banner sederhana.
- Deskripsi singkat 1–2 kalimat.
- Jam buka.
- Alamat singkat.
- Tombol WhatsApp utama.
- Tombol Google Maps.
- Link Instagram/TikTok jika ada.
- 3–5 highlight layanan/produk, bukan katalog penuh.
- Info “dibuat dengan Digytalab” kecil di footer.

Tidak boleh ada:
- Admin panel.
- Login.
- Checkout.
- Keranjang.
- Booking form.
- Order form.
- Database/order tracker.
- Payment gateway.
- Filter katalog kompleks.
- Multi-page navigation yang berat.

## Struktur Halaman
Buat hanya **1 halaman mobile-first** dengan urutan berikut:

### 1. Hero Ringkas
- Logo/avatar bisnis kecil.
- Nama bisnis besar.
- Label kategori: “Barbershop kecil”.
- Kalimat value proposition pendek.
- CTA utama: “Chat WhatsApp”.
- CTA sekunder: “Lihat Lokasi”.

Contoh copy:

> Rapiin Barbershop  
> Potong rambut rapi, cepat, dan mudah dihubungi lewat WhatsApp.

### 2. Info Cepat
Card kecil berisi:
- Jam buka: Senin–Sabtu, 08.00–20.00.
- Area/lokasi: Jakarta Selatan.
- Response: Balas WhatsApp saat jam operasional.

### 3. Highlight Produk/Layanan
Tampilkan 3–5 item saja sebagai preview, bukan katalog lengkap.

Contoh item:
- **Haircut** — Potong rambut pria. Rp35.000.
- **Hair Wash** — Keramas setelah potong. Rp15.000.
- **Shave** — Rapikan kumis/jenggot. Rp20.000.
- **Kids Cut** — Potong rambut anak. Rp30.000.

Format card:
- Nama item.
- Deskripsi 1 baris.
- Harga mulai dari, optional.
- Tombol kecil “Tanya ini”.

Tombol “Tanya ini” hanya membuka WhatsApp dengan text sederhana, bukan flow order.

### 4. Tentang Singkat
Section kecil:

> Kami membantu kebutuhan customer sekitar dengan layanan yang praktis, ramah, dan mudah dihubungi lewat WhatsApp.

Sesuaikan agar terdengar natural untuk **Rapiin Barbershop**.

### 5. Lokasi
- Card alamat.
- Tombol “Buka Google Maps”.
- Optional area layanan.
- Tidak perlu embed map berat, cukup placeholder map visual.

### 6. Kontak & Sosial Media
- WhatsApp.
- Instagram.
- TikTok/Facebook optional.
- Copy pendek: “Klik tombol di bawah untuk tanya stok, jadwal, atau info terbaru.”

### 7. Footer
- Powered by Digytalab.
- Link kecil: “Profil online untuk UMKM lokal”.

## Style Visual
Arah visual: **maskulin, minimal, rapi**.

Gunakan:
- Layout mobile-first dengan max width seperti link-in-bio page.
- Background: #F3F4F6 atau warna sangat muda.
- Accent color: #111827.
- Card rounded 18–24px.
- Shadow halus.
- Font sans-serif modern.
- Spacing lega, jangan padat.
- Tombol WhatsApp harus paling menonjol.

Jangan bikin desain terlalu premium. Harus terasa affordable, sederhana, dan mudah direplikasi untuk banyak UMKM.

## Komponen UI Yang Dibutuhkan
- Header mini/profile card.
- CTA button WhatsApp.
- CTA button Maps.
- Info chip/card.
- Highlight service/product cards.
- Contact card.
- Footer branding.

## Sample Data
Gunakan data dummy berikut:

```json
{
  "businessName": "Rapiin Barbershop",
  "category": "Barbershop kecil",
  "city": "Jakarta Selatan",
  "phone": "6281234567890",
  "instagram": "@rapiinbarbershop",
  "hours": "Senin–Sabtu, 08.00–20.00",
  "address": "Jl. Contoh Raya No. 12, Jakarta Selatan",
  "highlights": [
    {
        "name": "Haircut",
        "description": "Potong rambut pria",
        "price": "Rp35.000"
    },
    {
        "name": "Hair Wash",
        "description": "Keramas setelah potong",
        "price": "Rp15.000"
    },
    {
        "name": "Shave",
        "description": "Rapikan kumis/jenggot",
        "price": "Rp20.000"
    },
    {
        "name": "Kids Cut",
        "description": "Potong rambut anak",
        "price": "Rp30.000"
    }
]
}
```

## WhatsApp Text
Untuk CTA utama:

```text
Halo Kak, saya mau tanya info Rapiin Barbershop.
```

Untuk tombol per item:

```text
Halo Kak, saya mau tanya tentang [nama item] di Rapiin Barbershop.
```

## Responsiveness
- Mobile adalah prioritas utama.
- Desktop cukup tampil sebagai centered mobile card di tengah layar.
- Jangan bikin layout desktop terlalu kompleks.

## Output Yang Diminta dari AI Design Tool
Buat desain high-fidelity untuk landing page Mini Online ini. Fokus pada UI yang rapi, ringan, mudah dipahami, dan realistis untuk paket Rp99 ribu/tahun.

Tampilkan semua section dalam satu halaman. Pastikan desain terlihat beda dari Linktree biasa, tapi tetap super sederhana.
