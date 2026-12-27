# BAB II. Driver Arsitektur (Langkah 1 ADD)

<!-- Penanggung jawab: [Annajhma Rasyid Sulaiman] -->

## 2.1 Kebutuhan Fungsional Utama (*Primary Functionality*)

**Tabel 2.1. Use case utama**

| ID | Use Case | Deskripsi | Alasan Arsitektural |
|---|---|---|---|
| **UC-01** | Kelola sesi presensi | Dosen membuka dan menutup sesi serta menampilkan QR dinamis. | Menentukan pembuatan token dan masa berlaku sesi. |
| **UC-02** | Lakukan presensi | Mahasiswa memindai QR, lalu sistem memvalidasi sesi dan lokasi. | Transaksi inti dengan beban serentak tertinggi. |
| **UC-03** | Sinkronisasi presensi tertunda | Data yang gagal terkirim disimpan di perangkat lalu dikirim ulang. | Memengaruhi desain klien, API, dan pencegahan data ganda. |
| **UC-04** | Koreksi presensi | Mahasiswa mengajukan koreksi dan dosen menyetujui atau menolak. | Membutuhkan alur status, hak akses, dan jejak audit. |
| **UC-05** | Lihat status dan rekap | Pengguna melihat riwayat dan laporan sesuai perannya. | Beban baca tinggi dan harus konsisten dengan data presensi. |

---

## 2.2 Skenario Atribut Kualitas dan Utility Tree

Nama atribut mengacu pada ISO/IEC 25010:2023 [3]. Skenario disusun dalam enam bagian [4]. Seluruh angka adalah **target usulan**, bukan hasil pengukuran.

### QA-01: Efisiensi Kinerja

| Aspek | Isian |
|---|---|
| **Sumber** | Mahasiswa |
| **Stimulus** | 3.000 permintaan presensi secara bersamaan |
| **Artefak** | Layanan presensi |
| **Lingkungan** | Beban puncak pada awal jam kuliah |
| **Respons** | Sistem memproses presensi dan menampilkan konfirmasi |
| **Ukuran respons** | 95% respons < 2 detik; error teknis < 1% |

### QA-02: Keandalan (Toleransi Kegagalan)

| Aspek | Isian |
|---|---|
| **Sumber** | Jaringan gedung perkuliahan |
| **Stimulus** | Koneksi terputus saat presensi dikirim |
| **Artefak** | Aplikasi klien dan API presensi |
| **Lingkungan** | Sesi aktif dengan jaringan tidak stabil |
| **Respons** | Data disimpan lokal, dikirim ulang otomatis, lalu diverifikasi server |
| **Ukuran respons** | Terkirim ≤ 1 menit setelah koneksi pulih; 0 data hilang dan 0 data ganda pada kasus uji |

### QA-03: Keamanan (Integritas)

| Aspek | Isian |
|---|---|
| **Sumber** | Mahasiswa yang berniat curang |
| **Stimulus** | Memakai QR lama atau lokasi palsu |
| **Artefak** | Validator presensi |
| **Lingkungan** | Sesi presensi aktif |
| **Respons** | Permintaan ditolak atau ditandai untuk diperiksa dosen, lalu dicatat di log audit |
| **Ukuran respons** | QR berlaku ≤ 5 detik; seluruh kasus uji kecurangan ditolak atau ditandai |

### QA-04: Kemudahan Pemeliharaan (Modifiabilitas)

| Aspek | Isian |
|---|---|
| **Sumber** | Tim pengembang |
| **Stimulus** | Perubahan aturan batas waktu atau keterlambatan |
| **Artefak** | Modul aturan presensi |
| **Lingkungan** | Lingkungan pengembangan |
| **Respons** | Aturan diubah dan diuji tanpa mengganggu modul lain |
| **Ukuran respons** | Maksimal 1 modul berubah; selesai ≤ 1 hari kerja |

### Utility Tree

```mermaid
flowchart LR
    U[Utility Presensi Kuliah]
    U --> P[Efisiensi Kinerja]
    U --> R[Keandalan]
    U --> S[Keamanan]
    U --> M[Pemeliharaan]
    P --> P1[Waktu respons] --> Q1["QA-01 (H,H)"]
    R --> R1[Toleransi kegagalan] --> Q2["QA-02 (H,H)"]
    S --> S1[Integritas] --> Q3["QA-03 (H,H)"]
    M --> M1[Modifiabilitas] --> Q4["QA-04 (M,M)"]
```

**Gambar 2.1.** Utility tree. Format nilai: (kepentingan bisnis, kesulitan teknis); H = tinggi, M = sedang.

**Tabel 2.2. Prioritas atribut kualitas**

| ID | Nilai | Alasan |
|---|:---:|---|
| **QA-01** | H,H | Presensi terjadi serentak dan keterlambatan dikeluhkan responden [1]. |
| **QA-02** | H,H | Jaringan tidak stabil, sedangkan sinkronisasi harus bebas data ganda. |
| **QA-03** | H,H | Kehadiran menentukan kelayakan UAS dan kecurangan sulit dicegah sepenuhnya. |
| **QA-04** | M,M | Aturan presensi dapat berubah, tetapi tidak mendesak saat operasional. |

QA-02 dan QA-03 saling bertentangan: presensi *offline* dikirim setelah QR kedaluwarsa. Karena itu, server harus memeriksa bukti waktu pemindaian. Data yang tidak dapat dipastikan keabsahannya diberi status menunggu verifikasi dosen.

---

## 2.3 Kendala (*Constraints*)

| ID | Kendala | Sumber | Dampak Desain |
|---|---|---|---|
| **CON-01** | Memakai basis data PostgreSQL SIAKAD yang sudah ada | Teknologi | Akses melalui *adapter* tanpa mengubah skema utama. |
| **CON-02** | Diakses lewat aplikasi *mobile* atau web | Teknologi | API harus melayani kedua klien. |
| **CON-03** | Selesai 2 bulan sebelum semester baru | Bisnis | Desain sederhana dan dapat dikerjakan paralel. |
| **CON-04** | Tidak menambah server fisik baru | Bisnis | Memanfaatkan infrastruktur yang tersedia. |
| **CON-05** | Dukungan teknis hanya pukul 08.00–16.00 WITA | Operasional | Perlu log otomatis dan pemulihan mandiri. |
| **CON-06** | Koreksi disetujui dosen maksimal 7 hari | Operasional | Perlu alur status dan batas waktu. |

## 2.4 Concern Arsitektural

| ID | Concern | Jenis | Catatan |
|---|---|---|---|
| **CRN-01** | Autentikasi dan hak akses | Umum | Akses dibatasi berdasarkan peran dan kepemilikan data. |
| **CRN-02** | Logging dan jejak audit | Umum | Setiap koreksi mencatat pelaku, waktu, dan alasan. |
| **CRN-03** | Penanganan kesalahan | Internal | Pengiriman ulang harus aman (*idempotent*). |
| **CRN-04** | Privasi data lokasi | Umum | Lokasi hanya diambil saat presensi. |

## 2.5 Daftar Driver Terpilih

| Prioritas | ID | Ringkasan | Status |
|:---:|---|---|---|
| 1 | QA-01, UC-02 | Presensi cepat saat beban puncak | Belum |
| 2 | QA-03, CRN-01, CRN-02 | Integritas, hak akses, dan audit | Belum |
| 3 | QA-02, UC-03, CRN-03 | Tahan gangguan jaringan | Belum |
| 4 | UC-01, UC-04, UC-05 | Sesi, koreksi, dan rekap | Belum |
| 5 | CON-01 sampai CON-06, CRN-04 | Kendala dan privasi | Belum |
| 6 | QA-04 | Aturan mudah diubah | Belum |

---
![Gambar 2.1. Utility Tree Layanan Presensi Kuliah](../Diagram/utility.tree.drawio.png)

## Referensi Tambahan BAB II

[3] ISO/IEC 25010:2023, *Systems and software engineering — SQuaRE — Product quality model*, 2023.

[4] L. Bass, P. Clements, dan R. Kazman, *Software Architecture in Practice*, 4th ed. Boston: Addison-Wesley, 2021.
