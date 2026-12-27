# BAB VI

<!-- Penanggung jawab: [Andi Syawalia] -->

# Penutup

## 6.1 Kesimpulan dan rekomendasi

**Kesimpulan**

Perancangan Layanan Presensi Kuliah dengan ADD 3.0 dilakukan dalam tiga iterasi. Hasilnya adalah modular monolith berlapis dengan adapter ke SIAKAD, pengendalian akses berbasis peran, QR dinamis dan geofencing, sinkronisasi presensi tertunda, serta replika aplikasi, cache, dan antrean untuk beban puncak.

Setiap driver sudah ditautkan ke keputusan desain dan diagram. Namun, seluruh target kualitas belum diuji, sehingga rancangan ini belum dapat dinyatakan memenuhi target tersebut. Risiko yang masih ada meliputi basis data dan load balancer yang tunggal, lokasi palsu, penerusan QR secara langsung, dan hilangnya data lokal di perangkat.

**Rekomendasi**

1. Membuat prototipe alur presensi dan melakukan uji beban dengan 3.000 permintaan bersamaan.
2. Menguji akurasi GPS di gedung kuliah sebelum menetapkan radius 15 meter.
3. Menguji pemutusan koneksi pada aplikasi web dan mobile.
4. Memastikan kapasitas infrastruktur virtual dan akses data SIAKAD bersama PDTI.
5. Menetapkan masa simpan data lokasi dan log audit.
6. Menyediakan cadangan untuk basis data dan load balancer.

## Daftar pustaka

[1] Kelompok 05, "Ringkasan wawancara layanan presensi kuliah," data primer tidak dipublikasikan, Okt. 2026.

[2] H. Cervantes dan R. Kazman, *Designing Software Architectures: A Practical Approach*. Boston: Addison-Wesley, 2016.

[3] ISO/IEC 25010:2023, *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*, 2023.

[4] L. Bass, P. Clements, dan R. Kazman, *Software Architecture in Practice*, 4th ed. Boston: Addison-Wesley, 2021.
