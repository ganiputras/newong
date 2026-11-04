# SPEC-OPPORTUNITY — Peluang, pencarian dan seleksi

Status: draft parsial sesi 6, 5 November 2026. Dua fitur dari sepuluh telah dirinci; bukan modul review-ready/approved. Delapan fitur sisanya belum ditulis. AC adalah spesifikasi, belum dieksekusi.
Sumber: [blueprint](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; [BUS-OPPORTUNITY](../01-business/03-opportunity.md) bagian 6/12 pada main baa9ee9877952404abb3a7639f404d84d3e05fc6.
Dependensi: [identity](01-identity.md), [capability](02-capability.md); Trust, Join dan access-data belum tersedia. Fase kedua fitur: usulan P1/MVP, mengikuti pencarian dasar blueprint; AI, skor universal dan pembayaran kompleks bukan bagian fitur ini.
Ketentuan bisnis diambil dari BR; nama layar, struktur field konseptual, status UI dan mekanisme versi di bawah adalah usulan desain. DEC-006/007/013–018 tetap OPEN; tidak ada persetujuan pemilik baru.

## Kontrak bersama yang berlaku untuk kedua fitur
- O-01: setiap baca/tulis mengecek actor, party yang diwakili, mandat pada tindakan dan objek saat commit. Membership organisasi saja atau admin akun tidak memberi hak publikasi/keputusan maupun akses proyek.
- O-02: objek memiliki ID stabil, revisi, pembuat/pengubah dan waktu sistem; simpan membawa revisi yang dibaca. Konflik tidak menimpa: tampilkan perbedaan, muat revisi berizin terbaru, minta pengguna rekonsiliasi.
- O-03: empty menampilkan belum diisi beserta aksi yang diizinkan; loading mempertahankan konteks tanpa menganggap sukses; sukses mengembalikan revisi tersimpan; error mempertahankan input lokal yang masih boleh diakses dan memberi aksi coba lagi. Akses ditolak tidak menampilkan field privat; hak yang dicabut membatalkan simpan dan menghapus tampilan sensitif. Retry memakai identitas operasi agar tidak menggandakan objek/versi; konflik payload tidak dianggap retry identik.
- O-04: audit mencatat actor/party/objek/revisi/otoritas/waktu/hasil/alasan dan perubahan yang aman. Audit bukan publikasi bukti privat. Notifikasi internal perubahan hanya kepada pihak berhak, berisi rujukan berizin; gagal kirim tidak membatalkan simpan dan retry kirim tidak mengulang mutasi. Kanal/penerima/retensi final menunggu policy, tanpa SLA rekaan.
- O-05: draf parsial boleh disimpan; indikator lengkap berbeda dari layak dipublikasikan. Policy belum diputuskan ditampilkan sebagai blocker tindakan bergantung, tidak diisi default yang dianggap disetujui.
- O-06: menyimpan draf/kriteria tidak mencari otomatis, menambah membership/grant, mengundang Join, membuat kontrak, memesan kapasitas, menyelesaikan pekerjaan/menerima hasil atau membayar.

## FEAT-OPPORTUNITY-001 — Kebutuhan, paket kerja dan penyusunan draf
Tujuan: pemilik kebutuhan menuliskan hasil yang dicari, pihak yang bertanggung jawab dan batas paket sebelum seleksi.
Sumber: BP-04, BP-06 §6.1, BP-07, BP-09, BP-11; BR-OPPORTUNITY-001, BR-OPPORTUNITY-002, BR-OPPORTUNITY-019.
Fase: usulan P1. Dependensi: O-01–06, identity untuk representasi/mandat, capability untuk referensi kategori. Tidak membuat penawaran atas nama kandidat.
Akses/prasyarat: actor terautentikasi, memilih organisasi pemilik yang boleh diwakili, berwenang menyusun kebutuhan. Penyusun boleh berbeda dari penerbit/pengambil keputusan; daftar pemegang kewenangan harus eksplisit, bukan otomatis semua anggota.
Pemicu/layar: daftar kebutuhan → Buat draf → editor kebutuhan/paket → Simpan draf; keluaran detail ID/revisi dan daftar gap publikasi.

| Data | Kewajiban/validasi | Visibilitas/invariant |
|---|---|---|
| organization_id, owner_actor/party, authority_refs | Organisasi/konteks wajib saat membuat; otoritas publikasi/keputusan boleh belum ditetapkan saat draf tetapi wajib sebelum tindakan terkait | Internal penyusun berhak; pergantian konteks harus dicek ulang, bukan memindah objek diam-diam |
| title, expected_outcome, scope, exclusions, category_ref | ID draf wajib; title dan scope boleh belum lengkap saat draf, gap ditampilkan; kategori merujuk versi katalog, bukan teks yang dianggap terverifikasi | Pemirsa draf terbatas; tidak otomatis masuk discovery |
| location_or_delivery_method, schedule_basis, timezone | Boleh belum lengkap saat draf; bila waktu diisi harus valid/terurut dan zona eksplisit; kosong bukan segera tersedia | Batas pelaksanaan terpisah dari tenggat respons |
| packages, package_id, subject_type, member_refs | Opsional bila satu lingkup; tiap paket ID unik dan lingkup eksplisit; subject lead/member/each/combined wajib saat ada kriteria terkait | Kombinasi bukan izin meminjam sertifikat anggota; kapasitas bersama tetap dikenali |
| publication_authority, decision_authority, policy_refs | Boleh pending dalam draf; referensi tidak memberi mandat dengan sendirinya | Hanya mandat efektif mendukung tindakan selanjutnya |

Alur normal: (1) pengguna memilih party; sistem memeriksa hak create; (2) pengguna mengisi hasil/lingkup, kategori dan waktu; sistem membedakan belum diisi dan invalid; (3) pengguna menambah paket dan subjek kebutuhan; sistem memberi ID paket serta menampilkan lingkup setiap syarat; (4) simpan memeriksa hak/revisi, menghasilkan draft dan daftar gap, tanpa publikasi.
Alternatif: kebutuhan satu paket memakai lingkup tunggal eksplisit; penyusun menyimpan belum lengkap dan melanjutkan revisi yang sama. Mengubah paket yang telah dipakai evaluasi bukan pengeditan draf bebas: wajib fitur perubahan 007 yang belum tersedia.
Gagal: organisasi tidak boleh diwakili ditolak; ID paket duplikat/interval terbalik ditolak pada field; konflik revisi memakai O-02; katalog tidak tersedia mempertahankan input sebagai draf dan tidak mengarang kategori valid. Empty/loading/error/retry mengikuti O-03.
Status/efek: create → draft; edit draft → draft dengan revisi baru. Penyimpanan tidak mengubah published/selection/closed. Audit kebutuhan/paket dan notifikasi internal mengikuti O-04; tidak mengirim undangan kandidat. Batas: publikasi, dampak perubahan material dan persetujuan bukan fitur ini; minimum final DEC-016 dan katalog DEC-013 belum disahkan.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-001 | BR-OPPORTUNITY-001 | Given penyusun berwenang pada organisasi A, When menyimpan lingkup dan hasil sebagai draf, Then ID/revisi/organisasi tersimpan, status draft dan gap publikasi terlihat tanpa membuat akses proyek. |
| AC-OPPORTUNITY-002 | BR-OPPORTUNITY-001 | Given actor anggota A tanpa mandat menyusun kebutuhan, When mencoba membuat draf mewakili A, Then akses ditolak dan tidak ada objek baru atau notifikasi kandidat. |
| AC-OPPORTUNITY-003 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-019 | Given dua paket dengan syarat untuk lead dan masing-masing anggota, When menyimpan pemetaan subjek eksplisit, Then ID paket/subjek tersimpan terpisah dan bukti satu anggota tidak otomatis memenuhi syarat anggota lain. |
| AC-OPPORTUNITY-004 | BR-OPPORTUNITY-001, BR-OPPORTUNITY-019 | Given draf belum lengkap atau dua paket memakai ID sama, When menyimpan, Then ketidaklengkapan boleh disimpan dengan gap tetapi ID duplikat ditolak; tidak ada publikasi atau agregasi kapasitas yang tak ditentukan. |

## FEAT-OPPORTUNITY-002 — Kriteria wajib, preferensi dan kebijakan evaluasi
Tujuan: menetapkan apa yang harus dipenuhi dan apa yang hanya membantu perbandingan, sebelum menilai kandidat.
Sumber: BP-02, BP-06 §6.1, BP-12; BR-OPPORTUNITY-002, BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-005, BR-OPPORTUNITY-007, BR-OPPORTUNITY-012.
Fase: usulan P1; dependensi fitur 001, identity/otoritas evaluator, capability/unit/bukti berizin. Evaluasi kandidat operasional ada pada fitur 006 yang belum ditulis.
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
Status/efek: draft criteria revision → draft criteria revision; tidak menetapkan kandidat eligible/selected, hanya definisi/pratinjau. Audit revisi/otoritas/alasan; notifikasi internal O-04, bukti tidak diduplikasi ke publik. Publikasi memerlukan fitur003; evaluasi006 dan perubahan007 belum tersedia.
Batas/keputusan: DEC-014 unit/konversi/freshness, DEC-015 bukti/izin, DEC-016 applicability/operator/minimum, DEC-018 tie/otoritas tetap OPEN. Tidak mengklaim katalog operator final, skor universal, bobot atau ranking AI.

| AC-ID | Sumber | Given / When / Then |
|---|---|---|
| AC-OPPORTUNITY-005 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-003, BR-OPPORTUNITY-004 | Given kriteria wajib berlaku dan kebijakan bukti valid, When meninjau agregasi semua meets, satu fails, atau unknown tanpa fails, Then pratinjau masing-masing eligible, ineligible, needs-information; definisi tersimpan terpisah dari evaluasi kandidat. |
| AC-OPPORTUNITY-006 | BR-OPPORTUNITY-003, BR-OPPORTUNITY-005 | Given syarat sertifikat aktif dan bukti berizin jelas kedaluwarsa, When meninjau aturan walau harga kandidat terendah, Then hasil syarat fails dan preferensi tidak mengubah ineligible; bukti tak terbaca menghasilkan unknown, bukan otomatis fails/meets. |
| AC-OPPORTUNITY-007 | BR-OPPORTUNITY-004, BR-OPPORTUNITY-007 | Given seluruh syarat belum ditetapkan applicability-nya atau perbandingan memakai unit/periode berbeda tanpa konversi disetujui, When meminta pratinjau kelayakan/peringkat, Then tidak menyatakan semua lulus atau harga termurah; tampilkan gap policy/basis dan tahan tindakan bergantung. |
| AC-OPPORTUNITY-008 | BR-OPPORTUNITY-002, BR-OPPORTUNITY-012 | Given aturan wajib berlaku sama bagi kandidat dalam paket setara, When evaluator mencoba mengubahnya khusus kandidat yang dikenal tanpa proses perubahan/otoritas, Then ditolak dan versi lama tetap utuh; bukti ekuivalen hanya dipakai dengan dasar dan otoritas terdokumentasi. |

## Sisa sesi 6 dan batas cakupan
FEAT-OPPORTUNITY-003–010 belum menjadi spesifikasi: publikasi/pemirsa/tenggat; discovery/perbandingan; respons; klarifikasi/evaluasi; perubahan; shortlist/keputusan; Join/penutupan; operasi/audit/metrik. ID AC berikutnya mulai 009. Belum ada cakupan lengkap 26 BR, belum ada tambahan modul fitur selesai. Lanjutkan delapan fitur ini sebelum sesi 7, lengkapi AC negatif lintas fitur dan audit seluruh pemetaan. Rujukan ke fitur belum tersedia dalam teks bukan tautan file palsu.
