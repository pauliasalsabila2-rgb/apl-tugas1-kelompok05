
# Analisis Skenario QA
## Layanan Presensi Kuliah – Smart Campus UMI (KALAM)

### 1. Tujuan Evaluasi

Analisis skenario Quality Attribute (QA) dilakukan untuk menilai kesesuaian rancangan arsitektur Layanan Presensi Kuliah terhadap kebutuhan kualitas sistem. Evaluasi didasarkan pada empat keputusan Architecture Decision Record (ADR-001 sampai ADR-004), lima ringkasan wawancara, serta Activity Diagram Presensi pada Gambar 4.8.

Aspek kualitas yang dianalisis meliputi kinerja, keandalan, keamanan, dan kemudahan pemeliharaan.

Evaluasi ini merupakan analisis terhadap rancangan arsitektur dan belum menjadi bukti keberhasilan pengujian implementasi.

### 2. Daftar Skenario QA

| ID | Atribut Kualitas | Sumber Kebutuhan | Skenario | Target |
|---|---|---|---|---|
| QA-01 | Kinerja (Performance) | Wawancara R1 dan R4 | Banyak mahasiswa mengakses layanan presensi secara bersamaan pada awal perkuliahan. | 3.000 pengguna bersamaan dengan 95% waktu respons kurang dari 2 detik. |
| QA-02 | Keandalan (Reliability) | Wawancara R3 dan R5 | Mahasiswa mengalami gangguan jaringan ketika mengirimkan data presensi. | Pengiriman ulang tidak menghasilkan data presensi ganda dan data yang telah dikonfirmasi tetap konsisten. |
| QA-03 | Keamanan (Security) | Wawancara R2 dan R5 | Pengguna mencoba melakukan presensi menggunakan QR tidak valid, lokasi di luar area, atau mengakses data yang bukan haknya. | QR berlaku 5 detik, radius geofencing maksimal 15 meter, serta akses tidak sah ditolak. |
| QA-04 | Kemudahan Pemeliharaan (Maintainability) | Kebutuhan perubahan aturan presensi | Pengembang perlu mengubah aturan presensi tanpa mengubah seluruh modul sistem. | Perubahan aturan dapat dilakukan melalui pola Strategy dan pemisahan modul. |

### 3. Analisis Skenario QA

#### 3.1 QA-01: Kinerja (Performance)

**Sumber kebutuhan:** Wawancara R1 dan R4.

**Stimulus:** Banyak mahasiswa membuka layanan presensi secara bersamaan pada menit awal perkuliahan.

**Lingkungan:** Sistem digunakan pada jam perkuliahan dengan target beban 3.000 pengguna bersamaan.

**Artefak:** Aplikasi presensi, dua instance aplikasi, load balancer, cache, antrean, dan PostgreSQL SIAKAD.

**Respons yang diharapkan:** Sistem membagi permintaan melalui dua instance aplikasi. Cache digunakan untuk mengurangi akses berulang, sedangkan proses notifikasi dan rekap diproses melalui antrean.

**Ukuran respons:** 95% permintaan memperoleh waktu respons kurang dari 2 detik.

**Keputusan arsitektur:** ADR-004: Replika Aplikasi, Cache, dan Antrean.

**Analisis:** Berdasarkan wawancara R1 dan R4, mahasiswa mengalami perlambatan ketika banyak pengguna mengakses KALAM secara bersamaan. ADR-004 menawarkan pembagian beban melalui dua instance aplikasi dan load balancer. Penggunaan cache dan antrean juga membantu mengurangi pekerjaan yang harus diproses secara langsung oleh aplikasi.

Namun, kemampuan memenuhi target tetap bergantung pada kapasitas database, jaringan, dan infrastruktur yang tersedia.

#### 3.2 QA-02: Keandalan (Reliability)

**Sumber kebutuhan:** Wawancara R3 dan R5 serta Activity Diagram Presensi Gambar 4.8.

**Stimulus:** Mahasiswa mengalami gangguan jaringan ketika melakukan pengiriman data presensi.

**Lingkungan:** Kondisi jaringan tidak stabil atau terputus sementara ketika proses presensi berlangsung.

**Artefak:** Modul presensi, penyimpanan sementara pada perangkat, mekanisme pengiriman ulang, dan database.

**Respons yang diharapkan:** Berdasarkan Activity Diagram Gambar 4.8, ketika koneksi terganggu, data presensi disimpan sementara pada perangkat dan menunggu koneksi tersedia. Setelah koneksi kembali, sistem melanjutkan proses pengiriman dan melakukan pemeriksaan data yang sudah pernah tercatat.

Setiap permintaan juga menggunakan ID unik sesuai ADR-003 agar pengiriman ulang tidak menghasilkan pencatatan ganda.

**Ukuran respons:** Permintaan yang dikirim ulang tidak menghasilkan data presensi ganda. Data yang telah dikonfirmasi tetap konsisten.

**Keputusan arsitektur:** ADR-003: QR Dinamis, Geofencing, dan Pengiriman Idempotent.

**Analisis:** Wawancara R5 menunjukkan bahwa jaringan yang tidak stabil dapat menghambat proses presensi dan membutuhkan koreksi dosen. Sementara itu, wawancara R3 menunjukkan adanya ketidaksesuaian antara status kehadiran di kelas dan rekap.

Activity Diagram Gambar 4.8 memperlihatkan alur penanganan gangguan koneksi, penyimpanan sementara, pemeriksaan data, dan verifikasi dosen. Mekanisme ID permintaan unik pada ADR-003 mendukung pencegahan pencatatan ganda.

Namun, permintaan yang tertunda tetap harus mengikuti validasi sesi QR dan ketentuan verifikasi dosen apabila QR telah kedaluwarsa.

#### 3.3 QA-03: Keamanan (Security)

**Sumber kebutuhan:** Wawancara R2 dan R5 serta Activity Diagram Presensi Gambar 4.8.

**Stimulus:** Pengguna mencoba melakukan presensi dengan QR yang tidak valid, lokasi di luar radius yang ditentukan, atau mengakses data yang tidak menjadi haknya.

**Lingkungan:** Penggunaan sistem oleh mahasiswa, dosen, dan staf administrasi.

**Artefak:** Modul autentikasi, otorisasi, validasi QR, geofencing, dan pencatatan audit.

**Respons yang diharapkan:** Sistem memeriksa peran dan kepemilikan data melalui server. QR divalidasi berdasarkan masa berlaku, lokasi diperiksa berdasarkan radius yang ditentukan, dan setiap koreksi dicatat dalam jejak audit.

**Ukuran respons:**
- QR dinamis berlaku selama 5 detik.
- Radius geofencing maksimal 15 meter.
- Akses yang tidak sesuai hak pengguna ditolak.
- Aktivitas koreksi dapat ditelusuri berdasarkan pelaku, waktu, dan alasan.

**Keputusan arsitektur:** ADR-002: RBAC dan Jejak Audit serta ADR-003: QR Dinamis, Geofencing, dan Pengiriman Idempotent.

**Analisis:** Wawancara R2 menunjukkan bahwa data kehadiran memiliki kepentingan administratif karena menentukan kelayakan UAS. Wawancara R5 menunjukkan bahwa dosen melakukan koreksi manual terhadap mahasiswa yang mengalami kendala presensi.

ADR-002 memberikan pembatasan akses berdasarkan peran dan pencatatan aktivitas koreksi. ADR-003 mendukung validasi melalui QR dinamis dan geofencing.

Activity Diagram Gambar 4.8 juga memperlihatkan pemeriksaan token, peserta kelas, waktu, dan lokasi sebelum presensi diproses.

Namun, ketepatan GPS masih menjadi risiko karena lokasi perangkat dapat tidak akurat atau dimanipulasi.

#### 3.4 QA-04: Kemudahan Pemeliharaan (Maintainability)

**Sumber kebutuhan:** ADR-001 dan kebutuhan perubahan aturan presensi.

**Stimulus:** Pengembang perlu mengubah aturan presensi sesuai kebutuhan atau kebijakan akademik.

**Lingkungan:** Proses pengembangan dan pemeliharaan aplikasi.

**Artefak:** Lapisan aplikasi, adapter SIAKAD, modul presensi, dan pola Strategy.

**Respons yang diharapkan:** Sistem memisahkan aturan presensi menggunakan pola Strategy dan mengakses SIAKAD melalui adapter sehingga perubahan aturan atau integrasi dapat dilakukan tanpa mengubah keseluruhan aplikasi.

**Ukuran respons:** Perubahan aturan dapat dilakukan pada bagian terkait dan tidak menyebabkan kegagalan pada modul lain yang tidak berkaitan.

**Keputusan arsitektur:** ADR-001: Modular Monolith Berlapis dengan Adapter SIAKAD.

**Analisis:** ADR-001 menggunakan arsitektur modular monolith berlapis untuk memisahkan tanggung jawab aplikasi. Adapter digunakan untuk mengisolasi akses ke SIAKAD, sedangkan pola Strategy digunakan untuk memisahkan aturan presensi.

Pendekatan ini mendukung pemeliharaan dan perubahan kebijakan. Namun, batas tanggung jawab antarmodul harus tetap dijaga agar tidak menimbulkan ketergantungan yang berlebihan.

### 4. Kesimpulan Analisis QA

Berdasarkan empat skenario QA, lima ringkasan wawancara, dan keputusan ADR-001 sampai ADR-004, rancangan Layanan Presensi Kuliah telah mempertimbangkan kebutuhan kinerja, keandalan, keamanan, dan kemudahan pemeliharaan.

ADR-001 mendukung modularitas dan integrasi SIAKAD. ADR-002 mendukung pembatasan hak akses dan pencatatan aktivitas. ADR-003 mendukung validasi serta keandalan proses presensi. ADR-004 mendukung pembagian beban aplikasi.

Activity Diagram Presensi Gambar 4.8 memberikan gambaran alur penanganan koneksi, validasi data, dan verifikasi presensi.

Meskipun demikian, pencapaian target kualitas belum dapat dipastikan karena pengujian langsung terhadap implementasi belum dilakukan.
