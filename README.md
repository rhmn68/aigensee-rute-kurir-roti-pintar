# Rute Kurir Roti Pintar

Game edukasi optimasi rute kurir roti untuk melatih kompetensi Computational Thinking siswa (Decomposition, Pattern Recognition, Abstraction, dan Algorithm).

## Tech Stack

- React 19 (TypeScript)
- Vite 6
- Tailwind CSS v4
- Motion

## Cara Menjalankan

### Prerequisites
- **Node.js** 18+ (disarankan LTS)
- npm (sudah termasuk saat instal Node.js)

### 1. Masuk ke direktori project
```bash
cd rute-kurir-roti-pintar
```

### 2. Instal dependensi
```bash
npm install
```

### 3. Jalankan mode development
```bash
npm run dev
```
Buka di browser: **http://localhost:3000/aigensee-rute-kurir-roti-pintar/**

> Base path project: `/aigensee-rute-kurir-roti-pintar/` (lihat `vite.config.ts`).

### 4. Build untuk produksi
```bash
npm run build
```
Hasil build ada di folder `dist/`.

### 5. Jalankan hasil build secara lokal
```bash
npm run preview
```
Lalu buka URL yang muncul di terminal, biasanya:
**http://localhost:4173/aigensee-rute-kurir-roti-pintar/**

### Jangan buka `dist/index.html` dengan drag-and-drop ke browser
Membuka file lewat protokol `file://` akan gagal (CORS / asset tidak termuat). Selalu sajikan `dist/` lewat HTTP, misalnya `npm run preview`, atau deploy ke hosting web.

## Script Lain

| Perintah | Keterangan |
| --- | --- |
| `npm run lint` | Cek TypeScript tanpa emit |
| `npm run clean` | Hapus artefak build |

## Embed di Aplikasi Buku

Simulasi bisa dimuat lewat `<iframe>` di dalam modal/dialog aplikasi host. Tombol **X** di pojok kanan atas halaman utama mengirim pesan ke window parent:

```js
{ type: 'close', source: 'rute-kurir-roti-pintar' }
```

Host cukup mendengarkan pesan tersebut lalu menutup modal-nya:

```js
window.addEventListener('message', (event) => {
  if (event.data?.type === 'close') {
    closeSimulationModal(); // fungsi penutup modal milik host
  }
});
```

Jika simulasi dibuka langsung (bukan iframe), tombol X mencoba `window.close()`, yang hanya berhasil bila tab dibuka lewat `window.open`.
