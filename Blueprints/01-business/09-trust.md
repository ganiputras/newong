# BUS-TRUST — Bukti, penilaian kontekstual dan kendali reputasi

## Contoh alur bisnis

B ingin memakai proyek bersama A sebagai referensi untuk memenangkan pekerjaan berikutnya.

**Langkah kerja.** B menyebut kontribusinya dan meminta konfirmasi pada pihak yang berwenang. Sebelum membagikan ringkasan kepada calon pelanggan, periksa izin publikasi dan tujuan pemakaian.

**Hasil yang diperiksa.** Penerima yang diizinkan dapat mengetahui apa yang dikonfirmasi, oleh siapa dan dari sumber mana. Jika hak dicabut, nilai ulang permintaan berbagi berikutnya.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/09-trust.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-TRUST |
| Status | review-ready sebagai draf bisnis sesi17, diperbarui rujukan fitur sesi18; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | 13 November 2026; rujukan fitur diperbarui14 November2026 |
| Arah | [Blueprint](../Business_Orchestration_Network.md), terutama BP-02/07/10/12/13/17/20; BP-08/09/11/14/16/18/19 terkait |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main dibaca | fe736b549c73a5a77daf8485301dd414c4ad8b6e |
| Fondasi aktual | [Identity](../02-features/01-identity.md) C-01–08; [Capability](../02-features/02-capability.md) fitur005–007; [Join](../02-features/04-join.md) J-01–08; [Agreement](../02-features/05-agreement.md) fitur006/007/010; [Acceptance](../02-features/07-acceptance.md) fitur007–010; [Orchestration](../02-features/08-orchestration.md) ORC-01–08/fitur010 |
| Revisi fondasi | Identity 7bb099d302d336a218be842dc1b1234da55b1620; Capability 1b9408423e536e4e4c9fa6305287a410ab1d40ba; Join 9bd1630f205fd5b186166cbbd0d0574b71e28678; Agreement d7526474d63c769a1946191bc4bac20bd2fd9a90; Acceptance 21650c7c34261bb6a412e988941f0278119bf1d8; Orchestration 5ab663b555536b4adc28d40ad33c2e4e775ed1f3 |
| Cakupan |32 BR/24 skenario bisnis tetap;10 fitur/66 AC nyata tersedia pada sesi18, seluruh AC belum dieksekusi |
| Fase | P1 bukti/konfirmasi/feedback/kendali data/jalur koreksi dasar; pemeriksaan lanjutan P2 dan fase3 mutu; Passport bertahap sesuai kesiapan; skor universal lanjutan bersyarat, AI fase5 |
| Dependensi planned | Commercial, Platform Operations, Insights, domain-model/access-data/integrations-events/quality-operations dan delivery |
| Keputusan OPEN | DEC-033/034/035 dan DEC-005/006/007/008/009/010/011/015/025/027/028/029/031/032 pada [decisions](../00-governance/decisions.md) |

## 1. Tujuan, nilai dan batas
Memberi pemilik kebutuhan dan calon mitra informasi yang dapat ditelusuri: **siapa mengklaim apa, siapa memeriksa atau mengonfirmasi, dalam konteks dan scope mana, kapan, seberapa lengkap, dan boleh dibagikan kepada siapa**. Pihak yang dinilai mendapat jalur tanggapan/koreksi/banding; pihak pemilik bukti tetap mempunyai kendali penggunaan. Nilai bagi bisnis adalah evaluasi mitra yang lebih jelas, bukan janji semua peserta kompeten atau semua informasi selalu benar.

**B** berarti ketentuan/arah eksplisit blueprint; **U** berarti detail turunan untuk ditinjau; **A** berarti contoh/asumsi. B: bukti dibedakan per jenis, sumber/tanggal/scope/masa berlaku jelas, penilaian kontekstual, ulasan dari peserta nyata, tanggapan/koreksi, izin data, skor setelah bukti/metodologi cukup, dan pembayaran pemeriksaan tidak membeli kinerja lebih tinggi. Seluruh nama state, field minimum, pemisahan penilai, workflow case, rumus laporan dan penanganan edge case berikut U. Tidak ada keputusan pemilik baru; semua DEC OPEN.

P1 bukan skor universal, pemeriksaan otomatis penerbit, KYC/sertifikasi hukum atau AI penilai. Trust tidak memutus mutu hasil menggantikan Acceptance, mengubah kontrak/jadwal, mengadili sengketa hukum, membayar/refund atau otomatis menghukum peserta karena alert/SLA. Dokumen ini tidak mengarang dasar hukum, harga, SLA, angka retensi, wawancara atau validasi pelanggan.

### Penerima manfaat dan pembayar
- Pemilik kebutuhan/koordinator: memahami dasar dan keterbatasan bukti sebelum memilih mitra.
- Organisasi/profesional yang dinilai: dapat menunjukkan kontribusi yang tepat dan membetulkan informasi yang keliru tanpa membeli rating.
- Peserta/penulis ulasan: dapat menyatakan pengalaman nyata dalam batas izin dan policy, tanpa memberi subjek hak menghapus kritik sepihak.
- Operasi/reviewer: punya scope dan jejak pemeriksaan/penanganan, bukan kewenangan global.
- Arah BP-14: langganan organisasi koordinator dan pemeriksaan tambahan dapat menjadi layanan. Siapa membayar case, paket, harga, SLA layanan dan pengembalian belum dipilih; urusan komersial terpisah dari outcome Trust.

## 2. Aktor, hak dan pemilik proses
| Aktor | Peran bersyarat | Batas kewenangan |
|---|---|---|
| Pemilik profil/subject party | Mengajukan klaim, memilih bukti miliknya yang berhak dibagi, menanggapi/mengajukan koreksi | Bukan pemilik semua dokumen proyek atau editor putusan/ulasan pihak lain |
| Actor wakil organisasi | Bertindak pada scope mandat organisasi yang efektif | Membership/admin/project grant tidak otomatis mandat Trust/publikasi; saat mewakili organisasi periksa representasi/mandat |
| Profesional independen | Subjek/penulis/pemberi konfirmasi menurut keterlibatan sendiri | Tidak diasumsikan anggota perusahaan A atau mewarisi hasil seluruh tim |
| Pihak pemberi konfirmasi | Menanggapi kontribusi/versi/scope yang dapat dibuktikan kewenangan/keterlibatannya | Confirmation bukan acceptance mutu atau izin publikasi; bukan respons yang diisi pemohon |
| Reviewer pemeriksaan | Melaksanakan metode/checklist pada scope penugasan, mencatat hasil/limitasi | Identitas checked tidak meluluskan semua kemampuan; konflik ditangani eksplisit |
| Peserta penulis ulasan | Menyatakan pengalaman nyata pada scope/periode eligible menurut policy | Harus membedakan fakta/opini; bukan hak membuka data privat atau membuat pengalaman fiktif |
| Subjek ulasan | Tanggapan, bukti tandingan/case koreksi/banding | Tidak otomatis veto kritik yang sah; penanganan konten tetap policy beralasan |
| Moderator / penilai banding | Meninjau laporan/konflik/putusan pada scope dan pemisahan yang dipilih | Dugaan bukan terbukti; bukan pemberi putusan kontrak/mutu/hukum atau semua akses proyek |
| Pemilik informasi/pemberi izin | Menentukan penggunaan/tujuan/pemirsa sesuai kewenangannya | Izin satu pihak tidak menutupi hak pihak ketiga atau izin child yang berbeda |
| Operasi/support | Intake/penugasan/checklist/rekonsiliasi bantuan pada case berizin | Tidak memalsukan review/confirmation, tidak menghubungi pihak luar pada sesi dokumentasi ini |
| Pemirsa/calon mitra | Membaca ringkasan/bukti sesuai tujuan/hak | Profil publik/Passport subset bukan akses ke proyek atau file sumber |
| Produk/Trust/teknologi/komersial | Menetapkan usulan metode, kualitas/akses/phase, operasi dan model layanan untuk approval pemilik | Paket berbayar tidak menetapkan rating; individu/kuorum/otoritas final masih perlu dipilih |

P1 dapat dibantu manual. Fungsi dapat dirangkap BP-19, tetapi konflik dan pemisahan penilai/banding harus jujur; tidak menulis 'independen' jika orang yang sama memeriksa klaimnya sendiri. Tanpa penilai sah, catat pending/gap dan owner keputusan.

## 3. Istilah, input, output dan prasyarat
| Objek / istilah | Masukan minimum menurut tahap (U) | Keluaran / invariant |
|---|---|---|
| Trust evidence / self-claim | Evidence ID, subject party, jenis/pernyataan, contribution/scope, source ref/internal-external, date/period/version, limitation dan dasar penggunaan | Klaim bersumber dan label status; tidak membuat keterlibatan internal fiktif |
| Verification case | Evidence/version/scope, tujuan, method/checklist revision, required proof, applicant, assigned reviewer/conflict dan source rights | Outcome pemeriksaan terbatas dengan reason/date/authority, bukan badge universal |
| Confirmation request/response | Target party/actor eligible, contribution/version/scope, dasar keterlibatan dan izin melihat bahan, request/response refs | confirmed/declined/needs-correction/nonresponse terpisah; bukan penerimaan mutu |
| Performance context | Collaboration/package/role/period, baseline/criteria/result/decision version, approved changes, actual/forecast/obstacle/source coverage | Ringkasan contextual facts; unknown bukan gagal/penipuan; blame tidak diinferensikan |
| Participant review | Author actor/party, subject, actual involvement/scope/period, definition/dimensions, factual refs, opinion, conflict/incentive declaration | Ulasan eligible berlabel, tanggapan/revisi; skala/bobot final belum dipilih |
| Response/correction/report/appeal | Object/version/scope, requester standing, reason, sumber/bukti berizin, reviewer assignment, outcome/case links | Case dan keputusan tertaut; request bukan perubahan putusan efektif |
| Usage/publication basis | Object/version/content scope/purpose/audience, pihak pemberi dasar/otoritas, validity/status dan turunan terkait | Penggunaan terbatas; akses membaca sumber berbeda hak publikasi/ekspor |
| Passport | Subject, item subset, source/version/scope/date/outcome/limits, issued-as-of/cutoff, audience/purpose dan current rights | Ringkasan terseleksi berizin, bukan sertifikat universal atau jaminan data lengkap |
| Operations/audit | Actor/party/action/object/base/source revision/authority/time/result/reason/logical action+attempt, case/duration type | Jejak konsisten dan pemulihan unknown; bukan data privat bebas di log |
| Metric cohort | Definition/version/unit/window/timezone/cutoff/source coverage/categories/exclusions | Numerator/denominator dan unknown jelas; denominator0 undefined, bukan angka keberhasilan rekaan |

Minimum per jenis/metode/aksi belum menjadi schema final dan harus disahkan DEC-033–035. Field sensitif pribadi, klien, dokumen, relasi graph, komentar dan assessment dapat punya pemirsa berbeda. ID/status/aktor otoritatif berasal sumber sistem; pengguna mengajukan aksi/isi, bukan menetapkan outcome pihak lain.

Prasyarat tindakan: identitas/konteks pihak, kewenangan/izin yang sesuai tujuan dan sumber/versi yang dibutuhkan. Draft boleh merekam gap, tetapi missing policy/metode/standing tidak memberi outcome confirmed/checked atau rilis publik. Unknown source bukan daftar kosong atau bukti ketidakmampuan. Pemicu: klaim baru, request/response, hasil internal, penilaian peserta, perubahan/expiry, laporan/keberatan atau permintaan sharing/ekspor. Akhir setiap alur: outcome/disposisi/case-gap dan owner yang tercatat, bukan otomatis kolaborasi selesai atau sengketa tuntas.

## 4. Proses dan handoff utama
### 4.1 Bukti, pemeriksaan dan konfirmasi
1. Pemilik/actor berwenang menyatakan subjek, kontribusi, scope/versi dan sumber, dengan label self-claim yang tepat. Capability menampilkan profil/penawaran; Trust mengelola hasil/case pemeriksaan dan konfirmasi sebagai sumber, bukan dua putusan paralel.
2. Untuk pemeriksaan, operasi menyiapkan case/metode/checklist/bukti berizin/penilai dan menandai konflik/gap. Pengesahan ditahan jika authority atau minimum belum ada.
3. Reviewer sah mencatat hasil yang benar-benar diperiksa beserta keterbatasan/masa berlaku jika ada. Declared/source-unavailable/insufficient/checked tidak dilebur menjadi satu 'verified'.
4. Untuk konfirmasi pengalaman, pemohon memilih target eligible dan scope/versi; target sah menanggapi. Delivery dan respons terpisah; tidak ada respons bukan confirmation atau reputasi buruk.
5. Ringkasan profil hanya membaca rujukan outcome/versi/izin yang benar. Perubahan material membuka case/request versi baru tertaut; keputusan lama tidak diwariskan tanpa review.

### 4.2 Hasil, ulasan dan kendali publikasi
1. Gunakan Join untuk actual involvement dan peran, Agreement untuk baseline/criteria/perubahan, Acceptance untuk mutu/hasil/versi, Orchestration untuk fakta hambatan/cutoff/coverage yang tersedia.
2. Pisahkan fakta proses/hasil dari opini; contextual performance bukan pembenaran otomatis menghukum pihak yang terlambat. Partisipasi/hasil batal tetap bisa relevan untuk umpan balik sesuai policy, tanpa diklaim kolaborasi sukses.
3. Author eligibility, scope, dimensi, timing rilis, konflik dan syarat publikasi diperiksa sebelum ulasan dirilis. Membership atau grant baca saja tidak memenuhi actual involvement.
4. Subjek dapat memberi tanggapan dan mengajukan koreksi. Persetujuan subjek tidak dijadikan izin menghapus kritik sah sepihak; hak publikasi konten dan hak bukti pihak ketiga direkonsiliasi melalui policy.
5. Ringkasan/file/nama klien/relasi/comment boleh dibagi hanya sesuai dasar penggunaan masing-masing; konfirmasi/accepted/paid bukan izin umum. Revocation berlaku pada permintaan baru tanpa menunggu indeks/cache/delivery.

### 4.3 Laporan, koreksi dan banding
1. Pelapor/subject/penulis eligible membuka case object-version-scope dengan reason dan referensi sah; catat standing dan pemirsa kasus.
2. Moderator/penilai meninjau sumber, konflik, bukti dan tanggapan pihak yang sesuai. Temporary hold hanya jika policy mengizinkan dengan scope/reason; report bukan verdict.
3. Keputusan dan alasan tertaut versi lama/baru; domain source seperti mutu/kontrak tidak ditimpa oleh Trust.
4. Banding memakai reviewer yang memenuhi pemisahan policy; jika belum tersedia case pending/gap. Permintaan bukan pembatalan otomatis.
5. Setelah keputusan efektif, re-evaluate turunan profile/Passport/search menurut hak/versi/cutoff; tampil pending reconciliation jika belum applied. Revisi historis dan bukti privat mengikuti retensi/hak, bukan salinan permanen publik.

### 4.4 Passport dan reuse
1. Pemilik berwenang memilih subset evidence yang boleh dibagi pada tujuan/pemirsa tertentu; preview memperlihatkan informasi yang akan dibuka.
2. Nyatakan scope/date/source/version/limitation dan issued-as-of; label subset terseleksi menghindari klaim lengkap.
3. Saat share/read/export/delivery, periksa current rights termasuk child/nama/relasi. Status sumber berubah/unavailable menimbulkan gap/status freshness, bukan label live-verified palsu.
4. Pencabutan membatasi penggunaan baru pada platform; salinan yang telah sah diterima pihak luar tidak dijanjikan dapat ditarik kembali. Skor/AI tidak diperlukan untuk ringkasan berguna.

## 5. Lifecycle terpisah (U, bukan enum API final)
| Objek / asal | Pemicu, actor dan gate | Tujuan / efek / batas |
|---|---|---|
| Claim draft | Author berwenang menyimpan minimum/scope sumber | declared version; belum confirmed/checked/published |
| Claim declared | Perubahan isi material oleh pemilik | Revisi baru tertaut; outcome/izin versi lama tidak otomatis berlaku |
| Verification draft/submitted | Penugasan reviewer/metode/izin/bukti memadai | in-review; conflict/gap menahan putusan |
| Verification in-review | Reviewer sah menilai scope/versi | checked/needs-evidence/not-confirmed/unassessable beralasan, bukan hukum/semua kemampuan |
| Evidence validity active | Source waktu mencapai akhir T bila ada | expired scope; histori bukan fraud; recheck case baru tertaut |
| Confirmation requested | Target eligible merespons object-version-scope | confirmed/declined/needs-correction; tanpa respons tetap requested/nonresponse menurut policy |
| Confirmation requested | Pemohon withdraw atau permintaan material berubah | cancelled/superseded tertaut; bukan menghapus respons pihak lain |
| Participant review draft | Standing/keterlibatan, minimum isi dan policy terpenuhi | submitted/eligible; tidak otomatis released/public |
| Review eligible | Gate rilis/konten/pemirsa terpenuhi sesuai policy | released pada scope berizin; withheld/restricted punya reason, bukan nilai mutu otomatis |
| Review released | Tanggapan/koreksi/report | Response/case/revisi tertaut; tidak edit sepihak putusan/ulasan pihak lain |
| Case report/correction submitted | Penilai eligible memeriksa dengan scope yang sah | in-review/needs-evidence; dugaan bukan pelanggaran terbukti |
| Case in-review | Putusan beralasan berotoritas | upheld/changed/remand/unassessable sesuai jenis; histori tertaut, effects source terpisah |
| Appeal submitted | Reviewer memenuhi pemisahan dan bukti/source rights | in-review→outcome tertaut, atau pending/gap; belum membatalkan keputusan awal |
| Usage/publication requested | Dasar penggunaan/pihak/versi/tujuan/pemirsa sah | active/declined/cancelled; request belum visible |
| Usage/publication active | Revoke/expiry/hold sah | revoked/expired/restricted untuk penggunaan baru; evidence tidak otomatis false |
| Passport draft | Subset/current rights/source scope diperiksa | shareable issued version pada audience/purpose; bukan semua isi profil |
| Passport shareable | Source correction/izin berubah atau tidak dapat dipastikan | stale/restricted/needs-review pada pembacaan baru; tidak klaim salinan luar ditarik |
| Projection current | Keputusan/koreksi sumber efektif | pending-reconciliation→applied atau unknown/gap; sumber belum applied tidak diklaim tersinkron |
| Delivery queued | Cek hak recipient dan hasil kanal | sent/failed; bukan confirmed/accepted/putusan |
| Action intent/attempt pending | Hasil sumber terkonfirmasi, gagal pasti atau timeout | applied/failed/unknown; reconcile sebelum retry, bukan pengulangan buta |

Validity, verification outcome, confirmation, review publication, dispute, usage rights, projection dan delivery adalah dimensi berbeda. Expired/revoked/restricted bukan sinonim fraud; disputed bukan sumber pasti salah; accepted satu unit bukan lengkap semua hasil. Batas T mengikuti sumber/zona/urutan dan usulan capability tanpa memilih angka expiry/freshness baru. Revisi baru setelah izin terminal meminta dasar baru, tidak menghidupkan grant lama.

## 6. Aturan bisnis ber-ID
Arah B pada kolom sumber diturunkan menjadi U berikut; pengecualian perlu authority/policy sah, bukan bypass. Nomor fitur di kolom akhir kini menunjuk spesifikasi nyata sesi18; definisi32 BR tetap.
| ID | Fokus / sumber | Ketentuan / alasan | Pengecualian / otoritas / batas | FEAT planned |
|---|---|---|---|---|
| BR-TRUST-001 | Provenance dan dimensi bukti; BP-02/10 | Trust Profile memisahkan klaim pemilik, identitas diperiksa, sertifikasi/kemampuan, konfirmasi pengalaman, catatan hasil/kinerja, ulasan dan izin publikasi. Setiap pernyataan mempunyai sumber, tanggal, scope dan versi; tidak ada label verified universal dari satu bukti. | Pemilik fungsi Trust/produk menentukan katalog/metode DEC-033; informasi yang belum diperiksa tetap berlabel klaim, bukan disembunyikan sebagai sudah diperiksa. | 001 |
| BR-TRUST-002 | Subjek, pihak dan atribusi; BP-07/10 | Bedakan subject_party (organisasi/profesional), actor pembuat, pemberi konfirmasi dan reviewer. Pengalaman organisasi tidak otomatis pengalaman semua anggota; kontribusi pribadi perlu peran/unit/sumber yang jelas. Ganti nama/wakil tidak memindahkan bukti ke party lain. | Kontribusi tim/bersama boleh dicatat dengan atribusi scope masing-masing; perselisihan atribusi masuk koreksi, bukan klaim semua hasil sebagai milik satu aktor. | 001 |
| BR-TRUST-003 | Kewenangan efektif; BP-08/12 | Baca/mengajukan/memeriksa/mengonfirmasi/menanggapi/memoderasi/berbagi memerlukan mandat tindakan dan resource/tujuan yang sesuai. Membership, project grant, assignment, admin atau pembayaran tidak otomatis memberi kewenangan Trust atau akses child. | Revocation berlaku pada tindakan berikutnya meski proyeksi/notifikasi tertunda; bekas peserta dapat punya akses kasus terbatas hanya dari dasar sah tersendiri, bukan grant proyek yang dihidupkan. | 008 |
| BR-TRUST-004 | Konteks dan versi bukti; BP-07/09/10 | Evidence mencatat subjek, jenis, pernyataan/kontribusi, sumber internal/eksternal, periode/tanggal, unit/scope, versi konten dan pemeriksaan, keterbatasan serta hak penggunaan. Ref proyek/manifest/criteria/baseline/putusan mengacu versi yang relevan. | Sumber privat/unavailable ditandai sesuai hak; current v2 tidak diam-diam mengganti bukti v1. Minimum validasi per jenis dipilih DEC-033. | 001 |
| BR-TRUST-005 | Klaim awal dan fase; BP-10/13/17 | P1 menyediakan bukti dasar/konfirmasi/umpan balik terstruktur dan koreksi dasar. Pengalaman luar platform boleh self-claim dengan sumber/label jelas, tidak membuat proyek, partisipasi atau acceptance fiktif; informasi awal tidak menuntut skor universal. | Pemeriksaan lanjutan/integrasi diperluas sesuai BP-13/17; ringkasan klaim bukan jaminan legalitas, kemampuan semua pekerjaan atau verifikasi issuer otomatis. | 001 |
| BR-TRUST-006 | Pengajuan pemeriksaan; BP-10/12 | Kasus pemeriksaan menetapkan objek/versi/scope, metode/checklist, sumber/bukti yang boleh dipakai, pemohon, penugasan dan tujuan. Bukti/minimum wajib yang belum ada dicatat sebagai gap sebelum putusan bergantung. | Pemohon boleh menyimpan draf; belum ada metode/policy/otoritas menahan pengesahan, bukan memaksa fail atau verified. | 002 |
| BR-TRUST-007 | Reviewer dan konflik kepentingan; BP-10/12/19/20 | Reviewer ditugaskan untuk scope sesuai kewenangan/kompetensi yang dipilih. Konflik kepentingan/relasi dengan pemohon atau pihak yang dinilai dicatat dan ditangani menurut policy; self-claim/self-check tidak dipresentasikan sebagai konfirmasi independen. | Fungsi dapat dirangkap pada tim kecil, tetapi tidak boleh mengarang reviewer independen. Kasus konflik/banding memerlukan penilai yang memenuhi pemisahan peran; bila belum ada, pending dengan gap. | 002 |
| BR-TRUST-008 | Putusan pemeriksaan terbatas; BP-10/12 | Hasil pemeriksaan menyebut apa yang diuji, sumber/metode/versi, reviewer/otoritas, tanggal, outcome dan alasan/keterbatasan. Unverified, insufficient-evidence, source-unavailable, disputed dan bukti gagal pemeriksaan dibedakan; tidak bisa mengecek bukan bukti penipuan. | Checked scope identitas tidak meluluskan sertifikat/kinerja; keputusan reviewer Trust tidak menimpa putusan mutu Acceptance atau menyatakan keabsahan hukum umum. | 002 |
| BR-TRUST-009 | Masa berlaku dan pemeriksaan ulang; BP-10 | Jika bukti/scope memiliki akhir berlaku, tampilkan tanggal/statusnya. Pada batas akhir T, jangan terus mengklaim bukti aktif sebagaimana usulan capability; histori boleh berizin. Recheck memakai kasus/versi tertaut dan tidak mewarisi pass otomatis. | Expired berbeda false/fraud; bukti tanpa expiry tidak otomatis berlaku selamanya—kebaruan/sumber tetap terlihat. Nilai freshness/interval recheck dan zona final DEC-033, bukan angka rekaan. | 002 |
| BR-TRUST-010 | Konfirmasi pihak relevan; BP-10/11 | Permintaan konfirmasi mengunci subject/contribution/object-version/context dan target eligible yang dapat membuktikan keterlibatan/kewenangan pada scope itu. Respons confirm/decline/needs-correction berasal dari target sah; pemohon tidak mengisi respons target. | Jika aktor mengklaim posisi ganda, identitas/relasi dibuka sesuai hak dan policy independensi diterapkan; tidak menganggap pegawai lain otomatis pihak independen. | 003 |
| BR-TRUST-011 | Makna konfirmasi dan nonrespons; BP-10/12 | Konfirmasi keterlibatan/pengalaman bukan pemeriksaan semua dokumen, penilaian kualitas akhir, putusan penerimaan, jaminan kinerja, atau izin publikasi. Request/delivery/response terpisah; sent/read/diam tidak menjadi confirmed atau reputasi buruk. | Perubahan material klaim membuka request baru tertaut; tenggat/reminder/withdrawal hanya menurut policy DEC-033/034 tanpa silent confirmation. | 003 |
| BR-TRUST-012 | Kelayakan catatan hasil; BP-09/10/11/16 | Catatan kinerja mengonsumsi source partisipasi/peran/scope/versi hasil dan keputusan yang benar. Done/receipt/edge-ready/closed/paid tidak dipromosikan menjadi accepted seluruh hasil. Internal outcome berbeda pengalaman eksternal self-claim. | Proyek cancelled/partial/pending/rework dapat mempunyai catatan faktual sesuai scope, tidak dilabel kolaborasi selesai atau keberhasilan BP-16 tanpa syarat sumber sah. | 004 |
| BR-TRUST-013 | Konteks waktu, mutu dan hambatan; BP-09/10/20 | Penilaian menyertakan baseline/criteria/revisi, perubahan disetujui, aktual versus forecast, scope kontribusi serta hambatan relevan. Delay/SLA/alert bukan bukti tunggal kesalahan peserta atau kualitas buruk; hubungan sebab belum diketahui tetap unknown. | Keberatan/koreksi konteks oleh pihak ditautkan; tidak membentuk penalti/rating otomatis dari graph atau menganggap semua hambatan di luar kendali terbukti tanpa sumber. | 004 |
| BR-TRUST-014 | Eligibility penulis ulasan; BP-10/12 | Ulasan berasal dari peserta yang benar-benar terlibat dan actor berwenang pada periode/scope terkait; author_party/subject_party/relasi/peran teridentifikasi. Hak menulis tidak otomatis hak memublikasikan bukti privat. Pihak luar tanpa basis keterlibatan tidak boleh mengaku ulasan pengalaman. | Tidak mensyaratkan semua ulasan hanya proyek berhasil/accepted agar kritik proses batal/rework tidak hilang; unit/timing eligibility dipilih DEC-034, bukan approval pemilik profil sebagai satu-satunya gate. | 005 |
| BR-TRUST-015 | Isi ulasan berstruktur; BP-10/13 | Pisahkan pengamatan faktual bersumber, opini/evaluasi penulis, dimensi scope/periode, komentar dan konteks perubahan. Minimum skala/dimensi/required evidence dipilih sebelum dipakai; tidak mengarang bintang/bobot. Evaluasi menyebut keterbatasan akses/sumber. | Data pribadi/rahasia/serangan atau tuduhan tidak terbukti ditangani policy moderasi; jangan menyajikan opini sebagai putusan fakta platform. | 005 |
| BR-TRUST-016 | Waktu, tanggapan dan publikasi ulasan; BP-10/12 | Draft/submitted/eligible/released/withheld dan respons subjek adalah lifecycle berbeda. Timing rilis, hak tanggapan, edit/withdraw dan mekanisme mengurangi pembalasan mengikuti policy yang eksplisit. Pengiriman undangan bukan rilis atau persetujuan. | Tidak menetapkan jendela hari, blind-review atau auto-publish default; policy wajib belum ada menahan rilis bergantung sambil mempertahankan status pending yang jujur. | 005 |
| BR-TRUST-017 | Integritas dan duplikasi ulasan; BP-10/20 | Tautkan ulasan ke unit keterlibatan/author/subject/versi untuk membedakan koreksi dan duplikasi; deklarasikan konflik/insentif relevan. Satu relasi yang diulang tidak menjadi banyak bukti independen. Manipulasi dilaporkan sebagai dugaan dengan pemeriksaan. | Penilaian berbayar, barter rating atau pemaksaan tidak dibenarkan sebagai peningkatan mutu; deteksi/threshold/sanksi spesifik masih policy DEC-034, bukan tuduhan otomatis. | 005,007 |
| BR-TRUST-018 | Tanggapan dan koreksi isi; BP-10/12 | Subjek dapat memberi tanggapan/menunjukkan gap sumber; penulis mengoreksi klaim/ulasan miliknya sesuai policy dengan versi lama-baru/alasan. Permintaan koreksi terhadap putusan/isi pihak lain memakai case, bukan edit sepihak. | Tanggapan bukan hak menghapus kritik yang sah. Retensi/redaksi/hak data tetap berlaku; 'histori tetap' tidak memberi hak baca publik abadi atas payload privat. | 006 |
| BR-TRUST-019 | Laporan dan moderasi; BP-10/12/20 | Laporan memuat objek/versi/scope/reason/bukti berizin dan pelapor; peninjau mencatat penugasan, tanggapan pihak yang relevan dan putusan beralasan. Submitted report/disputed bukan terbukti salah atau fraudulent. | Tindakan sementara membatasi publikasi/akses tertentu hanya dengan policy/otoritas/scope/reason, bukan hukuman universal; substansi kontrak/mutu tetap pemilik domain, bukan arbitrase Trust. | 007 |
| BR-TRUST-020 | Banding dan peninjauan putusan; BP-10/12/19/20 | Pihak eligible dapat mengajukan banding/koreksi putusan dengan alasan/sumber baru atau sengketa proses. Penilai banding memenuhi pemisahan dari pembuat putusan awal menurut policy; outcome upheld/changed/remand/unassessable tertaut dan beralasan. | Tidak mengarang kuota/biaya/jangka hari/finalitas hukum. Tanpa penilai sah atau bukti yang dapat diakses, pending/gap; banding requested tidak otomatis membatalkan putusan awal. | 007 |
| BR-TRUST-021 | Dampak koreksi pada turunan; BP-10/12/18 | Koreksi/revoke/supersession evidence, confirmation, acceptance atau izin menautkan versi/sumber dan memicu tinjauan profile/Passport/discovery yang terdampak. Tampilkan sumber effective versus projection applied, cutoff dan gap; unknown bukan hasil bersih. | Jangan mengubah kontrak/hasil diterima/pembayaran/riwayat keputusan domain lain dari case Trust. Snapshot lama tidak menutupi koreksi terkini atau mempertahankan hak dicabut. | 006 |
| BR-TRUST-022 | Dasar penggunaan dan kebebasan penilaian; BP-07/09/10/12 | Akses proyek, hak mengunggah, konfirmasi, pemeriksaan, hak membuat ulasan dan izin memublikasikan masing-masing punya dasar berbeda. Pilih pemirsa/tujuan terpisah untuk ringkasan, nama klien, dokumen, komentar, relasi graph dan data pihak ketiga. | Pemilik profil tidak otomatis pemilik seluruh bukti atau pemegang veto atas penilaian pihak lain; hak penulis/subjek/pemilik informasi dan moderasi harus direkonsiliasi DEC-035 tanpa mengarang dasar hukum. | 008 |
| BR-TRUST-023 | Publikasi, pencabutan dan turunan; BP-07/12/18 | Publikasi hanya konten/versi/tujuan/pemirsa dengan dasar sah, aktif/valid; requested belum visible. Revoke/expiry menolak penggunaan baru termasuk search/preview/ekspor/graph sebelum indeks diperbarui; approved v1 bukan approval v2. | Pisahkan visibility hold/consent revoked dari evidence false. Batas penghapusan/retensi di pihak platform ditentukan policy; tidak menjamin menarik kembali salinan yang telah sah diunduh pihak luar. | 008 |
| BR-TRUST-024 | Trust Passport terseleksi; BP-10/18 | Passport adalah ringkasan bukti yang dibagikan pemilik berwenang: subject, item/source/version/date/scope/outcome/current limitations, issuer/reviewer dan status izin sesuai hak. Pemilik memilih subset yang berhak; tandai ringkasan terseleksi, bukan seluruh profil terverifikasi. | Nama Passport tidak memberi sertifikasi hukum/standar interoperabilitas atau cakupan lengkap. Jumlah bukti tak boleh menggandakan revisi/duplikat sebagai bukti independen. | 009 |
| BR-TRUST-025 | Kesegaran dan sharing Passport; BP-10/12/18 | Passport memuat issued_as_of/cutoff/version/purpose/audience dan cara memeriksa status sumber/izin terkini yang tersedia sesuai fase. Share/ekspor hanya setelah hak isi dan penerima diperiksa kembali; snapshot bukan otorisasi abadi. | Sumber/revocation unavailable → batasi klaim kesegaran/akses, tidak menyajikan snapshot sebagai live-verified. Pemutakhiran/revocation berlaku pada pembacaan baru platform; pengendalian salinan luar tidak dijamin. | 009 |
| BR-TRUST-026 | Batas skor dan metodologi; BP-10/13/17 | Skor universal bukan MVP dan hanya dikembangkan saat cukup bukti serta metodologi terjelaskan/disahkan. Jika skor kelak ada, tampilkan komponen/definisi/versi/jumlah-bukti/kebaruan/coverage/keterbatasan; jangan membuat rumus/bobot/ambang/populasi seolah ditetapkan. | Profil/Passport dasar tetap berguna tanpa skor. AI/rekomendasi fase5 menurut blueprint, bukan penentu verified/keberatan/penilaian manusia atau syarat awal. | 009 |
| BR-TRUST-027 | Keadilan dan keterbatasan bukti; BP-02/10/20 | Tidak ada riwayat, evidence sedikit/privat/unavailable, masa berlaku habis dan belum diperiksa bukan skor nol/tidak kompeten/penipuan. Tampilkan coverage per konteks tanpa menyimpulkan semua proyek/pelanggan; identitas checked bukan kemampuan semua layanan. | Subset Passport tidak boleh memalsukan bahwa cakupan terbatas adalah keseluruhan; ringkasan unknown tidak membuka count/nama rahasia demi transparansi. | 001,004,009 |
| BR-TRUST-028 | Independensi komersial; BP-10/14 | Pembayaran pemeriksaan membiayai lingkup layanan, bukan membeli penilaian kinerja lebih tinggi, review positif atau badge tanpa pemeriksaan. Catat service scope/order/reference terpisah dari evidence/reviewer/outcome/izin. | Langganan/payer/entitlement tidak memberi hak data/hasil pemeriksaan. Harga/refund/SLA layanan dan pemicu komersial ditentukan modul Commercial/DEC-004, tidak diciptakan di Trust. | 002,010 |
| BR-TRUST-029 | Konsistensi aksi, audit dan sumber; BP-12/17 | Keputusan penting menyimpan actor/party/scope/object/source-version/basis-authority/metode/reason/hasil/waktu dan ID aksi/attempt; audit wajib konsisten. Cek ulang hak/versi, duplicate satu efek logis, isi berbeda konflik, callback usang tidak overwrite; unknown reconcile sebelum retry. | Delivery pending/sent/failed berbeda keputusan. Integrasi penerbit/KYC/API/vendor tidak diasumsikan tersedia; unavailable/policy gap ditampilkan, tanpa klaim transaksi semua modul atomik. | 010 |
| BR-TRUST-030 | Bantuan dan akuntabilitas manual; BP-12/19 | Operasi bisa membantu intake/checklist/penugasan/rekonsiliasi pada case dan scope berizin; reviewer sah memutus substansi. Catat sumber/tindakan/hasil/gap/durasi actual/estimate/unknown dan biaya hanya jika basis benar tersedia. | Support tidak menulis konfirmasi/ulasan pihak lain atau menyelidiki dengan menghubungi luar tanpa instruksi. Masalah aplikasi, mutu/terms dan tuduhan penyalahgunaan punya owner/jalur berbeda. | 010 |
| BR-TRUST-031 | Histori, keluar dan retensi; BP-08/12/18 | Atribusi historis tidak dipindahkan karena orang keluar/organisasi rename. Akses historis/ekspor/correction case mengikuti hak resource/tujuan/retensi terkini; exit/arsip/restore tidak otomatis menghapus bukti pihak lain atau menghidupkan grant/izin terminal. | Hold untuk peninjauan tidak memublikasikan payload; durasi retensi/permintaan penghapusan dan dasar akses pihak sengketa DEC-007/035 belum disahkan, bukan kewajiban hukum yang diklaim. | 008,010 |
| BR-TRUST-032 | Metrik dan klaim keberhasilan; BP-12/16/20 | Ukur evidence per jenis/scope, coverage/review status, koreksi/banding, pembagian berizin dan beban bantuan dengan definition_version/unit/cohort/window/timezone/cutoff/source coverage/exclusions/numerator/denominator/unknown. Denominator0 tidak terdefinisi. | Review/confirmation/Passport/verified/bayar tidak menambah North Star; BP-16 kolaborasi lintas pihak selesai dan hasil dikonfirmasi dihitung unik dari sumber sah. Tidak mengarang baseline/target/validasi pelanggan. | 010 |

## 7. Alternatif, kegagalan dan kontrak modul
| Kondisi | Tindak lanjut / pemilik | Jejak dan batas pemulihan |
|---|---|---|
| Bukti minimum/sumber/metode belum cukup | Pemohon melengkapi; reviewer/produk menentukan gap | needs-evidence/unassessable, bukan verified atau fraud; missing policy menahan aksi bergantung |
| Issuer/external source tidak tersedia | Reviewer mencatat apa yang benar-benar dapat diperiksa | Tidak menyimpulkan API penerbit tersedia; external claim tetap berlabel; tanpa kontak luar pada sesi ini |
| Scope berbeda/kontribusi diperselisihkan | Subject/penulis/pihak relevan mengajukan koreksi case | Source party/unit/versi dan standing, tanpa memindahkan pengalaman seluruh organisasi ke actor |
| Nonrespons konfirmasi | Pemohon dapat follow-up/withdraw sesuai policy | Delivery/response terpisah; tanpa forced confirm/rating buruk atau angka batas baru |
| Role/mandat reviewer conflict | Operasi mengusulkan penilai yang memenuhi policy | Tidak self-certify sebagai independen, pending jika belum ada; banding terpisah dari pembuat keputusan |
| Sumber accepted dikoreksi/rework | Acceptance pemilik mutu, Trust meninjau dampak bukti/turunan | old/new/source-effective versus applied; no auto-reopen tugas, hapus kontrak, penalti/refund |
| Ulasan dari outsider atau scope tidak terbukti | Tahan label participant-review; minta bukti standing | Tidak membuat partisipasi dari membership/read grant; jangan membatalkan kritik peserta nyata karena proyek batal semata |
| Konflik opini/fakta, laporan penyalahgunaan | Moderator menilai scope/bukti/tanggapan sesuai policy | Dugaan dan temporary hold berbeda verdict; label/keputusan beralasan, bukan larangan seluruh profil otomatis |
| Isi ingin dipublikasikan tetapi hak child/pihak ketiga kurang | Pemilik informasi/otoritas menilai dasar; pilih subset aman | Ringkasan/file/nama/graph/komentar terpisah; paid/acceptance/confirmation bukan consent umum |
| Revoke/expired saat export/delivery | Proses memeriksa hak efektif lagi | Tolak/kurangi keluaran sesuai policy, bukan cache payload lama; tidak menjanjikan hapus salinan pihak luar |
| Duplicate/race/timeout/audit gagal | Teknologi/operasi menelusuri logical action ID dan source revision | Same ID+payload satu efek, isi beda konflik; unknown reconcile sebelum retry; callback lama tidak overwrite |
| Kasus retensi/penghapusan/hak histori | Pemilik informasi/produk/operasi meninjau dasar sesuai policy | Jejak minimal aman bila diizinkan, payload mengikuti retensi/redaksi; tanpa angka/keharusan hukum rekaan |
| Pembayaran layanan versus outcome tidak sesuai harapan | Commercial mengelola order/ketentuan; Trust reviewer memutus scope bukti | Bayar tidak membeli rating; tidak mengarang hak refund/SLA atau hasil pemeriksaan yang dijamin |
| Passport subset lama tidak current | Pemilik/penilai meninjau sumber/versi/izin yang tersedia | As-of/needs-review/restricted, bukan ringkasan utuh real-time; current rights selalu diperiksa pada penggunaan baru |

### 7.1 Kontrak sumber dan keluaran
| Modul | Dipakai Trust | Keluaran / larangan |
|---|---|---|
| Identity/Join | Identitas subject/actor/party, standing/mandat/resource grant dan actual participation/periode | Trust memberi rujukan pemeriksaan identitas berscope; tidak mengubah membership/admin atau menjadikan verified sebagai akses proyek |
| Capability | Profil/pernyataan kontribusi/sertifikasi/version/source, permission refs | Capability menampilkan outcome Trust, tidak memutus verified/confirmation sendiri. Gunakan evidence ID/case/response yang sama sebagai rujukan, bukan dua hasil independen |
| Agreement | Baseline/criteria/komitmen/perubahan/source terms dan hak penggunaan | Trust membaca konteks berizin, tidak memberi tanda tangan/approval baru atau menyelesaikan konflik kontrak |
| Acceptance | Result/unit/decision/criteria/baseline/version/correction, eligibility/izin pengalaman | Penerimaan mutu bukan izin publikasi/score; ulasan/confirmation tidak menimpa mutu. Hasil koreksi ditautkan ke dampak turunan |
| Orchestration | Source aktual/forecast/obstacle/cutoff/coverage/delay yang benar-benar tersedia | Alert ack/input ready/SLA breach bukan performance verdict; fase engine tidak diasumsikan aktif |
| Commercial (planned) | Reference order/lingkup layanan dan status sumber bila ada | Tidak membeli rating/grant/positive review. Paket/harga/refund/SLA layanan/entitlement menunggu sesi19–20 |
| Platform Operations (planned) | Case/assignment/standing/moderation/appeal/manual cost evidence | Batas keputusan/substance/eskalasi sesuai sumber, tanpa menjanjikan arbitrase atau operator universal |
| Insights/Discovery (sebagian planned) | Bukti/context/izin/definition/coverage/correction refs | Tidak memakai data privat sebagai sinyal tersembunyi; universal score/metodologi/pemilihan kandidat tetap scope/fase yang disahkan |

Kontrak ini konseptual, bukan endpoint/API/integrasi terpasang atau jaminan atomisitas lintas modul. Aksi yang memerlukan sumber baru ditahan jika proyeksi belum applied; hak dicabut tidak menunggu rekonsiliasi. Bukti source unavailable tidak diganti dengan current version lain atau cache privat agar badge terlihat lengkap.

## 8. Operasi manual, audit dan dukungan
1. Intake case: catat siapa bertindak untuk pihak mana, resource/version/scope, tujuan, dasar standing/otoritas dan gap. Operator hanya melihat bahan yang diperlukan pada scope tugas.
2. Penugasan: tentukan reviewer/penilai/moderator fungsi yang sah, conflict declaration dan kebutuhan pemisahan. Tugas menyiapkan bahan tidak otomatis tugas memutus.
3. Pemeriksaan/tanggapan: catat sumber/checklist/method_version, apa yang dilihat/tidak bisa diperiksa dan keterbatasan. Mencatat request tidak menyatakan pihak lain sudah menjawab. Tidak mengarang wawancara/issuer verification.
4. Putusan/penanganan: actor berwenang mengesahkan outcome/reason/source/versi. Case aplikasi ke support; substansi mutu/terms ke pihak berwenang; laporan konten/ketepatan bukti ke moderator.
5. Delivery/propagasi: ringkasan minimum/rujukan berizin, recipient dicek ulang; status queued/sent/failed berbeda putusan/confirmation. Penundaan delivery tidak mengulang outcome atau memberi hak lama.
6. Penutupan case: tampilkan hasil dan sisa/gap/owner, hak akses/retensi yang berlaku serta jalur koreksi/banding. Close bantuan bukan bukti mutu accepted, semua kewajiban selesai atau reputasi divalidasi.

Audit minimum: action/case/evidence/review/permission IDs, actor/party/resource/scope/base+source+method/policy revisions, source authority/izin, effective_at/recorded_at, reason/outcome known-unknown dan logical_action/attempt ID. Sebelum/sesudah hanya konten yang aman; token/kredensial/berkas privat tidak menjadi log publik. Audit wajib gagal tidak boleh diakui sukses; setelah timeout reconcile ke sumber/ID. Unknown dan failed pasti berbeda.

Catatan bantuan menambahkan assignment, tindakan yang benar-benar dilakukan, hasil/gap, duration value dan jenis actual/estimate/unknown. Biaya hanya dengan basis yang tersedia, bukan rate/harga/penghematan fiktif; unknown bukan0/gratis. Angka SLA, kapasitas reviewer, berapa hari banding, kanal, retensi, skala rating dan jumlah revisi gratis belum dipilih. Sesi ini tanpa kontak pihak lain/riset eksternal karena pertanyaan berupa rincian blueprint/repo, bukan fakta hukum atau layanan vendor yang perlu diklaim.

## 9. Metrik, risiko dan contoh
### 9.1 Metrik dengan unit dan denominator
| Ukuran | Definisi / sumber | Pencegahan klaim keliru |
|---|---|---|
| Cakupan bukti | Subject/evidence unik per jenis/scope dan status declared/checked/confirmed/expired/unassessable dari source revision | Jangan menjumlah versi atau tipe berbeda sebagai bukti independen; evidence count tidak berarti kompeten |
| Kelengkapan pemeriksaan | Case dengan minimum terpenuhi / case applicable menurut definisi/kohor; gap/metode/coverage terlihat | Pending/source unavailable bukan gagal pasti/verified; denominator0 undefined |
| Waktu layanan | Interval dari event start yang didefinisikan ke outcome/cutoff, pisah open/paused/closed dan metode manual/lanjutan | Target/jendela/pause belum dipilih, bukan SLA produksi; umur banding bukan kualitas hasil |
| Konfirmasi | Request eligible dan respons confirmed/declined/needs-correction/nonresponse per kontribusi/scope | Nonrespons tidak memberi rating buruk; sent bukan confirmed dan request berulang bukan pengalaman baru |
| Ulasan | Eligible/released/withheld/revised/disputed per keterlibatan/author/subject/unit dan konflik | Review count/positivity bukan total kualitas; jangan menghapus cancelled/negative agar kohor tampak baik |
| Koreksi/banding | Case/reason/outcome per source scope, overturned/upheld/remand/unknown serta coverage/usia case | Dugaan bukan terbukti; overturned count perlu konteks metode/kohor; no hidden denominator exclusions |
| Sharing/Passport | Issued/shared/opened/restricted per issued version/purpose/current rights dan cutoff | Share/open bukan kerja sama baru/keberhasilan atau persetujuan penerima; subset bukan seluruh bukti |
| Beban operasi | Durasi actual/estimate/unknown dan biaya langsung berbasis per case/org/proyek | Belum ada biaya/baseline/target yang terukur, tidak mengklaim efisiensi/validasi pelanggan |
| Keberhasilan BP-16 | Referensi collaboration ID lintas pihak selesai dan hasil dikonfirmasi source Acceptance/Agreement sah | Evidence/review/Passport/badge/pembayaran/arsip tidak menambah sukses; satu kolaborasi tidak dihitung per versi/tahap |

Semua laporan memuat definition_version, unit/cohort/window/timezone, source cutoff/coverage, exclusions, numerator/denominator serta unknown. Denominator0 tidak terdefinisi. Pemirsa yang hanya berhak subset tidak mendapat klaim total jaringan. Periode/kohor/baseline/target belum disahkan; skor, korelasi Trust dengan hasil dan manfaat ekonomi belum dibuktikan. Data privat tidak digunakan untuk laporan/ranking tanpa dasar tujuan yang sah.

### 9.2 Risiko / asumsi dan kebutuhan bukti
| Risiko / asumsi | Respons U dan bukti yang perlu dicari |
|---|---|
| Satu badge menyesatkan scope | Pisahkan jenis/provenance/source/date/coverage; simulasi pembaca memahami keterbatasan saat fase review/pilot nanti |
| Reviewer conflict atau payer memengaruhi hasil | Penugasan/conflict/pemisahan/bukti outcome, komersial terpisah; belum ada independensi organisasi atau audit eksternal yang diklaim |
| Penilaian tidak adil dari delay/kurang riwayat | Konteks baseline/perubahan/hambatan dan unknown; tidak membuat blame/skor dari alert; uji contoh negatif |
| Ulasan palsu/duplikat/kolusi/retaliasi | Actual involvement, unit/actor/relasi dan declaration, jalur report/appeal; threshold/sanksi/timing belum dipilih |
| Hak subjek dipakai menekan kritik | Standing/koreksi/respons dan moderasi beralasan, bukan subject veto otomatis; hak penulis dan informasi pihak ketiga direkonsiliasi |
| Kebocoran child/client/relasi dari ringkasan/Passport | Izin per konten/tujuan/pemirsa, preview, current-right checks pada read/delivery/export; subset omission tidak membocorkan yang privat |
| Snapshot lama mengalahkan revoke/koreksi | As-of/version/cutoff/current rights/needs-review, no izin abadi; batas kontrol salinan luar dijelaskan |
| Banyak proses manual mahal/lambat | Case/durasi/basis biaya nyata dan gap owner; jangan mengarang SLA/kapasitas atau memaksakan otomasi dini |
| Ketiadaan data dianggap0 atau pelanggan tervalidasi | Unknown/source unavailable berbeda nol; rencana bukti/pilot kelak, bukan hasil wawancara/research fiktif |
| Expiry/withdraw dianggap penipuan | Dimensi validity/permission/outcome terpisah; recheck/correction case, bukan label fraud otomatis |

### 9.3 Contoh A/B/C/D (A — ilustrasi BP-11)
A koordinator, B penyedia teknologi, C implementasi dan D profesional keamanan independen. B boleh menyatakan kontribusinya pada paket teknologi v1; pengalaman A atau semua pekerjaan C/D tidak otomatis milik B atau semua pegawai B.

A yang mempunyai standing dapat mengonfirmasi bahwa B benar terlibat pada scope v1. Konfirmasi itu berbeda dari putusan penerimaan mutu hasil dan izin mengumumkan nama klien. Bila hasil B accepted tetapi izin dokumen hanya untuk pemeriksaan proyek, B tidak boleh menyalin dokumen tersebut ke Passport publik.

C menulis umpan balik atas keterlambatan input B. Catatan harus membedakan baseline yang sudah diubah sah, aktual/forecast dan hambatan yang diketahui; alert atau SLA saja tidak membuktikan B bersalah. B dapat menanggapi/mengajukan koreksi sumber tanpa menghapus komentar C sepihak. Bila dugaan penyalahgunaan diajukan, moderator menilai dengan policy dan bukti; report bukan verdict.

D boleh membuat pengalaman pribadi scope keamanan yang benar dikerjakannya; ia bukan anggota A otomatis. D baru dengan sedikit riwayat bukan berarti tidak mampu. Saat D berbagi ringkasan bukti, pemirsa melihat subset/source/date/limits yang diizinkan, tanpa skor universal atau data C/B yang privat.

B membayar layanan pemeriksaan identitas: reviewer tetap hanya menyatakan apa yang diperiksa, tidak menaikkan penilaian kinerja. Setelah sertifikat berakhir atau source/correction/izin berubah, tampilan diperbarui/ditahan sesuai sumber; snapshot lama tidak menjamin status kini. Seluruh cerita ilustratif, bukan pelanggan/wawancara/hasil uji nyata.

## 10. Skenario peninjauan bisnis
24 SC ini Given/When/Then untuk meninjau aturan, **bukan AC aplikasi atau hasil tes**. Policy/timing/standing/format/phase fixture belum mengesahkan konfigurasi produksi.
| ID | Skenario / Given–When–Then | BR terkait |
|---|---|---|
| SC-TRUST-001 | Klaim dan scope pemeriksaan — Given organisasi B menambahkan klaim sertifikasi dengan sumber/versi dan Trust baru memeriksa identitas organisasi. When profil ditinjau. Then klaim sertifikasi tetap belum diperiksa, identitas checked hanya scope terkait; tidak muncul verified universal atau proyek fiktif. | 001,004,005,008 |
| SC-TRUST-002 | Atribusi kontribusi dan keluar — Given pegawai hanya mengerjakan sebagian paket dan kemudian keluar atau organisasi rename. When pengalaman/histori ditampilkan. Then kontribusi actor/party/unit yang asli tetap, pengalaman organisasi tidak diwariskan ke semua anggota atau dipindahkan ke party pengganti. | 002,031 |
| SC-TRUST-003 | Grant proyek bukan izin Trust — Given admin B punya read grant proyek namun tak punya mandat konfirmasi atau izin publikasi bukti klien. When ia meminta confirmed atau membagikan bukti. Then tindakan bergantung ditahan tanpa membuka child/nama klien; membership/admin/grant tidak menggantikan dasar tindakan/penggunaan. | 003,022 |
| SC-TRUST-004 | Pemeriksaan dengan gap dan konflik — Given pengajuan belum punya metode/bukti cukup dan reviewer awal adalah pemohon sendiri. When operasi menyiapkan pemeriksaan. Then case/gap/konflik dicatat, penugasan yang memenuhi policy diminta; tidak menghasilkan independent verified atau memalsukan reviewer/hasil. | 006,007,008,030 |
| SC-TRUST-005 | Batas berlaku — Given sertifikat berakhir pada T dengan histori sah. When waktu sumber mencapai T. Then klaim sertifikasi aktif dihentikan sesuai usulan capability, histori berizin tetap berscope, expired tidak menjadi fraud; recheck baru tidak mewarisi pass. | 009,027 |
| SC-TRUST-006 | Konfirmasi scope tepat — Given target eligible memiliki dasar keterlibatan dan melihat contribution v1 yang berizin. When ia confirm scope kontribusi itu. Then respons actor/party/scope/versi/tanggal tercatat tanpa membuat quality acceptance, pemeriksaan universal atau izin publikasi. | 010,011 |
| SC-TRUST-007 | Nonrespons dan pengalaman luar — Given pengalaman luar platform masih self-claim dan permintaan konfirmasi hanya terkirim/tidak dijawab. When profil dievaluasi. Then status request/delivery berbeda; tidak auto-confirm, menilai buruk, atau membuat hasil/partisipasi internal palsu. | 005,011 |
| SC-TRUST-008 | Perubahan klaim — Given respons mengacu v1 dan pemilik mengubah kontribusi secara material menjadi v2. When ia ingin memakai confirmation lama. Then v1 tetap tertaut, v2 perlu request/review yang relevan, bukan mewarisi confirmed; koreksi ditelusuri tanpa rewrite sumber. | 004,010,011,018,021 |
| SC-TRUST-009 | Kinerja kontekstual — Given input B terlambat setelah perubahan baseline yang disetujui dan hasil C masih partial/rework. When catatan kinerja diringkas. Then versi/aktual versus forecast/hambatan/source acceptance dan coverage ditampilkan; alert/done/receipt/paid bukan salah/accepted/sukses otomatis. | 012,013,027 |
| SC-TRUST-010 | Penulis ulasan eligible — Given D independen benar-benar terlibat pada paket yang kemudian batal, sedangkan E hanya pemirsa luar. When mereka mencoba memberi ulasan pengalaman. Then D dievaluasi menurut scope/timing policy keterlibatan tanpa disyaratkan proyek sukses semata, E tidak dapat mengaku pengalaman; keduanya tetap butuh dasar publikasi yang tepat. | 014,016 |
| SC-TRUST-011 | Isi opini dan fakta — Given penulis eligible hendak menilai kualitas/proses dan sebagian evidence private/unknown. When ulasan diajukan. Then dimensi/periode/sumber fakta/opini/keterbatasan dipisahkan, tuduhan tidak disajikan sebagai fakta platform dan skala/bobot yang belum dipilih tidak dibuat. | 015,017 |
| SC-TRUST-012 | Ulasan ganda dan insentif — Given satu pengalaman ditulis ulang atau ada insentif/conflict yang perlu diperiksa. When ulasan dihimpun. Then duplikat/versi/relasi tertaut dan bukti independen tidak digandakan; dugaan manipulasi bukan otomatis pelanggaran terbukti atau skor lebih tinggi. | 017,032 |
| SC-TRUST-013 | Tanggapan tanpa penghapusan sepihak — Given subjek tidak setuju ulasan dari peserta eligible. When ia memberi tanggapan/mengajukan koreksi. Then tanggapan/case tertaut, subjek tidak mengedit ulasan pihak lain atau memperoleh veto semua kritik; hak bukti privat tetap diperiksa. | 018,022 |
| SC-TRUST-014 | Laporan belum terbukti — Given laporan penyalahgunaan diajukan dengan scope dan bukti terbatas. When moderator meninjau. Then laporan tetap dugaan, pembatasan sementara hanya sesuai policy/otoritas/reason/scope; tidak mengubah kontrak/putusan mutu atau memublikasikan isi privat. | 019,003 |
| SC-TRUST-015 | Banding dan pemisahan penilai — Given pihak eligible menentang putusan moderasi/verifikasi dan penilai awal mempunyai konflik. When banding diajukan. Then scope/alasan/sumber tertaut dan penilai banding memenuhi pemisahan policy; bila tak tersedia pending/gap, bukan self-approval atau pembatalan putusan otomatis. | 020,007 |
| SC-TRUST-016 | Koreksi dan callback usang — Given source acceptance/evidence berubah sah dari v1 ke v2 dan proyeksi profil belum mengikuti. When event koreksi dan callback lama datang. Then effective versus applied/gap terlihat, versi baru tidak ditimpa lama; turunan dinilai ulang tanpa menerima/membayar ulang domain lain. | 021,029 |
| SC-TRUST-017 | Pisah pemirsa dan hak — Given ringkasan pengalaman berizin bagi network tetapi file/nama klien/graph tidak. When profil/search/Passport disusun. Then hanya konten dan tujuan sah dipakai, bukan memakai grant proyek, confirmation atau consent ringkasan untuk seluruh child. | 022,023 |
| SC-TRUST-018 | Revoke saat serah — Given izin v1 dicabut setelah export/share diminta tetapi indeks/queue belum berubah dan actor sudah keluar. When konten/delivery/ekspor hendak diserahkan. Then hak efektif diperiksa dan akses baru ditahan, grant terminal tidak pulih; histori minimal hanya sesuai dasar sah. | 003,023,031 |
| SC-TRUST-019 | Passport subset jujur — Given pemilik memilih dua bukti berizin dari profil dengan cakupan berbeda. When ringkasan Passport dibuat. Then subject/source/version/date/scope/limitation dan cutoff tampak sebagai subset terseleksi, tidak mengaku lengkap atau verified semua kemampuan, tanpa membocorkan item privat yang dihilangkan. | 024,025,027 |
| SC-TRUST-020 | Passport lama dan sumber unavailable — Given Passport snapshot v1 telah dibagikan lalu salah satu sumber dikoreksi atau status izin kini tak dapat diperiksa. When tautan platform dibuka lagi. Then status kesegaran/akses dibatasi dengan gap, snapshot tidak mengalahkan revoke; tidak menjanjikan menarik salinan luar yang terlanjur sah diunduh. | 025,023,029 |
| SC-TRUST-021 | Skor dan no history — Given profil baru tanpa riwayat atau bukti terbatas/expired dan belum ada metodologi skor yang disahkan. When profil/Passport/seleksi ditinjau. Then tampil bukti belum cukup beserta keterbatasan, bukan skor nol/reputasi buruk; tidak membuat skor universal atau membelinya lewat paket. | 026,027,028 |
| SC-TRUST-022 | Bayar pemeriksaan — Given B membayar layanan pemeriksaan scope tertentu dan evidence masih kurang. When hasil pemeriksaan dibuat. Then biaya/order terpisah dari outcome, case meminta gap atau memberi hasil terbatas; tidak otomatis verified, positif atau kinerja lebih tinggi. | 028,006,008 |
| SC-TRUST-023 | Bantuan, unknown dan delivery — Given operator hanya punya scope bantuan dan aksi penting kehilangan konfirmasi atau audit wajib belum pasti. When operator/retry/notifikasi menangani kasus. Then sumber/action ID direkonsiliasi sebelum pengulangan, hak terkini dan atribusi dijaga, delivery bukan putusan, durasi unknown tidak diisi nol dan operator tidak menulis respons target. | 029,030,003 |
| SC-TRUST-024 | Metrik dan status terpisah — Given satu kolaborasi punya banyak bukti/review/versi/Passport tetapi hasil masih diperiksa atau kewajiban terbuka. When laporan cohort kosong/parsial atau histori arsip diekspor. Then unit/coverage/unknown/denominator0 dijelaskan; Trust event/paid/arsip tidak menambah sukses BP-16 atau memulihkan hak. | 032,012,031 |

## 11. Hubungan spesifikasi fitur sesi18
[SPEC-TRUST](../02-features/09-trust.md) kini10 fitur substantif/66 AC formal Given/When/Then positif dan negatif. Setiap fitur memuat BP/BR/fase/dependensi/akses/prasyarat, alur normal-alternatif-gagal, layar/aksi/field-validasi, status/efek/notifikasi/audit.32 BR seluruhnya punya AC langsung dan24 SC dipetakan; semua AC belum dieksekusi. BR/SC sesi17 tidak diubah. Planned/belum AC dalam checkpoint sesi17 adalah historis.
| ID fitur aktual | Paket / fase | BR terkait | AC khusus |
|---|---|---|---|
| FEAT-TRUST-001 | Profil kepercayaan dan provenance; P1/MVP bukti dasar dan label; tanpa skor universal | 001,002,004,005,027 | 001–006 |
| FEAT-TRUST-002 | Kasus pemeriksaan dan validitas bukti; P1 pemeriksaan dasar/manual; pemeriksaan/integrasi lanjutan P2/fase3 sesuai kesiapan | 006,007,008,009,028 | 007–012 |
| FEAT-TRUST-003 | Konfirmasi pengalaman berlingkup; P1 konfirmasi dasar; reminder/integrasi lanjut hanya setelah policy/fase | 010,011 | 013–018 |
| FEAT-TRUST-004 | Catatan hasil dan konteks kinerja; P1 ringkasan hasil/konteks; analisis kinerja lebih dalam mengikuti fase dan data | 012,013,027 | 019–024 |
| FEAT-TRUST-005 | Ulasan peserta dan integritas; P1 feedback terstruktur; release/timing dan mekanisme integritas lanjutan memerlukan policy | 014,015,016,017 | 025–030 |
| FEAT-TRUST-006 | Tanggapan, koreksi dan propagasi; P1 jalur tanggapan/koreksi dasar; rekonsiliasi turunan berkembang sesuai fase | 018,021 | 031–036 |
| FEAT-TRUST-007 | Laporan, moderasi dan banding; P1 jalur penanganan dasar/manual; pendalaman policy bertahap, tanpa arbitrase otomatis | 017,019,020 | 037–042 |
| FEAT-TRUST-008 | Hak penggunaan, publikasi dan histori; P1 kendali dasar resource/tujuan/pemirsa, revoke dan akses historis bersyarat | 003,022,023,031 | 043–048 |
| FEAT-TRUST-009 | Trust Passport dan batas metodologi; P1 ringkasan bukti berizin; format Passport lebih lanjut bertahap; skor universal lanjutan bersyarat, AI fase5 | 024,025,026,027 | 049–054 |
| FEAT-TRUST-010 | Operasi, audit, komersial dan metrik; P1 catatan/manual/audit/metrik dasar; integrasi/analitik lanjutan sesuai fase | 028,029,030,031,032 | 055–060 |

## 12. Keputusan pemblokir dan kelanjutan
| Keputusan / pemilik fungsi | Pilihan / alternatif | Rekomendasi U dan dampak |
|---|---|---|
| DEC-033 bersama005/006/015; produk/Trust/operasi dan pemilik sumber/subject | Jenis/minimum/metode/checklist/penilai/conflict/expiry/recheck, target/standing/unit konfirmasi; manual dasar versus pemeriksaan/integrasi lanjutan | Scope/versi dan outcome terbatas, gap belum verified/fraud, reviewer konflik tidak dilabel independen, konfirmasi tidak menerima mutu/izin. Finalisasi fitur001–004/010 menunggu keputusan terkait. |
| DEC-034 bersama005/010/011/015; produk/Trust, peserta/author/subject dan moderator/penilai banding | Eligibility/unit/timing/skala/dimensi/release/response/edit/withdraw, dedup/insentif, report/hold/reviewer/standing/appeal/disposisi; subject veto versus proses moderasi beralasan | Feedback peserta nyata dengan fakta/opini/konteks, kritik tidak hilang karena cancelled/negative, dugaan bukan verdict, penilai banding terpisah sesuai policy. Finalisasi005–007 tertahan; tidak mengarang angka/sanksi/validitas hukum. |
| DEC-035 bersama007/015/022/025/029/032; pemilik informasi/akses, produk/Trust/teknologi/komersial dan Insights | Dasar tiap konten/tujuan/pemirsa/author-subject rights, retensi/redaksi/case standing, Passport subset/as-of/share/format, score methodology gates/coverage dan metrik | Izin resource terpisah, revoke berlaku pada penggunaan baru, Passport subset bukan verified lengkap, no-history bukan nol, bayar bukan rating. Finalisasi008–010 dan lintas modul perlu pilihan ini; skor universal tetap lanjutan bersyarat. |

Tidak ada persetujuan baru. DEC-001–035 seluruhnya OPEN, individu/kuorum belum ditetapkan. Prioritas: provenance/scope/metode dan otoritas → actual involvement/review/koreksi/banding → dasar publikasi/Passport/retensi serta metodologi/mutu.

32 BR seluruhnya memiliki fitur/AC langsung dan SC pada [traceability](../00-governance/traceability.md). Sesi18 SPEC-TRUST selesai sebagai draf; berikutnya sesi19 BUS-COMMERCIAL. Pendalaman sesi39 dan rekonsiliasi43–45 tetap diperlukan setelah modul/lintas/delivery tersedia. Bisnis dan spesifikasi Trust substantif dapat ditinjau sebagai draf, belum approved/diimplementasikan/diuji; keseluruhan belum memenuhi kriteria siap ditinjau plan.

## Pendalaman39 —17 November2026
[Review Trust](../00-governance/reviews/39-trust.md) meninjau66 AC/10 area per-fitur/16 fixture/5 gap policy.32 BR/66 AC baseline tetap dansemua reviewed-design/not-run.
Penjelas U:subject/author/actor/content-owner berbeda,claim/verification/confirmation/kinerja/usage rights terpisah. Source evidence version baru tidak mewarisi badge/response/consent lama. Actual involvement danindependensi perlu basis;sent/read/diam/self-response bukan konfirmasi independen. Paid verification tidak membeli rating/outcome.
Review kritik negatif/nonsuccess tidak otomatis ditolak ataudiveto subject;tetap cek timing/content/rights. Report adalah dugaan,temporary restriction membutuhkan source authority/scope/reason,banding tidak membatalkan putusan otomatis. Reviewer berkonflik/tak tersedia menghasilkan pending/gap,bukan self-approval independent.
Passport berlabel selected subset/as-of/source/limits,bukan lengkap/verified universal;private omissions/counts tidak bocor. No-history/private/expired/unavailable bukan0/buruk/fraud. Score universal menunggu evidence/method/phase,AI bukan syarat MVP. Current rights padaread/delivery/history/export menahan revoke segera,sekalipun snapshot/index lama.
DEC033/034/035 terkait tetap OPEN. Source-effective/applied/delivery/unknown audit terpisah,reconcile logical action dahulu. Review39 selesai sebagai draf setelah save/verify,next40 Commercial.
