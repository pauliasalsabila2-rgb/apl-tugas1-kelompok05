# Analisis Skenario Quality Attributes (QA)

Dokumen ini merupakan artefak pendukung untuk **BAB V — Evaluasi Arsitektur (ATAM/SAAM)** pada proyek Layanan Presensi Kuliah. Dokumen ini memetakan skenario atribut kualitas (QA-01 sampai QA-04) terhadap keputusan arsitektur (ADR-001 sampai ADR-004) dan hasil wawancara pengguna (R1–R5).

## 1. Ringkasan Skenario QA

| ID | Atribut Kualitas | Sumber Skenario | ADR Terkait | Ringkasan Strategi |
|---|---|---|---|---|
| QA-01 | Performa / Skalabilitas | R1 dan R4 | ADR-004 | Dua instance aplikasi, load balancer, cache, dan antrean asinkron. |
| QA-02 | Keandalan / Ketahanan | R5 | ADR-003 | ID permintaan unik untuk mencegah data presensi ganda dan mekanisme verifikasi ketika jaringan terganggu. |
| QA-03 | Keamanan / Anti-kecurangan | Kebutuhan keamanan sistem | ADR-002 dan ADR-003 | Pembatasan hak akses, QR dinamis, dan geofencing. |
| QA-04 | Kemudahan Modifikasi | Kebutuhan perubahan aturan presensi | ADR-001 | Pemisahan aturan presensi menggunakan pola Strategy dan pemisahan akses sistem melalui Adapter. |

## 2. Rincian Analisis per Skenario

### QA-01: Performa Saat Beban Puncak Awal Jam Kuliah

- **Sumber:** Mahasiswa Semester 5 (R1) dan Mahasiswa Baru (R4) menyampaikan bahwa sistem mengalami perlambatan ketika banyak mahasiswa mengakses presensi pada awal perkuliahan.
- **Stimulus:** Terjadi peningkatan permintaan presensi secara bersamaan ketika sesi perkuliahan dimulai.
- **Artefak:** Aplikasi presensi, load balancer, cache, dan worker antrean.
- **Lingkungan:** Jam sibuk perkuliahan dengan keterbatasan infrastruktur dan tanpa penambahan server fisik baru.
- **Respons Arsitektur:**
  - Menjalankan dua instance aplikasi di belakang load balancer untuk membagi permintaan pengguna (ADR-004).
  - Memanfaatkan cache untuk mengurangi pembacaan data berulang.
  - Menggunakan antrean asinkron untuk memproses notifikasi dan rekap agar proses pencatatan presensi tidak terhambat.
- **Catatan Risiko:**
  - Pembaruan rekap dapat mengalami keterlambatan karena proses asinkron.
  - Load balancer dan basis data masih berpotensi menjadi titik kegagalan tunggal apabila tidak memiliki mekanisme cadangan.
  - Kemampuan dua instance aplikasi tetap bergantung pada kapasitas infrastruktur yang tersedia.

### QA-02: Ketahanan Terhadap Gangguan Jaringan

- **Sumber:** Dosen (R5) menyampaikan bahwa proses pembukaan sesi dan presensi mahasiswa dapat terhambat ketika jaringan di lingkungan perkuliahan tidak stabil.
- **Stimulus:** Koneksi internet perangkat mahasiswa terputus atau mengalami timeout ketika mengirimkan data presensi.
- **Artefak:** Aplikasi presensi dan layanan pencatatan presensi pada server.
- **Lingkungan:** Kondisi jaringan internet yang tidak stabil di lingkungan perkuliahan.
- **Respons Arsitektur:**
  - Setiap permintaan presensi menggunakan ID unik (idempotency key) agar pengiriman ulang tidak menghasilkan data presensi ganda (ADR-003).
  - Presensi yang terlambat diterima setelah QR kedaluwarsa dapat diberikan status menunggu verifikasi dosen sesuai rancangan.
  - Sistem perlu mencatat status permintaan agar proses pemeriksaan dapat dilakukan ketika koneksi kembali normal.
- **Catatan Risiko:**
  - Dosen perlu melakukan pemeriksaan terhadap presensi yang berstatus menunggu verifikasi.
  - Mekanisme pengiriman ulang harus memastikan data tidak tercatat lebih dari satu kali.

### QA-03: Keamanan dan Pencegahan Kecurangan Presensi

- **Sumber:** Kebutuhan keamanan dan pencegahan kecurangan dalam proses presensi.
- **Stimulus:** Pengguna mencoba melakukan presensi tanpa memenuhi ketentuan, seperti menggunakan QR yang sudah kedaluwarsa, berada di luar lokasi perkuliahan, atau mengakses fitur yang bukan haknya.
- **Artefak:** Modul autentikasi, pengaturan hak akses, validasi QR, dan geofencing.
- **Lingkungan:** Proses presensi mahasiswa selama kegiatan perkuliahan berlangsung.
- **Respons Arsitektur:**
  - Hak akses dibatasi berdasarkan peran pengguna, seperti mahasiswa, dosen, dan admin (ADR-002).
  - QR menggunakan kode dinamis dengan masa berlaku 5 detik (ADR-003).
  - Lokasi perangkat diperiksa berdasarkan radius 15 meter dari lokasi perkuliahan (ADR-003).
  - Setiap perubahan data presensi dicatat agar aktivitas pengguna dapat ditelusuri (ADR-002).
- **Catatan Risiko:**
  - Akurasi GPS di dalam gedung dapat menurun.
  - Penggunaan lokasi palsu masih berpotensi terjadi apabila tidak tersedia pemeriksaan tambahan.
  - QR dinamis tidak sepenuhnya menghilangkan kemungkinan penyalahgunaan apabila mekanisme validasi lainnya lemah.

### QA-04: Kemudahan Modifikasi Aturan Presensi

- **Sumber:** Kebutuhan pemeliharaan sistem dan kemungkinan perubahan kebijakan presensi di tingkat kampus atau program studi.
- **Stimulus:** Terjadi perubahan aturan presensi, seperti ketentuan kehadiran, proses verifikasi, atau mekanisme pencatatan.
- **Artefak:** Modul aturan presensi, layanan aplikasi, dan lapisan integrasi dengan platform akademik yang digunakan.
- **Lingkungan:** Pengembangan dan pemeliharaan sistem dengan keterbatasan waktu dan sumber daya.
- **Respons Arsitektur:**
  - Aturan presensi dipisahkan menggunakan pola Strategy sehingga perubahan aturan dapat dilakukan pada bagian terkait tanpa mengubah seluruh logika aplikasi (ADR-001).
  - Akses ke sistem eksternal dipisahkan melalui lapisan Adapter agar perubahan mekanisme integrasi tidak langsung memengaruhi logika utama aplikasi (ADR-001).
  - Struktur modular monolith digunakan agar komponen aplikasi memiliki tanggung jawab yang lebih terorganisasi.
- **Catatan Risiko:**
  - Seluruh modul dalam pendekatan modular monolith tetap dikelola dan dirilis sebagai satu aplikasi.
  - Perubahan pada bagian integrasi tetap memerlukan pengujian agar tidak mengganggu komunikasi dengan platform yang digunakan.
  - Kemudahan perubahan bergantung pada penerapan pemisahan modul secara konsisten.

## 3. Ringkasan Temuan Evaluasi

Berdasarkan analisis skenario QA-01 sampai QA-04, terdapat beberapa hal yang perlu diperhatikan dalam rancangan Layanan Presensi Kuliah:

1. **Performa:** Penggunaan load balancer, cache, dan antrean dapat membantu menangani peningkatan permintaan presensi pada awal perkuliahan. Namun, kapasitas infrastruktur tetap perlu diperhitungkan.
2. **Keandalan:** Penggunaan ID permintaan unik dapat membantu mencegah pencatatan presensi ganda ketika terjadi pengiriman ulang akibat gangguan jaringan.
3. **Keamanan:** Pembatasan hak akses, QR dinamis, geofencing, dan pencatatan aktivitas dapat membantu mengurangi risiko penyalahgunaan presensi.
4. **Kemudahan Modifikasi:** Pola Strategy dan Adapter membantu memisahkan aturan presensi serta akses ke sistem eksternal sehingga perubahan lebih mudah dikelola.

## 4. Kesimpulan

Analisis skenario Quality Attributes menunjukkan bahwa rancangan Layanan Presensi Kuliah telah mempertimbangkan aspek performa, keandalan, keamanan, dan kemudahan modifikasi melalui keputusan arsitektur yang telah ditetapkan dalam ADR-001 sampai ADR-004.

Meskipun demikian, setiap strategi masih memiliki risiko yang perlu diperhatikan. Hasil analisis ini merupakan evaluasi terhadap rancangan arsitektur dan belum menjadi bukti bahwa seluruh atribut kualitas telah berhasil dipenuhi melalui pengujian aktual.
