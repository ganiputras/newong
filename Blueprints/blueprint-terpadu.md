# Blueprint terpadu Business Orchestration Network

[Peta alur dan 120 node fitur](peta-alur.md) menghubungkan 12 modul dengan keputusan alur, aturan bisnis dan kriteria penerimaan.

Draf untuk tinjauan pemilik, 21 November 2026 WIB. Panduan ini menghubungkan [arah produk](Business_Orchestration_Network.md), aturan bisnis, fitur, skenario uji dan urutan pembangunan.

Newong membantu organisasi menemukan kemampuan yang dibutuhkan, membentuk kolaborasi, menjalankan pekerjaan dan membangun kepercayaan dari hasil yang dapat ditelusuri. Peluang dan kapabilitas menghasilkan kandidat. Join dan kesepakatan menetapkan siapa yang bergabung dan apa yang dikerjakan. Workspace dan penerimaan menghasilkan putusan atas hasil. Orkestrasi membaca status dari sistem asal untuk menilai kesiapan dan dampak. Trust, komersial, operasi dan insights mendukung seluruh alur.

## Membaca rancangan per lapisan

Empat sistem inti pada [blueprint perusahaan](Business_Orchestration_Network.md) menggunakan modul berikut. Tabel menunjukkan tanggung jawab utama dan titik pertemuannya. Setiap tautan modul membuka tujuan, kewenangan, alur kerja, data yang diserahkan, pengecualian dan keputusan terbuka.

| Lapisan | Hasil yang diserahkan | Modul yang menjalankan atau mendukungnya |
|---|---|---|
| Talent & Capability Network | Kandidat yang bisa dinilai terhadap kebutuhan tertentu | [Capability](peta-alur.md#m02-capability) memasok penawaran dan [Opportunity](peta-alur.md#m03-opportunity) mencatat seleksi. [Trust](peta-alur.md#m09-trust) menyediakan bukti sesuai izin. |
| Join & Collaboration Layer | Partisipasi, peran serta komitmen efektif per pihak dan paket | [Join](peta-alur.md#m04-join) mencatat keikutsertaan. [Agreement](peta-alur.md#m05-agreement) menetapkan lingkup dan kriteria. [Identity](peta-alur.md#m01-identity) menyediakan konteks wakil dan mandat. |
| Enterprise Operations System | Tugas, kiriman berversi dan putusan atas hasil | [Workspace](peta-alur.md#m06-workspace) menangani pekerjaan. [Acceptance](peta-alur.md#m07-acceptance) memeriksa hasil berdasarkan Agreement. |
| Intercompany Orchestrator | Penilaian kesiapan pekerjaan berikutnya dan tindak lanjut hambatan lintas pihak | [Orchestration](peta-alur.md#m08-orchestration) membandingkan syarat pada Agreement dengan bukti dari Workspace. Pemilik pekerjaan menangani masukan yang masih kurang. |
| Fungsi pendukung lintas sistem | Catatan layanan, penanganan masalah dan pelaporan | [Commercial](peta-alur.md#m10-commercial) mengelola layanan dan tagihan platform. [Platform Operations](peta-alur.md#m11-platform-operations) meneruskan masalah ke pemilik keputusan. [Insights](peta-alur.md#m12-insights) menghitung metrik dari sumber yang sah. |

## Alur kerja utuh

| Langkah | Masukan dan kewenangan | Keluaran untuk tahap berikutnya | Penanganan pengecualian |
|---|---|---|---|
| Siapkan organisasi | Akun, organisasi dan kewenangan yang bisa diperiksa | Wakil dengan cakupan tindakan jelas | Tahan tindakan yang membutuhkan mandat jika mandat belum sah. |
| Buat kebutuhan dan cari mitra | Wakil yang berwenang, paket kerja dan kriteria wajib | Kebutuhan berversi dan kandidat yang dinilai pada lingkupnya | Pisahkan syarat gagal dan syarat belum diketahui. Klarifikasi sebelum memilih. |
| Bentuk kerja sama | Undangan, keputusan pihak dan versi kesepakatan | Partisipasi Join, lingkup efektif dan akses proyek yang sesuai | Periksa syarat aktivasi partisipasi pada paketnya. Jika partisipasi sudah aktif tetapi izin berkas masih tertunda, tahan aksi berkas dan teruskan kekurangan izin kepada pengelola akses. |
| Kerjakan dan serahkan | Lingkup efektif, akses proyek, pembagian tugas dan dependensi | Tugas tercatat selesai dan versi hasil diserahkan untuk diperiksa | Tandai dampak keterlambatan. Perubahan lingkup mengikuti persetujuan pada versi yang terdampak. |
| Terima atau minta revisi | Versi hasil, kriteria dan pemberi putusan berwenang | Putusan penerimaan untuk lingkup dan versi tertentu | Catat alasan perbaikan atau penolakan, lalu periksa versi baru pada siklus tertaut. |
| Tutup dan gunakan ulang | Putusan sumber, kewajiban terbuka dan izin penggunaan | Status penutupan, bukti berizin dan data pengukuran bersumber | Pertahankan kewajiban dan status pembayaran yang masih terbuka. Tahan publikasi jika izin tidak berlaku. |

Keanggotaan organisasi, mandat, partisipasi dan akses proyek diperiksa terpisah. Status tugas selesai, hasil diserahkan, hasil diterima dan pembayaran mengikuti sumber masing-masing. Jika hasil tindakan belum pasti, rekonsiliasi ID aksi dan versi sumber sebelum mengulang tindakan. Pengiriman pemberitahuan punya status tersendiri. [Rekonsiliasi lintas modul](00-governance/reviews/43-cross-module.md) · [Walkthrough](00-governance/reviews/44-walkthrough.md)

## Modul, keluaran dan skenario

| Modul | Aturan bisnis | Spesifikasi | Keluaran utama | Skenario DEL |
|---|---|---|---|---|
| 01-identity | [Bisnis](01-business/01-identity.md) | [Fitur](02-features/01-identity.md) | Organisasi, keanggotaan dan mandat | 03/04/12 |
| 02-capability | [Bisnis](01-business/02-capability.md) | [Fitur](02-features/02-capability.md) | Penawaran, bukti dan kapasitas | 02/08 |
| 03-opportunity | [Bisnis](01-business/03-opportunity.md) | [Fitur](02-features/03-opportunity.md) | Kebutuhan berversi dan kandidat | 01/02 |
| 04-join | [Bisnis](01-business/04-join.md) | [Fitur](02-features/04-join.md) | Persetujuan partisipasi dan akses proyek | 01/04 |
| 05-agreement | [Bisnis](01-business/05-agreement.md) | [Fitur](02-features/05-agreement.md) | Lingkup, tanggung jawab dan ketentuan efektif | 05/06 |
| 06-workspace | [Bisnis](01-business/06-workspace.md) | [Fitur](02-features/06-workspace.md) | Tugas, dokumen, jadwal dan hasil yang diserahkan | 05/06 |
| 07-acceptance | [Bisnis](01-business/07-acceptance.md) | [Fitur](02-features/07-acceptance.md) | Putusan atas hasil, revisi dan penutupan | 05/06 |
| 08-orchestration | [Bisnis](01-business/08-orchestration.md) | [Fitur](02-features/08-orchestration.md) | Kesiapan dependensi, dampak dan tindak lanjut | 07/16 |
| 09-trust | [Bisnis](01-business/09-trust.md) | [Fitur](02-features/09-trust.md) | Bukti, konfirmasi dan publikasi berizin | 08/12 |
| 10-commercial | [Bisnis](01-business/10-commercial.md) | [Fitur](02-features/10-commercial.md) | Hak layanan, tagihan dan rekonsiliasi | 09/10 |
| 11-platform-operations | [Bisnis](01-business/11-platform-operations.md) | [Fitur](02-features/11-platform-operations.md) | Bantuan, eskalasi dan pemulihan | 11/12/16 |
| 12-insights | [Bisnis](01-business/12-insights.md) | [Fitur](02-features/12-insights.md) | Metrik bersumber, evaluasi dan penggunaan ulang | 13/14/15 |

Mulai dari [peta BP-01–20](00-governance/traceability.md), ikuti BR dan FEAT ke AC yang berlaku, lalu gunakan [16 skenario DEL](04-delivery/acceptance-scenarios.md) untuk menelusuri lintas modul. BP-01, BP-03 dan BP-11 merupakan konteks nonfitur.

## Kontrak lintas modul

- [Model domain](03-cross-cutting/domain-model.md) mengatur entitas, versi dan pemilik status.
- [Akses dan data](03-cross-cutting/access-data.md) menjelaskan siapa yang boleh melakukan tindakan dan kapan izin diperiksa kembali.
- [Integrasi dan event](03-cross-cutting/integrations-events.md) memisahkan hasil bisnis, data turunan dan pengiriman serta mengatur pemulihan hasil yang belum pasti.
- [Kualitas dan operasi](03-cross-cutting/quality-operations.md) mengatur observabilitas, cara menangani kegagalan, pemulihan dan bukti uji.

## Dari draf ke pembangunan

1. Tetapkan segmen, pembeli, cakupan MVP dan kriteria pilot melalui DEC-001–003. Usulan awal adalah satu proyek integrasi perangkat lunak B2B dengan mitra dikenal. Tinjau juga mandat, izin data dan kewenangan menerima hasil untuk alur itu. [Usulan MVP](04-delivery/mvp-proposal.md) · [Register lengkap](00-governance/decisions.md) · [Form keputusan](00-governance/owner-review.md)
2. Bangun fondasi identitas, kewenangan, data berversi dan audit bersama alur pertama. Lanjutkan peluang, Join, kesepakatan, workspace, penerimaan dan penggunaan ulang berizin. [Backlog implementasi](04-delivery/implementation-backlog.md)
3. Jalankan AC yang sesuai fase, skenario DEL dan pemeriksaan kualitas. Catat versi, data uji, hasil aktual dan masalah terbuka sebelum pilot. Keputusan melanjutkan mengikuti bukti pilot dan persetujuan pemilik.
4. Perluas pendapatan dan orkestrasi mengikuti gerbang BP-17. Skor universal mengikuti kesiapan bukti dan metodologi. Pembayaran kompleks mengikuti keputusan fase dan kesiapan penyedia layanan. AI masuk fase 5.

Cakupan dokumentasi 45 paket, 12 pasangan modul, 330 aturan bisnis, 120 fitur dan 748 kriteria penerimaan. Seluruh 44 keputusan masih terbuka dan 748 kriteria belum dijalankan di aplikasi. [Audit kesiapan](00-governance/final-audit.md) · [Checkpoint](00-governance/progress.md)

## Detail penerapan MVP

[Detail penerapan MVP](04-delivery/mvp-detail.md) menjabarkan layar, data, pemeriksaan kewenangan, perubahan status dan delapan skenario uji untuk kebutuhan hingga penggunaan ulang.

[Detail penagihan, sengketa, pemulihan dan metrik](04-delivery/commercial-operations-metrics.md) melanjutkan alur inti dengan pencatatan dana, pembagian kasus dan evaluasi hasil.

[Verifikasi rilis](04-delivery/release-verification.md) menghubungkan fase BP-17, skenario DEL, pemeriksaan kualitas dan bukti untuk menilai kesiapan.

[Lembar keputusan pemilik](00-governance/decision-workbook.md) menyatukan rekomendasi dan bukti yang perlu ditinjau untuk seluruh 44 keputusan.

[Paket pelaksanaan MVP](04-delivery/mvp-execution.md) menaut langkah pembangunan dan simulasi meja ke bukti yang harus dikumpulkan untuk evaluasi rilis.

## Daftar dokumen

- [00-governance/decision-workbook.md](00-governance/decision-workbook.md)
- [00-governance/decisions.md](00-governance/decisions.md)
- [00-governance/draft-audit.md](00-governance/draft-audit.md)
- [00-governance/final-audit.md](00-governance/final-audit.md)
- [00-governance/owner-review.md](00-governance/owner-review.md)
- [00-governance/plan.md](00-governance/plan.md)
- [00-governance/progress.md](00-governance/progress.md)
- [00-governance/reviews/31-identity.md](00-governance/reviews/31-identity.md)
- [00-governance/reviews/32-capability.md](00-governance/reviews/32-capability.md)
- [00-governance/reviews/33-opportunity.md](00-governance/reviews/33-opportunity.md)
- [00-governance/reviews/34-join.md](00-governance/reviews/34-join.md)
- [00-governance/reviews/35-agreement.md](00-governance/reviews/35-agreement.md)
- [00-governance/reviews/36-workspace.md](00-governance/reviews/36-workspace.md)
- [00-governance/reviews/37-acceptance.md](00-governance/reviews/37-acceptance.md)
- [00-governance/reviews/38-orchestration.md](00-governance/reviews/38-orchestration.md)
- [00-governance/reviews/39-trust.md](00-governance/reviews/39-trust.md)
- [00-governance/reviews/40-commercial.md](00-governance/reviews/40-commercial.md)
- [00-governance/reviews/41-platform-operations.md](00-governance/reviews/41-platform-operations.md)
- [00-governance/reviews/42-insights.md](00-governance/reviews/42-insights.md)
- [00-governance/reviews/43-cross-module.md](00-governance/reviews/43-cross-module.md)
- [00-governance/reviews/44-walkthrough.md](00-governance/reviews/44-walkthrough.md)
- [00-governance/templates.md](00-governance/templates.md)
- [00-governance/traceability.md](00-governance/traceability.md)
- [01-business/01-identity.md](01-business/01-identity.md)
- [01-business/02-capability.md](01-business/02-capability.md)
- [01-business/03-opportunity.md](01-business/03-opportunity.md)
- [01-business/04-join.md](01-business/04-join.md)
- [01-business/05-agreement.md](01-business/05-agreement.md)
- [01-business/06-workspace.md](01-business/06-workspace.md)
- [01-business/07-acceptance.md](01-business/07-acceptance.md)
- [01-business/08-orchestration.md](01-business/08-orchestration.md)
- [01-business/09-trust.md](01-business/09-trust.md)
- [01-business/10-commercial.md](01-business/10-commercial.md)
- [01-business/11-platform-operations.md](01-business/11-platform-operations.md)
- [01-business/12-insights.md](01-business/12-insights.md)
- [02-features/01-identity.md](02-features/01-identity.md)
- [02-features/02-capability.md](02-features/02-capability.md)
- [02-features/03-opportunity.md](02-features/03-opportunity.md)
- [02-features/04-join.md](02-features/04-join.md)
- [02-features/05-agreement.md](02-features/05-agreement.md)
- [02-features/06-workspace.md](02-features/06-workspace.md)
- [02-features/07-acceptance.md](02-features/07-acceptance.md)
- [02-features/08-orchestration.md](02-features/08-orchestration.md)
- [02-features/09-trust.md](02-features/09-trust.md)
- [02-features/10-commercial.md](02-features/10-commercial.md)
- [02-features/11-platform-operations.md](02-features/11-platform-operations.md)
- [02-features/12-insights.md](02-features/12-insights.md)
- [03-cross-cutting/access-data.md](03-cross-cutting/access-data.md)
- [03-cross-cutting/domain-model.md](03-cross-cutting/domain-model.md)
- [03-cross-cutting/integrations-events.md](03-cross-cutting/integrations-events.md)
- [03-cross-cutting/quality-operations.md](03-cross-cutting/quality-operations.md)
- [04-delivery/acceptance-scenarios.md](04-delivery/acceptance-scenarios.md)
- [04-delivery/commercial-operations-metrics.md](04-delivery/commercial-operations-metrics.md)
- [04-delivery/implementation-backlog.md](04-delivery/implementation-backlog.md)
- [04-delivery/mvp-detail.md](04-delivery/mvp-detail.md)
- [04-delivery/mvp-execution.md](04-delivery/mvp-execution.md)
- [04-delivery/mvp-proposal.md](04-delivery/mvp-proposal.md)
- [04-delivery/release-verification.md](04-delivery/release-verification.md)
- [Business_Orchestration_Network.md](Business_Orchestration_Network.md)
- [README.md](README.md)
- [peta-alur.md](peta-alur.md)
- [Presentasi proyek Newong](presentasi-blueprint.md)
- [blueprint-terpadu.md](blueprint-terpadu.md)
