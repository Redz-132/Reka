# REKA — Inovasi untuk Hari Esok

Situs interaktif 2D untuk mengeksplorasi dampak kebiasaan pelajar dan transformasi kota dari 2026 menuju 2035.

## Menjalankan
Ekstrak folder `REKA`, lalu buka `index.html` di browser. Untuk pengalaman terbaik, jalankan melalui Live Server. Situs berjalan dari aset lokal dan tidak memerlukan instalasi atau CDN.

## Bagian utama
- **Beranda:** foto kota masa depan dari Canva menjadi background penuh di belakang teks hero; kartu peta/gambar crop di sisi kanan dihapus.
- **Lab Simulasi:** ilustrasi kota 2D memakai lapisan visual yang sama dengan halaman perbandingan. Pilihan tahun 2026/2035 mengubah kondisi dasar serta faktor perhitungan; empat slider mengubah lalu lintas, energi, sampah/air, dan ruang hijau secara langsung.
- **Bandingkan Kota:** dua gambar Canva; kondisi 2026 yang lebih padat/tercemar dan target 2035 yang lebih hijau/bersih. Gambar yang sama dipakai oleh visual kondisi kota pada Lab Simulasi. Sakelar tahun global menyorot sisi yang sesuai, sementara slider dan tombol posisi cepat tetap dapat mengatur perbandingan.
- **Enam Pilar Aksi:** enam kartu dengan foto Canva (bank sampah, panel surya, kompos, sepeda, panen air hujan, dan AQI), filter, status kesiapan, pilihan aksi, dan panel detail.
- **Bagian lainnya:** Dampak Sekolah, Peta Jalan & Kuis, Paspor Aksi, dan Metodologi.

## Catatan tampilan
Semua visual menggunakan ilustrasi 2D. Tidak ada renderer WebGL atau model 3D yang dimuat. Gerakan kartu dan slider menggunakan interaksi 2D.

## Publikasi
Agar QR pada Paspor Aksi membuka situs setelah hosting, isi URL situs pada atribut `content` di elemen `<meta name="reka-url">` pada `index.html`.

## Hubungan pilihan tahun dan visual
- Memilih **2026** menampilkan kondisi dasar kota 2026 di Lab dan mengarahkan fokus perbandingan ke sisi 2026.
- Memilih **2035** mengaktifkan faktor infrastruktur masa depan di Lab dan menyorot sisi 2035 di Bandingkan Kota.
- Menggeser slider Lab mengubah gambar secara langsung: mobilitas memengaruhi kendaraan, energi memengaruhi panel surya/turbin, pengelolaan sampah dan sisa makanan memengaruhi sampah serta air, dan gabungan skor memengaruhi langit/kabut serta ruang hijau.
- Halaman Bandingkan Kota tetap memperlihatkan dua kondisi tahun yang berbeda secara bersamaan; slider tengah menentukan seberapa banyak sisi 2026 atau 2035 yang terlihat.


## Aset Canva terbaru
File sumber gambar dari Canva disimpan utuh di `assets/canva-source/`. Pemetaan aset dan perubahan hero dijelaskan di `ASSET-UPDATE-NOTES.txt`.
