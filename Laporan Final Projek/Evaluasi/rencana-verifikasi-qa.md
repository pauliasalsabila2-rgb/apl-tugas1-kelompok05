# Rencana Verifikasi Quality Attributes (QA)

Dokumen ini menjadi rujukan tabel **Bukti dan hasil per skenario** pada **BAB V — 5.1** di `Laporan Final Project ADD 3.0`.

---

## Matriks Bukti dan Hasil per Skenario

| ID | Target | Metode & bukti | Skenario Uji | Hasil / status | Tindak lanjut |
|---|---|---|---|---|---|
| **VER-01** | **QA-01** | *Load Testing* (rencana uji 2 *instance* di belakang LB) | Simulasi akses presensi serentak pada menit awal kuliah | Belum diuji aktual / Perlu mitigasi | Jalankan uji beban di *staging* & tampilkan indikator sinkronisasi (R1, R4) |
| **VER-02** | **QA-02, CRN-03** | Uji Integrasi / *Retry* *idempotency key* | Kirim ulang *request* presensi dengan ID permintaan unik yang sama setelah putus koneksi | Memadai secara desain | Uji kasus *timeout* jaringan pada *endpoint* presensi (R2, R5) |
| **VER-03** | **QA-03** | Uji Fungsional & *Edge Case* | Presensi dengan QR lewat **5 detik** atau di luar radius **15 meter** | Perlu mitigasi | Pertahankan alur *pending verification* & koreksi dosen (UC-04, R5) |
| **VER-04** | **QA-04, CON-01** | *Code Review* & Uji Unit (*Strategy* & *Adapter*) | Ubah satu aturan presensi & simulasikan perubahan skema melalui *Adapter* SIAKAD | Memadai | Pastikan batas antarmodul tetap terjaga saat pengembangan (R2) |
| **VER-05** | **CRN-01, CON-06** | Uji Keamanan / RBAC | Akses *endpoint* koreksi tanpa hak akses atau ubah presensi usia **> 7 hari** | Memadai secara desain | Pertahankan *middleware* RBAC terpusat di *server* (R2, R3, R5) |
| **VER-06** | **CRN-02** | Uji Audit Trail | Dosen melakukan koreksi status kehadiran mahasiswa (UC-04) | Memadai secara desain | Pastikan log mencatat pelaku, waktu, dan alasan koreksi (R2, R5) |
| **VER-07** | **UC-05** | Uji Konsistensi Data | Bandingkan presensi harian kelas dengan rekap persentase (batas 75% UAS) | Perlu verifikasi aktual | Verifikasi kesamaan data setelah antrean selesai memproses (R2, R3) |

---

## Langkah Pelaksanaan

1. **Persiapan Lingkungan:** Jalankan dua *instance* aplikasi, *load balancer*, *cache*, antrean, serta *staging* PostgreSQL SIAKAD tanpa menyentuh basis data produksi.
2. **Eksekusi Pengujian:** Lakukan uji berurutan dari **VER-04 s.d. VER-06**, lanjut ke **VER-02, VER-03, VER-07**, lalu **VER-01**.
3. **Pembaruan Status:** Ganti kolom **Hasil / status** di atas dengan bukti aktual (tangkapan layar/log) sebelum finalisasi laporan.
