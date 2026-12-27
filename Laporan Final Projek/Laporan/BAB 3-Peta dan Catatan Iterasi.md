# BAB III / LANGKAH 2–7 ADD

<!-- Penanggung jawab: [Deananda Hi.Muh Arfah] -->

# Peta dan catatan iterasi

## 3.1 Peta iterasi

| Iterasi | Tujuan | Driver | Elemen | Materi / keluaran |
|---|---|---|---|---|
| 1 | Membentuk struktur dasar dan integrasi | UC-02, UC-05, CON-01 s.d. CON-04 | Seluruh sistem | Gambar 3.1, ADR-001 |
| 2 | Menjamin presensi aman dan tahan gangguan | QA-02, QA-03, UC-01 s.d. UC-04, CRN-01 s.d. CRN-04, CON-05, CON-06 | Presensi, koreksi, sinkronisasi | Gambar 3.2, ADR-002, ADR-003 |
| 3 | Menangani beban puncak dan perubahan aturan | QA-01, QA-04 | Deployment dan modul aturan | Gambar 3.3, ADR-004 |

## 3.2 Catatan iterasi 1

Tanggal: [isi] | Rujukan hasil iterasi sebelumnya: BAB II

### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Menentukan struktur utama layanan dan cara terhubung ke SIAKAD. |
| ID driver dan alasan pemilihan | CON-01 s.d. CON-04 membatasi struktur; UC-02 dan UC-05 adalah alur data utama. |

### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Layanan presensi | Belum dibagi menjadi modul. |
| Integrasi SIAKAD | Harus memakai PostgreSQL yang sudah ada. |

### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| CON-03 | Modular monolith berlapis | Sederhana dan cepat dibangun | Batas modul harus dijaga | Dipilih |
| CON-03 | Microservices | Skala per layanan | Operasional rumit | Tidak |
| CON-01 | Adapter ke SIAKAD | Perubahan skema terisolasi | Perlu pemetaan data | Dipilih |
| CON-01 | Akses tabel langsung | Cepat di awal | Ketergantungan tinggi | Tidak |

Modular monolith dan adapter dipilih karena waktu terbatas dan basis data SIAKAD sudah ada. Asumsinya, kampus mengizinkan skema terpisah. Konsekuensinya, seluruh modul dirilis bersamaan.

### Langkah 5. Instans elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| Web / Mobile Client | Antarmuka pengguna | HTTPS/REST |
| API Presensi | Menerima dan memeriksa permintaan | POST /sesi/{id}/presensi |
| Modul Aplikasi dan Domain | Menjalankan aturan bisnis | Antarmuka antarmodul |
| SIAKAD Adapter | Membaca data mahasiswa, kelas, dan jadwal | getPesertaKelas() |

### Langkah 6. Sketsa view dan keputusan desain

### Sketsa hasil iterasi

![Gambar 3.1. Struktur Dasar Layanan Presensi](../Diagram/iterasi.1.drawio.png)

Gambar 3.1. Struktur dasar layanan presensi • CON-01 s.d. CON-04 • Pembagian elemen utama dan integrasi SIAKAD.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Modular monolith berlapis dan adapter SIAKAD | CON-01, CON-03, CON-04 | Sesuai waktu dan infrastruktur | ADR-001 |

### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| CON-01, CON-03, CON-04 | Selesai secara desain | Struktur sesuai kendala | Uji kontrak dengan SIAKAD |
| CON-02 | Selesai secara desain | API melayani web dan mobile | Uji kedua klien |
| UC-02, UC-05 | Sebagian | Alur data sudah ada | Dirinci pada iterasi 2 |

Iterasi 1 menghasilkan struktur dasar. Iterasi 2 berfokus pada keamanan presensi dan gangguan jaringan.

## 3.2 Catatan iterasi 2

Tanggal: [isi] | Rujukan hasil iterasi sebelumnya: Iterasi 1

### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Mencegah presensi ganda dan kecurangan serta menjaga data saat jaringan terputus. |
| ID driver dan alasan pemilihan | QA-02 dan QA-03 bernilai (H,H) dan memengaruhi kelayakan UAS. |

### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Modul presensi | Belum memiliki validasi QR dan lokasi. |
| Modul koreksi | Belum memiliki alur persetujuan dan audit. |
| Client | Belum dapat menyimpan presensi tertunda. |

### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| QA-03 | QR dinamis dan geofencing | Mempersulit titip absen | GPS dalam gedung kurang akurat | Dipilih |
| QA-03 | QR statis | Mudah dibuat | Mudah dibagikan | Tidak |
| QA-02 | Antrean lokal dengan ID permintaan unik | Data aman dikirim ulang | Client lebih kompleks | Dipilih |
| QA-02 | Pengguna mengulang manual | Sederhana | Data dapat hilang | Tidak |
| CRN-01 | RBAC dan pemeriksaan kepemilikan | Akses lebih ketat | Pengujian bertambah | Dipilih |

Presensi tertunda yang tiba setelah QR kedaluwarsa menunggu verifikasi dosen karena waktu di perangkat dapat dimanipulasi. Lokasi di luar radius ditandai untuk diperiksa.

### Langkah 5. Instans elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| QR Service | Membuat dan memeriksa token QR | buatToken(), verifikasiToken() |
| Presensi Service | Memvalidasi dan menyimpan dalam satu transaksi | catatPresensi() |
| Sync Manager | Menyimpan dan mengirim ulang data | kirimTertunda() |
| Koreksi Service | Mengajukan dan memutuskan koreksi | ajukan(), putuskan() |
| Auth dan Audit | Memeriksa peran dan mencatat perubahan | otorisasi(), catat() |

### Langkah 6. Sketsa view dan keputusan desain

### Sketsa hasil iterasi

![Gambar 3.2. Komponen Presensi, Koreksi, dan Sinkronisasi](../Diagram/iterasi.2.drawio.png)

Gambar 3.2. Komponen presensi, koreksi, dan sinkronisasi • QA-02, QA-03 • Alur validasi, penyimpanan, dan audit.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| RBAC dan audit pada API dan layanan | CRN-01, CRN-02, CON-06 | Koreksi hanya oleh pihak berwenang | ADR-002 |
| QR dinamis, geofencing, dan idempotency | QA-02, QA-03, CRN-03 | Satu mahasiswa hanya satu presensi per sesi | ADR-003 |

### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| QA-02 | Selesai secara desain | Ada antrean lokal dan kirim ulang | Uji putus koneksi |
| QA-03 | Sebagian | Validasi berlapis tersedia | Lokasi palsu masih mungkin |
| UC-01 s.d. UC-04, CON-06 | Selesai secara desain | Layanan dan alur tersedia | Uji alur koreksi |
| CRN-01 s.d. CRN-04 | Selesai secara desain | Akses, audit, dan privasi ditangani | Tetapkan masa simpan data lokasi |
| CON-05 | Sebagian | Ada log dan kirim ulang | Dilanjutkan pada iterasi 3 |

Iterasi 2 melengkapi keamanan dan sinkronisasi. Iterasi 3 berfokus pada beban puncak dan perubahan aturan.

## 3.2 Catatan iterasi 3

Tanggal: [isi] | Rujukan hasil iterasi sebelumnya: Iterasi 2

### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Melayani beban puncak dan memudahkan perubahan aturan. |
| ID driver dan alasan pemilihan | QA-01 dikeluhkan pengguna; QA-04 diperlukan saat kebijakan berubah. |

### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Deployment aplikasi | Satu instance berisiko menjadi hambatan. |
| Notifikasi dan rekap | Dapat diproses terpisah dari pencatatan. |
| Aturan presensi | Perlu dipisahkan dari alur utama. |

### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| QA-01 | Load balancer, replika, dan cache | Beban terbagi | Konfigurasi bertambah | Dipilih |
| QA-01 | Memperbesar satu server | Sederhana | Kapasitas terbatas | Tidak |
| QA-01 | Antrean notifikasi dan rekap | Pencatatan tidak menunggu | Pembaruan tertunda | Dipilih |
| QA-04 | Pola Strategy untuk aturan | Perubahan terisolasi | Kelas bertambah | Dipilih |

Replika, cache, dan antrean dipilih untuk membagi beban tanpa server fisik baru. Asumsinya, kapasitas infrastruktur yang ada mencukupi. Konsekuensinya, operasional bertambah rumit.

### Langkah 5. Instans elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| Load Balancer | Membagi permintaan | Health check |
| Instance Aplikasi | Memproses permintaan tanpa sesi lokal | REST API |
| Cache | Menyimpan data sesi dan jadwal | get(), set() |
| Message Queue dan Worker | Mengirim notifikasi dan memperbarui rekap | publish(), consume() |
| Attendance Rule | Menentukan status hadir atau terlambat | evaluasi() |

### Langkah 6. Sketsa view dan keputusan desain

### Sketsa hasil iterasi

![Gambar 3.3. Rancangan untuk Beban Puncak](../Diagram/iterasi.3.drawio.png)

Gambar 3.3. Rancangan untuk beban puncak • QA-01 • Replika aplikasi, cache, dan antrean.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Replika aplikasi, cache, dan antrean | QA-01, CON-04 | Kapasitas infrastruktur cukup | ADR-004 |
| Pola Strategy pada modul aturan | QA-04 | Perubahan hanya pada modul aturan | ADR-001 |

### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| QA-01 | Selesai secara desain | Beban aplikasi terbagi | Basis data bisa menjadi hambatan; uji beban |
| QA-04 | Selesai secara desain | Aturan terpisah | Simulasikan aturan baru |
| CON-05 | Sebagian | Health check melewati instance gagal | Basis data dan load balancer belum punya cadangan |

Driver utama sudah memiliki keputusan desain. Status ini belum membuktikan target terukur tercapai; pembuktiannya direncanakan pada BAB V.

