# AKSARA — pengolah dokumen Android (Menulis Tanpa Batas)

Kotlin, Jetpack Compose, Material 3, Room, DataStore, Storage Access Framework. Offline, tanpa izin internet.
Android 8.0 (API 26) ke atas. Source ini BELUM pernah dikompilasi sebagai APK (lihat "Status uji").

## Cara A — build APK di GitHub (bisa dari HP, gratis)
1. Buat akun github.com, lalu buat repository **Private** baru.
2. Ekstrak ZIP ini, unggah seluruh ISI folder AKSARA ke repository (termasuk folder `.github`).
   Di HP, folder tersembunyi sering terlewat: jika begitu, pilih *Add file > Create new file*, beri nama
   `.github/workflows/build-apk.yml`, lalu tempel isinya.
3. Buka tab **Actions** > *Build APK AKSARA* > **Run workflow**.
4. Setelah centang hijau, unduh artifact **AKSARA-apk**, ekstrak, dan pasang APK
   (izinkan "Instal aplikasi tidak dikenal").
Jika gagal (tanda merah), salin pesan galat dari log dan kirimkan untuk diperbaiki.

## Cara B — Android Studio
1. *File > Open* folder AKSARA, tunggu Gradle Sync (butuh internet sekali).
   Jika diminta wrapper, pilih Gradle 8.11.1.
2. *Build > Generate App Bundles or APKs > Build APK(s)* dengan varian **release**.
3. Hasil: `app/build/outputs/apk/release/app-release.apk`.

## Struktur
- `core/`      model dokumen, parser HTML, DOCX tulis/baca, TXT (Kotlin murni)
- `data/`      Room (metadata, folder), berkas isi dokumen, DataStore, cadangan
- `export/`    tata letak A4 untuk PDF, cetak, pratinjau; berbagi; impor
- `templates/` 25 template berisi
- `ui/`        layar Compose
- `assets/editor.html` area mengetik (WebView lokal di dalam aplikasi native)

## Keputusan desain
- Area ketik memakai WebView contentEditable lokal; semua layar dan toolbar lain native Compose.
  Ini bukan PWA: tidak ada server atau akses jaringan.
- DOCX dan PDF dibuat tanpa library pihak ketiga (java.util.zip dan android.graphics.pdf).
- `app/aksara.keystore` (sandi `aksara123`) hanya untuk pasang sendiri. Simpan agar pembaruan tidak
  memerlukan hapus-pasang. Buat kunci baru yang rahasia sebelum publikasi.

## Batasan
- Kertas A4 saja. Editor menampilkan teks mengalir; pembagian halaman, header, dan footer terlihat di Pratinjau.
- Font mengikuti font yang tersedia di Android; nama font tetap tersimpan di DOCX.
- Tata letak PDF bisa sedikit berbeda dari Microsoft Word.
- Impor DOCX tidak mempertahankan catatan kaki, komentar, bentuk, atau kolom; sel gabungan dipecah.
- Bahasa antarmuka hanya Indonesia.

## Status uji
Sudah diuji (di komputer, bukan Android): 25 template diekspor ke DOCX lalu diimpor kembali dengan teks sama;
DOCX dibuka LibreOffice; format, undo, cari/ganti, tabel, gambar di editor diuji pada Chromium.
Belum diuji: kompilasi Android, tampilan Compose, PDF, cetak, berbagi, database di perangkat.

## Daftar cek setelah terpasang
Buat dokumen > ketik > tutup paksa aplikasi > buka lagi; ekspor DOCX dan PDF; impor DOCX;
sisipkan gambar dan tabel; cadangkan lalu pulihkan; ganti tema.
