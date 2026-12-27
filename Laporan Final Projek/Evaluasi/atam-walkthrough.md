
# Evaluasi Arsitektur – ATAM Walkthrough

## 1. Pendahuluan

Evaluasi arsitektur dilakukan menggunakan pendekatan Architecture Tradeoff Analysis Method (ATAM) untuk menilai kesesuaian rancangan arsitektur Layanan Presensi Kuliah terhadap atribut kualitas yang telah ditentukan.

Evaluasi berfokus pada empat atribut utama, yaitu performance, reliability, security, dan maintainability.

Evaluasi ini merupakan walkthrough konseptual berdasarkan rancangan arsitektur dan hasil wawancara. Pengujian langsung terhadap sistem belum dilakukan sehingga hasil evaluasi belum dapat dianggap sebagai bukti pencapaian target kualitas.

## 2. Hasil Evaluasi ATAM

| ID QA | Pendekatan Arsitektur | Sensitivitas / Trade-off | Risiko yang Ditemukan |
|---|---|---|---|
| QA-01 | Dua instance aplikasi, load balancer, Redis, dan antrean pemrosesan. | Jumlah instance, kapasitas database, dan waktu respons. | Beban database dapat meningkat ketika banyak mahasiswa melakukan presensi secara bersamaan. |
| QA-02 | Penyimpanan permintaan, ID unik, mekanisme retry, dan verifikasi dosen. | Kecepatan pengiriman ulang dibandingkan konsistensi data. | Permintaan yang terlambat dapat membutuhkan verifikasi manual dari dosen. |
| QA-03 | RBAC, pemeriksaan hak akses di server, QR dinamis, geofencing, dan audit. | Tingkat keamanan dibandingkan kemudahan penggunaan. | GPS dapat kurang akurat di dalam gedung dan lokasi perangkat masih berpotensi dimanipulasi. |
| QA-04 | Modular monolith berlapis, adapter SIAKAD, dan pemisahan aturan presensi. | Fleksibilitas perubahan dibandingkan kompleksitas pemeliharaan modul. | Perubahan aturan yang tidak terstruktur dapat memengaruhi modul lain. |

## 3. Evaluasi Keputusan Arsitektur

| ADR | Keputusan | Hasil Evaluasi |
|---|---|---|
| ADR-001 | Modular Monolith Berlapis dengan Adapter SIAKAD | Sesuai untuk menyederhanakan pengembangan dan memisahkan integrasi SIAKAD dari logika utama sistem. |
| ADR-002 | RBAC dan Jejak Audit | Membantu membatasi hak akses dan memastikan setiap koreksi presensi dapat ditelusuri. |
| ADR-003 | QR Dinamis, Geofencing, dan Pengiriman Idempotent | Membantu mencegah presensi ganda serta mengurangi penyalahgunaan presensi. |
| ADR-004 | Replika Aplikasi, Cache, dan Antrean | Membantu membagi beban akses dan memisahkan proses presensi dari proses notifikasi serta rekapitulasi. |

## 4. Temuan Utama

Berdasarkan walkthrough, terdapat beberapa hal yang perlu diperhatikan:

1. Kinerja sistem sangat bergantung pada kapasitas database dan jumlah pengguna yang mengakses secara bersamaan.
2. Gangguan jaringan dapat menyebabkan permintaan presensi terlambat sehingga diperlukan mekanisme retry dan verifikasi.
3. Penggunaan QR dinamis dan geofencing meningkatkan keamanan, tetapi akurasi GPS tetap menjadi tantangan.
4. Integrasi SIAKAD melalui adapter membantu mengurangi ketergantungan langsung terhadap struktur sistem lama.
5. Pencatatan audit diperlukan agar koreksi data kehadiran dapat dipertanggungjawabkan.

## 5. Rekomendasi Perbaikan

- Melakukan pengujian beban untuk mengetahui kemampuan sistem saat akses serentak.
- Melakukan pengujian pengiriman ulang ketika jaringan terputus.
- Menguji validasi QR dan lokasi pada berbagai kondisi jaringan dan lingkungan.
- Memastikan pemeriksaan hak akses dilakukan di sisi server.
- Menguji proses sinkronisasi data dengan SIAKAD.
- Memastikan proses antrean dapat dipulihkan ketika terjadi kegagalan.

## 6. Kesimpulan Evaluasi

Hasil evaluasi ATAM menunjukkan bahwa rancangan arsitektur yang dipilih telah memiliki pendekatan untuk menangani kebutuhan kinerja, keandalan, keamanan, dan pemeliharaan sistem.

Namun, masih terdapat risiko pada kapasitas database, kestabilan jaringan, akurasi GPS, serta integrasi SIAKAD. Oleh karena itu, diperlukan pengujian lebih lanjut untuk memastikan bahwa keputusan arsitektur dapat memenuhi target kualitas yang telah ditentukan.

**Catatan:** Hasil evaluasi ini merupakan analisis desain, bukan hasil pengujian implementasi.
