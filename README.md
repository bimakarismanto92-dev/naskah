# Naskah — Panduan Membuat APK lewat GitHub

APK Naskah dibangun otomatis oleh GitHub Actions. Kamu tidak perlu memasang Android Studio. Cukup upload folder ini ke GitHub, tunggu sekitar 5–10 menit, lalu unduh APK-nya.

Paling mudah dikerjakan dari **laptop** dengan browser Chrome.

---

## Langkah 1 — Buat repositori

1. Masuk ke **github.com**. Kalau belum punya akun, daftar dulu (gratis).
2. Klik tombol **+** di kanan atas → **New repository**.
3. Isi **Repository name**: `naskah`.
4. Pilih **Private** supaya kodenya tidak bisa dilihat orang lain.
5. Klik **Create repository**.

## Langkah 2 — Upload isi folder

1. Di halaman repositori yang baru, klik tautan **uploading an existing file**.
2. Ekstrak file ZIP ini di laptop.
3. Buka folder hasil ekstrak, pilih **semua isinya** (Ctrl+A), lalu seret ke halaman GitHub.
   Yang diseret isinya, bukan folder induknya. Di halaman GitHub harus terlihat `www`, `assets`, `package.json`, dan seterusnya.
4. Tunggu sampai semua file selesai terunggah, lalu klik **Commit changes**.

## Langkah 3 — Pastikan file workflow ikut terunggah

Di halaman utama repositori, cek apakah ada folder **`.github`**.

**Kalau tidak ada** (kadang folder yang namanya diawali titik tidak ikut terseret):

1. Klik **Add file** → **Create new file**.
2. Di kolom nama file, ketik persis: `.github/workflows/build-apk.yml`
3. Buka file `workflow-cadangan.txt` dari folder ZIP, salin semua isinya, lalu tempel ke editor GitHub.
4. Klik **Commit changes**.

Lakukan hal yang sama kalau file `.gitignore` tidak ikut. File ini tidak wajib, jadi boleh dilewati.

## Langkah 4 — Tunggu APK dibangun

1. Buka tab **Actions** di repositori.
2. Akan ada proses bernama **Build APK Naskah** yang sedang berjalan (ikon kuning).
   Kalau tidak muncul, klik **Build APK Naskah** di kiri → **Run workflow** → **Run workflow**.
3. Tunggu sekitar 5–10 menit sampai ikonnya berubah menjadi **centang hijau**.

## Langkah 5 — Unduh dan pasang APK

1. Klik proses yang sudah bercentang hijau.
2. Gulir ke bawah ke bagian **Artifacts**, lalu klik **Naskah-APK**. Yang terunduh adalah file ZIP.
3. Ekstrak ZIP tersebut. Di dalamnya ada **Naskah.apk**.
4. Kirim `Naskah.apk` ke HP Android, misalnya lewat Google Drive, WhatsApp ke diri sendiri, atau kabel USB.
5. Buka file tersebut di HP. Kalau muncul peringatan, pilih **Setelan** lalu izinkan **Instal aplikasi tak dikenal** untuk aplikasi yang dipakai membuka file.
6. Kalau Play Protect memberi peringatan, pilih **Detail lainnya** → **Tetap instal**.
   Peringatan ini muncul karena aplikasinya tidak berasal dari Play Store, bukan karena berbahaya.

Syarat minimal: **Android 8.0** atau lebih baru.

---

## Mengubah aplikasi nanti

- Isi aplikasi ada di **`www/index.html`**. Ubah file itu, langsung di GitHub (ikon pensil) atau upload ulang.
- Setiap ada perubahan di cabang `main`, GitHub otomatis membangun APK baru.
- APK baru bisa langsung dipasang menimpa yang lama, **tanpa uninstall**, dan dokumen di HP tetap aman.
  Ini bisa karena kunci tanda tangan (`keystore/debug.keystore`) selalu sama. **Jangan hapus atau ganti file itu.**

## Isi folder

| File / folder | Fungsi |
|---|---|
| `www/index.html` | Aplikasi Naskah (editor) |
| `www/lib/` | Library pembaca/pembuat .docx, supaya tetap jalan offline |
| `assets/` | Ikon dan layar pembuka aplikasi |
| `package.json`, `package-lock.json` | Daftar paket Capacitor |
| `capacitor.config.json` | Nama aplikasi (`Naskah`) dan ID paket (`id.naskah.app`) |
| `keystore/debug.keystore` | Kunci tanda tangan APK, agar update tidak perlu uninstall |
| `.github/workflows/build-apk.yml` | Resep GitHub untuk membangun APK |
| `workflow-cadangan.txt` | Salinan resep di atas, untuk langkah 3 |

## Kalau gagal

- **Ikon merah (gagal)** di tab Actions: klik prosesnya, buka langkah yang bertanda ✗, lalu salin pesan error-nya ke Claude.
- **Tab Actions kosong**: berarti file `.github/workflows/build-apk.yml` belum ada. Ulangi langkah 3.
- **"Aplikasi tidak terinstal"** saat update: hapus dulu versi lama, lalu pasang lagi. Ini hanya terjadi kalau file keystore pernah diganti.

## Catatan

- Dokumen tersimpan di dalam aplikasi, di HP itu saja. Untuk cadangan, simpan sebagai .docx ke Drive.
- Saat menyimpan, Android menampilkan menu **Bagikan**. Pilih Drive, aplikasi file, WhatsApp, atau email.
- File .docx hasil Naskah bisa dibuka di Word, WPS Office, Google Docs, dan LibreOffice.
