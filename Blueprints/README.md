# Dokumentasi Business Orchestration Network

Status: sesi 1–42 selesai ditulis; seluruh12 pasangan bisnis+fitur dan enam dokumen lintas modul/delivery tersedia sebagai draf untuk tinjauan, belum approved. Pembaruan: 17 November 2026.
Sumber utama: [Blueprint perusahaan](Business_Orchestration_Network.md), baseline blob SHA 430d36693ce8c6e2fae8961ad4f275cfb855a1c6.

## Tujuan dan batas
Menguraikan blueprint menjadi aturan bisnis dan spesifikasi aplikasi yang dapat ditinjau sebelum implementasi. Cakup seluruh kemampuan visi, sambil membedakan MVP, fase lanjutan, dan keputusan terbuka. Kelengkapan dokumen tidak berarti validasi pasar selesai atau siap produksi.

## Urutan membaca
1. Blueprint utama.
2. [Rencana 45 sesi](00-governance/plan.md).
3. [Pemetaan kebutuhan](00-governance/traceability.md).
4. Dokumen bisnis modul, lalu spesifikasi aplikasi modul yang sama.
5. Dokumen lintas modul dan [keputusan terbuka](00-governance/decisions.md).
6. [Progres](00-governance/progress.md).

## Struktur target
- 00-governance/: plan.md, traceability.md, decisions.md, progress.md, templates.md.
- 01-business/: satu file per modul; membahas proses bisnis, aktor, aturan, operasional, ukuran hasil.
- 02-features/: satu file per modul; membahas perilaku aplikasi dan acceptance criteria.
- 03-cross-cutting/: domain-model.md, access-data.md, integrations-events.md, quality-operations.md.
- 04-delivery/: acceptance-scenarios.md, implementation-backlog.md.

## Dokumen modul yang tersedia
- [Bisnis identitas, organisasi, keanggotaan dan kewenangan](01-business/01-identity.md) — review-ready, belum approved. Memuat 22 aturan dan 10 skenario bisnis.

- [Fitur identitas, organisasi dan kewenangan](02-features/01-identity.md) — 10 fitur, 66 kriteria penerimaan; review-ready sebagai draf, seluruh AC belum dieksekusi. Keputusan kebijakan tetap terbuka.

- [Bisnis profil dan jaringan kemampuan](01-business/02-capability.md) — 26 aturan dan 14 skenario bisnis; review-ready sebagai draf bisnis.

- [Fitur profil dan jaringan kemampuan](02-features/02-capability.md) — 10 fitur dan 46 AC, review-ready sebagai draf; belum approved/diuji.

- [Bisnis peluang, pencarian dan seleksi mitra](01-business/03-opportunity.md) — 26 aturan dan 16 skenario bisnis; review-ready sebagai draf bisnis, dipetakan ke 10 fitur/62 AC.

- [Fitur Opportunity](02-features/03-opportunity.md) — 10 fitur dan 62 AC, review-ready sebagai draf; belum approved/diuji. Berikutnya sesi43 rekonsiliasi lintas modul.

- [Bisnis Join](01-business/04-join.md) — 26 BR/20 SC, alur masuk/aktif/perubahan/keluar/ganti peserta, handoff dan dampak akses/histori; review-ready sebagai draf bisnis. Sepuluh fitur/66 AC tersedia pada spesifikasi terpisah, belum diuji.

- [Fitur Join](02-features/04-join.md) — 10 fitur dan 66 AC, seluruh26 aturan memiliki AC langsung; review-ready sebagai draf, belum approved/diimplementasikan/diuji.

- [Bisnis Agreement](01-business/05-agreement.md) — 26 aturan/20 skenario bisnis, review-ready sebagai draf; baseline/komitmen/readiness/komersial/hasil/perubahan/penutupan, dipetakan ke10 fitur/66 AC nyata.

- [Fitur Agreement](02-features/05-agreement.md) — 10 fitur/66 AC, seluruh26 BR memiliki AC langsung dan20 SC dipetakan. Review-ready sebagai draf; belum approved/diimplementasikan/diuji.

- [Bisnis Workspace](01-business/06-workspace.md) — 26 BR/20 SC, dipetakan ke10 fitur/66 AC nyata; review-ready sebagai draf, belum approved.

- [Fitur Workspace](02-features/06-workspace.md) — 10 fitur/66 AC, seluruh26 BR punya AC langsung dan20 SC dipetakan. Tugas/hasil/dokumen/diskusi/jadwal/templat/arsip; review-ready sebagai draf, belum approved/diimplementasikan/diuji.

- [Bisnis Acceptance](01-business/07-acceptance.md) — 28 BR/24 skenario bisnis, dipetakan ke10 fitur/66 AC nyata; review-ready sebagai draf, belum approved.

- [Fitur Acceptance](02-features/07-acceptance.md) — 10 fitur/66 AC; seluruh28 BR memiliki AC langsung dan24 SC dipetakan. Intake/review/putusan/rework/koreksi/close/eligibility; review-ready sebagai draf, belum approved/diimplementasikan/diuji.

- [Bisnis Orchestration](01-business/08-orchestration.md) — 26 BR/20 skenario bisnis; review-ready sebagai draf. Dependensi/readiness/dampak/peringatan/SLA/batas otomasi;10 fitur/66 AC nyata tersedia, belum diuji.

- [Fitur Orchestration](02-features/08-orchestration.md) — 10 fitur/66 AC, seluruh26 BR memiliki AC langsung dan20 SC dipetakan; review-ready sebagai draf, belum approved/diimplementasikan/diuji. P1 sederhana/manual; engine SLA/integrasi/otomasi sesuai fase lanjutan.

- [Bisnis Trust](01-business/09-trust.md) — 32 BR/24 skenario bisnis, review-ready sebagai draf. Bukti/pemeriksaan/konfirmasi/konteks kinerja/ulasan/tanggapan/koreksi/moderasi/banding/izin/Passport/batas skor;10 fitur/66 AC nyata tersedia, seluruh32 BR memiliki AC langsung dan24 SC dipetakan; belum diuji.

- [Fitur Trust](02-features/09-trust.md) — 10 fitur/66 AC, seluruh32 BR memiliki AC langsung dan24 SC dipetakan. Provenance/verification/confirmation/context/review/correction/moderation/appeal/rights/Passport/operations; review-ready sebagai draf, belum approved/diimplementasikan/diuji.

- [Bisnis Commercial](01-business/10-commercial.md) — 32 BR/24 skenario bisnis, review-ready sebagai draf. Langganan/entitlement/metering/penagihan/rekonsiliasi/refund/layanan tambahan/ekonomi; fondasi8 BR/6 SC checkpoint parsial dipertahankan.10 fitur/66 AC nyata tersedia, seluruh32 BR memiliki AC langsung dan24 SC dipetakan; belum diuji.

- [Fitur Commercial](02-features/10-commercial.md) — 10 fitur/66 AC, seluruh32 BR memiliki AC langsung dan24 SC dipetakan. Langganan/entitlement/invoice/reconciliation/services/conditional fee/economics/operations; review-ready sebagai draf, belum approved/diimplementasikan/diuji.

- [Bisnis Platform Operations](01-business/11-platform-operations.md) —30 BR/24 SC; [fitur](02-features/11-platform-operations.md)10 fitur/66 AC, belum approved/diuji.

- [Bisnis Insights](01-business/12-insights.md) —30 BR/24 SC; [fitur](02-features/12-insights.md)10 fitur/46 AC, metrik/graph/rekomendasi/AI sesuai fase, belum approved/diuji.

## Dokumen lintas modul tersedia
- [Model domain](03-cross-cutting/domain-model.md) —42 kelompok entitas/source owner, kardinalitas, waktu/versi dan10 invariant.
- [Akses dan data](03-cross-cutting/access-data.md) —matriks akses/purpose/visibilitas, koreksi/retensi/ekspor dan fixture negatif.
- [Integrasi dan event](03-cross-cutting/integrations-events.md) —kontrak konseptual12 sumber, source/command/event/projection/delivery, unknown/retry/ordering.
- [Kualitas dan operasi](03-cross-cutting/quality-operations.md) —kebutuhan kualitas, degradasi/observabilitas/pemulihan, fixture ber-AC nyata; target angka masih OPEN.

## Delivery dan audit draf tersedia
- [Skenario penerimaan lintas modul](04-delivery/acceptance-scenarios.md) —16 skenario utuh/negatif; belum dijalankan.
- [Backlog implementasi](04-delivery/implementation-backlog.md) —seluruh120 fitur, dependensi/fase/blocker dan estimasi kompleksitas relatif; belum izin coding.
- [Audit draf sesi30](00-governance/draft-audit.md) —330 BR/120 fitur/748 AC unik, cakupan/tautan dan gap; pendalaman31–45 belum selesai, belum approved.

## Pendalaman tersedia
- [Review Identity sesi31](00-governance/reviews/31-identity.md) —66 varian fixture per-AC,8 kelompok race dan4 isu policy pada keputusan OPEN; belum test aplikasi/approval.

## Daftar modul target
| Modul / nama file .md | Cakupan | Bagian blueprint | Fase awal |
|---|---|---|---|
| 01-identity.md | Identitas, organisasi, keanggotaan, kewenangan | 4, 7, 8, 12 | P1 |
| 02-capability.md | Profil kemampuan, kapasitas, portofolio, ketersediaan | 6.1, 7, 10 | P1 |
| 03-opportunity.md | Kebutuhan, peluang, syarat wajib, seleksi, matching | 3, 6.1, 8 | P1 |
| 04-join.md | Undangan, minat, evaluasi, persetujuan, keluar/ganti peserta | 6.2, 8, 9 | P1 |
| 05-agreement.md | Kolaborasi, ruang lingkup, tanggung jawab, ketentuan, perubahan | 8, 9 | P1 |
| 06-workspace.md | Proyek, tugas, dokumen, diskusi, jadwal, templat | 6.3, 7, 11, 13 | P1 |
| 07-acceptance.md | Serah terima, pemeriksaan, perbaikan, penerimaan, penutupan | 6.3, 8, 9, 16 | P1 |
| 08-orchestration.md | Dependensi, dampak keterlambatan, peringatan, SLA, otomasi | 6.4, 11, 13, 17 | P1 sederhana; P2 lanjutan |
| 09-trust.md | Bukti, konfirmasi, ulasan, koreksi, banding, Trust Passport | 2, 7, 10, 12 | P1 bukti dasar; lanjutan bertahap |
| 10-commercial.md | Langganan, paket, entitlement, penagihan, sourcing, ekonomi | 4, 9, 14, 15 | Keputusan paket terbuka; pembayaran kompleks lanjutan |
| 11-platform-operations.md | Onboarding, dukungan, moderasi, eskalasi, akuntabilitas | 12, 15, 19, 20 | P1 operasi dasar |
| 12-insights.md | Metrik, laporan, graph, rekomendasi dan AI Business Orchestrator | 7, 16, 17, 18 | Metrik dasar; AI lanjutan |

Setiap nama file modul di atas dipakai pada 01-business/ dan 02-features/. Folder/file target dibuat saat isinya ditulis; daftar ini bukan klaim seluruh file sudah tersedia.

## Prinsip penulisan
Bahasa Indonesia. Blueprint menjadi sumber arah, keputusan pemilik menjadi sumber penetapan baru. Jelaskan mana ketentuan blueprint, usulan desain, asumsi, atau keputusan pemilik. Detail turunan tidak otomatis mengubah blueprint. Jangan mengarang harga, target SLA, temuan wawancara, integrasi tersedia, atau validitas hukum.
Keanggotaan organisasi berbeda dari akses proyek. Selesai kerja berbeda dari penerimaan hasil dan pembayaran. AI dan skor universal bukan syarat MVP. Bukti privat dipakai sesuai izin.

## Pembaruan pendalaman17 November2026
- [Capability32](00-governance/reviews/32-capability.md):46 varian per-AC dan12 fixture,source baseline dipertahankan;draf review selesai,belum approved/tes aplikasi.
- [Opportunity33](00-governance/reviews/33-opportunity.md):mandatory/preference/privacy/current-basis dan8 fixture awal;review62 AC/seleksi/pembatalan/kohor kini dituntaskan;20 fixture not-run. Pendalaman36–38 kini tersedia;berikutnya39 Trust.

## Pendalaman lanjutan17 November2026
- [Opportunity33](00-governance/reviews/33-opportunity.md):62 baris review dan20 fixture;checkpoint parsial dituntaskan.
- [Join34](00-governance/reviews/34-join.md):66 baris review,16 fixture,gate masuk/aktif/keluar/pengganti/hak.
- [Agreement35](00-governance/reviews/35-agreement.md):66 baris review,12 fixture,baseline/terms/approval/change/finance/usage/close.
Semua review desain belum app execution/approval. Pendalaman36–38 selesai sebagai draf;berikutnya39 Trust,lalu40–45.

## Pendalaman36–38 —17 November2026
- [Workspace36](00-governance/reviews/36-workspace.md):66 varian per-AC,18 fixture,unit kerja/dokumen/templat/progres dan5 gap policy.
- [Acceptance37](00-governance/reviews/37-acceptance.md):66 varian per-AC,18 fixture,putusan/rework/koreksi/close/eligibility dan5 gap policy.
- [Orchestration38](00-governance/reviews/38-orchestration.md):66 baris review/10 area per-fitur,16 fixture,graph/readiness/clock/SLA/otomasi dan5 gap policy.
Baseline330 BR/120 fitur/748 AC tetap;semua belum app execution/approved. Berikutnya39 Trust,sebelum40–45.

## Pendalaman39–40 tersedia
- [Trust39](00-governance/reviews/39-trust.md):66 AC/16 fixture/5 gap,provenance/review/correction/appeal/rights/Passport/score gates.
- [Commercial40](00-governance/reviews/40-commercial.md):66 AC/16 fixture/6 gap,offer/entitlement/meter/invoice/payment/refund/services/fee/economics.
Semua review-design/not-run,44 keputusan OPEN;next41 Operations,sebelum42–45.

## Pendalaman41–42 tersedia
- [Operations41](00-governance/reviews/41-platform-operations.md):66 AC/12 fixture/5 gap,owner danhak berbeda,case-closure/effort/clock/source outcomes terpisah.
- [Insights42](00-governance/reviews/42-insights.md):46 AC/12 fixture/5 gap,contoh BP16 sintetis,definition/cohort/current rights/graph/evaluation/AI phase5.
Semua reviewed-design/not-run,44 DEC OPEN;next43 rekonsiliasi,lalu44–45.
