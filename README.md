# Hitung Hari

Aplikasi HP gratis untuk menghitung hari. Bisa dipasang di layar utama dan dipakai tanpa internet.

**Buka aplikasinya:** https://thurzen.github.io/hitung-hari/

## Fitur

- **Selisih**: jarak antara dua tanggal dalam hari, minggu, bulan, dan jam, termasuk hari kerja, akhir pekan, dan hari libur.
- **Tambah**: tanggal berapa setelah atau sebelum sekian hari, minggu, bulan, tahun, atau hari kerja.
- **Kalender**: ubah tanggal Masehi ⇄ Hijriah, lihat harinya, berapa hari yang lalu atau lagi, weton, shio dan unsurnya, serta zodiak (info saja, tanpa ramalan).
- **Hitung mundur**: daftar acara penting dan sisa harinya, bisa diulang tiap tahun.
- **Umur**: usia tepat, total hari hidup, tanggal lahir Hijriah, weton, shio, zodiak, dan ulang tahun berikutnya.
- **Atur**: daftar hari libur yang bisa diubah, Sabtu kerja, cadangan data, dan tombol **Cek update**.

Data tersimpan di HP masing-masing saja; tidak ada yang dikirim ke server.

## Cara pasang di HP

**Android (Chrome):** buka link di atas → menu ⋮ → **Tambahkan ke layar utama** / **Instal aplikasi**.

**iPhone (Safari):** buka link di atas → tombol Bagikan → **Tambahkan ke Layar Utama**.

## Memperbarui aplikasi

Buka menu **Atur → Info → Cek update**. Kalau ada versi baru, aplikasi langsung memperbarui diri lalu muat ulang. Acara dan pengaturan tetap aman.

### Untuk pengembang: merilis versi baru

Naikkan nomor versi di tiga tempat, lalu push ke `main`:

1. `APP_VERSION` di `index.html`
2. `version` di `version.json` (isi juga `notes`)
3. `CACHE` di `sw.js`

## Catatan

Tanggal Hijriah memakai kalender Umm al-Qura, jadi bisa beda 1 hari dengan ketetapan Kemenag. Shio mengikuti tahun Imlek (berganti saat Imlek, bukan 1 Januari).

Daftar hari libur bawaan tahun 2026 adalah perkiraan. Cocokkan dengan SKB resmi dan ubah di menu Atur bila perlu.

## Lisensi

[MIT](LICENSE): bebas dipakai, disalin, dan diubah siapa saja.
