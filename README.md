# SATU HATI DUA ARAH

Studio produksi drama sekolah vertikal dengan pendekatan **gratis terlebih dahulu**.

## Tujuan produksi

- Video drama 60 detik, format vertikal 9:16.
- Tokoh berulang: Satria Rafisky, Alya, dan Dimas.
- Dialog bahasa Indonesia, musik, dan efek suara.
- Gerakan karakter dan ekspresi wajah yang konsisten.
- Hasil akhir MP4 untuk TikTok, Instagram Reels, dan Facebook Reels.

## Kondisi aplikasi saat ini

Aplikasi awal berada di `index.html`. Fitur yang sudah tersedia:
- Form referensi foto karakter.
- Pemilihan fokus adegan dan penyuntingan dialog.
- Penyusunan prompt video AI yang dapat disalin.
- Pratinjau storyboard 720 × 1280.
- Perekaman storyboard melalui browser ke WebM (dukungan tergantung browser).

**Batasan yang perlu diketahui:** pratinjau saat ini menggerakkan gambar dan kamera; itu bukan animasi tubuh atau sinkronisasi bibir berbasis AI. Prompt yang disalin juga belum menjalankan model video dari dalam aplikasi. Ekspor browser saat ini WebM, bukan MP4.

## Prinsip pengembangan

1. Gratis sebagai pilihan utama; jangan mengasumsikan layanan gratis menyediakan generasi tanpa batas.
2. Pertahankan `main` tetap aman; pengembangan dilakukan di cabang terpisah.
3. Jangan mengirim foto pribadi ke server tanpa persetujuan yang jelas.
4. Pisahkan tahap storyboard, generasi klip, audio, dan penggabungan akhir.
5. Uji setiap fitur dan jelaskan batasannya sebelum menyebutnya selesai.

## Rencana bertahap

- [x] Membuat cabang pengembangan terpisah.
- [x] Mendokumentasikan kondisi awal dan sasaran proyek.
- [ ] Merapikan studio karakter, adegan, dan storyboard.
- [ ] Menambahkan pengelolaan audio dan alur klip per adegan.
- [ ] Mengevaluasi jalur generasi video open-source/gratis yang realistis.
- [ ] Menambahkan penggabungan dan ekspor MP4 yang benar.
- [ ] Menguji hasil di perangkat seluler.

## Cara menjalankan

Buka `index.html` melalui browser modern. Untuk fitur browser seperti Clipboard dan perekaman media, jalankan melalui localhost atau hosting HTTPS bila diperlukan.

## Catatan biaya

GitHub menyimpan kode dan riwayat proyek; GitHub bukan mesin generasi video. Model video AI membutuhkan komputasi yang cukup besar. Jalur lokal/open-source dapat mengurangi biaya layanan, tetapi mungkin memerlukan GPU dan waktu proses lebih lama.