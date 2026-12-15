# KaizenFin

Aplikasi pencatat keuangan pribadi sederhana dengan slogan "Atur keuangan, wujudkan masa depanmu". Kamu bisa mencatat pemasukan dan pengeluaran, lalu melihat saldo total yang ikut berubah otomatis.

**Demo tampilan:** [kaizen-fin.vercel.app](https://kaizen-fin.vercel.app)

![Tampilan KaizenFin](docs/screenshot.jpg)

Demo di Vercel hanya menampilkan antarmukanya. Menyimpan, mengubah dan menghapus data butuh server Express yang berjalan di komputer kamu (lihat di bawah).

## Fitur

- Tambah saldo (pemasukan) dan tarik saldo (pengeluaran), masing-masing dengan nama, metode dan jumlah.
- Saldo total dihitung ulang setiap ada data baru, diubah atau dihapus.
- Ubah dan hapus catatan.
- Halaman beranda, pemasukan, pengeluaran dan profil.

## Teknologi

- **Frontend:** HTML, CSS dan JavaScript murni. Potongan halaman di `app/code/html` dimuat lewat `fetch`.
- **Backend:** Node.js dengan Express.
- **Penyimpanan:** file JSON di `app/database/data.json`.

## Menjalankan di komputer

```bash
npm install
npm start
```

Lalu buka http://localhost:3000. Untuk mode pengembangan yang restart otomatis saat file berubah, pakai `npm run dev` (butuh `nodemon`, misalnya lewat `npx nodemon` atau `npm i -g nodemon`).

## API

| Metode | Path | Fungsi |
| --- | --- | --- |
| POST | `/save-data` | Simpan pemasukan atau pengeluaran (`dataName`, `nama`, `metode`, `jumlah`) |
| GET | `/get-data/:dataName` | Ambil data `pemasukan`, `pengeluaran` atau `total` |
| PUT | `/edit-data/:id?dataName=...` | Ubah satu catatan |
| DELETE | `/delete-data/:id?dataName=...` | Hapus satu catatan |

## Struktur folder

```
index.html            halaman utama
app/server/server.js  server Express dan API
app/database/         data.json
app/code/html/        potongan halaman (navbar, header, beranda, pemasukan, pengeluaran, profil)
app/code/css/         gaya
app/code/js/          pemuat halaman dan logika form
assets/img/           logo dan avatar
```
