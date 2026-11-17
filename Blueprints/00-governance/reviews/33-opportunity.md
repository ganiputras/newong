# Pendalaman33 — Opportunity, checkpoint parsial
| Metadata | Nilai |
|---|---|
| Status |draft parsial; sesi33 BELUM selesai, belum approved/tes aplikasi |
| Tanggal |17 November2026 WIB |
| Snapshot main |295e86840494d8d780b6b54d5e912ed55ccbc4a6 |
| Sumber |[BUS](../../01-business/03-opportunity.md),[SPEC](../../02-features/03-opportunity.md),[Capability32](32-capability.md),[keputusan](../decisions.md) |
| Blueprint |BP-03/06.1/08/09/12/13/16/20,blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Cakupan sekarang |Truth table wajib/preferensi/privacy/freshness,8 fixture dan review awal AC005–008/015–020/027–029; bukan review lengkap62 AC |
| Fase/keputusan |P1 pencarian/evaluasi sederhana/manual;DEC016/017/018 dan006/007/014/015 OPEN |

## 1. Tujuan dan sumber
U=detail review turunan, B=blueprint membedakan wajib dari preferensi dan source kendali, A=contoh A/B/C/D. Kandidat layak hanya pada party/paket/criteria/response/evidence source revision serta waktu/hak yang sah. Category match/known partner/paid/high-preference bukan mandatory pass. Ini pendalaman awal, bukan hasil percontohan/market validation/model scoring.

## 2. Kelayakan dan validitas berbeda
| Kondisi Given | When | Then expected U sesuai source | AC |
|---|---|---|---|
|Set wajib lengkap applicable/policy sah,semua meets pada basis current|Aggregate|eligible pada basis itu saja, bukan verified/provider universal|005/027|
|Ada applicable fails dan preferensi tinggi|Compare/ranking|ineligible tetap; preference tidak menutup fails|006/028|
|Tidak ada fails tetapi ada applicable unknown|Aggregate|needs-information, bukan pass atau incapability/reputasi buruk|005/028|
|Applicability belum disahkan atau set wajib kosong belum punya policy|Evaluate|policy gap/held untuk gate bergantung, bukan all-pass vacuous truth|007|
|Bukti sertifikat sah diketahui expired untuk syarat aktif|Evaluate|fails terhadap syarat itu, bukan fraud seluruh provider|006|
|Bukti privat/tidak dapat dipakai/unavailable|Evaluate|unknown/gap aman; jangan gunakan hidden value sebagai ranking/meets/fails|006/018|
|Dulu eligible v1,tetapi response/criteria/evidence/rights berubah|Save/decision current|needs-review atau held; historical source assessment bukan current decision basis|029|
|Semua meets tetapi currency/unit/window preference tak comparable|Preference compare|eligibility source tetap berbeda comparability; tak memilih termurah dari missing/FX tanpa policy|007/017|

**Dua dimensi:** eligibility assessment (eligible/ineligible/needs-information sesuai set wajib sah) dan basis validity (current/needs-review/unknown/held sebagai U). Jangan menulis ulang assessment historis karena source baru, tetapi jangan memakai assessment lama sebagai current. Exact lifecycle label final menunggu source policy; approval/selected/Join bukan perubahan label eligible semata.

## 3. Delapan fixture awal
| ID U | Given | When | Then | Source AC |
|---|---|---|---|---|
| OPP-R01 |B mitra dikenal,mandatory fails,preferensi terbaik|A menyeleksi|Wajib tetap menghalangi; exception hanya source change/otoritas sah, bukan special override|006/008/028|
| OPP-R02 |Criterion applicable pada lead versus setiap anggota versus gabungan|Team candidate dievaluasi|Subject/paket mapping eksplisit, bukti satu anggota tidak memenuhi semua; aturan gabungan belum ada→held|003/007|
| OPP-R03 |Capacity declared available tetapi stale/shared pool|Candidate dibanding|Freshness/known overlap/gap, no sum/reserve atau mandatory meets tersirat|019;Capability009–016/038|
| OPP-R04 |Evidence summary allowed,file tidak,grant revoked sebelum save|Evaluator commit|Current rights recheck; assessment basis lama tidak current,no leakage|018/029|
| OPP-R05 |Candidate masuk search+known source,ID sama versus nama mirip|Dedup|Satu candidate scope dengan dua provenance; nama mirip beda ID tidak merge|015|
| OPP-R06 |Syarat kosong/applicability belum ada atau incompatible units|Preview eligible/rank|Policy gap visible, no all-pass/default conversion|007|
| OPP-R07 |Dua eligible seri pada preference available,price missing|Compare|Components/gap/source terlihat; manusia berwenang memutus,unknown price bukan0|017/020|
| OPP-R08 |Criteria/evidence/response version berubah saat save/approval|Assessment disimpan|Reconcile expected source revisions;source historis retained,current needs-review sesuai source|023/029|

Semua fixture not-run, tidak menambah62 AC formal. Langkah kelak harus mencatat fixture versions/source IDs/actor-context/authority/expected+actual evidence, bukan draf ini dianggap passed.

## 4. Handoff Capability→Opportunity
Input minimum source yang boleh dipakai: provider party/offering/source version,criteria/paket/subject applicability,unit/basis/window/freshness/availability,permitted evidence/source rights dan gap. Capability publication/self-claim/confirmation bukan keputusan mandatory. Pool unknown/private tidak digunakan hidden signal. Scope-filtered report bukan seluruh network. Source property expired berbeda missing/private/unavailable; tidak menjadikan seluruh gap fails.

Draft assessment/clarification boleh dicatat scoped; publish/select/approved action memerlukan policy minimum/source certainty/authority current. Source committed versus projection-applied versus delivery terpisah; failed message bukan acceptance dan tidak mengulang selection.

## 5. Pertanyaan diperinci pada keputusan yang sudah OPEN
DEC016: set wajib kosong/applicability/subject team/ekuivalensi bukti/permitted operators dan minimum. Rekomendasi explicit source scope dan tiga nilai; unknown bukan false/pass, kategori bukan qualification universal.
DEC017: perubahan material/round/new search/cutoff/maturity/cancel denominator belum disahkan. Jangan memutus window/reopen tanpa policy.
DEC018: tie/authority/quorum/conflict/budget dan multi-paket belum dipilih. Known partner tidak bypass minimum; price/score tidak winner otomatis.
DEC014/015: source comparability/freshness/pool and evidence-use rights, sesuai review32; no reservation ledger global atau private signal tersirat.

## 6. Sisa33 yang wajib dituntaskan
- Review sumber AC001–062 menyeluruh dengan varian spesifik per-AC,termasuk source BR26/SC16; sekarang hanya kelompok awal di atas.
- Publikasi/audience/cutoff at T,late admission/extension/response withdraw/resubmit,material change/affected approvals.
- Shortlist/proposal/approved decision/selected/handoff Join,conflict/kuorum,budget,multi-package readiness.
- Pembatalan/tidak dapat kandidat/closed terminal/new search ID,history/retention dan cohort denominator/censored search.
- Retry/unknown/source audit/delivery/revoke/current authority serta linkDEL02/05/13/14/16.
- Tinjau risiko kebijakan dan rekonsiliasi dengan source Join/Agreement/Insights,baru tandai33 selesai setelah file/trace/progress tersimpan.

Titik lanjut tetap33,bukan34. Tiada coding/blueprint direction change,contact/wawancara/riset eksternal/customer/pilot/legal/performance validation. Seluruh44 DEC OPEN;748 AC formal tetap belum dieksekusi.
