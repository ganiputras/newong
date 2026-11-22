# SPEC-WORKSPACE — Tugas, hasil, dokumen dan koordinasi pelaksanaan

Mulai dari [contoh alur bisnis](../01-business/06-workspace.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-WORKSPACE |
| Status | review-ready sebagai draf spesifikasi sesi12; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 11 November 2026 |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6; terutama BP-06 §6.3/6.4, BP-07–09/11–13 |
| Aturan sumber | [BUS-WORKSPACE](../01-business/06-workspace.md) §5/10/11,26 BR/20 SC, blob e1b7a796db36b6642de7c5cb3a9a189c4ec58c2d |
| Snapshot main | fe905565821595d7ba0f2de71532b5373d96663b |
| Fondasi | [Identity](01-identity.md) C-01–08; [Join](04-join.md) §5; [Agreement](05-agreement.md) §5 dan fitur002–004/006–010 |
| Cakupan |10 fitur substantif,60 AC khusus+6 bersama=66; semua26 BR mempunyai AC langsung |
| Fase | P1/MVP dasar usulan; dependensi/persetujuan sederhana; P2/integrasi/orkestrasi lanjutan bertahap BP-13/17. AI/skor universal/pembayaran kompleks lanjutan |
| Dependensi planned | Acceptance, Orchestration, Trust, Commercial, Operations/Insights; domain-model/access-data/integrations-events/quality-operations dan delivery |
| Pertanyaan OPEN | [DEC-006/007/008/009/010/019–026](../00-governance/decisions.md), terutama gate pelaksanaan/submission, hak data/templat dan jadwal/progres/arsip |

## 1. Cara membaca, sumber dan batas
**B** adalah arah blueprint/ketentuan sumber yang ditandai pada BUS; **U** adalah usulan turunan; **A** adalah ilustrasi. Seluruh nama layar, field/status/kode alasan, unit workspace/task/manifest, gate/policy fixture dan formula metrik di sini U. Tidak ada keputusan pemilik baru, harga, angka SLA/TTL, metode tanda tangan, legalitas, vendor/kanal/antivirus atau uji pelanggan yang dibuat. Diam bukan persetujuan.

Actor manusia, party, membership, mandat, partisipasi dan grant resource berbeda. Workspace mengatur pelaksanaan; Agreement pemilik komitmen/criteria, Join pemilik partisipasi, Identity sumber hak, Acceptance pemilik keputusan mutu hasil. Preparation/active, task done-work, submission acknowledged, receipt input, hasil accepted, close bisnis, arsip dan pembayaran mempunyai sumber/status terpisah. Hak penggunaan/ownership juga tidak berasal dari paid/active.

Review-ready berarti isi cukup substantif untuk ditinjau, bukan implementasi produksi atau seluruh proyek memenuhi plan. Semua AC bersifat spesifikasi dan BELUM DIEKSEKUSI. Policy fixture harus dinyatakan eksplisit sebelum pengujian; policy wajib belum dipilih menahan tindakan yang bergantung. A/B/C/D adalah ilustrasi BP-11, bukan perusahaan/klien yang diwawancarai.

## 2. Kontrak W-01–W-08 untuk SETIAP fitur
| ID | Perilaku bersama wajib |
|---|---|
| W-01 | BR003/004/021: periksa actor/party/konteks, membership bila representasi, mandat tindakan/scope, partisipasi dan izin resource/tujuan efektif pada baca/cari/preview/commit/proses/serah ekspor/delivery. Hak parent/assignment/membership/admin/payer/Join active bukan grant child. Revoke efektif langsung, tidak menunggu event/handoff. Sumber hak tidak terbukti menahan aksi terkait. |
| W-02 | BR024: mutation membawa object/base/source_revision dan logical_action_id; cek ulang versi/hak saat commit. ID sama payload sama satu hasil sah, isi beda konflik. Mutasi penting/audit konsisten, audit wajib gagal tidak diakui sukses. Timeout unknown → SAVE_UNCONFIRMED, rekonsiliasi source/ID sebelum retry. Callback usang tak overwrite baru; tanpa klaim semua modul atomik. |
| W-03 | Audit aman actor/party/resource/scope/versi, sumber mandat/izin/keputusan, effective_at/recorded_at, result/reason. Atribusi historis tetap meski wakil berganti. Tidak menaruh token/kredensial/isi dokumen privat bebas di log/feed. Retensi/ukuran/umur ID DEC-007/008/025 belum dipilih. |
| W-04 | Delivery pending/sent/failed terpisah, isi hanya ringkasan minimum/rujukan aman dan recipient dicek saat kirim. Sent/read receipt bukan persetujuan/mutu accepted/pemenuhan respons. Retry pesan tidak mengulang mutasi domain; gagal pesan tidak membatalkan keputusan sah. Kanal DEC-009 OPEN. |
| W-05 | Semua layar membedakan empty sah+aksi yang boleh, loading/belum tahu, success ID/revisi tersimpan, validation-error per field, access-denied tanpa bocoran, conflict, dependency-unavailable dan save-unconfirmed. Source unavailable bukan empty/0/ready. Konflik → muat basis berizin/tinjau diff/rekonsiliasi, bukan overwrite. Input lokal hanya dipertahankan sejauh hak tetap sah. |
| W-06 | Waktu dari sumber sistem, zona dan urutan sumber jelas; client tidak mengisi actor/waktu/status otoritatif bebas. Batas T simbolik mengikuti fixture eksplisit sebelum/tepat/sesudah, bukan angka policy. Minimum/kuorum/gate/calendar/response/batas field/retensi belum disahkan → POLICY_REQUIRED pada aksi terkait; source tak tersedia → DEPENDENCY_UNAVAILABLE. |
| W-07 | Baseline/criteria/output/dokumen/manifest terikat scope/versi. Bukti serahan lama tidak diganti current; revisi/koreksi/rework tertaut. Histori bukan hak baca abadi; jika izin/retensi menghalangi versi, tampil unavailable/restricted aman, jangan mengganti dengan versi lain. Reuse templat hanya struktur berizin tanpa private data/approval/grant/done/payment warisan. |
| W-08 | Hanya objek milik fitur yang dimutasi. Effective Agreement boleh mendahului Join/Workspace active; readiness global terpisah access-readiness. Source effective berbeda projection applied; aksi perlu basis baru ditahan jika stale. Work done/ack/receipt/arsip tidak auto-accept/close bisnis/settle/ownership/publikasi/score. Perubahan komitmen melalui Agreement dan otoritas sah. |

Kode konseptual: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, SAVE_UNCONFIRMED. Bukan kontrak API/HTTP final. Batas teks/ukuran file/presisi/retensi/kuota/retry belum dianggap tak terbatas; akan dirinci quality-operations dan keputusan pemilik. Tidak memilih framework/database/endpoint agar tidak mendahului keputusan implementasi.

## 3. Inventaris fitur
| ID | Cakupan | AC khusus | Fase |
|---|---|---|---|
| FEAT-WORKSPACE-001 | Konteks ruang kerja, persiapan dan akses | AC-WORKSPACE-001–006 | P1 dasar usulan |
| FEAT-WORKSPACE-002 | Paket, rincian tugas dan penugasan | AC-WORKSPACE-007–012 | P1 dasar usulan |
| FEAT-WORKSPACE-003 | Pelaksanaan, hambatan dan klaim selesai | AC-WORKSPACE-013–018 | P1 dasar usulan |
| FEAT-WORKSPACE-004 | Versi hasil, pengajuan pemeriksaan dan handoff input | AC-WORKSPACE-019–024 | P1 dasar usulan |
| FEAT-WORKSPACE-005 | Dokumen, versi dan pembagian resource | AC-WORKSPACE-025–030 | P1 dasar usulan |
| FEAT-WORKSPACE-006 | Diskusi, rujukan keputusan dan aktivitas | AC-WORKSPACE-031–036 | P1 dasar usulan |
| FEAT-WORKSPACE-007 | Jadwal, milestone dan dependensi sederhana | AC-WORKSPACE-037–042 | P1 dasar usulan |
| FEAT-WORKSPACE-008 | Perubahan baseline dan transisi peserta | AC-WORKSPACE-043–048 | P1 dasar usulan |
| FEAT-WORKSPACE-009 | Templat alur, SOP dan indikator | AC-WORKSPACE-049–054 | P1 dasar usulan |
| FEAT-WORKSPACE-010 | Arsip, histori/ekspor, audit, bantuan dan metrik | AC-WORKSPACE-055–060 | P1 dasar usulan |


<a name="alur-feat-workspace-001"></a>

## FEAT-WORKSPACE-001 — Konteks ruang kerja, persiapan dan akses

Koordinator dapat menyiapkan ruang kerja saat prasyarat pelaksanaan masih ditunggu. Tampilkan syarat yang kurang pada tindakan yang memerlukannya, misalnya akses ke dokumen peserta.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menyiapkan ruang kerja"] --> B["Cek partisipasi, lingkup efektif dan izin"]
  B --> C{"Prasyarat aksi kerja terpenuhi?"}
  C -->|Ya| D["Buka aksi yang diizinkan"]
  C -->|Tidak| E["Tampilkan ruang persiapan dan syarat tertunda"]
```


Tujuan: Menyusun ruang kerja dengan konteks party/scope dan gate pelaksanaan yang dapat ditelusuri.
Sumber: BP-04/06 §6.3/07/08/12/13; BR-WORKSPACE-001, BR-WORKSPACE-002, BR-WORKSPACE-003; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: Identity C-01–08, Join004/006–010, Agreement004/007; DEC-019/021/024.
Aktor/akses/prasyarat: Koordinator/penyusun bermandat pada kolaborasi, pemilik aktivasi sesuai policy, reader sesuai grant resource. Admin/membership bukan mandat mewakili mitra. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Daftar ruang → pilih konteks party/kolaborasi → Buat preparation → tautkan paket/baseline → periksa readiness/gap → lakukan aksi yang diizinkan. Panel menampilkan kesiapan kolaborasi, scope eksekusi dan akses secara terpisah.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| workspace_id, collaboration_project_ref | ID sistem wajib; unit proyek sesuai policy | Rujukan scope sah/stabil; retry bukan ruang baru | Pemirsa ruang berhak |
| owner_party, coordinator_party, package_scope | Wajib untuk pengajuan sesuai minimum | Party berbeda actor, tidak menggabungkan seluruh proyek organisasi | Pihak scope relevan |
| baseline_revision, participation_refs, gate_policy | Wajib untuk eksekusi terkait | Sumber efektif/required parties jelas, unknown menahan gate | Ringkasan berizin tanpa terms privat |
| phase, readiness, access_status, gap_owners | Keluaran sumber; owner gap bila menunggu | Preparation bukan active/grant-ready; cutoff/sumber diperlihatkan | Koordinator/pihak relevan |

Alur normal/input-output: Sistem memeriksa konteks/hak, menyimpan preparation beserta ID/revisi dan gap. Aktivasi/eksekusi terkait memeriksa baseline, Join, owner/penerima/criteria dan hak saat commit.
Alur alternatif: Persiapan dapat dilakukan sebelum peserta wajib active dalam batas policy. Mitra dikenal boleh tanpa pencarian, tetap merujuk Join/Agreement sah; baseline tidak menunggu ruang active.
Alur gagal/pemulihan: Wrong tenant/party ditolak tanpa metadata bocor. Policy gate/unit belum ada → tahan aksi terkait; source unavailable bukan empty/active. Konflik atau hasil create unknown direkonsiliasi melalui ID aksi. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Belum ada → preparation → execution-ready/active hanya sesuai otoritas/gate; readiness pending/unknown berbeda access-readiness.
Efek/notifikasi/audit/integrasi: Audit create/gate/source/otoritas. Notifikasi minimum ke pihak berhak; output konteks ke tugas/hasil, tanpa memberi grant atau mengaktifkan semua task. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-024 unit ruang/proyek, tindakan sebelum active dan minimum eksekusi; DEC-021 required parties.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-001 | A boleh menyiapkan ruang sementara D wajib belum active | A membuat preparation lalu meminta eksekusi | Ruang berscope tersimpan dan gap D menahan eksekusi terkait, tanpa loop Agreement menunggu Workspace active | BR-WORKSPACE-001, BR-WORKSPACE-002 |
| AC-WORKSPACE-002 | Baseline effective dan Join active tetapi grant berkas B belum ada | reader membuka readiness dan berkas B | Kesiapan akses tetap pending dan berkas ditolak; active tidak memberi grant | BR-WORKSPACE-002, BR-WORKSPACE-003 |
| AC-WORKSPACE-003 | Create sudah tersimpan tetapi respons hilang | ID aksi/payload sama diulang setelah rekonsiliasi | Satu ruang/ID yang sama dikembalikan, bukan duplikat | BR-WORKSPACE-001 |
| AC-WORKSPACE-004 | Admin A tidak berhak proyek B | tautan ruang B dibuka langsung | Akses ditolak termasuk metadata privat, tidak hanya menyembunyikan tombol | BR-WORKSPACE-003 |
| AC-WORKSPACE-005 | Minimum required parties atau sumber gate belum dapat dibuktikan | aktivasi diminta | POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE dan owner gap tampil, bukan ready palsu | BR-WORKSPACE-002 |
| AC-WORKSPACE-006 | Actor multi-organisasi berkonteks A mengirim rujukan kolaborasi B | create/read diproses | Hak konteks B diperiksa dan ditolak bila tak sah; mandat A tidak dipinjam | BR-WORKSPACE-001, BR-WORKSPACE-003 |


<a name="alur-feat-workspace-002"></a>

## FEAT-WORKSPACE-002 — Paket, rincian tugas dan penugasan

Uraikan paket menjadi tugas dengan penanggung jawab yang jelas. Jika rincian tugas mengubah biaya atau hasil yang dijanjikan, ajukan perubahan melalui Agreement.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menguraikan paket menjadi tugas"] --> B["Cocokkan rincian dengan komitmen efektif"]
  B --> C{"Rincian mengubah lingkup atau biaya?"}
  C -->|Ya| D["Ajukan revisi melalui Agreement"]
  C -->|Tidak| E["Catat tugas dan penanggung jawab"]
```


Tujuan: Memecah komitmen menjadi task/subtask dengan owner operasional dan basis hasil yang jelas.
Sumber: BP-06 §6.3/08/09/13; BR-WORKSPACE-004, BR-WORKSPACE-005, BR-WORKSPACE-006, BR-WORKSPACE-007; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 001, Agreement002/004/007, Join/Identity; DEC-006/024/026.
Aktor/akses/prasyarat: Penyusun tugas/koordinator sesuai mandat scope, assignee sesuai partisipasi dan hak tindakan. Reader tidak otomatis boleh assign atau mengambil alih primary hasil. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Paket/hasil → Tambah task/subtask/checklist → pilih internal/komitmen → kaitkan hasil/baseline/criteria → isi owner/pelaksana → simpan → lihat gap assignment. Ganti owner menampilkan dampak dan kebutuhan keputusan.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| task_id, type, title, purpose | ID/jenis/tujuan wajib sesuai minimum | Internal berbeda deliverable pelanggan, judul aman | Reader task berhak |
| package_outcome, baseline_criteria_revision | Wajib task komitmen; internal menyebut tujuan/owner | Basis efektif scope benar; subtask tidak menggandakan hasil | Pelaksana/reviewer relevan |
| parent_ref, checklist, included_excluded | Parent opsional; rincian sesuai scope | Tidak self-parent/siklus; perubahan komitmen bukan edit rincian biasa | Scope task berizin |
| task_owner, assignees, consulted, assignment_basis | Satu owner operasional sebelum eksekusi | Primary/penerima hasil tetap sumber Agreement; assignment tidak memberi grant | Pihak assignment relevan |

Alur normal/input-output: Pilih hasil/basis berizin, susun rincian dan satu owner, validasi jenis/hierarki/otoritas, simpan draft/ready sesuai gate. Output berupa task ber-ID dengan rujukan outcome, bukan kontrak baru.
Alur alternatif: Task koordinasi internal boleh tanpa deliverable eksternal bila jenis/tujuan/owner eksplisit. Banyak pelaksana boleh, primary hasil tidak berubah. Perubahan komitmen kembali Agreement melalui008.
Alur gagal/pemulihan: Owner/partisipasi/mandat tak terbukti menahan aksi bergantung. Hierarki invalid dan baseline tak cocok ditolak; tidak menambah hak agar assignment seolah valid. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Task draft → ready setelah minimum/basis/assignment/input sah; konfirmasi assignment mengikuti policy, bukan acceptance Join baru otomatis.
Efek/notifikasi/audit/integrasi: Audit rincian/jenis/owner/source; notifikasi assignment minimum ke penerima sah. Tidak mengalihkan komitmen party, grant atau reservasi kapasitas global. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-024 minimum task/konfirmasi assignment/batas edit operasional, DEC-026 hierarki/progres.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-007 | Hasil B baseline v1 dipecah menjadi beberapa task | owner dan rincian disimpan | Task menautkan hasil/criteria v1, owner task eksplisit dan primary hasil tetap satu tanpa hasil pelanggan ganda | BR-WORKSPACE-005, BR-WORKSPACE-006, BR-WORKSPACE-007 |
| AC-WORKSPACE-008 | Task administratif A bukan deliverable klien | A mengisi jenis internal, tujuan dan owner | Task internal disimpan terpisah dan tidak dihitung hasil pelanggan | BR-WORKSPACE-005 |
| AC-WORKSPACE-009 | Actor B hanya reader tanpa otoritas atau partisipasi yang diperlukan | assignment/ambil task diminta | Aksi bergantung ditahan, tanpa grant atau komitmen otomatis | BR-WORKSPACE-004, BR-WORKSPACE-007 |
| AC-WORKSPACE-010 | Task menjadi parent dirinya atau membentuk siklus | rincian disimpan | Validasi menolak hierarki invalid tanpa merusak basis sah | BR-WORKSPACE-006 |
| AC-WORKSPACE-011 | Editor mengubah criteria/biaya/scope komitmen lewat task | simpan rincian biasa diminta | Usul Agreement diperlukan, baseline efektif tidak ditimpa | BR-WORKSPACE-005, BR-WORKSPACE-006 |
| AC-WORKSPACE-012 | Owner task B diganti ke actor C | perubahan assignment ditinjau | Gate/hak C dan dampak party diperiksa, bukan transfer kontrak/primary/atribusi historis | BR-WORKSPACE-004, BR-WORKSPACE-007 |


<a name="alur-feat-workspace-003"></a>

## FEAT-WORKSPACE-003 — Pelaksanaan, hambatan dan klaim selesai

Pelaksana mencatat kemajuan, hambatan dan klaim selesai. Sesudah tugas ditandai selesai, pemeriksa masih perlu menilai hasil yang diserahkan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelaksana memperbarui pekerjaan"] --> B["Periksa hasil tugas dan hambatan"]
  B --> C{"Pekerjaan memenuhi syarat selesai tugas?"}
  C -->|Ya| D["Catat klaim selesai untuk tugas"]
  C -->|Tidak| E["Catat hambatan dan tindak lanjut"]
```


Tujuan: Mencatat kerja, hambatan dan klaim selesai dengan bukti tanpa mengubah mutu hasil atau dana.
Sumber: BP-06 §6.3/6.4/08/11/13; BR-WORKSPACE-008, BR-WORKSPACE-009, BR-WORKSPACE-010; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 002/004/007, sumber hasil Acceptance planned; DEC-024/026.
Aktor/akses/prasyarat: Owner/pelaksana sah pada task/scope; koordinator menindaklanjuti hambatan sesuai mandat. Koreksi/reopen/cancel hanya otoritas policy. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Board task → detail → Start/update → catat block/input/owner followup → lampirkan ringkasan/bukti → Done-work → koreksi/reopen beralasan bila diizinkan. Label hasil pemeriksaan read-only dari sumber.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| task_revision, work_status, actor_time | Revisi/status/actor-time sistem wajib | Transisi sesuai gate/policy; status kerja bukan mutu | Reader task berhak |
| progress_note, output_refs, done_checklist | Minimum done sesuai policy | Bukti berizin dan basis cocok; checklist belum dipilih bukan lengkap | Pelaksana/primary/reviewer sah |
| block_reason, input_ref, followup_owner, block_state | Wajib saat block dinyatakan | Scope/versi input, reason dan owner jelas; unknown berbeda unblocked | Pihak tindak lanjut relevan |
| correction_reason, prior_action, actual_time_source | Alasan wajib koreksi; waktu aktual opsional bersumber | Histori tidak ditimpa; estimasi dilabeli, tanpa rate/waktu buatan | Pemirsa task sah |

Alur normal/input-output: Pelaksana memperbarui status/bukti dan flag block atas basis sah. Done setelah minimum lengkap mencatat actor/waktu/revisi; hasil/dana tetap sumber masing-masing. Koreksi sesuai policy memberi jejak/siklus tertaut.
Alur alternatif: Blocked terpisah dari in-progress; mengatasi block tidak auto-done. Waktu yang belum diketahui unknown, bukan nol. Rework sah dirujuk sumber pemeriksaan, bukan editor bebas menghapus putusan lama.
Alur gagal/pemulihan: Done tanpa bukti/otoritas ditolak atau ditahan. Reopen/cancel tanpa policy menahan aksi terkait. Konflik versi/unknown save direkonsiliasi; jangan menimpa status atau hasil accepted. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Ready → in-progress → done-work; corrected/reopened sesuai policy berjejak. Block flag dan cancelled pelaksanaan berbeda cancel kontrak.
Efek/notifikasi/audit/integrasi: Audit transisi/evidence/block/source; notifikasi tindak lanjut aman. Metrik done-work ke010; tidak auto-submit, accept hasil atau settle dana. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-024 minimum start/done/submit; DEC-026 koreksi/reopen/cancel/progres/blocked.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-013 | Pelaksana sah melengkapi checklist/bukti done | done-work dikomit | Status kerja dengan actor/waktu/bukti tersimpan; mutu hasil dan dana tidak diubah | BR-WORKSPACE-008, BR-WORKSPACE-010 |
| AC-WORKSPACE-014 | C menunggu input B yang belum siap | C menyatakan blocked | Reason/input/owner followup tercatat, tanpa auto-shift tenggat atau menghapus tanggung jawab | BR-WORKSPACE-009 |
| AC-WORKSPACE-015 | Bukti atau minimum done wajib belum ada | done diminta | Gate ditahan dengan gap spesifik, tidak mengaku kerja selesai | BR-WORKSPACE-008, BR-WORKSPACE-010 |
| AC-WORKSPACE-016 | Done keliru atau rework sah perlu dilanjutkan dan fixture mengizinkan koreksi | otoritas melakukan koreksi beralasan | Jejak/siklus tertaut dibentuk; actor/waktu/putusan mutu lama tidak ditimpa | BR-WORKSPACE-008, BR-WORKSPACE-010 |
| AC-WORKSPACE-017 | Sumber input tidak tersedia dan kemajuan masih loading | board ditampilkan | Unknown/loading berbeda unblocked/0%/done, dengan sumber gap | BR-WORKSPACE-009 |
| AC-WORKSPACE-018 | Task cancelled atau assignee kehilangan hak, policy restart belum ada | actor mencoba start/done/reopen | Aksi ditolak/ditahan, bukan auto-resume atau kontrak batal/lunas | BR-WORKSPACE-008, BR-WORKSPACE-010 |


<a name="alur-feat-workspace-004"></a>

## FEAT-WORKSPACE-004 — Versi hasil, pengajuan pemeriksaan dan handoff input

Saat menyerahkan hasil, ikat daftar berkas, versi hasil dan kriteria pada satu kiriman. Tanda terima kiriman membantu pemeriksa menemukan bahan yang persis sama.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengirim menyiapkan kiriman"] --> B["Ikat berkas, kriteria dan versi paket"]
  B --> C{"Manifest lengkap dan pengirim berizin?"}
  C -->|Ya| D["Simpan kiriman untuk pemeriksaan"]
  C -->|Tidak| E["Tahan kiriman dan tunjukkan kekurangan"]
```


Tujuan: Mengajukan versi hasil ke Acceptance dan menyerahkan input dengan receipt yang terpisah dari penerimaan mutu.
Sumber: BP-06 §6.3/6.4/08/09/11/13; BR-WORKSPACE-011, BR-WORKSPACE-012; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 002/003/005, Agreement002/004; Acceptance/Orchestration planned; DEC-020/024/026.
Aktor/akses/prasyarat: Primary/pengusul bermandat submit pada scope, pemberi penerimaan dari sumber Agreement/Acceptance. Recipient input hanya receipt sesuai kewenangannya. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Hasil → Siapkan serahan → pilih output/document version/baseline/criteria/penerima → tinjau manifest tetap → Submit → pantau ack dan status pemeriksaan sumber. Panel input → serahkan versi → recipient accept/reject/needs-action beserta reason.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| outcome_id, result_version, submission_id, manifest_revision | Wajib sistem per serahan | Versi/manifest tetap setelah diajukan; revisi baru tertaut | Pengusul/pemeriksa berhak |
| baseline_criteria_ref, document_versions, evidence_refs | Wajib sesuai minimum | Sumber scope/versi/izin cocok; current link tidak mengganti bukti | Per resource/tujuan |
| submitter_actor_party, primary_ref, acceptor_ref, source_ack | Aktor/target sah wajib; ack hanya sumber | Ack bukan accepted kualitas; penerima terikat scope | Pihak hasil sah |
| input_version, usage_conditions, receipt_recipient_result_reason | Wajib untuk handoff yang dinyatakan | Receipt input/purpose/version berbeda final acceptance; grant mandiri | Pihak input berizin |

Alur normal/input-output: Pengusul mengunci rujukan manifest dan submit satu aksi. Sumber Acceptance dihubungkan lewat ack/revision, keputusan mutu hanya ditampilkan dari sumber sah. Handoff input mencatat receipt dan kondisi penggunaan tersendiri.
Alur alternatif: Output/rework baru membuat versi/siklus tertaut tanpa mengubah v1. Input dapat dipakai sesuai kondisi meski keputusan mutu final belum ada, tetapi tidak dilabeli final accepted.
Alur gagal/pemulihan: Target/criteria/bukti/izin kurang menahan submit. Source Acceptance belum siap/unavailable → pending/needs-action/owner. Timeout periksa ID aksi/sumber sebelum retry, bukan serahan atau accepted ganda. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Draft manifest → submitted/pending-ack → acknowledged atau failed/unknown/needs-action; mutu sumber terpisah. Input receipt requested → accepted/rejected/needs-action.
Efek/notifikasi/audit/integrasi: Audit manifest/otoritas/source/ack/receipt. Notifikasi berizin; retry pesan tidak mengulang submission/keputusan. Tanpa pembayaran/ownership/publication otomatis. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-024 minimum manifest/submit/receipt; Acceptance sesi13/14 kontrak final; DEC-026 kondisi input. Tidak mengklaim API sudah tersedia.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-019 | Pengusul sah punya hasil v1, output d1, criteria c1/baseline b1 dan penerima sah | submit dilakukan | ID/manifest versi tetap tersimpan sebagai pending/ack terpisah, bukan hasil accepted | BR-WORKSPACE-011 |
| AC-WORKSPACE-020 | Target penerima/criteria/bukti wajib hilang atau dokumen tidak boleh dibagi | submit diminta | Gate ditahan dengan gap aman tanpa meloloskan output kosong/data privat | BR-WORKSPACE-011 |
| AC-WORKSPACE-021 | C memberi receipt accepted input B tetapi pelanggan belum memutus mutu | receipt dicatat | Hanya kesiapan pemakaian input berubah; hasil final/dana/izin publikasi tetap sumber lain | BR-WORKSPACE-011, BR-WORKSPACE-012 |
| AC-WORKSPACE-022 | Submission v1 sudah diajukan lalu output v2/d2 dibuat | reviewer membuka v1 | Manifest d1/c1 tetap, v2 tertaut; bukan memakai current d2 sebagai bukti v1 | BR-WORKSPACE-011 |
| AC-WORKSPACE-023 | Ack timeout atau sumber Acceptance tak tersedia | status direkonsiliasi | Pending/unknown dan owner gap tampil tanpa duplikasi pengajuan/accepted | BR-WORKSPACE-011 |
| AC-WORKSPACE-024 | Receipt input rejected/unknown atau kondisi penggunaan tak terbukti | task penerus meminta ready | Readiness terkait ditahan dengan reason/owner, bukan ready dari pesan sent | BR-WORKSPACE-012 |


<a name="alur-feat-workspace-005"></a>

## FEAT-WORKSPACE-005 — Dokumen, versi dan pembagian resource

Saat membagikan dokumen, pilih penerima dan versi yang diperlukan. Jika izin dicabut sebelum dibuka kembali, periksa hak terkini sebelum menampilkan isi.

**Alur fitur**

```mermaid
flowchart TD
  A["Peserta membuka dokumen bersama"] --> B["Cek objek, revisi, tujuan dan pemirsa"]
  B --> C{"Hak baca masih berlaku?"}
  C -->|Ya| D["Tampilkan versi yang diizinkan"]
  C -->|Tidak| E["Tolak pembukaan dan lindungi isi"]
```


Tujuan: Mengelola dokumen/versi bukti dan pembagian data tanpa perluasan akses dari parent/link.
Sumber: BP-06 §6.3/07/12; BR-WORKSPACE-013, BR-WORKSPACE-014, BR-WORKSPACE-015; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: Identity; Agreement006; access-data/quality planned; DEC-007/008/022/025.
Aktor/akses/prasyarat: Editor/pemilik informasi sesuai resource/tujuan, reader/download/export dengan izin efektif. Reviewer pemeriksaan berkas hanya scope penugasan. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Dokumen → Tambah file/rujukan → isi sumber/klasifikasi/pemirsa → validasi/gate pemeriksaan sesuai policy → simpan revision → tautkan task/hasil → preview/download versi sah → koreksi/redaksi/ekspor sesuai policy.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| document_revision_id, title, owner_source, context | Wajib metadata minimum sesuai tipe | Asal/identitas stabil, judul aman; link eksternal bukan bukti availability | Metadata juga sesuai izin |
| purpose, classification, audience, permission_source | Wajib sebelum berbagi | Izin pihak ketiga sah; child privat tidak mengikuti shared parent otomatis | Pemirsa resource sah |
| content_or_external_ref, content_identity, revision_reason | Isi/rujukan sesuai tipe; reason revisi sesuai policy | Revisi tertaut, bukti lama tetap; tanpa overwrite konten serahan | Editor/reader versi sah |
| file_policy, inspection_state_source, retention_redaction_ref | Gate sesuai policy; pending/unknown eksplisit | Format/ukuran/pemeriksaan belum dipilih bukan tak terbatas/aman; retensi bersumber | Reviewer/pemilik berhak |

Alur normal/input-output: Simpan metadata/versi/sumber/pemirsa, periksa gate disahkan sebelum penggunaan terkait. Task/hasil menyimpan rujukan saja; preview/download memeriksa izin dan versi resource saat aksi.
Alur alternatif: Rujukan eksternal boleh dengan source/version/izin dan availability eksplisit. Revisi current tidak mengganti versi yang dirujuk keputusan. Redaksi/retensi mengikuti policy dengan jejak.
Alur gagal/pemulihan: Format/ukuran tidak sesuai fixture policy ditolak. Pemeriksaan wajib pending/unavailable menahan penggunaan terkait. Hak tak sah menolak judul/preview/file tanpa cache; konflik versi direkonsiliasi. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Draft/upload-pending/inspection-pending → usable hanya bila gate terpenuhi; failed/restricted/unknown jelas. Superseded versi bukan otomatis revoked; hak/retensi mandiri.
Efek/notifikasi/audit/integrasi: Audit create/version/link/access/download/redaksi aman, notifikasi minimum. Tidak menyalin child privat ke semua peserta atau mengklaim file aman/legal/verified tanpa sumber pemeriksaan. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-025 metadata/format/ukuran/gate file/versi/redaksi/search/retensi; DEC-007/008 operasi. Tidak memilih antivirus/vendor.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-025 | d1 dipakai hasil v1 lalu editor sah membuat d2 | reader berhak membuka serahan lama | d1 tetap rujukan, d2 tertaut source/reason; current tidak overwrite bukti | BR-WORKSPACE-013, BR-WORKSPACE-014 |
| AC-WORKSPACE-026 | Berkas privat B ditautkan ke task bersama A/C | C meminta judul/preview/file | Parent link tidak memberi hak child, metadata/isi privat ditolak tanpa izin | BR-WORKSPACE-013, BR-WORKSPACE-015 |
| AC-WORKSPACE-027 | Fixture policy menentukan ukuran/format yang dibolehkan dan file melanggar | unggahan diproses | Validasi spesifik menolak dan file tidak dinyatakan usable | BR-WORKSPACE-013 |
| AC-WORKSPACE-028 | Gate pemeriksaan wajib pending atau sumber tidak tersedia | berkas hendak dipakai/diserahkan | Penggunaan terkait ditahan dengan pending/unknown, tanpa klaim aman/terverifikasi | BR-WORKSPACE-013, BR-WORKSPACE-015 |
| AC-WORKSPACE-029 | d1 dirujuk keputusan dan retensi/redaksi belum diputus | actor meminta hapus/redaksi | Aksi bergantung ditahan; histori/provenance tidak dipalsukan atau bukti pihak lain dihapus sepihak | BR-WORKSPACE-014, BR-WORKSPACE-015 |
| AC-WORKSPACE-030 | Hak download dicabut sebelum serah ekspor atau link eksternal tak terbukti versi/izinnya | download/serah diminta | Hak/tujuan/source diperiksa ulang dan ditolak/ditahan bila tak sah, snapshot bukan bypass | BR-WORKSPACE-015 |


<a name="alur-feat-workspace-006"></a>

## FEAT-WORKSPACE-006 — Diskusi, rujukan keputusan dan aktivitas

Peserta dapat mendiskusikan usulan dalam percakapan. Saat keputusan resmi diperlukan, tautkan percakapan ke putusan dari pihak yang berwenang.

**Alur fitur**

```mermaid
flowchart TD
  A["Peserta membahas usulan"] --> B["Tentukan apakah diperlukan putusan resmi"]
  B --> C{"Ada putusan sumber yang berwenang?"}
  C -->|Ya| D["Tautkan putusan pada percakapan"]
  C -->|Tidak| E["Pertahankan usulan untuk ditindaklanjuti"]
```


Tujuan: Menjaga diskusi berkonteks tanpa mengganti keputusan formal atau membocorkan data lewat mention.
Sumber: BP-06 §6.3/09/12; BR-WORKSPACE-003, BR-WORKSPACE-016, BR-WORKSPACE-017; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 005, Agreement007/Acceptance planned; DEC-007/009/024/025.
Aktor/akses/prasyarat: Penulis/reader sesuai izin thread dan resource konteks; koreksi/moderasi menurut policy, recipient berhak saat delivery. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Task/hasil/dokumen → Diskusi → thread/respons → mention berizin → kirim → koreksi berjejak → tautkan keputusan formal. Activity feed memfilter sumber/versi/pemirsa.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| thread_id, context_resource_revision, audience | Wajib | Thread terikat scope/versi, audience tak diperluas tanpa hak | Reader konteks/thread sah |
| message_id, author_party, content, posted_at | Isi wajib; actor/time sistem | Konten/attachment sesuai izin, bukan keputusan formal tersirat | Reader thread berhak |
| edit_redaction_ref, reason, policy_ref | Sesuai koreksi/moderasi | Jejak/retensi sesuai policy, actor/waktu lama tidak diedit bebas | Pemirsa koreksi sah |
| mention_recipients, decision_ref, delivery_state | Mention/decision opsional; delivery sistem | Mention bukan grant, decision dari sumber sah | Recipient dicek hak ulang |

Alur normal/input-output: Simpan diskusi pada konteks berizin dengan actor/party/time. Mention/activity hanya pemirsa sah; keputusan scope/biaya/hasil tetap Agreement/Acceptance dan ditautkan setelah sah.
Alur alternatif: Koreksi pesan beralasan/berjejak sesuai policy. Cakupan parsial tidak mengungkap thread privat yang tak boleh diketahui; konten privat tidak otomatis masuk feed.
Alur gagal/pemulihan: Thread/resource tak berhak ditolak termasuk judul/snippet/search. Recipient revoked menahan delivery. Unknown save direkonsiliasi ID yang sama, tanpa komentar/putusan ganda. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Draft → posted, correction/redaction tertaut; delivery pending/sent/failed terpisah approval/effective/accepted.
Efek/notifikasi/audit/integrasi: Audit post/edit/moderation/decision-link, notifikasi minimum. Kalimat setuju/reaction/read receipt tidak mengeksekusi biaya/jadwal/mutu. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-025 edit/redaksi/audience/mention, DEC-009 kanal, DEC-024 rujukan bukti keputusan.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-031 | B boleh berdiskusi pada hasil v1 | B membuat thread/respons | Konteks/versi/author-party/waktu/audience tercatat | BR-WORKSPACE-016 |
| AC-WORKSPACE-032 | Koordinator menulis setuju biaya/scope v2 di chat | diskusi disimpan | Pesan bukan approval/effective Agreement atau accepted hasil; tindakan formal terpisah diperlukan | BR-WORKSPACE-016 |
| AC-WORKSPACE-033 | C di-mention tanpa hak resource atau direvoke sebelum delivery | pesan pending dikirim | Tidak ada grant, judul/snippet/isi privat tidak dikirim | BR-WORKSPACE-003, BR-WORKSPACE-017 |
| AC-WORKSPACE-034 | Fixture mengizinkan koreksi pesan beralasan dan berjejak | penulis sah mengoreksi | Revisi tertaut tanpa overwrite actor/waktu/putusan formal sebelumnya | BR-WORKSPACE-016 |
| AC-WORKSPACE-035 | Reader A tidak berhak thread B | mencari aktivitas atau membuka thread B | Snippet/search/akses ditolak, bukan bocoran lewat feed | BR-WORKSPACE-003, BR-WORKSPACE-016 |
| AC-WORKSPACE-036 | Delivery failed/read receipt belum ada pada pesan serahan | notifikasi diulang | Hanya delivery berubah, tanpa putusan baru atau klaim respons/SLA/accepted | BR-WORKSPACE-017 |


<a name="alur-feat-workspace-007"></a>

## FEAT-WORKSPACE-007 — Jadwal, milestone dan dependensi sederhana

Jika satu tahapan menunggu tahapan lain, catat urutan dan tanggal acuan. Perubahan perkiraan selesai perlu terlihat agar koordinator dapat menilai dampaknya pada pekerjaan berikutnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator memperbarui jadwal tugas"] --> B["Bandingkan estimasi dengan komitmen paket"]
  B --> C{"Perubahan menyentuh komitmen pihak lain?"}
  C -->|Ya| D["Teruskan dampak untuk persetujuan"]
  C -->|Tidak| E["Perbarui estimasi lokal beserta dasar"]
```


Tujuan: Menunjukkan jadwal, dependensi sederhana, dampak keterlambatan dan owner tindak lanjut bersumber.
Sumber: BP-06 §6.3/6.4/09/11/13/17; BR-WORKSPACE-018, BR-WORKSPACE-019; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 002/004; Agreement003/007; Orchestration planned; DEC-014/023/026.
Aktor/akses/prasyarat: Koordinator/owner jadwal sesuai mandat scope, pemberi/penerima input sesuai otoritas receipt; komitmen berubah lewat Agreement/pihak terdampak. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Jadwal/milestone → isi rencana/komitmen/aktual → tautkan input/dependensi → kondisi siap/owner → tinjau blocked/dampak → usulkan perubahan komitmen. Diagram/daftar hanya sumber berizin.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| milestone_id, task_outcome_ref, schedule_kind, time_zone_source | Wajib untuk jadwal yang dinyatakan | Rencana/aktual/komitmen berbeda, zona/source/versi bila tanggal ada | Pihak jadwal relevan |
| dependency_id, predecessor_version, successor, ready_condition | Wajib relasi yang dibuat | Scope valid, tanpa self-loop/siklus; kondisi input/receipt eksplisit | Ringkasan berizin |
| input_owner, impacted_parties, followup_owner | Wajib sesuai dampak | Pihak/otoritas bersumber, gap punya owner | Pihak tindak lanjut sah |
| observed_status_cutoff, agreed_response_ref, change_proposal_ref | Status/cutoff sistem; respons/change bila relevan | Unknown bukan ready/terlambat tanpa dasar, tanpa SLA rekaan | Reader scope berhak |

Alur normal/input-output: Simpan dimensi jadwal/input version, validasi graph/kondisi dan evaluasi kesiapan dari sumber/receipt. Tampilkan hambatan/dampak; perubahan komitmen berupa usul formal.
Alur alternatif: Tanggal belum disepakati menjadi gap/owner. Edit lokal berwenang bukan komitmen semua pihak berubah. P1 sederhana; peringatan/orkestrasi/otomasi lengkap P2/lanjutan BP-13/17.
Alur gagal/pemulihan: Siklus/missing input menahan readiness. Source unavailable unknown bukan ready. Usul tanpa approval tidak mengganti komitmen; tanpa kalender/SLA default. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Plan proposed/confirmed, milestone pending/reached bersumber; dependency waiting/ready/blocked/unknown terpisah. Effective change sumber Agreement.
Efek/notifikasi/audit/integrasi: Audit hubungan/status/time-source, notifikasi dampak minimum. Tidak auto-shift tenggat, reserve kapasitas global atau menyatakan pihak bersalah. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-026 tipe/kondisi dependency/kalender/edit lokal, DEC-023 komitmen, DEC-014 kapasitas.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-037 | C butuh input B versi b1 sebelum implementasi | koordinator membuat dependency/jadwal | Kondisi/input-owner/zona/source/versi jelas, rencana berbeda komitmen | BR-WORKSPACE-018, BR-WORKSPACE-019 |
| AC-WORKSPACE-038 | B terlambat dan A mengusulkan tanggal rencana baru berdampak C | dampak diperiksa | Pihak/followup C terlihat tetapi komitmen C tetap sampai perubahan sah | BR-WORKSPACE-018 |
| AC-WORKSPACE-039 | Relasi self-loop atau B→C→B siklis | dependency disimpan | Konflik ditolak/ditandai, kesiapan terkait tidak ready palsu | BR-WORKSPACE-019 |
| AC-WORKSPACE-040 | Receipt wajib input rejected/unknown atau source tak tersedia | successor meminta ready | Waiting/blocked/unknown dan owner gap tampil, bukan ready dari sent | BR-WORKSPACE-019 |
| AC-WORKSPACE-041 | Tanggal tanpa zona/source atau respons belum disepakati | jadwal diajukan | Validasi/gap terlihat tanpa membuat SLA/kalender kerja default | BR-WORKSPACE-018 |
| AC-WORKSPACE-042 | C hanya berhak ringkasan dampak tanpa dokumen input B | C membuka dependency/jadwal | Ringkasan berizin saja, tanpa metadata/isi privat B | BR-WORKSPACE-018, BR-WORKSPACE-019 |


<a name="alur-feat-workspace-008"></a>

## FEAT-WORKSPACE-008 — Perubahan baseline dan transisi peserta

Ketika versi kesepakatan berganti, tandai tugas dan kiriman yang terkena dampak. Simpan versi acuan yang dipakai ketika masing-masing tindakan dilakukan.

**Alur fitur**

```mermaid
flowchart TD
  A["Versi kesepakatan atau peserta berubah"] --> B["Identifikasi tugas dan akses terdampak"]
  B --> C{"Dasar baru efektif untuk tugas ini?"}
  C -->|Ya| D["Terapkan perubahan dan simpan jejak lama"]
  C -->|Tidak| E["Tahan transisi yang masih menunggu"]
```


Tujuan: Menerapkan perubahan per scope dan menjaga kelanjutan kerja ketika partisipasi/mandat berubah.
Sumber: BP-08/09/12; BR-WORKSPACE-004, BR-WORKSPACE-020, BR-WORKSPACE-021; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: Agreement007–009; Join006–010; Identity; task/hasil/jadwal; DEC-020/023/024.
Aktor/akses/prasyarat: Koordinator/pemilik scope bermandat kajian/penerapan, pihak terdampak memutus komitmen lewat Agreement/Join. Editor task bukan pemilik revoke/grant. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Perubahan masuk → bandingkan source effective/applied revision → kaji diff/impact task/hasil/assignee/input/dokumen/jadwal → tugaskan gap → keputusan kurang → apply scope sah → rekonsiliasi. Ganti actor/wakil berbeda party pengganti.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| source_type_id_revision, effective_at, applied_revision_state | Wajib source/status penerapan | Urutan sumber sah, bukan waktu pesan tiba | Koordinator/pihak berhak |
| affected_scope_tasks_results, diff, impact_decision_refs | Wajib sesuai dampak | Hanya scope disetujui, histori basis lama tetap; shared terms ditinjau | Pemirsa dampak relevan |
| participant_actor_party_change, authority_grant_refs | Wajib bila peserta/wakil berubah | Actor baru berbeda party baru; hak/gate pengganti mandiri | Pemilik transisi sah |
| handoff_items, gap_owner, followup, reconciliation_action_id | Gap/followup wajib bila belum siap | Revoke tak menunggu handoff; aksi perlu basis baru ditahan saat stale | Pihak tindak lanjut berizin |

Alur normal/input-output: Periksa source/hak/revisi/dampak, apply hanya scope diputus sah dengan status penerapan. Peserta berubah memicu review assignment/input/handoff, bukan hapus hasil/kewajiban.
Alur alternatif: Partial change mempertahankan scope tak terdampak pada basisnya. Wakil baru party sama perlu mandat sendiri, histori tidak diatribusi ulang. Owner gap tetap walau hak lama terminal.
Alur gagal/pemulihan: Source stale/unknown, dampak belum disahkan atau apply tertunda → needs-action. Aksi perlu versi baru ditahan; revoke langsung meski proyeksi lambat. Tidak restore grant terminal. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Observed → impact-review → application-pending/blocked → applied per scope. Authorization revoked langsung dari sumber, bukan menunggu applied.
Efek/notifikasi/audit/integrasi: Audit diff/source/decision/effective-recorded time/assignment, notifikasi pemilik gap aman. Retry/callback satu efek tanpa retroaktif criteria/hasil/kontrak/dana. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-023/024 partial/shared scope/migrasi kerja/otoritas apply, DEC-020 handoff/replacement.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-043 | Agreement v2 efektif hanya paket B, task C tak terdampak masih v1 | penerapan direkonsiliasi | B sesuai dampak v2; C/hasil historis tetap v1 sesuai scope | BR-WORKSPACE-020 |
| AC-WORKSPACE-044 | Sumber v2 efektif tetapi proyeksi ruang v1 | aksi butuh v2 dilakukan | Application-pending/gap-owner tampil, aksi ditahan sampai rekonsiliasi tanpa memakai v1 sebagai mutakhir | BR-WORKSPACE-020 |
| AC-WORKSPACE-045 | B direvoke saat handoff/pengganti belum siap | B bertindak dari tab lama | Aksi baru bergantung langsung ditolak, gap assignment/input tetap ditugaskan | BR-WORKSPACE-021 |
| AC-WORKSPACE-046 | Wakil B berganti dan C calon party pengganti pada scope lain | assignment diperbarui | Jenis perubahan dibedakan, mandat/grant/gate baru diperiksa dan histori tak diwariskan | BR-WORKSPACE-004, BR-WORKSPACE-021 |
| AC-WORKSPACE-047 | Callback v1 tiba setelah applied v2 atau usul belum disetujui | apply diminta | Source/basis diperiksa, callback/usul tak overwrite v2/criteria historis | BR-WORKSPACE-020 |
| AC-WORKSPACE-048 | B ended di Join dengan task/hasil/klaim terbuka | impact view dimuat | Task/hasil/kewajiban berizin tetap, ended bukan cancel/accepted/paid | BR-WORKSPACE-020, BR-WORKSPACE-021 |


<a name="alur-feat-workspace-009"></a>

## FEAT-WORKSPACE-009 — Templat alur, SOP dan indikator

Gunakan templat untuk menyiapkan langkah berulang. Sebelum menjalankannya, periksa apakah pelaksana, kriteria dan masukan sesuai dengan paket saat ini.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator memilih templat"] --> B["Periksa langkah, pelaksana dan sumber data"]
  B --> C{"Templat aman untuk konteks tujuan?"}
  C -->|Ya| D["Buat langkah kerja dan sesuaikan paket"]
  C -->|Tidak| E["Bersihkan data atau perbaiki pemetaan"]
```


Tujuan: Memakai ulang pola kerja/SOP versi tertentu dengan pemetaan target dan sanitasi data.
Sumber: BP-06 §6.3/12/13/18; BR-WORKSPACE-005, BR-WORKSPACE-015, BR-WORKSPACE-022; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: 002/005/007; Agreement untuk komitmen; DEC-007/015/025/026.
Aktor/akses/prasyarat: Pengelola punya hak source/struktur/publikasi audience tujuan; pengadopsi punya hak proyek target. Owner scope memutus penyesuaian komitmen. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Templat/SOP → pilih struktur berizin → sanitasi source → applicability/indikator → review/publish versi → instantiate preparation → map party/owner/hasil/criteria/jadwal → validasi sebelum execution.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| template_id, revision, owner, audience, lifecycle | Wajib | Hak create/publish/adopsi berbeda, sumber/izin sah | Audience templat berhak |
| workflow_task_checklist_structure, sanitized_source_refs | Wajib struktur yang diusulkan | Tanpa bukti klien/private text/approval/grant/done/payment warisan | Reviewer sumber/templat sah |
| applicability_assumptions, indicator_definition_sources | Applicability wajib; indikator bila ada terdefinisi | Unit/rumus/source/bobot eksplisit, bukan KPI universal | Pengadopsi sah |
| target_workspace, owner_outcome_criteria_schedule_mapping, adopted_revision | Wajib instansiasi sesuai minimum | Pemetaan target ditinjau, approval template bukan approval baseline target | Pemilik target berhak |

Alur normal/input-output: Tinjau izin/sanitasi/applicability lalu publish versi. Adopsi membuat instance preparation dengan mapping baru; baseline/partisipasi/hak/criteria dicek sebelum execution.
Alur alternatif: Audience boleh terbatas. Versi baru/retire tidak merombak instance lama; pembaruan proyek aktif perlu review/dampak dan Agreement bila komitmen berubah.
Alur gagal/pemulihan: Source/izin/audience tak cocok menolak publish/adopsi. Mapping/sanitasi policy belum jelas menahan aksi terkait; owner/tanggal/accepted lama tidak dianggap default sah. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Template draft → reviewed/published versi tetap → retired sesuai policy; instance preparation terpisah, adopted_revision stabil.
Efek/notifikasi/audit/integrasi: Audit provenance/sanitasi/adopsi/mapping/source, notifikasi review aman. Tidak membuat AI generator wajib, grant/keputusan/bukti kinerja otomatis. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-025 struktur/reuse/sanitasi/publish/retire; DEC-026 indikator/bobot/applicability/migrasi.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-049 | Pemilik berhak struktur SOP tetapi tidak bukti klien/approval/grant asal | templat dibuat/diadopsi | Hanya struktur berizin tersalin tanpa private proof/approval/grant/done/payment warisan | BR-WORKSPACE-015, BR-WORKSPACE-022 |
| AC-WORKSPACE-050 | Instance baru belum map owner/criteria/jadwal/baseline target | execution diminta | Preparation/gap tampil dan execution ditahan tanpa nilai warisan dianggap sah | BR-WORKSPACE-005, BR-WORKSPACE-022 |
| AC-WORKSPACE-051 | Proyek aktif memakai template v1 lalu v2 terbit | instance lama dibuka | Adopted v1 tetap, perubahan perlu review/dampak relevan | BR-WORKSPACE-022 |
| AC-WORKSPACE-052 | Actor berhak target tetapi tidak source/templat audience B | adopsi lewat URL diminta | Ditolak, tanpa meminjam hak target membuka metadata/sumber privat | BR-WORKSPACE-015, BR-WORKSPACE-022 |
| AC-WORKSPACE-053 | Indikator tak punya unit/rumus/source atau bobot disepakati | indikator dijalankan | Gap/unknown muncul tanpa KPI/weighted progress universal | BR-WORKSPACE-022 |
| AC-WORKSPACE-054 | Penyesuaian templat mengubah criteria/biaya/jadwal komitmen proyek aktif | apply langsung diminta | Usul/dampak/approval Agreement diperlukan, bukan approval dari templat | BR-WORKSPACE-005, BR-WORKSPACE-022 |


<a name="alur-feat-workspace-010"></a>

## FEAT-WORKSPACE-010 — Arsip, histori/ekspor, audit, bantuan dan metrik

Saat ruang diarsipkan, simpan rujukan ke tugas, kiriman dan putusan yang relevan. Saat ada permintaan riwayat, batasi isi ekspor sesuai hak pemohon saat penyerahan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon meminta riwayat ruang arsip"] --> B["Periksa hak atas tiap sumber pada saat serah"]
  B --> C{"Rincian boleh diekspor untuk tujuan ini?"}
  C -->|Ya| D["Serahkan riwayat sesuai cakupan"]
  C -->|Tidak| E["Redaksi atau tahan rincian terbatas"]
```


Tujuan: Menyediakan arsip, histori/ekspor, bantuan kasus dan metrik dengan audit/cakupan yang jelas.
Sumber: BP-12/14/16/18/19/20; BR-WORKSPACE-003, BR-WORKSPACE-023, BR-WORKSPACE-024, BR-WORKSPACE-025, BR-WORKSPACE-026; BUS-WORKSPACE §5/10/11.
Fase: P1/MVP dasar usulan sesuai BP-13, manual dibantu aplikasi BP-12; pendalaman/integrasi/orkestrasi lengkap bertahap, AI/skor universal/pembayaran kompleks lanjutan BP-17.
Dependensi: Seluruh fitur, Agreement009/010; Operations/Insights/access-data/quality planned; DEC-007/008/009/024–026.
Aktor/akses/prasyarat: Pengelola arsip/reader/exporter menurut mandat/policy dan resource efektif; support hanya case ditugaskan; analis hanya sumber/tujuan berizin. Payer/admin bukan auditor semua proyek. Kontrak W-01–W-08 seluruhnya berlaku pada fitur ini.
Pemicu/layar/aksi: Ringkasan → checklist/reason/gap arsip → putus archive/restore. Histori/filter versi → ekspor → cek hak saat serah. Bantuan case/source/durasi dan laporan definition/cohort/window/coverage memisahkan kerja/hasil/dana.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| archive_action, policy_ref, reason, actor_party_time, obligation_refs | Wajib arsip/restore | Arsip bukan close; restore hak sekarang tanpa revive terminal | Pemilik arsip/scope sah |
| audit_object_revision_action, authority_source, effective_recorded_time, result_reason | Wajib mutasi penting | Bukti konsisten/atribusi tetap, tanpa token/private body bebas | Auditor scope sah |
| export_resource_purpose_recipient, case_assignment_provenance_duration_basis | Sesuai aksi; actual/estimate/unknown | Hak proses/serah, support case scope; biaya hanya bersumber | Pemohon/recipient/operator sah |
| definition_revision, unit, cohort_window_zone, cutoff_coverage, numerator_denominator_weights | Wajib laporan; bobot hanya disepakati | Unknown/pending/cancelled/rework terpisah, task/outcome/subtask tidak dicampur | Analis berizin source |

Alur normal/input-output: Tinjau arsip/restore dengan checklist/status hasil/kewajiban bersumber lalu simpan keputusan. Histori/ekspor cek hak ulang. Bantuan/laporan menyebut source/waktu/coverage tanpa menganggap parsial seluruh jaringan.
Alur alternatif: Arsip dengan kewajiban terbuka hanya bila fixture mengizinkan; histori sesuai hak/retensi. Estimasi bantuan dilabeli, bobot hanya bila metode/versi disepakati.
Alur gagal/pemulihan: Policy arsip/retensi/ekspor belum ada atau hak berubah menahan aksi terkait. Audit wajib gagal/unknown save bukan sukses. Denominator nol/bobot belum ada bukan100%/progress berbobot palsu. Keadaan empty/loading/sukses/error/denied/conflict/retry mengikuti W-05, hak/versi diperiksa ulang.
Status/transisi: Preparation/active → archived administratif → restored sesuai policy/hak baru. Export requested/preparing/ready/delivered/blocked dan case berbeda accepted/payment.
Efek/notifikasi/audit/integrasi: Audit arsip/export/case/metric definition/source, notifikasi minimum. Retry tak menggandakan domain, tanpa auto-close/accept/settle/pindah ownership atau rating buruk dari block. Jejak/delivery/histori mengikuti W-01–W-04/W-07.
Batas/keputusan OPEN: DEC-026 checklist/reopen/arsip/definisi/bobot, DEC-007/025 retensi/redaksi/histori/ekspor, DEC-008/009 mutu/kanal.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-055 | Task done, hasil rework, dana pending; fixture policy arsip mengizinkan | pemilik sah mengarsip | Arsip administratif tercatat, status hasil/dana/kewajiban tetap, bukan close sukses | BR-WORKSPACE-023 |
| AC-WORKSPACE-056 | Ruang di-restore sementara grant B terminal | B meminta akses dari histori active | Restore tidak menghidupkan grant; hak terkini diperiksa dan ditolak bila tidak sah | BR-WORKSPACE-003, BR-WORKSPACE-023 |
| AC-WORKSPACE-057 | Mutasi penting timeout atau audit wajib tidak konsisten | UI hendak mengaku sukses | Save-unconfirmed/reconciliation tampil, satu ID/efek sah tanpa overwrite/sukses palsu | BR-WORKSPACE-024 |
| AC-WORKSPACE-058 | Support hanya checklist case A, waktunya estimasi bersumber | support mencatat bantuan lalu mencoba done/accept B | Case/source/label estimasi tersimpan, aksi B tanpa mandat ditolak tanpa klaim wawancara/legal review | BR-WORKSPACE-025 |
| AC-WORKSPACE-059 | Kohor memuat internal/subtask/cancelled/rework, denominator nol dan bobot belum disepakati | progress dihitung | Definisi/unit/kategori/coverage jelas, rasio undefined/bobot unknown, task done bukan North Star | BR-WORKSPACE-026 |
| AC-WORKSPACE-060 | Ekspor/laporan punya source parsial atau recipient direvoke sebelum serah | serah/laporan diminta | Hak/tujuan dicek ulang, serah tak sah ditolak dan coverage sumber sah dinyatakan | BR-WORKSPACE-003, BR-WORKSPACE-023, BR-WORKSPACE-026 |

## 4. Acceptance criteria bersama
Berlaku untuk setiap fitur yang memiliki aksi terkait, bukan fitur baru. Gunakan fixture otoritas/versi/policy/sumber/hak eksplisit; seluruh AC belum dieksekusi.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-WORKSPACE-061 | Actor berhak saat tab dibuka lalu mandat/resource dicabut pada waktu T sah, proyeksi/handoff tertunda | actor mencoba baca/commit/download pada atau setelah T | Sumber hak efektif menolak aksi bergantung langsung tanpa data cache atau menunggu pengganti; tindakan sah sebelum T tetap historis | BR-WORKSPACE-003, BR-WORKSPACE-004, BR-WORKSPACE-021 |
| AC-WORKSPACE-062 | Mutasi timeout atau dua editor memakai base revision sama, callback usang datang kemudian | retry/rekonsiliasi diproses | Satu efek sah untuk ID/payload sama; ID sama isi beda konflik, source stale tak overwrite revisi baru; audit wajib konsisten | BR-WORKSPACE-024 |
| AC-WORKSPACE-063 | Policy minimum/gate wajib belum ada atau sumber baseline/otoritas/input tak dapat diperiksa | ready/submit/eksekusi diminta | POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE dan owner gap tampil; tanpa default active/accepted/ready atau gate melingkar | BR-WORKSPACE-002, BR-WORKSPACE-011, BR-WORKSPACE-019 |
| AC-WORKSPACE-064 | Task done, submission ack, receipt input atau arsip sah tercatat sementara mutu/dana belum diputus | status dan laporan diperbarui | Tidak mengubah hasil menjadi accepted, pembayaran lunas atau ownership/publikasi; dimensi sumber terpisah | BR-WORKSPACE-010, BR-WORKSPACE-011, BR-WORKSPACE-012, BR-WORKSPACE-023 |
| AC-WORKSPACE-065 | Notifikasi/ekspor dibuat sah tetapi recipient/izin tujuan berubah sebelum delivery/serah | retry atau serah dijalankan | Hak dicek ulang, konten minimum aman dan serah tak sah ditahan; retry pesan tidak mengulang mutation/approval | BR-WORKSPACE-003, BR-WORKSPACE-015, BR-WORKSPACE-017 |
| AC-WORKSPACE-066 | Case assistance berdurasi estimasi/unknown, source laporan parsial dan denominator nol | bantuan/laporan diterbitkan untuk pemirsa sah | Basis durasi/coverage/definisi/jendela dinyatakan, rasio undefined, tanpa rate/validasi pelanggan/North Star rekaan | BR-WORKSPACE-025, BR-WORKSPACE-026 |

## 5. Kontrak antarmodul dan aturan penerapan
Kontrak berikut U konseptual, bukan API/broker/vendor tersedia. Rujukan minimal: source/object/revision, party/scope, ID aksi/peristiwa, effective_at/recorded_at dan decision_ref yang sah. Konten privat/terms keuangan tidak ikut payload bebas; hak sumber/tujuan/recipient tetap diperiksa. Ack delivery bukan keputusan domain.
| Pemilik sumber/penerima | Pertukaran dan fitur terkait | Gate/kegagalan/pemulihan |
|---|---|---|
| Identity ↔001/002/005/008/010 | Actor/party/membership, mandat aksi/scope, grant resource/effective time/revision | Hak setiap baca/commit/serah/delivery. Revoke menolak segera, source unavailable menahan aksi baru terkait; role admin bukan mandat proyek. |
| Join ↔001/002/008 | Partisipasi/peran/scope/versi, active/exit/replace, daftar handoff | Join active bukan grant; wakil baru berbeda party baru; pengganti punya gate/hak sendiri. Ended tidak menghapus task/hasil/kewajiban. |
| Agreement ↔001/002/004/007/008/009 | Baseline/criteria/primary/penerima/jadwal/terms efektif dan keputusan perubahan scope | Baseline effective boleh sebelum Workspace active. Source effective vs application applied dibedakan; aksi perlu v2 tidak memakai proyeksi v1. Perubahan komitmen kembali Agreement. |
| Workspace004 → Acceptance planned | Outcome/result_version/submission/manifest dokumen-bukti/baseline-criteria/target penerima | Bekukan rujukan versi serahan, minimum/hak/gate wajib lengkap. Ack source tidak accepted mutu; unknown direkonsiliasi, tidak duplikasi. Kontrak final sesi13/14. |
| Acceptance planned →003/004/008/010 | Putusan mutu/rework/accepted beserta sumber versi/otoritas/waktu | Tampilan bersumber/read-only, tidak diedit task board. Rework/koreksi versi tertaut, histori putusan tidak overwrite. |
| Workspace004/007 ↔ Orchestration planned | Input version/kondisi/receipt/dependensi/jadwal/dampak/owner | P1 sederhana, ready input bukan kualitas final accepted. Missing/cyclic/source unknown menahan kesiapan terkait. Tidak auto-shift/SLA/otomasi lanjutan. |
| Commercial/keuangan planned ↔010 | Entitlement platform dan rujukan status dana proyek bersumber | Harga/paket/fee bukan Workspace, pembayaran terpisah; done/receipt/arsip tidak auto-pay atau menghapus kewajiban. |
| Trust/Insights planned ↔009/010 | Rujukan pengalaman/hasil/izin dan metrik definisi/kohor/coverage | Source sesuai izin tujuan, done task bukan verified/score/North Star; templat bukan memindah bukti kinerja proyek asal. |
| Operations/access-data/integrations/quality planned | Case bantuan/jejak safe audit, sumber urutan/ack/policy retensi | Bantuan berkasus tanpa approve/done fiktif. Mutasi/audit wajib konsisten, retry/duplikat/usang/unknown direkonsiliasi; belum memilih target SLA/kanal/retensi ID. |

### 5.1 Persiapan, eksekusi dan perubahan
1. Koordinator sah menyiapkan ruang dan task draft dalam scope/aksi preparation yang diizinkan.
2. Agreement menetapkan baseline efektif tanpa harus menunggu ruang atau Join active; Join memutus partisipasi pada basis cocok.
3. Kesiapan eksekusi per scope memeriksa peserta wajib, primary/penerima/criteria/basis dan hak aktual. Ruang ada atau satu peserta active tidak memenuhi seluruh gate otomatis.
4. Task administratif internal dipisahkan dari task komitmen. Edit rincian operasional hanya dalam kewenangan; perubahan scope/criteria/biaya/jadwal komitmen melalui Agreement.
5. Jika v2 efektif pada sumber tetapi penerapan ruang tertunda, tampilkan source v2/application pending/gap-owner. Tahan aksi yang membutuhkan v2 sampai rekonsiliasi; jangan mengaku seluruh modul atomik/sudah diterapkan.
6. Revoke efektif langsung menolak tindakan baru meski kajian tanggung jawab/proyeksi/handoff belum selesai. Scope/grant independen lainnya dinilai sumbernya sendiri, tidak dicabut/dihidupkan sembarang dari satu perubahan.

### 5.2 Identitas versi serahan dan koreksi
Task work_status, outcome/result_version, document_revision, submission/manifest dan decision_version adalah rujukan berbeda. Manifest v1 menyebut d1/c1/b1. Mengunggah d2 atau mengubah current tidak mengganti bukti v1; revisi/submission baru tertaut sesuai otoritas dan policy. Jika hak/retensi d1 tidak memungkinkan membacanya lagi, berikan restricted/unavailable aman, jangan mengganti d1 dengan d2 atau menjanjikan retensi selamanya.
Status acknowledged hanya menyatakan sumber menerima pengajuan. Putusan mutu dari Acceptance harus membawa source result/submission/decision revision yang cocok; callback lama tidak mengubah status hasil mutakhir. Receipt input untuk successor juga mempunyai target/purpose/version sendiri. Kerja done, pengajuan acknowledged dan input usable bukan hasil final accepted atau dana settled.

## 6. Matriks resource dan visibilitas
| Resource/tindakan | Akses minimum konseptual | Batas penting |
|---|---|---|
| Ringkasan ruang/paket/board | Grant scope dan mandat tindakan terkait | Membership/paid/admin tidak membuka metadata semua proyek |
| Task/checklist/progres | Reader/pelaksana/owner sesuai scope/hak | Read bukan assign/edit/done; owner tugas bukan primary/pemberi penerimaan otomatis |
| Baseline/criteria/terms | Izin sumber per paket/purpose | Board tidak menyalin terms komersial privat semua pihak |
| Dokumen/preview/download | Grant dan izin resource/version/tujuan | Parent shared/link bukan child shared; metadata/search/title juga difilter |
| Submission/hasil/input receipt | Pengusul/penerima/pelaksana scope berizin | Hak pemeriksaan satu hasil bukan semua hasil; receipt bukan mutu final |
| Thread/mention/aktivitas | Reader resource konteks dan audience thread yang sah | Mention tidak memberi grant; source privat bukan snippet notifikasi |
| Templat/adopsi | Hak sumber/struktur/reuse/publish dan proyek target | Hak target tidak memberi hak sumber; struktur saja tanpa bukti/approval/grant/status lama |
| Histori/ekspor/turunan | Hak resource/tujuan/retensi aktual sampai serah | Atribusi tetap, tetapi pernah active bukan izin abadi |
| Dukungan/laporan | Case/sumber ditugaskan dan izin tujuan | Support bukan approver semua pihak; coverage parsial bukan seluruh jaringan |

## 7. Definisi laporan, operasi manual dan kesiapan pengujian
Definisi U untuk fitur010/BR026, perlu finalisasi bersama Insights/DEC-026. Tidak ada baseline angka/target pilot atau penghematan yang diklaim.
| Ukuran | Unit/definisi/sumber | Perlakuan kategori/gap |
|---|---|---|
| Kesiapan eksekusi | Scope/task yang memenuhi gate disahkan / kohor scope/task dinilai, sumber001/002 | Preparation, participant/access pending dan policy unknown terpisah |
| Progres task | Done-work task / task execution kohor yang didefinisikan, sumber003 | Internal/parent/subtask/deliverable dipisah untuk mencegah penghitungan ganda; cancellation/rework terlihat |
| Progres berbobot | Jumlah bobot done / jumlah bobot scope versi yang disepakati, sumber mapping002/009 | Bobot/metode belum disahkan → unknown/unweighted terlabel; perubahan scope tidak mereset histori persentase diam-diam |
| Hambatan | Jumlah/umur block terbuka per task/input/scope/kohor dari003/007 | Reason/source/owner, cutoff, unknown/closed block; bukan score kesalahan pihak otomatis |
| Milestone | Bukti waktu aktual terhadap komitmen efektif yang relevan, sumber007 | Rencana/aktual/komitmen dan revisi perubahan dipisah; kalender/batas belum dipilih tidak direka |
| Pengajuan/rework | Jumlah versi submission, pending ack dan rework per outcome dari004/Acceptance | Retry satu aksi bukan submission baru, ack bukan accepted, hasil masih diperiksa tetap kategori tersendiri |
| Handoff input | Receipt accepted/rejected/needs-action dan umur menunggu per input/scope | Kesiapan input bukan mutu final pelanggan atau pembayaran |
| Beban bantuan | Waktu aktual/estimasi berlabel/unknown per case-scope-actor dari010 | Biaya hanya jika dasar sah ada; tanpa rate/SLA/wawancara/validasi rekaan |

Setiap laporan menyebut definition_version, unit, kohor, jendela/zona, source cutoff/coverage, exclusions, pembilang/penyebut dan kategori pending/unknown/cancelled/rework. Denominator nol → rasio tidak terdefinisi, bukan sukses. Akses parsial harus diberi coverage dan tidak dipakai sebagai seluruh jaringan. North Star BP-16 tetap kolaborasi lintas pihak selesai dan hasil dikonfirmasi pemberi persetujuan, dihitung sekali; task count/done/arsip/receipt bukan penggantinya.

### 7.1 Manual versus sistem
Sistem memeriksa format/referensi/versi/hak/policy yang benar ditetapkan, menampilkan gap, menautkan jejak dan mengirim rujukan aman. Koordinator/pihak berwenang menetapkan substansi pekerjaan, menyepakati komitmen dan menilai hasil. Support boleh membantu struktur/checklist/reconciliation per case, tidak mengisi done/approve/accept tanpa mandat.
Catatan case minimal: assignment, actor/party/scope, sumber/provenance, alasan/hasil/gap, durasi actual/estimate/unknown serta basis biaya bila benar ada. Permasalahan aplikasi diarahkan support, masalah hasil/terms ke pihak dan jalur eskalasi disepakati. Sesi dokumentasi ini tanpa kontak pihak luar atau riset eksternal; tidak mengarang wawancara atau validasi hukum/pelanggan.

### 7.2 Fixture sebelum AC dapat dieksekusi
- Katalog tindakan/mandat/scope, izin dokumen/thread/templat dan required parties/gate harus disahkan atau fixture yang sengaja diuji dinyatakan eksplisit.
- Gunakan ilustrasi A/B/C/D beserta pembaca lintas organisasi tanpa hak, assignee/read-only berbeda, grant revoked dan sumber unavailable. Jangan menganggap fixture sebagai data pelanggan.
- Siapkan baseline b1/b2, criteria c1/c2, dokumen d1/d2, result v1/v2 dan submission/receipt/decision berbeda; kejadian concurrent/duplicate/stale/unknown.
- Gunakan batas waktu simbolik T dengan source zona/urutan dan skenario sebelum/tepat/sesudah sesuai policy fixture, tanpa memilih TTL/SLA numerik produksi.
- Gate file/ukuran/format/retensi/templat/pembobotan yang belum dipilih diuji sebagai POLICY_REQUIRED; bukan dianggap unlimited atau safe.
Aplikasi/test executable belum tersedia; daftar ini kesiapan rancangan pengujian, bukan laporan tes lulus.

## 8. Pemetaan20 SC bisnis ke AC nyata
SC-WORKSPACE pada BUS§10 tetap skenario bisnis, bukan hasil pengujian aplikasi. Nomor kanan berarti AC-WORKSPACE-NNN dalam spesifikasi ini.
| SC-WORKSPACE | AC-WORKSPACE terkait |
|---|---|
| 001 | 001, 002, 005 |
| 002 | 004, 006, 009, 061 |
| 003 | 007, 008, 012 |
| 004 | 009, 012, 046 |
| 005 | 014, 017, 037, 038, 040 |
| 006 | 013, 015, 019 |
| 007 | 022, 025, 043 |
| 008 | 003, 023, 057, 062 |
| 009 | 021, 024, 040 |
| 010 | 025, 026, 029 |
| 011 | 026, 027, 028, 030 |
| 012 | 032, 045 |
| 013 | 033, 035, 036, 065 |
| 014 | 037, 038, 041, 043 |
| 015 | 039, 040, 047, 062 |
| 016 | 044, 045, 061 |
| 017 | 049, 050, 052 |
| 018 | 051, 053, 054, 059 |
| 019 | 055, 056, 064 |
| 020 | 057, 058, 059, 060, 066 |

## 9. Keputusan pemblokir dan kelanjutan
| Keputusan | Pemilik fungsi / yang perlu ditetapkan | Rekomendasi U dan dampak |
|---|---|---|
| DEC-024/006/019/021 | Produk/bisnis, koordinator, wakil pihak/primary/penerima: unit ruang/proyek, aksi preparation, minimum task/done/submission/receipt, otoritas assign/start/done/koreksi/submit | Scope/basis/partisipasi/hak eksplisit, owner task berbeda primary/penerima; done/ack bukan accepted. Finalisasi001–004/008 tertahan pada policy terkait. |
| DEC-025/007/008/009/015/022 | Pemilik informasi/akses, produk/teknologi/pengelola templat: metadata/format/ukuran/pemeriksaan file, audience/thread/mention, versi/redaksi/retensi/ekspor/sanitasi/publish templat | Per resource/tujuan/hak efektif, jejak versi, struktur berizin tanpa data/approval/grant/status asal. Finalisasi005/006/009/010 tertahan. |
| DEC-026/014/020/023 | Koordinator/primary/pihak terdampak, produk/Insights/pemilik akses: dependency/receipt, kalender/response/edit lokal, reopen/cancel/arsip/restore, progress/bobot/kohor | Rencana/aktual/komitmen terpisah, perubahan komitmen Agreement, arsip/task done bukan hasil sukses. Finalisasi003/007/009/010 tertahan. |
| DEC-008/009 | Produk/teknologi/pemilik sumber: ketahanan audit/mutation/ordering, kanal/retensi ID/ukuran/pemulihan | Kontrak failure/reconcile konseptual, tanpa broker/API/SLA atau integrasi tersedia yang diklaim. |
Semua DEC-001–026 tetap OPEN, tidak ada persetujuan karena diam. Seluruh10 fitur substantif/66 AC belum approved/diimplementasikan/diuji. [Traceability](../00-governance/traceability.md) memetakan26 BR ke fitur/AC langsung. Blueprint utama tidak berubah.
Berikut sesi13 BUS-ACCEPTANCE: serah terima/pemeriksaan/perbaikan/keputusan penerimaan/penutupan yang mengonsumsi manifest/baseline/criteria/otoritas versi benar, membedakan input receipt, work done dan dana. Pendalaman Workspace36 dan rekonsiliasi43–45 tetap perlu sesudah Acceptance/Orchestration/access-data tersedia. Keseluruhan proyek belum memenuhi kriteria plan.

## Pendalaman36 —17 November2026
[Review Workspace](../00-governance/reviews/36-workspace.md) memperdalam seluruh66 AC dengan varian per-AC,18 fixture,kontrak field/sanitasi templat/progres dan5 gap kebijakan.26 BR/66 AC baseline dipertahankan;review desain bukan tes aplikasi atau persetujuan pemilik.

Penjelas U:preparation berbeda execution;assignment task berbeda primary hasil dan authority. Parent/link/mention/shared thread tidak memberi child grant,termasuk metadata/preview/search. Manifest submission mematok output/criteria/baseline versi tertentu,tetapi hak baca source tetap diperiksa ketika review/serah. Dokumen current baru tidak mengganti bukti submission lama.

Templat hanya menyalin struktur yang berizin. Private client data/evidence,source account/party IDs,approvals/grants/accepted/done/payment states serta komitmen sumber harus dibuang atau dipetakan ulang secara sah. Instance baru membutuhkan owner/criteria/baseline/current rights sendiri;template v2 tidak memigrasi instance v1 aktif otomatis. Perubahan komitmen melalui Agreement.

Progress perlu unit/roll-up/weights/kategori/cohort/coverage yang disepakati;parent+subtasks/internal/cancel/rework tidak dianggap unit ekuivalen tanpa dasar. Denominator0 undefined,missing/loading/unknown bukan0,task count bukan BP16 sukses. Done/receipt/archive bukan accepted/paid/ownership/publikasi.

DEC024/025/026 terkait tetap OPEN. Source-effective/applied/delivery terpisah;revoke menahan aksi baru tanpa menunggu projection/handoff. Unknown source/audit wajib direkonsiliasi sebelum retry. Tidak memilih angka SLA/retensi/weights/vendor/stack atau legalitas. Review36 draf selesai setelah simpan/verifikasi,next37 Acceptance.
