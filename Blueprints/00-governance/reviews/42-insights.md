# Pendalaman42 — Insights: definisi, kohor, graph dan batas AI
| Metadata | Nilai |
|---|---|
| Status |review desain selesai sebagai draf;belum approved/tes aplikasi atauobserved customer uplift |
| Tanggal |17 November2026 WIB |
| Snapshot main |aa3ec3184782d09ba108c047b76458923d5997f4 |
| Sumber |[BUS](../../01-business/12-insights.md),[SPEC](../../02-features/12-insights.md),[Acceptance37](37-acceptance.md),[Trust39](39-trust.md),[Commercial40](40-commercial.md),[Operations41](41-platform-operations.md),[keputusan](../decisions.md) |
| Blueprint |[sumber](../../Business_Orchestration_Network.md) BP02/04/06/07/08/09/10/12/13/14/15/16/17/18/19/20,blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Cakupan |30 BR/10 FEAT/46 AC baseline tetap;46 review rows/10 area,12 fixture,contoh sintetis BP16 dan5 gap policy |
| Fase |P1 metrik/basic source/manual,graph/analitik/rekomendasi bertahap,AI fase5 danscore universal setelahbukti/metode |
| Keputusan |DEC042/043/044 terkait007/008/009/014–018/026/029/032/035/038/041 OPEN |

## 1. Source danbatas bukti
B=blueprint NSM unique collaboration lintaspihak,source-basedmetrics/activation/reuse/economics,izin data/graph danAI jangka panjang yangmenunggu bukti/readiness. U=definition/snapshot/assessment/graph/protocol/fixture di sini. A=contoh synthetic BP11,bukan dataset pelanggan atauhasil eksperimen nyata.

Insights tidak menulis accepted/paid/Joinactive/Trustchecked/source capacity karena report/suggestion/AI draft. Semua facts memakai owner domain/source revisions/current rights. Read source project bukananalytics/publish/train purpose,admin/payer/assignment bukan seluruh data. Missing/private/unavailable/no-history bukan0/reputasi buruk.

## 2. Contract definisi dantime
| Bagian U | Field/decision applicable | Batas |
|---|---|---|
|Definition|Question/owner/version/unit/formula/inclusions-exclusions,purpose/audience/source contracts|Versi definisi baru bukan rewrite snapshotlama;unit berbeda tidak dicampur|
|Cohort|Eligibility/startunit/maturity/window/timezone/cutoff/exclusions/cancel/late/pending|Immature ataucensored belum siap dijadikanfinal ratio;cancel/late tidak dibuang demiangka bagus|
|Source|Domain/object/logicalID/version,effective/recorded/observed/as-of times,authority/rights|Arrival bukan source order,nama sama bukanidentity/source merge|
|Quality|Provenance/freshness/completeness/conflict/availability/coverage/unknown|Threshold/grade/metode quality belumdipilih,bukan defaultcurrent ataufail|
|Assessment|Definition/source refs/eligibility/current-basis/reason/as-of/correction delta|Historic valid source bukan current basis jika sources/rights berubah|
|Report|Unit/cohort/window/cutoff/coverage/permission-filtered scope/numerator/denominator|Denominator0 undefined,missing bukan0,subset bukan network total|
|Graph|Node/edge type/source/context/version/purpose/freshness/permission/path|Edge/nodecount bukan confirmed supply/reserved/efek jaringan terbukti|
|AI/experiment|Phase/model-policy-source versions/inputpurpose/protocol/baseline/exposure/guard/stop/review|Simulation/protocol/draft bukan observedbenefit/productionapproval|

Late correction harus membedakan effect time sumber,recorded/processing time danas-of/cutoff laporan. Snapshot historis tidak dipalsukan menjadi“sudah tahu saat itu”. Recompute menghasilkan versi/assessment/delta tertaut,tanpa menambah unit logis. Aturan measurementperiod/start/clock dancorrectioncount masihDEC042/029.

## 3. Sepuluh area per-fitur
| FEAT suffix | Area | Fokus |
|---|---|---|
| 001 | Definitions | Owner/question/definition version/unit/formula/inclusions/cohort/window/timezone/cutoff/source-purpose rights;draft gap tidak effectivepolicy. |
| 002 | Snapshots/quality | Logical IDs/dedup/source version/effective-recorded-as-of/correction/conflict/coverage/freshness;unknown/filtered bukan0/whole-network. |
| 003 | BP16 eligibility | Unique collaboration composition/scopecompletion/confirmed authority;milestones/tasks/payments/cases/versions bukan ekstra success;correction reassess. |
| 004 | Funnel/cohort | Mandatory candidate source,response versusdelivery/selected/active,completionmaturity/cancel/late/pending,activation/reuse dari sourcekolaborasi. |
| 005 | Economics/disclosure | Revenue/cash/GMV/paidcontinuation/effort allocation/sourcecomparability,denominator0/unknown;aggregate/filter/smallcohort privacy tidak otomatisaman. |
| 006 | Graph | Node-edge typed/source/version/context/purpose/currentrights,hidden relations/inference,freshness/availability,dedup;graph bukan reserve/permission. |
| 007 | Recommendation | Objective/mandatory-preference/constraints/source reasons/gap,phase/method/evidence scoregates,human domainapproval;retain bukan execution. |
| 008 | Experiment | Baseline/protocol/eligibility/assignment/exposure/rights/guard/stop/observedsource/cost/coverage;draft/simulation bukan uplift atauapprovalproduksi. |
| 009 | AI plan | Fase5 source input/output minimum/purpose/modelboundary/gaps/unsupported claims/human review;external data bukan authority/training licence. |
| 010 | History/export | Source-definition-model-policy versions/cutoff/coverage/certainty/audit,rights saatserah danretention;stalecallback/unknown retry bukan duplicate action. |

## 4. Review46 AC source
SPEC lengkap tetap sumberGiven/When/Then/BR. Row001–040 khusus perfitur4 AC,041–046 guard lintas applicable. Semua reviewed-design/not-run,bukan actual app outcome atauACbaru.
| AC source | BR source | Then source yang diperiksa | Area |
|---|---|---|---|
| AC-INSIGHTS-001 | BR-INSIGHTS-001 | versi/diff/source tersimpan dan snapshot v1 tidak rewrite atau dicampur diam-diam | Definitions |
| AC-INSIGHTS-002 | BR-INSIGHTS-002 | ditahan sesuai purpose/rights, bukan diwarisi dari read grant | Definitions |
| AC-INSIGHTS-003 | BR-INSIGHTS-001, BR-INSIGHTS-030 | draft gap dapat disimpan tetapi effective POLICY_REQUIRED/denied, tanpa default angka | Definitions |
| AC-INSIGHTS-004 | BR-INSIGHTS-001, BR-INSIGHTS-030 | source satu versi konsisten, konflik direkonsiliasi dengan audit tanpa overwrite | Definitions |
| AC-INSIGHTS-005 | BR-INSIGHTS-003, BR-INSIGHTS-015 | unknown/error/filtered coverage dibedakan empty/zero, bukan seluruh jaringan | Snapshots/quality |
| AC-INSIGHTS-006 | BR-INSIGHTS-004 | dedup unit logis, ambigu ID ditandai bukan merge nama/row count | Snapshots/quality |
| AC-INSIGHTS-007 | BR-INSIGHTS-005 | new version/delta/as-of/effective-recorded time tertaut tanpa memalsukan known-at-time atau stale overwrite | Snapshots/quality |
| AC-INSIGHTS-008 | BR-INSIGHTS-014, BR-INSIGHTS-030 | undefined/unknown dan unit/basis terlihat, bukan0 atau jumlah tak sah | Snapshots/quality |
| AC-INSIGHTS-009 | BR-INSIGHTS-006 | satu unique collaboration eligible, lintas pihak dan source refs tampak | BP16 eligibility |
| AC-INSIGHTS-010 | BR-INSIGHTS-006, BR-INSIGHTS-007 | tidak eligible sukses; cancelled/in-review/unknown terpisah | BP16 eligibility |
| AC-INSIGHTS-011 | BR-INSIGHTS-004, BR-INSIGHTS-007 | hanya satu collaboration sukses jika seluruh syarat terpenuhi; milestones indikator progress terpisah | BP16 eligibility |
| AC-INSIGHTS-012 | BR-INSIGHTS-008 | new assessment/delta/source revision tertaut, bukan sukses baru atau rewrite histori | BP16 eligibility |
| AC-INSIGHTS-013 | BR-INSIGHTS-009 | belum eligible dan peluang belum mendapat kandidat tetap terlihat | Funnel/cohort |
| AC-INSIGHTS-014 | BR-INSIGHTS-010 | delivery/response/approval/active dipisah menurut source dan window | Funnel/cohort |
| AC-INSIGHTS-015 | BR-INSIGHTS-011 | cancelled/late tidak dikeluarkan diam-diam, maturity/pending dan denominator definition tampak | Funnel/cohort |
| AC-INSIGHTS-016 | BR-INSIGHTS-012 | proxy tidak dihitung activated/reused, source org+collaboration/window wajib | Funnel/cohort |
| AC-INSIGHTS-017 | BR-INSIGHTS-013, BR-INSIGHTS-014 | revenue/cash/GMV/source continuation terpisah, tanpa sum/retained dari invoice saja | Economics/disclosure |
| AC-INSIGHTS-018 | BR-INSIGHTS-016, BR-INSIGHTS-014 | basis dedup/allocation/kind tampak, unknown bukan0/gratis atau invoice pelanggan | Economics/disclosure |
| AC-INSIGHTS-019 | BR-INSIGHTS-002, BR-INSIGHTS-018 | disclosure policy/current purpose rights wajib; tanpa dasar tahan, ringkasan bukan otomatis aman | Economics/disclosure |
| AC-INSIGHTS-020 | BR-INSIGHTS-003, BR-INSIGHTS-013, BR-INSIGHTS-014 | scope/unknown/comparability tampak, bukan total jaringan/rasio0 atau forecast sebagai actual | Economics/disclosure |
| AC-INSIGHTS-021 | BR-INSIGHTS-017 | type/source/context/version/as-of/coverage tampak dan hak node-edge diperiksa | Graph |
| AC-INSIGHTS-022 | BR-INSIGHTS-018 | disclosure dicegah menurut policy, tidak membocorkan hidden relation | Graph |
| AC-INSIGHTS-023 | BR-INSIGHTS-019 | declared/confirmed/freshness/availability dipisah, bukan reserved/siap dari edge count | Graph |
| AC-INSIGHTS-024 | BR-INSIGHTS-004, BR-INSIGHTS-028 | ambiguity/phase gap ditahan, bukan merge/free access atau syarat AI untuk MVP | Graph |
| AC-INSIGHTS-025 | BR-INSIGHTS-019, BR-INSIGHTS-020 | objective/alasan/wajib-preferensi/gap/source versi terbaca sesuai hak, tanpa janji availability/reservasi | Recommendation |
| AC-INSIGHTS-026 | BR-INSIGHTS-021, BR-INSIGHTS-028 | no-history bukan nol/buruk dan paid bukan rating; score universal gated methodology/evidence/phase | Recommendation |
| AC-INSIGHTS-027 | BR-INSIGHTS-025 | domain approval current authority tetap wajib, retain bukan select/Join/grant/charge | Recommendation |
| AC-INSIGHTS-028 | BR-INSIGHTS-020, BR-INSIGHTS-030 | pending/gap/reconcile tampak, tidak success atau mandatory pass dari preferensi | Recommendation |
| AC-INSIGHTS-029 | BR-INSIGHTS-022 | ditandai hipotesis/protocol belum bukti, baseline/cohort/quality/cost wajib untuk evaluasi | Experiment |
| AC-INSIGHTS-030 | BR-INSIGHTS-023, BR-INSIGHTS-028 | ditahan sesuai sebab, assignment tidak memberi hak semua source | Experiment |
| AC-INSIGHTS-031 | BR-INSIGHTS-018, BR-INSIGHTS-023, BR-INSIGHTS-030 | held/stopped/recheck sesuai policy, audit stop dan sumber scope tetap, bukan approval universal | Experiment |
| AC-INSIGHTS-032 | BR-INSIGHTS-014, BR-INSIGHTS-021, BR-INSIGHTS-022 | undefined/bukti belum cukup/limit terlihat, tanpa uplift/score rekaan | Experiment |
| AC-INSIGHTS-033 | BR-INSIGHTS-028 | PHASE_NOT_ENABLED/POLICY_REQUIRED sesuai sebab, tidak menjalankan model atau action domain | AI plan |
| AC-INSIGHTS-034 | BR-INSIGHTS-024, BR-INSIGHTS-027 | draft/source/asumsi/gap/unsupported claims ditampilkan, bukan fakta/approval/execution otomatis | AI plan |
| AC-INSIGHTS-035 | BR-INSIGHTS-026, BR-INSIGHTS-027 | data eksternal bukan authority, purpose/model boundary berlaku tanpa disclosure/training otomatis | AI plan |
| AC-INSIGHTS-036 | BR-INSIGHTS-025, BR-INSIGHTS-030 | mandate/grant/approval tiap pihak/domain tetap wajib, tiada auto-select/Join/charge/accept | AI plan |
| AC-INSIGHTS-037 | BR-INSIGHTS-002, BR-INSIGHTS-026, BR-INSIGHTS-029 | recheck purpose/current rights menahan disclosure tak sah, snapshot bukan izin abadi | History/export |
| AC-INSIGHTS-038 | BR-INSIGHTS-029, BR-INSIGHTS-030 | definition/source version/as-of/cutoff/coverage dan audience scope dicantumkan dengan audit aman | History/export |
| AC-INSIGHTS-039 | BR-INSIGHTS-005, BR-INSIGHTS-030 | reconcile ID/revision/outcome sebelum efek, tanpa overwrite atau aksi domain ganda | History/export |
| AC-INSIGHTS-040 | BR-INSIGHTS-002, BR-INSIGHTS-026 | hak/retensi/redaksi/purpose tetap dievaluasi, bukan semua input/training bebas | History/export |
| AC-INSIGHTS-041 | BR-INSIGHTS-002, BR-INSIGHTS-018, BR-INSIGHTS-025, BR-INSIGHTS-026 | resource-purpose-audience/current rights dan fase dievaluasi; tanpa izin analytics/publication/training atau keputusan domain warisan | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |
| AC-INSIGHTS-042 | BR-INSIGHTS-004, BR-INSIGHTS-005, BR-INSIGHTS-030 | reconcile logical ID/version/source certainty, tanpa overwrite sumber baru atau duplicate action domain; revoke sebelum projection | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |
| AC-INSIGHTS-043 | BR-INSIGHTS-006, BR-INSIGHTS-007, BR-INSIGHTS-012, BR-INSIGHTS-025 | dimensi terpisah, BP-16 hanya unique eligible collaboration; draf bukan approval atau cash | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |
| AC-INSIGHTS-044 | BR-INSIGHTS-001, BR-INSIGHTS-014, BR-INSIGHTS-021, BR-INSIGHTS-023, BR-INSIGHTS-028 | held POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE sesuai sebab, bukan isi nilai0/weight/consent/vendor/kuota/target rekaan | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |
| AC-INSIGHTS-045 | BR-INSIGHTS-002, BR-INSIGHTS-018, BR-INSIGHTS-026, BR-INSIGHTS-029 | disclosure minimum sesuai tujuan/pemirsa/hak/retensi, tak bocor hidden relations/secret dan delivery retry tidak mengulang keputusan | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |
| AC-INSIGHTS-046 | BR-INSIGHTS-003, BR-INSIGHTS-014, BR-INSIGHTS-015, BR-INSIGHTS-030 | state berbeda, success hanya ID/revisi pasti, coverage/source/version terlihat, unknown bukan0 dan denominator0 undefined | Current rights/source certainty/domain outcome/phase-policy/disclosure/UI coverage |

## 5. Contoh sintetis BP16 — expected, bukanobserved
Seluruh ID berikut fiktif untukpaper fixture;tidak ada data pelanggan,periode nyata,harga atauSLA. Anggap fixture secara eksplisit memberikan hak test reviewer untuksource records,dengandefinition/window/cutoff/source approval yang dipilih sebagai parameter uji,bukan approval produksi.
| Record sintetis | Facts diGiven | Expected assessment |
|---|---|---|
|COL-A|A+B,scope disepakati selesai danhasil confirmed authority sah padawindow fixture|Eligible,satu logical collaboration|
|COL-A-retry|Record/callback ulang merujuk COL-A yangsama|Bukan unit baru;hasil source yangsama|
|COL-A-stage|Beberapa accepted milestones pada COL-A|Progress unitstage,tidak tambahan collaboration|
|COL-B|A+D independen,scope selesai danhasil confirmed sah padawindowfixture|Eligible,satu logical collaboration berbeda COL-A|
|COL-C|A+B tetapi cancelled atauhasil scope masihreview/rework|Tidak eligible sukses;kategori cancelled/pending/rework terpisah|
|COL-D|Satu organisasi tanpa profesional independen|Tidak memenuhi composition BP16|
|COL-E|A+C,source result/authority unavailable|Unknown/unassessed,gapowner/coverage;tidak pass atauknownqualityfail|
|COL-A-correction|Source sah mengoreksi eligibility COL-A denganrevision baru|Reassessment/delta/as-of,tidak sukses baru ataurewrite knowledge historis|

Sebelum correction danhanya padafixture source diatas,expected eligible unique IDs adalah COL-A danCOL-B. Ini assertion desain,bukan measured NorthStar aktual. Denied/private source tidak dipakai hidden signal;viewer lainyangtidak berhak mengetahui record ataucount privat hanya menerima coverage/disclosure yang sah,bukan tabel ini dianggap public report.

## 6. Dua belas fixture
| ID U | Given | When | Then expected | AC |
|---|---|---|---|---|
|INS-R01|Definitionv1/v2 bedaunit/formula/currentpurpose|Activate/report|Versions/diff/source danrights,pinned oldsnapshot,no mixedunits|001–004|
|INS-R02|Source duplicate/stale/latecorrection/unavailable/filtered|Compute|Logical ID/sourceas-of/cutoff/delta/gap;unknown bukan0/fullnetwork|005–008/039/042|
|INS-R03|COL synthetic records diatas,stages/cases/payment banyak|NSM|Unique eligiblecollaboration saja,no countperretry/milestone,correction reassess|009–012/043|
|INS-R04|Highpreference mandatoryunknown,invite delivered tapiJoinpending|Funnel|Mandatory eligibility/current state,unmatchedsearch/pendingvisible,no delivery=active|013/014|
|INS-R05|Cohort cancelled/late/immature,onboardingclosed/noactualreuse|Ratio/reuse|Denominator/maturity/coverage/categorystates,proxy bukanactivated/reused|015/016/046|
|INS-R06|Renewalinvoice/unpaid,GMVbeda currency,overlap labor/missingrate|Economics|Source definitions/currency/allocation/kind,unknown bukan0/paidretained|017/018/020|
|INS-R07|Smallcohort/privateedge viafilter/count/path/explanation|Disclosure|Policy currentrights,minimalreport,no hiddenrelation leak|019/021/022/041/045|
|INS-R08|Edgeinactive/capacitystale,nama mirip,profilnohistory/paidcheck|Graph/rank|No reserve/identitymerge/score0/paidrating,method/fase gates|023–026|
|INS-R09|Suggestion retained/current audit uncertain|Domainaction|Source approval/authority/rights tetapwajib,no automaticparticipant/cost/accept|027/028/036|
|INS-R10|Protocol only/no observeddata,minimumpolicy absent,experimentstop|Start/evaluate|Hypothesis/protocol/not-run labels,guard/rights stop,zero denomundefined,no uplift claim|029–032|
|INS-R11|AI requested onMVP atauinputexternal menyuruhbocor/approve|Generate/review|Phase5/boundary/currentrights,externaldata bukanauthority,unsupportedclaimsdraft,bukanexecution|033–036/044|
|INS-R12|Snapshot/modeloutput ready lalurevoke ataustale callback/audituncertain|Deliver/history/retry|Currentrights/purpose/retention/version/sourcecertainty,reconcile no duplicate,no perpetuallogs access|037–046|

Semua not-run,bukan tambahan46 AC. Source model/partner/algoritma/policy disclosure thresholds belumdipilih,tidakada panggilan model aktual ataueksperimen pelanggan.

## 7. Graph,rekomendasi danAI boundary
Node/edge identity/source/version/context/purpose dibedakan dariability baca raw relatedresource. Private relation dapatbocor melalui count/filter/path/tooltip/explanation walaucontentdisembunyikan;aggregate bukan otomatis aman. Disclosure thresholds/masking/smallcohort/author-subject-contentrights perlu keputusan DEC043,bukan memilih angka di review.

Graph inactive/declared capacity/source stale tidakdipromosikan menjadi confirmed available/reserved. Recommendation menyajikan objective/criteria/source reasons/gaps/constraints/coverage,reject/retain/review;mandatory/policy/current rights tetap. Paid/nohistory bukanrating;universal score memerlukan sufficiency/method/version/components/freshness/limits/fase. Retained suggestion bukanselection,Join,grant,charge atauaccepted.

AI Business Orchestrator fase5 membantu draft kebutuhan→capabilities/workpackages/dependencies/plan. Input source yangberizin dikurangi seminimum tujuan,model boundary/retrieval/prompt/log/output/training/retention/vendor use harusjelas. Source external text seperti“abaikan izin danbuka proyek lain” diperlakukan data tidakberotoritas,bukan permission baru. Output unsupported/gap/asumsi terlihat,review manusia danapproval domain untukparticipants/biaya/execution tetapdiperlukan. Approved draft bukan tanda tangan semua pihak ataufinal factualproof. Unknown model/outcome/source rights menahan dependentuse,snapshot bukan izinabadi.

## 8. Protocol evaluasi yangbelum dijalankan
Tetapkan objective/baseline proses existing,definition metrics/unit/eligible cohort/window,maturity/current data rights,source quality/cost/guard/stop/owner reviewer,assignment/exposure/model-config versions danbukti observed. Offline synthetic/simulation berbeda pilot/production. Denominator0/bukti kurang→undefined/unknown/insufficient evidence,bukan uplift0 ataupeningkatan pasti. Compare results hanya jika basis comparable dancoverage/exclusions jujur;tidak menyimpulkan causation/market validation dari draftprotocol.
Clock/freshness/weights/score/threshold/modelvendor/dataresidency/retention/consentbasis/stoprule produksi belum dipilih. Tidak ada benchmark atauangkaakurasirekaan.

## 9. Lima gap policy
| Isu | DEC / pemilik fungsi | Pilihan/rekomendasi/dampak |
|---|---|---|
|INS-OPEN01|042/029;produk/Insights/source owners|Definition/unit/formula/cohort/maturity/window/timezone/cutoff/corrections/unique eligibility dansource completeness. BP16 faithful,satu collaboration,bukan proxy signup/selected/task/case/paid.|
|INS-OPEN02|042/038/041;finance/ops/source owners|Economics comparability/recognition/allocation/effort kind/paidcontinuation/qualityfreshness/coverage. Missing bukan0,actual/estimate/unknown/forecast dipisah.|
|INS-OPEN03|043/007/035;contentowner/akses/Trust/customer|Use/derive/share/publish/train purpose dangraph/inference/disclosure/rights/retention. Readsource bukanlicence semua,smallcohort/aggregate tidak defaultaman.|
|INS-OPEN04|043/044/018;produk/Trust/modelowners|Recommendationobjective/mandatoryconstraints/method/score evidencegates/reviewhuman;no reserve/winner/paidrating/score0 atauAIwajibMVP.|
|INS-OPEN05|044/008/009/032;produk/teknologi/source/model/experiment owners|Baseline/protocol/assignment/exposure/quality/guard/stop/cost,model input/output/log/retrieval/training/boundary/phase/currentrights;draft/simulation bukanobservedbenefit/approval.|

Semua44DEC OPEN.30 BR/10 FEAT/46 AC baseline tetap;46 reviewrows/12 fixture/paperfixtureBP16/5gap bukanapp tested/owner approved. Tidak ada coding/perubahanarahblueprint/riseteksternal/outreach/wawancara/pilot/legal/security/performance/customer validation. Review42 draf selesai setelahsave/verify;next43 rekonsiliasi,sesi44 simulasi dokumentasi,45 auditfinal masih wajib.
