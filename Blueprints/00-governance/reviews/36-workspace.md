# Pendalaman36 — Workspace: pelaksanaan, versi, akses dan reuse
| Metadata | Nilai |
|---|---|
| Status |review desain selesai sebagai draf;belum approved/diimplementasikan/diuji aplikasi |
| Tanggal |17 November2026 WIB |
| Snapshot main |14bd3209c6636ebe2ac4e599b49147be75df370c |
| Sumber |[BUS](../../01-business/06-workspace.md),[SPEC](../../02-features/06-workspace.md),[blueprint](../../Business_Orchestration_Network.md) BP06.3/06.4/07/08/09/11/12/13/16/18/20 |
| Dependensi |[Agreement35](35-agreement.md),[Join34](34-join.md),[Acceptance](../../02-features/07-acceptance.md),[akses](../../03-cross-cutting/access-data.md),[event](../../03-cross-cutting/integrations-events.md) |
| Cakupan |26 BR/10 FEAT/66 AC sumber tetap;66 varian review,18 fixture,kontrak field/templat/progres dan5 gap keputusan |
| Fase/keputusan |P1 kerja/dokumen/persetujuan sederhana dan bantuan manual;DEC024/025/026 terkait tetap OPEN |
| Blueprint blob |430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |

## 1. Ketentuan dan aktor sumber
B=arah blueprint:ruang bersama,tugas/dokumen/diskusi/jadwal/hasil dan persetujuan,kerja selesai berbeda hasil diterima,reuse template disesuaikan denganpersetujuan. U=detail field/guard/fixture di review. A=contoh A koordinator,B teknologi,C implementasi,D independen;tidak ada pelanggan/pilot/wawancara nyata.

Identity menyediakan actor/context/mandate,current resource-purpose grants memberi hak,Join menyediakan party/role/participation,Agreement menyediakan effective scope/criteria/terms,Workspace mencatat pelaksanaan/source output,Acceptance memutus mutu,Orchestration mengkaji condition/impact,Commercial menyediakan money source,Insights menilai metric definitions. Admin/payer/assigned support bukan pemilik universal semua source. Tidak mengubah keputusan pemilik atau blueprint.

## 2. Unit kerja dan state yang terpisah
| Objek/owner | Semantik U | Batas |
|---|---|---|
|Workspace/project|Preparation versus execution menurut source scope/gates|Create tidak mengaktifkan semua party/grants,tidak menunggu circular baseline dari Workspace active|
|Task/internal task|Rincian tindakan ber-owner/jenis/source baseline|Satu hasil bisa banyak task,tetapi banyak completed rows bukan banyak hasil pelanggan|
|Deliverable/result unit|Scope/criteria/primary/acceptor source Agreement|Task owner berbeda primary hasil;execution assignment bukan transfer kontrak|
|Actual/done-work|Status kerja+bukti minimum source|Done bukan submission/accepted/money/ownership|
|Submission/manifest|Result/cycle/output/criteria/baseline/receiver versi tertentu|Current document baru bukan bukti submission lama|
|Receipt/readiness|Acknowledgment penggunaan input per condition/scope|Receipt bukan penerimaan mutu final atau semua successor ready|
|Document/thread|Konten,metadata,preview,audience,version/source|Parent/link/mention tidak child resource grant|
|Schedule/dependency|Rencana/actual/commitment/conditions sumber|Local plan edit bukan perubahan terms/auto-shift deadline|
|Template/instance|Struktur reusable versi tertentu denganmapping target|Tidak menyalin authority/data/status ataumemigrasi instance aktif otomatis|
|Archive/history|Administrasi akses/retensi menurut policy|Archive bukan close bisnis/accepted/paid/NSM,restore bukan revive grants|

## 3. Kontrak field dan perubahan yang dapat ditinjau
Field semantik di bawah U,bukan schema fisik;minimum applicable sebelum aksi berdampak mengikuti policy yang masih OPEN. Draft dapat gap,tetapi dependent gate tidak default ready.
| Kelompok | Field/basis minimum | Pemilik validasi/exception |
|---|---|---|
|Context|workspace/project/collaboration ID,party/context,scope/baseline version,phase/current rights|Identity/Join/Agreement/current access,source unavailable→held|
|Task|task ID/type/internal-or-result link,parent path,owner assignee,primary/result refs,expected revision|Authority scope/acyclic hierarchy/source commitment;kontrak tidak dipindah lewat owner field|
|Work event|actor/context/status/action/reason/source evidence/done policy/effective-recorded time|Pelaksana sah danrequired gates;correction tertaut tanpa rewrite actor|
|Submission|result unit/cycle/submission ID,output versions,criteria+baseline version,receiver,source rights,audit certainty|Manifest dipatok sumber,tetapi current rights tetap diperiksa saat review/serah|
|File/link|resource/version/source/content certainty/metadata+file rights,inspection state,audience/purpose|Policy format/size/inspection belum dipilih;external URL belum tentu stable version atauusable|
|Thread/activity|thread/context/result/version/author-party/audience,message revision/formal decision refs|Correction/redaction policy;chat bukan approval source domain|
|Schedule|plan/actual/commitment kind,source timezone/calendar,date/condition/input owner/receipt refs|Policy clock/source version;current method tidak membuat SLA default|
|Transition|source change/revision,affected scopes,old/new owners/party/roles,grant readiness,gap owner|Revoke segera,applied projection lag terlihat,independent scope tetap evaluated|
|Template|template/version/source structure/audience/sanitization manifest,target mapping/adoption version|No authority/source data/status inheritance;explicit migration policy|
|Report/export|definition/unit/cohort/window/cutoff/source coverage/numerator/denominator/unknown,current rights|Source labels/retention,denominator0 undefined;scope-filtered bukan total jaringan|

### Sanitasi template: whitelist dan reset
Whitelist U yang dapat diusulkan:jenis langkah/struktur task,hubungan yang memang boleh digunakan,placeholder role/criteria,deskripsi generik/SOP yang haknya sah,definisi indikator yang berizin. Hak atas struktur tetap harus diverifikasi,tidak semua data proyek bebas menjadi SOP.

Reset/drop atauneeds-mapping:account/client names,party-specific IDs/contacts,private documents/discussions/evidence,financial rates/terms rahasia,approval/acceptance/signature refs,mandates/grants,done/accepted/payment states,source timestamps/receipts,due dates komitmen tanpa review,live links ke proyek asal. Placeholder tidak menjadi actor berwenang secara otomatis. Preview sanitized harus menunjukkan struktur yang boleh dipakai dangap mapping target,tanpa membocorkan isi yang dibuang.

Instance target memerlukan owner/criteria/source baseline/roles/current rights/calendar danrequired approvals sendiri. Template v2 tidak mengubah instance v1 aktif atau historical submission;adopsi perubahan berdampak kekomitmen melalui Agreement. Model DB/endpoint/vendorinspection/target file-size/TTL tidakdipilih.

## 4. Delapan belas fixture lintas kondisi
Semua WS-R not-run,bukan AC baru atau bukti software lulus.
| Fixture | Given | When | Then expected U | AC sumber |
|---|---|---|---|---|
| WS-R01 | Workspace preparation sah,D belum aktif atau grant B pending | Mulai eksekusi/buka file | Gate scope/rights menahan aksi terkait,tidak melingkarkan Agreement butuh Workspace active | 001/002/005/006/063 |
| WS-R02 | Satu hasil B punya parent/subtasks dantask internal A | Assign/done/report | Primary hasil tetap satu,task internal bukan hasil,subtasks bukan tambahan hasil pelanggan | 007–012/059 |
| WS-R03 | Task done dengan checklist/bukti atau minimum done belum disahkan | Done/reopen | Done hanya klaim kerja;gap policy menahan,correction tertaut bukan rewrite source | 013–018/064 |
| WS-R04 | Submission s1 mematok d1/c1/b1,kemudian d2/c2 muncul | Review v1/resubmit | Manifest s1 tetap,bukti current tidak mengganti d1 tanpa cycle/dampak sah | 019–023/025 |
| WS-R05 | Receipt input accepted tetapi putusan mutu belum ada atauconditions successor kurang | Minta ready | Receipt/mutu/condition/source rights berbeda,tidak auto-accept/ready/paid | 021/024/040/064 |
| WS-R06 | Shared task/thread menaut private file B | Preview/search/mention/export | Parent/link/mention tidak memberi child grant,termasuk title/snippet | 026/030/033/035/042 |
| WS-R07 | Upload format/size invalid atauinspection wajib pending/unavailable | Use/submit file | Validasi/pending/unknown,tidak klaim usable/safe/verified atau quality fail | 027/028 |
| WS-R08 | Dokumen/message perlu redaksi danretention basis belum disahkan | Edit/delete source historical | Hold applicable action,catat gap,tidak erase actor/source history bukti mitra | 029/034 |
| WS-R09 | Koordinator menulis setuju biaya/scope di chat | Update baseline/accepted | Chat bukan keputusan domain formal;perlu aksi Agreement/Acceptance berotoritas | 032/036/054 |
| WS-R10 | B delayed,C punya contractual deadline | Edit local plan/dep | Dampak/owner terlihat,komitmen C tetap sampai source change approved | 037/038/041 |
| WS-R11 | Dua edge/decomposition updates membentuk siklus bersama | Save concurrent | Validasi source graph/hierarchy danrevision;no false readiness atauhidden-path disclosure | 010/039/062 |
| WS-R12 | Agreement v2 hanya B,projection Workspace v1,stale callback | Aksi butuh v2/apply | Pending/source version diperiksa,B affected scope saja,no overwrite v2/history C | 043/044/047 |
| WS-R13 | B revoked sebelum successor/handoffready,package2/independent scope sah | Action/assign/exit impact | Stop dependentrights segera,affected responsibilities ownergap,scope lain tak auto-revoke | 045/046/048/061 |
| WS-R14 | SOPstruktur berizin tetapi source client file/approval/grant/status tak boleh dipakai | Create/adopt template | Whitelist struktur,semua source data/authority/status direset;target remap mandatory | 049/050/052/053/054 |
| WS-R15 | Template v2 terbit ketikainstance proyek memakai v1 | Migrate/apply | V1 tidak diam-diam berubah,impactreview dan Agreement bila komitmen terdampak | 051/054 |
| WS-R16 | Archive diizinkan saat rework/financepending;grantlama terminal | Archive/restore | Arsip administratif bedaquality/paid,restore tak revive hak | 055/056/064 |
| WS-R17 | Source/audit unsure,duplicate requests/delivery failures/recipientrevoke | Retry/serah | Logical ID/source current,reconcile dulu,retrydelivery bukan re-execute business | 003/057/060/062/065 |
| WS-R18 | Report internal/subtask/cancel/rework,parent-childoverlap,weight policy absent | Progress dashboard | Unit/category/coverage/unknown explicit,denominator0 undefined,no fabricatedweights/NSM | 053/059/066 |

## 5. Review66 AC baseline
Semua baris reviewed-design/not-run. Source assertion dipertahankan;varian adalah tugas pemeriksaan implementasi kelak,bukan source policy baru.
| AC sumber | Given | When | Then sumber | BR | Varian/invariant |
|---|---|---|---|---|---|
| AC-WORKSPACE-001 | A boleh menyiapkan ruang sementara D wajib belum active | A membuat preparation lalu meminta eksekusi | Ruang berscope tersimpan dan gap D menahan eksekusi terkait, tanpa loop Agreement menunggu Workspace active | BR-WORKSPACE-001, BR-WORKSPACE-002 | Preparation scope boleh sebelum D aktif;uji gate eksekusi per paket tanpa circular Agreement. |
| AC-WORKSPACE-002 | Baseline effective dan Join active tetapi grant berkas B belum ada | reader membuka readiness dan berkas B | Kesiapan akses tetap pending dan berkas ditolak; active tidak memberi grant | BR-WORKSPACE-002, BR-WORKSPACE-003 | Active/terms effective tidak membuka private child;grant readiness sendiri. |
| AC-WORKSPACE-003 | Create sudah tersimpan tetapi respons hilang | ID aksi/payload sama diulang setelah rekonsiliasi | Satu ruang/ID yang sama dikembalikan, bukan duplikat | BR-WORKSPACE-001 | Same logical create/payload recover ID yang sama;different intent conflict. |
| AC-WORKSPACE-004 | Admin A tidak berhak proyek B | tautan ruang B dibuka langsung | Akses ditolak termasuk metadata privat, tidak hanya menyembunyikan tombol | BR-WORKSPACE-003 | Direct URL/search metadata ruang privat ditolak tanpa leakage. |
| AC-WORKSPACE-005 | Minimum required parties atau sumber gate belum dapat dibuktikan | aktivasi diminta | POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE dan owner gap tampil, bukan ready palsu | BR-WORKSPACE-002 | Missing required-party policy versus authorization unavailable beda reason/owner. |
| AC-WORKSPACE-006 | Actor multi-organisasi berkonteks A mengirim rujukan kolaborasi B | create/read diproses | Hak konteks B diperiksa dan ditolak bila tak sah; mandat A tidak dipinjam | BR-WORKSPACE-001, BR-WORKSPACE-003 | Context A/B pada satu actor;tidak meminjam mandate proyek lain. |
| AC-WORKSPACE-007 | Hasil B baseline v1 dipecah menjadi beberapa task | owner dan rincian disimpan | Task menautkan hasil/criteria v1, owner task eksplisit dan primary hasil tetap satu tanpa hasil pelanggan ganda | BR-WORKSPACE-005, BR-WORKSPACE-006, BR-WORKSPACE-007 | Task breakdown beberapa row tetap satu hasil/criteria source;primary hasil bukan count task owner. |
| AC-WORKSPACE-008 | Task administratif A bukan deliverable klien | A mengisi jenis internal, tujuan dan owner | Task internal disimpan terpisah dan tidak dihitung hasil pelanggan | BR-WORKSPACE-005 | Internal task bukan deliverable atau NSM;jenis harus explicit. |
| AC-WORKSPACE-009 | Actor B hanya reader tanpa otoritas atau partisipasi yang diperlukan | assignment/ambil task diminta | Aksi bergantung ditahan, tanpa grant atau komitmen otomatis | BR-WORKSPACE-004, BR-WORKSPACE-007 | Read-only/assignment self-claim bukan komitmen pihak atau ACL. |
| AC-WORKSPACE-010 | Task menjadi parent dirinya atau membentuk siklus | rincian disimpan | Validasi menolak hierarki invalid tanpa merusak basis sah | BR-WORKSPACE-006 | Parent-self dan dua perubahan concurrent membentuk siklus harus divalidasi source. |
| AC-WORKSPACE-011 | Editor mengubah criteria/biaya/scope komitmen lewat task | simpan rincian biasa diminta | Usul Agreement diperlukan, baseline efektif tidak ditimpa | BR-WORKSPACE-005, BR-WORKSPACE-006 | Edit task bukan cara ubah scope/criteria/biaya komitmen. |
| AC-WORKSPACE-012 | Owner task B diganti ke actor C | perubahan assignment ditinjau | Gate/hak C dan dampak party diperiksa, bukan transfer kontrak/primary/atribusi historis | BR-WORKSPACE-004, BR-WORKSPACE-007 | Ganti owner account versus ganti party perlu gates berbeda;histori tetap. |
| AC-WORKSPACE-013 | Pelaksana sah melengkapi checklist/bukti done | done-work dikomit | Status kerja dengan actor/waktu/bukti tersimpan; mutu hasil dan dana tidak diubah | BR-WORKSPACE-008, BR-WORKSPACE-010 | Done perlu source actor/minimum/bukti,tidak mutu accepted atau dana. |
| AC-WORKSPACE-014 | C menunggu input B yang belum siap | C menyatakan blocked | Reason/input/owner followup tercatat, tanpa auto-shift tenggat atau menghapus tanggung jawab | BR-WORKSPACE-009 | Blocked input punya follow-up owner;no auto-shift commitment. |
| AC-WORKSPACE-015 | Bukti atau minimum done wajib belum ada | done diminta | Gate ditahan dengan gap spesifik, tidak mengaku kerja selesai | BR-WORKSPACE-008, BR-WORKSPACE-010 | Policy done minimum absent tahan gate,bukan done kosong. |
| AC-WORKSPACE-016 | Done keliru atau rework sah perlu dilanjutkan dan fixture mengizinkan koreksi | otoritas melakukan koreksi beralasan | Jejak/siklus tertaut dibentuk; actor/waktu/putusan mutu lama tidak ditimpa | BR-WORKSPACE-008, BR-WORKSPACE-010 | Koreksi done/rework berjejak;tidak rewrite original actor/time/quality decision. |
| AC-WORKSPACE-017 | Sumber input tidak tersedia dan kemajuan masih loading | board ditampilkan | Unknown/loading berbeda unblocked/0%/done, dengan sumber gap | BR-WORKSPACE-009 | Loading/source unavailable tidak muncul sebagai0%/ready. |
| AC-WORKSPACE-018 | Task cancelled atau assignee kehilangan hak, policy restart belum ada | actor mencoba start/done/reopen | Aksi ditolak/ditahan, bukan auto-resume atau kontrak batal/lunas | BR-WORKSPACE-008, BR-WORKSPACE-010 | Cancelled/revoked owner/restart policy absent berbeda permission restorasi. |
| AC-WORKSPACE-019 | Pengusul sah punya hasil v1, output d1, criteria c1/baseline b1 dan penerima sah | submit dilakukan | ID/manifest versi tetap tersimpan sebagai pending/ack terpisah, bukan hasil accepted | BR-WORKSPACE-011 | Submission manifest mematok result/output/criteria/baseline/receiver source. |
| AC-WORKSPACE-020 | Target penerima/criteria/bukti wajib hilang atau dokumen tidak boleh dibagi | submit diminta | Gate ditahan dengan gap aman tanpa meloloskan output kosong/data privat | BR-WORKSPACE-011 | Private/missing docs atau target/criteria absent tahan submit tanpa leak. |
| AC-WORKSPACE-021 | C memberi receipt accepted input B tetapi pelanggan belum memutus mutu | receipt dicatat | Hanya kesiapan pemakaian input berubah; hasil final/dana/izin publikasi tetap sumber lain | BR-WORKSPACE-011, BR-WORKSPACE-012 | Receipt penggunaan input bukan putusan mutu final/dana/publikasi. |
| AC-WORKSPACE-022 | Submission v1 sudah diajukan lalu output v2/d2 dibuat | reviewer membuka v1 | Manifest d1/c1 tetap, v2 tertaut; bukan memakai current d2 sebagai bukti v1 | BR-WORKSPACE-011 | D1 historical manifest tetap d1,tidak latest d2 otomatis. |
| AC-WORKSPACE-023 | Ack timeout atau sumber Acceptance tak tersedia | status direkonsiliasi | Pending/unknown dan owner gap tampil tanpa duplikasi pengajuan/accepted | BR-WORKSPACE-011 | Unknown ack/source outage reconcile satu submit,tidak auto-accepted. |
| AC-WORKSPACE-024 | Receipt input rejected/unknown atau kondisi penggunaan tak terbukti | task penerus meminta ready | Readiness terkait ditahan dengan reason/owner, bukan ready dari pesan sent | BR-WORKSPACE-012 | Rejected/unknown receipt condition menahan successor sesuai scope. |
| AC-WORKSPACE-025 | d1 dipakai hasil v1 lalu editor sah membuat d2 | reader berhak membuka serahan lama | d1 tetap rujukan, d2 tertaut source/reason; current tidak overwrite bukti | BR-WORKSPACE-013, BR-WORKSPACE-014 | Doc d2 supersedes tidak overwrite d1 yang menjadi dasar keputusan. |
| AC-WORKSPACE-026 | Berkas privat B ditautkan ke task bersama A/C | C meminta judul/preview/file | Parent link tidak memberi hak child, metadata/isi privat ditolak tanpa izin | BR-WORKSPACE-013, BR-WORKSPACE-015 | Task shared/link parent bukan child-title/preview/file grant. |
| AC-WORKSPACE-027 | Fixture policy menentukan ukuran/format yang dibolehkan dan file melanggar | unggahan diproses | Validasi spesifik menolak dan file tidak dinyatakan usable | BR-WORKSPACE-013 | Format/size validation fixture tanpa angka produksi/vendor pilihan. |
| AC-WORKSPACE-028 | Gate pemeriksaan wajib pending atau sumber tidak tersedia | berkas hendak dipakai/diserahkan | Penggunaan terkait ditahan dengan pending/unknown, tanpa klaim aman/terverifikasi | BR-WORKSPACE-013, BR-WORKSPACE-015 | Inspection pending/unknown bukan file safe/usable atau quality-fail. |
| AC-WORKSPACE-029 | d1 dirujuk keputusan dan retensi/redaksi belum diputus | actor meminta hapus/redaksi | Aksi bergantung ditahan; histori/provenance tidak dipalsukan atau bukti pihak lain dihapus sepihak | BR-WORKSPACE-014, BR-WORKSPACE-015 | Referenced evidence delete/redact harus rights+retention/source decision,bukan erase history. |
| AC-WORKSPACE-030 | Hak download dicabut sebelum serah ekspor atau link eksternal tak terbukti versi/izinnya | download/serah diminta | Hak/tujuan/source diperiksa ulang dan ditolak/ditahan bila tak sah, snapshot bukan bypass | BR-WORKSPACE-015 | External URL/version/content certainty danrevoke at delivery recheck. |
| AC-WORKSPACE-031 | B boleh berdiskusi pada hasil v1 | B membuat thread/respons | Konteks/versi/author-party/waktu/audience tercatat | BR-WORKSPACE-016 | Thread result/version/author-party/audience explicit;not grant. |
| AC-WORKSPACE-032 | Koordinator menulis setuju biaya/scope v2 di chat | diskusi disimpan | Pesan bukan approval/effective Agreement atau accepted hasil; tindakan formal terpisah diperlukan | BR-WORKSPACE-016 | Chat setuju biaya/scope bukan formal approval v2 atauaccepted. |
| AC-WORKSPACE-033 | C di-mention tanpa hak resource atau direvoke sebelum delivery | pesan pending dikirim | Tidak ada grant, judul/snippet/isi privat tidak dikirim | BR-WORKSPACE-003, BR-WORKSPACE-017 | Mention recipient tanpa child rights tidak menerima title/snippet/file. |
| AC-WORKSPACE-034 | Fixture mengizinkan koreksi pesan beralasan dan berjejak | penulis sah mengoreksi | Revisi tertaut tanpa overwrite actor/waktu/putusan formal sebelumnya | BR-WORKSPACE-016 | Edit message revision/attribution retained,jangan ubah source decision. |
| AC-WORKSPACE-035 | Reader A tidak berhak thread B | mencari aktivitas atau membuka thread B | Snippet/search/akses ditolak, bukan bocoran lewat feed | BR-WORKSPACE-003, BR-WORKSPACE-016 | Activity/search preview/notifications tak bocorkan private thread. |
| AC-WORKSPACE-036 | Delivery failed/read receipt belum ada pada pesan serahan | notifikasi diulang | Hanya delivery berubah, tanpa putusan baru atau klaim respons/SLA/accepted | BR-WORKSPACE-017 | Delivery failed/read ack bukan receipt input/quality/SLA resolved. |
| AC-WORKSPACE-037 | C butuh input B versi b1 sebelum implementasi | koordinator membuat dependency/jadwal | Kondisi/input-owner/zona/source/versi jelas, rencana berbeda komitmen | BR-WORKSPACE-018, BR-WORKSPACE-019 | Condition/input owner/timezone/source version bukan hanya garis antar task. |
| AC-WORKSPACE-038 | B terlambat dan A mengusulkan tanggal rencana baru berdampak C | dampak diperiksa | Pihak/followup C terlihat tetapi komitmen C tetap sampai perubahan sah | BR-WORKSPACE-018 | Rencana operasional baru tidak mengganti komitmen pihak terdampak otomatis. |
| AC-WORKSPACE-039 | Relasi self-loop atau B→C→B siklis | dependency disimpan | Konflik ditolak/ditandai, kesiapan terkait tidak ready palsu | BR-WORKSPACE-019 | Cycle validation termasuk concurrent edges/hidden metadata safe. |
| AC-WORKSPACE-040 | Receipt wajib input rejected/unknown atau source tak tersedia | successor meminta ready | Waiting/blocked/unknown dan owner gap tampil, bukan ready dari sent | BR-WORKSPACE-019 | Successor readiness unknown beda blocked/ready,sent tak cukup. |
| AC-WORKSPACE-041 | Tanggal tanpa zona/source atau respons belum disepakati | jadwal diajukan | Validasi/gap terlihat tanpa membuat SLA/kalender kerja default | BR-WORKSPACE-018 | Calendar/zone/clock minimum belum ada→gap bukandefault SLA. |
| AC-WORKSPACE-042 | C hanya berhak ringkasan dampak tanpa dokumen input B | C membuka dependency/jadwal | Ringkasan berizin saja, tanpa metadata/isi privat B | BR-WORKSPACE-018, BR-WORKSPACE-019 | Impact summary berizin tidak membuka hidden source path/file. |
| AC-WORKSPACE-043 | Agreement v2 efektif hanya paket B, task C tak terdampak masih v1 | penerapan direkonsiliasi | B sesuai dampak v2; C/hasil historis tetap v1 sesuai scope | BR-WORKSPACE-020 | Partial baseline impact paket B tidak mengubah C/historical result. |
| AC-WORKSPACE-044 | Sumber v2 efektif tetapi proyeksi ruang v1 | aksi butuh v2 dilakukan | Application-pending/gap-owner tampil, aksi ditahan sampai rekonsiliasi tanpa memakai v1 sebagai mutakhir | BR-WORKSPACE-020 | Effective sourcev2/appliedv1 harus terlihat pending,dependent action hold. |
| AC-WORKSPACE-045 | B direvoke saat handoff/pengganti belum siap | B bertindak dari tab lama | Aksi baru bergantung langsung ditolak, gap assignment/input tetap ditugaskan | BR-WORKSPACE-021 | Revoke segera meski successor/impact list belum siap. |
| AC-WORKSPACE-046 | Wakil B berganti dan C calon party pengganti pada scope lain | assignment diperbarui | Jenis perubahan dibedakan, mandat/grant/gate baru diperiksa dan histori tak diwariskan | BR-WORKSPACE-004, BR-WORKSPACE-021 | Representative change berbeda party replacement,gates source masing-masing. |
| AC-WORKSPACE-047 | Callback v1 tiba setelah applied v2 atau usul belum disetujui | apply diminta | Source/basis diperiksa, callback/usul tak overwrite v2/criteria historis | BR-WORKSPACE-020 | Stale callback/proposal unapproved tidak overwrite current source. |
| AC-WORKSPACE-048 | B ended di Join dengan task/hasil/klaim terbuka | impact view dimuat | Task/hasil/kewajiban berizin tetap, ended bukan cancel/accepted/paid | BR-WORKSPACE-020, BR-WORKSPACE-021 | Party ended bukan cancelled task/accepted result/settled money. |
| AC-WORKSPACE-049 | Pemilik berhak struktur SOP tetapi tidak bukti klien/approval/grant asal | templat dibuat/diadopsi | Hanya struktur berizin tersalin tanpa private proof/approval/grant/done/payment warisan | BR-WORKSPACE-015, BR-WORKSPACE-022 | Sanitasi template:structure-only,buang private data/approvals/grants/done/payment. |
| AC-WORKSPACE-050 | Instance baru belum map owner/criteria/jadwal/baseline target | execution diminta | Preparation/gap tampil dan execution ditahan tanpa nilai warisan dianggap sah | BR-WORKSPACE-005, BR-WORKSPACE-022 | New instance mapping owner/criteria/baseline mandatory;no inherited authority. |
| AC-WORKSPACE-051 | Proyek aktif memakai template v1 lalu v2 terbit | instance lama dibuka | Adopted v1 tetap, perubahan perlu review/dampak relevan | BR-WORKSPACE-022 | Template v2 published tidak auto-migrate active v1 instance. |
| AC-WORKSPACE-052 | Actor berhak target tetapi tidak source/templat audience B | adopsi lewat URL diminta | Ditolak, tanpa meminjam hak target membuka metadata/sumber privat | BR-WORKSPACE-015, BR-WORKSPACE-022 | Target rights bukan izin source template/private metadata. |
| AC-WORKSPACE-053 | Indikator tak punya unit/rumus/source atau bobot disepakati | indikator dijalankan | Gap/unknown muncul tanpa KPI/weighted progress universal | BR-WORKSPACE-022 | KPI unit/formula/source/weight absent bukan universal progress. |
| AC-WORKSPACE-054 | Penyesuaian templat mengubah criteria/biaya/jadwal komitmen proyek aktif | apply langsung diminta | Usul/dampak/approval Agreement diperlukan, bukan approval dari templat | BR-WORKSPACE-005, BR-WORKSPACE-022 | Apply template mengubah komitmen perlu Agreement impact/approval. |
| AC-WORKSPACE-055 | Task done, hasil rework, dana pending; fixture policy arsip mengizinkan | pemilik sah mengarsip | Arsip administratif tercatat, status hasil/dana/kewajiban tetap, bukan close sukses | BR-WORKSPACE-023 | Archive administratif boleh sesuai policy,bukan close-business/accepted/paid. |
| AC-WORKSPACE-056 | Ruang di-restore sementara grant B terminal | B meminta akses dari histori active | Restore tidak menghidupkan grant; hak terkini diperiksa dan ditolak bila tidak sah | BR-WORKSPACE-003, BR-WORKSPACE-023 | Restore ruang bukan revive terminal grants atauparticipation ended. |
| AC-WORKSPACE-057 | Mutasi penting timeout atau audit wajib tidak konsisten | UI hendak mengaku sukses | Save-unconfirmed/reconciliation tampil, satu ID/efek sah tanpa overwrite/sukses palsu | BR-WORKSPACE-024 | Source/audit uncertainty bukan sukses atau rollback pasti;reconcile logical action. |
| AC-WORKSPACE-058 | Support hanya checklist case A, waktunya estimasi bersumber | support mencatat bantuan lalu mencoba done/accept B | Case/source/label estimasi tersimpan, aksi B tanpa mandat ditolak tanpa klaim wawancara/legal review | BR-WORKSPACE-025 | Support assistance estimate label tak memberi done/accept pihak lain. |
| AC-WORKSPACE-059 | Kohor memuat internal/subtask/cancelled/rework, denominator nol dan bobot belum disepakati | progress dihitung | Definisi/unit/kategori/coverage jelas, rasio undefined/bobot unknown, task done bukan North Star | BR-WORKSPACE-026 | Parent/subtasks/internal/cancel/rework categories;undefined denominator0,weights unknown. |
| AC-WORKSPACE-060 | Ekspor/laporan punya source parsial atau recipient direvoke sebelum serah | serah/laporan diminta | Hak/tujuan dicek ulang, serah tak sah ditolak dan coverage sumber sah dinyatakan | BR-WORKSPACE-003, BR-WORKSPACE-023, BR-WORKSPACE-026 | Hak penerima diperiksa saat serah;source parsial memakai coverage,bukan seluruh jaringan. |
| AC-WORKSPACE-061 | Actor berhak saat tab dibuka lalu mandat/resource dicabut pada waktu T sah, proyeksi/handoff tertunda | actor mencoba baca/commit/download pada atau setelah T | Sumber hak efektif menolak aksi bergantung langsung tanpa data cache atau menunggu pengganti; tindakan sah sebelum T tetap historis | BR-WORKSPACE-003, BR-WORKSPACE-004, BR-WORKSPACE-021 | Revoke efektif pada T menahan save/download tanpa menunggu proyeksi atau handoff. |
| AC-WORKSPACE-062 | Mutasi timeout atau dua editor memakai base revision sama, callback usang datang kemudian | retry/rekonsiliasi diproses | Satu efek sah untuk ID/payload sama; ID sama isi beda konflik, source stale tak overwrite revisi baru; audit wajib konsisten | BR-WORKSPACE-024 | Dua editor dari base sama,ID sama isi berbeda,callback usang:reconcile tanpa overwrite. |
| AC-WORKSPACE-063 | Policy minimum/gate wajib belum ada atau sumber baseline/otoritas/input tak dapat diperiksa | ready/submit/eksekusi diminta | POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE dan owner gap tampil; tanpa default active/accepted/ready atau gate melingkar | BR-WORKSPACE-002, BR-WORKSPACE-011, BR-WORKSPACE-019 | Policy baseline/input/authority wajib belum ada menahan gate,tanpa dependency loop. |
| AC-WORKSPACE-064 | Task done, submission ack, receipt input atau arsip sah tercatat sementara mutu/dana belum diputus | status dan laporan diperbarui | Tidak mengubah hasil menjadi accepted, pembayaran lunas atau ownership/publikasi; dimensi sumber terpisah | BR-WORKSPACE-010, BR-WORKSPACE-011, BR-WORKSPACE-012, BR-WORKSPACE-023 | Done/ack/receipt/archive source effects tidak merambat accepted/paid/ownership. |
| AC-WORKSPACE-065 | Notifikasi/ekspor dibuat sah tetapi recipient/izin tujuan berubah sebelum delivery/serah | retry atau serah dijalankan | Hak dicek ulang, konten minimum aman dan serah tak sah ditahan; retry pesan tidak mengulang mutation/approval | BR-WORKSPACE-003, BR-WORKSPACE-015, BR-WORKSPACE-017 | Retry hanya pengiriman;periksa tujuan,pemirsa dan hak saat serah. |
| AC-WORKSPACE-066 | Case assistance berdurasi estimasi/unknown, source laporan parsial dan denominator nol | bantuan/laporan diterbitkan untuk pemirsa sah | Basis durasi/coverage/definisi/jendela dinyatakan, rasio undefined, tanpa rate/validasi pelanggan/North Star rekaan | BR-WORKSPACE-025, BR-WORKSPACE-026 | Effort actual/estimate/unknown dankohor parsial berbeda0 atau biaya rekaan. |

## 6. Progres dan metrik:hindari denominator yang menyesatkan
Pisahkan progress kerja,tinjauan hasil/readiness input,pembayaran,administrative archive dan NSM. Task internal/subtask/parent/cancel/rework bukan unit ekuivalen secara otomatis. Menghitung parent+children sebagai pekerjaan berbeda dapat menggandakan progress;metode unit/roll-up/weights/eligibility/cancel exclusions harus dipilih DEC026/042 sebelum angkafinal.

| Kondisi | Perlakuan U / gap |
|---|---|
|Unit pekerjaan belum dipilih|Tampilkan counts/status perjenis bersumber,progress agregat unknown,tidak universal percentage|
|Weights belum disetujui|Jangan anggap semua task sama penting atauberi bobot rekaan|
|Denominator0|Undefined,tidak0%/100% atauclaim selesai|
|Source loading/unavailable/filtered|Label loading/unknown/partial/permission-filtered dancoverage,bukan0 atauall-network|
|Task reopened/cancelled/correction|Catat source revision/kategori/history;metode cohort/metric perlu definisi,bukan hilangkan dari denominator demi angka|
|Satu hasil dibagi banyak task|Result unit tetap source Agreement/Acceptance,taskcount bukan sukses BP16|
|Effort estimate/unknown|Label kind,basis source/cost bila ada,tidak0/gratis/rate rekaan|

Actual financial/customer values tidak dihitung dalam dokumentasi. BP16 tetap unique collaboration lintas parties,scope selesai danconfirmed sah,bukanjumlah task done/receipt/submission/archive.

## 7. Race,audit dan kegagalan
Source decisions,projections,notification delivery danexport states terpisah. Revoke hak efektif menahan read/commit/download/worker baru tanpa menunggu impact list/index/handoff. Unknown source/audit wajib tidak pasti→pending reconciliation,cek logical action/source revision dahulu;timeout bukan gagal atau rollback pasti. Two updates dari base sama conflict/reconcile,callback stale tak overwrite versi baru. Tidak menjanjikan transaksi atomik lintas domain/global real-time.

Log minimum aman:actor/context/on-behalf-of/object-source/base revision/action ID/policy/authority/reason/outcome/effective-recorded time/source certainty;tanpa secret/raw private client/evidence. Notification hanya scope minimum berizin,cek recipient/purpose saatserah,deliveryretry tidak mengulang mutation/approval. Empty/loading/denied/conflict/unknown/partial/success harus dibedakan dilayar source;success hanya ID/revisi/outcome yang benar-benar tersimpan.

## 8. Lima gap keputusan yang tetap OPEN
| Isu U | DEC / pemilik fungsi | Rekomendasi dan dampak |
|---|---|---|
|WS-OPEN01|024/006/019/021,produk/pihak eksekusi/akses|Unit satu atau multi-project/collaboration,allowed preparation actions,assignee acceptance,task/internal/done/submitminimum danauthority;execution gate source per scope tanpa circular readiness.|
|WS-OPEN02|025/007/008/015,pemilik informasi/teknologi|Metadata/file/source version/inspection/preview/thread/purpose/audience,retention/redaction/delete/export danminimum safety evidence;parent/link bukanrights.|
|WS-OPEN03|025/022/023,pemilik template/produk/pihak terdampak|Structure whitelist/reset/mapping,sanitization evidence/third-party reuse rights,publish/retire/migrate template;template approval bukan targetauthority.|
|WS-OPEN04|026/014/030/031,pihak schedule/dependency|Plan versus commitment,condition/receipt/calendar/clock/cycles/reopen danpartial impact;no default SLA atauauto-shift baseline.|
|WS-OPEN05|026/029/032/041/042,Insights/ops/source owners|Progress unit/roll-up/weights/cohort/cancel/maturity/coverage dansource certainty;taskcount bukan NSM,missing bukan0.|

Seluruh44 DEC tetap OPEN,individu/kuorum belum dipilih. Policy fixture bukan approval;tidak menetapkan harga/SLA/TTL/retention/weights/vendor/stack ataulegalitas.26 BR/10 FEAT/66 AC sumber tetap. Pendalaman36 draf selesai setelah simpan/verify;berikutnya37 Acceptance,sesi43–45 rekonsiliasi/simulasi/auditfinal masih perlu. Tidak ada coding/perubahan arah blueprint/outreach/riset eksternal/wawancara/pilot/legal/security/performance/customer validation.
