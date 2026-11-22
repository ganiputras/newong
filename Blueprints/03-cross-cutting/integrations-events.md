# CROSS-INTEGRATIONS-EVENTS — Kontrak integrasi dan event konseptual

**Contoh ketika tombol Simpan tidak memberi jawaban.** Seorang pemeriksa mengirim putusan, tetapi sambungan terputus. Catat ID tindakan, unit hasil dan versi. Cari apakah putusan dengan maksud yang sama sudah tercatat di sumber. Jika sudah, tampilkan hasilnya. Jika sumber belum dapat diperiksa, pertahankan status belum pasti dan tunda tindakan yang bergantung padanya. Riwayat harus membedakan putusan tercatat, ringkasan diperbarui dan notifikasi terkirim.

| Metadata | Nilai |
|---|---|
| Status |review-ready draf konseptual sesi27; belum approved/API/event schema fisik/engine tersedia |
| Tanggal |17 November2026 WIB |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) BP-06/07/08/09/12/13/17/18/19/20; semua12 spesifikasi pada [README](../README.md) |
| Dependensi |[domain-model](domain-model.md), [access-data](access-data.md), [quality-operations](quality-operations.md) |
| Fase |P1 manual+source refs/kendali dasar; integrasi/engine/workflow lanjut sesuai BP-17, AI fase5 |
| Keputusan |DEC-008/009/024–032/035–044 OPEN |
| Batas |Seluruh nama/envelope/state/protokol di sini U, bukan endpoint/broker/vendor/SLA produksi; tidak mengklaim integrasi akun/partner tersedia |

## 1. Sumber kebenaran dan kelas pesan
B=arah blueprint integrasi dikembangkan ketika mengurangi pekerjaan berulang dan meningkatkan koordinasi, dengan hak/approval/phase. U=kontrak di sini. Command/proposal meminta owner domain menilai tindakan; event fact melaporkan source outcome ber-version; projection/notification bukan source authority. Callback pihak luar tetap evidence sampai diverifikasi sesuai source policy, bukan status otoritatif bebas.

| Kelas U | Makna | Syarat |
|---|---|---|
| Command/request |Permintaan tindakan pada scope/source tertentu|Actor/context/purpose/authority/base revision/gate domain dan logical action ID wajib applicable|
| Approval/proposal |Permintaan/putusan berlingkup menurut policy|Draft/sent/ack bukan approval; affected parties/authority/version eksplisit|
| Domain fact |Fakta/putusan sumber yang sudah pasti|Source owner/object/revision/effect certainty, payload minimum; bukan client status bebas|
| Evidence/callback |Laporan eksternal/source reference untuk rekonsiliasi|Identity/provenance/confidence/scope/version dan current rights; reported bukan confirmed|
| Projection/update |Turunan source fact untuk view/assessment|Source-effective vs applied, order/gap/correction dan coverage diketahui|
| Notification/delivery |Informasi ke pemirsa yang sah|Current rights saat serah, minimal payload; bukan acceptance/confirmation|
| Export |Keluaran source scoped yang menjadi hak penerima|Purpose/audience/retensi/definition/cutoff/current rights saat proses+serah|
| Manual reconciliation |Operator menaut bukti/outcome/gap dengan authority|Assignment/scope/effort actual-estimate-unknown, tanpa membuat source outcome rekaan|

## 2. Envelope minimum semantik
Tidak semua field wajib untuk setiap kelas; minimum applicable dipilih owner domain dan policy, tanpa menganggap optional field boleh menghilangkan guard.
| Field U | Makna/validasi | Risiko bila salah |
|---|---|---|
| logical_action_id / event_id / attempt_id |Aksi bisnis logis berbeda event pengiriman dan attempt; payload identity jelas|Retry/transport duplicate menjadi tindakan baru|
| source_domain / object_type / object_id |Owner source stabil; jangan pakai display name sebagai identity|Salah tenant/merge source palsu|
| source_revision / base_revision / previous_reference |Urutan versi source, expected baseline untuk mutasi; previous bila perlu mendeteksi gap|Arrival timestamp menimpa source baru|
| actor/context/on_behalf_of |Siapa bertindak dan party authority|Akun multi-org meminjam hak|
| purpose/audience/resource_scope |Tujuan/penerima/resource rights applicable|Payload privat ke shared event/log|
| policy/definition/model_version |Semantik gate/metric/model yang berlaku|Policy baru rewrite histori atau skor tanpa metode|
| source_effective_at / recorded_at / observed_at |Waktu business effect/source record/consumer observation berbeda|Clock SLA/as-of salah|
| correlation/causation/source_refs |Hubungkan command/source decision/correction/case tanpa copy payload bebas|Tak bisa reconcile efek logis|
| outcome/certainty/reason |confirmed/failed/unknown/pending sesuai bukti; scope reason aman|Timeout dianggap gagal lalu duplicate transfer|
| payload_schema_version / minimum_payload |Versi semantik data; source refs+minimum disclosure|Breaking changes/secret leak|
| correction_of / supersedes / affected_scope |Koreksi source berjejak/versi/delta|Delete histori, double count NSM|
| delivery/processing metadata |Transport state terpisah source effect|Sent/ack dikira approved/paid|

Tidak memilih UUID style, broker ordering/partition, DB/outbox algorithm, API auth/header atau retention dedup angka. Solusi teknis harus membuktikan kontrak reliability/authority, bukan dokumen menjanjikan teknologi tertentu.

## 3. Kontrak lintas domain
Nama event di tabel berupa kategori fact U, bukan public API final.
| Owner | Kategori fact | Source minimum | Consumer/tujuan | Efek yang tidak tersirat |
|---|---|---|---|---|
| Identity | membership/mandate/grant berubah | Identity source fact/revision, scope/effective/current authority | Join/Workspace/Operations/Insights menilai dampak hak; revoke tak menunggu projection | Bukan auto-complete task/transfer terms atau terminal grant restore |
| Capability | claim/capacity/evidence direvisi | Offering/pool/evidence version/unit/window/source/freshness/rights | Opportunity/Trust/Insights re-evaluate/gap | Bukan available confirmed dari metadata edit, reserve atau rating |
| Opportunity | peluang/criteria/evaluation/selection diputus | Opportunity, pihak pemilik dan pihak terpilih, konteks pengusul, rujukan otoritas tindakan, kriteria, evaluasi, paket dan versi keputusan | Join mencocokkan kedua pihak dengan keputusan sumber dan memeriksa kewenangan saat menerima handoff | Selected bukan active atau org membership |
| Join | participation/role/terms/exit/handoff berubah | Participation/party/package/terms/source rights/effective version | Agreement/Workspace/Operations koordinasi gate/impact | Revoke tidak menunggu handoff, participant accepted belum semua-grant ready |
| Agreement | baseline/change/terms effective | Scope/affected parties/approval/source/version/effect | Workspace/Acceptance/Orchestration assess source change | Tidak auto-rewrite submitted criteria atau memindahkan dana/hak publikasi |
| Workspace | task actual/result submitted/document version | Task/result/cycle/manifest/source/version/audience | Acceptance intake dan Orchestration condition assessment | Task done/submitted/receipt bukan accepted/ready/paid |
| Acceptance | review/decision/correction/closure input | Result unit/cycle/criteria/decision/authority/source version | Orchestration readiness, Trust evidence/Insights eligibility sesuai rights | Accepted unit bukan seluruh collaboration success/payment/consent |
| Orchestration | readiness/impact/alert/attempt outcome | Edge/condition/assessment/episode/definition/clock/source effects | Owner/penerus menilai dampak/aksi sah | Alert sent/ack bukan recovery/auto-shift terms/penalty |
| Trust | verification/confirmation/review/moderation/correction | Subject/context/method/decision/evidence/rights/source revision | Capability/discovery/Passport/Insights menilai ulang derived views | Paid/report/confirmation bukan rating/violation/permission universal |
| Commercial | term/entitlement/meter/invoice/payment/service berubah | Order/term/meter/invoice/source evidence/allocation/currency/basis/version | Eligibility/report/ops follow-up sesuai scope | Entitlement bukan ACL, invoice/credit/approval bukan cash/refund |
| Operations | case/assignment/incident/recovery/effort berubah | Case/cycle/owner/source refs/outcome/gap/effort kind/version | Owner follow-up/Insights workload/cohort | Close help bukan accepted/paid/NSM/confirmed incident universal |
| Insights | snapshot/eligibility/recommendation/experiment/AI draft | Definition/source/model/policy versions/as-of/coverage/purpose/review refs | Authorized readers/source owners meninjau keluaran/gap | Report/draft bukan source decision, AI phase5 bukan MVP |

## 4. Mutasi, retry dan unknown
1. Terima request dengan actor/context/purpose/logical action/base source revision.
2. Current authority/resource rights/standing/phase/policy minimum diverifikasi. Command/callback tidak mewarisi akses dari service transport.
3. Owner domain validasi state/affected scope/approval/data source. Payload same ID different intent conflict, bukan overwrite.
4. Commit source outcome dan audit wajib dengan certainty yang dapat dibuktikan menurut desain teknis kelak.
5. Jika result source/audit tidak pasti, tandai unknown/pending-reconciliation; cek logical ID/source/outcome dahulu sebelum tindakan diulang. Timeout bukan bukti failed.
6. Projection/delivery diproses terpisah dan punya attempt ID/status. Delivery failure tidak mengulang approval/grant/credit/refund/accepted.
7. Rekonsiliasi/compensation source domain hanya oleh owner dengan basis/authority; rollback transport bukan inverse aksi bisnis otomatis.

Satu source effect logis harus terjaga untuk duplicate input applicable. Tidak menjanjikan exactly-once global, atomic transaction lintas modul atau realtime propagation. Batas teknis/bukti durability/ID retention/recovery DEC-008/032 belum dipilih.

## 5. Ordering, gap dan version changes
| Kondisi | Respons U | Batas |
|---|---|---|
| Duplicate event/source same revision |Reconcilable no-op/reuse existing assessment, audit delivery separately|Tak tambah participant/payment/NSM/case effect|
| Stale revision/callback |Tidak overwrite source current; retain safe trace sesuai policy|Arrival time bukan source order|
| Missing revision/gap |Hold dependent action/reconcile source; expose pending safe metadata|Jangan assume source absence berarti zero/ready|
| Late correction effective sebelum cutoff |New source correction+assessment/snapshot delta, as-of semantics|Tak memalsukan knowledge historis atau duplicate success|
| Permission revoked saat projection belum apply |Tolak penggunaan baru berdasarkan current rights/source controls|Jangan tunggu index refresh|
| Schema/semantik baru |Version contract, compatibility/unknown handling review|Consumer lama tidak default allow atas field/semantik tak dikenal|
| Partial consumer failure |Mark pending/retry scoped/reconcile dari source|Domain sah tidak otomatis dibatalkan|
| Resource archived/terms ended |Evaluate source/history/phase policy|Tidak auto-delete data/close payment/revive old grant|

## 6. Integrasi eksternal dan fase
Bila integrasi pelanggan/vendor diusulkan, pilih pertanyaan konkret, owner, workflow/manual baseline, expected benefit, source-of-truth, account/data rights, capability minimum, scope/terms/maintenance/cost, secret management responsibility, event/result semantics, reconciliation, disable/exit/export dan phase readiness. Jangan menganggap OAuth/API/gateway/mitra legal/keuangan tersedia.

- Data masuk dari sistem pelanggan/callback/AI retrieval memerlukan provenance/rights/schema check; source evidence belum confirmed.
- Data keluar punya minimal payload/current purpose/recipient rights; secret/token bukan log/thread/notification bebas.
- Perubahan external terms, invoice atau accepted result memerlukan owner source dan authority domain, bukan integration-admin universal.
- Pembayaran kompleks/financial execution hanya fase/partner/proses yang sah kelak; P1 reference/manual reconciliation dibedakan execution.
- AI fase5 model boundary, consent/purpose/log/retensi/model/vendor review DEC-044; output draft, bukan command berotoritas.
- Disable integrasi tidak menghapus histori sah atau membatalkan efek confirmed; event tertunda/source uncertainty harus diselesaikan sesuai source policy.

## 7. Kontrak delivery dan ekspor
Delivery statuses queued/sent/failed/withheld U terpisah dari source decision. Recipient/purpose/content scope diperiksa saat enqueue dan serah; revoke/retention/source unavailable dapat withhold konten walau status domain sah. Retry hanya delivery yang perlu. Attachment/link bukan loophole membaca source privat. Jangan mengungkap hidden relation lewat count/filter/explanation/notifikasi existence.

Export menyertakan ID/requester/purpose/audience/resource/source-version/definition/as-of/cutoff/coverage/retention-redaction basis dan status terpisah. Request/prepared bukan delivered. Tidak menjanjikan tarik salinan luar yang sudah diunduh sah; limitation harus jujur.

## 8. Fixture yang wajib diturunkan ke delivery scenarios
Duplicate same/different payload; revoke saat request/commit/worker/delivery; source unavailable/mandatory audit failure/timeout unknown; stale/out-of-order/gapped version; correction after report cutoff; partial consumers; schema unknown; failed notification; manual operator tanpa mandate; wrong tenant/recipient; external callback reported≠confirmed; AI injection sebagai data, bukan authority.

Rujukan AC aktual: Operations AC055–066; Insights AC037–046; Commercial AC061–066; Join AC060/066; Capability AC041/044. Skenario sumber tetap di masing-masing spec. Fixture belum dieksekusi aplikasi, tidak menambah748 AC formal.

## 9. Keputusan dan kesiapan
Owner teknologi/produk/source domain/pemilik informasi perlu memilih kontrak eksternal konkret DEC-009, ordering/retry/ID retention/unknown reconciliation DEC-008/032, ACL/disclosure/retention DEC-007/025/035/043/044, clock/notification DEC-031/039, finance source/complex partner DEC-037/038. Semua OPEN. API/schema final, vendor/broker, angka capacity/SLA/recovery/retention belum dipilih. Sesi43–45 rekonsiliasi/audit belum selesai, tiada coding/outreach/riset eksternal atau validasi produksi.

## Rekonsiliasi43–45 —17 November2026
[Rekonsiliasi43](../00-governance/reviews/43-cross-module.md) dan[walkthrough44](../00-governance/reviews/44-walkthrough.md) menaut sourceeffect/auditcertainty/version/currentauthority ke12domain. Queue/delivery ACK bukan confirmed source outcome;timeout bukan failed/rollbackpasti. Unknown effect reconcile logicalaction/source before repeat,sameIDdifferentpayload conflict,stale callback tidak overwrite.
Source effective→applied lag danpermission revoke ditampilkan/ditahan applicable,tidak menunggu delivery atauhandoff. Business compensation/refund/contract undo tetapdomainauthority,tidak inverse teknis otomatis. [Audit45](../00-governance/final-audit.md) bukan API/vendor/broker/realtime/atomicity atauruntime proof;semua productionparameters/sourcepartner tetapOPEN.
