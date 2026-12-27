
# Analisis Skenario Quality Attribute (QA)

## 1. Pendahuluan

Analisis Quality Attribute (QA) dilakukan untuk mengidentifikasi kebutuhan kualitas pada Layanan Presensi Kuliah (Attendance Management). Analisis ini berfokus pada kinerja sistem, keandalan presensi, keamanan data kehadiran, dan kemudahan pemeliharaan sistem.

Skenario QA disusun berdasarkan hasil wawancara dengan mahasiswa, dosen, dan staf Biro Akademik serta kebutuhan sistem yang telah ditentukan.

## 2. Daftar Skenario QA

| ID | Atribut Kualitas | Sumber dan Stimulus | Respons yang Diharapkan |
|---|---|---|---|
| QA-01 | Performance | Ribuan mahasiswa mengakses presensi secara bersamaan pada awal perkuliahan. | Sistem tetap responsif dengan target 95% permintaan selesai kurang dari 2 detik. |
| QA-02 | Reliability | Mahasiswa mengalami gangguan jaringan ketika melakukan presensi. | Permintaan presensi dapat ditangani melalui mekanisme pengiriman ulang yang aman dan tidak menghasilkan data ganda. |
| QA-03 | Security | Pengguna mencoba melakukan presensi di luar lokasi kelas atau menggunakan QR yang sudah tidak berlaku. | Sistem memvalidasi QR dan lokasi sebelum menyimpan data presensi. |
| QA-04 | Maintainability | Pengembang perlu mengubah aturan validasi presensi. | Perubahan aturan dapat dilakukan tanpa mengubah keseluruhan modul aplikasi. |

## 3. Sumber Kebutuhan QA

| Sumber | Temuan | QA Terkait |
|---|---|---|
| R1 - Mahasiswa Semester 5 | Loading lambat ketika banyak mahasiswa mengakses sistem bersamaan. | QA-01 |
| R2 - Staf Biro Akademik | Data kehadiran harus konsisten karena digunakan sebagai syarat UAS. | QA-02 |
| R3 - Mahasiswa Semester 3 | Status presensi terkadang berbeda dengan rekap kehadiran. | QA-02 |
| R4 - Mahasiswa Baru | Sistem mengalami lagging pada awal perkuliahan. | QA-01 |
| R5 - Dosen | Gangguan jaringan mengharuskan dosen melakukan koreksi presensi secara manual. | QA-02, QA-03 |

## 4. Prioritas Atribut Kualitas

| Prioritas | ID QA | Alasan |
|---|---|---|
| 1 | QA-02 | Keakuratan dan konsistensi data presensi sangat penting. |
| 2 | QA-01 | Sistem harus mampu menangani akses mahasiswa secara bersamaan. |
| 3 | QA-03 | Mencegah penyalahgunaan presensi dan perubahan data tanpa izin. |
| 4 | QA-04 | Memudahkan pengembangan dan perubahan aturan presensi. |

## 5. Target Kualitas Sistem

- Sistem mampu melayani hingga 3.000 pengguna secara bersamaan.
- Target 95% waktu respons kurang dari 2 detik.
- QR dinamis memiliki masa berlaku 5 detik.
- Validasi lokasi menggunakan radius maksimal 15 meter.
- Koreksi presensi hanya dapat dilakukan oleh pihak yang berwenang dan dibatasi maksimal 7 hari.
- Pengiriman ulang permintaan tidak boleh menghasilkan data presensi ganda.

## 6. Kesimpulan

Berdasarkan hasil analisis, atribut kualitas yang menjadi perhatian utama adalah keandalan, kinerja, keamanan, dan kemudahan pemeliharaan. Keempat atribut tersebut menjadi dasar dalam menentukan keputusan arsitektur dan strategi pengujian pada Layanan Presensi Kuliah.
