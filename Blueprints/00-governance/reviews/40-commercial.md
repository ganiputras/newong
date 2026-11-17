# Pendalaman40 — Commercial: entitlement, uang, layanan dan ekonomi
| Metadata | Nilai |
|---|---|
| Status |review desain selesai sebagai draf;belum approved/diuji aplikasi |
| Tanggal |17 November2026 WIB |
| Snapshot main |5ad0e66ad364e5b0036692dc44f6c19e6605e383 |
| Sumber |[BUS](../../01-business/10-commercial.md),[SPEC](../../02-features/10-commercial.md),[Trust39](39-trust.md),[Agreement35](35-agreement.md),[keputusan](../decisions.md),[blueprint](../../Business_Orchestration_Network.md) BP04/08/09/10/12/13/14/15/16/17/18/19/20 |
| Dependensi |Identity/Join/Agreement/Acceptance/Trust/Operations/Insights,[akses](../../03-cross-cutting/access-data.md),[event](../../03-cross-cutting/integrations-events.md) |
| Cakupan |32 BR/10 FEAT/66 AC baseline tetap,66 baris review/10 area,16 fixture,6 gap policy |
| Fase |P1 source record/guard/reconciliation manual;offering berbayar sesuai kesiapan fase3,conditional fee eksperimen terukur,complex financial execution lanjutan |
| Keputusan |DEC036/037/038 terkait004/006/007/008/009/010/022/029/032/035/041/042 OPEN |
| Blueprint blob |430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |

## 1. Ketentuan dan batas
B=arah blueprint organisasi koordinator membayar langganan,peserta undangan dapat berakses terbatas,layanan tambahan berlingkup,fee diuji bilaevent terukur,biaya manual/retensi/margin dinilai danpembayaran kompleks melalui proses/mitra sesuai kesiapan. U=field/flow/fixture/reconciliation contract,tidak menetapkan hukum/akuntansi/pajak/FX/recognition/vendor/gateway/partner,harga/SLA atauvalidasi willingness-to-pay. A=A/B/C/D contoh,bukan pelanggan/wawancara nyata.

Customer,payer,payee,beneficiary,actor,party proyek danpemilikresource berbeda. Purchasing mandate,finance authority,subscription eligibility danproject ACL berbeda. Invoice platform berbeda kompensasi vendor/GMV,quality accepted berbedaservice delivery,cash reported berbeda confirmed allocation/refundexecution. Commercial merekam source terms/order/evidence/gates,tidak menyimpulkan semua outcome dari status paid/closed.

## 2. Contract semantik per sumber
| Objek U | Minimum applicable | Kegagalan / batas |
|---|---|---|
|Offer/order|Customer/payer/beneficiary/actor mandate,offer-version/scope/unit/periode/currency/value-basis/approval|Missing bukan0/gratis/unlimited;order lama tetap terms version semula,newquote belum consent|
|Subscription|Requested/approved/source-effective/applied,current terms/clock/gates/change/renew/end refs|Sent/paid saja bukanactiveuniversal,pending projection terlihat|
|Entitlement|Function/scope/limits/term revision/current eligibility/disposition|Bukan membership/mandate/resource grant/authority baca child|
|Meter|Definition/version/unit/scope/pool/window/reset/exclusions/source ledger/action-reserve-consume/reconcile|Bukan supply capacity vendor,unknown bukan0/confirmed-reserve,pool source conflict perlu reconcile|
|Invoice/item|Order/service/source event/terms revision,itembasis/unit/period/currency/precision/authority/issued-correction refs|Issued source tidak overwrite,credit bukan cash refund,tidak memilih tax/rounding legalnumber|
|Payment evidence|Source/identity/confidence/payer-payee/value/currency/period/status/evidence refs|Screenshot/upload/queueACK hanya reported jika belum sourceconfirmed,no assumedgateway installed|
|Allocation/refund|Source basis/amount/currency/invoice refs/beneficiary/authority/version/actionID/certainty/reversal refs|Current remaining basis perlu evidence/policy;partial/duplicate/reversed/unknown berbeda,no doubleallocation/refund|
|Dispute|Standing/unit/reason/source/response/owner/disposition|Case opened/closed bukan fraud verdict/kontrak cancelled ataucash settlement|
|Service order|Scope/output/inputobligations/owner/capacity/authority/data rights/limits/fee-trigger/change/cancel/delivery|Delivered sourcing bukan selected/Join/reserved;paid check bukanrating,integrasi service bukan APIavailable|
|Economics|Definition/recognition basis/currency/periode/costallocation/effortkind/cohort/coverage/retention-source|Missing bukan0,bedaunits/currency bukan sum,actual/estimate/unknown/forecast berbeda|

Definisi sign/rounding/precision/currency conversion/allocation/reversal tidak dipilih universal olehreview ini. Tidak menyatakan dokumen sebagai policy akuntansi/standar pembayaran/keabsahan legal. Source minimum yang belumdisahkan menahan aksi bergantung,draft/intake aman bolehgap.

## 3. Sepuluh area per-fitur
| FEAT suffix | Area | Fokus review |
|---|---|---|
| 001 | Offer/parties/version | Actor/customer/payer/beneficiary/mandate,quote versus final terms,unit/periode/currency-value basis/versioned approval;new catalogue tidak rewrite order lama. |
| 002 | Entitlement/meter | Function eligibility berbeda resource ACL,meter definition/unit/pool/window/exclusions berbeda vendor capacity;unknown usage/retry/concurrent admission tidak reserve/consume ganda. |
| 003 | Invoice/correction | Source order/item/currency/period/authority/precision,issued immutable+adjustment refs;invoice/credit/sent bukan cash/refund/accepted. |
| 004 | Term lifecycle | Requested/approved/source-effective/applied,diff/consent/effective clock,renew/end/overdue/restore/disposition;no defaultautocharge/grace/prorata/delete. |
| 005 | Payment/allocation/refund | Reported versus confirmed source,matching/partial/duplicate/reversed/disputed/unknown,current basis/beneficiary/value/approval/execution certainty;reconcile before repeat. |
| 006 | Sourcing service | Scope/output/input obligations/owner/capacity/trigger/change/limits/reason/gap;service delivered bukan selected/Join/reserved atauguaranteed success. |
| 007 | Verification/integration services | Paid examination bukan rating,source connectors/rights/maintenance/exit/capacity/mandate harus nyata;service agreement bukan semua operator authority. |
| 008 | Conditional fee/finance | Approved measurable unique event/source/attribution/version/cancel-reversal/phase;registration/accepted unit bukan fee universal,recorded revenue share bukan split/escrow execution. |
| 009 | Economics/retention | Revenue/cash/GMV/recognition,currency/periode/allocation,actual-estimate-unknown effort,CAC/payback/cohort/paid continuation;missing bukan0 danforecast bukan actualproof. |
| 010 | Audit/rights/metrics | Case assignment/effort source,current finance-resource-purpose rights/retention at serah,one logical effect/source revisions/uncertainty,coverage/dedup/source status separation. |

## 4. Review66 AC source
SPEC lengkap tetap pemilikGiven/When/Then/BR. Tabel meninjau Then assertion source danarea;semua reviewed-design/not-run,bukan actual tests atauAC baru.
| AC source | BR source | Then source yang diperiksa | Area review |
|---|---|---|---|
| AC-COMMERCIAL-001 | BR-COMMERCIAL-001 | aksi bergantung ditolak/ditahan tanpa menganggap admin/payer berwenang universal atau membuka terms privat. | Offer/parties/version |
| AC-COMMERCIAL-002 | BR-COMMERCIAL-001, BR-COMMERCIAL-002, BR-COMMERCIAL-009 | effective version/source/otoritas/unit/periode/currency-basis nilai tercatat, tanpa memberikan akses proyek atau aktivasi kolaborasi. | Offer/parties/version |
| AC-COMMERCIAL-003 | BR-COMMERCIAL-002 | draft/gap tetap jujur dan gate ditahan, bukan harga0/gratis/unlimited atau angka produksi yang direka. | Offer/parties/version |
| AC-COMMERCIAL-004 | BR-COMMERCIAL-009 | o1/source terms historis tetap, o2 perlu versi/approval sendiri; harga/basis lama tidak ditimpa atau consent diwariskan. | Offer/parties/version |
| AC-COMMERCIAL-005 | BR-COMMERCIAL-001, BR-COMMERCIAL-009 | current authority/source context dicek dan tindakan ditolak/reconciled, tanpa memindahkan hak dari party lain. | Offer/parties/version |
| AC-COMMERCIAL-006 | BR-COMMERCIAL-002, BR-COMMERCIAL-009 | konflik versi ditampilkan dengan diff berizin untuk ditinjau, bukan last-write-wins atau quote indikatif dianggap final. | Offer/parties/version |
| AC-COMMERCIAL-007 | BR-COMMERCIAL-003, BR-COMMERCIAL-004 | entitlement/membership/mandat/grant diperiksa terpisah; paid atau undangan tidak memberi akses global, seat billable atau membership otomatis. | Entitlement/meter |
| AC-COMMERCIAL-008 | BR-COMMERCIAL-012 | hitungan mengikuti definition version applicable; member/invite tidak diasumsikan seat dan meter bukan kapasitas kemampuan vendor. | Entitlement/meter |
| AC-COMMERCIAL-009 | BR-COMMERCIAL-013 | usage unknown/held sesuai ketergantungan ditampilkan, bukan0/unlimited/confirmed reserve; sumber diperiksa sebelum mengulang efek. | Entitlement/meter |
| AC-COMMERCIAL-010 | BR-COMMERCIAL-013 | current ledger/policy menentukan hasil tanpa overbooking yang tidak sah atau konsumsi ganda dari duplicate; hasil unknown tidak dipaksa sukses. | Entitlement/meter |
| AC-COMMERCIAL-011 | BR-COMMERCIAL-014, BR-COMMERCIAL-008 | reason dan disposisi mengikuti policy serta current rights, tanpa auto-delete proyek, overage charge, acceptance atau restore grant. | Entitlement/meter |
| AC-COMMERCIAL-012 | BR-COMMERCIAL-003, BR-COMMERCIAL-014 | cek hak efektif menolak tindakan dan tidak memakai paid/eligible sebagai bypass; over-limit/unknown tetap alasan terpisah dari access-denied. | Entitlement/meter |
| AC-COMMERCIAL-013 | BR-COMMERCIAL-006, BR-COMMERCIAL-019 | issued revision/source/basis/item/otoritas tercatat dan delivery/payment tetap terpisah. | Invoice/correction |
| AC-COMMERCIAL-014 | BR-COMMERCIAL-006, BR-COMMERCIAL-019 | draft gap/gate held ditampilkan, tanpa nilai0, pajak/kurs/nomor legal/basis pengakuan rekaan atau menjumlah currency berbeda. | Invoice/correction |
| AC-COMMERCIAL-015 | BR-COMMERCIAL-005, BR-COMMERCIAL-006 | invoice/delivery/reported cash/accepted unit/kompensasi vendor/NSM tetap terpisah, tidak auto-lunas atau membayar vendor. | Invoice/correction |
| AC-COMMERCIAL-016 | BR-COMMERCIAL-020, BR-COMMERCIAL-008 | record lama-baru tertaut dengan reason/authority, issued lama tidak ditimpa; credit bukan cash refund, kontrak batal atau hasil accepted. | Invoice/correction |
| AC-COMMERCIAL-017 | BR-COMMERCIAL-007, BR-COMMERCIAL-005 | gate domain/fase menahan efek tersebut; payer tidak membeli outcome Trust dan invoice platform bukan transfer kompensasi proyek. | Invoice/correction |
| AC-COMMERCIAL-018 | BR-COMMERCIAL-020, BR-COMMERCIAL-006 | source/base version diperiksa dan konflik/unknown direkonsiliasi, tanpa overwrite issued/allocation atau penyesuaian ganda. | Invoice/correction |
| AC-COMMERCIAL-019 | BR-COMMERCIAL-010 | requested/approved tersimpan menurut gate yang benar, bukan consent karena diam, Join/proyek active atau entitlement applied otomatis. | Term lifecycle |
| AC-COMMERCIAL-020 | BR-COMMERCIAL-011 | effective dan applied/cutoff/gap dibedakan, fungsi bergantung ditahan sampai reconcile; invoice sent/paid saja bukan aktivasi universal. | Term lifecycle |
| AC-COMMERCIAL-021 | BR-COMMERCIAL-015 | diff/basis version/approval/efektif/disposisi usage ditampilkan; pending tidak overwrite basis lama dan prorata/credit/grandfathering tidak dihitung default. | Term lifecycle |
| AC-COMMERCIAL-022 | BR-COMMERCIAL-016 | gate policy menahan aksi, tanpa trial gratis/grace rekaan atau diam sebagai persetujuan; renewal tidak menambah NSM. | Term lifecycle |
| AC-COMMERCIAL-023 | BR-COMMERCIAL-017 | current due/source/clock/authority/policy direkonsiliasi dahulu, unknown tidak dipaksa unpaid pasti dan tidak auto-delete atau memilih angka grace. | Term lifecycle |
| AC-COMMERCIAL-024 | BR-COMMERCIAL-018 | requested/effective/end/renewal/refund/hak histori terpisah, scope/owner/source/hak terkini diperiksa; tidak cancel proyek/accept hasil/delete bukti atau revive grants otomatis. | Term lifecycle |
| AC-COMMERCIAL-025 | BR-COMMERCIAL-021, BR-COMMERCIAL-022 | confirmed source/allocation revision/amount/coverage/otoritas tersimpan pada scope benar; bukan payment proyek atau label accepted baru. | Payment/allocation/refund |
| AC-COMMERCIAL-026 | BR-COMMERCIAL-021 | reported/unknown/source gap tetap terlihat, bukan confirmed/lunas; tidak menganggap bank/gateway API terpasang. | Payment/allocation/refund |
| AC-COMMERCIAL-027 | BR-COMMERCIAL-022 | kategori/source/current revision dipisah, duplicate tidak menambah saldo, partial tidak dipaksa paid dan tidak dialihkan/conversion lintas tenant-currency tanpa basis. | Payment/allocation/refund |
| AC-COMMERCIAL-028 | BR-COMMERCIAL-023 | dispute/response/source/disposition tertaut, bukan otomatis fraud/unpaid/kontrak batal/chargeback rights atau arbitrase. | Payment/allocation/refund |
| AC-COMMERCIAL-029 | BR-COMMERCIAL-024 | requested/approved/credit-recorded/execution-reported/unknown tetap terpisah, tidak mengklaim cash kembali dari cancel/credit saja. | Payment/allocation/refund |
| AC-COMMERCIAL-030 | BR-COMMERCIAL-022, BR-COMMERCIAL-024 | source/current authority/revision/action ID direkonsiliasi sebelum repeat dan batas basis sah dicek; tidak double refund, beneficiary salah atau overwrite koreksi baru. | Payment/allocation/refund |
| AC-COMMERCIAL-031 | BR-COMMERCIAL-025 | service version/source/limitations/authority tercatat, tidak menjamin kandidat dipilih/proyek berhasil. | Sourcing service |
| AC-COMMERCIAL-032 | BR-COMMERCIAL-025 | draft/gap/gate held ditampilkan tanpa output final/harga0/biaya universal yang diasumsikan. | Sourcing service |
| AC-COMMERCIAL-033 | BR-COMMERCIAL-025 | delivery/output/gap terpisah dari selected/Join active/reservasi kapasitas/quality acceptance/NSM. | Sourcing service |
| AC-COMMERCIAL-034 | BR-COMMERCIAL-025 | source/reason/gap/durasi berlabel dicatat dengan jalur change/cancel menurut terms, bukan kandidat/wawancara atau janji supply fiktif. | Sourcing service |
| AC-COMMERCIAL-035 | BR-COMMERCIAL-025 | current purpose/audience/resource rights ditinjau dan output dibatasi/ditahan, bukan link/paid/order membuka data privat. | Sourcing service |
| AC-COMMERCIAL-036 | BR-COMMERCIAL-025 | terms lama-baru/reason/approval/disposition tertaut, service trigger tidak digandakan atau hasil domain lain diubah otomatis. | Sourcing service |
| AC-COMMERCIAL-037 | BR-COMMERCIAL-026 | service reference/version/delivery administrative terpisah dari reviewer/outcome Trust dan izin publikasi. | Verification/integration services |
| AC-COMMERCIAL-038 | BR-COMMERCIAL-026 | source Trust tetap jujur berscope, pembayaran/accepted-service tidak membeli checked/positive review/rating/data privat. | Verification/integration services |
| AC-COMMERCIAL-039 | BR-COMMERCIAL-027 | scope/owner/limits/output/basis tersimpan tanpa memberikan mandat di luar tindakan yang disahkan atau menjanjikan semua konektor/SLA tersedia. | Verification/integration services |
| AC-COMMERCIAL-040 | BR-COMMERCIAL-027 | gate held/known gaps ditampilkan tanpa API/vendor/kapasitas/SLA numerik atau operator universal rekaan. | Verification/integration services |
| AC-COMMERCIAL-041 | BR-COMMERCIAL-027 | current authority/purpose rights menolak efek tersebut tanpa credential/payload privat bocor; service paid bukan bypass. | Verification/integration services |
| AC-COMMERCIAL-042 | BR-COMMERCIAL-026, BR-COMMERCIAL-027 | old-new/basis/authority/owner/limitations dan source domain tertaut, tanpa mewarisi verified/approval/grant terminal atau menggandakan layanan/billing dari retry. | Verification/integration services |
| AC-COMMERCIAL-043 | BR-COMMERCIAL-028 | assessable record/source/attribution/cutoff/coverage tersimpan menurut terms, bukan rate atau biaya universal baru. | Conditional fee/finance |
| AC-COMMERCIAL-044 | BR-COMMERCIAL-028 | held/policy-phase gap ditampilkan tanpa persentase/harga/trigger rekaan atau menagih karena registration saja. | Conditional fee/finance |
| AC-COMMERCIAL-045 | BR-COMMERCIAL-028 | unique logical event tidak bill berkali-kali, correction/reversal tertaut dan source revision baru tidak ditimpa lama. | Conditional fee/finance |
| AC-COMMERCIAL-046 | BR-COMMERCIAL-028 | kejadian itu tidak otomatis billable/success atau menjadi basis fee tersirat; gap source/terms terlihat. | Conditional fee/finance |
| AC-COMMERCIAL-047 | BR-COMMERCIAL-029 | execution ditahan, tidak menambahkan platform fee/hak dana atau mengubah accepted/paid/ownership; catatan terms bukan eksekusi uang. | Conditional fee/finance |
| AC-COMMERCIAL-048 | BR-COMMERCIAL-028, BR-COMMERCIAL-029 | assessment/invoice adjustment/refund request/source settlement tetap terpisah dan gap terlihat, bukan refund/transfer otomatis atau jaminan mitra/API/legalitas. | Conditional fee/finance |
| AC-COMMERCIAL-049 | BR-COMMERCIAL-030 | revenue minus direct cost sesuai basis tertelusur, sementara invoice/cash/GMV tetap berbeda; bukan policy pajak/akuntansi universal. | Economics/retention |
| AC-COMMERCIAL-050 | BR-COMMERCIAL-030 | coverage/partial/unknown terlihat, missing tidak0/gratis dan rate/rekognisi/penghematan tidak dibuat. | Economics/retention |
| AC-COMMERCIAL-051 | BR-COMMERCIAL-030 | perbandingan hanya basis/rule sah dan shared cost tidak dihitung ganda, tanpa conversion/kurs atau sum tak sebanding. | Economics/retention |
| AC-COMMERCIAL-052 | BR-COMMERCIAL-031 | status/source eligible dipisah, tidak mengklaim activation/retention/kemauan membayar/NSM dari signup atau invoice saja; customer/order/versi didedup menurut unit. | Economics/retention |
| AC-COMMERCIAL-053 | BR-COMMERCIAL-031 | undefined atau unknown ditampilkan sesuai gap, bukan0 bulan/0%/100% atau kohor lengkap palsu. | Economics/retention |
| AC-COMMERCIAL-054 | BR-COMMERCIAL-031 | actual belum payback/unknown tetap jujur dan forecast berlabel, bukan hasil pasti/target atau validasi pelanggan yang direka. | Economics/retention |
| AC-COMMERCIAL-055 | BR-COMMERCIAL-032 | assignment/actor-party/source/action/result/gap/duration unknown tercatat, bukan0/gratis/rate rekaan atau keputusan finance/pihak lain yang ditulis support. | Audit/rights/metrics |
| AC-COMMERCIAL-056 | BR-COMMERCIAL-032 | SAVE_UNCONFIRMED/unknown dan jalur source/action ID reconciliation tersedia; audit gagal tidak dinyatakan success dengan efek diulang buta. | Audit/rights/metrics |
| AC-COMMERCIAL-057 | BR-COMMERCIAL-032 | payload sama satu efek, isi beda konflik, source baru tidak overwrite oleh lama; delivery retry tidak menjalankan mutation domain lagi. | Audit/rights/metrics |
| AC-COMMERCIAL-058 | BR-COMMERCIAL-032 | output/log/notifikasi hanya metadata/payload yang sah dan minimum, tanpa credential/private terms bocor atau klaim total jaringan dari filter. | Audit/rights/metrics |
| AC-COMMERCIAL-059 | BR-COMMERCIAL-032 | current rights membatasi/menolak keluaran, tanpa memakai cache/snapshot/paid/admin sebagai hak abadi atau revive grant terminal. | Audit/rights/metrics |
| AC-COMMERCIAL-060 | BR-COMMERCIAL-032 | case/delivery/source outcome dibedakan dengan owner/gap/source version dan atribusi historis tetap, tidak auto-settle/accept/NSM atau menyembunyikan unknown. | Audit/rights/metrics |
| AC-COMMERCIAL-061 | BR-COMMERCIAL-001, BR-COMMERCIAL-003, BR-COMMERCIAL-004, BR-COMMERCIAL-032 | current authority/source context menahan tindakan bergantung tanpa bocoran; admin/membership/payer/invite/paid/eligible bukan global rights atau grant terminal yang hidup kembali. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |
| AC-COMMERCIAL-062 | BR-COMMERCIAL-013, BR-COMMERCIAL-020, BR-COMMERCIAL-022, BR-COMMERCIAL-024, BR-COMMERCIAL-032 | source/current revision/action ID diperiksa sebelum repeat; payload sama satu efek logis, isi beda konflik, stale tak overwrite, audit gagal bukan success dan unknown bukan cash/reserved/failed pasti. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |
| AC-COMMERCIAL-063 | BR-COMMERCIAL-005, BR-COMMERCIAL-006, BR-COMMERCIAL-007, BR-COMMERCIAL-008, BR-COMMERCIAL-018, BR-COMMERCIAL-026, BR-COMMERCIAL-029, BR-COMMERCIAL-031 | dimensi sumber tetap terpisah; tidak auto-accept/pay vendor/refund cash/cancel proyek/delete bukti/verified/rating/publikasi/ownership atau menambah sukses dari event itu saja. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |
| AC-COMMERCIAL-064 | BR-COMMERCIAL-002, BR-COMMERCIAL-009, BR-COMMERCIAL-010, BR-COMMERCIAL-011, BR-COMMERCIAL-012, BR-COMMERCIAL-014, BR-COMMERCIAL-015, BR-COMMERCIAL-016, BR-COMMERCIAL-017, BR-COMMERCIAL-019, BR-COMMERCIAL-021, BR-COMMERCIAL-027, BR-COMMERCIAL-028, BR-COMMERCIAL-030, BR-COMMERCIAL-031 | POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE sesuai sebab menahan gate; tidak memilih harga0/unlimited/trial/grace/prorata/pajak/kurs/SLA/API/partner atau recognition/rate rekaan. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |
| AC-COMMERCIAL-065 | BR-COMMERCIAL-003, BR-COMMERCIAL-018, BR-COMMERCIAL-023, BR-COMMERCIAL-032 | scope/purpose/audience/current rights dan retensi ditaati, hanya ringkasan minimum aman; snapshot/paid/restore tidak memberi baca abadi, gagal delivery tidak membatalkan decision sah atau mengulang domain. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |
| AC-COMMERCIAL-066 | BR-COMMERCIAL-030, BR-COMMERCIAL-031, BR-COMMERCIAL-032 | state empty+aksi sah dibedakan loading/denied/error/unknown, success hanya ID/revisi tersimpan; konflik reconcile tanpa overwrite, input privat dicabut tidak dicache, durasi/cost unknown bukan0 dan denominator0 undefined. | Currentrights/certainty/phase-policy/multidomain separation/safe disclosure/UI coverage |

## 5. Enam belas fixture
Semua COM-R not-run,bukan tambahan66 AC.
| Fixture | Given | When | Then expected | AC |
|---|---|---|---|---|
| COM-R01 | Admin/payer tanpa purchasing mandate ataucustomer-payer-beneficiary scope mismatch | Order/approve | Current authority hold,tak meminjam partyrights ataugrant proyek | 001–006/061 |
| COM-R02 | Order o1 locked,katalogo2 berubah,nilairate/periodmissing | Finalize/renew | Source version/consent explicit,no rewrite/harga0/unlimited | 002–006/019/022 |
| COM-R03 | Invite D/vendorB danorgsubscriberA | Use function/read project | Member/invite/subscription eligibility/mandate/ACL berbeda,tidak billable-seat default | 007/008/012/061 |
| COM-R04 | Meter limited,two admissions samebase,one duplicate/unknownreserve | Admission/retry | Source ledger/current policy/certainty,no overbooking tak sah/dupe consumption;unknown≠0 | 009/010/062 |
| COM-R05 | Overlimit/end denganresource aktif danobligations open | Read/export/change/dispose | Terms/rights disposition exact,no defaultdeleteproject/overagecharge/revokeall | 011/021/024/065 |
| COM-R06 | Invoice issued/sent laluitemcorrection concurrentpaymentallocation | Adjust/credit | Old-new/source basis/authority/version,credit bukan refund cash,no stale overwrite | 013–018/062 |
| COM-R07 | Subscription sourceeffective,projection pending;latepayment competesrestriction | Use/restore | Source clock/due/evidence current,effective-applied different,no staleunpaid pasti | 019–024 |
| COM-R08 | Screenshot/queueack,partial/unmatched/duplicate/reversed source,currency/tenant mismatch | Confirm/allocate | Reported/unknown tidak confirmed,same value basis bukan finance lintas tenant/FX tersirat | 025–027 |
| COM-R09 | Dispute/refundapproved ataucreditissued,execution unknown | Retry/refund report | Standing/current source/beneficiary/basis/actionID reconcile,no double/over-refund ataucashreturn claim | 028–030/062 |
| COM-R10 | Sourcing output/capacity/input gap ataucustomer criteria changes | Deliver/change/invoice | Scope limitations/approval/source effort,tidak fabricatekandidat/guaranteeselection atauduplicatefee | 031–036 |
| COM-R11 | Paidverification bukti kurang,integrationsource/rights/capacity tidakavailable | Serviceaction | No verified/rating guarantee/operatoruniversal/APIpartner claim;held minimumsource | 037–042 |
| COM-R12 | Successfee trigger missing/uniqueevent retries/reversal atauonlyacceptedunit | Assess/bill | Approved measurableevent/attribution/source/version/phase,satu logicalevent,no universalfee | 043–046/064 |
| COM-R13 | Projectrevenue-share terms tanpa authorizedcomplexexecution | Transfer/split/escrow | Phase/partner/process/authority gatehold;recordterms bukan permissiondana ataufeeplatform | 047/048/063 |
| COM-R14 | Cost/recognition/rate missing,sharedcost/currencyperiode incompatible | Economics | Unknown/partial/basisallocation explicit,no sum/cost0/FX/recognition rekaan | 049–051 |
| COM-R15 | Signup/invoicerenewal belumactive/paid;denominator0 atauforecastpayback | Retention/CAC/payback | Sourcedcohort/paidcontinuation/actual marginbasis,no fakeactivation/payback/validation | 052–054/066 |
| COM-R16 | Source/audituncertain,privatefinancerevoke,caseclosed/providerresultpending | Retry/serah/report | Sourcecurrent/rightspurpose/one logicaleffect/coverage,statusdomain terpisah,no cash/accepted/NSM otomatis | 055–066 |

## 6. Source certainty dan money reconciliation
Source payment dapat reported/confirmed/partial/unmatched/duplicate/reversed/disputed/unknown. State tersebut bukan label UI bebas atausource cash diketahui dari screenshot/notifikasi. Source confirmation/confidence/matching/authority minimum perlu dipilih DEC037. Invoice issued/sent dancreditapproved tidak membuktikan uang masuk/kembali.

Allocation mengikat basis invoice/evidence/value/currency/party/version. Koreksi item/allocation/refund yangbersaing memakai current source basis danexpected revision. Logical action/evidence identity mencegah duplicate,hasil unknown direkonsiliasi sebelum efek lanjutan. Data confirmed yangkemudian direversal memerlukan source revision/correction,tidak ditimpa callbacklama. Refund request/approval/credit/execution-reported/execution-confirmed terpisah;beneficiary danjumlah tidak diwariskan dari request lama jika source basis berubah.

Tidak menjanjikan execute refund/escrow/split atautransfer kompleks padaP1. P1 dapat merekam referensi danreconciliation manual menurut source authority,sedangkan moneyexecution memerlukan fase/proses/partner/terms/authority yangsah. Unknown bukan otomatis unpaid/paid/refunded/failed/committed rollback. Finance review bukan putusan fraud/arbitrase atauhakchargeback legal.

## 7. Lifecycle,services danfee
Term perubahan/renewal/trial/overdue/end/restore butuh version/consent/time/basis/policy yangapplicable. Jangan default autocharge/auto-renew/prorata/grace/free trial ataudelete resource. Restriction berbasis overdue memerlukan current due/source evidence/clock;late partial/disputed/unknownpayment tidak dipaksa unpaid pasti. Entitlement effective/applied berbeda;paid/eligible tidak mengalahkan current project ACL.

Service output harus menyebut batas yangdijanjikan:shortlist/scopedsourcechecking/draftintegrationwork/pengelolaan berotoritas,beserta gap/inputobligations/owner/capacity/change/exit/feesource. Paid service tidak menjaminselected candidate,Joinactive,verified outcome,rating,accepted customerresult atauakses semuadata. Client/candidate evidence private tidak jadi shared hanya karena order dibayar.

Conditional fee hanya pada approved terms danmeasurable eligible unique source event denganattribution/version/period/currency/valuebasis,approval/correction/cancel-refund gates. Event registration/shortlist/acceptedunit/subscriptionrenewal bukanfee trigger default. Repeated/corrected/reversed event memakai logical source identity danadjustment,tidak bill percallback. Agreement revenue share bukanpaymentexecution atauplatformfee tersirat. Tidak ada persentase/harga/pajak/APIpartner rekaan.

## 8. Economics danmetrics
Pendapatan platform,cash source danGMV proyek berbeda. Contribution/CAC/payback/retensi berbayar memakai definition/source recognition/unit/cohort/window/currency/periode comparable sertaapproved cost allocation. Active effort berbeda elapsed supporttime,joint activity yangditaut banyakcase tidak dihitung cost berkali-kali. Missing rate/effort/recognition/coverage→unknown/partial,bukan0 atauclaimmargin penuh.

Activation bersumber kolaborasi nyata,bukan signup/checklist/payment. Paid retention memerlukan definisi continuation darisourcepaid,renewed invoice saja tidakcukup. Denominator0 undefined,basis biaya/cohort kurang unknown. Actual cumulative comparable contribution belummenutup acquisitioncost tetap belum payback;forecast diberi label,bukan observed result/target/customer validation. BP16 satuuniqueeligiblecollaboration,service/fee/retry/acceptedunit bukan tambahanNSM.

Laporan menyertakan definition/version/unit/cohort/window/timezone/cutoff/coverage/exclusions/numerator/denominator/unknown danpurpose-filteredscope. Tidak memilih metode accounting/tax/FX/angka baseline,harga,customer metric atauwillingness-to-pay.

## 9. UI,audit danhak
Layar offer/versionreview/entitlement-meter/subscription/invoice-adjustment/payment-reconciliation/dispute-refund/service orders/economics/history harusmembedakan empty/loading/unknown/denied/partial/conflict dansuccess ID-revision-certainoutcome. Finance terms/privatechild/payment refs/secret tidak bocor viapreview/log/notifikasi/report.

Aksi penting menyimpan actor/context/party/source-base-policy-term versions/actionID/reason/outcome/effective-recorded time/certainty. Mandatoryaudit/source unsure→pending reconcile,bukan false success. Recheck current rights saat read/save/worker/callback/delivery/export;old paid/admin/assignment/snapshot tidak authority abadi. Notificationretry tidak re-execute moneyatauapproval. Case closed tidak menutupi source funds unknown. Tidak menjanjikan globalatomic/realtime consistency.

## 10. Enam gap kebijakan
| Isu | DEC / pemilik fungsi | Pilihan/rekomendasi/dampak |
|---|---|---|
|COM-OPEN01|036/004/006;produk/komersial/customer berwenang|Offer minimum/party authority/unit/currency/periode/value/consent,term lifecycle clock/activation/effective-applied/renew/end;no impliedautocharge/harga0/grace.|
|COM-OPEN02|036/008/014;meterowner/produk/teknologi|Meter definition/pool/window/reset/exclusions/limits/reservation/concurrency/overlimit/disposition. Member/invite bukan seatdefault,unknown bukan0,reserve source certainty wajib.|
|COM-OPEN03|037/004/010;finance/payer-payee/customer|Invoice-item/source/precision/rounding/correction/void/credit/authority,payment confidence/allocation/reversal,currency/comparability. Tidak memilih tax/FX/recognition/legal form.|
|COM-OPEN04|037/007/029/032;finance/pihak beneficiary/akses/teknologi|Dispute standing/refund basis/value/beneficiary/approval/execution confirmation/retry/audit/retention. Unknown reconcile sebelum repeat,no credit=cash/no double allocation/refund.|
|COM-OPEN05|038/010/022/035;serviceowners/Trust/produk/komersial|Service scope/capacity/output/data rights/change/exit,conditionalfee event/basis/attribution/source-correction/phase. Payer bukanrating,delivered bukanprojectsuccess,fee tidak universal.|
|COM-OPEN06|038/029/041/042;finance/ops/Insights|Cost recognition/allocation/effort kind/cohort/activation/paidcontinuation/CAC/payback/coverage. Missing bukan0,actual/estimate/unknown/forecast jelas;source metric bukanvalidation.|

Semua44 DEC tetap OPEN.32 BR/10 FEAT/66 AC baseline tidak diubah;66 review rows/16 fixture/6 gap bukan tests passed atauowner approval. Tidak ada coding/perubahan arah blueprint/outreach/riset eksternal/wawancara/pilot/legal/security/performance/customer proof. Review40 draf selesai setelah save/verify,next41 Platform Operations,lalu42–45.
