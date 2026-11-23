# Technical Specification (v3.0): Wargaopoly Alam Nusantara 3D

## 1. Executive Summary (Revisi v3.0)
Pembaruan v3.0 membawa transformasi visual besar dan implementasi sistem ekonomi & properti tingkat lanjut:
1. **Atmosfer Alam Terbuka yang Cerah & Menyejukkan (Bright Nature Atmosphere)**: Mengganti tampilan malam/gelap menjadi suasana alam nusantara yang cerah, berseri, dan menyenangkan (langit biru berawan, padang rumput hijau segar, pepohonan 3D, pantai dan pulau alam tropis, pencahayaan matahari alami).
2. **Sistem Tanah & Bangunan Lengkap (4 Tingkat)**:
   - **Tingkat 0**: Tanah Kavling
   - **Tingkat 1**: KPR Subsidi (Rumah mungil 3D)
   - **Tingkat 2**: Dua KPR Subsidi (Townhouse ganda 3D)
   - **Tingkat 3**: Perumahan Elit (Mansion mewah 3D - kebal ambil alih)
   - Upgrade bangunan hanya dapat dilakukan saat fase gajian (melewati/mendarat di START), maksimal 1 tingkat per kota di akhir giliran.
3. **Struktur Harga & Sewa Resmi Berbasis 7 Kelompok Provinsi**:
   - Aceh & NTT (Rp 500 rb | Sewa: 100 rb / 300 rb / 600 rb / 1 jt | Bangun: 250 rb)
   - Sumbar & Sumsel (Rp 700 rb | Sewa: 140 rb / 420 rb / 840 rb / 1,4 jt | Bangun: 350 rb)
   - Jateng & DIY (Rp 900 rb | Sewa: 180 rb / 540 rb / 1,08 jt / 1,8 jt | Bangun: 450 rb)
   - Sulsel & Sumut (Rp 1,1 jt | Sewa: 220 rb / 660 rb / 1,32 jt / 2,2 jt | Bangun: 550 rb)
   - Bali & Jatim (Rp 1,4 jt | Sewa: 280 rb / 840 rb / 1,68 jt / 2,8 jt | Bangun: 700 rb)
   - Jabar (Rp 1,6 jt | Sewa: 320 rb / 960 rb / 1,92 jt / 3,2 jt | Bangun: 800 rb)
   - DKI Jakarta (Rp 1,8 jt | Sewa: 360 rb / 1,08 jt / 2,16 jt / 3,6 jt | Bangun: 900 rb)
   - *Bonus Monopoli Provinsi*: Kuasai seluruh kota di satu provinsi, sewa tanah kosong otomatis menjadi 2× lipat.
4. **Mekanisme Ambil Alih (Hostile Takeover)**:
   - Pemain yang mendarat di kota lawan dan telah membayar sewa berhak mengambil alih kota tersebut seharga 2× nilainya (tanah + seluruh bangunan).
   - Kota aman/kebal dari ambil alih jika: mencapai Perumahan Elit, berada di provinsi yang dikuasai penuh, atau sedang digadaikan.
5. **Sistem Gadai & Tebus Kapan Saja**:
   - Pemain dapat menggadaikan kota tanpa bangunan ke Kas Negara seharga 50% harga tanah kapan saja. Sewa nonaktif selama digadaikan.
   - Penebusan kembali sebesar 60% harga tanah.
6. **Transaksi Antarpemain (Sebelum Lempar Dadu)**:
   - Kirim Uang (langsung transfer).
   - Minta Uang (menunggu persetujuan target).
   - Usul Tukar Tanah (dengan persetujuan kedua belah pihak + uang tambahan).
7. **Panel "Lihat Aset" & Penanda Kepemilikan Interaktif**:
   - Tombol "Lihat Aset" untuk melihat rincian seluruh kota, tingkat bangunan, sewa, nilai gadai, dan status perlindungan.
   - Warna atap rumah & bingkai petak menyesuaikan warna pemain.
   - Bintang emas ⭐ dan efek pendaran cahaya pada properti milik pemain yang sedang aktif.
   - Klik kartu pemain untuk menyorot seluruh kota miliknya di papan.

---

## 2. Struktur Data Papan Permainan (24 Petak Alam Nusantara)
Papan dirancang melingkar (Perimeter Track 24 Petak) di atas padang alam nusantara:
- 0: **START (Titik Nol Nusantara)** - Gaji Rp 1.000.000 (Mode Normal)
- 1: **Banda Aceh** (Aceh, NTT)
- 2: **Warta Alam & Kuis Edukasi**
- 3: **Kupang** (Aceh, NTT)
- 4: **Bandara Komodo Labuan Bajo** (Transportasi)
- 5: **Padang** (Sumbar, Sumsel)
- 6: **Pos Jaga / Karantina Alam**
- 7: **Palembang** (Sumbar, Sumsel)
- 8: **Dana Gotong Royong Warga**
- 9: **Semarang** (Jateng, DIY)
- 10: **Yogyakarta** (Jateng, DIY)
- 11: **Pelabuhan Tanjung Emas** (Transportasi)
- 12: **Taman Wisata Alam (Bebas Parkir)**
- 13: **Makassar** (Sulsel, Sumut)
- 14: **Pajak PBB & Konservasi Alam**
- 15: **Medan** (Sulsel, Sumut)
- 16: **Denpasar (Bali)** (Bali, Jatim)
- 17: **Bansos & Subsidi Lingkungan**
- 18: **Masuk Karantina! (Pelanggaran Alam)**
- 19: **Surabaya** (Bali, Jatim)
- 20: **Bandung** (Jabar)
- 21: **Warta Alam & Kuis Edukasi**
- 22: **Bogor (Kota Hujan)** (Jabar)
- 23: **DKI Jakarta (Pusat Metropolitan)** (DKI Jakarta)

---

## 3. Komponen Frontend & Backend Engine
- **Server State**: Menangani aksi `BUY_PROPERTY`, `UPGRADE_PROPERTY`, `TAKEOVER_PROPERTY`, `MORTGAGE_PROPERTY`, `REDEEM_PROPERTY`, `TRANSFER_MONEY`, `REQUEST_MONEY`, `RESPOND_MONEY_REQUEST`, `TRADE_PROPERTY`.
- **Client UI**:
  - Skybox & Nature Island Canvas/CSS 3D dengan awan berarak, pohon, dan padang rumput hijau.
  - Dialog Ambil Alih Kota (Muncul seusai bayar sewa jika kas mencukupi dan kota tidak kebal).
  - Dialog Gadai / Tebus Kota.
  - Modal Kirim / Minta Uang & Usul Tukar Tanah.
  - Drawer / Modal "Lihat Aset".
