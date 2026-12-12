<p align="center"><img src="public/logo.png" width="120" alt="Logo SIMBA"></p>

# SIMBA

Aplikasi **monitoring stok dan kasir (POS) untuk UMKM**. Pemilik toko memantau stok dan penjualan, staf melayani pembeli di mode Kasir, dan stok ikut berubah otomatis setiap ada transaksi. Bisa dibuka di browser dan dipasang di Android.

🌐 **Coba:** https://simbaapp.my.id

## Fitur

**Mode Monitoring (pemilik)**
- Dashboard: omzet, jumlah transaksi, total produk, stok menipis, grafik 7 hari, produk terlaris.
- Produk dan kategori (tambah, ubah, hapus), riwayat stok masuk dan keluar.
- Scan barcode lewat kamera untuk cek dan update stok cepat.
- Riwayat transaksi, laporan, dan ekspor ke Excel.
- Kelola staf (Owner dan Staff), termasuk email dan waktu login terakhir.
- QRIS dinamis untuk pembayaran.

**Mode Kasir**
- Daftar produk dengan pencarian dan filter kategori, scan barcode langsung ke keranjang.
- Checkout dengan hitung kembalian otomatis, riwayat transaksi hari ini.

**Lainnya**
- Login email atau Google, reset sandi.
- Mode gelap.
- Halaman bantuan, serta kritik dan saran yang diteruskan ke Discord.

## Cara kerjanya
- Stok disimpan di Supabase (PostgreSQL). Setiap perubahan di `stock_movements` memperbarui stok produk lewat trigger database.
- Checkout memanggil fungsi `checkout_transaction()`, jadi transaksi dan pengurangan stok terjadi dalam satu langkah atomik.
- Hak akses Owner dan Staff dijaga dengan Row Level Security.
- Versi Android memakai Capacitor dan membuka versi web SIMBA.

## Teknologi
Next.js, React, Supabase (Auth, PostgreSQL, Storage), Capacitor (Android), html5-qrcode / Barcode Detector, ExcelJS, jsPDF.

## Menjalankan di laptop

```bash
npm install
npm run dev
```

Buat file `.env.local`:

| Variabel | Isi |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | URL project Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Anon key Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (hanya di server, jangan dibagikan) |
| `NEXT_PUBLIC_SITE_URL` | Alamat situs, untuk tautan email |
| `DISCORD_FEEDBACK_WEBHOOK_URL` | Opsional: webhook untuk kritik dan saran |

Progres dan catatan pengembangan ada di [STATUS.md](STATUS.md).
