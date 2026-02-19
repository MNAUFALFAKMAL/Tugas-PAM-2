# Tugas 2 - Pengembangan Aplikasi Mobile - NEWS FEED SIMULATOR
- **Nama:** Muhammad Naufal Fikri Akmal
- **NIM:** 123140132
- **Program Studi:** Teknik Informatika
- **Kelas:** Pengembangan Aplikasi Mobile RB Minggu 2

## Hasil Pekerjaan (Screenshot)
Berikut adalah tampilan aplikasi saat dijalankan:

<img width="439" height="956" alt="Cuplikan layar 2026-02-19 214728" src="https://github.com/user-attachments/assets/8dae7fc3-3296-495a-bed1-fa96936533c5" />

<img width="438" height="963" alt="Cuplikan layar 2026-02-19 214745" src="https://github.com/user-attachments/assets/2b4a1096-6380-42d6-9fef-f86c86e6835f" />

## Struktur Project
```
composeApp/
 └── src/
     ├── commonMain/
     │    └── kotlin/
     │         └── com/example/myfirstkmpapp/
     │              └── NewsFeedSimulator.kt
     │
     └── androidMain/
          └── kotlin/
               └── com/example/myfirstkmpapp/
                    └── MainActivity.kt
```
## Penjelasan Struktur

- `NewsFeedSimulator.kt`  
  Berisi logic utama aplikasi seperti:
  - Flow berita
  - Filter
  - Operator Flow
  - Coroutine untuk mengambil detail berita

- `MainActivity.kt`  
  Berisi implementasi UI Android menggunakan Jetpack Compose.
  File ini menampilkan data dari Flow dan menangani interaksi user.
