# Cakupan blueprint dan kebutuhan

Baseline: Business_Orchestration_Network.md blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6.
Tabel ini peta ALOKASI, belum bukti cakupan terimplementasi/terdokumentasi. Status partial berarti baru sebagian cakupan blueprint diuraikan; bisnis dan fitur/AC identity tersedia, belum berarti bagian blueprint tersebut selesai seluruhnya. Nama modul berarti pasangan dokumen bisnis dan fitur.

| Sumber | Pokok | Dokumen target | Fokus | Status |
|---|---|---|---|---|
| BP-01 | Konsep/arah | Semua modul; README | Konteks dan proposisi nilai | planned |
| BP-02 | Prinsip | 09-trust, 01-identity; access-data | Bukti, kontrol, manfaat awal | partial: bisnis+fitur identity; cakupan lain planned |
| BP-03 | Masalah | 03-opportunity, 05-agreement, 06-workspace, 08-orchestration | Pencarian sampai hasil | planned |
| BP-04 | Pelanggan/pasar | 01-identity, 10-commercial; decisions | Peran; segmen OPEN | partial: bisnis+fitur identity; cakupan lain planned |
| BP-05 | Posisi/nilai | 02-capability, 03-opportunity, 04-join | Undang mitra yang dikenal | planned |
| BP-06 | Empat sistem | 02–08; integrations-events | Rinci subbagian 6.1–6.4 saat penulisan | partial: bisnis+fitur identity; cakupan lain planned |
| BP-07 | Informasi/graph | 01-identity, 02-capability, 12-insights; domain-model | Relasi dan izin data | partial: bisnis+fitur identity; cakupan lain planned |
| BP-08 | Lifecycle | 03-opportunity, 04-join, 05-agreement, 07-acceptance | State machine terpisah | partial: bisnis+fitur identity; cakupan lain planned |
| BP-09 | Kesepakatan | 05-agreement, 07-acceptance, 10-commercial | Perubahan dan status pembayaran terpisah | partial: bisnis+fitur identity; cakupan lain planned |
| BP-10 | Trust | 09-trust | Bukti sebelum skor | partial: bisnis+fitur identity; cakupan lain planned |
| BP-11 | Contoh | acceptance-scenarios | Proyek A/B/C/D end-to-end | planned |
| BP-12 | Operasi/data | 11-platform-operations; access-data, quality-operations | Dukungan, moderasi, batas data | partial: bisnis+fitur identity; cakupan lain planned |
| BP-13 | MVP | Semua; implementation-backlog | Alur lengkap dan fase fitur | partial: bisnis+fitur identity; cakupan lain planned |
| BP-14 | Ekonomi | 10-commercial | Pendapatan, biaya, retensi, margin | planned |
| BP-15 | Akuisisi | 10-commercial, 11-platform-operations | Pilot, aktivasi, onboarding dan pembayaran | planned |
| BP-16 | Metrik | 12-insights; acceptance-scenarios | Definisi denominator, periode dan sumber | planned |
| BP-17 | Roadmap/AI | 08-orchestration, 12-insights; implementation-backlog | Gerbang fase, persetujuan AI | partial: bisnis+fitur identity; cakupan lain planned |
| BP-18 | Flywheel | 09-trust, 12-insights | Penggunaan ulang dan manfaat jaringan | partial: bisnis+fitur identity; cakupan lain planned |
| BP-19 | Akuntabilitas | 11-platform-operations | Pemilik proses dan keputusan | partial: bisnis+fitur identity; cakupan lain planned |
| BP-20 | Risiko/keputusan | decisions; implementation-backlog | Asumsi dan blocker | partial: bisnis+fitur identity; cakupan lain planned |

## Matriks detail — pembaruan sesi 2

Dokumen sumber BR: [BUS-IDENTITY](../01-business/01-identity.md), bagian 6. Notasi nomor pada kolom BR berarti BR-IDENTITY-NNN; FEAT berarti FEAT-IDENTITY-NNN, kini tersedia substantif dalam [SPEC-IDENTITY](../02-features/01-identity.md), review-ready dan belum approved. SC berarti SC-IDENTITY-NNN di bagian 12 bisnis: skenario bisnis Given/When/Then, bukan hasil tes; AC formal tersedia terpisah di spesifikasi. Seluruh 22 BR tercakup dalam alokasi turunan; implementasi dan pengujian belum dilakukan.

| Sumber | BR-IDENTITY (tersedia) | FEAT-IDENTITY (tersedia) | SC-IDENTITY (tersedia) | Fokus |
|---|---|---|---|---|
| BP-02; BP-04; BP-07 | 001, 021 | 001, 006 | 004 | Entitas dan jalur independen |
| BP-04; BP-08; BP-12 | 002, 011, 012, 018 | 004, 006, 008, 010 | 001, 003, 004 | Batas membership/mandat/proyek |
| BP-06 §6.2; BP-09; BP-12 | 003, 009, 010 | 005, 006, 009 | 003 | Konteks dan mandat |
| BP-02; BP-12 | 004, 007, 008, 022 | 001, 003, 004, 005, 006, 009 | 002, 007, 010 | Target undangan dan konflik |
| BP-10; BP-17 | 005, 006, 017 | 002, 005, 008, 010 | 009 | Klaim vs pemeriksaan; bootstrap |
| BP-08; BP-09; BP-12 | 013, 014, 015 | 001, 004, 005, 007, 009, 010 | 005, 008 | Pencabutan, handoff, riwayat |
| BP-12; BP-19 | 016 | 001, 004, 007, 008 | 006 | Admin terakhir dan pemulihan |
| BP-07; BP-12; BP-18 | 019, 020 | 001, 008, 009, 010 | — | Audit dan hak data; AC tersedia |

## Matriks fitur dan AC formal

Sumber BR: BUS-IDENTITY bagian 6; sumber fitur/AC: SPEC-IDENTITY. Semua AC di bawah adalah spesifikasi uji, belum dieksekusi. Aturan bersama BR-IDENTITY-012/018/019/022 berlaku untuk seluruh fitur; hubungan langsung setiap AC dicatat pada tabel AC di spesifikasi.

| BP / subbagian | BR-ID dan dokumen | FEAT-ID dan dokumen | AC-ID / skenario | Fase | Status / gap |
|---|---|---|---|---|---|
| BP-02, BP-04, BP-07, BP-10, BP-12, BP-13, BP-17, BP-18 | BR-IDENTITY-001, BR-IDENTITY-004, BR-IDENTITY-005, BR-IDENTITY-014, BR-IDENTITY-016, BR-IDENTITY-020, BR-IDENTITY-021 | FEAT-IDENTITY-001 | AC-IDENTITY-001–006 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-02, BP-04, BP-07, BP-10, BP-12, BP-13, BP-17 | BR-IDENTITY-001, BR-IDENTITY-005, BR-IDENTITY-006, BR-IDENTITY-017, BR-IDENTITY-022 | FEAT-IDENTITY-002 | AC-IDENTITY-007–012 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-02, BP-04, BP-08, BP-12, BP-13 | BR-IDENTITY-004, BR-IDENTITY-007, BR-IDENTITY-008, BR-IDENTITY-022 | FEAT-IDENTITY-003 | AC-IDENTITY-013–018 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-04, BP-08, BP-09, BP-12, BP-19 | BR-IDENTITY-002, BR-IDENTITY-013, BR-IDENTITY-014, BR-IDENTITY-016, BR-IDENTITY-022 | FEAT-IDENTITY-004 | AC-IDENTITY-019–024 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-04, BP-06 §6.2, BP-08, BP-09, BP-10, BP-12 | BR-IDENTITY-003, BR-IDENTITY-006, BR-IDENTITY-009, BR-IDENTITY-010, BR-IDENTITY-013, BR-IDENTITY-022 | FEAT-IDENTITY-005 | AC-IDENTITY-025–030 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-04, BP-06 §6.2, BP-07, BP-08, BP-09, BP-12, BP-13, BP-16 | BR-IDENTITY-002, BR-IDENTITY-003, BR-IDENTITY-010, BR-IDENTITY-011, BR-IDENTITY-012, BR-IDENTITY-018, BR-IDENTITY-021 | FEAT-IDENTITY-006 | AC-IDENTITY-031–036 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-08, BP-09, BP-12, BP-19 | BR-IDENTITY-013, BR-IDENTITY-014, BR-IDENTITY-015, BR-IDENTITY-016 | FEAT-IDENTITY-007 | AC-IDENTITY-037–042 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-02, BP-10, BP-12, BP-18, BP-19, BP-20 | BR-IDENTITY-006, BR-IDENTITY-016, BR-IDENTITY-017, BR-IDENTITY-018, BR-IDENTITY-020 | FEAT-IDENTITY-008 | AC-IDENTITY-043–048 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-06 §6.2, BP-09, BP-12, BP-18 | BR-IDENTITY-003, BR-IDENTITY-014, BR-IDENTITY-019, BR-IDENTITY-020, BR-IDENTITY-022 | FEAT-IDENTITY-009 | AC-IDENTITY-049–054 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-07, BP-10, BP-12, BP-18, BP-19, BP-20 | BR-IDENTITY-005, BR-IDENTITY-012, BR-IDENTITY-014, BR-IDENTITY-018, BR-IDENTITY-020 | FEAT-IDENTITY-010 | AC-IDENTITY-055–060 | P1 usulan | Draf spesifikasi review-ready; belum approved/diuji |
| BP-04, BP-08, BP-09, BP-12 | BR-IDENTITY-004/006/007/012/013/014/018/019/022 | Kontrak bersama SPEC-IDENTITY C-01–C-08 | AC-IDENTITY-061–066 | P1 usulan | Spesifikasi bersama; belum diuji |

Audit akhir menghitung bagian blueprint yang telah diuraikan, aturan tanpa fitur, fitur tanpa sumber/AC, kontradiksi status/akses, dan keputusan pemblokir. Bagian strategi yang bukan fitur tetap harus punya dokumen bisnis atau catatan konteks. Jangan mengejar persentase dengan menghitung judul sebagai cakupan.


Catatan cakupan: BP-13 dan BP-17 dipakai sebagai dasar fase identitas P1; BP-20 tercatat dalam risiko/keputusan dokumen bisnis. Ini konteks bisnis yang telah diuraikan sebagian, bukan klaim seluruh roadmap/risiko sudah didokumentasikan. BP-16 dirujuk untuk membedakan pendaftaran dari kolaborasi berhasil; metrik lintas produk tetap planned.


## Bukti cakupan seluruh aturan identity
Tabel ini memetakan AC langsung pada fitur; AC bersama 061–066 merupakan tambahan. Ketersediaan AC bukan bukti lulus pengujian.

| BR pada BUS-IDENTITY | Fitur langsung pada SPEC-IDENTITY | AC langsung yang merujuk BR |
|---|---|---|
| BR-IDENTITY-001 | FEAT-IDENTITY-001, FEAT-IDENTITY-002 | AC-IDENTITY-001, AC-IDENTITY-002, AC-IDENTITY-006, AC-IDENTITY-007, AC-IDENTITY-012 |
| BR-IDENTITY-002 | FEAT-IDENTITY-004, FEAT-IDENTITY-006 | AC-IDENTITY-019, AC-IDENTITY-031, AC-IDENTITY-032 |
| BR-IDENTITY-003 | FEAT-IDENTITY-005, FEAT-IDENTITY-006, FEAT-IDENTITY-009 | AC-IDENTITY-026, AC-IDENTITY-031, AC-IDENTITY-049 |
| BR-IDENTITY-004 | FEAT-IDENTITY-001, FEAT-IDENTITY-003 | AC-IDENTITY-001, AC-IDENTITY-003, AC-IDENTITY-006, AC-IDENTITY-013, AC-IDENTITY-014 |
| BR-IDENTITY-005 | FEAT-IDENTITY-001, FEAT-IDENTITY-002, FEAT-IDENTITY-010 | AC-IDENTITY-001, AC-IDENTITY-005, AC-IDENTITY-008, AC-IDENTITY-012, AC-IDENTITY-055 |
| BR-IDENTITY-006 | FEAT-IDENTITY-002, FEAT-IDENTITY-005, FEAT-IDENTITY-008 | AC-IDENTITY-007, AC-IDENTITY-011, AC-IDENTITY-025, AC-IDENTITY-044, AC-IDENTITY-045 |
| BR-IDENTITY-007 | FEAT-IDENTITY-003 | AC-IDENTITY-013, AC-IDENTITY-018 |
| BR-IDENTITY-008 | FEAT-IDENTITY-003 | AC-IDENTITY-015, AC-IDENTITY-016, AC-IDENTITY-018 |
| BR-IDENTITY-009 | FEAT-IDENTITY-005 | AC-IDENTITY-025, AC-IDENTITY-026, AC-IDENTITY-027, AC-IDENTITY-030 |
| BR-IDENTITY-010 | FEAT-IDENTITY-005, FEAT-IDENTITY-006 | AC-IDENTITY-026, AC-IDENTITY-028, AC-IDENTITY-032, AC-IDENTITY-035 |
| BR-IDENTITY-011 | FEAT-IDENTITY-006 | AC-IDENTITY-033 |
| BR-IDENTITY-012 | FEAT-IDENTITY-006, FEAT-IDENTITY-010 | AC-IDENTITY-031, AC-IDENTITY-035, AC-IDENTITY-055, AC-IDENTITY-057, AC-IDENTITY-059 |
| BR-IDENTITY-013 | FEAT-IDENTITY-004, FEAT-IDENTITY-005, FEAT-IDENTITY-007 | AC-IDENTITY-020, AC-IDENTITY-021, AC-IDENTITY-024, AC-IDENTITY-029, AC-IDENTITY-037, AC-IDENTITY-042 |
| BR-IDENTITY-014 | FEAT-IDENTITY-001, FEAT-IDENTITY-004, FEAT-IDENTITY-007, FEAT-IDENTITY-009, FEAT-IDENTITY-010 | AC-IDENTITY-004, AC-IDENTITY-005, AC-IDENTITY-020, AC-IDENTITY-024, AC-IDENTITY-038, AC-IDENTITY-042, AC-IDENTITY-050, AC-IDENTITY-053, AC-IDENTITY-056, AC-IDENTITY-057, AC-IDENTITY-060 |
| BR-IDENTITY-015 | FEAT-IDENTITY-007 | AC-IDENTITY-039, AC-IDENTITY-040 |
| BR-IDENTITY-016 | FEAT-IDENTITY-001, FEAT-IDENTITY-004, FEAT-IDENTITY-007, FEAT-IDENTITY-008 | AC-IDENTITY-004, AC-IDENTITY-022, AC-IDENTITY-023, AC-IDENTITY-041, AC-IDENTITY-043 |
| BR-IDENTITY-017 | FEAT-IDENTITY-002, FEAT-IDENTITY-008 | AC-IDENTITY-009, AC-IDENTITY-043, AC-IDENTITY-046 |
| BR-IDENTITY-018 | FEAT-IDENTITY-006, FEAT-IDENTITY-008, FEAT-IDENTITY-010 | AC-IDENTITY-036, AC-IDENTITY-044, AC-IDENTITY-045, AC-IDENTITY-048, AC-IDENTITY-058 |
| BR-IDENTITY-019 | FEAT-IDENTITY-009 | AC-IDENTITY-049, AC-IDENTITY-050, AC-IDENTITY-052, AC-IDENTITY-053, AC-IDENTITY-054 |
| BR-IDENTITY-020 | FEAT-IDENTITY-001, FEAT-IDENTITY-008, FEAT-IDENTITY-009, FEAT-IDENTITY-010 | AC-IDENTITY-004, AC-IDENTITY-047, AC-IDENTITY-051, AC-IDENTITY-054, AC-IDENTITY-058, AC-IDENTITY-059, AC-IDENTITY-060 |
| BR-IDENTITY-021 | FEAT-IDENTITY-001, FEAT-IDENTITY-006 | AC-IDENTITY-002, AC-IDENTITY-034 |
| BR-IDENTITY-022 | FEAT-IDENTITY-002, FEAT-IDENTITY-003, FEAT-IDENTITY-004, FEAT-IDENTITY-005, FEAT-IDENTITY-009 | AC-IDENTITY-010, AC-IDENTITY-015, AC-IDENTITY-017, AC-IDENTITY-023, AC-IDENTITY-028, AC-IDENTITY-030, AC-IDENTITY-052 |
