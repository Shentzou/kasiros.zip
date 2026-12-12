KIRITO'S — Demo toko online

Cara menjalankan:
1. Ekstrak ZIP.
2. Buka folder kiritos_store.
3. Klik dua kali index.html atau buka dengan browser.

Fitur:
- Katalog 8 produk contoh, pencarian, kategori, detail produk.
- Keranjang belanja tersimpan di localStorage.
- Checkout dengan pilihan QRIS / transfer bank.
- Checkout menyiapkan ringkasan pesanan dan mengarah ke WhatsApp admin.
- Responsive, animasi reveal, hover, marquee, dan hero motion.

Interaksi tambahan:
- Header menempel di atas, bar progres scroll, tombol kembali ke atas, dan menu aktif mengikuti section.
- Tambah ke keranjang: animasi produk terbang ke BAG, badge membesar, notifikasi (toast) dengan tombol Lihat.
- Hapus item keranjang bisa diurungkan. Maksimal 10 unit per produk.
- Progress gratis ongkir di keranjang (batas Rp 2.500.000, sama dengan banner atas).
- Simpan produk (ikon hati) + filter Saved, tersimpan di localStorage "kiritos-saved".
- Urutkan produk (harga / nama), jumlah hasil, tombol reset filter. Tekan "/" untuk mencari.
- Detail produk: panah prev/next (tombol, keyboard kiri/kanan, geser di HP), pilih jumlah, Share (tautan #produk-ID).
- Checkout: validasi per kolom (nama, nomor WhatsApp Indonesia, alamat) dan tombol Copy order summary.
- Aksesibilitas: fokus terkunci di dalam drawer/modal dan kembali ke tombol asal saat ditutup.

PENTING SEBELUM DIPAKAI JUALAN:
- Data produk, harga, foto, stok dan deskripsi masih contoh/demo.
- Ganti nomor WhatsApp admin pada localStorage key "kiritos-admin-phone" (default nomor contoh 6281234567890) melalui DevTools, atau ubah nilai default di index.html.
- QRIS dan rekening belum terhubung. Admin mengirim instruksi pembayaran setelah menerima pesanan.
- Ini frontend statis, belum memiliki database/admin panel, validasi server, atau payment gateway. Jangan menganggap pesanan sudah tersimpan di server.
- Untuk transaksi sungguhan, tambahkan backend/database dan payment gateway resmi atau proses verifikasi pembayaran manual.
