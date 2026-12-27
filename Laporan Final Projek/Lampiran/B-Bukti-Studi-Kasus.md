# B. BUKTI STUDI KASUS

## Sistem Layanan Presensi Kuliah LMS KALAM

## 1. Pendahuluan

Dokumen ini berisi bukti studi kasus yang diperoleh melalui kegiatan wawancara.

Studi kasus ini dilakukan untuk mengetahui kondisi layanan presensi kuliah, pengalaman pengguna, kendala yang terjadi, serta kebutuhan terhadap pengembangan sistem presensi.

Data yang digunakan berasal dari lima ringkasan wawancara dengan mahasiswa, staf administrasi biro akademik, dan dosen, serta dokumentasi screenshot halaman presensi LMS KALAM.

Hasil studi kasus digunakan sebagai dasar dalam mengidentifikasi kebutuhan sistem dan menjadi bahan pertimbangan dalam menentukan keputusan arsitektur perangkat lunak.

---

## 2. Daftar Narasumber

Wawancara dilakukan terhadap lima narasumber yang memiliki peran berbeda dalam penggunaan maupun pengelolaan layanan presensi kuliah.

| Kode | Narasumber | Tanggal Wawancara | Pewawancara |
|---|---|---|---|
| R1 | Mahasiswa Aktif Semester 5 | 23-10-2026 | Putri Aulia Salsabila |
| R2 | Staf Administrasi Biro Akademik | 23-10-2026 | Annajhma Rasyid Sulaiman |
| R3 | Mahasiswa Semester 3 | 25-10-2026 | Putri Aulia Salsabila |
| R4 | Mahasiswa Baru | 26-10-2026 | Annajhma Rasyid Sulaiman |
| R5 | Dosen | 23-10-2026 | Putri Aulia Salsabila |

---

## 3. Hasil Wawancara

### 3.1 Wawancara R1 – Mahasiswa Aktif Semester 5

**Tanggal:** 23 Oktober 2026

**Layanan yang dibahas:** Presensi kuliah (absen mahasiswa).

Berdasarkan hasil wawancara, mahasiswa sering mengalami perlambatan loading ketika banyak mahasiswa mengakses sistem secara bersamaan pada menit-menit awal perkuliahan.

Mahasiswa juga mengharapkan adanya notifikasi instan dan riwayat kehadiran yang langsung diperbarui agar status kehadiran lebih mudah dipantau.

**Temuan:**
- QA-01: Presensi harus tetap cepat saat terjadi akses serentak.
- UC-05: Mahasiswa perlu melihat status dan riwayat kehadiran.

### 3.2 Wawancara R2 – Staf Administrasi Biro Akademik

**Tanggal:** 23 Oktober 2026

**Layanan yang dibahas:** Rekapitulasi kehadiran dan syarat ujian.

Berdasarkan hasil wawancara, data presensi memiliki peran penting dalam menentukan kelayakan mahasiswa untuk mengikuti Ujian Akhir Semester (UAS), karena persentase kehadiran menjadi salah satu persyaratan administratif.

Selain itu, diperlukan integritas basis data yang kuat agar data rekapitulasi tidak mengalami duplikasi atau kehilangan data saat penutupan nilai.

**Temuan:**
- UC-05: Rekap kehadiran digunakan untuk menentukan kelayakan UAS.
- CON-01 dan CRN-02: Data harus konsisten dengan SIAKAD dan dapat ditelusuri.

### 3.3 Wawancara R3 – Mahasiswa Semester 3

**Tanggal:** 25 Oktober 2026

**Layanan yang dibahas:** Rekap kehadiran.

Berdasarkan hasil wawancara, mahasiswa biasanya memeriksa persentase kehadiran pada pertengahan dan akhir semester untuk memastikan batas minimal kehadiran sebesar 75% terpenuhi.

Kendala yang ditemukan adalah adanya kemungkinan perbedaan antara status presensi di kelas dengan data pada rekapitulasi sehingga mahasiswa perlu melakukan verifikasi ulang kepada dosen.

**Temuan:**
- UC-05: Rekap kehadiran harus sesuai dengan data presensi.
- UC-04: Ketidaksesuaian data memerlukan alur koreksi.

### 3.4 Wawancara R4 – Mahasiswa Baru

**Tanggal:** 26 Oktober 2026

**Layanan yang dibahas:** Presensi kuliah (absen mahasiswa).

Berdasarkan hasil wawancara, mahasiswa baru sering mengalami lagging pada menit-menit awal perkuliahan karena banyak mahasiswa membuka sistem secara bersamaan.

Dari sisi penggunaan, tampilan dan navigasi presensi melalui ponsel dinilai cukup sederhana. Namun, akan lebih membantu apabila tersedia indikator status yang diperbarui secara otomatis.

**Temuan:**
- QA-01: Sistem membutuhkan waktu respons yang cepat pada jam puncak.
- UC-02: Mahasiswa membutuhkan konfirmasi status setelah melakukan presensi.

### 3.5 Wawancara R5 – Dosen

**Tanggal:** 23 Oktober 2026

**Layanan yang dibahas:** Pembukaan sesi dan koreksi presensi.

Berdasarkan hasil wawancara, pembukaan sesi presensi dilakukan melalui portal utama, tetapi terkadang mengalami hambatan ketika jaringan di gedung perkuliahan tidak stabil.

Selain itu, apabila mahasiswa hadir tetapi mengalami kendala jaringan saat melakukan presensi, dosen dapat mengubah status kehadiran melalui koreksi manual.

**Temuan:**
- QA-02 dan UC-01: Sistem harus mampu menghadapi kondisi jaringan yang tidak stabil.
- UC-04, CRN-01, dan CRN-02: Koreksi presensi harus dibatasi kepada pihak berwenang dan setiap perubahan harus tercatat.

---

## 4. Dokumentasi Screenshot LMS KALAM

Dokumentasi screenshot digunakan sebagai bukti visual untuk memperlihatkan tampilan layanan presensi yang tersedia pada LMS KALAM Universitas Muslim Indonesia.

Screenshot memperlihatkan halaman **Kehadiran C3** pada menu **Daftar Hadir**.

Pada halaman tersebut terdapat tabel yang menampilkan informasi tanggal perkuliahan, deskripsi sesi, status kehadiran, poin, dan keterangan.

### 4.1 Informasi yang Terlihat pada Screenshot

Berdasarkan dokumentasi yang diperoleh, terdapat beberapa informasi sebagai berikut:

| No. | Informasi | Keterangan |
|---|---|---|
| 1 | Nama sistem | LMS KALAM UMI |
| 2 | Halaman | Kehadiran C3 |
| 3 | Menu | Daftar Hadir |
| 4 | Deskripsi aktivitas | Regular class session |
| 5 | Jadwal perkuliahan | 3, 10, 17, dan 24 Desember 2026 |
| 6 | Status kehadiran | Hadir pada pertemuan 3 Desember |
| 7 | Poin | 2/2 pada pertemuan 3 Desember |
| 8 | Keterangan | Self-recorded |

---

## 5. Analisis Hasil Studi Kasus

Berdasarkan hasil wawancara dan dokumentasi screenshot, ditemukan beberapa permasalahan serta kebutuhan yang perlu diperhatikan dalam perancangan Sistem Layanan Presensi Kuliah LMS KALAM.

| No. | Permasalahan yang Ditemukan | Kebutuhan Sistem | Kode Terkait |
|---|---|---|---|
| 1 | Sistem mengalami perlambatan ketika banyak mahasiswa mengakses secara bersamaan. | Sistem mampu menangani akses pada jam sibuk. | QA-01 |
| 2 | Jaringan tidak stabil dapat menghambat proses presensi. | Sistem mampu menangani gangguan jaringan. | QA-02, UC-01 |
| 3 | Mahasiswa membutuhkan informasi status kehadiran. | Sistem menyediakan konfirmasi dan riwayat presensi. | UC-02, UC-05 |
| 4 | Rekap kehadiran dapat berbeda dengan status presensi di kelas. | Sistem menyediakan mekanisme verifikasi dan koreksi. | UC-04, UC-05 |
| 5 | Data kehadiran menjadi syarat administratif UAS. | Data presensi harus konsisten dan dapat dipertanggungjawabkan. | CON-01, CRN-02 |
| 6 | Koreksi presensi dilakukan secara manual oleh dosen. | Hak akses koreksi dibatasi dan perubahan dicatat. | CRN-01, CRN-02 |

---

## 6. Keterkaitan Hasil Studi Kasus dengan Keputusan Arsitektur

Hasil wawancara dan dokumentasi sistem digunakan untuk mengidentifikasi permasalahan serta kebutuhan layanan presensi. Temuan tersebut kemudian menjadi salah satu bahan pertimbangan kelompok dalam menentukan solusi arsitektur yang didokumentasikan melalui Architecture Decision Record (ADR).

Keputusan arsitektur yang dipilih merupakan hasil analisis dan pertimbangan terhadap kebutuhan serta batasan sistem.

Keterkaitan hasil studi kasus dengan keputusan arsitektur dijelaskan sebagai berikut.

| ADR | Keputusan Arsitektur | Keterkaitan dengan Hasil Studi Kasus |
|---|---|---|
| ADR-001 | Modular Monolith Berlapis dengan Adapter SIAKAD | Menjadi solusi arsitektur untuk mendukung integrasi data dengan SIAKAD serta memisahkan aturan presensi agar lebih mudah dikelola. |
| ADR-002 | RBAC dan Jejak Audit | Menjadi solusi untuk membatasi hak akses koreksi presensi dan mencatat setiap perubahan data. |
| ADR-003 | QR Dinamis, Geofencing, dan Pengiriman Idempotent | Menjadi solusi yang dirancang untuk mendukung keabsahan presensi dan menangani pengiriman data ketika jaringan mengalami gangguan. |
| ADR-004 | Replika Aplikasi, Cache, dan Antrean | Menjadi solusi yang dirancang untuk mengatasi beban akses bersamaan dan meningkatkan respons sistem pada jam sibuk. |

---

## 7. Kesimpulan Studi Kasus

Berdasarkan hasil wawancara terhadap lima narasumber dan dokumentasi screenshot LMS KALAM, dapat disimpulkan bahwa layanan presensi kuliah memiliki beberapa aspek yang perlu diperhatikan, terutama performa sistem ketika terjadi akses bersamaan, kestabilan jaringan, keakuratan data kehadiran, serta keamanan dalam proses koreksi presensi.

Mahasiswa membutuhkan sistem yang responsif dan mampu menampilkan status kehadiran secara jelas. Sementara itu, dosen dan staf administrasi membutuhkan data presensi yang akurat, konsisten, serta dapat ditelusuri.

Dokumentasi screenshot juga memperlihatkan bahwa layanan LMS KALAM menyediakan halaman riwayat kehadiran yang menampilkan sesi perkuliahan, status, poin, dan keterangan presensi.

Hasil studi kasus ini menjadi dasar identifikasi kebutuhan dan bahan pertimbangan dalam penyusunan keputusan arsitektur Sistem Layanan Presensi Kuliah LMS KALAM.

**Catatan:** Dokumen ini disusun berdasarkan ringkasan wawancara dan screenshot yang tersedia. Tidak terdapat tambahan data observasi langsung, rekaman wawancara, atau pengujian performa sistem yang dilampirkan dalam dokumen ini.
