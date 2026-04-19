# Sistem Pakar: Diagnosa Penyakit THT

Program ini adalah sistem pakar sederhana yang dirancang untuk mendiagnosa berbagai penyakit THT (Telinga, Hidung, Tenggorokan) berdasarkan gejala yang dimasukkan oleh pengguna.

## Mekanisme Program

1.  **Representasi Pengetahuan**: 
    *   **Basis Gejala**: Daftar gejala disimpan dalam dictionary `gejala` menggunakan pemetaan kode (misalnya, `G37` untuk "Demam").
    *   **Basis Aturan**: Daftar penyakit disimpan dalam dictionary `penyakit`, di mana setiap penyakit memiliki daftar kode gejala (*list*) yang harus dipenuhi sebagai syarat diagnosa.

2.  **Input Pengguna**: 
    *   Pengguna diminta untuk memasukkan kode gejala (seperti `G1`, `G2`, dst) yang dipisahkan dengan tanda koma. 
    *   Program melakukan normalisasi input dengan mengubah teks menjadi huruf kapital dan menghapus spasi yang tidak perlu.

3.  **Logika Inferensi (Fungsi `diagnosa_penyakit`)**:
    *   Program mengonversi input pengguna menjadi sebuah `set` untuk pencarian yang efisien.
    *   Fungsi melakukan iterasi melalui basis aturan penyakit.
    *   Menggunakan metode `.issubset()`, program memeriksa apakah **semua** gejala yang disyaratkan oleh suatu penyakit terdapat dalam gejala yang dimasukkan pengguna.

4.  **Output**:
    *   Jika satu atau lebih penyakit memenuhi kriteria gejala tersebut, sistem akan menampilkan daftar nama penyakit yang terdeteksi.
    *   Jika tidak ada kecocokan yang sempurna, sistem akan memberikan informasi bahwa penyakit tidak ditemukan.

## Cara Penggunaan
Cukup jalankan file `tht.py`, lihat daftar gejala yang muncul di layar, lalu ketikkan kode gejalanya (contoh: `G37, G17, G8`).