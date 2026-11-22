# SPEC-ACCEPTANCE — Pemeriksaan dan putusan penerimaan hasil

Mulai dari [contoh alur bisnis](../01-business/07-acceptance.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-ACCEPTANCE |
| Status | review-ready sebagai draf spesifikasi sesi14; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 12 November 2026, kelanjutan manual |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6; BP-06 §6.3/6.4, BP-08/09/11/12/13/16 terutama |
| Aturan sumber | [BUS-ACCEPTANCE](../01-business/07-acceptance.md) §5/10/11,28 BR/24 SC, blob ecd9d83e86a7e86a084a27cfdffd0baa8d8af764 |
| Snapshot main dibaca | c7258f78786f10940618749d67bf6ca498a81e30 |
| Fondasi | [Identity](01-identity.md) C-01–08; [Join](04-join.md) §5; [Agreement](05-agreement.md) fitur002/004/007–010; [Workspace](06-workspace.md) fitur003–005/008/010 |
| Revisi fondasi | Workspace fitur c20a4ea7fff9a1b9652fa3a489cedb83d085f44a; Agreement fitur d7526474d63c769a1946191bc4bac20bd2fd9a90 |
| Cakupan |10 fitur substantif,60 AC khusus+6 bersama=66; seluruh28 BR punya AC langsung dan24 SC dipetakan |
| Fase | P1/MVP pemeriksaan/penerimaan/perbaikan sederhana dan pencatatan kasus; perluasan otomasi/integrasi bertahap BP-13/17, conditional/waiver perlu dasar eksplisit. AI/skor universal/pembayaran kompleks lanjutan |
| Dependensi planned | Orchestration, Trust, Commercial, Operations/Insights; domain-model/access-data/integrations-events/quality-operations dan delivery |
| Pertanyaan OPEN | [DEC-006/007/008/009/010/015/020–029](../00-governance/decisions.md), terutama unit/basis/otoritas, kebijakan putusan/exception dan close/eligibility/reuse |

## 1. Cara membaca dan batas keputusan
**B** adalah arah blueprint dan ketentuan sumber yang ditandai pada BUS; **U** usulan detail turunan; **A** ilustrasi. Semua nama layar/status/field, unit case/cycle/required set, gate/manifest, kode alasan dan formula operasional di sini U. Tidak mengubah blueprint utama atau mengesahkan policy karena diam. Hanya pemilik dapat approve. Tidak ada wawancara, harga/SLA/TTL numerik, metode tanda tangan, legalitas/deemed acceptance, vendor/API/kanal atau hasil validasi pelanggan yang dibuat.

Actor berbeda party, membership berbeda mandat bisnis dan grant resource. Reviewer memberi temuan/rekomendasi; pemberi putusan mempunyai dasar otoritas yang efektif untuk pihak, unit dan aksi yang ditetapkan. Konteks mandiri berlaku bagi individu yang bertindak untuk dirinya. Mandat berlaku bagi wakil organisasi. Done-work, intake ack, receipt input, komentar setuju, accepted mutu, close bisnis, arsip, dana settled dan izin publikasi/ownership mempunyai sumber dan lifecycle berbeda. P1 sederhana tetap mempertahankan pemisahan ini.

Agreement memiliki criteria/komitmen/perubahan dan putusan close bisnis sesuai policy. Workspace memiliki task/output/manifest/dokumen/handoff input/arsip. Acceptance memiliki intake review, temuan, putusan mutu per unit/versi dan kasus koreksi; ia mengirim ringkasan completeness ke close, bukan memutasi seluruh kontrak/keuangan dari satu putusan.

Policy yang masih OPEN menjadi fixture eksplisit saat pengujian nanti; policy wajib belum ada menahan aksi terkait. Review-ready berarti isi substantif untuk tinjauan, bukan implementasi produksi atau seluruh proyek memenuhi plan. Seluruh66 AC BELUM DIEKSEKUSI. A/B/C/D, b1/b2/c1/c2/d1/d2 dan T adalah ilustrasi/fixture, bukan fakta pelanggan atau nilai SLA.

## 2. Kontrak ACC-01–ACC-08 berlaku untuk SETIAP fitur
| ID | Perilaku bersama wajib |
|---|---|
| ACC-01 | BR002/018/025: cek actor/party/konteks, membership bila representasi, mandat aksi/scope, partisipasi dan izin resource/tujuan efektif pada baca/cari/preview/commit/proses/ekspor/delivery. Assignment/admin/payer/read grant bukan authority menerima hasil atau grant child. Revoke efektif langsung meski handoff/event/projection tertunda; sumber hak tak terbukti menahan aksi terkait. |
| ACC-02 | BR026: mutation membawa object/base/source_revision dan logical_action_id, cek ulang hak/versi saat commit. ID/payload sama satu efek sah, isi beda konflik. Mutasi penting dan bukti audit konsisten; audit wajib gagal bukan sukses. Timeout unknown → SAVE_UNCONFIRMED, rekonsiliasi source/ID sebelum retry. Concurrent decide/withdraw/correct dan callback lama tidak overwrite revisi baru. |
| ACC-03 | Audit aman memuat actor/party/resource/scope, result/submission/manifest/cycle/decision/criteria/baseline version, source otoritas/izin/policy, effective_at/recorded_at, result/reason. Histori/atribusi lama tetap. Tanpa token/credential/isi privat bebas dalam log/feed; retensi/batas ukuran/umur ID DEC-007/008/025 belum dipilih. |
| ACC-04 | Delivery pending/sent/failed terpisah, recipient/tujuan/hak dicek saat kirim/serah; hanya ringkasan minimum/rujukan aman. Sent/read receipt bukan keputusan/response sah/mutu accepted; diam tidak meluluskan. Gagal pesan tidak membatalkan keputusan sah dan retry delivery tidak mengulang mutation/cycle/putusan. Kanal DEC-009 OPEN. |
| ACC-05 | Semua layar membedakan empty sah+aksi yang boleh, loading/belum tahu, success dengan ID/revisi tersimpan, validation-error per field, access-denied tanpa bocoran, conflict, dependency-unavailable dan save-unconfirmed. Source unavailable bukan empty/0/pass/fail/accepted. Konflik → muat basis berizin/tinjau diff/rekonsiliasi, bukan overwrite. Input lokal dipertahankan hanya sejauh hak sah. |
| ACC-06 | Waktu memakai source sistem/zona/urutan yang jelas, actor/waktu/status otoritatif bukan input bebas klien. T simbolik memerlukan fixture sebelum/tepat/sesudah. Minimum/hierarchy/kuorum/waiver/clock/pause/retensi/notice/batas data belum dipilih → POLICY_REQUIRED; source tak dapat diperiksa → DEPENDENCY_UNAVAILABLE. Tidak membuat angka SLA, kuota revisi gratis atau legal effect. |
| ACC-07 | BR003/005/012/017: manifest/result/document/baseline/criteria terikat scope/versi; current d2 tidak mengganti d1. Rework/koreksi versi/cycle tertaut, reuse temuan/approval tidak otomatis. Jika d1 restricted/unavailable menurut izin/retensi, tampilkan gap aman, bukan salin cache/ganti versi. Perubahan komitmen melalui Agreement dan keputusan dampak sah. |
| ACC-08 | Hanya objek milik fitur dimutasi. Temuan/rekomendasi/ack/receipt/partial/close-cycle/arsip/paid tidak mewariskan accepted/sukses/publikasi/score. Source effective berbeda projection applied; aksi perlu basis baru ditahan saat stale. Requested withdrawal/correction bukan effective atau putusan lama batal. Accepted satu unit berbeda seluruh scope; output ke modul lain berupa rujukan/version/izin, bukan transaksi seluruh modul atomik. |

Kode konseptual: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, SAVE_UNCONFIRMED. Bukan schema endpoint/HTTP final. Batas teks/file/presisi/kuota/retensi/kanal perlu keputusan kualitas, bukan dianggap tak terbatas. Matriks keputusan dan fixture melengkapi setiap kartu; shared contract tidak menghilangkan kewajiban alur/validasi khusus di bawah.

## 3. Inventaris fitur
| ID | Cakupan | AC khusus | Fase |
|---|---|---|---|
| FEAT-ACCEPTANCE-001 | Identitas hasil, intake dan manifest versi | AC-ACCEPTANCE-001–006 | P1 dasar usulan |
| FEAT-ACCEPTANCE-002 | Rencana review, kewenangan dan bukti berizin | AC-ACCEPTANCE-007–012 | P1 dasar usulan |
| FEAT-ACCEPTANCE-003 | Pemeriksaan kriteria, temuan dan klarifikasi | AC-ACCEPTANCE-013–018 | P1 dasar usulan |
| FEAT-ACCEPTANCE-004 | Putusan penerimaan, penolakan dan scope parsial | AC-ACCEPTANCE-019–024 | P1 dasar usulan |
| FEAT-ACCEPTANCE-005 | Perbaikan dan pengajuan ulang versi tertaut | AC-ACCEPTANCE-025–030 | P1 dasar usulan |
| FEAT-ACCEPTANCE-006 | Batas respons, reminder dan penarikan proses | AC-ACCEPTANCE-031–036 | P1 dasar usulan |
| FEAT-ACCEPTANCE-007 | Perubahan basis, peserta dan dampak penggunaan hasil | AC-ACCEPTANCE-037–042 | P1 dasar usulan |
| FEAT-ACCEPTANCE-008 | Koreksi putusan, keberatan dan rekonsiliasi | AC-ACCEPTANCE-043–048 | P1 dasar usulan |
| FEAT-ACCEPTANCE-009 | Kelengkapan hasil, penutupan dan keberhasilan kolaborasi | AC-ACCEPTANCE-049–054 | P1 dasar usulan |
| FEAT-ACCEPTANCE-010 | Histori/ekspor, konfirmasi pengalaman, bantuan dan metrik | AC-ACCEPTANCE-055–060 | P1 dasar usulan |


<a name="alur-feat-acceptance-001"></a>

## FEAT-ACCEPTANCE-001 — Identitas hasil, intake dan manifest versi

Pemeriksa menerima kiriman dengan daftar hasil dan versi berkas yang tetap. Tanda terima menunjukkan kiriman masuk ke proses pemeriksaan, sementara putusan mutu masih menunggu.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengirim menyerahkan versi hasil"] --> B["Cocokkan unit, manifest dan dasar kriteria"]
  B --> C{"Kiriman lengkap untuk dicatat?"}
  C -->|Ya| D["Buat siklus pemeriksaan dan tanda terima"]
  C -->|Tidak| E["Tandai dasar yang kurang lalu minta perbaikan"]
```


Tujuan: Menerima pengajuan bersumber dari Workspace dan mematok identitas hasil/manifest tanpa memberi putusan mutu.
Sumber: BP-06 §6.3/07/08/09/12/13; BR-ACCEPTANCE-001, BR-ACCEPTANCE-003, BR-ACCEPTANCE-004, BR-ACCEPTANCE-005; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: Workspace004/005, Agreement002/004; DEC-024/025/027.
Aktor/akses/prasyarat: Submitter/primary yang mempunyai mandat submit pada party/scope; operator intake hanya kasus ditugaskan. Reader sesuai izin resource, target penerima harus sah. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Daftar pengajuan → buka submission sumber → tinjau outcome/scope/primary/target/baseline/criteria/manifest → periksa minimum → Catat intake/ack atau minta kelengkapan. Detail case menunjukkan ID sumber dan status proses terpisah mutu.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| source_submission_id_revision, outcome_scope, result_version | Wajib sebelum intake diakui | Rujukan Workspace/kolaborasi/paket/unit stabil; task internal bukan outcome baru | Pengusul/intake/penerima berhak |
| baseline_criteria_revision, method_ref, source_precedence_policy | Wajib sesuai minimum pengajuan | Basis sah untuk hasil; criteria seleksi/current attachment bukan pengganti | Reviewer sumber sah |
| manifest_revision, document_evidence_versions, content_identity | Wajib minimum yang disahkan | Rujukan versi tetap d1/c1/b1; versi baru tertaut, bukan overwrite | Per resource/tujuan |
| submitter_actor_party, primary_ref, target_authority, intake_gap_owner | Aktor/target wajib, owner bila gap | Actor/party/hak saat aksi, primary/penerima sesuai scope; ack bukan accepted | Pihak pengajuan berizin |

Alur normal/input-output: Sistem mengecek sumber/revisi/mandat/minimum, merekonsiliasi submission/ID aksi dan membuat satu case/cycle ref serta ack. Manifest/source revision ditautkan tetap; output ke antrian review002.
Alur alternatif: Draf intake boleh menyimpan gap yang aman. Pengajuan ulang dari005 memakai submission/result version baru tertaut; tidak dihitung proyek baru. Tautan current d2 tidak mengganti manifest d1.
Alur gagal/pemulihan: Minimum/policy/target/basis hilang menahan ack/review terkait, bukan quality reject. Sumber/hak tidak terbukti menahan proses; unknown-save direkonsiliasi, tanpa duplicate case atau cache privat. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Received-reference → intake-pending → acknowledged atau needs-information/blocked. Ack berbeda cycle in-review dan decision accepted.
Efek/notifikasi/audit/integrasi: Audit source/submission/manifest/hak/actor/hasil intake. Kirim ack/rujukan minimum ke Workspace/pengusul sah; delivery retry bukan putusan atau cycle baru. Tidak mengubah task/dana/ownership. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-027 unit/minimum/hierarchy source, DEC-024 minimum submission, DEC-025 berkas/retensi. Tidak menetapkan kontrak legal atau metode bukti produksi.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-001 | Submitter sah mengirim outcome O/result v1 dan submission s1 yang lengkap menurut fixture | intake dicatat | Satu case/cycle ref dan ack s1 tercatat dengan scope/primary/target, tanpa mutu accepted | BR-ACCEPTANCE-001, BR-ACCEPTANCE-004 |
| AC-ACCEPTANCE-002 | Minimum target/criteria/baseline belum lengkap atau hanya criteria seleksi kandidat tersedia | intake/review diminta | Gap dan owner ditampilkan, gate terkait ditahan tanpa quality-fail/pass otomatis | BR-ACCEPTANCE-003, BR-ACCEPTANCE-004 |
| AC-ACCEPTANCE-003 | s1 mematok d1/c1/b1 sedangkan current document menjadi d2 | case v1 dibuka | Manifest d1/c1/b1 tetap; hak/retensi d1 tetap dicek, bukan diganti d2 | BR-ACCEPTANCE-005, BR-ACCEPTANCE-001 |
| AC-ACCEPTANCE-004 | Ack s1 tersimpan tetapi respons hilang | ID aksi/payload sama direkonsiliasi lalu diulang | Case/ref yang sama dikembalikan dan tidak membuat ack/hasil sukses ganda | BR-ACCEPTANCE-001, BR-ACCEPTANCE-004 |
| AC-ACCEPTANCE-005 | Dokumen aplikasi dan lampiran memiliki versi/ketentuan bertentangan, prioritas belum disahkan | basis pemeriksaan dipilih | POLICY_REQUIRED/gap sumber muncul; attachment terbaru tidak dipilih diam-diam | BR-ACCEPTANCE-003, BR-ACCEPTANCE-005 |
| AC-ACCEPTANCE-006 | Bukti versi s1 tak tersedia atau tak berizin setelah tab dibuka | intake melanjutkan penggunaan bukti | Penggunaan bergantung ditahan sebagai gap/restricted, bukan lulus/tolak mutu atau salinan cache | BR-ACCEPTANCE-004, BR-ACCEPTANCE-005 |


<a name="alur-feat-acceptance-002"></a>

## FEAT-ACCEPTANCE-002 — Rencana review, kewenangan dan bukti berizin

Tetapkan siapa boleh menilai dan siapa boleh memberi putusan untuk unit hasil tertentu. Sebelum membuka bukti, periksa juga izin pemeriksa untuk mengaksesnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menyiapkan tim pemeriksa"] --> B["Periksa otoritas, konflik dan izin bukti"]
  B --> C{"Pemeriksa memenuhi syarat untuk unit ini?"}
  C -->|Ya| D["Tetapkan pemeriksa beserta lingkupnya"]
  C -->|Tidak| E["Minta pengganti atau lengkapi izin"]
```


Tujuan: Menentukan reviewer dan pemberi putusan per scope, dengan akses bukti yang cukup dan kewenangan terpisah.
Sumber: BP-04/06 §6.3/07/09/12/19; BR-ACCEPTANCE-002, BR-ACCEPTANCE-006, BR-ACCEPTANCE-007, BR-ACCEPTANCE-025; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 001; Identity C-01–08, Join006–010; Agreement002/004; DEC-006/007/025/027.
Aktor/akses/prasyarat: Koordinator pemilik rencana bermandat; reviewer hanya kriteria ditugaskan; decision-maker sesuai mandat party/scope. Admin/reader/payer tidak otomatis approve atau membuka seluruh bukti. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Case → Rencana review → pilih kriteria/versi → reviewer/required decisions → cek mandat/kuorum/konflik dan izin bukti → simpan/ajukan rencana → daftar gap/owner. Preview hak per resource, tanpa tombol yang memberi grant otomatis.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| review_plan_revision, unit_scope, criterion_assignments | Wajib untuk review terkait | Penugasan cocok unit/basis/cycle, tidak mencakup paket tak ditugaskan | Koordinator/reviewer scope sah |
| reviewer_actor_party, decision_authorities, required_set | Wajib sesuai policy | Reviewer berbeda hak putusan; required set tidak disimpulkan dari semua undangan | Pihak rencana berhak |
| mandate_refs, quorum_conflict_policy, delegation_refs | Mandat/policy wajib saat aksi bergantung; delegasi bila ada | Otoritas efektif/scope; self-review belum dipilih bukan otomatis boleh/larang universal | Reviewer kebijakan sah |
| evidence_permission_refs, access_gap_owner, source_cutoff | Izin per resource wajib; gap eksplisit | Grant case tidak membuka child privat; source tidak tersedia bukan izin | Pemirsa resource sah |

Alur normal/input-output: Penyusun memetakan kriteria kepada reviewer/authority yang sah, mengecek konflik/kuorum dan kebutuhan bukti, lalu menyimpan rencana versi. Hanya scope siap diberikan untuk pemeriksaan003.
Alur alternatif: Satu actor boleh merangkap hanya bila fixture policy membolehkan. Wakil baru party sama memiliki mandat sendiri dan penugasan baru, histori lama tetap. Permintaan akses ditujukan pemilik sumber, bukan auto-grant.
Alur gagal/pemulihan: Wrong party/tak bermandat ditolak; kuorum/self-review policy wajib belum ada menahan rencana/putusan terkait. Bukti tak dapat dibaca menjadi gap/unknown, tanpa membuka snapshot atau menilai buruk penyedia. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Plan draft → ready-for-review bila gate lengkap; assignments pending/ready/blocked per scope. Plan revision baru tidak mengubah histori keputusan lama.
Efek/notifikasi/audit/integrasi: Audit rencana/penugasan/policy/otoritas/izin source. Notifikasi tugas review minimum kepada pihak berhak saat delivery. Tidak mengubah partisipasi/mandat/grant di sumber atau memberi putusan mutu. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-027 unit/required set/kuorum/self-review/delegasi, DEC-007/025 akses/retensi dan DEC-006 katalog tindakan.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-007 | Rencana sah menyebut reviewer R dan pemberi putusan P untuk unit B dengan scope/mandat berbeda | rencana disimpan | Penugasan/kriteria/otoritas versi tercatat; rekomendasi R tidak menjadi putusan P | BR-ACCEPTANCE-002, BR-ACCEPTANCE-006 |
| AC-ACCEPTANCE-008 | Admin A/payer/read-only proyek tidak punya mandat menerima hasil B | aksi putusan atau detail bukti B diminta lewat URL | Sistem menolak tindakan/resource yang tak sah termasuk metadata privat | BR-ACCEPTANCE-002, BR-ACCEPTANCE-025 |
| AC-ACCEPTANCE-009 | Self-review atau kuorum diperlukan tetapi policy belum dipilih | rencana/putusan bergantung diajukan | POLICY_REQUIRED dan owner gap tampil, tanpa self-approval default atau role fiktif | BR-ACCEPTANCE-006 |
| AC-ACCEPTANCE-010 | Reviewer berhak case tetapi tidak berhak bukti privat d1 atau file inspection wajib pending | review dimulai | Scope terkait blocked/unknown dengan pemilik gap, tanpa grant child otomatis atau quality fail | BR-ACCEPTANCE-007, BR-ACCEPTANCE-025 |
| AC-ACCEPTANCE-011 | Wakil B berganti, mandat actor lama sudah berakhir | rencana diperbarui | Actor baru dicek mandatnya sendiri, histori actor lama tidak diatribusi ulang atau grant diwariskan | BR-ACCEPTANCE-002, BR-ACCEPTANCE-006 |
| AC-ACCEPTANCE-012 | Reviewer hanya ditugaskan unit B | search/preview/ekspor bukti paket C dicoba | Hanya sumber scope berizin dipakai, tanpa membuka judul/snippet/terms C | BR-ACCEPTANCE-025, BR-ACCEPTANCE-007 |


<a name="alur-feat-acceptance-003"></a>

## FEAT-ACCEPTANCE-003 — Pemeriksaan kriteria, temuan dan klarifikasi

Bandingkan hasil dengan setiap kriteria yang disepakati. Jika bukti belum cukup, catat pertanyaan dan sumber jawaban agar temuan dapat dinilai kembali.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemeriksa menelaah bukti"] --> B["Bandingkan setiap kriteria dengan kiriman"]
  B --> C{"Bukti cukup untuk menilai kriteria?"}
  C -->|Ya| D["Catat temuan beserta dasar penilaian"]
  C -->|Tidak| E["Minta klarifikasi dan tautkan jawabannya"]
```


Tujuan: Mencatat temuan per kriteria dan keterbatasan bukti secara jelas sebelum putusan mutu.
Sumber: BP-02/06 §6.3/09/12/13; BR-ACCEPTANCE-003, BR-ACCEPTANCE-007, BR-ACCEPTANCE-008, BR-ACCEPTANCE-013; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 001/002; Agreement002/007, Workspace005; DEC-025/027/028.
Aktor/akses/prasyarat: Reviewer dengan penugasan kriteria, mandat tindakan dan hak resource efektif. Koordinator menata klarifikasi dalam scope; perubahan criteria milik Agreement. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Case → daftar kriteria versi c1 → buka metode/bukti d1 → isi meets/fails/unknown/N/A dan alasan → simpan temuan → minta klarifikasi/owner bila kurang → kirim rekomendasi. Ringkasan memisahkan temuan dan putusan004.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| criterion_ref_revision, applicability, mandatory_basis | Wajib tiap temuan | Kriteria hasil dari basis sah; N/A hanya applicability/exception disahkan | Reviewer/pihak kriteria sah |
| assessment, method_source, evidence_version_refs, limitations | Wajib sesuai temuan | Meets/fails bersumber; unknown tak dihitung pass/fail, tanpa skor universal | Pemirsa bukti sesuai hak |
| finding_actor_party_time, finding_revision, recommendation | Actor/time/revision sistem; rekomendasi bila ada | Rekomendasi bukan accepted; basis tetap dan concurrent edit dicek | Pihak review berhak |
| clarification_need_reason, respondent, followup_owner, clock_impact_ref | Wajib saat clarification/blocked | Owner/sumber jelas, clock pause hanya ketentuan nyata, tanpa reset otomatis | Pihak klarifikasi berizin |

Alur normal/input-output: Reviewer memeriksa versi/method/evidence berizin, menyimpan assessment/reason/limitation per criterion. Rekomendasi serta daftar wajib belum terpenuhi diserahkan ke004; gap informasi menjadi clarification/blocked.
Alur alternatif: N/A hanya dengan basis sah; unknown dapat dilengkapi melalui klarifikasi kemudian temuan direvisi berjejak. Criteria/waiver baru diajukan Agreement jika mengubah komitmen, bukan editor checklist.
Alur gagal/pemulihan: Bukti/metode/izin tak cukup menahan assessment bergantung; tidak mengisi pass/fail rekaan. Mandatory fails/unknown tidak disembunyikan oleh nilai rata-rata; revisi basis usang/conflict direkonsiliasi. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Criterion unassessed → meets/fails/unknown/N/A berizin; cycle in-review/clarification/blocked, bukan final accepted/rejected dari status temuan saja.
Efek/notifikasi/audit/integrasi: Audit evidence/basis/finding/limitation/actor dan permintaan klarifikasi, notifikasi minimum. Tidak mengubah criteria, clock, keputusan formal, biaya atau pembayaran secara otomatis. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-027 applicability/metode/minimum bukti, DEC-028 agregasi/waiver/clock dan batas klarifikasi.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-013 | Reviewer sah mempunyai c1/metode/bukti d1 yang cukup | temuan meets/fails disimpan | Criterion/version/source/reason/limitation/actor-time tercatat sebagai temuan, bukan final putusan | BR-ACCEPTANCE-003, BR-ACCEPTANCE-007, BR-ACCEPTANCE-008 |
| AC-ACCEPTANCE-014 | Bukti wajib hilang/privat atau metode belum dapat dijalankan | reviewer menilai criterion | Unknown/blocked dan kebutuhan/owner klarifikasi tercatat tanpa quality fail/pass otomatis | BR-ACCEPTANCE-007, BR-ACCEPTANCE-013 |
| AC-ACCEPTANCE-015 | Kriteria wajib unknown/fails tetapi rata-rata penilaian tinggi | ringkasan disusun | Gate wajib tetap terlihat/tidak terpenuhi, nilai rata-rata tidak meluluskan accepted | BR-ACCEPTANCE-008 |
| AC-ACCEPTANCE-016 | Reviewer hendak mengisi N/A atau memakai criteria seleksi tanpa applicability/basis hasil sah | assessment disimpan | Validasi/POLICY_REQUIRED menahan aksi, meminta sumber yang benar | BR-ACCEPTANCE-008, BR-ACCEPTANCE-003 |
| AC-ACCEPTANCE-017 | Klarifikasi menunggu pihak ketiga dan belum ada aturan pause clock | umur review ditampilkan | Sumber/gap/owner/umur jelas, clock tidak direset/dipause atau diklaim SLA terpenuhi | BR-ACCEPTANCE-013 |
| AC-ACCEPTANCE-018 | Criteria berubah ke c2 sedangkan finding dibuat atas c1 | reviewer menyimpan dari tab lama | Cek basis/dampak menahan atau merekonsiliasi aksi, tanpa temuan c1 diam-diam berlaku c2 | BR-ACCEPTANCE-003, BR-ACCEPTANCE-008 |


<a name="alur-feat-acceptance-004"></a>

## FEAT-ACCEPTANCE-004 — Putusan penerimaan, penolakan dan scope parsial

Pemberi putusan menyebut unit dan versi yang diterima, ditolak atau perlu perbaikan. Jika hanya satu unit diterima, tampilkan keadaan unit lainnya secara tersendiri.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemberi putusan memilih unit dan versi"] --> B["Periksa kewenangan dan putusan wajib"]
  B --> C{"Seluruh syarat penerimaan unit terpenuhi?"}
  C -->|Ya| D["Catat penerimaan pada unit dan versi itu"]
  C -->|Tidak| E["Catat syarat tertunda atau putusan beralasan"]
```


Tujuan: Mencatat putusan penerimaan/rework/rejection pada unit/versi dan required decision set yang benar.
Sumber: BP-06 §6.3/08/09/11/13/16; BR-ACCEPTANCE-009, BR-ACCEPTANCE-010, BR-ACCEPTANCE-011, BR-ACCEPTANCE-014; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 001–003; Agreement authority/criteria; DEC-027/028/029.
Aktor dan akses. Periksa pihak dan peran penerimaan yang ditetapkan dalam kesepakatan efektif, lalu cek hak untuk aksi, unit dan versi saat menyimpan. Pemberi individu menggunakan konteks dirinya yang terikat pada akun dan pihak tersebut. Wakil organisasi menggunakan mandat efektif. Pemeriksa atau koordinator hanya dapat memutus jika ditetapkan untuk aksi itu. Hak membaca sumber dan ketentuan kuorum atau penerimaan parsial tetap diperiksa. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Case → Tinjau temuan/bukti/basis → required decisions → pilih accepted/rework/rejected → isi alasan/scope/gap → pratinjau dampak dan sisa → konfirmasi putusan → lihat status per unit dan keputusan pending. Aksi conditional/waiver ditahan bila dasar belum ada.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| decision_id, unit_scope, result_submission_cycle_refs, base_revision | Wajib sistem/rujukan saat putusan | Unit/versi cocok, scope parsial telah ditentukan bukan dibelah saat gagal | Pemberi putusan/pihak berhak |
| criteria_finding_refs, decision_result, rationale, limitations | Wajib sesuai putusan | Accepted perlu syarat/gate terpenuhi; rework/rejected alasan/kriteria jelas | Pemirsa keputusan sah |
| actor_ref, decision_party_ref, actor_context_ref, decision_authority_ref, required_set_revision, quorum_policy | Wajib untuk putusan formal. Dasar otoritas individu merujuk konteks dirinya dan penetapan peran penerimaan. Dasar otoritas wakil merujuk mandat organisasi yang efektif. | Periksa kecocokan pihak, konteks, unit, versi dan keputusan wajib. Perubahan konteks atau pencabutan hak yang membuat dasar otoritas tidak berlaku menahan putusan baru. | Pihak keputusan yang berhak |
| remaining_scope, rework_owner_conditions, partial_waiver_basis | Sisa/rework wajib bila relevan; waiver tidak default | Tidak menerima unit lain/dana/close otomatis; exception perlu dasar sah | Pihak terdampak berizin |

Alur normal/input-output: Decision-maker meninjau basis/temuan/required set dan hak terkini, merekam putusan beralasan secara konsisten dengan audit. Status penerimaan agregat hanya berubah jika keputusan wajib untuk unit/basis lengkap; sisa scope tetap terbuka.
Alur alternatif: Partial diterapkan hanya unit yang sudah disepakati dan authority cocok. Rework ber-owner/criteria/syarat resubmit; rejected berbeda cancel-kontrak. Usulan conditional/waiver perlu policy/keputusan/dampak Agreement eksplisit sebelum dipakai.
Alur gagal/pemulihan: Required decision kurang/mandatory gate gagal/unknown menahan accepted. Source/otoritas tak terbukti, basis stale atau concurrent decision menahan/reconcile, tanpa override koordinator atau autoaccept. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Pending decisions → accepted/rework-required/rejected per unit/versi sesuai set sah. Individual decision recorded berbeda seluruh set accepted; mutu berbeda payment/close/receipt.
Efek/notifikasi/audit/integrasi: Audit putusan/authority/source/criteria/rationale, rujukan ke Workspace/005/009. Notifikasi aman, kegagalan delivery tidak membatalkan putusan sah atau membuat accepted baru. Tidak auto-refund/score/publish. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-028 accepted/conditional/partial/waiver/terminalitas, DEC-027 kuorum, DEC-029 scope rollup.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-019 | Unit dan versi sesuai kesepakatan serta seluruh syarat efektif. Pemberi putusan terakhir adalah individu yang ditetapkan untuk bertindak atas nama sendiri atau wakil organisasi bermandat | Pemberi putusan mengonfirmasi accepted | Putusan mencatat aktor, pihak, konteks, dasar otoritas, lingkup dan versi. Unit diterima. Putusan tidak mengubah status pembayaran atau kepemilikan hasil. | BR-ACCEPTANCE-009, BR-ACCEPTANCE-010 |
| AC-ACCEPTANCE-020 | Putusan pihak wajib belum ada, dasar keputusan berbeda, atau aktor menggunakan konteks pihak yang berbeda dari yang ditunjuk | Aktor mencoba menerima seluruh unit | Status penerimaan tidak berubah. Rekomendasi tidak menggantikan putusan wajib, dan konteks pihak lain tidak dapat dipakai untuk menerima hasil. | BR-ACCEPTANCE-009, BR-ACCEPTANCE-010 |
| AC-ACCEPTANCE-021 | Kriteria wajib fails/unknown dan policy waiver/conditional belum ada | accepted atau conditional dipilih | Putusan bergantung ditahan, tanpa merata-ratakan nilai atau mengabaikan kriteria | BR-ACCEPTANCE-010 |
| AC-ACCEPTANCE-022 | Ketidaksesuaian mutu sah memerlukan rework atau rejection menurut fixture | putusan direkam | Reason/kriteria/scope/owner/syarat lanjut tersimpan, terpisah clarification dan tanpa cancel/refund otomatis | BR-ACCEPTANCE-011 |
| AC-ACCEPTANCE-023 | Tahap B sudah didefinisikan boleh diterima terpisah, C/D masih pending | B diaccept oleh authority sah | Hanya B accepted, sisa terbuka dan kolaborasi tidak closed/berhasil/lunas otomatis | BR-ACCEPTANCE-014, BR-ACCEPTANCE-010 |
| AC-ACCEPTANCE-024 | Actor mencoba mengganti scope unit atau memakai approval versi lain ketika memutus | putusan dikomit | Basis/scope/required set divalidasi, aksi tak cocok ditolak/conflict tanpa menerima seluruh hasil | BR-ACCEPTANCE-009, BR-ACCEPTANCE-014 |


<a name="alur-feat-acceptance-005"></a>

## FEAT-ACCEPTANCE-005 — Perbaikan dan pengajuan ulang versi tertaut

Pelaksana mengirim versi perbaikan dan menunjukkan temuan yang ditangani. Pemeriksa dapat melihat versi sebelumnya saat menilai apakah perbaikan sudah memenuhi kriteria.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelaksana menangani permintaan perbaikan"] --> B["Tautkan revisi ke kiriman dan temuan awal"]
  B --> C{"Manifest versi baru memenuhi syarat?"}
  C -->|Ya| D["Buka siklus pemeriksaan versi baru"]
  C -->|Tidak| E["Kembalikan kekurangan pada pengirim"]
```


Tujuan: Menghubungkan perbaikan dan pengajuan ulang dengan temuan serta versi serahan yang dapat ditelusuri.
Sumber: BP-06 §6.3/08/09/12/13; BR-ACCEPTANCE-005, BR-ACCEPTANCE-011, BR-ACCEPTANCE-012, BR-ACCEPTANCE-013; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 003/004, Workspace003/004/005; Agreement perubahan; DEC-024/027/028.
Aktor/akses/prasyarat: Primary/owner perbaikan sesuai tanggung jawab, submitter sah untuk versi baru, reviewer/decision-maker sesuai rencana baru. Support hanya bantuan kasus. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Putusan rework → daftar gap/kriteria/owner → tautkan task perbaikan → hasil v2/d2 → bandingkan diff → nyatakan temuan diuji ulang/reuse berdasar policy → Submit ulang → cycle baru. Tab v1 tetap histori.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| prior_submission_cycle_decision, rework_items_owner | Wajib saat rework/resubmit | Gap/kriteria/primary/followup jelas, clarification beda mutu gagal | Pihak rework relevan |
| new_result_submission_manifest, baseline_criteria_revision, diff | Wajib versi baru sah | v2 tertaut v1, bukti d1 tidak ditimpa d2; basis baru perlu dampak sah | Pemirsa per resource |
| retest_scope, reused_finding_refs, reuse_policy_basis | Wajib cakupan pemeriksaan ulang; reuse bila diizinkan | Tidak mewarisi accepted/pass lama tanpa dasar applicability/izin/basis | Reviewer/pemberi putusan sah |
| resubmit_conditions, clarification_followups, commercial_change_ref | Syarat/owner sesuai putusan; change bila relevan | Tidak mengarang kuota revisi/gratis/biaya/tenggat baru, terms ke Agreement | Pihak terkait sesuai izin |

Alur normal/input-output: Primary menindaklanjuti gap melalui Workspace, submitter mengajukan v2 dengan diff/manifest/basis. Sistem menautkan satu cycle baru, menyatakan scope retest/reuse dan mengembalikan ke001–004 untuk review/putusan sah.
Alur alternatif: Informasi administratif dapat dijawab sebagai klarifikasi berjejak tanpa otomatis menghitung rework mutu. Rejected hanya dapat lanjut/resubmit menurut policy, bukan dianggap selalu terminal atau selalu gratis.
Alur gagal/pemulihan: Minimum/syarat resubmit/otoritas belum ada menahan aksi terkait. Reuse pass/accepted tidak sah ditolak. Perubahan scope/criteria/biaya/jadwal memerlukan Agreement, source version/hak dicek ulang. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Rework-required → work-in-progress di Workspace → new-version/submitted → new review cycle. v1/decision lama tetap historis; retry satu submission bukan cycle baru.
Efek/notifikasi/audit/integrasi: Audit prior/new refs/diff/retest/reuse/source/pengusul; notifikasi review ulang minimum. Tidak overwrite putusan, reset jam diam-diam, memberi accepted v2, pembayaran atau publikasi otomatis. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-028 syarat/terminalitas/kuota/reuse findings/clock; DEC-027 manifest; DEC-023 perubahan komitmen.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-025 | v1 diputus rework dengan gap/owner dan submitter sah selesai memperbaiki | v2/d2 diajukan ulang dengan diff | Cycle/manifest/temuan asal tertaut, v1/d1/putusan historis tetap dan v2 belum accepted otomatis | BR-ACCEPTANCE-011, BR-ACCEPTANCE-012, BR-ACCEPTANCE-005 |
| AC-ACCEPTANCE-026 | Pengusul mencoba mewariskan pass/accepted v1 ke v2 tanpa basis reuse | review v2 disiapkan | Temuan tidak diwariskan; retest/reuse membutuhkan scope/policy/izin/basis yang sah | BR-ACCEPTANCE-012 |
| AC-ACCEPTANCE-027 | Satu kekurangan administratif menunggu jawaban, tanpa temuan mutu gagal | klarifikasi dijawab | Jejak jawaban/gap diperbarui tanpa auto-menghitung rework mutu/rejection | BR-ACCEPTANCE-011, BR-ACCEPTANCE-013 |
| AC-ACCEPTANCE-028 | Rejection sudah tercatat tetapi policy resubmit/terminalitas belum dipilih | pengajuan ulang diminta | POLICY_REQUIRED menahan aksi terkait tanpa membuat revisi gratis/tak terbatas atau kontrak batal | BR-ACCEPTANCE-012, BR-ACCEPTANCE-011 |
| AC-ACCEPTANCE-029 | s2 sudah tercatat lalu request sama timeout diulang | ID sumber/aksi direkonsiliasi | Satu cycle/ref s2 tetap, retry bukan versi/rework/proyek berhasil baru | BR-ACCEPTANCE-005, BR-ACCEPTANCE-012 |
| AC-ACCEPTANCE-030 | Perbaikan mengubah scope/criteria/biaya/jadwal komitmen | apply resubmit dengan basis baru diminta | Tautkan usul/keputusan dampak Agreement; tanpa memaksakan biaya nol atau mengganti basis lama diam-diam | BR-ACCEPTANCE-011, BR-ACCEPTANCE-012 |


<a name="alur-feat-acceptance-006"></a>

## FEAT-ACCEPTANCE-006 — Batas respons, reminder dan penarikan proses

Jika batas respons terlewati, periksa aturan yang berlaku dan catat pengingat atau tindak lanjut. Status hasil tetap mengikuti putusan dan bukti yang sah.

**Alur fitur**

```mermaid
flowchart TD
  A["Waktu respons pemeriksaan ditinjau"] --> B["Cocokkan kalender dan aturan tindak lanjut"]
  B --> C{"Tenggat yang disepakati sudah tercapai?"}
  C -->|Ya| D["Catat pengingat atau eskalasi yang berlaku"]
  C -->|Tidak| E["Pertahankan pemeriksaan berjalan"]
```


Tujuan: Mencatat jadwal review, pengingat dan penarikan proses tanpa persetujuan otomatis atau penghapusan bukti.
Sumber: BP-06 §6.4/08/09/12; BR-ACCEPTANCE-015, BR-ACCEPTANCE-016; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 001/004; Agreement jadwal/terms; DEC-009/023/028.
Aktor/akses/prasyarat: Koordinator/owner followup sesuai mandat untuk jadwal/pengingat; pengusul withdrawal dan pengambil putusan sesuai policy/scope. Sistem tidak memutus bisnis dari timer. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Case → Jadwal respons → isi sumber/zona/clock → pantau pending/umur → catat/kirim pengingat sesuai kanal/policy → Request withdrawal/cancel-review → kaji dampak/otoritas → putus status proses. Detail tetap menampilkan decision yang sudah terjadi.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| review_schedule, response_boundary_T, zone, source_policy | Wajib bila batas respons dinyatakan | T dari ketentuan disepakati, kalender/clock/pause eksplisit bukan angka rekaan | Pihak review berizin |
| reminder_escalation_ref, owner, recipients, delivery | Sesuai tindakan pengingat; delivery sistem | Hak/kanal/policy sah, sent/read bukan response decision | Recipient efektif berhak |
| withdrawal_request_id, submission_cycle_scope, reason_actor_time | Wajib withdrawal | Request tertaut versi dan actor sah, bukan langsung effective | Pengusul/pihak terdampak sah |
| withdrawal_decision_authority, base_revision, impact_followups | Wajib saat keputusan efektif | Sumber keputusan/race dan dampak terms/hasil dicek; bukti/putusan lama tetap | Pihak putusan berizin |

Alur normal/input-output: Simpan jadwal bersumber, tampilkan umur/pending dan pengingat berizin. Withdrawal diminta dengan reason/version, diperiksa hak/policy/dampaknya lalu diputus proses secara berjejak; status mutu tetap sumber putusannya.
Alur alternatif: Tanpa batas respons disepakati tampil unknown, bukan terlambat faktual. Pengingat P1 dapat dibantu manual; otomasi/kalender/escalation lebih luas mengikuti kesiapan. Sesudah putusan, pembatalan efek membutuhkan008 sesuai policy, bukan hapus pengajuan.
Alur gagal/pemulihan: Policy clock/withdrawal/notice belum dipilih menahan tindakan terkait. Lewat T tidak autoaccept. Race decide/withdraw/retry memeriksa sumber/base revision; hasil unknown direkonsiliasi tanpa menimpa keputusan sah. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Review pending/overdue sesuai policy tetap berbeda mutu; withdrawal requested → under-review → effective-withdrawn/cancelled-cycle atau declined/needs-action. Requested belum effective.
Efek/notifikasi/audit/integrasi: Audit jadwal/source/pengingat/withdrawal decision/impact/time. Notifikasi minimum, retry delivery tidak mengulang putusan; tanpa refund/cancel kontrak/erase sejarah atau hak hukum yang dibuat. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-028 deadline/clock/pause/withdrawal sebelum-sesudah keputusan/race/exception; DEC-009 kanal.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-031 | Batas T/zona/source disepakati dan penerima belum memutus | waktu sebelum/tepat/sesudah T ditinjau sesuai fixture | Pending/overdue dan owner tampil sesuai policy, tanpa angka SLA atau accepted dari timer | BR-ACCEPTANCE-015 |
| AC-ACCEPTANCE-032 | Penerima diam, pesan sent/read atau pengingat sudah dikirim | waktu respons terlewati | Tidak ada putusan accepted otomatis, escalation hanya sesuai otoritas/policy sah | BR-ACCEPTANCE-015 |
| AC-ACCEPTANCE-033 | Klarifikasi sedang blocked dan policy pause clock belum ditetapkan | umur/jadwal dihitung | Unknown/gap aturan pause jelas, tidak reset/pause jam diam-diam atau klaim SLA terpenuhi | BR-ACCEPTANCE-015 |
| AC-ACCEPTANCE-034 | Pengusul sah meminta menarik submission s1 yang masih direview | request withdrawal disimpan | Status requested/reason/version/owner tercatat, mutu/bukti belum dibatalkan atau dihapus | BR-ACCEPTANCE-016 |
| AC-ACCEPTANCE-035 | Policy/otoritas withdrawal sesudah putusan belum ada | actor mencoba menarik serahan yang sudah diputus | Aksi bergantung ditahan, bukti/putusan sah tetap; koreksi lewat kasus berwenang | BR-ACCEPTANCE-016 |
| AC-ACCEPTANCE-036 | Putusan mutu dan withdrawal bersaing pada base revision sama | commit direkonsiliasi dengan urutan sumber | Satu efek sah sesuai policy, konflik/unknown jelas; request tak overwrite/hapus keputusan sudah terjadi | BR-ACCEPTANCE-016 |


<a name="alur-feat-acceptance-007"></a>

## FEAT-ACCEPTANCE-007 — Perubahan basis, peserta dan dampak penggunaan hasil

Jika pihak pemeriksa atau dasar kesepakatan berubah di tengah pemeriksaan, periksa mandat dan kriteria yang berlaku untuk kiriman itu sebelum melanjutkan.

**Alur fitur**

```mermaid
flowchart TD
  A["Acuan atau peserta berubah saat review"] --> B["Nilai dampak pada unit, versi dan mandat"]
  B --> C{"Dasar untuk melanjutkan pemeriksaan jelas?"}
  C -->|Ya| D["Lanjutkan pada dasar yang tercatat"]
  C -->|Tidak| E["Tahan aksi terdampak dan minta putusan"]
```


Tujuan: Menerapkan perubahan basis/peserta secara terbatas dan menunjukkan dampak pemakaian hasil kepada pihak berikut.
Sumber: BP-04/08/09/11/12; BR-ACCEPTANCE-017, BR-ACCEPTANCE-018, BR-ACCEPTANCE-020; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: Agreement007–009, Join006–010, Identity; Workspace004/007/008; DEC-020/023/027/028/029.
Aktor/akses/prasyarat: Koordinator/owner impact bermandat, decision-maker/penyedia sesuai scope; perubahan komitmen diputus Agreement, partisipasi/hak dari Join/Identity. Reader hanya dampak berizin. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Perubahan sumber → bandingkan source effective dengan applied review basis → kaji cycle/putusan/owner/evidence/input terdampak → tugaskan gap → rujuk keputusan dampak → apply scope sah → pantau downstream. Ganti wakil ditampilkan berbeda party baru.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| change_source_revision, effective_at, target_cycle_scope, applied_revision | Wajib perubahan yang dipakai | Source authority/urutan jelas; projection pending bukan basis mutakhir | Pihak impact sah |
| basis_diff, affected_findings_decisions, impact_decision_ref | Wajib sesuai dampak | c2/b2 hanya diterapkan scope/waktu sah, v1/c1 histori tetap | Reviewer/pihak terkait berizin |
| actor_party_participation_authority_changes, handoff_owner | Wajib transisi terkait; gap owner bila tertunda | Wakil baru berbeda party baru, mandat/grant/gate baru mandiri | Pemilik transisi sah |
| downstream_usage_refs, receipt_conditions, followup_status | Sesuai penggunaan hasil/dependensi | Accepted mutu bukan receipt/semua successor ready, izin tujuan mandiri | Pihak downstream berhak |

Alur normal/input-output: Baca perubahan sumber, identifikasi scope/hasil/cycle terdampak dan keputusan migrasi. Terapkan hanya basis yang sah, tampilkan effective/applied terpisah. Perubahan peserta mengecek otoritas baru dan mengelola gap/handoff; status hasil dikirim aman ke pemilik penggunaan input.
Alur alternatif: Paket tidak terdampak tetap basis lama. Putusan sah sebelum mandat berakhir tetap historis; dugaan salah prosedur lewat008. Satu hasil accepted tidak menyatakan semua input/izin/kondisi downstream siap.
Alur gagal/pemulihan: Belum ada keputusan dampak atau projection stale menahan aksi yang butuh basis baru. Revoke efektif menolak segera meski handoff tertunda; sumber tak terbukti tidak dipakai memperpanjang hak. Callback lama tidak overwrite basis/status terbaru. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Change observed → impact-review/application-pending → applied per scope atau needs-action; authority revoked langsung dari sumber. Downstream followup berbeda mutu/receipt.
Efek/notifikasi/audit/integrasi: Audit source/basis/impact/authority/effective-recorded time; notifikasi rujukan impact minimum. Tidak menilai ulang histori, memindah grant/ownership, auto-shift jadwal atau auto-refund. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-023/027/028 perubahan criteria pada cycle/putusan lama, DEC-020 pengganti, DEC-029 kondisi pemakaian hasil/koreksi.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-037 | Agreement c2/b2 efektif tetapi cycle v1 terikat c1/b1 dan dampak belum diputus | reviewer meminta basis terbaru | Aksi bergantung ditahan/impact-review, tidak menilai ulang v1 atau mengklaim applied otomatis | BR-ACCEPTANCE-017 |
| AC-ACCEPTANCE-038 | Keputusan dampak sah hanya memigrasikan unit B/cycle tertentu ke b2 | apply perubahan dilakukan | Hanya scope disetujui berganti basis, C dan putusan historis tetap sumber lama sesuai keputusan | BR-ACCEPTANCE-017 |
| AC-ACCEPTANCE-039 | Mandat/grant B dicabut pada T sementara handoff pengganti belum siap | B memutus saat t≥T dari tab lama | Aksi terkait ditolak langsung, gap ber-owner tanpa menunggu handoff; keputusan sah sebelum T tetap historis | BR-ACCEPTANCE-018 |
| AC-ACCEPTANCE-040 | Wakil B diganti dan C pihak pengganti pada scope lain | rencana pemeriksaan diperbarui | Dua transisi dibedakan, actor/party baru perlu otoritas/grant/gate sendiri tanpa atribusi/hak warisan | BR-ACCEPTANCE-018 |
| AC-ACCEPTANCE-041 | Input B diberi receipt accepted oleh C tetapi belum ada putusan mutu final, atau B accepted namun kondisi C kurang | status penggunaan input ditinjau | Receipt/mutu/kondisi/grant dipisah, tidak autoaccept hasil atau membuat semua successor ready | BR-ACCEPTANCE-020 |
| AC-ACCEPTANCE-042 | Status hasil berubah/koreksi sah berdampak pemakaian C, source callback lama masih tertunda | impact diperbarui | Rujukan status/versi/dampak dan owner followup C tampil sesuai izin, tanpa auto-shift/refund atau overwrite oleh sumber lama | BR-ACCEPTANCE-020, BR-ACCEPTANCE-017 |


<a name="alur-feat-acceptance-008"></a>

## FEAT-ACCEPTANCE-008 — Koreksi putusan, keberatan dan rekonsiliasi

Saat putusan dipersoalkan, tautkan keberatan, bukti, pihak berwenang dan keputusan koreksi. Pembaca harus dapat menelusuri putusan semula dan apa yang kemudian berubah.

**Alur fitur**

```mermaid
flowchart TD
  A["Pihak mengajukan keberatan"] --> B["Penelaah menelusuri putusan dan bukti asal"]
  B --> C{"Koreksi disahkan pihak berwenang?"}
  C -->|Ya| D["Catat revisi tertaut dan dampaknya"]
  C -->|Tidak| E["Catat status keberatan dan putusan berlaku"]
```


Tujuan: Menangani keberatan/koreksi putusan secara berjejak dengan otoritas dan dampak yang jelas.
Sumber: BP-02/08/12; BR-ACCEPTANCE-019, BR-ACCEPTANCE-026; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 004/007/009, Agreement untuk dampak komitmen, Identity; DEC-010/023/028/029.
Aktor/akses/prasyarat: Pemohon kasus sesuai scope/hak; reviewer kasus dan otoritas koreksi menurut policy. Support hanya pencatatan/reconciliation, bukan arbitrator atau pengganti putusan party. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Putusan → Ajukan keberatan/koreksi → pilih fakta/prosedur/source → isi alasan/bukti/scope → assign reviewer berwenang → tinjau dampak/suspensi bila sah → putus koreksi/decline → rekonsiliasi source dan tindak lanjut. Histori putusan asal selalu tertaut.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| case_id, original_decision_revision, requested_scope_type | Wajib kasus | Rujukan decision sah dan scope pemohon, bukan edit accepted langsung | Pihak kasus berizin |
| requester_actor_party, reason, evidence_versions, authority_policy | Wajib request; policy untuk putusan kasus | Bukti berizin dan alasan eksplisit; request belum membatalkan keputusan | Reviewer/pihak kasus sah |
| reviewer_authority, disposition, correction_revision, effective_recorded_time | Wajib putusan kasus sesuai policy | Koreksi/superseding record tertaut, actor/time asal tak ditimpa | Pihak keputusan terkait |
| effect_suspension_basis, impacted_usage_metric_refs, followup_owner | Sesuai efek/dampak; owner bila belum tuntas | Suspensi/correction butuh dasar sah; tidak auto-refund/ubah seluruh histori | Pihak terdampak berhak |

Alur normal/input-output: Simpan request tertaut ke putusan asal, tetapkan reviewer/otoritas sah, kaji evidence dan dampak. Putusan kasus mencatat koreksi/supersession atau penolakan beralasan; source revision baru dan gap dampak diteruskan per scope.
Alur alternatif: Koreksi fakta/prosedur dibedakan keberatan substansi dan banding Trust. Permintaan suspensi hanya berlaku setelah dasar/policy/otoritas sah; accepted lama tidak ditarik oleh request saja. Histori terjaga, hak baca tetap aktual.
Alur gagal/pemulihan: Policy/otoritas/sumber versi tidak ada menahan tindakan bergantung. Concurrent koreksi/putusan atau retry unknown direkonsiliasi; tanpa overwrite, putusan ganda, hapus audit atau arbitrase/legalitas fiktif. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Request open → reviewing → correction-recorded/declined/needs-action. Original decision status/dampak berubah hanya melalui putusan sah, tidak karena request atau delivery.
Efek/notifikasi/audit/integrasi: Audit original/correction/source/authority/scope/result/reason/time konsisten; notifikasi pihak berhak dan followup downstream/metric ke009/010. Tanpa otomatis refund/punitive score/close atau memindah hak hasil. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-028 siapa mengoreksi/menangguhkan/reopen, jalur keberatan dan race; DEC-029 koreksi eligibility/pemakaian input. Tidak menetapkan hak hukum pihak.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-043 | Pengusul sah keberatan atas rejection/accepted sebelumnya | request kasus dicatat | Alasan/bukti/putusan asal/reviewer tertaut, accepted/rejected belum dibatalkan hanya karena request | BR-ACCEPTANCE-019 |
| AC-ACCEPTANCE-044 | Policy/otoritas suspensi efek atau reopen belum dipilih | pemohon meminta accepted langsung ditarik | Gate ditahan, tidak mengedit putusan historis atau memberi arbitrase/refund otomatis | BR-ACCEPTANCE-019 |
| AC-ACCEPTANCE-045 | Otoritas koreksi sah memutus kesalahan prosedur atas unit tertentu | koreksi direkam | Correction/superseding record terikat original/scope/source/time, actor/waktu/putusan lama tidak dihapus | BR-ACCEPTANCE-019, BR-ACCEPTANCE-026 |
| AC-ACCEPTANCE-046 | Dua koreksi memakai base revision sama atau respons simpan unknown | commit/retry diproses | Konflik/rekonsiliasi satu ID/efek sah, bukan overwrite atau dua putusan koreksi aktif tak jelas | BR-ACCEPTANCE-026, BR-ACCEPTANCE-019 |
| AC-ACCEPTANCE-047 | Callback accepted lama datang setelah correction revision baru | projection/status dimuat | Sumber/urutan direkonsiliasi; callback lama tidak mengembalikan status usang sebagai terbaru | BR-ACCEPTANCE-019, BR-ACCEPTANCE-026 |
| AC-ACCEPTANCE-048 | Support atau reviewer kasus hanya punya read grant tanpa mandat putus koreksi | actor mencoba mengganti accepted/rejected | Aksi ditolak di sistem; kasus/penugasan tidak menjadi mandat bisnis atau izin seluruh bukti | BR-ACCEPTANCE-019 |


<a name="alur-feat-acceptance-009"></a>

## FEAT-ACCEPTANCE-009 — Kelengkapan hasil, penutupan dan keberhasilan kolaborasi

Sebelum menutup pekerjaan, cocokkan seluruh unit wajib dengan keputusan hasil masing-masing. Satu paket yang diterima dapat menjadi kemajuan tanpa menuntaskan satu kolaborasi.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator memeriksa kelengkapan hasil"] --> B["Cocokkan unit wajib dan putusan sah"]
  B --> C{"Seluruh lingkup selesai dan terkonfirmasi?"}
  C -->|Ya| D["Teruskan bukti untuk evaluasi keberhasilan"]
  C -->|Tidak| E["Tampilkan unit terbuka dan tindak lanjut"]
```


Tujuan: Menyediakan ringkasan hasil untuk close dan eligibility keberhasilan tanpa mencampur input, dana, arsip dan mutu.
Sumber: BP-06 §6.3/6.4/08/09/13/14/16/17; BR-ACCEPTANCE-014, BR-ACCEPTANCE-020, BR-ACCEPTANCE-021, BR-ACCEPTANCE-022, BR-ACCEPTANCE-023; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: 004/007/008; Agreement009/010; Workspace004/010; Commercial/Orchestration/Insights planned; DEC-022/023/028/029.
Aktor/akses/prasyarat: Pemilik ringkasan/koordinator sesuai scope, pemilik close bisnis menurut Agreement, analis source berizin. Mutasi hasil hanya004/008, dana/hak milik sumber masing-masing. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Ringkasan scope → lihat per-unit accepted/pending/rework/rejected/cancelled → sisa/kewajiban/input/handoff/dana/source cutoff → checklist/reason/owner → kirim kesiapan close ke authority bisnis → lihat eligibility BP-16 terpisah. Cycle close dan arsip ditampilkan berbeda.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| collaboration_scope_snapshot, unit_result_decision_refs, cutoff | Wajib ringkasan | Scope/basis/cutoff sumber jelas, partial/unknown tidak jadi accepted semua | Pihak scope berizin |
| open_obligations, rework_pending, usage_receipt_refs, followup_owners | Wajib sisa/gap sesuai source | Receipt input/close cycle/arsip bukan mutu final, owner gap tetap | Pihak tindak lanjut berhak |
| closure_policy_reason_authority_ref, payment_terms_status_refs, rights_refs | Close/sumber dimensi terkait; unknown eksplisit | Close milik proses sah, dana/ownership/publikasi tidak disimpulkan accepted | Pemirsa per sumber |
| eligibility_definition_version, participant_composition, unique_collaboration_ref, correction_ref | Wajib bila eligibility dinilai | BP-16 selesai/dikonfirmasi dan lintas pihak, tahap/versi/resubmit tak menambah hitungan | Insights/pihak berizin |

Alur normal/input-output: Gabungkan rujukan status hasil/putusan/cutoff dan kewajiban bersumber, tampilkan completeness/gap per unit untuk close bisnis. Kirim summary berizin, bukan memutasi accepted agar close lolos. Nilai eligibility BP-16 satu kolaborasi dari scope yang memang selesai/dikonfirmasi.
Alur alternatif: Partial/milestone menjadi indikator tahap tanpa sukses penuh. Close dengan kewajiban terbuka/cancelled hanya sesuai policy dan kategori jelas. Pemicu komersial merujuk terms, source settlement tetap terpisah.
Alur gagal/pemulihan: Scope/definisi/putusannya belum dapat dibuktikan → unknown/needs-action, bukan sukses. Data privat/parsial tidak disamarkan seluruh kolaborasi. Koreksi outcome/eligibility mengikuti case/source revision, tanpa rewrite hitungan historis diam-diam. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Summary incomplete/ready-for-close-review bersumber, close bisnis berbeda cycle-closed/archived. Eligibility pending/eligible/ineligible/needs-reconciliation konseptual; bukan status pembayaran atau API counter final.
Efek/notifikasi/audit/integrasi: Audit snapshot/source/cutoff/checklist/authority/eligibility/correction refs. Notifikasi owner gap minimum. Tidak auto-close/settle/refund/pindah ownership, membuka semua successor atau membuat sukses baru per stage. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-029 scope/checklist/otoritas/obligation/eligibility/cutoff/correction count, DEC-023 close/reopen dan DEC-022 terms/dana/hak hasil.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-049 | B diterima parsial sementara C/D/rework masih terbuka | summary close ditinjau | Status/sisa/source/owner masing-masing tampil; tidak mengubah sisa accepted atau mengklaim proyek selesai | BR-ACCEPTANCE-014, BR-ACCEPTANCE-022 |
| AC-ACCEPTANCE-050 | Satu hasil accepted tetapi receipt/kondisi input atau hak successor belum siap | handoff penggunaan ditampilkan | Readiness successor dan mutu berbeda, gap/owner ditugaskan tanpa auto-ready/shift jadwal | BR-ACCEPTANCE-020 |
| AC-ACCEPTANCE-051 | Mutu accepted sah tetapi dana unknown/pending dan hasil memuat data privat | ringkasan pembayaran/publikasi diminta | Accepted tetap mutu saja, tanpa settle/refund/ownership/izin publikasi otomatis | BR-ACCEPTANCE-021 |
| AC-ACCEPTANCE-052 | Policy membolehkan closed-cancelled atau close dengan kewajiban terbuka | summary diserahkan ke proses close bisnis | Reason/hasil/rework/kewajiban/dana terpisah; cycle-closed/arsip/closed-cancelled tidak dihitung sukses | BR-ACCEPTANCE-022, BR-ACCEPTANCE-023 |
| AC-ACCEPTANCE-053 | A+B atau A+D memenuhi komposisi lintas pihak, semua scope disepakati selesai dan dikonfirmasi sah | eligibility dinilai dengan beberapa tahap/versi/resubmit | Satu referensi kolaborasi eligible ke Insights, tanpa hitungan tambahan per versi/tahap atau mensyaratkan paid universal | BR-ACCEPTANCE-023 |
| AC-ACCEPTANCE-054 | Hanya satu organisasi tanpa profesional independen atau masih ada hasil scope pending/rework | eligibility sukses diminta | Belum eligible sesuai BP-16, partial/close administratif tidak menutupi gap; sumber/cutoff jelas | BR-ACCEPTANCE-023, BR-ACCEPTANCE-014 |


<a name="alur-feat-acceptance-010"></a>

## FEAT-ACCEPTANCE-010 — Histori/ekspor, konfirmasi pengalaman, bantuan dan metrik

Jika penyedia ingin memakai hasil sebagai bukti pengalaman, periksa lingkup kontribusi dan hak penggunaan. Ringkasan yang dibagikan hanya memuat bagian yang diizinkan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon meminta ringkasan pengalaman"] --> B["Pilih hasil, versi dan tujuan penggunaan"]
  B --> C{"Izin mencakup pemirsa saat penyerahan?"}
  C -->|Ya| D["Bagikan bukti minimum berizin"]
  C -->|Tidak| E["Tahan bagian yang haknya belum ada"]
```


Tujuan: Menyediakan histori/ekspor, rujukan pengalaman, bantuan kasus dan metrik yang aman serta bersumber.
Sumber: BP-07/10/12/14/16/18/19/20; BR-ACCEPTANCE-023, BR-ACCEPTANCE-024, BR-ACCEPTANCE-025, BR-ACCEPTANCE-026, BR-ACCEPTANCE-027, BR-ACCEPTANCE-028; BUS-ACCEPTANCE §5/10/11.
Fase: P1/MVP dasar usulan BP-13; kasus/manual dengan jejak/akses sejak awal BP-12, perluasan otomasi/integrasi bertahap BP-17. Conditional/waiver bukan default; AI/skor universal/pembayaran kompleks lanjutan.
Dependensi: Seluruh fitur; Identity, Workspace dokumen; Trust/Capability detail/Operations/Insights/access-data/quality planned; DEC-007/008/009/015/027–029.
Aktor/akses/prasyarat: Reader/exporter/recipient sesuai resource/tujuan/retensi; support hanya case ditugaskan; analis/Trust hanya sumber berizin untuk tujuan terkait. Riwayat aktif/payer bukan hak abadi. Kontrak ACC-01–ACC-08 berlaku seluruhnya pada fitur ini.
Pemicu/layar/aksi: Histori/filter decision/cycle/version → buka resource sah → ajukan ekspor dengan tujuan/recipient → cek hak saat serah. Konfirmasi pengalaman → pilih source/scope/izin → kirim rujukan. Case bantuan dan panel metrik tampilkan durasi berlabel/definisi/kohor/jendela/coverage.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| history_resource_version, purpose_recipient, retention_permission_refs | Wajib sesuai baca/ekspor | Hak source/current sampai serah/delivery; metadata/private notes tidak dibocorkan | Reader/recipient sah |
| experience_confirmation_source, context_party_scope, reuse_permission | Wajib sebelum handoff reuse | Confirmed result bukan publication/verified universal/score atau ownership | Trust/Capability/pemilik berhak |
| case_assignment_provenance, action_outcome, duration_value_basis, cost_source | Wajib bantuan berkasus; biaya hanya bila ada sumber | Actual/estimate/unknown terpisah, support bukan decision-maker tanpa mandat | Operator/reviewer case sah |
| metric_definition_unit_cohort_window_zone, cutoff_coverage, numerator_denominator, event_source_ids | Wajib laporan | Outcome/cycle/collaboration terpisah, pending/rework/rejected/cancelled/unknown jelas; retry tak dihitung ulang | Analis berizin source |

Alur normal/input-output: Baca histori/siapkan ekspor sesuai hak sumber/tujuan, cek ulang saat serah. Reuse mengirim hanya rujukan bukti/konfirmasi yang boleh dipakai. Operator mencatat bantuan nyata, laporan menghitung definisi/kohor/cutoff/coverage dari source berizin.
Alur alternatif: Versi historis tetap referensinya tetapi dapat restricted/unavailable karena hak/retensi; bukan diganti current. Cakupan parsial/estimasi bantuan dilabeli. Koreksi eligibility dilaporkan dengan source/cutoff/correction ref, bukan memalsukan kejadian lalu.
Alur gagal/pemulihan: Hak/retensi/policy hilang menahan ekspor/reuse terkait. Audit wajib gagal/unknown mutasi tidak mengaku sukses. Denominator nol undefined, source privat tak boleh menjadi sinyal graph/score tersembunyi atau source parsial dianggap semua jaringan. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti ACC-05 dengan pemeriksaan hak/basis ulang.
Status/transisi: Export requested/preparing/ready/delivered/blocked terpisah keputusan; case open/resolved hanya bantuan, reuse requested/allowed/pending sesuai izin sumber. Metric snapshot bukan putusan mutu baru.
Efek/notifikasi/audit/integrasi: Audit access/export/reuse/source/case/metric revision, notifikasi minimum. Tidak menghubungi pihak luar, mengarang wawancara/legal review/pilot, memberi skor universal atau pembayaran kompleks P1. Audit/histori/delivery mengikuti ACC-01–ACC-04/ACC-07.
Batas/keputusan OPEN: DEC-007/025 retensi/redaksi/ekspor, DEC-015/029 reuse/eligibility/metrik/bantuan, DEC-008/009 audit/kanal/retensi ID.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-055 | Reader B hanya berhak unit/sumber tertentu, recipient kehilangan izin sebelum serah | histori/ekspor luas atau delivery diminta | Hanya data berhak dengan coverage aman diproses; serah tak sah ditolak, snapshot bukan izin selamanya | BR-ACCEPTANCE-025 |
| AC-ACCEPTANCE-056 | Hasil diterima tetapi bukti klien/relasi privat tanpa izin reuse | Trust/portofolio/graph diminta | Konfirmasi mutu bukan publikasi/ownership/verified/score, handoff hanya sumber/tujuan berizin | BR-ACCEPTANCE-024, BR-ACCEPTANCE-025 |
| AC-ACCEPTANCE-057 | Mutasi putusan/audit wajib tidak konsisten atau respons source unknown | sukses hendak ditampilkan atau retry dilakukan | Save-unconfirmed/reconciliation satu efek sah, tanpa sukses palsu, duplikat atau log credential/isi privat bebas | BR-ACCEPTANCE-026 |
| AC-ACCEPTANCE-058 | Support hanya intake kasus A dan waktu bantuan estimasi bersumber, tanpa mandat mutu B | bantuan dicatat lalu accepted B diminta | Case/source/hasil/label estimasi tersimpan, putusan B ditolak tanpa mandat dan tanpa wawancara/legal review fiktif | BR-ACCEPTANCE-027 |
| AC-ACCEPTANCE-059 | Laporan punya pending/rework/rejected/cancelled/unknown, denominator nol dan retry source sama | metrik dihitung | Definisi/unit/kohor/jendela/cutoff/coverage/kategori jelas, rasio undefined dan duplikat tidak menambah hasil/sukses | BR-ACCEPTANCE-028, BR-ACCEPTANCE-023 |
| AC-ACCEPTANCE-060 | Source eligibility dikoreksi atau laporan hanya parsial/stale/privat tak boleh dianalisis | laporan keberhasilan diperbarui | Correction/source/cutoff, gap proyeksi dan coverage dinyatakan; data stale tidak diklaim mutakhir, tanpa rewrite kejadian lalu atau memakai privat sebagai sinyal tersembunyi | BR-ACCEPTANCE-023, BR-ACCEPTANCE-028, BR-ACCEPTANCE-025 |

## 4. Acceptance criteria bersama
AC berikut berlaku pada setiap fitur yang mempunyai aksi terkait, bukan fitur tambahan. Seluruhnya belum dieksekusi; fixture otoritas/source/policy/versi/hak wajib eksplisit.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-ACCEPTANCE-061 | Actor awalnya berhak tetapi mandat/grant dicabut efektif pada T, projection/handoff masih tertunda | actor memakai tab lama untuk baca/putusan/ekspor pada t≥T | Sumber hak efektif menolak aksi terkait segera tanpa cache/warisan hak; keputusan sah sebelum T tetap historis | BR-ACCEPTANCE-002, BR-ACCEPTANCE-018, BR-ACCEPTANCE-025 |
| AC-ACCEPTANCE-062 | Putusan/withdrawal/correction bersaing atau hasil simpan unknown, ID sama diulang dan callback usang tiba | rekonsiliasi/commit dilakukan | ID/payload sama satu efek, isi beda konflik; urutan source/base revision mencegah overwrite/putusan ganda; audit wajib gagal bukan sukses palsu | BR-ACCEPTANCE-026 |
| AC-ACCEPTANCE-063 | Policy unit/minimum/hierarchy/kuorum/waiver wajib belum ada atau sumber otoritas tak dapat diperiksa | intake/putusan terkait diminta | POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE dengan owner gap, tanpa default lulus/accept/kuorum atau mengambil attachment terbaru | BR-ACCEPTANCE-003, BR-ACCEPTANCE-006, BR-ACCEPTANCE-009, BR-ACCEPTANCE-010 |
| AC-ACCEPTANCE-064 | Task done, ack, receipt, rekomendasi atau arsip/close administratif ada tetapi putusan mutu/scope lengkap/dana/izin belum ada | status/turunan diperbarui | Tidak mewarisi accepted mutu, sukses kolaborasi, settlement/ownership/publikasi/verified; dimensi tetap sumber masing-masing | BR-ACCEPTANCE-010, BR-ACCEPTANCE-020, BR-ACCEPTANCE-021, BR-ACCEPTANCE-022, BR-ACCEPTANCE-023, BR-ACCEPTANCE-024 |
| AC-ACCEPTANCE-065 | Notifikasi/ekspor/rujukan dibuat sah lalu recipient atau izin tujuan berubah sebelum kirim/serah | retry delivery/serah diproses | Hak dicek ulang, hanya konten minimum aman; gagal pesan tak membatalkan putusan sah dan retry tak mengulang keputusan domain | BR-ACCEPTANCE-025, BR-ACCEPTANCE-026 |
| AC-ACCEPTANCE-066 | Bantuan berkasus punya waktu estimasi/unknown dan laporan source parsial/denominator nol/duplikat | ringkasan diterbitkan untuk pemirsa sah | Basis durasi/definisi/unit/kohor/jendela/cutoff/coverage dinyatakan, rasio undefined dan duplikat tak dihitung; tanpa fakta pelanggan/biaya/keberhasilan rekaan | BR-ACCEPTANCE-027, BR-ACCEPTANCE-028, BR-ACCEPTANCE-023 |

## 5. Matriks keputusan dan penegakan scope
Matriks U berikut untuk semua fitur; bukan policy kuorum/waiver yang telah dipilih pemilik.
| Kondisi sumber | Yang boleh dicatat/ditampilkan | Yang ditahan/tidak disimpulkan |
|---|---|---|
| Submission minimum lengkap dan hak submit sah | Intake acknowledged/case/cycle ref | Tidak quality accepted dari ack atau task done |
| Minimum/basis/hierarchy belum jelas | Draft intake/gap/owner yang aman | Ack/review/putusan yang membutuhkan minimum ditahan, tanpa fail mutu otomatis |
| Bukti dapat dinilai reviewer sah | Temuan criterion/version/source dan rekomendasi | Reviewer belum memberi putusan jika tidak punya mandat terpisah |
| Bukti wajib tak tersedia/tak berizin/file gate pending | Unknown/blocked/clarification dan owner | Bukan pass/fail dari ketiadaan akses, tanpa bypass child privat |
| Satu mandatory criterion fails/unknown | Status per kriteria dan syarat perbaikan/klarifikasi | Accepted terhalang kecuali exception benar disahkan; rata-rata tidak menutup gate |
| Sebagian required decisions lengkap | Individual decision recorded dan set pending | Bukan accepted seluruh pihak; koordinator tidak mengisi approval pihak diam |
| Required decisions saling berbeda/menolak | Rujukan keputusan masing-masing, gap/konflik menurut policy | Jangan memilih keputusan terakhir/terbanyak sebagai accepted tanpa dasar agregasi sah |
| Semua gate/putusan wajib sah pada unit/versi cocok | Accepted unit tersebut, rujukan keputusan | Bukan accepted seluruh proyek/dana/ownership atau input semua successor siap |
| Unit tahap sudah disepakati dapat diterima terpisah | Partial scope jelas dan sisa status/kewajiban terbuka | Jangan memecah unit saat gagal demi menyamarkan sisa atau count sukses penuh |
| Conditional/waiver diajukan tanpa dasar | Usul/needs-decision | Tidak membuat label diterima bersyarat sebagai bypass mandatory gate |
| Resubmit v2 setelah rework | Cycle/diff/retest/reuse yang punya dasar sah | Accepted/pass v1 tidak otomatis berlaku v2, bukti v1 tidak diganti current |
| Mandat reviewer berakhir/revoke efektif | Tolak aksi baru, kaji handoff/authority baru | Jangan menunggu projection/handoff atau menghapus putusan lawful sebelum revoke |
| Correction/withdrawal requested | Request/case/owner/jejak | Belum effective atau decision asal batal; suspensi butuh policy/putusan tersendiri |
| Correction sah atau baseline berubah | Source revision/impact/application status dan tindak lanjut | Callback lama tak overwrite, criteria c2 tidak retroaktif diam-diam pada v1 |
| Closed-cancelled/arsip/task done/receipt | Reason/status per dimensi dan sisa | Bukan North Star berhasil/paid/publikasi |

Putusan individual milik actor/party/authority tertentu berbeda dari status agregat unit. Policy required set/kuorum/agregasi yang belum ada menahan putusan terkait. Accepted positif pada AC019 mengasumsikan fixture secara eksplisit menetapkan seluruh keputusan wajib lengkap dan sesuai, bukan default semua orang/semua undangan.

## 6. Kontrak source, versi dan lintas modul
Semua nama payload/kejadian berikut U konseptual. API/broker/vendor/kanal/retensi ID dan transaksi semua modul tidak dianggap tersedia atau atomik.
| Pemilik sumber/penerima | Input/output dan fitur | Gate/failure/reconciliation |
|---|---|---|
| Identity → seluruh fitur | Actor/party/membership, mandat aksi/scope, grant resource, effective time/revision | Hak pada baca/commit/proses/delivery/serah; revoke segera, source unavailable menahan aksi terkait. Status admin/payer/reader bukan mandat. |
| Join ↔002/007 | Participant/peran/scope/wakil/exit/replace dan handoff | Ganti actor berbeda party baru; mandate/grant/gate penerus mandiri, ended bukan hapus hasil/kewajiban. |
| Agreement ↔001–005/007/009 | Unit/primary/penerima/criteria/metode/bukti/baseline efektif, change impact, terms/close policy | Criteria/komitmen bukan edit Acceptance; source effective vs applied berbeda. Scope/cycle historis tidak dimigrasi tanpa keputusan dampak sah. |
| Workspace004/005 →001/005 | Submission/source revision/outcome/result_version/manifest/document refs/submitter/target | Intake memeriksa ID/minimum/source/otoritas dan menghasilkan case/ack. Source unavailable → pending/gap, bukan accepted atau duplicate resubmit. |
| Acceptance → Workspace003/004/008/010 | Case/cycle/decision/result/submission/criteria/source_revision, status/reason aman dan waktu | Task board proyeksi read-only mutu, rework membuat pekerjaan/siklus tertaut. Ack/pesan bukan accepted, callback source lama tidak overwrite. |
| Workspace/Orchestration planned ↔007/009 | Input version/receipt/kondisi penggunaan/status mutu/dampak/followup owner | Receipt input berbeda final mutu; accepted satu hasil bukan seluruh successor ready; koreksi memunculkan impact bukan auto-shift. |
| Commercial/keuangan planned ↔009 | Referensi accepted scope/terms trigger, source settlement dan rights refs | Hanya rujukan; tidak auto-pay/refund/escrow/split atau menganggap transaksi proyek pendapatan platform. |
| Trust/Capability detail Trust planned ↔010 | Source confirmation/result_version/context/party/scope/permission | Penerimaan mutu bukan izin publikasi/verified universal/skor, dokumen klien tetap purpose-bound. |
| Insights planned ↔009/010 | Eligibility/correction refs BP-16 dan metric definition/unit/cohort/window/cutoff/coverage | Unique collaboration bukan unique decision/cycle; source parsial/privat tak menjadi data global, koreksi count berjejak. |
| Operations/access-data/integrations/quality planned | Case/provenance/safe audit/source order/ack/policy refs | Bantuan berkasus, keputusan perlu mandat; duplicate/stale/unknown direkonsiliasi, tanpa klaim SLA/broker/kanal tertentu. |

### 6.1 Payload minimum dan identitas
Usulan envelope aman: source_id/source_revision/source_order, logical_action/event_id, collaboration/package/outcome refs, result_version/submission/manifest/cycle/decision refs, baseline/criteria refs, actor-party bila pemirsa berhak, scope, stage/status/reason yang boleh dibagi, effective_at/recorded_at dan reference keputusan/otoritas. Jangan kirim seluruh isi dokumen, private notes, terms komersial atau credential sebagai event bebas.
- Handoff Workspace→Acceptance: s1/v1/manifest m1/d1/c1/b1 harus cocok resource/party/scope. Case ack mengembalikan source submission dan reference proses, bukan final mutu.
- Output Acceptance: consumer membedakan decision record, agregat unit dan kasus koreksi/withdrawal. Label accepted membawa scope/result/submission/source version, bukan boolean umum tanpa konteks.
- Duplikat ID/payload sama mengembalikan hasil sama; ID sama isi berbeda → conflict. Source ordering tak terbukti → tahan overwrite dan rekonsiliasi, bukan last-arrival-wins.
- Jika source v2 efektif tetapi projection applied v1, tampilkan source/applied/gap-owner terpisah. Aksi yang membutuhkan v2 ditahan; scope yang tidak berubah hanya dapat lanjut jika basis/hak tetap dapat dibuktikan.
- Hak reader/recipient diperiksa pada resource dan tujuan saat penggunaan; ack/projection belum siap tidak memperpanjang hak yang sudah dicabut.

### 6.2 Jejak versi, otoritas dan koreksi
Manifest tetap adalah identitas bukti yang diajukan, bukan janji akses/retensi selamanya. Jika d1 restricted atau tidak tersedia, tampil gap aman tanpa menggantinya d2. Accepted v1 adalah fakta putusan yang punya sumber/otoritas/waktu; v2 resubmit atau mandat reviewer kemudian berakhir tidak otomatis menghapusnya.
Dugaan kesalahan prosedur/fakta dicatat melalui kasus008; hanya putusan koreksi sah dapat menghasilkan correction/supersession/efek sesuai policy. Permintaan suspensi, close administratif atau komplain tidak sendiri menarik accepted. Perubahan criteria/komitmen kembali Agreement; koreksi mutu tidak diam-diam mengubah biaya/jadwal semua pihak atau settlement.

## 7. Matriks visibilitas
| Informasi/aksi | Pemirsa/tindakan minimum | Batas |
|---|---|---|
| Daftar case/unit/manifest | Reader scope dan tujuan sah | Metadata/nama file/party/source privat tidak bocor melalui search/count/detail |
| Criteria/metode/basis | Reviewer/authority yang berhak sumber terkait | Hak review bukan approve perubahan terms/biaya |
| Bukti/output/preview | Resource/version/purpose permission | Shared case tidak membuka child privat; file gate mandatory tetap |
| Findings/limitation/private notes | Reviewer/decision scope, ringkasan aman ke pihak yang perlu | Catatan internal tak otomatis seluruh peserta/pesaing |
| Putusan dan rework | Pemberi putusan/pengusul/pihak terdampak sesuai izin | Read bukan edit/decide; scope satu hasil bukan semua hasil |
| Kasus withdrawal/koreksi | Pemohon/reviewer/authority kasus sesuai scope | Request bukan keputusan, support tidak auto-authority |
| Ringkasan close/keuangan/rights | Izin source masing-masing | Accepted tidak membuka terms komersial privat/ownership pihak lain |
| Histori/ekspor/delivery/Trust | Hak efektif resource/tujuan/retensi sampai serah | Snapshot/paid/pernah active bukan publikasi atau izin abadi |
| Bantuan/analitik | Case/source/tujuan yang ditugaskan | Unknown/coverage jelas, data privat bukan score/graph tersembunyi |

## 8. Operasi, metrik dan fixture
Definisi berikut U untuk fitur009/010/BR023/028. Setiap laporan memuat definition_version, unit, kohor, jendela/zona, source cutoff/coverage, exclusions, pembilang/penyebut serta kategori pending/unknown/rework/rejected/withdrawn/cancelled.
| Ukuran | Definisi/sumber | Kategori/gap wajib |
|---|---|---|
| Kelengkapan intake | Submission memenuhi minimum disahkan / submission kohor dinilai, sumber001 | Policy belum ada unknown; kekurangan intake bukan quality fail |
| Waktu review | Waktu keputusan wajib lengkap dikurangi titik awal sah yang definisinya dipilih, sumber001–004/006 | Pending umur/owner, blocked/clarification/pause sesuai policy; jangan reset jam karena resubmit tanpa label |
| Siklus perbaikan | Cycle/resubmit per outcome/kohor dari005 dan reason criteria | Retry bukan cycle baru; clarification administratif terpisah rework mutu |
| Accepted hasil | Unit accepted / unit kohor matang menurut definition/window, sumber004/009 | Pending/rework/rejected/cancelled/withdrawn terlihat, bukan menghapus yang buruk dari denominator diam-diam |
| Respons | Respons actor sah pada kewajiban matang / kewajiban matang kohor dari006 | Sent/read bukan putusan/respons berwenang, tanpa SLA default |
| Kelengkapan close | Scope dengan sumber hasil/obligation checklist lengkap / scope ditinjau, sumber009 | Kesiapan review close berbeda closed/accepted penuh/paid |
| Koreksi/keberatan | Case requested/pending/decided per decision/result/scope/kohor dari008 | Request bukan accepted ditarik atau bukti kesalahan pihak otomatis |
| Keberhasilan BP-16 | Unique collaboration dengan komposisi lintas pihak, scope selesai dan hasil dikonfirmasi, source009 | Minimal dua organisasi atau satu+profesional independen, tahap/versi/resubmit bukan proyek sukses baru |
| Beban bantuan | Waktu actual/estimate/unknown per case-scope-actor dari010; biaya jika source sah ada | Basis/estimasi dilabeli, tanpa rate/SLA/penghematan rekaan |

Denominator nol → rasio tidak terdefinisi. Unit outcome/cycle/task/kolaborasi tidak dicampur. Proyek panjang boleh milestone indikator tanpa count sukses penuh berulang. Koreksi eligibility menyertakan correction/source/cutoff dan penjelasan periode terdampak sesuai policy; tidak memalsukan kejadian historis. Laporan akses parsial menyebut coverage, bukan seluruh jaringan.

### 8.1 Bantuan manual
Operasi menata intake/checklist/plan/gap/source reconciliation sesuai case/penugasan, tidak menerima/menolak/approve pihak tanpa mandat. Catatan minimum case/assignee/actor-party/scope/provenance/reason/action/result/gap/durasi actual-estimate-unknown dan basis biaya jika nyata. Masalah aplikasi ke support, sengketa mutu/terms ke pihak/jalur eskalasi disepakati; tanpa arbitrase, wawancara atau legal review fiktif.
Sistem memeriksa format/referensi/versi/hak/policy yang disahkan, menampilkan gap/jejak dan menyampaikan rujukan aman. Penilaian substansi/konsensus/kebijakan yang belum ada tidak dihasilkan dari jumlah klik atau AI. Tidak menghubungi pihak luar dalam sesi dokumentasi ini; tidak ada riset eksternal yang diperlukan untuk fakta/keputusan desain di sini.

### 8.2 Fixture sebelum pengujian
- Definisikan actor/party/mandat/resource grants per tindakan, required decisions/kuorum/conflict/applicability serta minimum/basis source. Pilihan fixture bukan approval policy produksi.
- Gunakan s1/s2, v1/v2, m1/m2, d1/d2, c1/c2, b1/b2; satu primary dan authority hasil jelas, reviewer/read-only/support terpisah.
- Siapkan sumber unavailable, izin child privat, revocation pada T, event duplicate/stale/unknown dan race decide/withdraw/correct. Tepat batas T mengikuti policy fixture eksplisit, bukan angka TTL/SLA.
- Siapkan scope parsial versus seluruh kolaborasi, hasil pending/rework, source dana/ownership terpisah dan composition A+B/A+D versus hanya A untuk eligibility.
- Policy kuorum/waiver/retensi/clock/file-gate/resubmit/close yang belum ada diuji POLICY_REQUIRED; jangan menganggap safe/unlimited/accepted.
AC di sini belum executable/test suite dan belum dieksekusi. Fixture adalah kebutuhan pengujian masa depan; aplikasi/pilot/validasi pelanggan belum tersedia.

## 9. Pemetaan24 SC bisnis ke AC nyata
SC pada BUS§10 adalah skenario peninjauan bisnis, bukan AC baru/hasil tes. Nomor kanan berarti AC-ACCEPTANCE-NNN dalam dokumen ini.
| SC-ACCEPTANCE | AC-ACCEPTANCE terkait |
|---|---|
| 001 | 001 |
| 002 | 003, 006 |
| 003 | 008, 009, 012, 061 |
| 004 | 002, 005, 016 |
| 005 | 010, 014 |
| 006 | 015, 021 |
| 007 | 007, 020, 009 |
| 008 | 022, 027 |
| 009 | 025, 026, 029 |
| 010 | 017, 033 |
| 011 | 023, 049 |
| 012 | 031, 032, 034, 020 |
| 013 | 035, 036, 062 |
| 014 | 006, 018, 037, 038 |
| 015 | 039, 040, 061 |
| 016 | 043, 044 |
| 017 | 045, 047, 042 |
| 018 | 041, 050, 064 |
| 019 | 051 |
| 020 | 052, 049, 054 |
| 021 | 053, 054, 059, 060 |
| 022 | 055, 056, 065 |
| 023 | 058, 008 |
| 024 | 059, 060, 057, 066 |

## 10. Keputusan, blocker dan kelanjutan
| Keputusan | Pemilik fungsi / yang diperlukan | Rekomendasi U / dampak |
|---|---|---|
| DEC-027/006/021/024/025 | Produk/bisnis, pemilik/koordinator, penyedia/primary/pemberi penerimaan/pemilik informasi: unit/cycle/manifest/minimum/basis/metode/applicability/reviewer/authority/kuorum/conflict/izin bukti | Scope/versi/mandat eksplisit, unknown bukti bukan pass/fail; ack bukan mutu. Finalisasi001–004/007 bergantung policy. |
| DEC-028/010/020/023/026 | Pihak penerima/penyedia dan produk/koordinator: accepted/rework/rejected/clarification, partial/conditional/waiver, resubmit/reuse, clock/withdrawal/correction/keberatan/efek/reopen | P1 unit jelas tanpa silent default; review set/mandatory gate utuh, koreksi tertaut bukan rewrite histori. Finalisasi003–008 tertahan pada keputusan terkait. |
| DEC-029/007/015/022/023/026 | Pemilik/pihak terdampak, produk/Insights/Trust, informasi/keuangan/operasi: completeness close/kewajiban/input usage/dana/eligibility/correction/izin reuse/metric cohort/bantuan | Status sumber per dimensi, hitung unik BP-16, accepted bukan paid/publikasi. Finalisasi007/009/010 bergantung policy dan modul pemilik. |
| DEC-008/009 | Produk/teknologi/pemilik source: audit/ordering/retensi ID/kanal/ukuran/ketahanan/pemulihan | Failure/unknown/reconcile konseptual, tidak memilih vendor/API/SLA; semua modul tidak diasumsikan atomik. |

Semua DEC-001–029 tetap OPEN, belum ada approval pemilik baru. Spesifikasi10 fitur/66 AC cukup substantif untuk tinjauan, bukan aplikasi/keamanan/hukum/pasar tervalidasi. [Traceability](../00-governance/traceability.md) menghubungkan seluruh28 BR ke FEAT/AC langsung dan24 SC ke AC nyata. Blueprint utama tidak diubah.
Berikut sesi15 BUS-ORCHESTRATION: dependensi lintas pihak, dampak keterlambatan, peringatan dan batas otomasi/SLA sesuai fase; konsumsi status/version/receipt/decision sah, tanpa menyamakan input ready dengan accepted hasil atau mengubah komitmen otomatis. Pendalaman Acceptance37 serta rekonsiliasi43–45 tetap diperlukan setelah modul terkait tersedia; keseluruhan kriteria plan belum terpenuhi.

## Pendalaman37 —17 November2026
[Review Acceptance](../00-governance/reviews/37-acceptance.md) memetakan66 AC dengan varian spesifik,18 fixture dan5 gap kebijakan.28 BR/66 AC baseline tetap;belum actual application tests/approval.

Penjelas U:pinned manifest d1/c1/b1 bukan permission abadi atau alasan mengganti d1 dengan current d2. Reviewer,primary,pemberi putusan,case owner danreader berbeda authority. Temuan criterion bukan final accepted;mandatory unknown/fails tidak diluluskan average tinggi,waiver/conditional/N-A/quorum/self-review membutuhkan policy yang sah.

Clarification administratif berbeda rework mutu. Resubmit v2/cycle baru menaut v1 dandiff,tanpa mewarisi pass atau menimpa putusan lama. Withdrawal/correction requested bukan effective;putusan/correction bersaing memakai source/base version danlogical action. Source correction tertaut original,tidak menghapus actor/time/history atau otomatis refund/reopen semua hasil.

Partial B accepted bukan scope C/D lengkap. Receipt input bukan mutu final/successor ready. Close/arsip/closed-cancelled bukan BP16 sukses,settlement,ownership atau izin publikasi. De-scope atau perubahan baseline membutuhkan source Agreement/approval/eligibility basis,bukan operasi metrik untuk menghilangkan sisa kewajiban. BP16 unique collaboration lintas pihak,scope selesai danconfirmed sah,tidak percycle/versi/milestone ataumensyaratkan paid universal.

DEC027/028/029 terkait tetap OPEN. Revoke/current rights berlaku saat read/commit/worker/serah meski projection/handoff tertunda. Unknown source/audit reconcile dahulu,delivery retry tidak mengulang putusan. Review37 draf selesai setelah save/verify,next38 Orchestration.
