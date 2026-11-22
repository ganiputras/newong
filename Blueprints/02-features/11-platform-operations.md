# SPEC-PLATFORM-OPERATIONS — Fitur operasi platform

Mulai dari [contoh alur bisnis](../01-business/11-platform-operations.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| Status | review-ready sebagai draf spesifikasi; belum approved/diimplementasikan/diuji |
| Tanggal | 17 November 2026 WIB |
| Sumber | [BUS-PLATFORM-OPERATIONS](../01-business/11-platform-operations.md) 30 BR/24 SC; [Blueprint](../Business_Orchestration_Network.md) BP-12/15/19/20 utama |
| Snapshot | main 64b139ce33d2a81bb08db62803c2b103e8a8580f; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Isi | 10 fitur; 66 AC formal (60 khusus + 6 bersama), seluruhnya belum dieksekusi |
| Dependensi | [Identity](01-identity.md), [Opportunity](03-opportunity.md), [Join](04-join.md), [Agreement](05-agreement.md), [Acceptance](07-acceptance.md), [Trust](09-trust.md), [Commercial](10-commercial.md); Insights/lintas/delivery planned |
| Keputusan | DEC-039–041 dan terkait pada [register](../00-governance/decisions.md), seluruhnya OPEN |

## 1. Konvensi dan guard lintas fitur
B=ketentuan blueprint; U=desain turunan, seluruh field/state/flow di sini U; A=ilustrasi BP-11. Tidak ada keputusan pemilik baru. P1 berarti MVP/manual dasar BP-13 dan fase1–2 BP-17; tidak menganggap engine/integrasi/notifikasi tertentu sudah tersedia. Otomasi skala besar mengikuti kesiapan proses; AI fase5, skor universal/pembayaran kompleks lanjutan.

| Guard | Ketentuan U yang berlaku pada SETIAP fitur |
|---|---|
| OPS-01 current authority | Actor/context/standing/mandate dan resource-purpose rights diperiksa saat read, commit, worker, callback dan delivery/export. Assignment case bukan grant sumber. |
| OPS-02 lifecycle | Case/help/incident/restriction/appeal/assignment/effort/delivery terpisah; closed/paid/checklist bukan accepted, verified, active, ownership/publication atau NSM. |
| OPS-03 revision/action | logical_action_id dan expected source/base/policy revisions untuk mutasi; same ID+payload same memulihkan outcome, different payload conflict. Callback stale tidak overwrite. |
| OPS-04 uncertainty | Source/audit wajib tidak pasti → pending-reconciliation, bukan success/failed pasti; reconcile sebelum retry efek. Tiada janji atomisitas lintas modul. |
| OPS-05 phase/policy | Gate wajib belum ada menahan aksi bergantung; input intake sah boleh direkam dengan gap. Tidak ada default SLA/sanction/auto-close/retensi/fee. |
| OPS-06 disclosure | Payload minimum aman, pemirsa/tujuan/current rights, reporter/subject/bukti/finance terpisah. Notifikasi bukan persetujuan. |
| OPS-07 UI | Tiap layar mempunyai empty sah + aksi sah, loading, success ID/revisi, validation error, denied, conflict/reload dan source unavailable/unknown; filtered bukan total jaringan. |
| OPS-08 metric | Unit/definition version/cohort/window/cutoff/coverage dan actual-estimate-unknown eksplisit; denominator0 undefined, missing bukan0. |

## 2. Inventaris
Nomor BR/AC singkat memakai prefix PLATFORM-OPERATIONS; semua ID formal di bawah. Tiap fitur mengacu guard OPS01–08 dan AC061–066 yang applicable.
| Fitur | Paket | BR | AC khusus | Fase |
|---|---|---|---|---|
| FEAT-PLATFORM-OPERATIONS-001 | Intake, bukti awal dan duplikasi | 001,002,005 | 001–006 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-002 | Triage, assignment dan handoff | 003,004,005,009,028,030 | 007–012 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-003 | Pendampingan onboarding, kebutuhan dan pencocokan | 006,007,008,027 | 013–018 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-004 | Diagnosis penggunaan dan tindak lanjut teknis | 009,010,011 | 019–024 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-005 | Laporan penyalahgunaan dan pembatasan | 012,013 | 025–030 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-006 | Banding, koreksi dan pemulihan identitas | 014,015,018 | 031–036 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-007 | Eskalasi, incident dan batas otomasi | 016,017,019,029 | 037–042 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-008 | Resolusi bantuan, close dan follow-up | 019,020,021,030 | 043–048 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-009 | Effort, biaya pelayanan dan mutu | 022,023,027,028 | 049–054 | P1 manual/kendali dasar; perluasan sesuai BP-17 |
| FEAT-PLATFORM-OPERATIONS-010 | Audit, komunikasi, histori dan ekspor | 002,024,025,026,029 | 055–060 | P1 manual/kendali dasar; perluasan sesuai BP-17 |

## 3. Spesifikasi setiap fitur


<a name="alur-feat-platform-operations-001"></a>

### FEAT-PLATFORM-OPERATIONS-001 — Intake, bukti awal dan duplikasi

Pemohon menjelaskan masalah dan menerima nomor kasus. Petugas mencatat bukti yang masih kurang dan memeriksa apakah laporan serupa sudah ada sebelum membuat penanganan ganda.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon mengirim laporan bantuan"] --> B["Periksa identitas konteks dan uraian minimum"]
  B --> C{"Informasi minimum terpenuhi?"}
  C -->|Ya| D["Catat kasus dan berikan nomor penerimaan"]
  C -->|Tidak| E["Minta pemohon melengkapi uraian"]
```

- **Tujuan/sumber:** Intake, bukti awal dan duplikasi; BP-07/12/19; BR-PLATFORM-OPERATIONS-001, BR-PLATFORM-OPERATIONS-002, BR-PLATFORM-OPERATIONS-005.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Pemohon dengan konteks/hak; operator intake sesuai scope. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Pusat bantuan → buat kasus; detail receipt; tambah informasi; lihat laporan milik sendiri; tautkan duplikat sesuai hak. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** request_id/logical_action_id, actor/context, category awal, purpose, summary, desired_help, resource_refs dan source_version, attachment_refs/current rights, reported_at sistem; uraian minimum wajib, bukti substantif boleh gap. Tidak menerima status verified/owner/cash dari input klien. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Pemohon memilih konteks dan tujuan → isi uraian aman/resource yang sah → sistem validasi intake minimum dan current rights → simpan case recorded+receipt ID → tampil kebutuhan informasi dan jalur triage.
- **Alternatif:** Bukti kurang tetap recorded/needs-information; duplikat ditautkan ke case yang dapat diketahui pemohon tanpa menyalin data. Kasus anonymous/representasi pihak lain memerlukan policy standing yang belum disahkan.
- **Gagal/pemulihan:** Salah tenant/resource ditolak tanpa bocoran; source tidak tersedia ditandai unknown; duplicate submit dengan logical ID sama mengembalikan hasil tersimpan, payload berubah konflik. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** Case baru→recorded/unassigned; link duplicate tidak menutup case/issue asli secara otomatis atau menggabungkan hak. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Receipt dan audit intake minimum; notifikasi hanya ID/ringkasan aman ke pemohon sah; tidak membuat grant proyek atau putusan pelanggaran. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-001 | BR-PLATFORM-OPERATIONS-001 | pemohon dengan konteks sah dan intake minimum | submit bantuan | case recorded dan receipt ID tersimpan, status belum menjadi diagnosis/putusan |
| AC-PLATFORM-OPERATIONS-002 | BR-PLATFORM-OPERATIONS-001 | bukti pendukung belum lengkap namun intake memenuhi minimum | kasus dikirim | kasus recorded dengan gap, bukan ditolak sebagai laporan pasti palsu atau ditandai terbukti |
| AC-PLATFORM-OPERATIONS-003 | BR-PLATFORM-OPERATIONS-002 | pemohon tak memiliki hak resource tenant lain | menaut/membuka attachment privat | source ditolak tanpa bocoran isi/keberadaan, case tidak memberi grant |
| AC-PLATFORM-OPERATIONS-004 | BR-PLATFORM-OPERATIONS-005 | dua report serupa dari B dan C dengan hak berbeda | owner menaut duplicate | asal report/standing/hak tetap terpisah dan tidak menyalin bukti antar pemohon |
| AC-PLATFORM-OPERATIONS-005 | BR-PLATFORM-OPERATIONS-001, BR-PLATFORM-OPERATIONS-005 | submit ID yang telah tersimpan | request diulang dengan payload sama atau berbeda | hasil sama dipulihkan untuk payload sama, konflik untuk payload berbeda tanpa case tambahan |
| AC-PLATFORM-OPERATIONS-006 | BR-PLATFORM-OPERATIONS-001, BR-PLATFORM-OPERATIONS-002 | source attachment tidak tersedia | form dimuat atau intake ditinjau | gap unknown/source unavailable dibedakan empty, tidak mengklaim bukti valid atau verified |


<a name="alur-feat-platform-operations-002"></a>

### FEAT-PLATFORM-OPERATIONS-002 — Triage, assignment dan handoff

Satu laporan dapat berisi masalah aplikasi, sengketa hasil dan pertanyaan tagihan. Petugas menautkan ketiganya dan meneruskan setiap bagian ke pemilik keputusan yang sesuai.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menangani kasus masuk"] --> B["Tentukan domain dan calon penanggung jawab"]
  B --> C{"Kasus mencakup beberapa jenis masalah?"}
  C -->|Ya| D["Pisahkan tindak lanjut dan tautkan pemiliknya"]
  C -->|Tidak| E["Tetapkan pemilik kasus pada jalur terkait"]
```

- **Tujuan/sumber:** Triage, assignment dan handoff; BP-12/19/20; BR-PLATFORM-OPERATIONS-003, BR-PLATFORM-OPERATIONS-004, BR-PLATFORM-OPERATIONS-005, BR-PLATFORM-OPERATIONS-009, BR-PLATFORM-OPERATIONS-028, BR-PLATFORM-OPERATIONS-030.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Owner triage/supervisor/owner kasus eligible; sumber Identity current rights. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Antrean kasus berizin; triage category/impact/urgency/source; assign/reassign; matriks owner dan pending handoff. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** case_id/base_revision, category/domain, impact_refs/as_of, urgency_reason/unknown, owner_principal/eligibility, assignment_revision, conflict_declaration, handoff_from/to/outstanding_actions; status owner eligible dari sumber bukan string nama bebas. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Owner triage membaca ringkasan berizin → klasifikasikan masalah/kelengkapan/duplikat → pilih satu owner eligible → simpan assignment/ack policy → owner mulai kerja dengan current rights.
- **Alternatif:** Kasus campuran membuat tindak lanjut tertaut ber-owner domain; tak ada owner eligible masuk unassigned/owner-gap. Reassignment mencatat serah terima dan kewajiban, tidak menghapus aging.
- **Gagal/pemulihan:** Hak owner dicabut segera menahan aksi baru; update bersaing pakai base revision/reconcile, tiada dua owner utama efektif. Label urgent tidak memberi akses darurat. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** recorded/unassigned→assigned→in-progress; assignment lama ended; gap tetap terbuka bila penerus belum eligible. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit owner/authority/reason/base revision; assignment notice minimum ke penerima sah, failed delivery tidak membatalkan assignment sah atau menutup gap. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-007 | BR-PLATFORM-OPERATIONS-003 | case belum punya owner | supervisor berwenang assign owner eligible | satu owner utama efektif dan jejak assignment/reason tersimpan |
| AC-PLATFORM-OPERATIONS-008 | BR-PLATFORM-OPERATIONS-003, BR-PLATFORM-OPERATIONS-028 | owner belum eligible/tidak tersedia | triage hendak mengalokasikan kasus | unassigned/owner-gap terlihat, bukan resolved |
| AC-PLATFORM-OPERATIONS-009 | BR-PLATFORM-OPERATIONS-004 | report urgent dengan source dampak belum pasti | triage mengklasifikasikan | urgency/unknown/source tercatat; tidak menganggap dugaan pelanggaran terbukti |
| AC-PLATFORM-OPERATIONS-010 | BR-PLATFORM-OPERATIONS-009 | bug disertai sengketa hasil dan billing | triage membagi jalur | tindak lanjut domain/owner terpisah dan close parent tidak menerima hasil/uang |
| AC-PLATFORM-OPERATIONS-011 | BR-PLATFORM-OPERATIONS-030 | owner kehilangan hak saat handoff belum selesai | ia membaca/bertindak | aksi baru ditahan dan backlog/kewajiban tetap terlihat bagi owner sah |
| AC-PLATFORM-OPERATIONS-012 | BR-PLATFORM-OPERATIONS-003, BR-PLATFORM-OPERATIONS-005, BR-PLATFORM-OPERATIONS-030 | dua supervisor memakai base revision sama | reassign bersamaan | hanya assignment source yang konsisten efektif; konflik direkonsiliasi, bukan dua owner atau overwrite |


<a name="alur-feat-platform-operations-003"></a>

### FEAT-PLATFORM-OPERATIONS-003 — Pendampingan onboarding, kebutuhan dan pencocokan

Petugas dapat membantu menyusun kebutuhan atau menunjukkan calon mitra. Wakil perusahaan yang berwenang tetap mencatat pilihan dan memberikan persetujuan.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas mendampingi koordinator"] --> B["Siapkan kebutuhan atau kandidat beserta sumber"]
  B --> C{"Tindakan memerlukan keputusan pelanggan?"}
  C -->|Ya| D["Teruskan usulan ke wakil berwenang"]
  C -->|Tidak| E["Catat bantuan yang telah diberikan"]
```

- **Tujuan/sumber:** Pendampingan onboarding, kebutuhan dan pencocokan; BP-06/12/15/16; BR-PLATFORM-OPERATIONS-006, BR-PLATFORM-OPERATIONS-007, BR-PLATFORM-OPERATIONS-008, BR-PLATFORM-OPERATIONS-027.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Customer success/operasi jaringan dan pelanggan berwenang; source Opportunity/Join. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Checklist onboarding berlingkup; draf kebutuhan; daftar kandidat dan alasan/gap; referensi keputusan pelanggan. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** org/independent context, assistance_goal, checklist_version/items/outcomes, opportunity/source refs, candidate/source/criteria_version, mandatory/preference/unknown, owner_customer, customer_action_refs; identitas D independen tidak memerlukan organisasi fiktif. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Customer success sepakati tujuan bantuan dan data yang boleh digunakan → checklist/hambatan → bantu draf kebutuhan atau shortlist beralasan → pelanggan berwenang meninjau/menjalankan aksi domain → simpan referensi source dan effort.
- **Alternatif:** Mitra dikenal memakai undangan domain sah; belum ada kandidat wajib yang cocok dicatat sebagai gap, bukan dipaksa selected. Sourcing berbayar merujuk service order Commercial sesuai scope.
- **Gagal/pemulihan:** Operator tanpa mandat tidak boleh menerbitkan peluang/Join/konfirmasi hasil. Source ketersediaan kadaluarsa/unknown terlihat; tidak menyatakan reserved. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** Assistance planned/in-progress/blocked/delivered; source Identity/Opportunity/Join tetap lifecycle mandiri; checklist complete bukan activated. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Atribusi kontribusi draft dan source customer action dicatat; pesan review minimum ke customer sah; tidak auto-grant, auto-charge atau mengubah rating. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-013 | BR-PLATFORM-OPERATIONS-006 | D independen meminta onboarding | checklist bantuan diselesaikan | D tetap independen dan tidak dibuat anggota organisasi fiktif/verified/active otomatis |
| AC-PLATFORM-OPERATIONS-014 | BR-PLATFORM-OPERATIONS-007 | operator berhak membantu draf kebutuhan A | draf diserahkan | kontribusi/source tercatat dan penerbitan memerlukan otoritas Opportunity pelanggan |
| AC-PLATFORM-OPERATIONS-015 | BR-PLATFORM-OPERATIONS-008 | kandidat memenuhi preferensi tetapi wajib unknown/fails | shortlist manual disusun | gap wajib/alasan/source terlihat, bukan selected atau reserved |
| AC-PLATFORM-OPERATIONS-016 | BR-PLATFORM-OPERATIONS-006, BR-PLATFORM-OPERATIONS-007 | operator hanya mempunyai assignment bantuan | ia menerima terms/Join/hasil atas nama pelanggan | ditolak tanpa mandat/grant domain yang sah |
| AC-PLATFORM-OPERATIONS-017 | BR-PLATFORM-OPERATIONS-027 | checklist lengkap/signup/help delivered | laporan activation dibuat | tidak dihitung aktivasi tanpa source kolaborasi nyata |
| AC-PLATFORM-OPERATIONS-018 | BR-PLATFORM-OPERATIONS-008 | sourcing tambahan sudah dibayar tetapi kandidat belum cocok | output bantuan dibuat | scope/gap layanan dicatat, tidak menjamin kandidat diterima/Join atau refund/paid domain |


<a name="alur-feat-platform-operations-004"></a>

### FEAT-PLATFORM-OPERATIONS-004 — Diagnosis penggunaan dan tindak lanjut teknis

Saat pengguna mengalami kegagalan, petugas mencatat gejala, konteks dan versi yang terdampak. Periksa hasil tindakan di sumber sebelum meminta pengguna mencoba kembali.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon melaporkan aksi gagal"] --> B["Petugas memeriksa konteks dan sumber hasil"]
  B --> C{"Hasil tindakan awal dapat dipastikan?"}
  C -->|Ya| D["Jelaskan hasil dan langkah pemulihan"]
  C -->|Tidak| E["Tahan pengulangan selama pemeriksaan"]
```

- **Tujuan/sumber:** Diagnosis penggunaan dan tindak lanjut teknis; BP-07/12/19/20; BR-PLATFORM-OPERATIONS-009, BR-PLATFORM-OPERATIONS-010, BR-PLATFORM-OPERATIONS-011.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Support/teknologi ber-scope investigasi; keputusan substansi oleh owner domain. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Detail kasus; checklist reproduksi berizin; evidence redacted; workaround; child incident/source decision refs. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** symptom, reproducibility/environment_scope/source refs, steps_minimum, redaction/access status, proposed_action, domain_owner/approval_refs, diagnostic_outcome/unknown; secret/raw data tidak masuk template bebas. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Owner cek hak dan tujuan investigasi → minta bukti minimum → reproduksi/diagnosis aman → catat workaround atau eskalasi teknologi → owner domain memutus aksi substantif → simpan evidence/outcome.
- **Alternatif:** Tidak dapat direproduksi dilabel belum terkonfirmasi dengan langkah lanjut; kasus hasil/terms dialihkan ke para pihak, bukan diputus support.
- **Gagal/pemulihan:** Attachment tak berizin/secret dibatasi menurut policy; akses revoked menahan diagnosis baru; workaround tidak boleh mengubah scope/uang/accepted tanpa source authority. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** in-progress↔waiting-information/escalated; diagnosis inconclusive/confirmed sesuai bukti; status task/accepted/paid tetap sumber terpisah. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit siapa mengakses/mengubah/draft/refer; notifikasi minimum tanpa secret. Bug confirmed bukan verdict kesalahan vendor atau penghapusan kewajiban. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-019 | BR-PLATFORM-OPERATIONS-010 | bukti reproduksi minimum berizin tersedia | support mendiagnosis | langkah/source/hasil dan scope akses dicatat, bukan salinan data privat ke contoh publik |
| AC-PLATFORM-OPERATIONS-020 | BR-PLATFORM-OPERATIONS-010 | attachment mengandung secret atau data pihak lain | bukti akan diteruskan | disclosure ditahan/redaksi sesuai policy, tanpa secret di notifikasi/log bebas |
| AC-PLATFORM-OPERATIONS-021 | BR-PLATFORM-OPERATIONS-009, BR-PLATFORM-OPERATIONS-010 | laporan tidak dapat direproduksi | owner menyimpan diagnosis | hasil inconclusive dan tindak lanjut terlihat, bukan resolved pasti atau menuduh pemohon |
| AC-PLATFORM-OPERATIONS-022 | BR-PLATFORM-OPERATIONS-011 | operator punya akses kasus saja | ia mengonfirmasi cash/accept hasil/sign terms | aksi ditolak tanpa otoritas source domain terpisah |
| AC-PLATFORM-OPERATIONS-023 | BR-PLATFORM-OPERATIONS-009, BR-PLATFORM-OPERATIONS-011 | bug menyertai sengketa kualitas kerja | support mencatat workaround | perbaikan aplikasi terpisah dari putusan mutu/ketentuan para pihak |
| AC-PLATFORM-OPERATIONS-024 | BR-PLATFORM-OPERATIONS-010, BR-PLATFORM-OPERATIONS-011 | hak bukti dicabut sebelum diagnosis lanjutan | operator membuka ulang source | akses baru ditahan, histori minimum hanya menurut dasar sah |


<a name="alur-feat-platform-operations-005"></a>

### FEAT-PLATFORM-OPERATIONS-005 — Laporan penyalahgunaan dan pembatasan

Saat ada laporan penyalahgunaan, simpan bukti dan alasan penelaahan. Bila pembatasan disahkan, sebutkan tindakan yang dibatasi, lingkup dan dasar peninjauannya.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menerima laporan penyalahgunaan"] --> B["Periksa bukti, lingkup dan dasar tindakan"]
  B --> C{"Pembatasan disahkan pihak berwenang?"}
  C -->|Ya| D["Terapkan pembatasan berlingkup dan catat"]
  C -->|Tidak| E["Pertahankan laporan untuk penelaahan"]
```

- **Tujuan/sumber:** Laporan penyalahgunaan dan pembatasan; BP-10/12/20; BR-PLATFORM-OPERATIONS-012, BR-PLATFORM-OPERATIONS-013.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Reporter/subject sesuai standing; moderator dan pengesah kontrol berwenang. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Form report; antrean moderasi berizin; tinjau source/metode; usulan kontrol/restriction; rujukan putusan Trust/Identity. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** allegation/category/subject refs, reporter standing, evidence/source/version, fact/opinion/context, reviewer/conflict, policy_version, restriction_resource/purpose/scope/effective/review_or_end_basis, reason/decision/source refs; source reporter privat terpisah. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Terima report berlingkup → reviewer sah menilai standing/bukti/konteks → minta gap atau usulkan tindakan → pengesah kontrol berwenang sesuai policy memutus → simpan source effect dan status proyeksi.
- **Alternatif:** Tidak cukup bukti menghasilkan pending/needs-information, bukan verified violation. Urgent route hanya jika dasar/policy/otoritas eksplisit, bukan label.
- **Gagal/pemulihan:** Tak ada policy restriction wajib, reviewer berkonflik atau salah scope menahan tindakan bergantung; report tidak memberi read ke pihak lain atau menghapus kontrak/utang/rating. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** report recorded/needs-information/in-review/decision-referenced; restriction proposed/source-effective/pending-projection/applied/ended; case status tidak mengganti putusan. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit evidence/authority/reason/version; notifikasi subject/reporter hanya cakupan sah. Dilarang mengungkap identitas reporter otomatis; review rights tiap delivery. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-025 | BR-PLATFORM-OPERATIONS-012 | report baru dengan bukti belum pasti | moderator meninjau | fakta/opini/dugaan dan source dibedakan, tidak otomatis pelanggaran terbukti |
| AC-PLATFORM-OPERATIONS-026 | BR-PLATFORM-OPERATIONS-012 | reporter memakai identitas privat | subject membaca case | hanya informasi yang sah terlihat, identitas/bukti privat tidak diwariskan |
| AC-PLATFORM-OPERATIONS-027 | BR-PLATFORM-OPERATIONS-013 | pengambil kontrol sah dan policy/scope lengkap | restriction disahkan | source effect/reason/scope dicatat dan projection pending dibedakan applied |
| AC-PLATFORM-OPERATIONS-028 | BR-PLATFORM-OPERATIONS-013 | permintaan ban urgent tanpa policy/authority yang diwajibkan | moderator mencoba menerapkan | ditahan dengan gap/eskalasi, urgent bukan bypass |
| AC-PLATFORM-OPERATIONS-029 | BR-PLATFORM-OPERATIONS-013 | restriction berlaku pada suatu resource | status domain lain dibaca | accepted/utang/terms/rating tidak diubah otomatis |
| AC-PLATFORM-OPERATIONS-030 | BR-PLATFORM-OPERATIONS-012, BR-PLATFORM-OPERATIONS-013 | layanan pemeriksaan dibayar tetapi bukti report belum cukup | moderator menilai | payment tidak menaikkan rating atau memastikan verified/violation |


<a name="alur-feat-platform-operations-006"></a>

### FEAT-PLATFORM-OPERATIONS-006 — Banding, koreksi dan pemulihan identitas

Untuk banding atau pemulihan identitas, telusuri tindakan awal dan verifikasi pihak pemohon. Catat putusan pemulihan beserta hak yang perlu diperiksa kembali.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon mengajukan banding"] --> B["Periksa konflik penelaah dan bukti awal"]
  B --> C{"Penelaah independen yang berwenang tersedia?"}
  C -->|Ya| D["Nilai kasus dan catat putusan sumber"]
  C -->|Tidak| E["Tunda putusan dan minta pengalihan"]
```

- **Tujuan/sumber:** Banding, koreksi dan pemulihan identitas; BP-04/10/12/18; BR-PLATFORM-OPERATIONS-014, BR-PLATFORM-OPERATIONS-015, BR-PLATFORM-OPERATIONS-018.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Pihak eligible/penilai banding/pemeriksa Identity; konflik peran dievaluasi. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Ajukan banding; eligibility/standing; antrean reviewer konflik; compare keputusan; pemulihan Identity refs. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** original_decision/source_revision, appellant/standing/scope/reason/evidence refs, admissibility_policy, reviewer/conflict/separation, correction_diff/source/effective time, recovery_basis/Identity_decision_refs; tidak mengisi reviewer 'independent' hanya karena label. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Pihak eligible ajukan keberatan pada putusan tertentu → cek standing/policy/current rights → penilai sesuai pemisahan peran review source → putusan/koreksi source berjejak → propagasi/follow-up tanpa overwrite histori.
- **Alternatif:** Penilai konflik diganti; tiada reviewer eligible pending. Permintaan admin terakhir dirutekan Identity untuk proof/checklist/authority, bukan takeover melalui support.
- **Gagal/pemulihan:** Tidak ada standing/policy yang diwajibkan menahan admit/putusan; kontak/nama mirip bukan bukti penguasaan; correction/restore tidak menghidupkan grant terminal. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** appeal requested/admitted/pending/in-review/decision-referenced; original tetap berlaku sesuai policy sampai keputusan sah, bukan auto-reversed. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit original/correction/source/actor dan disclosure minimum. Keputusan baru dapat membuat projection pending; callback lama tidak overwrite versi baru. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-031 | BR-PLATFORM-OPERATIONS-014 | standing banding dan sumber putusan tersedia | permohonan direkam | scope/alasan/bukti tertaut dan admit terpisah dari keputusan |
| AC-PLATFORM-OPERATIONS-032 | BR-PLATFORM-OPERATIONS-014 | reviewer awal berkonflik untuk banding | assignment dicoba | penilai diganti menurut policy, tiada penilai eligible berarti pending bukan self-approval |
| AC-PLATFORM-OPERATIONS-033 | BR-PLATFORM-OPERATIONS-015 | source putusan dikoreksi sah | koreksi disimpan | histori lama tetap tertaut dan effect/applied dipisahkan tanpa overwrite |
| AC-PLATFORM-OPERATIONS-034 | BR-PLATFORM-OPERATIONS-015 | restriction dipulihkan tetapi mandat/grant dicabut terpisah | akses baru diminta | current rights dievaluasi dan grant terminal tidak revived |
| AC-PLATFORM-OPERATIONS-035 | BR-PLATFORM-OPERATIONS-018 | pemohon bernama/domain mirip meminta admin terakhir | support memproses recovery | bukti/checklist/keputusan Identity wajib, tanpa takeover otomatis |
| AC-PLATFORM-OPERATIONS-036 | BR-PLATFORM-OPERATIONS-014, BR-PLATFORM-OPERATIONS-018 | banding diajukan | status asli dilihat sebelum keputusan baru | tidak dibatalkan otomatis; source policy/putusan tetap menentukan |


<a name="alur-feat-platform-operations-007"></a>

### FEAT-PLATFORM-OPERATIONS-007 — Eskalasi, incident dan batas otomasi

Jika beberapa kasus mengarah ke gangguan yang sama, tautkan kasus ke insiden. Petugas bisa menelusuri dampak dan memeriksa efek tindakan otomatis yang statusnya belum pasti.

**Alur fitur**

```mermaid
flowchart TD
  A["Beberapa kasus menunjukkan gangguan"] --> B["Hubungkan laporan dan sumber dampak"]
  B --> C{"Eskalasi memenuhi aturan yang berlaku?"}
  C -->|Ya| D["Tunjuk penanggung jawab insiden"]
  C -->|Tidak| E["Lanjutkan penanganan kasus sesuai lingkup"]
```

- **Tujuan/sumber:** Eskalasi, incident dan batas otomasi; BP-12/13/17/19/20; BR-PLATFORM-OPERATIONS-016, BR-PLATFORM-OPERATIONS-017, BR-PLATFORM-OPERATIONS-019, BR-PLATFORM-OPERATIONS-029.
- **Fase/dependensi:** P1 manual/kendali dasar; otomasi/integrasi lanjutan hanya fase+policy BP-17, AI fase5; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Owner kasus/supervisor/owner domain/teknologi; tindakan otomatis hanya phase+guard sah. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Eskalasi owner domain; pertanyaan/tindak lanjut; incident affected-scope/recovery; clock policy; gate otomasi. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** escalation_id/from/to/purpose/question/source_refs/required_response, acknowledgement versus response/outcome, incident_id/affected_scope/evidence, clock_policy/calendar/timezone/pause_basis, phase/action_allowlist/approval/current guard; angka SLA tidak default. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Owner menilai batas kemampuan/risiko → pilih tujuan sah dan pertanyaan → simpan eskalasi/follow-up → owner domain jawab dengan source evidence → owner kasus menilai bantuan; teknologi mengesahkan recovery aplikasi terpisah.
- **Alternatif:** Tidak ada response tetap waiting/aging; incident lintas kasus memakai references scoped. P1 proses manual; automation plan boleh simulasi berlabel tanpa source effect.
- **Gagal/pemulihan:** Tujuan tidak eligible/policy clock/fase/guard belum ada menahan aksi bergantung. Sent/ack/snooze tidak menghentikan clock atau menutup issue. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** escalated/waiting-response/in-progress terpisah dari incident suspected/confirmed/recovery-referenced dan source obligation clock. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit routing/source/outcome; komunikasi affected scope minimum. Recovery aplikasi tidak menilai liability; AI tidak otomatis ban/accept/refund. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-037 | BR-PLATFORM-OPERATIONS-016 | kasus memerlukan owner domain berbeda | escalation sah dibuat | pertanyaan/source/owner/follow-up tercatat dan ack berbeda keputusan |
| AC-PLATFORM-OPERATIONS-038 | BR-PLATFORM-OPERATIONS-016 | tujuan belum merespons atau kehilangan hak | aging dilihat | pending/gap tetap tampak, bukan resolved dari sent/ack |
| AC-PLATFORM-OPERATIONS-039 | BR-PLATFORM-OPERATIONS-017 | incident aplikasi terkonfirmasi dan recovery evidence sah tersedia | teknologi menyatakan pulih | incident outcome terpisah dari sengketa kualitas/kontrak/payment |
| AC-PLATFORM-OPERATIONS-040 | BR-PLATFORM-OPERATIONS-019 | case waiting pelanggan dengan SLA policy belum disahkan | status diubah waiting | tidak otomatis pause clock atau membuat angka target |
| AC-PLATFORM-OPERATIONS-041 | BR-PLATFORM-OPERATIONS-029 | otomasi AI memutus ban/refund diminta pada MVP | gate dievaluasi | PHASE_NOT_ENABLED/POLICY_REQUIRED/denied sesuai sebab, source domain tidak berubah |
| AC-PLATFORM-OPERATIONS-042 | BR-PLATFORM-OPERATIONS-019, BR-PLATFORM-OPERATIONS-029 | clock/terms sah menentukan pause tertentu | owner mencatat eskalasi/snooze | clock hanya berubah dengan dasar yang sesuai, tidak dari label UI atau notifikasi |


<a name="alur-feat-platform-operations-008"></a>

### FEAT-PLATFORM-OPERATIONS-008 — Resolusi bantuan, close dan follow-up

Saat menutup tiket, catat masalah bantuan yang telah ditangani, buktinya dan tindak lanjut tersisa. Sengketa hasil atau tagihan yang masih terbuka tetap memiliki pemilik masing-masing.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas meninjau penutupan bantuan"] --> B["Periksa bukti tindakan dan jalur terkait"]
  B --> C{"Syarat resolusi kasus terpenuhi?"}
  C -->|Ya| D["Catat resolusi serta tindak lanjut tersisa"]
  C -->|Tidak| E["Pertahankan kasus dan pemilik tindakan"]
```

- **Tujuan/sumber:** Resolusi bantuan, close dan follow-up; BP-12/15/19/20; BR-PLATFORM-OPERATIONS-019, BR-PLATFORM-OPERATIONS-020, BR-PLATFORM-OPERATIONS-021, BR-PLATFORM-OPERATIONS-030.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Owner kasus/pemohon follow-up eligible; policy closure/reopen wajib. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Hasil bantuan; source refs/gap; resolusi; close reason; keberatan/reopen cycle; handoff terbuka. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** resolution_kind/output/source_refs/remaining_gap, owner/base_revision, closure_reason/policy/authority, open_actions/followup_owner, resolved_at/closed_at, reopen_reason/standing/cycle/original_refs; status hasil/payments tidak diedit di form. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Owner mencatat output/reason/bukti bantuan dan kewajiban terbuka → resolved sesuai minimum/policy → close administratif berotoritas → pemohon melihat hasil dan jalur follow-up eligible.
- **Alternatif:** Masalah belum tuntas atau source outcome unknown tetap pending; keberatan eligible membuat reopen/new linked cycle tanpa menghapus episode lama.
- **Gagal/pemulihan:** Owner dicabut/tidak ada policy closure wajib, minimum reason/output kosong atau conflict revision menahan close. Diam pelanggan bukan penerimaan hasil proyek. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** in-progress→resolved→closed; closed→reopened/new-follow-up hanya policy; task done/accepted/paid/NSM tetap domain mandiri. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit reason/outcome/open actions/cycle; pemberitahuan minimal dan follow-up sah. Failed delivery tidak memaksa reopen/mengulang source effect. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-043 | BR-PLATFORM-OPERATIONS-020 | output bantuan/reason/source dan minimum closure sah | owner meresolusi/menutup | resolved dan closed administratif tercatat terpisah dengan gap/follow-up |
| AC-PLATFORM-OPERATIONS-044 | BR-PLATFORM-OPERATIONS-020 | operator menutup case terkait hasil proyek | status proyek diperiksa | close tidak menandai accepted/paid/verified atau sukses kolaborasi |
| AC-PLATFORM-OPERATIONS-045 | BR-PLATFORM-OPERATIONS-019, BR-PLATFORM-OPERATIONS-020 | customer diam setelah workaround | close policy dievaluasi | diam tidak dipakai sebagai persetujuan mutu atau pengesahan terms |
| AC-PLATFORM-OPERATIONS-046 | BR-PLATFORM-OPERATIONS-021 | pihak eligible keberatan atas masalah berulang | follow-up dibuat | cycle/original refs dan histori tetap, tidak mengulang efek domain |
| AC-PLATFORM-OPERATIONS-047 | BR-PLATFORM-OPERATIONS-030 | owner dicabut dan ada kewajiban pending | close/reassign diminta | close tak sah ditolak dan gap/handoff ber-owner eligible terlihat |
| AC-PLATFORM-OPERATIONS-048 | BR-PLATFORM-OPERATIONS-020, BR-PLATFORM-OPERATIONS-021 | dua update resolusi dengan base lama | save bersamaan | konflik direkonsiliasi, alasan/hasil histori tidak ditimpa |


<a name="alur-feat-platform-operations-009"></a>

### FEAT-PLATFORM-OPERATIONS-009 — Effort, biaya pelayanan dan mutu

Catat usaha pelayanan pada kasus yang benar serta bedakan waktu terukur dari perkiraan. Dasar tersebut membantu menilai biaya layanan dan pekerjaan yang berulang.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas mencatat waktu aktivitas"] --> B["Periksa satuan, pekerjaan bersama dan tarif"]
  B --> C{"Dasar biaya dapat ditentukan?"}
  C -->|Ya| D["Hitung alokasi dan catat sumber"]
  C -->|Tidak| E["Tandai estimasi atau biaya belum diketahui"]
```

- **Tujuan/sumber:** Effort, biaya pelayanan dan mutu; BP-12/14/15/16/19/20; BR-PLATFORM-OPERATIONS-022, BR-PLATFORM-OPERATIONS-023, BR-PLATFORM-OPERATIONS-027, BR-PLATFORM-OPERATIONS-028.
- **Fase/dependensi:** P1 manual/kendali dasar; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Pelaksana/owner operasi/finance/pembaca metrik sesuai resource-purpose rights. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Catat effort; koreksi aktivitas; basis rate/allocation; backlog/aging/mutu; laporan berizin dengan coverage. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** activity/case/cycle/actor/source IDs, interval/unit/value/kind(actual|estimate|unknown), joint_work/overlap/dedup/allocation_basis, rate/currency/period/source, definition/cohort/window/timezone/cutoff/coverage/exclusions; value unknown berbeda0. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Pelaksana mencatat effort berdasarkan aktivitas → owner meninjau overlap/joint allocation → finance basis biaya sah → report definisi/coverage/cost unknown dan mutu → hasil menjadi bahan usulan otomasi/perluasan.
- **Alternatif:** Rate tidak ada effort tetap berguna tetapi cost unknown; joint activity dialokasikan eksplisit. Biaya lintas currency/periode tak comparable ditampilkan terpisah.
- **Gagal/pemulihan:** Denominator0 undefined; filtered/unavailable tidak menjadi0; tidak menghitung closed tickets sebagai activated/NSM/paid retention atau effort sebagai invoice. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** effort draft/recorded/corrected; report as-of partial/complete/unknown sesuai source, bukan policy harga produksi. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit koreksi dan source basis; ekspor mengikuti current rights. Ringkasan operasi bukan bukti wawancara/pilot/performa aplikasi teruji. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-049 | BR-PLATFORM-OPERATIONS-022 | effort actual/estimate/unknown dicatat | owner menyimpan | kind/unit/source terpisah, unknown bukan0 dan elapsed berbeda active labor |
| AC-PLATFORM-OPERATIONS-050 | BR-PLATFORM-OPERATIONS-022, BR-PLATFORM-OPERATIONS-023 | satu activity joint melibatkan banyak child/interval overlap | laporan diolah | basis dedup/allocation eksplisit, tidak menggandakan cost diam-diam |
| AC-PLATFORM-OPERATIONS-051 | BR-PLATFORM-OPERATIONS-023 | rate/currency/basis biaya belum cukup | cost report dihitung | effort tampil tetapi cost unknown, bukan gratis atau invoice |
| AC-PLATFORM-OPERATIONS-052 | BR-PLATFORM-OPERATIONS-028 | data backlog filtered/coverage parsial atau denominator0 | dashboard dibuka | scope/cutoff/exclusions/unknown tampak dan rasio0 denominator undefined |
| AC-PLATFORM-OPERATIONS-053 | BR-PLATFORM-OPERATIONS-027 | banyak onboarding case closed/signup tanpa source kolaborasi | activation/NSM ditampilkan | tidak dihitung aktivasi/sukses; BP-16 source unik wajib |
| AC-PLATFORM-OPERATIONS-054 | BR-PLATFORM-OPERATIONS-027, BR-PLATFORM-OPERATIONS-028 | perbaikan efisiensi diusulkan dari metrik | produk meninjau | baca mutu/reopen/backlog/coverage bersama effort, tanpa target/pilot fiktif |


<a name="alur-feat-platform-operations-010"></a>

### FEAT-PLATFORM-OPERATIONS-010 — Audit, komunikasi, histori dan ekspor

Sebelum mengirim pembaruan kasus, pilih informasi yang boleh diterima masing-masing pihak. Riwayat komunikasi menunjukkan isi, tujuan dan waktu pengiriman.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menyiapkan pembaruan kasus"] --> B["Pilih isi, penerima dan hak terkini"]
  B --> C{"Penerima boleh melihat rincian?"}
  C -->|Ya| D["Kirim isi berizin dan catat pengiriman"]
  C -->|Tidak| E["Redaksi atau tahan komunikasi"]
```

- **Tujuan/sumber:** Audit, komunikasi, histori dan ekspor; BP-07/12/13/17/18/19; BR-PLATFORM-OPERATIONS-002, BR-PLATFORM-OPERATIONS-024, BR-PLATFORM-OPERATIONS-025, BR-PLATFORM-OPERATIONS-026, BR-PLATFORM-OPERATIONS-029.
- **Fase/dependensi:** P1 manual/kendali dasar; otomasi/integrasi lanjutan hanya fase+policy BP-17, AI fase5; BUS§2–6 dan source domain pada metadata; policy terkait DEC-039–041. Fitur bukan mandat melewati fase atau legal review.
- **Aktor/akses/prasyarat/pemicu:** Owner sumber/auditor/operator delivery/pemohon ekspor sesuai hak. Actor teridentifikasi, context/standing/current rights sah, resource/source revision tersedia untuk aksi bergantung. Pemicu permintaan/kejadian source berizin atau follow-up, bukan setiap callback dipercaya.
- **Layar/aksi:** Timeline berizin; hasil aksi/source certainty; antrean rekonsiliasi; delivery state; permintaan ekspor/history. OPS-07 menentukan state kosong/loading/sukses/error; aksi hanya yang sah pada context/state; denied tidak menampilkan resource privat.
- **Data/field/validasi:** logical_action/case/source/base/policy revisions, actor/context/authority/outcome/effective/recorded time, certainty, recipient/purpose/payload_scope, delivery/export_request/status/current_rights_check/retention_basis/redaction; tanpa secret/raw case lintas tenant. Nilai client divalidasi, state/actor/time otoritatif dari sumber; expected revision dan logical action wajib pada mutasi applicable.
- **Alur normal:** Aksi penting divalidasi hak/versi/gate → source outcome/audit dicatat konsisten → UI tampil konfirmasi dengan ID/revisi → notifikasi/ekspor diproses terpisah dengan pemeriksaan hak saat serah → histori sesuai dasar.
- **Alternatif:** Hak penerima berubah, kirim ringkasan aman/tahan konten; source unknown masuk rekonsiliasi sebelum retry. Histori boleh minimum/redacted sesuai kebijakan.
- **Gagal/pemulihan:** Audit wajib gagal/unknown tidak dianggap success; callback lama ditolak; logical ID sama payload berubah konflik; arsip/paid tidak mengalahkan revoke. OPS-03/04 berlaku pada retry/conflict; source unavailable bukan daftar kosong. Tanpa source certainty, UI pending dan langkah reconcile.
- **Status/keluaran:** source effective versus applied; delivery queued/sent/failed/withheld; export requested/reviewed/prepared/delivered/denied terpisah; tidak menjanjikan atomic lintas modul. Output selalu ID/revisi/reason/gap dan source refs yang boleh dilihat.
- **Efek/notifikasi/audit:** Audit akses/putusan/delivery/export terpisah; retry pengiriman tidak mengulang keputusan domain. Tidak menjanjikan menghapus salinan luar yang sah diunduh. Audit actor/context/authority/source/policy/reason/effective+recorded time; current rights dicek saat pesan/ekspor diserahkan, bukan hanya saat antre.
- **Batas/keputusan:** DEC-039–041 serta keputusan domain tetap OPEN. Tidak ada harga/SLA/waktu retensi/kuorum/kanal/API/mitra atau hasil pilot diputuskan dalam spesifikasi.

| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-055 | BR-PLATFORM-OPERATIONS-024 | aksi penting sah dan audit/source dapat dipastikan | save selesai | ID/revisi/outcome tersimpan dan success hanya untuk hasil yang pasti |
| AC-PLATFORM-OPERATIONS-056 | BR-PLATFORM-OPERATIONS-024 | respons source/audit tidak pasti | operator retry | reconcile logical ID/source dahulu, bukan menggandakan source effect |
| AC-PLATFORM-OPERATIONS-057 | BR-PLATFORM-OPERATIONS-025 | delivery gagal setelah keputusan sah | pengiriman diulang | hanya delivery diulang, putusan/status domain tidak diduplikasi |
| AC-PLATFORM-OPERATIONS-058 | BR-PLATFORM-OPERATIONS-002, BR-PLATFORM-OPERATIONS-025, BR-PLATFORM-OPERATIONS-026 | grant dicabut sesudah ekspor diminta | file akan diserahkan | current rights/purpose diperiksa dan konten tak sah ditahan |
| AC-PLATFORM-OPERATIONS-059 | BR-PLATFORM-OPERATIONS-026 | case diarsipkan atau customer paid/pernah assigned | histori privat dibuka | retensi/redaksi/current rights tetap berlaku, bukan izin abadi |
| AC-PLATFORM-OPERATIONS-060 | BR-PLATFORM-OPERATIONS-024, BR-PLATFORM-OPERATIONS-029 | callback versi lama atau aksi tanpa fase/guard | update turunan diproses | tidak overwrite source baru atau menjalankan otomasi di luar fase |

## 4. AC lintas fitur
Berlaku pada fitur terkait termasuk read/source action/worker/callback/delivery/export; tidak menggantikan AC khusus.
| AC-ID | BR sumber | Given | When | Then |
|---|---|---|---|---|
| AC-PLATFORM-OPERATIONS-061 | BR-PLATFORM-OPERATIONS-002, BR-PLATFORM-OPERATIONS-011, BR-PLATFORM-OPERATIONS-026 | pemohon/admin/member/payer/operator assigned tanpa mandate/grant resource tujuan | read/write/action/export lintas domain dicoba | akses ditolak; case/paid/owner assignment tidak menciptakan membership/mandat/grant atau mengubah accepted/paid/ownership/Trust |
| AC-PLATFORM-OPERATIONS-062 | BR-PLATFORM-OPERATIONS-024, BR-PLATFORM-OPERATIONS-030 | aksi bersaing, retry unknown atau callback stale | worker/operator memproses efek | recheck source revision/current authority; satu efek logis, conflict/unknown direkonsiliasi tanpa overwrite; revoke tidak menunggu projection |
| AC-PLATFORM-OPERATIONS-063 | BR-PLATFORM-OPERATIONS-020, BR-PLATFORM-OPERATIONS-027, BR-PLATFORM-OPERATIONS-028 | case closed/recovery/help delivered/report/appeal/payment/checklist complete | agregat outcome diperbarui | dimensi source tetap terpisah dan NSM hanya source unique collaboration memenuhi BP-16, tidak menghitung case/phase/retry sebagai sukses |
| AC-PLATFORM-OPERATIONS-064 | BR-PLATFORM-OPERATIONS-013, BR-PLATFORM-OPERATIONS-019, BR-PLATFORM-OPERATIONS-026, BR-PLATFORM-OPERATIONS-029 | policy minimum/otoritas/retensi/clock/method/fase wajib belum ada | aksi bergantung dijalankan | POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE/denied sesuai sebab; intake bantuan sah boleh recorded dengan gap, bukan semua default gratis/aktif/approved |
| AC-PLATFORM-OPERATIONS-065 | BR-PLATFORM-OPERATIONS-010, BR-PLATFORM-OPERATIONS-012, BR-PLATFORM-OPERATIONS-025, BR-PLATFORM-OPERATIONS-026 | private reporter/source/terms/file dan hak penerima berubah | notifikasi/log/export/reuse disusun atau diserahkan | minimum purpose/audience/current rights/redaction berlaku, payload privat tidak dibocorkan dan delivery gagal tidak mengulang keputusan |
| AC-PLATFORM-OPERATIONS-066 | BR-PLATFORM-OPERATIONS-022, BR-PLATFORM-OPERATIONS-023, BR-PLATFORM-OPERATIONS-024, BR-PLATFORM-OPERATIONS-028 | list empty sah, loading, scope filtered, source unavailable, conflict atau denominator0 | layar/load/save/report diproses | state dibedakan; success hanya ID/revisi tersimpan, unknown bukan0, rasio denominator0 undefined, input privat revoked tidak dipertahankan di tampilan/cache |

## 5. Kontrak data, ordering dan hak
Case/cycle menjadi source koordinasi; domain_refs/source_revision/effect certainty bukan field status domain yang bebas diedit. Incident/restriction/appeal punya source owner; assignment mendefinisikan tanggung jawab bukan ACL. Effort/cost definisi terpisah dari tagihan. Delivery/export memiliki lifecycle dan recheck hak saat serah. Histori/audit mengikuti retensi/redaksi; akses parent, admin, project, paid atau assignment tidak otomatis akses child/reporter/source.

Urutan konseptual: actor/context/purpose → current authority/standing/resource rights → policy/fase minimum → expected source revisions/coverage → validasi domain gate → simpan source outcome dan audit konsisten → tampil certainty → proyeksi/delivery terpisah dengan rights recheck. Revoke membatasi akses baru sebelum projection selesai; source effective berbeda applied. Hak hilang pada request lama tidak memberi hak lewat cache/worker. Tidak memilih DB/locking/broker/framework, tidak mengklaim transaksi global/realtime mutlak.

Race yang perlu diuji: assign-revoke, dua reassign, resolved-reopen, restriction-appeal-correction, effect-projection-callback lama, effort correction-report cutoff, export-revoke, source unknown-retry. Reconcile membandingkan ID/source/version/outcome, bukan mengulangi setiap request yang timeout. Notifikasi gagal dipulihkan terpisah dari aksi source, disclosure minimum.

## 6. Fixture dan simulasi sebelum implementasi
1. A koordinator, B teknologi, C implementasi, D independen BP-11: hanya ilustrasi, bukan pelanggan/pilot. Pihak member/admin tanpa mandate/grant, operator assigned tanpa source access, revoked owner, finance-read-only, reviewer konflik, private reporter/child.
2. Policy fixture dipilih eksplisit untuk intake/closure/standing/priority/clock/reopen, restriction/appeal, effort/allocation/retensi. Policy fixture untuk uji bukan approval produksi; bila minimum tidak ada verifikasi POLICY_REQUIRED. Tidak ada nilai numerik produksi rekaan.
3. Intake minimum lengkap/tidak lengkap, bukti source unavailable, duplicate reports lintas organisasi. Missing source dipisahkan dari zero/empty/verified.
4. Onboarding draft/shortlist/known partner/independent D: operator tidak menandatangani atau menerima pekerjaan. Check source peluang/Join/Trust/Commercial tetap tidak berubah dari help status.
5. Waiting-information/escalated/unassigned, clock pause dengan/tanpa terms, closed dengan open obligations, keberatan eligible/tidak eligible/reviewer konflik.
6. Restriction scope sempit/urgent tanpa policy/effect belum applied; koreksi/restore dengan grant terminal terpisah. Reporter privacy/current source rights pada review dan delivery.
7. Effort actual/estimate/unknown, joint labor/elapsed/overlap, rate missing, currency/periode tak comparable, correction as-of; denominator0, filtered cohort, unavailable source, cancelled/in-review collaboration BP-16.
8. Logical ID duplicate same/different payload, lost outcome/audit mandatory failure, source stale/callback ordering, dua assignment dan revoke saat save/delivery/export. Hanya satu source effect logis, tak menutup case demi menyembunyikan gap.

## 7. Keputusan dan kesiapan
DEC-039 menentukan taxonomy/minimum/owner/clock/escalation/closure/reopen; DEC-040 restriction/standing/bukti/pemisahan reviewer/recovery/data disclosure; DEC-041 effort/cost/mutu/unit/basis/cohort/automation gates. Pemilik fungsi produk/operasi/teknologi/Trust/Identity/finance/pemilik informasi sesuai domain, individu/kuorum belum dipilih. Rekomendasi BUS§9 bukan keputusan. Ketergantungan lintas modul/delivery dan pendalaman41/rekonsiliasi43–45 tetap terbuka.

Semua66 AC spesifikasi, BELUM DIEKSEKUSI. 30 BR punya AC langsung;24 skenario bisnis dipetakan di [traceability](../00-governance/traceability.md). Tiada coding aplikasi, customer validation, external contact, penerbitan invoice/charge/refund/publikasi data atau putusan kasus nyata dilakukan. Berikutnya bisnis Insights sesi23, setelah sesi21–22 tersimpan; keseluruhan belum siap ditinjau final/approved.

## Pendalaman41 —17 November2026
[Review lengkap](../00-governance/reviews/41-platform-operations.md):66 baris review/10 area,12 fixture dan5 gap,ownership/case/authority/moderasi/escalation/closure/effort/metrics. Baseline BR/FEAT/AC tidak diubah;semua reviewed-design/not-run,bukan actual software tests/approval.
Assignment/owner/perangkapan fungsi bukan resource grant ataubusiness mandate. Intake gap bukan laporan palsu/terbukti,duplicate case links tidakmerge hak source,close administratif tidak menutup kewajiban domain. Urgent bukan bypass,banding/recovery perlu standing/eligible reviewer/Identity proof;liftrestriction tidak revive terminalgrants. Activity/active labor/elapsed/joint overlap/case refs/rate allocation danactual-estimate-unknown terpisah;missing bukan0,closecount bukan activation/NSM.
Source effect/projection/delivery/current rights dipisah;unknown source/audit reconcile memakai logical action/current revision sebelum retry. Denominator0 undefined,source filtered/unknown bukan0 atautotal network. Policy minimum/phase belum ada menahan aksi bergantung,tanpa SLA/retention/harga/weights/legalbasis/model/vendor/partner rekaan.
DEC039–041 terkait dansemua44 keputusan tetap OPEN. Pendalaman draf selesai setelahsave/verify;next42 Insights,sesi43–45 danpersetujuan pemilik tetap perlu.
