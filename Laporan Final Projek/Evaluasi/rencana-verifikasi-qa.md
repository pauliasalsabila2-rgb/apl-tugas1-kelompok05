# Rencana Verifikasi Quality Attribute (QA)

## 1. Pendahuluan

Rencana verifikasi merupakan bagian dari evaluasi arsitektur perangkat lunak yang bertujuan menilai apakah rancangan Layanan Presensi Kuliah telah memenuhi kebutuhan pengguna dan kualitas sistem. Evaluasi difokuskan pada aspek kinerja, keamanan, keandalan, dan kemudahan pemeliharaan sistem.

## 2. Rencana Verifikasi

| ID | Atribut Kualitas | Skenario Verifikasi | Kriteria Keberhasilan | Status |
|---|---|---|---|---|
| QA-01 | Performance | Mengamati respons sistem ketika banyak mahasiswa melakukan presensi pada awal perkuliahan. | Sistem mampu melayani beban hingga 3.000 pengguna bersamaan dengan 95% waktu respons di bawah 2 detik. | Belum diuji |
| QA-02 | Reliability | Memeriksa perilaku sistem ketika koneksi internet terputus saat mahasiswa mengirim presensi. | Pengiriman ulang tidak menghasilkan presensi ganda dan data yang berhasil dikirim tetap tersimpan. | Belum diuji |
| QA-03 | Security | Memeriksa pembatasan akses berdasarkan peran mahasiswa, dosen, dan admin serta pencatatan perubahan presensi. | Pengguna hanya dapat mengakses haknya dan setiap koreksi dapat ditelusuri. | Belum diuji |
| QA-04 | Usability | Menilai kemudahan mahasiswa melakukan presensi dan memeriksa riwayat kehadiran melalui LMS KALAM. | Pengguna dapat memahami alur presensi dan memperoleh informasi status kehadiran dengan jelas. | Belum diuji |
| QA-05 | Maintainability | Memeriksa kemudahan perubahan aturan presensi tanpa mengubah seluruh bagian aplikasi. | Perubahan aturan dapat dilakukan pada bagian terkait tanpa mengganggu modul lainnya. | Belum diuji |

## 3. Metode Verifikasi

1. **Performance Testing:** Mengukur waktu respons dan kemampuan sistem menangani akses mahasiswa secara bersamaan.
2. **Reliability Testing:** Melakukan simulasi gangguan jaringan dan pengiriman ulang permintaan presensi.
3. **Security Testing:** Memeriksa hak akses pengguna dan pencatatan aktivitas perubahan data.
4. **Usability Testing:** Meminta calon pengguna mencoba alur presensi dan memberikan penilaian terhadap kemudahan penggunaan.
5. **Maintainability Review:** Meninjau struktur modul dan pemisahan aturan presensi dalam rancangan arsitektur.

## 4. Kriteria Evaluasi

- Kinerja sistem dibandingkan dengan target jumlah pengguna dan waktu respons.
- Keandalan dinilai dari ketepatan penyimpanan data ketika terjadi gangguan jaringan.
- Keamanan dinilai dari kesesuaian hak akses dan keterlacakan perubahan data.
- Kemudahan penggunaan dinilai dari pengalaman mahasiswa dalam melakukan presensi.
- Kemudahan pemeliharaan dinilai dari struktur dan pemisahan modul aplikasi.

## 5. Kesimpulan

Rencana verifikasi ini digunakan sebagai pedoman untuk mengevaluasi kualitas rancangan Layanan Presensi Kuliah yang terhubung dengan LMS KALAM. Setiap atribut kualitas memiliki skenario dan kriteria penilaian tersendiri. Seluruh pengujian masih perlu dilaksanakan untuk memperoleh bukti dan hasil evaluasi yang dapat dipertanggungjawabkan.
