# SOP Verifikasi Data Perizinan - DKP JABAR (Frontend)

Ini adalah proyek frontend untuk aplikasi **SOP Verifikasi Data Perizinan Dinas Kelautan & Perikanan Provinsi Jawa Barat**. Dibangun menggunakan React dan Tailwind CSS, aplikasi ini menyediakan antarmuka pengguna untuk mengelola, memverifikasi, dan melaporkan data perizinan.

## Panduan Integrasi Frontend (React) ke Backend (Laravel Blade)

Panduan ini menjelaskan cara mengintegrasikan aplikasi React ini ke dalam proyek Laravel 12 yang sudah ada menggunakan Vite.

### Prasyarat

1.  **Node.js dan NPM**: Pastikan terinstal di mesin pengembangan Anda.
2.  **Composer**: Pastikan terinstal untuk manajemen dependensi PHP.
3.  **Proyek Laravel 12**: Proyek Laravel yang baru atau sudah ada, siap untuk diintegrasikan.

---

### Langkah 1: Pindahkan File Frontend ke Proyek Laravel

1.  **Salin Semua File**: Salin semua file dari proyek React ini (termasuk `package.json`, `index.html`, `src/`, `components/`, dll.) ke dalam direktori root proyek Laravel Anda.

2.  **Struktur Direktori**: Setelah disalin, struktur direktori di Laravel Anda akan terlihat seperti ini:

    ```
    laravel-project/
    ├── app/
    ├── bootstrap/
    ├── config/
    ├── database/
    ├── public/
    ├── resources/
    │   ├── views/
    │   │   └── welcome.blade.php  <-- Kita akan modifikasi ini
    ├── routes/
    ├── storage/
    ├── tests/
    ├── vendor/
    ├── components/               <-- Direktori React
    ├── constants.ts              <-- File React
    ├── index.html                <-- File React
    ├── index.tsx                 <-- File React
    ├── App.tsx                   <-- File React
    ├── ... (file-file React lainnya)
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.js            <-- Konfigurasi Vite
    ```

### Langkah 2: Konfigurasi `vite.config.js`

Buka atau buat file `vite.config.js` di root proyek Laravel dan konfigurasikan agar Vite dapat bekerja dengan Laravel.

```javascript
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel({
            input: ['index.tsx'], // Arahkan ke file entri React
            refresh: true,
        }),
        react(), // Tambahkan plugin React
    ],
});
```

### Langkah 3: Instal Dependensi NPM

Di terminal, dari direktori root proyek Laravel, jalankan perintah berikut untuk menginstal semua dependensi frontend, termasuk React, Tailwind, dan Vite plugin.

```bash
npm install
npm install -D vite laravel-vite-plugin @vitejs/plugin-react
npm install react react-dom recharts
npm install -D tailwindcss postcss autoprefixer
```

### Langkah 4: Konfigurasi Tailwind CSS

Jika belum ada, buat file `tailwind.config.js`.

```bash
npx tailwindcss init -p
```

Kemudian, konfigurasikan file `tailwind.config.js` untuk memindai file-file React Anda.

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./resources/**/*.blade.php",
    "./index.html",
    "./{App,index}.tsx",
    "./components/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### Langkah 5: Modifikasi Template Blade Utama

Ubah file `resources/views/welcome.blade.php` (atau Blade file utama Anda) untuk memuat aset yang dikompilasi oleh Vite dan menyediakan root `div` untuk aplikasi React.

```php
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>SOP Verifikasi Data Perizinan - DKP JABAR</title>

        <!-- Fonts -->
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
        <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

        <!-- Vite Assets -->
        @viteReactRefresh
        @vite('index.tsx')

        <style>
          body { font-family: 'Inter', sans-serif; }
        </style>
    </head>
    <body class="antialiased bg-gray-100">
        <div id="root"></div>
    </body>
</html>
```

**Penting**: Perhatikan direktif `@vite('index.tsx')`. Ini memberitahu Laravel untuk memuat file entri React Anda. `@viteReactRefresh` mengaktifkan Hot Module Replacement (HMR) untuk pengalaman pengembangan yang lebih baik.

### Langkah 6: Hapus `index.html` dari Direktori `public`

Laravel menggunakan `public/index.php` sebagai titik masuk. Jika ada `public/index.html`, beberapa server mungkin akan menampilkannya terlebih dahulu. Hapus `index.html` dari direktori `public` jika ada. File `index.html` utama kita berada di root proyek dan hanya digunakan oleh Vite selama pengembangan.

### Langkah 7: Jalankan Aplikasi

Sekarang Anda siap untuk menjalankan aplikasi gabungan.

1.  **Jalankan Server Pengembangan Vite**: Buka terminal pertama dan jalankan:
    ```bash
    npm run dev
    ```
    Ini akan memulai server Vite dan memantau perubahan pada file frontend Anda.

2.  **Jalankan Server Laravel**: Buka terminal kedua dan jalankan:
    ```bash
    php artisan serve
    ```
    Ini akan memulai server PHP Laravel.

Sekarang, buka `http://127.0.0.1:8000` (atau URL yang ditampilkan oleh `artisan serve`) di browser Anda. Anda akan melihat aplikasi React berjalan di dalam halaman Laravel Blade.

### Langkah 8: Build untuk Produksi

Ketika Anda siap untuk mendeploy aplikasi Anda, jalankan perintah build Vite:

```bash
npm run build
```

Perintah ini akan mengkompilasi dan meminimalkan aset React Anda ke dalam direktori `public/build`. Laravel secara otomatis akan menggunakan aset yang sudah di-build ini di lingkungan produksi. Anda hanya perlu mendeploy seluruh proyek Laravel seperti biasa.
