# SPEC-OPPORTUNITY — Peluang, pencarian dan seleksi

Mulai dari [contoh alur bisnis](../01-business/03-opportunity.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

Status: review-ready sebagai draf spesifikasi sesi 6, diselesaikan 6 November 2026 dari checkpoint parsial 5 November. Sepuluh fitur substantif dan 62 AC (56 khusus fitur + 6 bersama) tersedia; belum approved/diimplementasikan. AC adalah spesifikasi, belum dieksekusi.
Sumber: [blueprint](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12 pada snapshot main 1cecd9246f89c799f0709b2e101558a290bf6f1e; bisnis blob 37c6285e8458eabdf1f44dee30373bcc327dd4d1.
Dependensi: [identity](01-identity.md), [capability](02-capability.md); Trust, Join dan access-data belum tersedia. Fase seluruh fitur: usulan P1/MVP, mengikuti pencarian dasar blueprint; AI, skor universal dan pembayaran kompleks bukan bagian fitur ini.
Ketentuan bisnis diambil dari BR; nama layar, struktur field konseptual, status UI dan mekanisme versi di bawah adalah usulan desain. DEC-006/007/013–018 tetap OPEN; tidak ada persetujuan pemilik baru.

## Kontrak bersama yang berlaku untuk seluruh sepuluh fitur
- O-01: setiap baca/tulis mengecek actor, party yang diwakili, mandat pada tindakan dan objek saat commit. Membership organisasi saja atau admin akun tidak memberi hak publikasi/keputusan maupun akses proyek.
- O-02: objek memiliki ID stabil, revisi, pembuat/pengubah dan waktu sistem; simpan membawa revisi yang dibaca. Mutasi dan bukti keputusan penting harus tersimpan konsisten; jika bukti keputusan wajib tidak dapat disimpan, jangan tampilkan keberhasilan domain. Timeout adalah hasil belum diketahui: baca ulang status aksi/objek sebelum retry. Konflik tidak menimpa: tampilkan perbedaan, muat revisi berizin terbaru, minta pengguna rekonsiliasi.
- O-03: empty menampilkan belum diisi beserta aksi yang diizinkan; loading mempertahankan konteks tanpa menganggap sukses; sukses mengembalikan revisi tersimpan; error mempertahankan input lokal yang masih boleh diakses dan memberi aksi coba lagi. Akses ditolak tidak menampilkan field privat; hak yang dicabut membatalkan simpan dan menghentikan tampilan/penggunaan sensitif baru (tanpa menjanjikan penghapusan salinan di luar kendali). Retry memakai identitas operasi agar tidak menggandakan objek/versi; konflik payload tidak dianggap retry identik.
- O-04: audit mencatat actor/party/objek/revisi/otoritas/waktu/hasil/alasan dan perubahan yang aman. Audit bukan publikasi bukti privat; tidak menyimpan kredensial/token atau salinan bebas bukti. Sumber waktu sistem mencatat waktu efektif dan rekam. Retensi/umur ID aksi dan batas ukuran field/berkas tetap parameter DEC-007/008, bukan tak terbatas. Notifikasi internal perubahan hanya kepada pihak berhak, berisi rujukan berizin; gagal kirim tidak membatalkan simpan dan retry kirim tidak mengulang mutasi. Kanal/penerima/retensi final menunggu policy, tanpa SLA rekaan.
- O-05: draf parsial boleh disimpan; indikator lengkap berbeda dari layak dipublikasikan. Policy belum diputuskan ditampilkan sebagai blocker tindakan bergantung, tidak diisi default yang dianggap disetujui.
- O-06: setiap fitur menjaga batas lifecycle. Draf/kriteria tidak mencari atau mengundang otomatis. Discovery/shortlist/selected/closed-selected tidak memberi membership/grant, kontrak, reservasi, pekerjaan selesai, hasil diterima atau pembayaran. Hanya009 dapat membuat permintaan handoff ke Join, tetap bukan penerimaan peran/ketentuan otomatis.


<a name="alur-feat-opportunity-001"></a>

### Otoritas pemilik peluang

Untuk aksi pada peluang milik individu, verifikasi akun, konteks mandiri yang terikat pada pihak pemilik, dan hak efektif untuk aksi serta versi yang diminta. Untuk peluang milik organisasi, verifikasi konteks organisasi, keanggotaan yang berlaku dan mandat tindakan. Catat pihak pemilik, aktor, konteks dan dasar otoritas pada mutasi. Periksa ulang saat menyimpan. Pergantian konteks tidak memindahkan kepemilikan. Jalur individu mengikuti BP-01. Rincian akses adalah usulan desain dan cakupan pilot mengikuti DEC-003.

## FEAT-OPPORTUNITY-001 — Kebutuhan, paket kerja dan penyusunan draf

Penyusun kebutuhan menulis hasil yang ingin diterima dan membaginya menjadi paket bila perlu. Simpan draf agar rekan yang berwenang dapat melihat hal yang masih kurang sebelum publikasi.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyusun membuat kebutuhan"] --> B{"Konteks pemilik?"}
  B -->|Individu| I["Periksa identitas mandiri dan hak membuat"]
  B -->|Organisasi| O["Periksa representasi dan mandat"]
  I --> C{"Otoritas membuat berlaku?"}
  O --> C
  C -->|Ya| D["Simpan draf untuk pihak pemilik"]
  C -->|Tidak| E["Tolak dan catat penolakan sesuai kebijakan audit"]
```

Tujuan: pemilik kebutuhan menuliskan hasil yang dicari, pihak yang bertanggung jawab dan batas paket sebelum seleksi.
Sumber: BP-01, BP-04, BP-06 §6.1, BP-07, BP-08, BP-09, BP-11; BR-OPPORTUNITY-001, BR-OPPORTUNITY-002, BR-OPPORTUNITY-019.
Fase: usulan P1. Dependensi: O-01–06, identity untuk representasi/mandat, capability untuk referensi kategori. Tidak membuat penawaran atas nama kandidat.
Akses/prasyarat. Aktor terautentikasi memilih konteks dirinya atau organisasi yang sah diwakili. Sistem memeriksa hak membuat draf untuk pihak tersebut. Hak menyusun, menerbitkan dan menentukan pilihan diperiksa terpisah.
Pemicu/layar: daftar kebutuhan → Buat draf → editor kebutuhan/paket → Simpan draf; keluaran detail ID/revisi dan daftar gap publikasi.

| Data | Kewajiban/validasi | Visibilitas/invariant |
|---|---|---|
| owner_party_ref, actor_ref, actor_context_ref, authority_refs | Pihak pemilik dan konteks wajib. Referensi organisasi wajib untuk konteks organisasi. Konteks individu memakai referensi identitas mandiri, tanpa organisasi fiktif. Otoritas publikasi dan keputusan diperiksa sebelum aksi terkait. | Draf terlihat sesuai izin. Perubahan konteks tidak mengubah pihak pemilik. |
| title, expected_outcome, scope, exclusions, category_ref | ID draf wajib; title dan scope boleh belum lengkap saat draf, gap ditampilkan; kategori merujuk versi katalog, bukan teks yang dianggap terverifikasi | Pemirsa draf terbatas; tidak otomatis masuk discovery |
| location_or_delivery_method, schedule_basis, timezone | Boleh belum lengkap saat draf; bila waktu diisi harus valid/terurut dan zona eksplisit; kosong bukan segera tersedia | Batas pelaksanaan terpisah dari tenggat respons |
| packages, package_id, subject_type, member_refs | Opsional bila satu lingkup; tiap paket ID unik dan lingkup eksplisit; subject lead/member/each/combined wajib saat ada kriteria terkait | Kombinasi bukan izin meminjam sertifikat anggota; kapasitas bersama tetap dikenali |
| publication_authority, decision_authority, policy_refs | Boleh pending dalam draf; referensi tidak memberi mandat dengan sendirinya | Hanya mandat efektif mendukung tindakan selanjutnya |

Alur normal: (1) pengguna memilih party; sistem memeriksa hak create; (2) pengguna mengisi hasil/lingkup, kategori dan waktu; sistem membedakan belum diisi dan invalid; (3) pengguna menambah paket dan subjek kebutuhan; sistem memberi ID paket serta menampilkan lingkup setiap syarat; (4) simpan memeriksa hak/revisi, menghasilkan draft dan daftar gap, tanpa publikasi.
Alternatif: kebutuhan satu paket memakai lingkup tunggal eksplisit; penyusun menyimpan belum lengkap dan melanjutkan revisi yang sama. Mengubah paket yang telah dipakai evaluasi bukan pengeditan draf bebas: wajib fitur perubahan 007.
Gagal: konteks individu yang tidak cocok dengan pihak pemilik, representasi organisasi yang tidak sah dan akses lintas pihak ditolak; ID paket duplikat/interval terbalik ditolak pada field; konflik revisi memakai O-02; katalog tidak tersedia mempertahankan input sebagai draf dan tidak mengarang kategori valid. Empty/loading/error/retry mengikuti O-03.
Status/efek: create → draft; edit draft → draft dengan revisi baru. Penyimpanan tidak mengubah published/selection/closed. Audit kebutuhan/paket dan notifikasi internal mengikuti O-04; tidak mengirim undangan kandidat. Batas: publikasi, dampak perubahan material dan persetujuan bukan fitur ini; minimum final DEC-016 dan katalog DEC-013 belum disahkan.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-001 | BR-OPPORTUNITY-001 | Given penyusun berwenang pada organisasi A atau individu B berwenang membuat atas nama sendiri, When menyimpan lingkup dan hasil sebagai draf, Then ID, revisi, pihak pemilik dan konteks yang sesuai tersimpan, status draft dan gap publikasi terlihat. Varian individu tidak membuat organisasi ataupun akses proyek. |
| AC-OPPORTUNITY-002 | BR-OPPORTUNITY-001 | Given anggota A tanpa mandat atau aktor yang mengirim referensi pihak individu lain, When mencoba membuat draf atas nama pihak tersebut, Then aksi ditolak tanpa objek baru atau notifikasi. Pergantian konteks pada permintaan edit juga tidak mengubah pihak pemilik draf yang sudah ada. |
| AC-OPPORTUNITY-003 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-019 | Given dua paket dengan syarat untuk lead dan masing-masing anggota, When menyimpan pemetaan subjek eksplisit, Then ID paket/subjek tersimpan terpisah dan bukti satu anggota tidak otomatis memenuhi syarat anggota lain. |
| AC-OPPORTUNITY-004 | BR-OPPORTUNITY-001, BR-OPPORTUNITY-019 | Given draf belum lengkap atau dua paket memakai ID sama, When menyimpan, Then ketidaklengkapan boleh disimpan dengan gap tetapi ID duplikat ditolak; tidak ada publikasi atau agregasi kapasitas yang tak ditentukan. |


<a name="alur-feat-opportunity-002"></a>

## FEAT-OPPORTUNITY-002 — Kriteria wajib, preferensi dan kebijakan evaluasi

Pisahkan syarat wajib dan preferensi sejak awal. Misalnya, apabila bukti wajib belum tersedia, kecocokan pada beberapa preferensi belum cukup untuk meloloskan kandidat.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyusun menetapkan kriteria"] --> B["Pisahkan syarat wajib dan preferensi"]
  B --> C{"Dasar evaluasi cukup untuk digunakan?"}
  C -->|Ya| D["Simpan versi kriteria untuk paket"]
  C -->|Tidak| E["Lengkapi definisi dan bukti yang diperlukan"]
```

Tujuan: menetapkan apa yang harus dipenuhi dan apa yang hanya membantu perbandingan, sebelum menilai kandidat.
Sumber: BP-02, BP-06 §6.1, BP-12; BR-OPPORTUNITY-002, BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-005, BR-OPPORTUNITY-007, BR-OPPORTUNITY-012.
Fase: usulan P1; Dependensi: fitur 001, identity/otoritas evaluator, capability/unit/bukti berizin. Evaluasi kandidat operasional ada pada fitur 006.
Akses/prasyarat: penyusun kriteria berwenang pada kebutuhan; perubahan setelah publikasi wajib jalur perubahan 007, tidak langsung overwrite. Kandidat belum boleh melihat draf internal.
Layar/aksi: tab Kriteria → Tambah syarat → pilih wajib/preferensi → tentukan subjek/operator/bukti → Tinjau kebijakan → Simpan revisi; pratinjau memperlihatkan blocker tanpa mengklaim kandidat lulus.

| Data | Kewajiban/validasi | Visibilitas/invariant |
|---|---|---|
| criterion_id, criterion_version, type, package/subject_ref | Wajib setiap syarat; type wajib/preferensi, referensi paket/subjek harus ada | Versi stabil sebagai sumber evaluasi; perubahan tidak mengubah rekam historis |
| attribute, operator, threshold, unit/basis/period | Attribute/operator wajib; ambang wajib jika operator memerlukan; unit/periode wajib untuk besaran; operator/katalog belum sah menjadi blocker | Tidak membandingkan mata uang/unit/periode berbeda tanpa konversi yang disetujui; kosong bukan nol |
| applicability_rule, accepted_evidence, evaluator_authority | Wajib untuk kebijakan siap publikasi; not-applicable harus punya dasar/otoritas; not-set bukan not-applicable | Sumber bukti harus boleh diakses evaluator untuk tujuan ini |
| preference_basis, tie_policy_ref | Opsional dalam draf; ketiadaan bobot tidak boleh diisi skor rekaan; tie-policy unresolved memblokir keputusan yang bergantung | Preferensi hanya dipakai setelah seluruh wajib berlaku meets |
| assessment_values, aggregate_rule | Usulan nilai meets/fails/unknown, eligible/ineligible/needs-information; definisi mengikuti BR | Bukti jelas gagal → fails; bukti tidak tersedia/tidak cukup → unknown; validitas versi terpisah |

Alur normal: (1) penyusun memilih paket/subjek; (2) membuat syarat wajib dengan operator/ambang/bukti yang dapat ditinjau; (3) menambah preferensi terpisah; (4) sistem memvalidasi kesetaraan basis dan policy applicability; (5) simpan revisi dan tampilkan aturan agregasi: semua wajib berlaku meets → eligible hanya jika versi/izin valid; ada fails → ineligible; tanpa fails tetapi ada unknown → needs-information.
Alternatif: tidak ada mandatory yang berlaku memerlukan policy DEC-016 eksplisit; tidak otomatis eligible. Bukti ekuivalen memerlukan dasar dan otoritas terdokumentasi. Harga indikatif kosong tetap tidak diketahui.
Gagal: operator/ambang/basis tidak cocok ditolak; policy belum tersedia boleh draf tetapi tidak siap publikasi; sertifikat terbukti kedaluwarsa saat syarat wajib aktif menghasilkan fails dalam pratinjau, bukan unknown; unreadable menghasilkan unknown. Pengguna tidak boleh menurunkan wajib menjadi preferensi khusus satu kandidat untuk meloloskan seleksi. O-02/03 mengatur konflik/loading/retry.
Status/efek: draft criteria revision → draft criteria revision; tidak menetapkan kandidat eligible/selected, hanya definisi/pratinjau. Audit revisi/otoritas/alasan; notifikasi internal O-04, bukti tidak diduplikasi ke publik. Publikasi memerlukan fitur003; evaluasi006 dan perubahan007 tersedia di bawah.
Batas/keputusan: DEC-014 unit/konversi/freshness, DEC-015 bukti/izin, DEC-016 applicability/operator/minimum, DEC-018 tie/otoritas tetap OPEN. Tidak mengklaim katalog operator final, skor universal, bobot atau ranking AI.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-005 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-003, BR-OPPORTUNITY-004 | Given kriteria wajib berlaku dan kebijakan bukti valid, When meninjau agregasi semua meets, satu fails, atau unknown tanpa fails, Then pratinjau masing-masing eligible, ineligible, needs-information; definisi tersimpan terpisah dari evaluasi kandidat. |
| AC-OPPORTUNITY-006 | BR-OPPORTUNITY-003, BR-OPPORTUNITY-005 | Given syarat sertifikat aktif dan bukti berizin jelas kedaluwarsa, When meninjau aturan walau harga kandidat terendah, Then hasil syarat fails dan preferensi tidak mengubah ineligible; bukti tak terbaca menghasilkan unknown, bukan otomatis fails/meets. |
| AC-OPPORTUNITY-007 | BR-OPPORTUNITY-004, BR-OPPORTUNITY-007 | Given seluruh syarat belum ditetapkan applicability-nya atau perbandingan memakai unit/periode berbeda tanpa konversi disetujui, When meminta pratinjau kelayakan/peringkat, Then tidak menyatakan semua lulus atau harga termurah; tampilkan gap policy/basis dan tahan tindakan bergantung. |
| AC-OPPORTUNITY-008 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-012 | Given aturan wajib berlaku sama bagi kandidat dalam paket setara, When evaluator mencoba mengubahnya khusus kandidat yang dikenal tanpa proses perubahan/otoritas, Then ditolak dan versi lama tetap utuh; bukti ekuivalen hanya dipakai dengan dasar dan otoritas terdokumentasi. |



<a name="alur-feat-opportunity-003"></a>

## FEAT-OPPORTUNITY-003 — Publikasi, pemirsa dan aturan tenggat

Sebelum menerbitkan peluang, penyusun memeriksa pemirsa, versi dan tenggat yang berlaku. Saat tenggat berubah, pelamar perlu dapat menelusuri aturan yang dipakai untuk responsnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Penerbit menyiapkan peluang"] --> B["Periksa versi, pemirsa dan aturan tenggat"]
  B --> C{"Syarat publikasi terpenuhi?"}
  C -->|Ya| D["Buka peluang untuk pemirsa tujuan"]
  C -->|Tidak| E["Tahan publikasi dan tampilkan kekurangan"]
```


Tujuan: Menerbitkan versi kebutuhan yang cukup jelas hanya kepada pemirsa yang sah, dengan aturan respons dan evaluasi terpisah.
Sumber: BP-06 §6.1, BP-08, BP-12, BP-13; BR-OPPORTUNITY-008, BR-OPPORTUNITY-010, BR-OPPORTUNITY-013; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 001/002; Identity untuk publisher; Capability untuk katalog; kebijakan DEC-006/007/013/016/017.
Akses/prasyarat. Penerbit berwenang pada pihak pemilik, kebutuhan dan versi terkait menurut aturan otoritas pemilik peluang. Untuk individu, periksa konteks mandiri dan hak publikasi. Untuk organisasi, periksa mandat publikasi. Hak menyusun draf tidak memberi hak publikasi. Kandidat hanya mendapat ringkasan atau detail sesuai izin, tanpa akses proyek.
Pemicu/layar/aksi: Detail draf → Tinjau publikasi → Pilih pemirsa → Tinjau aturan respons → Terbitkan; detail publikasi menampilkan versi, zona dan status penerimaan respons.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| publication_version, opportunity/criteria_refs, selection_method | Wajib saat publish; referensi revisi terkini dan minimum yang disahkan lengkap; blocker policy tidak dianggap lolos | Evaluator/publisher; kandidat hanya bagian seleksi yang diizinkan |
| audience_mode, audience_party_refs, field_visibility | Wajib; mode yang diaktifkan policy dan pihak spesifik bila terbatas; tidak default publik | Ringkasan terpisah dari bukti/komersial privat; perubahan pemirsa memakai007 |
| response_window, timezone, late_policy_ref, evaluation_schedule | Aturan jendela/zona wajib saat relevan; interval valid, cutoff bersumber waktu sistem; evaluasi bukan cutoff respons | Kandidat mendapat aturan yang diperlukan; tidak mengarang durasi/default |
| published_by/at, authority_ref, operation_id | Wajib dari sistem/otoritas efektif; unik untuk aksi logis | Audit internal; notifikasi tidak membuktikan acceptance |

Alur normal: (1) Publisher membuka pratinjau versi/pemirsa; (2) sistem memeriksa hak, minimum, kriteria/aplikabilitas, metode, izin detail dan policy waktu; (3) publisher menyetujui konteks yang ditampilkan; (4) commit memeriksa ulang sumber/hak/revisi dan menetapkan published; (5) discovery/notifikasi menerima rujukan berizin, detail tetap disaring saat dibaca.

Alternatif: Publikasi kepada pihak terpilih bila mode itu disahkan; tanpa cutoff numerik hanya boleh memakai model respons yang secara eksplisit ditetapkan policy, bukan menganggap tanpa batas. Setelah jendela respons habis, evaluasi yang sah dapat berjalan pada selection.

Gagal/pemulihan: Minimum/policy belum ada menahan draft dengan alasan; versi berubah memerlukan tinjau ulang; pembaca di luar audience ditolak tanpa menampilkan detail privat. Lewat tenggat tidak auto-close dan policy late-admission kosong tidak auto-terima/tolak tersembunyi.

Status: draft → published saja melalui gate. published → selection oleh evaluator berhak ketika mulai menilai006; bukan perubahan otomatis berdasarkan waktu. Lewat cutoff mengubah ketersediaan aksi respons sesuai policy, bukan status close.

Efek/notifikasi/audit/integrasi: Audit publikasi/versi/pemirsa/otoritas. Notifikasi minimum kepada pemirsa sah mengikuti O-04; jika indexing/delivery tertunda, UI menyatakan status itu dan tidak mengklaim publikasi hilang atau persetujuan kandidat. Pengiriman ulang tidak membuat publikasi ganda.

Batas/keputusan: DEC-016 minimum dan DEC-017 cutoff/late/extension belum final. Perluasan pemirsa setelah publish masuk007; undangan kerja tetap Join. O-01–05 berlaku; tidak ada grant/kontrak/pembayaran.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-009 | BR-OPPORTUNITY-010 | Given penerbit individu berwenang atas peluang sendiri atau penerbit organisasi memiliki mandat, kebijakan minimum lengkap dan draf masih terkini, When menerbitkan kepada pemirsa yang dipilih, Then status published, versi, pihak pemilik dan otoritas tersimpan. Pemirsa hanya melihat informasi yang disetujui. |
| AC-OPPORTUNITY-010 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-010 | Given actor admin tanpa otoritas publish atau minimum belum disahkan, When meminta Terbitkan, Then aksi ditolak/ditahan dengan alasan sesuai hak; draf tetap dan tidak masuk discovery publik. |
| AC-OPPORTUNITY-011 | BR-OPPORTUNITY-008 | Given kandidat di luar audience mengetahui ID peluang, When membuka detail atau lampiran lewat tautan langsung, Then akses ditolak tanpa isi privat, penawaran pesaing atau grant proyek. |
| AC-OPPORTUNITY-012 | BR-OPPORTUNITY-013 | Given cutoff respons T eksplisit dengan policy fixture t<T dan t>=T berbeda, When waktu sistem tepat T ketika seleksi masih berjalan, Then aksi respons mengikuti policy batas itu, tetapi evaluasi tidak auto-close; jam perangkat kandidat tidak dipakai. |
| AC-OPPORTUNITY-013 | BR-OPPORTUNITY-013, BR-OPPORTUNITY-010 | Given cutoff telah berlalu dan belum ada policy penerimaan terlambat, When respons terlambat/perpanjangan diminta, Then tampilkan needs-decision dan tahan aksi bergantung tanpa keputusan menerima/menolak tersembunyi. |
| AC-OPPORTUNITY-014 | BR-OPPORTUNITY-010 | Given publish sah sudah tersimpan tetapi notifikasi gagal, When publisher mencoba ulang aksi logis yang sama, Then satu versi publikasi tetap, status delivery dapat dicoba ulang dan tidak ada acceptance kandidat otomatis. |



### Penemuan peluang oleh penyedia

**Sumber dan fase.** BP-01/06/08/13 serta BR-OPPORTUNITY-008/010/013/014. Rancangan perluasan FEAT-OPPORTUNITY-003, bagian publikasi dan pemirsa. Daftar dan filter adalah opsi P1 yang menunggu DEC-003/013. Pilihan kanal dan pemberitahuan berbasis preferensi mengikuti DEC-009/013 dan opsi pilot.

**Aktor dan akses.** Individu menggunakan konteks mandiri. Wakil perusahaan menggunakan konteks organisasi dan hak baca yang sesuai. Hak melihat ringkasan, membaca detail, membuka lampiran, dan mengajukan diri diperiksa masing-masing. Saat konteks berganti, muat ulang daftar dan hapus detail yang sudah tidak berizin dari tampilan. Pemeriksaan hak berlaku sebelum memunculkan hasil, saran pencarian atau jumlah hasil, dan saat membuka detail serta mengirim respons.

| Layar atau tindakan | Data dan validasi | Hasil |
|---|---|---|
| Buka **Peluang kerja** | Konteks penyedia aktif, publikasi efektif, pemirsa saat ini, versi dan jendela pengajuan | Daftar peluang berizin yang masih menerima pengajuan. Ringkasan hanya memakai bidang yang disetujui untuk pemirsa. |
| Cari atau filter | Kata kunci pada bidang ringkasan berizin, kategori aktif, metode/lokasi. Gunakan waktu sistem untuk tenggat. Urutan awal terbaru dengan pengurut stabil saat waktu sama. | Daftar dan jumlah hasil dari himpunan berizin. Filter lokasi memberi label metode jarak jauh atau lokasi yang ditetapkan. Hasil kosong menawarkan penyesuaian filter. |
| Buka detail dan pilih **Ajukan minat** | Periksa kembali hak, versi publikasi dan jendela respons. FEAT-OPPORTUNITY-005 memeriksa konteks individu atau mandat perusahaan dan data pengajuan saat simpan. | Tampilkan detail sesuai hak. Jika peluang ditutup tetapi masih boleh dilihat, tampilkan status dan tahan pengajuan. Jika izin dicabut, tampilkan penolakan tanpa isi privat. |
| Terima pemberitahuan peluang baru, bila opsi diaktifkan | Preferensi penyedia, kanal yang disetujui, izin pemirsa saat kirim, referensi peluang dan versi, kunci deduplikasi | Kirim ringkasan minimum hanya untuk pemirsa yang sah. Periksa ulang hak saat tautan dibuka. Catat hasil pengiriman. Kegagalan dapat dicoba ulang sesuai kebijakan tanpa pengiriman ganda atau respons otomatis. |

**Alur normal.** Penyedia membuka daftar, menyaring kategori, membuka detail, dan mengirim minat. Hanya pengiriman respons yang membuat rekaman kandidat. Publikasi, pilihan kandidat, partisipasi proyek, dan akses proyek tetap ditentukan oleh tindakan masing-masing. **Alur alternatif.** Penyedia dapat membuka undangan atau tautan berizin tanpa melewati daftar. Jika filter terlalu sempit, penyedia dapat mengubahnya. **Alur gagal.** Jika sumber izin tidak tersedia, tahan pembacaan yang bergantung dan tampilkan status pemuatan atau galat yang sesuai. Indeks terlambat tidak menjadi alasan untuk menampilkan data dari pemirsa lama. Catat aksi, versi dan alasan penolakan sesuai aturan audit. Hindari mencatat isi privat di log.

| Varian uji | Given | When | Then |
|---|---|---|---|
| AC-OPPORTUNITY-009 · penemuan | Peluang diterbitkan untuk pemirsa yang mencakup penyedia dan masih terbuka | Penyedia menyaring daftar dan membuka detail | Peluang yang cocok muncul satu kali dalam konteks tersebut. Detail mengikuti izin. Hasil pencarian tidak menetapkan kelayakan. |
| AC-OPPORTUNITY-011 · perubahan izin | Akun melihat peluang dari konteks organisasi A, kemudian beralih ke konteks lain atau izin A dicabut | Akun memuat daftar, membuka tautan lama atau memeriksa jumlah hasil | Peluang tidak muncul untuk pemirsa yang kini tidak berhak, termasuk pada jumlah, saran, dan detail. |
| AC-OPPORTUNITY-013 · perubahan status | Peluang terlihat ketika jendela respons masih terbuka, lalu ditutup atau tenggat terlewati | Penyedia membuka detail atau mencoba mengirim respons dari tab lama | Pengajuan ditahan berdasarkan versi dan waktu efektif. Jika detail masih berizin, status yang tepat ditampilkan tanpa membuat respons. |
| AC-OPPORTUNITY-021/022 · tindakan dari daftar | Profesional mandiri atau wakil perusahaan yang berwenang menemukan peluang. Varian negatif memakai anggota tanpa mandat pengajuan. | Aktor membuka detail dan mengirim pengajuan | Pengajuan sah mencatat pihak, aktor, konteks dan versi yang tepat. Anggota tanpa mandat ditolak walaupun bisa membaca peluang. |
| AC-OPPORTUNITY-014 · pemberitahuan opsional | Pemberitahuan diaktifkan dan pengiriman perlu diulang atau izin dicabut sebelum pengiriman ulang | Sistem memproses versi publikasi yang sama | Pengiriman yang masih sah mengikuti kunci deduplikasi. Penerima yang kehilangan izin tidak memperoleh ringkasan baru. Pengiriman tidak membuat respons atau akses. |

<a name="alur-feat-opportunity-004"></a>

## FEAT-OPPORTUNITY-004 — Pencarian, sumber kandidat dan perbandingan

Koordinator membandingkan kandidat pada paket dan kriteria yang sama. Untuk setiap pembanding, periksa sumber informasi dan hak untuk melihat bukti di baliknya.

**Alur fitur**

```mermaid
flowchart TD
  A["Evaluator mencari kandidat"] --> B["Bandingkan sumber pada paket yang sama"]
  B --> C{"Bukti pembanding tersedia dan berizin?"}
  C -->|Ya| D["Tampilkan perbandingan bersumber"]
  C -->|Tidak| E["Tandai data yang belum dapat dinilai"]
```


Tujuan: Menemukan calon penyedia dengan alasan relevansi/gap, lalu membandingkan preferensi hanya pada kandidat layak dan basis yang sebanding.
Sumber: BP-03, BP-05, BP-06 §6.1, BP-13, BP-17; BR-OPPORTUNITY-004, BR-OPPORTUNITY-005, BR-OPPORTUNITY-006, BR-OPPORTUNITY-007, BR-OPPORTUNITY-008, BR-OPPORTUNITY-026; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 001–003/006 untuk kebutuhan dan hasil kelayakan; SPEC-CAPABILITY fitur003/004/007/009; Identity; DEC-014/015/016/018.
Akses/prasyarat: Pemilik kebutuhan/evaluator dengan hak baca sumber/tujuan seleksi. Kandidat melihat peluang berizin, bukan query internal, daftar pesaing atau harga yang tidak dibagikan. Operasi hanya kasus yang ditugaskan.
Pemicu/layar/aksi: Tab Cari kandidat → filter kategori/lokasi/lingkup → hasil bersumber → detail penawaran → Simpan kandidat → Bandingkan; baris eksplorasi dan eligible diberi label berbeda.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| query, opportunity_version, package_ref, filters | Konteks kebutuhan/paket wajib; filter hanya atribut berizin dan kategori versi sah | Query internal sesuai scope; kosong bukan semua penyedia memenuhi |
| provider_id, offering_id/version, source_refs, discovered_at | Wajib pada kandidat tersimpan; beberapa sumber boleh tertaut pada identitas sama | Dedup berdasarkan ID yang sah, tidak menggabungkan nama mirip |
| eligibility_ref/validity, relevance_reasons, gaps | Wajib label hasil bila ada; bila belum dinilai tampilkan belum dievaluasi, bukan eligible | Tidak menyimpulkan reputasi buruk dari gap/unknown |
| comparison_values, unit/basis/currency/period/timezone, pool_refs | Nilai opsional; basis wajib bila dibandingkan; konversi hanya policy disahkan | Tidak memakai privat sebagai sinyal tersembunyi; pool sama tidak menambah supply independen |

Alur normal: (1) evaluator memilih versi/paket/filter; (2) sistem membaca profil/penawaran berizin dan menampilkan alasan/gap; (3) simpan kandidat dengan sumber dan identitas stabil; (4) tampilkan hasil evaluasi006 yang current bila tersedia; (5) perbandingan preferensi hanya untuk eligible, menyajikan komponen/basis/sumber; (6) evaluator menyimpan catatan perbandingan dan alasan tanpa auto-winner.

Alternatif: Mitra dikenal dimasukkan sebagai sumber tambahan pada provider yang sama, tetap melewati evaluasi. Offering berbeda tetap terpisah pada lingkup penawaran, dengan provider/pool sama dikenali. Kandidat unknown dapat disimpan untuk klarifikasi, bukan dimasukkan ke ranking eligible.

Gagal/pemulihan: Hasil kosong menunjukkan tidak ditemukan pada query/akses/waktu ini, bukan bukti supply tidak ada. Basis tak sebanding atau harga privat menampilkan tidak dapat dibandingkan; tidak menormalisasi diam-diam. Izin dicabut menghilangkan nilai dari baca/perbandingan baru.

Status: Pencarian tidak mengubah lifecycle peluang/candidate eligibility. Referensi kandidat ditemukan/tersimpan berbeda dari shortlist008 dan selected. Membaca profil bukan reservasi kapasitas.

Efek/notifikasi/audit/integrasi: Audit query relevan/penyimpanan sumber/perbandingan dengan metadata aman; tidak perlu notifikasi kandidat hanya karena profil dilihat. Handoff ke005/006/008 berupa referensi berizin. O-01–05; loading belum berarti hasil nol, error sumber diberi label parsial.

Batas/keputusan: Perbandingan P1 transparan tanpa skor universal, bobot rekaan atau AI. Metode urutan/tie DEC-018 tetap terbuka; kapasitas perlu konfirmasi lagi sebelum komitmen.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-015 | BR-OPPORTUNITY-006 | Given provider B ditemukan lewat search dan sumber mitra dikenal dengan offering identik, When menyimpan kedua sumber, Then satu provider/lingkup kandidat dengan dua provenance; nama mirip provider lain tidak digabung. |
| AC-OPPORTUNITY-016 | BR-OPPORTUNITY-004, BR-OPPORTUNITY-005 | Given hasil eksplorasi memuat kandidat belum dievaluasi dan kandidat eligible current, When membuka perbandingan preferensi, Then hanya kelompok eligible dibandingkan; kandidat eksplorasi tetap berlabel gap dan dapat diminta klarifikasi. |
| AC-OPPORTUNITY-017 | BR-OPPORTUNITY-007 | Given dua kandidat memakai unit/periode/mata uang berbeda tanpa konversi disahkan dan satu harga tidak dibagi, When membandingkan, Then basis tak setara ditandai; tidak ada konversi, harga nol atau label termurah dari data kosong. |
| AC-OPPORTUNITY-018 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-026 | Given nilai privat tidak diizinkan untuk evaluator/tujuan seleksi, When mencari, mengurutkan atau meminta alasan relevansi, Then nilai itu tidak ditampilkan maupun dipakai sebagai sinyal tersembunyi; akses snapshot tidak menjadi jalan pintas. |
| AC-OPPORTUNITY-019 | BR-OPPORTUNITY-006, BR-OPPORTUNITY-007 | Given dua offering memakai satu pool bersama yang diketahui, When meninjau supply/kapasitas untuk paket sama, Then offering tetap dapat dilihat tetapi kapasitas pool tidak dijumlah ganda atau dianggap reservasi. |
| AC-OPPORTUNITY-020 | BR-OPPORTUNITY-026, BR-OPPORTUNITY-005 | Given dua kandidat layak seri pada komponen preferensi yang tersedia, When meminta rekomendasi P1, Then komponen/gap dan alasan terlihat; perlu keputusan manusia berwenang, tanpa pemenang otomatis atau skor AI rekaan. |



<a name="alur-feat-opportunity-005"></a>

## FEAT-OPPORTUNITY-005 — Respons/minat kandidat dan perbaikannya

Kandidat menyatakan minat pada paket tertentu dan dapat memperbaiki respons sesuai aturan. Penilai perlu melihat versi respons yang sedang dinilai serta perbaikan yang masuk kemudian.

**Alur fitur**

```mermaid
flowchart TD
  A["Kandidat mengirim atau merevisi minat"] --> B["Cocokkan target, versi dan tenggat"]
  B --> C{"Respons masih dapat diterima?"}
  C -->|Ya| D["Catat versi respons kandidat"]
  C -->|Tidak| E["Tampilkan alasan respons tertahan"]
```


Tujuan: Mencatat respons yang jelas pihak, versi dan lingkupnya, dengan perbaikan/penarikan yang dapat ditelusuri.
Sumber: BP-06 §6.1, BP-06 §6.2, BP-08, BP-12; BR-OPPORTUNITY-013, BR-OPPORTUNITY-014, BR-OPPORTUNITY-015, BR-OPPORTUNITY-024; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 003 untuk aturan respons; Identity representasi/profesional; Capability offering/izin; 007 dampak perubahan; Join/Agreement untuk komitmen; DEC-006/015/017.
Akses/prasyarat: Profesional atas dirinya atau wakil organisasi dengan otoritas merespons. Anggota organisasi tidak otomatis boleh mewakili. Evaluator membaca respons hanya dalam scope seleksi dan tidak mengedit jawaban kandidat.
Pemicu/layar/aksi: Detail peluang berizin → Nyatakan minat/Buat respons → editor respons → Kirim → Riwayat/Perbaiki/Tarik; tampilan sendiri berbeda dari catatan evaluator.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| response_id/version, provider_party, actor/authority, opportunity/criteria_version | Wajib saat submit; professional boleh self tanpa organisasi fiktif; versi harus diakui kandidat | Pihak pemilik respons/evaluator sah; bukan semua anggota jaringan |
| offering_ref/version, package_scope, exclusions, schedule/capacity | Lingkup dan pernyataan relevan wajib; offering opsional untuk minat awal jika policy mengizinkan, gap eksplisit | Minat awal tidak dianggap respons lengkap atau kontrak |
| evidence_refs/consents, commercial_terms/basis | Opsional bila syarat tidak meminta; jika wajib untuk menilai, yang kosong tetap gap/unknown; izin tujuan diperiksa | Komersial hanya pihak yang berhak; penawaran pesaing tidak tersedia |
| submitted_at, admission_basis, replaces_version, withdrawal_reason, operation_id | Waktu/ID sistem wajib saat mutasi; reason wajib saat menarik menurut usulan; admission exception butuh dasar sah | Riwayat versi immutable sesuai retensi/hak; waktu perangkat tidak menentukan cutoff |

Alur normal: (1) kandidat memilih party dan versi kebutuhan; (2) sistem mengecek hak/jendela; (3) kandidat mengisi lingkup, pengecualian dan rujukan bukti berizin; (4) pratinjau gap/komersial yang dibagi; (5) kirim memeriksa hak, versi, waktu dan operation_id lalu submitted; (6) evaluator menerima rujukan respons, bukan konfirmasi lolos.

Alternatif: Perbaiki submitted membuat versi tertaut dan menandai evaluasi terkait needs-review; versi yang pernah dinilai tetap histori. Tarik draf/submitted sesuai policy, hentikan pertimbangan yang bergantung; jika telah ada hubungan aktif, arahkan dampak ke Join/Agreement tanpa membatalkan kontrak otomatis.

Gagal/pemulihan: Konteks party salah, hak hilang atau payload invalid ditolak; ketidaklengkapan bukti yang policy membolehkan tetap jelas unknown, tidak disulap lulus. Late admission tanpa policy ditahan. Kebutuhan berubah sebelum commit perlu tinjau versi baru, tidak diam-diam merespons versi berbeda.

Status: draft → submitted; submitted → submitted versi penerus; draft/submitted → withdrawn. Error/retry tidak membuat respons ganda; withdrawn tidak bisa dipakai memilih pada008. UI empty/loading/success/error/access/conflict/retry mengikuti O-03.

Efek/notifikasi/audit/integrasi: Audit submit/versi/tarik beserta dasar waktu/otoritas; notifikasi minimum ke evaluator atau pemilik respons relevan. Perubahan/penarikan menginvalidasi penggunaan evaluasi terkait. Tidak membuat grant, reservasi, acceptance atau pembayaran.

Batas/keputusan: Policy minat minimal, periode edit/tarik/late belum disahkan DEC-016/017. Respons bukan penerimaan peran/ketentuan Join atau kontrak Agreement.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-021 | BR-OPPORTUNITY-014 | Given profesional D berwenang merespons diri dan versi/jendela valid, When mengirim lingkup, pengecualian dan bukti yang boleh dibagi, Then submitted merekam party/actor/versi/waktu dan tidak membuat organisasi fiktif, kontrak atau akses proyek. |
| AC-OPPORTUNITY-022 | BR-OPPORTUNITY-014, BR-OPPORTUNITY-024 | Given anggota B tanpa mandat merespons sebagai organisasi B, When mengirim respons, Then ditolak tanpa respons baru dan tanpa bocoran respons anggota/organisasi lain. |
| AC-OPPORTUNITY-023 | BR-OPPORTUNITY-015 | Given respons v1 telah dievaluasi dan edit diizinkan, When kandidat mengirim perbaikan, Then v2 tertaut v1, evaluasi terdampak needs-review dan jawaban v1 tidak ditimpa. |
| AC-OPPORTUNITY-024 | BR-OPPORTUNITY-015 | Given kandidat boleh menarik respons namun sudah memiliki kontrak terpisah, When menarik respons, Then respons withdrawn, pertimbangan seleksi yang bergantung dihentikan dan kontrak/proyek tetap mengikuti Join/Agreement. |
| AC-OPPORTUNITY-025 | BR-OPPORTUNITY-013 | Given respons tiba setelah cutoff dan policy exception belum ditetapkan, When kandidat mengirim atau mengganti jam perangkat, Then submit ditahan dengan status/alasan jelas; waktu sistem dipakai dan seleksi tidak auto-close. |
| AC-OPPORTUNITY-026 | BR-OPPORTUNITY-024 | Given submit sudah commit tetapi koneksi putus sebelum UI menerima hasil, When mengirim ulang operation_id/payload sama, Then hasil respons yang sama dikembalikan tanpa duplikat; payload berbeda dengan ID sama menjadi konflik. |



<a name="alur-feat-opportunity-006"></a>

## FEAT-OPPORTUNITY-006 — Klarifikasi, bukti dan penilaian kelayakan

Jika bukti syarat wajib belum jelas, evaluator meminta klarifikasi. Catat apakah syarat terpenuhi, gagal, atau belum diketahui beserta alasan dan bukti pada versi tersebut.

**Alur fitur**

```mermaid
flowchart TD
  A["Evaluator memeriksa bukti wajib"] --> B["Nilai tiap syarat pada versi kriteria"]
  B --> C{"Semua syarat wajib terbukti terpenuhi?"}
  C -->|Ya| D["Catat kandidat layak pada paket ini"]
  C -->|Tidak| E["Catat syarat gagal atau minta klarifikasi"]
```


Tujuan: Menghasilkan penilaian per syarat yang bersumber dan terbatas versi/paket, serta meminta informasi yang diperlukan tanpa menganggap diam sebagai persetujuan.
Sumber: BP-06 §6.1, BP-07, BP-10, BP-12; BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-008, BR-OPPORTUNITY-009, BR-OPPORTUNITY-012, BR-OPPORTUNITY-016; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 002 kriteria, 004/005 kandidat/respons, Capability/Trust sumber berizin, Identity evaluator; DEC-005/007/014–016.
Akses/prasyarat: Evaluator bermandat hanya pada kebutuhan/paket yang ditugaskan; kandidat menjawab pertanyaan milik party/objeknya sendiri dan mengizinkan data yang memang berhak dibagi. Hak baca bukti diperiksa pada baca dan simpan penilaian.
Pemicu/layar/aksi: Tab Evaluasi → matriks wajib → Buka sumber → Nilai/beri alasan → Minta klarifikasi → Jawaban → Tinjau ulang → Simpan evaluasi; ringkasan preferensi terpisah.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| evaluation_id/version, candidate/response/offering_refs, opportunity/criteria_version, package/subject | Wajib; semua referensi eksplisit; tidak menilai seluruh tim dari satu anggota | Catatan internal evaluator; ringkasan ke kandidat sesuai hak |
| criterion_id, applicability/basis/authority, result, evidence_refs/versions, consent_refs, reason | Wajib untuk penilaian; result meets/fails/unknown hanya untuk berlaku; not-set memblokir kesimpulan; alasan/sumber wajib | Tidak menyimpan isi privat ke alasan publik; ekuivalensi perlu dasar sah |
| clarification_id, target_party, object/version, question, purpose, answer_refs | Pertanyaan/target/tujuan wajib saat meminta; jawaban opsional sampai answered; hanya data relevan | Kandidat tidak mendapat pertanyaan/berkas pesaing; izin per tujuan |
| assessed_at/by, aggregate, validity, review_causes | Sistem merekam waktu/actor; aggregate mengikuti himpunan wajib sah; validity current/needs-review terpisah | Snapshot historis bukan izin baca selamanya; unknown bukan reputasi buruk |

Alur normal: (1) evaluator memulai selection bila published dan berhak; (2) memuat kriteria/sumber berizin pada versi/paket; (3) menetapkan applicability sah dan hasil dengan sumber/alasan; (4) gap memicu klarifikasi terbatas; (5) target menjawab bila berhak; (6) evaluator menilai ulang syarat terkait, menghitung agregat dan menyimpan revisi current hanya jika basis/izin masih valid.

Alternatif: Bukti ekuivalen diterima jika policy/dasar/otoritas jelas. Tidak ada fails tetapi unknown → needs-information; fails → ineligible; semua wajib berlaku meets dan himpunan lengkap sah → eligible. Himpunan wajib kosong menunggu policy, bukan pass.

Gagal/pemulihan: Bukti jelas kedaluwarsa terhadap syarat aktif → fails; bukti tidak terbaca/tak berizin/tidak cukup → unknown dengan alasan aman. Klarifikasi terkirim/diam/gagal kirim tetap requested. Hak atau versi berubah saat simpan menahan current dan memerlukan review, tanpa membuka bukti dari cache.

Status: published → selection pada mulai evaluasi sah; evaluation current ↔ needs-review melalui penilaian ulang sah; result terpisah. Klarifikasi requested → answered/cancelled oleh target/peminta yang berhak dengan alasan; cancelled tidak menghapus pertanyaan historis atau membuktikan syarat. Delivery gagal tetap requested. Jawaban tidak otomatis membuat semua meets.

Efek/notifikasi/audit/integrasi: Audit sumber/otoritas/versi/hasil dan permintaan/jawaban; notifikasi pertanyaan ke target sah dan jawaban ke evaluator sesuai O-04. Penilaian tidak memberikan label verified universal; hanya scope kebutuhan/paket. O-01–05 dan UI umum berlaku.

Batas/keputusan: Checklist bukti/retensi/Trust final belum ada; tidak memalsukan verifikasi atau inferensi AI. Catatan alasan kandidat tidak berisi data pesaing/rahasia. Join tetap perlu persetujuan terpisah.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-027 | BR-OPPORTUNITY-003, BR-OPPORTUNITY-004 | Given set wajib lengkap sah berisi seluruh meets pada versi/paket dan bukti berizin, When evaluator menyimpan penilaian, Then aggregate eligible current hanya pada basis itu, dengan sumber/alasan/waktu; tidak menjadi verified universal. |
| AC-OPPORTUNITY-028 | BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-012 | Given ada satu fails atau unknown tanpa fails, When evaluator mencoba override menjadi eligible tanpa bukti/perubahan sah, Then ditolak; aggregate ineligible atau needs-information tetap dan preferensi tidak menutup gap. |
| AC-OPPORTUNITY-029 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-009 | Given izin bukti dicabut atau response_version berubah sesudah layar dimuat, When menyimpan evaluasi atau membaca snapshot, Then tidak menyimpan current pada basis lama, tandai needs-review dan cegah baca privat baru. |
| AC-OPPORTUNITY-030 | BR-OPPORTUNITY-016 | Given klarifikasi requested tetapi pengiriman gagal atau target diam, When meninjau status, Then tetap requested dengan delivery terpisah; tidak ada jawaban tersirat, meets otomatis atau skor buruk. |
| AC-OPPORTUNITY-031 | BR-OPPORTUNITY-016, BR-OPPORTUNITY-009, BR-OPPORTUNITY-003 | Given target sah menjawab pertanyaan sertifikat dengan sumber berizin, When evaluator menilai ulang, Then hanya syarat terkait ditinjau dengan versi jawaban; bukti expired jelas menghasilkan fails sedangkan tak cukup unknown. |
| AC-OPPORTUNITY-032 | BR-OPPORTUNITY-004, BR-OPPORTUNITY-012 | Given semua wajib ditandai not-applicable tanpa dasar/otoritas atau policy himpunan kosong belum ada, When menghitung kelayakan, Then eligible tidak diberikan; gap applicability/policy eksplisit sampai keputusan sah tersedia. |



<a name="alur-feat-opportunity-007"></a>

## FEAT-OPPORTUNITY-007 — Versi kebutuhan, perubahan dan dampak seleksi

Jika kebutuhan berubah sesudah kandidat merespons, identifikasi penilaian yang memakai versi lama. Periksa dampak perubahan sebelum menggunakan kembali daftar kandidat.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik mengubah kebutuhan"] --> B["Bandingkan versi dan daftar kandidat terdampak"]
  B --> C{"Perubahan memengaruhi evaluasi?"}
  C -->|Ya| D["Tandai penilaian untuk ditinjau ulang"]
  C -->|Tidak| E["Pertahankan rujukan dan riwayat keputusan"]
```


Tujuan: Mengubah kebutuhan/aturan secara dapat ditelusuri tanpa menimpa basis evaluasi atau menguntungkan kandidat diam-diam.
Sumber: BP-08, BP-09, BP-12, BP-16; BR-OPPORTUNITY-009, BR-OPPORTUNITY-011, BR-OPPORTUNITY-012, BR-OPPORTUNITY-022, BR-OPPORTUNITY-024; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 001–006 sumber aktif; 008 keputusan; Identity otoritas perubahan; DEC-007/017/018.
Akses/prasyarat: Pengusul perubahan punya hak usul; approver punya mandat jenis perubahan/paket. Evaluator hanya menilai dampak dalam scope. Semua kandidat dengan lingkup setara mengikuti versi yang sama; akses catatan internal tetap dibatasi.
Pemicu/layar/aksi: Detail versi → Usulkan perubahan → Bandingkan sebelum/sesudah → Daftar dampak → Ajukan → Approve/Tolak → Pantau review/notifikasi; riwayat read-only menurut hak.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| change_id, base_version, diff_fields, reason, proposer | Wajib; referensi base terkini saat commit; alasan konkret tanpa isi privat berlebihan | Internal pengusul/reviewer; ringkasan kandidat sesuai pemirsa |
| affected_packages/candidates/evaluations/decisions, materiality/policy_ref | Wajib kajian dampak; klasifikasi belum ditentukan jadi blocker approval yang bergantung | Tidak mengubah syarat hanya satu kandidat dalam scope setara |
| approval_ref/authority, effective_version/time, communication_refs | Approval wajib untuk perubahan material menurut policy; versi/waktu dari sistem | Pesan terkirim bukan persetujuan perubahan; scope pemirsa tetap diperiksa |
| rescinded_decision_ref, reassessment_tasks, operation_id | Opsional bila relevan; mandatory jika mencabut approved sebelum close; tugas review berobjek/versi | Keputusan lama tetap histori; contract aktif dimiliki Join/Agreement |

Alur normal: (1) usul dari base version dengan alasan; (2) sistem merinci perubahan kriteria/paket/waktu/komersial dan basis yang terdampak; (3) reviewer menilai kesetaraan, pemirsa dan kebutuhan persetujuan; (4) approver menyetujui versi baru dengan hak terkini; (5) evaluasi/keputusan terdampak ditahan dari penggunaan baru sampai review; (6) pihak relevan mendapat pemberitahuan aman dan evaluator melakukan006 ulang.

Alternatif: Perubahan kosmetik hanya boleh memakai jalur ringan jika definisi minor dan otoritas telah disahkan; tidak menebak klasifikasi. Approved decision dapat rescinded sebelum closed menurut policy, lalu kembali selection dengan rujukan; usul ditolak menyimpan alasan tanpa mengganti versi efektif.

Gagal/pemulihan: Base stale atau hak dicabut menolak commit; perubahan yang bermaksud meloloskan favorit tidak melewati approval/equal treatment. Closed tidak diedit sebagai putaran baru; kebutuhan lanjut dibuat ID baru tertaut009. Kebijakan dampak/pemberitahuan belum ada menahan tindakan bergantung.

Status: Usulan proposed → approved/rejected sebagai dimensi perubahan; versi efektif lama sampai approval sah. Evaluasi affected → needs-review; approved decision → rescinded hanya sebelum closed dan setelah approval yang diperlukan; decision → selection. Tidak ada rewrite closed/history.

Efek/notifikasi/audit/integrasi: Audit diff, otoritas, alasan, dampak dan sumber; notifikasi perubahan hanya pihak terdampak sesuai izin. Kegagalan delivery ditampilkan/diulang tanpa mengulang perubahan. Handoff yang belum terlaksana memakai basis terbaru sah; perubahan kontrak aktif diarahkan ke Join/Agreement.

Batas/keputusan: Material/minor, waktu efektif, admission exception dan review kewajiban DEC-017/018 tetap OPEN. O-01–05 berlaku, tidak menganggap perubahan tersimpan sebagai persetujuan kandidat atas kontrak.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-033 | BR-OPPORTUNITY-011, BR-OPPORTUNITY-009 | Given usulan perubahan syarat/jadwal dari base terkini disetujui mandat yang tepat, When menerapkan perubahan, Then versi baru, diff dan dampak tersimpan; evaluasi terkait needs-review dan pihak relevan mendapat rujukan aman. |
| AC-OPPORTUNITY-034 | BR-OPPORTUNITY-012, BR-OPPORTUNITY-011 | Given evaluator hendak melonggarkan wajib hanya untuk kandidat favorit, When menerapkan edit langsung tanpa approval/aturan setara, Then ditolak, versi efektif tetap dan percobaan tercatat sesuai audit. |
| AC-OPPORTUNITY-035 | BR-OPPORTUNITY-009, BR-OPPORTUNITY-024 | Given dua pengusul membaca base v1 dan perubahan pertama menghasilkan v2, When pengusul kedua menyimpan dari v1, Then konflik ditampilkan untuk rekonsiliasi, tidak menimpa v2 atau membuat evaluasi current palsu. |
| AC-OPPORTUNITY-036 | BR-OPPORTUNITY-022 | Given keputusan approved belum closed dan rescind punya otoritas/policy sah, When mencabut keputusan, Then keputusan lama rescinded tertaut, peluang kembali selection dan bukan winner baru otomatis. |
| AC-OPPORTUNITY-037 | BR-OPPORTUNITY-022, BR-OPPORTUNITY-011 | Given peluang closed-selected atau kontrak terkait sudah aktif, When mencoba membuka ulang/edit untuk mengganti tanggung jawab, Then closed tetap historis; pencarian baru tertaut atau perubahan Join/Agreement diperlukan, kontrak tidak auto-batal. |
| AC-OPPORTUNITY-038 | BR-OPPORTUNITY-024, BR-OPPORTUNITY-011 | Given perubahan sah tersimpan dan notifikasi gagal, When mengulang aksi/pengiriman, Then satu versi efektif tetap, pengiriman diulang terpisah tanpa approval ganda atau membocorkan diff privat. |



<a name="alur-feat-opportunity-008"></a>

## FEAT-OPPORTUNITY-008 — Shortlist, persetujuan keputusan dan paket

Pemilih mencatat alasan memasukkan kandidat ke daftar pendek untuk paket tertentu. Keputusan itu menjadi bahan undangan, sementara persetujuan ikut serta dicatat pada tahap Join.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilih mengusulkan daftar pendek"] --> B["Periksa alasan, mandat dan dasar penilaian"]
  B --> C{"Keputusan seleksi disahkan?"}
  C -->|Ya| D["Simpan pilihan beserta alasan"]
  C -->|Tidak| E["Tahan penerusan sebagai pilihan final"]
```


Tujuan: Memisahkan kandidat yang dipantau, usulan pilihan dan keputusan yang benar-benar disahkan untuk paket tertentu.
Sumber: BP-04, BP-06 §6.1, BP-08, BP-09, BP-11; BR-OPPORTUNITY-005, BR-OPPORTUNITY-017, BR-OPPORTUNITY-018, BR-OPPORTUNITY-019, BR-OPPORTUNITY-026; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 004 discovery, 006 evaluasi current, 007 dampak, Identity mandat approver; DEC-006/014/016/018.
Akses/prasyarat: Evaluator boleh menyimpan shortlist/usul. Pemberi keputusan dapat memilih sesuai otoritas efektif atas pihak pemilik, kebutuhan, paket dan anggaran serta kebijakan konflik atau kuorum yang berlaku. Untuk individu, periksa konteks mandiri dan hak memilih pada peluang sendiri. Jabatan/admin/paket berbayar bukan otoritas keputusan.
Pemicu/layar/aksi: Tab Seleksi → Shortlist berlabel → Bandingkan eligible → Usulkan pilihan per paket → Tinjau approval → Approve/Tolak → Ringkasan keputusan dan gap Join.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| shortlist_ref, candidate_party/offering, package_ref, eligibility_ref/validity, label | Wajib untuk shortlist; label current eligible/ineligible/needs-information/belum dievaluasi sesuai sumber | Catatan internal; tidak otomatis mengirim tawaran atau grant |
| proposal_id/version, proposed_party/scope, rationale, preference_components/gaps | Wajib saat usul; alasan tersumber, gap terlihat; informasi privat mengikuti izin | Preferensi tidak menutup wajib; tie bukan auto-winner |
| mandatory_checks, shared_criteria, subject_refs, pool_checks | Wajib saat approve untuk semua paket/lingkup; shared capacity/basis harus jelas | Sertifikat per anggota tidak dipinjam; pool sama tidak digandakan |
| decision_id/status, approver/authority, policy/quorum/conflict_refs, basis_versions, operation_id | Wajib saat keputusan; policy yang diperlukan belum ada menahan approve | Approved berbeda dari proposed; satu keputusan efektif per cakupan sesuai policy tanpa winner duplikat |

Alur normal: (1) evaluator menambahkan kandidat berlabel ke shortlist; (2) hanya eligible current masuk perbandingan preferensi; (3) usul menjelaskan pilihan/paket, sumber dan tie/gap; (4) approver memeriksa hak, wajib/izin/versi, lingkup bersama, kapasitas, kuorum/konflik; (5) approve sah menghasilkan keputusan efektif dan peluang decision; (6) ringkasan menyatakan selected belum Join aktif.

Alternatif: Kandidat needs-information/ineligible boleh disimpan untuk tindak lanjut dengan label jelas, bukan layak. Evaluator dapat menarik referensi shortlist dengan alasan tanpa menghapus penilaian/keputusan. Approver menolak usulan dengan alasan dan peluang tetap selection. Tie memakai alasan manusia menurut policy, tidak menambahkan bobot tersembunyi.

Gagal/pemulihan: Ada fails/unknown, basis needs-review, response withdrawn, izin hilang, kuorum/otoritas tak cukup atau multi-paket belum punya policy → tahan approval. Dua approval bersaing memeriksa revisi/cakupan efektif agar tidak menghasilkan winner tumpang tindih.

Status: Shortlist reference active/withdrawn terpisah dari eligibility; proposal proposed → approved/rejected. selection → decision hanya setelah keputusan sah; perubahan/rescind lewat007. Tidak menetapkan Join active/kerja selesai/hasil diterima/pembayaran.

Efek/notifikasi/audit/integrasi: Audit pemilihan/alasan/versi/otoritas/paket. Notifikasi internal approver/usul; kandidat hanya ringkasan pilihan yang boleh dibagi, bukan penawaran pesaing. Handoff009 memerlukan keputusan approved yang masih efektif.

Batas/keputusan: DEC-018 otoritas/kuorum/tie/konflik/multi-paket belum approved; fixture policy pada AC adalah prasyarat uji, bukan keputusan bisnis baru. O-01–05 berlaku; tidak ada AI/skor universal/auto-winner.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-039 | BR-OPPORTUNITY-017 | Given kandidat needs-information disimpan untuk klarifikasi, When menambahkannya ke shortlist, Then label gap tetap dan tidak dihitung eligible, selected atau diberi akses proyek. |
| AC-OPPORTUNITY-040 | BR-OPPORTUNITY-018 | Given usulan kandidat eligible current disetujui oleh pemilik individu yang berwenang atau wakil organisasi bermandat dengan seluruh syarat efektif, When approve pilihan per paket, Then decision approved tersimpan dengan alasan/basis/otoritas; peluang decision, kandidat belum Join aktif. |
| AC-OPPORTUNITY-041 | BR-OPPORTUNITY-005, BR-OPPORTUNITY-018 | Given kandidat dikenal atau harga terbaik tetapi satu wajib fails/unknown, When approve pilihan, Then ditolak/ditahan walau preferensi tinggi atau langganan berbayar; tidak ada override tanpa dasar. |
| AC-OPPORTUNITY-042 | BR-OPPORTUNITY-019 | Given tiap anggota memerlukan sertifikat dan dua paket berbagi pool, When memilih kombinasi yang memakai sertifikat anggota lain atau menjumlah pool sama, Then approve ditahan sampai kriteria tiap subjek dan kapasitas bersama sah; tidak meminjam/menggandakan. |
| AC-OPPORTUNITY-043 | BR-OPPORTUNITY-026, BR-OPPORTUNITY-018 | Given perbandingan seri dan policy/alasan tie atau kuorum wajib belum tersedia, When meminta pemenang otomatis, Then tidak menetapkan winner; tampilkan keputusan yang diperlukan dan komponen yang boleh diketahui. |
| AC-OPPORTUNITY-044 | BR-OPPORTUNITY-018 | Given evaluator hanya punya hak usul atau respons telah withdrawn/basis needs-review sebelum approve, When menyetujui keputusan, Then hak/basis diperiksa ulang dan approval ditolak; usulan tidak berubah menjadi selected. |



<a name="alur-feat-opportunity-009"></a>

## FEAT-OPPORTUNITY-009 — Serah terima Join dan penutupan peluang

Saat pilihan mitra diteruskan, kirim rujukan kandidat, paket dan keputusan yang sah. Koordinator dapat menutup peluang sambil tetap menelusuri apakah calon peserta menanggapi undangan.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator meneruskan pilihan"] --> B["Cocokkan kandidat, paket dan keputusan"]
  B --> C{"Dasar undangan masih berlaku?"}
  C -->|Ya| D["Serahkan rujukan ke Join"]
  C -->|Tidak| E["Tahan undangan dan periksa perubahan"]
```


Tujuan: Meneruskan pilihan sah ke proses pembentukan partisipasi dan menutup pencarian dengan alasan yang tidak menyamakan selected dengan active.
Sumber: BP-06 §6.2, BP-08, BP-09, BP-13; BR-OPPORTUNITY-015, BR-OPPORTUNITY-020, BR-OPPORTUNITY-021, BR-OPPORTUNITY-022; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: 005 penarikan, 007 perubahan, 008 approved; kontrak Join/Agreement belum final; Identity; DEC-007/010/017/018.
Akses/prasyarat: Otoritas handoff/close pada peluang dan pihak penerima data sesuai izin. Kandidat menerima hanya ruang lingkup dan informasi seleksi yang diperlukan. Operasi tidak menutup atas nama pemilik tanpa mandat.
Pemicu/layar/aksi: Keputusan → Tinjau paket handoff → Kirim ke Join → Pantau outcome; Tutup peluang → Pilih alasan → Konfirmasi; Riwayat → Buat pencarian baru tertaut.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| handoff_id/operation_id, decision_ref/version, owner_party_ref, proposer_actor/context, selected_party_ref, selection_authority_ref, handoff_authority_ref | Wajib saat handoff. Cocokkan pemilik, pihak terpilih, cakupan dan versi terhadap keputusan efektif. Verifikasi otoritas pengusul dalam konteks individu atau organisasi saat pengiriman. Kontak target opsional sesuai kanal dan tidak membuktikan kewenangan. | Rujukan keputusan serta otoritas untuk pengiriman tetap terpisah. Tidak mengundang seluruh anggota atau memberi grant otomatis. |
| opportunity/criteria/response/evaluation_refs, packages/scope, eligibility_basis, terms/gaps, allowed_data_refs | Wajib metadata sumber/batas; terms boleh belum sepakat dengan gap eksplisit | Hanya data berizin untuk Join; tidak meneruskan bid pesaing/snapshot privat |
| delivery_state, join_reference, join_outcome/source/time | Delivery wajib setelah kirim; outcome pending/accepted/declined/failed-or-needs-action metadata konseptual | Join pemilik state partisipasi; accepted metadata bukan active tanpa sumber Join |
| close_reason, reason_detail, closed_by/at, authority, linked_new_opportunity | Reason selected/cancelled/no-suitable wajib untuk close; selected butuh keputusan sah; linked_new opsional | Cancelled draft tidak wajib field publish; pencarian ulang ID baru, history tidak ditimpa |

Alur normal: (1) pemilik memeriksa keputusan/paket/izin terkini; (2) membuat handoff dengan identitas aksi stabil; (3) Join mengembalikan rujukan/hasil prosesnya, bila belum ada tetap pending; (4) pemilik sah menutup dengan selected dan alasan/rujukan keputusan atau tanpa pilihan dengan alasan sah; (5) outcome Join tetap diperbarui dari sumbernya terpisah walau closed.

Alternatif: Pembatalan draft boleh langsung mencatat decision alasan lalu closed tanpa melengkapi field publikasi. No-suitable menyimpan alasan/gap/scope pencarian tanpa klaim seluruh pasar kosong. Setelah Join ditolak/tertunda, pencarian baru dapat dibuat dengan ID tertaut asal menurut baseline P1 usulan.

Gagal/pemulihan: Keputusan dicabut, response withdrawn atau basis/izin tak efektif memblokir handoff baru. Jika sudah Join aktif, penarikan/pembatalan peluang menimbulkan kebutuhan tindak lanjut Join/Agreement tanpa auto-cancel kontrak. Timeout delivery menjadi pending/needs-action; cek rujukan aksi sama sebelum retry agar tidak menggandakan undangan.

Status: decision → closed dengan reason dan otoritas; draft/published/selection → decision → closed untuk cancelled/no-suitable yang sah. closed tetap terminal P1 usulan. Handoff delivery/outcome terpisah; selected/closed-selected bukan active. Close menghentikan respons baru, tidak menyelesaikan kerja/hasil/pembayaran.

Efek/notifikasi/audit/integrasi: Audit handoff/close/alasan/versi/otoritas; notifikasi aman ke pihak relevan, delivery tidak berarti menerima peran/ketentuan. Outcome Join menyertakan sumber/waktu/id unik agar retry callback tidak menggandakan hasil. Integrasi konseptual tanpa vendor/API final.

Batas/keputusan: DEC-017 closed/new search dan DEC-018 handoff/multi-paket belum disahkan. Jika Join belum dapat menerima, UI tidak mengklaim undangan sukses; simpan kebutuhan handoff pending dengan rujukan. O-01–05 berlaku.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-045 | BR-OPPORTUNITY-020 | Given pilihan approved masih efektif dan data handoff berizin, When mengirim handoff, Then pihak pemilik beserta konteksnya, pihak terpilih, dasar otoritas, cakupan, versi dan ketentuan yang masih terbuka diteruskan; status pending sampai sumber Join merespons, tanpa grant/active otomatis. |
| AC-OPPORTUNITY-046 | BR-OPPORTUNITY-020, BR-OPPORTUNITY-021 | Given peluang ditutup selected tetapi kandidat menolak atau belum menyepakati peran, When menerima outcome Join, Then closed-selected tetap historis dan selected-not-joined tercatat; tidak ada kolaborasi aktif, kerja diterima atau pembayaran otomatis. |
| AC-OPPORTUNITY-047 | BR-OPPORTUNITY-021 | Given draf dibatalkan oleh pemilik berwenang tetapi minimum publish belum lengkap, When menutup dengan reason cancelled, Then alur decision ke closed menyimpan alasan/otoritas tanpa memaksa publish atau menghapus histori. |
| AC-OPPORTUNITY-048 | BR-OPPORTUNITY-022, BR-OPPORTUNITY-021 | Given closed no-suitable dan kebutuhan akan dicari lagi, When mencoba reopen atau membuat pencarian baru, Then closed lama tidak dibuka; ID baru tertaut asal dengan alasan dan kohor jelas, kosong hasil bukan bukti supply universal tidak ada. |
| AC-OPPORTUNITY-049 | BR-OPPORTUNITY-015, BR-OPPORTUNITY-020 | Given respons ditarik sebelum handoff, atau sudah ada kontrak aktif terpisah, When meminta handoff baru/pembatalan peluang, Then handoff bergantung respons ditahan; kontrak aktif tidak dibatalkan otomatis dan perlu proses Join/Agreement. |
| AC-OPPORTUNITY-050 | BR-OPPORTUNITY-020 | Given handoff commit berhasil tetapi hasil jaringan belum diketahui, When retry logical handoff dan menerima callback outcome berulang atau lebih lama dari sumber terbaru, Then rujukan sama dipakai, tidak ada undangan/outcome ganda dan callback usang tidak menimpa outcome terbaru; delivery bukan acceptance. |



<a name="alur-feat-opportunity-010"></a>

## FEAT-OPPORTUNITY-010 — Operasi pencarian, audit, notifikasi dan metrik

Petugas memeriksa perjalanan dari publikasi hingga ditemukan kandidat layak. Pisahkan pemberitahuan yang terkirim, tanggapan kandidat dan hasil penilaian agar hambatan dapat dikenali.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas membaca laporan pencarian"] --> B["Pisahkan publikasi, tanggapan dan kelayakan"]
  B --> C{"Cakupan data cukup untuk ukuran yang dipilih?"}
  C -->|Ya| D["Tampilkan angka dengan periode dan dasar"]
  C -->|Tidak| E["Tampilkan batas cakupan atau nilai belum diketahui"]
```


Tujuan: Mendukung pencarian manual dan laporan mutu yang dapat ditelusuri tanpa menggantikan keputusan bisnis pelanggan atau menggembungkan hasil.
Sumber: BP-12, BP-14, BP-16, BP-18, BP-19; BR-OPPORTUNITY-006, BR-OPPORTUNITY-013, BR-OPPORTUNITY-023, BR-OPPORTUNITY-024, BR-OPPORTUNITY-025; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12.
Fase: usulan P1/MVP dasar; AI/skor universal/pembayaran kompleks tetap lanjutan BP-13/17. Dependensi: seluruh fitur001–009; Identity scope dukungan; Insights/Commercial/Operations dan quality-operations/integrations-events planned; DEC-006–010/017.
Akses/prasyarat: Operasi ditugaskan pada kasus/peluang dengan scope minimum; evaluator/approver tetap pemilik keputusan; pembaca laporan sesuai hak kohor dan data. Role support tidak membuka semua proyek/bukti. Ekspor menggunakan hak saat permintaan/proses/serah.
Pemicu/layar/aksi: Kasus sourcing → Tambah sumber/tindakan → Catat waktu pelayanan/gap → Ajukan rekomendasi; Riwayat audit → status delivery; Laporan → pilih kohor/jendela/definisi → lihat denominator/gap → ekspor berizin.
Kontrak O-01–06 berlaku eksplisit pada fitur ini, termasuk empty/loading/success/error/access-denied/conflict/dependency-unavailable/hasil-simpan-belum-diketahui/retry; tidak menampilkan data kosong sebagai sukses jika sumber belum terbaca.

| Data dibaca/ditulis | Kewajiban dan validasi | Visibilitas/invariant |
|---|---|---|
| service_case_id, opportunity/candidate_refs, assigned_actor/scope, action/source/reason | Wajib pada bantuan; sumber manual diberi provenance, tidak mengarang wawancara/kontak nyata | Hanya kasus ditugaskan; rekomendasi bukan approval |
| service_time_entries, start/end_or_duration, corrections/basis | Opsional jika belum diukur, wajib sumber/basis bila dilaporkan; unknown berbeda nol; koreksi tertaut | Tidak mengarang biaya/tarif atau durasi layanan; aktual vs estimasi dilabeli |
| audit_event_id, actor/party, object/version, authority, timestamp, outcome, operation_id | Wajib metadata audit; payload aman sesuai retensi; hasil denied/conflict juga sesuai policy | Audit akses terbatas, bukan repository bukti publik; koreksi tidak menghapus sejarah |
| metric_definition/version, cohort, window/timezone, numerator/denominator, exclusions, pending/gaps, source_cutoff | Wajib untuk laporan; provider/pool dan linked search dedup sesuai definisi; denominator nol hasil tidak terdefinisi, bukan sukses | Hitung hanya sumber yang boleh dipakai; data tak lengkap/akses terbatas ditandai cakupannya |
| delivery_id/event_ref, audience, status/attempts, last_result | Wajib bila notifikasi dikirim; recipient sesuai hak terkini saat delivery | Satu event dapat banyak percobaan, tidak banyak keputusan; isi minimum |

Alur normal: (1) operasi menerima penugasan dengan scope; (2) membantu struktur kebutuhan/sumber kandidat dan mencatat provenance/gap/waktu layanan nyata; (3) mengusulkan tindak lanjut kepada pemilik berwenang; (4) audit/delivery menampilkan hasil mutasi terpisah; (5) laporan memakai definisi/kohor/jendela/cutoff sumber, menampilkan pembilang/penyebut, unknown/pending/close reason/selected-not-joined; (6) ekspor disaring ulang hak sebelum diserahkan.

Alternatif: Pencarian manual boleh P1, tidak perlu menghubungi pihak luar dalam sesi dokumentasi ini. Waktu yang belum diukur ditandai unknown atau estimasi berlabel. Laporan belum lengkap menunjukkan coverage/cutoff, bukan menutup gap menjadi nol.

Gagal/pemulihan: Operasi mencoba approve tanpa mandat ditolak; sumber ganda/delivery berulang tidak menambah supply/keputusan. Laporan gagal muat tetap error/loading, bukan nol. Hak ekspor dicabut menahan serah file. Policy retensi/definisi metrik belum ada memblokir klaim laporan final.

Status: Kasus bantuan open → in-progress → resolved/needs-action adalah usulan dimensi operasi, tidak mengubah peluang tanpa aksi sah fitur pemilik. Event audit immutable dengan koreksi tertaut; delivery pending/sent/failed terpisah. Metrik turunan tidak mengubah lifecycle sumber.

Efek/notifikasi/audit/integrasi: Audit akses/tindakan/ekspor dan waktu layanan; notifikasi kepada pemilik kasus/keputusan sesuai hak, tanpa SLA/kanal rekaan. Metrik eligible count tidak memasukkan shortlist unknown; aktif/berhasil hanya dari modul pemilik dan definisi sah.

Batas/keputusan: Tidak menetapkan target jumlah kandidat, biaya layanan, jam respons, harga, North Star baru atau validasi pasar. BP-14 ekonomi dan BP-19 akuntabilitas hanya kontribusi sumber operasi, bukan seluruh fitur komersial selesai. O-01–05 berlaku.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-051 | BR-OPPORTUNITY-023 | Given operator diberi kasus sourcing terbatas dan mencatat sumber/gap serta waktu aktual, When menyimpan bantuan/rekomendasi, Then provenance/actor/waktu tersimpan dan pemilik berwenang menerima usul, tanpa keputusan seleksi atas nama pelanggan. |
| AC-OPPORTUNITY-052 | BR-OPPORTUNITY-023, BR-OPPORTUNITY-024 | Given support bukan approver dan tak punya akses proyek/berkas di luar kasus, When mencoba approve atau ekspor data lintas scope, Then ditolak tanpa bocoran data atau keputusan baru. |
| AC-OPPORTUNITY-053 | BR-OPPORTUNITY-006, BR-OPPORTUNITY-025 | Given satu provider muncul dari dua sumber/offering satu pool dan beberapa revisi peluang, When menghitung supply/kohor dengan definisi sah, Then identitas/linked search diperlakukan sesuai definisi tanpa inflasi provider/pool/denominator dari revisi. |
| AC-OPPORTUNITY-054 | BR-OPPORTUNITY-025 | Given laporan punya unknown, cancelled, no-suitable, pending dan selected-not-joined, When menampilkan konversi kandidat ke kolaborasi, Then kategori/gap/pembilang/penyebut/jendela/cutoff jelas; shortlist atau selected tidak dihitung kolaborasi berhasil. |
| AC-OPPORTUNITY-055 | BR-OPPORTUNITY-024, BR-OPPORTUNITY-013 | Given notifikasi keputusan gagal dan cutoff respons berlalu, When operator mencoba ulang delivery, Then hanya pengiriman diulang sesuai hak, tidak menggandakan keputusan atau otomatis close/approve. |
| AC-OPPORTUNITY-056 | BR-OPPORTUNITY-025, BR-OPPORTUNITY-023 | Given sumber metrik parsial, denominator nol atau waktu layanan belum diukur, When menghasilkan laporan, Then cakupan/ketidaktersediaan ditandai, rasio nol-denominator tidak dinyatakan sukses, waktu unknown bukan nol/angka biaya rekaan. |

## AC bersama untuk setiap fitur
O-01–06 serta AC berikut melengkapi seluruh fitur, bukan enam fitur tambahan. Policy fixture adalah prasyarat uji yang harus disediakan, bukan keputusan pemilik atau angka policy produksi.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-057 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-024 | Given hak actor/evaluator/recipient efektif dicabut sebelum aksi commit/delivery, When mencoba aksi dari tab lama atau mengirim notifikasi tertunda, Then tolak aksi bergantung dan saring/cegah delivery privat; pencarian dampak tertunda tidak mempertahankan hak lama. |
| AC-OPPORTUNITY-058 | BR-OPPORTUNITY-024 | Given mutasi penting dan audit keputusan wajib tidak dapat disimpan konsisten atau hasil timeout belum jelas, When UI menerima kegagalan/hasil tidak diketahui, Then tidak menyatakan sukses final palsu; rekonsiliasi status ID aksi dan simpan bukti konsisten sebelum konfirmasi, tanpa duplikasi. |
| AC-OPPORTUNITY-059 | BR-OPPORTUNITY-018, BR-OPPORTUNITY-024 | Given dua approver sama-sama membaca belum ada keputusan efektif untuk cakupan eksklusif yang sama, When kedua approve bersaing, Then hanya satu perubahan efektif menurut urutan/revisi sah; aksi kedua konflik/perlu review, bukan dua winner efektif dari basis usang. |
| AC-OPPORTUNITY-060 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-009 | Given bukti berizin habis berlaku pada waktu T menurut policy fixture dan evaluasi sebelumnya current, When waktu sistem tepat/selepas T saat keputusan/perbandingan baru, Then nilai efektif diperiksa ulang, current tidak dianggap tetap sah hanya dari snapshot; fails/unknown ditentukan bukti/kriteria, tidak semua expired disamakan. |
| AC-OPPORTUNITY-061 | BR-OPPORTUNITY-010, BR-OPPORTUNITY-012, BR-OPPORTUNITY-013 | Given policy wajib seperti minimum/applicability/cutoff/ekuivalensi belum disahkan atau layanan otorisasi tidak tersedia, When meminta aksi bergantung termasuk via tautan langsung, Then tahan aksi dengan policy-required/dependency-unavailable sesuai hak, tanpa default publik, universal pass atau penerimaan diam-diam. |
| AC-OPPORTUNITY-062 | BR-OPPORTUNITY-008, BR-OPPORTUNITY-025 | Given aktor punya hak laporan kohor terbatas tetapi tidak punya izin graph/ekspor bukti lain, When meminta analitik/ekspor atau data belum selesai dimuat, Then hanya sumber berizin dipakai dan coverage dijelaskan; data privat bukan sinyal tersembunyi, loading/error tidak berubah menjadi nol/sukses. |

## Definisi laporan operasional P1 — usulan, bukan target produksi
Bersumber BUS bagian10 dan BP-16. Semua baris milik FEAT-OPPORTUNITY-010/BR-OPPORTUNITY-025; AC054/056/062 memeriksa denominator, sumber dan gap. Jendela/cutoff dan definisi kohor harus disahkan sebelum laporan final, bukan angka rekaan.

| Ukuran | Definisi dan data sumber | Penyajian gap/invariant |
|---|---|---|
| Waktu ke kandidat layak | eligible_at pertama yang sah dikurangi published_at pada kohor/versi berlaku; sumber003/006 | Belum ada eligible tampil umur/status pending; revisi tidak mereset waktu diam-diam |
| Kebutuhan mendapat kandidat | Jumlah kebutuhan pada kohor matang dengan eligible dibagi kebutuhan yang melewati jendela pencarian disahkan | Tampilkan pembilang/penyebut, cancelled/unknown/pending dan linked search menurut definisi; denominator nol bukan 100%/0% sukses |
| Respons | Permintaan/undangan dengan respons actor sah dalam jendela dibagi permintaan/undangan matang dari sumber Join/Opportunity yang jelas | Satu respons logis dihitung sekali; respons bukan eligible atau Join accepted |
| Konversi seleksi | Jumlah unik kandidat pada tahap relevan/eligible/shortlist/selected menurut paket/versi/kohor | Shortlist needs-information/ineligible tidak masuk eligible; provider/pool tidak dihitung supply ganda |
| Mulai kolaborasi | Peluang dengan kolaborasi active bersumber Join/Agreement dibagi peluang yang proses seleksinya berakhir menurut definisi | selected-not-joined/pending/declined terpisah; closed-selected tidak cukup sebagai pembilang |
| Kebutuhan tak terpenuhi | Distribusi alasan close dan gap proses/data/akses/supply dari009/006 | No-suitable berlaku pada cakupan pencarian ini, bukan fakta semua pasar kosong |
| Beban operasi | Durasi aktual atau estimasi berlabel per kasus/peluang/organisasi, biaya hanya bila sumber tarif sah tersedia | Unknown bukan nol; koreksi waktu/biaya tertaut, tanpa mengarang tarif/harga |
| Mutu keputusan | Jumlah koreksi/keberatan/perubahan/needs-review dan outcome Join pada kohor | Sumber keberatan dari modul pemilik jika tersedia; belum tersedia tampil gap, bukan nol/score otomatis |

North Star blueprint tetap kolaborasi selesai dengan hasil dikonfirmasi, bersumber Agreement/Acceptance/Insights mendatang. Tidak membuat ukuran North Star baru dari jumlah profil/shortlist/winner.

## Kontrak lintas modul dan lifecycle
| Pemilik | Pertukaran konseptual | Batas dan penanganan gagal |
|---|---|---|
| Identity | actor/party, membership efektif jika representasi, mandat tindakan/objek, grant/resource | Hak saat baca/commit/delivery; service tak tersedia menahan tindakan, bukan memakai hak lama tanpa dasar |
| Capability | provider/offering version, unit/basis/periode/freshness/pool, bukti/izin, komersial indikatif | Data sumber berizin; available bukan booking, konfirmasi ulang sebelum komitmen; perubahan sumber → needs-review |
| Trust | Pemeriksaan berlingkup/tanggal/sumber dan masa berlaku bila ada | Label claim/confirmation/verification terpisah; tidak membuat verified/skor universal sendiri; kegagalan sumber menghasilkan gap |
| Join | Handoff keputusan efektif/party/otoritas/lingkup/versi/kelayakan dan outcome bersumber | Acknowledged delivery bukan partisipasi aktif; urutan callback sumber diperiksa, callback duplikat/usang tidak menimpa outcome terbaru |
| Agreement | Komersial/scope usulan dan dampak perubahan/penarikan setelah komitmen | Tidak mengubah kontrak lewat edit peluang; pembayaran dan status hasil tetap terpisah |
| Operations/Insights | Kasus, provenance, audit aman, waktu layanan, reason close dan kohor/outcome | Review policy metrik/retensi/ekspor wajib; sumber parsial ditandai coverage |
| access-data / integrations-events / quality-operations | logical_action_id, revision/source, waktu efektif/rekam, penerima/tujuan, hasil/delivery | Konseptual, bukan endpoint/vendor/broker yang diklaim tersedia; dead-letter, retensi/rekonsiliasi dan target teknis belum final |

| Objek | Transisi yang diizinkan dalam usulan | Gate/larangan |
|---|---|---|
| Peluang | draft → published → selection → decision → closed | Publish003, mulai evaluasi006, approve008, close009; lewat cutoff bukan close otomatis |
| Peluang batal/tak dilanjutkan | draft/published/selection → decision → closed | Otoritas dan reason wajib; draf batal tidak perlu minimum publish |
| Keputusan | proposed → approved/rejected; approved → rescinded sebelum closed | Proposal tidak mengubah peluang menjadi decision sebelum sah; rescind007 mengembalikan selection |
| Closed | Tetap closed; boleh metadata outcome Join tertaut dengan hak sah | Pencarian baru ID baru tertaut; baseline U DEC-017 bukan approval pemilik |
| Respons | draft → submitted; submitted → versi penerus; draft/submitted → withdrawn | Hak/jendela/versi diperiksa; closed tidak menerima respons baru; withdrawal bukan pembatalan kontrak |
| Klarifikasi | requested → answered/cancelled | Diam/delivery gagal tetap requested; cancelled bukan meets |
| Penilaian | current → needs-review → current setelah penilaian ulang sah | Hasil meets/fails/unknown dan aggregate terpisah dari validity; source/izin berubah tidak auto-pass |
| Handoff/Join outcome | pending/delivery/outcome bersumber terpisah | Outcome akhir dipetakan ulang ketika spesifikasi Join tersedia; tidak membuat lifecycle Join sendiri |

## Peninjauan kasus dan batas kesiapan
Enam belas SC sumber bisnis ditautkan ke AC nyata berikut. Ini pemeriksaan rancangan, bukan simulasi pelanggan/hasil pengujian aplikasi.
| SC-OPPORTUNITY | AC-OPPORTUNITY terkait |
|---|---|
| 001 | 001, 002, 009, 010 |
| 002 | 003, 005, 042 |
| 003 | 011, 018, 029 |
| 004 | 006, 028, 039, 041 |
| 005 | 007, 017, 031 |
| 006 | 015, 019, 053 |
| 007 | 021, 023 |
| 008 | 012, 013, 025, 033 |
| 009 | 030, 031 |
| 010 | 008, 033, 034 |
| 011 | 003, 019, 042 |
| 012 | 020, 040, 043 |
| 013 | 045, 046, 054 |
| 014 | 037, 047, 048 |
| 015 | 026, 035, 051, 052, 057, 059 |
| 016 | 016, 020, 054, 056 |

DEC-016 minimum/operator/applicability/bukti; DEC-017 tenggat/late/perubahan/closed/kohor; DEC-018 approval/tie/kuorum/konflik/multi-paket/Join tetap OPEN. DEC-005/006/007/008/009/010/011/013/014/015 masih relevan untuk Trust, hak, retensi, katalog, unit, kanal dan tanggung jawab. Tidak ada keputusan pemilik, wawancara, legalitas, harga/angka SLA atau validasi pelanggan baru yang diklaim.
Setiap fitur telah memiliki sumber/fase/dependensi/akses, layar/field, normal/alternatif/gagal, status/efek/notifikasi/audit dan AC positif/negatif. Detail UI/field/metadata/algoritme tiga nilai adalah usulan turunan, bukan arah baru blueprint. Seluruh62 AC belum dieksekusi. [Traceability](../00-governance/traceability.md) berisi pemetaan langsung26 BR; cakupan blueprint keseluruhan tetap partial.
Langkah berikut sesuai urutan: sesi7 BUS-JOIN, dengan handoff009 sebagai input, rekonsiliasi outcome/otoritas/akses dan penarikan/partisipasi. Pendalaman Opportunity sesi33 meninjau kembali setelah Join/Agreement/Trust/access-data tersedia. Kesiapan keseluruhan proyek belum memenuhi kriteria plan; belum ada approval.

## Pendalaman33 —17 November2026
[Review lengkap](../00-governance/reviews/33-opportunity.md) menuntaskan checkpoint parsial:62 varian per-AC,20 fixture,mandatory/basis validity,seleksi/cancel/handoff/kohor dan4 isu policy DEC016/017/018 terkait.26 BR/62 AC sumber tetap,belum software execution/approved.
Penjelas U:shortlist dapat needs-information dengan label,tetapi approve perlu current eligibility/mandate/quorum/basis berizin. Dua approver exclusive scope memakai expected revision,tidak boleh dua winner dari basis usang. Changed criteria/response/rights perlu reassessment;known/paid/preference tinggi bukan override wajib.
Cutoff respons bukan auto-close selection;late exception dan material change perlu policy/authority explicit. Baseline P1 closed terminal,new search source ID linked danround/cohort units belum dipilih. Withdraw response/rescind pre-close/cancel opportunity tidak membatalkan kontrak aktif Join/Agreement. Selected-not-joined bukan active/accepted/paid/NSM.
Report sumber/definition/unit/cohort/window/timezone/cutoff/coverage/maturity/unknown,cancelled/no-suitable/pending/late search tidak hilang demi angka bagus. Source-effective/applied/delivery danhistory-current assessment terpisah;unknown audit/effect reconcile sebelum retry.
Keputusan parameter/source rights/phase tetap OPEN,tanpa SLA/bobot/harga/kuorum/legalitas/pilot rekaan. Sesi33 review draf selesai;next34 Join setelah checkpoint,pendalaman akhir43–45 tetap perlu.
