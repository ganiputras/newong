# DELIVERY-IMPLEMENTATION-BACKLOG — Urutan pembangunan dan blocker

**Cara memilih pekerjaan pertama.** Mulailah dengan satu tindakan pengguna dalam lingkup rilis yang dipilih, misalnya menyerahkan satu versi hasil kepada pemeriksa. Telusuri fitur sumber, identitas pelaksana dan pemeriksa, izin berkas, versi kesepakatan, dan bukti kiriman. Pisahkan pekerjaan yang dapat disiapkan sekarang dari pekerjaan yang menunggu kebijakan pemilik. Sebelum menutup item implementasi, cocokkan perilaku aktual dengan kriteria penerimaan dan simpan bukti untuk jalur berhasil serta jalur ditolak.

| Metadata | Nilai |
|---|---|
| Status |review-ready draf backlog sesi29, belum approved/komitmen estimasi/izin coding |
| Tanggal |17 November2026 WIB |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) BP-01–20, terutama BP-13/17/19/20; semua12 pasangan [README](../README.md) dan enam lintas/delivery |
| Snapshot |main11ebfc09214df1b99fd61af64c3b7eed8793cf0c; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Dependensi |[model](../03-cross-cutting/domain-model.md), [akses](../03-cross-cutting/access-data.md), [event](../03-cross-cutting/integrations-events.md), [kualitas](../03-cross-cutting/quality-operations.md), [skenario](acceptance-scenarios.md), [keputusan](../00-governance/decisions.md) |
| Isi |120 FEAT aktual dipetakan ke12 paket modul; fondasi/rilis/evaluasi terpisah;748 AC formal dan16 DEL belum dieksekusi |
| Keputusan |DEC-001–044 OPEN, belum approved pemilik; aplikasi di luar scope izin dokumentasi |

## 1. Cara memakai backlog
Ini usulan U urutan implementasi, bukan instruksi mulai coding. Source BR/FEAT/AC menjadi acceptance scope, bukan nama backlog mengganti requirements. Approval pemilik atas paket/phase/policy yang berdampak diperlukan sebelum menyebut ready-to-build. Diam bukan persetujuan. B=arah BP-13/17; A=contoh proyek BP-11, segmen belum dipilih.

Perkiraan **relatif** S/M/L/XL di bawah adalah asumsi kompleksitas/dependensi, bukan hari/orang/jam/harga atau estimasi tervalidasi. Tim/stack/reuse/workload/policy/model/vendor belum ditentukan; konversi ke kalender dan biaya belum dapat dipertanggungjawabkan. Re-estimate setelah decisions/scope/design/test strategy disetujui. Anggaran60 menit/run adalah investigasi dokumentasi, bukan waktu membangun aplikasi.

Status paket sekarang: specified, blocked-for-production-policy/validation; tidak ada development/test/deployment actual. Draft UI/data/schema proposal boleh dipersiapkan kelak dalam izin terpisah, tanpa mengarang source policy sebagai approved.

## 2. Fondasi lebih dahulu
| ID U | Hasil implementasi yang dibutuhkan kelak | Dependensi | Estimasi relatif / asumsi | Exit evidence |
|---|---|---|---|---|
| BL-F01 |Actor/context/party/membership/mandate/resource-purpose authority dan safe denial|DEC-006/007/011/012; Identity/access-data|XL, lintas semua mutasi/reads, auth/roles belum dipilih|Identity+negative DEL03/04/12, reviewer approve policy dan source rights tests|
| BL-F02 |Stable domain IDs/version/source ownership/data separation|Domain-model/authority/policy cardinality|L, konseptual ke physical schema belum dipilih|No row/name merge, current revisions/terminal grant history, mapped entities|
| BL-F03 |Logical action/revision/conflict/audit/source certainty/projection-delivery separation|F01/F02; DEC-008/009/032|XL, durability/reconcile/transport belum dipilih|DEL16, source/audit failure/unknown/stale/duplicate tests, no double effect|
| BL-F04 |Policy/phase/quality/observability/recovery guard dan UI states|F01/F02/F03; quality-operations/DEC-008/039–044|L, targets/workload/recovery parameters OPEN|Quality Q01–12 evidence, empty/loading/unknown/denied/conflict UI, no production claims tanpa proof|
| BL-F05 |Controlled data fixtures/protocol/privacy/safe export|F01/F03; access-data/DEL|M, fixture bukan legal policy produksi|Versioned synthetic A/B/C/D, expected states/current rights, run evidence format|
| BL-F06 |Release/pilot review dan go/no-go owner|F01–05+vertical slice; DEC-001–004/029|L, customer scope/value criteria belum dipilih|Owner approval tercatat, observed outcomes/cost jika pilot nyata kelak, bukan dokumen dianggap validated|

F01/F02/F03 adalah kemampuan lintas yang dibangun bertahap bersama source Identity, bukan semua proyek menunggu engine global selesai. Reference source/proposal contract cukup untuk memulai vertical slice terkontrol; cannot bypass authority atau membuat source outcome fiktif.

## 3. Paket12 modul dan120 fitur aktual
Setiap FEAT pada daftar mengacu spec linked, BR/AC di dalamnya. Semua10 fitur setiap modul terdaftar tepat sekali pada kolom baseline/lifecycle/lanjutan. **Baseline di sini berarti paket record/guard/manual minimum, bukan semua kemampuan di dalam FEAT otomatis P1.** Phase overrides §4 mengikat. AC bersama tiap modul juga wajib applicable; bukan hanya AC per fitur.
| ID U / owner fungsi | Sumber FEAT | Paket awal source/record/manual | Lifecycle/exception | Kandidat lanjutan | Dependensi | Blocker |
|---|---|---|---|---|---|---|
| BL-M01 / undefined | [IDENTITY](../02-features/01-identity.md) | FEAT-IDENTITY-001, FEAT-IDENTITY-002, FEAT-IDENTITY-003, FEAT-IDENTITY-004, FEAT-IDENTITY-005, FEAT-IDENTITY-006 | FEAT-IDENTITY-007, FEAT-IDENTITY-008, FEAT-IDENTITY-009, FEAT-IDENTITY-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | BL-F01/F02/F03 | DEC-006/007/011/012 |
| BL-M02 / undefined | [CAPABILITY](../02-features/02-capability.md) | FEAT-CAPABILITY-001, FEAT-CAPABILITY-002, FEAT-CAPABILITY-003, FEAT-CAPABILITY-004, FEAT-CAPABILITY-007, FEAT-CAPABILITY-008, FEAT-CAPABILITY-009 | FEAT-CAPABILITY-005, FEAT-CAPABILITY-006, FEAT-CAPABILITY-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | BL-F01/F02; Identity current authority | DEC-013/014/015/005/007 |
| BL-M03 / undefined | [OPPORTUNITY](../02-features/03-opportunity.md) | FEAT-OPPORTUNITY-001, FEAT-OPPORTUNITY-002, FEAT-OPPORTUNITY-003, FEAT-OPPORTUNITY-004, FEAT-OPPORTUNITY-005, FEAT-OPPORTUNITY-006 | FEAT-OPPORTUNITY-007, FEAT-OPPORTUNITY-008, FEAT-OPPORTUNITY-009, FEAT-OPPORTUNITY-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Capability source; Identity; BL-F03 | DEC-016/017/018 |
| BL-M04 / undefined | [JOIN](../02-features/04-join.md) | FEAT-JOIN-001, FEAT-JOIN-002, FEAT-JOIN-003, FEAT-JOIN-004, FEAT-JOIN-005 | FEAT-JOIN-006, FEAT-JOIN-007, FEAT-JOIN-008, FEAT-JOIN-009, FEAT-JOIN-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Opportunity proposal; Agreement terms preparation; Identity current authority | DEC-019/020/006/021 |
| BL-M05 / undefined | [AGREEMENT](../02-features/05-agreement.md) | FEAT-AGREEMENT-001, FEAT-AGREEMENT-002, FEAT-AGREEMENT-003, FEAT-AGREEMENT-004, FEAT-AGREEMENT-005, FEAT-AGREEMENT-006 | FEAT-AGREEMENT-007, FEAT-AGREEMENT-008, FEAT-AGREEMENT-009, FEAT-AGREEMENT-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Identity party/mandate; Join participant proposals, bukan semua active | DEC-021/022/023 |
| BL-M06 / undefined | [WORKSPACE](../02-features/06-workspace.md) | FEAT-WORKSPACE-001, FEAT-WORKSPACE-002, FEAT-WORKSPACE-003, FEAT-WORKSPACE-004, FEAT-WORKSPACE-005, FEAT-WORKSPACE-006, FEAT-WORKSPACE-007 | FEAT-WORKSPACE-008, FEAT-WORKSPACE-009, FEAT-WORKSPACE-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Agreement scope/criteria; Join active/gate resource rights untuk execution | DEC-024/025/026 |
| BL-M07 / undefined | [ACCEPTANCE](../02-features/07-acceptance.md) | FEAT-ACCEPTANCE-001, FEAT-ACCEPTANCE-002, FEAT-ACCEPTANCE-003, FEAT-ACCEPTANCE-004, FEAT-ACCEPTANCE-005 | FEAT-ACCEPTANCE-006, FEAT-ACCEPTANCE-007, FEAT-ACCEPTANCE-008, FEAT-ACCEPTANCE-009, FEAT-ACCEPTANCE-010 | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Agreement criteria/authority; Workspace submission manifest | DEC-027/028/029 |
| BL-M08 / undefined | [ORCHESTRATION](../02-features/08-orchestration.md) | FEAT-ORCHESTRATION-001, FEAT-ORCHESTRATION-002, FEAT-ORCHESTRATION-003, FEAT-ORCHESTRATION-004, FEAT-ORCHESTRATION-005, FEAT-ORCHESTRATION-006, FEAT-ORCHESTRATION-008, FEAT-ORCHESTRATION-010 | Rinci di FEAT baseline, bukan exception dihilangkan | FEAT-ORCHESTRATION-007, FEAT-ORCHESTRATION-009 | Workspace actual/Acceptance source/Agreement condition; BL-F03/F04 | DEC-030/031/032 |
| BL-M09 / undefined | [TRUST](../02-features/09-trust.md) | FEAT-TRUST-001, FEAT-TRUST-002, FEAT-TRUST-003, FEAT-TRUST-004, FEAT-TRUST-005, FEAT-TRUST-006, FEAT-TRUST-007, FEAT-TRUST-008, FEAT-TRUST-009, FEAT-TRUST-010 | Rinci di FEAT baseline, bukan exception dihilangkan | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Identity/Capability/source Acceptance/context/rights; Operations case | DEC-033/034/035/005/007 |
| BL-M10 / undefined | [COMMERCIAL](../02-features/10-commercial.md) | FEAT-COMMERCIAL-001, FEAT-COMMERCIAL-002, FEAT-COMMERCIAL-003, FEAT-COMMERCIAL-004, FEAT-COMMERCIAL-005, FEAT-COMMERCIAL-006, FEAT-COMMERCIAL-007, FEAT-COMMERCIAL-009, FEAT-COMMERCIAL-010 | Rinci di FEAT baseline, bukan exception dihilangkan | FEAT-COMMERCIAL-008 | Identity customer/payer/mandate; source terms/meter/finance; BL-F03 | DEC-036/037/038/004/007 |
| BL-M11 / undefined | [PLATFORM-OPERATIONS](../02-features/11-platform-operations.md) | FEAT-PLATFORM-OPERATIONS-001, FEAT-PLATFORM-OPERATIONS-002, FEAT-PLATFORM-OPERATIONS-003, FEAT-PLATFORM-OPERATIONS-004, FEAT-PLATFORM-OPERATIONS-005, FEAT-PLATFORM-OPERATIONS-006, FEAT-PLATFORM-OPERATIONS-007, FEAT-PLATFORM-OPERATIONS-008, FEAT-PLATFORM-OPERATIONS-009, FEAT-PLATFORM-OPERATIONS-010 | Rinci di FEAT baseline, bukan exception dihilangkan | Lihat phase overrides, jangan menganggap seluruh FEAT otomatis MVP | Identity/access; source domain refs, bukan permission universal; BL-F03/F04 | DEC-039/040/041 |
| BL-M12 / undefined | [INSIGHTS](../02-features/12-insights.md) | FEAT-INSIGHTS-001, FEAT-INSIGHTS-002, FEAT-INSIGHTS-003, FEAT-INSIGHTS-004, FEAT-INSIGHTS-005, FEAT-INSIGHTS-010 | Rinci di FEAT baseline, bukan exception dihilangkan | FEAT-INSIGHTS-006, FEAT-INSIGHTS-007, FEAT-INSIGHTS-008, FEAT-INSIGHTS-009 | Definition/source rights/version/coverage semua domain; BL-F03/F04 | DEC-042/043/044 |

### Kompleksitas dan exit per paket
| Paket | Estimasi relatif U dan asumsi | Bukti exit kelak |
|---|---|---|
| BL-M01 Identity |XL; multi-org/mandate/recovery/revoke race, role policy belum sah|AC Identity001–066 +DEL03/04/12/16, last-admin/terminal grants/current rights|
| BL-M02 Capability |L; pool/freshness/permission/evidence source, limited taxonomy belum dipilih|AC Capability001–046 +DEL02/03/08/14, no false available/reserve|
| BL-M03 Opportunity |L; mandatory/criteria/version/admission/selection authority belum final|AC Opportunity001–062 +DEL01/02/05/14, required versus preferred/unknown|
| BL-M04 Join |XL; approval/acceptance/activation/grants/exit/replacement banyak gates|AC Join001–066 +DEL01/04/05, source transitions dan revoke/handoff|
| BL-M05 Agreement |XL; baseline/affected-party/change/compensation/use terms belum sah|AC Agreement001–066 +DEL01/05/06, tiada payment/legal/ownership default|
| BL-M06 Workspace |L; result/docs/versions/discussion/schedule/templating sanitized|AC Workspace001–066 +DEL01/05/06/07/12, done≠accepted|
| BL-M07 Acceptance |XL; authority/criteria/cycles/partial/correction/closure|AC Acceptance001–066 +DEL01/05/06/13, source confirmed scope dan money terpisah|
| BL-M08 Orchestration |L dasar, XL engine lanjut; graph/conditions/clock/ordering belum dipilih|AC Orchestration001–066 applicable phase +DEL07/16, no auto-shift/clock pause|
| BL-M09 Trust |L manual/source, XL methodology/scale; rights/standing/conflict policy|AC Trust001–066 applicable phase +DEL08/12/14, report≠verdict/bayar≠rating|
| BL-M10 Commercial |XL; finance/source certainty/meter/version/cancel/refund banyak pilihan|AC Commercial001–066 applicable phase +DEL09/10/13/16, no double money/auto ACL|
| BL-M11 Operations |L; case/source owner/privacy/handoff/banding/effort, manual P1|AC Operations001–066 +DEL02/04/08/11/12/16, close≠accepted/NSM|
| BL-M12 Insights |L metrik/source, XL AI/eksperimen; data rights/definitions/model boundary belum sah|AC Insights001–046 applicable phase +DEL13/14/15/16, BP-16 unique/source rights|

Rentang AC memakai prefix lengkap modul dari link sumber; Operations berarti PLATFORM-OPERATIONS. Tidak ada AC tidak eligible phase dipaksa dijalankan sebagai MVP. Paket implementasi dipecah lebih kecil saat scope/policy/owner disetujui, bukan estimasi relatif dikonversi sendiri menjadi tanggal.

## 4. Phase overrides wajib
| Source fitur | Irisan P1/MVP U | Irisan lanjutan/gate |
|---|---|---|
| Orchestration001–006/008/010 |Dependensi/receipt/impact/tindak lanjut/riwayat sederhana/manual|Graph/analysis/propagation/escalation engines lebih lengkap P2/fase4 sesuai kesiapan|
| Orchestration007/009 |Reference terms/guard/unknown reconciliation dasar yang needed|Engine SLA/workflow/integrasi fase4; AI/intelijen fase5, no penalty default|
| Trust001–010 |Provenance/basic review/feedback/correction/permissions/manual case, ringkasan evidence|Verifikasi lanjut fase3, score universal setelah bukti/metode; Passport lanjutan bertahap; bukan paid rating|
| Commercial001–005/009/010 |Source offers/entitlement guard/invoice evidence/manual reconciliation/cost/audit|Harga/paket produksi approval+kesiapan fase3; automated billing/dunning/complex payment bukan assumed|
| Commercial006/007 |Layanan manual hanya scope/capacity/authority sah|Integrasi/maintenance/kelola tidak claim tersedia, service outcome bukan outcome project guaranteed|
| Commercial008 |Spesifikasi terms/event/source/gates|Fee eksperimen hanya measurable trigger/terms sah, financial execution partner/phase lanjut|
| Insights001–005/010 |Metrik manual/source/coverage/NSM/rights dasar|Pipeline scale/analitik mendalam sesuai kualitas data/kesiapan|
| Insights006/007 |Source links/pencarian criteria sederhana memakai Opportunity|Graph/discovery/recommendation lanjut setelah purpose/disclosure/source/method gate, no universal score|
| Insights008 |Draf protocol/baseline/guard/evaluasi U boleh dipersiapkan|Experiment nyata hanya policy/rights/fase/owner dan observed evidence, tanpa uplift rekaan|
| Insights009 |Dokumentasi rencana/constraints/guard, bukan model service MVP|AI Business Orchestrator fase5, model/vendor boundary approved dan human domain approval|

Phase bukan label membenarkan bypass policy; mandatory source rights/authority/audit berlaku sejak MVP. Semua fitur diperinci full vision, implementasi potongan harus mencatat deferred acceptance scope dan tetap tidak mengurangi safety/invariant diam-diam.

## 5. Urutan vertical slice dan mencegah dependensi melingkar
1. **Fokus/policy/fixture:** pemilik memilih segmen/pembeli/MVP/pilot criteria dan authority minimum DEC-001–003/006/007/011/012. Teknologi menilai F01–F05/source contracts.
2. **Identity + Capability + case dasar:** actor/org/independen/mandate/resource rights, limited taxonomy/source claims/freshness; Operations intake/owner/help/effort. Trust basic provenance mendukung, bukan harus score/graph lengkap dulu.
3. **Opportunity→Join proposal→Agreement draft/approval:** kebutuhan/mandatory/source candidates/known invite; terms disiapkan/diapprove dari proposal participants. Agreement efektif dapat mendahului Join active; activation lalu cek role/terms/rights. Jangan menunggu semua active sebelum terms bisa dibuat.
4. **Workspace→Acceptance→simple readiness:** scope/roles/tasks/docs/submission/criteria/review/putusan/correction. Orchestration simple conditions memakai source evidence, engine workflow tidak dibutuhkan untuk memulai source gate.
5. **Evidence/reuse/NSM/operating cost:** Trust source-based experience/feedback/rights, Insights unique BP-16/cohort/basic economics dan Operations backlog/effort. NSM dari source confirmed scope, bukan ticket/payment.
6. **Commercial controlled offering:** pilih terms/pricing/meter/source evidence/standing/reconcile sesuai DEC-004/036–038; P1 source refs/guard boleh membantu, rilis berbayar perlu kesiapan/approval. Complex financial execution tidak jadi gate seluruh core collaboration.
7. **Perluasan bertahap:** verification/paid reporting sesuai fase3; orchestration engines/integrations fase4; recommendation/AI fase5 setelah baseline/source-rights/data quality/eval. Score universal setelah bukti/metode, bukan sekadar semua halaman tersedia.
8. **Go/no-go:** actual test evidence/Q/DEL and owner review, observed customer value/cost/pilot jika dijalankan kelak. Tidak ada aplikasi dibangun/diuji di sesi dokumentasi ini.

[Paket pelaksanaan MVP](mvp-execution.md) menyediakan urutan kerja dengan contoh data, kasus gagal dan bukti untuk irisan pertama.

## 6. Definisi ready dan done implementasi (usulan, belum disahkan)
Ready: source BR/FEAT/AC current dan phase scope eksplisit; owner/authority/policy minimum blocker resolved untuk aksi terkait; data rights/definition/unit/source contract tersedia; desain/fixture/risk+quality targets dipilih; approval scope tercatat. Draft-only status tidak ready production.

Done: implemented behavior dalam scope authorized, AC positif/negatif applicable dijalankan dengan bukti actual; cross DEL/Q relevan passed atau unresolved defects/gates blocking dicatat; source-effect certainty/current rights/audit/recovery/export terverifikasi; operator docs/owner/cost/quality/cutoff diketahui; pemilik menerima rilis. Deferred phase bukan test passed. Security/legal/performance/customer validation tidak diklaim hanya dari dokumentasi.

Gunakan [matriks verifikasi rilis](release-verification.md) untuk menghubungkan irisan fitur ke DEL/Q dan merekam bukti. P1 pada backlog merujuk MVP kolaborasi pada fase 2 BP-17.

Untuk perubahan cakupan ini, jalankan urutan: konteks pihak dan akses → publikasi serta pengajuan atau undangan → Join dan Agreement → tugas, hambatan dan kiriman → penerimaan serta pelaporan. Jika opsi penemuan mandiri dipilih, tambahkan daftar berizin setelah publikasi dan sebelum pengajuan. Pemberitahuan berbasis preferensi adalah paket terpisah bila dipilih. Jika individu sebagai pemberi masuk rilis, gunakan skenario terkait pada setiap sambungan yang bergantung pada identitas pihak. [Pilihan pilot](mvp-proposal.md#pilihan-cakupan-pilot-untuk-pemilik) · [Pemeriksaan sebelum pembangunan](release-verification.md#kesiapan-sebelum-pembangunan)

## 7. Prioritas keputusan
| Urutan | Keputusan | Pemilik fungsi / rekomendasi |
|---|---|---|
| A |DEC-001–003/006/007/011/012|Pemilik produk/akses/customer scope: segmen/pembeli/MVP/authority/data/recovery minimum; pilih scope kecil terukur, bukan semua industri|
| B |DEC-013–029|Pemilik tiap workflow/party: catalog/units/criteria/Join/terms/task/results/close/eligibility; keputusan source terpisah dan ber-version|
| C |DEC-008/009/030–035/039–041|Teknologi/ops/Trust/source owners: quality/ordering/clock/standing/reviewer/owner/effort; unknown/source rights dipertahankan|
| D |DEC-004/010/022/036–038|Komersial/finance/pemilik terms: offer/pricing/finance/refund/service scope/liability; no cash/rating dari paid ticket|
| E |DEC-042–044|Insights/produk/akses/model: definition/cohort/purpose/disclosure/baseline/model boundary/eval; AI fase5 dan human authority|

Semua44 OPEN. Owner individu/kuorum, harga/kuota/SLA/retensi/schema/stack/model/vendor/partner belum dipilih; recommendation bukan approval. Pemeriksaan seluruh daftar dan scope akhir pada sesi43–45. Rencana45 sesi dokumentasi sampai14 Desember tetap rencana, bukan jadwal pembangunan aplikasi. Tiada code/app/test/pilot/outreach dilakukan dalam izin ini.

## Audit akhir dokumentasi45 —17 November2026
[Audit45](../00-governance/final-audit.md):seluruh120 FEAT baseline terdaftar tepat sekali pada matriks paket,330 BR directAC,748 AC belumexecuted;[rekonsiliasi43](../00-governance/reviews/43-cross-module.md) sourcecontracts dan[walkthrough44](../00-governance/reviews/44-walkthrough.md)16 DELnot-run tersedia. [Paketpemilik](../00-governance/owner-review.md) menyiapkanprioritas keputusan dancara mencatat jawaban.
Baseline packages tetap slice record/manual/guard,phase overrides mengikat. P1 bukanfull engine/integrasi/paymentcomplex/AI/universal score. S/M/L/XL bukan jam/hari/harga/komitmen,scope/stack/team/workload/sourcepolicy belumapproved. Ready-to-build/release bukancomplete draftdocs;44 DEC OPEN,actual software/evidence/security/performance/legal/customer/pilot validation sertaizin coding/deploy belum diberikan.

## Urutan pembangunan MVP dengan mitra dikenal

Gunakan urutan ini jika pemilik memilih opsi A dan menyatakan blueprint siap. Masukkan ke backlog hanya bagian fitur yang diperlukan untuk menyelesaikan satu paket integrasi bersama mitra dikenal. Nomor AC merujuk skenario formal yang sudah ada. Syarat tahap mengacu pada bukti yang harus disiapkan ketika aplikasi dibangun.

| Urutan dan modul | Cakupan pekerjaan pertama | Bukti untuk menyatakan paket implementasi selesai |
|---|---|---|
| 1. Identity | Masuk ke konteks organisasi, tetapkan wakil dan peran proyek, cek hak pada baca dan simpan. | Konteks dan mandat dapat ditelusuri. Percobaan dari konteks organisasi lain ditolak dan pemulihan otoritas tidak menghidupkan kembali izin lama. AC-IDENTITY-031/064, DEL-03/04/12. |
| 2. Capability dan Opportunity | Kenali profil dan kapasitas penyedia yang diundang. Simpan kebutuhan, satu paket, keluaran dan kriteria. | Kapasitas yang dinyatakan tidak menjadi reservasi. Draf menyimpan pihak yang tepat, dan upaya tanpa mandat ditolak. AC-CAPABILITY-001, AC-OPPORTUNITY-001/002, DEL-01/02. |
| 3. Join dan Agreement | Buat undangan kepada pihak yang benar. Simpan persetujuan masing-masing atas versi, ketentuan berlaku, partisipasi dan kesiapan izin. | Undangan yang diteruskan tidak mengalihkan target. Partisipasi aktif dengan izin tertunda tidak membuka berkas. Perubahan lingkup memerlukan versi dan persetujuan yang tepat. AC-JOIN-001/002/019/021, AC-AGREEMENT-001/021/025/026, DEL-04/05. |
| 4. Workspace dan Orchestration | Buat tugas dan tetapkan pelaksana serta pemilik masukan. Catat hambatan, serah terima masukan, kiriman dan versi hasil. | Ketergantungan hanya siap saat bukti dan izin efektif. Perubahan kriteria lewat formulir tugas ditolak. Kiriman tercatat menunggu pemeriksaan. AC-WORKSPACE-011/019, AC-ORCHESTRATION-013, DEL-07. |
| 5. Acceptance dan Trust | Periksa hasil, minta revisi, terima versi yang tepat, lalu siapkan ringkasan pengalaman yang boleh dibagikan. | Perbaikan tertaut ke versi asal dan otoritas diperiksa kembali saat menerima. Bukti privat tidak ditampilkan melalui ringkasan. AC-ACCEPTANCE-001/019/020/025/039/040/057/061/062, AC-TRUST-049/050/051, DEL-05/06/08/12/16. |
| 6. Platform Operations, Commercial dan Insights | Sediakan penanganan kasus dan pencatatan bantuan. Untuk usulan opsi A, catat bukti pembayaran paket dari sumber eksternal pada kewajiban terkait. Lacak tagihan layanan platform pada sumbernya sendiri bila masuk lingkup. Hitung keberhasilan melalui hasil yang telah dikonfirmasi. | Kasus dukungan, sengketa hasil dan pencatatan keuangan memiliki pemilik masing-masing. Pengulangan bukti tidak menggandakan status pembayaran atau jumlah kolaborasi. AC-PLATFORM-OPERATIONS-010, AC-AGREEMENT-029/053, AC-COMMERCIAL-027 bila tagihan platform masuk cakupan, AC-INSIGHTS-011, DEL-09/10/11/13/16. |

Setiap paket memakai otoritas, revisi sumber, audit, penanganan konflik dan pemulihan bersama dari BL-F01–05. Uji permintaan ulang setelah hasil simpan belum diketahui sejak mutasi pertama, termasuk untuk undangan, pengajuan hasil, dan putusan terima. Persetujuan pembangunan mendahului seluruh paket. BL-F06 meninjau bukti rilis dan pilot setelah bukti aktual dapat dikumpulkan. Gunakan [penelusuran bukti opsi A](mvp-execution.md#penelusuran-bukti-opsi-a) dan [variasi saat konfirmasi putusan terputus](mvp-execution.md#uji-meja-ketika-konfirmasi-penerimaan-terputus) untuk menghubungkan kondisi awal, tindakan, rekaman status sumber dan hak saat serah. Gunakan [paket kerja lintas bidang](acceptance-scenarios.md#paket-kerja-lintas-bidang) untuk memeriksa serah terima antara kesepakatan, pengerjaan, penerimaan dan pencatatan dana pada paket yang dipilih. Untuk BL-F06, siapkan [bukti pelaksanaan pilot](release-verification.md#bukti-pelaksanaan-dan-penilaian-opsi-a) sesuai lingkup yang akhirnya dipilih. [Kriteria kesiapan](release-verification.md#kesiapan-sebelum-pembangunan)

[Cakupan komersial minimum](mvp-proposal.md#usulan-cakupan-komersial-minimum-versi-pertama) dan [skenario verifikasinya](release-verification.md#verifikasi-cakupan-komersial-minimum) memperinci ketentuan harga paket, pemicu kewajiban dan pembuktian dana. Untuk rencana implementasi, urutkan Agreement efektif, putusan Acceptance, lalu pencatatan kewajiban dan konfirmasi dana yang ditautkan ke sumber. Pemilihan aturan pencocokan dan koreksi dana proyek mengikuti DEC-022/029.

Pada usulan opsi A, pemeriksaan paket keuangan mencakup satu kewajiban per termin, pemulihan hasil simpan yang belum pasti, bukti berulang dengan ID aksi berbeda, dan koreksi putusan setelah bukti dana ada. [Rancangan Agreement](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal) · [Uji varian bukti](release-verification.md#uji-koreksi-dan-penggunaan-ulang-bukti-pembayaran)
