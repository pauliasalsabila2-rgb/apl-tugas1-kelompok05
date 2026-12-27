# A. DOKUMENTASI ARCHITECTURE DECISION RECORD (ADR)

## Sistem Layanan Presensi Kuliah LMS KALAM

Dokumen ini berisi kumpulan keputusan arsitektur (*Architecture Decision Record/ADR*) yang digunakan dalam perancangan Sistem Layanan Presensi Kuliah LMS KALAM.

Setiap ADR mendokumentasikan konteks permasalahan, alternatif solusi, keputusan yang dipilih, alasan pemilihan, serta konsekuensi dari keputusan arsitektur tersebut.

Dokumen ini menggabungkan empat keputusan arsitektur, yaitu:

1. ADR-001: Modular Monolith Berlapis dengan Adapter SIAKAD.
2. ADR-002: RBAC dan Jejak Audit.
3. ADR-003: QR Dinamis, Geofencing, dan Pengiriman Idempotent.
4. ADR-004: Replika Aplikasi, Cache, dan Antrean.

---

# ADR-001: Modular Monolith Berlapis dengan Adapter SIAKAD

- **Status:** Diusulkan
- **Tanggal:** [isi tanggal]

## 1. Konteks

Layanan harus selesai dalam waktu terbatas (CON-03), memakai PostgreSQL SIAKAD yang sudah ada (CON-01), tanpa server fisik baru (CON-04). Aturan presensi juga harus mudah diubah (QA-04).

## 2. Alternatif

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| Modular monolith berlapis | Sederhana dan cepat dibangun | Batas modul harus dijaga |
| Microservices | Skala per layanan | Operasional rumit |
| Akses tabel SIAKAD langsung | Cepat di awal | Ketergantungan tinggi |

## 3. Keputusan

Membangun satu aplikasi berlapis, mengakses SIAKAD melalui adapter, dan memisahkan aturan presensi dengan pola Strategy.

## 4. Rasional

Sesuai dengan waktu dan infrastruktur yang tersedia.

## 5. Konsekuensi

- **Positif:** Mudah dibangun dan dioperasikan; perubahan akses SIAKAD terisolasi.
- **Negatif:** Seluruh modul dirilis bersamaan dan data perlu dipetakan.

## 6. Rujukan

BAB III iterasi 1; Gambar 4.11, 4.13, 4.14.

---

# ADR-002: RBAC dan Jejak Audit

- **Status:** Diusulkan
- **Tanggal:** [isi tanggal]

## 1. Konteks

Data kehadiran menentukan kelayakan UAS, sehingga akses harus dibatasi (CRN-01), perubahan harus dapat ditelusuri (CRN-02), dan koreksi dibatasi 7 hari (CON-06).

## 2. Alternatif

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| RBAC di server dan audit | Akses aman dan dapat ditelusuri | Pengujian dan penyimpanan bertambah |
| Tanpa pembatasan peran | Mudah dibuat | Data dapat diubah pihak tidak berwenang |
| Pemeriksaan hanya di client | Ringan bagi server | Mudah dilewati |

## 3. Keputusan

Memeriksa peran dan kepemilikan data di server, serta mencatat pelaku, waktu, dan alasan setiap koreksi.

## 4. Rasional

Melindungi keabsahan data kehadiran.

## 5. Konsekuensi

- **Positif:** Akses lebih aman dan koreksi dapat dipertanggungjawabkan.
- **Negatif:** Ada tambahan penulisan data dan kasus uji.

## 6. Rujukan

BAB III iterasi 2; Gambar 4.5.

---

# ADR-003: QR Dinamis, Geofencing, dan Pengiriman Idempotent

- **Status:** Diusulkan
- **Tanggal:** [isi tanggal]

## 1. Konteks

Presensi harus tahan gangguan jaringan (QA-02), sulit dicurangi (QA-03), dan aman dikirim ulang (CRN-03).

## 2. Alternatif

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| QR dinamis, geofencing, dan ID permintaan unik | Kecurangan dan data ganda berkurang | Client lebih kompleks; GPS dalam gedung kurang akurat |
| QR statis | Mudah dibuat | Mudah dibagikan |
| Presensi ulang manual | Sederhana | Data dapat hilang |

## 3. Keputusan

QR berlaku 5 detik, lokasi diperiksa dengan radius 15 meter, dan setiap permintaan memiliki ID unik. Presensi tertunda yang tiba setelah QR kedaluwarsa menunggu verifikasi dosen.

## 4. Rasional

Waktu dan lokasi dari perangkat dapat dimanipulasi, sehingga data yang meragukan perlu diperiksa.

## 5. Konsekuensi

- **Positif:** Data tidak ganda dan tetap tersimpan saat jaringan terputus.
- **Negatif:** Dosen perlu memverifikasi sebagian presensi; lokasi palsu masih mungkin.

## 6. Rujukan

BAB III iterasi 2; Gambar 4.7–4.9.

---

# ADR-004: Replika Aplikasi, Cache, dan Antrean

- **Status:** Diusulkan
- **Tanggal:** [isi tanggal]

## 1. Konteks

Sistem harus melayani beban puncak (QA-01) tanpa server fisik baru (CON-04), dengan dukungan teknis terbatas (CON-05).

## 2. Alternatif

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| Dua instance, load balancer, cache, dan antrean | Beban terbagi | Operasional lebih rumit |
| Memperbesar satu server | Sederhana | Kapasitas terbatas dan titik gagal tunggal |
| Semua diproses sinkron | Mudah dipahami | Presensi menunggu notifikasi dan rekap |

## 3. Keputusan

Menjalankan dua instance aplikasi di belakang load balancer, memakai cache, dan memproses notifikasi serta rekap lewat antrean.

## 4. Rasional

Membagi beban dengan infrastruktur yang sudah ada, dengan asumsi kapasitasnya cukup.

## 5. Konsekuensi

- **Positif:** Beban aplikasi terbagi dan pencatatan presensi tidak menunggu proses lain.
- **Negatif:** Rekap dapat tertunda; basis data dan load balancer masih tunggal.

## 6. Rujukan

BAB III iterasi 3; Gambar 4.10, 4.12.

---

## PENUTUP

Keempat Architecture Decision Record (ADR) tersebut mendokumentasikan keputusan arsitektur yang diusulkan dalam perancangan Sistem Layanan Presensi Kuliah LMS KALAM.

Setiap keputusan dibuat dengan mempertimbangkan kebutuhan sistem, batasan infrastruktur, keamanan data, keandalan layanan, serta performa sistem.

Dokumen ini menjadi dasar dokumentasi keputusan arsitektur dan dapat digunakan sebagai referensi dalam proses pengembangan, evaluasi, serta pemeliharaan sistem selanjutnya.
