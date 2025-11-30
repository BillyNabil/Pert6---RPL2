# Mahasiswa Application

Aplikasi manajemen data mahasiswa berbasis desktop dengan teknologi Spring Boot, Hibernate, dan MySQL.

## Deskripsi Proyek

Aplikasi ini adalah sistem informasi untuk mengelola data mahasiswa yang dibangun menggunakan arsitektur MVC (Model-View-Controller) dengan Spring Boot sebagai framework utama. Aplikasi ini menyediakan antarmuka desktop untuk operasi CRUD (Create, Read, Update, Delete) pada data mahasiswa.

## Fitur Utama

- ✅ Tambah data mahasiswa baru
- ✅ Lihat daftar semua mahasiswa
- ✅ Update/Edit data mahasiswa
- ✅ Hapus data mahasiswa
- ✅ Pencarian dan filtering data
- ✅ Integrasi dengan database MySQL

## Teknologi yang Digunakan

| Teknologi | Versi | Keterangan |
|-----------|-------|-----------|
| Java | 21 | Language pemrograman |
| Spring Boot | 3.3.3 | Framework aplikasi |
| Spring Data JPA | Latest | ORM untuk akses database |
| Hibernate | Latest | JPA Implementation |
| MySQL | 8.0 | Database |
| Maven | Latest | Build tool |
| Lombok | Latest | Reduce boilerplate code |

## Struktur Proyek

```
pert6_51422185/
├── src/
│   ├── main/
│   │   ├── java/com/mycompany/pertemuan6/
│   │   │   ├── MahasiswaApp.java              # Entry point aplikasi
│   │   │   ├── controller/
│   │   │   │   └── MahasiswaController.java   # Controller layer
│   │   │   ├── model/
│   │   │   │   ├── ModelMahasiswa.java        # Entity JPA
│   │   │   │   └── ModelTabelMahasiswa.java   # Table model untuk UI
│   │   │   ├── repository/
│   │   │   │   └── MahasiswaRepository.java   # Data access layer
│   │   │   ├── service/
│   │   │   │   └── MahasiswaService.java      # Business logic layer
│   │   │   └── view/
│   │   │       └── MahasiswaView.java         # UI/View layer
│   │   └── resources/
│   │       └── application.properties         # Konfigurasi aplikasi
│   └── test/
│       └── java/                              # Unit tests
├── pom.xml                                     # Maven configuration
└── README.md                                   # Dokumentasi proyek
```

## Arsitektur Aplikasi

Aplikasi menggunakan pola **MVC (Model-View-Controller)**:

- **Model**: Entitas `ModelMahasiswa` dengan anotasi JPA
- **View**: `MahasiswaView` - GUI desktop dengan Swing
- **Controller**: `MahasiswaController` - Menghubungkan view dan service
- **Service**: `MahasiswaService` - Logika bisnis aplikasi
- **Repository**: `MahasiswaRepository` - Akses database melalui JPA

```
User Input (View) 
    ↓
MahasiswaController (Handle events)
    ↓
MahasiswaService (Business Logic)
    ↓
MahasiswaRepository (Database Query)
    ↓
MySQL Database
```

## Persyaratan Sistem

- Java 21 atau lebih tinggi
- MySQL 8.0 atau lebih tinggi
- Maven 3.6+
- IDE: NetBeans, IntelliJ IDEA, atau VS Code dengan Java extension

## Instalasi & Setup

### 1. Clone Repository
```bash
git clone https://github.com/username/pert6_51422185.git
cd pert6_51422185
```

### 2. Konfigurasi Database
Edit file `src/main/resources/application.properties`:

```properties
# MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/nama_database
spring.datasource.username=root
spring.datasource.password=password_anda
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.format_sql=true
```

### 3. Build Project
```bash
mvn clean install
```

### 4. Jalankan Aplikasi
```bash
mvn spring-boot:run
```

Atau gunakan IDE untuk menjalankan `MahasiswaApp.java`

## Penggunaan

1. Jalankan aplikasi melalui main class `MahasiswaApp`
2. GUI aplikasi akan terbuka
3. Gunakan tombol-tombol di aplikasi untuk:
   - **Tambah**: Input data baru dan klik tombol "Tambah"
   - **Edit**: Pilih data dari tabel dan klik "Edit"
   - **Hapus**: Pilih data dari tabel dan klik "Hapus"
   - **Refresh**: Reload data dari database

## Konfigurasi Aplikasi

File `application.properties` digunakan untuk mengkonfigurasi:

- Koneksi database MySQL
- JPA/Hibernate settings
- Logging configuration
- Port aplikasi (jika diubah menjadi web)

## Dependencies

Semua dependencies sudah terdefinisi di `pom.xml`:

```xml
<!-- Spring Boot Data JPA & Hibernate -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- MySQL Driver -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>

<!-- Spring Boot Web -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Lombok -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

## Troubleshooting

### Error: Connection refused
- Pastikan MySQL server sedang berjalan
- Verifikasi `spring.datasource.url` dan credentials di `application.properties`

### Error: Table not found
- Pastikan database sudah dibuat
- Set `spring.jpa.hibernate.ddl-auto=create` untuk auto-create tables

### UI tidak muncul
- Pastikan Java tidak dalam headless mode (sudah dikonfigurasi di `MahasiswaApp.java`)

## Kontribusi

1. Fork repository ini
2. Buat branch untuk fitur baru (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## Lisensi

Proyek ini bebas digunakan untuk keperluan akademis dan personal.

## Kontak

Email: billy@example.com

---

**Dibuat untuk**: Pertemuan 6 - NIM: 51422185
