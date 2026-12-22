# lifecycle-app

Aplikasi web berbasis **React JS** dan **Vite** untuk mendemonstrasikan serta menguji siklus hidup komponen (*component lifecycle*) pada React—mulai dari tahap *mounting*, *updating*, hingga *unmounting*.

Proyek ini dibuat untuk memenuhi praktikum mata kuliah **Workshop Pemrograman Web 4** (Semester 5), Program Studi Teknologi Rekayasa Perangkat Lunak (TRPL), Politeknik Enjinering Indorama.

## Identitas

- **Nama:** Kirana Larasati Dewi (NIM: `202404009`)
- **Program Studi:** Teknologi Rekayasa Perangkat Lunak (TRPL)
- **Institusi:** Politeknik Enjinering Indorama
- **Mata Kuliah:** Workshop Pemrograman Web 4

## Teknologi yang Digunakan

- **React** `^19.3.1` & **React DOM** `^19.3.1`
- **Vite** `^8.4.3`
- **@vitejs/plugin-react** `^6.3.1`
- **@vitejs/devtools** `^0.9.2` (aktif saat mode `serve` / *development*)
- **ESLint** `^10.17.0` dengan `eslint-plugin-react-hooks` & `eslint-plugin-react-refresh`
- **Node.js & npm**

## Arsitektur Aplikasi

```text
Browser
  ↓
index.html
  ↓
src/main.jsx
  ↓
src/App.jsx
  ├── (Komponen Anak / Lifecycle Component 1)
  └── (Komponen Anak / Lifecycle Component 2)
```

## Struktur Folder dan File

```text
lifecycle-app/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   ├── react.svg
│   │   └── vite.svg
│   ├── components/
│   │   └── (file komponen lifecycle)
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## Cara Menjalankan Proyek

1. **Clone repositori**
   ```bash
   git clone [https://github.com/rannxvtly/](https://github.com/rannxvtly/)<nama-repositori>.git
   cd lifecycle-app
   ```

2. **Install dependensi**
   ```bash
   npm install
   ```

3. **Jalankan development server**
   ```bash
   npm run dev
   ```
   Buka URL lokal yang ditampilkan di terminal (biasanya `http://localhost:5173`).

## Skrip yang Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan lokal dengan HMR |
| `npm run build` | Mengompilasi aplikasi ke folder `dist/` untuk produksi |
| `npm run lint` | Menjalankan pemeriksaan kualitas kode dengan ESLint |
| `npm run preview` | Menjalankan pratinjau lokal dari hasil build `dist/` |

## Konsep yang Dipelajari

- **Mounting:** Inisialisasi dan pemasangan komponen pertama kali ke dalam DOM.
- **Updating:** Proses render ulang ketika terjadi perubahan *state* atau *props*.
- **Unmounting:** Pelepasan komponen dari DOM dan proses *cleanup* pada *side effect* (misalnya melalui `return` di dalam `useEffect`).

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan dokumentasi praktikum.
