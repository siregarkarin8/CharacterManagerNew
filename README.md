# TP10 - Theming, Properti Komponen & Analisis MVC

## Deskripsi

Pada TP10 aplikasi Character Manager dikembangkan dengan penerapan tema menggunakan AppTheme.java. Pengaturan warna, font, dan border dipisahkan dari MainWindow agar tampilan aplikasi lebih terstruktur. Setiap kartu karakter memiliki warna sesuai role dan karakter dengan level minimal 5 mendapatkan teks berwarna emas serta tebal.

## Screenshot Output TP10

### Sebelum Perubahan (v0.3)
![Sebelum](screenshots/(v0.3)tp10.png)

### Sesudah Perubahan (v0.4)
![Sesudah](screenshots/Sesudah(v0.4)tp10.png)

## Fitur yang Diimplementasikan
1. Implementasi AppTheme.java pada package view.
2. Minimal tiga warna.
3. Minimal tiga font.
4. Minimal satu border.
5. Implementasi method colorFor().
6. Warna kartu karakter berdasarkan role.
7. Highlight level ≥ 5 dengan teks emas dan tebal.
8. Penggunaan konstanta batas level.
9. Penggunaan setOpaque(true).
10. Penggunaan pack() pada jendela.

## Properti Tambahan

1. Tooltip Karakter

Tooltip digunakan untuk menampilkan informasi karakter ketika kursor diarahkan ke kartu sehingga pengguna dapat melihat detail karakter dengan mudah.

2. Border Berdasarkan Role

Border dibedakan berdasarkan role karakter agar setiap tipe karakter lebih mudah dikenali melalui tampilannya.

## Analisis Pemisahan AppTheme dan Character

Warna disimpan di AppTheme karena pengaturan warna merupakan bagian dari tampilan aplikasi (View), bukan data karakter (Model). Character bertugas menyimpan dan mengelola informasi karakter, sedangkan AppTheme mengatur tampilan visual berdasarkan role. Pemisahan ini membuat kode lebih terstruktur, mudah diperbarui, dan menjaga prinsip pemisahan tanggung jawab dalam konsep MVC.

Dengan demikian, perubahan tema tidak perlu mengubah class Character sehingga Model tetap dapat digunakan tanpa bergantung pada komponen tampilan Java Swing.

## Struktur Folder

```text
CharacterManagerNew
├── screenshots
│   ├── (v0.3)tp10.png
│   ├── outputtp8_sebelum.png
│   ├── outputtp8_sesudah.png
│   ├── Sebelum (v0.3)tp10.png
│   ├── Sesudah(v0.4)tp10.png
│   ├── tp3.png
│   └── tp5.png
├── src
│   ├── Main.java
│   └── com
│       └── unpri
│           └── charactermanager
│               ├── model
│               │   ├── Character.java
│               │   ├── CharacterManager.java
│               │   └── CharacterType.java
│               └── view
│                   ├── AppTheme.java
│                   └── MainWindow.java
└── README.md
```

## Dokumen Analisis (Bagian D)

[JavaVisual_TP10_253303621220_KarynNatashiaSiregar](https://docs.google.com/document/d/1Ezq4z73VDpoOop1IAFesAYVtbA7phLRj/edit?usp=sharing&ouid=113216203787356568782&rtpof=true&sd=true)

## Identitas

- **Nama Lengkap:** Karyn Natashia Siregar
- **NIM:** 253303621220