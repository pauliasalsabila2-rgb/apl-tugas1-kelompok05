# BAB V

<!-- Penanggung jawab: [Andi Syawalia] -->

# Evaluasi arsitektur

## 5.1 Evaluasi arsitektur (ATAM/SAAM)

| Aspek | Isian |
|---|---|
| Metode dan alasan | ATAM yang disederhanakan, karena kinerja, keamanan, dan keandalan saling memengaruhi |
| Ruang lingkup | Layanan presensi, skenario QA-01 s.d. QA-04 |
| Peserta / tanggal | [isi nama anggota dan tanggal evaluasi] |
| Artefak desain | BAB II, BAB III, Gambar 4.1–4.15, ADR-001 s.d. ADR-004 |

### Analisis skenario

| Skenario | Pendekatan | Sensitivitas / trade-off | Risiko / non-risiko |
|---|---|---|---|
| QA-01 | Dua instance, cache, antrean | Kecepatan vs kesegaran data dan biaya kapasitas | Risiko: basis data menjadi hambatan |
| QA-02 | Antrean lokal dan ID permintaan unik | Ketahanan vs kerumitan client | Risiko: data lokal terhapus sebelum terkirim |
| QA-03 | QR dinamis, geofencing, RBAC, audit | Keamanan vs kemudahan presensi | Risiko: lokasi palsu dan QR diteruskan secara langsung |
| QA-04 | Pola Strategy pada aturan | Fleksibilitas vs jumlah kelas | Non-risiko bersyarat: aturan berubah lokal selama antarmuka tetap |

### Bukti dan hasil per skenario

| ID | Target | Metode & bukti | Hasil / status | Tindak lanjut |
|---|---|---|---|---|
| QA-01 | 95% respons < 2 detik; error < 1% | Uji beban 3.000 permintaan | Belum diuji | Buat prototipe dan ukur |
| QA-02 | Terkirim ≤ 1 menit; 0 hilang dan ganda | Uji putus koneksi | Belum diuji | Uji di web dan mobile |
| QA-03 | Kasus curang ditolak atau ditandai | Uji QR lama dan lokasi di luar radius | Belum diuji | Uji akurasi GPS di gedung |
| QA-04 | 1 modul; ≤ 1 hari kerja | Simulasi aturan baru | Belum diuji | Catat modul yang berubah |

**Keterbatasan evaluasi dan mitigasi risiko:** evaluasi ini berupa tinjauan rancangan oleh kelompok, tanpa prototipe dan tanpa lokakarya stakeholder. Mitigasi yang direncanakan adalah uji beban basis data, verifikasi dosen untuk presensi yang meragukan, serta cadangan basis data.

# Keputusan dan pelacakan

## 5.2 Architecture Decision Record (ADR)

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-001: Modular monolith berlapis dengan adapter SIAKAD |
| Status dan tanggal | Diusulkan, [isi tanggal] |
| Konteks | CON-01, CON-03, CON-04, QA-04 |
| Alternatif | Microservices; akses tabel langsung |
| Keputusan | Satu aplikasi berlapis, adapter SIAKAD, dan Strategy untuk aturan |
| Rasional | Sesuai waktu dan infrastruktur yang tersedia |
| Konsekuensi | Mudah dioperasikan, tetapi seluruh modul dirilis bersamaan |
| Rujukan | BAB III iterasi 1; Gambar 4.11, 4.13, 4.14 |

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-002: RBAC dan jejak audit |
| Status dan tanggal | Diusulkan, [isi tanggal] |
| Konteks | CRN-01, CRN-02, CON-06 |
| Alternatif | Tanpa pembatasan peran; pemeriksaan hanya di client |
| Keputusan | Peran dan kepemilikan data diperiksa di server; setiap koreksi dicatat |
| Rasional | Data kehadiran menentukan kelayakan UAS |
| Konsekuensi | Akses lebih aman, tetapi pengujian dan penyimpanan bertambah |
| Rujukan | BAB III iterasi 2; Gambar 4.5 |

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-003: QR dinamis, geofencing, dan pengiriman idempotent |
| Status dan tanggal | Diusulkan, [isi tanggal] |
| Konteks | QA-02, QA-03, CRN-03 |
| Alternatif | QR statis; pengguna mengulang presensi secara manual |
| Keputusan | QR berlaku 5 detik, lokasi diperiksa, dan setiap permintaan memiliki ID unik |
| Rasional | Mengurangi kecurangan dan data ganda saat jaringan terganggu |
| Konsekuensi | Sebagian presensi tertunda perlu verifikasi dosen |
| Rujukan | BAB III iterasi 2; Gambar 4.7–4.9 |

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-004: Replika aplikasi, cache, dan antrean |
| Status dan tanggal | Diusulkan, [isi tanggal] |
| Konteks | QA-01, CON-04, CON-05 |
| Alternatif | Memperbesar satu server; memproses semua secara sinkron |
| Keputusan | Dua instance dengan load balancer, cache, dan antrean untuk notifikasi serta rekap |
| Rasional | Membagi beban tanpa server fisik baru |
| Konsekuensi | Operasional lebih rumit dan rekap dapat tertunda |
| Rujukan | BAB III iterasi 3; Gambar 4.10, 4.12 |

## 5.3 Pelacakan driver ke keputusan

| Driver | Iterasi | Keputusan / ADR | Diagram | Evaluasi / status |
|---|---|---|---|---|
| QA-01 | 3 | ADR-004 | 3.3, 4.10 | Belum diuji |
| QA-02 | 2 | ADR-003 | 3.2, 4.8, 4.9 | Belum diuji |
| QA-03 | 2 | ADR-003 | 3.2, 4.7 | Belum diuji |
| QA-04 | 3 | ADR-001 | 4.13 | Belum diuji |
| UC-01 | 2 | ADR-003 | 4.3, 4.5 | Ditangani secara desain |
| UC-02 | 1, 2 | ADR-001, ADR-003 | 4.3, 4.7 | Ditangani secara desain |
| UC-03 | 2 | ADR-003 | 4.8, 4.9 | Ditangani secara desain |
| UC-04 | 2 | ADR-002 | 4.4, 4.9 | Ditangani secara desain |
| UC-05 | 1, 3 | ADR-001, ADR-004 | 4.3, 4.5 | Ditangani secara desain |
| CON-01 | 1 | ADR-001 | 4.1, 4.14 | Uji integrasi belum dilakukan |
| CON-02 | 1 | ADR-001 | 3.1, 4.2 | Ditangani secara desain |
| CON-03 | 1 | ADR-001 | 4.11 | Jadwal perlu dipantau |
| CON-04 | 1, 3 | ADR-001, ADR-004 | 4.10 | Kapasitas perlu diverifikasi |
| CON-05 | 3 | ADR-004 | 4.10 | Sebagian |
| CON-06 | 2 | ADR-002 | 4.9 | Ditangani secara desain |
| CRN-01 | 2 | ADR-002 | 4.5 | Belum diuji |
| CRN-02 | 2 | ADR-002 | 4.4, 4.5 | Belum diuji |
| CRN-03 | 2 | ADR-003 | 4.8 | Belum diuji |
| CRN-04 | 2 | ADR-003 | 4.8 | Masa simpan belum ditetapkan |
