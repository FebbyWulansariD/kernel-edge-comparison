# kernel-edge-comparison
Aplikasi web interaktif berbasis HTML5 Canvas dan JavaScript untuk membandingkan operator deteksi tepi berbasis gradien turunan pertama (**Sobel**, **Prewitt**, **Roberts**, dan **Scharr**).

## Fitur Utama

* **Unggah & Pratinjau Citra Sumber:** Mendukung format `.jpg`, `.jpeg`, `.png`, dan `.bmp` beserta informasi resolusi gambar (`lebar × tinggi px`).
* **Empat Operator Gradien:**
  * **Sobel ($3 \times 3$):** Memberi bobot tengah `2` untuk perataan ringan dan respons tepi yang seimbang.
  * **Prewitt ($3 \times 3$):** Menggunakan bobot seragam `1` sehingga hasil gradien tampak lebih lembut.
  * **Roberts ($2 \times 2$):** Menghitung selisih diagonal lokal tanpa *smoothing* untuk menghasilkan garis tepi tipis.
  * **Scharr ($3 \times 3$):** Menggunakan bobot `3` dan `10` untuk meningkatkan akurasi arah gradien dan ketegasan tepi.
* **Visualisasi Matriks Kernel Aktif:** Menampilkan susunan bobot `Gx` dan `Gy` secara langsung saat operator dipilih.
* **Tiga Panel Hasil Keluaran:** Menampilkan **Gradient Magnitude**, **X Direction** (`Gx`), dan **Y Direction** (`Gy`) secara berdampingan.
