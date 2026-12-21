# Cinema Info (CIFO)

Cinema Info (CIFO) adalah aplikasi web katalog film yang mengambil daftar film populer dan hasil pencarian dari TMDB API. Setiap kartu film menampilkan poster, judul, tanggal rilis berformat Indonesia, serta skor rating dengan warna berbeda sesuai nilainya. Sinopsis akan muncul dari bawah kartu saat kursor diarahkan ke film tersebut.

## Fitur Utama

* Menampilkan daftar film populer dari TMDB API.
* Mencari film berdasarkan judul (minimal 3 karakter).
* Menampilkan sinopsis dengan efek slide saat hover kartu.
* Mewarnai skor rating secara otomatis: hijau (8.0 ke atas), biru (5.0 sampai 7.9), dan merah (di bawah 5.0).
* Memformat tanggal rilis ke bahasa Indonesia.
* Navigasi daftar film per halaman dengan tombol Previous Page dan Next Page.

## Teknologi yang Digunakan

* JavaScript (ES6+) dan Web Components (`app-navbar`, `popular-movies`)
* HTML5 dan CSS3
* Bootstrap 5.3 dan Bootstrap Icons
* Axios
* TMDB API
* Webpack 5 dan Babel

## Struktur Folder

```text
src/
├── app.js
├── index.html
├── script/
│   ├── components/
│   │   ├── app-navbar.js
│   │   └── popular-movies.js
│   ├── data/
│   │   ├── api.js
│   │   └── data-movie.js
│   └── view/
│       └── main.js
└── styles/
    └── main.css
```

## Cara Menjalankan di Lokal

1. Clone repositori ini lalu masuk ke folder proyek:
   ```bash
   git clone https://github.com/athafaiq91/my-movie.git
   cd my-movie
   ```
2. Install dependensi:
   ```bash
   npm install
   ```
3. Jalankan server pengembangan (port 8080):
   ```bash
   npm run start-dev
   ```
4. Untuk membangun file produksi ke folder `dist/`:
   ```bash
   npm run build
   ```

## Catatan API Key

Konfigurasi TMDB API berada di `src/script/data/api.js`. Jika ingin memakai API key milik sendiri, ganti nilai `API_KEY` di file tersebut dengan key dari akun TMDB Anda.

## Lisensi

ISC
