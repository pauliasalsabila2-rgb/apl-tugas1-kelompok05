# Analisis Skenario Quality Attributes (QA)

Dokumen ini merupakan artefak pendukung untuk **BAB V — 5.1 Evaluasi arsitektur (ATAM/SAAM)** pada `Laporan Final Project ADD 3.0`. Isinya memetakan skenario atribut kualitas (**QA-01 s.d. QA-04**) terhadap keputusan arsitektur (**ADR-001 s.d. ADR-004**) serta temuan wawancara lapangan (**R1–R5**).

---

## Ringkasan Skenario QA

| ID | Atribut Kualitas | Sumber Skenario | ADR Terkait | Ringkasan Strategi |
|---|---|---|---|---|
| **QA-01** | Performa / Skalabilitas | R1, R4 | ADR-004 | Dua *instance* aplikasi, *load balancer*, *cache*, dan antrean asinkron |
| **QA-02** | Ketahanan (*Availability / Resilience*) | R5 | ADR-003 | ID permintaan unik (*idempotent*) dan penundaan verifikasi saat jaringan terganggu |
| **QA-03** | Keamanan / Anti-kecurangan | — | ADR-003 | QR dinamis (5 detik) dan *geofencing* (radius 15 meter) |
| **QA-04** | Kemudahan Ubah (*Modifiability*) | — | ADR-001 | Pemisahan aturan presensi menggunakan pola *Strategy* dan akses SIAKAD melalui *Adapter* |

---

## Rincian Analisis per Skenario

### QA-01: Performa Saat Beban Puncak Awal Jam Kuliah
- **Sumber:** Mahasiswa Semester 5 (R1) dan Mahasiswa Baru (R4) mengeluhkan perlambatan (*lagging*) saat presensi diakses bersamaan pada menit awal perkuliahan.
- **Stimulus:** Lonjakan permintaan presensi secara serentak ketika sesi kuliah dimulai.
- **Artefak:** Aplikasi presensi, *load balancer*, *cache*, dan *worker* antrean.
- **Lingkungan:** Jam sibuk perkuliahan tanpa penambahan server fisik baru (**CON-04**).
- **Respons Arsitektur:**
  - Menjalankan dua *instance* aplikasi di belakang *load balancer* untuk membagi trafik (**ADR-004**).
  - Memanfaatkan *cache* untuk mengurangi pembacaan berulang ke basis data.
  - Mengalihkan proses notifikasi dan pembaruan rekap ke antrean asinkron agar pencatatan presensi tidak tertahan.
- **Catatan Risiko:** Pembaruan rekap kehadiran bersifat tertunda (*eventual consistency*), dan basis data PostgreSQL SIAKAD serta *load balancer* masih berupa titik tunggal (*single point of failure*).

### QA-02: Ketahanan Terhadap Gangguan Jaringan
- **Sumber:** Dosen (R5) melaporkan pembukaan sesi dan presensi mahasiswa kadang terhambat ketika jaringan di gedung kuliah tidak stabil.
- **Stimulus:** Koneksi perangkat mahasiswa terputus atau mengalami *timeout* saat mengirim data presensi.
- **Artefak:** Klien presensi dan layanan pencatatan presensi di *server*.
- **Lingkungan:** Kondisi jaringan tidak stabil di lingkungan gedung kuliah.
- **Respons Arsitektur:**
  - Setiap pengiriman presensi dilengkapi **ID permintaan unik** (*idempotency key*) agar aman dikirim ulang tanpa menghasilkan data ganda (**CRN-03**, **ADR-003**).
  - Presensi tertunda yang tiba setelah QR kedaluwarsa tetap disimpan dengan status menunggu verifikasi dosen.
- **Catatan Risiko:** Dosen perlu meluangkan waktu untuk memeriksa dan memverifikasi presensi yang berstatus tertunda.

### QA-03: Pencegahan Kecurangan Presensi
- **Stimulus:** Upaya titip absen dengan membagikan tangkapan layar QR atau memalsukan lokasi kehadiran.
- **Artefak:** Modul validasi QR dan lokasi (*geofencing*).
- **Lingkungan:** Pelaksanaan presensi di kelas.
- **Respons Arsitektur:**
  - Kode QR bersifat dinamis dengan masa berlaku **5 detik** (**ADR-003**).
  - Lokasi perangkat diperiksa dengan radius **15 meter** dari lokasi kelas.
  - Data waktu dan lokasi dari perangkat tidak dipercaya sepenuhnya; anomali ditandai untuk pemeriksaan dosen.
- **Catatan Risiko:** Akurasi GPS di dalam gedung bisa menurun dan potensi penggunaan lokasi palsu (*fake GPS*) masih ada.

### QA-04: Kemudahan Modifikasi Aturan Presensi
- **Stimulus:** Perubahan kebijakan atau aturan presensi kuliah di tingkat kampus/prodi.
- **Artefak:** Modul aturan presensi dan integrasi SIAKAD.
- **Lingkungan:** Pengembangan dan pemeliharaan berkelanjutan dengan waktu terbatas (**CON-03**).
- **Respons Arsitektur:**
  - Aturan presensi dipisahkan menggunakan pola **Strategy** sehingga aturan baru dapat ditambahkan atau diubah tanpa membongkar logika inti (**ADR-001**).
  - Ketergantungan pada skema PostgreSQL SIAKAD (**CON-01**) diisolasi melalui pola **Adapter**.
- **Catatan Risiko:** Karena berbentuk *modular monolith*, seluruh modul tetap dirilis bersamaan saat terjadi pembaruan.
