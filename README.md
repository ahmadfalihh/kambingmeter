# 🐐 KambingMeter: Edisi Kearifan Lokal

Aplikasi web untuk mengestimasi berat kambing menggunakan deteksi AI dan pembanding bungkus rokok.

## Cara Menjalankan

1.  Pastikan Node.js sudah terinstal.
2.  Install dependencies (jika belum):
    ```bash
    npm install
    ```
3.  Jalankan server development:
    ```bash
    npm run dev
    ```
4.  Buka browser di alamat yang muncul (biasanya `http://localhost:5173`).

## Cara Pakai

1.  Masukkan **API Key Google Gemini** Anda (dapatkan di [aistudio.google.com](https://aistudio.google.com)).
2.  Ambil foto kambing dengan bungkus rokok di punggungnya atau dekat badan kambing sebagai referensi ukuran.
3.  Upload foto.
4.  Tunggu AI menerawang berat dan kondisi kambing.
5.  Dapatkan estimasi berat dan "Analisis Khodam".

## Teknologi

-   React + Vite
-   Tailwind CSS
-   Google Gemini API (Vision)
