# SPEC-AGREEMENT — Kesepakatan, komitmen dan perubahan kolaborasi

Mulai dari [contoh alur bisnis](../01-business/05-agreement.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-AGREEMENT |
| Status | review-ready sebagai draf spesifikasi sesi10; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 10 November 2026, kelanjutan manual atas permintaan pengguna |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Aturan | [BUS-AGREEMENT](../01-business/05-agreement.md) §5/11/12, 26 BR/20 SC; sumber blobc57f7bb14e9e8bd24f37e7a4a3d6d3c22a0c7ab0 |
| Snapshot main dibaca | f9ec851ed20ea25fcbea133e099c1a0b9e732763 |
| Fondasi | [Identity](01-identity.md), [Capability](02-capability.md), [Opportunity](03-opportunity.md), [Join](04-join.md) |
| Cakupan | 10 fitur,60 AC khusus+6 bersama=66, semua26 BR mempunyai AC langsung |
| Fase | P1/MVP pencatatan/approval/perubahan dasar usulan; perluasan orkestrasi/integrasi bertahap; AI/skor universal/pembayaran kompleks lanjutan BP-13/17 |
| Dependensi planned | Workspace, Acceptance, Orchestration, Trust, Commercial, Operations/Insights; domain-model/access-data/integrations-events/quality-operations |
| Keputusan OPEN | [DEC-006/007/008/009/010/014/015/018/019/020/021/022/023](../00-governance/decisions.md); tidak ada approval pemilik baru |

## 1. Ketentuan dan cara membaca
**B** adalah arah blueprint dan sumber BR pada BUS; **U** adalah usulan desain turunan; **A** adalah ilustrasi. Nama layar, field, status, gate, policy fixture, rencana review, ID aksi dan formula laporan di sini U. Dokumen ini tidak menetapkan bentuk kontrak universal, metode tanda tangan, validitas hukum, harga, pajak, angka SLA/TTL atau bukti validasi pelanggan. Hanya pemilik dapat mengesahkan kebijakan; diam bukan persetujuan.

Agreement adalah baseline/ketentuan dan bukti komitmen terstruktur beserta dokumen sumber/versinya. Pihak organisasi/profesional berbeda dari actor, membership, mandat dan grant proyek. Persetujuan terms, waktu efektif, acceptance Join, partisipasi active, grant-ready, kolaborasi active, kerja selesai, hasil diterima, pembayaran dan hak penggunaan hasil adalah dimensi terpisah. Receipt handoff juga bukan penerimaan mutu hasil.

Detail yang bergantung policy OPEN menggunakan fixture eksplisit saat pengujian nanti. Policy wajib belum ada menahan tindakan terkait; tidak menebak default. Review-ready hanya untuk tinjauan spesifikasi ini, bukan kesiapan seluruh proyek/produksi atau pengesahan bisnis.

## 2. Kontrak G-01–G-08 berlaku untuk SETIAP fitur
| ID | Perilaku bersama |
|---|---|
| G-01 | Cek actor/party/konteks, keanggotaan dan mandat tindakan saat mewakili organisasi atau konteks mandiri dan hak efektif saat mewakili diri, serta izin sumber daya pada baca, commit, proses, serah ekspor serta delivery. Grant baca bukan hak approve biaya/terms/hasil. Revoke efektif segera menolak aksi bergantung walau handoff/proyeksi tertunda. Sumber hak tidak dapat dibuktikan menahan aksi, tanpa mengambil hak tenant lain. |
| G-02 | Mutasi membawa object/base/source_revision dan logical_action_id. Cek ulang hak/versi pada commit. ID/payload sama satu hasil sah, ID sama isi berbeda konflik. Audit wajib konsisten dengan keputusan; hasil unknown tampil SAVE_UNCONFIRMED dan direkonsiliasi sebelum retry. Callback usang tidak overwrite versi baru. Tidak mengklaim transaksi semua modul atomik. |
| G-03 | Audit metadata: actor/party/resource/scope/versi, otoritas/izin, source decision, waktu efektif/rekam, hasil/alasan. Atribusi historis tidak dipindahkan saat actor keluar. Hindari token/kredensial/isi dokumen privat bebas di log. Retensi/ukuran/umur ID DEC-007/008 belum dipilih. |
| G-04 | Delivery pending/sent/failed terpisah dari keputusan domain. Notifikasi ringkasan minimum/rujukan berizin, hak recipient diperiksa saat kirim. Retry pesan tidak mengulang approval atau mutation. Gagal pesan tidak membatalkan keputusan sah, diam/sent bukan persetujuan. Kanal DEC-009 OPEN. |
| G-05 | Semua layar membedakan empty sah beserta aksi yang boleh, loading/belum tahu hasil, success dengan ID/revisi, validation-error per field, access-denied tanpa bocoran, conflict, dependency-unavailable dan save-unconfirmed. Input lokal hanya dipertahankan sejauh izin masih sah. Konflik → muat basis terbaru berizin/tinjau diff/rekonsiliasi; bukan overwrite. |
| G-06 | Waktu efektif memakai sumber sistem/zona dan urutan sumber jelas. Fixture T menyatakan kondisi sebelum/tepat/sesudah batas, tanpa angka kebijakan rekaan. Minimum/kuorum/response/retensi/backdate belum dipilih → POLICY_REQUIRED untuk aksi bergantung. Sumber tak tersedia → DEPENDENCY_UNAVAILABLE, bukan false-ready. |
| G-07 | Source dokumen/konten/approval/terms terikat party/paket/versi/tujuan. Prioritas dokumen eksternal versus aplikasi harus eksplisit; terbaru bukan otomatis berlaku. Riwayat/snapshot bukan izin abadi. Data privat tidak menjadi sinyal graph/ranking tersembunyi. Revisi konten tidak mewarisi approval versi lama. |
| G-08 | Fitur hanya memutasi objek miliknya. Terms effective boleh sebelum Join active; readiness global menunggu kedua sumber/owner/criteria. Grant mandiri. Work done/receipt/close/approval tidak auto-accept hasil, settle dana atau pindah ownership. Proyeksi pending tidak diklaim diterapkan; aksi yang butuh basis baru ditahan sampai rekonsiliasi. |

Kode alasan konseptual: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, SAVE_UNCONFIRMED. Bukan schema API/HTTP final. ID/actor/waktu/status hasil adalah keluaran sumber sistem, bukan field bebas klien. Batas teks/berkas/presisi/kuota perlu quality-operations, tidak diasumsikan tak terbatas. Fixture actor A/B/C/D adalah ilustrasi BP-11, bukan pengguna/klien yang diwawancarai.

## 3. Inventaris fitur
| ID | Cakupan | AC khusus | Fase |
|---|---|---|---|
| FEAT-AGREEMENT-001 | Konteks kolaborasi, pihak dan otoritas | AC-AGREEMENT-001–006 | P1 dasar usulan |
| FEAT-AGREEMENT-002 | Paket, hasil, penanggung jawab dan kriteria penerimaan | AC-AGREEMENT-007–012 | P1 dasar usulan |
| FEAT-AGREEMENT-003 | Jadwal, input, dependensi dan dasar kapasitas | AC-AGREEMENT-013–018 | P1 dasar usulan |
| FEAT-AGREEMENT-004 | Baseline, review, persetujuan, efektivitas dan readiness | AC-AGREEMENT-019–024 | P1 dasar usulan |
| FEAT-AGREEMENT-005 | Ketentuan kompensasi dan revenue share, batas pembayaran | AC-AGREEMENT-025–030 | P1 dasar usulan |
| FEAT-AGREEMENT-006 | Penggunaan/kepemilikan hasil dan izin data | AC-AGREEMENT-031–036 | P1 dasar usulan |
| FEAT-AGREEMENT-007 | Usul perubahan, dampak, persetujuan dan versi efektif | AC-AGREEMENT-037–042 | P1 dasar usulan |
| FEAT-AGREEMENT-008 | Perubahan peserta, pause/pembatalan dan penanganan masalah | AC-AGREEMENT-043–048 | P1 dasar usulan |
| FEAT-AGREEMENT-009 | Penutupan, kewajiban terbuka dan serah terima | AC-AGREEMENT-049–054 | P1 dasar usulan |
| FEAT-AGREEMENT-010 | Histori/ekspor, audit, operasi dan metrik kesiapan | AC-AGREEMENT-055–060 | P1 dasar usulan |


<a name="alur-feat-agreement-001"></a>

## FEAT-AGREEMENT-001 — Konteks kolaborasi, pihak dan otoritas

Penyusun mencatat pihak, peran dan sumber kebutuhan untuk satu kolaborasi. Sebelum menerima persetujuan dari B, periksa kewenangan orang yang benar-benar mewakili B.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyusun membuka kolaborasi"] --> B["Tetapkan pihak dan peran tiap wakil"]
  B --> C{"Mandat mencakup pihak yang diwakili?"}
  C -->|Ya| D["Catat konteks dan dasar kewenangan"]
  C -->|Tidak| E["Tahan tindakan atas nama pihak tersebut"]
```


Tujuan: Mengidentifikasi pihak, konteks dan siapa boleh bertindak sebelum komitmen dibuat.
Sumber: BP-04; BP-06 §6.2; BP-07/09/12; BR-AGREEMENT-001, BR-AGREEMENT-002, BR-AGREEMENT-003; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: Identity; Opportunity/Join untuk rujukan asal berizin; DEC-006/018/021.
Aktor dan akses. Penyusun membutuhkan hak edit pada lingkup kolaborasi. Individu dapat menyusun untuk pihaknya sendiri jika identitas mandiri dan haknya berlaku. Wakil organisasi memerlukan keanggotaan dan mandat efektif. Admin/pembaca proyek/pelanggan akhir tidak otomatis wakil pihak. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Daftar kesepakatan → Buat konteks → pilih party yang diwakili → hubungkan kebutuhan/Join → tambah pihak/peran → simpan draf. Detail menampilkan party, actor, peran dan gap otoritas; aksi review bukan approve.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| collaboration_id, agreement_id | Wajib sistem | ID stabil; konteks harus ada dan boleh dibaca, tidak menerima ID milik tenant lain | Pemirsa scope yang sah |
| owner_party, coordinator_party, client_relation | Pemilik dan koordinator wajib saat pengajuan. Masing-masing dapat berupa individu atau organisasi. Pihak yang sama boleh mengisi kedua peran dengan kewenangan yang sah. Relasi klien dicatat bila relevan. | Rujukan peran dicatat terpisah. Tidak perlu organisasi koordinator fiktif. Klien yang disebut tidak otomatis mendapat partisipasi atau akses. | Pemeriksa dan pihak terkait |
| party_refs, representation_context | Wajib per pihak yang berkomitmen | Organisasi atau profesional, actor wakil serta sumber mandat; jangan buat organisasi fiktif untuk profesional | Scope pihak dan reviewer berizin |
| scope_summary, included, excluded, origin_revision | Draf boleh gap, wajib sesuai minimum pengajuan | Sumber/versi terikat, include/exclude tidak tumpang tindih tanpa klarifikasi | Hanya konten asal berizin |

Alur normal/input-output: Sistem memeriksa hak konteks, mengambil rujukan berizin dan menyimpan draf bersumber. Daftar gap menunjukkan peran/mandat/pihak yang belum jelas; pengajuan memerlukan minimum fitur004.
Alur alternatif: Kolaborasi mitra dikenal boleh tanpa pencarian; asal ditandai manual dengan provenance. Ganti wakil memperbarui rujukan actor melalui sumber Identity, tidak mengganti party/histori.
Alur gagal/pemulihan: Wrong party/mandat hilang ditolak. Asal tak terbaca tidak disalin dari cache; metadata minimum atau gap aman ditampilkan. Referensi ambigu menahan pengajuan, bukan menebak perusahaan. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: Belum ada → draft; edit sah membuat revisi draf. Tidak mengubah status partisipasi atau memberi grant proyek.
Efek/notifikasi/audit/integrasi: Output konteks/pihak/ruang lingkup ke002–004. Audit create/edit actor-party-source-revision; undangan review hanya setelah pengajuan sah. Tidak mengirim undangan Join atau menghubungi klien otomatis. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Unit kesepakatan master/paket, pihak wajib dan katalog mandat masih DEC-021/006.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-001 | Penyusun berhak dalam konteks organisasi atau pemilik individu berwenang menyusun untuk dirinya berdasarkan sumber kebutuhan berizin | Penyusun menyimpan konteks dan lingkup | Draf menyimpan ID, peran pemilik dan koordinator, pihak serta asal versi. Varian individu dapat mencatat individu yang sama pada kedua peran tanpa organisasi fiktif. Tindakan atas nama pihak lain tanpa mandat ditolak. | BR-AGREEMENT-001, BR-AGREEMENT-003 |
| AC-AGREEMENT-002 | Actor hanya admin organisasi tanpa mandat approve B | actor mencoba menyetujui untuk B | Aksi ditolak tanpa bukti approval B atau grant baru | BR-AGREEMENT-002 |
| AC-AGREEMENT-003 | D profesional independen dengan otoritas diri yang sah | D ditambahkan pada konteks | Party profesional tercatat tanpa perusahaan fiktif dan tanpa mandat B | BR-AGREEMENT-001, BR-AGREEMENT-002 |
| AC-AGREEMENT-004 | Pelanggan akhir hanya relasi klien dan scope belum lengkap | penyusun menyimpan draf lalu mengajukan | Draf menyimpan gap; pengajuan wajib ditahan dan nama klien tidak memberi akses | BR-AGREEMENT-001, BR-AGREEMENT-003 |
| AC-AGREEMENT-005 | Mandat actor untuk A dicabut setelah tab dibuka | actor menyimpan konteks | Commit ditolak berdasarkan sumber efektif, data baru tidak tersimpan | BR-AGREEMENT-002 |
| AC-AGREEMENT-006 | Scope sumber direvisi atau tidak boleh dibaca | actor meminta salin ke draf | Versi asal diperiksa; perubahan memerlukan tinjauan atau gap aman, tanpa salinan privat dari snapshot | BR-AGREEMENT-003 |


<a name="alur-feat-agreement-002"></a>

## FEAT-AGREEMENT-002 — Paket, hasil, penanggung jawab dan kriteria penerimaan

Untuk setiap paket, tulis hasil yang harus diserahkan, pelaksana, pemeriksa dan kriteria lulus. Gunakan kriteria ini kembali saat hasil diajukan untuk diterima.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyusun mendefinisikan paket"] --> B["Pasangkan hasil, pelaksana dan kriteria"]
  B --> C{"Keluaran dan pemeriksa sudah jelas?"}
  C -->|Ya| D["Ajukan paket untuk ditinjau"]
  C -->|Tidak| E["Kembalikan rincian yang masih kurang"]
```


Tujuan: Membuat setiap hasil dapat dipertanggungjawabkan dan diperiksa menurut kriteria yang benar.
Sumber: BP-06 §6.2; BP-08/09/11/13; BR-AGREEMENT-003, BR-AGREEMENT-004, BR-AGREEMENT-005, BR-AGREEMENT-007; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 001; Capability/Join; Acceptance/Workspace planned; DEC-021/014.
Aktor/akses/prasyarat: Penyusun scope bermandat; pihak pelaksana meninjau komitmennya, pemberi penerimaan dipilih melalui otoritas sah. Hak edit atau persetujuan ketentuan tidak memberi hak memutus hasil. Untuk pemberi individu, catat penetapan peran penerimaan pada pihak dan unit hasil yang tepat. Pemeriksaan hak efektif saat putusan tetap dilakukan oleh Acceptance. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Detail paket → tambah hasil → isi include/exclude → pilih satu penanggung jawab utama, pelaksana dan pemberi penerimaan → rumuskan criteria/metode/bukti/rework → tinjau kelengkapan. Pratinjau terpisah per paket.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| package_id, outcome_id, baseline_revision | Wajib per hasil | ID stabil; scope/hasil mengacu satu basis versi, bukan judul bebas sebagai identitas | Pihak scope berizin |
| primary_party, executor_refs, acceptor_authority_ref | Satu primary dan penerima sah wajib pada lingkup efektif | Pelaksana boleh banyak; dua primary pada hasil sama ditolak; actor penerima sesuai mandat | Reviewer dan pelaksana relevan |
| criteria_version, criteria_items, method, evidence_refs | Wajib sebelum basis kerja efektif | Kriteria hasil eksplisit, metode/bukti/rujukan sumber sesuai izin; bukan salin kualifikasi kandidat | Pemeriksa/pelaksana berhak |
| rework_path, response_basis, capacity_ref | Sesuai relevansi/minimum; gap draf diperbolehkan | Batas respons hanya yang disepakati; kapasitas terikat unit/periode/pool versi | Scope pihak terkait |

Alur normal/input-output: Simpan paket/hasil, validasi owner/penerima/criteria dan tampilkan gap. Saat baseline efektif, terbitkan rujukan read-only basis hasil untuk Workspace/Acceptance, bukan hasil pemeriksaan.
Alur alternatif: Banyak pelaksana/konsultan boleh tetapi primary tetap satu. Satu pihak boleh merangkap fungsi hanya jika policy konflik mengizinkan; gap policy menahan keputusan terkait.
Alur gagal/pemulihan: Hasil tanpa penerima/criteria tidak lulus gate; kriteria seleksi tidak dianggap cukup. Bukti privat tak berizin tidak dibuka untuk reviewer; kebutuhan informasi ditindaklanjuti pemilik. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: draft outcome → complete-for-review → bound-to-effective-baseline setelah004; status pemeriksaan hasil tetap dimiliki Acceptance.
Efek/notifikasi/audit/integrasi: Audit perubahan owner/criteria dan asal kapasitas. Notifikasi review ke pihak relevan; perubahan setelah effective harus lewat007. Tidak auto-accept hasil dari checklist lengkap. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Minimum criteria, konflik/self-approval, penerima sah dan aturan rework/response perlu DEC-006/021/023.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-007 | Paket B punya satu primary, penerima sah dan criteria hasil versi v1 | paket ditinjau | Scope/include-exclude, owner dan metode/bukti/rework terikat v1 dan dapat dirujuk pemeriksa | BR-AGREEMENT-003, BR-AGREEMENT-004, BR-AGREEMENT-005 |
| AC-AGREEMENT-008 | Hasil memiliki dua primary atau tidak ada pemberi penerimaan | pengajuan basis efektif diminta | Gate ditahan dengan gap spesifik; banyak pelaksana tidak dijadikan dua primary | BR-AGREEMENT-004, BR-AGREEMENT-005 |
| AC-AGREEMENT-009 | Hanya kriteria seleksi sertifikasi kandidat tersedia | penyusun meminta hasil siap diperiksa | Sistem meminta kriteria hasil/metode/bukti yang disepakati dan tidak auto-lulus | BR-AGREEMENT-005 |
| AC-AGREEMENT-010 | D terpilih dengan klaim available tanpa konfirmasi unit/periode/pool | komitmen paket ditinjau | Rujukan kapasitas menunjukkan gap, tidak membuat reservasi global | BR-AGREEMENT-007 |
| AC-AGREEMENT-011 | Hasil pernah dinilai menurut v1 dan editor mengubah criteria ke v2 | perubahan disimpan | Usul tertaut dibuat melalui007; hasil historis tetap v1 sampai keputusan dampak sah | BR-AGREEMENT-003, BR-AGREEMENT-005 |
| AC-AGREEMENT-012 | Policy melarang self-approval atau belum menentukan pengecualian | primary memilih dirinya sebagai pemberi penerimaan | Konflik atau POLICY_REQUIRED ditampilkan dan gate terkait ditahan | BR-AGREEMENT-004, BR-AGREEMENT-005 |


<a name="alur-feat-agreement-003"></a>

## FEAT-AGREEMENT-003 — Jadwal, input, dependensi dan dasar kapasitas

Jika pekerjaan B memerlukan masukan dari A, sebutkan masukan, jadwal dan dasar perkiraan kapasitas. Dengan itu, keterlambatan dapat ditelusuri ke dependensi yang tepat.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menyusun jadwal"] --> B["Hubungkan pemasok input, waktu dan kapasitas"]
  B --> C{"Dasar jadwal dapat diperiksa?"}
  C -->|Ya| D["Catat acuan dan dependensi"]
  C -->|Tidak| E["Tandai asumsi kapasitas atau input tertunda"]
```


Tujuan: Menunjukkan dasar jadwal/kapasitas dan pihak terdampak tanpa komitmen otomatis.
Sumber: BP-06 §6.4; BP-09/11/13; BR-AGREEMENT-006, BR-AGREEMENT-007; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 002; Capability; Orchestration/Workspace planned; DEC-014/021/023.
Aktor/akses/prasyarat: Penyusun jadwal bermandat pada paket; konfirmasi kapasitas oleh pihak sumber berwenang. Pembaca hanya melihat dependensi/input yang boleh dibagi. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Paket → milestone/input → hubungkan hasil pendahulu/penerus → pilih owner input → isi waktu/zona dan sumber kapasitas → minta konfirmasi → tinjau dampak/gap.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| milestone_ref, planned_time, timezone, time_source | Sesuai minimum; waktu belum pasti boleh gap draf | Zona/sumber wajib jika waktu diisi, tanggal valid dan asumsi dibedakan komitmen | Pihak jadwal relevan |
| predecessor, successor, input_ref, input_owner | Wajib untuk dependensi yang dinyatakan | Referensi hasil/paket valid; self-reference ditolak; dependensi siklik/ambigu perlu rekonsiliasi | Ringkasan berizin lintas pihak |
| capacity_source_revision, unit, period, pool_ref | Wajib bila kapasitas menjadi dasar komitmen | Sumber berizin dan basis cocok; pool bersama bukan supply ganda, tanpa konversi rekaan | Pihak sumber/reviewer terkait |
| confirmation_ref, response_bound, followup_owner | Konfirmasi sesuai gate; batas respons hanya bila disepakati | Bukti actor/party/versi; unknown eksplisit, tanpa SLA default | Scope pihak terdampak |

Alur normal/input-output: Simpan rencana bersumber, periksa referensi dan tampilkan input/gap/owner. Konfirmasi pihak mengacu basis versi; jadwal menjadi komitmen hanya melalui004 atau007.
Alur alternatif: Input belum pasti boleh dicatat asumsi dengan owner; unit berbeda ditampilkan berdampingan tanpa agregasi setara. Jadwal pihak lain menerima usul perubahan, bukan pergeseran otomatis.
Alur gagal/pemulihan: Referensi sumber hilang/tak berizin menahan gate terkait. Siklus dependensi atau konflik pool ditandai dan harus ditinjau; sistem tidak menyatakan sumber pasti tersedia. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: unconfirmed → confirmed-for-version atau needs-action; proposed schedule berbeda jadwal efektif.
Efek/notifikasi/audit/integrasi: Output dependensi sederhana ke Workspace/Orchestration konseptual, status penerapan terpisah. Audit basis/konfirmasi; notifikasi tindak lanjut berizin, tidak mengaktifkan otomasi SLA. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Unit/pool/freshness/konversi dan batas respons belum disahkan DEC-014/021; otomasi lanjutan BP-17.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-013 | C memerlukan hasil teknologi B sebelum implementasi | dependensi dan input owner disimpan | Hubungan B→C, sumber waktu/zona dan pemilik tindak lanjut tercatat | BR-AGREEMENT-006 |
| AC-AGREEMENT-014 | Teknologi B terlambat dan C punya jadwal efektif | pengusul meminta penyesuaian | Dampak pada C terlihat; tenggat C tetap sampai perubahan disetujui | BR-AGREEMENT-006 |
| AC-AGREEMENT-015 | Dua paket memakai kapasitas dari pool sama dengan unit/periode berbeda | review kapasitas dilakukan | Sumber/pool dan ketidakbandingan terlihat tanpa penjumlahan/reservasi palsu | BR-AGREEMENT-007 |
| AC-AGREEMENT-016 | Tanggal diisi tanpa zona/sumber atau dependency mengacu dirinya | rencana diajukan | Validasi spesifik menolak pengajuan terkait dan menyimpan gap draf yang sah | BR-AGREEMENT-006 |
| AC-AGREEMENT-017 | Kapasitas atau input belum dikonfirmasi dan batas respons tidak disepakati | readiness dihitung | Unknown/gap serta owner tampil; tidak dibuat SLA/tenggat atau kapasitas nol | BR-AGREEMENT-006, BR-AGREEMENT-007 |
| AC-AGREEMENT-018 | Konfirmasi kapasitas v1 ada tetapi sumber berubah menjadi v2 | basis komitmen ditinjau ulang | Konfirmasi lama tetap historis dan versi baru memerlukan pemeriksaan relevan sebelum dipakai | BR-AGREEMENT-007 |


<a name="alur-feat-agreement-004"></a>

## FEAT-AGREEMENT-004 — Baseline, review, persetujuan, efektivitas dan readiness

Simpan versi acuan yang ditinjau tiap pihak. Bila seluruh pihak menyetujui hari ini tetapi versi baru berlaku besok, gunakan waktu efektif untuk menentukan aturan pekerjaan hari ini.

**Alur fitur**

```mermaid
flowchart TD
  A["Wakil meninjau versi kesepakatan"] --> B["Kumpulkan putusan dan periksa waktu berlaku"]
  B --> C{"Syarat serta waktu efektif terpenuhi?"}
  C -->|Ya| D["Berlakukan versi pada lingkupnya"]
  C -->|Tidak| E["Tunggu syarat atau waktu efektif"]
```


Tujuan: Mencatat persetujuan versi tertentu dan kapan basis berlaku, lalu menilai kesiapan tanpa gate melingkar.
Sumber: BP-06 §6.2; BP-08/09/12/13; BR-AGREEMENT-008, BR-AGREEMENT-009, BR-AGREEMENT-010, BR-AGREEMENT-011, BR-AGREEMENT-012; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 001–003/005/006; Identity/Join; DEC-019/021/023.
Aktor/akses/prasyarat: Pengusul bermandat mengajukan; reviewer memberi saran, approver hanya keputusan party/scope yang sah. Pemilik readiness memeriksa sumber; hak baca tidak memberi approve. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Baseline → checklist sumber/minimum → pilih required decisions/party → ajukan versi → reviewer buka konten berizin → approve/reject/klarifikasi → pantau keputusan → lihat approved/effective/readiness dan gap terpisah.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| baseline_id, revision, content_ref, source_documents | Wajib untuk pengajuan | Versi/identitas konten dan lampiran sumber/izin dipatok; dokumen terbaru tidak otomatis prioritas | Reviewer hanya scope konten berhak |
| minimum_policy_ref, precedence_ref, required_decisions | Wajib sesuai scope | Policy/kuorum/required parties eksplisit; daftar undangan bukan otomatis kuorum | Pihak keputusan relevan |
| decision_actor_party, mandate_ref, decision, reason, recorded_at | Wajib bukti keputusan; waktu sistem | Approve/reject atas versi/isi/scope tepat; actor bukan koordinator yang mewakili semua | Riwayat keputusan sesuai izin |
| effective_at, conditions, readiness_sources | Wajib basis efektivitas; gap bila belum ada | Waktu sistem/zona, kondisi bersumber; Join/owner/criteria/access terpisah | Ringkasan kesiapan berizin |

Alur normal/input-output: Pengajuan lolos minimum dan konflik sumber; keputusan wajib dikumpulkan atas versi sama. Lengkap menjadi approved; hanya saat waktu/kondisi sah menjadi effective per scope. Readiness menggabungkan baseline efektif dan gate Join/owner/criteria; grant diperiksa mandiri.
Alur alternatif: Approved menunggu waktu efektif tetap pending-effective. Baseline boleh efektif dahulu ketika peserta Join belum active; kolaborasi tetap preparation. Keputusan sah masa lalu tidak ditulis ulang karena wakil kemudian keluar.
Alur gagal/pemulihan: Minimum/hierarki/kuorum belum dipilih → POLICY_REQUIRED. Sumber hak/Join tidak tersedia → status terkait unknown dan tahan aksi bergantung. Konten berubah memerlukan review versi baru; diam/delivery bukan approve. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: draft → in-review → needs-revision atau approved → pending-effective/effective. Readiness preparation/ready/unknown dan access-readiness terpisah; tidak otomatis mengklaim proyek berjalan.
Efek/notifikasi/audit/integrasi: Audit bukti keputusan dan source revision konsisten. Terbitkan rujukan efektif/gap ke Join/Workspace; ack proyeksi bukan approval baru. Notifikasi review/keputusan minimum, kegagalan pesan tidak menghapus keputusan sah. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Minimum, unit master/paket, bukti, hierarki, kuorum/self-approval, kondisi efektif DEC-021; active mapping DEC-019.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-019 | Policy minimum/hierarki dokumen belum ada atau lampiran bertentangan | pengajuan pengesahan diminta | Draf dan gap dipertahankan tetapi gate terkait ditahan untuk pemilik keputusan | BR-AGREEMENT-008, BR-AGREEMENT-009 |
| AC-AGREEMENT-020 | B approve v1 sementara C wajib memutus masih diam dan pesan terkirim | review diperiksa | Hanya keputusan B berwenang dihitung, versi belum approved lengkap dan diam bukan setuju | BR-AGREEMENT-009, BR-AGREEMENT-010 |
| AC-AGREEMENT-021 | Semua keputusan sah lengkap, waktu efektif T mendatang dan kondisi terpenuhi | waktu t<T lalu t=T menurut fixture diperiksa | Status pertama pending-effective; saat T hanya scope yang lolos gate menjadi effective dengan jejak waktu | BR-AGREEMENT-010, BR-AGREEMENT-011 |
| AC-AGREEMENT-022 | Baseline minimum effective tetapi D wajib belum menerima peran Join | readiness kolaborasi dihitung | Baseline tetap effective, kolaborasi preparation dengan gap D; efektivitas baseline tidak menunggu Join active | BR-AGREEMENT-008, BR-AGREEMENT-012 |
| AC-AGREEMENT-023 | Konten v1 yang diapprove diganti atau sumber otoritas keputusan baru tak terbukti | approve/efektivitas baru diminta | Tidak mewarisi persetujuan ke konten baru; tahan keputusan baru dan pertahankan bukti historis sah | BR-AGREEMENT-010, BR-AGREEMENT-011 |
| AC-AGREEMENT-024 | Gate baseline/Join/owner/criteria lengkap tetapi grant proyek belum siap | pihak membuka kesiapan dan mencoba aksi Workspace | Kesiapan akses pending ditampilkan terpisah dan aksi tanpa grant ditolak | BR-AGREEMENT-012 |


<a name="alur-feat-agreement-005"></a>

## FEAT-AGREEMENT-005 — Ketentuan kompensasi dan revenue share, batas pembayaran

Jika para pihak memakai bagi hasil, catat dasar hitung, biaya pengurang dan jadwal yang disepakati. Bukti pelaksanaan pembayaran dicatat secara terpisah.

**Alur fitur**

```mermaid
flowchart TD
  A["Para pihak mengusulkan kompensasi"] --> B["Periksa dasar hitung, periode dan otoritas"]
  B --> C{"Ketentuan disepakati pada versi ini?"}
  C -->|Ya| D["Catat komitmen untuk paket terkait"]
  C -->|Tidak| E["Tandai komponen yang belum disepakati"]
```


Tujuan: Mencatat ketentuan komersial proyek dengan sumber jelas tanpa menyamakan pencatatan dan perpindahan dana.
Sumber: BP-09/13/14/17; BR-AGREEMENT-013, BR-AGREEMENT-014, BR-AGREEMENT-015; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 001/004/007; Commercial dan sumber keuangan planned; DEC-004/010/022.
Aktor/akses/prasyarat: Penyusun/reviewer komersial serta wakil pembayar/penerima sesuai mandat biaya dan visibilitas paket; bukan seluruh peserta atau admin. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Terms paket → model hasil/waktu/paket/revenue share → isi pihak/basis/pemicu/jadwal → tautkan sumber → validasi kelengkapan → ajukan review. Panel menampilkan terms, sumber status keuangan dan gap secara terpisah; tanpa aksi transfer P1.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| payer_party, payee_party, compensation_model | Wajib untuk terms relevan | Party/scope jelas dan model dari ketentuan yang benar diberikan | Pembayar/penerima/reviewer berhak |
| amount_or_formula, unit, currency, period, source_revision | Sesuai model; gap bukan nol | Nilai nyata sumber sah; basis dapat direkonsiliasi, tanpa kurs/pajak/biaya default | Terms komersial per paket |
| revenue_base, deductions, allocations, reporting_owner_period_source | Wajib jika revenue share dipilih | Omzet/laba/biaya/bagian/periode/sumber eksplisit; konsistensi alokasi mengikuti model disahkan, tanpa persen rekaan | Pihak revenue share relevan |
| payment_trigger, schedule, financial_status_ref | Pemicu/jadwal sesuai minimum; status rujukan opsional bila belum ada sumber | Sumber keuangan/waktu/cutoff jelas; unknown bukan unpaid/paid final tanpa bukti | Pemirsa keuangan berizin |

Alur normal/input-output: Simpan terms draf bersumber, tampilkan ketidaklengkapan per model, ajukan persetujuan004. Sesudah approved/effective catatan menjadi acuan komersial scope, status keuangan tetap rujukan sumber terpisah.
Alur alternatif: Harga indikatif dari Opportunity hanya rujukan yang perlu penegasan final. Bila model/basis belum diputus, simpan gap dan minta pemilik; biaya platform ditampilkan terpisah melalui Commercial mendatang.
Alur gagal/pemulihan: Revenue share tanpa dasar/deduction/reportowner/schedule menahan pengesahan terkait. Nilai beda unit/mata uang tidak dikonversi otomatis. Sumber status tidak tersedia menghasilkan unknown. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: draft terms → reviewed/approved/effective melalui004; financial status tidak berubah akibat approved/closed/receipt.
Efek/notifikasi/audit/integrasi: Audit perubahan pihak/basis dan keputusan, notifikasi hanya pihak terms berizin. Tidak membuat bank transfer, escrow, split funds, invoice platform atau fee baru. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Field minimum/model P1, sumber status, pajak/biaya/potongan/rumus, masalah/koreksi perlu DEC-022; pembayaran kompleks lanjutan.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-025 | Pihak sah memberikan model paket, pembayar/penerima, nilai/unit/mata uang dan pemicu/jadwal | terms disimpan dan direview | Basis serta sumber versi tertaut dan dapat ditinjau pihak berhak tanpa fee platform tersirat | BR-AGREEMENT-013 |
| AC-AGREEMENT-026 | Harga indikatif kosong atau beda mata uang/unit dari terms | pengajuan final diminta | Tidak diisi nol/gratis atau diwariskan sebagai final; gap menghalangi pengesahan bergantung | BR-AGREEMENT-013, BR-AGREEMENT-015 |
| AC-AGREEMENT-027 | Revenue share mempunyai definisi dasar, potongan, bagian, sumber/pemilik/periode laporan serta jadwal | kelengkapan diperiksa | Rumus/basis tersimpan untuk review tanpa eksekusi pembagian dana | BR-AGREEMENT-014 |
| AC-AGREEMENT-028 | Revenue share tidak menyebut dasar pendapatan atau periode pelaporan | approve terms diminta | Gate ditahan dengan field/owner gap dan tanpa persentase/pajak rekaan | BR-AGREEMENT-014, BR-AGREEMENT-013 |
| AC-AGREEMENT-029 | Terms effective dan receipt handoff diterima tetapi belum ada sumber settlement | status diperiksa | Pembayaran tetap unknown/pending menurut sumber, tidak auto-lunas/transfer | BR-AGREEMENT-015 |
| AC-AGREEMENT-030 | Terms B privat dan actor hanya peserta paket C atau pembeli langganan platform | actor membuka terms B | Akses ditolak tanpa angka bocor; entitlement platform tidak memberi hak keuangan B | BR-AGREEMENT-013, BR-AGREEMENT-015 |


### Pencatatan kewajiban paket dan bukti eksternal

**Usulan untuk opsi A.** Merinci irisan FEAT-AGREEMENT-005 sesuai BP-09/12/13/17 dan BR-AGREEMENT-013/015/017/022/023/024. Berlaku pada satu paket harga tetap, satu mata uang, dan satu termin setelah penerimaan penuh. Agreement menyediakan ketentuan efektif. Acceptance menyediakan putusan untuk seluruh unit wajib. Sumber dana eksternal dan pemberi konfirmasi yang ditunjuk menyediakan bukti. DEC-003/007/022/027/029 masih menentukan pemilik catatan, hak, sumber yang diterima dan cara koreksi.

| Layar dan aksi | Siapa yang dapat melakukannya | Validasi dan hasil |
|---|---|---|
| Ringkasan paket → Lihat kewajiban | Pemirsa keuangan yang berhak pada paket dan tujuan terkait | Tampilkan nilai efektif, pemicu, jatuh tempo, jumlah terkonfirmasi dan sisa jika tersedia. Jika sumber hasil atau dana belum dapat dipastikan, beri alasan dan waktu terakhir informasi dapat diperiksa. |
| Kewajiban → Laporkan bukti eksternal | Pembayar atau wakil yang diberi mandat untuk tindakan dan paket terkait | Cantumkan sumber, referensi, tanggal, mata uang dan jumlah yang dilaporkan. Simpan sebagai laporan menunggu pemeriksaan, dengan rujukan kewajiban. |
| Kewajiban → Periksa dan konfirmasi | Penerima dana atau wakil yang ditunjuk untuk memeriksa sumber berizin | Cocokkan pembayar, penerima, mata uang, referensi transaksi pada sumber dan jumlah yang diterapkan ke kewajiban. Tahan konfirmasi jika ada ketidakcocokan, bukti telah dipakai untuk kewajiban lain, atau sumber belum pasti. Dasar otoritas diperiksa ulang saat menyimpan. |
| Riwayat → Ajukan koreksi atau catat pengecualian | Pihak yang memiliki kewenangan sesuai ketentuan yang berlaku | Simpan rujukan kejadian awal, alasan, versi dan pemilik tindak lanjut. Permintaan koreksi menunggu penetapan. Koreksi sah mempertahankan catatan sebelumnya. |

**Data minimum.** Kewajiban merujuk ID kolaborasi, paket, termin logis, revisi Agreement, hasil wajib dan putusan efektif, pembayar, penerima, jumlah, mata uang, dasar jatuh tempo dan waktu pencatatan. Bukti merujuk ID kewajiban, sumber dan ID transaksi pada lingkup sumber yang relevan, jumlah, mata uang dan waktu transaksi. Konfirmasi mencatat aktor, pihak yang diwakili, dasar otoritas, hasil pencocokan, bagian yang diakui, versi dan waktu. Rujukan atau metadata privat hanya untuk pemirsa berhak. Simpan bukti minimum yang diizinkan.

**Alur normal.** Buat satu rekaman kewajiban logis saat penerimaan seluruh hasil wajib terkonfirmasi pada basis yang berlaku. Jatuh tempo mengikuti Agreement. Pembayar melaporkan bukti eksternal dan pemeriksa mencatat hasil yang dapat dibuktikan. Jumlah terkonfirmasi yang masih berlaku menentukan sisa. Bukti parsial mengurangi sisa, dan pengakuan penuh mengubah status kewajiban menjadi lunas. Klik ulang, perubahan versi hasil dan pembacaan ulang putusan menggunakan identitas kewajiban yang sama.

**Alternatif dan pemulihan.** Saat sumber hasil belum pasti, tahan pembentukan kewajiban dan tampilkan kebutuhan rekonsiliasi. Simpan bukti yang belum cocok sebagai perlu diperiksa. Jika penyimpanan konfirmasi belum pasti, periksa ID aksi dan versi sumber sebelum efek diulang. Koreksi penerimaan setelah kewajiban muncul atau transaksi ditarik kembali memicu tinjauan dampak. Pertahankan histori, pisahkan fakta dana dari status hasil, dan minta putusan pihak berwenang atas akibat bisnis. Jika sumber baru melaporkan pembalikan dana tetapi hasil pemeriksaan belum pasti, beri tanda perlu rekonsiliasi pada status keuangan. Jika pembalikan dikonfirmasi, gunakan revisi yang berlaku untuk menilai ulang jumlah terkonfirmasi dan sisa. Simpan status pembayaran sebelumnya dalam histori. Siklus penerimaan berikutnya pada termin yang sama tidak menggandakan kewajiban.

**Status, notifikasi, dan audit.** Tampilkan kesiapan kewajiban, kepastian bukti dan status pelunasan sebagai dimensi terpisah. Catat ID aksi, sumber dan revisi, aktor, dasar hak, nilai atau status sebelum dan sesudah, alasan serta waktu. Notifikasi minimum merujuk paket untuk pihak yang berhak dan diperiksa ulang sebelum dikirim. Penerimaan, konfirmasi dana dan pengiriman notifikasi memiliki jejak terpisah. Pembayaran berjalan melalui sumber eksternal. Tagihan layanan platform mengikuti sumber Commercial. FEAT-COMMERCIAL-008 menjelaskan batas pelaksanaan dana proyek.

| Given | When | Then | Rujukan |
|---|---|---|---|
| Satu unit wajib masih menunggu pemeriksaan. Setelah itu putusan sah menyelesaikan seluruh unit wajib. | Status paket dibaca dan putusan akhir diterima ulang setelah koneksi pulih. | Sebelum putusan lengkap, tidak muncul kewajiban dari pemicu ini. Sesudahnya hanya satu kewajiban untuk termin tersebut, dengan basis dan waktu yang dapat ditelusuri. | AC-AGREEMENT-025/029/062, AC-ACCEPTANCE-019/023/062. |
| Bukti transaksi yang sama sudah diakui untuk kewajiban paket. | Pengguna mengirim ulang dengan ID aksi berbeda atau mencantumkannya untuk kewajiban lain. | Rekaman sebelumnya dapat ditemukan oleh pihak berhak. Pengiriman ulang tidak menambah saldo. Penggunaan lintas kewajiban ditahan untuk diperiksa tanpa membocorkan rincian pihak lain. | AC-AGREEMENT-029/030/062, DEL-16. |
| Bukti hanya meliputi sebagian nilai, kemudian bukti lain yang sah meliputi sisa. | Pemeriksa berwenang merekam kedua konfirmasi pada sumber yang benar. | Jumlah parsial, sisa dan kemudian lunas dapat ditelusuri ke bukti yang diakui. Status hasil mengikuti putusan Acceptance. | AC-AGREEMENT-029/049/053, AC-ACCEPTANCE-019, DEL-06. |
| Putusan penerimaan dikoreksi ketika kewajiban dan bukti terkonfirmasi sudah ada. | Petugas berwenang membuka tinjauan dampak. | Tampilkan status hasil yang berlaku, putusan asal, kewajiban, bukti serta tindak lanjut. Koreksi tidak menghapus bukti, menerbitkan kewajiban kedua atau memindahkan dana. | AC-ACCEPTANCE-043/044/045, AC-AGREEMENT-037/039/049, AC-COMMERCIAL-047, DEL-05. |

Baris di atas adalah usulan skenario turunan yang memakai AC sumber. Eksekusi, paket pilot nyata, izin bukti dan hasil uji menunggu tahapnya.

<a name="alur-feat-agreement-006"></a>

## FEAT-AGREEMENT-006 — Penggunaan/kepemilikan hasil dan izin data

Tuliskan siapa boleh memakai hasil dan untuk tujuan apa. Misalnya, sebelum memakai cuplikan hasil sebagai portofolio, periksa hak publikasi di luar proyek.

**Alur fitur**

```mermaid
flowchart TD
  A["Pihak mengusulkan penggunaan hasil"] --> B["Periksa pemilik hak, tujuan dan pemirsa"]
  B --> C{"Ada hak untuk penggunaan yang diminta?"}
  C -->|Ya| D["Catat lingkup penggunaan yang diizinkan"]
  C -->|Tidak| E["Tahan penggunaan sampai ada dasar hak"]
```


Tujuan: Mengikat penggunaan hasil/data pada sumber ketentuan, tujuan dan pemirsa yang benar.
Sumber: BP-07/09/10/12; BR-AGREEMENT-016, BR-AGREEMENT-023; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 004; Identity/Capability izin bukti; Trust/access-data planned; DEC-007/010/015/022.
Aktor/akses/prasyarat: Pemilik informasi/wakil yang berwenang mengusulkan izin; reviewer hanya scope ditugaskan. Pihak paid/active/pemegang grant tidak otomatis pemilik atau penerbit portofolio. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Terms hasil/data → pilih resource/versi → rujuk ketentuan penggunaan/kepemilikan → cantumkan pemberi izin/tujuan/pemirsa → review izin pihak ketiga/gap → pratinjau pembagian yang sah.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| resource_refs, content_revision, agreement_scope | Wajib untuk ketentuan yang dirujuk | Resource dan versi eksplisit, bukan semua data proyek | Pemilik/reviewer berhak |
| ownership_or_use_source, source_version, priority_ref | Wajib bila klaim ketentuan dicatat | Sumber sah dirujuk; konflik diproses, tidak menyimpulkan legalitas | Scope pihak relevan |
| permission_party, purpose, audience, allowed_actions | Wajib sebelum penggunaan baru | Pemberi izin punya otoritas; read/export/publish dipisah dan cocok tujuan | Hanya pemirsa tujuan diizinkan |
| third_party_review, confidentiality, retention_policy_ref, permission_state | Sesuai relevansi; belum diputus sebagai gap | Tidak mengarang hak klien/retensi; revoke efektif dipakai saat aksi baru | Metadata minimum aman |

Alur normal/input-output: Catat sumber terms, siapa berwenang memberi izin dan batas penggunaan. Permintaan publikasi/ekspor memeriksa izin resource/tujuan/versi saat proses dan serah, serta konflik pihak ketiga sebelum gate.
Alur alternatif: Terms dapat merujuk dokumen eksternal; aplikasi menyimpan asal/versi dan gap prioritas. Penarikan izin menghentikan penggunaan baru sesuai sumber, histori lawful dipertahankan sesuai policy retensi berizin.
Alur gagal/pemulihan: Sumber izin tidak ada/otoritas tidak terbukti → tahan penggunaan; grant proyek tidak dipakai sebagai izin publikasi. Konflik ownership tidak diputus sistem. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: unreviewed/gap → reviewed-for-purpose sesuai sumber; proposed permission berbeda izin efektif; hak terminal tidak hidup karena restore kolaborasi.
Efek/notifikasi/audit/integrasi: Audit tujuan/resource/pemberi izin/versi dan hasil akses; notifikasi aman pada perubahan yang relevan. Terms tidak otomatis menyalin data ke graph/Trust atau mengganti grant Identity. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Pemilik izin pihak ketiga, kerahasiaan/retensi/hak historis, prioritas sumber DEC-007/015/022; tanpa klaim validitas hukum.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-031 | Sumber sah mengizinkan bukti B untuk pemirsa tertentu pada tujuan pemeriksaan | izin dan rujukan versi dicatat | Penggunaan hanya sesuai tujuan/pemirsa/resource tersebut, tanpa publikasi otomatis | BR-AGREEMENT-016 |
| AC-AGREEMENT-032 | Hasil paid dan actor pernah punya grant proyek tetapi data klien privat | portofolio publik diminta | Paid/grant tidak menjadi izin; permintaan ditahan sampai otoritas/izin publikasi sah | BR-AGREEMENT-016, BR-AGREEMENT-023 |
| AC-AGREEMENT-033 | Dokumen eksternal dan catatan aplikasi berbeda ketentuan kepemilikan | review dilakukan | Konflik sumber/versi tampil kepada pihak berhak dan gate bergantung ditahan, tanpa putusan hukum otomatis | BR-AGREEMENT-016 |
| AC-AGREEMENT-034 | Ekspor dibuat ketika hak sah lalu izin dicabut sebelum serah | file hendak diserahkan | Hak/tujuan diperiksa ulang dan serah ditolak tanpa snapshot privat | BR-AGREEMENT-023 |
| AC-AGREEMENT-035 | Terms B hanya berlaku untuk penggunaan internal paket B | peserta C mencoba memakai bukti untuk graph/rekomendasi | Penggunaan lintas tujuan/pemirsa ditolak dan data privat tidak menjadi sinyal tersembunyi | BR-AGREEMENT-016, BR-AGREEMENT-023 |
| AC-AGREEMENT-036 | Izin pihak ketiga/retensi belum ditetapkan | reviewer meminta status rights-clear atau hapus semua histori | Gap dipertahankan; tidak menyatakan hak bersih atau purge histori tanpa policy sah | BR-AGREEMENT-016 |


<a name="alur-feat-agreement-007"></a>

## FEAT-AGREEMENT-007 — Usul perubahan, dampak, persetujuan dan versi efektif

Untuk mengubah kriteria setelah pekerjaan dimulai, ajukan revisi dan identifikasi paket serta pihak terdampak. Pertahankan versi lama agar kiriman terdahulu dapat ditinjau pada dasar yang benar.

**Alur fitur**

```mermaid
flowchart TD
  A["Pihak mengajukan revisi"] --> B["Bandingkan lingkup dan petakan dampak"]
  B --> C{"Pihak wajib menyetujui revisi?"}
  C -->|Ya| D["Jadwalkan atau berlakukan versi baru"]
  C -->|Tidak| E["Pertahankan revisi sebagai usulan"]
```


Tujuan: Menjaga perubahan dapat ditinjau dan berlaku hanya pada scope/waktu yang disetujui.
Sumber: BP-08/09/11/12; BR-AGREEMENT-017, BR-AGREEMENT-018, BR-AGREEMENT-019, BR-AGREEMENT-024; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 002–006; Join; Workspace/Acceptance/Orchestration planned; DEC-018/020/023.
Aktor/akses/prasyarat: Pengusul perubahan sesuai mandat; approver pihak terdampak dan otoritas biaya/hasil menurut policy. Pembaca tidak boleh override versi. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Baseline efektif → usulkan perubahan dari base revision → lihat diff → isi alasan dan dampak hasil/jadwal/kapasitas/pihak/akses/komersial → tetapkan keputusan wajib → review → approve/reject → tetapkan efektivitas → pantau penerapan.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| change_id, base_revision, proposed_revision, scoped_diff | Wajib sistem/isi usul | Base harus cocok sumber; diff menyebut scope/field berubah, bukan menimpa baseline | Reviewer scope berizin |
| reason, impact_items, affected_parties, followup_owners | Wajib sesuai dampak | Semua dimensi ditinjau termasuk unknown; paket bersama dan pihak terdampak dinyatakan | Pihak terkait sesuai izin |
| change_policy_ref, required_decisions, decision_refs | Wajib untuk pengesahan | Material/minor/kuorum eksplisit; keputusan versi lama tidak diwariskan | Pihak keputusan relevan |
| effective_time_conditions, superseded_scopes, application_refs | Wajib saat efektif; proyeksi boleh pending | Versi/scope satu basis efektif yang jelas; sumber tugas/hasil historis tetap | Pemirsa pelaksanaan berhak |

Alur normal/input-output: Simpan usul terpisah, review diff/impact dan peroleh keputusan wajib. Periksa ulang source revision/hak/waktu/kondisi saat effective, ganti hanya scope disetujui dan kirim rujukan penerapan dengan gap.
Alur alternatif: Sebagian paket berubah; scope lain tetap basis lama. Usul rejected/withdrawn tidak mengangkat restriction independen. Perubahan kriteria atas hasil berjalan/historis perlu keputusan dampak eksplisit.
Alur gagal/pemulihan: Concurrent change/base stale → VERSION_CONFLICT dan rekonsiliasi diff, bukan last-write-wins. Timeout periksa logical action/source sebelum retry; callback usang tidak overwrite revisi efektif baru. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: proposed → in-review → rejected/needs-revision/approved → pending-effective/effective. Baseline lama tetap sah pada scope belum diganti; application pending terpisah.
Efek/notifikasi/audit/integrasi: Audit diff/decision/otoritas/effective-recorded time konsisten; notifikasi pihak terdampak berizin. Workspace projection yang belum siap tidak dilaporkan selesai atau dipakai mengesahkan tindakan basis usang. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Material/minor/affected parties/kuorum/penarikan approval/backdate/scope bersama DEC-023. Tidak menentukan hak perubahan sepihak.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-037 | v1 efektif dan A mengusulkan biaya/jadwal v2 berdampak C | usul disimpan | Diff/impact/owner/pihak C tercatat; v1 tetap basis dan v2 belum berlaku | BR-AGREEMENT-017, BR-AGREEMENT-018 |
| AC-AGREEMENT-038 | Keputusan wajib C untuk v2 ditolak atau belum ada policy kuorum | penerapan v2 diminta | Gate ditahan; tidak mewarisi approval v1 atau membatalkan restriction independen | BR-AGREEMENT-018 |
| AC-AGREEMENT-039 | v2 sah hanya mengubah paket B dan hasil C sudah dinilai menurut v1 | v2 menjadi efektif | Hanya scope B diganti, C dan histori criteria/keputusan tetap v1 kecuali keputusan dampak sah | BR-AGREEMENT-019 |
| AC-AGREEMENT-040 | Dua perubahan berbasis v1 dan yang pertama sudah v2 efektif | commit perubahan kedua dilakukan | Konflik ditampilkan dan tidak overwrite v2; pengusul meninjau basis baru berizin | BR-AGREEMENT-024, BR-AGREEMENT-019 |
| AC-AGREEMENT-041 | Simpan keputusan timeout lalu retry ID aksi/payload sama | sumber direkonsiliasi | Satu keputusan/audit sah dikembalikan tanpa efek ganda; ID sama isi beda menjadi konflik | BR-AGREEMENT-024 |
| AC-AGREEMENT-042 | v2 efektif tetapi proyeksi Workspace masih v1 dan callback lama datang | aksi membutuhkan basis terbaru | Aksi ditahan/needs-action hingga rekonsiliasi; callback lama tidak menurunkan revisi efektif | BR-AGREEMENT-019, BR-AGREEMENT-024 |


<a name="alur-feat-agreement-008"></a>

## FEAT-AGREEMENT-008 — Perubahan peserta, pause/pembatalan dan penanganan masalah

Ketika kolaborasi dijeda atau peserta berganti, catat alasan dan komitmen yang terdampak. Pihak yang menangani masalah perlu mengetahui tindakan apa yang masih sah selama transisi.

**Alur fitur**

```mermaid
flowchart TD
  A["Peserta meminta jeda atau pembatalan"] --> B["Petakan pekerjaan dan kewajiban terdampak"]
  B --> C{"Putusan berwenang sudah efektif?"}
  C -->|Ya| D["Catat batas tindakan dan tindak lanjut"]
  C -->|Tidak| E["Pertahankan usulan untuk ditinjau"]
```


Tujuan: Menangani perubahan hubungan/masalah dengan dampak tanggung jawab dan kewajiban yang dapat ditelusuri.
Sumber: BP-08/09/12; BR-AGREEMENT-018, BR-AGREEMENT-020, BR-AGREEMENT-021; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 007; Join006–010; Operations/Acceptance planned; DEC-020/023/010.
Aktor/akses/prasyarat: Koordinator/usul bermandat; pihak terdampak memutus sesuai policy, pemilik akses menangani restriction. Operasi hanya kasus bantuan. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Kasus kolaborasi → pilih sumber exit/replace/masalah → isi reason/scope → kaji owner/hasil/handoff/biaya/akses → ajukan perubahan/pause/cancel → keputusan sah → tindak lanjut per pemilik.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| case_id, case_type, source_join_revision, affected_scope | Wajib per kasus | Sumber/peristiwa Join dan scope spesifik; ganti wakil berbeda ganti party | Pihak kasus berhak |
| reason, evidence_refs, proposed_action, decision_policy_ref | Wajib sesuai tindakan | Bukti berizin, alasan bukan putusan bersalah; exception wajib otoritas policy | Reviewer/party relevan |
| responsibility_impact, handoff_refs, replacement_party, open_obligations | Sesuai dampak; gap eksplisit | Pengganti perlu gate/mandat/grant baru, receipt bukan acceptance hasil | Scope pihak terdampak |
| decision_refs, effective_at, followup_owner_status | Wajib untuk keputusan efektif | Required approval sesuai007; revoke sumber independen segera berlaku | Pemilik tindak lanjut berhak |

Alur normal/input-output: Kasus dari Join/masalah dikaji per scope, daftar dampak/tindak lanjut ditetapkan. Perubahan komitmen lewat007; keputusan pause/cancel mencatat otoritas, waktu dan kewajiban yang masih terbuka.
Alur alternatif: Darurat pencabutan akses berjalan segera melalui sumber hak walau handoff tertunda. Wakil baru pihak sama butuh mandat sendiri tetapi tidak mengambil alih atribusi historis.
Alur gagal/pemulihan: Tanpa policy exit/cancel/exception tahan keputusan terkait, bukan memaksa pihak bekerja. Keberatan hasil/biaya diarahkan ke pihak dan jalur disepakati; tidak auto-refund/score buruk/arbitrase. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: case open → under-review → decision-recorded → followup-pending/resolved sesuai policy; pause/cancel lingkup terpisah dari status hasil/pembayaran.
Efek/notifikasi/audit/integrasi: Audit alasan/sumber Join/keputusan/dampak; notifikasi minimum pihak terdampak. Tidak mewariskan grant/approval ke pengganti atau menghapus kewajiban historis. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Otoritas normal/darurat, overlap/notice/handoff/kelanjutan kewajiban, sengketa dan akses historis DEC-020/023.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-043 | B mengajukan exit dan C calon pengganti | dampak Agreement dikaji | Perubahan owner/terms/handoff perlu keputusan relevan; C tidak mewarisi grant atau approval B | BR-AGREEMENT-020, BR-AGREEMENT-018 |
| AC-AGREEMENT-044 | Wakil B diganti tetapi party B tetap | kasus diperiksa | Mandat actor baru diverifikasi dan histori lama tetap atribusi actor asal, bukan party baru | BR-AGREEMENT-020 |
| AC-AGREEMENT-045 | Masalah hasil memicu permintaan pause dengan alasan/scope sah | pihak berwenang memutus sesuai fixture | Waktu/owner/tindak lanjut dan batas lingkup tercatat tanpa putusan bersalah atau pembayaran otomatis | BR-AGREEMENT-021 |
| AC-AGREEMENT-046 | Hak B dicabut darurat sedangkan pengganti/handoff belum siap | B mencoba aksi baru dari tab lama | Hak efektif menolak segera; gap tanggung jawab tetap ditugaskan tanpa memperpanjang akses | BR-AGREEMENT-020, BR-AGREEMENT-021 |
| AC-AGREEMENT-047 | Policy pembatalan/exception belum disahkan atau approval terdampak kurang | koordinator meminta cancel seluruh kewajiban | Keputusan bergantung ditahan; usul bukan kontrak batal/lunas atau kewajiban semua hilang | BR-AGREEMENT-018, BR-AGREEMENT-021 |
| AC-AGREEMENT-048 | Receipt handoff tercatat dan ada keberatan biaya/hasil | kasus ditutup administratif sesuai policy | Receipt/hasil/pembayaran/kewajiban tetap dimensi terpisah dan tindak lanjut terbuka tidak dihapus | BR-AGREEMENT-020, BR-AGREEMENT-021 |


<a name="alur-feat-agreement-009"></a>

## FEAT-AGREEMENT-009 — Penutupan, kewajiban terbuka dan serah terima

Saat menyiapkan penutupan, periksa paket yang selesai dan kewajiban yang tersisa. Cantumkan pemilik tindak lanjut agar masalah terbuka tetap dapat ditelusuri.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menyiapkan penutupan"] --> B["Cocokkan putusan hasil dan kewajiban terbuka"]
  B --> C{"Syarat penutupan terpenuhi?"}
  C -->|Ya| D["Catat keputusan dan tanggung jawab tersisa"]
  C -->|Tidak| E["Teruskan kekurangan kepada pemiliknya"]
```


Tujuan: Menutup lingkup dengan alasan dan sumber yang benar sambil mempertahankan status hasil dan kewajiban.
Sumber: BP-08/09/12/16; BR-AGREEMENT-015, BR-AGREEMENT-019, BR-AGREEMENT-020, BR-AGREEMENT-022; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: 004/007/008; Workspace/Acceptance/Commercial planned; DEC-023/010.
Aktor/akses/prasyarat: Pengusul/approver penutupan sesuai mandat scope dan policy; status hasil hanya sumber Acceptance, pembayaran hanya sumber keuangan sah. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Ringkasan close → muat scope/baseline/hasil/handoff/keuangan → checklist/gap → pilih reason dan kewajiban lanjutan/owner → ajukan/putus close → lihat closed per kategori; reopen lewat review sesuai policy.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| close_id, scope_revision, closure_reason, policy_ref | Wajib untuk close | Scope/reason cocok policy; cancelled bukan successful completion | Reviewer penutupan berhak |
| work_status_refs, result_acceptance_refs, payment_refs | Sumber dimensi terpisah wajib ditinjau; unknown eksplisit | Revision/cutoff/provenance; work done tidak disalin menjadi accepted/paid | Ringkasan sesuai izin |
| remaining_obligations, owner, followup, handoff_receipt_refs | Wajib bila terbuka; ketiadaan berdasarkan checklist sah | Receipt hanya serah terima, bukan kualitas; exit tidak menghapus tanggung jawab | Pihak kewajiban relevan |
| decision_refs, closed_at, continuation_or_reopen_ref | Keputusan/waktu sistem wajib; reopen opsional sesuai policy | Histori/baseline asal dipertahankan, tidak reset persetujuan lama | Hak histori efektif saat baca |

Alur normal/input-output: Sistem menyajikan checklist status sumber/gap; approver menilai reason dan kewajiban tersisa. Close hanya sah sesuai policy dan sumber yang diperlukan, menyimpan kategori serta owner tindak lanjut, tanpa mengubah status hasil/dana.
Alur alternatif: Policy dapat mengizinkan closed dengan kewajiban terbuka atau cancelled; harus fixture eksplisit, bukan default. Reopen/siklus baru mengacu keputusan dan histori lama.
Alur gagal/pemulihan: Sumber hasil/keuangan tidak diketahui tidak ditampilkan accepted/paid; jika wajib gate, tahan close. Policy belum menentukan checklist/reopen menahan aksi terkait. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: close-proposed → blocked/in-review → closed sesuai kategori; followup open terpisah; reopened hanya dengan policy/otoritas, tidak menghidupkan grant terminal.
Efek/notifikasi/audit/integrasi: Audit keputusan/sumber/cutoff/kewajiban dan notifikasi pihak berizin. North Star memerlukan sumber hasil dikonfirmasi BP-16, bukan menghitung setiap closed. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Checklist/alasan close dengan kewajiban terbuka, reopening dan konsekuensi retensi DEC-023/007.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-049 | Pekerjaan done tetapi hasil rework dan pembayaran pending | close ditinjau | Ketiga dimensi serta gap/owner tampil tanpa auto-accepted/paid | BR-AGREEMENT-022, BR-AGREEMENT-015 |
| AC-AGREEMENT-050 | Fixture secara eksplisit mengizinkan closed-cancelled dengan kewajiban tersisa | approver sah menutup scope dengan alasan | Closed berkategori dan kewajiban/owner tetap tercatat, bukan kolaborasi berhasil | BR-AGREEMENT-022 |
| AC-AGREEMENT-051 | Sumber hasil tidak tersedia atau close memakai baseline usang | putusan close diminta | Gate wajib ditahan dan sumber/versi direkonsiliasi tanpa sukses palsu | BR-AGREEMENT-022, BR-AGREEMENT-019 |
| AC-AGREEMENT-052 | B ended di Join dengan hasil/klaim historis terbuka | ringkasan penutupan dimuat | Kewajiban dan rujukan hasil B tetap terlihat kepada pihak berhak, tidak terhapus karena exit | BR-AGREEMENT-020, BR-AGREEMENT-022 |
| AC-AGREEMENT-053 | Close dan receipt sah tercatat tanpa settlement dari sumber keuangan | laporan keuangan diminta | Tidak ada perubahan pembayaran menjadi lunas atau transfer dana | BR-AGREEMENT-015, BR-AGREEMENT-022 |
| AC-AGREEMENT-054 | Scope closed pada v1 dan policy reopen belum ada | actor mencoba membuka ulang atau mengubah criteria historis | Aksi ditahan; histori v1 tidak di-reset dan grant terminal tidak dipulihkan | BR-AGREEMENT-019, BR-AGREEMENT-022 |


<a name="alur-feat-agreement-010"></a>

## FEAT-AGREEMENT-010 — Histori/ekspor, audit, operasi dan metrik kesiapan

Untuk menjelaskan mengapa proyek boleh mulai, tunjukkan versi acuan, persetujuan dan waktu efektif. Cek hak pembaca sebelum membagikan riwayat atau mengekspor bukti.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah meminta riwayat kesepakatan"] --> B["Pilih versi, waktu dan pemirsa"]
  B --> C{"Hak penyerahan mencakup data pilihan?"}
  C -->|Ya| D["Sajikan riwayat dan dasar kesiapan"]
  C -->|Tidak| E["Batasi rincian atau tahan ekspor"]
```


Tujuan: Menyediakan jejak dan bantuan operasional yang aman serta laporan dengan cakupan yang dapat dipahami.
Sumber: BP-12/14/16/18/19/20; BR-AGREEMENT-023, BR-AGREEMENT-024, BR-AGREEMENT-025, BR-AGREEMENT-026; BUS-AGREEMENT §5/11/12.
Fase: P1/MVP dasar usulan; pencatatan manual dibantu aplikasi sesuai BP-12/13. Pendalaman/peringatan/integrasi lanjutan bertahap; pembayaran kompleks, AI dan skor universal mengikuti BP-17.
Dependensi: Seluruh fitur; Identity; Operations/Insights/access-data/integrations/quality planned; DEC-007/008/009/021–023.
Aktor/akses/prasyarat: Reader/exporter sesuai resource/tujuan/retensi; operator hanya case ditugaskan; analis hanya sumber/turunan berizin. Admin/payer tidak otomatis melihat semua terms. Kontrak G-01–G-08 berlaku seluruhnya.
Pemicu/layar/aksi: Histori versi/keputusan → filter scope → lihat metadata berizin → minta ekspor → cek hak saat serah. Panel kasus mencatat bantuan/sumber/durasi; panel readiness memfilter kohor/jendela/unit dan memperlihatkan pending/unknown/coverage.

| Field/data | Wajib/opsional | Validasi/invariant | Visibilitas |
|---|---|---|---|
| history_ref, actor_party, source_revision, effective_recorded_time, result_reason | Wajib metadata audit per mutasi penting | Atribusi stabil; sumber keputusan tertaut, tidak log token/teks privat bebas | Auditor scope sah |
| export_request, resources, purpose, recipient, retention_policy_ref | Wajib untuk ekspor | Hak pemohon/tujuan/recipient dicek proses dan serah; ukuran/retensi bukan angka rekaan | Pemohon/recipient berhak |
| case_assignment, action_provenance, duration_value_basis, cost_source | Wajib sumber/penugasan; durasi actual/estimate/unknown; biaya opsional bersumber | Support tidak menandatangani pihak lain; estimasi dilabeli dan unknown bukan nol | Operator kasus relevan |
| metric_definition_revision, unit, cohort, window_zone, source_cutoff_coverage, numerator_denominator | Wajib untuk laporan/rasio | Kategori pending/rejected/cancelled/unknown terpisah, denominator nol undefined | Analis scope sumber berizin |

Alur normal/input-output: Baca histori sesuai izin; ekspor memeriksa hak ulang saat serah. Operator mencatat bantuan nyata sesuai case; laporan menghitung definisi versi/kohor/jendela dari sumber berizin dan menjelaskan gap.
Alur alternatif: Cakupan parsial tampil sebagai parsial, bukan seluruh jaringan. Durasi belum diukur ditandai estimasi/unknown dengan provenance, tanpa tarif/validasi fiktif.
Alur gagal/pemulihan: Revoke/resource source unavailable menahan ekspor/delivery bergantung; hasil simpan audit unknown direkonsiliasi. Denominator nol tidak dianggap100% dan sumber privat tidak dipakai diam-diam. UI empty/loading/sukses/error/denied/conflict/retry mengikuti G-05; bukan menyamakan gagal baca dengan data kosong.
Status/transisi: export requested → preparing → ready/failed/blocked → delivered setelah cek hak; case status dan delivery tidak mengubah approval/hasil/pembayaran.
Efek/notifikasi/audit/integrasi: Audit read/export/case akses dan versi laporan; notifikasi rujukan aman. Retry ekspor tidak mengulang keputusan domain. Tidak menghubungi pihak lain, tidak mengarang wawancara atau validasi pelanggan. Semua delivery/histori mengikuti G-01–G-04/G-07.
Batas/keputusan OPEN: Retensi/redaksi/akses historis, kanal/batas teknis dan definisi kohor final DEC-007/008/009/021–023.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-055 | Reader punya izin hanya paket B | histori/ekspor seluruh kolaborasi diminta | Hanya resource berhak diproses dengan coverage eksplisit atau permintaan luas ditolak, terms C tidak bocor | BR-AGREEMENT-023 |
| AC-AGREEMENT-056 | Mutasi keputusan penting tidak dapat menyimpan bukti konsisten atau hasil belum diketahui | sukses hendak ditampilkan | Tidak mengaku sukses palsu; status unconfirmed direkonsiliasi dengan logical action dan sumber | BR-AGREEMENT-024 |
| AC-AGREEMENT-057 | Operator ditugasi checklist pada satu kasus | operator mencatat bantuan nyata dan durasi estimasi bersumber | Scope/provenance/label estimasi tersimpan; tidak mengisi approval pihak atau klaim wawancara/legal review | BR-AGREEMENT-025 |
| AC-AGREEMENT-058 | Kohor berisi approved pending-effective, Join pending dan closed-cancelled | laporan kesiapan dihitung | Kategori, definisi/unit/jendela/cutoff/coverage/pembilang/penyebut tampil dan bukan North Star sukses | BR-AGREEMENT-026 |
| AC-AGREEMENT-059 | Denominator nol atau sumber privat tak boleh dipakai | rasio/laporan jaringan diminta | Rasio undefined/coverage parsial dan gap jelas, bukan sukses100% atau analitik tersembunyi | BR-AGREEMENT-023, BR-AGREEMENT-026 |
| AC-AGREEMENT-060 | Recipient kehilangan izin sebelum notifikasi atau ekspor siap dikirim | delivery diproses | Hak dicek ulang dan delivery ditahan tanpa data bocor atau pengulangan approval | BR-AGREEMENT-023, BR-AGREEMENT-024 |

## 4. AC bersama lintas fitur
AC berikut menguji kontrak bersama untuk setiap fitur yang mempunyai aksi terkait. Siapkan fixture policy/otoritas/versi/kondisi/data berizin secara eksplisit; status semua AC adalah BELUM DIEKSEKUSI.

| AC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| AC-AGREEMENT-061 | Actor sah saat membuka tab tetapi mandate/resource permission dicabut sebelum commit/serah | aksi baru atau delivery diproses | Tolak/tahan berdasarkan sumber hak efektif; tidak bocor dari cache dan tidak menunggu proyeksi/handoff | BR-AGREEMENT-002, BR-AGREEMENT-023, BR-AGREEMENT-024 |
| AC-AGREEMENT-062 | Aksi sudah tersimpan tetapi respons hilang dan callback lama tiba sesudah revisi baru | retry/rekonsiliasi dilakukan | ID sama payload sama memberi satu efek; isi beda konflik, callback lama tidak overwrite dan audit konsisten | BR-AGREEMENT-024 |
| AC-AGREEMENT-063 | Policy minimum/hierarki/waktu wajib atau sumber gate belum dapat diperiksa | efektivitas/readiness baru diminta | POLICY_REQUIRED atau DEPENDENCY_UNAVAILABLE dengan pemilik gap; bukan auto-ready/zero atau siklus menunggu Join active untuk baseline awal | BR-AGREEMENT-008, BR-AGREEMENT-011, BR-AGREEMENT-012 |
| AC-AGREEMENT-064 | Terms approved, receipt diterima atau kolaborasi closed sementara kualitas/dana/izin belum diputus | status domain/turunan diperbarui | Hanya sumber berwenang mengubah hasil/pembayaran/ownership; indikator tidak mewarisi accepted/paid/publication permission | BR-AGREEMENT-005, BR-AGREEMENT-010, BR-AGREEMENT-015, BR-AGREEMENT-016, BR-AGREEMENT-022 |
| AC-AGREEMENT-065 | Notifikasi failed atau ekspor preparing dan recipient berubah | retry pesan/serah dijalankan | Periksa hak saat kirim, minimum konten aman; delivery bukan approval baru dan gagal pesan tidak menggandakan keputusan | BR-AGREEMENT-023, BR-AGREEMENT-024 |
| AC-AGREEMENT-066 | Bantuan memiliki waktu unknown/estimasi dan laporan kohor tidak memiliki denominator atau coverage penuh | operator/analis menerbitkan ringkasan berizin | Basis waktu/coverage/definisi/jendela dinyatakan, rasio undefined bila denominator nol, tanpa temuan wawancara/biaya/North Star rekaan | BR-AGREEMENT-025, BR-AGREEMENT-026 |

## 5. Kontrak lintas modul dan penerapan baseline
Kontrak ini konseptual, bukan API/vendor tersedia. Payload aman memuat source/object/revision, party/scope, waktu efektif/rekam, ID aksi/peristiwa dan rujukan keputusan. Isi dokumen/komersial tidak disebar sebagai event bebas. Ack penerimaan data berbeda dari keputusan bisnis.
| Sumber/penerima | Data dan kepemilikan | Gate/kegagalan/pemulihan |
|---|---|---|
| Identity → Agreement | Actor/party/membership/mandat/grant/revision/effective time | Periksa hak saat aksi; revoke langsung, source unavailable menahan aksi. Pergantian wakil tidak memindah histori atau mengganti party. |
| Capability/Opportunity →001–003/005 | Scope/penawaran/criteria seleksi/kapasitas/indikatif price dan izin versi | Rujukan asal bukan komitmen/reservasi/harga final/criteria hasil; perubahan basis perlu review, tidak salin data privat. |
| Join ↔004/008 | Terms efektif/minimum/scope/party/versi/gap; acceptance peran, status partisipasi/exit/replace | Bukti berbeda tetap berbeda. Baseline awal boleh efektif sebelum Join active; readiness global menunggu keduanya tanpa lingkaran syarat. Pengganti gate baru. |
| Agreement → Workspace planned | Paket/hasil/primary/criteria/jadwal dan source revision efektif | Tugas terikat basis yang benar; status penerapan pending terpisah. Aksi bergantung basis baru ditahan bila proyeksi stale, grant tidak berasal dari terms. |
| Agreement ↔ Acceptance planned | Criteria/metode/bukti/penerima versi; status pemeriksaan/hasil/rework/putusan sumber | Receipt/work done/terms approval bukan accepted hasil; perubahan criteria tidak retroaktif diam-diam. |
| Agreement → Orchestration planned | Input/dependensi/owner/jadwal dan perubahan disetujui | Bukan auto-shift tenggat atau SLA default; gap dan pihak tindak lanjut jelas. |
| Agreement ↔ Commercial/keuangan planned | Ketentuan kompensasi dan rujukan status keuangan/cutoff | Status dana dari sumber sah; langganan/fee platform terpisah, P1 tanpa transfer/escrow/split funds. |
| Agreement → Trust/Insights planned | Rujukan hasil/konteks/izin serta definisi metrik/coverage | Terms approved/closed bukan bukti kinerja atau North Star; izin tujuan/versi tetap diperiksa. |
| Operations/access-data/integrations/quality planned | Case bantuan, jejak keputusan, source ordering/hak/retensi | Retry/duplikat/usang/unknown direkonsiliasi; belum memilih broker/API/target SLA. Support tidak approve pihak lain. |

### Urutan readiness tanpa loop
1. Tetapkan pihak/scope dan minimum baseline beserta policy versi/otoritas.
2. Selesaikan review/approval dan waktu/kondisi baseline; Agreement dapat effective saat peserta Join masih preparation.
3. Join menerima peran/terms pada versi cocok, memenuhi gate partisipasi sendiri.
4. Penilaian kolaborasi memeriksa peserta wajib, primary/penerima/criteria, terms efektif dan gate Join. Optional invite tidak otomatis menahan semuanya; klasifikasi wajib perlu DEC-021.
5. Access-readiness tetap memeriksa grant resource nyata. Keputusan/proses kolaborasi active mengikuti otoritas yang disahkan, bukan auto-active dari satu tanda centang.

Saat perubahan v2 telah efektif tetapi proyeksi Workspace/Join v1, tampilan membedakan sumber efektif dengan penerapan pending dan owner gap. Jangan mensahkan tindakan yang membutuhkan v2 memakai v1. Revoke tetap langsung meski proyeksi tertunda. Keputusan lama lawful tetap historis; perubahan bukti/otoritas memerlukan review terkait, bukan menulis ulang actor/waktu/isi keputusan masa lalu.

## 6. Definisi laporan dan bantuan manual
Definisi berikut U untuk fitur010, BR025/026, perlu finalisasi bersama Insights/DEC-021–023. Tidak ada target numerik atau klaim hasil pilot.
| Ukuran | Unit/definisi/sumber | Perlakuan kategori/gap |
|---|---|---|
| Kelengkapan baseline | Scope yang memenuhi minimum disahkan / scope kohor review; sumber checklist004 | Minimum belum disahkan → unknown; draf parsial bukan gagal100%/lulus100%. |
| Waktu review | Keputusan wajib terakhir dikurangi waktu pengajuan versi/scope sah, dari004 | Pending tampil umur/owner, revised/rejected/withdrawn dipisah; retry bukan review baru. |
| Approved menjadi effective | Scope approved matang yang effective / scope approved matang dalam jendela definisi | Pending waktu/kondisi/source unavailable terpisah; bukan konversi langsung ke proyek active. |
| Readiness kolaborasi | Kolaborasi kohor dengan baseline+Join+primary/penerima/criteria lengkap / kohor yang dinilai | Akses pending, participant pending, unknown dan optional/required policy jelas; belum North Star. |
| Perubahan | Usul/pending/rejected/effective per baseline/paket/versi/kohor dari007 | Duplikat ID aksi tidak dihitung lagi; perubahan parsial tidak menggandakan kolaborasi. |
| Masalah/close | Kasus pause/cancel/close menurut reason, status hasil dan kewajiban terbuka dari008/009 | Closed-cancelled/rework/unpaid bukan berhasil; sumber Acceptance dan keuangan dipisah. |
| Beban bantuan | Durasi aktual atau estimasi berlabel per case/scope/actor, biaya hanya jika dasar sah ada | Unknown bukan nol, tidak membuat rate/SLA/penghematan rekaan. |

Setiap tampilan/ekspor laporan wajib menyebut definition_version, unit, kohor, jendela/zona, source cutoff/coverage, exclusions, pembilang/penyebut serta kategori pending/unknown/rejected/cancelled. Denominator nol → tidak terdefinisi. Cakupan tersaring izin bukan seluruh jaringan. North Star BP-16 hanya kolaborasi lintas pihak selesai dan hasil dikonfirmasi sumber sah, dihitung satu kali; approved/effective/closed/receipt bukan pengganti.

Kasus manual berisi penugasan, scope, siapa melakukan apa, sumber, alasan, hasil/gap, durasi aktual/estimasi/unknown dan basis biaya bila tersedia. Operator dapat menata checklist/review/dampak, bukan menegosiasikan atau menandatangani tanpa mandat. Dokumentasi sesi ini tidak melakukan kontak pihak luar/wawancara/riset eksternal atau validasi hukum/pelanggan.

## 7. Pemetaan20 skenario bisnis ke AC nyata
SC pada BUS §11 adalah skenario bisnis, bukan tes aplikasi yang telah berjalan. Nomor pada kolom kanan berarti AC-AGREEMENT-NNN dalam dokumen ini.
| SC-AGREEMENT | AC-AGREEMENT terkait |
|---|---|
| 001 | 002, 001 |
| 002 | 008, 009, 024 |
| 003 | 013, 015, 017 |
| 004 | 019, 063 |
| 005 | 020, 008, 064 |
| 006 | 021, 022 |
| 007 | 022, 007, 009 |
| 008 | 025, 026, 029 |
| 009 | 027, 028 |
| 010 | 031, 032, 033, 034 |
| 011 | 037, 038 |
| 012 | 039, 011 |
| 013 | 043, 044 |
| 014 | 045, 046, 047 |
| 015 | 049, 050, 053 |
| 016 | 040, 041, 042, 062 |
| 017 | 005, 034, 060, 061, 065 |
| 018 | 002, 057 |
| 019 | 052, 058, 059, 066 |
| 020 | 003, 023, 029, 032, 064 |

## 8. Keputusan dan kelanjutan
| Keputusan | Pemilik fungsi / pilihan yang diperlukan | Rekomendasi U / dampak |
|---|---|---|
| DEC-021/006/019 | Produk/bisnis dan wakil pihak: unit master/paket, minimum/hierarki sumber, required parties/mandat/kuorum/self-approval/metode bukti/kondisi efektif | Versi/scope/keputusan eksplisit; tahan gate wajib yang belum ditetapkan; baseline dapat efektif sebelum Join active. Memblokir finalisasi001–004. |
| DEC-022/004/010 | Pihak komersial pembayar/penerima: model/basis/rumus/sumber status/pemicu/jadwal dan batas pembayaran | P1 catatan/reference, revenue share lengkap sebelum approve; tanpa fee/persen/pajak/kurs/transfer rekaan. Memblokir finalisasi005/009. |
| DEC-022/007/015 | Pemilik informasi/pihak terkait: penggunaan/kepemilikan/izin pihak ketiga/kerahasiaan/retensi/ekspor | Sumber/versi/tujuan/pemirsa eksplisit; paid/active bukan ownership/publication. Memblokir finalisasi006/010. |
| DEC-023/018/020 | Pihak terdampak dan produk/bisnis: material/minor/required approval, backdate/scope bersama/partial supersession, pause/cancel/issues/close/reopen | Diff/impact/approval/efektivitas terpisah, histori tetap, kewajiban terbuka punya owner. Memblokir finalisasi007–009. |
| DEC-008/009/014 | Produk/teknologi dan pemilik sumber: ordering/ketahanan audit, kanal/ukuran/retensi ID, unit/pool/freshness | Kontrak konseptual dengan failure/unknown/reconcile; tidak memilih vendor/angka SLA/kebijakan reservasi. |

Seluruh66 AC terspesifikasi namun BELUM DIEKSEKUSI. Semua26 BR mempunyai AC langsung pada [traceability](../00-governance/traceability.md);20 SC dipetakan di atas. Kasus negatif meliputi wrong party, no mandate, gap minimum/sumber, konflik versi, retry, revoke, privasi/ekspor, revenue share tak lengkap, close bukan accepted/paid, serta denominator nol.
Berikut sesi11 BUS-WORKSPACE: proses tugas/hasil/dokumen/diskusi/jadwal/templat yang mengonsumsi baseline efektif tanpa menyamakan status pekerjaan dan penerimaan. Pendalaman Agreement sesi35 dan rekonsiliasi43–45 tetap diperlukan setelah modul terkait tersedia. Seluruh dokumen belum approved sampai pemilik menyetujui; keseluruhan proyek belum memenuhi kriteria plan.

## Pendalaman35 —17 November2026
[Review Agreement](../00-governance/reviews/35-agreement.md) memetakan66 AC source/10 area per-fitur/12 fixture/5 gap keputusan.26 BR/66 AC baseline tetap,review-design/not-run.
Penjelas U:approval tuple baseline/content-version/scope/party/actorauthority,pihak wajib/quorum/effect clock berbeda Join active/grant-ready. Material/partial change memerlukan diff/affected reviews,tidak mewarisi v1 consent ataurewrite criteria/putusan historis paket lain.
Money terms/revenue-share/receipt/closed bukan settlement/transfer/split/paid;quality accepted bukan ownership/publication permission. Exit participant/case resolved/pause/cancel tidak menghapus kewajiban ataugive legalverdict. Source hierarchy/conflict usage terms perlu keputusan pihak sah,not implicit rights-clear.
Source-effective/applied/delivery dancurrent authority berbeda;source/audit uncertain direkonsiliasi action ID dahulu,stale version tidak overwrite. Scope-filtered/history/export memerlukan purpose/current rights/retention termasuk saat serah.
DEC021/022/023/006/007/010/029/032 terkait tetap OPEN,tanpa kuorum/SLA/harga/tax/FX/legalmethod/retention rekaan. Review35 draf selesai setelah simpan/verify,berikutnya36 Workspace;43–45tetap perlu.
