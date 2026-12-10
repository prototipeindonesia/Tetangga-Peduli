# Tetangga Peduli - Frontend MVP

Platform digital gotong royong dan solidaritas masyarakat. Dibuat menggunakan HTML, CSS, dan JavaScript murni agar mudah diunggah melalui HP ke GitHub dan dapat dijalankan melalui GitHub Pages.

## Cara menjalankan
1. Unggah seluruh isi folder ini ke repository GitHub.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu Save.
5. Tunggu proses deployment dan buka URL GitHub Pages yang diberikan.

Tidak perlu npm install atau build.

## Akun demo
| Peran | Email | Password |
|---|---|---|
| Super Admin | `super@tetanggapeduli.id` | `super123` |
| Admin Wilayah | `admin@tetanggapeduli.id` | `admin123` |
| Warga | `user@tetanggapeduli.id` | `user123` |

## Fitur yang tersedia
- Login demo dengan tiga peran.
- Dashboard sesuai peran.
- Permintaan bantuan, verifikasi, dan perubahan status.
- Direktori relawan dan pendaftaran relawan.
- Katalog barang sosial dan simulasi peminjaman.
- Program gotong royong.
- Ringkasan laporan dan ekspor CSV.
- Manajemen pengguna untuk Super Admin.
- Pencarian dan filter data.
- Penyimpanan data browser menggunakan LocalStorage.
- Tampilan responsif untuk HP dan desktop.

## Batasan penting sebelum produksi
Ini adalah **frontend MVP/demo**, bukan sistem produksi yang aman untuk data warga sungguhan. Data disimpan di browser perangkat dan dapat diubah oleh pengguna melalui browser. Login demo tidak memiliki autentikasi server. Data tidak tersinkron antarperangkat, tidak ada verifikasi OTP sungguhan, peta masih berupa placeholder, dan peminjaman barang masih simulasi.

Sebelum dipakai publik, integrasikan backend/API, database terpusat, autentikasi server (misalnya Firebase Authentication atau backend sendiri), role-based access control di server, aturan akses per wilayah, validasi input, audit log server, HTTPS, backup, serta kebijakan privasi dan retensi data. Jangan memasukkan NIK, alamat lengkap, data kesehatan, atau informasi sensitif warga ke versi demo ini.
