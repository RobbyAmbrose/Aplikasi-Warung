# Aplikasi-Warung
Nota belanja, List Produk dan Harga Produk

# Nota Belanja — Warung Kuningan

Aplikasi kasir ringan yang berjalan di browser. Katalog produk, informasi toko, dan keranjang tersimpan di browser yang sama melalui `localStorage`.

## Menjalankan

Buka `index.html` di browser untuk menggunakan katalog dan fitur nota/cetak standar. Untuk Bluetooth, sajikan folder ini lewat `localhost` atau HTTPS, lalu buka dengan Chrome atau Edge pada perangkat yang mendukung Web Bluetooth. Contoh server lokal:

```sh
python3 -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Cetak Bluetooth 58 mm

Pilih **Hubungkan printer Bluetooth**, pilih printer BLE, lalu buat nota dan tekan **Cetak nota**. Aplikasi mencoba protokol ESC/POS dan karakteristik GATT tulis yang umum. Printer BLE berbeda-beda; sebagian printer 58 mm hanya menerima koneksi Bluetooth Classic atau menggunakan protokol khusus, sehingga tidak dapat dicetak langsung lewat Web Bluetooth. Dalam kondisi itu, tombol cetak memakai dialog cetak browser sebagai alternatif.

Ukuran nota browser disetel ke 58 mm. Atur skala dan margin di dialog cetak perangkat jika hasil cetak tidak pas.
