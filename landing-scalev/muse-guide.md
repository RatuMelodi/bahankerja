# Panduan Muse AI: landing page Scalev + Meta Ads AudioDNA

Instruksi untuk agen (Muse AI) yang mengerjakan dua hal untuk Ratu Melodi, **berurutan**:

- **Bagian A:** memperbarui landing page di Scalev (https://ratumelodi.myscalev.com/suno-audiodna).
- **Bagian B:** menyusun kampanye carousel di Meta Ads Manager.

Bagian B baru boleh dimulai setelah Bagian A dipublish dan disetujui. Bagian yang ditandai **[KONFIRMASI]** wajib
ditanyakan ke pemilik akun sebelum dilanjutkan. Semua path file relatif terhadap folder bahan (root repo `bahankerja`).

---

**Sebelum mulai, baca `campaign-brief.md`** untuk memahami produknya: fitur, batas, syarat API key, dan daftar
klaim yang boleh dan yang harus dihindari. Kalau ada yang berbeda dengan dokumen ini (link penjualan, garansi),
yang berlaku adalah dokumen ini dan `landing-scalev/copy.md`.

## 0. Aturan untuk agen

1. **Jangan publish** landing page maupun kampanye sebelum pemilik akun menyetujui ringkasannya (A7 dan langkah 7).
   Simpan sebagai draft dulu.
2. **Pakai teks persis seperti di dokumen ini dan di `landing-scalev/copy.md`.** Jangan menambah klaim, angka,
   testimoni, atau jumlah pengguna, dan jangan menulis ulang kalimatnya.
3. **Klaim yang dilarang:** "100% original", "dijamin bebas copyright", "dijamin lolos Suno", "aman dari Content ID",
   "gratis selamanya", "sama persis dengan lagu aslinya", "tool resmi Suno", serta nama artis atau lagu sungguhan.
4. **Gambar hanya dari daftar di dokumen ini:** iklan dari `landing-scalev/slides/`, landing page dari
   `sales-assets/` (lihat A4). Jangan memakai poster promo lain, `analyze-result.png`, atau file bernama angka di
   `sales-assets/`: sebagian menampilkan layar app yang tidak sesuai aslinya atau video artis sungguhan.
5. **Harga:** Rp75.000 sekali bayar. Garansi uang kembali 3 hari. Jangan mengubahnya.
6. Kalau ada pengaturan yang tidak ada di dokumen ini, pilih default Meta dan catat di ringkasan langkah 7.

---

# Bagian A: Landing page Scalev

Sumber teks: **`landing-scalev/copy.md`**, bagian "Pengaturan SEO" sampai "Blok 10". Teks dalam *[kurung miring]*
adalah catatan, jangan ditempel ke halaman. Contoh tampilan jadi: `landing-scalev/index.html` (buka di browser).

## A1. Amankan versi lama

Duplikat halaman `suno-audiodna` yang sekarang (atau simpan salinannya) sebelum mengubah apa pun, supaya bisa
dikembalikan. Kerjakan perubahan di halaman yang sama agar URL iklan dan produk/checkout tetap.

## A2. Pengaturan SEO halaman

Isi dari bagian "Pengaturan SEO halaman" di `copy.md`:
- Title dan meta description: salin persis.
- OG / social share image: unggah `landing-scalev/og-image.png` (1200×630).

## A3. Susun ulang blok halaman

Urutan blok harus persis: **1 Hero → 2 Masalah → 3 Bukti visual → 4 Cara kerja → 5 Yang kamu dapat →
6 Yang perlu kamu siapkan → 8 Harga → 9 FAQ → 10 Penutup.** Blok 7 (testimoni) **jangan dibuat** sampai pemilik
punya testimoni asli.

Yang wajib berubah dari halaman lama:
- Hapus gambar 4:5 lama (`audiodna-test2`) yang ada di atas judul.
- Di Hero, urutannya: judul, subjudul, harga, tombol, teks kecil, **baru** gambar.
- Hapus judul bagian "Masalah" dan "Penutup" yang terlihat seperti label; pakai judul dari `copy.md`.
- Tambahkan blok 6 "Yang perlu kamu siapkan" (API key Gemini, akun Suno, browser). Blok ini wajib ada.
- FAQ diganti seluruhnya dengan 9 pertanyaan di Blok 9.
- Kontak dan disclaimer "alat independen" di Blok 10 tetap ada.

## A4. Gambar untuk landing page

| Blok | File | Keterangan (caption) |
|---|---|---|
| 1 Hero | `sales-assets/style-prompt.png` | Dari Blok 1 di `copy.md` |
| 3 Bukti visual | `sales-assets/lyrics.jpg`, `composer.jpg`, `generate.jpg`, `visual.jpg` (urut) | Dari Blok 3 di `copy.md` |

Setiap gambar diberi alt text singkat yang menjelaskan isinya. Jangan menambah gambar lain.

## A5. Tombol beli

- Ada **4 tombol** dengan label yang sama persis: `Ambil AudioDNA, Rp75.000` (Hero, setelah Blok 5, di Blok 8,
  di Blok 10). Teks kecil di bawahnya sesuai `copy.md`.
- Semua tombol menjalankan aksi beli produk AudioDNA yang sama seperti tombol di halaman lama (form order / checkout
  Scalev). Jangan membuat produk atau harga baru.
- Kalau Scalev punya tombol beli melayang (sticky) di HP, aktifkan dengan label `Ambil AudioDNA`.

## A6. Cek sebelum lapor

- [ ] Di tampilan HP (lebar ±375 px), judul, harga, dan tombol pertama terlihat **tanpa scroll**.
- [ ] Semua tombol membuka checkout AudioDNA Rp75.000, dan checkout tes bisa sampai halaman pembayaran.
- [ ] Teks sama persis dengan `copy.md` (tidak ada kalimat tambahan buatan agen).
- [ ] Tidak ada nama artis atau lagu sungguhan di gambar maupun teks.
- [ ] Meta Pixel / dataset tetap terpasang di halaman (Pixel Helper menunjukkan PageView), dan event Purchase
      terkirim saat pembayaran berhasil.
- [ ] Harga coret Rp150.000: **[KONFIRMASI]** ke pemilik apakah AudioDNA memang pernah dijual Rp150.000. Kalau
      tidak, hapus harga coret dan tulis "Harga launching Rp75.000".

## A7. Laporan ke pemilik (sebelum publish halaman)

```
Landing page suno-audiodna: draft siap
Salinan halaman lama: ___
Blok terpasang: 1, 2, 3, 4, 5, 6, 8, 9, 10 (blok 7 testimoni belum)
SEO: title ✓  description ✓  OG image ✓
Tombol: 4, semua ke checkout AudioDNA Rp75.000 ✓
Tampilan HP: tombol pertama terlihat tanpa scroll ✓
Pixel: PageView ✓  Purchase ✓ / belum dites
Harga coret: dipakai / dihapus
Hal yang tidak bisa dibuat di Scalev: ___
Siap publish? (ya/tidak)
```

Setelah disetujui dan dipublish, lanjut ke Bagian B.

---

# Bagian B: Meta Ads

## 1. Cek sebelum mulai **[KONFIRMASI]**

Tanyakan ke pemilik akun, lanjut hanya jika semuanya "ya":

- [ ] Bagian A sudah dipublish dan disetujui.
- [ ] Event **Purchase** terlihat di Events Manager (tes dengan Meta Pixel Helper atau Test Events).
- [ ] Metode pembayaran akun iklan aktif.

Kalau event Purchase belum ada, **berhenti** dan laporkan. Tanpa event itu, kampanye Sales tidak bisa dioptimasi.

---

## 2. Kampanye

| Pengaturan | Nilai |
|---|---|
| Objective | **Sales** |
| Setup | Manual sales campaign (bukan Advantage+ shopping) |
| Nama | `AudioDNA | Sales | Carousel | 2026-12` |
| Special ad category | Tidak ada |
| A/B test | Mati |
| Advantage campaign budget | Mati (budget diatur di ad set) |

---

## 3. Ad set

| Pengaturan | Nilai |
|---|---|
| Nama | `ID | Advantage+ audience | Purchase` |
| Conversion location | Website |
| Dataset / Pixel | Pixel yang terhubung ke Scalev |
| Conversion event | **Purchase** |
| Budget harian | **Rp100.000** **[KONFIRMASI]** |
| Jadwal | Mulai saat disetujui, tanpa tanggal akhir |
| Lokasi | Indonesia |
| Usia | 18–45 |
| Bahasa | Kosongkan (semua) |
| Audience | **Advantage+ audience** aktif |
| Audience suggestions | Minat: Suno AI, AI music, music production, songwriting, YouTube creator, content creator, home recording |
| Placements | Advantage+ placements |
| Attribution | 7-day click, 1-day view (default) |

---

## 4. Iklan

Buat **3 iklan** di ad set yang sama. Ketiganya memakai carousel yang sama; yang berbeda hanya primary text.

### 4.1 Pengaturan yang sama untuk ketiga iklan

| Pengaturan | Nilai |
|---|---|
| Identity | Halaman Facebook + akun Instagram Ratu Melodi |
| Format | **Carousel** |
| Website URL (semua kartu) | `https://ratumelodi.myscalev.com/suno-audiodna` |
| Display link | `ratumelodi.myscalev.com` |
| Call to action | **Shop now / Beli Sekarang** |
| Show best performing cards first | **Mati** (urutan cerita harus tetap) |
| Add a card at the end with your profile picture | Mati |
| Advantage+ creative enhancements | **Matikan semua** (text improvements, visual touch-ups, music, dsb.) |
| Tracking | Website events: Pixel yang sama |
| URL parameters | `utm_source=meta&utm_medium=paid&utm_campaign=audiodna_carousel&utm_content={{ad.name}}` |

### 4.2 Kartu carousel (urutan wajib)

| # | File gambar | Headline | Description |
|---|---|---|---|
| 1 | `slides/style.png` | Stop tebak prompt Suno | Style prompt + More Options |
| 2 | `slides/lyrics.png` | Lirik baru dalam 86 bahasa | Siap tempel ke Suno |
| 3 | `slides/composer.png` | Mulai lagu dari ide kosong | Composer menulis lagu lengkap |
| 4 | `slides/generate.png` | Generate lagu tanpa pindah tab | Opsional, pakai kredit kie.ai |
| 5 | `slides/visual.png` | Storyboard video klip ikut siap | Prompt per adegan untuk Veo |

Semua gambar 1080×1350 (4:5). Path relatif terhadap `docs/landing-scalev/`.

### 4.3 Primary text per iklan

**Iklan 1, nama: `A | Masalah`**
```
Udah punya lagu acuan, tapi hasil Suno meleset terus?

Tempel link YouTube-nya di AudioDNA. Keluar style prompt, setelan More Options, sampai lirik baru yang siap tempel. Geser untuk lihat tampilan aslinya.

Rp75.000 sekali bayar, garansi uang kembali 3 hari.
Butuh API key Gemini milikmu sendiri (bisa dibuat gratis, panduannya ada).
```

**Iklan 2, nama: `B | Satu alur`**
```
Prompt, lirik, lagu, sampai storyboard video klip. Biasanya 5 tab, di AudioDNA cukup satu alur.

Mulai dari lagu acuan atau dari ide kosong. Lirik bisa dalam 86 bahasa, termasuk Jawa, Sunda, dan Minang.

Rp75.000 sekali bayar, akses lifetime. Garansi uang kembali 3 hari.
```

**Iklan 3, nama: `C | Pendek`**
```
Stop tebak prompt Suno. Lagu acuan masuk, style prompt dan lirik keluar. Rp75.000 sekali bayar, garansi 3 hari.
```

Untuk penempatan yang tidak menampilkan headline per kartu, gunakan:
- Headline: `Stop tebak prompt Suno`
- Description: `Rp75.000 sekali bayar · Garansi 3 hari`

---

## 5. Cek pratinjau sebelum lapor

Buka preview di Facebook Feed, Instagram Feed, dan Instagram Stories, lalu pastikan:

- [ ] Kelima kartu tampil sesuai urutan, tidak terpotong, dan teks di gambar terbaca.
- [ ] Primary text tidak diubah atau ditambah oleh Meta (creative enhancements mati).
- [ ] Tombol mengarah ke landing page dan halamannya terbuka di HP.
- [ ] Tidak ada nama artis, lagu sungguhan, atau klaim terlarang di mana pun.

---

## 6. Aturan evaluasi (setelah iklan berjalan)

Tunggu minimal **3 hari** atau total belanja **Rp300.000**, mana yang lebih dulu, sebelum mengubah apa pun.
Jangan mengedit iklan yang sedang berjalan di 3 hari pertama (mereset fase learning).

| Kondisi | Tindakan |
|---|---|
| Iklan sudah belanja ≥ Rp150.000 tanpa satu pun Purchase | Matikan iklan itu |
| CTR (link) < 0,7% setelah 2.000 impresi | Matikan iklan itu |
| Biaya per Purchase ≤ Rp45.000, stabil 3 hari | Naikkan budget ad set 20%, maksimal sekali per 3 hari |
| Biaya per Purchase Rp45.000–75.000 | Biarkan, pantau |
| Biaya per Purchase > Rp75.000 (melebihi harga) | Matikan iklan dengan biaya tertinggi; kalau semua di atas Rp75.000, pause ad set dan lapor |
| Banyak klik tapi Purchase sedikit (CTR bagus, konversi < 1%) | Jangan ubah iklan. Lapor: kemungkinan masalah di landing page atau checkout |

Angka di atas adalah titik awal. **[KONFIRMASI]** batas biaya per Purchase yang masih untung setelah potongan Scalev
dan payment gateway.

---

## 7. Laporan ke pemilik akun (sebelum publish)

Kirim ringkasan ini, lalu tunggu persetujuan:

```
Kampanye: AudioDNA | Sales | Carousel | 2026-12 (draft)
Budget: Rp___/hari, mulai ___
Optimasi: Purchase, pixel ___ (event Purchase terakhir terlihat: ___)
Audience: Indonesia, 18–45, Advantage+ audience
Iklan: A | Masalah, B | Satu alur, C | Pendek (carousel 5 kartu)
Creative enhancements: mati
Pengaturan yang memakai default Meta karena tidak ada di panduan: ___
Siap publish? (ya/tidak)
```

Setelah dipublish, kirim laporan singkat setiap 3 hari: belanja, impresi, CTR link, Purchase, biaya per Purchase per
iklan, dan tindakan yang diambil sesuai tabel langkah 6.
