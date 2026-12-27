# BAB IV

<!-- Penanggung Jawab: [Putri Aulia Salsabila] -->

# Desain arsitektur dan views

## 4.1 Ikhtisar struktur dan views

Arsitektur final berupa modular monolith berlapis dengan dua instance aplikasi di belakang load balancer. Notifikasi dan rekap diproses melalui antrean, data SIAKAD dibaca lewat adapter, dan presensi yang tertunda disimpan di perangkat. Rancangan ini belum diimplementasikan atau diuji.

### 4.1.1 Diagram konteks

![Gambar 4.1. Diagram konteks](../Diagram/Diagram.konteks.drawio.png)

Gambar 4.1. Diagram konteks • UC-01 s.d. UC-05, CON-01 • Batas sistem, pengguna, dan SIAKAD.

### 4.1.2 Gambar arsitektur perangkat lunak

![Gambar 4.2. Arsitektur perangkat lunak](../Diagram/Gambar.arsitektur.perangkat.lunak.drawio.png)

Gambar 4.2. Arsitektur perangkat lunak • QA-01 s.d. QA-04 • Susunan elemen utama.

### 4.1.3 Pemetaan views

| View | Diagram / nomor gambar | Driver / uraian |
|---|---|---|
| Logical | Gambar 4.4, 4.13–4.15 | QA-04; model domain dan pola desain |
| Development | Gambar 4.5, 4.6 | CON-03, QA-04; pembagian kode |
| Process | Gambar 4.7–4.9 | QA-02, QA-03; alur dan status presensi |
| Physical | Gambar 4.10 | QA-01, CON-04; penempatan |
| +1 Scenario | Gambar 4.3 | UC-01 s.d. UC-05 |

# 4.1 Representasi diagram

### 4.1.4 Use case diagram

![Gambar 4.3. Use case diagram](../Diagram/Use%20case%20diagram.drawio.png)

Gambar 4.3. Use case diagram • UC-01 s.d. UC-05 • Fungsi utama dan aktornya.

### 4.1.5 Class diagram

![Gambar 4.4. Class diagram](../Diagram/Class%20diagram.drawio.png)

Gambar 4.4. Class diagram • UC-02, UC-04, CRN-02 • Entitas utama dan relasinya.

### 4.1.6 Component diagram

![Gambar 4.5. Component diagram](../Diagram/Component%20diagram.drawio.png)

Gambar 4.5. Component diagram • QA-04, CRN-01 • Komponen dan ketergantungannya.

### 4.1.7 Package diagram

![Gambar 4.6. Package diagram](../Diagram/Package%20diagram.drawio.png)

Gambar 4.6. Package diagram • CON-03, QA-04 • Pembagian paket kode.

# 4.1 Representasi diagram (lanjutan)

### 4.1.8 Sequence diagram

![Gambar 4.7. Sequence diagram](../Diagram/Sequence%20diagram.drawio.png)

Gambar 4.7. Sequence diagram • UC-02, QA-03 • Interaksi saat presensi.

### 4.1.9 Activity diagram

![Gambar 4.8. Activity diagram](../Diagram/Activity%20diagram.drawio.png)

Gambar 4.8. Activity diagram • UC-02, UC-03, QA-02 • Alur presensi termasuk saat koneksi terputus.

### 4.1.10 State machine diagram

![Gambar 4.9. State machine diagram](../Diagram/State%20machine%20diagram.drawio.png)

Gambar 4.9. State machine diagram • UC-03, UC-04, CON-06 • Perubahan status presensi.

### 4.1.11 Deployment diagram

![Gambar 4.10. Deployment diagram](../Diagram/Deployment%20diagram.drawio.png)

Gambar 4.10. Deployment diagram • QA-01, CON-04 • Penempatan pada infrastruktur virtual.

# Gaya, pola, komponen & cloud

## 4.2 Gaya arsitektur dan pola desain terpilih

| Tingkat | Pilihan | Elemen | Driver / alasan / konsekuensi |
|---|---|---|---|
| Gaya arsitektur | Layered modular monolith | Seluruh aplikasi | CON-03; sederhana, tetapi dirilis bersamaan |
| Pola arsitektur | Event-driven | Notifikasi dan rekap | QA-01; tidak menghambat presensi, tetapi ada jeda |
| Pola desain 1 | Strategy | Attendance Rule | QA-04; aturan terisolasi, kelas bertambah |
| Pola desain 2 | Adapter | SIAKAD Adapter | CON-01; perubahan terisolasi, perlu pemetaan |
| Pola desain 3 | Facade | Presensi Service | UC-02; satu pintu proses, jangan sampai terlalu besar |

### Diagram gaya arsitektur terpilih

![Gambar 4.11. Layered modular monolith](../Diagram/Gaya%20arsitektur_%20layered%20modular%20monolith.drawio.png)

Gambar 4.11. Layered modular monolith • Sumber: adaptasi Bass dkk. • Panah menunjukkan arah pemanggilan; CON-03.

### Diagram pola arsitektur terpilih

![Gambar 4.12. Event-driven](../Diagram/Pola%20arsitektur_%20event-driven.drawio.png)

Gambar 4.12. Event-driven • Sumber: adaptasi Bass dkk. • Producer tidak bergantung pada consumer; QA-01.

### Diagram kelas pola desain 1

![Gambar 4.13. Strategy](../Diagram/Pola%20desain%201_%20Strategy.drawio.png)

Gambar 4.13. Strategy • QA-04 • Aturan presensi dapat diganti.

### Diagram kelas pola desain 2

![Gambar 4.14. Adapter](../Diagram/Pola%20desain%202_%20Adapter.drawio.png)

Gambar 4.14. Adapter • CON-01 • Akses SIAKAD lewat antarmuka.

### Diagram kelas pola desain 3

![Gambar 4.15. Facade](../Diagram/Pola%20desain%203_%20Facade.drawio.png)

Gambar 4.15. Facade • UC-02 • PresensiFacade adalah wujud Presensi Service.

# Komponen dan alokasi cloud

## 4.3 Rancangan berbasis komponen dan cloud

| Komponen | Disediakan | Dibutuhkan | Node / model layanan |
|---|---|---|---|
| API + Auth | REST API | Service aplikasi | VM Aplikasi / IaaS |
| Sesi Service | bukaSesi(), tutupSesi() | QR Service, basis data | VM Aplikasi / IaaS |
| Presensi Service | catatPresensi() | QR Service, Attendance Rule, AkademikPort, Audit | VM Aplikasi / IaaS |
| Koreksi Service | ajukan(), putuskan() | Audit, basis data | VM Aplikasi / IaaS |
| Rekap Service | lihatRekap() | Basis data | VM Aplikasi / IaaS |
| Worker | consume() | Message Queue, basis data | VM Worker / IaaS |

| Aspek | Isian |
|---|---|
| Model penerapan cloud | Private cloud pada infrastruktur virtual kampus yang sudah ada (asumsi) |
| Dampak kualitas & biaya | Replika membantu QA-01 tanpa server fisik baru, tetapi memakai kapasitas tambahan; basis data dan load balancer masih tunggal |
| Keamanan & operasi | HTTPS, RBAC, audit log, health check, backup basis data, dan pemantauan antrean |
