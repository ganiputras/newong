# CROSS-DOMAIN-MODEL — Entitas, relasi dan invariant

**Contoh penelusuran.** Pelaksana mengirim versi kedua dari satu hasil. Mulailah dari identitas paket dan versi kiriman di Workspace. Ikuti rujukannya ke putusan Acceptance untuk versi tersebut dan ke versi kriteria dalam Agreement. Jika yang ditemukan baru tanda terima kiriman, pembaca masih perlu mencari putusan pemeriksa. Pertahankan identitas versi pertama agar alasan perbaikan tetap dapat dijelaskan.

| Metadata | Nilai |
|---|---|
| Status |review-ready sebagai draf konseptual sesi25; belum approved/schema fisik/implementasi |
| Tanggal |17 November2026 WIB |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) BP-04/06/07/08/09/10/12/13/14/16/17/18/19/20; semua12 pasangan modul |
| Snapshot |main41219ff2774da7533bf1d7e868d610cf7477c125, Insights adalah draf run ini; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Dependensi |[01-identity](../02-features/01-identity.md), [02-capability](../02-features/02-capability.md), [03-opportunity](../02-features/03-opportunity.md), [04-join](../02-features/04-join.md), [05-agreement](../02-features/05-agreement.md), [06-workspace](../02-features/06-workspace.md), [07-acceptance](../02-features/07-acceptance.md), [08-orchestration](../02-features/08-orchestration.md), [09-trust](../02-features/09-trust.md), [10-commercial](../02-features/10-commercial.md), [11-platform-operations](../02-features/11-platform-operations.md), [12-insights](../02-features/12-insights.md) |
| Fase/keputusan |P1 fondasi/data dasar; otomasi/AI/pembayaran kompleks fase lanjut; DEC-006–044 OPEN |
| Batas |Model konseptual turunan U, bukan DDL/API/stack final; blueprint B dan istilah domain sumber tetap otoritatif |

## 1. Pemilik data dan identitas
Setiap entity/source fact mempunyai satu domain owner yang menetapkan lifecycle dan authority. Modul lain mereferensikan ID/revisi/source-as-of atau membuat assessment sendiri dengan provenance; tidak menulis status sumber melalui field report/case/AI bebas. Domain owner fungsional bukan orang yang telah ditunjuk: individu/kuorum tetap keputusan pemilik.

Akun (orang yang bertindak), party (organisasi/profesional), customer/payer/beneficiary, role assignment, mandat mewakili dan grant resource-purpose adalah identitas berbeda. Selalu catat actor_context dan party_on_behalf_of bila relevan; satu account multi-org tidak menyatukan authority. Nama yang sama bukan kunci merge; source ID ambiguity menjadi gap.

## 2. Kamus konseptual
Field pada tabel adalah minimum semantik untuk diturunkan ke desain, bukan semua kolom wajib universal. Parameter minimum menurut aksi/phase/policy masih OPEN. Draft dapat gap; aksi berdampak memerlukan minimum domain terkait.
| Owner | Entity | Identity/relasi sumber | Data/state penting | Invariant/batas |
|---|---|---|---|---|
| Identity | Account/Contact/Persona | account_id;contact_id;persona_id | account state/contact ownership/professional context refs; source revisions | Persona independen bukan organisasi fiktif; account sama bisa multi-org tanpa hak silang |
| Identity | Organization | organization_id | profile/operational/verification states terpisah | Nama/domain bukan unique legal identity atau verified |
| Identity | Membership | membership_id + org/account | role/lifecycle/source/current validity | Aktif membership bukan mandat bisnis/proyek |
| Identity | Mandate | mandate_id + grantor/grantee/context/scope | accepted/effective/end/revoke/authority basis | Subset authority dan source version, restore tidak revive terminal |
| Identity/access | ResourceGrant/PurposeRight | grant_id + resource/purpose/audience | read/write/action/export/derive/publish rights dan basis/effective | Project membership bukan child/analytics/training rights; schema final OPEN |
| Identity/Join | Invitation | invitation_id + target/context/kind | pending/accepted/declined/revoked/expired sumber | Org invitation berbeda project participation; forwarded link bukan authority |
| Capability | Offering/Category | offering_id/category_definition_version | services/skills/criteria/source/declared claim | Profile edit bukan verification atau freshness confirmation |
| Capability | CapacityDeclaration/Pool | declaration_id/pool_id/unit/window | declared/confirmed/available/unknown/stale/source cutoffs | Pool bersama tidak digandakan; reservation bukan deklarasi |
| Capability/Trust | Evidence/UsagePermission | evidence_id/source_version; permission_ref | claim/source/method/date/scope/expiry/purpose/audience | Ringkasan/file/subject/edge rights terpisah |
| Opportunity | Opportunity/RequirementVersion | opportunity_id + criteria_version | owner_party_ref individu atau organisasi; actor_context_ref serta dasar otoritas pada mutasi; draft/published/selection/decision/closed; required/preferred/applicability | Pergantian konteks aktor tidak mengubah pihak pemilik. Closed/cancelled/new search mengikuti sumber. Syarat wajib yang belum diketahui belum dinyatakan terpenuhi. |
| Opportunity | CandidateEvaluation/Selection | evaluation_id/candidate_party/package/criteria_version | meets/fails/unknown per mandatory, preference/reason; selected source | Selected bukan participation active/reserved |
| Join | Participation/PartyRole | participation_id + party/package/terms_version | invited/interested/evaluated/approved/accepted/active/exiting/ended | Org/professional party stabil, wakil account berbeda |
| Join | Handoff/Replacement | transition_id/old/new/source_refs | responsibility/access/terms readiness/effective | Revoke segera; successor gate dan overlap capacity terpisah |
| Agreement | Collaboration/ScopeBaseline | collaboration_id/baseline_id/version | parties/scope/primary/acceptor/criteria/terms/readiness | Effective terms dapat mendahului Join active; jangan gate melingkar |
| Agreement | ChangeRequest/Approval | change_id/baseline/affected scopes | proposed/review/approved/rejected/effective/correction | Draft/delivery bukan approval; source accepted terms tidak overwrite |
| Agreement | Compensation/UsageTerms | terms_id/source_version | payer/payee/unit/basis/period/trigger/ownership/use/cancel/refund refs | Revenue share source bukan transfer/split/escrow/izin publikasi |
| Workspace | Workspace/Project | project_id/collaboration_id | preparing/active/paused/archived source, settings/rights | Archive/closed workspace bukan accepted/paid/NSM |
| Workspace | Task/Assignment | task_id/primary/owner scope/version | todo/in-progress/done/reopened source actual | One primary accountable; task done bukan hasil accepted |
| Workspace | Document/Discussion/Template | resource_id/version/thread/template_id | content/metadata/audience/provenance | Template sanitized struktur, tanpa client data/approval/grant warisan |
| Workspace/Acceptance | ResultUnit/Submission/Manifest | result_unit_id/cycle/submission_id/manifest_version | scope/criteria/bukti/source versions; submitted/withdrawn | Cycle baru bukan collaboration baru; read receipt bukan review |
| Acceptance | Review/Decision | review_id/decision_id/unit/cycle/criteria_version | pending/clarify/rework/rejected/accepted/corrected/source authority | Accepted satu unit bukan accepted scope lengkap atau paid |
| Acceptance | ClosureAssessment/EligibilityInput | assessment_id/collaboration/baseline/source_cutoff | results/kewajiban/source money/usage/party confirmations/gap | Closure administratif terpisah BP-16 eligibility/payments |
| Orchestration | DependencyEdge/Readiness | edge_id/condition/source-target-version; assessment_id | required/optional/alternative, unknown/ready/blocked/gap | Done/accepted/receipt/ready/paid bukan sinonim; hidden path disclosure aman |
| Orchestration | Impact/Alert/SLAReference | episode_id/source/obligation/definition_version | actual/forecast/ack/escalation/clock/terms/calendar | Sent/ack bukan recovered; snooze bukan pause clock tanpa policy |
| Orchestration | Rule/Attempt/SourceEffect | rule_id/version/attempt_id/logical_action_id | phase/allowlist/guard/approved/held/unknown/reconciled | Manual/P1 beda engine; unknown bukan ulang efek bebas |
| Trust | Verification/Confirmation | case_id/subject/scope/method/source_version | requested/needs-info/review/outcome/expiry/correction | Paid/checklist bukan verified; confirmation bukan acceptance/consent |
| Trust | Review/Response/Moderation/Appeal | review_id/report_id/decision_id/appeal_id | eligible involvement/context/dimensions/reviewer/conflict/standing | Report dugaan bukan verdict; response bukan author edit/veto |
| Trust | Passport/ScoreMethod | passport_snapshot_id/method_version | selected evidence/as-of/coverage/rights/limitations | Subset bukan lengkap; score universal lanjutan, no-history bukan0 |
| Commercial | Customer/Offer/Quote/Order | customer_id/offer_version/quote_id/order_id | payer/beneficiary/customer/actor; scope/unit/currency/period/terms approvals | Customer/payer bukan project rights, quoted bukan invoice/cash |
| Commercial | Subscription/Entitlement/Meter | term_id/entitlement_revision/meter_definition_id/pool | requested/approved/source-effective/applied, usage ledger/reserved/consumed/unknown | Eligibility fungsi bukan ACL; member/invite bukan billable seat default |
| Commercial | Invoice/Adjustment/Credit | invoice_id/item/source_version/adjustment_id | draft/issued/delivered/corrected/void; currency/basis/authority | Invoice/credit/approval bukan cash/transfer/refund |
| Commercial | PaymentEvidence/Allocation/Refund | evidence_id/allocation_id/refund_id/source/action | reported/confirmed/unmatched/partial/duplicate/reversed/disputed/unknown; beneficiary | No double allocation/refund; unknown reconcile, cash sumber sah |
| Commercial | ServiceOrder/FeeEvent | service_order_id/terms_version;unique_fee_event_id | scope/output/owner/capacity/price basis/trigger/correction | Delivery sourcing bukan selected/Join, paid verification bukan rating |
| Operations | SupportCase/Assignment/Followup | case_id/cycle_id/assignment_revision | recorded/assigned/waiting/escalated/resolved/closed/reopened; gap | Owner case bukan source grant/domain authority; close bukan NSM |
| Operations | Incident/ControlDecisionRef | incident_id/source decision/affected scopes | suspected/confirmed/recovery/unknown; restriction refs source | Aplikasi pulih bukan sengketa selesai atau liability verdict |
| Operations | Effort/CostBasis | activity_id/entry_id/source correction | actual/estimate/unknown, labor/elapsed/overlap/allocation/rate/currency | Missing bukan gratis/invoice; joint work tidak double-count |
| Insights | MetricDefinition/Snapshot | definition_id/version/snapshot_id/job_id | unit/cohort/window/timezone/cutoff/coverage/quality/unknown | Filtered bukan seluruh network; denominator0 undefined |
| Insights | SuccessAssessment | assessment_id/unique_collaboration_id/source_revision | eligible/ineligible/unknown/reassessed/delta | BP-16 sekali kolaborasi, bukan per milestone/case/payment |
| Insights | GraphView/Recommendation | view_id/node-edge/source-purpose refs;suggestion_id | scoped/as-of/coverage/constraints/reason/gap/review | Graph bukan rights/reservasi; retain bukan selection |
| Insights | Experiment/AIPlan | protocol_id/version/exposure_id/plan_id/model_config_ref | baseline/guard/stop/evaluation; draft/gap/review/proposals | AI fase5, protocol bukan uplift, draft bukan approval semua pihak |
| Lintas | Audit/LogicalAction | audit_id/action_id/source_version | actor/context/purpose/authority/policy/reason/outcome/effective+recorded time/certainty | Audit minimum aman; mandatory uncertainty tidak success |
| Lintas | Delivery/Export/Projection | delivery_id/export_id/projection_revision/source_ref | queued/sent/failed/withheld;prepared/delivered;source-effective/applied | Recheck rights saat serah; delivery bukan keputusan, projection bukan source mutlak |

## 3. Kardinalitas dan relasi
| Hubungan | Kardinalitas konseptual | Ketentuan |
|---|---|---|
| Account↔Organization |many-to-many melalui Membership|Membership state/role bukan mandat; organization bukan project tenant permission universal|
| Mandate→actor/party/scope |many per actor/party; setiap mandate source authority sendiri|Authority chain/subset/validity/revocation dievaluasi terkini, tiada hak silang context|
| Party→Capability |one-to-many offering; evidence/pool dapat shared berizin|Pool/claim ID/source tidak digandakan ketika tampil di banyak offerings|
| Opportunity→CandidateEvaluation |one-to-many per party/package/criteria_version|Mandatory/preference/source facts terpisah selection/Join|
| Collaboration→Participation |one-to-many party/package/terms baseline|Dapat A/B/C atau org+independen; pengganti/keluar tercatat tanpa delete sejarah|
| Collaboration→ScopeBaseline/Change |one-to-many versi/permintaan; satu baseline effective per scope menurut policy|Partial/overlap/correction memerlukan aturan domain, bukan newest timestamp wins|
| Collaboration↔Project |relasi ber-ID, kardinalitas final DEC-024|Jangan hardcode one-to-one tanpa keputusan; BP-16 unique collaboration terpisah project/stage|
| Project→Task/Result/Resource |one-to-many; result scope/criteria/acceptor terhubung baseline|Task primary satu; banyak executor/reviewer boleh, tiap outcome punya otoritas jelas|
| ResultUnit→SubmissionCycle→Decision |one-to-many cycles/decisions/versions|Decision mengacu manifest/criteria/source authority; accepted unit tidak otomatis full collaboration|
| DependencyEdge→source/target condition |banyak edge lintas aktivitas/resource menurut domain|Conditions/readiness/source scope termasuk hidden nodes, validasi aman tanpa disclosure|
| Evidence↔Source/Permissions |many source refs dan usage grants scoped|Confirmation/use/publish/file/graph/training berbeda|
| Customer→Commercial orders/terms/invoice |one-to-many; payer/beneficiary dapat pihak berbeda|Tidak mewariskan data rights atau vendor compensation|
| PaymentEvidence↔Invoice |allocation ber-ID dan basis sah, dapat many-to-many sesuai policy|Sum/allocation/currency/source certainty dan reverse/unknown direkonsiliasi|
| Case↔DomainResources |references scoped; case-child memiliki owner/hak sendiri|Case/grant parent tidak mewariskan child rights; closure tidak mengubah source|
| Metric/Suggestion/Plan→source versions |many-to-many references dengan purpose/coverage|Derived output tidak menaikkan authority atau source truth; model draft bukan keputusan|

## 4. Invariant lintas modul dan rujukan nyata
| ID U | Invariant | BR/FEAT/AC sumber contoh |
|---|---|---|
| INV-01 |Membership≠mandate≠project/resource-purpose rights≠entitlement|Identity FEAT006/AC064; Capability AC041; Operations BR002/FEAT010/AC061; Insights BR002/AC041|
| INV-02 |Invite/selected/approved/terms effective/active/grant-ready adalah gate berbeda|Join FEAT001–010; Operations BR006/AC013/016; Insights BR010/AC014|
| INV-03 |Task done/submitted/reviewed/accepted scope/ready/receipt/paid/ownership/publication terpisah|Workspace AC058; Acceptance AC058; Operations AC044/061; Insights AC010/043|
| INV-04 |Source-effective tidak sama projection-applied, callback arrival bukan source order|Orchestration AC057; Commercial AC066; Operations AC027/033/062; Insights AC007/039/042|
| INV-05 |Source uncertainty/audit wajib tidak pasti direkonsiliasi sebelum retry|Operations BR024/AC055/056/062; Insights BR030/AC039/042; Identity AC064 untuk dependency gate|
| INV-06 |Koreksi/history bukan overwrite; restore tidak revive terminal grants|Identity FEAT008; Trust FEAT006/008; Operations AC033/034; Insights AC007/012|
| INV-07 |Source read bukan semua tujuan/pemirsa; aggregate/graph/snapshot bukan izin abadi|Join AC066; Operations AC058/059/065; Insights AC019/022/037/041/045|
| INV-08 |Unknown≠zero≠N/A≠denied≠empty; denominator0 undefined|Capability AC044; Operations AC049–052/066; Insights AC005/008/020/046|
| INV-09 |Harga/score/AI/complex execution tidak diberi default atau dipercepat ke MVP|Trust AC055; Commercial AC064; Operations AC041/064; Insights AC026/030/033/044|
| INV-10 |BP-16 satu unique eligible collaboration; milestone/case/payment bukan tambahan sukses|Acceptance source eligibility; Operations AC053/063; Insights BR006–008/FEAT003/AC009–012/043|

Rujukan singkat memakai dokumen linked metadata, bukan ID baru domain. INV adalah kontrak U untuk rekonsiliasi, bukan BR/AC aplikasi tambahan dan tidak menambah748 AC.

## 5. State, waktu dan transaksi bisnis
Minimal metadata setiap keputusan: stable object ID/source domain, source/base revision, actor/context/on-behalf-of, purpose/authority/policy basis, logical_action_id, reason/outcome, effective_at, recorded_at dan certainty. Untuk assessment tambah definition/model/source versions, as_of/cutoff/coverage. Tidak semua resource membutuhkan semua field selalu; minimum per aksi ditetapkan sumber.

Validitas waktu/interval/calendar/clock/daylight/unit/precision policy tidak dipinjam antar domain. Contoh TTL invitation tidak menjadi capacity freshness; SLA pause tidak dari UI snooze; source effective bukan processing arrival. Batas tepat T diuji sesuai policy fixture, tanpa angka produksi.

Perubahan lintas domain melalui proposal/keputusan/source refs dan acknowledgement yang jelas. Tiada janji satu transaksi seluruh modul. Source committed tetapi projection/delivery gagal berarti pending/reconcile turunan, bukan putusan dibatalkan atau diulang. Source effect unknown tidak otomatis failed. Business compensation butuh owner/basis domain, bukan inverse technical retry yang memindahkan uang/hak.

Source facts/source decisions/projections/snapshots/delivery/audit dipisah. Readiness assessment tak dapat mengarang acceptance; source payment reported tidak confirmed; invoice credit tidak refund cash. Eligibility revenue/meter/reservation source authority masing-masing.

## 6. Handoff utuh A/B/C/D dan sumber otoritatif
| Tahap | Source input→output | Gate/batas |
|---|---|---|
| Kebutuhan |Opportunity draft/criteria→published|A berwenang; helper draft bukan publish|
| Kandidat/undangan |Capability source→evaluation/selection; known vendor invite|Mandatory source/availability unknown bukan pass/reserve|
| Join/terms |Participation party/package dan Agreement baseline→approval/acceptance/effect|Terms effective dapat persiapan sebelum active; tiada syarat melingkar bahwa semua active dulu baru terms dapat disepakati|
| Pelaksanaan |Workspace tasks/result units/docs→actual/submission|Roles/current rights; work done bukan accepted|
| Serah terima/dependency |Manifest/criteria→Acceptance decision; edge condition→readiness|Receipt/ready/accepted/paid terpisah; impact tidak auto-shift terms|
| Pengalaman/komersial |Accepted source/context→Trust evidence berizin; order/invoice/source cash|Confirmation bukan publication, bayar bukan rating/hasil|
| Operasi/Insights |Case/effort/source facts→help/report/eligibility/suggestion|Case closed bukan NSM; A+B+C+D satu collaboration bila scope source confirmed memenuhi BP-16|

## 7. Exception dan fixture rekonsiliasi
- Account multi-org dengan actor_context salah harus denied tanpa bocoran; independent D tanpa org fiktif.
- Concurrent invite revoke/accept, two owners/reassign, baseline change/review, result correction/dependency readiness, payment allocation/refund retry, case reopen/close.
- Unknown source effect/audit required, duplicate logical action same/different payload, stale callback dan source version gap. Reconcile sebelum retry.
- Revoke saat export/graph inference/model-output antre. Hidden child/edge rights tidak diwariskan; minimal safe metadata policy.
- One pool/multiple offerings, joint effort/multiple case refs, one collaboration/multiple project phases/accepted result/cases. Dedup berdasarkan unit logis, bukan row counts.
- Policy mandatory/phase/authority/definition/cohort minimum belum ada: tahan gate bergantung, draft/intake sah boleh gap.
- Late correction/source as-of: histori/version/delta, tidak mengaku known saat cutoff lama atau merubah outcome pihak lain.

Ini fixture dokumentasi untuk sesi43–44, bukan tes aplikasi dieksekusi. Semua748 AC modul belum dieksekusi; kualitas model konseptual diuji melalui review source/cakupan/tautan, bukan klaim software bekerja.

## 8. Keputusan dan batas siap bangun
DEC-006–044 tetap OPEN dan menentukan authority, sumber/phase/policy minimum, taxonomy, schema cardinality, retention/disclosure, timing dan kualitas. Tidak menciptakan keputusan tertutup atau asumsi legal. Minimum fisik schema/API/event/transaction/retention ID dibahas setelah [access-data](access-data.md) dan [integrations-events](integrations-events.md)/[quality-operations](quality-operations.md) serta backlog/delivery yang kini tersedia sebagai draf. Pemilik menyetujui policy sebelum pembangunan yang bergantung. Sesi43–45 untuk rekonsiliasi dan audit akhir; model ini draf review-ready konseptual, keseluruhan belum siap final.

## Rekonsiliasi43–45 —17 November2026
[Rekonsiliasi43](../00-governance/reviews/43-cross-module.md) menyelaraskan12 source contracts/10 invariant/BP01–20;[walkthrough44](../00-governance/reviews/44-walkthrough.md) menelusuri16 DEL expected sintetis;[audit45](../00-governance/final-audit.md) mencatat kesiapan draf/gap.
Source facts/decisions,assessment,projection/delivery danactor/party/mandate/resource-purpose rights/entitlement tetap berbeda. Unit task/result/cycle/participation/collaboration/meter/payment/activity tidak digabung sebagai logicalcount yangsama. Physical schema/cardinality/policy production tetapOPEN;fieldcontract bukan APIimplementasi. Semua330 BR/120 FEAT/748 AC baseline tetap,belum app execution/ownerapproval.

## Rujukan dana proyek pada usulan opsi A

Penambahan konseptual untuk satu paket dengan pelunasan setelah penerimaan penuh. Pemilik catatan kewajiban dan konfirmasi mengikuti DEC-022/029. [Spesifikasi pencatatan](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal)

| Fakta sumber | Rujukan dan batas |
|---|---|
| Ketentuan efektif dan putusan hasil | Agreement menyimpan versi ketentuan, paket dan termin. Acceptance menyimpan unit, versi hasil, putusan dan koreksi. Catatan kewajiban merujuk keduanya. |
| Kewajiban proyek | Gunakan identitas paket dan termin logis yang stabil. Revisi ketentuan atau hasil memperbarui jejak dan dapat memerlukan penilaian dampak. Jumlah, mata uang, pembayar, penerima dan jatuh tempo mengikuti dasar yang berlaku. |
| Laporan dan konfirmasi dana eksternal | Bedakan ID aksi pelaporan dari identitas transaksi pada sumbernya. Satu transaksi terkonfirmasi diterapkan satu kali dalam lingkup pilot yang disetujui. Konflik pencocokan diperiksa sebelum mengubah saldo. |
| Tagihan layanan platform | Commercial memiliki invoice dan alokasi platform. Catat relasi proyek hanya pada rujukan yang disetujui. Rujukan dan hak invoice platform tidak menjadi dasar status dana proyek. |

Status hasil, penutupan paket dan kepastian dana direkonsiliasi dari sumber masing-masing. Rancangan ini memandu simulasi, dengan bentuk penyimpanan fisik dan kebijakan produksi tetap mengikuti keputusan pemilik.
