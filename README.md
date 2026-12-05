# 🎵 Phonkify

**Phonkify** adalah aplikasi streaming musik berbasis mobile yang berfokus pada genre musik Phonk. Aplikasi ini dikembangkan menggunakan Flutter dan Dart dengan Supabase sebagai backend utama.

Phonkify menyediakan pengalaman mendengarkan musik dengan antarmuka modern bertema gelap (*dark theme*), pemutar musik, pengelolaan playlist, koleksi lagu favorit, serta fitur chatbot AI yang terintegrasi di dalam aplikasi.

## 📱 Download Aplikasi

Versi Android Phonkify sudah tersedia dan dapat diunduh melalui GitHub Releases.

**[⬇️ Download Phonkify v1.0.0 (APK)](https://github.com/Azkakaban/Phonkify/releases/download/v1.0.0/app-release.apk)**

- Versi: 1.0.0
- Platform: Android
- Format: APK
- Ukuran: 56.9 MB

### Cara Instalasi

1. Buka link download di atas melalui perangkat Android.
2. Unduh file `app-release.apk`.
3. Buka file APK yang sudah diunduh.
4. Jika diminta, izinkan instalasi aplikasi dari sumber tersebut.
5. Tekan **Install** dan tunggu hingga proses selesai.
6. Buka aplikasi Phonkify.

## ✨ Fitur Utama

### 1. Autentikasi Pengguna
- Registrasi akun.
- Login dan logout.
- Pengelolaan sesi pengguna.
- Profil pengguna.

### 2. Music Streaming
- Menampilkan katalog lagu.
- Memutar lagu secara langsung.
- Pencarian lagu berdasarkan judul dan artis.
- Melihat informasi lagu.
- Pemutaran musik di latar belakang.

### 3. Music Player
- Play dan Pause.
- Next dan Previous.
- Mengatur posisi pemutaran (*Seek*).
- Mengatur kecepatan pemutaran (*Playback Speed*).
- Mini Player.
- Full Player.
- Kontrol pemutaran melalui notifikasi media Android.

### 4. Favorite dan Playlist
- Menambahkan lagu ke Favorite.
- Melihat koleksi lagu favorit.
- Membuat playlist.
- Mengelola playlist.
- Mengatur urutan lagu dalam playlist.

### 5. Trending dan Listening History
- Melihat lagu Trending.
- Melihat lagu yang baru diputar.
- Menyimpan riwayat pemutaran musik.

### 6. Phonkify AI
- Chatbot AI yang terintegrasi dalam aplikasi.
- Menjawab pertanyaan pengguna seputar aplikasi dan musik.
- Membantu memberikan rekomendasi musik.
- Menggunakan informasi katalog lagu yang tersedia untuk mendukung respons terkait musik.

### 7. Admin Management
Phonkify menyediakan dua jenis peran akun, yaitu User dan Admin.

Admin memiliki kemampuan pengguna biasa serta fitur tambahan untuk:
- Menambahkan lagu.
- Mengedit informasi lagu.
- Menghapus lagu.
- Mengelola daftar lagu Trending.

## 🛠️ Teknologi yang Digunakan

### Frontend
- **Flutter** — Framework pengembangan aplikasi mobile.
- **Dart** — Bahasa pemrograman utama.
- **Material Design / Custom UI** — Komponen dan antarmuka aplikasi.

### Backend dan Database
- **Supabase** — Backend utama aplikasi.
- **PostgreSQL** — Penyimpanan data aplikasi.
- **Supabase Auth** — Autentikasi pengguna.
- **Supabase Storage** — Penyimpanan file musik dan gambar.

### Audio Playback
- **just_audio** — Pengelolaan pemutaran audio.
- **audio_service** — Dukungan pemutaran audio di latar belakang dan integrasi kontrol media.

### Artificial Intelligence
- **Groq API** — Layanan AI untuk chatbot Phonkify.
- **Supabase Edge Functions** — Penghubung antara aplikasi dan layanan AI.

## 🏗️ Arsitektur Sistem

Phonkify menggunakan arsitektur client-server. Aplikasi Flutter berkomunikasi dengan Supabase untuk mengakses autentikasi, database, dan penyimpanan file.

Gambaran arsitektur:

```text
          PHONKIFY MOBILE APP
             Flutter / Dart
                   |
          -------------------
          |                 |
      Supabase          Phonkify AI
          |                 |
    -------------       Groq API
    |     |     |           |
   Auth  DB  Storage   Edge Functions
          |
     PostgreSQL
```

## 🚀 Menjalankan Proyek Secara Lokal

Jika ingin menjalankan source code Phonkify melalui komputer, ikuti langkah berikut.

### Persyaratan

Pastikan perangkat sudah memiliki:
- Flutter SDK.
- Dart SDK.
- Android Studio atau Android SDK.
- Visual Studio Code (opsional).
- Git.

### 1. Clone Repository

```bash
git clone https://github.com/Azkakaban/Phonkify.git
```

### 2. Masuk ke Direktori Proyek

```bash
cd Phonkify/phonkify
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Jalankan Aplikasi

Hubungkan perangkat Android atau jalankan emulator, kemudian gunakan:

```bash
flutter run
```

## 🔌 Koneksi Backend

Phonkify menggunakan konfigurasi Supabase yang sudah disiapkan di dalam proyek.

Konfigurasi Supabase berada pada:

```text
lib/core/config/supabase_config.dart
```

Pengguna yang ingin menjalankan aplikasi tidak perlu membuat proyek Supabase sendiri atau mengganti konfigurasi backend yang sudah tersedia.

Namun, koneksi internet diperlukan agar aplikasi dapat berkomunikasi dengan backend, mengambil data, melakukan autentikasi, dan menggunakan fitur yang membutuhkan layanan online.

## 📝 Catatan

- Aplikasi ini ditujukan untuk perangkat Android pada rilis v1.0.0.
- Koneksi internet diperlukan untuk mengakses layanan backend dan fitur online.
- Proses verifikasi email saat registrasi dapat mengalami pembatasan pengiriman karena menggunakan layanan SMTP bawaan Supabase. Jika terlalu sering melakukan registrasi, pengguna mungkin perlu menunggu sebelum meminta email verifikasi kembali.
- Fitur tertentu dapat bergantung pada ketersediaan layanan backend dan API yang digunakan.

## 📦 Release

| Versi | Platform | Keterangan |
|---|---|---|
| v1.0.0 | Android | Rilis pertama Phonkify |

Lihat seluruh versi aplikasi melalui halaman berikut:

**[GitHub Releases – Phonkify](https://github.com/Azkakaban/Phonkify/releases)**

## 👨‍💻 Repository

Source code proyek:

[https://github.com/Azkakaban/Phonkify](https://github.com/Azkakaban/Phonkify)

---

**Phonkify — Feel the Beat, Enjoy the Phonk.**
