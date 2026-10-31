# Cakupan blueprint dan kebutuhan

Baseline: Business_Orchestration_Network.md blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6.
Tabel ini peta ALOKASI, belum bukti cakupan terimplementasi/terdokumentasi. Status partial berarti ada uraian bisnis untuk sebagian cakupan; belum berarti fitur/AC tersedia. Nama modul berarti pasangan dokumen bisnis dan fitur.

| Sumber | Pokok | Dokumen target | Fokus | Status |
|---|---|---|---|---|
| BP-01 | Konsep/arah | Semua modul; README | Konteks dan proposisi nilai | planned |
| BP-02 | Prinsip | 09-trust, 01-identity; access-data | Bukti, kontrol, manfaat awal | partial: bisnis identitas; cakupan lain planned |
| BP-03 | Masalah | 03-opportunity, 05-agreement, 06-workspace, 08-orchestration | Pencarian sampai hasil | planned |
| BP-04 | Pelanggan/pasar | 01-identity, 10-commercial; decisions | Peran; segmen OPEN | partial: bisnis identitas; cakupan lain planned |
| BP-05 | Posisi/nilai | 02-capability, 03-opportunity, 04-join | Undang mitra yang dikenal | planned |
| BP-06 | Empat sistem | 02–08; integrations-events | Rinci subbagian 6.1–6.4 saat penulisan | partial: bisnis identitas; cakupan lain planned |
| BP-07 | Informasi/graph | 01-identity, 02-capability, 12-insights; domain-model | Relasi dan izin data | partial: bisnis identitas; cakupan lain planned |
| BP-08 | Lifecycle | 03-opportunity, 04-join, 05-agreement, 07-acceptance | State machine terpisah | partial: bisnis identitas; cakupan lain planned |
| BP-09 | Kesepakatan | 05-agreement, 07-acceptance, 10-commercial | Perubahan dan status pembayaran terpisah | partial: bisnis identitas; cakupan lain planned |
| BP-10 | Trust | 09-trust | Bukti sebelum skor | partial: bisnis identitas; cakupan lain planned |
| BP-11 | Contoh | acceptance-scenarios | Proyek A/B/C/D end-to-end | planned |
| BP-12 | Operasi/data | 11-platform-operations; access-data, quality-operations | Dukungan, moderasi, batas data | partial: bisnis identitas; cakupan lain planned |
| BP-13 | MVP | Semua; implementation-backlog | Alur lengkap dan fase fitur | partial: bisnis identitas; cakupan lain planned |
| BP-14 | Ekonomi | 10-commercial | Pendapatan, biaya, retensi, margin | planned |
| BP-15 | Akuisisi | 10-commercial, 11-platform-operations | Pilot, aktivasi, onboarding dan pembayaran | planned |
| BP-16 | Metrik | 12-insights; acceptance-scenarios | Definisi denominator, periode dan sumber | planned |
| BP-17 | Roadmap/AI | 08-orchestration, 12-insights; implementation-backlog | Gerbang fase, persetujuan AI | partial: bisnis identitas; cakupan lain planned |
| BP-18 | Flywheel | 09-trust, 12-insights | Penggunaan ulang dan manfaat jaringan | partial: bisnis identitas; cakupan lain planned |
| BP-19 | Akuntabilitas | 11-platform-operations | Pemilik proses dan keputusan | partial: bisnis identitas; cakupan lain planned |
| BP-20 | Risiko/keputusan | decisions; implementation-backlog | Asumsi dan blocker | partial: bisnis identitas; cakupan lain planned |

## Matriks detail — pembaruan sesi 1

Dokumen sumber BR: [BUS-IDENTITY](../01-business/01-identity.md), bagian 6. Notasi nomor pada kolom BR berarti BR-IDENTITY-NNN; FEAT berarti FEAT-IDENTITY-NNN dan seluruhnya masih **planned** pada bagian 13 dokumen bisnis (belum file fitur). SC berarti SC-IDENTITY-NNN di bagian 12: skenario bisnis Given/When/Then, bukan hasil tes atau AC fitur. Seluruh 22 BR tercakup dalam alokasi turunan; implementasi dan pengujian belum dilakukan.

| Sumber | BR-IDENTITY (tersedia) | FEAT-IDENTITY (planned) | SC-IDENTITY (tersedia) | Fokus |
|---|---|---|---|---|
| BP-02; BP-04; BP-07 | 001, 021 | 001, 006 | 004 | Entitas dan jalur independen |
| BP-04; BP-08; BP-12 | 002, 011, 012, 018 | 004, 006, 008, 010 | 001, 003, 004 | Batas membership/mandat/proyek |
| BP-06 §6.2; BP-09; BP-12 | 003, 009, 010 | 005, 006, 009 | 003 | Konteks dan mandat |
| BP-02; BP-12 | 004, 007, 008, 022 | 001, 003, 004, 005, 006, 009 | 002, 007, 010 | Target undangan dan konflik |
| BP-10; BP-17 | 005, 006, 017 | 002, 005, 008, 010 | 009 | Klaim vs pemeriksaan; bootstrap |
| BP-08; BP-09; BP-12 | 013, 014, 015 | 001, 004, 005, 007, 009, 010 | 005, 008 | Pencabutan, handoff, riwayat |
| BP-12; BP-19 | 016 | 001, 004, 007, 008 | 006 | Admin terakhir dan pemulihan |
| BP-07; BP-12; BP-18 | 019, 020 | 001, 008, 009, 010 | — | Audit dan hak data; AC belum ditulis |

## Matriks fitur dan AC formal
| BP / subbagian | BR-ID dan dokumen | FEAT-ID dan dokumen | AC-ID / skenario | Fase | Status / gap |
|---|---|---|---|---|---|
| BP-02/04/6.2/07/08/09/10/12/13/17/18/19/20, sebagian | BUS-IDENTITY: BR-IDENTITY-001–022 | FEAT-IDENTITY-001–010 dialokasikan; belum ditulis | AC fitur belum tersedia; SC-IDENTITY-001–010 bisnis tersedia | P1 (usulan turunan) | Bisnis identity review-ready; fitur sesi 2; 11 modul bisnis lain planned |

Audit akhir menghitung bagian blueprint yang telah diuraikan, aturan tanpa fitur, fitur tanpa sumber/AC, kontradiksi status/akses, dan keputusan pemblokir. Bagian strategi yang bukan fitur tetap harus punya dokumen bisnis atau catatan konteks. Jangan mengejar persentase dengan menghitung judul sebagai cakupan.


Catatan cakupan: BP-13 dan BP-17 dipakai sebagai dasar fase identitas P1; BP-20 tercatat dalam risiko/keputusan dokumen bisnis. Ini konteks bisnis yang telah diuraikan sebagian, bukan klaim seluruh roadmap/risiko sudah didokumentasikan. BP-16 dirujuk untuk membedakan pendaftaran dari kolaborasi berhasil; metrik lintas produk tetap planned.
