# POS Kafe Kelompok 9 — Versi Lomba Tanpa PHP

Versi demonstrasi front-end murni: HTML5, CSS3, JavaScript, dan LocalStorage. Tidak membutuhkan PHP, MySQL, Node.js, atau server backend. Jalankan `index.html` di browser atau deploy folder ini ke hosting statis (GitHub Pages/Netlify/Vercel).

## Fitur
- Dashboard ringkasan penjualan, jumlah transaksi, menu, dan stok minimum.
- Input pesanan dengan keranjang, kuantitas, diskon, validasi pembayaran, perhitungan total/kembalian, dan cetak struk.
- Resep bahan per menu; stok bahan otomatis berkurang setelah transaksi.
- Validasi transaksi: resep wajib tersedia, stok wajib cukup, pembayaran tidak boleh kurang.
- CRUD menu, bahan baku, pegawai demo, dan reward.
- Barang masuk/keluar dan riwayat pergerakan stok.
- Riwayat penjualan dan filter tanggal.
- Tampilan responsif untuk desktop dan smartphone.
- Data demo tersimpan di LocalStorage browser.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di Chrome/Edge/Firefox.
3. Data demo otomatis tersedia. Gunakan menu dan buat transaksi.
4. Klik `Reset data demo` untuk mengembalikan data awal.

## Deployment statis
Upload seluruh isi folder ke hosting statis. Pastikan `index.html`, `style.css`, dan `app.js` berada pada root publik. Setelah live, uji URL dari perangkat lain dan jaringan seluler. Tambahkan URL aktif pada laporan lomba.

## Catatan batasan teknis
- LocalStorage hanya tersimpan pada browser/perangkat yang digunakan. Data tidak tersinkron antarperangkat, tidak cocok untuk multi-kasir bersamaan, dan dapat hilang jika data browser dihapus.
- Pergantian Admin/Pegawai hanya simulasi antarmuka, bukan autentikasi atau kontrol akses yang aman.
- QRIS dan transfer bukan payment gateway. Pembayaran hanya dicatat sebagai simulasi; jangan menyatakan pembayaran sudah terverifikasi.
- Versi ini ditujukan untuk demonstrasi lomba front-end sesuai batasan PHP yang disampaikan dosen. Versi PHP + MySQL tetap disimpan terpisah untuk UAS.
