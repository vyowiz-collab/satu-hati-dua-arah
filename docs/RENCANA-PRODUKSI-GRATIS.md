# Rencana Produksi Gratis — SATU HATI DUA ARAH

Dokumen ini menjadi acuan sebelum integrasi mesin AI. Jangan menampilkan fitur sebagai aktif sebelum benar-benar diuji.

## Alur yang dituju

1. **Persiapan cerita** — naskah 60 detik dibagi menjadi beberapa adegan pendek dengan dialog, durasi, dan arahan kamera.
2. **Referensi karakter** — satu referensi terpisah untuk Satria, Alya, dan Dimas; catat pakaian, rambut, ciri wajah, dan posisi.
3. **Storyboard** — susun urutan shot dan dialog untuk memeriksa kontinuitas sebelum generasi.
4. **Generasi klip** — gunakan model video yang mendukung image/reference-to-video dan gerakan nyata. Prioritaskan model open-source yang dapat dijalankan lokal atau layanan dengan kuota gratis yang jelas.
5. **Audio** — rekam/generasikan dialog Indonesia, lalu tambahkan ambience, musik, dan efek suara dengan lisensi yang sesuai.
6. **Penyuntingan akhir** — gabungkan klip, sinkronkan audio, atur 9:16 dan durasi sekitar 60 detik, lalu encode MP4.
7. **Pemeriksaan** — cek wajah dan kostum antarshot, dialog, suara, rasio, durasi, dan hasil putar di ponsel.

## Batasan teknis dan biaya

- GitHub Pages cocok untuk antarmuka web statis, bukan untuk menjalankan model video berat.
- GitHub Actions bukan tempat yang tepat untuk inferensi video GPU berdurasi panjang.
- Browser dapat menyusun storyboard dan merekam kanvas, tetapi itu tidak otomatis menghasilkan animasi karakter.
- Model open-source bukan berarti komputasinya gratis: perlu perangkat/GPU memadai atau komputasi pihak ketiga.
- Jangan menyimpan API key atau token di HTML, JavaScript publik, atau repositori.
- Sebelum memakai layanan eksternal, periksa kuota gratis, watermark, batas durasi, hak penggunaan, privasi unggahan, dan biaya setelah kuota habis.

## Tahap berikutnya

Sebelum memilih model, inventarisasi kemampuan perangkat yang akan dipakai (ponsel saja atau juga komputer dengan GPU). Setelah itu bandingkan opsi lokal/open-source dengan kuota gratis yang masih aktif. Tidak ada layanan tanpa batas yang diasumsikan tersedia.