## Character Manager — TP12 Sprint #5: Layout, UI Responsif & Analisis MVC

## Deskripsi Proyek
Character Manager merupakan aplikasi sederhana berbasis Java Swing untuk mengelola data karakter RPG.

Pada TP12 Sprint #5, aplikasi dikembangkan dengan menerapkan Layout Manager untuk menghasilkan tampilan antarmuka yang lebih terstruktur dan responsif terhadap perubahan ukuran jendela.

## Fitur Aplikasi

1. Menampilkan daftar karakter.
2. Menampilkan nama, role, dan level karakter.
3. Menampilkan statistik karakter.
4. Menampilkan legenda berdasarkan jenis role.
5. Menambahkan karakter baru.
6. Menampilkan informasi HP dan ATK melalui tooltip.
7. Menggunakan scrollbar untuk daftar karakter.
8. Menyesuaikan tampilan ketika ukuran jendela berubah.

## Struktur Folder

```text
CharacterManagerNew
├── README.md
├── tp3.png
├── screenshots
│   ├── tp5.png
│   ├── outputtp8_sebelum.png
│   ├── outputtp8_sesudah.png
│   ├── Sebelum(v0.3)tp10.png
│   ├── Sesudah(v0.4)tp10.png
│   ├── 01-ukuran-awal.png
│   ├── 02-jendela-dilebarkan.png
│   └── 03-jendela-dikecilkan.png
└── src
    ├── Main.java
    └── com
        └── unpri
            └── charactermanager
                ├── model
                │   ├── Character.java
                │   ├── CharacterManager.java
                │   └── CharacterType.java
                └── view
                    ├── AppTheme.java
                    └── MainWindow.java
```

## Implementasi Layout Manager

Pada Sprint #5, aplikasi menggunakan beberapa Layout Manager untuk mengatur posisi dan susunan komponen antarmuka.

1. **BorderLayout**

   Digunakan pada panel utama untuk membagi tampilan menjadi empat bagian, yaitu NORTH, CENTER, EAST, dan SOUTH.

2. **GridLayout**

   Digunakan pada panel statistik dengan susunan 2 baris dan 2 kolom. GridLayout dipilih karena setiap komponen memiliki pembagian ruang yang sama.

3. **BoxLayout**

   Digunakan pada panel Legend Role dengan arah vertikal agar daftar role tersusun dari atas ke bawah.

### Komponen Pendukung

**JScrollPane**

Digunakan untuk membungkus daftar karakter sehingga pengguna dapat menggulir daftar ketika ruang tampilan tidak mencukupi.

## Wireframe Tampilan

```
+--------------------------------------------------------------+
|                         HEADER (NORTH)                       |
|                                                              |
|             Character Manager - Tambah Karakter              |
|                                                              |
|       Total Karakter       Rata-rata Level                   |
|       Level Tertinggi      Jumlah Role                       |
+---------------------------------------------+----------------+
|                                             |                |
|              CHARACTER LIST                |   LEGEND ROLE  |
|                                             |                |
|  +--------------------------------------+   |   WARRIOR      |
|  | Character Card 1                     |   |                |
|  +--------------------------------------+   |   MAGE         |
|  | Character Card 2                     |   |                |
|  +--------------------------------------+   |   ARCHER       |
|  | Character Card 3                     |   |                |
|  +--------------------------------------+   |   HEALER       |
|  | Character Card 4                     |   |                |
|  +--------------------------------------+   |                |
|  | Character Card ...                   |   |                |
|  +--------------------------------------+   |                |
|                                             |                |
|                  JScrollPane                |                |
+---------------------------------------------+----------------+
|                         STATUS BAR                           |
|  Character Manager siap digunakan                       v0.5 |
+--------------------------------------------------------------+
```


## Screenshot Implementasi
1. ![Tampilan Ukuran Awal](screenshots/01-ukuran-awal.png)

2. ![Tampilan Ketika Jendela Dilebarkan](screenshots/02-jendela-dilebarkan.png)

3. ![Tampilan Ketika Jendela Dikecilkan!](screenshots/03-jendela-dikecilkan.png)

## Tabel Observasi Perubahan Ukuran Jendela

| Kondisi | Prediksi | Hasil Pengamatan |
|---|---|---|
| Ukuran awal | Komponen ditampilkan sesuai ukuran awal jendela. | Semua bagian aplikasi terlihat dengan baik. |
| Jendela dilebarkan | Komponen menyesuaikan ruang yang tersedia. | Daftar karakter melebar dan legend tetap berada di sebelah kanan. |
| Jendela dikecilkan | Daftar karakter membutuhkan scrollbar ketika ruang tidak mencukupi. | Scrollbar vertikal muncul sehingga daftar karakter tetap dapat diakses. |

## Penjelasan Nested Panels

Nested panels merupakan penggunaan panel di dalam panel lain untuk membagi dan mengatur komponen antarmuka. Pada aplikasi Character Manager, panel utama menggunakan BorderLayout sebagai wadah untuk beberapa panel lainnya. Di dalamnya terdapat panel header, panel statistik, panel daftar karakter, dan panel legend. Setiap panel dapat menggunakan Layout Manager yang berbeda sesuai kebutuhan. Dengan nested panels, tampilan aplikasi menjadi lebih terorganisasi dan mudah dikembangkan.

## Alasan Pemilihan Layout

GridLayout dipilih untuk bagian statistik karena komponen perlu ditampilkan dalam susunan baris dan kolom dengan ukuran yang sama. BoxLayout dipilih untuk bagian Legend Role karena daftar role lebih sesuai disusun secara vertikal. Untuk daftar karakter, GridLayout digunakan agar setiap kartu memiliki susunan yang konsisten. Layout tersebut kemudian ditempatkan dalam JScrollPane agar daftar tetap dapat diakses ketika ukuran jendela diperkecil.

FlowLayout tidak dipilih untuk panel statistik karena komponen statistik membutuhkan susunan baris dan kolom yang rapi serta memiliki ukuran yang sama. GridLayout lebih sesuai untuk kebutuhan tersebut.

## Pemisahan Model dan View (MVC)

Aplikasi ini menerapkan konsep pemisahan Model dan View. Package model bertanggung jawab mengelola data dan logika karakter, sedangkan package view bertanggung jawab mengatur tampilan antarmuka menggunakan Java Swing. Pemisahan ini membuat kode lebih terstruktur dan memudahkan perubahan tampilan tanpa harus mengubah logika pengolahan data.

## Dokumen Analisis (Bagian D)

[JavaVisual_TP12_253303621220_KarynNatashiaSiregar](https://docs.google.com/document/d/18B6yMkT9DdT42Qm6GjLaIbuF64iphy9x/edit?usp=sharing&ouid=113216203787356568782&rtpof=true&sd=true)

## Identitas

- **Nama Lengkap:** Karyn Natashia Siregar
- **NIM:** 253303621220