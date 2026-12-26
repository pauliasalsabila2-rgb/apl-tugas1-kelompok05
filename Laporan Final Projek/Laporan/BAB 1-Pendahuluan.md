# BAB I. Pendahuluan

<!-- Penanggung jawab: [Annajhma Rasyid Sulaiman] -->

## 1.1 Latar Belakang dan Masalah Utama

Layanan Presensi Kuliah pada LMS KALAM Universitas Muslim Indonesia (UMI) merupakan bagian dari subsistem *Attendance Management* Smart Campus. Penggunanya adalah mahasiswa, dosen, dan staf Biro Akademik. Data kehadiran memiliki dampak akademik karena persentase kehadiran menentukan kelayakan mahasiswa mengikuti Ujian Akhir Semester (UAS), dengan batas minimal 75% menurut keterangan responden [1].

Dalam proses saat ini, dosen membuka sesi presensi melalui portal, lalu mahasiswa mencatat kehadiran pada sesi tersebut. Jika mahasiswa hadir tetapi gagal presensi karena jaringan, dosen mengoreksi status secara manual disertai catatan. Staf akademik memanfaatkan rekapitulasi kehadiran untuk keperluan administrasi [1].

Masalah utama yang diangkat adalah **pencatatan kehadiran yang belum andal pada saat perkuliahan dimulai**. Akses serentak memperlambat halaman, dan jaringan gedung yang tidak stabil menghambat pembukaan sesi maupun presensi. Responden juga melaporkan status di kelas yang kadang berbeda dengan rekap [1]. Dampaknya, mahasiswa dan dosen harus melakukan verifikasi ulang, dan data penentu kelayakan UAS berisiko tidak akurat.

Bukti diperoleh melalui wawancara lima responden pada 26 dan 28 Oktober 2026. Identitas responden dianonimkan.

**Tabel 1.1. Ringkasan temuan wawancara**

| Kode | Responden | Temuan Utama |
|---|---|---|
| R1 | Mahasiswa semester 5 | Halaman sering lambat pada menit awal kuliah; mengharapkan notifikasi dan riwayat yang langsung diperbarui. |
| R2 | Staf Biro Akademik | Kehadiran menentukan kelayakan UAS; rekap tidak boleh ganda atau hilang. |
| R3 | Mahasiswa semester 3 | Status di kelas kadang berbeda dengan rekap sehingga perlu verifikasi ke dosen. |
| R4 | Mahasiswa baru | Halaman sering tertunda pada jam sibuk; membutuhkan indikator status otomatis. |
| R5 | Dosen | Pembukaan sesi kadang terhambat jaringan; koreksi dilakukan manual dengan catatan. |

Temuan ini bersifat kualitatif. Besarnya keterlambatan dan jumlah pengguna serentak belum diukur, sehingga angka target pada dokumen ini merupakan usulan desain.

---

## 1.2 Tujuan Desain dan Jenis Proyek (*Design Purpose*)

Tujuan perancangan adalah menghasilkan arsitektur layanan presensi yang cepat saat beban puncak, tahan terhadap gangguan jaringan, aman dari kecurangan, dan mudah dipelihara. Perancangan menggunakan *Attribute-Driven Design* (ADD) 3.0 [2] dan melanjutkan analisis Tugas Kelompok I serta UTS.

**Tabel 1.2. Tujuan desain dan jenis proyek**

| Aspek | Isian |
|---|---|
| **Tujuan desain** | Menjadi dasar implementasi layanan presensi yang responsif, konsisten, aman, dan mudah diubah. |
| **Jenis proyek** | *Brownfield* (perancangan ulang): layanan presensi sudah berjalan di KALAM dan harus terintegrasi dengan basis data PostgreSQL SIAKAD yang ada. |
| **Kedalaman desain** | Sampai komponen, antarmuka, kelas inti, interaksi *runtime*, dan *deployment*; tidak mencakup implementasi kode penuh. |
| **Kriteria keberhasilan** | Target pada Tabel 1.3, seluruh driver prioritas tinggi terlacak ke keputusan desain, dan ada rencana verifikasinya. |

**Tabel 1.3. Target kualitas awal (belum diuji)**

| Atribut | Target Usulan |
|---|---|
| **Kinerja** | 95% permintaan presensi direspons kurang dari 2 detik pada 3.000 permintaan bersamaan. |
| **Integritas dan keamanan** | Tidak ada presensi ganda; QR dinamis berlaku maksimal 5 detik; radius *geofencing* 15 meter; koreksi hanya oleh peran berwenang. |
| **Ketahanan** | Presensi yang tertunda karena jaringan tersimpan di perangkat dan tersinkron otomatis tanpa duplikasi. |
| **Kemudahan pemeliharaan** | Perubahan aturan presensi menyentuh maksimal satu modul. |

---

## 1.3 Ruang Lingkup dan Stakeholder

### Termasuk dalam ruang lingkup

1. Pembukaan dan penutupan sesi presensi oleh dosen.
2. Presensi mahasiswa dengan QR dinamis dan validasi lokasi.
3. Status dan riwayat kehadiran, termasuk notifikasi konfirmasi.
4. Koreksi presensi dengan persetujuan dosen, paling lambat tujuh hari setelah perkuliahan.
5. Rekapitulasi dan laporan kehadiran.
6. Penyimpanan sementara dan sinkronisasi saat jaringan terganggu.

### Tidak termasuk dalam ruang lingkup

1. Pengelolaan KRS, jadwal, dan data induk mahasiswa (hanya dibaca dari SIAKAD).
2. Penilaian, pelaksanaan ujian, dan pembayaran.
3. Materi, tugas, dan fitur pembelajaran KALAM lainnya.
4. Pengadaan server fisik baru dan perbaikan jaringan gedung.

**Tabel 1.4. Stakeholder, *power/interest* (T = tinggi, R = rendah), dan *concern***

| Stakeholder | Peran | Power | Interest | Concern Utama |
|---|---|:---:|:---:|---|
| **Mahasiswa** | Melakukan presensi dan memeriksa riwayat | R | T | Cepat, mudah, status jelas |
| **Dosen Pengampu** | Membuka sesi dan mengoreksi presensi | T | T | Sesi andal dan koreksi efisien |
| **Staf Biro Akademik** | Mengelola rekap dan syarat UAS | T | T | Data akurat, utuh, dapat ditelusuri |
| **Tim Pengembang (PDTI)** | Membangun dan merawat layanan | T | T | Modular dan mudah diintegrasikan |
| **Tim Operasional Server** | Menjaga layanan tetap berjalan | T | R | Stabil saat jam puncak |
| **Auditor Mutu Internal** | Memeriksa keabsahan kehadiran | R | R | Jejak audit tersedia |

**Tabel 1.5. Peta *power/interest***

| | Interest Rendah | Interest Tinggi |
|---|---|---|
| **Power Tinggi** | **Jaga kepuasan:** tim operasional server | **Kelola erat:** dosen, staf akademik, tim pengembang |
| **Power Rendah** | **Pantau:** auditor mutu internal | **Beri informasi:** mahasiswa |

Penempatan ini merupakan penilaian kelompok. Dosen, staf akademik, dan tim pengembang dapat menentukan aturan atau rancangan sekaligus terdampak langsung. Mahasiswa sangat terdampak tetapi tidak menetapkan kebijakan. Tim operasional mengendalikan infrastruktur tetapi tidak terlibat dalam presensi harian, sedangkan auditor hanya memeriksa secara berkala. Tim pengembang, operasional, dan auditor tidak diwawancarai, sehingga *concern* mereka masih berupa asumsi.

---

## Referensi BAB I

[1] Kelompok 05, "Ringkasan wawancara layanan presensi kuliah (R1–R5)," data primer tidak dipublikasikan, Okt. 2026.

[2] H. Cervantes dan R. Kazman, *Designing Software Architectures: A Practical Approach*. Boston: Addison-Wesley, 2016.
