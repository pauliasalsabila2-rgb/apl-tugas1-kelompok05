
# Rencana Verifikasi Quality Attribute (QA)

## 1. Pendahuluan

Rencana verifikasi disusun untuk memastikan bahwa rancangan Layanan Presensi Kuliah memenuhi kebutuhan atribut kualitas yang telah ditentukan.

Verifikasi dilakukan melalui beberapa metode pengujian, seperti load testing, integration testing, security testing, dan pengujian pemeliharaan sistem.

## 2. Rencana Pengujian

| ID | Target Penerimaan | Metode Pengujian | Status |
|---|---|---|---|
| QA-01 | Melayani hingga 3.000 pengguna bersamaan dengan target 95% waktu respons kurang dari 2 detik. | Load testing untuk mengukur waktu respons, penggunaan CPU, dan beban database. | Belum diuji |
| QA-02 | Tidak terjadi data presensi ganda ketika permintaan dikirim ulang dan data tetap dapat ditelusuri. | Integration testing dengan simulasi jaringan terputus, retry, dan pemeriksaan ID permintaan. | Belum diuji |
| QA-03 | QR kedaluwarsa dan akses tidak sah ditolak; validasi lokasi sesuai radius 15 meter. | Security testing dan pengujian validasi QR serta geofencing. | Belum diuji |
| QA-04 | Perubahan aturan presensi tidak menyebabkan perubahan pada keseluruhan modul aplikasi. | Unit testing terhadap aturan presensi dan regression testing setelah perubahan. | Belum diuji |

## 3. Pengujian Tambahan

| No. | Pengujian | Tujuan |
|---|---|---|
| 1 | Pengujian integrasi SIAKAD | Memastikan pertukaran data akademik berjalan sesuai kontrak adapter. |
| 2 | Pengujian RBAC | Memastikan mahasiswa, dosen, dan admin hanya dapat mengakses fitur sesuai haknya. |
| 3 | Pengujian audit | Memastikan setiap koreksi presensi mencatat pelaku, waktu, dan alasan perubahan. |
| 4 | Pengujian antrean | Memastikan notifikasi dan rekap dapat diproses kembali ketika terjadi gangguan. |
| 5 | Pengujian batas koreksi | Memastikan koreksi presensi hanya dapat dilakukan dalam batas waktu 7 hari. |

## 4. Kriteria Keputusan

- Jika QA-01 tidak memenuhi target, dilakukan optimasi database, cache, dan pembagian beban aplikasi.
- Jika QA-02 gagal, mekanisme retry dan pencegahan data ganda harus diperbaiki.
- Jika QA-03 gagal, pemeriksaan hak akses, QR, dan validasi lokasi harus dievaluasi kembali.
- Jika QA-04 gagal, pemisahan aturan presensi dan struktur modul perlu diperbaiki.

## 5. Kesimpulan

Rencana verifikasi ini menjadi pedoman untuk menguji kualitas Layanan Presensi Kuliah sebelum diterapkan. Setiap pengujian perlu menghasilkan bukti berupa laporan waktu respons, hasil validasi, catatan transaksi, dan dokumentasi pengujian.

Seluruh skenario pengujian pada dokumen ini masih berstatus belum diuji. Target yang tercantum merupakan kriteria penerimaan yang direncanakan, bukan hasil pengujian aktual.
