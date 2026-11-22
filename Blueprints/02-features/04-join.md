# SPEC-JOIN — Partisipasi, persetujuan dan perubahan peserta

Mulai dari [contoh alur bisnis](../01-business/04-join.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-JOIN |
| Status | review-ready sebagai draf spesifikasi sesi8; belum approved/diimplementasikan, AC belum dieksekusi |
| Tanggal | 9 November 2026 |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6; BP-04/06 §6.2/07–09/12/13, metrik BP-16/19 |
| Aturan | [BUS-JOIN](../01-business/04-join.md) bagian5/9/10, BR-JOIN-001–026 dan20 SC; blob71d67e72620e19c474d1bcff045451f343230ca6 |
| Snapshot main dibaca | 5f20235d82fa10f4e4ea153df225791784291624 |
| Fondasi | [SPEC-IDENTITY](01-identity.md) C-01–08; [SPEC-OPPORTUNITY](03-opportunity.md) fitur009/AC045–050 |
| Cakupan | 10 fitur substantif,60 AC khusus+6 bersama =66; seluruh26 BR punya AC langsung |
| Dependensi planned | Agreement, Workspace, Acceptance, Trust, Operations/Insights; access-data, domain-model, integrations-events, quality-operations |
| Fase | Usulan P1/MVP dasar sesuai BP-13; pendalaman/integrasi lanjutan bertahap; AI/skor universal/pembayaran kompleks bukan syarat P1 |
| Pertanyaan terbuka | [DEC-006/007/008/009/010/011/012/014/015/018/019/020](../00-governance/decisions.md); tidak ada approval pemilik baru |

## 1. Cara membaca dan batas
B/U pada BUS tetap sumber ketentuan: **B** arah blueprint; **U** rincian turunan. Semua nama layar, field konseptual, kode alasan, status kesiapan/gate/versi dan mekanisme rekonsiliasi di sini **U**, bukan perubahan arah blueprint atau keputusan yang dianggap disetujui karena diam. Fixture policy pada AC wajib dinyatakan sebelum pengujian, bukan kebijakan produksi yang sudah dipilih.
Aktor manusia berbeda dari party organisasi/independen. Membership, mandat bisnis, partisipasi dan grant resource berbeda. Approval pemilik berbeda dari acceptance calon; active partisipasi berbeda dari grant-ready dan kolaborasi active. Serah terima tanggung jawab/receipt berbeda dari penerimaan hasil; exit efektif tidak melunasi kontrak/pembayaran. Join bukan joint venture otomatis.
Review-ready hanya berarti spesifikasi cukup substantif untuk tinjauan; policy produksi/Agreement/akses/retensi dan aplikasi belum final. Tidak ada wawancara, harga, SLA/TTL angka, validitas hukum/tanda tangan, vendor/kanal atau hasil validasi pelanggan yang diklaim.

## 2. Kontrak J-01–J-08 untuk SETIAP fitur
| ID | Perilaku bersama yang wajib dibaca bersama setiap fitur |
|---|---|
| J-01 | BR002/008/011/021: cek actor/party/konteks, keanggotaan dan mandat tindakan saat mewakili organisasi atau konteks mandiri dan hak tindakan saat mewakili diri, partisipasi dan izin sumber daya pada setiap baca/commit/delivery/ekspor. Hak tak dapat dibuktikan → tahan/tolak aksi bergantung, bukan mengambil hak organisasi/proyek lain. Revoke efektif menolak aksi baru tanpa menunggu daftar dampak/notifikasi. |
| J-02 | BR010/024: mutasi membawa object/base/source_revision dan logical_action_id. Cek ulang hak/versi saat commit, konflik tidak overwrite. Mutasi penting dan bukti keputusan harus konsisten; kegagalan audit wajib tidak boleh diakui sukses palsu. Timeout hasil belum diketahui direkonsiliasi ke sumber/ID aksi sebelum retry; payload sama satu hasil, ID sama payload berbeda konflik. |
| J-03 | Audit metadata aman: actor/party/object/scope/versi, sumber otoritas/izin, waktu efektif dan rekam, hasil/alasan dan referensi approval/acceptance yang benar-benar ada. Histori tidak diatribusi ulang karena actor/party berganti. Token/kredensial/isi dokumen privat tidak menjadi log bebas. Retensi/umur ID/batas field/berkas DEC-007/008 belum ditetapkan. |
| J-04 | Delivery pending/sent/failed adalah dimensi terpisah. Notifikasi hanya ringkasan minimum/rujukan berizin, recipient dan izin dicek saat kirim. Gagal delivery tidak membatalkan keputusan sah; retry pesan tidak mengulang mutation/approval/acceptance/grant. Tidak ada pesan atau diam yang berarti setuju. Kanal DEC-009 OPEN. |
| J-05 | Setiap layar membedakan empty sebenarnya (tampilkan belum ada dan aksi sah), loading/belum tahu hasil, success tersimpan dengan ID/revisi, validation-error per field, access-denied tanpa bocoran, conflict, dependency-unavailable dan save-unconfirmed. Input lokal hanya dipertahankan sejauh hak masih sah; resource privat yang dicabut tidak dipertahankan lewat tampilan baru/cache. Konflik → muat revisi berizin/tinjau diff/rekonsiliasi, bukan overwrite. |
| J-06 | Waktu efektif memakai sumber sistem, urutan sumber dan zona jelas; tepat batas T mengikuti policy fixture yang eksplisit. Notice/expiry/grace/retensi/kuorum/minimum Agreement/mode akses belum disahkan tidak diisi angka/default rekaan. Policy wajib belum ada → POLICY_REQUIRED, sumber tak dapat diperiksa → DEPENDENCY_UNAVAILABLE; tahan tindakan bergantung. |
| J-07 | Bukti/terms/approval/acceptance harus cocok party/paket/versi dan tujuan izin. Perubahan material butuh review/penerimaan yang dipersyaratkan. Snapshot/tautan/riwayat bukan izin baca abadi/publikasi portofolio. Eligibility hasil kebutuhan bukan verified/skor universal; data privat bukan sinyal ranking/analitik tersembunyi. |
| J-08 | Tindakan tiap fitur hanya mengubah objek yang dimilikinya. Approval/acceptance/active/exit/receipt/delivery tidak menutup kerja, menerima kualitas hasil atau membayar. Gate baru untuk pengganti party; ganti wakil tidak ganti perusahaan; grant independen ditinjau terpisah. Outcome eksternal perlu sumber/revisi dan ack, tidak mengklaim API/integrasi sudah tersedia. |

Kode alasan konseptual: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, EXPIRED_OR_REVOKED, SAVE_UNCONFIRMED. Bukan schema API/HTTP final.
Field ID, actor/sumber/waktu/status efektif adalah milik sistem; input klien hanya usulan aksi. Angka batas teks, format berkas, presisi waktu dan jendela retry mengikuti keputusan kualitas nanti, bukan dianggap tak terbatas.

## 3. Inventaris fitur
| ID | Cakupan | AC khusus | Fase |
|---|---|---|---|
| FEAT-JOIN-001 | Permintaan masuk/target/sumber/handoff | AC-JOIN-001–006 | P1 usulan |
| FEAT-JOIN-002 | Evaluasi dan approval pemilik | AC-JOIN-007–012 | P1 usulan |
| FEAT-JOIN-003 | Review/penerimaan peran/scope/terms versi tertentu | AC-JOIN-013–018 | P1 usulan |
| FEAT-JOIN-004 | Aktivasi partisipasi dan kesiapan akses | AC-JOIN-019–024 | P1 usulan |
| FEAT-JOIN-005 | Outcome, rekonsiliasi/audit dan bantuan awal | AC-JOIN-025–030 | P1 usulan |
| FEAT-JOIN-006 | Pergantian wakil dan kesiapan mandat/grant | AC-JOIN-031–036 | P1 usulan |
| FEAT-JOIN-007 | Perubahan peran/scope/terms dan persetujuan dampak | AC-JOIN-037–042 | P1 usulan |
| FEAT-JOIN-008 | Permintaan keluar dan pengakhiran partisipasi | AC-JOIN-043–048 | P1 usulan |
| FEAT-JOIN-009 | Penggantian peserta dan serah terima tanggung jawab | AC-JOIN-049–054 | P1 usulan |
| FEAT-JOIN-010 | Pembatasan/pemulihan, histori dan operasi pascaaktif | AC-JOIN-055–060 | P1 usulan |


<a name="alur-feat-join-001"></a>

## FEAT-JOIN-001 — Permintaan masuk/target/sumber/handoff

Undangan menyebut pihak tujuan, paket dan versi usulan. Jika tautan diteruskan kepada perusahaan lain, perusahaan tersebut tetap perlu undangan yang ditujukan kepadanya.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengusul mengirim undangan"] --> B["Cocokkan pihak tujuan, paket dan versi"]
  B --> C{"Penerima bertindak untuk pihak tujuan?"}
  C -->|Ya| D["Buka undangan untuk ditanggapi"]
  C -->|Tidak| E["Tolak akses dan lindungi data pihak tujuan"]
```


Tujuan: Mencatat siapa meminta siapa bergabung dalam konteks dan versi yang jelas melalui undangan, minat atau handoff sah.
Sumber: BP-04, BP-05, BP-06 §6.2, BP-07, BP-08, BP-12, BP-13; BR-JOIN-001, BR-JOIN-003, BR-JOIN-004; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: Identity C-01–08; Opportunity009; katalog scope/party dan kebijakan DEC-006/007/018/019.
Aktor dan akses. Pengusul individu bertindak atas nama sendiri pada kolaborasi atau paket sesuai hak. Pengusul atau target organisasi menggunakan wakil yang sah untuk aksi terkait. Kontak penerima tidak memberi otoritas bertindak atas nama pihak target.
Pemicu/layar/aksi: Daftar partisipasi → Undang/Menyatakan minat/Impor handoff → Pilih konteks dan target → Pratinjau data seleksi → Ajukan; detail permintaan berisi asal dan gap.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| request_id, origin_kind, collaboration/package_refs, context_revision | Wajib saat ajukan; asal invite/interest/handoff eksplisit dan scope valid | Metadata hanya pihak proses berhak; tidak membuat keputusan Opportunity fiktif |
| proposer_party/actor, target_party, contact_ref, authority_refs | Party/actor dan target wajib; kontak opsional menurut kanal yang sah; cek actor terpisah dari alamat | Undangan diteruskan tidak mengganti target atau membuka seluruh organisasi |
| handoff_id, decision/source_revision, source_owner_party_ref, source_selected_party_ref, proposer_context/authority_refs, opportunity/response/evaluation_refs, allowed_data | Wajib untuk asal handoff. Verifikasi pemilik dan pihak terpilih terhadap keputusan sumber, serta konteks pengusul, lingkup, versi, hak dan otoritas efektif saat menyimpan. Referensi organisasi hanya diperlukan jika pihak itu organisasi. | Sumber privat disaring per tujuan. Data penawaran pesaing tetap terlindungi. |
| role/scope/terms_draft_refs, invitation_policy/expiry_ref, operation_id | Rujukan/gap wajib sebagai konteks review, belum harus terms final; expiry hanya policy sah | Draft berbeda dari tawaran diterima; ID aksi sistem stabil |

Alur normal: (1) pengusul memilih party/scope; (2) sistem mengecek hak dan basis sumber; (3) target party dan informasi seleksi ditinjau; (4) ajukan menyimpan invited/expressed-interest serta rujukan sumber; (5) pihak target mendapat rujukan berizin dan daftar gap, bukan grant pelaksanaan.

Alternatif: Mitra dikenal boleh undangan langsung tanpa membuat keputusan seleksi palsu; tetap melewati evaluasi/approval/acceptance. Draf belum lengkap disimpan dengan gap dan tidak diklaim siap evaluasi.

Gagal/pemulihan: Target/kolaborasi tidak sah ditolak; handoff ditarik/response withdrawn/basis dicabut atau source unavailable menahan penggunaan handoff, tidak memakai cache sebagai izin. Duplikat aksi memakai hasil lama; party sama dengan payload berbeda perlu rekonsiliasi.

Status/perubahan: Draf permintaan → invited atau expressed-interest saat ajukan sah; belum evaluating/approved/active. Jika sumber berubah, flag needs-review menahan aksi bergantung, bukan menghapus histori.

Efek/notifikasi/audit/integrasi: Audit asal/actor/party/target/versi/izin. Notifikasi target mengikuti J-04; retry delivery tidak menciptakan undangan kedua. Output ke002 berupa permintaan dan rujukan sumber, bukan approval.

Batas/keputusan: DEC-019 minimum permintaan/unit party-paket/expiry dan DEC-009 kanal belum disahkan; tidak memilih metode autentikasi/tanda tangan atau membuktikan legalitas.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-001 | BR-JOIN-001 | Given pengusul individu berwenang atas nama sendiri atau pengusul organisasi punya mandat dan target serta lingkup sah, When mengajukan undangan langsung atau menerima handoff yang cocok dengan keputusan sumber, Then asal, pihak, konteks, dasar otoritas, lingkup dan versi tersimpan sebagai permintaan tanpa akses atau partisipasi aktif. Bila pemilik atau target handoff berbeda dari sumber, permintaan ditahan tanpa mengganti pihak. |
| AC-JOIN-002 | BR-JOIN-001, BR-JOIN-004 | Given tautan undangan B diteruskan ke actor party C, When membuka atau menerima sebagai C, Then target tidak berpindah dan data B yang tak diizinkan tidak ditampilkan. |
| AC-JOIN-003 | BR-JOIN-003 | Given mitra dikenal diundang langsung dan calon baru datang dari handoff sah, When mengajukan keduanya, Then asal tercatat benar, gate tetap diperlukan dan tidak dibuat putusan Opportunity palsu. |
| AC-JOIN-004 | BR-JOIN-004 | Given handoff semula sah lalu keputusan/basis/izin tidak efektif sebelum commit, When mengimpor sumber, Then ditahan untuk review, tidak memakai snapshot privat sebagai jalan pintas. |
| AC-JOIN-005 | BR-JOIN-001 | Given D independen berwenang bertindak sendiri, When menyatakan minat, Then party D tercatat tanpa organisasi fiktif atau peminjaman mandat perusahaan. |
| AC-JOIN-006 | BR-JOIN-003, BR-JOIN-004 | Given handoff/undangan telah disimpan tetapi koneksi putus, When retry ID aksi/payload sama, Then rujukan permintaan sama dikembalikan tanpa duplikat, bukan acceptance calon. |


<a name="alur-feat-join-002"></a>

## FEAT-JOIN-002 — Evaluasi dan approval pemilik

Penanggung jawab menilai permintaan masuk berdasarkan ruang lingkup dan bukti. Catat keputusan pihak pemilik agar persetujuannya dapat dibedakan dari jawaban calon peserta.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik mengevaluasi permintaan"] --> B["Telaah bukti dan mandat untuk paket"]
  B --> C{"Permintaan disetujui pemilik?"}
  C -->|Ya| D["Catat persetujuan dan syarat berikutnya"]
  C -->|Tidak| E["Catat penolakan atau permintaan klarifikasi"]
```


Tujuan: Menilai calon dan mencatat approval pemilik secara terpisah dari penerimaan calon.
Sumber: BP-04, BP-06 §6.2, BP-08, BP-09, BP-12, BP-13; BR-JOIN-002, BR-JOIN-003, BR-JOIN-005; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 001; evaluasi/kriteria Opportunity bila relevan; Identity mandat evaluator/approver; DEC-006/016/018/019.
Aktor/akses/prasyarat: Evaluator boleh mereview scope ditugaskan; approver memutus hanya pada cakupan mandat/kuorum yang disahkan. Admin/anggota/operasi tanpa otoritas tidak boleh approve.
Pemicu/layar/aksi: Permintaan → Evaluasi → Lihat basis/gap → Minta klarifikasi → Usulkan → Approve/Tolak; panel persetujuan menampilkan versi dan pihak yang diwakili.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| request/ref_revision, target_party, scope, criteria/evaluation_refs | Wajib; kriteria yang berlaku dan basis harus eksplisit; tidak berlaku memerlukan dasar sah | Baca bukti hanya untuk evaluator/tujuan yang diizinkan |
| evaluation_result/gaps, evidence_refs, evaluator/authority, rationale | Wajib saat review; unknown/fails tidak dijadikan meets oleh kedekatan/biaya/paket | Hasil hanya lingkup kebutuhan, bukan score/verified universal |
| approval_id, approver/party/mandate, policy/quorum_refs, result/reason | Wajib saat approve/reject; ketiadaan policy wajib menahan putusan | Decision pemilik tidak menjadi acceptance vendor |
| role/scope/terms_revision, decided_at, operation_id | Versi yang diajukan dan waktu sistem wajib; cocok konteks saat commit | Histori versi tak ditimpa, alasan kandidat aman |

Alur normal: (1) evaluator memuat basis/izin; (2) menilai syarat dan mencatat gap/alasan; (3) klarifikasi mengikuti rujukan sumber, jawaban bukan auto-pass; (4) approver meninjau party/scope/versi/otoritas/kuorum; (5) approve sah menghasilkan approved-awaiting-acceptance, atau reject menyimpan alasan.

Alternatif: Jalur mitra dikenal dapat mempercepat peninjauan, tidak melewati wajib/approval. Evaluasi kurang informasi tetap evaluating/needs-action; evaluator mengusulkan tanpa mengambil peran approver.

Gagal/pemulihan: Mandat/kuorum tak cukup atau sumber evaluasi stale ditolak/ditahan. Tidak memakai role admin sebagai mandat bisnis. Dua putusan dari revisi sama memakai J-02 dan tidak melahirkan approval tumpang tindih.

Status/perubahan: invited/expressed-interest → evaluating → approved-awaiting-acceptance atau rejected. Approval pemilik tidak mengaktifkan partisipasi; request rejected terminal versi ini menurut BUS, permintaan baru tertaut bila policy membolehkan.

Efek/notifikasi/audit/integrasi: Audit hasil/evaluator/approver/mandat/alasan/versi dan waktu. Notifikasi hasil minimum ke pihak berhak; output003 menyatakan apa yang disetujui, bukan apa yang sudah diterima calon.

Batas/keputusan: Otoritas/kuorum, evidence threshold dan minimum terms DEC-006/016/018/019 OPEN. Gate produksi yang belum punya policy tidak dijalankan dengan default buatan.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-007 | BR-JOIN-002, BR-JOIN-005 | Given evaluator dan approver punya mandat masing-masing pada scope/versi valid, When mereview lalu approve, Then bukti review/approval terpisah dan status approved-awaiting-acceptance tanpa acceptance/active. |
| AC-JOIN-008 | BR-JOIN-002 | Given admin organisasi atau support hanya punya akses baca, When memanggil approve lewat aksi langsung, Then ditolak tanpa keputusan baru atau kebocoran data scope lain. |
| AC-JOIN-009 | BR-JOIN-003 | Given mitra lama belum memenuhi wajib yang berlaku atau masih unknown, When approver hendak meloloskan karena sudah dikenal, Then gate ditahan, alasan gap tetap dan tidak ada override palsu. |
| AC-JOIN-010 | BR-JOIN-005 | Given pemilik telah approve tetapi calon belum bertindak, When sistem menampilkan progres, Then menunggu acceptance calon, tidak dianggap setuju karena notifikasi terkirim. |
| AC-JOIN-011 | BR-JOIN-002, BR-JOIN-005 | Given basis/mandat berubah atau kuorum wajib belum ditetapkan, When approve dari tab lama, Then cek commit menahan putusan dan menampilkan review/policy yang diperlukan. |
| AC-JOIN-012 | BR-JOIN-005 | Given reviewer berwenang menolak dengan alasan aman, When menyimpan reject, Then status rejected dan versi/alasan historis tercatat, tidak membuat grant/score buruk otomatis. |


<a name="alur-feat-join-003"></a>

## FEAT-JOIN-003 — Review/penerimaan peran/scope/terms versi tertentu

Calon peserta memeriksa peran, kewajiban dan versi syarat sebelum menerima. Jika persetujuan merujuk versi lama, periksa lagi bagian yang berubah.

**Alur fitur**

```mermaid
flowchart TD
  A["Wakil peserta membuka syarat"] --> B["Periksa peran, lingkup dan revisi"]
  B --> C{"Wakil menerima versi yang masih berlaku?"}
  C -->|Ya| D["Catat jawaban untuk pihak dan paket"]
  C -->|Tidak| E["Tampilkan perubahan atau catat penolakan"]
```


Tujuan: Merekam acceptance calon atas versi peran, lingkup, tanggung jawab, ketentuan dan kebutuhan akses yang benar-benar ditinjau.
Sumber: BP-04, BP-06 §6.2, BP-08, BP-09, BP-12; BR-JOIN-002, BR-JOIN-005, BR-JOIN-006, BR-JOIN-009; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 002 approval pemilik; Identity mandat calon; rujukan Agreement/akses planned; DEC-006/007/012/019.
Aktor/akses/prasyarat: Wakil calon dengan membership/mandat tindakan yang efektif atau profesional untuk dirinya. Pengirim undangan/koordinator tidak boleh mencentang penerimaan atas nama calon tanpa otoritas khusus yang sah.
Pemicu/layar/aksi: Undangan saya → Tinjau pihak/versi → Peran/lingkup → Terms dan kebutuhan akses → Terima/Tolak/Minta penjelasan; panel gap tidak dapat disembunyikan sebagai sudah sepakat.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| request/approval_refs, party/actor/authority, reviewed_revision | Wajib saat accept; target party dan versi cocok approval efektif | Konfirmasi party eksplisit; anggota tanpa mandat tidak mewakili |
| role/scope/responsibilities/terms/access_refs, known_gaps | Wajib rujukan versi yang ditinjau; minimum wajib belum sepakat menahan acceptance bergantung | Berkas/isi hanya yang berizin; persetujuan terms bukan izin publikasi semua data |
| acceptance_id, result/reason, evidence_ref, accepted_at | Wajib hasil/waktu/aktor/versi; alasan penolakan sesuai policy; metode bukti belum dipilih | Tidak mengklaim tanda tangan sah hukum universal |
| expiry_policy_ref/effective_boundary, operation_id | Wajib jika penerimaan berbatas waktu; angka TTL tidak dibuat | Waktu sistem, retry memakai ID logis yang sama |

Alur normal: (1) calon memilih konteks pihak; (2) meninjau versi peran/scope/terms/access dan gap; (3) meminta penjelasan bila belum jelas; (4) Terima memeriksa lagi hak, target, approval, versi dan policy; (5) simpan acceptance bersumber dan kesiapan untuk004 tanpa auto-grant.

Alternatif: Tolak mencatat declined; withdrawal/cancel sebelum aktif mengikuti otoritas/policy dengan alasan tertaut. Tidak ada jawaban tetap menunggu sampai expiry policy sah; persetujuan atas satu paket tidak dianggap paket lain.

Gagal/pemulihan: Versi berubah material, mandate revoked/expired, target salah atau terms wajib belum tersedia menahan acceptance. Setelah expiry sah, tolak tindakan terlambat sesuai policy; tanpa policy jangan menciptakan expiry/acceptance default.

Status/perubahan: approved-awaiting-acceptance → accepted-ready-for-activation atau declined; pending dapat withdrawn/cancelled/expired sesuai policy. Acceptance lama tetap historis, tidak diwariskan pada terms baru.

Efek/notifikasi/audit/integrasi: Audit actor/party/otoritas/versi yang ditinjau/hasil/waktu; notifikasi pemilik proses minimum berizin. Output004 hanya bukti acceptance atas basis tertentu. Delivery sukses tidak membuat acceptance.

Batas/keputusan: Unit/urutan acceptance dan minimum Agreement/akses DEC-019 serta expiry DEC-012 OPEN. Tidak memilih email/SMS/tanda tangan vendor atau angka masa penerimaan.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-013 | BR-JOIN-002, BR-JOIN-005, BR-JOIN-006 | Given calon B punya mandat menerima dan approval/terms versi v masih efektif, When meninjau v lalu Terima, Then acceptance B/actor/otoritas/peran-scope-terms-access v tercatat, bukan active otomatis. |
| AC-JOIN-014 | BR-JOIN-002, BR-JOIN-006 | Given calon hanya anggota tanpa mandat atau target party berbeda, When mengirim Terima, Then ditolak dan tidak ada acceptance atas nama pihak lain. |
| AC-JOIN-015 | BR-JOIN-006 | Given calon meninjau v1 dan terms material berubah menjadi v2, When menerima v1 dari tab lama, Then konflik/perlu review v2, acceptance tidak dipindah otomatis dan histori v1 tetap. |
| AC-JOIN-016 | BR-JOIN-009, BR-JOIN-005 | Given pesan berhasil terkirim tetapi calon diam atau meminta penjelasan, When pemilik memantau, Then tetap menunggu, tidak ada acceptance tersirat atau active. |
| AC-JOIN-017 | BR-JOIN-009 | Given policy fixture expiry T jelas dan waktu sistem tepat T sudah tidak berlaku, When calon mencoba menerima dengan jam perangkat lebih awal, Then aksi terlambat ditolak sesuai policy sistem, tanpa memperpanjang TTL rekaan. |
| AC-JOIN-018 | BR-JOIN-009, BR-JOIN-006 | Given calon berwenang menolak atau menarik sebelum aktif menurut policy, When mengonfirmasi alasan, Then declined/withdrawn sesuai aksi tersimpan, tidak membatalkan kontrak lain atau dianggap hasil kerja gagal. |


<a name="alur-feat-join-004"></a>

## FEAT-JOIN-004 — Aktivasi partisipasi dan kesiapan akses

Aktifkan partisipasi hanya jika prasyarat pada paket tersebut telah terpenuhi. Sesudah aktif, cek izin tiap berkas atau tindakan sebelum memberi akses kerja.

**Alur fitur**

```mermaid
flowchart TD
  A["Pihak berwenang meminta aktivasi"] --> B["Periksa jawaban pihak dan syarat efektif"]
  B --> C{"Seluruh syarat partisipasi terpenuhi?"}
  C -->|Ya| D["Aktifkan peserta lalu periksa izin tiap aksi"]
  C -->|Tidak| E["Pertahankan status tertunda dan rincian syarat"]
```


Tujuan: Mengaktifkan partisipasi hanya pada gate efektif yang lengkap dan melaporkan kesiapan grant secara terpisah.
Sumber: BP-04, BP-08, BP-09, BP-12, BP-13; BR-JOIN-007, BR-JOIN-008, BR-JOIN-011; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 002/003 bukti; Identity efektif; Agreement minimum dan Workspace/access-data planned; DEC-006/007/019/020.
Aktor/akses/prasyarat: Pemilik tindakan aktivasi sesuai policy bermandat pada scope; pemilik akses proyek menyetujui grant sesuai peran/resource. Wakil/perusahaan peserta tidak otomatis memperoleh hak semua proyek.
Pemicu/layar/aksi: Detail partisipasi → Checklist aktivasi → Tinjau basis dan gap → Aktifkan → Kesiapan akses/aksi tindak lanjut; daftar peserta menunjukkan active dan access pending/ready terpisah.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| participation_id, party/scope, revision, approval/acceptance/evaluation_refs | Wajib; semua basis cocok dan efektif, bukan status salinan saja | Party peserta terpisah dari akun penerima grant |
| agreement/minimum_refs, role/scope/terms_revision, required_gates | Wajib saat aktivasi; konfigurasi minimum/gate disahkan sebelum dipakai | Gap belum disetujui tidak hilang karena active peserta lain |
| grant_request_refs, actor/resource/action_scope, access_readiness | Permintaan grant sesuai kebutuhan/persetujuan; readiness hanya dari sumber akses | active bukan grant; hak independen dinilai sendiri |
| activated_by/at, authority_ref, source_revision, operation_id | Sistem merekam actor/otoritas/waktu dan revisi saat commit | Satu aktivasi efektif per partisipasi/scope versi sesuai policy |

Alur normal: (1) pemilik membuka checklist sumber; (2) sistem memeriksa approval, acceptance, evaluasi, Agreement minimum serta hak; (3) konfirmasi aktivasi sah; (4) simpan active partisipasi; (5) minta/proses grant melalui pemilik akses, tampilkan pending bila belum siap; (6) tindakan proyek tetap mengecek hak aktual.

Alternatif: Peserta independen dapat active atas dirinya tanpa organisasi fiktif. Scope/peserta lain masih pending tidak berarti kolaborasi keseluruhan active; Agreement menilai kesiapan keseluruhan terpisah.

Gagal/pemulihan: Acceptance stale/mandatory terms belum sah atau hak dicabut menahan aktivasi. Layanan grant gagal tidak boleh ditampilkan ready; status active tidak membuka bypass. Restore membership/mandat tidak menghidupkan partisipasi/grant terminal otomatis.

Status/perubahan: accepted-ready-for-activation → active setelah gate sah; access_readiness pending/needs-action/ready terpisah. Revoke menolak aksi segera meski metadata active belum diproses ulang.

Efek/notifikasi/audit/integrasi: Audit basis/otoritas/waktu aktivasi dan rujukan permintaan grant. Notifikasi pihak proses/minimum, outcome ke005 bersumber. Tidak memesan kapasitas global/menutup tugas/menerima hasil atau membayar.

Batas/keputusan: Active versus grant-ready adalah U sesuai DEC-019, minimum Agreement belum final. Jika gate produksi tidak tersedia tetap blocked, bukan menyebut seluruh kolaborasi siap.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-019 | BR-JOIN-007 | Given seluruh gate yang disahkan lengkap efektif pada satu scope, When pemilik tindakan berwenang dalam konteks mandiri atau dengan mandat organisasi mengaktifkan, Then partisipasi active dan basis/otoritas/waktu tersimpan, tanpa mengaktifkan kolaborasi seluruhnya. |
| AC-JOIN-020 | BR-JOIN-007, BR-JOIN-008 | Given D independen active sementara B belum menyetujui terms, When membuka daftar peserta, Then D tetap party sendiri, B pending dan keseluruhan readiness belum diasumsikan siap. |
| AC-JOIN-021 | BR-JOIN-008 | Given partisipasi active tetapi grant belum siap atau gagal diproses, When actor mencoba aksi proyek, Then readiness pending/needs-action dan aksi ditolak tanpa bypass dari label active. |
| AC-JOIN-022 | BR-JOIN-011, BR-JOIN-007 | Given mandat dicabut atau acceptance/terms usang sebelum commit aktivasi, When mengaktifkan dari tab lama, Then ditahan/ditolak dengan sumber gap, tidak membuat grant/aktivasi ganda. |
| AC-JOIN-023 | BR-JOIN-008 | Given satu organisasi diterima pada proyek tertentu, When anggota lain atau proyek lain diminta akses, Then tidak memberi akses massal, grant harus sesuai actor/resource/aksi yang disetujui. |
| AC-JOIN-024 | BR-JOIN-011 | Given membership dipulihkan tetapi grant/partisipasi sebelumnya terminal, When meminta akses dari status lama, Then tidak otomatis restore; butuh keputusan/siklus baru yang sah. |


<a name="alur-feat-join-005"></a>

## FEAT-JOIN-005 — Outcome, rekonsiliasi/audit dan bantuan awal

Jika layar berhenti saat jawaban dikirim, telusuri ID tindakan di sumber. Pulihkan hasil yang sudah tercatat sebelum meminta pengguna mengulang persetujuan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengguna kehilangan konfirmasi jawaban"] --> B["Telusuri ID tindakan dan versi di sumber"]
  B --> C{"Hasil tindakan dapat dipastikan?"}
  C -->|Ya| D["Pulihkan jawaban yang tercatat"]
  C -->|Tidak| E["Tahan pengulangan dan rekonsiliasi"]
```


Tujuan: Menjelaskan hasil Join dan hasil pengiriman secara dapat ditelusuri tanpa menggandakan status atau menganggap accepted sebagai active.
Sumber: BP-08, BP-12, BP-13, BP-16, BP-19; BR-JOIN-009, BR-JOIN-010, BR-JOIN-012; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 001–004; Opportunity009; Identity scope dukungan; integrasi/quality planned; DEC-007/008/009/019.
Aktor/akses/prasyarat: Pemilik proses melihat outcome scope-nya; operasi hanya kasus ditugaskan; pembaca histori mengikuti izin objek/tujuan. Ekspor tidak membuka data pesaing atau proyek lain.
Pemicu/layar/aksi: Detail proses → Timeline keputusan/delivery → Rekonsiliasi hasil belum diketahui → Lihat sumber outcome → Kasus bantuan; tautan Opportunity hanya informasi berizin.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| join_ref, opportunity/handoff_ref, party/scope, source_revision, outcome | Wajib konteks/sumber; pending/evaluating/approved/accepted/active/rejected berbeda | Closed Opportunity tetap historis, selected-not-joined tidak hilang |
| event/operation_id, effective/recorded_at, source_order, ack_refs | Wajib saat pertukaran; sumber urutan eksplisit, bukan urutan pesan tiba | Callback lama/duplikat tidak menimpa outcome terbaru |
| audit_actor/party/object/revision/authority/result/reason | Wajib bukti keputusan aman konsisten dengan mutasi | Tidak menyimpan token/isi privat sebagai log bebas |
| case_id/scope/assignee, gap, service_time/basis, delivery_status/attempts | Kasus/penugasan wajib bila dibantu; waktu boleh unknown/estimasi berlabel | Operasi tidak approve atas nama pelanggan; delivery pending/sent/failed terpisah |

Alur normal: (1) catat kejadian domain dengan sumber revisi; (2) tampilkan timeline aman; (3) kirim outcome minimum ke Opportunity dan cek hak penerima; (4) rekonsiliasi ack/source jika hasil belum diketahui sebelum retry; (5) dukungan mencatat gap/waktu bantuan pada scope tanpa mengubah keputusan pihak lain.

Alternatif: Selected yang menolak Join melaporkan declined/selected-not-joined meski Opportunity closed. Source integration belum tersedia berarti pending/needs-action, tidak mengklaim penerima menerima.

Gagal/pemulihan: Pesan duplikat/usang diabaikan atau ditandai rekonsiliasi, bukan last-arrival-wins. Gagal audit wajib menahan konfirmasi mutasi; unknown-save-result tidak dinyatakan sukses/gagal final tanpa pemeriksaan.

Status/perubahan: Outcome mengikuti sumber domain, delivery berdimensi sendiri; rekonsiliasi tidak menciptakan approval/acceptance. Kasus open/needs-action/resolved metadata bantuan, bukan lifecycle kontrak.

Efek/notifikasi/audit/integrasi: Audit upaya/hasil rekonsiliasi dan akses/ekspor minimum. Retry delivery tidak menjalankan ulang mutation. Output Opportunity memakai sumber/waktu/versi, tidak mereopen closed atau menyatakan pekerjaan diterima.

Batas/keputusan: Kontrak event/API/broker/TTL aksi dan kanal belum dipilih DEC-008/009. Retensi/ekspor DEC-007 serta mapping outcome DEC-019 OPEN; bukan jaminan sinkron real-time.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-025 | BR-JOIN-012 | Given peluang closed-selected tetapi calon menolak atau hanya accepted belum active, When mengirim outcome Join, Then declined/selected-not-joined atau accepted bersumber ditampilkan terpisah, tanpa reopen closed atau active palsu. |
| AC-JOIN-026 | BR-JOIN-010, BR-JOIN-012 | Given mutasi sah selesai dan hasil jaringan timeout, When retry operation_id sama setelah rekonsiliasi, Then satu hasil/domain receipt tetap, tidak menggandakan undangan/acceptance/grant. |
| AC-JOIN-027 | BR-JOIN-012 | Given callback active revisi baru telah diterapkan lalu approved revisi lama tiba, When memproses pesan lama, Then outcome terbaru tidak ditimpa dan sumber/hasil penanganan tercatat. |
| AC-JOIN-028 | BR-JOIN-009, BR-JOIN-010 | Given delivery notifikasi gagal sementara approval tersimpan sah, When operator retry delivery, Then hanya pesan diulang kepada penerima masih berhak, tanpa acceptance baru atau membatalkan approval. |
| AC-JOIN-029 | BR-JOIN-010 | Given dukungan punya kasus terbatas dan menerima permintaan melihat proyek lain atau approve, When menjalankan aksi bantuan, Then akses/approval luar scope ditolak; bantuan sah hanya mencatat sumber/gap/waktu berlabel. |
| AC-JOIN-030 | BR-JOIN-010 | Given bukti audit keputusan wajib tidak bisa disimpan konsisten, When mutasi penting dikonfirmasi, Then tidak menyatakan sukses domain palsu; hasil unknown direkonsiliasi sebelum retry. |


<a name="alur-feat-join-006"></a>

## FEAT-JOIN-006 — Pergantian wakil dan kesiapan mandat/grant

Jika B mengganti wakil, periksa mandat wakil baru dan aksesnya pada paket yang sama. Tindak lanjuti penugasan wakil lama secara tersendiri.

**Alur fitur**

```mermaid
flowchart TD
  A["Organisasi menunjuk wakil baru"] --> B["Periksa mandat dan izin pengganti"]
  B --> C{"Wakil baru siap untuk aksi yang diminta?"}
  C -->|Ya| D["Catat pergantian dan serah terima"]
  C -->|Tidak| E["Tahan aksi pengganti yang belum berizin"]
```


Tujuan: Mengganti manusia yang mewakili party tanpa memindahkan identitas organisasi, bukti acceptance atau hak akun lama.
Sumber: BP-04, BP-07, BP-08, BP-12; BR-JOIN-002, BR-JOIN-008, BR-JOIN-011, BR-JOIN-013, BR-JOIN-021; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: Identity membership/mandat dan004; Workspace/access-data planned; DEC-006/007/011/019.
Aktor/akses/prasyarat: Pihak berwenang organisasi mengusulkan wakil, Identity mengesahkan mandat; pemilik proyek/grant menyetujui hak resource terpisah. Wakil lama/new tidak boleh saling mewarisi kredensial.
Pemicu/layar/aksi: Partisipasi organisasi → Wakil saat ini → Usulkan wakil pengganti → Daftar dampak/mandat → Tinjau kesiapan akses; riwayat siapa bertindak tetap terlihat menurut hak.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| party/participation_id, scope, old_actor, new_actor, reason | Wajib; party organisasi tetap sama, aktor berbeda harus identitas sah | Ganti organisasi harus009, tidak rename actor menjadi party baru |
| membership/mandate_refs and effective_at, reviewed_revision | Wajib saat tindakan representasi; status dari Identity efektif | Pilihan nama bukan pemberian mandat, satu sumber hak tidak cukup untuk semua aksi |
| affected_tasks/decisions/grants, new_grant_refs/readiness | Daftar dampak/gap wajib, sumber privat hanya metadata berizin | Hak baru per resource/aksi, grant lama tak disalin |
| historical_attribution/acceptance_refs, review_authority, operation_id | Atribusi sumber read-only; keputusan baru tertaut dan diaudit | Penerimaan historis sah tidak dipindah ke nama wakil baru atau otomatis dibatalkan |

Alur normal: (1) terima sumber perubahan eligibility atau usul wakil baru; (2) segera tolak aksi lama yang haknya tak efektif; (3) inventarisasi dampak berizin dan pemilik tindak lanjut; (4) Identity mengecek membership/mandat baru; (5) grant proyek baru ditinjau terpisah; (6) tampilkan kesiapan wakil dan histori atribusi.

Alternatif: Jika wakil baru belum siap, party tetap peserta sesuai sumber tetapi tindakan yang membutuhkan wakil sah tertahan. Wakil baru meninjau terms/otoritas untuk aksinya tanpa menulis ulang histori sah lama.

Gagal/pemulihan: Aktor baru belum punya membership/mandat, source unavailable atau grant belum sah menahan representasi/aksi terkait. Mencabut actor tidak otomatis mengakhiri party perusahaan atau kontrak.

Status/perubahan: Party participation ID/status tidak diganti hanya karena wakil; eligibility old actor menjadi denied saat revoke efektif, readiness new actor pending/ready sesuai sumber. Terminal grant tidak restore karena role baru dipilih.

Efek/notifikasi/audit/integrasi: Audit before/after actor, party, otoritas/sumber, gap serta atribusi historis. Notifikasi ke pemilik tugas/akses yang berhak, bukan semua proyek; output rujukan hak baru, tidak token akun.

Batas/keputusan: Daftar tindakan mandat/hak historis DEC-006/007/011 OPEN. Tidak membuat aturan HR/hukum atau memaksa wakil lama menyelesaikan handoff dengan akses dicabut.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-031 | BR-JOIN-013, BR-JOIN-002 | Given b1 keluar organisasi B dan b2 ditunjuk sah, When mengganti wakil, Then party/participation B tetap, b2 diperiksa membership/mandat/grantnya sendiri dan histori b1 tidak dipindah. |
| AC-JOIN-032 | BR-JOIN-013, BR-JOIN-008 | Given b2 baru anggota tetapi tanpa mandat atau grant proyek, When mencoba menerima/mengubah terms atau membaca resource proyek, Then aksi terkait ditolak meski nama b2 terdaftar sebagai usulan wakil. |
| AC-JOIN-033 | BR-JOIN-011, BR-JOIN-002 | Given hak b1 dicabut efektif dan daftar dampak/notifikasi belum selesai, When b1 memakai tab lama, Then tindakan bergantung segera ditolak tanpa menunggu b2 siap. |
| AC-JOIN-034 | BR-JOIN-021, BR-JOIN-013 | Given wakil lama pernah berhak membaca lampiran tetapi izin kini berakhir, When membuka histori/ekspor/snapshot, Then hak per resource/tujuan diperiksa ulang dan isi privat baru tidak dibocorkan; atribusi minimal sah tetap. |
| AC-JOIN-035 | BR-JOIN-013 | Given acceptance v1 sah dilakukan b1 sebelum mandate berakhir, When b2 menjadi wakil baru, Then bukti v1 tetap menyebut b1 dan tidak otomatis batal/dianggap ditandatangani b2. |
| AC-JOIN-036 | BR-JOIN-008, BR-JOIN-011 | Given grant b1 terminal dan mandat b2 baru disahkan, When memulihkan akses lewat pergantian wakil, Then grant terminal tidak hidup lagi; keputusan grant b2 terpisah dan readiness pending sampai sah. |


<a name="alur-feat-join-007"></a>

## FEAT-JOIN-007 — Perubahan peran/scope/terms dan persetujuan dampak

Perubahan peran dapat memindahkan tanggung jawab. Catat pihak terdampak, persetujuan yang dibutuhkan dan kapan versi baru mulai berlaku.

**Alur fitur**

```mermaid
flowchart TD
  A["Pihak mengusulkan perubahan peran"] --> B["Petakan perbedaan dan pihak terdampak"]
  B --> C{"Persetujuan versi perubahan lengkap?"}
  C -->|Ya| D["Berlakukan perubahan sesuai waktu efektif"]
  C -->|Tidak| E["Pertahankan acuan yang masih berlaku"]
```


Tujuan: Menerapkan perubahan sesudah aktif hanya pada scope/versi yang disetujui setelah dampak dan penerimaan pihak relevan ditinjau.
Sumber: BP-08, BP-09, BP-11, BP-12; BR-JOIN-006, BR-JOIN-014, BR-JOIN-015, BR-JOIN-023, BR-JOIN-026; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 003/004/006; Agreement dan Workspace/Orchestration planned; DEC-006/019/020.
Aktor/akses/prasyarat: Pengusul boleh usul pada scope; approver/party terdampak berwenang memberi keputusan/penerimaan masing-masing. Koordinator tidak mewakili semua pihak karena bisa mengedit draft.
Pemicu/layar/aksi: Partisipasi aktif → Usulkan perubahan → Diff peran/scope/terms → Dampak dan pihak → Ajukan → Approve/Tolak/Terima revisi → Jadikan efektif; versi lama tetap dapat ditelusuri.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| change_id, base_revision, diff_fields, reason, proposer_party/actor | Wajib; basis terkini, alasan dan scope eksplisit | Proposal bukan revisi kerja efektif |
| affected_parties/packages, responsibilities/results/dependencies/capacity/access/commercial_impacts | Kajian dampak/gap dan pemilik tindak lanjut wajib | Isi sumber privat tak disalin ke panel pihak yang tidak berhak; unknown biaya bukan nol |
| approval/acceptance/Agreement_refs, proposed_effective_at, authority_refs | Wajib sebelum effective sesuai policy; minimum belum ada memblokir aksi bergantung | Acceptance lama tidak dibawa ke perubahan material |
| decision/result/reason, source_revision/operation_id | Wajib metadata sistem; rejection tertaut tanpa overwrite | Pengaruh hanya scope disahkan, pool/scope lain dievaluasi eksplisit |

Alur normal: (1) buat usul dari revisi aktif; (2) isi diff/alasan dan sistem memetakan dampak/gap; (3) pihak relevan meninjau approval/acceptance; (4) cocokkan Agreement/otoritas/versi efektif; (5) terapkan hanya setelah gate lengkap; (6) rujuk assignment/grant/dependensi pada modul pemilik sesuai keputusan.

Alternatif: Rejection atau keberatan dicatat dengan alasan/pemilik review; versi lama tetap acuan sejauh hak sah. Perubahan satu paket boleh tanpa mengakhiri paket lain jika syarat bersama/pool dan pihak terdampak ditinjau.

Gagal/pemulihan: Usul v1 bersaing v2, acceptance stale, impact sumber hilang, policy materiality/otoritas belum ada → tahan effective dan rekonsiliasi; restriction independen tetap berlaku, meski usul ditolak.

Status/perubahan: proposed → approved/rejected; approved → effective hanya setelah penerimaan/gate relevan lengkap pada basis terbaru. Proposal tidak mengubah grant/kontrak/hasil secara tersirat.

Efek/notifikasi/audit/integrasi: Audit diff/dampak/versi/approval/acceptance/alasan dan waktu efektif. Notifikasi minimum ke pihak terdampak berhak; delivery bukan persetujuan. Pengiriman rujukan ke Agreement/Workspace tidak mengklaim integrasi selesai bila pending.

Batas/keputusan: Material/minor, minimum Agreement, masa transisi dan kuorum DEC-019/020 OPEN. Tidak memilih biaya/SLA atau menggeser jadwal pihak lain otomatis.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-037 | BR-JOIN-014, BR-JOIN-015, BR-JOIN-006 | Given usul v2 dari basis aktif v1 punya diff dan daftar dampak, When menyimpan proposal, Then v2 proposed dan gap/pemilik tercatat, v1 masih efektif sejauh hak sah tanpa mewarisi acceptance. |
| AC-JOIN-038 | BR-JOIN-014, BR-JOIN-006 | Given approval dan acceptance versi baru serta Agreement yang diperlukan lengkap efektif, When menerapkan perubahan, Then revisi baru effective dengan bukti tiap pihak dan rujukan tindak lanjut, bukan hasil kerja diterima. |
| AC-JOIN-039 | BR-JOIN-023 | Given pihak terdampak menolak usul atau mengajukan keberatan, When pemilik mereview, Then alasan/pemilik review tersimpan tanpa memaksa persetujuan atau menonaktifkan restriction independen. |
| AC-JOIN-040 | BR-JOIN-026, BR-JOIN-015 | Given perubahan hanya paket1 sedangkan paket2 berbagi pool, When menetapkan perubahan, Then dampak shared pool ditinjau, paket2 tidak auto-ended dan kapasitas tidak digandakan. |
| AC-JOIN-041 | BR-JOIN-014, BR-JOIN-006 | Given terms v2 baru diusulkan tapi penerimaan hanya v1 atau sumber Agreement belum jelas, When meminta effective, Then ditahan untuk review/gate, tidak menganggap notifikasi terkirim sebagai acceptance. |
| AC-JOIN-042 | BR-JOIN-015, BR-JOIN-023 | Given informasi dampak biaya/hasil/dependensi belum tersedia, When meninjau perubahan, Then gap dan penanggung jawab eksplisit, tidak mengisi biaya nol atau mengklaim tanggung jawab sudah dialihkan. |


<a name="alur-feat-join-008"></a>

## FEAT-JOIN-008 — Permintaan keluar dan pengakhiran partisipasi

Ketika peserta meminta keluar, tunjukkan kewajiban dan serah terima yang masih terbuka. Catat perbedaan antara tanggal permintaan dan waktu partisipasi benar-benar berakhir.

**Alur fitur**

```mermaid
flowchart TD
  A["Peserta mengajukan keluar"] --> B["Periksa waktu efektif dan tindak lanjut terbuka"]
  B --> C{"Syarat pengakhiran terpenuhi?"}
  C -->|Ya| D["Catat pengakhiran dan dampak akses"]
  C -->|Tidak| E["Catat permintaan beserta sisa serah terima"]
```


Tujuan: Mencatat permintaan dan keputusan akhir partisipasi pada scope/waktu sah sambil menjaga tanggung jawab serta hak yang independen.
Sumber: BP-08, BP-09, BP-11, BP-12; BR-JOIN-011, BR-JOIN-015, BR-JOIN-016, BR-JOIN-017, BR-JOIN-021, BR-JOIN-023, BR-JOIN-026; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 007 dampak,009 handoff,010 restriction; Identity/Agreement/Workspace/Acceptance planned; DEC-006/007/010/020.
Aktor/akses/prasyarat: Party/wakil sah mengusulkan keluar; approver atau exception authority sesuai policy menetapkan akhir scope. Koordinator/admin tidak dapat menetapkan hak pembatalan sepihak dari label UI.
Pemicu/layar/aksi: Partisipasi → Ajukan keluar → Scope/alasan/tanggal usul → Exit plan/dampak/handoff → Tinjau keputusan → Pending efektif/Ended → Tindak lanjut terbuka; halaman histori terfilter.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| exit_id, party/participation/scope, requested_at/effective_at_proposed, reason, actor/authority | Wajib saat usul; scope spesifik, waktu sistem/zona jelas | Tanggal usul bukan waktu akhir efektif |
| open_tasks/results/receivables_or_terms_refs, impact/gaps, handoff/replacement_refs, action_owners | Kajian dan pemilik wajib sebelum keputusan sesuai policy; source belum ada jadi gap | Hasil/biaya privat hanya rujukan berizin; tidak menghapus kewajiban |
| decision/approval_or_exception, effective_at, affected_grants/basis | Wajib saat effective; otoritas/policy dan basis Agreement cocok | Hanya hak yang bergantung scope berakhir, grant independen diperiksa sendiri |
| exit_state, review/rejection_reason, operation_id/source_revision | Sistem wajib jejak/alasan dan source; terminal tidak ditimpa | Pending/rejected bukan ended; baca historis tetap izin/retensi |

Alur normal: (1) ajukan exit dengan party/scope/alasan/waktu usul; (2) inventarisasi hasil/tugas/ketentuan/handoff/akses dan gap/pemilik; (3) reviewer memeriksa policy/approval/exception; (4) keputusan sah menentukan pending-effective atau ended pada waktunya; (5) stop hak bergantung dan teruskan tindak lanjut terbuka, tanpa menutup kontrak/hasil/pembayaran.

Alternatif: Jika policy membolehkan exit sebelum pengganti siap, ended dapat sah sambil gap ditugaskan; tidak mengarang kewajiban tetap bekerja. Request ditolak/dibatalkan sebelum efektif tetap historis, versi kerja sah sebelumnya tetap acuan.

Gagal/pemulihan: Policy/otoritas/Agreement belum jelas menahan keputusan bergantung, bukan auto-approve dari diam. Hak sudah dicabut tetap ditolak meski handoff pending; source event tertunda tidak memperpanjang hak melewati waktu efektif.

Status/perubahan: active + exit-requested → pending-effective/ended sesuai keputusan/waktu; rejected/cancelled request tidak menghapus riwayat atau restriction independen. Scope lain dapat tetap active sesuai basis.

Efek/notifikasi/audit/integrasi: Audit request/plan/decision/otoritas/waktu/efek hak, notifikasi minimum berizin ke pihak terdampak. Output ke Agreement/Workspace/Acceptance berupa keputusan dan gap, bukan penerimaan hasil atau kontrak lunas.

Batas/keputusan: DEC-020 notice/exception/overlap/handoff/kuorum dan DEC-007 histori OPEN. Tidak menetapkan hak hukum, grace time atau pembatalan pembayaran.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-043 | BR-JOIN-016, BR-JOIN-015 | Given B berwenang meminta keluar tetapi tugas/hasil masih terbuka, When mengajukan exit dengan scope/alasan/tanggal usul, Then exit-requested dan plan/gap/pemilik tersimpan, belum ended atau bebas kewajiban. |
| AC-JOIN-044 | BR-JOIN-016, BR-JOIN-017 | Given policy fixture dan approval/exception sah menentukan waktu efektif T, When waktu sistem mencapai T, Then scope ended/hak bergantung berhenti sesuai sumber meski event/delivery terlambat, bukan menurut jam perangkat. |
| AC-JOIN-045 | BR-JOIN-017, BR-JOIN-026 | Given B punya paket1/paket2 dan exit efektif hanya paket1, When memproses pengakhiran, Then paket2/grant independen tidak auto-cabut, tetapi shared scope/pool dievaluasi, tanpa menggandakan kapasitas. |
| AC-JOIN-046 | BR-JOIN-011, BR-JOIN-017 | Given exit efektif/revoke telah berlaku sementara pengganti atau handoff belum siap, When mencoba aksi atas hak lama, Then ditolak segera; gap diberi pemilik tanpa mempertahankan akses lama atau menutup hasil/pembayaran. |
| AC-JOIN-047 | BR-JOIN-023, BR-JOIN-016 | Given request belum efektif ditolak atau dibatalkan sah, When meninjau status, Then alasan dan histori tetap, partisipasi basis sah berlaku sejauh hak efektif, restriction independen tidak hilang. |
| AC-JOIN-048 | BR-JOIN-021, BR-JOIN-017 | Given mantan peserta meminta ekspor berkas proyek atau hasil masih diperiksa, When menutup exit dan membaca histori, Then cek hak resource/retensi kembali, data tak berizin ditahan dan hasil/pembayaran tidak diubah selesai. |


<a name="alur-feat-join-009"></a>

## FEAT-JOIN-009 — Penggantian peserta dan serah terima tanggung jawab

Jika C mengambil alih pekerjaan B, identifikasi yang dialihkan, siapa yang menerima dan akses apa yang diperlukan C. Pertahankan jejak kontribusi B pada pekerjaan sebelumnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator mengusulkan pengganti"] --> B["Petakan tugas, tanggung jawab dan izin"]
  B --> C{"Pengganti sah menerima serah terima?"}
  C -->|Ya| D["Catat lingkup yang berpindah"]
  C -->|Tidak| E["Pertahankan daftar tanggung jawab terbuka"]
```


Tujuan: Membentuk peserta pengganti dengan gate baru dan serah terima yang bersumber tanpa menimpa identitas atau kewajiban peserta lama.
Sumber: BP-06 §6.2, BP-08, BP-09, BP-11, BP-12; BR-JOIN-007, BR-JOIN-015, BR-JOIN-018, BR-JOIN-019, BR-JOIN-024, BR-JOIN-026; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 001–004 calon baru,007 perubahan,008 exit; Identity/Capability/Agreement/Workspace/Acceptance planned; DEC-014/019/020.
Aktor/akses/prasyarat: Koordinator berhak mengusulkan, pihak terdampak menyetujui perubahan, calon baru menerima scope/terms sendiri, penerima handoff punya mandat/izin objek. Support tidak boleh mengisi receipt atas nama pihak.
Pemicu/layar/aksi: Partisipasi lama → Usulkan pengganti → Calon/scope → Checklist masuk → Paket handoff/dokumen berizin/item terbuka → Approve/Terima handoff → Tinjau transisi efektif.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| replacement_case_id, old/new_participation_refs, party/package_scope, reason | Wajib; calon baru ID/party sendiri tertaut lama | Pergantian wakil organisasi sama memakai006, bukan rename peserta |
| new_evaluation/approval/acceptance/Agreement/grant_refs, readiness | Gate wajib bersumber sesuai policy sebelum active/effective terkait | Tidak mewarisi acceptance/verified/akses/kapasitas pihak lama |
| handoff_id/revision, package/sources/docs/versions, open_items/risks, responsible_parties, receipts | Daftar item/gap/sumber berizin dan penanggung jawab wajib; receipt hanya penerima sah | Berkas privat yang belum diizinkan tidak ikut disalin |
| transition_plan/effective_times, overlap/capacity/pool_review, approvals, operation_id | Wajib kajian jadwal/tanggung jawab/policy saat transisi | Overlap perlu scope/kapasitas sah, tidak menggandakan satu penanggung jawab/pool |

Alur normal: (1) tautkan kasus lama dan calon baru tanpa overwrite ID; (2) calon melewati alur masuk dan gate baru; (3) susun item handoff, izin, tugas terbuka/risiko dan pemilik; (4) pihak terdampak approve, penerima sah memberi receipt versi tertentu; (5) periksa waktu efektif exit/aktivasi/overlap dan kapasitas; (6) keputusan efektif menghubungkan penanggung jawab lama/baru, tindak lanjut grant/assignment bersumber.

Alternatif: Handoff ditolak/needs-action mencatat alasan dan gap; calon siap belum berarti semua transisi efektif. Replacement dibatalkan sebelum effective tetap historis dan tidak memulihkan hak lama yang independen sudah dicabut.

Gagal/pemulihan: Calon belum eligible/approval/acceptance/grant yang diperlukan atau dokumen belum berizin menahan gate terkait. Konflik exit/activate/replace dari versi sama memakai source revision; callback lama/duplikat tidak memberi grant/assignment kedua.

Status/perubahan: replacement proposed → ready/transitioning/effective hanya sesuai bukti/gate; handoff proposed → accepted/rejected/needs-action terpisah. Partisipasi lama dan baru ID/status sendiri; receipt bukan acceptance kualitas hasil.

Efek/notifikasi/audit/integrasi: Audit sumber scope/otoritas/versions/receipt/keputusan/waktu; notifikasi pihak relevan berizin. Workspace menerima assignment/grant sah, Agreement perubahan tanggung jawab, Acceptance tetap memeriksa kualitas hasil.

Batas/keputusan: DEC-020 transisi/overlap/exception/handoff serta DEC-019 unit/gate belum final. Tidak membuat jaminan kapasitas/reservasi global, rating/verified warisan atau klausul hukum rekaan.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-049 | BR-JOIN-018, BR-JOIN-007 | Given C akan mengganti B dan konteks penggantian disetujui, When membuat calon serta menjalankan gate masuk, Then C punya ID baru tertaut B dan evaluasi/approval/acceptance sendiri, tanpa menimpa histori B. |
| AC-JOIN-050 | BR-JOIN-018 | Given C belum menerima terms atau tidak punya grant/bukti yang diperlukan, When meminta effective dengan menyalin acceptance/verified B, Then ditahan, tidak ada warisan acceptance/score/akses atau active palsu. |
| AC-JOIN-051 | BR-JOIN-019, BR-JOIN-015 | Given penerima sah meninjau handoff versi yang seluruh sumber wajibnya berizin dan approval lengkap, When menerima receipt, Then scope/sumber/item terbuka/risiko/penanggung jawab/receipt tercatat tanpa mengubah hasil menjadi accepted. |
| AC-JOIN-052 | BR-JOIN-019 | Given dokumen privat belum diizinkan atau penerima belum menerima, When mengklaim handoff selesai, Then ditahan/needs-action, isi privat tidak disalin dan gap/pemilik tetap terlihat. |
| AC-JOIN-053 | BR-JOIN-026, BR-JOIN-015 | Given B dan C transisi satu paket dengan pool sama dan overlap belum disahkan, When meminta perpindahan efektif, Then tahan gate terkait sampai scope/penanggung jawab/waktu/kapasitas jelas; paket lain tidak auto-ended atau pool digandakan. |
| AC-JOIN-054 | BR-JOIN-024, BR-JOIN-018 | Given exit B dan activate/replace C bersaing dari base sama lalu callback usang datang, When commit/retry keputusan, Then cek versi/otoritas terkini, konflik direkonsiliasi dan tak ada peserta/grant/receipt ganda atau overwrite outcome terbaru. |


<a name="alur-feat-join-010"></a>

## FEAT-JOIN-010 — Pembatasan/pemulihan, histori dan operasi pascaaktif

Jika partisipasi dibatasi selama peninjauan, catat tindakan yang masih diperbolehkan. Saat pembatasan dicabut, nilai hak terkini sebelum membuka kembali akses.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah menangani pembatasan"] --> B["Periksa alasan, cakupan dan putusan sumber"]
  B --> C{"Pemulihan berwenang sudah efektif?"}
  C -->|Ya| D["Nilai kembali hak untuk aksi berikutnya"]
  C -->|Tidak| E["Terapkan batas yang masih efektif"]
```


Tujuan: Menegakkan restriction efektif, review pemulihan dan akses historis serta laporan transisi yang jujur dengan jejak kasus.
Sumber: BP-07, BP-08, BP-09, BP-12, BP-16, BP-19; BR-JOIN-010, BR-JOIN-012, BR-JOIN-020, BR-JOIN-021, BR-JOIN-022, BR-JOIN-023, BR-JOIN-024, BR-JOIN-025; BUS-JOIN bagian5/10.
Fase: P1/MVP dasar usulan; integrasi/pemeriksaan lanjutan bertahap, AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17.
Dependensi: 004–009, Identity pembatasan/mandat, access-data/Operations/Insights planned; DEC-006–012/015/019/020.
Aktor/akses/prasyarat: Otoritas pembatasan/recovery eksplisit per aksi/resource; reviewer/operasi scope kasus, bukan akses universal. Pihak terdampak boleh mengajukan keberatan sesuai policy dan membaca data yang menjadi haknya.
Pemicu/layar/aksi: Kasus → Batasi scope/alasan/waktu → Dampak → Ajukan keberatan → Review pemulihan; Riwayat/ekspor → review hak; Laporan Join → kohor/jendela/definisi → gap transisi dan beban bantuan.
Kontrak J-01–J-08 berlaku eksplisit pada seluruh aksi fitur ini. Empty menampilkan belum ada objek/hasil dengan aksi sah di atas; loading belum diketahui, success memuat ID/revisi tersimpan. Error field, denied, konflik, dependensi gagal dan retry memakai J-02/05 tanpa membuka data yang dicabut.

| Data dibaca/ditulis | Wajib/opsional dan validasi | Visibilitas/invariant |
|---|---|---|
| restriction/review/case_id, resource/actor/party_scope, reason/basis, authority, effective_at | Wajib untuk restriction/review; source waktu/hak efektif diperiksa | Restriction bukan putusan bersalah/contract ended; jejak bukti aman |
| restore_basis/source_revision, role/terms/rights_refs, decision/reason | Wajib sebelum mengangkat restriction; grant terminal dan ended tetap terpisah | Restore tidak menerima terms baru atas nama calon |
| history/export_scope/purpose/retention_basis, request/recipient_refs | Wajib saat baca/ekspor sesuai hak efektif termasuk saat serah | Pernah peserta/snapshot tidak memberi hak abadi atau publikasi portofolio |
| metric_definition/version, party/package/case_unit, cohort/window/timezone/cutoff, numerator/denominator/gaps, service_time/basis | Wajib untuk laporan final; waktu bantuan boleh unknown/estimasi jelas; ratio denominator nol tidak dinyatakan sukses | Sumber parsial/izin terbatas diberi coverage, tidak mengisi unknown nol |
| operation/event/source_revision, audit_refs, delivery_state | Wajib metadata aman untuk mutasi/outcome, urutan sumber bukan arrival | Tidak menyimpan token/dokumen privat bebas; delivery bukan acceptance |

Alur normal: (1) otoritas menetapkan restriction beralasan/scope/waktu; (2) hak tergantung segera ditolak, daftar gap/tindak lanjut dicatat; (3) keberatan ditugaskan reviewer tanpa auto-pause restriction; (4) review pemulihan membaca hak/role/terms terbaru dan mengangkat restriction hanya bila sah; (5) akses histori/ekspor diperiksa ulang; (6) laporan memakai definisi/kohor/sumber dan menampilkan pending/exit/akses/handoff gap.

Alternatif: Jika partisipasi ended, tetap ended dan kembali melalui siklus baru tertaut. Restriction sementara dapat diangkat tanpa menghidupkan grant revoked/expired. Sumber metrik parsial ditampilkan coverage, kasus unresolved tidak diubah sukses.

Gagal/pemulihan: Otoritas/sumber restore/policy retensi tidak tersedia menahan tindakan terkait. Dukungan di luar scope ditolak. Keberatan/tuduhan tidak menjadi score buruk. Mutasi bersaing/unknown direkonsiliasi menggunakan J-02, tidak membuang audit atau memulihkan hak lewat retry.

Status/perubahan: Eligibility akses restricted/cleared terpisah dari participation active/ended. Kasus review open/needs-action/resolved metadata, bukan adjudikasi kontrak. Ekspor pending/withheld/ready konseptual tanpa memberi hak baru.

Efek/notifikasi/audit/integrasi: Audit restriction/keberatan/restore/ekspor/laporan dan operasi dengan actor/sumber/otoritas/waktu; notifikasi minimal disaring lagi saat delivery. Outcome bersumber melalui005; tidak mereopen Opportunity atau mengganti North Star.

Batas/keputusan: Policy darurat/reviewer/notice/retensi/minimum restore dan definisi metrik DEC-007/011/019/020 OPEN. Tidak mengarang SLA/tarif/aturan legal atau model skor AI.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-055 | BR-JOIN-020, BR-JOIN-024 | Given otoritas restriction sah dan waktu efektif tiba meski pengganti/handoff belum siap, When actor memakai hak lama, Then aksi bergantung ditolak segera dengan jejak basis/waktu, tanpa auto-batal kontrak atau putusan bersalah. |
| AC-JOIN-056 | BR-JOIN-022 | Given restriction sementara ditinjau reviewer sah dan sumber hak terbaru lengkap, When mengangkat restriction, Then hanya pembatasan yang sah diangkat, grant revoked/expired tidak dipulihkan otomatis. |
| AC-JOIN-057 | BR-JOIN-022, BR-JOIN-021 | Given partisipasi ended atau histori tak lagi berizin, When meminta restore/baca/ekspor dari snapshot, Then ended tidak aktif ulang dan data privat ditahan sesuai resource/tujuan; kembali memakai siklus baru tertaut. |
| AC-JOIN-058 | BR-JOIN-023, BR-JOIN-020 | Given pihak mengajukan keberatan atas restriction, When review kasus dimulai, Then pemilik/alasan/sumber tercatat, restriction efektif tetap berlaku sampai putusan sah dan tidak ada rating buruk otomatis. |
| AC-JOIN-059 | BR-JOIN-025, BR-JOIN-012 | Given kohor berisi approved/pending/active akses-pending/exit-requested/handoff tertunda serta waktu bantuan unknown, When menyusun laporan, Then unit/definisi/jendela/cutoff/coverage/pembilang/penyebut/gap ditampilkan, unknown bukan nol dan tidak dihitung kolaborasi selesai. |
| AC-JOIN-060 | BR-JOIN-010, BR-JOIN-024, BR-JOIN-025 | Given operator hanya punya kasus terbatas, ekspor haknya dicabut, atau keputusan callback usang bersaing, When memproses ulang kasus/ekspor/outcome, Then aksi luar scope/serah ekspor ditolak, sumber terbaru tak ditimpa dan retry tidak menambah peserta atau rasio. |

## 4. AC bersama untuk semua fitur
AC061–066 melengkapi sepuluh fitur, bukan enam fitur tambahan. Kondisi fixture harus eksplisit; AC dapat mencakup parameter positif/negatif, belum merupakan test executable atau hasil pengujian.

| AC-ID | Sumber BR | Given / When / Then |
|---|---|---|
| AC-JOIN-061 | BR-JOIN-002, BR-JOIN-008, BR-JOIN-011 | Given aktor multi-organisasi punya hak A tetapi membuka aksi pada party B atau haknya dicabut sebelum commit, When menggunakan request/tautan langsung dari tab lama, Then tindakan ditolak pada sistem sesuai scope/hak efektif, bukan sekadar tombol disembunyikan; grant lain tidak diberi otomatis. |
| AC-JOIN-062 | BR-JOIN-006, BR-JOIN-007, BR-JOIN-016 | Given minimum terms/unit/gate/policy exit/kuorum wajib belum disahkan atau otoritas tak dapat dibaca, When mengaktifkan/menerima/menetapkan exit, Then tahan tindakan bergantung dengan POLICY_REQUIRED/DEPENDENCY_UNAVAILABLE, tanpa default setuju atau hak hukum rekaan. |
| AC-JOIN-063 | BR-JOIN-010, BR-JOIN-024 | Given aksi penting timeout atau audit wajib gagal dan dua retry ID sama/payload berbeda muncul, When UI merekonsiliasi hasil, Then tidak menyatakan sukses/gagal final palsu, sumber diperiksa dan ID sama payload beda konflik, tanpa mutasi/bukti ganda. |
| AC-JOIN-064 | BR-JOIN-011, BR-JOIN-017, BR-JOIN-020 | Given waktu efektif revoke/exit T ditetapkan sah dan pemrosesan event/delivery tertunda, When waktu sistem mencapai T dan actor bertindak, Then hak bergantung ditolak menurut sumber efektif meski metadata belum tersinkron, tanpa memperpanjang akses sampai handoff siap. |
| AC-JOIN-065 | BR-JOIN-018, BR-JOIN-024 | Given aktivasi/exit/replacement bersaing dan callback sumber lama tiba setelah revisi baru, When menerapkan keputusan, Then cek revisi/otoritas/urutan sumber sehingga hanya efek sah, tanpa duplikasi peserta/grant atau last-arrival-wins. |
| AC-JOIN-066 | BR-JOIN-021, BR-JOIN-025 | Given operator punya data privat tetapi izin analitik/ekspor tak ada atau laporan masih loading/parsial, When membuat laporan/turunan/ekspor, Then hanya sumber berizin dipakai, cakupan/gap dijelaskan dan loading/unknown bukan nol/sukses; historis aktif bukan izin publikasi. |

## 5. Kontrak status, integrasi dan akses lintas modul
Semua kontrak di bawah konseptual/usulan; nama endpoint, broker, vendor dan SLA belum dipilih.

| Pemilik | Informasi yang dipertukarkan | Gate dan kegagalan |
|---|---|---|
| Identity | actor/party, membership bila representasi, mandat aksi/scope, effective_at/source revision | Baca dan commit cek sumber efektif. Revoke langsung menolak aksi terkait; service unavailable tidak menjadi alasan memberi hak lama. |
| Opportunity | Handoff009 dan basis terpilih; join_ref/party/paket/versi/stage/outcome/source_revision | Closed tetap closed. Selected-not-joined terlihat; accepted tidak menjadi active. Callback duplikat/usang tidak overwrite. |
| Agreement (planned) | Versi peran/scope/terms, minimum aktivasi, perubahan kewajiban/exit/penggantian dan approval | Tanpa rujukan efektif/policy minimum yang diperlukan tahan gate; tidak menyatakan kontrak batal/lunas karena label Join. |
| Workspace / access-data (planned) | Rujukan partisipasi/actor/peran/scope/izin/otoritas/waktu efektif untuk grant/assignment | Grant hasil keputusan sumber, bukan status active saja; pending readiness ditampilkan. Source aktual tetap memeriksa hak walau update metadata belum selesai. |
| Acceptance (planned) | Item hasil/kriteria/penanggung jawab/status pemeriksaan untuk kajian dampak | Receipt handoff berbeda dari kualitas hasil diterima; Join hanya rujukan/gap dan tidak mengambil alih approval hasil. |
| Capability/Trust | Provider/offering/evidence version, izin, unit/periode/freshness/pool | Konfirmasi ulang basis calon baru; available bukan booking, sertifikat/verified bukan milik pengganti karena rename. |
| Operations/Insights (planned) | Kasus/scope, sumber/aktor/waktu pelayanan, reason gap, outcome/kohor/definisi | Dukungan berkasus; angka aktual/estimasi/unknown dipisah, data privat tidak jadi sinyal tersembunyi. |
| Integrations-events/quality-operations (planned) | Event ID/operation ID/object/source revision, urutan sumber, waktu efektif/rekam, otoritas/tujuan/penerima, ack/delivery | ID logis mencegah duplikasi; source stale/unknown direkonsiliasi. Tidak menjanjikan tepat waktu/sinkron atau retensi ID angka. |

### Outcome Join menuju Opportunity
Payload minimal usulan: join_reference, opportunity/handoff_reference, provider_party, package_scope, participation_revision, stage, reason/gap yang boleh dibagi, effective_at, recorded_at, source_id/source_order dan event_id. Lampiran/penawaran pesaing/credential tidak ikut payload.
- evaluating, approved-awaiting-acceptance, accepted-ready-for-activation dan active dikirim sebagai stage berbeda. Ringkasan pending/accepted/declined/failed-or-needs-action pada Opportunity tetap disertai stage/sumber; accepted summary tidak membuktikan active.
- Ditolak pemilik (rejected), ditolak calon (declined), withdrawn/cancelled/expired dan kegagalan delivery tidak digabung menjadi satu bukti kesalahan peserta. Pemetaan ringkasan final DEC-019.
- Jika Opportunity sudah closed, hanya metadata outcome berizin diperbarui, bukan reopen/mengubah keputusan lama. Jika urutan sumber tidak dapat dibuktikan, tahan overwrite dan rekonsiliasi ke sumber, jangan memakai waktu kedatangan pesan.
- Duplicate event mengakui hasil yang sama; source revision lebih tua tidak menimpa baru; ID event sama dengan isi berbeda menjadi konflik. Hasil ack belum diketahui bukan bukti gagal/berhasil Join; UI tetap pending/needs-action.
- Perubahan/exit setelah active melaporkan stage/scope/waktu efektif bersumber tanpa menyatakan hasil kerja diterima/pembayaran selesai. Kewajiban historis tetap modul pemilik.

### Matriks visibilitas konseptual
| Informasi | Pemilik/evaluator | Calon/peserta | Operasi |
|---|---|---|---|
| Permintaan/undangan dan target | Sesuai mandate/scope | Hanya target party/actor berhak | Kasus ditugaskan, bukan seluruh organisasi |
| Peran/scope/terms dan kebutuhan akses | Pihak penentu/reviewer sesuai hak | Versi yang perlu ditinjau/diputus, tanpa bid pesaing | Hanya scope bantuan berizin |
| Catatan evaluasi/approval internal | Evaluator/approver relevan | Ringkasan alasan yang boleh dibagi | Reviewer kasus, tidak otomatis seluruh bukti |
| Exit/change/replace impact | Pihak terdampak dan pemilik tindak lanjut | Scope yang memerlukan keputusan/data yang boleh dibagi | Metadata kasus sesuai penugasan |
| Histori/ekspor/dokumen | Resource/tujuan/retensi/hak efektif saat baca dan serah | Pernah peserta tidak berarti hak abadi | Audit akses terbatas; tidak membuka snapshot privat lewat support |
| Metrik/turunan/notifikasi | Lingkup sumber yang boleh digunakan | Ringkasan berizin, bukan graph privat semua pihak | Cakupan sumber/unknown eksplisit |

## 6. Definisi laporan P1 dan batas operasional
Milik fitur005/010, BR012/025; sumber BUS bagian8/15 dan BP-16. Semuanya usulan definisi yang harus ditinjau bersama Insights/DEC-019/020, bukan target angka yang telah dipilih.
| Ukuran | Definisi/sumber | Kategori/gap wajib |
|---|---|---|
| Respons masuk | Permintaan/undangan matang dengan respons actor sah dalam jendela / permintaan matang pada kohor; sumber001/003/005 | Retry satu aksi bukan respons baru; jendela/kohor harus jelas, respons bukan active |
| Konversi partisipasi | Party/paket active dari kohor permintaan / permintaan matang yang relevan menurut definisi | approved/accepted/pending/declined/rejected/expired dan active access-pending dipisah |
| Waktu menuju active | Waktu active pertama sah dikurangi permintaan sah pada party/scope/basis versi | Pending tampil umur dan pemilik gap; revisi terms tidak reset waktu diam-diam |
| Exit menunggu | Jumlah request exit belum efektif per scope/kohor, umur sejak request, sumber008 | Unit kasus/paket/party dinyatakan, request bukan ended |
| Gap transisi | Kasus dengan pengganti/handoff/grant belum siap beserta status/umur/pemilik | Tidak hilang karena delivery sent atau sumber privat tak terbaca; coverage dijelaskan |
| Waktu penggantian | Dari request replacement sah sampai calon active dan handoff efektif yang diwajibkan; sumber009 | Milestone terpisah, pending/cancelled/rejected terlihat, retry bukan transisi baru |
| Mutu handoff | Receipt accepted/rejected/needs-action per scope/versi/jendela dan daftar item terbuka | Bukan penerimaan kualitas hasil, bukan kontrak lunas |
| Beban bantuan | Durasi aktual atau estimasi berlabel per kasus/scope/aktor dan sumber; biaya hanya jika dasar sah tersedia | Unknown bukan nol, tidak membuat tarif/SLA/biaya rekaan |
| Konflik/review | Jumlah kasus version conflict/revoke/keberatan/retry yang memang tercatat, hasil serta gap tindak lanjut | Tidak dianggap buruknya kinerja pihak otomatis, data hanya sesuai izin |

Setiap laporan menampilkan definisi/version, unit party/paket/kasus, kohor, jendela/zona, source cutoff/coverage, pembilang/penyebut, exclusions dan kategori pending/unknown. Denominator nol → rasio tidak terdefinisi, bukan sukses. Filter hak tidak boleh diam-diam disebut cakupan seluruh jaringan.
North Star blueprint tetap kolaborasi lintas pihak selesai dan hasil dikonfirmasi oleh pemberi persetujuan, sumber Acceptance/Insights mendatang. Jumlah undangan/active/exit/receipt/grant bukan penggantinya.

## 7. Pemetaan skenario bisnis ke AC nyata
SC-JOIN pada BUS bagian9 adalah skenario peninjauan bisnis, bukan AC tambahan/hasil tes. Tabel ini bukti alokasi rancangan.
| SC-JOIN | AC-JOIN terkait |
|---|---|
| 001 | 002, 008, 014, 023, 061 |
| 002 | 003, 007, 009 |
| 003 | 010, 016, 019 |
| 004 | 015, 022, 041 |
| 005 | 005, 020, 023 |
| 006 | 026, 027, 030, 063 |
| 007 | 022, 033, 061, 064 |
| 008 | 018, 025 |
| 009 | 031, 032, 033, 034, 035 |
| 010 | 037, 038, 041, 042 |
| 011 | 043, 044, 046 |
| 012 | 049, 050, 053 |
| 013 | 051, 052 |
| 014 | 033, 055, 064 |
| 015 | 024, 036, 056, 057 |
| 016 | 039, 058 |
| 017 | 054, 063, 065 |
| 018 | 025, 059, 066 |
| 019 | 040, 045, 048, 053 |
| 020 | 046, 048, 051 |

## 8. Keputusan pemblokir dan kelanjutan
| Keputusan | Perlu ditetapkan pemilik | Perilaku sementara dalam spesifikasi |
|---|---|---|
| DEC-006/018 | Katalog mandat/tindakan/scope/kuorum/anggaran/konflik, siapa evaluator/approver/recipient | Fixture otoritas eksplisit, tidak menyamakan admin/membership dengan mandat bisnis |
| DEC-019 | Unit penerimaan party/paket/versi, urutan approve/accept, minimum Agreement, active/grant-ready dan mapping outcome | Bukti terpisah/versi cocok, gate belum diketahui menahan aksi; active belum akses siap/kolaborasi active |
| DEC-020 | Material/minor, exit normal/darurat/exception/notice, jadwal/overlap, handoff/pengganti, review keberatan/restore | Usul versus effective terpisah; revoke efektif tidak menunggu handoff, tanpa menetapkan hak pembatalan hukum |
| DEC-007/011/015 | Hak historis, retensi/redaksi/ekspor, bukti/izin tujuan, reviewer dan pemulihan | Hak saat baca/proses/serah/delivery, snapshot bukan izin selamanya, restore tidak menghidupkan terminal |
| DEC-012 | Kontak/metode pembuktian dan expiry/batas waktu | Policy fixture simbolik T, tidak memilih kanal/angka masa berlaku |
| DEC-014/016 | Kapasitas/unit/freshness/pool/evidence dan kriteria berlaku | Sumber berizin, gap jelas, tanpa reserve/verified warisan atau konversi rekaan |
| DEC-008/009 | Ketahanan audit/mutasi, source ordering, masa ID aksi, ukuran data/berkas, kanal/vendor/integrasi | Kontrak konseptual, source unavailable/unknown direkonsiliasi; tidak mengklaim API/broker/SLA tersedia |
| DEC-010 | Komitmen, biaya, tanggung jawab/masalah kerja yang perlu Agreement/Commercial/Acceptance | Exit/replace/restriction/receipt tidak memutus kontrak/lunas/accepted hasil secara otomatis |

Seluruh10 fitur mempunyai sumber BP/BR, fase/dependensi, akses/prasyarat, layar/aksi/field/validasi, normal/alternatif/gagal, status/efek/notifikasi/audit serta AC positif/negatif. [Traceability](../00-governance/traceability.md) memetakan26 BR ke FEAT/AC langsung. Seluruh66 AC belum dieksekusi; belum ada aplikasi, wawancara, uji pelanggan atau pengesahan kebijakan.
Berikutnya sesi9 bisnis Agreement: turunkan komitmen/scope/tanggung jawab/kriteria penerimaan/jadwal/komersial/perubahan dari blueprint dan input Join, tanpa menyamakan receipt/acceptance terms dengan penerimaan hasil. Pendalaman Join sesi34 dan audit43–45 merekonsiliasi modul yang kini planned; keseluruhan proyek belum memenuhi semua kriteria siap ditinjau plan.

## Pendalaman34 —17 November2026
[Review lengkap](../00-governance/reviews/34-join.md):66 varian per-AC,16 fixtures dan5 isu policy.26 BR/66 AC baseline tetap,belum tes aplikasi/approved.
Penjelas U:wakil B1→B2 berbeda party B→C. Attribution/historical approval tetap actor lama,mandate/grant B2 atau participation C perlu source gates sendiri. Approval/acceptance/active/grant-ready/whole-collaboration readiness dipisah;Agreement dapat disiapkan sebelum Join active tanpa gate melingkar.
Exit-requested belum ended/free obligations;effective rights revoke/end tidak menunggu handoff/pengganti/projection. Partial package/independent rights tidak blanket revoke;shared pool danresponsibility overlap perlu coherent source transition. Receipt handoff bukan accepted hasil/paid.
Concurrent exit/activate/replace perlu current authority/base version/source ordering/known outcome;tidak menjanjikan transaksi global atau memperbolehkan duplicate effective grants. Unknown audit/effect reconcile sebelum retry;delivery bukan consent,restore restriction bukan revive terminal grants.
DEC019/020/006/007/021/023/024/029/032 terkait tetap OPEN. Review desain34 selesai setelah simpan,next35 Agreement,rekonsiliasi/simulasi/audit43–45 masih perlu.
