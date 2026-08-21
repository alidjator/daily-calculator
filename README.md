# Kalkulator & Visualisasi Renovasi Rumah

Kumpulan tool interaktif berbasis HTML (single-file, tanpa perlu install apa pun) untuk merencanakan renovasi rumah: keramik lantai, pencahayaan downlight, dan estimasi biaya listrik — semua berjalan langsung di browser.

## 📁 Isi Repo

| File | Deskripsi |
|---|---|
| `pola-keramik-hexa.html` | Kalkulator & visualisasi pola keramik **hexagon** |
| `pola-keramik-persegi.html` | Kalkulator & visualisasi pola keramik **persegi / persegi panjang (biasa)** |
| `kalkulator-downlight.html` | Kalkulator jumlah, watt, dan layout jarak **lampu downlight/recessed** |
| `kalkulator-listrik.html` | Kalkulator konsumsi **kWh** & estimasi **biaya listrik (Rupiah)** per bulan |

---

## 🧱 Kalkulator Keramik

`pola-keramik-hexa.html` & `pola-keramik-persegi.html`

**Fitur bersama:**
- Gambar denah ruangan **skala penuh** sesuai ukuran asli (default 4×4 m, bisa diubah)
- Klasifikasi otomatis **keping utuh** vs **keping perlu dipotong** (ditandai garis oranye)
- Ringkasan kebutuhan: jumlah keping, luas ruangan, estimasi beli + cadangan waste
- **Gradasi warna** abu → hitam secara diagonal (kiri‑atas dominan abu, kanan‑bawah merambat hitam) dengan variasi acak antar keping — tombol *"Acak ulang tekstur"* untuk reroll, input *"Intensitas acak"* untuk atur kekuatan variasi
- Input yang bisa disesuaikan: ukuran keramik, lebar nat (grout), ukuran ruangan

**Khusus hexagon:**
- Toggle arah pola: **Pointy-top** vs **Flat-top**
- Cadangan beli disarankan **+15%** (potongan hexagon lebih banyak sisa)

**Khusus persegi:**
- Input panjang & lebar terpisah (mendukung keramik persegi panjang / plank, mis. 30×60 cm)
- Toggle pola pemasangan: **Grid Lurus** vs **Bata (Offset 50%)**
- Cadangan beli disarankan **+10%**

---

## 💡 Kalkulator Downlight

`kalkulator-downlight.html`

Menghitung kebutuhan pencahayaan berdasarkan kaidah standar (luas × lux target → total lumen → jumlah titik lampu), lalu menyusunnya ke grid simetris dan memvalidasi jaraknya terhadap aturan **spacing-to-height ratio (1,0–1,5× tinggi plafon)** — jumlah lampu otomatis ditambah kalau jaraknya terlalu renggang.

**Fitur:**
- Preset jenis ruangan dengan target lux standar (ruang tamu, kamar tidur, dapur, kantor, dll)
- Input watt, efikasi (lm/W), dan faktor kerugian yang bisa disesuaikan dengan spek produk asli
- Visualisasi denah dengan efek *glow* menunjukkan sebaran cahaya & jarak ke dinding
- Estimasi konsumsi & biaya listrik bulanan dari total watt yang terpasang
- Panduan best practice: beam angle, task lighting, temperatur warna, CRI, IC-rated, dimmable

---

## ⚡ Kalkulator Listrik (kWh → Rupiah)

`kalkulator-listrik.html`

Daftar perangkat elektronik rumah tangga (bisa tambah/hapus, ada preset alat umum) dikonversi jadi kWh dan estimasi tagihan bulanan.

**Fitur:**
- Tabel alat: nama, watt, jumlah, jam pakai/hari → dihitung otomatis jadi kWh/hari
- Grafik bar — alat paling boros ditandai warna oranye
- Golongan tarif PLN (450 VA – 6.600 VA, subsidi/non-subsidi) atau isi tarif manual
- Opsi PPJ (Pajak Penerangan Jalan) dan biaya beban bulanan (pascabayar)

---

## 🚀 Cara Pakai

1. Download file `.html` yang diinginkan
2. Buka langsung di browser (double-click, atau `Open With > Browser`)
3. Sesuaikan input di masing-masing tool — gambar & angka otomatis ter-update
4. Screenshot atau gunakan angka ringkasan sebagai acuan belanja & pemasangan

Tidak perlu server, tidak perlu instalasi — murni HTML/CSS/JavaScript yang berjalan sepenuhnya di sisi browser.

## 🛠️ Teknis

- Vanilla JavaScript + HTML5 Canvas (tanpa dependency eksternal selain Google Fonts untuk tipografi)
- Perhitungan geometri hexagon menggunakan formula standar *pointy-top/flat-top hex grid*
- Warna acak per keping bersifat deterministik (stabil selama seed sama) menggunakan hash-based pseudo-random
- Layout downlight menggunakan algoritma grid-fitting yang menyeimbangkan jumlah lampu vs keseragaman jarak

## ⚠️ Disclaimer

Semua angka pada tool ini adalah **estimasi** berdasarkan perhitungan geometris/standar umum. Tarif listrik mengikuti ketetapan PLN periode berjalan (bisa berubah tiap triwulan) dan PPJ berbeda tiap daerah. Selalu sesuaikan dengan kondisi lapangan dan rekomendasi toko/tukang/instalatir sebelum eksekusi.

---

*Dibuat dengan bantuan Claude.*
