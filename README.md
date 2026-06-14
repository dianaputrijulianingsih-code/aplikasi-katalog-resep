# 🍽️ Aplikasi Katalog Resep Makanan

Aplikasi Android katalog resep makanan berbasis data dari **TheMealDB API**. Pengguna dapat mendaftar, login, menjelajahi daftar resep, melihat detail resep lengkap, dan menyimpan resep favorit mereka.

---

## 📋 Fitur Aplikasi

- **Splash Screen** — Mengecek status login dari DataStore, mengarahkan ke Home atau Login
- **Register** — Pendaftaran akun baru, data disimpan lokal di Room Database
- **Login** — Validasi kredensial dengan data di Room Database
- **Home Screen** — Menampilkan daftar resep dari TheMealDB API (hanya bisa diakses setelah login)
- **Detail Screen** — Menampilkan detail lengkap resep beserta tombol Bookmark/Favorit
- **Favorit Screen** — Daftar resep yang telah di-bookmark, difilter berdasarkan akun yang login
- **Profile Screen** — Menampilkan data profil pengguna yang sedang login

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| **Kotlin** | Bahasa pemrograman utama |
| **MVVM Architecture** | Pola arsitektur aplikasi |
| **Room Database** | Penyimpanan lokal (User & Bookmark) |
| **Jetpack DataStore** | Menyimpan status sesi login (`isLoggedIn`, `userId`) |
| **Retrofit** | Koneksi ke TheMealDB API |
| **Kotlin Coroutines** | Operasi asynchronous |
| **StateFlow** | Manajemen state UI di ViewModel |

---

## 🌐 API yang Digunakan

**TheMealDB API** — https://www.themealdb.com/api.php

| Endpoint | Kegunaan |
|---|---|
| `/api/json/v1/1/search.php?s=` | Mengambil daftar resep |
| `/api/json/v1/1/lookup.php?i={id}` | Mengambil detail resep berdasarkan ID |
| `/api/json/v1/1/filter.php?c={category}` | Filter resep berdasarkan kategori |

---

## 🗄️ Struktur Database Room

### Tabel `User`
| Kolom | Tipe |
|---|---|
| id | Int (Primary Key, Auto Increment) |
| name | String |
| email | String |
| password | String |

### Tabel `Bookmark`
| Kolom | Tipe |
|---|---|
| id | Int (Primary Key, Auto Increment) |
| userId | Int (Foreign Key → User.id) |
| mealId | String |
| mealName | String |
| mealThumb | String |

---

## 🏗️ Rencana Arsitektur (MVVM)

```
app/
├── data/
│   ├── local/
│   │   ├── dao/          # UserDao, BookmarkDao
│   │   ├── entity/       # UserEntity, BookmarkEntity
│   │   └── AppDatabase.kt
│   ├── remote/
│   │   ├── api/          # MealApiService (Retrofit)
│   │   └── response/     # MealResponse, MealItem
│   └── repository/       # AuthRepository, MealRepository
├── ui/
│   ├── auth/             # LoginFragment, RegisterFragment, AuthViewModel
│   ├── home/             # HomeFragment, HomeViewModel
│   ├── detail/           # DetailFragment, DetailViewModel
│   ├── favorite/         # FavoriteFragment, FavoriteViewModel
│   └── profile/          # ProfileFragment, ProfileViewModel
├── datastore/            # UserPreferences (DataStore)
└── MainActivity.kt
```

---

## 📅 Rencana Pengerjaan

| Minggu | Target |
|---|---|
| **Minggu 1** | ✅ Penentuan ide & API, Penyusunan flow & arsitektur |
| **Minggu 2** | Setup project, desain UI, implementasi Room & DataStore, halaman Login & Register |
| **Minggu 3** | Implementasi API (Home & Detail), fitur Bookmark, halaman Favorit & Profile, testing |

---

## 👩‍💻 Developer

**Nama:** Diana  
**Project:** Capstone — Aplikasi Katalog Resep Makanan
