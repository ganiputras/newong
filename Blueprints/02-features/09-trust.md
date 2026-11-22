# SPEC-TRUST — Bukti, ulasan, koreksi dan pembagian kepercayaan

Mulai dari [contoh alur bisnis](../01-business/09-trust.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-TRUST |
| Status | review-ready sebagai draf spesifikasi sesi18; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 14 November 2026, WIB |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; terutama BP-02/07/10/12/13/17/20 |
| Aturan sumber | [BUS-TRUST](../01-business/09-trust.md) §6/10/11;32 BR/24 SC, blob 016a1f75437189c22d3d4d65ece9059c8bbdaec5 |
| Snapshot main dibaca | 862264c25e7aa95384dee20f2f2a727a0e80e8ef |
| Fondasi aktual | [Identity](01-identity.md) C-01–08; [Capability](02-capability.md) K-01–08/fitur005–007; [Join](04-join.md) J-01–08; [Agreement](05-agreement.md) G-01–08/fitur006/007/010; [Acceptance](07-acceptance.md) ACC-01–08/fitur007–010; [Orchestration](08-orchestration.md) ORC-01–08 |
| Revisi fondasi | Identity 7bb099d302d336a218be842dc1b1234da55b1620; Capability 1b9408423e536e4e4c9fa6305287a410ab1d40ba; Join 9bd1630f205fd5b186166cbbd0d0574b71e28678; Agreement d7526474d63c769a1946191bc4bac20bd2fd9a90; Acceptance 21650c7c34261bb6a412e988941f0278119bf1d8; Orchestration 5ab663b555536b4adc28d40ad33c2e4e775ed1f3 |
| Cakupan |10 fitur substantif;60 AC khusus+6 bersama=66; seluruh32 BR mempunyai AC langsung dan24 SC dipetakan |
| Fase | P1 bukti/konfirmasi/feedback/kendali/jalur koreksi dasar; pemeriksaan lanjutan P2/fase3; format Passport bertahap; skor universal lanjutan bersyarat, AI fase5 |
| Dependensi planned | Commercial/Platform Operations/Insights; domain-model/access-data/integrations-events/quality-operations dan delivery |
| Pertanyaan OPEN | [DEC-033/034/035](../00-governance/decisions.md), terkait005/006/007/008/009/010/011/015/025/027/028/029/031/032; tidak ada approval baru |

## 1. Cara membaca, fase dan batas sumber
**B** adalah arah blueprint dan sumber BR pada BUS; **U** adalah detail desain turunan; **A** adalah ilustrasi. Seluruh nama layar/status/field/kode alasan, workflow/checklist, policy fixture dan definisi laporan di sini U. Hanya pemilik mengesahkan; diam bukan persetujuan. Dokumen tidak mengubah blueprint utama, menulis coding aplikasi, menetapkan harga/SLA/retensi/bobot/skala, legalitas/KYC/issuer integrations atau mengarang wawancara/validasi pelanggan.

Trust menyediakan **provenance, outcome berscope, konteks dan proses koreksi**, bukan jaminan semua peserta kompeten atau semua informasi benar. Pisahkan actor manusia, subject/author/target party, membership, mandat tindakan, actual participation, assignment reviewer dan resource grant. Profesional independen tidak memerlukan organisasi fiktif.

Self-claim, identitas checked, sertifikasi diperiksa, konfirmasi kontribusi, putusan mutu Acceptance, performance context, opini/review, report/dispute, validity, publication rights, Passport snapshot, delivery dan pembayaran adalah dimensi berbeda. Status source tidak dihasilkan dari jumlah klik, pesan sent/read, score, pembayaran atau kurangnya riwayat.

### Prioritas dan ruang uji
P1 bukti dasar, konfirmasi, feedback terstruktur, koreksi dan kontrol akses dapat dibantu manual. Pemeriksaan/integrasi lanjutan mengikuti P2/fase mutu BP-13/17; standar Passport/interoperabilitas tidak diasumsikan tersedia. Skor universal hanya kelak jika bukti dan metodologi cukup serta disahkan; AI/intelijen fase5. Menulis desain/AC lanjutan tidak membuat fitur itu tersedia di MVP. AC yang memerlukan fase/metodologi memakai fixture explicitly enabled dan dasar sah; tanpa itu diuji gate tertahan.

## 2. Kontrak T-01–T-08 berlaku pada SETIAP fitur
| ID | Perilaku bersama |
|---|---|
| T-01 | Cek actor/party/konteks, membership jika representasi, mandat tindakan/scope, actual involvement/standing bila relevan dan resource/tujuan efektif pada baca/cari/preview/mutasi/proses/delivery/serah ekspor. Admin/assignment/payer/read grant/edge bukan authority penilaian atau izin child. Revoke efektif menahan tindakan berikutnya walau proyeksi/cache/indeks tertunda; source hak tidak terbukti menahan aksi bergantung. |
| T-02 | Mutasi membawa object/base/source_revision dan logical_action_id; cek ulang hak/versi saat efek. ID+payload sama satu efek logis, isi beda ID sama konflik. Mutasi penting dan audit wajib konsisten; audit gagal bukan sukses. Timeout unknown → SAVE_UNCONFIRMED, source/action ID direkonsiliasi sebelum retry; callback usang tidak overwrite. Tidak menjanjikan transaksi semua modul atomik. |
| T-03 | Audit actor/party/resource/scope/version/source/method/policy, authority/standing/rights, effective_at/recorded_at, action/attempt ID, reason/outcome/limitations aman dan dapat ditelusuri. Atribusi historis tetap. Jangan menaruh credential/token/payload privat bebas ke log/feed. Retensi/redaksi/ukuran/umur ID masih OPEN. |
| T-04 | Delivery pending/sent/failed berbeda decision/confirmation/release/appeal/source applied. Recipient/current rights diperiksa saat kirim dan saat konten dibuka; ringkasan minimum/rujukan aman. Gagal delivery tidak membatalkan putusan sah; retry delivery tidak mengulang mutasi. Nonrespons bukan agreement/confirmation/rating buruk. Kanal final DEC-009 OPEN, tanpa fallback menghubungi luar otomatis. |
| T-05 | Semua layar mempunyai empty sah+aksi yang boleh, loading/belum tahu, success hanya ID/revisi tersimpan, validation per field, denied aman, conflict, dependency-unavailable, policy-required dan save-unconfirmed. Loading/unknown bukan0/buruk/empty. Konflik muat basis berizin/tinjau diff/reconcile, bukan overwrite. Draft lokal dipertahankan hanya sejauh hak masih sah; data privat dicabut tidak ditampilkan dari cache. |
| T-06 | Policy minimum/katalog/metode/reviewer/standing/skala/timing/format/retensi/metodologi belum dipilih → POLICY_REQUIRED pada aksi bergantung; fase belum available → PHASE_NOT_ENABLED; source tak dapat diperiksa → DEPENDENCY_UNAVAILABLE. Waktu/status/aktor otoritatif dari source sistem, zona/urutan/cutoff jelas. Expiry T mengikuti policy source/fixture eksplisit sebelum/tepat/sesudah, tanpa angka produksi rekaan. |
| T-07 | Evidence/result/contribution/review/decision/permission terikat subject/scope/unit/version/purpose. Current v2 tidak mengganti v1 diam-diam; v2 tidak mewarisi checked/confirmed/approval/izin v1. Effective source berbeda projection applied; koreksi perlu reconcile dan gap terlihat. Expired/private/unavailable/no-history bukan false/fraud/score0. Ringkasan subset tidak mengklaim coverage lengkap atau membuka excluded items privat. |
| T-08 | Fitur hanya mengubah objek miliknya. Kewenangan penulis/subjek/pemilik data berbeda; subject bukan editor semua kritik, author bukan pemilik semua sumber. Confirmation/review/Passport/paid/report/SLA/ack/arsip tidak auto-accept/pay/score/publish/ubah kontrak/NSM. Payer tidak membeli kinerja lebih tinggi; source mutu/komitmen/akses tetap pemilik domain. |

Kode alasan konseptual, bukan API/HTTP/schema fisik. Batas teks/berkas/presisi/kuota/rate/retensi/jendela banding/delivery belum dianggap unlimited. Tabel kartu di bawah memberi alur/field/gate khusus, tidak digantikan shared contract. AC061–066 berlaku lintas fitur applicable.

## 3. Inventaris fitur
| ID | Cakupan | AC khusus | Fase |
|---|---|---|---|
| FEAT-TRUST-001 | Profil kepercayaan dan provenance | AC-TRUST-001–006 | P1/MVP bukti dasar dan label; tanpa skor universal |
| FEAT-TRUST-002 | Kasus pemeriksaan dan validitas bukti | AC-TRUST-007–012 | P1 pemeriksaan dasar/manual; pemeriksaan/integrasi lanjutan P2/fase3 sesuai kesiapan |
| FEAT-TRUST-003 | Konfirmasi pengalaman berlingkup | AC-TRUST-013–018 | P1 konfirmasi dasar; reminder/integrasi lanjut hanya setelah policy/fase |
| FEAT-TRUST-004 | Catatan hasil dan konteks kinerja | AC-TRUST-019–024 | P1 ringkasan hasil/konteks; analisis kinerja lebih dalam mengikuti fase dan data |
| FEAT-TRUST-005 | Ulasan peserta dan integritas | AC-TRUST-025–030 | P1 feedback terstruktur; release/timing dan mekanisme integritas lanjutan memerlukan policy |
| FEAT-TRUST-006 | Tanggapan, koreksi dan propagasi | AC-TRUST-031–036 | P1 jalur tanggapan/koreksi dasar; rekonsiliasi turunan berkembang sesuai fase |
| FEAT-TRUST-007 | Laporan, moderasi dan banding | AC-TRUST-037–042 | P1 jalur penanganan dasar/manual; pendalaman policy bertahap, tanpa arbitrase otomatis |
| FEAT-TRUST-008 | Hak penggunaan, publikasi dan histori | AC-TRUST-043–048 | P1 kendali dasar resource/tujuan/pemirsa, revoke dan akses historis bersyarat |
| FEAT-TRUST-009 | Trust Passport dan batas metodologi | AC-TRUST-049–054 | P1 ringkasan bukti berizin; format Passport lebih lanjut bertahap; skor universal lanjutan bersyarat, AI fase5 |
| FEAT-TRUST-010 | Operasi, audit, komersial dan metrik | AC-TRUST-055–060 | P1 catatan/manual/audit/metrik dasar; integrasi/analitik lanjutan sesuai fase |


<a name="alur-feat-trust-001"></a>

## FEAT-TRUST-001 — Profil kepercayaan dan provenance

Pada profil kepercayaan, tampilkan asal klaim dan apa yang telah diperiksa. Pembaca dapat membedakan identitas perusahaan yang sah dari sertifikat yang baru diklaim.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemirsa membuka profil kepercayaan"] --> B["Pilih klaim dan periksa asal buktinya"]
  B --> C{"Ada verifikasi berlaku pada klaim ini?"}
  C -->|Ya| D["Tampilkan lingkup dan waktu pemeriksaan"]
  C -->|Tidak| E["Labeli klaim sesuai bukti yang tersedia"]
```

Sumber: BP-02/07/10/13/17/20; BR-TRUST-001, BR-TRUST-002, BR-TRUST-004, BR-TRUST-005, BR-TRUST-027; BUS§6/10/11.
Fase: P1/MVP bukti dasar dan label; tanpa skor universal. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menjelaskan siapa mengklaim apa, scope kontribusi dan sumbernya, tanpa menyamakan jenis bukti atau mewariskan pengalaman organisasi ke setiap anggota. |
| Dependensi / prasyarat | Identity subject/actor/party/mandat; Capability profil/claim/evidence ID; fitur002/003 sebagai sumber putusan pemeriksaan/confirmation; fitur008 current rights. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Editor dengan mandat scope boleh mengusulkan klaim miliknya; pemirsa hanya ringkasan/child sesuai tujuan. Wakil organisasi dan D independen memakai party yang tepat; admin/payer bukan editor seluruh bukti. |
| Pemicu / alur normal | 1. Buka Profil kepercayaan pada subject yang tepat. 2. Pilih jenis bukti dan isi kontribusi/scope/periode/source/versi. 3. Sistem membaca rujukan Capability/hasil internal berizin, atau menerima external self-claim berlabel tanpa proyek fiktif. 4. Simpan declared revision dengan gap/keterbatasan. 5. Tampilkan dimensi claim/checked/confirmed/validity/visibility terpisah, beserta sumber/date/scope. 6. Ajukan pemeriksaan/confirmation lewat fitur002/003; label outcome hanya dibaca dari sumber sah. |
| Alternatif | Pengalaman tim/organisasi dapat dicatat dengan atribusi per kontribusi, bukan seluruh hasil menjadi milik actor. Profil baru/tanpa riwayat tetap berguna dan tampil bukti belum cukup. Bukti privat/unavailable hanya gap aman, bukan count/nama tersembunyi. Rename tidak mengganti subject ID. |
| Gagal / konflik / retry | Subject/scope/source minimum tak cocok → INVALID_INPUT atau POLICY_REQUIRED pada aksi bergantung; draft gap boleh disimpan sesuai hak. Source unavailable tidak diubah jadi0/bukti buruk. Revisi v2 tidak mewarisi checked/confirmed/izin v1; konflik source/base revision dimuat ulang, bukan overwrite. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Profil dengan kelompok jenis bukti, form Klaim/Kontribusi, detail provenance/status/date/scope/limitation, aksi tambah/edit versi/ajukan pemeriksaan/konfirmasi/buka sumber berizin. Empty menampilkan belum ada bukti dan aksi sah; loading belum tahu, bukan reputasi buruk. |
| Data / field / validasi | Wajib pada declared yang layak: subject_party_id/type, evidence_id/type, claim/contribution_scope, source_kind/ref/version, date/period, actor_context, base_revision/action_id, limitation/known_gap dan usage_basis bila dipakai. Claim text/source external dari editor adalah pernyataan, bukan outcome otoritatif. Referensi internal harus unit/party/version cocok. Reviewer/outcome berasal sumber, bukan field bebas editor. |
| Status / invariant | draft→declared revision; checked/confirmed/expired/disputed/visibility adalah dimensi rujukan terpisah. Revisi material baru tertaut dan outcome lama tetap scope lama. Tidak auto-accept/pay/score/verified universal. |
| Efek / notifikasi / audit | Audit author/party/source/scope/version/reason dan outcome save; notifikasi permintaan via002/003 minimum berizin, bukan broadcast profil. Output ke Capability berupa evidence/decision refs yang sama, tidak menciptakan dua confirmation independen. |
| Keputusan / fase tertahan | DEC-033/035/005/006/015: katalog/minimum/provenance, atribusi dan hak ringkasan; tidak ada validasi pasar/sertifikasi hukum. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur001
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-001 | BR-TRUST-001, BR-TRUST-004, BR-TRUST-005 | **Given** klaim sertifikat v1 memiliki sumber/scope tetapi hanya identitas organisasi yang diperiksa. **When** pemirsa berhak membuka profil. **Then** sertifikat tetap self-claim dan identitas checked hanya scope terkait dengan sumber/date/version; tidak ada verified universal. |
| AC-TRUST-002 | BR-TRUST-002 | **Given** actor hanya berkontribusi sebagian dan subject organisasi memiliki pengalaman lebih luas. **When** actor menambahkan pengalaman pribadinya. **Then** sistem menyimpan peran/unit/source miliknya, tidak mewariskan seluruh hasil organisasi atau anggota lain. |
| AC-TRUST-003 | BR-TRUST-004 | **Given** evidence v1 sudah diperiksa dan pemilik mengubah substansi menjadi v2. **When** versi baru disimpan. **Then** v1 tetap tertaut dan outcome/izin lama tidak otomatis berlaku untuk v2; review ulang yang relevan ditunjukkan. |
| AC-TRUST-004 | BR-TRUST-005 | **Given** pemilik mempunyai pengalaman luar platform tanpa source participation/acceptance internal. **When** ia menyimpan klaim berizin. **Then** external self-claim berlabel tersimpan tanpa membuat proyek/Join/decision accepted fiktif atau API issuer terverifikasi. |
| AC-TRUST-005 | BR-TRUST-027 | **Given** profil baru tidak memiliki riwayat atau evidence yang dapat dibaca pemirsa. **When** profil dimuat. **Then** tampil bukti belum cukup/coverage sesuai hak, bukan skor0/tidak kompeten/fraud atau count bukti privat. |
| AC-TRUST-006 | BR-TRUST-001, BR-TRUST-004 | **Given** source evidence belum dapat diperiksa dan minimum per jenis belum disahkan. **When** editor meminta label checked. **Then** pengajuan menampilkan source/policy gap; tidak mengubah unknown/self-claim menjadi checked atau mengarang source/metode. |


<a name="alur-feat-trust-002"></a>

## FEAT-TRUST-002 — Kasus pemeriksaan dan validitas bukti

Untuk memeriksa dokumen, catat objek, pemeriksa, bukti dan masa berlaku yang relevan. Bila bukti kedaluwarsa, tunjukkan batas kegunaannya pada pemeriksaan berikutnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah memeriksa dokumen"] --> B["Cocokkan subjek, penerbit, versi dan masa berlaku"]
  B --> C{"Bukti memenuhi dasar pemeriksaan?"}
  C -->|Ya| D["Catat hasil beserta lingkup validitas"]
  C -->|Tidak| E["Catat kekurangan atau minta pemeriksaan ulang"]
```

Sumber: BP-10/12/14/17/19/20; BR-TRUST-006, BR-TRUST-007, BR-TRUST-008, BR-TRUST-009, BR-TRUST-028; BUS§6/10/11.
Fase: P1 pemeriksaan dasar/manual; pemeriksaan/integrasi lanjutan P2/fase3 sesuai kesiapan. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mencatat metode, penugasan, konflik, bukti dan outcome pemeriksaan berscope, dengan validitas/recheck terpisah dari pembayaran layanan. |
| Dependensi / prasyarat | Fitur001 evidence/version; Identity mandat/grant; policy metode/checklist/reviewer/expiry; Commercial reference order planned, tidak wajib transaksi untuk label bukti. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pemohon mengajukan bukti yang berhak; operasi menata intake/assignment; reviewer berwenang pada scope/metode memutus. Konflik diungkap sesuai hak; self-check tidak ditampilkan independen, support bukan penentu outcome. |
| Pemicu / alur normal | 1. Buka Ajukan pemeriksaan dari evidence v1. 2. Pilih scope/tujuan dan rujukan metode/checklist berizin. 3. Catat required evidence/gap, reviewer assignment/competence/otoritas dan conflict. 4. Reviewer meninjau apa yang benar-benar dapat diperiksa; minta evidence bila kurang. 5. Simpan putusan terbatas dengan sumber/metode/reviewer/date/outcome/reason/limits dan akhir berlaku jika relevan. 6. Profil membaca rujukan; saat expiry/recheck, buka kasus versi baru tertaut. |
| Alternatif | Metode manual yang disahkan boleh dipakai tanpa mengklaim issuer API tersedia. Outcome needs-evidence/unassessable berbeda bukti gagal pemeriksaan dan fraud. Payer/order/scope layanan dicatat terpisah, tidak memberi positive outcome. Tim kecil dapat merangkap fungsi tetapi tidak mengarang independensi. |
| Gagal / konflik / retry | Policy reviewer/metode/minimum atau source rights tak cukup → tahan putusan, tampil gap. Evidence berubah saat review → konflik/review basis ulang. Expiry T diperiksa saat tampil/evaluasi meski pekerjaan pembaruan tertunda; tidak tetap active karena cache. Audit/hasil save unknown → reconcile. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Form intake, checklist minimum/gap, panel Assignment & konflik, Review evidence berizin, Putusan terbatas, detail validity/recheck/source/reason. Empty case menawarkan ajukan sesuai hak; loading issuer bukan bukti gagal, success hanya ID/revisi putusan tersimpan. |
| Data / field / validasi | case_id/evidence_id+revision/subject/scope/purpose, method/checklist_revision, required_evidence refs/status, applicant/reviewer/authority/assignment/conflict refs, decision/outcome/reason/limitations, decided_at/source_dates/valid_until jika relevan, service_order_ref opsional. Sumber status/waktu/reviewer authority sistem; expiry setelah awal bila keduanya ada; clock/format/masa berlaku bukan angka baru yang dipilih di sini. |
| Status / invariant | draft/submitted→in-review→checked/needs-evidence/not-confirmed/unassessable beralasan sesuai policy; validity active/expired terpisah. Recheck case baru tertaut, tidak auto-pass. Pembayaran bukan transisi checked atau rating. |
| Efek / notifikasi / audit | Audit scope/metode/checklist/reviewer/conflict/outcome/evidence versi; notifikasi minimum kepada pihak berhak. Trust outcome tidak menimpa Acceptance, admin Identity atau kontrak. Delivery failed tidak membatalkan putusan sah. |
| Keputusan / fase tertahan | DEC-033/005/006/015/035/004: metode/level/standing/expiry/recheck dan commercial independence; tidak mengklaim legalitas/KYC/integrasi. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur002
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-007 | BR-TRUST-006, BR-TRUST-008 | **Given** metode/checklist/scope/reviewer/otoritas/bukti lengkap pada fixture sah. **When** reviewer menyelesaikan pemeriksaan. **Then** outcome terbatas beserta versi/metode/source/date/reason/limits tersimpan, bukan verified seluruh kemampuan atau putusan mutu Acceptance. |
| AC-TRUST-008 | BR-TRUST-007 | **Given** reviewer diusulkan adalah pemohon atau punya konflik yang belum ditangani policy. **When** case ditugaskan atau putusan independen diminta. **Then** konflik/gap dicatat dan penilai yang memenuhi policy diperlukan; tidak menamai self-check sebagai independen. |
| AC-TRUST-009 | BR-TRUST-006, BR-TRUST-008 | **Given** source unavailable atau metode/minimum/izin wajib belum tersedia. **When** pemeriksaan hendak diputus. **Then** needs-evidence/unassessable/policy gap dibedakan dari gagal pemeriksaan/fraud dan tidak diisi putusan positif palsu. |
| AC-TRUST-010 | BR-TRUST-009 | **Given** sertifikat scope tertentu berakhir pada T dan histori berizin tersedia. **When** waktu sumber mencapai T dan profil/evaluasi dibuka. **Then** klaim bukti aktif dihentikan dengan label expired/date/source; histori bukan bukti fraud atau pemeriksaan baru. |
| AC-TRUST-011 | BR-TRUST-009, BR-TRUST-008 | **Given** case lama checked v1 tetapi evidence/recheck memakai v2. **When** pemohon membuka recheck. **Then** case/versi baru tertaut dan belum pass sampai pemeriksaan sah; outcome/masa berlaku v1 tidak diwariskan. |
| AC-TRUST-012 | BR-TRUST-028, BR-TRUST-008 | **Given** order pemeriksaan dibayar tetapi evidence scope masih kurang. **When** hasil case dibuat. **Then** service reference terpisah dari outcome; kebutuhan bukti tetap dan tidak menaikkan rating/kualitas atau memberi badge tanpa pemeriksaan. |


<a name="alur-feat-trust-003"></a>

## FEAT-TRUST-003 — Konfirmasi pengalaman berlingkup

Untuk mengonfirmasi pengalaman, sebutkan proyek, unit hasil dan peran penyedia. Pemeriksa dapat menautkan konfirmasi pada kontribusi yang benar-benar didukung bukti.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyedia meminta konfirmasi pengalaman"] --> B["Rujuk unit hasil dan peran kontributor"]
  B --> C{"Pemberi konfirmasi berwenang atas unit itu?"}
  C -->|Ya| D["Catat kontribusi yang dikonfirmasi"]
  C -->|Tidak| E["Tahan klaim konfirmasi dan minta dasar"]
```

Sumber: BP-10/11/12/13; BR-TRUST-010, BR-TRUST-011; BUS§6/10/11.
Fase: P1 konfirmasi dasar; reminder/integrasi lanjut hanya setelah policy/fase. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mendapat respons dari pihak eligible atas kontribusi/versi tertentu tanpa menyamakan konfirmasi keterlibatan dengan kualitas atau izin publikasi. |
| Dependensi / prasyarat | Evidence/claim fitur001 dan Capability005; actual involvement/standing dari sumber Join/Agreement atau bukti eksternal sesuai policy; Identity current authority; fitur008 izin melihat sumber. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pemohon memilih target eligible; hanya target actor/party sah yang merespons scope-nya. Pemohon tidak mengisi respons target; pihak satu organisasi tidak otomatis pihak independen. Permintaan dijalankan hanya dalam alur produk yang kelak diimplementasikan, bukan menghubungi siapa pun pada sesi ini. |
| Pemicu / alur normal | 1. Pilih evidence/contribution v1 dan Minta konfirmasi. 2. Tentukan target/party/scope/tujuan dan bahan yang target berhak lihat. 3. Sistem validasi standing/keterlibatan/mandat/current rights, kunci versi lalu simpan requested. 4. Target membuka rujukan aman dan memilih confirm/decline/needs-correction beserta scope/reason sesuai policy. 5. Respons disimpan dengan actor/party/date/source dan profil hanya menampilkan cakupan yang direspons. 6. Ubah material klaim memakai request versi baru tertaut. |
| Alternatif | Nonrespons tetap request/nonresponse menurut policy; reminder/withdraw/cancel tidak membuat declined atau confirm otomatis. Konflik posisi ganda harus dinyatakan/ditinjau, bukan otomatis independen. Target boleh meminta koreksi dengan alasan tanpa membuat quality verdict. |
| Gagal / konflik / retry | Target standing tidak terbukti/hak bahan kurang → tahan request/response terkait dengan gap aman. Source unavailable bukan auto-confirm. Request berubah/withdraw versus respons bersaing diperiksa terhadap revisi efektif dan authority; response tidak ditimpa callback lama. Retry mengikuti action ID. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Form scope/target/preview, Daftar request dengan delivery terpisah, halaman target Review kontribusi, tombol confirm/decline/needs-correction/withdraw bila berhak, detail respons versi lama-baru. Empty tidak berarti reputasi buruk; loading bukan tidak merespons. |
| Data / field / validasi | request_id/evidence_id/revision/subject/contribution_scope/context/source involvement/target actor-party/authority refs/purpose/visible evidence refs wajib saat request; response_id/respondent/outcome/reason sesuai policy/responded_at/request revision dari sumber. Delivery pending/sent/failed terpisah, policy clock/standing/retry belum memilih angka. |
| Status / invariant | requested→confirmed/declined/needs-correction/cancelled/superseded sesuai sumber/otoritas; nonresponse tidak otomatis declined. Respons sah scope v1 tidak menjadi confirmation semua hasil/v2. Source acceptance/paid/publication tetap terpisah. |
| Efek / notifikasi / audit | Audit target/standing/evidence version/respons/otoritas; notifikasi minimum recipient berhak saat kirim/buka. Retry delivery tidak mengulang response; tidak ada publikasi dokumen atau contact outside otomatis. |
| Keputusan / fase tertahan | DEC-033/034/035/015: target/independensi/unit/timing/withdrawal dan visibility; channel DEC-009 OPEN. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur003
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-013 | BR-TRUST-010, BR-TRUST-011 | **Given** target eligible berwenang melihat dan mengonfirmasi contribution v1 pada scope tertentu. **When** target confirm atas request itu. **Then** respons actor/party/scope/version/date tercatat, bukan quality acceptance, pemeriksaan universal atau izin publikasi. |
| AC-TRUST-014 | BR-TRUST-010 | **Given** pemohon mencoba menulis respons atas nama target atau actor tidak punya standing target. **When** aksi confirm dikirim. **Then** ditolak tanpa memalsukan independent confirmation atau menambah mandat/grant. |
| AC-TRUST-015 | BR-TRUST-011 | **Given** request hanya sent/read dan target belum merespons. **When** profil atau evaluasi dibuka. **Then** delivery/nonresponse ditampilkan terpisah, tanpa auto-confirm/decline atau rating buruk. |
| AC-TRUST-016 | BR-TRUST-010, BR-TRUST-011 | **Given** evidence v1 confirmed lalu kontribusi berubah material ke v2. **When** pemohon ingin memakai confirmation lama. **Then** v1 tetap tertaut dan v2 memerlukan request/review relevan baru, tidak mewarisi respons. |
| AC-TRUST-017 | BR-TRUST-010 | **Given** target mengaku posisi ganda dan dasar independensi/keterlibatan belum dapat dibuktikan. **When** request/response dinilai. **Then** conflict/standing gap ditunjukkan dan label independen ditahan, bukan menganggap anggota lain otomatis pihak independen. |
| AC-TRUST-018 | BR-TRUST-011 | **Given** withdraw/response bersaing dari revision sama dengan policy fixture eksplisit dan satu keputusan sudah efektif. **When** aksi berikutnya diproses. **Then** versi/otoritas terkini direkonsiliasi tanpa overwrite respons sah atau menganggap withdrawal request otomatis menghapusnya. |


<a name="alur-feat-trust-004"></a>

## FEAT-TRUST-004 — Catatan hasil dan konteks kinerja

Saat mencatat kinerja, jelaskan lingkungan kerja, lingkup kewajiban dan sumber hasil. Pembaca kemudian dapat menilai apakah pengalaman tersebut relevan untuk peluang baru.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah menyusun catatan kinerja"] --> B["Cocokkan kewajiban dengan putusan sumber"]
  B --> C{"Hasil dan konteks dapat ditelusuri?"}
  C -->|Ya| D["Simpan catatan kinerja berlingkup"]
  C -->|Tidak| E["Tandai keterbatasan data"]
```

Sumber: BP-09/10/11/16/20; BR-TRUST-012, BR-TRUST-013, BR-TRUST-027; BUS§6/10/11.
Fase: P1 ringkasan hasil/konteks; analisis kinerja lebih dalam mengikuti fase dan data. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menyajikan fakta hasil dan waktu pada scope/versi/peran yang tepat tanpa menyimpulkan mutu/kesalahan dari task done, alert atau riwayat yang kurang. |
| Dependensi / prasyarat | Join actual involvement/peran/periode; Agreement baseline/criteria/perubahan sah; Acceptance result/unit/decision/correction/eligibility; Orchestration actual/forecast/obstacle/cutoff/coverage sesuai fase yang tersedia. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pembaca/penyusun ringkasan hanya scope/resource/tujuan yang sah. Author penilaian punya eligibility terpisah; akses ringkasan tidak membuka seluruh source privat atau mengizinkan manipulasi keputusan mutu. |
| Pemicu / alur normal | 1. Buka Catatan hasil pada subject dan unit kontribusi. 2. Pilih periode/scope/sumber yang applicable. 3. Sistem membaca versi baseline/criteria/result/decision, status partisipasi dan perubahan efektif. 4. Tampilkan hasil accepted/partial/rework/pending/cancelled serta aktual/forecast/hambatan berikut cutoff/coverage. 5. Pemirsa melihat keterbatasan dan boleh menautkan request koreksi lewat006 atau menulis ulasan eligible lewat005. 6. Source revision/correction memicu tinjauan ulang tanpa mengganti histori. |
| Alternatif | Scope cancelled/partial/rework boleh punya factual context sesuai hak/policy, tidak dilabel kolaborasi berhasil. External experience masih self-claim sesuai001. Hambatan di luar kendali hanya dinyatakan bila bersumber, bukan pembenaran default. Identitas checked tidak membuktikan kemampuan semua layanan. |
| Gagal / konflik / retry | Source actual/baseline/criteria/private evidence tak dapat diperiksa → gap/unknown aman, bukan0/gagal/salah. Mis-scoped decision/unit tidak dipakai sebagai accepted seluruh proyek. Konflik versi assessment memuat basis terbaru; pending source correction dibedakan projection applied. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Kartu kontribusi/hasil dengan scope/result-version/baseline-criteria, tabel planned/actual/forecast/perubahan, panel hambatan dan coverage, aksi buka sumber berizin/request correction/review. Empty/lacking data menyebut cakupan, loading bukan penilaian buruk. |
| Data / field / validasi | subject/contribution_ref, collaboration/package/unit/party-role/period, result+decision+criteria+baseline IDs/revisions, approved_change refs, actual/forecast timestamps+source+assumptions, obstacle refs/status/cutoff/coverage/limitations dan assessment_revision. Tidak membuat tanggal komitmen, probabilitas, skor, penyebab atau kerugian dari graph tanpa dasar/metode. |
| Status / invariant | Context current/needs-review/unknown adalah proyeksi, status mutu/komitmen tetap source. Partial/cancelled/paid/close tidak mengubah accepted/NSM. Correction version tertaut tidak memalsukan waktu historis atau mengalihkan kontribusi. |
| Efek / notifikasi / audit | Audit source/version/filter/cutoff/limitation dan perubahan projection; rujukan koreksi/ulasan berizin. Tidak auto-punish/pay/score/publish/ubah baseline atau menerima hasil. |
| Keputusan / fase tertahan | DEC-033/034/035 dan027/028/029/031: unit/context/eligibility/source correction/freshness dan fairness. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur004
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-019 | BR-TRUST-012 | **Given** partisipasi/peran dan result unit v1 mempunyai decision Acceptance sah serta criteria/baseline scope yang tepat. **When** catatan hasil dibaca. **Then** status/unit/sumber/versi ditampilkan sesuai cakupan, bukan accepted seluruh proyek hanya karena satu unit diterima. |
| AC-TRUST-020 | BR-TRUST-012 | **Given** task done, input receipt, edge ready, close administratif atau paid ada tetapi hasil masih partial/rework. **When** ringkasan kinerja dihitung. **Then** dimensi status sumber tetap berbeda dan tidak dilabel seluruh kolaborasi berhasil atau hasil accepted. |
| AC-TRUST-021 | BR-TRUST-013 | **Given** jadwal baseline berubah sah dan ada aktual/forecast/obstacle bersumber. **When** kinerja waktu ditinjau. **Then** versi perubahan, asumsi dan coverage ditampilkan; keterlambatan/alert/SLA bukan kesalahan tunggal/penalti/rating otomatis. |
| AC-TRUST-022 | BR-TRUST-027 | **Given** subject baru atau hanya sebagian bukti terlihat karena izin. **When** pemirsa membandingkan hasil. **Then** bukti belum cukup/keterbatasan scope ditampilkan tanpa skor0/tidak kompeten/fraud atau membocorkan count privat. |
| AC-TRUST-023 | BR-TRUST-012, BR-TRUST-013 | **Given** baseline/actual/decision source unavailable atau scope referensi tidak cocok. **When** assessment diminta. **Then** gap/unknown dan source cutoff terlihat, bukan accepted/gagal/salah/default angka waktu yang direka. |
| AC-TRUST-024 | BR-TRUST-013 | **Given** pihak menambahkan sanggahan konteks tentang hambatan yang belum terbukti. **When** catatan dinilai ulang. **Then** sanggahan/source/reason tertaut untuk peninjauan, bukan langsung dianggap hambatan di luar kendali terbukti atau menulis ulang baseline/decision. |


<a name="alur-feat-trust-005"></a>

## FEAT-TRUST-005 — Ulasan peserta dan integritas

Sebelum menerima ulasan, periksa hubungan pemberi ulasan dengan kolaborasi. Jika hubungan dipersoalkan, simpan dasar penelaahan bersama ulasannya.

**Alur fitur**

```mermaid
flowchart TD
  A["Peserta mengirim ulasan"] --> B["Periksa keterlibatan dan hak mengulas"]
  B --> C{"Pemberi ulasan memenuhi syarat?"}
  C -->|Ya| D["Catat ulasan melalui alur yang berlaku"]
  C -->|Tidak| E["Tahan ulasan untuk penelaahan"]
```

Sumber: BP-10/12/13/20; BR-TRUST-014, BR-TRUST-015, BR-TRUST-016, BR-TRUST-017; BUS§6/10/11.
Fase: P1 feedback terstruktur; release/timing dan mekanisme integritas lanjutan memerlukan policy. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mencatat pengalaman peserta nyata dengan pemisahan fakta/opini dan gate publikasi yang adil, tanpa ulasan palsu, skala rekaan atau veto kritik otomatis. |
| Dependensi / prasyarat | Join actual involvement/standing, Agreement paket/peran, context fitur004; fitur008 usage/publication policy; fitur006 response/correction dan007 report/moderation. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Actor yang berwenang menulis untuk author party pada scope/periode nyata, subject berbeda/relasinya diungkap sesuai policy. Pemirsa/read grant/membership bukan bukti keterlibatan. Pemilik profil tidak punya editor role pada ulasan pihak lain. |
| Pemicu / alur normal | 1. Buka Beri ulasan dari scope pengalaman. 2. Sistem mengecek actual involvement/author authority/unit/periode. 3. Isi dimensi/definisi yang dipilih policy, fakta/source refs dan opini/komentar terpisah, limitation serta declaration konflik/insentif. 4. Simpan draft/submitted dan tinjau checklist isi/duplikasi/standing/hak data/timing. 5. Bila gate rilis/pemirsa terpenuhi, rilis version dengan sumber dan konteks. 6. Subjek dapat tanggapan/koreksi via006; laporan dugaan ke007, bukan perubahan langsung oleh subjek. |
| Alternatif | Scope cancelled/rework/partial tidak otomatis tidak eligible; tentukan scope/timing berdasarkan involvement policy, bukan proyek sukses semata. Duplikat/revisi tertaut pada unit author-subject, tidak banyak bukti independen. Kritik/opini negatif tetap melalui policy yang sama, bukan disembunyikan hanya atas keberatan subjek. |
| Gagal / konflik / retry | Standing/period/scope tak terbukti → tahan participant-review label; informasi private/tuduhan diproses policy tanpa menyatakan fakta platform. Dimensi/skala/release timing belum ditetapkan → POLICY_REQUIRED pada aksi bergantung; tidak memilih bintang/bobot/blind-review/window hari otomatis. Konflik versi/revoke di commit → reconcile/deny. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Form ulasan dengan scope/periode/relasi/dimensi/fakta-opini/limitation/declaration, preview pemirsa, checklist eligibility/duplikasi, detail status draft/submitted/eligible/released/withheld dan link response/report. Empty sah menawarkan aksi sesuai standing; loading eligibility bukan ditolak/eligible. |
| Data / field / validasi | review_id/base_revision/action_id, author_actor/party/authority, subject_party, involvement_ref+version/unit/scope/period/relationship, review_definition/dimensions_revision, factual_observations/source_refs, opinion/comment, limitations/conflict/incentive declarations, release_policy/usage_basis/audience wajib menurut transisi. Ukuran teks/dimensi/nilai opsional/wajib per policy, bukan skala angka dibuat penulis; waktu/status sistem. |
| Status / invariant | draft→submitted→eligible→released atau withheld/restricted beralasan; eligibility bukan publication. Edit/withdraw/release mengikuti policy dan revisi tertaut. Invitation sent/nonresponse bukan published/accepted; review tidak menjadi verification/quality decision. |
| Efek / notifikasi / audit | Audit author/standing/unit/definition/content version/eligibility/release dan reason aman; notifikasi subjek/owner case minimum berizin. Tidak menaikkan rating karena bayar/incentive atau menjadikan dugaan duplikasi pelanggaran terbukti. |
| Keputusan / fase tertahan | DEC-034/035/015/020/029: unit/author rights/timing/dimensions/release/dedup/incentive dan privacy. Tidak mengarang default sanksi atau formula. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur005
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-025 | BR-TRUST-014, BR-TRUST-015, BR-TRUST-016 | **Given** author benar terlibat dan berwenang, isi/factual refs/opini serta policy timing/hak/rilis fixture sah terpenuhi. **When** ia mengajukan dan merilis ulasan pada scope itu. **Then** ulasan eligible/released version tercatat dengan peran/periode/definisi/keterbatasan; bukan badge pemeriksaan atau decision Acceptance. |
| AC-TRUST-026 | BR-TRUST-014 | **Given** actor hanya pemirsa luar atau anggota organisasi tanpa bukti actual involvement scope. **When** ia mencoba menulis sebagai participant-review. **Then** label/tindakan ditahan dengan standing gap tanpa membuat partisipasi atau pengalaman fiktif. |
| AC-TRUST-027 | BR-TRUST-015 | **Given** penulis menyampaikan pengamatan dengan evidence terbatas dan opini evaluasi. **When** ulasan disimpan/ditinjau. **Then** fakta bersumber dan opini/keterbatasan dipisah; tuduhan tidak ditampilkan sebagai fakta platform dan bukti privat tidak disalin bebas. |
| AC-TRUST-028 | BR-TRUST-016 | **Given** release timing/dimensi/skala atau dasar publikasi wajib belum dipilih. **When** rilis diminta. **Then** status pending/policy gap ditampilkan, tanpa auto-publish, bintang/bobot/jendela hari/blind-review rekaan atau sent sebagai consent. |
| AC-TRUST-029 | BR-TRUST-014, BR-TRUST-016 | **Given** D eligible pada paket cancelled/rework dan menyampaikan kritik negatif dengan scope yang sah menurut fixture. **When** eligibility/rilis ditinjau. **Then** tidak ditolak hanya karena hasil tidak sukses/negatif atau subjek tidak menyukai kritik; tetap cek timing/isi/hak sesuai policy. |
| AC-TRUST-030 | BR-TRUST-017 | **Given** pengalaman yang sama dikirim ulang/revisi atau konflik/insentif terdeklarasi ditemukan. **When** review dihimpun dan ditinjau. **Then** unit/author-subject/versi tertaut tanpa menggandakan bukti independen; dugaan manipulasi masuk pemeriksaan, bukan skor lebih tinggi atau pelanggaran otomatis. |


<a name="alur-feat-trust-006"></a>

## FEAT-TRUST-006 — Tanggapan, koreksi dan propagasi

Jika pihak yang dinilai menemukan kesalahan, tautkan tanggapan dan koreksi ke catatan asal. Periksa ringkasan turunan yang masih membawa informasi lama.

**Alur fitur**

```mermaid
flowchart TD
  A["Subjek mengajukan koreksi"] --> B["Tautkan tanggapan ke bukti asal"]
  B --> C{"Perubahan terverifikasi dan disahkan?"}
  C -->|Ya| D["Perbarui versi dan tinjau ringkasan turunan"]
  C -->|Tidak| E["Pertahankan sengketa beserta bukti"]
```

Sumber: BP-10/12/18; BR-TRUST-018, BR-TRUST-021; BUS§6/10/11.
Fase: P1 jalur tanggapan/koreksi dasar; rekonsiliasi turunan berkembang sesuai fase. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Memungkinkan subjek/penulis membetulkan konteks dengan versi dan sumber yang jelas tanpa mengedit pihak lain atau menutupi perubahan sumber terkini. |
| Dependensi / prasyarat | Fitur001–005 evidence/confirmation/context/review, fitur007 keputusan report/appeal, fitur008 rights; Acceptance/source domain pemilik keputusan; profile/Passport/discovery projections. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Subjek eligible memberi response/case, author mengoreksi isi miliknya sesuai policy. Putusan/ulasan orang lain hanya diminta review lewat case; moderator/penilai mempunyai scope tersendiri, bukan hak editor pemilik profil. |
| Pemicu / alur normal | 1. Buka objek/versi dan pilih Tanggapi, Koreksi milik saya, atau Ajukan koreksi. 2. Sistem cek standing/hak dan mematok versi scope/reason/source refs. 3. Response/own revision disimpan tertaut, atau case dikirim ke penilai berwenang via007. 4. Sumber berotoritas menetapkan perubahan bila sah. 5. Tampilkan effective source versus projection applied/cutoff/gap. 6. Reevaluate profile/Passport/discovery affected refs dengan hak terkini, jejak lama-baru berizin tetap. |
| Alternatif | Keberatan subjek bukan veto/delete kritik. Redaksi/retensi dapat membatasi payload lama tanpa membuang jejak minimal yang masih sah. Koreksi source Acceptance memperbarui referensi Trust yang terdampak, bukan menerima/menolak ulang hasil oleh Trust. Publikasi v2 perlu basisnya sendiri. |
| Gagal / konflik / retry | User mencoba edit outcome/ulasan pihak lain → denied/rujuk case. Stale callback atau concurrent correction/revoke tidak overwrite revision baru atau mempertahankan konten dicabut. Jika source effective belum projection applied, tampil pending reconciliation; aksi yang butuh basis baru ditahan. Unknown outcome save reconcile. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Panel Tanggapan, diff revisi/source version/reason, case tracker dan status effective/applied, daftar turunan berizin, aksi buka sumber/reconcile/request review. Loading diff bukan unchanged; empty response tidak berarti subjek setuju. |
| Data / field / validasi | response/correction_id, requester_actor/party/standing, target_object/type/version/scope, reason, old/new content/source_revision refs, evidence/usage rights, effective decision ref/time, projection_revision/applied_at/cutoff/coverage dan derivative_refs. Data pribadi/payload lama tetap retensi/ACL; ID/source status sistem, tidak field bebas pemilik profil. |
| Status / invariant | response submitted berbeda case submitted/in-review/decided; correction requested bukan effective. Effective source→pending-reconciliation→applied/unknown; old/new tertaut, no last-write-wins. Source domain accepted/contract/paid tidak diubah. |
| Efek / notifikasi / audit | Audit standing/old-new/reason/source/authority/affected projections; notifikasi aman pihak berhak dan delivery terpisah. Retry propagation tidak mengulang putusan sumber. Pembatasan baca berlaku langsung walau indeks belum applied. |
| Keputusan / fase tertahan | DEC-034/035/028/029/032: standing/edit/withdraw/correction/disposition/retention dan propagation ordering; bukan auto-arbitrase. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur006
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-031 | BR-TRUST-018 | **Given** subjek eligible mempunyai tanggapan atas review r1. **When** ia menyimpan response dengan reason/sumber berizin. **Then** response tertaut ke r1 dan atribusi benar, tanpa mengubah teks/putusan penulis atau menganggap diam sebagai setuju. |
| AC-TRUST-032 | BR-TRUST-018 | **Given** pemilik profil tidak setuju review pihak lain. **When** ia mencoba edit/delete review langsung. **Then** aksi ditolak/dirujuk ke correction/report case; tidak memperoleh veto kritik sah atau akses bukti privat. |
| AC-TRUST-033 | BR-TRUST-018, BR-TRUST-021 | **Given** author berwenang mengoreksi klaim/ulasan sendiri dari v1 ke v2 menurut policy fixture. **When** revisi disimpan. **Then** old/new/reason tertaut dan putusan/confirmation/permission v1 tidak diwariskan otomatis ke v2. |
| AC-TRUST-034 | BR-TRUST-021 | **Given** Acceptance/evidence source correction sah sudah effective v2 tetapi profile/Passport belum applied. **When** turunan dibuka atau tindakan perlu v2 diminta. **Then** pending reconciliation/cutoff/gap ditampilkan dan tindakan bergantung ditahan, bukan seluruh source dianggap atomik/current. |
| AC-TRUST-035 | BR-TRUST-021 | **Given** proyeksi versi baru sudah sah dan callback lama v1 datang kemudian. **When** propagasi diproses. **Then** v1 tidak menimpa versi baru, sumber/urutan direkonsiliasi dan histori tertaut; Trust tidak mengubah accepted/kontrak/pembayaran. |
| AC-TRUST-036 | BR-TRUST-018, BR-TRUST-021 | **Given** payload historis kini restricted menurut izin/retensi dan koreksi tetap perlu jejak. **When** response/diff/turunan dibaca. **Then** hanya referensi/metadata minimum yang masih sah tampil, bukan payload privat cache atau izin baca abadi atas versi lama. |


<a name="alur-feat-trust-007"></a>

## FEAT-TRUST-007 — Laporan, moderasi dan banding

Pelapor menyebut isi yang dipersoalkan dan menyertakan bukti yang boleh dipakai. Catat keputusan moderasi serta jalur banding agar keduanya dapat ditinjau terpisah.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelapor mempersoalkan isi profil"] --> B["Petugas memeriksa bukti dan konflik penelaah"]
  B --> C{"Dasar putusan moderasi mencukupi?"}
  C -->|Ya| D["Catat tindakan dan buka jalur banding"]
  C -->|Tidak| E["Minta bukti atau penelaah lain"]
```

Sumber: BP-10/12/19/20; BR-TRUST-017, BR-TRUST-019, BR-TRUST-020; BUS§6/10/11.
Fase: P1 jalur penanganan dasar/manual; pendalaman policy bertahap, tanpa arbitrase otomatis. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menangani dugaan penyalahgunaan/ketidakakuratan dengan standing, bukti, penilai dan alasan yang dapat ditelusuri serta jalur banding, tanpa menjadikan laporan sebagai vonis. |
| Dependensi / prasyarat | Evidence/review/correction refs001–006, Identity case authority, policy content/standing/conflict/hold/appeal, fitur008 hak bahan/kasus; Platform Operations detail planned. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pelapor/author/subject/party dengan standing sesuai policy mengajukan; moderator/reviewer scope terbatas memutus; penilai banding harus memenuhi pemisahan dari penilai awal. Read grant umum tidak membuka case/bukti privat. |
| Pemicu / alur normal | 1. Dari objek/versi pilih Laporkan atau Banding atas decision ref. 2. Catat standing/scope/reason dan bukti yang sah tanpa menyalin private payload ke feed. 3. Operasi validasi minimum/authority/conflict lalu assign penilai. 4. Penilai meninjau sumber/tanggapan relevan, mencatat apa yang belum bisa diperiksa. 5. Temporary hold hanya bila policy/otoritas/scope/reason terpenuhi. 6. Putusan beralasan tersimpan tertaut; banding memakai reviewer yang memenuhi pemisahan, outcome upheld/changed/remand/unassessable sesuai jenis. 7. Effects visibility/correction ke006/008, bukan putusan kontrak/mutu. |
| Alternatif | Laporan duplikasi/kolusi/insentif tetap dugaan sampai peninjauan. Subjek bisa tidak setuju tanpa semua kritik dihapus. Tidak ada penilai banding eligible → pending/gap dengan owner; bukan self-approval/independensi fiktif. Fungsi boleh dirangkap tetapi konflik harus jujur. |
| Gagal / konflik / retry | Standing/bukti/otoritas belum cukup → needs-evidence/policy gap, tidak memberi sanksi global. Unknown/timeout/audit fail tidak dianggap putusan tersimpan. Race hold-release-appeal cek ulang current revision/rights; request appeal belum membatalkan decision awal. Tidak membuat fee/kuota/jumlah hari/legal finality. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Form report/appeal, tracker status dan source decision, Assignment/conflict panel, Review evidence/replies berizin, tindakan hold/disposition/decide sesuai policy, timeline banding. Empty report bukan bukti bersih; loading reviewer bukan confirmed violation. |
| Data / field / validasi | case_id/type/object_id/version/scope/reporter-party/standing/reason/evidence_refs/rights, assigned_reviewer/authority/conflict/checklist/policy, response_refs, temporary_measure scope/reason/basis jika ada, decision_id/outcome/reason/source/time dan appeal_parent/eligible_reviewer/disposition. Otoritas/hasil/waktu sistem; batas/retensi/jendela final belum dipilih. |
| Status / invariant | submitted→in-review/needs-evidence→decided/outcome sesuai policy; appeal submitted/in-review terpisah dari effective decision. Temporary hold/released/corrected berbeda truth/fraud dan status mutu; tanpa dasar belum ada sanction otomatis. |
| Efek / notifikasi / audit | Audit penugasan/standing/conflict/bukti/measure/outcome/old-new/authority. Notifikasi minimum pihak berhak, retry delivery tidak mengulang decision. Tidak auto-cancel kontrak/refund/ubah Acceptance, score universal atau memublikasikan tuduhan sebagai fakta. |
| Keputusan / fase tertahan | DEC-034/005/010/011/015/035: report eligibility/measure/reviewer/appeal/notice/disposition; pemilik fungsi/kuorum final OPEN. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur007
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-037 | BR-TRUST-019 | **Given** pelapor punya standing dan reference objek/versi/scope/reason/bukti berizin. **When** report disimpan. **Then** case dugaan tercatat dengan owner/gap yang sesuai, tanpa mengubah profil menjadi pelanggaran terbukti atau keputusan kontrak/mutu. |
| AC-TRUST-038 | BR-TRUST-019 | **Given** temporary hold diperlukan dan policy/otoritas/scope/reason fixture sah tersedia. **When** moderator menetapkan hold. **Then** pembatasan hanya scope yang disahkan dengan audit/jejak; bukan sanksi universal/fraud verdict atau publikasi bukti privat. |
| AC-TRUST-039 | BR-TRUST-017, BR-TRUST-019 | **Given** review dicurigai duplikasi/kolusi/insentif tetapi belum ada penilaian sumber. **When** moderator membuka kasus. **Then** relasi/versi/conflict ditinjau sebagai dugaan, tidak menjumlah bukti independen palsu atau menetapkan pelanggaran otomatis. |
| AC-TRUST-040 | BR-TRUST-020 | **Given** pihak eligible meminta banding dan penilai yang memenuhi pemisahan dari keputusan awal tersedia. **When** appeal diajukan dan ditugaskan. **Then** appeal/sumber/standing/reason/penilai tertaut; submitted appeal tidak otomatis membatalkan keputusan awal. |
| AC-TRUST-041 | BR-TRUST-020 | **Given** satu-satunya penilai tersedia adalah pembuat putusan awal atau konflik belum tertangani. **When** banding hendak diputus. **Then** pending/gap dan kebutuhan penilai sah tercatat; tidak self-approve atau mengarang independensi. |
| AC-TRUST-042 | BR-TRUST-019, BR-TRUST-020 | **Given** penilai sah telah meninjau bukti/tanggapan/case scope sesuai policy. **When** outcome review/appeal ditetapkan. **Then** putusan/reason/source/old-new/disposition tertaut dan efek terbatas dirujuk ke006/008; bukan putusan hukum/refund/Acceptance baru. |


<a name="alur-feat-trust-008"></a>

## FEAT-TRUST-008 — Hak penggunaan, publikasi dan histori

Ketika pemilik mengizinkan publikasi untuk tujuan tertentu, catat penerima dan lingkup izin. Periksa kembali hak saat ringkasan diserahkan atau diterbitkan ulang.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik menentukan tujuan publikasi"] --> B["Periksa objek, pemirsa dan izin terkini"]
  B --> C{"Izin mencakup penyerahan ini?"}
  C -->|Ya| D["Terbitkan ringkasan berlingkup"]
  C -->|Tidak| E["Tahan publikasi dan catat alasan"]
```

Sumber: BP-07/08/09/10/12/18; BR-TRUST-003, BR-TRUST-022, BR-TRUST-023, BR-TRUST-031; BUS§6/10/11.
Fase: P1 kendali dasar resource/tujuan/pemirsa, revoke dan akses historis bersyarat. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mengendalikan penggunaan bukti dan ulasan pada tiap konten/versi/tujuan/pemirsa tanpa menyamakan grant proyek, confirmation atau status paid dengan izin publikasi. |
| Dependensi / prasyarat | Identity/Join current mandate/grants/exit, Agreement usage/source ownership, Capability permission refs, Trust evidence/review/case dan policy author-subject/third-party rights, Passport009. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pemberi dasar penggunaan harus berwenang atas konten/scope terkait; author/subjek/pemilik file bisa berbeda. Pemilik profil tidak otomatis pemilik semua bukti atau veto ulasan pihak lain. Bekas peserta perlu standing/case access tersendiri yang sah, bukan revive grant proyek. |
| Pemicu / alur normal | 1. Dari konten pilih Penggunaan/Bagikan. 2. Tentukan object/version/content_scope/purpose/audience terpisah untuk ringkasan, file, client name, komentar dan graph. 3. Sistem cek dasar/otoritas pihak terkait dan existing rights; preview hanya konten yang diizinkan. 4. Requested tidak membuka konten; active hanya scope/versi yang sah. 5. Saat read/search/preview/delivery/export periksa lagi current rights, tidak menunggu indeks. 6. Revoke/expiry/restriction memperbarui penggunaan baru dan rujukan turunan; histori payload mengikuti retention/redaction. |
| Alternatif | Hak menulis review dan hak publikasi evidence child berbeda; reconcile author/subject/pihak ketiga melalui policy, bukan veto otomatis. Permintaan penggunaan baru sesudah terminal memakai dasar/ID baru sesuai policy, bukan restore old consent. Historical case dapat dibuka terbatas jika dasar tersendiri tersedia. |
| Gagal / konflik / retry | Admin/read grant/payer/confirmation/accepted/paid tidak cukup → deny/tahan. Dasar pihak ketiga/retensi/policy mandatory belum ada → POLICY_REQUIRED, no 'semua ikut parent'. Revoke sebelum serah memblokir output cache lama. Source rights unavailable menahan aksi bergantung tanpa bocoran metadata. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Panel scope/purpose/audience/authority/status, preview penggunaan, request/approve/decline/revoke bila sah, histori izin dan safe restriction reasons. Empty permission bukan public by default; loading current rights bukan active. |
| Data / field / validasi | usage_basis/permission_id, object/type/version/content_scope/purpose/audience, authority/grantor/source_refs, required_party_bases, valid_from/until jika ada, effective_state/revoked_at/policy_revision/derivative_refs. Wajib untuk active sesuai policy; sumber waktu/hasil sistem. Mode audience/kewajiban consent/dasar legal tidak diarang; metadata dan payload dibatasi terpisah. |
| Status / invariant | requested→active/declined/cancelled; active→revoked/expired/restricted; izin v1 bukan v2. Akses historis/retensi tidak diwariskan dari membership/exit/restore; false evidence berbeda revoked permission. Review released bukan public grant semua bahan. |
| Efek / notifikasi / audit | Audit dasar pihak/otoritas/scope/version/purpose/current checks/revoke dan ekspor; notifikasi minimum dengan recipient recheck. Pencabutan membatasi platform usage baru, tanpa menjamin penarikan salinan luar yang sudah sah diterima. |
| Keputusan / fase tertahan | DEC-035/007/015/022/025/029/032: author-subject rights, tujuan/pemirsa/content types, retensi/redaksi/hak kasus, revoke/export; tanpa klaim legalitas. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur008
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-043 | BR-TRUST-003, BR-TRUST-022 | **Given** admin hanya mempunyai read grant proyek, tanpa mandat konfirmasi atau izin publikasi file klien. **When** ia mencoba mengonfirmasi atau memublikasikan bukti. **Then** aksi ditolak/ditahan sesuai hak tindakan/tujuan, tanpa grant baru atau payload privat. |
| AC-TRUST-044 | BR-TRUST-022, BR-TRUST-023 | **Given** pihak berwenang menetapkan dasar sah untuk ringkasan v1 pada audience/purpose tertentu. **When** permintaan penggunaan diaktifkan. **Then** hanya scope v1 itu active; requested sebelumnya belum visible dan file/nama klien/graph tidak ikut terbuka. |
| AC-TRUST-045 | BR-TRUST-022 | **Given** review author punya hak membuat ulasan tetapi sebagian source document milik pihak lain. **When** review/Passport disusun. **Then** hak author/subjek dan content-owner dipisah; tidak menyalin file privat atau memberi subjek veto semua kritik otomatis. |
| AC-TRUST-046 | BR-TRUST-003, BR-TRUST-023 | **Given** izin dicabut sebelum delivery/export/read baru namun indeks/queue/cache masih lama. **When** proses hendak menyajikan konten. **Then** current rights menahan konten/turunan di luar hak tanpa menunggu indeks atau memakai cache sebagai fallback. |
| AC-TRUST-047 | BR-TRUST-031, BR-TRUST-003 | **Given** actor keluar/organisasi rename dan mempunyai case historis berizin terbatas dari dasar baru. **When** histori/case/restore diminta. **Then** atribusi lama dan akses case sesuai dasar itu tetap; grant proyek/consent terminal tidak hidup otomatis atau pengalaman dipindah pihak. |
| AC-TRUST-048 | BR-TRUST-022, BR-TRUST-023, BR-TRUST-031 | **Given** dasar penggunaan pihak ketiga/retensi/ekspor atau authority belum dipilih/terbukti. **When** rilis/share/akses histori yang bergantung diminta. **Then** policy/source gap ditampilkan aman dan aksi ditahan, bukan public/default unlimited atau penghapusan bukti pihak lain sepihak. |


<a name="alur-feat-trust-009"></a>

## FEAT-TRUST-009 — Trust Passport dan batas metodologi

Trust Passport merangkum bukti yang dipilih dan boleh dibagikan. Sertakan sumber serta batas pemeriksaannya agar calon mitra dapat menilai relevansi untuk pekerjaannya.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik menyiapkan Trust Passport"] --> B["Pilih bukti, tujuan dan pemirsa"]
  B --> C{"Bukti terpilih boleh dibagikan?"}
  C -->|Ya| D["Susun ringkasan dengan sumber dan batasnya"]
  C -->|Tidak| E["Keluarkan bukti terbatas atau tahan penyerahan"]
```

Sumber: BP-02/10/12/13/17/18/20; BR-TRUST-024, BR-TRUST-025, BR-TRUST-026, BR-TRUST-027; BUS§6/10/11.
Fase: P1 ringkasan bukti berizin; format Passport lebih lanjut bertahap; skor universal lanjutan bersyarat, AI fase5. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Membagikan ringkasan bukti terseleksi dengan scope dan cutoff yang jujur, tanpa mengklaim seluruh profil verified, skor wajib atau otorisasi snapshot abadi. |
| Dependensi / prasyarat | Evidence/profile/context001–004, current rights008, source correction006 dan audit010; pemilihan format/metodologi/policy share; discovery/Insights model lebih lanjut planned. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Pemilik/actor berwenang memilih subset yang hak penggunaannya sah; pemirsa/export recipient sesuai audience/purpose dan hak child saat akses/serah. Preview/omission tidak membuka nama/count bukti privat lain. |
| Pemicu / alur normal | 1. Buka Buat ringkasan Passport untuk subject. 2. Pilih evidence subset berizin beserta versi/scope/date/outcome/limitasi. 3. Sistem menyusun preview berlabel ringkasan terseleksi dan issued-as-of/cutoff/source coverage. 4. Pilih audience/purpose dan format yang tersedia; cek hak konten/referensi/penerima, lalu simpan issued revision/share/export request. 5. Saat platform read/delivery/export, cek status sumber/izin terkini dan tampilkan stale/restricted/needs-review bila relevan. 6. Koreksi sumber/permission memicu tinjauan ulang, bukan menjamin recall salinan luar. |
| Alternatif | Ringkasan tetap berguna tanpa angka skor. Jika skor kelak di fase yang disahkan tersedia, periksa metodologi/definisi/version/komponen/jumlah bukti/kebaruan/coverage/limitations sesuai sumber; tidak menciptakan rumus/bobot/ambang. Passport bukan standar interoperabilitas/sertifikat hukum yang sudah tersedia. |
| Gagal / konflik / retry | Source/current rights tak dapat diperiksa → batasi akses/klaim freshness; snapshot tidak ditampilkan live-verified. No history/expired/private evidence bukan0/fraud. Metodologi/phase/format yang diperlukan belum ada → POLICY_REQUIRED/PHASE_NOT_ENABLED pada aksi bergantung, tanpa API/model AI rekaan. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Pemilih subset berizin, preview source/scope/as-of/limitation, sharing/export audience-purpose, detail issued revision/status sumber, penjelasan no-score/insufficient evidence/metodologi bila sah. Empty tidak memaksa membuat bukti atau skor; loading bukan current/valid. |
| Data / field / validasi | passport_id/subject/version, selected_evidence/source+decision_refs/revisions/scope/date/outcome/validity/limitations, selection_label, issued_as_of/cutoff/coverage, purpose/audience/rights_refs/recipient/export_ref dan current-source-state. Wajib issued/share sesuai policy; score_definition/method/version/components/evidence_count/freshness/coverage/limitations hanya bila feature/fase/metode sah tersedia, tidak default0. |
| Status / invariant | draft→issued/shareable pada scope/tujuan; source correction/revoke/unavailable→needs-review/stale/restricted pada akses baru; export pending/ready/failed terpisah dari consent. Tidak mengubah checked/confirmation/accepted/paid atau menjadi verified universal. |
| Efek / notifikasi / audit | Audit selection/source/rights/as-of/issued revision/share/export dan limitations; notifikasi rujukan minimum berizin. Tidak memublikasikan excluded items atau menyimpulkan evidence total; tidak menjanjikan menahan/menarik salinan yang pernah sah diunduh pihak luar. |
| Keputusan / fase tertahan | DEC-035/033/007/015/029/032: format/selection/current checks/sharing/retensi, sufficient-evidence dan methodology gates; no skor universal MVP. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur009
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-049 | BR-TRUST-024, BR-TRUST-025 | **Given** pemilik berwenang memilih subset bukti dengan rights/source/versi sah. **When** ringkasan dibuat dan dibagikan pada purpose/audience sah. **Then** subject/item/source/date/scope/outcome/limitation/cutoff tampil berlabel subset terseleksi, bukan profil lengkap/verified semua kemampuan. |
| AC-TRUST-050 | BR-TRUST-024, BR-TRUST-027 | **Given** sebagian bukti tidak dipilih atau privat bagi pemirsa. **When** preview/Passport dibaca. **Then** pemirsa tidak melihat nama/count/path item privat yang dihilangkan; subset tidak diklaim seluruh bukti independen atau menambah hitungan dari versi duplikat. |
| AC-TRUST-051 | BR-TRUST-025 | **Given** Passport snapshot lama tersedia tetapi izin salah satu item kini revoked sebelum akses/serah baru. **When** platform link/export dibuka. **Then** current rights membatasi/tolak item tersebut; snapshot bukan grant abadi dan tidak dijanjikan recall salinan luar. |
| AC-TRUST-052 | BR-TRUST-025 | **Given** source corrected atau source/current permission unavailable saat Passport dibaca. **When** freshness/status dievaluasi. **Then** stale/needs-review/coverage gap aman ditampilkan dan akses bergantung ditahan, bukan live-verified dari snapshot lama. |
| AC-TRUST-053 | BR-TRUST-026, BR-TRUST-027 | **Given** profil baru/no-history atau evidence expired/private dan belum ada metodologi skor sah. **When** profil/Passport ditinjau. **Then** tampil bukti belum cukup/limitations tanpa0/buruk/fraud; ringkasan dasar tetap dapat dipakai sesuai hak tanpa AI/skor universal wajib. |
| AC-TRUST-054 | BR-TRUST-026 | **Given** fase skor kelak enabled pada fixture dengan metodologi/source cukup yang disahkan. **When** komponen skor disajikan. **Then** definition/method/version/komponen/jumlah bukti/kebaruan/coverage/limits ditampilkan menurut sumber, tanpa bobot/threshold/rumus rekaan; tanpa gate tersebut fitur skor tertahan. |


<a name="alur-feat-trust-010"></a>

## FEAT-TRUST-010 — Operasi, audit, komersial dan metrik

Catat transaksi layanan pemeriksaan dan hasil pemeriksaan pada sumber masing-masing. Penelaah dapat menelusuri apa yang dibayar, siapa yang memeriksa dan kesimpulan berdasarkan bukti.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menelusuri jasa pemeriksaan"] --> B["Cocokkan pesanan dengan kasus dan pemeriksa"]
  B --> C{"Ada bukti kesimpulan pemeriksaan?"}
  C -->|Ya| D["Tampilkan hasil dan dasar penilaian"]
  C -->|Tidak| E["Tampilkan status layanan dan pemeriksaan tertunda"]
```

Sumber: BP-08/10/12/14/16/17/18/19/20; BR-TRUST-028, BR-TRUST-029, BR-TRUST-030, BR-TRUST-031, BR-TRUST-032; BUS§6/10/11.
Fase: P1 catatan/manual/audit/metrik dasar; integrasi/analitik lanjutan sesuai fase. T-01–08 berlaku seluruhnya; ini spesifikasi draf, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menjaga jejak keputusan dan mutu laporan/bantuan serta independensi komersial, termasuk pemulihan unknown dan hak histori tanpa mengklaim tes/pilot telah berjalan. |
| Dependensi / prasyarat | Semua fitur Trust, Identity/Join current rights, Acceptance/Agreement sumber status keberhasilan, reference layanan Commercial dan operasi/Insights detail planned; quality/access-data/integrations-events planned. Untuk transisi yang bergantung, source/rights/authority/policy wajib tersedia; jika belum, gap/held, bukan default approval. |
| Aktor / akses | Operator hanya case/assignment berizin; reviewer berwenang memutus. Pemirsa histori/laporan/ekspor sesuai scope/resource/purpose dan current rights hingga serah. Payer tidak mendapat rating/data global. Atribusi historis tidak diubah saat actor keluar. |
| Pemicu / alur normal | 1. Buka Histori/Bantuan/Laporan pada scope sah. 2. Pilih case/action/source revision atau definisi metrik/cohort/window/cutoff. 3. Sistem menyajikan known/unknown/coverage dan dimensi layanan/evidence/hasil yang terpisah. 4. Operator mencatat penugasan/tindakan/source/hasil/gap/durasi actual-estimate-unknown dan basis biaya bila ada. 5. Bila aksi unknown, cocokkan source/action ID sebelum retry; audit wajib tidak dapat dipastikan bukan sukses. 6. Ekspor memeriksa hak child/purpose/recipient lagi saat proses/serah; laporan menampilkan denominator/unknown/exclusions. |
| Alternatif | Layanan pemeriksaan/order/payment hanya reference scope, tidak mengubah outcome/rating. Durasi/biaya unknown tidak nol/gratis. Closed bantuan bukan mutu/komitmen/kolaborasi selesai. Retensi/redaksi dapat membatasi payload historis sementara atribusi minimal aman menurut policy tetap. |
| Gagal / konflik / retry | Duplicate action/payload sama satu efek; ID sama isi berbeda konflik. Stale callback tidak overwrite. Audit gagal/hasil timeout tampil SAVE_UNCONFIRMED sampai reconcile. Source unavailable bukan0/empty/100% coverage. Export hak berubah ditolak/dibatasi; tanpa fallback cache/role admin. T-02/05 berlaku untuk state unknown/denied/reconcile, tanpa overwrite. |
| Layar / aksi / output | Timeline keputusan berizin, action/attempt/unknown-reconcile panel, case bantuan dan duration-kind, layanan reference terpisah, dashboard metrik dengan definisi/coverage, form export scope/purpose/status. Empty berizin berbeda loading/gagal baca; success hanya ID/revisi tersimpan. |
| Data / field / validasi | audit/case/action/attempt IDs, actor/party/scope/resource/base+source+method/policy revisions/authority/reason/effective_at/recorded_at/outcome; service_ref/order/scope opsional; assistance assignment/source/action/outcome/gap/duration_value+kind/cost_basis jika ada; metric definition_version/unit/cohort/window/timezone/cutoff/coverage/exclusions/numerator/denominator/categories; export purpose/audience/current rights/output ref. Tidak memilih retensi/kuota/file size/rate biaya. |
| Status / invariant | Action pending→applied/failed/unknown, unknown→reconciled source result; delivery queued/sent/failed terpisah. Assistance case closed tidak domain resolved; report calculated tidak pasar tervalidasi. Restore/exit tidak revive grant atau overwrite atribusi. |
| Efek / notifikasi / audit | Audit aman tanpa credentials/payload privat bebas; notifikasi ringkasan recipient current rights. Retry delivery tidak mengulang keputusan. Sumber keberhasilan BP-16 unik collaboration ID lintas pihak selesai/hasil dikonfirmasi, bukan jumlah review/Passport/badge/versi. |
| Keputusan / fase tertahan | DEC-033–035/004/007/008/009/015/025/029/032: scope layanan, quality/retry/retensi/ekspor dan metric cohorts; no angka SLA/harga/legal/pilot rekaan. Semua tetap OPEN, fixture bukan policy produksi approved. |

### Acceptance criteria fitur010
Seluruh AC belum dieksekusi; fixture policy/fase pada Given harus dinyatakan, bukan dianggap persetujuan pemilik.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-055 | BR-TRUST-028 | **Given** pihak membayar layanan pemeriksaan dan mengharapkan kinerja lebih tinggi. **When** operator/reviewer mencatat layanan/outcome. **Then** order/scope/payment reference terpisah; payer tidak membeli rating/positive review/grant atau mengubah hasil pemeriksaan. |
| AC-TRUST-056 | BR-TRUST-029 | **Given** aksi penting timeout atau audit wajib tidak dapat dipastikan. **When** retry/rekonsiliasi diminta. **Then** SAVE_UNCONFIRMED/unknown ditampilkan dan sumber/action ID diperiksa sebelum efek diulang; audit gagal bukan sukses palsu. |
| AC-TRUST-057 | BR-TRUST-029 | **Given** action ID/payload sama diulang, isi berbeda memakai ID sama, atau callback lama datang sesudah revision baru. **When** pemrosesan berlangsung. **Then** satu efek logis sah, payload beda konflik dan callback lama tidak menurunkan source; delivery retry tidak mengulang putusan. |
| AC-TRUST-058 | BR-TRUST-030 | **Given** operator punya scope bantuan terbatas, durasi tak diukur dan basis biaya tidak tersedia. **When** ia mencatat tindakan/source/hasil/gap. **Then** duration unknown dan biaya tidak tersedia tersimpan, tanpa mengarang0/gratis/harga atau menulis confirmation/review/putusan pihak lain. |
| AC-TRUST-059 | BR-TRUST-031 | **Given** actor keluar/party rename dan histori/ekspor diperlukan pada scope berizin. **When** timeline/export disajikan. **Then** atribusi historis tetap, hak/retensi/current rights dipatuhi sampai serah, grant terminal tidak pulih dan payload privat tidak diambil dari cache lama. |
| AC-TRUST-060 | BR-TRUST-032 | **Given** cohort denominator0/coverage parsial atau satu kolaborasi memiliki banyak evidence/review/Passport/retry dan hasil masih diperiksa. **When** laporan dibentuk. **Then** definition/unit/cohort/cutoff/coverage/unknown/exclusions terlihat, denominator0 undefined; event Trust/paid/arsip tidak menambah NSM, kolaborasi hanya dihitung unik bila sumber sah memenuhi syarat. |

## 4. Acceptance criteria bersama
Uji lintas seluruh fitur applicable, termasuk proses background, callback, notifikasi dan ekspor. Bukan hanya menyembunyikan tombol. Sumber/method/phase yang tidak tersedia harus diuji sebagai gap atau fixture eksplisit tanpa klaim tersedia di produksi.
| AC | BR langsung | Given / When / Then |
|---|---|---|
| AC-TRUST-061 | BR-TRUST-003, BR-TRUST-022, BR-TRUST-023, BR-TRUST-031 | **Given** mandat/grant resource/tujuan aktor atau recipient dicabut pada T sementara indeks/proyeksi belum berubah. **When** fitur membaca, memutasi, mengirim atau menyerahkan ekspor sesudah T. **Then** current authority menolak tindakan bergantung tanpa bocoran; membership/assignment/admin/paid/pernah active/snapshot tidak menggantikan hak atau menghidupkan grant terminal. |
| AC-TRUST-062 | BR-TRUST-029 | **Given** mutasi penting dari object/base/source revision tertentu timeout atau bukti audit wajib tidak pasti. **When** aksi/response/decision dicoba ulang dan callback lama tiba. **Then** source/action ID direkonsiliasi sebelum retry; payload sama satu efek, payload berbeda konflik, audit gagal tidak diakui sukses, callback usang tidak overwrite dan tidak menjanjikan transaksi semua modul atomik. |
| AC-TRUST-063 | BR-TRUST-004, BR-TRUST-022, BR-TRUST-023, BR-TRUST-025, BR-TRUST-031 | **Given** ringkasan/Passport/version source berizin terbatas namun child/nama klien/graph/metadata sensitif tidak. **When** profil/search/preview/delivery/history/export dibentuk. **Then** hanya konten/tujuan/audience berizin terlihat dengan sumber/version/cutoff aman; consent satu scope/current version/link/cache bukan izin semua bukti atau baca abadi. |
| AC-TRUST-064 | BR-TRUST-006, BR-TRUST-009, BR-TRUST-016, BR-TRUST-020, BR-TRUST-026, BR-TRUST-029 | **Given** minimum/metode/reviewer/timing/retensi/metodologi atau fase yang diwajibkan belum ada, atau source tidak dapat diperiksa. **When** aksi yang bergantung diminta atau waktu mencapai batas T. **Then** POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE dan gap ditampilkan sesuai sebab, tanpa angka/default rekaan; expiry berlaku menurut policy sumber/fixture eksplisit, bukan otomatis fraud/pass. |
| AC-TRUST-065 | BR-TRUST-001, BR-TRUST-008, BR-TRUST-011, BR-TRUST-012, BR-TRUST-019, BR-TRUST-026, BR-TRUST-027, BR-TRUST-028, BR-TRUST-032 | **Given** self-claim, sent/read/nonresponse, input ready, accepted unit, report/dispute, expired, paid atau Passport diterbitkan. **When** ringkasan/status/turunan laporan dinilai. **Then** dimensi tetap terpisah; tidak auto-confirm/verified universal/fraud/score0/accept/pay/publish/NSM atau menaikkan rating karena pembayaran/kurang riwayat. |
| AC-TRUST-066 | BR-TRUST-029, BR-TRUST-030, BR-TRUST-032 | **Given** layar/data scope benar-benar kosong, masih loading, sumber unavailable atau save/versi konflik. **When** pengguna memuat, menyimpan, reconcile atau melaporkan. **Then** empty dengan aksi sah berbeda loading/unknown/denied/error; success hanya ID/revisi tersimpan, input privat dicabut tidak dipertahankan, konflik tidak overwrite, durasi/coverage unknown bukan0 dan denominator0 tidak terdefinisi. |

## 5. Kontrak lintas modul dan batas data
| Sumber / objek | Dibaca atau dikeluarkan | Invariant |
|---|---|---|
| Identity/Join | Actor/subject/author/target party, mandat, actual participation/role/period, grant/standing/current effective revision | Membership/admin/payer/assignment berbeda hak bisnis dan resource; D independen tanpa organisasi fiktif; revoke berlaku sebelum proyeksi baru |
| Capability | Claim/evidence/contribution/sertifikasi ID/source/version dan permission refs | Capability menampilkan rujukan outcome Trust dari case/response yang sama, tidak membentuk putusan kedua atau menggandakan bukti |
| Agreement | Source baseline/criteria/perubahan/unit/pihak/terms/usage rights, service references bila ada | Trust tidak menandatangani/mengubah komitmen/menentukan ownership atau dasar hukum; paid/grant bukan public consent |
| Acceptance | Result/unit/cycle/decision/criteria/baseline/correction/source eligibility/izin pengalaman | Scope/versi harus cocok; accepted bukan semua proyek, confirmation bukan quality acceptance, Trust tidak menimpa putusan mutu |
| Orchestration | Source actual/forecast/obstacle/SLA jika fase tersedia, cutoff/coverage dan correction refs | Alert/ready/clock breach bukan performance verdict atau penalti; source unavailable tidak menjadi0 atau fraud |
| Trust | Verification case/response/review/correction/report/appeal/usage basis/Passport/audit/current projections | Request/response/decision/release/validity/permission/delivery terpisah; own-source tidak mengubah domain lain otomatis |
| Commercial/Operations/Insights (planned) | Reference layanan/order/scope, case bantuan, evidence/context/permission/metric coverage | Fee tidak membeli rating; bentuk harga/refund/SLA layanan/entitlement/score/analitik lanjutan belum ditetapkan |

### 5.1 Minimum field dan kepemilikan
Object/evidence/case/review/permission/passport IDs, scope dan base/source revision diperlukan pada mutasi terkait. Actor/party/authority, status outcome dan effective_at/recorded_at dari sumber sistem, bukan klien bebas. Required fields bersyarat tahap: draft boleh ber-gap; decision perlu method/standing/reviewer/evidence/authority; confirmation perlu target/version; release/share perlu dasar isi/tujuan/pemirsa; report/appeal perlu parent/source/standing/reason.

Missing, unknown, not-applicable, expired, denied, source unavailable dan zero berbeda. Not-applicable membutuhkan policy yang cocok; tidak dipakai untuk menutupi minimum yang kurang. Date range/validity/period/subject/party harus konsisten, label scope/versi tidak diganti current content. Batas format/ukuran/presisi/kuota/retensi harus dipilih sebelum gate produksi bergantung; dokumen tidak menganggap unlimited.

Visibilitas berbeda untuk ringkasan publik/network, komentar ulasan, client name, evidence child, kontak aktor, metode rinci/reason sensitif, laporan/appeal dan audit. Hak melihat profil/Passport tidak membuka project/child/case. Scope aman tidak membocorkan jumlah/nama/path yang sengaja privat. Izin konten dan kebebasan penilaian direkonsiliasi melalui policy author-subject/pihak ketiga; tidak mengarang hak veto mutlak atau dasar hukum.

### 5.2 Urutan konseptual dan race
1. Tentukan actor/party/context/purpose serta tindakan/objek/version.
2. Periksa current authority, standing, rights resource dan policy/fase yang applicable.
3. Muat source revision/method/checklist/evidence/coverage; jangan ganti private/unavailable dengan bukti lain diam-diam.
4. Validasi current expected revision, konflik penilai/target serta invariant status; audit wajib konsisten.
5. Simpan atau reconcile outcome action ID; source effect confirmed berbeda queued/delivery ACK. Unknown ditahan sampai sumber dapat dipastikan, bukan retry berulang tanpa tahu efek.
6. Propagasikan rujukan versi ke profile/Passport/search dan lakukan delivery terpisah dengan recipient recheck. Source effective belum applied ditandai gap; revoke menahan akses baru meski pekerjaan propagasi masih antre.

Ini kontrak konseptual, bukan pilihan database/broker/KYC vendor/API/locking atau jaminan transaksi seluruh modul atomik. Bersaing response-withdraw, review-edit-release, decide-appeal, correction-revoke dan export-revoke harus diuji pada current revision/hak; keputusan sah historis tidak ditimpa callback usang.

## 6. Operasi dan definisi laporan
| Ukuran | Definisi / sumber minimum | Batas klaim |
|---|---|---|
| Coverage evidence | Subject/evidence unik per jenis/scope dan declared/checked/confirmed/expired/unassessable, sumber/versi | Versi/duplikat/jenis berbeda bukan banyak bukti independen; count bukan kemampuan universal |
| Pemeriksaan | Applicable case, minimum terpenuhi, outcome/method/reviewer dan source coverage per kohor | Pending/unavailable bukan gagal pasti atau verified; retensi/privasi membatasi tampilan |
| Waktu layanan | Event start/end/cutoff dan clock/pause policy explicit, open/closed dipisah | Belum ada target hari/SLA kapasitas reviewer; waktu banding bukan mutu hasil |
| Konfirmasi | Request eligible/outcome/nonresponse per subject/contribution/scope/unit | Sent/read bukan confirmed atau buruk; request ulang bukan pengalaman baru |
| Ulasan | Eligible/released/withheld/revised/disputed per actual involvement/author/subject/unit | Negative/cancelled tidak disisihkan diam-diam; positivity bukan validasi kualitas jaringan |
| Koreksi/banding | Case/reason/standing/method/outcome/upheld/changed/remand/unknown dan usia/coverage | Report bukan verdict; perubahan perlu konteks/kohor, tidak otomatis false/fraud |
| Passport/share | Issued/shared/opened/restricted per version/purpose/current rights/cutoff | Subset bukan seluruh bukti; share/open bukan kolaborasi baru atau consent universal |
| Bantuan | Assignment/scope/tindakan/source/hasil/gap/durasi actual/estimate/unknown dan biaya berbasis | Unknown bukan0/gratis; tanpa harga/rate/penghematan rekaan |
| BP-16 | Unik collaboration ID dengan sedikitnya dua organisasi atau satu organisasi+profesional independen, scope selesai dan hasil dikonfirmasi sumber sah | Review/badge/paid/Passport/versi/retry tidak menambah sukses; pending/partial/cancelled terpisah |

Semua laporan memuat definition_version, unit/cohort/window/timezone, cutoff/coverage, exclusions, numerator/denominator dan unknown. Denominator0 tidak terdefinisi; cakupan tersaring hak bukan total jaringan. Koreksi/correction source ditautkan, histori tidak dipalsukan agar mutu/kecepatan tampak baik. Tidak ada hasil pilot/baseline/target/korelasi pendapatan yang diukur di sini.

Operasi manual: support menata intake/assignment/checklist/case scope dan rekonsiliasi teknis; reviewer sah memutus substansi. Masalah aplikasi ke support, mutu/terms ke pihak pemilik domain, tuduhan konten/ketepatan bukti ke moderator sesuai standing. Operator tidak menulis respons/ulasan pihak lain atau menghubungi pihak luar pada sesi ini. Case bantuan selalu mencatat tindakan/source/hasil/gap dan durasi berlabel; biaya hanya bila basis tersedia. P1 manual bukan berarti audit, otoritas atau hak data boleh dilewati.

## 7. Pemetaan24 skenario bisnis ke AC nyata
SC pada BUS§10 tetap sumber peninjauan bisnis, bukan tambahan66 AC atau bukti pengujian berjalan. Suffix berikut TRUST-NNN.
| SC-TRUST | AC-TRUST terkait |
|---|---|
| 001 | 001, 003, 004, 006, 007 |
| 002 | 002, 047, 059 |
| 003 | 014, 043, 061 |
| 004 | 008, 009, 058, 064 |
| 005 | 010, 011, 053 |
| 006 | 013 |
| 007 | 004, 015, 065 |
| 008 | 003, 016, 033, 034 |
| 009 | 019, 020, 021, 022, 023, 024 |
| 010 | 025, 026, 029 |
| 011 | 027, 028, 030 |
| 012 | 030, 039, 060 |
| 013 | 031, 032, 045 |
| 014 | 037, 038, 042, 065, 061 |
| 015 | 008, 040, 041, 042 |
| 016 | 034, 035, 057, 062 |
| 017 | 044, 045, 046, 063 |
| 018 | 046, 047, 048, 059, 061 |
| 019 | 049, 050 |
| 020 | 051, 052, 063, 062 |
| 021 | 053, 054, 012, 055, 065 |
| 022 | 009, 012, 055 |
| 023 | 056, 057, 058, 061, 062 |
| 024 | 020, 059, 060, 065, 066 |

## 8. Keputusan, fixture dan kelanjutan
| Keputusan / pemilik fungsi | Pilihan yang belum disahkan | Rekomendasi U / dampak |
|---|---|---|
| DEC-033/005/006/015; produk/Trust/operasi/pemilik sumber/subject dan pihak konfirmasi | Katalog/minimum/provenance/metode/checklist/reviewer-conflict/validity/recheck, target/unit/standing/independensi konfirmasi | Scope/versi dan gap eksplisit, outcome terbatas, nonrespons bukan confirmation/buruk; finalisasi001–004/010 memerlukan pilihan terkait. |
| DEC-034/005/010/011/015/020/028/029; produk/Trust, peserta/author/subject, moderator/penilai banding | Eligibility/unit/periode/dimensi/skala/timing/release/response/edit/withdraw/dedup/incentive/report/hold/reviewer/appeal/disposisi | Feedback peserta nyata/konteks/fakta-opini, kritik negatif/batal tidak hilang otomatis, dugaan bukan verdict, banding pemisahan peran; finalisasi004–007 bergantung policy. |
| DEC-035/007/015/022/025/029/032; pemilik informasi/akses, produk/Trust/teknologi/komersial/Insights | Dasar per konten/tujuan/pemirsa, author-subject rights/retensi/redaksi/hak histori, Passport subset/as-of/share/format/current checks, sufficient-evidence/methodology/metric cohorts | Revoke saat penggunaan baru, ringkasan bukan lengkap/live verified, no-history bukan0, payer bukan rating. Finalisasi008–010 dan lintas modul perlu keputusan. |

### Fixture sebelum AC dieksekusi
- Gunakan A/B/C/D BP-11 sebagai ilustrasi, bukan pelanggan/wawancara. D independen, actor organisasi dan party berbeda; admin/read-only tanpa mandat, outsider tanpa actual participation, revoked actor/recipient dan bekas peserta dengan case standing terbatas.
- Evidence/contribution v1/v2, sertifikat scope/issuer/source, case/method/checklist/reviewer authority dan conflict, source private/unavailable, target confirmation serta nonresponse/withdraw/response concurrent. Bukti eksternal tidak membuat acceptance/keterlibatan internal fiktif.
- Join/Agreement/Acceptance source b1/b2/c1/c2/result/decision units, changed baseline/actual/forecast/obstacle serta partial/rework/cancelled. Accepted unit bukan seluruh kolaborasi; factual context berbeda opini dan blame.
- Review eligibility/unit/dimensions/timing/release/permission dipilih pada fixture yang dinyatakan, termasuk kritik negatif dan pengalaman scope cancelled. Missing production policy diuji POLICY_REQUIRED, tidak diberi skala/bobot/window default.
- Report/temporary hold dengan standing/scope/reason/authority, appeal reviewer terpisah menurut policy; tanpa penilai eligible tetap pending. Tidak memilih fee/kuota/hari/sanksi/finalitas hukum.
- Consent/resource/version/purpose/audience terpisah untuk ringkasan/file/client/graph/comment, case history dan Passport subset. Siapkan revoke tepat sebelum commit/delivery/read/export dan source correction sesudah snapshot issued. Hak yang dicabut tidak kembali karena restore/paid/cache.
- Waktu sumber T/zona/urutan/policy sebelum/tepat/sesudah dinyatakan; expiry menghentikan active claim sesuai usulan source capability, bukan fraud/pass. Freshness/retensi/notice tidak diberi angka produksi.
- Duplicate action ID payload sama/beda, stale callback, lost result/audit unavailable, source effective projection pending; worker/retry harus reconcile satu efek logis. Delivery failure tidak mengulang keputusan atau berarti subjek setuju.
- Passport label selected/as-of/coverage, excluded private refs tak bocor; source unavailable/current rights tidak dapat dibuktikan menahan klaim/akses. Jika kelak skor diuji, phase enabled dan metodologi/source cukup disahkan dinyatakan, bukan skor universal MVP atau model AI tersedia.
- Cohort denominator0/coverage parsial, banyak evidence/review/Passport/versi pada satu kolaborasi, source pending/partial, durasi bantuan unknown. Laporkan keterbatasan tanpa mengarang0 atau hasil pelanggan.

Seluruh66 AC telah terspesifikasi, BELUM DIEKSEKUSI; aplikasi/test suite/pilot belum dibangun dalam pekerjaan ini. Seluruh32 BR memiliki AC langsung dan24 SC dipetakan pada [traceability](../00-governance/traceability.md). DEC-001–035 tetap OPEN; hanya pemilik mengesahkan. Batas policy yang belum dipilih memblokir finalisasi produksi terkait, bukan alasan memalsukan hasil atau menghentikan dokumentasi seluruhnya.

Berikutnya sesi19 BUS-COMMERCIAL: paket/entitlement/penagihan/sourcing/ekonomi dengan payer/trigger/source/kuota/pembatalan/biaya layanan dan dana proyek terpisah; jangan menetapkan harga atau pembayaran kompleks dari asumsi. Pendalaman Trust39 serta rekonsiliasi43–45 tetap perlu setelah modul/lintas/delivery tersedia. Keseluruhan belum memenuhi kriteria siap ditinjau plan; tidak ada wawancara/riset eksternal/kontak pihak lain/legal review/validasi pelanggan yang dibuat sesi ini.

## Pendalaman39 —17 November2026
[Review Trust](../00-governance/reviews/39-trust.md) meninjau66 AC/10 area per-fitur/16 fixture/5 gap policy.32 BR/66 AC baseline tetap dansemua reviewed-design/not-run.
Penjelas U:subject/author/actor/content-owner berbeda,claim/verification/confirmation/kinerja/usage rights terpisah. Source evidence version baru tidak mewarisi badge/response/consent lama. Actual involvement danindependensi perlu basis;sent/read/diam/self-response bukan konfirmasi independen. Paid verification tidak membeli rating/outcome.
Review kritik negatif/nonsuccess tidak otomatis ditolak ataudiveto subject;tetap cek timing/content/rights. Report adalah dugaan,temporary restriction membutuhkan source authority/scope/reason,banding tidak membatalkan putusan otomatis. Reviewer berkonflik/tak tersedia menghasilkan pending/gap,bukan self-approval independent.
Passport berlabel selected subset/as-of/source/limits,bukan lengkap/verified universal;private omissions/counts tidak bocor. No-history/private/expired/unavailable bukan0/buruk/fraud. Score universal menunggu evidence/method/phase,AI bukan syarat MVP. Current rights padaread/delivery/history/export menahan revoke segera,sekalipun snapshot/index lama.
DEC033/034/035 terkait tetap OPEN. Source-effective/applied/delivery/unknown audit terpisah,reconcile logical action dahulu. Review39 selesai sebagai draf setelah save/verify,next40 Commercial.
