# Character Manager — TP14

## Sprint #6: Form Input, Validasi & Analisis MVC

### Deskripsi

Pada Sprint-6, aplikasi Character Manager dikembangkan dengan menambahkan form input karakter menggunakan Java Swing. Form ini dilengkapi validasi nama, pemilihan role, dan pengaturan level karakter.

Validasi dilakukan pada View dan Model untuk memastikan data yang dimasukkan sesuai aturan sebelum disimpan ke dalam CharacterManager.

## Struktur Folder

```text
CharacterManagerNew
├── screenshots
│   ├── (v0.3)tp10.png
│   ├── 01-ukuran-awal.png
│   ├── 02-jendela-dilebarkan.png
│   ├── 03-jendela-dikecilkan.png
│   ├── error_namaduplikattp14.png
│   ├── error_namakosongtp14.png
│   ├── outputtp8_sebelum.png
│   ├── outputtp8_sesudah.png
│   ├── Sebelum (v0.3)tp10.png
│   ├── Sesudah(v0.4)tp10.png
│   ├── sukseskartubarutp14.png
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
│                   ├── CharacterFormPanel.java
│                   └── MainWindow.java
└── README.md
```

### Fitur yang Diimplementasikan

- Form input menggunakan JTextField, JComboBox, dan JSpinner.
- Validasi nama kosong.
- Validasi panjang nama 3–20 karakter.
- Validasi format nama menggunakan huruf dan spasi.
- Penolakan nama duplikat.
- Penolakan penggunaan spasi ganda.
- Validasi level karakter 1–99.
- Validasi khusus MAGE dengan batas maksimal level 60.
- Pesan kesalahan ditampilkan langsung pada form.
- Border merah ketika terjadi kesalahan.
- Karakter baru ditampilkan melalui refreshList().
- Statistik diperbarui setelah karakter berhasil ditambahkan.

### Screenshot Implementasi

1. Validasi nama kosong

![Error Nama Kosong](screenshots/error_namakosongtp14.png)

2. Validasi nama duplikat

![Error Nama Duplikat](screenshots/error_namaduplikattp14.png)

3. Penambahan karakter berhasil

![Karakter Berhasil Ditambahkan](screenshots/sukseskartubarutp14.png)

### Tabel Pengujian

| No. | Input Pengujian | Hasil yang Diharapkan | Hasil Aktual | Lapisan yang Menangkap |
|---|---|---|---|---|
| 1 | Nama kosong | Nama tidak boleh kosong | Pesan kesalahan muncul | View |
| 2 | Nama George | Nama duplikat ditolak | Pesan nama sudah digunakan muncul | View |
| 3 | MAGE level 61 | Level ditolak | Pesan batas level MAGE muncul | Model |
| 4 | Nama valid, MAGE level 50 | Karakter ditambahkan | Karakter berhasil ditambahkan | View dan Model |
| 5 | Nama Al | Nama ditolak | Pesan panjang nama muncul | View |
| 6 | Nama lebih dari 20 karakter | Nama ditolak | Pesan panjang nama muncul | View |
| 7 | Nama Merlin123 | Format ditolak | Pesan format nama muncul | View |
| 8 | Nama dengan spasi ganda | Nama ditolak | Pesan spasi ganda muncul | View |

### Aturan Validasi Tambahan

1. Nama karakter dibatasi maksimal 20 karakter dan minimal 3 karakter. Aturan ini ditempatkan pada View karena berkaitan dengan pemeriksaan input pengguna.
2. Nama karakter tidak boleh menggunakan spasi ganda. Aturan ini ditempatkan pada View karena merupakan aturan format input.

### Pemisahan Validasi View dan Model

Validasi pada View digunakan untuk memberikan informasi kesalahan secara langsung kepada pengguna sebelum data diproses. Sementara itu, validasi pada Model memastikan data karakter tetap memenuhi aturan meskipun dibuat melalui jalur lain di luar form.

Aturan khusus MAGE dengan level maksimal 60 ditempatkan pada Model agar aturan tersebut tetap berlaku untuk semua proses pembuatan dan perubahan karakter.

### Catatan Implementasi

Pada Sprint #6, ActionListener masih digunakan secara sederhana untuk menangani tombol Simpan. Selain itu, CharacterFormPanel masih memanggil CharacterManager secara langsung melalui manager.addCharacter(). Kedua hal tersebut merupakan kompromi sementara agar fitur input dan validasi dapat berjalan. Pada pengembangan berikutnya, pemisahan tanggung jawab dapat ditingkatkan agar struktur MVC menjadi lebih baik.

## Dokumen Analisis (Bagian D)

[JavaVisual_TP14_253303621220_KarynNatashiaSiregar](https://docs.google.com/document/d/1Zte-BXNNDUo1rtNPWKXmVplDbk80j82T/edit?usp=sharing&ouid=113216203787356568782&rtpof=true&sd=true)

## Identitas

- **Nama Lengkap:** Karyn Natashia Siregar
- **NIM:** 253303621220