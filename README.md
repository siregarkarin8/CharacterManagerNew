# Character Manager Sprint #2 — CharacterManager, Analytics & Object Reference

```text
CharacterManagerNew/
├── screenshots/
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
│               └── Main.java
└── README.md
```

## A. CharacterManager & Object Reference

Fitur yang diimplementasikan:
- Implementasi `equals()` pada class `Character` berdasarkan nama karakter.
- Menolak penambahan karakter dengan nama duplikat.
- Implementasi `addCharacter()`.
- Implementasi `findByName()`.
- Implementasi `removeCharacter()`.
- Implementasi `getTotalCharacters()`.
- Implementasi `getAllCharacters()` menggunakan defensive copy.
- Eksperimen reference untuk membuktikan bahwa perubahan pada salinan daftar tidak memengaruhi daftar asli.

## B. Analytics

Fitur yang diimplementasikan:
- Implementasi `getAverageLevel()` untuk menghitung rata-rata level karakter.
- Mengembalikan nilai `0` jika daftar karakter kosong.
- Implementasi `findByType()` untuk mencari karakter berdasarkan tipe.

## C. Method Tambahan

### `countByType(CharacterType type)`

Method ini digunakan untuk menghitung jumlah karakter berdasarkan tipe tertentu. Method memeriksa setiap karakter dalam daftar dan menghitung karakter yang memiliki tipe sesuai dengan parameter.

Contoh penggunaan:

```java
manager.countByType(CharacterType.WARRIOR);
```

Method ini mempermudah pengguna mengetahui jumlah karakter berdasarkan tipe tanpa harus menghitungnya secara manual.

## Screenshot Output TP5

![TP5](screenshots/tp5.png)

Screenshot menunjukkan:
1. Penolakan karakter dengan nama duplikat.
2. Pencarian karakter berdasarkan nama.
3. Eksperimen reference menggunakan `getAllCharacters()`.
4. Perhitungan rata-rata level karakter.
5. Pencarian karakter berdasarkan tipe.
6. Penghitungan jumlah karakter berdasarkan tipe.

## Dokumen Analisis (Bagian D)

[JavaVisual_TP05_253303621220_KarynNatashiaSiregar](https://docs.google.com/document/d/1KBUsDjcYzLAV61QZsEmRsLcQrm2trDU5/edit?usp=sharing&ouid=113216203787356568782&rtpof=true&sd=true)

## Identitas

- **Nama Lengkap:** Karyn Natashia Siregar
- **NIM:** 253303621220

