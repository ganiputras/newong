# DELIVERY-ACCEPTANCE-SCENARIOS — Alur utuh dan negatif lintas pihak

**Cara memakai satu skenario.** Pilih paket kerja, versi kesepakatan dan pihak yang berhak bertindak. Sebelum mencoba aksi, tulis hasil yang diharapkan pada sumber masing-masing. Misalnya, sesudah kiriman baru masuk, Workspace mempunyai bukti kirim dan Acceptance masih menunggu pemeriksaan. Ulangi dengan aktor tanpa mandat atau versi kedaluwarsa. Saat aplikasi tersedia, catat hasil aktual serta buktinya secara terpisah dari simulasi dokumen.

| Metadata | Nilai |
|---|---|
| Status |review-ready sebagai draf skenario sesi28; seluruhnya BELUM DIEKSEKUSI aplikasi, belum approved |
| Tanggal |17 November2026 WIB |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) BP-01–20, utama BP-11/12/13/16/17/20;12 spesifikasi pada [README](../README.md) |
| Snapshot |main11ebfc09214df1b99fd61af64c3b7eed8793cf0c; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Dependensi |[domain-model](../03-cross-cutting/domain-model.md), [access-data](../03-cross-cutting/access-data.md), [integrations-events](../03-cross-cutting/integrations-events.md), [quality-operations](../03-cross-cutting/quality-operations.md) |
| Isi |16 skenario lintas modul DEL01–16; merujuk748 AC formal modul, tidak menambah/menyamakan jumlah AC |
| Keputusan |DEC-001–044 OPEN, policy fixture bukan produksi |

## 1. Protokol penggunaan
A koordinator/pemilik proyek, B teknologi, C implementasi, D profesional keamanan independen, sesuai BP-11 sebagai ilustrasi, bukan pelanggan nyata. Fixture harus menyebut actor/context, mandates/grants/resource-purpose rights, source/criteria/baseline/manifest/policy versions, clocks/windows jika diperlukan, action IDs dan expected states. Data produksi/customer tidak dipakai tanpa dasar hak; tidak menghubungi pihak luar.

U=detail skenario/fixture dan urutan walkthrough; B=arah blueprint terutama BP-16 dan phase AI. Tiap langkah domain memakai FEAT/BR/AC sumber, bukan DEL menjadi source-of-truth baru. Perubahan authority/hasil/uang tetap gate masing-masing. Positive/negative scenarios butuh aplikasi/test harness/policy fixture; dokumen ini baru walkthrough desain, bukan bukti test passed/pilot/value/customer validation/security review.

### Bukti kelak untuk setiap execution
Run ID, tanggal/timezone/environment, approved fixture/policy versions, source revision/input/action IDs, actor/context/authority, expected/actual output per langkah, source effect certainty/audit/projection/delivery states, safe screenshots/log refs, outcome passed/failed/blocked/not-run dan defect/owner/retest. Tidak membuat run/test result tanpa bukti. Mandatory policy parameter tidak tersedia→blocked sesuai aksi, bukan mengarang nilai produksi.

## 2. Inventaris

P1 pada tabel berarti irisan MVP kolaborasi dalam fase 2 BP-17. Untuk pemilihan skenario dan bukti per fase, gunakan [matriks verifikasi rilis](release-verification.md).
| ID | Skenario | Fase | BP | Status |
|---|---|---|---|---|
| DEL-01 | Alur utuh A/B/C/D | P1/MVP BP-11/13 | BP-04/06/08/09/11/12/13/16 | specified/not-run |
| DEL-02 | Mandatory criteria dan sourcing manual | P1 | BP-05/06/12/14/15/16 | specified/not-run |
| DEL-03 | Multi-org dan independent access | P1 | BP-04/07/08/12/14 | specified/not-run |
| DEL-04 | Undangan revoke, exit dan handoff | P1 | BP-04/08/09/12/19/20 | specified/not-run |
| DEL-05 | Perubahan baseline saat hasil diperiksa | P1 | BP-06/08/09/12/17 | specified/not-run |
| DEL-06 | Done, rework, accepted dan pembayaran | P1 dasar; execution kompleks lanjutan | BP-06/08/09/12/14/16 | specified/not-run |
| DEL-07 | Dependensi terlambat dan warning | P1 sederhana; engine SLA lanjut | BP-06/09/11/12/13/17 | specified/not-run |
| DEL-08 | Bukti, review, moderasi dan banding | P1 bukti/manual; score universal lanjut | BP-02/07/10/12/13/18/20 | specified/not-run |
| DEL-09 | Paket, entitlement, metering dan lifecycle | P1 source/guard/manual; penawaran produksi decision-gated | BP-09/12/13/14/17/18 | specified/not-run |
| DEL-10 | Invoice, allocation, dispute dan refund | P1 record/reconcile; execute kompleks lanjutan | BP-09/12/13/14/17/20 | specified/not-run |
| DEL-11 | Case campuran, incident dan effort | P1 manual | BP-12/14/15/16/19/20 | specified/not-run |
| DEL-12 | Ekspor, retensi dan revoke saat serah | P1 | BP-07/12/18/20 | specified/not-run |
| DEL-13 | NSM, cohort dan koreksi | P1 metrics/manual | BP-12/14/15/16/18/20 | specified/not-run |
| DEL-14 | Graph dan rekomendasi dengan kendali | P1 link/pencarian sederhana; graph/rekomendasi maju bersyarat | BP-06/07/10/12/13/17/18/20 | specified/not-run |
| DEL-15 | Eksperimen dan AI rencana masa depan | Fase5 AI; evaluasi protocol dapat draf | BP-07/09/12/13/17/20 | specified/not-run |
| DEL-16 | Source effect unknown, stale dan recovery | P1 reliability fondasi; recovery implementasi belum ada | BP-07/12/17/19/20 | specified/not-run |

## 3. Skenario Given/When/Then

### DEL-01 — Alur utuh A/B/C/D
- **Sumber/fase:** BP-04/06/08/09/11/12/13/16; P1/MVP BP-11/13. AC/fitur sumber: Operations AC013–018/044/061/063; Insights AC009–016/036/043; sumber Join/Agreement/Workspace/Acceptance masing-masing. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** A berwenang, B/C organisasi dan D independen; source capability/mandatory criteria/terms/criteria/approver/current grants sah; production policy minimum belum disahkan berarti fixture berlabel.
- **When (urutan lintas modul):** A buat kebutuhan→undang B/evaluasi C,D→pihak setujui scope/roles/terms→Join active/grants→tasks/submission→penerimaan hasil scope→source eligibility→pengalaman berizin→reuse dari source collaboration berikut.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Source IDs/versions/party/mandate/grants/baseline/result cycles/decisions/collaboration unique. Audit tiap domain, notification/delivery terpisah; NSM tepat satu bila BP-16 fulfilled, cash tak otomatis. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Kandidat/party berubah memerlukan source review/affected approvals; no org fiktif D, unknown criteria/capacity/authority hold. Done/accepted/paid/ownership/publication jangan disamakan. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-02 — Mandatory criteria dan sourcing manual
- **Sumber/fase:** BP-05/06/12/14/15/16; P1. AC/fitur sumber: Operations AC014–018; Insights AC013/023/025/028; Capability AC038/039/044. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** A membuka peluang bersumber; B cocok preferensi tapi mandatory unknown; C/D data availability stale; operator scope bantuan.
- **When (urutan lintas modul):** Operator siapkan shortlist beralasan dan gap→A berwenang evaluasi mandatory→pilih hanya source eligible→proposal Join terpisah.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Candidate/criteria/source/provenance/version/as-of; support effort label; evaluasi bukan project-grant. Search cohort unmet tetap tampak. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Shortlist berbayar tidak menjamin selected/Join/reserve; semua wajib unknown tetap belum eligible. Source denied/unavailable bukan empty/false atau force meet. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-03 — Multi-org dan independent access
- **Sumber/fase:** BP-04/07/08/12/14; P1. AC/fitur sumber: Capability AC041; Operations AC003/013/016/022/061; Insights AC002/041. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Account X anggota B dan C, admin tanpa mandate/grant proyek A; D independen punya scope sah.
- **When (urutan lintas modul):** Pilih context B→read/action resource A→rights evaluation→D read/action scope independent sah.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Denial safe tidak dox existence/file/party; allowed scoped ter-audit, tidak auto-membership/mandate/seat. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Context C tidak meminjam B rights; candidate tidak baca bid pesaing/private child; paid/assigned/admin bukan source authority. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-04 — Undangan revoke, exit dan handoff
- **Sumber/fase:** BP-04/08/09/12/19/20; P1. AC/fitur sumber: Identity FEAT003/005/007/008; Operations AC011/012/034/047/062; Insights AC037/042. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Invitation pending/participation aktif; owner pelaksana kehilangan membership/mandat saat tanggung jawab belum selesai.
- **When (urutan lintas modul):** Revoke source efektif→tahan aksi representasi baru→tampilkan impacted responsibility→successor eligible review/accept/gates→grants baru terpisah.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Source revision/effective/applied/owner old-new gap dan current rights; audit invitations/assignments/source outputs. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Acceptance link sesudah revoke ditolak; restore tidak revive terminal grants; handoff pending tidak menunda revoke, tidak close task atau accepted. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-05 — Perubahan baseline saat hasil diperiksa
- **Sumber/fase:** BP-06/08/09/12/17; P1. AC/fitur sumber: Agreement FEAT005/006/007; Workspace source submission; Operations AC022/061/062; Insights AC007/042. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Terms/criteria v1 effective, submission s1 manifest v1; perubahan scope/biaya/jadwal v2 diusulkan.
- **When (urutan lintas modul):** Owner/pihak terdampak review diff→approval sah→source v2 effective sesuai scope→reviewer tentukan basis cycle/criteria applicable menurut policy.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Change/affected parties/approval/source revision/criteria/manifest refs; source effective/applied dan read scope terpisah. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Draft/sent/silence bukan approval; callback lama tidak overwrite; accepted v1/criteria history tidak rewrite; v2 tak auto-charge atau auto-shift seluruh jadwal. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-06 — Done, rework, accepted dan pembayaran
- **Sumber/fase:** BP-06/08/09/12/14/16; P1 dasar; execution kompleks lanjutan. AC/fitur sumber: Acceptance FEAT001–010; Operations AC022/044/061; Commercial AC063; Insights AC009–012/017/043. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** B/C/D task done dengan result units/cycles dan acceptor sah; payment record dilaporkan belum confirmed.
- **When (urutan lintas modul):** Submit manifest→review criteria→needs-info/rework/reject atau accepted scope sah→resubmit cycle baru→completion assessment dari source.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Cycle/manifest/criteria/decision/correction dan finance evidence terpisah; satu source outcome/id/version, no silent default dari expired review. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Done/receipt/ready/paid/case closed bukan accepted; accepted unit bukan seluruh scope; credit/approval/refund request bukan cash transfer. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-07 — Dependensi terlambat dan warning
- **Sumber/fase:** BP-06/09/11/12/13/17; P1 sederhana; engine SLA lanjut. AC/fitur sumber: Orchestration source fixtures; Operations AC037–042/057/062; Insights AC007/042. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** B teknologi belum source ready, C implementasi bergantung, D test bergantung unit tertentu; terms calendar/clock fixture eksplisit.
- **When (urutan lintas modul):** Assessment edge condition→blocked/unknown dan impact→pemberitahuan minimum ke pihak sah→koordinator usul tindak lanjut/change→authority domain review.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Edge/condition/source-version/assessment/episode/clock/calendar; stale arrival menahan overwrite, notification failure hanya delivery retry. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Forecast bukan actual, ack/snooze bukan recovered/clock pause; source done tak otomatis ready/accepted; hidden edge tak bocor melalui alert. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-08 — Bukti, review, moderasi dan banding
- **Sumber/fase:** BP-02/07/10/12/13/18/20; P1 bukti/manual; score universal lanjut. AC/fitur sumber: Trust FEAT001–010/AC055; Operations AC025–036/065; Insights AC026/032/041/045. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Accepted result/context sah, owner source permission subset; author eligible review, reporter privat, reviewer konflik.
- **When (urutan lintas modul):** Sajikan evidence/context berizin→author review→subject tanggapi/koreksi→report alleged conduct→moderator source review→banding penilai sah→correction source.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Author/subject/reporter/standing/evidence/method/source rights/decision/appeal/correction refs; score/no-history/paid gates. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Confirmation bukan publikasi seluruh file/nama klien; negative review tidak hilang karena customer paid; report bukan verdict; konflik banding pending/reassign bukan self-approval. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-09 — Paket, entitlement, metering dan lifecycle
- **Sumber/fase:** BP-09/12/13/14/17/18; P1 source/guard/manual; penawaran produksi decision-gated. AC/fitur sumber: Commercial FEAT001/002/004/AC061–066; Operations AC061; Insights AC041/044. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Customer/payer/beneficiary berbeda; offer/term approval, unit/pool/window/reset/exclusions/limit policy fixture explicit.
- **When (urutan lintas modul):** Term source effect→projection eligibility→resource action cek rights+entitlement→meter reservation/consumption source→change/renew/cancel/end/restore menurut terms.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Offer/term/meter/source revision/action/capacity/usage/rights; concurrent admission/retry/unknown reconcile, tanpa overage charge tersirat. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Invite/member bukan billable seat default, missing meter bukan0/unlimited, overlimit/end tidak auto-delete proyek atau batalkan accepted/utang; source paid bukan ACL. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-10 — Invoice, allocation, dispute dan refund
- **Sumber/fase:** BP-09/12/13/14/17/20; P1 record/reconcile; execute kompleks lanjutan. AC/fitur sumber: Commercial FEAT003/005/010/AC061–066; Operations AC022/055/056/061; Insights AC017/039/042. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Invoice item/source/currency/period/authority fixture, evidence reported/confirmed/partial/unknown, payer/payee/beneficiary scope.
- **When (urutan lintas modul):** Issue source invoice→capture evidence→confirm menurut source policy→allocate basis sah→correction/credit/dispute/refund request/approval→execution confirmation hanya bila fase/partner/basis sah.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Invoice/item/order/adjustment/payment-source/allocation/refund action/outcome certainty, source version/audit; no double allocation/refund. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Credit/approval/case resolved bukan cash refund; wrong tenant/currency/beneficiary ditolak; duplicate/unknown allocation/refund reconcile sebelum repeat; tidak membuat tax/FX. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-11 — Case campuran, incident dan effort
- **Sumber/fase:** BP-12/14/15/16/19/20; P1 manual. AC/fitur sumber: Operations AC001–012/019–024/037–060/066; Insights AC018/020/043/046. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** A melapor bug sambil sengketa mutu/biaya, private evidence, operator assigned limited.
- **When (urutan lintas modul):** Intake minimum→triage child source owner→diagnosis aman/teknologi incident→escalation pihak hasil/finance→hasil bantuan/reason/gap→resolved/closed→follow-up bila eligible→effort/cost berlabel.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Case/cycle/assignment/source/action/outcome/gap/effort kind/rate/allocation/cohort, incident recovery bukan business dispute resolution. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Owner gap/revoke/reviewer conflict tidak di-close demi metrik; urgent bukan bypass; source audit unknown tidak success; overlapping activity/rate unknown tak jadi0 atau invoice. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-12 — Ekspor, retensi dan revoke saat serah
- **Sumber/fase:** BP-07/12/18/20; P1. AC/fitur sumber: Operations AC058/059/065; Insights AC019/022/037/038/040/041/045; Join AC066. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Pemohon berhak subset data/history meminta export; source grant lalu dicabut sebelum delivery; private child/finance/reporter/graph edge.
- **When (urutan lintas modul):** Request purpose/audience/scope→review current source rights→prepare manifest/as-of/cutoff/versions/redaction→recheck saat serah→deliver hanya konten sah atau withheld/denied.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Request/export/delivery/audit states terpisah source; retry delivery tak mengulang keputusan; policy retention unknown hold applicable. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Snapshot/paid/pernah active/assigned bukan hak abadi; metadata/path/count/explanation tidak leak hidden relation; tidak janji tarik copy luar/hapus seluruh history pihak lain. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-13 — NSM, cohort dan koreksi
- **Sumber/fase:** BP-12/14/15/16/18/20; P1 metrics/manual. AC/fitur sumber: Insights AC001/005–020/039/042/043/046; Operations AC052–054/063/066. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** A/B/C/D satu collaboration panjang dengan beberapa milestones/task/case/payment; hanya sebagian scope accepted; source correction datang sesudah cutoff.
- **When (urutan lintas modul):** Assess source parties/scope/authority confirmation→pending/eligible/ineligible→lapor satu unique collaboration sesuai window→correction new assessment/delta/as-of→cohort report matured.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Definition/unit/cohort/window/timezone/cutoff/source versions/coverage/exclusions/unknown, actual versus forecast; no rewrite known-at-time. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Task done/paid/milestone/help closed tidak menambah sukses; cancelled/late tidak dihapus denominator, immature/pending terlihat; missing/denominator0 bukan0; source unavailable berbeda empty. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-14 — Graph dan rekomendasi dengan kendali
- **Sumber/fase:** BP-06/07/10/12/13/17/18/20; P1 link/pencarian sederhana; graph/rekomendasi maju bersyarat. AC/fitur sumber: Insights AC021–028/041/044/045; Capability AC039/041/044. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Source node-edge punya purposes berbeda, stale supply, no-history, high preference but mandatory unknown.
- **When (urutan lintas modul):** Filter current node-edge-purpose/coverage→show allowed graph/source/as-of→suggestion reasons/gap→human review→domain selection/proposal.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Graph/source/recommendation/method versions/purpose/rights/phase/review refs dan audit safe, tanpa data privat training otomatis. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Hidden relation via counts/paths ditahan; graph edge bukan capacity active/reserved; paid bukan rating, no-history bukan0; retained suggestion bukan approval/Join/grant. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### DEL-15 — Eksperimen dan AI rencana masa depan
- **Sumber/fase:** BP-07/09/12/13/17/20; Fase5 AI; evaluasi protocol dapat draf. AC/fitur sumber: Insights AC029–046; Operations AC041/064; Commercial AC064. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Phase/model boundary/rights/policy minimum fixture sah; baseline/search protocol/owner/guard/stop tersedia; input eksternal bisa malicious.
- **When (urutan lintas modul):** Eligible request→minimum authorized input→draft capabilities/packages/dependencies/plan→source/gap/assumptions/output checks→human review→domain approvals→evaluasi observed baseline/cost hanya jika eksperimen nyata.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Model/config/protocol/source versions/purpose/exposure/guard/stop/review refs, minimal logging/retensi; tiada model/vendor/partner diklaim tersedia. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then MVP/absent phase held; malicious doc bukan instruction; hallucinated harga/candidate tidak jadi fakta; draft/protocol bukan uplift atau semua pihak approval; stop/revoke withhold. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

### Varian DEL-02 — Individu sebagai pemberi pekerjaan

**Tujuan.** Periksa kesinambungan pihak pemilik dari draf sampai penerimaan hasil. Contoh profesional menggunakan satu paket pembuatan situs profil. Jalur ini menguji draf desain untuk cakupan konsep. Penyertaan dalam pilot tetap mengikuti [DEC-003](../00-governance/decisions.md#kombinasi-pemberi-dan-penerima-pekerjaan).

| Tahap | Given | When | Then | Rujukan |
|---|---|---|---|---|
| Membuat dan menerbitkan | Pemilik usaha bertindak dalam konteks individu yang terikat pada akunnya dan kebijakan publikasi sudah ditetapkan untuk skenario uji. | Ia membuat, melengkapi dan menerbitkan peluang kepada pemirsa terpilih. | Draf dan publikasi merujuk pihak individu yang sama. Audit menyimpan aktor, konteks, versi dan dasar otoritas. Pihak di luar pemirsa ditolak. Jika akun berganti ke konteks organisasi yang tidak berwenang, aksi ditolak dan data pemilik tidak berubah. | AC-OPPORTUNITY-001/002/009/010/011 |
| Memilih dan mengundang | Penyedia merespons dalam jendela yang sah dan memenuhi kriteria. Ulangi skenario dengan penyedia independen dan penyedia organisasi. | Pemberi individu memilih penyedia dan menyerahkan pilihan kepada Join. | Handoff membawa referensi pemberi individu, penyedia terpilih, versi paket dan dasar otoritas. Jika penyedia organisasi, hanya wakil yang sah dapat menerima sebagai perusahaan. Pemilihan tanpa penerimaan dan izin efektif masih berstatus menunggu. | AC-OPPORTUNITY-021/022/040/045 dan AC-JOIN-019/023 |
| Menetapkan pihak dan menerima ketentuan | Pemilik individu sah atas nama sendiri. Pihak terpilih adalah individu atau organisasi dengan wakil berwenang. | Pemilik mengoordinasikan paket dalam konteks mandiri. Kedua pihak menyetujui lingkup, hasil, versi serta peran penerimaan. | Kesepakatan mencatat pemilik, koordinator, penerima dan dasar otoritas. Pemilik individu dapat merangkap koordinator tanpa organisasi fiktif atau kewenangan menyetujui atas nama penyedia. Jika referensi pemilik atau penyedia di handoff berbeda dari keputusan sumber, Join menahan permintaan. | AC-JOIN-001/019, AC-AGREEMENT-001/002, FEAT-AGREEMENT-002/004 |
| Mengerjakan dan menyerahkan | Paket dan partisipasi berlaku. Pelaksana memiliki peran dan izin sesuai lingkup, sementara materi dari pemberi belum diterima. | Pelaksana mencatat hambatan, melanjutkan setelah materi tersedia, lalu menyerahkan versi pertama. | Tugas mencatat pelaksana, pemilik masukan dan versi kiriman. Untuk penyedia organisasi, tanggung jawab paket tetap pada perusahaan. Tugas selesai masih menunggu pemeriksaan hasil. | FEAT-WORKSPACE-002/003/004, FEAT-ORCHESTRATION-003, AC-ACCEPTANCE-001 |
| Memeriksa dan menerima | Paket menetapkan pemberi individu sebagai pihak yang berwenang menerima unit hasil, dan hak baca serta putusnya berlaku. Versi pertama memuat informasi kontak yang tidak sesuai. | Pemberi meminta perbaikan, pelaksana menyerahkan versi kedua, lalu pemberi menilainya kembali. | Perbaikan dan penerimaan tercatat pada versi yang tepat. Percobaan dari akun yang sama dengan konteks organisasi lain ditolak. Setelah kembali ke konteks mandiri yang ditetapkan, pemilik dapat menerima versi kedua jika haknya masih efektif. Audit menyimpan pihak, konteks, otoritas dan versi. Putusan penerimaan tidak mengubah pembayaran. Untuk pasangan individu–individu, klasifikasi metrik utama menunggu keputusan pilot. | AC-ACCEPTANCE-001/019/020/025, BP-16 |

### Matriks empat kombinasi pemberi dan penerima

Gunakan satu paket pembuatan situs profil dengan hasil yang sama untuk membandingkan keempat kombinasi. Semua baris merupakan skenario rancangan. DEC-003 menentukan kombinasi yang harus diuji pada pilot pertama.

| Pemberi → penerima | Given | When | Then |
|---|---|---|---|
| Individu → individu | Pemberi dan penyedia membuka konteks mandiri masing-masing | Pemberi menerbitkan peluang, penyedia mengajukan diri, lalu kedua pihak menyepakati paket | Pihak pemilik dan penyedia tercatat sebagai individu. Pemberi dapat menerima versi hasil dari konteks dirinya jika diberi peran penerimaan. Konteks pihak lain ditolak. |
| Individu → perusahaan | Pemberi dalam konteks mandiri dan perusahaan penyedia memiliki wakil yang sah | Wakil menyetujui paket dan perusahaan menugaskan pelaksana lain | Perusahaan bertanggung jawab atas paket. Pelaksana hanya memperoleh akses sesuai penugasan. Anggota tanpa mandat tidak dapat menyetujui paket. |
| Perusahaan → individu | Pemberi memiliki wakil bermandat dan penyedia bertindak atas nama sendiri | Wakil menerbitkan peluang atau mengundang penyedia, lalu penyedia menerima paket | Organisasi tetap pemilik pekerjaan dan individu menjadi pihak penerima. Pencabutan mandat wakil menahan putusan baru dari wakil tersebut. |
| Perusahaan → perusahaan | Kedua perusahaan memiliki wakil dan pelaksana masing-masing | Wakil menyetujui paket, pelaksana menyerahkan hasil, lalu pihak yang ditetapkan memeriksa | Otoritas dua organisasi tetap terpisah. Akses lingkup proyek tidak memberi hak menerima hasil atau menyetujui atas nama pihak lain. |

**Langkah bersama untuk setiap baris.** Verifikasi identitas dan kewenangan. Temukan penyedia melalui undangan atau publikasi berizin sesuai cakupan. Pilih pihak dan revisi paket, lalu periksa penerimaan ketentuan, partisipasi serta kesiapan izin. Catat hambatan saat materi dari pemberi belum diterima. Setelah materi tersedia, kirim versi pertama, minta revisi pada satu kriteria, kirim ulang dan terima versi kedua. Simpan jejak versi awal, keputusan, pihak dan pelaksana. Status tugas selesai dan putusan hasil tidak mengubah status pembayaran. Pasangan individu → individu mengikuti DEC-003/042 untuk klasifikasi metrik utama.

**Variasi penemuan peluang bila diaktifkan.** Uji penyedia individu dan wakil perusahaan yang menemukan peluang melalui daftar berizin. Jalankan variasi perubahan konteks, pencabutan izin, tenggat dan pengiriman ulang hanya bila notifikasi berbasis preferensi dipilih. Gunakan [skenario penemuan pada Opportunity](../02-features/03-opportunity.md#penemuan-peluang-oleh-penyedia) dan [varian DEL-02](#varian-del-02--individu-sebagai-pemberi-pekerjaan).

### DEL-16 — Source effect unknown, stale dan recovery
- **Sumber/fase:** BP-07/12/17/19/20; P1 reliability fondasi; recovery implementasi belum ada. AC/fitur sumber: Operations AC005/012/055–066; Insights AC004/007/039/042/046; Commercial AC061–066. Rujukan suffix menggunakan prefix modul sumber, ID DEL bukan AC baru.
- **Given (aktor/data/prasyarat):** Request commit kehilangan respons/audit mandatory uncertain, duplicate same/different payload, stale callback/replay backup/partial consumer failure.
- **When (urutan lintas modul):** Tandai pending certainty→reconcile source logical ID/current revision/rights→recover one source outcome→projection/delivery retry terpisah→audit gap/handoff owner.
- **Then (keluaran/status/efek yang harus diperiksa):** setiap source outcome memenuhi gate/BR/AC rujukan; Action/attempt/event/source/base/correction/authority/policy/effective-recorded/as-of/certainty, no secret payload; recovery evidence required kelak. Hasil UI hanya success dengan ID/revisi/certainty sah; notifikasi/export terpisah, rights diperiksa saat serah.
- **Alternatif/negatif (Given/When/Then):** Given fixture memuat salah scope/source/authority/phase/rights atau source uncertainty pada langkah applicable. When langkah tersebut dicoba. Then Tidak timeout=failed atau exact-once global; restore tak revive terminal grants, replay tak double refund/participant/NSM; source current mengalahkan arrival order. Langkah bergantung held/denied/reconcile sesuai sebab, bukan silent success.
- **Layar/aksi dan verifikasi data:** gunakan layar source FEAT rujukan (form/detail/compare/proposal/decision/report/export/case). Buka output berizin, periksa source IDs/base revisions/criteria/policy/actor-context serta timeline/audit minimum. Empty/loading/unavailable/partial/denied/conflict berbeda, error aman tanpa payload privat.
- **Operasi manual:** operator hanya scope bantuan/diagnosis/reconciliation, tidak menulis persetujuan pihak lain; catat action/source/result/gap/effort actual-estimate-unknown. Bila reviewer/owner/policy belum eligible, catat blocker+owner follow-up, jangan tutup sebagai lulus.
- **Bukti/status sekarang:** walkthrough dokumentasi, **not-run**. Tidak ada expected output di atas diklaim sebagai actual output aplikasi.

## Paket kerja lintas bidang

Studi dokumentasi 27 November 2026. Contoh ini memakai satu paket kerja netral yang dapat diisi dengan pekerjaan fisik, keluaran digital, atau jasa. Variasi mengacu ke DEL-05/06 dan kriteria yang sudah ada. Pilihan peserta, model harga dan cakupan pilot mengikuti keputusan pemilik.

**Contoh kebutuhan.** Pihak A membutuhkan satu paket hasil yang dapat digunakan pada tanggal yang disepakati. Paket awal berisi hasil utama dan daftar pemeriksaan serah terima. Pihak B bersedia mengerjakannya dan mengirim penawaran berisi lingkup, harga, waktu dan kondisi pembayaran. A dan B masing-masing bisa individu atau perusahaan. Individu bertindak atas nama sendiri. Wakil perusahaan bertindak sesuai mandat. Perusahaan penyedia bertanggung jawab atas paket dan dapat menunjuk anggota tim sebagai pelaksana.

| Langkah | Contoh tindakan pada paket yang sama | Catatan yang menjadi acuan |
|---|---|---|
| 1. Buat kebutuhan dan beri penawaran | A menjelaskan hasil, batas pekerjaan dan cara memeriksanya. B menawar harga dan jadwal berdasarkan versi kebutuhan itu serta menyebut bagian yang tidak termasuk. | Opportunity menyimpan kebutuhan dan rujukan penawaran bila ada. Harga indikatif masih dapat ditinjau. |
| 2. Sepakati paket dan harga | A dan B menyetujui hasil utama, daftar pemeriksaan, pihak yang menerima, harga, satuan atau dasar hitung, serta kapan tiap pembayaran menjadi kewajiban. Contoh pemicu yang dipilih adalah penerimaan hasil. | Agreement menyimpan versi efektif, pembayar dan penerima, dasar harga, mata uang, pemicu dan jadwal pembayaran. |
| 3. Kerjakan dan kelola perubahan | B mengerjakan sendiri atau menugaskan tim. A meminta satu keluaran tambahan di luar daftar. Kedua pihak meninjau dampak harga dan jadwal serta menyetujui perubahan sebelum tambahan masuk lingkup efektif. | Workspace menyimpan tugas dan progres. Agreement menyimpan versi perubahan dan persetujuan pihak berwenang. |
| 4. Serahkan, periksa, dan terima | B menyerahkan hasil V1. Pemeriksa menemukan satu bagian daftar pemeriksaan belum terpenuhi. B melengkapi bagian itu dan mengirim V2. Pemberi putusan menerima V2 setelah kriteria terpenuhi. | Workspace menyimpan kiriman dan bukti berversi. Acceptance menyimpan temuan, permintaan perbaikan dan putusan pada versi yang diperiksa. |
| 5. Catat pembayaran dan tinjau penutupan | Setelah penerimaan, pemicu pembayaran contoh terpenuhi. Jika bukti dana baru menutup sebagian kewajiban, catat bagian terkonfirmasi dan sisa. Jika bukti belum dapat dikonfirmasi, tampilkan status sesuai kepastian sumber. | Status pekerjaan, penerimaan dan pembayaran tercatat terpisah. Izin menentukan siapa yang bisa melihat rincian atau bukti dana. |

| Cara menjalankan paket | Bagian yang disesuaikan |
|---|---|
| Sekali selesai | Satu unit hasil diperiksa setelah diserahkan. Harga dapat disepakati per paket dan pemicu pembayaran ditentukan di muka. |
| Bertahap atau per unit | Definisikan unit dan kriteria masing-masing. Penerimaan dan kewajiban pembayaran hanya berlaku pada bagian yang memenuhi syarat yang disepakati. Tahap kedua pada kolaborasi yang sama adalah kemajuan. |
| Berulang | Tentukan periode, lingkup dan bukti per periode. Penerimaan satu periode berlaku untuk periode itu. Otomasi jadwal dan penagihan mengikuti keputusan cakupan. |

[Kesepakatan](../02-features/05-agreement.md) · [Ruang kerja](../02-features/06-workspace.md) · [Penerimaan](../02-features/07-acceptance.md)

Bila memakai jalur versi pertama yang diusulkan, isi contoh dengan satu harga tetap dan satu pemicu pelunasan setelah penerimaan penuh. Penelusuran variasi bertahap dan berulang tetap dipakai untuk meninjau model lintas bidang. [Cakupan komersial minimum versi pertama](mvp-proposal.md#usulan-cakupan-komersial-minimum-versi-pertama)

### Pemeriksaan lintas bidang

| Kondisi awal dan tindakan | Hasil yang diharapkan | Rujukan |
|---|---|---|
| Penyedia memberi indikasi harga. Pihak berwenang merumuskan harga akhir, satuan, pemicu dan jadwal pada Agreement. | Harga akhir dirujuk dari versi efektif. Penawaran belum menjadi komitmen. Jika dasar harga wajib belum lengkap, pengesahan yang bergantung ditahan. | AC-OPPORTUNITY-021, AC-AGREEMENT-020/021/025/026. |
| Lingkup V1 efektif. Pemberi meminta tambahan jumlah, keluaran atau periode yang berdampak pada harga atau waktu. | Usulan menunjukkan dampak dan persetujuan yang diperlukan. Tim menggunakan V1 sampai perubahan berlaku. Bukti serta putusan atas scope yang sudah diperiksa tetap tertaut ke basisnya. | DEL-05, AC-AGREEMENT-037/038/039, AC-WORKSPACE-011. |
| Tugas tercatat selesai. Penyedia menyerahkan bukti, dan setidaknya satu kriteria wajib gagal atau belum terbukti. | Kiriman masuk pemeriksaan. Putusan menunggu dasar yang cukup atau meminta perbaikan sesuai kriteria. Versi pengganti mempertahankan jejak sebelumnya. Penerimaan parsial hanya berlaku pada unit yang diizinkan. | DEL-06, AC-WORKSPACE-013/019, AC-ACCEPTANCE-019/021/022/023/025. |
| Salah satu pemicu pembayaran yang disepakati terpenuhi, tetapi bukti penyelesaian dana belum terkonfirmasi atau hanya tersedia untuk sebagian nilai. | Penerimaan hasil tetap sesuai putusan. Status keuangan mengikuti bukti dan cakupan yang tersedia, dengan sisa atau ketidakpastian tetap terlihat. Rujukan tagihan platform tidak digunakan untuk menyimpulkan status pembayaran proyek. | AC-AGREEMENT-029/049/053, AC-COMMERCIAL-047. |
| Satu organisasi mengerjakan tahap kedua dalam kolaborasi yang sama. Pada variasi pembanding, organisasi tersebut memulai kolaborasi dengan ID baru pada periode yang sah. | Tahap kedua tercatat sebagai kemajuan. Hanya dimulainya kolaborasi yang berbeda dengan bukti sumber dan jendela yang sah dapat dipakai sebagai penggunaan ulang. | AC-INSIGHTS-011/016. |

**Hasil penelusuran.** Lingkup berversi, unit atau periode hasil, dasar kompensasi, bukti penerimaan dan status dana dapat ditelusuri melalui spesifikasi yang ada. Pemilik masih perlu memilih bentuk harga dan termin yang wajib didukung di MVP, sumber beserta pihak yang boleh mengonfirmasi status pembayaran, serta perlakuan masa berulang, perubahan parsial dan metrik sesuai DEC-003/022/027/029/042. Penelusuran bertahap dan berulang memakai dasar kesepakatan masing-masing. Cakupan tarif, penagihan berkala otomatis, dan perluasan sektor tetap mengikuti keputusan pemilik. Status pemeriksaan ini adalah simulasi dokumen. [Usulan cakupan MVP](mvp-proposal.md#pilihan-cakupan-pilot-untuk-pemilik)

## 4. Matriks cakupan lintas modul dan kualitas
| Domain/kontrol | Skenario DEL |
|---|---|
| Identity/mandate/grants/independent |01/03/04/12/16|
| Capability/pool/freshness |01/02/14|
| Opportunity/criteria/selection |01/02/03/14|
| Join/terms/exit/handoff |01/04/05|
| Agreement/changes/compensation |01/05/06/09/10|
| Workspace/tasks/docs/submission |01/05/06/07/12|
| Acceptance/correction/close |01/05/06/08/13|
| Orchestration/condition/clock/alert |01/07/16|
| Trust/evidence/reviews/moderation/Passport |01/08/12/14|
| Commercial/entitlement/meter/invoice/payment |01/09/10/11/13/16|
| Operations/intake/owner/case/effort |01/02/04/08/11/16|
| Insights/NSM/cohort/graph/AI |01/13/14/15/16|
| Current rights/privacy/inference |03/04/08/12/14/15/16|
| Retry/source certainty/order/recovery |04/05/07/09/10/12/13/16|
| Empty/unknown/denominator0/quality |02/09/11/13/14/16|
| Phase/human approval/model safety |08/09/10/14/15|
| Retention/history/export |04/08/12/15/16|

BP-01/03/05 adalah konteks tujuan/masalah/nilai di README/BUS, bukan aplikasi terpisah; BP lainnya dilacak pada traceability ke BR/FEAT/AC. Matriks bukan klaim semua permutations sudah lengkap atau coverage aplikasi100%. Sesi44 harus menyimulasikan ulang semua source versi terkini dan memperbaiki konflik; sesi45 audit final.

## 5. Keputusan dan langkah implementasi
Source modules/decisions menentukan standing/authority/policy/clock/cohort/source truth; fixture sementara harus eksplisit. Jika pilihan pemilik mengubah gate, update scenario/traceability/backlog dan source specs, bukan menulis ulang blueprint diam-diam. DEC-001–044 OPEN; kebijakan legal/retensi/kuota/harga/SLA/model/vendor/integrasi belum approved.

[Implementation backlog](implementation-backlog.md) menetapkan urutan pembangunan yang dapat ditinjau; coding/tes nyata di luar izin sesi dokumentasi ini. Semua748 AC dan16 skenario belum dieksekusi; belum approved/siap produksi.

## Simulasi dokumentasi44 danaudit45 —17 November2026
[Walkthrough44](../00-governance/reviews/44-walkthrough.md) memetakan16/16 DEL di atas keGiven sintetis,source state traces/negative branches/expected outputs/policy blockers. Status DEL tetap specified/not-run aplikasi;paper consistency review bukan actual test,pilot atauapproval. W44 adalahtrace ID,bukanACbaru.
[Rekonsiliasi43](../00-governance/reviews/43-cross-module.md) dan[audit45](../00-governance/final-audit.md) mengkonfirmasi source IDs/phase/access/status danbacklog coverage. Saat policy pemilik diputus atausourceberubah,revisi fixture/BR/FEAT/AC/trace terkait danjalankan actualtests kelak;tidak menganggap44 OPEN decisions selesai olehwalkthrough.
