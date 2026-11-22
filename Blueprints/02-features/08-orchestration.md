# SPEC-ORCHESTRATION — Dependensi, kesiapan input dan koordinasi lintas pihak

Mulai dari [contoh alur bisnis](../01-business/08-orchestration.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-ORCHESTRATION |
| Status | review-ready sebagai draf spesifikasi sesi16; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 13 November 2026, kelanjutan manual atas instruksi pengguna |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; BP-06 §6.4, BP-07/08/09/11/12/13/16/17 terutama |
| Aturan sumber | [BUS-ORCHESTRATION](../01-business/08-orchestration.md) §6/10/11;26 BR/20 SC, blob 6ffd19709602352ce00bf9f1b81fa628c0c1748a |
| Snapshot main dibaca | 568e4f03d5091673832bb5c7b6e6060aa626087e |
| Fondasi aktual | [Identity](01-identity.md) C-01–08; [Join](04-join.md) J-01–08; [Agreement](05-agreement.md) G-01–08 dan fitur003/004/007–010; [Workspace](06-workspace.md) W-01–08 dan fitur003/004/007/008/010; [Acceptance](07-acceptance.md) ACC-01–08 dan fitur004/007–010 |
| Revisi fondasi | Identity 7bb099d302d336a218be842dc1b1234da55b1620; Join 9bd1630f205fd5b186166cbbd0d0574b71e28678; Agreement d7526474d63c769a1946191bc4bac20bd2fd9a90; Workspace c20a4ea7fff9a1b9652fa3a489cedb83d085f44a; Acceptance 21650c7c34261bb6a412e988941f0278119bf1d8 |
| Cakupan |10 fitur substantif,60 AC khusus+6 bersama=66; seluruh26 BR punya AC langsung,20 SC dipetakan |
| Fase | P1 dependensi/serah terima sederhana/manual; P2 peringatan/perubahan lengkap; engine SLA/workflow/integrasi fase4; AI/intelijen/otomasi terbatas fase5 sesuai BP-13/17 |
| Dependensi planned | Trust/Commercial/Platform Operations/Insights; domain-model/access-data/integrations-events/quality-operations dan delivery |
| Keputusan OPEN | [DEC-030/031/032](../00-governance/decisions.md), terkait DEC-006/007/008/009/020/023/026/027/028/029; tidak ada approval baru |

## 1. Cara membaca dan batas sumber
**B** adalah arah blueprint dan sumber BR pada BUS; **U** adalah desain turunan untuk ditinjau; **A** adalah ilustrasi. Seluruh field, nama layar/status, kode alasan, policy fixture dan formula operasional di sini U. Hanya pemilik mengesahkan; diam bukan persetujuan. Tidak mengubah blueprint, menambah coding aplikasi, mengarang wawancara/harga/SLA/retensi/legalitas/vendor/integrasi atau validasi pelanggan.

Orchestration **membaca, memproyeksikan dan mengoordinasikan**. Agreement memiliki komitmen/baseline/perubahan; Workspace pelaksanaan/receipt; Acceptance putusan mutu; Identity/Join mandat/grant/partisipasi. Penetapan sumber domain tidak diduplikasi sebagai putusan kedua di graph.

Keanggotaan organisasi, pihak peserta, aktor wakil, mandat bisnis, assignment dan akses resource berbeda. Work done, submission acknowledged, input receipt, hasil accepted, kesiapan penerus, perubahan effective, projection applied, alert acknowledged dan pembayaran tetap terpisah. Ready tidak universal mensyaratkan accepted: condition per relasi yang sah menentukan kebutuhan, dengan izin penggunaan yang benar.

### Fase dan pelaksanaan AC
P1 menyediakan pencatatan/serah terima/tinjauan sederhana, bukan engine kompleks wajib. AC fitur007 dan009 yang memerlukan engine/rule dievaluasi kelak dalam fixture fase yang dinyatakan enabled; bukan bukti fitur produksi kini tersedia. P2 dan roadmap fase4 saling menjelaskan pendalaman; prioritas produk P1/P2 tidak disamakan nomor fase roadmap. AI/skor universal/pembayaran kompleks tidak menjadi gate MVP. Menulis spesifikasi lanjutan tidak memajukan fase tanpa persetujuan.

## 2. Kontrak ORC-01–ORC-08 berlaku untuk SETIAP fitur
| ID | Perilaku bersama |
|---|---|
| ORC-01 | Cek actor/party/konteks, membership jika mewakili organisasi, mandat tindakan/scope, partisipasi dan grant resource/tujuan pada baca/cari/preview/mutasi/proses/delivery/serah ekspor. Parent/assignment/admin/payer/edge bukan hak child atau otoritas hasil. Revoke efektif menolak tindakan berikutnya walau proyeksi lama; sumber hak tidak terbukti menahan aksi bergantung. |
| ORC-02 | Mutasi membawa object/base/source_revision dan logical_action_id; cek ulang hak/versi saat efek. ID/payload sama satu efek logis, ID sama isi berbeda konflik. Audit keputusan penting konsisten; audit wajib gagal bukan sukses. Timeout unknown → SAVE_UNCONFIRMED dan rekonsiliasi sumber/ID sebelum retry; stale callback tidak overwrite. Tidak menjanjikan transaksi lintas modul atomik. |
| ORC-03 | Audit aman actor/party/resource/scope/action/base/source/policy revision, basis otoritas/izin, effective_at/recorded_at, logical action/attempt, hasil/alasan/source effect. Histori atribusi tetap saat orang/party berubah; hindari token/kredensial/payload privat bebas. Retensi/ukuran/umur ID belum ditetapkan. |
| ORC-04 | Notifikasi delivery queued/sent/failed terpisah dari domain/episode/ack/attempt. Recipient/current rights dicek saat kirim dan konten dibuka; ringkasan minimum/rujukan aman. Gagal kirim tidak membatalkan putusan sah; retry pesan bukan retry domain. Tidak ada fallback menghubungi pihak luar tanpa instruksi. Kanal DEC-009/031 OPEN. |
| ORC-05 | Setiap layar mempunyai empty sah beserta aksi yang boleh, loading/belum tahu, success dengan ID/revisi tersimpan, validation per field, denied aman, conflict, source unavailable dan save unconfirmed. Source unavailable bukan empty/0/ready/breach. Konflik muat basis berizin/tinjau diff/reconcile, bukan overwrite. Draft lokal dipertahankan hanya selama hak sah; revoke tidak mempertahankan konten privat lewat cache. |
| ORC-06 | Policy minimum/required set/condition/clock/kuorum/batas/retensi belum dipilih → POLICY_REQUIRED pada aksi bergantung; fase belum tersedia → PHASE_NOT_ENABLED; sumber tak dapat diperiksa → DEPENDENCY_UNAVAILABLE. Aktor/waktu/status otoritatif dari sumber sistem, zona/urutan/cutoff eksplisit. T simbolik memerlukan semantik sebelum/tepat/sesudah fixture, bukan angka produksi rekaan. |
| ORC-07 | Proyeksi terikat ID/unit/scope/versi/basis/condition dan coverage; current v2 tidak diam-diam mengganti bukti v1. Duplicate/stale tidak menurunkan sumber; koreksi tertaut dengan dampak berizin. Validasi graph applicable tidak hanya subset pemirsa; output path privat tetap disaring. Gagal menilai tidak dipaksa ready atau compliant. |
| ORC-08 | Fitur hanya mengubah objek miliknya; aksi domain lain berupa rujukan berotoritas. Effective source berbeda applied projection; aksi perlu basis baru ditahan saat belum rekonsiliasi. Done/receipt/ack/SLA breach/close/arsip tidak auto-accept/pay/ubah komitmen/score/publikasi/ownership. Pause/disable tidak menghapus efek sah yang sudah terjadi; compensation bisnis kembali pada pemilik domain. |

Kode alasan konseptual, bukan API/HTTP/schema final. Batas field/file/presisi/kuota/rate/retry/retensi/kalender belum disahkan, bukan unlimited. AC061–066 menguji kontrak bersama untuk seluruh fitur yang applicable; AC khusus tetap diperlukan dan tersedia per kartu di bawah.

## 3. Inventaris fitur dan AC
| ID | Fitur | AC khusus | Fase |
|---|---|---|---|
| FEAT-ORCHESTRATION-001 | Register dependensi dan kondisi | AC-ORCHESTRATION-001–006 | P1/MVP dependensi sederhana |
| FEAT-ORCHESTRATION-002 | Graph sah dan hak akses | AC-ORCHESTRATION-007–012 | P1 relasi sederhana dan validasi; graph/eksplorasi lanjutan P2 |
| FEAT-ORCHESTRATION-003 | Readiness dan serah terima input | AC-ORCHESTRATION-013–018 | P1 dependensi/receipt sederhana; kombinasi lanjutan hanya setelah policy dipilih |
| FEAT-ORCHESTRATION-004 | Jadwal, keterlambatan dan dampak | AC-ORCHESTRATION-019–024 | P1 tampilan sederhana/tinjauan manual; propagasi/analisis lengkap P2 dan fase4 |
| FEAT-ORCHESTRATION-005 | Kasus hambatan dan tindak lanjut | AC-ORCHESTRATION-025–030 | P1 manual terstruktur; eskalasi kompleks setelah policy/fase |
| FEAT-ORCHESTRATION-006 | Peringatan, pengiriman dan respons | AC-ORCHESTRATION-031–036 | P1 catatan/tindak lanjut sederhana dan manual; engine warning/dedup/escalation lengkap P2/fase4 |
| FEAT-ORCHESTRATION-007 | Ketentuan dan penilaian SLA | AC-ORCHESTRATION-037–042 | P1 rujukan ketentuan yang disepakati; engine SLA/clock/assessment otomatis fase4, bukan syarat MVP |
| FEAT-ORCHESTRATION-008 | Perubahan dan disposisi dependensi | AC-ORCHESTRATION-043–048 | P1 usul/perubahan/disposisi sederhana/manual; propagasi lengkap P2/fase4 |
| FEAT-ORCHESTRATION-009 | Aturan otomasi, percobaan dan rekonsiliasi | AC-ORCHESTRATION-049–054 | Spesifikasi batas tersedia sekarang; workflow/integrasi fase4, AI/intelijen/otomasi terbatas fase5; bukan otomasi aktif P1 |
| FEAT-ORCHESTRATION-010 | Operasi, histori, ekspor dan metrik | AC-ORCHESTRATION-055–060 | P1 histori/bantuan/ekspor/metrik dasar; analitik otomasi/SLA mendalam mengikuti fase |


<a name="alur-feat-orchestration-001"></a>

## FEAT-ORCHESTRATION-001 — Register dependensi dan kondisi

Nyatakan pekerjaan mana yang menunggu masukan apa, dari siapa dan pada versi berapa. Hubungan yang lengkap membantu penerima mengenali kapan syarat mulai terpenuhi.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator mengusulkan dependensi"] --> B["Tentukan pekerjaan asal, tujuan dan kondisi"]
  B --> C{"Dasar versi dan otoritas lengkap?"}
  C -->|Ya| D["Catat hubungan efektif sesuai persetujuan"]
  C -->|Tidak| E["Pertahankan usulan dan lengkapi referensi"]
```

Sumber: BP-06 §6.4; BP-07/09/11/13; BR-ORCHESTRATION-001, BR-ORCHESTRATION-002, BR-ORCHESTRATION-004; BUS§6/10/11.
Fase: P1/MVP dependensi sederhana. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menetapkan relasi input antaraktivitas yang punya identitas, condition dan dasar sah, sehingga peserta mengetahui apa yang harus tersedia tanpa mengubah komitmen sumber. Batas kebijakan: DEC-030/006/021/024/027: minimum, unit, required authority dan condition; tidak ada role/kuorum default. |
| Dependensi / prasyarat | Identity/Join: konteks/mandat/grant; Agreement paket/baseline/condition; Workspace identitas activity/result; fitur002 memvalidasi graph. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Koordinator/pemilik asal-penerus dengan mandat tindakan dan hak kedua scope. Pembaca hanya relasi/metadata berizin; bukan semua anggota organisasi. Aktivasi perlu sumber persetujuan pihak yang ditetapkan. |
| Pemicu / alur normal | 1. Buka Daftar dependensi pada kolaborasi/proyek berizin. 2. Pilih aktivitas/hasil asal dan penerus beserta unit/versi. 3. Isi kebutuhan/tujuan input, condition dan owner masing-masing; tautkan baseline serta pihak pengesah. 4. Simpan proposed dan tinjau checklist referensi/otoritas/graph. 5. Ajukan aktivasi; sistem memeriksa sumber persetujuan, versi dan akses terkini lalu menyimpan effective revision atau gap. 6. Detail menampilkan ID/revisi/dasar dan tautan sumber berizin. |
| Alternatif | Draft persiapan boleh belum lengkap tetapi gap jelas; tidak dapat effective. Cross-project hanya bila dasar sharing/hak kedua sisi tersedia. Condition input-receipt dan accepted-result adalah pilihan eksplisit, bukan saling mengganti. Perubahan relasi effective dirujuk fitur008/Agreement; jangan edit in-place. |
| Gagal / konflik / retry | From/to hilang/scope tidak cocok → INVALID_INPUT; condition/required approval belum dipilih → POLICY_REQUIRED. Baseline berubah setelah review → VERSION_CONFLICT, muat versi terbaru dan tinjau ulang. Sumber tidak dapat diperiksa → DEPENDENCY_UNAVAILABLE; simpan unknown diperiksa ID aksi sebelum retry. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Daftar dengan scope/status/owner/gap dan filter berizin; form Tambah dependensi; detail Dasar & kondisi; checklist Aktivasi; aksi simpan usul, ajukan, buka sumber, minta perubahan. Empty sah menawarkan tambah sesuai hak; loading tidak ditampilkan sebagai nol relasi. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | Wajib untuk aktivasi: collaboration_id/project_scope, from_ref dan to_ref (jenis/ID/unit/version), owner_party/actor kedua sisi, input_purpose, condition_kind/condition_ref, basis_id/revision, required_authority_refs, base_revision dan logical_action_id. Note opsional, bukan approval. ID/status/effective_at dari sumber sistem. Referensi harus ada dan scope/versi cocok; nama sama tidak cukup; minimum/ukuran field final DEC-030/032. |
| Status / invariant | proposed → effective hanya basis/otoritas sah; pending change mempertahankan versi lama; source unavailable bukan effective. Relasi tidak membuat mandat/grant, task atau decision Acceptance. |
| Efek / notifikasi / audit | Audit intent/versi/basis/aktor/hasil; permintaan tinjauan kepada pihak berhak memakai rujukan minimum. Delivery gagal tidak mengulang aktivasi. Output edge revision ke evaluator berupa source reference; komitmen tetap Agreement. |
| Keputusan terbuka | DEC-030/006/021/024/027: minimum, unit, required authority dan condition; tidak ada role/kuorum default. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur001
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-001 | BR-ORCHESTRATION-001, BR-ORCHESTRATION-002, BR-ORCHESTRATION-004 | **Given** basis b1, from/to dan condition sah serta persetujuan yang diwajibkan tersedia. **When** wakil berwenang mengaktifkan usul versi e1. **Then** edge effective e1 tersimpan dengan identitas/versi/tujuan dan sumber b1; task, acceptance dan komitmen sumber tidak dimutasi. |
| AC-ORCHESTRATION-002 | BR-ORCHESTRATION-002 | **Given** asal dan tujuan mempunyai nama sama tetapi ID/scope berbeda atau referensi versi hilang. **When** pengguna mencoba mengaktifkan relasi dari nama saja. **Then** aktivasi ditolak dengan gap referensi, tanpa menebak kecocokan atau memberi scope lain. |
| AC-ORCHESTRATION-003 | BR-ORCHESTRATION-004 | **Given** condition atau pihak persetujuan wajib belum ditetapkan. **When** koordinator menyimpan usul lalu meminta aktivasi. **Then** usul tercatat proposed dengan gap dan aktivasi POLICY_REQUIRED; diam tidak menjadi approval. |
| AC-ORCHESTRATION-004 | BR-ORCHESTRATION-001, BR-ORCHESTRATION-004 | **Given** relasi effective e1 dan permintaan mengubah kondisi yang memengaruhi pihak lain. **When** koordinator mengubah kondisi. **Then** sistem membuat rujukan usul perubahan melalui Agreement/fitur008; e1 tidak ditimpa atau komitmen diganti langsung. |
| AC-ORCHESTRATION-005 | BR-ORCHESTRATION-002, BR-ORCHESTRATION-004 | **Given** relasi lintas proyek tanpa dasar sharing atau hak salah satu sisi. **When** aktor mengajukan aktivasi. **Then** tindakan ditahan dan keluaran tidak membocorkan metadata proyek tanpa hak atau membuat grant. |
| AC-ORCHESTRATION-006 | BR-ORCHESTRATION-004 | **Given** baseline b1 diganti b2 saat formulir aktivasi masih terbuka. **When** aktor mengirim permintaan berbasis b1. **Then** konflik versi meminta muat/tinjau ulang sumber; tidak memindahkan approval lama ke b2. |


<a name="alur-feat-orchestration-002"></a>

## FEAT-ORCHESTRATION-002 — Graph sah dan hak akses

Saat menambahkan hubungan antarpekerjaan, periksa arah dan kemungkinan siklus. Tampilkan hanya rincian yang dapat dibaca oleh pengguna dalam konteks tersebut.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengelola menambahkan hubungan"] --> B["Periksa arah, siklus dan hak atas simpul"]
  B --> C{"Relasi sah serta dapat ditampilkan?"}
  C -->|Ya| D["Simpan hubungan dan tampilkan cakupan sah"]
  C -->|Tidak| E["Tolak relasi bermasalah atau batasi tampilan"]
```

Sumber: BP-06 §6.4; BP-07/08/12/18; BR-ORCHESTRATION-003, BR-ORCHESTRATION-007, BR-ORCHESTRATION-024; BUS§6/10/11.
Fase: P1 relasi sederhana dan validasi; graph/eksplorasi lanjutan P2. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menampilkan dan memvalidasi hubungan prasyarat yang sah dengan batas informasi, termasuk mencegah siklus tersembunyi tanpa membocorkan graph privat. Batas kebijakan: DEC-030 graph/iterasi/validasi dan DEC-007/015/032 hak turunan/retensi; standar keamanan rinci sesi26/27. |
| Dependensi / prasyarat | Fitur001 sumber edge; Identity/Join otoritas/grant; Agreement kondisi/scope; pemilik informasi menentukan izin turunan. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pemirsa graph harus punya hak view pada resource/tujuan yang ditampilkan; pemilik relasi berwenang memperbaiki usul. Hak edit graph tidak otomatis approve komitmen. Validasi dapat menolak konflik privat secara aman tanpa memperluas akses. |
| Pemicu / alur normal | 1. Buka Peta dependensi sesuai scope. 2. Sistem membaca relasi/revisi dan coverage berizin. 3. Pemirsa memilih node/edge dan membuka dasar bila punya hak child. 4. Untuk usul perubahan, validator mengecek self-loop dan cycle pada graph prasyarat yang berlaku. 5. Pengelola meninjau konflik aman dan memperbaiki usul; hanya graph valid dengan basis/hak sah dipakai assessment. |
| Alternatif | Loop feedback bisnis dimodelkan sebagai iterasi/versi terpisah yang disepakati, bukan bypass cycle. Ringkasan privat hanya jika izin ringkasan tersendiri tersedia. Tidak ada hak ringkasan → gap aman, tanpa nama/path/count yang membocorkan. |
| Gagal / konflik / retry | Akses ditolak tampil generik aman; source hak/graph belum dapat dipastikan → assessment ditahan, bukan graph dianggap acyclic karena filter pemirsa. Dua aktivasi concurrent yang bersama membentuk cycle harus dicek terhadap revisi graph terkini; konflik menahan salah satunya. Tidak menjanjikan implementasi locking tertentu. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Peta/daftar relasi dengan versi/coverage, panel node/edge berizin, hasil Validasi, aksi buka sumber/perbaiki usul/tinjau iterasi. Empty sesuai cakupan hak dibedakan belum ada data dan data unavailable; loading tidak membenarkan aktivasi. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | Input scope, graph_revision, candidate_edge/base_revision, actor_context dan purpose. Output validation_result/reason, safe_conflict_reference, source_cutoff/coverage dan readable_refs. Siklus dievaluasi pada graph otoritatif applicable, bukan hanya subset layar; akses hasilnya tetap disaring. Batas/limit graph belum dipilih DEC-032. |
| Status / invariant | Usul valid belum otomatis effective; hasil invalid/unknown menahan aktivasi/evaluasi terkait. Permintaan akses tidak memberikan grant sendiri. Revisi graph berubah memerlukan validasi ulang. |
| Efek / notifikasi / audit | Audit pemeriksaan/pengubahan scope aman; notifikasi konflik hanya ke owner berhak dan tidak memuat jalur privat mentah. Tidak menambah hubungan publik atau mengubah reputasi peserta. |
| Keputusan terbuka | DEC-030 graph/iterasi/validasi dan DEC-007/015/032 hak turunan/retensi; standar keamanan rinci sesi26/27. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur002
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-007 | BR-ORCHESTRATION-003 | **Given** admin organisasi tidak mempunyai project grant atau mandat mengaktifkan edge. **When** ia membuka detail privat atau mencoba aktivasi. **Then** akses/tindakan ditolak tanpa grant baru atau detail privat meski ia admin/assignee. |
| AC-ORCHESTRATION-008 | BR-ORCHESTRATION-007 | **Given** asal dan tujuan menunjuk aktivitas/unit/versi yang sama. **When** usul divalidasi. **Then** self-dependency ditolak dan tidak masuk graph efektif. |
| AC-ORCHESTRATION-009 | BR-ORCHESTRATION-007 | **Given** graph prasyarat B→C→D berlaku. **When** usul D→B ditinjau. **Then** siklus ditahan tanpa menghapus edge lama; konflik hanya diungkap sebatas hak. |
| AC-ORCHESTRATION-010 | BR-ORCHESTRATION-007, BR-ORCHESTRATION-024 | **Given** salah satu path siklus bersifat privat bagi pengusul. **When** validasi usul dilakukan. **Then** validator tetap mendeteksi konflik pada graph applicable, namun respons tidak membocorkan nama/path/count privat tanpa izin. |
| AC-ORCHESTRATION-011 | BR-ORCHESTRATION-003, BR-ORCHESTRATION-024 | **Given** pemirsa memiliki izin proyek tetapi tidak izin child hasil B. **When** ia membuka graph atau mencoba preview melalui link node. **Then** child tetap restricted dan graph/link tidak memberikan akses atau menyalin preview dari cache. |
| AC-ORCHESTRATION-012 | BR-ORCHESTRATION-007 | **Given** dua usul dari revisi sama masing-masing tampak valid tetapi gabungannya membentuk cycle. **When** aktivasi diproses bersaing. **Then** cek ulang graph/current revision menahan konflik; tidak menyimpan graph efektif siklik dengan mengandalkan validasi layar lama. |


<a name="alur-feat-orchestration-003"></a>

## FEAT-ORCHESTRATION-003 — Readiness dan serah terima input

Jika B perlu berkas dari A, cocokkan versi, tanda terima dan izin penggunaannya. Setelah syarat itu lengkap, masukan B dapat dinyatakan siap.

**Alur fitur**

```mermaid
flowchart TD
  A["Penerima memeriksa masukan"] --> B["Cocokkan versi, tanda terima dan izin pakai"]
  B --> C{"Kondisi masukan terpenuhi?"}
  C -->|Ya| D["Nyatakan siap berdasarkan bukti"]
  C -->|Tidak| E["Tahan pekerjaan yang bergantung"]
```

Sumber: BP-06 §6.3/6.4; BP-09/11/13; BR-ORCHESTRATION-005, BR-ORCHESTRATION-006, BR-ORCHESTRATION-018; BUS§6/10/11.
Fase: P1 dependensi/receipt sederhana; kombinasi lanjutan hanya setelah policy dipilih. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menjawab apakah input versi tertentu boleh digunakan penerus menurut condition, coverage dan izin, sambil mempertahankan status mutu dan pembayaran terpisah. Batas kebijakan: DEC-030 condition/combined readiness; DEC-026/027/028/029 penggunaan hasil/koreksi; seluruh status evaluasi U. |
| Dependensi / prasyarat | Fitur001/002 edge/basis valid; Workspace work/manifest/result/receipt; Acceptance decision/correction bila condition memerlukan mutu; izin penggunaan dari sumber sah. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pemirsa yang berhak melihat assessment scope; receipt dicatat melalui Workspace oleh penerima berwenang. Orchestration tidak menerima hasil atas nama pemberi acceptance. |
| Pemicu / alur normal | 1. Buka Kesiapan input aktivitas penerus. 2. Sistem mematok edge effective, unit/versi, condition, required policy dan cutoff. 3. Ambil status work/submission/receipt/decision serta izin penggunaan dari sumber. 4. Evaluasi tiap kondisi dan tampilkan ready/not-ready/needs-assessment beserta alasan/coverage. 5. Tampilkan gabungan hanya bila kewajiban input/classification lengkap. 6. Aksi pengguna menautkan receipt/perbaikan sumber, bukan toggle ready bebas. |
| Alternatif | Jika condition secara sah memakai receipt v1 dan izin pakai tersedia, input dapat ready walau acceptance final terpisah. Bila condition memerlukan accepted v1, hanya decision sah scope v1 yang memenuhi. Alternate/optional/hard-soft yang belum diputus menghasilkan gap, bukan OR/AND rekaan. Koreksi/resubmission diproses sebagai reevaluation tertaut. |
| Gagal / konflik / retry | Done/ack tidak memenuhi accepted-condition; accepted tanpa izin penggunaan tidak cukup. Source unavailable/privat atau policy gabungan belum ada → needs-assessment aman. Stale event tak mengganti v1 dengan v2 atau menimpa assessment baru. Konflik receipt diarahkan ke sumber Workspace. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Panel status per dimensi, daftar input wajib/opsional/unknown, badge versi/cutoff/coverage, tombol buka condition/receipt/decision berizin, minta tindak lanjut. Empty tanpa required-set yang disahkan tidak menampilkan 'semua siap'; loading tetap belum diketahui. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | assessment_id, successor_ref/version, edge_revision, condition_ref, classification/policy_revision, source work/receipt/decision IDs+versions, usage_permission_ref, assessed_at/cutoff dan per_condition_outcome/reason/coverage wajib untuk kesimpulan. Nullable/unknown dinyatakan, bukan false/0. Owner/decision/receipt dari sumber bukan field status bebas pengguna. |
| Status / invariant | needs-assessment/not-ready → ready bila seluruh condition applicable yang ditetapkan sah; ready → needs-assessment/not-ready saat revoke/koreksi/gap. Re-evaluation tidak membuka task, menerima mutu, mengganti baseline atau menandai paid. |
| Efek / notifikasi / audit | Audit sumber versi dan perubahan hasil assessment; kirim rujukan perubahan kesiapan ke owner berhak melalui fitur006 sesuai fase. Koreksi memunculkan impact/owner, tidak rollback pekerjaan penerus otomatis. |
| Keputusan terbuka | DEC-030 condition/combined readiness; DEC-026/027/028/029 penggunaan hasil/koreksi; seluruh status evaluasi U. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur003
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-013 | BR-ORCHESTRATION-005 | **Given** condition efektif C mensyaratkan receipt input v1 dan izin penggunaan yang sah. **When** receipt v1 dari penerima berwenang tersedia. **Then** assessment input C ready dengan sumber receipt/izin, tanpa mengubah status mutu akhir B atau pembayaran. |
| AC-ORCHESTRATION-014 | BR-ORCHESTRATION-005 | **Given** condition C mensyaratkan accepted hasil v1. **When** task B done dan submission hanya acknowledged. **Then** assessment tidak ready berdasarkan kedua label tersebut dan tidak membuat decision accepted. |
| AC-ORCHESTRATION-015 | BR-ORCHESTRATION-005 | **Given** hasil v1 accepted tetapi izin penggunaan bagi C tidak ada atau dicabut. **When** assessment dijalankan. **Then** ready ditahan/diturunkan dengan reason aman; accepted bukan grant atau hak pakai. |
| AC-ORCHESTRATION-016 | BR-ORCHESTRATION-006 | **Given** input wajib A terpenuhi tetapi input B belum diklasifikasi dan kombinasi alternatif belum dipilih. **When** kesiapan gabungan diminta. **Then** needs-assessment/coverage gap ditampilkan, tanpa menganggap B optional atau menebak OR/AND. |
| AC-ORCHESTRATION-017 | BR-ORCHESTRATION-006 | **Given** sumber salah satu kondisi wajib tidak dapat diperiksa. **When** layar memuat ulang. **Then** status needs-assessment dibedakan dari not-ready/ready/empty; tidak menganggap semua input lengkap. |
| AC-ORCHESTRATION-018 | BR-ORCHESTRATION-018, BR-ORCHESTRATION-005 | **Given** C memakai v1 dan sumber sah mengoreksi hasil menjadi v2. **When** assessment menerima koreksi tertaut. **Then** dampak/versi dievaluasi ulang dengan histori v1 tetap; task/hasil penerus tidak otomatis reopened dan v2 tidak diwariskan tanpa basis. |


<a name="alur-feat-orchestration-004"></a>

## FEAT-ORCHESTRATION-004 — Jadwal, keterlambatan dan dampak

Jika perkiraan tanggal penyerahan bergeser, telusuri pekerjaan yang bergantung padanya. Pemilik jadwal memeriksa dampak sebelum menyepakati perubahan komitmen.

**Alur fitur**

```mermaid
flowchart TD
  A["Waktu penyerahan bergeser"] --> B["Telusuri pekerjaan turunan dan jadwal acuan"]
  B --> C{"Ada komitmen yang terdampak?"}
  C -->|Ya| D["Beritahu pemilik untuk menilai revisi"]
  C -->|Tidak| E["Catat perkiraan dan dasar perubahan"]
```

Sumber: BP-06 §6.4; BP-09/11/12/13/17; BR-ORCHESTRATION-008, BR-ORCHESTRATION-009, BR-ORCHESTRATION-010; BUS§6/10/11.
Fase: P1 tampilan sederhana/tinjauan manual; propagasi/analisis lengkap P2 dan fase4. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Membantu pihak terdampak membedakan jadwal yang disepakati, risiko prediksi dan keterlambatan aktual serta memilih follow-up yang beralasan. Batas kebijakan: DEC-031/026/023: kalender, batas T, sumber freshness/durasi dan eligibility dampak; keterbatasan estimasi terlihat. |
| Dependensi / prasyarat | Agreement baseline/effective change, Workspace local plan/actual, fitur001–003 graph/condition/coverage; kalender/policy sumber belum dipilih. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Koordinator/owner yang punya hak scope melihat dampak berizin; edit rencana lokal hanya sesuai otoritas Workspace, usul komitmen ke Agreement. |
| Pemicu / alur normal | 1. Buka Jadwal & dampak. 2. Pilih scope dan cutoff. 3. Sistem membedakan baseline committed, local plan, forecast dan actual berikut zona/versi. 4. Evaluasi overdue aktual hanya atas condition/batas/sumber yang sah; forecast risk tetap perkiraan. 5. Tinjau jalur applicable ke aktivitas penerus beserta owner dan asumsi. 6. Buat follow-up fitur005 atau usulkan perubahan fitur008; jangan menggeser komitmen langsung. |
| Alternatif | Durasi/calendar/lead time tidak ada → tampilan gap, masih boleh tinjau relasi sederhana/manual. Hasil pause/cancel diberi label sumber; bukan dianggap terlambat menurut clock yang belum disepakati. Estimasi yang dimasukkan owner wajib sumber/asumsi/versi; bukan tanggal komitmen. |
| Gagal / konflik / retry | Sumber stale/unavailable → tidak dinilai/coverage gap. Kalender/semantik batas T belum ditetapkan → POLICY_REQUIRED untuk klaim overdue yang bergantung. Jalur privat tidak ditampilkan lengkap atau diinferensikan kesalahan/kerugian. Konflik baseline memuat ulang, tidak overwrite tanggal. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Tabel/garis waktu konseptual empat dimensi waktu dengan label sumber/zona; panel jalur dampak dan asumsi, daftar aktivitas terhambat/owner; aksi filter cutoff, buka sumber, follow-up, usul perubahan. Loading berbeda no-risk; empty berizin bukan semua jadwal tepat. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | scope/cutoff, baseline_id/revision+committed_at, local_plan_revision, forecast/source/assumptions, actual/source timestamps, condition/edge_revision, calendar/timezone/policy refs, assessed_status, impacted_ref/owner/coverage. Tidak mengonversi zona/calendar atau menghitung critical path tanpa basis. Persentase probabilitas/kerugian tidak dihasilkan tanpa model/bukti disahkan. |
| Status / invariant | unassessed → actual-overdue/forecast-risk/not-overdue hanya jika input cukup; paused/cancelled tersendiri; forecast risk bukan breach atau committed change. Status assessment tidak mengubah jadwal sumber. |
| Efek / notifikasi / audit | Audit cutoff/assumptions/path dan sumber; follow-up/notifikasi hak efektif sesuai fitur005/006. Tidak ada penalti, perubahan reputasi, pembayaran atau reschedule otomatis. |
| Keputusan terbuka | DEC-031/026/023: kalender, batas T, sumber freshness/durasi dan eligibility dampak; keterbatasan estimasi terlihat. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur004
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-019 | BR-ORCHESTRATION-008 | **Given** baseline b1 dan forecast f1 berbeda dengan sumber/asumsi/zona tersedia. **When** koordinator meninjau jadwal. **Then** kedua dimensi dan aktual ditampilkan terpisah; f1 tidak mengubah committed date b1. |
| AC-ORCHESTRATION-020 | BR-ORCHESTRATION-009 | **Given** kondisi wajib belum terpenuhi, batas T dan semantik cutoff dipilih eksplisit dalam fixture sah. **When** assessment dijalankan pada cutoff melewati T. **Then** actual overdue ditampilkan dengan rule/bukti/cutoff yang dapat ditelusuri; bukan hanya prediksi. |
| AC-ORCHESTRATION-021 | BR-ORCHESTRATION-008, BR-ORCHESTRATION-009 | **Given** kalender/durasi atau aturan tepat T belum tersedia. **When** pengguna meminta proyeksi tanggal atau klaim overdue yang memerlukan aturan itu. **Then** hasil tidak dihitung dengan default rekaan, gap/policy-required terlihat. |
| AC-ORCHESTRATION-022 | BR-ORCHESTRATION-009 | **Given** sumber aktual B unavailable atau stale pada cutoff. **When** penilaian diminta. **Then** unassessed/coverage gap tampil tanpa klaim tepat waktu, pasti breach atau angka keterlambatan palsu. |
| AC-ORCHESTRATION-023 | BR-ORCHESTRATION-010 | **Given** jalur B→C→D efektif dan seluruh referensi yang ditampilkan berizin. **When** koordinator membuka dampak B. **Then** aktivitas/owner/sumber/versi/cutoff/asumsi ditunjukkan; jalur tidak menetapkan kesalahan tunggal atau penalti. |
| AC-ORCHESTRATION-024 | BR-ORCHESTRATION-010 | **Given** bagian jalur memuat pihak/hasil privat tanpa izin ringkasan. **When** pemirsa meninjau dampak. **Then** bagian itu tidak membocorkan nama/path/metadata; gap aman terlihat, tanpa inferensi kerugian atau auto-shift komitmen. |


<a name="alur-feat-orchestration-005"></a>

## FEAT-ORCHESTRATION-005 — Kasus hambatan dan tindak lanjut

Untuk pekerjaan yang tertahan, buka catatan hambatan dengan sumber masalah, penanggung jawab dan langkah pemulihan. Periksa kesiapan kembali sesudah tindakan diambil.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator membuka kasus hambatan"] --> B["Tetapkan pemilik dan tindakan pemulihan"]
  B --> C{"Bukti penyelesaian kondisi tersedia?"}
  C -->|Ya| D["Nilai ulang kesiapan pekerjaan"]
  C -->|Tidak| E["Pertahankan kasus dan tindak lanjut"]
```

Sumber: BP-06 §6.4; BP-08/11/12/19; BR-ORCHESTRATION-011, BR-ORCHESTRATION-019; BUS§6/10/11.
Fase: P1 manual terstruktur; eskalasi kompleks setelah policy/fase. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Memastikan setiap hambatan punya sebab yang belum dipaksakan, owner tindak lanjut dan bukti resolusi, tanpa menjadikan support pengambil keputusan bisnis. Batas kebijakan: DEC-030/031/032 dan DEC-020/023/026: kategori, required proof, pemeriksa resolusi, assignment/reopen/eskalasi. |
| Dependensi / prasyarat | Fitur003/004 sumber gap/dampak; Workspace issues, Identity/Join revocation/pergantian; Agreement perubahan kewajiban. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Koordinator/owner kasus dengan mandat scope boleh menugaskan follow-up; pemilik sumber menyelesaikan substansi. Support hanya case aplikasi dalam izin bantuan, bukan penilai hasil. |
| Pemicu / alur normal | 1. Dari gap/dampak atau Daftar hambatan, buka case baru. 2. Pilih relasi/scope, reason kategori, bukti berizin dan owner. 3. Sistem validasi party/otoritas/partisipasi dan simpan open. 4. Owner mencatat aksi/progres/sumber; case in-progress. 5. Resolusi meminta bukti kondisi pulih atau disposisi sah; sistem menautkan sumber dan jejak, tidak mengubah domain sumber. 6. Jika kondisi berulang, reopen/episode tertaut sesuai policy. |
| Alternatif | Hambatan data unknown, akses, input, mutu/rework, terms dan aplikasi ditangani berbeda. Pengalihan owner orang tidak otomatis mengganti pihak/komitmen. Bila owner keluar, tandai gap penugasan lalu ajukan pengganti yang mandat/grant-nya sah. Catatan observasi boleh belum menetapkan sebab. |
| Gagal / konflik / retry | Bukti private tak boleh disalin lewat case; reason/owner/source wajib kurang → validation/policy gap. Resolve dengan hanya tiket support closed tidak cukup untuk blocker input/mutu. Grant dicabut saat save → tolak tindakan berikutnya meski graph cache belum berubah; versi case konflik direkonsiliasi. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Daftar case terfilter reason/owner/status, form hambatan, detail sumber/aksi/timeline dan panel ganti owner/resolve/disposisi. Empty menawarkan catat observasi sesuai hak; loading tak bermakna tidak ada hambatan. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | case_id/scope/edge_refs, reason_kind, observed_source/version, owner_party/actor, assignment_basis, action_note/ref, status/base_revision/logical_action_id wajib sesuai transisi; bukti/ref dan resolution_source/reason wajib untuk resolve. Due date opsional hanya bila basis/policy ada, bukan SLA baru. Catatan/muatan sensitif mengikuti child rights. |
| Status / invariant | open → in-progress → resolved/cancelled beralasan; reopen tertaut bila aturan tersedia. Resolved case tidak menandai accepted/paid atau memulihkan grant. Owner assignment pending/unknown bukan ownership bisnis sudah berpindah. |
| Efek / notifikasi / audit | Audit assignment/action/disposition dengan aktor historis; rujukan follow-up hanya ke penerima berhak. Keluar/pengganti memicu reconciliation akses/kewajiban lewat sumber Join/Agreement, bukan transfer otoritas otomatis. |
| Keputusan terbuka | DEC-030/031/032 dan DEC-020/023/026: kategori, required proof, pemeriksa resolusi, assignment/reopen/eskalasi. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur005
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-025 | BR-ORCHESTRATION-011 | **Given** input terhambat dan koordinator punya hak case serta sumber. **When** ia membuat kasus dengan reason, scope, owner dan referensi bukti. **Then** case open tercatat, owner mendapat rujukan berizin dan status input/Acceptance tidak berubah. |
| AC-ORCHESTRATION-026 | BR-ORCHESTRATION-011 | **Given** case hambatan akses berbeda dari tiket gangguan aplikasi yang sudah closed. **When** support mencoba resolve blocker berdasarkan tiket itu saja. **Then** resolve tidak diakui tanpa bukti pemulihan/disposisi sah pada sumber yang relevan. |
| AC-ORCHESTRATION-027 | BR-ORCHESTRATION-011 | **Given** owner memiliki bukti kondisi pulih dan pemeriksa resolusi berwenang. **When** case diselesaikan menurut policy fixture. **Then** resolved berikut sumber/reason tersimpan; tidak menandai hasil mutu accepted atau pembayaran selesai. |
| AC-ORCHESTRATION-028 | BR-ORCHESTRATION-019 | **Given** mandat/grant owner dicabut tetapi graph belum diperbarui. **When** owner lama mengirim update case yang membutuhkan hak tersebut. **Then** aksi ditolak segera pada cek hak terkini; cache graph tidak mempertahankan kewenangan. |
| AC-ORCHESTRATION-029 | BR-ORCHESTRATION-019 | **Given** wakil B diganti individu baru tanpa mandat/grant baru. **When** koordinator memetakan calon pengganti. **Then** atribusi/kewajiban party tetap, namun calon tidak mewarisi akses/mandat; assignment efektif menunggu basis sah. |
| AC-ORCHESTRATION-030 | BR-ORCHESTRATION-011, BR-ORCHESTRATION-019 | **Given** dua pihak menindaklanjuti dari base_revision sama dan satu perubahan sudah tersimpan. **When** pihak lain mengirim resolusi/pengalihan owner. **Then** konflik ditampilkan dengan opsi muat/tinjau ulang berizin, tanpa overwrite atau mencampur pergantian orang dengan party. |


<a name="alur-feat-orchestration-006"></a>

## FEAT-ORCHESTRATION-006 — Peringatan, pengiriman dan respons

Saat peringatan dikirim, bedakan pesan terkirim, pesan diterima dan tanggapan pemilik pekerjaan. Masing-masing menjawab pertanyaan yang berbeda saat menelusuri keterlambatan.

**Alur fitur**

```mermaid
flowchart TD
  A["Sumber memicu peringatan"] --> B["Tentukan sasaran dan isi berizin"]
  B --> C{"Pengiriman dapat dikonfirmasi?"}
  C -->|Ya| D["Catat pengiriman dan tunggu respons terkait"]
  C -->|Tidak| E["Telusuri hasil pengiriman sebelum mencoba lagi"]
```

Sumber: BP-06 §6.4; BP-12/13/17/19; BR-ORCHESTRATION-012, BR-ORCHESTRATION-013, BR-ORCHESTRATION-014; BUS§6/10/11.
Fase: P1 catatan/tindak lanjut sederhana dan manual; engine warning/dedup/escalation lengkap P2/fase4. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menyampaikan kondisi dan tindak lanjut kepada pihak berhak tanpa duplikasi episode, kebocoran atau kekeliruan antara acknowledge, delivery dan pemulihan. Batas kebijakan: DEC-031/009/032: episode/reopen/dedup/frekuensi, recipient/kanal/escalation/snooze; tidak ada target respons numerik. |
| Dependensi / prasyarat | Fitur003–005 condition/case; Identity/Join hak penerima; policy episode/kanal/eskalasi; SLA fitur007 clock terpisah. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Penerima terdampak sesuai peran/grant; acknowledge hanya actor sah pada scope alert; resolve oleh owner sesuai policy dengan bukti sumber. Admin atau support bukan penerima universal. |
| Pemicu / alur normal | 1. Kondisi tercatat oleh owner/manual atau engine sesuai fase. 2. Sistem cocokkan episode menurut policy sumber/relasi/versi/reason. 3. Tautkan case/owner dan penerima berhak. 4. Antrekan ringkasan minimum melalui kanal yang telah dipilih; cek hak lagi saat delivery. 5. Penerima membuka sumber dan acknowledge/menindaklanjuti. 6. Pemulihan kondisi sah menutup/supersede episode, dengan delivery status tetap terpisah. |
| Alternatif | Event identik memperbarui episode, bukan spam atau hitungan baru. Setelah kondisi pulih lalu berulang, episode baru tertaut sesuai policy. Snooze/suppression hanya pada jendela/otoritas yang disepakati; tidak menghentikan SLA/jadwal otomatis. Tanpa policy kanal/eskalasi, tampil kebutuhan follow-up manual, bukan mengirim keluar. |
| Gagal / konflik / retry | Hak berubah sebelum kirim/buka → tahan payload privat; source condition unknown jangan klaim pulih. Delivery failed bisa dicoba ulang sesuai policy tanpa mengulang mutasi bisnis. Dedup key/quiet window belum disahkan → policy-required untuk engine, jangan membuat angka default. Resolve tanpa bukti ditolak. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Inbox/panel episode dengan condition, owner, open/acknowledged/resolved dan delivery queued/sent/failed terpisah; aksi acknowledge, buka case, tinjau penerima, follow-up, resolve/snooze bila sah. Empty inbox sesuai hak bukan semua bisnis lancar; loading kanal tidak dianggap sent. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | episode_id/key/ref revision, condition/edge/source/version/reason, owner/case, lifecycle_state dan source_resolution_ref; recipient_context/purpose, delivery_id/status/attempt_id, ack_actor/time, policy_revision; suppression_reason/interval opsional jika diizinkan. Server menghasilkan waktu/hasil, kanal belum dipilih; payload minimum dan bebas konten child privat. |
| Status / invariant | open → acknowledged tetap kondisi underlying; resolved/superseded berdasar sumber/disposisi. Delivery queued→sent/failed berbeda lifecycle alert. Retry delivery tidak membuat episode/case/action domain lagi. |
| Efek / notifikasi / audit | Audit kondisi/dedup/ack/resolution dan keputusan penerima aman; notifikasi berizin sesuai policy tanpa fallback ke kontak pihak luar. Gagal kirim tidak membatalkan kondisi/putusan sah dan sent tidak membuktikan dibaca/disetujui/applied. |
| Keputusan terbuka | DEC-031/009/032: episode/reopen/dedup/frekuensi, recipient/kanal/escalation/snooze; tidak ada target respons numerik. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur006
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-031 | BR-ORCHESTRATION-012 | **Given** episode e1 untuk condition/reason/edge revision tertentu sudah open dan policy dedup eksplisit. **When** event identik diulang. **Then** e1 diperbarui tanpa episode/follow-up/hitungan baru, dengan jejak kejadian yang relevan. |
| AC-ORCHESTRATION-032 | BR-ORCHESTRATION-014 | **Given** episode open dan input underlying masih belum siap. **When** penerima sah melakukan acknowledge. **Then** episode acknowledged tetapi input tetap belum siap; acknowledge tidak resolve case atau menerima hasil. |
| AC-ORCHESTRATION-033 | BR-ORCHESTRATION-013 | **Given** delivery antre dan recipient grant dicabut sebelum pengiriman. **When** pengiriman hendak diproses. **Then** konten privat ditahan dan outcome pengiriman tercatat aman; tidak meneruskan ke kontak lain otomatis. |
| AC-ORCHESTRATION-034 | BR-ORCHESTRATION-013 | **Given** putusan/kondisi sah sudah tersimpan tetapi kanal gagal. **When** delivery dicoba ulang menurut policy sah. **Then** attempt delivery baru tertaut tanpa mengulang edge mutation/acceptance atau mengklaim kondisi bisnis gagal. |
| AC-ORCHESTRATION-035 | BR-ORCHESTRATION-014 | **Given** pengguna memilih snooze namun ketentuan SLA tidak mengizinkan pause clock. **When** snooze dijalankan sesuai hak policy pengingat. **Then** hanya pengingat yang berubah; clock/committed schedule/status mutu tidak berubah. |
| AC-ORCHESTRATION-036 | BR-ORCHESTRATION-012, BR-ORCHESTRATION-014 | **Given** episode lama resolved dengan bukti pemulihan dan kondisi kembali muncul. **When** policy episode ulang yang eksplisit dievaluasi. **Then** episode baru tertaut sesuai policy, bukan menghapus histori; tanpa policy engine tertahan dan follow-up manual ditawarkan. |


<a name="alur-feat-orchestration-007"></a>

## FEAT-ORCHESTRATION-007 — Ketentuan dan penilaian SLA

Nilai pemenuhan janji tingkat layanan hanya jika tersedia aturan waktu dan sumber kejadian yang berlaku. Bila dasar hitung belum lengkap, jelaskan bagian yang belum dapat dinilai.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah menilai tingkat layanan"] --> B["Periksa syarat, pemicu dan kalender efektif"]
  B --> C{"Dasar perhitungan cukup?"}
  C -->|Ya| D["Catat penilaian beserta sumber waktu"]
  C -->|Tidak| E["Tampilkan alasan belum dapat dinilai"]
```

Sumber: BP-06 §6.4; BP-09/13/17; BR-ORCHESTRATION-015, BR-ORCHESTRATION-016; BUS§6/10/11.
Fase: P1 rujukan ketentuan yang disepakati; engine SLA/clock/assessment otomatis fase4, bukan syarat MVP. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menelusuri kewajiban layanan yang benar-benar disepakati dan dasar penilaiannya, tanpa mengarang SLA atau mengubah assessment menjadi konsekuensi bisnis otomatis. Batas kebijakan: DEC-031/021/023/028/032: clock/calendars/batas/metode/keberatan/fase; tidak mengesahkan angka atau legal effect. |
| Dependensi / prasyarat | Agreement terms/effective revisions; sumber start/stop/pause/actual dari pemilik domain; fitur003/004 coverage; policy kalender/metode/keberatan. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pihak pemilik kewajiban dan penilai sesuai mandat scope merekam/menilai; pembaca hanya terms dan bukti berizin. Teknologi tidak menetapkan kewajiban para pihak; support bukan hakim sengketa. |
| Pemicu / alur normal | 1. Buka Ketentuan SLA paket dan rujuk sumber Agreement. 2. Catat rule/scope/versi, kewajiban, ukuran, start/stop/pause, kalender/zona/batas/pengecualian/penilai. 3. Periksa kelengkapan dan versi efektif; P1 hanya record/referensi. 4. Pada fase engine yang diizinkan, nilai interval berdasarkan bukti sah dan tampilkan hasil/coverage/rule. 5. Pihak dapat mencatat keberatan/koreksi tertaut; perubahan terms kembali Agreement. |
| Alternatif | Ketentuan belum lengkap tetap record gap/unassessable, bukan compliant/breach. Manual assessment berlabel metode/penilai/sumber, tidak disamakan hasil engine. SLA bisnis dan target keandalan platform memakai basis/objek berbeda; time breach tidak memutus akibat komersial/hukum. |
| Gagal / konflik / retry | Clock start/stop/calendar atau semantik T belum dipilih → POLICY_REQUIRED/unassessable. Sumber hilang → coverage incomplete. Penilaian versi lama tidak ditimpa oleh current terms; konflik memerlukan tinjauan ulang. Attempt pada fase belum diaktifkan ditolak PHASE_NOT_ENABLED. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Detail SLA basis dan checklist, timeline bukti clock, assessment berlabel manual/engine beserta result/coverage, panel keberatan/koreksi. Aksi buka terms, catat gap, nilai bila fase/policy sah, ajukan koreksi. Empty SLA bukan tidak ada kewajiban; loading bukan compliant. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | sla_basis_id, agreement_ref/revision, obligation_scope/owner, metric_definition/unit, clock_events/start_stop_pause_rule, calendar/timezone/threshold/exclusions, assessor_authority wajib untuk assessable; assessment_id/rule_revision/interval/cutoff/evidence_refs/coverage/method/outcome/reason. Dispute_ref/koreksi opsional tertaut. Nilai threshold hanya dari kesepakatan/fixture eksplisit, tidak diisi default dokumen. |
| Status / invariant | basis incomplete/complete sebagai proyeksi terms; assessment pending→assessed/unassessable/disputed. Compliant/breach hanya bila rule/bukti cukup; dispute tidak menghapus penilaian historis. Tidak auto-accept, penalti, bayar atau skor universal. |
| Efek / notifikasi / audit | Audit basis/clock/penilai/sumber/koreksi; notifikasi kepada pihak berhak sesuai policy. Pengiriman failed bukan assessment batal. Commercial/Acceptance mendapat rujukan faktual, tanpa instruksi transfer/putusan hukum. |
| Keputusan terbuka | DEC-031/021/023/028/032: clock/calendars/batas/metode/keberatan/fase; tidak mengesahkan angka atau legal effect. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur007
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-037 | BR-ORCHESTRATION-015 | **Given** terms efektif memuat scope, ukuran, batas, clock/calendar/zona, pengecualian dan penilai sah. **When** P1 merekam referensi ketentuan. **Then** record basis/revisi/checklist tersedia, tanpa mengklaim engine SLA aktif atau target teknis platform ikut berubah. |
| AC-ORCHESTRATION-038 | BR-ORCHESTRATION-015, BR-ORCHESTRATION-016 | **Given** kewajiban ada tetapi start/pause/calendar belum disepakati. **When** pengguna meminta assessment. **Then** hasil unassessable/policy-required dengan gap, tanpa default nilai atau label compliant/breach. |
| AC-ORCHESTRATION-039 | BR-ORCHESTRATION-016 | **Given** fase engine diaktifkan pada fixture dan rule/bukti interval lengkap. **When** penilai berwenang menilai interval yang melampaui batas sesuai rule. **Then** hasil breach ditautkan ke rule/versi/bukti/coverage; tidak menerima hasil, memberi penalti, transfer, skor atau putusan hukum otomatis. |
| AC-ORCHESTRATION-040 | BR-ORCHESTRATION-016 | **Given** sebagian evidence clock unavailable. **When** penilaian diminta. **Then** coverage incomplete/unassessable ditampilkan; missing evidence tidak diperlakukan patuh atau gagal pasti. |
| AC-ORCHESTRATION-041 | BR-ORCHESTRATION-015, BR-ORCHESTRATION-016 | **Given** assessment lama memakai terms b1 dan para pihak menerbitkan b2 dengan kondisi efektif berbeda. **When** penilaian lama dibuka atau koreksi diminta. **Then** b1/evidence/hasil historis tetap tertaut, b2 tidak menilai ulang masa lampau diam-diam; koreksi mengikuti authority/aturan sumber. |
| AC-ORCHESTRATION-042 | BR-ORCHESTRATION-016 | **Given** pihak dengan mandat keberatan menolak hasil assessment tertentu. **When** ia mengajukan dispute dengan scope/reason/sumber. **Then** keberatan tercatat tertaut dan jalur pemilik terlihat; hasil lama tidak dihapus dan tidak ada arbitrase otomatis. |


<a name="alur-feat-orchestration-008"></a>

## FEAT-ORCHESTRATION-008 — Perubahan dan disposisi dependensi

Bila versi masukan diganti, tentukan hubungan mana yang dipertahankan, diganti atau ditutup. Periksa kembali pekerjaan yang semula dinyatakan siap menggunakan versi lama.

**Alur fitur**

```mermaid
flowchart TD
  A["Acuan dependensi berubah"] --> B["Petakan hubungan terdampak per versi"]
  B --> C{"Pemilik sudah menentukan perlakuannya?"}
  C -->|Ya| D["Perbarui hubungan lalu nilai ulang kesiapan"]
  C -->|Tidak| E["Tahan keputusan untuk hubungan terdampak"]
```

Sumber: BP-06 §6.4; BP-08/09/11/12; BR-ORCHESTRATION-017, BR-ORCHESTRATION-018, BR-ORCHESTRATION-019, BR-ORCHESTRATION-023; BUS§6/10/11.
Fase: P1 usul/perubahan/disposisi sederhana/manual; propagasi lengkap P2/fase4. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mengelola dampak perubahan/koreksi/keluar/pause/restore dengan diff dan sumber keputusan, sehingga versi pending tidak diperlakukan sudah berlaku. Batas kebijakan: DEC-030/023/026/028/029/032: required parties/partial effect/reopen/restore/disposisi, source ordering. |
| Dependensi / prasyarat | Agreement perubahan/baseline/pause/cancel/close; Join partisipasi/exit; Acceptance correction/rework; Workspace result/receipt/arsip; fitur001–006. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pengusul dan pihak approval berdasarkan mandat serta scope terdampak, bukan koordinator tunggal otomatis. Disposisi edge/rule sesuai pemilik; restore memerlukan hak terkini. |
| Pemicu / alur normal | 1. Buka detail relasi/case dan pilih Usulkan perubahan atau Tinjau dampak sumber. 2. Bentuk diff from/to/condition/version/jadwal/owner dan pihak terdampak berizin. 3. Ajukan ke proses Agreement/Join/Acceptance yang memiliki keputusan, jangan membuat approval domain kedua. 4. Tampilkan pending/rejected/effective source dan projection applied terpisah. 5. Setelah sumber sah efektif, periksa hak/versi/graph/kondisi dan terapkan projection revision. 6. Catat disposisi kasus/rule/pesan pending; reevaluate input dan owner follow-up. |
| Alternatif | Partial approval tidak mengaktifkan seluruh usul; effect scope mengikuti sumber. Rework v2 tidak mengganti v1 secara diam-diam. Penggantian wakil berbeda ganti party. Pause/cancel/retire/archive punya scope/dasar sendiri; restore hanya memulihkan projection yang sah sesudah re-evaluation, bukan menghidupkan rule/grant terminal. |
| Gagal / konflik / retry | Source effective tetapi projection tertunda tampil PENDING_RECONCILIATION; aksi yang memerlukan basis baru ditahan. Stale callback/race approval-revoke menahan atau merekonsiliasi, bukan last-write-wins. Disposisi kewajiban/kasus belum ada → checklist gap; tidak menandai close sukses. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Diff lama/usul/efektif, daftar pihak/dampak aman, sumber keputusan, panel Apply/reconcile jika sah, checklist pause/retire/restore/disposisi. Empty perubahan bukan seluruh kewajiban selesai; loading sumber bukan diterapkan. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | change_ref/source_domain/source_revision, old/new edge revisions, scope/diff/reason, affected_party refs berizin, required_decision_source, effective_at/projection_applied_at, source_result/correction_refs, dispositions(case/rule/delivery/open obligations owner). Action ID/base revision wajib mutasi. Referensi publikasi/dana tidak diwariskan dari restore. |
| Status / invariant | Usul pending/rejected/effective sesuai sumber; projection pending/applied/failed/unknown terpisah. Edge effective→paused/retired atau revisi baru; restore hasil validasi baru, tidak auto-enable rule. Acceptance/work/paid tetap sumber masing-masing. |
| Efek / notifikasi / audit | Audit diff/authority/effective-vs-applied/disposisi; notifikasi dampak berizin. Tidak auto-reopen seluruh pekerjaan, auto-refund, membatalkan kontrak atau mengalihkan histori aktor; koreksi punya rujukan lama-baru. |
| Keputusan terbuka | DEC-030/023/026/028/029/032: required parties/partial effect/reopen/restore/disposisi, source ordering. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur008
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-043 | BR-ORCHESTRATION-017 | **Given** perubahan memengaruhi C/D dan salah satu approval wajib masih pending atau ditolak. **When** koordinator mencoba memakai seluruh usul sebagai baseline baru. **Then** versi lama tetap effective, diff pending/rejected dibedakan, tanpa memindahkan komitmen otomatis. |
| AC-ORCHESTRATION-044 | BR-ORCHESTRATION-017 | **Given** sumber Agreement sah menetapkan revisi b2 efektif dan hak/graph/condition terkini valid. **When** proyeksi direkonsiliasi. **Then** revisi edge terapan menautkan b2 dan waktu applied; histori b1 tetap dan reevaluation terjadi pada scope benar. |
| AC-ORCHESTRATION-045 | BR-ORCHESTRATION-017 | **Given** sumber b2 efektif tetapi proyeksi belum applied. **When** aksi penerus memerlukan basis b2. **Then** layar menunjukkan pending reconciliation dan menahan aksi tersebut, bukan mengklaim seluruh modul atomik. |
| AC-ORCHESTRATION-046 | BR-ORCHESTRATION-018 | **Given** Acceptance menerbitkan koreksi/rework versi baru setelah penerus memakai v1. **When** koordinator meninjau perubahan. **Then** dampak dan owner follow-up tercatat dengan sumber v1/v2, tanpa menghapus receipt historis atau otomatis reopen/cancel semua hasil penerus. |
| AC-ORCHESTRATION-047 | BR-ORCHESTRATION-019 | **Given** party/representative berubah atau grant dicabut ketika usul diproses. **When** penerapan dan follow-up berikutnya dijalankan. **Then** hak/mandat terkini dicek, pengganti tidak mewarisi hak, histori party/aktor dan kewajiban tetap direkonsiliasi. |
| AC-ORCHESTRATION-048 | BR-ORCHESTRATION-023 | **Given** edge/rule dipause/retire lalu proyek diarsip dan kini restore diminta. **When** aktor berwenang melakukan restore. **Then** sumber/otoritas/graph/policy/disposisi dievaluasi ulang; grant terminal/rule/komitmen/dana tidak otomatis hidup dan archived tidak dihitung sukses. |


<a name="alur-feat-orchestration-009"></a>

## FEAT-ORCHESTRATION-009 — Aturan otomasi, percobaan dan rekonsiliasi

Jika tindakan otomatis terputus setelah dikirim, cari hasil percobaan dengan ID yang sama sebelum mengulanginya. Tahan tindakan lanjutan selama efek di sumber belum diketahui.

**Alur fitur**

```mermaid
flowchart TD
  A["Aturan memicu tindakan otomatis"] --> B["Periksa fase, izin dan hasil percobaan"]
  B --> C{"Hasil percobaan sudah diketahui?"}
  C -->|Ya| D["Catat hasil dan lanjut sesuai aturan"]
  C -->|Tidak| E["Rekonsiliasi ID tindakan sebelum mengulang"]
```

Sumber: BP-06 §6.4; BP-12/13/17; BR-ORCHESTRATION-020, BR-ORCHESTRATION-021, BR-ORCHESTRATION-022; BUS§6/10/11.
Fase: Spesifikasi batas tersedia sekarang; workflow/integrasi fase4, AI/intelijen/otomasi terbatas fase5; bukan otomasi aktif P1. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menetapkan batas otorisasi dan pemulihan otomasi/integrasi pada fase sah, agar hasil unknown tidak diulang membabi buta atau dianggap applied. Batas kebijakan: DEC-032/008/009/031: action allowlist, enable/pause, ordering/retry/unknown/retensi/fase/kontrak sumber; implementasi lanjutan tergantung keputusan ini. |
| Dependensi / prasyarat | Pemilik domain tindakan/otoritas/approval; sumber baseline/hak/condition/clock; kontrak konseptual integrasi, audit/ordering, fitur008 perubahan/disposisi. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pemilik rule dengan mandat scope mengusulkan/simulasi/enable/pause; pelaksana aksi tetap perlu authority tindakan pada saat efek. Rule enabled bukan kredensial universal atau delegasi abadi. PHASE_NOT_ENABLED berlaku bila fase belum tersedia. |
| Pemicu / alur normal | 1. Pada fase sah buka Daftar rule/Integrasi, pilih aksi allowlist dan target scope. 2. Rekam input/guard/basis/owner/approval/versi serta cara pause-disable. 3. Simulasikan memakai fixture berizin tanpa efek bisnis. 4. Enable hanya setelah fase/policy/approval sah. 5. Untuk tiap pemicu, verifikasi source order/versi/hak terkini lalu buat intent/action ID/attempt. 6. Tandai applied hanya bila sumber efek terkonfirmasi; failed/unknown dipisah. 7. Unknown direkonsiliasi ke sumber sebelum retry/compensation diputus owner berwenang. |
| Alternatif | P1 menampilkan batas/rujukan operasi manual, tanpa tombol execute untuk rule lanjutan. Simulasi tidak mengubah source atau dinyatakan produksi berhasil. Pause/disable menahan pekerjaan mendatang, attempt sedang berjalan direkonsiliasi sesuai fase/kontrak tanpa menjanjikan pembatalan efek yang sudah committed. |
| Gagal / konflik / retry | Action di luar allowlist/approval/guard/hak atau fase tidak sah ditahan. Event duplicate/stale tidak menurunkan revisi/menjalankan efek ganda. Lost callback → unknown bukan applied/failed pasti. Vendor/source unavailable → gap dan reconcile, bukan default ready; compensation bisnis bukan rollback otomatis. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Kartu rule scope/version/phase/basis, form guard/action, hasil simulasi berlabel, daftar attempt queued/running/applied/failed/unknown, panel pause/disable/reconcile. Empty tidak berarti tak ada kewajiban; loading integrasi bukan connected. Tidak ada endpoint/vendor produksi yang diklaim. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | rule_id/revision/scope/action_allowlist/target/owner/basis/approval_refs/guard_policy/phase/simulation_ref/pause_control wajib enable; source_id/event_id/revision/ordering/cutoff/coverage, logical_action_id/payload_fingerprint, attempt_id/status/evidence/source_effect_ref dan current authority untuk eksekusi. Retensi kunci/kuota/rate/deadline belum dipilih, bukan unlimited. Kredensial tidak disalin ke dokumen/log. |
| Status / invariant | rule proposed→enabled→paused/disabled dengan guard/policy; attempt queued/running→applied/failed/unknown; reconcile unknown ke hasil confirmed atau held sebelum retry. Rule/source effective berbeda efek applied; queued/delivery ACK tidak cukup. |
| Efek / notifikasi / audit | Audit rule/approval/guard/intent/attempt/source/result dan pause; notifikasi aman owner sesuai policy. Kontrak integrasi berupa referensi/versi bukan jaminan transaksi lintas modul atomik. Tidak otomatis accept/pay/ubah komitmen, tidak memilih vendor atau AI model. |
| Keputusan terbuka | DEC-032/008/009/031: action allowlist, enable/pause, ordering/retry/unknown/retensi/fase/kontrak sumber; implementasi lanjutan tergantung keputusan ini. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur009
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-049 | BR-ORCHESTRATION-020 | **Given** fase yang diperlukan belum enabled atau action belum ada dalam allowlist yang disahkan. **When** pengguna mencoba enable/execute rule. **Then** aksi ditahan dengan phase/policy-required; P1 tidak menjalankan otomasi lanjutan dan simulasi tidak memberi efek produksi. |
| AC-ORCHESTRATION-050 | BR-ORCHESTRATION-020 | **Given** fase/policy/approval/input/guard sah dan simulasi berizin tersedia pada fixture. **When** owner berwenang enable rule. **Then** versi/scope/approval/guard/pause control tersimpan dan simulasi tetap berlabel tanpa memutasi sumber. |
| AC-ORCHESTRATION-051 | BR-ORCHESTRATION-020, BR-ORCHESTRATION-021 | **Given** rule enabled tetapi mandat/grant tindakan dicabut sebelum efek committed. **When** attempt hendak menerapkan efek. **Then** cek hak terkini menahan efek; enabled rule/queued intent tidak memberi izin abadi. |
| AC-ORCHESTRATION-052 | BR-ORCHESTRATION-021 | **Given** attempt kehilangan konfirmasi sehingga hasil sumber unknown. **When** retry diminta. **Then** attempt tampil unknown/SAVE_UNCONFIRMED dan sumber/action ID direkonsiliasi dahulu, tanpa mengulang efek sebelum tahu hasil. |
| AC-ORCHESTRATION-053 | BR-ORCHESTRATION-021, BR-ORCHESTRATION-022 | **Given** event/action ID identik diulang, lalu callback revisi lama tiba setelah revisi baru. **When** pemrosesan/reconcile berjalan. **Then** satu efek logis sah dipertahankan, payload ID berbeda dianggap konflik dan callback lama tidak menurunkan versi. |
| AC-ORCHESTRATION-054 | BR-ORCHESTRATION-022, BR-ORCHESTRATION-021 | **Given** source integrasi unavailable dan hanya queue/delivery acknowledgement diterima. **When** status attempt/proyeksi dinilai. **Then** gap/cutoff/coverage/unknown ditampilkan, bukan applied/ready; compensation bisnis memerlukan keputusan domain dan tidak mengembalikan uang/putusan otomatis. |


<a name="alur-feat-orchestration-010"></a>

## FEAT-ORCHESTRATION-010 — Operasi, histori, ekspor dan metrik

Koordinator dapat menelusuri kapan suatu hambatan terdeteksi dan kapan tindak lanjut terjadi. Saat membagikan ringkasan, periksa hak atas bukti dari masing-masing pihak.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah meminta laporan hambatan"] --> B["Pilih periode dan sumber yang dapat dibaca"]
  B --> C{"Sumber waktu dan cakupan cukup?"}
  C -->|Ya| D["Tampilkan ukuran dengan dasar hitung"]
  C -->|Tidak| E["Tandai data kurang atau cakupan parsial"]
```

Sumber: BP-07/09/12/16/18/19/20; BR-ORCHESTRATION-021, BR-ORCHESTRATION-023, BR-ORCHESTRATION-024, BR-ORCHESTRATION-025, BR-ORCHESTRATION-026; BUS§6/10/11.
Fase: P1 histori/bantuan/ekspor/metrik dasar; analitik otomasi/SLA mendalam mengikuti fase. Semua ORC-01–08 berlaku; fitur ini ditulis sebagai spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menyediakan histori, bantuan, ekspor dan ukuran koordinasi yang sesuai izin dan coverage, tanpa memalsukan keberhasilan kolaborasi atau biaya layanan. Batas kebijakan: DEC-032/007/008/015/026/029: retensi/redaksi/ekspor/tujuan, definisi metrik/kohor/cutoff dan batas bantuan; tanpa angka harga/target. |
| Dependensi / prasyarat | Seluruh fitur sumber Orchestration, Identity/Join rights, Agreement/Acceptance hasil/close, pemilik informasi/Insights/Operations; quality-operations/access-data planned. Basis/otoritas/policy yang diperlukan tersedia untuk tindakan; bila belum, tampilkan gap dan tahan aksi bergantung. |
| Aktor / akses | Pemirsa histori/laporan/ekspor hanya scope/resource/tujuan berizin saat proses dan serah. Support melalui case terbatas; actor keluar tetap atribusi historis tetapi bukan hak baca abadi. Payer/admin tidak membuka semua data. |
| Pemicu / alur normal | 1. Buka Histori/Laporan/Bantuan scope berizin. 2. Pilih jendela/kohor/cutoff/definisi metrik atau sumber peristiwa. 3. Sistem menyusun sumber/coverage/outcome dan kategori unknown. 4. Ekspor meminta tujuan/scope, mengecek hak child dan memeriksa ulang sebelum serah. 5. Operator mencatat case/penugasan/tindakan/sumber/hasil/gap/durasi berlabel; biaya hanya bila basis nyata ada. 6. Pemirsa melihat ID/revisi ekspor/case dan keterbatasan, tanpa mengubah status bisnis. |
| Alternatif | Retensi/redaksi membatasi bukti lama → restricted/unavailable aman, bukan ganti bukti/current atau rekonstruksi payload privat. Restore/close tidak menghapus kewajiban/history. Laporan tanpa denominator valid menampilkan undefined; simulasi/forecast/unknown dipisahkan. |
| Gagal / konflik / retry | Grant berubah selama job export → batasi/tolak serah sesuai hak terkini, jangan menyajikan paket cache lama. Audit wajib gagal → tindakan penting tidak diklaim sukses; hasil unknown reconcile. Sumber metrik hilang → coverage gap, bukan nol. Laporan filtered bukan total jaringan. ORC-02/05 mengatur unknown, denied dan muat ulang tanpa overwrite. |
| Layar / aksi / hasil | Timeline berizin dengan filter actor/source/type, Detail bantuan dan durasi actual/estimate/unknown, form Ekspor scope/tujuan beserta status pending/ready/failed/restricted, laporan dengan definisi/kohor/coverage/numerator/denominator. Loading bukan kosong; empty berizin disertai penjelasan cakupan. Sukses menampilkan ID/revisi/cakupan dan sumber tersimpan. |
| Data / wajib / validasi | audit_ref/actor/party/resource/scope/source_version/effective_at/recorded_at/outcome/reason/action_attempt_refs; export_id/purpose/request_scope/source_cutoff/current_rights/output_ref; assistance_case/assignment/actor/source/action/outcome/gap/duration_value+kind/cost_basis_ref opsional; metric_definition/version/unit/cohort/window/timezone/cutoff/coverage/exclusions/numerator/denominator/category wajib untuk laporan. Nilai unknown bukan0; retensi/format/ukuran belum disahkan. |
| Status / invariant | Export pending→ready/failed/restricted lalu serah sesuai hak terkini, bukan public permission. Case bantuan tertutup bukan blocker selesai/accepted. Histori pause/archive/unknown tetap; metric calculated bukan validasi pasar. |
| Efek / notifikasi / audit | Audit read/export/result aman dan actor historis tetap; rujukan hasil hanya penerima berhak. Penghitungan aksi berdasarkan logical ID; BP-16 dari kolaborasi lintas pihak selesai/dikonfirmasi sumber sah dihitung satu kali, bukan alert/edge/attempt. |
| Keputusan terbuka | DEC-032/007/008/015/026/029: retensi/redaksi/ekspor/tujuan, definisi metrik/kohor/cutoff dan batas bantuan; tanpa angka harga/target. Status tetap OPEN; fixture tidak mengesahkan policy produksi. |

### Acceptance criteria fitur010
Seluruh AC berikut belum dieksekusi; engine/otomasi diuji hanya pada fase fixture yang eksplisit.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-055 | BR-ORCHESTRATION-024 | **Given** pemirsa boleh ringkasan proyek tetapi tidak child privat atau ekspornya. **When** ia meminta histori/ekspor scope tersebut. **Then** keluaran hanya resource/tujuan berizin tanpa payload/metadata privat; hak parent tidak memperluas grant. |
| AC-ORCHESTRATION-056 | BR-ORCHESTRATION-024 | **Given** ekspor disiapkan saat grant sah lalu grant dicabut sebelum serah. **When** pemirsa mengunduh hasil. **Then** hak terkini diperiksa dan serah dibatasi/ditolak, bukan menyerahkan arsip cache berisi data yang kini tidak berhak. |
| AC-ORCHESTRATION-057 | BR-ORCHESTRATION-025 | **Given** operator memiliki scope bantuan tetapi durasi tidak diukur dan biaya tak punya basis. **When** ia mencatat tindakan/sumber/hasil/gap. **Then** case menyimpan duration unknown dan cost unknown/tidak tersedia, tidak nol/gratis atau angka rekaan; support tidak memutus mutu/terms. |
| AC-ORCHESTRATION-058 | BR-ORCHESTRATION-026 | **Given** kohor tak punya denominator atau sumber sebagian unavailable. **When** laporan dihitung. **Then** nol denominator ditampilkan tidak terdefinisi dan coverage/unknown/exclusions terlihat, bukan0%/100% atau seluruh jaringan. |
| AC-ORCHESTRATION-059 | BR-ORCHESTRATION-026, BR-ORCHESTRATION-021 | **Given** satu kolaborasi mempunyai banyak edge/episode/attempt/retry dan baru sumber Acceptance/Agreement sah menyatakan selesai/dikonfirmasi. **When** laporan hasil dan operasi dibentuk. **Then** edge/episode/attempt dihitung menurut unitnya; North Star paling satu per collaboration yang memenuhi sumber sah, bukan per retry/alert/versi. |
| AC-ORCHESTRATION-060 | BR-ORCHESTRATION-023, BR-ORCHESTRATION-024 | **Given** proyek diarsip atau wakil keluar, beberapa kewajiban dan attempt unknown belum selesai. **When** histori/close summary/restore ditinjau. **Then** atribusi lama/owner disposisi/gap tetap berizin dan source status terpisah; arsip/restore tidak auto-accept/pay/sukses atau menghapus unknown. |

## 4. Acceptance criteria bersama
Berlaku lintas seluruh fitur applicable, termasuk jalur alternatif/gagal, UI, worker, delivery dan export; tidak hanya sembunyikan tombol. Parameter DEC OPEN diuji sebagai gap atau fixture eksplisit yang belum merupakan keputusan produksi.
| AC | Sumber BR | Given / When / Then |
|---|---|---|
| AC-ORCHESTRATION-061 | BR-ORCHESTRATION-003, BR-ORCHESTRATION-019, BR-ORCHESTRATION-024 | **Given** konteks/mandat/resource grant aktor atau recipient dicabut pada T dan proyeksi belum berubah. **When** salah satu fitur membaca, memutasi, mengirim atau menyerahkan ekspor sesudah T. **Then** cek hak efektif terkini menolak tindakan bergantung tanpa kebocoran; membership/assignment/graph/paid tidak menggantikan hak. |
| AC-ORCHESTRATION-062 | BR-ORCHESTRATION-021 | **Given** mutasi penting ber-ID aksi tertentu mengalami timeout atau audit wajib tak dapat dipastikan. **When** pengguna mencoba ulang dan kemudian menerima callback lama. **Then** hasil SAVE_UNCONFIRMED direkonsiliasi ke sumber/ID sebelum retry; payload sama satu efek, payload berbeda konflik, audit gagal tidak dianggap sukses dan callback usang tidak overwrite. |
| AC-ORCHESTRATION-063 | BR-ORCHESTRATION-013, BR-ORCHESTRATION-024 | **Given** mutasi domain sah tetapi delivery gagal atau hak recipient berubah saat kirim. **When** notifikasi dicoba ulang. **Then** hanya pengiriman yang dicoba ulang dengan cek hak minimum; domain tetap satu efek dan sent/read/ack bukan putusan/ready/applied. |
| AC-ORCHESTRATION-064 | BR-ORCHESTRATION-004, BR-ORCHESTRATION-006, BR-ORCHESTRATION-015, BR-ORCHESTRATION-020, BR-ORCHESTRATION-022 | **Given** policy wajib belum dipilih, fase belum tersedia atau sumber tak dapat diperiksa. **When** aksi bergantung atau assessment dijalankan pada fitur terkait. **Then** policy/phase/source gap ditampilkan dan tindakan ditahan; tidak diisi angka SLA/calendar/retensi, ready atau engine tersedia rekaan. |
| AC-ORCHESTRATION-065 | BR-ORCHESTRATION-005, BR-ORCHESTRATION-016, BR-ORCHESTRATION-017, BR-ORCHESTRATION-023, BR-ORCHESTRATION-026 | **Given** task done, receipt, alert acknowledged, SLA breach, source change pending atau arsip terjadi. **When** ringkasan lintas modul dibuka. **Then** sumber/status dimensi tetap terpisah; tidak auto-accept/pay/ubah komitmen/score/ownership/publikasi atau menambah sukses BP-16. |
| AC-ORCHESTRATION-066 | BR-ORCHESTRATION-024, BR-ORCHESTRATION-025, BR-ORCHESTRATION-026 | **Given** layar fitur memuat scope kosong sah, loading, konflik versi atau sumber unavailable. **When** pengguna membuka/menyimpan/tinjau ulang. **Then** empty dengan aksi sah dibedakan loading/unknown/denied/conflict; success hanya ID/revisi tersimpan, konflik direkonsiliasi tanpa overwrite dan input privat dicabut tidak dipertahankan. |

## 5. Kontrak antar modul, data dan urutan keputusan
| Sumber otoritatif | Data yang dibaca / keluaran Orchestration | Larangan mutasi atau inferensi |
|---|---|---|
| Identity/Join | Actor/party, representasi, mandat tindakan, partisipasi, grant resource/tujuan dan revisi/status efektif | Edge/rule/owner assignment tidak menambah membership/mandat/grant; event terlambat tidak mempertahankan hak |
| Agreement | Paket/unit/primary, criteria/baseline/condition versi sah, terms/SLA bila ada, required decisions, change/effective/disposisi | Orchestration mengirim rujukan/diff/dampak, bukan menyetujui terms/biaya/jadwal atau close seluruh kolaborasi |
| Workspace | Task/result/manifest/document/receipt versions, jadwal lokal/aktual/issue/arsip | Done/ack/receipt bukan mutu accepted; rujukan input tidak memberi hak dokumen atau mengganti result version |
| Acceptance | Unit/cycle/criteria/decision/correction/rework serta sumber kelayakan hasil/close summary | Assessment input tidak menerima mutu; correction memicu tinjauan dampak, bukan rollback keputusan/histori/hasil penerus |
| Orchestration | Edge/projection/assessment/case/episode/delivery/SLA reference/rule-attempt/history/manual cost evidence | Tidak menganggap proyeksi snapshot sumber benar selamanya; current authority dan coverage tetap diperiksa |
| Trust/Commercial/Insights/Operations (planned) | Rujukan bukti/context/version/izin, status sumber dan gap/metrik terdefinisi | Tidak auto-publish portofolio, skor universal, fee, refund/transfer atau reputasi dari graph; target/source review modul pemilik nanti |

Untuk setiap aksi: tentukan actor/party/purpose → periksa current authority dan scope → periksa phase/policy → muat source revision/condition/coverage → validasi graph/invariant dan expected revision → catat intent/hasil dan audit konsisten → tandai source effect confirmed atau unknown → lakukan delivery berizin terpisah. Urutan konseptual ini bukan janji dua fase commit/broker/locking/API tertentu. Bila dua perubahan bersaing, cek sumber terkini dan rekonsiliasi; bukti penting yang tak dapat dipastikan tidak dinyatakan sukses.

### Data wajib bersama dan klasifikasi
ID object/revision/action, scope dan source reference wajib untuk mutasi. Actor/party/effective_at/recorded_at/outcome bersumber sistem; pengguna mengusulkan action, tidak menentukan hasil otoritatif. Field bersyarat hanya wajib pada transisi yang memerlukan: approval untuk effective/enable, proof untuk resolved, clock lengkap untuk SLA assessable. Optional note tidak mengganti data wajib. Missing/unknown/not-applicable/zero berbeda dan reason diperlukan; not-applicable perlu policy, bukan cara menutupi input hilang.

Visibilitas per resource/tujuan: project summary, edge, evidence child, komersial, private actor/contact, audit dan output export dapat memiliki pemirsa berbeda. Link/ref, count node/path, preview atau daftar nama dapat membocorkan; ringkasan hanya jika izin ringkasan tersedia. Resolusi sumber privat boleh diverifikasi oleh proses berotoritas tanpa memberikan hak isi kepada pengusul; jika tidak dapat dibuktikan, hasil unknown/held. Simpan/retensi/redaksi mengikuti keputusan pemilik yang masih OPEN.

### Penilaian dan clock
- Readiness mematok unit/versi/required-set/condition/usage-right/cutoff. Empty required-set yang belum disahkan bukan vacuous ready; klasifikasi kurang menahan kesimpulan.
- Risiko forecast ditandai asumsi, sumber, kalender/durasi dan cakupan. Ketiadaan asumsi bukan izin membuat critical path/probabilitas/angka lead time.
- Actual overdue dan SLA breach berbeda: overdue terkait jadwal/condition, breach hanya aturan SLA lengkap. Tepat T bergantung policy fixture eksplisit. Pause/snooze/delivery failure tidak mengubah clock kecuali terms sah mengatur.
- Episode/case/attempt/assessment punya ID dan unit masing-masing. Repeated event/retry/versi tidak menggandakan kolaborasi berhasil atau membuktikan tanggung jawab.

## 6. Kebutuhan laporan dan operasi manual
| Ukuran / keluaran | Definisi minimum | Batas |
|---|---|---|
| Input readiness | Ready/not-ready/needs-assessment per edge applicable/required-set dan source cutoff | Unknown/optional/excluded ditampilkan; bukan progres mutu keseluruhan |
| Umur hambatan | Selisih sumber waktu start case/episode hingga resolved/cutoff menurut definisi clock | Ack interval dan resolve interval berbeda; open case tetap tampak |
| Dampak | Aktivitas unik per scope dengan jalur efektif yang dapat dijelaskan, actual versus forecast | Satu aktivitas multi-path tidak digandakan; graph berizin bukan total jaringan |
| Peringatan | Episode unik/repeated events, delivery failures, acknowledged/resolved terpisah | Tidak menjadikan sent/ack sebagai recovery atau menghitung retry episode baru |
| SLA | Applicable/assessed/unassessable/disputed serta compliant/breach menurut rule versi | Coverage/exclusions terlihat, rule tak lengkap bukan compliant; engine sesuai fase |
| Otomasi | Aksi logis eligible/attempted/confirmed applied/failed/unknown/reconciled | Simulasi bukan produksi; retry tidak menambah keberhasilan aksi |
| Bantuan | Case/scope/assignment/action/source/outcome/gap/durasi actual/estimate/unknown | Biaya hanya dengan basis nyata, unknown bukan gratis; tidak mengarang angka harga |
| BP-16 | Collaboration ID lintas pihak selesai dan hasil dikonfirmasi sumber sah, satu hitungan | Accepted satu unit, edge ready, close case, archived dan paid bukan pengganti syarat |

Setiap keluaran memuat definition_version, unit/cohort/window/timezone, cutoff, source coverage, exclusions, numerator/denominator dan kategori unknown. Denominator0 tidak terdefinisi. Koreksi sumber tertaut, histori tidak ditulis ulang agar tampak tepat waktu. Baseline/target/penghematan belum diukur; dokumen ini bukan hasil pilot.

Manual: operator mengumpulkan referensi/scope yang diizinkan, mencatat gap dan pemilik, memandu checklist serta rekonsiliasi teknis. Koordinator/pihak berwenang menentukan substansi dan approval. Gangguan aplikasi ke support; terms/mutu/kewajiban ke pihak/jalur eskalasi yang disepakati. Tidak ada kontak luar, wawancara, riset eksternal atau klaim legalitas/validasi pelanggan dalam sesi dokumentasi ini.

## 7. Pemetaan20 skenario bisnis ke AC nyata
SC pada BUS§10 tetap skenario peninjauan bisnis, bukan tambahan jumlah AC atau laporan tes berjalan. Suffix berikut berarti ID ORCHESTRATION-NNN.
| SC-ORCHESTRATION | AC-ORCHESTRATION terkait |
|---|---|
| 001 | 013 |
| 002 | 014, 065 |
| 003 | 007, 011, 061 |
| 004 | 001, 002, 003 |
| 005 | 016, 017 |
| 006 | 008, 009, 010, 012 |
| 007 | 019, 023, 043 |
| 008 | 022, 024, 054 |
| 009 | 025, 026, 028, 057 |
| 010 | 031, 032, 059 |
| 011 | 033, 061, 063 |
| 012 | 037, 038, 040 |
| 013 | 039, 065 |
| 014 | 043, 045 |
| 015 | 018, 046 |
| 016 | 029, 047, 061 |
| 017 | 049, 051, 052, 053, 054, 062 |
| 018 | 048, 060, 065 |
| 019 | 055, 056, 057 |
| 020 | 058, 059 |

## 8. Keputusan, fixture dan kelanjutan
| Keputusan / pemilik fungsi | Pilihan yang belum disahkan | Rekomendasi U / dampak |
|---|---|---|
| DEC-030/006/021/024/026/027; produk/bisnis, koordinator, owner asal/penerus dan akses | Unit/minimum/condition/authority, required/optional/alternative, graph/iterasi/combined readiness | Basis eksplisit dan gap unknown; done/receipt/accepted/ready/paid dipisah. Finalisasi001–005/008 bergantung policy ini. |
| DEC-031/009/023/028; pihak pemilik kewajiban dan produk/operasi | Kalender/clock/batas tepat T, actual/forecast/freshness, episode/dedup/penerima/kanal/escalation/snooze/keberatan | P1 sederhana/manual, engine lengkap sesuai fase; tanpa default angka SLA atau penalti. Finalisasi004/006/007 tertahan pada pilihan terkait. |
| DEC-032/007/008/015/026/029; produk/teknologi, pemilik tindakan/informasi dan operasi/Insights | Fase/action allowlist/approval/guard/pause, event ordering/attempt/unknown/reconcile, ekspor/retensi/batas data/definisi metrik | Current authority, unknown reconcile sebelum retry, tidak auto-accept/pay/ubah komitmen; audit dan coverage aman. Finalisasi009/010 dan lintas modul memerlukan keputusan. |

### Fixture sebelum AC dapat dieksekusi
- Gunakan contoh A/B/C/D BP-11 sebagai ilustrasi, bukan klien nyata. Siapkan organisasi A/B/C dan D independen, pemirsa tanpa grant/child rights, admin tanpa mandat, support terbatas dan revoked actor/recipient.
- Siapkan edge e1/e2, baseline b1/b2, result v1/v2, receipt dan quality decision terpisah, graph valid/self-loop/cycle serta dua usul concurrent yang bersama menciptakan siklus. Policy required-set/alternative/otoritas dinyatakan eksplisit atau diuji POLICY_REQUIRED.
- Condition receipt-input versus accepted-result diuji terpisah dengan usage rights dan partial/unknown. Manifest/criteria/source tetap terikat versi; koreksi/rework tidak menghapus bukti lama.
- Waktu T/zona/kalender/start-stop-pause/batas tepat T dipilih dalam fixture, bukan angka SLA produksi. Sumber actual unavailable/stale dan forecast berasumsi dipisah; pause/snooze/quiet bukan default clock stop.
- Siapkan duplicate/stale/out-of-order/lost callback/source unavailable, action ID payload sama/beda, audit unavailable dan revoke di antara queue/commit/delivery/export. Reconcile harus membuktikan satu efek logis, bukan mengandalkan retry aman secara umum.
- Untuk SLA/automation engine, fase fixture harus explicitly enabled, allowlist/approval/guard/pause dipilih, simulasi berlabel tanpa efek produksi. Tanpa itu, uji PHASE_NOT_ENABLED/POLICY_REQUIRED; tidak menganggap integrasi/API/vendor tersedia.
- Laporan fixture mencakup denominator0, filtered rights/unknown coverage, banyak path/edge/episode/attempt pada satu kolaborasi, arsip dengan kewajiban/unknown terbuka dan durasi bantuan tidak diukur.

Seluruh66 AC telah terspesifikasi tetapi BELUM DIEKSEKUSI; aplikasi/test suite belum dibangun dalam pekerjaan ini. Seluruh26 BR mempunyai AC langsung dan20 SC dipetakan pada [traceability](../00-governance/traceability.md). Fase lanjutan dapat ditinjau desainnya tanpa dianggap tersedia di MVP. DEC-001–032 tetap OPEN; belum approved sampai pemilik menyetujui.

Berikutnya sesi17 BUS-TRUST: bukti/konfirmasi/ulasan/koreksi/banding/Trust Passport yang mengonsumsi hasil, konteks dan izin sah; jangan memakai ready/alert/SLA sebagai skor universal atau publikasi otomatis. Pendalaman Orchestration38 dan rekonsiliasi43–45 tetap perlu setelah modul lain/lintas/delivery tersedia. Keseluruhan belum memenuhi kriteria siap ditinjau plan.

## Pendalaman38 —17 November2026
[Review Orchestration](../00-governance/reviews/38-orchestration.md):66 baris review/10 area per-fitur,16 fixture dan5 gap keputusan.26 BR/66 AC baseline tetap;reviewed-design/not-run,bukan actual engine tests/approval.

Penjelas U:source identity/unit/version/condition/required approvals berbeda label nama. Cycle validation memakai graph applicable terkini,termasuk path privat serta dua proposal yang masing-masing valid saat preview tetapi gabungannya siklik. Source integrity harus terjaga tanpa membocorkan hidden metadata;cara concurrency/transaction fisik belum dipilih.

Readiness mengikuti condition penggunaan yang disepakati,receipt/accepted/rights berbeda. Mandatory classification/combination/source coverage yang belum ada tidak menjadi optional/default OR/AND/ready. Plan/forecast/actual/committed date dancustomer contractual SLA berbeda target kualitas platform. Missing clock/evidence menghasilkan unassessable,bukan compliant/breach pasti. Ack bukan resolve,snooze bukan pause clock,impact bukan penentuan fault/penalti/legalitas.

Source-effective/applied/delivery terpisah;enabled rule/queued intent bukan izin abadi. Simulasi bukan production effect;unknown attempt direkonsiliasi memakai source/action ID sebelum retry. Business compensation memerlukan owner domain,tidak inverse otomatis. Restore tidak menghidupkan terminal grants/rules/terms.

P1 manual/simple record/guard berbeda engine workflow/SLA/integrasi fase4 danAI fase5. DEC030/031/032 terkait tetap OPEN,tidak memilih SLA/retention/vendor/DB/broker ataujanji global atomicity. Review38 draf selesai setelah save/verify,next39 Trust.
