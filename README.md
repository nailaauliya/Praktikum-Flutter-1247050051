
# Praktikum Pengembangan Aplikasi Mobile
## Modul 13 dan Modul 14 - Flutter

### Identitas Mahasiswa

| Keterangan | Identitas |
| --- | --- |
| Nama | Naila Aghna A.P. |
| NIM | 1247050051 |
| Kelas | C |

Repository ini berisi hasil pengerjaan praktikum Modul 13 dan Modul 14 mengenai pengenalan Flutter serta implementasi layout dan widget menggunakan bahasa pemrograman Dart.

---

# Modul 13 - Flutter Pendahuluan

Pada modul ini dilakukan instalasi dan konfigurasi Flutter, pembuatan project, serta implementasi StatelessWidget dan StatefulWidget.

**Folder project:** [flutter_naila_aghna](./flutter_naila_aghna)

### 1. Instalasi dan Konfigurasi Flutter

Melakukan instalasi Flutter SDK, konfigurasi environment variable (PATH), serta pemeriksaan awal menggunakan perintah `flutter doctor`. Pengembangan aplikasi dilakukan menggunakan Visual Studio Code.

![Konfigurasi Flutter](screenshots/modul13/01-flutter-doctor.png)

### 2. Membuat Project Flutter

Membuat project Flutter dengan nama `flutter_naila_aghna` dan menjalankan aplikasi bawaan Flutter melalui browser Google Chrome.

![Flutter Demo](screenshots/modul13/02-flutter-demo.png)

### 3. StatelessWidget

Mengimplementasikan StatelessWidget untuk menampilkan teks "Hello world!" pada bagian tengah halaman.

![StatelessWidget](screenshots/modul13/03-stateless-widget.png)

### 4. StatelessWidget dengan Heading

Membuat class Heading untuk menampilkan teks dengan ukuran 24 dan ketebalan huruf bold.

![Heading](screenshots/modul13/04-heading.png)

### 5. StatefulWidget

Mengimplementasikan StatefulWidget melalui class BiggerText. Pada percobaan ini, tombol Perbesar digunakan untuk mengubah ukuran teks dari 16 menjadi 32 menggunakan fungsi `setState()`.

**Sebelum tombol Perbesar ditekan:**

![StatefulWidget Sebelum](screenshots/modul13/05-stateful-sebelum.png)

**Setelah tombol Perbesar ditekan:**

![StatefulWidget Sesudah](screenshots/modul13/06-stateful-sesudah.png)

---

# Modul 14 - Flutter Layout dan Widget

Pada modul ini dilakukan percobaan menggunakan berbagai widget untuk mengatur tampilan aplikasi Flutter. Widget yang dipelajari kemudian diterapkan dalam pembuatan halaman detail tempat wisata.

**Folder project:** [modul14_naila_aghna](./modul14_naila_aghna)

### 1. Scaffold

Menggunakan Scaffold sebagai struktur dasar halaman yang terdiri dari AppBar, body, dan FloatingActionButton.

![Scaffold](screenshots/modul14/01-scaffold.png)

### 2. Container

Menggunakan Container untuk menampilkan teks "Hi" dengan latar belakang berwarna biru, margin sebesar 10, dan ukuran teks sebesar 40.

![Container](screenshots/modul14/02-container.png)

### 3. Dekorasi Container

Menerapkan BoxDecoration pada Container untuk memberikan warna latar belakang merah.

![Dekorasi Container](screenshots/modul14/03-dekorasi-container.png)

### 4. Shadow

Menambahkan efek bayangan pada Container menggunakan BoxShadow dengan warna hitam, Offset(3, 6), dan blurRadius sebesar 10.

![Shadow](screenshots/modul14/04-shadow.png)

### 5. Center

Menggunakan widget Center untuk menempatkan teks pada bagian tengah halaman.

![Center](screenshots/modul14/05-center.png)

### 6. Row

Menggunakan widget Row untuk menyusun ikon share, thumb up, dan thumb down secara horizontal dengan jarak yang merata menggunakan MainAxisAlignment.spaceEvenly.

![Row](screenshots/modul14/06-row.png)

### 7. Latihan 1 - Membuat Tampilan Detail Tempat Wisata

Membuat halaman detail wisata Farm House Lembang dengan menggabungkan widget Scaffold, SafeArea, Column, Container, Row, Icon, dan Text.

Halaman menampilkan nama tempat wisata, hari operasional, jam operasional, harga tiket, serta deskripsi tempat wisata sesuai contoh pada modul.

![Latihan 1](screenshots/modul14/07-latihan-1.png)

### 8. Latihan 2 - Memperbaiki Tampilan Detail Tempat Wisata

Mengembangkan tampilan pada latihan sebelumnya dengan menambahkan gambar utama dan galeri foto.

Pada latihan ini, class DetailScreen dipisahkan ke dalam file `detail_screen.dart`. Aset gambar disimpan dalam folder `images` dan didaftarkan melalui file `pubspec.yaml`.

Widget Image.asset digunakan untuk menampilkan gambar, ListView untuk menyusun galeri secara horizontal, ClipRRect untuk membulatkan sudut gambar, dan SingleChildScrollView untuk mendukung pengguliran halaman.

![Latihan 2](screenshots/modul14/08-latihan-2.png)

---

## Struktur Repository

```text
Praktikum-Flutter-1247050051/
├── flutter_naila_aghna/
├── modul14_naila_aghna/
├── screenshots/
│   ├── modul13/
│   └── modul14/
└── README.md
```

## Tools yang Digunakan

- Flutter SDK
- Dart
- Visual Studio Code
- Google Chrome
- Git dan GitHub

## Cara Menjalankan Project

1. Buka folder project yang ingin dijalankan menggunakan Visual Studio Code.
2. Buka terminal dan jalankan perintah berikut:

   ```bash
   flutter pub get
   ```

3. Jalankan aplikasi melalui Google Chrome:

   ```bash
   flutter run -d chrome
   ```

Source code pada masing-masing folder project merupakan hasil akhir praktikum, sedangkan dokumentasi setiap tahapan pengerjaan tersedia pada folder screenshots.

## Kesimpulan

Melalui praktikum Modul 13 dan Modul 14, saya dapat memahami dasar penggunaan Flutter, perbedaan StatelessWidget dan StatefulWidget, serta penggunaan berbagai widget dalam menyusun tampilan aplikasi. Materi tersebut kemudian diterapkan dalam pembuatan halaman detail tempat wisata Farm House Lembang yang dilengkapi informasi dan galeri gambar.
