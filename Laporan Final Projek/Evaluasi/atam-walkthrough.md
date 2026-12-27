
# ATAM Walkthrough
## Layanan Presensi Kuliah – Smart Campus UMI (KALAM)

### 1. Metadata Evaluasi (ATAM)

| Aspek | Keterangan |
|---|---|
| Metode dan alasan | Walkthrough ATAM sederhana untuk mengevaluasi trade-off, sensitivitas, risiko, dan non-risiko pada keputusan arsitektur. |
| Ruang lingkup | ADR-001, ADR-002, ADR-003, ADR-004, empat skenario QA, lima ringkasan wawancara, dan Activity Diagram Presensi. |
| Peserta | Tim penyusun dan pengembang proyek. |
| Tanggal | 27-12-2026 |
| Artefak evaluasi | Dokumen ADR, ringkasan wawancara, skenario QA, dan Activity Diagram Gambar 4.8. |

### 2. Tujuan Walkthrough

Walkthrough ATAM dilakukan untuk mengetahui apakah keputusan arsitektur yang telah dipilih sesuai dengan kebutuhan kualitas sistem.

Evaluasi difokuskan pada hubungan antara keputusan arsitektur dengan empat atribut kualitas, yaitu kinerja, keandalan, keamanan, dan kemudahan pemeliharaan.

### 3. Analisis Sensitivitas, Trade-off, Risiko, dan Non-Risiko

| ID | Keputusan Arsitektur | Sensitivitas | Trade-off | Risiko | Non-Risiko |
|---|---|---|---|---|---|
| ADR-001 | Modular monolith berlapis, adapter SIAKAD, dan Strategy. | Batas modul dan pemisahan aturan presensi. | Pemeliharaan lebih mudah, tetapi kontrak antarmodul harus dijaga. | Ketergantungan antarmodul dapat meningkat jika pemisahan tidak konsisten. | Perubahan akses SIAKAD dapat diisolasi melalui adapter. |
| ADR-002 | RBAC di server dan jejak audit. | Pemeriksaan peran, kepemilikan data, dan pencatatan koreksi. | Keamanan meningkat, tetapi membutuhkan pemeriksaan dan penyimpanan tambahan. | Kesalahan pengaturan hak akses dapat memberikan akses yang tidak sesuai. | Pemeriksaan server tidak bergantung pada tampilan aplikasi. |
| ADR-003 | QR dinamis, geofencing, dan pengiriman idempotent. | Masa berlaku QR, radius lokasi, dan ID permintaan unik. | Keamanan dan keandalan meningkat, tetapi proses validasi lebih kompleks. | GPS tidak akurat dan QR kedaluwarsa ketika jaringan terganggu. | ID permintaan unik membantu mencegah pencatatan ganda jika diterapkan dengan benar. |
| ADR-004 | Dua instance aplikasi, load balancer, cache, dan antrean. | Kapasitas instance, koneksi database, dan distribusi beban. | Kinerja dapat meningkat, tetapi pengelolaan infrastruktur lebih rumit. | Database atau load balancer dapat menjadi titik kegagalan. | Proses notifikasi dan rekap tidak harus menunggu proses presensi selesai. |

### 4. Analisis Berdasarkan Skenario QA

#### QA-01: Kinerja

ADR-004 menggunakan dua instance aplikasi di belakang load balancer untuk membagi beban permintaan. Cache digunakan untuk mengurangi akses berulang, sedangkan antrean digunakan untuk memproses notifikasi dan rekap secara terpisah.

**Hasil evaluasi:** Pendekatan tersebut sesuai dengan kebutuhan kinerja yang ditemukan pada wawancara R1 dan R4. Namun, kapasitas database dan infrastruktur tetap menjadi faktor penentu pencapaian target 3.000 pengguna bersamaan dengan 95% waktu respons kurang dari 2 detik.

#### QA-02: Keandalan

ADR-003 menggunakan ID permintaan unik untuk mendukung pengiriman idempotent. Activity Diagram Gambar 4.8 memperlihatkan penyimpanan sementara ketika jaringan terputus, pengiriman setelah koneksi tersedia, pemeriksaan data yang sudah tercatat, dan verifikasi dosen.

**Hasil evaluasi:** Rancangan telah mempertimbangkan gangguan jaringan dan pencegahan pencatatan ganda. Namun, permintaan tertunda tetap perlu mengikuti aturan validasi QR dan verifikasi dosen.

#### QA-03: Keamanan

ADR-002 menggunakan RBAC dan jejak audit. ADR-003 menggunakan QR dinamis selama 5 detik dan geofencing dengan radius maksimal 15 meter.

Activity Diagram Gambar 4.8 juga menunjukkan pemeriksaan token, peserta kelas, waktu, dan lokasi.

**Hasil evaluasi:** Keputusan arsitektur mendukung perlindungan data presensi. Namun, ketidakakuratan GPS dan kemungkinan manipulasi lokasi masih menjadi risiko yang perlu diperhatikan.

#### QA-04: Kemudahan Pemeliharaan

ADR-001 menggunakan modular monolith berlapis, adapter SIAKAD, dan pola Strategy untuk memisahkan akses data dan aturan presensi.

**Hasil evaluasi:** Pendekatan tersebut mendukung perubahan aturan dan pemeliharaan aplikasi. Namun, konsistensi antarmuka dan batas tanggung jawab setiap modul harus dijaga.

### 5. Daftar Risiko dan Rencana Mitigasi

| ID | Risiko | Dampak Potensial | Rencana Mitigasi |
|---|---|---|---|
| R-01 | Database mengalami beban berlebihan. | Waktu respons meningkat dan permintaan dapat gagal. | Optimasi query dan pengelolaan koneksi database. |
| R-02 | QR kedaluwarsa ketika jaringan terganggu. | Presensi tertunda memerlukan verifikasi dosen. | Pengiriman idempotent dan pemeriksaan ulang aturan sesi presensi. |
| R-03 | GPS tidak akurat atau dimanipulasi. | Validasi lokasi dapat menghasilkan keputusan yang tidak tepat. | Pemeriksaan lokasi dan verifikasi dosen untuk kasus yang meragukan. |
| R-04 | Hak akses tidak dikonfigurasi dengan benar. | Pengguna dapat mengakses data yang bukan kewenangannya. | Pemeriksaan peran dan kepemilikan data di server. |
| R-05 | Ketergantungan antarmodul meningkat. | Perubahan satu modul dapat memengaruhi modul lainnya. | Menjaga pemisahan modul dan kontrak antarmuka. |
| R-06 | Gangguan integrasi dengan SIAKAD. | Data akademik tidak dapat diakses atau disinkronkan. | Menggunakan adapter dan mekanisme penanganan kesalahan integrasi. |

### 6. Prioritas Perhatian Hasil ATAM

Berdasarkan hasil evaluasi, terdapat tiga hal yang perlu menjadi perhatian utama:

1. **Keandalan data presensi:** Pengiriman ulang harus mencegah data ganda dan tetap mengikuti aturan validasi QR.
2. **Kinerja aplikasi:** Kapasitas database perlu diperhatikan agar pembagian beban melalui dua instance dapat memberikan hasil yang sesuai target.
3. **Keamanan presensi:** Validasi akses, token, waktu, dan lokasi harus dilakukan secara konsisten.

### 7. Kesimpulan ATAM Walkthrough

Berdasarkan walkthrough ATAM, rancangan arsitektur Layanan Presensi Kuliah telah mempertimbangkan kebutuhan kualitas sistem melalui empat keputusan ADR.

ADR-001 mendukung modularitas dan pemeliharaan. ADR-002 mendukung keamanan data melalui RBAC dan jejak audit. ADR-003 mendukung keandalan serta validasi presensi. ADR-004 mendukung pembagian beban aplikasi dan pemrosesan terpisah.

Hasil evaluasi menunjukkan adanya trade-off antara kinerja, keamanan, keandalan, dan kompleksitas pengelolaan sistem.

Risiko utama yang ditemukan meliputi beban database, gangguan jaringan, ketepatan GPS, pengaturan hak akses, dan integrasi SIAKAD.

Dengan demikian, rancangan dinilai telah memiliki pendekatan untuk menangani kebutuhan kualitas tersebut, tetapi pencapaian target masih memerlukan pembuktian melalui pengujian teknis.

### 8. Keterbatasan Evaluasi

Evaluasi ATAM dilakukan melalui walkthrough berdasarkan empat ADR, lima ringkasan wawancara, skenario QA, dan Activity Diagram Presensi Gambar 4.8.

Evaluasi belum dilakukan melalui pengujian langsung pada sistem yang berjalan. Belum tersedia hasil pengukuran beban, simulasi gangguan jaringan, maupun pengujian keamanan secara langsung.

Oleh karena itu, risiko dan trade-off yang diidentifikasi merupakan hasil analisis rancangan dan masih perlu diverifikasi pada tahap implementasi.
