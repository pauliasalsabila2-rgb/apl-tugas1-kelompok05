# ATAM Walkthrough — Layanan Presensi Kuliah (Smart Campus UMI / LMS KALAM)

## 5.1 Metadata Evaluasi (ATAM)

| Aspek | Isian |
|---|---|
| **Metode dan alasan** | ATAM Walkthrough sederhana untuk mengevaluasi keputusan arsitektur, risiko, dan trade-off berdasarkan atribut kualitas sistem. |
| **Ruang lingkup** | Evaluasi ADR-001 sampai ADR-004 dan skenario QA-01 sampai QA-04 pada layanan presensi kuliah. |
| **Peserta / tanggal** | Tim Kelompok 05. Wawancara dilakukan pada 23–26 Oktober 2026 dan evaluasi arsitektur dilakukan pada Desember 2026. |
| **Sumber evaluasi** | ADR-001 sampai ADR-004, skenario QA-01 sampai QA-04, serta ringkasan wawancara responden R1–R5. |
| **Objek evaluasi** | Rancangan layanan presensi kuliah yang digunakan dalam lingkungan LMS KALAM. |

### Analisis Skenario

| Skenario | Pendekatan Arsitektur | Sensitivitas / Trade-off | Risiko / Non-risiko |
|---|---|---|---|
| **QA-01** (Beban puncak awal kuliah) | Dua instance aplikasi di belakang load balancer, cache, dan antrean asinkron (ADR-004). | Trade-off: pembaruan rekap dapat tertunda. Sensitivitas: kapasitas aplikasi, database, dan load balancer. | Risiko: load balancer atau database dapat menjadi titik kegagalan apabila tidak memiliki mekanisme cadangan. |
| **QA-02** (Gangguan jaringan dan pengiriman ulang) | ID permintaan unik (idempotency key) dan mekanisme verifikasi presensi tertunda (ADR-003). | Trade-off: proses pengiriman dan verifikasi menjadi lebih kompleks. Sensitivitas: pengelolaan status permintaan dan sinkronisasi data. | Risiko: antrean verifikasi dosen dapat menumpuk. |
| **QA-03** (Keamanan dan pencegahan kecurangan) | Pembatasan hak akses dan pencatatan aktivitas (ADR-002), QR dinamis serta geofencing (ADR-003). | Trade-off: proses validasi bertambah. Sensitivitas: akurasi GPS dan masa berlaku QR. | Risiko: penggunaan lokasi palsu dan ketidakakuratan GPS di dalam gedung. |
| **QA-04** (Kemudahan modifikasi aturan presensi) | Arsitektur modular monolith berlapis, pola Strategy, dan Adapter (ADR-001). | Trade-off: seluruh aplikasi tetap dikelola dan dirilis bersama. Sensitivitas: pemisahan tanggung jawab dan batas antarmodul. | Risiko: perubahan satu modul dapat memengaruhi modul lain apabila pemisahan tidak diterapkan secara konsisten. |

> **Keterbatasan evaluasi dan mitigasi risiko:** Evaluasi ini dilakukan melalui walkthrough dokumen keputusan arsitektur dan hasil wawancara R1–R5. Pengujian langsung terhadap performa, keamanan, dan ketahanan sistem belum dilakukan. Mitigasi yang direncanakan meliputi pengujian beban, pemeriksaan hak akses, pencatatan aktivitas, serta pengujian pengiriman ulang data presensi.

---

## 5.2 Ringkasan Keputusan Arsitektur (ADR)

| Aspek | ADR-001 | ADR-002 | ADR-003 | ADR-004 |
|---|---|---|---|---|
| **Judul** | Modular Monolith Berlapis dengan Adapter | RBAC dan Jejak Audit | QR Dinamis, Geofencing, dan Pengiriman Idempotent | Replika Aplikasi, Cache, dan Antrean |
| **Status** | Diusulkan | Diusulkan | Diusulkan | Diusulkan |
| **Konteks** | Kebutuhan pemisahan modul dan kemudahan perubahan aturan presensi. | Kebutuhan pembatasan akses dan pencatatan perubahan data presensi. | Kebutuhan keamanan presensi dan ketahanan terhadap gangguan jaringan. | Kebutuhan menangani peningkatan akses pada awal perkuliahan. |
| **Keputusan** | Menggunakan arsitektur modular monolith berlapis dengan pola Strategy dan Adapter. | Menggunakan pembatasan akses berdasarkan peran dan pencatatan aktivitas koreksi. | Menggunakan QR dinamis 5 detik, geofencing radius 15 meter, dan ID permintaan unik. | Menggunakan dua instance aplikasi, load balancer, cache, dan antrean asinkron. |
| **Fokus Evaluasi** | Kemudahan pemeliharaan dan perubahan aturan presensi. | Keamanan dan keterlacakan data. | Keamanan dan keandalan proses presensi. | Performa dan skalabilitas sistem. |

---

## 5.3 Pelacakan Driver ke Keputusan Arsitektur

| Driver | Sumber | Keputusan / ADR | Evaluasi / Status |
|---|---|---|---|
| **QA-01** | Wawancara R1 dan R4 | ADR-004 | Strategi pembagian beban telah dirancang, tetapi perlu verifikasi melalui load testing. |
| **QA-02** | Wawancara R5 | ADR-003 | Mekanisme pengiriman ulang dan verifikasi tertunda telah dirancang, tetapi perlu pengujian gangguan jaringan. |
| **QA-03** | Kebutuhan keamanan sistem | ADR-002 dan ADR-003 | Strategi pembatasan akses, QR, dan geofencing telah dirancang, tetapi perlu pengujian keamanan. |
| **QA-04** | Kebutuhan pemeliharaan sistem | ADR-001 | Pemisahan modul dan aturan presensi telah dirancang, tetapi perlu pemeriksaan struktur implementasi. |
| **CRN-01 dan CRN-02** | Kebutuhan pembatasan akses dan pencatatan perubahan | ADR-002 | Perlu verifikasi hak akses dan audit log. |
| **CRN-03** | Kebutuhan pencegahan data ganda | ADR-003 | Perlu pengujian mekanisme idempotency saat terjadi pengiriman ulang. |

---

## 5.4 Temuan dan Rekomendasi Evaluasi

Berdasarkan walkthrough terhadap keputusan arsitektur dan skenario kualitas, diperoleh beberapa temuan berikut:

1. **Performa:** Penggunaan load balancer, cache, dan antrean asinkron dapat membantu mengurangi beban aplikasi ketika banyak mahasiswa melakukan presensi secara bersamaan. Namun, kapasitas infrastruktur perlu diuji.
2. **Keandalan:** Penggunaan ID permintaan unik dapat membantu mencegah pencatatan presensi ganda ketika terjadi pengiriman ulang akibat gangguan jaringan.
3. **Keamanan:** Penerapan RBAC, audit log, QR dinamis, dan geofencing dapat membantu mengurangi risiko akses tidak sah dan kecurangan presensi.
4. **Kemudahan Modifikasi:** Pemisahan modul dan penggunaan pola Strategy dapat membantu proses perubahan aturan presensi tanpa harus mengubah seluruh bagian aplikasi.

Rekomendasi tindak lanjut:

- Melakukan load testing untuk mengukur kemampuan sistem menangani akses bersamaan.
- Melakukan pengujian pengiriman ulang ketika jaringan terputus.
- Memeriksa pembatasan hak akses dan pencatatan aktivitas koreksi.
- Menguji validasi QR dinamis dan geofencing.
- Meninjau pemisahan modul untuk memastikan perubahan aturan presensi tidak mengganggu bagian lainnya.

---

## 5.5 Kesimpulan

Berdasarkan hasil ATAM Walkthrough, rancangan Layanan Presensi Kuliah pada lingkungan LMS KALAM telah mempertimbangkan empat atribut kualitas utama, yaitu performa, keandalan, keamanan, dan kemudahan modifikasi.

Keputusan arsitektur ADR-001 sampai ADR-004 memberikan pendekatan untuk menangani kebutuhan tersebut. Meskipun demikian, setiap keputusan masih memiliki risiko dan memerlukan verifikasi lebih lanjut.

Evaluasi ini merupakan penilaian konseptual terhadap rancangan arsitektur berdasarkan dokumen ADR dan hasil wawancara R1–R5. Hasilnya belum dapat dianggap sebagai bukti keberhasilan implementasi karena pengujian teknis secara langsung belum dilakukan.
