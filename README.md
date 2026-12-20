# TP8 - GUI Character Manager

## Deskripsi

Pada TP8 aplikasi Character Manager dikembangkan dari aplikasi console menjadi aplikasi GUI menggunakan Java Swing. Data karakter ditampilkan pada jendela MainWindow secara dinamis menggunakan perulangan, serta ditambahkan statistik rata-rata level karakter.

## Screenshot Sebelum Perubahan

![TP8 Sebelum](screenshots/outputtp8_sebelum.png)

## Screenshot Sesudah Perubahan

![TP8 Setelah](screenshots/outputtp8_sesudah.png)

## Penjelasan Aliran Data (MVC)

Data karakter dibuat di Main.java lalu disimpan ke dalam CharacterManager sebagai tempat pengelolaan data. MainWindow mengambil data dari CharacterManager menggunakan method getAllCharacters() dan menampilkannya ke GUI menggunakan JLabel. Dalam konsep MVC, Character dan CharacterManager berperan sebagai Model, sedangkan MainWindow berperan sebagai View yang menampilkan data kepada pengguna.

## Karakter Baru

- Lennon (ARCHER, Level 4)
- Ringo (HEALER, Level 6)
- Arthur (WARRIOR, Level 20)

## Alasan Pemilihan

Karakter tambahan digunakan untuk menunjukkan variasi tipe karakter dan memberikan data yang cukup untuk menghitung statistik rata-rata level secara dinamis.

## Struktur Folder TP8

```text
CharacterManagerNew/
├── screenshots/
│   ├── outputtp8_sebelum.png
│   ├── outputtp8_sesudah.png
│   ├── tp3.png
│   └── tp5.png
├── src/
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── model/
│               │   ├── Character.java
│               │   ├── CharacterManager.java
│               │   └── CharacterType.java
│               ├── view/
│               └── Main.java
└── README.md
```

## Dokumen Analisis (Bagian D)

[JavaVisual_TP08_253303621220_KarynNatashiaSiregar](https://docs.google.com/document/d/1ozVlGznQExlW4p9yVjh8uQrckqwbu-Lw/edit?usp=sharing&ouid=113216203787356568782&rtpof=true&sd=true)

## Identitas

- **Nama Lengkap:** Karyn Natashia Siregar
- **NIM:** 253303621220

