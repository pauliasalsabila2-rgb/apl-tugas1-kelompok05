
# Rencana Verifikasi QA
## Layanan Presensi Kuliah – Smart Campus UMI (KALAM)

### 1. Tujuan Verifikasi

Rencana verifikasi QA disusun untuk menentukan metode pengujian yang diperlukan guna memastikan rancangan Layanan Presensi Kuliah memenuhi kebutuhan kualitas yang telah ditetapkan.

Verifikasi dilakukan berdasarkan empat skenario QA, keputusan ADR-001 sampai ADR-004, serta Activity Diagram Presensi Gambar 4.8.

Pengujian mencakup kinerja, keandalan, keamanan, dan kemudahan pemeliharaan.

### 2. Daftar Rencana Verifikasi

| ID | Aspek yang Diuji | Kriteria Penerimaan | Metode Pengujian | Status |
|---|---|---|---|---|
| QA-01 | Kinerja aplikasi | 3.000 pengguna bersamaan dengan 95% waktu respons kurang dari 2 detik. | Load Testing | Belum diuji |
| QA-02 | Keandalan pengiriman presensi | Pengiriman ulang tidak menghasilkan data presensi ganda dan data yang telah dikonfirmasi tetap konsisten. | Integration Testing | Belum diuji |
| QA-03 | Keamanan dan validasi presensi | QR berlaku 5 detik, radius lokasi maksimal 15 meter, dan akses tidak sah ditolak. | Functional Testing dan Security Testing | Belum diuji |
| QA-04 | Kemudahan pemeliharaan | Perubahan aturan presensi dapat dilakukan tanpa mengubah keseluruhan modul sistem. | Unit Testing dan Regression Testing | Belum diuji |

### 3. Detail Rencana Pengujian

#### 3.1 QA-01: Pengujian Kinerja

**Tujuan:**

Memastikan aplikasi mampu menangani akses presensi secara bersamaan pada awal perkuliahan.

**Langkah Pengujian:**

1. Menyiapkan lingkungan pengujian aplikasi.
2. Menyiapkan simulasi 3.000 pengguna bersamaan.
3. Menjalankan permintaan akses dan proses presensi.
4. Mengukur waktu respons aplikasi.
5. Memeriksa jumlah permintaan berhasil dan gagal.
6. Mencatat penggunaan sumber daya aplikasi dan database.

**Alat Pengujian:** Apache JMeter atau k6.

**Kriteria Keberhasilan:**

95% permintaan memperoleh waktu respons kurang dari 2 detik pada target beban 3.000 pengguna bersamaan.

**Bukti Pengujian:**

- Laporan load testing.
- Hasil pengukuran waktu respons.
- Catatan permintaan berhasil dan gagal.

**Status:** Belum diuji.

#### 3.2 QA-02: Pengujian Keandalan

**Tujuan:**

Memastikan proses presensi tetap konsisten ketika terjadi gangguan jaringan.

**Langkah Pengujian:**

1. Melakukan proses presensi dengan koneksi normal.
2. Memutus koneksi ketika data sedang dikirim.
3. Memeriksa penyimpanan sementara pada perangkat.
4. Mengaktifkan kembali koneksi jaringan.
5. Mengirim ulang permintaan menggunakan ID yang sama.
6. Memeriksa apakah terjadi pencatatan ganda.
7. Menguji permintaan tertunda ketika QR telah kedaluwarsa.
8. Memeriksa hasil verifikasi dosen apabila diperlukan.

**Alat Pengujian:** Pengujian integrasi aplikasi dan database.

**Kriteria Keberhasilan:**

- Pengiriman ulang tidak menghasilkan pencatatan presensi ganda.
- Data yang sudah dikonfirmasi tetap konsisten.
- Permintaan tertunda tetap mengikuti aturan validasi QR dan verifikasi dosen.

**Bukti Pengujian:**

- Log pengiriman permintaan.
- ID permintaan unik.
- Hasil pemeriksaan database.
- Catatan hasil verifikasi dosen.

**Status:** Belum diuji.

#### 3.3 QA-03: Pengujian Keamanan

**Tujuan:**

Memastikan validasi presensi dan pembatasan akses berjalan sesuai aturan yang telah ditentukan.

**Langkah Pengujian:**

1. Menguji QR yang masih berlaku.
2. Menguji QR yang telah kedaluwarsa.
3. Menguji QR yang tidak valid.
4. Menguji lokasi dalam radius yang diizinkan.
5. Menguji lokasi di luar radius 15 meter.
6. Menguji akses mahasiswa terhadap data yang bukan miliknya.
7. Menguji pembatasan akses berdasarkan peran.
8. Memeriksa pencatatan pelaku, waktu, dan alasan koreksi.

**Alat Pengujian:** Pengujian fungsional dan keamanan aplikasi.

**Kriteria Keberhasilan:**

- QR hanya berlaku selama 5 detik.
- Lokasi yang memenuhi ketentuan radius dapat diproses.
- Permintaan dengan QR atau lokasi yang tidak memenuhi ketentuan ditolak.
- Pengguna tidak dapat mengakses data di luar kewenangannya.
- Aktivitas koreksi tercatat dalam jejak audit.

**Bukti Pengujian:**

- Hasil pengujian QR.
- Hasil pemeriksaan lokasi.
- Hasil pengujian hak akses.
- Log aktivitas audit.

**Status:** Belum diuji.

#### 3.4 QA-04: Pengujian Kemudahan Pemeliharaan

**Tujuan:**

Memastikan perubahan aturan presensi dapat dilakukan tanpa memengaruhi keseluruhan modul aplikasi.

**Langkah Pengujian:**

1. Mengidentifikasi pemisahan modul dan aturan presensi.
2. Menentukan aturan yang akan diubah.
3. Melakukan simulasi perubahan melalui pola Strategy.
4. Memeriksa dampak perubahan terhadap modul lainnya.
5. Menjalankan unit testing pada aturan yang diubah.
6. Menjalankan regression testing pada fungsi terkait.

**Alat Pengujian:** Pengujian kode dan pengujian otomatis apabila tersedia.

**Kriteria Keberhasilan:**

Perubahan aturan dapat dilakukan pada bagian terkait tanpa menyebabkan kegagalan fungsi pada modul lain yang tidak berkaitan.

**Bukti Pengujian:**

- Perbandingan kode sebelum dan sesudah perubahan.
- Hasil unit testing.
- Hasil regression testing.

**Status:** Belum diuji.

### 4. Prioritas Pelaksanaan Pengujian

| Prioritas | ID QA | Alasan |
|---|---|---|
| 1 | QA-02 | Keandalan dan konsistensi data presensi harus dijaga ketika terjadi gangguan jaringan. |
| 2 | QA-03 | Keamanan dan keabsahan data kehadiran perlu dilindungi. |
| 3 | QA-01 | Sistem harus mampu menangani akses mahasiswa secara bersamaan. |
| 4 | QA-04 | Perubahan aturan harus dapat dilakukan tanpa mengganggu keseluruhan aplikasi. |

### 5. Kesimpulan Rencana Verifikasi

Berdasarkan rencana verifikasi, terdapat empat skenario QA yang perlu diuji untuk memastikan rancangan arsitektur Layanan Presensi Kuliah memenuhi kebutuhan kualitas.

Metode pengujian yang direncanakan meliputi load testing, integration testing, functional testing, security testing, unit testing, dan regression testing.

Seluruh skenario saat ini berstatus belum diuji karena belum tersedia bukti hasil pengujian langsung terhadap implementasi sistem.

Hasil verifikasi nantinya akan digunakan untuk mengetahui apakah target kualitas telah tercapai atau masih memerlukan perbaikan.
