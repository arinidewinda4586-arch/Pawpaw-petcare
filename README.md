# PawPaw Pet Care — Aplikasi Desktop (Java Swing + MySQL)

**PawPaw Pet Care** adalah aplikasi desktop berbasis **Java Swing (Pure JDK 25)** tanpa dependensi pustaka antarmuka eksternal dan menggunakan basis data relasional **MySQL (`pet_care`)**. Aplikasi ini dirancang dengan arsitektur **Object-Oriented Programming (OOP) berlapis** untuk mengelola layanan perawatan hewan peliharaan terpadu dalam satu aplikasi desktop: **Adopsi Hewan**, **Toko Kebutuhan Hewan & Keranjang**, **Reservasi Layanan Kesehatan Klinik**, **Profil Pengguna & Hewan Peliharaan**, serta **Panel Operasional Administrator**.

---

## 1. Deskripsi Aplikasi

### 1.1 Tentang Aplikasi
PawPaw Pet Care menjembatani kebutuhan pemilik hewan peliharaan (*pelanggan*) dan pengelola klinik/toko hewan (*administrator*) melalui satu antarmuka desktop terintegrasi:
- **Layanan Adopsi Hewan**: Pelanggan dapat menelusuri katalog hewan siap adopsi, menyaring berdasarkan jenis, mengajukan permohonan adopsi, serta memantau status persetujuan dari admin.
- **Toko Kebutuhan Hewan & Keranjang**: Pelanggan dapat memilih produk makanan, perawatan, mainan, dan perlengkapan dengan validasi stok waktu-nyata, melakukan checkout transaksional (*Ambil di Toko* atau *Pengantaran*), serta mencetak/melihat struk pesanan.
- **Reservasi Layanan Kesehatan Klinik**: Pelanggan dapat memesan layanan dokter hewan (pemeriksaan umum, vaksinasi, konsultasi, perawatan medis) sesuai tanggal dan sisa kuota slot jam harian (`WIB`), lalu memperoleh kartu janji temu.
- **Manajemen Profil & Peliharaan**: Pelanggan dapat memperbarui biodata, foto avatar, kata sandi, serta mengelola daftar hewan peliharaan pribadinya.
- **Operasional Terpusat Administrator**: Admin memiliki dashboard metrik pendapatan dan KPI, pengelolaan master data (Produk, Hewan Adopsi, Layanan Kesehatan), serta pemrosesan transaksi Pesanan, Verifikasi Adopsi, dan Booking Kesehatan.

### 1.2 Target Pengguna
| Peran (`user.role`) | Deskripsi & Hak Akses |
|---|---|
| **Pelanggan (`user`)** | Mengakses ruang kerja Pelanggan (Beranda, Adopsi, Toko, Kesehatan, Profil & Hewan Saya), melakukan registrasi mandiri, mengajukan adopsi, berbelanja, memesan layanan klinik, serta membatalkan transaksi yang masih berstatus `pending`. |
| **Administrator (`admin`)** | Mengakses ruang kerja Admin (Dashboard Operasional, Manajemen Produk, Pesanan, Hewan Adopsi, Verifikasi Adopsi, Layanan Kesehatan, dan Booking Kesehatan), sekaligus dapat beralih meninjau tampilan pelanggan melalui tombol **Mode Pelanggan** ↔ **Kembali ke Panel Admin** tanpa keluar dari sesi. |

### 1.3 Karakteristik Desain Antarmuka
- **Tipografi Bundel `Poppins` (SIL OFL 1.1)**: Seluruh antarmuka memakai 4 bobot font `Poppins` (`Regular`, `Medium`, `SemiBold`, `Bold`) yang dibundel di `src/main/resources/fonts/`, disalin otomatis ke `bin/fonts/` saat build, dan dimuat oleh `Theme` dengan *fallback* `Segoe UI` → `SansSerif`.
- **Sistem *Dual-Palette***:
  - **Mode Pelanggan & Autentikasi (`Theme`)**: Kanvas biru muda `#EEF6FD`, kartu membulat `20px`, identitas navy `#0F2854`, biru `#1C4D8D` / `#4988C4`, aksen emas `#FFC93C`, serta warna kartu pastel (`#FFD6D6`, `#D6E8FF`, `#D8F5D0`, `#E8D9FF`, `#FFEDD5`).
  - **Mode Administrator (`Theme.Admin`)**: Kanvas `#F2F7FF`, sidebar navy `#0F2747`, tombol primer `#2F6FED`, tombol aksi pastel (`Detail` `#EDF4FF`, `Edit` `#E6F6EF`, `Hapus` `#FFF0EF`), header tabel `#F1F6FF`, dan badge pil `#ID` (`IdPillRenderer`).
- **Ikon Vektor Java2D (`VectorIcons`)**: Menggunakan 21 ikon vektor yang digambar langsung oleh Java2D sehingga tampilan tajam di berbagai DPI dan bebas dari karakter emoji mentah pada komponen Swing.

---

## 2. Dokumentasi Sistem & Arsitektur OOP

### 2.1 Arsitektur Berlapis (*Layered OOP Architecture*)
Aplikasi menerapkan pemisahan tanggung jawab (*separation of concerns*) menjadi lima lapisan utama:

```mermaid
flowchart LR
    GUI["GUI Swing (pawpaw.gui.*)"] --> Service["Service Layer (pawpaw.service.*)"]
    Service --> DAO["DAO Layer (pawpaw.dao.*)"]
    DAO --> Config["DatabaseConfig (pawpaw.config)"]
    Config --> DB[("MySQL: pet_care")]
    Model["Model POJO & SessionState (pawpaw.model.*)"] -. dipakai lintas lapisan .-> GUI
    Model -.-> Service
    Model -.-> DAO
    Util["Util: Theme, VectorIcons, ImageStore, FormatUtil, PasswordUtil (pawpaw.util.*)"] -. mendukung .-> GUI
    Util -.-> Service
```

| Lapisan | Paket | Tanggung Jawab Utama |
|---|---|---|
| **Presentation (GUI)** | `pawpaw.gui.*` | Menangani tampilan Swing, validasi input antarmuka, navigasi `CardLayout`, dan pembaruan state sesi. **Bebas dari impor `java.sql.*`** (diverifikasi otomatis oleh `BuildLayoutTest`). |
| **Business Logic (Service)** | `pawpaw.service` | Mengatur aturan bisnis, validasi domain, pemeriksaan hak akses kepemilikan data, penguncian status final, dan transaksi atomik melalui `DatabaseConfig.inTransaction(...)`. |
| **Data Access (DAO)** | `pawpaw.dao` | Mengeksekusi query JDBC berbasis `PreparedStatement`, pemetaan `ResultSet` ke objek `model`, penguncian baris `SELECT ... FOR UPDATE`, dan pengambilan batch detail/pembayaran. |
| **Domain & Session (Model)** | `pawpaw.model` | Merepresentasikan entitas database dalam bentuk POJO terenkapsulasi serta menyimpan sesi aktif pengguna, mode pratinjau admin, dan keranjang belanja in-memory (`SessionState`). |
| **Configuration & Utility** | `pawpaw.config`, `pawpaw.util` | Menyediakan konfigurasi konstanta (`AppConfig`), koneksi & transaksi JDBC (`DatabaseConfig`), tema dual-palette & font (`Theme`), ikon vektor (`VectorIcons`), pemuatan/salin gambar (`ImageStore`), pemformatan Rupiah/tanggal/status (`FormatUtil`), serta hashing & verifikasi BCrypt (`PasswordUtil`). |

**Penerapan Konsep OOP Utama:**
- **Encapsulation**: Atribut entitas di `pawpaw.model.*` dan widget state di panel GUI disembunyikan dengan akses terkontrol melalui getter/setter dan metode domain (mis. `User.isAdmin()`, `SessionState.login(...)`).
- **Inheritance & Polymorphism**: Seluruh halaman kerja mewarisi kelas abstrak `PagePanel` (turunan `JPanel`) dengan kontrak siklus hidup `onPageShown(User)` dan `getStatusSummary()`, serta dialog modal mewarisi `JDialog`.
- **Composition**: `AppWindow` menyusun `AuthPanel` dan `DesktopShell` beserta singleton service; `DesktopShell` menyusun sidebar lipat, top bar, area `CardLayout`, dan status bar; setiap panel menggabungkan `ResponsiveCardGrid`, `PhotoPanel`, `StatusBadgeRenderer`, dan `IdPillRenderer`.
- **Abstraction / Functional Interface**: `DatabaseConfig.SqlWork<T>` menyederhanakan eksekusi transaksi commit/rollback aman, dan `AuthPanel.RememberStore` mengabstraksikan penyimpanan preferensi identitas login.
- **Transaksi Atomik & Anti-Deadlock**: Operasi kritis seperti `ShopService.checkout` (mengunci baris produk terurut menaik berdasarkan `product_id`), `AdoptionService.updateRequestStatus` (mengunci `animal` sebelum `adoption_request`), dan `HealthBookingService.createBooking` (mengunci `health_service` sebelum menghitung kuota sesi) berjalan atomik di dalam `DatabaseConfig.inTransaction(...)`.

### 2.2 Struktur Direktori

```text
Pawpaw-petcare/
├── Build-Windows.bat                  # Kompilasi src/main/java/*.java + salin resources ke bin/
├── Import-Database-Windows.bat        # Impor otomatis database/pet_care.sql ke MySQL
├── Jalankan-Windows.bat               # Build lalu jalankan pawpaw.Main
├── Run-Tests-Windows.bat              # Kompilasi & jalankan 11 test suite (fail-fast)
├── .gitignore                         # Mengabaikan bin/, bin-test/, uploads/, .vscode/, docs/, *.class
├── database/
│   └── pet_care.sql                   # Skema lengkap 10 tabel pet_care + data seed awal
├── diagrams/
│   ├── PawPaw-PetCare-Class-Diagram.drawio    # Sumber 3-halaman UML 2.5 (diagrams.net)
│   ├── 01-Class-Diagram-Overview-64-Kelas.png # Ekspor Halaman 1: Overview 10 paket & 64 kelas utama
│   ├── 02-Class-Diagram-Core-OOP.png          # Ekspor Halaman 2: Core OOP (Model-DAO-Service)
│   └── 03-Class-Diagram-GUI-Swing.png         # Ekspor Halaman 3: GUI Swing Layer & dialog modal
├── lib/
│   ├── README.txt                     # Keterangan dependensi JAR (lihat catatan bagian 2.4)
│   ├── jbcrypt-0.4.jar                # Pustaka hash & verifikasi BCrypt
│   └── mysql-connector-j-26.10.0.jar  # Driver JDBC MySQL Connector/J
└── src/
    ├── main/
    │   ├── java/pawpaw/
    │   │   ├── Main.java              # Entry point aplikasi Swing
    │   │   ├── config/                # Konfigurasi aplikasi & koneksi JDBC (2 kelas)
    │   │   ├── model/                 # POJO entitas domain & SessionState (13 kelas)
    │   │   ├── dao/                   # Data Access Object JDBC (10 kelas)
    │   │   ├── service/               # Logika bisnis & transaksi atomik (6 kelas)
    │   │   ├── util/                  # Utilitas tema, ikon vektor, format, gambar, sandi (5 kelas)
    │   │   └── gui/
    │   │       ├── auth/              # AuthPanel (1 kelas)
    │   │       ├── common/            # Shell & komponen GUI bersama (8 kelas)
    │   │       ├── user/              # Ruang kerja & dialog Pelanggan (10 kelas)
    │   │       └── admin/             # Ruang kerja & dialog CRUD Admin (8 kelas)
    │   └── resources/
    │       ├── db.properties          # Konfigurasi url, user, password MySQL
    │       ├── fonts/                 # 4 berkas font Poppins (*.ttf) + OFL.txt
    │       └── images/                # 25 gambar di images/ + 7 gambar produk di images/shop/
    └── test/
        └── java/pawpaw/               # TestAssert + 11 suite unit, integrasi DB & UI smoke test (12 berkas)
```

> **Catatan Direktori Runtime & Lokal:**
> - Folder `bin/` dan `bin-test/` dibuat otomatis saat menjalankan skrip build/pengujian.
> - Folder `uploads/` (`uploads/avatars/`, `uploads/products/`, `uploads/animals/`) dibuat otomatis di direktori kerja saat pengguna atau admin mengunggah foto baru melalui antarmuka.
> - Folder `.vscode/` tercantum di `.gitignore` sehingga tidak ikut dilacak di Git; pengguna VS Code dapat memakainya secara lokal bila tersedia.

### 2.3 Rincian Paket & 64 Kelas Utama

Total kode sumber utama berjumlah **64 berkas kelas** yang tersebar pada **10 paket** di `src/main/java/pawpaw/`:

| Paket | Jumlah | Daftar Kelas & Peran |
|---|---:|---|
| `pawpaw` | 1 | `Main` — Mengatur anti-aliasing teks Swing, Look & Feel sistem, default `Theme` pada `UIManager`, dan meluncurkan `AppWindow` di Event Dispatch Thread. |
| `pawpaw.config` | 2 | `AppConfig` (konstanta aplikasi, ongkir pengantaran `Rp 15.000`, path default gambar & resolver direktori `uploads/`); `DatabaseConfig` (pemuatan berjenjang `db.properties`, `testConnection()`, `getLastError()`, pengelola transaksi `inTransaction()`). |
| `pawpaw.model` | 13 | `User`, `Pet`, `Animal`, `AdoptionRequest`, `Product`, `CartItem`, `Order`, `OrderDetail`, `Payment`, `HealthService`, `HealthBooking`, `DashboardStats`, `SessionState`. |
| `pawpaw.dao` | 10 | `UserDao`, `PetDao`, `AnimalDao`, `AdoptionDao`, `ProductDao`, `OrderDao`, `PaymentDao`, `HealthServiceDao`, `HealthBookingDao`, `DashboardDao`. |
| `pawpaw.service` | 6 | `AuthService`, `ProfileService`, `AdoptionService`, `ShopService`, `HealthBookingService`, `AdminDashboardService`. |
| `pawpaw.util` | 5 | `Theme` (token warna *dual-palette* & pemuat font `Poppins`), `VectorIcons` (21 ikon vektor `Kind`), `FormatUtil` (`rupiah`, format tanggal/waktu Indonesia, `slugify`, pemetaan `statusLabel`), `ImageStore` (cache gambar, pemetaan path `assets/img/` & `uploads/`, *subimage crop*, penyalinan file unggahan), `PasswordUtil` (BCrypt cost 10 & normalisasi prefix `$2y$`/`$2b$`/`$2a$`). |
| `pawpaw.gui.auth` | 1 | `AuthPanel` — Layar autentikasi dengan kartu balik *Masuk/Daftar*, maskot kucing pelacak kursor (`MascotView`), opsi *Ingat saya* (`PreferencesRememberStore`), petunjuk akun demo, dan indikator koneksi MySQL. |
| `pawpaw.gui.common` | 8 | `AppWindow`, `DesktopShell`, `PagePanel`, `UiKit`, `PhotoPanel`, `ResponsiveCardGrid`, `StatusBadgeRenderer`, `IdPillRenderer`. |
| `pawpaw.gui.user` | 10 | `UserDashboardPanel`, `AdoptionWorkspacePanel`, `AdoptionFormDialog`, `ShopWorkspacePanel`, `CheckoutDialog`, `OrderInvoiceDialog`, `HealthWorkspacePanel`, `BookingCardDialog`, `ProfileWorkspacePanel` *(memuat kelas dialog internal `PetFormDialog`)*, `WorkspaceWidgets`. |
| `pawpaw.gui.admin` | 8 | `AdminDashboardPanel`, `AdminProductsPanel` *(memuat `ProductFormDialog`)*, `AdminOrdersPanel`, `AdminAnimalsPanel` *(memuat `AnimalFormDialog`)*, `AdminAdoptionsPanel`, `AdminServicesPanel` *(memuat `ServiceFormDialog`)*, `AdminBookingsPanel`, `AdminWidgets`. |

Selain 64 berkas kelas utama di atas, paket pengujian `src/test/java/pawpaw/` berisi **12 berkas** (**1** kelas utilitas asersi `TestAssert` + **11** *test suite* yang dijalankan berurutan oleh `Run-Tests-Windows.bat`).

### 2.4 Dependensi Pustaka & Pengelolaan Aset
- **`lib/mysql-connector-j-26.10.0.jar`**: Driver JDBC MySQL resmi untuk koneksi `127.0.0.1:3306/pet_care`.
- **`lib/jbcrypt-0.4.jar`**: Pustaka BCrypt untuk enkripsi kata sandi (`PasswordUtil.hash`, cost factor 10) dan verifikasi kata sandi (`PasswordUtil.verify`, yang menormalisasi prefix `$2y$` dan `$2b$` bawaan seed Laravel menjadi `$2a$` agar kompatibel dengan `jbcrypt-0.4`).
- **Catatan `lib/README.txt`**: Berkas `lib/README.txt` mencantumkan instruksi pengunduhan bila proyek didistribusikan sebagai arsip ZIP tanpa pustaka eksternal. Pada repositori Git ini, kedua berkas JAR (`mysql-connector-j-26.10.0.jar` dan `jbcrypt-0.4.jar`) **sudah disertakan dan dilacak di dalam `lib/`** serta diverifikasi keberadaannya oleh `BuildLayoutTest`.
- **Aset Font & Gambar (`src/main/resources/`)**:
  - `fonts/`: Memuat `Poppins-Regular.ttf`, `Poppins-Medium.ttf`, `Poppins-SemiBold.ttf`, `Poppins-Bold.ttf`, dan berkas lisensi `OFL.txt`.
  - `images/`: Memuat 32 berkas gambar bawaan (25 gambar di `images/` dan 7 gambar produk di `images/shop/`).
  - `ImageStore`: Menyelesaikan path dari database (`assets/img/...`, `images/...`, atau `uploads/...`) dengan urutan pencarian `uploads/` → classpath `/images/` → `src/main/resources/images/` (termasuk fallback `images/shop/` dan pencocokan ekstensi `.png`, `.jpg`, `.jpeg`, `.jfif`), serta menerapkan aturan pemotongan (*crop*) pada aset tertentu (`logo.png`, `cuking.png`, `meng.png`, `food.png`).
  - Jika berkas gambar tidak tersedia atau gagal dimuat, komponen `PhotoPanel` menampilkan *placeholder* ikon vektor secara aman tanpa error.
  - Gambar yang baru diunggah melalui antarmuka profil atau admin disalin oleh `ImageStore.copyUploadedImage` dengan format nama `<slug>-<millis>-<8hex><ext>` ke `uploads/avatars/`, `uploads/products/`, atau `uploads/animals/`.

### 2.5 Skema Database `pet_care` (`database/pet_care.sql`)
Skrip `database/pet_care.sql` membuat database `pet_care` (engine **InnoDB**, karakter **utf8mb4**, collation **`utf8mb4_unicode_ci`**), membersihkan sisa tabel `migrations` bila ada (`DROP TABLE IF EXISTS migrations;`), lalu mendefinisikan **10 tabel** beserta data seed awal:

| No | Nama Tabel | Primary Key | Foreign Key & Aksi Relasi | Seed Awal | Keterangan Peran |
|---:|---|---|---|---|---:|
| 1 | `user` | `user_id` | — *(UNIQUE: `username`, `email`)* | 12 baris | Data pengguna: **1 admin** (`admin@pawpaw.com`) dan **11 pelanggan** (`jesika@pawpaw.com`, `arin@pawpaw.com`, `farras@pawpaw.com`, `fakhry@pawpaw.com`, `arini@pawpaw.com`, dll.). |
| 2 | `pet` | `pet_id` | `fk_pet_user`: `user_id` → `user(user_id)` (`ON DELETE CASCADE`) | 10 baris | Hewan peliharaan pribadi milik masing-masing pelanggan. |
| 3 | `animal` | `animal_id` | — | 10 baris | Katalog hewan siap adopsi (seluruh data seed berstatus `available`). |
| 4 | `adoption_request` | `adoption_request_id` | `fk_adoption_user`: `user_id` → `user(user_id)` (`ON DELETE CASCADE`)<br>`fk_adoption_animal`: `animal_id` → `animal(animal_id)` (`ON DELETE CASCADE`) | 10 baris | Pengajuan adopsi dari pelanggan (seluruh data seed berstatus `pending`). |
| 5 | `product` | `product_id` | — *(UNIQUE: `slug`)* | 10 baris | Katalog produk toko hewan (makanan, perawatan, mainan, perlengkapan). |
| 6 | `orders` | `order_id` | `fk_order_user`: `user_id` → `user(user_id)` (`ON DELETE CASCADE`) *(UNIQUE: `order_code`)* | 10 baris | Header transaksi pesanan toko (`ORD-2026-0001` s.d. `ORD-2026-0010`, seed berstatus `processing`, metode `pickup`). |
| 7 | `order_detail` | `order_detail_id` | `fk_detail_order`: `order_id` → `orders(order_id)` (`ON DELETE CASCADE`)<br>`fk_detail_product`: `product_id` → `product(product_id)` *(RESTRICT/NO ACTION)* | 20 baris | Rincian item produk, kuantitas, harga satuan, dan subtotal tiap pesanan. |
| 8 | `health_service` | `service_id` | — | 10 baris | Katalog layanan klinik dokter hewan beserta hari praktik, slot jam, kuota harian, dan warna kartu. |
| 9 | `health_booking` | `booking_id` | `fk_booking_user`: `user_id` → `user(user_id)` (`ON DELETE CASCADE`)<br>`fk_booking_service`: `service_id` → `health_service(service_id)` (`ON DELETE CASCADE`)<br>`fk_booking_pet`: `pet_id` → `pet(pet_id)` (`ON DELETE SET NULL`) | 10 baris | Jadwal reservasi layanan kesehatan pelanggan (seluruh data seed berstatus `pending`). |
| 10 | `payment` | `payment_id` | `fk_payment_order`: `order_id` → `orders(order_id)` (`ON DELETE CASCADE`)<br>`fk_payment_booking`: `booking_id` → `health_booking(booking_id)` (`ON DELETE CASCADE`) | 20 baris | Catatan pembayaran terhubung ke pesanan toko (**10 baris** `BERHASIL`/`paid`) dan booking kesehatan (**10 baris** `MENUNGGU`/`pending`). |

**Catatan Integritas Relasi:**
- Produk yang sudah tercatat pada `order_detail` dan layanan kesehatan yang sudah memiliki riwayat pada `health_booking` dilindungi dari penghapusan sembarangan di lapisan service dan database (*foreign key guard*).
- Jika hewan peliharaan (`pet`) dihapus oleh pemiliknya, riwayat `health_booking` terkait tetap aman tersimpan karena kolom `pet_id` menggunakan `ON DELETE SET NULL` serta menyimpan salinan nama dan jenis hewan (`pet_name`, `pet_species`).

### 2.6 Class Diagram Terakhir (diagrams.net)

Dokumentasi UML 2.5 terbaru untuk seluruh arsitektur **PawPaw Pet Care** (**10 paket**, **64 kelas utama**, dan **73 kelas *nested*** — total **137 kelas/tipe Java 25** terkompilasi) tersedia dalam berkas sumber editable [`diagrams/PawPaw-PetCare-Class-Diagram.drawio`](diagrams/PawPaw-PetCare-Class-Diagram.drawio) beserta 3 halaman ekspor PNG beresolusi penuh berikut:

1. **Halaman 1 — Overview Sistem (10 Paket, 64 Kelas Utama)**  
   Menampilkan peta arsitektur menyeluruh pada **10 paket** (`pawpaw`, `pawpaw.config`, `pawpaw.model`, `pawpaw.dao`, `pawpaw.service`, `pawpaw.util`, `pawpaw.gui.auth`, `pawpaw.gui.common`, `pawpaw.gui.user`, `pawpaw.gui.admin`) dengan **80 kotak kelas UML** (seluruh **64 kelas utama** + **16 kelas *nested* kunci** dari total **73 kelas *nested*** pada basis kode) serta alur ketergantungan berlapis `Entry → GUI → Service → DAO → Model`.

   ![Class Diagram — Overview 64 Kelas](diagrams/01-Class-Diagram-Overview-64-Kelas.png)

2. **Halaman 2 — Core OOP (`Entry`, `Config`, `Service`, `DAO`, `Model`, `Util`)**  
   Menampilkan **49 kotak kelas UML** (**37 kelas utama** non-GUI + **12 tipe *nested*** seperti `DatabaseConfig.SqlWork<T>`, `StatementBinder`, `ProfileSummary`, `ActivityItem`, `DashboardOverview`, `Theme.Admin`, dan `VectorIcons.Kind`) lengkap dengan daftar *field*, konstruktor, metode publik/protected, kardinalitas relasi, dan alur transaksi atomik JDBC (`DatabaseConfig.inTransaction`).

   ![Class Diagram — Core OOP](diagrams/02-Class-Diagram-Core-OOP.png)

3. **Halaman 3 — GUI Swing Layer (`gui.auth`, `gui.common`, `gui.user`, `gui.admin`)**  
   Menampilkan **57 kotak kelas UML** yang mencakup seluruh **27 kelas utama GUI Swing** dan **13 kelas *nested* kunci** (termasuk `AuthPanel.MascotView`, `AuthPanel.FlipCardPanel`, `AuthPanel.RememberStore`, `PetFormDialog`, `ProductFormDialog`, `AnimalFormDialog`, `ServiceFormDialog`, serta komponen kartu dan *table renderer*), pewarisan dari **5 kelas dasar `javax.swing`**, serta keterkaitan ke `Service`, `SessionState`, dan `pawpaw.util` tanpa impor `java.sql.*`.

   ![Class Diagram — GUI Swing Layer](diagrams/03-Class-Diagram-GUI-Swing.png)

---

## 3. Keterangan Lengkap Seluruh Fitur

### 3.1 Layar Autentikasi (`AuthPanel`)
- **Top Bar**: Menampilkan logo & judul `PawPaw Pet Care` di kiri serta indikator status koneksi MySQL waktu-nyata (`ConnectionDot`, label status, dan tombol muat ulang koneksi) di kanan.
- **Maskot Kucing Interaktif (`AuthPanel.MascotView`)**: Ilustrasi vektor kucing di atas kartu login yang **mengikuti pergerakan kursor mouse secara global** menggunakan `AWTEvent.MOUSE_MOTION_EVENT_MASK` (`MOUSE_MOVED` / `MOUSE_DRAGGED`). Sepasang pupil navy `#0F2854` (`9x9` px) bergerak di dalam bola mata putih terbuka (`22x22` px) dengan pergeseran maksimum `5.0` px (`MAX_PUPIL_OFFSET`) mengikuti arah kursor.
- **Kartu Balik (*Flip Card*) Tunggal**: Kartu berukuran lebar `430px` bersudut membulat `28px` dengan animasi balik horizontal `240ms` untuk berpindah antara sisi **Masuk** dan **Daftar**:
  - **Sisi Masuk (`Selamat Datang Kembali!`)**: Input `Email atau Username` (placeholder `admin@pawpaw.com atau arini`), `Kata Sandi`, kotak centang **`Ingat saya`** (menyimpan status centang dan identitas login saja melalui Java `Preferences` tanpa menyimpan kata sandi), pesan galat *inline*, tombol **Masuk**, tautan **Daftar di sini**, serta pil petunjuk akun demo (`admin@pawpaw.com / admin123` dan `jesika@pawpaw.com / password123`).
  - **Sisi Daftar (`Gabung Yuk!`)**: Input `Nama Lengkap`, `Email`, `Nomor Telepon (opsional)`, `Kata Sandi` (minimal 6 karakter), `Konfirmasi Kata Sandi`, tombol **Daftar & Masuk**, serta tautan **Masuk di sini**. Pendaftaran otomatis membuat akun ber-role `user` dengan `username` unik huruf kecil dari bagian lokal email (maks. 40 karakter).

### 3.2 Shell Desktop & Pengalih Mode (`AppWindow` & `DesktopShell`)
- **Jendela Utama (`AppWindow`)**: Berukuran default `1280x800` (ukuran minimum `1040x680`) dengan judul `PawPaw Pet Care — Desktop`.
- **Sidebar Navigasi Lipat**: Klik logo `logo.png` di bagian atas sidebar untuk melipat atau memperluas bilah navigasi (`220px` di mode Pelanggan / `245px` di mode Admin ↔ `84px` mode ikon ringkas dengan tooltip).
- **Top Bar (`56px`)**: Menampilkan judul dan subjudul halaman aktif, tombol pil **`Keranjang (N)`** (khusus mode Pelanggan, menuju halaman Toko), serta tombol **`Refresh`** (`F5`) untuk memuat ulang data halaman aktif dan status koneksi database.
- **Pengalih Mode Admin ↔ Pelanggan**: Khusus akun `admin`, bagian bawah sidebar menyediakan tombol **`Mode Pelanggan`** saat berada di Panel Admin dan berubah menjadi **`Kembali ke Panel Admin`** saat meninjau Mode Pelanggan. Perpindahan terjadi seketika tanpa logout dan otomatis mengganti palet (`Theme` ↔ `Theme.Admin`), menu navigasi, serta badge keranjang.
- **Status Bar Bawah (`28px`)**: Menampilkan indikator koneksi (`MySQL Terhubung: pet_care`), ringkasan aktivitas halaman aktif, serta identitas pengguna (`Nama [role]`).

### 3.3 Ruang Kerja Pelanggan (5 Halaman + 4 Dialog Publik + 1 Dialog Internal)
1. **Beranda (`user.dashboard` — `UserDashboardPanel`)**:
   - Header sapaan personal (`Halo, Sahabat PawPaw!` beserta nama pengguna), 4 kartu menu cepat pastel (*Adopsi*, *Toko*, *Cek Kesehatan*, *Jadwalkan Vaksin*), 4 kartu KPI (`Hewan Peliharaan`, `Pesanan`, `Pengajuan Adopsi`, `Booking Kesehatan`), serta tabel aktivitas terbaru (hingga 5 aktivitas terkini lintas pesanan, adopsi, dan booking).
2. **Adopsi Hewan (`user.adoption` — `AdoptionWorkspacePanel` & `AdoptionFormDialog`)**:
   - **Tab `Katalog Hewan`**: Grid kartu hewan responsif (`ResponsiveCardGrid`), kolom pencarian, 5 filter pil jenis berikon (*Semua*, *Kucing*, *Anjing*, *Kelinci*, *Lainnya*), panel inspektor foto & detail hewan, serta tombol ajukan adopsi yang membuka `AdoptionFormDialog` (terisi awal dari data sesi dan memvalidasi ketersediaan hewan secara transaksional).
   - **Tab `Riwayat Pengajuan`**: Daftar seluruh permohonan adopsi pelanggan beserta catatan dari admin dan tombol pembatalan mandiri untuk pengajuan berstatus `pending` (berubah ke `cancelled` dengan catatan `"Dibatalkan sendiri oleh pemohon."`).
3. **Toko PawPaw (`user.shop` — `ShopWorkspacePanel`, `CheckoutDialog`, `OrderInvoiceDialog`)**:
   - **Tab `Katalog & Keranjang`**: Grid kartu produk responsif dengan tombol tambah cepat ke keranjang, pencarian, 5 filter pil kategori (*Semua*, *Makanan*, *Perawatan*, *Mainan*, *Perlengkapan*), inspektor pratinjau produk, serta keranjang persisten per sesi dengan validasi stok waktu-nyata.
   - **Checkout (`CheckoutDialog`)**: Formulir penerima dengan pilihan pengiriman **`Ambil di Toko (Rp 0)`** (`pickup`, alamat opsional) atau **`Pengantaran (Rp 15.000)`** (`delivery`, alamat wajib diisi), serta pilihan metode pembayaran **`Transfer Bank`**, **`QRIS`**, atau **`Tunai / COD`**. Checkout membuat `orders` berstatus `pending` dengan kode unik `ORD-yyMMdd-XXXXXX`, mengurangi stok produk secara atomik, dan mencatat `payment` berstatus `BERHASIL`/`paid` (`PAY-<orderCode>`).
   - **Tab `Riwayat Pesanan`**: Menampilkan daftar transaksi toko pelanggan, tombol pembatalan mandiri untuk pesanan `pending` (mengembalikan stok produk dan menandai pembayaran `GAGAL`/`failed`), serta tombol melihat struk modal via `OrderInvoiceDialog` (**`Struk Pesanan`**).
4. **Layanan Kesehatan (`user.health` — `HealthWorkspacePanel` & `BookingCardDialog`)**:
   - **Tab `Booking Layanan`**: Grid kartu layanan klinik pastel berikon vektor `VectorIcons`, biaya layanan, nama dokter, hari praktik, dan chip jam sesi (`HH:mm WIB`). Formulir booking menyediakan dropdown `Pilih Hewan Peliharaan` (atau input manual yang otomatis mencocokkan/membuat data `Pet` baru di profil pelanggan), pemilih tanggal (`yyyy-MM-dd`, tidak boleh lampau), dan dropdown slot waktu dinamis yang menampilkan sisa kuota per sesi. Pemesanan membuat baris `payment` bertipe `TUNAI` / `MENUNGGU` / `Klinik / COD` / `pending` (`paid_at = NULL`).
   - **Tab `Riwayat Booking`**: Menampilkan daftar jadwal kunjungan, tombol pembatalan mandiri untuk booking `pending` (`cancelled`, pembayaran `GAGAL`/`failed`), serta kartu janji temu modal via `BookingCardDialog` (**`Kartu Booking Kesehatan`**) yang menampilkan rincian layanan, dokter, pemilik, hewan, jadwal, pembayaran, dan kotak alasan pembatalan/penolakan bila ada.
5. **Profil & Hewan Saya (`user.profile` — `ProfileWorkspacePanel` & `PetFormDialog`)**:
   - Header hero berwarna `#D6E8FF` dengan avatar melingkar berbingkai `#FFD6D6` dan 3 chip statistik langsung (`Hewan`, `Pesanan`, `Adopsi & Booking`).
   - **Tab `Data Profil`**: Memperbarui nama, username, email, nomor telepon, alamat, bio, dan mengunggah foto avatar lewat **`Pilih Foto`** (tersimpan ke `uploads/avatars/`).
   - **Tab `Hewan Peliharaan Saya`**: CRUD lengkap hewan peliharaan milik pelanggan melalui dialog modal `PetFormDialog`.
   - **Tab `Keamanan / Sandi`**: Mengubah kata sandi dengan verifikasi sandi lama dan validasi minimal 6 karakter.

### 3.4 Ruang Kerja Administrator (7 Halaman + 3 Dialog Form CRUD)
Seluruh modul admin menggunakan palet `Theme.Admin` (`#F2F7FF`), tabel berkode warna status (`StatusBadgeRenderer`), pil `#ID` (`IdPillRenderer`), serta tombol aksi pastel (`Detail`, `Edit`, `Hapus`):
1. **Dashboard Admin (`admin.dashboard` — `AdminDashboardPanel`)**:
   - Kartu sorotan navy **Total Pendapatan** (menjumlahkan `total_price` dari pesanan berstatus `paid`, `processing`, `shipped`, `completed`), kartu **Aksi Cepat** (`+ Produk`, `+ Hewan`, `+ Layanan`), 6 kartu KPI operasional (`Produk`, `Pesanan`, `Hewan Adopsi`, `Pengajuan Adopsi`, `Booking Kesehatan`, `Pelanggan`), dan 3 tab aktivitas terbaru (**`Pesanan Terbaru`**, **`Adopsi Terbaru`**, **`Booking Terbaru`**, masing-masing 5 data terkini).
2. **Manajemen Produk (`admin.products` — `AdminProductsPanel` & `ProductFormDialog`)**:
   - Pencarian nama/slug/deskripsi, filter kategori, tabel sortable berkolom `#ID`, pratinjau foto & deskripsi, tambah/edit lewat `ProductFormDialog` (mendukung unggah foto ke `uploads/products/`), dan hapus terjaga FK jika produk sudah ada di `order_detail`.
3. **Manajemen Pesanan (`admin.orders` — `AdminOrdersPanel`)**:
   - Pencarian dan filter status (`Semua`, `Menunggu`, `Dibayar`, `Diproses`, `Dikirim`, `Selesai`, `Dibatalkan`), inspektor pengiriman & pembayaran, tabel daftar item pesanan, tombol **`Lihat Struk`** (`OrderInvoiceDialog`), pembaruan status (`pending`, `paid`, `processing`, `shipped`, `completed`, `cancelled`), penguncian status final (`completed`/`cancelled`), dan konfirmasi pemulihan stok + penandaan pembayaran `GAGAL`/`failed` saat membatalkan pesanan aktif.
4. **Manajemen Hewan Adopsi (`admin.animals` — `AdminAnimalsPanel` & `AnimalFormDialog`)**:
   - Pencarian, filter jenis (`Kucing`, `Anjing`, `Kelinci`, `Lainnya`) dan status (`Tersedia`, `Sudah Diadopsi`, `Tidak Tersedia`), pratinjau foto, tambah/edit lewat `AnimalFormDialog` (mendukung unggah foto ke `uploads/animals/`), dan hapus.
5. **Verifikasi Adopsi (`admin.adoptions` — `AdminAdoptionsPanel`)**:
   - Filter status dan pencarian pemohon/hewan, inspektor detail pemohon & status ketersediaan hewan secara langsung, kolom **`Catatan Admin`**, aksi `Setujui`, `Tolak`, dan `Pending`, penguncian status final (`approved`/`cancelled`), serta persetujuan transaksional yang otomatis mengubah status hewan menjadi `adopted` dan menolak pengajuan `pending` lainnya untuk hewan yang sama.
6. **Layanan Kesehatan (`admin.services` — `AdminServicesPanel` & `ServiceFormDialog`)**:
   - Pencarian layanan/dokter/hari praktik, pratinjau detail dengan ikon vektor `VectorIcons` (tidak menampilkan kolom emoji mentah dari database), tambah/edit lewat `ServiceFormDialog` (mengatur dokter, hari praktik, daftar slot CSV `HH:mm`, kuota harian per sesi, biaya, dan pilihan warna kartu pastel: `card-green`, `card-blue`, `card-purple`, `card-pink`, `card-orange`), serta hapus terjaga FK bila sudah memiliki booking.
7. **Booking Kesehatan (`admin.bookings` — `AdminBookingsPanel`)**:
   - Filter status (`Semua`, `Menunggu`, `Disetujui`, `Selesai`, `Ditolak`, `Dibatalkan`), inspektor detail pemilik/hewan/layanan/pembayaran, kolom **`Alasan Penolakan`** (default `"Jadwal penuh / tidak tersedia"` bila ditolak tanpa alasan), pembaruan status (`pending`, `approved`, `completed`, `rejected`) yang tersinkronisasi dengan kuota sesi dan status `payment` (`pending`/`approved` → `MENUNGGU`/`pending`, `completed` → `BERHASIL`/`paid` dengan `paid_at`, `rejected` → `GAGAL`/`failed`), tampilan *read-only* terkunci untuk status final (`completed` dan `Dibatalkan (cancelled)`), tombol **`Kartu Booking`** (`BookingCardDialog`), serta **`Hapus Booking`**.

---

## 4. Cara Instalasi Lengkap (Dari Awal Hingga Aplikasi Berjalan)

### 4.1 Prasyarat Perangkat Lunak
Pastikan perangkat komputer telah terpasang komponen berikut:
1. **Java Development Kit (JDK) 25** — pastikan perintah `java -version` dan `javac -version` dapat dijalankan di terminal (terverifikasi pada JDK `25.0.4` LTS).
2. **MySQL / MariaDB** — disarankan melalui **XAMPP**, berjalan pada host `127.0.0.1` port `3306`.
3. **Git** — untuk melakukan *clone* repositori dari GitHub.
4. *(Opsional)* **Visual Studio Code** dengan ekstensi **Extension Pack for Java** (`vscjava.vscode-java-pack`) bila ingin menjalankan atau melakukan *debug* langsung dari IDE.

### 4.2 Clone Repositori
Buka Command Prompt (`cmd`) atau PowerShell, lalu unduh repositori proyek:

```bat
git clone https://github.com/arinidewinda4586-arch/Pawpaw-petcare.git
cd Pawpaw-petcare
```

> Setelah proses *clone* selesai, kedua pustaka JAR (`lib/mysql-connector-j-26.10.0.jar` dan `lib/jbcrypt-0.4.jar`) sudah tersedia langsung di folder `lib/`.

### 4.3 Menyalakan Layanan MySQL
1. Buka **XAMPP Control Panel**.
2. Klik **Start** pada modul **MySQL** (pastikan berjalan di `127.0.0.1:3306`).
3. *(Jika ingin mengimpor database via phpMyAdmin)* Klik **Start** juga pada modul **Apache**.

### 4.4 Impor Database `pet_care` (`database/pet_care.sql`)
Pilih salah satu dari tiga cara berikut dari folder root `Pawpaw-petcare`:

- **Cara A — Skrip Otomatis Windows (Disarankan)**:
  ```bat
  cmd /c Import-Database-Windows.bat
  ```
  Untuk eksekusi tanpa jeda `pause` (otomatis/skrip):
  ```bat
  cmd /c Import-Database-Windows.bat --no-pause
  ```
  Skrip ini mencari `mysql.exe` secara berurutan di `D:\XAMPP\mysql\bin\mysql.exe`, `C:\xampp\mysql\bin\mysql.exe`, lalu `PATH`, kemudian mengimpor `database\pet_care.sql` menggunakan user `root` dengan charset `utf8mb4`.

- **Cara B — Melalui phpMyAdmin (Antarmuka Web)**:
  1. Buka `http://localhost/phpmyadmin` di peramban.
  2. Masuk ke tab **Import** (tidak perlu membuat database secara manual karena `database/pet_care.sql` sudah berisi `CREATE DATABASE IF NOT EXISTS pet_care` dan `USE pet_care`).
  3. Pilih berkas `database/pet_care.sql`, pastikan format **SQL** dan karakter set **utf8mb4**, lalu klik **Import** / **Go**.

- **Cara C — Melalui CLI `mysql` Manual**:
  ```bat
  mysql --default-character-set=utf8mb4 -u root < database\pet_care.sql
  ```
  *(Tambahkan opsi `-p` setelah `-u root` jika user `root` MySQL Anda menggunakan kata sandi.)*

### 4.5 Konfigurasi Koneksi (`src/main/resources/db.properties`)
Konfigurasi koneksi default tersimpan pada `src/main/resources/db.properties`:

```properties
db.url=jdbc:mysql://127.0.0.1:3306/pet_care?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Jakarta&characterEncoding=UTF-8
db.user=root
db.password=
```

- Jika MySQL Anda menggunakan port selain `3306`, user selain `root`, atau memakai kata sandi, ubah nilai `db.url`, `db.user`, dan `db.password` pada `src/main/resources/db.properties`, lalu **lakukan build ulang** (`Build-Windows.bat`) agar salinan di `bin/db.properties` diperbarui.
- Alternatifnya, `DatabaseConfig` juga mendukung penimpaan (*override*) konfigurasi eksternal dengan meletakkan berkas `db.properties` langsung di direktori kerja root (`./db.properties`).

### 4.6 Build dan Menjalankan Aplikasi

#### Opsi 1: Skrip Windows (Disarankan)
1. **Build proyek** (mengompilasi `src\main\java\*.java` dengan UTF-8 ke `bin\` dan menyalin `src\main\resources\` ke `bin\`):
   ```bat
   cmd /c Build-Windows.bat
   ```
2. **Jalankan aplikasi desktop**:
   ```bat
   cmd /c Jalankan-Windows.bat
   ```
   *(Anda juga dapat mengklik dua kali `Jalankan-Windows.bat` dari File Explorer; skrip tersebut otomatis memanggil `Build-Windows.bat` sebelum meluncurkan `pawpaw.Main`.)*

#### Opsi 2: Perintah Manual (`javac` dan `java`)
Jika ingin mengompilasi dan menjalankan tanpa skrip `.bat` dari Command Prompt (`cmd.exe`) di root repositori:

```bat
if not exist bin mkdir bin
dir /s /b src\main\java\*.java > sources.txt
javac -encoding UTF-8 -cp "lib/*" -d bin @sources.txt
del /q sources.txt
xcopy /E /I /Y src\main\resources bin
java -cp "bin;lib/*" pawpaw.Main
```

*(Opsional: untuk pemeriksaan kompilasi ketat bebas peringatan, tambahkan flag `-Xlint:all -Werror` pada perintah `javac`. Pada sistem Linux/macOS, gunakan pemisah classpath titik dua `:` seperti `bin:lib/*` dan salin `src/main/resources/*` ke `bin/`.)*

#### Opsi 3: Melalui VS Code (`F5` / Tasks)
Pada lingkungan kerja lokal yang memiliki folder konfigurasi `.vscode/` (`launch.json` dan `tasks.json`, catatan: `.vscode/` diabaikan oleh `.gitignore`):
1. Buka folder `Pawpaw-petcare` di VS Code dengan ekstensi `vscjava.vscode-java-pack`.
2. Tekan **F5** (konfigurasi **`PawPaw Swing`**) untuk menjalankan `pawpaw.Main`.
3. Atau buka menu **Terminal → Run Task...** dan pilih **`PawPaw: Build tanpa Maven`** atau **`PawPaw: Jalankan Semua Test`**.

### 4.7 Akun Demo Bawaan (Seed `database/pet_care.sql`)
Setelah `database/pet_care.sql` diimpor, Anda dapat langsung masuk menggunakan akun berikut:

| Peran | Email | Username | Kata Sandi Seed | Keterangan |
|---|---|---|---|---|
| **Admin** | `admin@pawpaw.com` | `admin_pawpaw` | `admin123` | Akses penuh Panel Admin + Pengalih ke Mode Pelanggan. |
| **Pelanggan** | `jesika@pawpaw.com` | `jesika_putri` | `password123` | Akun pelanggan utama yang tampil di petunjuk login. |
| **Pelanggan Seed Lain** | `arin@pawpaw.com`, `farras@pawpaw.com`, `fakhry@pawpaw.com`, `arini@pawpaw.com`, serta `user_id` 5–10 | *(sesuai tabel `user`)* | `password123` | Seluruh 11 akun pelanggan seed berbagi kata sandi `password123`. |

> Anda juga dapat mendaftarkan akun pelanggan baru langsung melalui sisi **Daftar** pada `AuthPanel`.

### 4.8 Menjalankan Pengujian (11 Test Suite)
Pastikan MySQL aktif di `127.0.0.1:3306` dengan database `pet_care` sudah terimpor, lalu jalankan seluruh **11 test suite** secara berurutan (*fail-fast*):

```bat
cmd /c Run-Tests-Windows.bat
```

Untuk menjalankan satu suite tertentu saja:

```bat
cmd /c Run-Tests-Windows.bat pawpaw.AdminTransactionPanelsSmokeTest
```

| No | Test Suite (`src/test/java/pawpaw/`) | Cakupan Verifikasi |
|---:|---|---|
| 1 | `pawpaw.BuildLayoutTest` | Keberadaan `db.properties`, aset gambar wajib, pengemasan font `Poppins` di `bin/fonts/`, 0 impor `java.sql.*` pada paket `gui/`, tabel `payment` & seed `admin_pawpaw` di `pet_care.sql`, serta keberadaan 2 JAR di `lib/`. |
| 2 | `pawpaw.CoreUtilAndConfigTest` | Pengujian `PasswordUtil` (`$2a$` & `$2y$`), `FormatUtil`, `ImageStore` (+ `AppConfig`), `SessionState`, dan `DatabaseConfig`. |
| 3 | `pawpaw.AuthAndProfileServiceTest` | Login, registrasi akun baru, pembaruan profil, manajemen hewan peliharaan (`Pet`), dan ubah kata sandi. |
| 4 | `pawpaw.AdoptionServiceTest` | CRUD katalog hewan, pengajuan adopsi, pembatalan mandiri oleh pemohon, persetujuan atomik, dan penolakan otomatis pengajuan pesaing. |
| 5 | `pawpaw.ShopServiceTest` | CRUD produk, proteksi FK `order_detail`, checkout atomik (ongkir `pickup`/`delivery`, pengurangan stok, pembayaran), perubahan status, dan pemulihan stok saat batal. |
| 6 | `pawpaw.HealthAndDashboardServiceTest` | CRUD layanan kesehatan, proteksi FK booking, validasi kuota slot harian, pembuatan & pembatalan booking, sinkronisasi status pembayaran, serta statistik dashboard. |
| 7 | `pawpaw.ShellAndAuthUiSmokeTest` | Smoke test `Theme`, `VectorIcons`, `PhotoPanel`, `UiKit`, `ResponsiveCardGrid`, `AuthPanel` (flip card, validasi, maskot, *Ingat saya*), `DesktopShell` (sidebar lipat, pengalih mode, palet Pelanggan/Admin), dan bebas emoji mentah. |
| 8 | `pawpaw.UserCorePanelsSmokeTest` | Smoke test `UserDashboardPanel`, `AdoptionWorkspacePanel`, `AdoptionFormDialog`, dan `ProfileWorkspacePanel`. |
| 9 | `pawpaw.UserShopHealthPanelsSmokeTest` | Smoke test `ShopWorkspacePanel`, `CheckoutDialog`, `OrderInvoiceDialog`, `HealthWorkspacePanel`, dan `BookingCardDialog`. |
| 10 | `pawpaw.AdminMasterPanelsSmokeTest` | Smoke test `AdminDashboardPanel`, `AdminProductsPanel`, `AdminAnimalsPanel`, dan `AdminServicesPanel`. |
| 11 | `pawpaw.AdminTransactionPanelsSmokeTest` | Smoke test `AdminOrdersPanel`, `AdminAdoptionsPanel`, dan `AdminBookingsPanel`. |

*(Seluruh suite di atas memanfaatkan kelas pembantu asersi `pawpaw.TestAssert`.)*

### 4.9 Troubleshooting Umum
- **`javac` atau `java` tidak dikenali / error versi Java**:
  Pastikan **JDK 25** telah terpasang, variabel lingkungan `JAVA_HOME` mengarah ke direktori JDK 25, dan `%JAVA_HOME%\bin` tercantum di `PATH`. Cek dengan `java -version` dan `javac -version`.
- **`Import-Database-Windows.bat` menampilkan `[GAGAL] mysql.exe tidak ditemukan`**:
  Skrip hanya mencari di `D:\XAMPP\mysql\bin`, `C:\xampp\mysql\bin`, dan `PATH`. Jika XAMPP terpasang di lokasi lain, tambahkan folder `mysql\bin` ke `PATH` atau impor `database/pet_care.sql` melalui **phpMyAdmin** / CLI `mysql` dengan path lengkap.
- **Indikator MySQL merah / gagal terhubung (`Communications link failure` / `Access denied`)**:
  1. Pastikan modul **MySQL** di XAMPP sudah menyala dan mendengarkan di `127.0.0.1:3306`.
  2. Periksa kecocokan `db.url`, `db.user`, dan `db.password` di `src/main/resources/db.properties` (lalu jalankan ulang `Build-Windows.bat` setelah mengubah file tersebut).
  3. Klik ikon muat ulang pada pil koneksi MySQL di `AuthPanel` atau tekan **F5** pada `DesktopShell`.
- **Foto yang baru diunggah tidak tampil atau ikon font tidak rapi**:
  Pastikan Anda mengompilasi lewat `Build-Windows.bat` agar folder `src\main\resources\fonts\` dan `images\` ikut tersalin ke `bin\`, dan selalu jalankan aplikasi dari direktori root proyek `Pawpaw-petcare\` agar folder `uploads/` terbaca dengan benar.
- **Produk atau layanan kesehatan gagal dihapus di Panel Admin**:
  Hal ini merupakan proteksi integritas relasi database (*foreign key guard*): produk yang pernah dibeli (`order_detail`) atau layanan yang sudah memiliki riwayat reservasi (`health_booking`) tidak dapat dihapus agar histori transaksi tetap utuh.
