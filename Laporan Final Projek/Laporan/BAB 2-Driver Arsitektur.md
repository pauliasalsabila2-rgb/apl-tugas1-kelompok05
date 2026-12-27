# BAB II. Driver Arsitektur (Langkah 1 ADD)

<!-- Penanggung jawab: [Annajhma Rasyid Sulaiman] -->
# Driver Arsitektur

## 2.1 Kebutuhan fungsional utama (Primary Functionality)

| ID | Use case | Deskripsi | Alasan arsitektural |
|---|---|---|---|
| UC-01 | Kelola sesi presensi | Dosen membuka dan menutup sesi serta menampilkan QR dinamis. | Menentukan pembuatan token dan masa berlaku sesi. |
| UC-02 | Lakukan presensi | Mahasiswa memindai QR, lalu sistem memvalidasi sesi dan lokasi. | Transaksi inti dengan beban serentak tertinggi. |
| UC-03 | Sinkronisasi presensi tertunda | Data yang gagal terkirim disimpan di perangkat lalu dikirim ulang. | Memengaruhi desain klien, API, dan pencegahan data ganda. |
| UC-04 | Koreksi presensi | Mahasiswa mengajukan koreksi dan dosen menyetujui atau menolak. | Membutuhkan alur status, hak akses, dan jejak audit. |
| UC-05 | Lihat status dan rekap | Pengguna melihat riwayat dan laporan sesuai perannya. | Beban baca tinggi dan data harus konsisten. |

## 2.2 Skenario atribut kualitas dan utility tree

**ID skenario:** QA-01 | **Atribut:** Efisiensi kinerja | **Sumber target/asumsi:** ADR UTS dan asumsi desain

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa |
| Stimulus | 3.000 permintaan presensi bersamaan |
| Artefak | Layanan presensi |
| Lingkungan | Beban puncak pada awal jam kuliah |
| Respons | Sistem memproses presensi dan menampilkan konfirmasi |
| Ukuran respons | 95% respons < 2 detik; error teknis < 1% |

**Metode pengukuran / kondisi pengujian:** uji beban dengan 3.000 permintaan bersamaan, lalu catat persentil ke-95 dan persentase error.

**ID skenario:** QA-02 | **Atribut:** Keandalan | **Sumber target/asumsi:** wawancara dosen; angka berupa asumsi

| Aspek | Isian |
|---|---|
| Sumber | Jaringan gedung perkuliahan |
| Stimulus | Koneksi terputus saat presensi dikirim |
| Artefak | Aplikasi klien dan API presensi |
| Lingkungan | Sesi aktif dengan jaringan tidak stabil |
| Respons | Data disimpan lokal, dikirim ulang, lalu diverifikasi server |
| Ukuran respons | Terkirim ≤ 1 menit setelah koneksi pulih; 0 data hilang dan 0 data ganda |

**Metode pengukuran / kondisi pengujian:** putus koneksi saat pengiriman, pulihkan, lalu bandingkan data di perangkat dan server.

**ID skenario:** QA-03 | **Atribut:** Keamanan | **Sumber target/asumsi:** asumsi desain

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa yang berniat curang |
| Stimulus | Memakai QR lama atau lokasi palsu |
| Artefak | Validator presensi |
| Lingkungan | Sesi presensi aktif |
| Respons | Permintaan ditolak atau ditandai, lalu dicatat di log audit |
| Ukuran respons | QR berlaku ≤ 5 detik; seluruh kasus uji ditolak atau ditandai |

**Metode pengukuran / kondisi pengujian:** uji dengan QR kedaluwarsa, lokasi di luar radius, dan kiriman berulang.

**ID skenario:** QA-04 | **Atribut:** Kemudahan pemeliharaan | **Sumber target/asumsi:** asumsi desain

| Aspek | Isian |
|---|---|
| Sumber | Tim pengembang |
| Stimulus | Perubahan aturan keterlambatan |
| Artefak | Modul aturan presensi |
| Lingkungan | Lingkungan pengembangan |
| Respons | Aturan diubah dan diuji tanpa mengganggu modul lain |
| Ukuran respons | Maksimal 1 modul berubah; selesai ≤ 1 hari kerja |

**Metode pengukuran / kondisi pengujian:** simulasi satu aturan baru, lalu periksa modul yang berubah dan waktu pengerjaan.

### Utility tree

![Gambar 2.1. Utility tree](../Diagram/utility.tree.drawio.png)

Gambar 2.1. Utility tree • QA-01 s.d. QA-04 • Penjabaran atribut kualitas layanan presensi.

# BAB II / LANJUTAN

# Prioritas dan daftar driver

## 2.2 Utility tree (prioritas)

| Atribut | Penyempurnaan | ID QA | Penting / sulit | Alasan |
|---|---|---|---|---|
| Efisiensi kinerja | Waktu respons | QA-01 | H / H | Presensi serentak dan keterlambatan dikeluhkan responden. |
| Keandalan | Toleransi kegagalan | QA-02 | H / H | Jaringan tidak stabil dan data tidak boleh ganda. |
| Keamanan | Integritas | QA-03 | H / H | Kehadiran menentukan kelayakan UAS. |
| Kemudahan pemeliharaan | Modifiabilitas | QA-04 | M / M | Aturan dapat berubah, tetapi tidak mendesak. |

## 2.3 Kendala (Constraints)

| ID | Kendala | Sumber | Dampak desain |
|---|---|---|---|
| CON-01 | Memakai PostgreSQL SIAKAD yang sudah ada | Teknologi | Akses melalui adapter tanpa mengubah skema utama. |
| CON-02 | Diakses lewat aplikasi mobile atau web | Teknologi | API harus melayani kedua klien. |
| CON-03 | Selesai 2 bulan sebelum semester baru | Bisnis | Desain sederhana dan dapat dikerjakan paralel. |
| CON-04 | Tidak menambah server fisik baru | Bisnis | Memanfaatkan infrastruktur yang tersedia. |
| CON-05 | Dukungan teknis pukul 08.00–16.00 WITA | Operasional | Perlu log otomatis dan pemulihan mandiri. |
| CON-06 | Koreksi disetujui dosen maksimal 7 hari | Operasional | Perlu alur status dan batas waktu. |

## 2.4 Concern arsitektural

| ID | Concern | Jenis | Catatan |
|---|---|---|---|
| CRN-01 | Autentikasi dan hak akses | Umum | Akses dibatasi berdasarkan peran dan kepemilikan data. |
| CRN-02 | Logging dan jejak audit | Umum | Koreksi mencatat pelaku, waktu, dan alasan. |
| CRN-03 | Penanganan kesalahan | Internal | Pengiriman ulang harus aman (idempotent). |
| CRN-04 | Privasi data lokasi | Umum | Lokasi hanya diambil saat presensi. |

## 2.5 Daftar driver terpilih

| ID | Jenis | Ringkasan | Prioritas | Status |
|---|---|---|---|---|
| QA-01 | Atribut kualitas | Respons cepat saat beban puncak | 1 | Belum |
| UC-02 | Fungsional | Lakukan presensi | 1 | Belum |
| QA-03 | Atribut kualitas | Integritas presensi | 2 | Belum |
| CRN-01 | Concern | Autentikasi dan hak akses | 2 | Belum |
| CRN-02 | Concern | Jejak audit | 2 | Belum |
| QA-02 | Atribut kualitas | Tahan gangguan jaringan | 3 | Belum |
| UC-03 | Fungsional | Sinkronisasi presensi tertunda | 3 | Belum |
| CRN-03 | Concern | Penanganan kesalahan | 3 | Belum |
| UC-01 | Fungsional | Kelola sesi presensi | 4 | Belum |
| UC-04 | Fungsional | Koreksi presensi | 4 | Belum |
| UC-05 | Fungsional | Status dan rekap | 4 | Belum |
| CON-01 | Kendala | Memakai PostgreSQL SIAKAD | 5 | Belum |
| CON-02 | Kendala | Akses mobile atau web | 5 | Belum |
| CON-03 | Kendala | Selesai sebelum semester baru | 5 | Belum |
| CON-04 | Kendala | Tanpa server fisik baru | 5 | Belum |
| CON-05 | Kendala | Dukungan teknis terbatas | 5 | Belum |
| CON-06 | Kendala | Batas koreksi 7 hari | 5 | Belum |
| CRN-04 | Concern | Privasi data lokasi | 5 | Belum |
| QA-04 | Atribut kualitas | Aturan mudah diubah | 6 | Belum |


