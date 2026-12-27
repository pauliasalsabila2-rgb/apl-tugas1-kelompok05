# ATAM Walkthrough — Layanan Presensi Kuliah (Smart Campus UMI / KALAM)

---

## 5.1 Metadata Evaluasi (ATAM)

| Aspek | Isian |
|---|---|
| **Metode dan alasan** | *Walkthrough* ATAM ringan; sesuai untuk mengevaluasi *trade-off* antar-ADR (performa, keamanan, ketahanan, modifiabilitas) dengan waktu terbatas |
| **Ruang lingkup** | Evaluasi ADR-001 s.d. ADR-004, skenario QA-01 s.d. QA-04, batasan CON-01/03/04/05/06, dan kekhawatiran CRN-01/02/03 pada layanan presensi kuliah |
| **Peserta / tanggal** | Tim Kelompok 05 (termasuk Putri Aulia Salsabila & Annajhma Rasyid Sulaiman sebagai pewawancara R1–R5); 23–26 Oktober 2026 (wawancara) / Desember 2026 (evaluasi) |
| **Artefak desain** | BAB III iterasi 1–3, diagram BAB IV (Gambar 4.5, 4.7–4.14), ADR-001 s.d. ADR-004, dan rekap wawancara R1–R5 |

### Analisis Skenario

| Skenario | Pendekatan | Sensitivitas / *trade-off* | Risiko / non-risiko |
|---|---|---|---|
| **QA-01** (Beban puncak awal kuliah) | 2 *instance* di belakang *load balancer*, *cache*, antrean asinkron (ADR-004) | *Trade-off:* rekap tertunda (*eventual consistency*); *sensitivity:* kapasitas DB & LB | **Risiko:** *single point of failure* pada PostgreSQL SIAKAD & LB |
| **QA-02 & CRN-03** (Gangguan jaringan & *retry*) | ID permintaan unik (*idempotent*) & penundaan verifikasi (ADR-003) | *Trade-off:* klien lebih kompleks & verifikasi dosen; *sensitivity:* sinkronisasi waktu | **Non-risiko:** data ganda saat *retry*; **Risiko:** antrean verifikasi menumpuk |
| **QA-03** (Anti-kecurangan) | QR dinamis 5 detik & *geofencing* radius 15 m (ADR-003) | *Trade-off:* *false positive* saat sinyal lemah; *sensitivity:* akurasi GPS *indoor* | **Risiko:** *fake GPS* & akurasi GPS dalam gedung |
| **QA-04 & CON-01** (Modifiabilitas & SIAKAD) | Pola *Strategy* & *Adapter* SIAKAD dalam *modular monolith* (ADR-001) | *Trade-off:* rilis serentak & pemetaan data; *sensitivity:* batas antarmodul | **Risiko:** pelanggaran batas modul jika tidak di-*review* |

> **Keterbatasan evaluasi dan mitigasi risiko:** Evaluasi masih berbasis *walkthrough* dokumen dan wawancara (R1–R5), belum seluruhnya divalidasi dengan metrik *load test* produksi. Mitigasi: dokumentasikan prosedur *monitoring*/*backup* ringan (**CON-05**) dan audit log koreksi (**CRN-02**).

---

## 5.2 Ringkasan Keputusan Arsitektur (ADR)

| Aspek | ADR-001 | ADR-002 | ADR-003 | ADR-004 |
|---|---|---|---|---|
| **Judul dan nomor** | ADR-001: Modular Monolith Berlapis dengan Adapter SIAKAD | ADR-002: RBAC dan Jejak Audit | ADR-003: QR Dinamis, Geofencing, dan Pengiriman Idempotent | ADR-004: Replika Aplikasi, Cache, dan Antrean |
| **Status dan tanggal** | Diusulkan — [isi tanggal] | Diusulkan — [isi tanggal] | Diusulkan — [isi tanggal] | Diusulkan — [isi tanggal] |
| **Konteks** | CON-01, CON-03, CON-04, QA-04 | CRN-01, CRN-02, CON-06 | QA-02, QA-03, CRN-03 | QA-01, CON-04, CON-05 |
| **Keputusan** | Monolith berlapis + *adapter* SIAKAD + *Strategy* | RBAC & kepemilikan di server + log koreksi | QR 5 dtk, radius 15 m, ID unik, *pending* verifikasi | 2 *instance*, LB, *cache*, antrean notifikasi/rekap |
| **Rujukan** | BAB III it. 1; Gbr. 4.11, 4.13, 4.14 | BAB III it. 2; Gbr. 4.5 | BAB III it. 2; Gbr. 4.7–4.9 | BAB III it. 3; Gbr. 4.10, 4.12 |

---

## 5.3 Pelacakan Driver ke Keputusan

| Driver | Iterasi | Keputusan / ADR | Diagram | Evaluasi / status |
|---|---|---|---|---|
| **QA-01** | Iterasi 3 | ADR-004 | Gbr. 4.10, 4.12 | Perlu verifikasi *load test* aktual |
| **QA-02** | Iterasi 2 | ADR-003 | Gbr. 4.7–4.9 | Memadai (dengan *pending verification*) |
| **QA-03** | Iterasi 2 | ADR-003 | Gbr. 4.7–4.9 | Perlu mitigasi (*fake GPS* / *indoor*) |
| **QA-04** | Iterasi 1 | ADR-001 | Gbr. 4.11, 4.13, 4.14 | Memadai |
| **CON-01** | Iterasi 1 | ADR-001 | Gbr. 4.11, 4.13, 4.14 | Memadai |
| **CRN-01, CRN-02, CON-06** | Iterasi 2 | ADR-02 | Gbr. 4.5 | Memadai |
| **CRN-03** | Iterasi 2 | ADR-003 | Gbr. 4.7–4.9 | Memadai |
