# BUS-AGREEMENT — Kesepakatan, komitmen dan perubahan kolaborasi

## Contoh alur bisnis

A dan B sepakat bahwa keluaran paket terdiri dari berkas integrasi dan panduan serah terima. Di tengah pekerjaan A meminta satu keluaran tambahan.

**Langkah kerja.** Penyusun mengusulkan revisi dan mencatat dampaknya pada biaya, waktu, tanggung jawab serta kriteria. Wakil yang berwenang menilai revisi sesuai pihak yang terdampak.

**Hasil yang diperiksa.** Catat versi yang sudah efektif dan waktu berlakunya. Pemeriksa dapat mengetahui kriteria yang mengikat kiriman lama maupun kiriman berikutnya.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/05-agreement.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-AGREEMENT |
| Status | review-ready sebagai draf bisnis sesi 9; belum approved/diimplementasikan atau divalidasi pelanggan |
| Tanggal | 10 November 2026 |
| Sumber arah | [Blueprint](../Business_Orchestration_Network.md), BP-06 §6.2, BP-08/09 terutama; BP-04/07/11/12/13/14/16/17/19 terkait |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | 2288c8b2d153f0937e59dd9108d7e99aa0e60da8 |
| Fondasi tersedia | [Identity](../02-features/01-identity.md), [BUS-JOIN](04-join.md) dan [SPEC-JOIN](../02-features/04-join.md) fitur003/004/007–010 |
| Revisi sumber Join | bisnis257eb50692fce74d1d3804c1fd9752ab230a66d3; fitur9bd1630f205fd5b186166cbbd0d0574b71e28678 |
| Fase | P1 pencatatan kesepakatan, scope/peran/ketentuan, approval dan perubahan dasar; integrasi/otomasi lanjutan bertahap, AI/skor universal/pembayaran kompleks bukan P1 |
| Cakupan sesi | 26 BR/20 SC bisnis sesi9; dipetakan ke10 fitur/66 AC nyata pada sesi10, seluruh AC belum dieksekusi |
| Dependensi planned | Workspace, Acceptance, Orchestration, Trust, Commercial, Operations/Insights; domain-model/access-data/integrations-events/quality-operations |
| Keputusan OPEN | DEC-006/007/010/014/018/019/020 terkait; DEC-021/022/023 baru di [decisions](../00-governance/decisions.md) |

## 1. Tujuan, nilai dan batas
Membentuk acuan kerja bersama yang menjelaskan **pihak mana berkomitmen pada hasil apa, siapa bertanggung jawab dan menerima hasil, ketentuan mana berlaku, serta bagaimana perubahan menjadi efektif**. Pemilik proyek/koordinator dapat menelusuri komitmen lintas pihak; penyedia memahami batas scope, dasar biaya/jadwal dan proses penerimaan. Informasi tidak hanya tersebar di percakapan.

**B** = arah blueprint, **U** = detail turunan yang diusulkan, **A** = ilustrasi. Struktur baseline/term-set/paket/versi, nama status, checklist minimum/gate, daftar approval dan formula metrik adalah U. Tidak ada keputusan pemilik baru, wawancara, validasi pasar, harga, TTL/SLA, tarif/pajak, metode tanda tangan atau klaim sah hukum yang dibuat. Draf aplikasi/approval tercatat bukan jaminan validitas hukum perjanjian; bentuk hubungan, metode bukti dan ketentuan yang mengikat perlu keputusan/review sesuai DEC-010/021.

Agreement di sini adalah **acuan kesepakatan/komitmen terstruktur beserta rujukan bukti**. Bukan klaim semua hubungan memakai satu bentuk kontrak atau otomatis joint venture. Satu kolaborasi dapat mempunyai baseline bersama serta lingkup/ketentuan per paket/pihak sesuai policy; unit final DEC-021. Dokumen eksternal boleh dirujuk dengan versi/asal/izin dan aturan prioritas yang ditetapkan, tidak otomatis ditimpa teks aplikasi.

### Pemilik proses dan batas modul
- Organisasi pemilik/koordinator bersama wakil pihak yang mempunyai kewenangan atas keputusan masing-masing memiliki proses kesepakatan. Produk/operasi menjaga alur dan bantuan, bukan memutus bisnis pelanggan.
- Identity memiliki actor/party/membership/mandat; Join memiliki partisipasi/acceptance peran/akses yang disepakati; Agreement memiliki versi komitmen/ketentuan dan perubahan; Workspace menjalankan tugas/dokumen; Acceptance memutus hasil; Orchestration menghubungkan dependensi; Commercial mencatat paket platform/penagihan sesuai fase.
- **Terms approved ≠ Join accepted ≠ partisipasi active ≠ grant-ready ≠ kolaborasi active ≠ kerja selesai ≠ hasil diterima ≠ pembayaran selesai.** Rujukan dapat dipakai bersama tetapi bukti/status tidak disalin sebagai pengganti keputusan lain.
- Pembeli layanan platform mengikuti organisasi koordinator BP-14. Kompensasi proyek A→B berbeda dari langganan platform; peserta undangan tidak otomatis membeli paket. Tarif/komisi/pemicu biaya platform tidak ditetapkan modul ini.

## 2. Aktor, peran dan kewenangan
| Aktor/pihak | Tanggung jawab/tindakan | Batas |
|---|---|---|
| Pemilik proyek/sponsor | Menetapkan tujuan, batas utama dan menyetujui keputusan yang masuk mandatnya | Bukan wakil otomatis perusahaan mitra atau pelanggan akhir |
| Organisasi koordinator/koordinator operasional | Menyusun paket, pihak, jadwal, dampak dan daftar review | Edit/usul tidak otomatis approve biaya/terms/penerimaan hasil |
| Wakil party organisasi | Meninjau/menyetujui/menolak scope/terms atas party dengan mandat cocok | Membership/admin saja tidak cukup; hak diperiksa saat keputusan |
| Profesional independen | Berkomitmen untuk dirinya sesuai scope/otoritas | Tidak memakai mandat organisasi lain atau membutuhkan perusahaan fiktif |
| Penanggung jawab utama hasil | Akuntabilitas atas hasil/scope efektif dan tindak lanjut | Satu hasil satu penanggung jawab utama; pelaksana dapat lebih dari satu |
| Pemberi penerimaan hasil | Menilai hasil atas kriteria/versi yang disepakati melalui Acceptance | Hak approve terms bukan otomatis hak menerima seluruh hasil |
| Reviewer komersial/data/ketentuan | Meninjau kelengkapan/sumber/risiko dalam scope ditugaskan | Saran review bukan approval pihak atau validasi legal otomatis |
| Pemilik informasi/akses | Menetapkan pembagian informasi sesuai resource/tujuan/pemirsa | Perjanjian/partisipasi satu scope tidak membuka semua proyek |
| Operasi platform | Membantu checklist, versi, jadwal review dan rekonsiliasi sumber | Berkasus; tidak menandatangani atau mengisi approval fiktif |

Peran dapat dirangkap bila policy/mandat mengizinkan; aturan konflik kepentingan/self-approval belum disahkan. Party pemilik hasil, actor pelaksana, pihak pembayar, reviewer dan pemberi penerimaan tidak dianggap sama secara otomatis. Individu pemegang fungsi, kuorum dan katalog hak tetap DEC-006/018/021.

## 3. Objek, input, output dan minimum konseptual
| Objek/input | Informasi pokok | Output/invariant |
|---|---|---|
| Konteks kolaborasi | ID, pemilik/koordinator/penghubung pelanggan akhir, pihak organisasi/independen, asal kebutuhan/Join | Party jelas, bukan semua kontak/anggota otomatis peserta |
| Baseline/term-set | ID/revisi, scope/pihak/paket, konten/rujukan dokumen/versi/izin, status approval/effectivity | Hanya versi/scope efektif acuan kerja; konflik sumber diberi gap |
| Paket dan hasil | Hasil/scope/include-exclude, kontribusi, penanggung jawab utama, pemberi penerimaan, criteria/version | Kriteria hasil berbeda kualifikasi kandidat; jangan kehilangan owner pada tugas bersama |
| Jadwal/dependensi | Milestone/waktu/zona, input, hasil pendahulu/penerus, pihak/sumber dan batas respons | Tanggal/kapasitas belum jelas ditandai gap, bukan SLA default |
| Ketentuan komersial | Pembayar/penerima/model/basis/mata uang/periode/pemicu/jadwal/masalah dan rujukan persetujuan | Nilai hanya yang benar disediakan/disepakati, bukan angka buatan |
| Penggunaan hasil/data | Rujukan ketentuan kepemilikan/penggunaan, party/scope/versi, tujuan/pemirsa/izin sumber | Tidak memberi akses/ownership/publikasi otomatis dari paid/active |
| Rencana review/keputusan | Siapa wajib memutus apa, versi/scope, mandat/kuorum/policy, hasil/alasan/waktu | Approval terpisah per kebutuhan keputusan; diam bukan setuju |
| Usul perubahan | Base_revision, diff, alasan, impact/gap/owner, pihak terdampak, effective time/conditions | Proposed bukan effective; histori/basis kerja lama tidak ditimpa |
| Masalah/pause/close | Case, reason/scope/otoritas/waktu, status hasil/kewajiban/pembayaran/akses dan tindak lanjut | Tidak menghapus kontrak/hasil/dana melalui satu status |
| Jejak/operasi/metrik | Actor/party/source/version, audit/ID aksi, durasi berlabel, kohor/definisi/cutoff | Bukti aman sesuai izin; bukan wawancara atau laporan lengkap palsu |

### Unit dan prasyarat
Draf boleh menyimpan ketidaklengkapan, tetapi pengajuan yang bergantung ketentuan wajib membutuhkan minimum yang jelas. Baseline bersama memuat konteks/aturan bersama; paket menyebut ketentuan spesifik dan pihak yang harus menyetujuinya. **Prioritas sumber, ketergantungan antar term-set dan perubahan parsial harus didefinisikan**, bukan semua attachment otomatis berlaku. Hal yang belum disepakati tidak diisi kosong sebagai nol/gratis/tidak berlaku.

Pemicu proses: kebutuhan/Join siap dibahas; komitmen baru; perubahan scope/biaya/waktu/pihak; masalah/permintaan pause/cancel; hasil siap diperiksa/ditutup. Akhir proses modul: baseline efektif atau usul ditolak/dibatalkan, perubahan efektif, kasus punya keputusan/tindak lanjut, atau penutupan tercatat dengan hasil/kewajiban terpisah. Bukan bukti seluruh proyek berhasil.

## 4. Proses normal dan handoff
### 4.1 Menyusun baseline
1. Penyusun memilih party/konteks kolaborasi yang boleh diwakili; ambil rujukan kebutuhan/Join yang sah tanpa menyalin data privat otomatis.
2. Identifikasi pemilik/koordinator/pelanggan akhir dan pihak. Tetapkan scope/paket/hasil/include-exclude serta siapa penanggung jawab utama dan pemberi penerimaan.
3. Sepakati kriteria hasil/metode/bukti/perbaikan yang relevan. Susun jadwal, input, dependensi dan kapasitas bersumber/berizin dengan gap yang jelas.
4. Susun ketentuan kompensasi/komersial dan penggunaan hasil/data yang diperlukan; rujuk dokumen eksternal/versi dan aturan sumber.
5. Tinjau checklist minimum, daftar keputusan/pihak/mandat, scope konten yang boleh diketahui masing-masing dan rujukan policy. Hasilnya draf lengkap atau needs-decision, bukan auto-approved.

### 4.2 Review, persetujuan dan efektivitas
1. Ajukan versi/scope tertentu beserta minimum/sumber yang dapat ditinjau pihak berhak.
2. Reviewer memberi usul/klarifikasi; actor party yang diwajibkan memberi approve/reject dengan rujukan mandat, versi/isi, scope, alasan dan waktu.
3. Gap atau rejection menahan gate terkait; revisi konten menjadi versi tertaut yang memerlukan review/persetujuan yang relevan, bukan menyalin approval lama.
4. Bila seluruh keputusan wajib lengkap, catat approved. Jika waktu/kondisi efektif belum tercapai, tetap approved/pending-effective.
5. Saat gate/waktu/kondisi sah terpenuhi, tandai baseline/scope effective dan terbitkan rujukan aman. Source unavailable/otoritas berubah/konflik versi menahan tindakan baru yang bergantung.
6. Output ke Join: minimum terms/versi/party/scope yang disetujui/efektif dan daftar gap. Join menerima peran/terms pada basis yang cocok; acceptance Join bukan substitute approval semua pihak.

### 4.3 Readiness dan pelaksanaan
1. **Hindari dependensi melingkar:** baseline minimum dapat efektif sebelum semua peserta Join active; tidak mensyaratkan kolaborasi sudah active untuk menyetujui baseline awal.
2. Koordinator meninjau readiness kolaborasi dari peserta yang diperlukan, owner hasil/penerima/kriteria, scope dan terms utama efektif serta gate Join.
3. Kolaborasi tetap preparation jika minimum/partisipasi yang diwajibkan kurang; semua undangan tidak otomatis peserta wajib. Unit/gate final DEC-019/021.
4. Readiness akses ditampilkan terpisah; Workspace/resource tetap memeriksa grant nyata, status Agreement/Join tidak memberi bypass.
5. Workspace menerima versi paket/tugas/hasil dan rujukan acceptance criteria; Orchestration menerima dependensi/jadwal disetujui. Jika integrasi belum siap, pending/needs-action dan sumber pemilik tetap jelas.

### 4.4 Perubahan, masalah dan penutupan
1. Ajukan diff scope/biaya/waktu/hasil/terms/pihak dari base revision, dengan alasan dan impact pada hasil, owner, dependensi, kapasitas, akses dan keuangan.
2. Tetapkan pihak/keputusan/approval/acceptance yang diperlukan sesuai scope/mandat/policy; rejection/keberatan dicatat dan ditangani, tidak diubah menjadi setuju.
3. Terapkan revisi hanya setelah gate lengkap, waktu efektif/conditions dan hak/versi sumber diperiksa lagi. Bagian tidak terdampak tetap pada basisnya; hasil/tugas/keputusan historis ditautkan ke baseline yang benar.
4. Penambahan/keluar/penggantian Join mengirim impact ke Agreement; koordinator memproses perubahan tanggung jawab dan handoff, bukan auto-batal seluruh kontrak/hasil/biaya.
5. Pause/cancel/masalah mencatat otoritas/scope/alasan/tindak lanjut. Hak yang sudah dicabut tetap menolak aksi meski keputusan/handoff tertunda; tidak mempertahankan akses lama demi kelanjutan kerja.
6. Hasil masuk pemeriksaan/perbaikan/penerimaan melalui Acceptance; status pekerjaan selesai/receipt bukan penerimaan hasil.
7. Penutupan melalui checklist/alasan sah dan sumber status hasil/komitmen; cancelled atau closed dengan kewajiban terbuka dilaporkan sesuai policy. Pembayaran dan hak penggunaan hasil tetap sumber masing-masing, tidak dilunasi/dipindah otomatis.

## 5. Aturan bisnis
B/U sumber tetap dibedakan pada kolom sumber. Ketentuan baseline berikut draf untuk review, bukan keputusan pemilik.

| ID | Ketentuan | Sumber, alasan dan batas |
|---|---|---|
| BR-AGREEMENT-001 | Kesepakatan memuat ID, kolaborasi dan lingkup, pihak yang terlibat, pemilik pekerjaan, pihak koordinator, serta relasi pelanggan akhir bila relevan. Pemilik dan koordinator dapat berupa individu atau organisasi. Individu pemilik dapat merangkap koordinator bila berwenang. Simpan peran secara terpisah walaupun pihaknya sama. Koordinasi tidak memberi kewenangan mewakili pihak lain. | B BP-04/07/09; struktur ID U. Pelanggan akhir yang tidak menjadi peserta tidak diberi akses/otoritas otomatis; DEC-021. |
| BR-AGREEMENT-002 | Penyusun, reviewer, approver ketentuan/biaya dan penerima hasil mempunyai kewenangan tindakan/party/scope tersendiri yang efektif saat keputusan; membership, admin dan grant baca proyek tidak cukup. | B BP-04/08/09/12; mengikuti Identity. Individu menggunakan konteks mandiri dan otoritas efektif pada pihak serta lingkupnya. Wakil organisasi memakai mandat yang berlaku. Ketentuan mandat dan kuorum mengikuti DEC-006/018. |
| BR-AGREEMENT-003 | Lingkup memuat hasil yang diminta, paket, pekerjaan termasuk/tidak termasuk, pihak/kontribusi dan versi baseline. Paket bersama tidak menghapus tanggung jawab tiap pihak dan lingkup yang belum sepakat dicatat gap. | B BP-06 §6.2/09; pemodelan paket/versi U. Unit master versus lampiran/paket DEC-021, tidak memaksakan satu kontrak per tugas. |
| BR-AGREEMENT-004 | Setiap hasil pada lingkup efektif mempunyai satu penanggung jawab utama dan pihak berwenang menerima hasil; pelaksana/konsultan dapat lebih dari satu. Referensi party/peran dan actor yang bertindak harus eksplisit. | B BP-09; tidak mewajibkan semua peran orang berbeda tanpa policy, tetapi konflik/self-approval perlu aturan DEC-006/021. |
| BR-AGREEMENT-005 | Kriteria penerimaan hasil ditetapkan per hasil/versi dengan cara pemeriksaan, bukti, pihak penerima, alur penolakan/perbaikan dan batas respons yang disepakati bila relevan sebelum dipakai sebagai baseline kerja. | B BP-08/09/13; struktur U. Kriteria seleksi kandidat tidak otomatis kriteria hasil, angka batas tidak dibuat; Acceptance pemilik hasil pemeriksaan. |
| BR-AGREEMENT-006 | Jadwal/milestone, dependensi antarhasil/pihak, asumsi/kebutuhan input dan batas respons mempunyai sumber, zona dan pemilik tindak lanjut. Nilai waktu yang belum disepakati tidak diubah menjadi SLA atau tenggat default. | B BP-09/11, BP-06 §6.4; U detail waktu. Perubahan jadwal pihak lain butuh persetujuan yang relevan, bukan pergeseran otomatis. |
| BR-AGREEMENT-007 | Kapasitas/ketersediaan yang mendukung komitmen ditinjau ulang atas party, scope, unit/periode dan pool yang boleh digunakan; klaim available atau hasil seleksi bukan reservasi global/garansi kapasitas. | B BP-06 §6.1/09; U penegasan dari Capability/Join. Konfirmasi sumber/overlap dan batas yang belum diketahui dicatat; DEC-014. |
| BR-AGREEMENT-008 | Baseline mempunyai checklist minimum ketentuan dan rujukan sumber dokumen/versi, party/scope serta policy konflik antar dokumen. Draf boleh parsial, tetapi ketentuan wajib/otoritas/aturan sumber belum jelas menahan pengesahan/efektivitas yang bergantung. | B BP-08/09/12; U gate/sumber. Catatan dalam aplikasi bukan otomatis kontrak sah hukum; metode bukti/hierarki/jenis kesepakatan DEC-021/010. |
| BR-AGREEMENT-009 | Pengajuan review menentukan pihak dan keputusan yang diperlukan pada versi/scope tertentu, alasan serta kebutuhan persetujuan masing-masing sesuai policy. Semua pihak yang memang diwajibkan harus memutus; daftar undangan tidak otomatis menjadi kuorum semua peserta. | B BP-08/09; U cakupan keputusan. Reviewer hanya mengusulkan, koordinator tidak mengisi persetujuan pihak lain; DEC-021/006. |
| BR-AGREEMENT-010 | Persetujuan ketentuan mencatat actor/party, mandat, versi/konten yang ditinjau, scope, waktu dan hasil; diam/notifikasi terkirim bukan persetujuan. Approval ketentuan terpisah dari acceptance Join, penerimaan kualitas hasil dan pembayaran. | B BP-06 §6.2/08/09/12; U evidence per versi. Perubahan isi tidak mewarisi approval lama; tidak memilih metode tanda tangan/validitas legal. |
| BR-AGREEMENT-011 | Disetujui dan efektif adalah dimensi berbeda: baseline hanya berlaku pada scope/waktu/kondisi efektif yang sah dan lengkap. Revisi lama tetap dapat ditelusuri; penggantian baseline tidak menghapus bukti kerja/putusan sebelumnya. | B BP-09/12; U lifecycle. Waktu efektif mendatang tidak sama saat submit, backdate/precedence perlu policy DEC-021/023; tanpa policy tahan aksi terkait. |
| BR-AGREEMENT-012 | Kolaborasi baru dinyatakan siap aktif bila peserta yang diperlukan, penanggung jawab, scope, kriteria hasil dan ketentuan utama telah disetujui/efektif serta gate Join terkait terpenuhi. Readiness akses dan readiness kolaborasi tetap terpisah. | B BP-08/13; U checklist. Agreement efektif boleh mendahului partisipasi Join aktif agar tidak menciptakan dependensi melingkar; kesiapan global menunggu kedua sumber. |
| BR-AGREEMENT-013 | Ketentuan kompensasi proyek menyebut pihak pembayar/penerima, model hasil/waktu/paket/pendapatan, basis jumlah/unit/mata uang/periode, pemicu dan jadwal pembayaran serta proses perubahan/masalah yang disepakati bila relevan. | B BP-09; U kelengkapan. Angka berasal pihak berwenang, kosong bukan nol/gratis; harga penawaran indikatif bukan kesepakatan final. Harga langganan platform milik Commercial. |
| BR-AGREEMENT-014 | Jika memakai pembagian pendapatan, dasar penerimaan yang dibagi, biaya yang dikurangkan, bagian pihak, periode/pemilik pelaporan, sumber dan jadwal pembayaran harus dinyatakan; ketidakjelasan menahan pengesahan ketentuan terkait. | B BP-09. Tidak mengarang persentase, aturan pajak, potongan, laba versus omzet atau legalitas; rumus/unit/ruang lingkup harus dapat direkonsiliasi DEC-022. |
| BR-AGREEMENT-015 | Platform mencatat ketentuan dan sumber status keuangan yang memang ada; menyetujui terms, memulai/menutup proyek, menerima hasil atau receipt handoff tidak otomatis membuat pembayaran lunas. Pembayaran kompleks/escrow/distribusi dana mengikuti fase lanjutan. | B BP-09/13/14/17. P1 pencatatan konseptual/rujukan, bukan transfer dana atau klaim integrasi bank tersedia; DEC-022/004/010. |
| BR-AGREEMENT-016 | Ketentuan penggunaan/kepemilikan hasil dan akses/kerahasiaan data dirujuk pada versi/scope yang disepakati, pihak pemberi izin dan tujuan/pemirsa; tidak menyimpulkan hak milik dari status bayar/active atau izin proyek sebagai izin publikasi. | B BP-07/09/12; U pemetaan hak. Hak pihak ketiga/retensi/ekspor dan perbedaan sumber memerlukan review pemilik; DEC-007/015/022/010, tanpa klaim legal. |
| BR-AGREEMENT-017 | Perubahan scope, biaya, jadwal, kriteria hasil, peran atau ketentuan dibuat sebagai usul diff dari baseline dengan alasan dan kajian dampak pada hasil, dependensi, kapasitas, peserta, akses dan komersial; proposal belum berlaku. | B BP-09; U struktur impact. Gap diberi pemilik, bukan biaya nol atau jadwal tersinkron palsu. |
| BR-AGREEMENT-018 | Perubahan berlaku setelah persetujuan/penerimaan yang diwajibkan dari pihak berwenang dan pihak terdampak pada versi baru; minor/material, kuorum, konflik kepentingan dan pengecualian harus eksplisit, bukan override sepihak. | B BP-08/09/12; U policy. Penolakan/keberatan tetap beralasan dan versi kerja sah lama berlaku sejauh hak efektif; restriction independen tidak diangkat karena usul ditolak. |
| BR-AGREEMENT-019 | Penerapan perubahan memeriksa basis/revisi/waktu/otoritas efektif dan hanya mengganti scope yang disetujui. Hasil/tugas/penerimaan yang sudah terikat baseline lama tidak dinilai ulang secara retroaktif tanpa keputusan sah dan jejak dampak. | B BP-09/12; U versi efektif. Paket tidak terdampak tetap pada basisnya, satu hasil tidak mempunyai dua penanggung jawab utama efektif tanpa scope yang jelas; DEC-023. |
| BR-AGREEMENT-020 | Penambahan/keluar/penggantian peserta dari Join yang mengubah tanggung jawab diterjemahkan ke perubahan kesepakatan dan handoff yang disahkan pihak terkait. Status Join ended/restricted atau peluang closed tidak menghapus kewajiban kontrak, klaim, hasil atau pembayaran historis. | B BP-08/09; kontrak Join U. Pergantian wakil berbeda dari party; hak yang dicabut tetap segera ditolak meski kajian/handoff belum tuntas. |
| BR-AGREEMENT-021 | Pause/pembatalan/masalah kolaborasi dicatat dengan alasan, scope, penanggung jawab, pihak pengambil keputusan, waktu dan tindak lanjut. Ini bukan penetapan hak pembatalan hukum, putusan bersalah atau pemberhentian seluruh kewajiban otomatis. | B BP-08/12; U status/kasus. Policy kelanjutan tugas/dependensi/akses/dana perlu DEC-023/010/020, tidak memaksakan kerja atau arbitrase rekaan. |
| BR-AGREEMENT-022 | Penutupan mengacu status scope/hasil dari sumber penerimaan dan alasan penutupan sah; pembatalan, selesai kerja, hasil diterima, kewajiban terbuka dan pembayaran dilaporkan terpisah. Closed tidak menjadi bukti semua diterima/lunas atau izin menghapus histori. | B BP-08/09/16; U checklist penutupan. Hasil masih diperbaiki/diperiksa tetap terlihat, Acceptance pemilik keputusan hasil; reopen/siklus lanjut DEC-023. |
| BR-AGREEMENT-023 | Hak baca/ekspor/riwayat/notifikasi/turunan kesepakatan mengikuti actor/party/resource/scope/tujuan/retensi efektif; terms antar pihak dan komersial satu paket tidak otomatis terbuka bagi pesaing/pelanggan akhir/semua anggota. | B BP-07/12; U matriks. Snapshot/histori/paket berbayar bukan izin baca abadi; revoke berlaku pada penggunaan baru, data privat bukan sinyal tersembunyi. |
| BR-AGREEMENT-024 | Keputusan penting menyimpan bukti konsisten dengan mutasi: actor/party/scope/objek/versi/mandat/waktu efektif dan rekam/hasil/alasan. ID aksi dan urutan sumber mencegah efek approval/perubahan/handoff ganda; konflik/timeout direkonsiliasi tanpa overwrite. | B BP-12; U concurrency. Callback lama/delivery gagal bukan keputusan baru atau alasan memperpanjang hak lama; audit tidak memuat token/isi privat bebas. |
| BR-AGREEMENT-025 | Operasi P1 boleh membantu draf/checklist, menata review/dampak dan rekonsiliasi sumber dengan penugasan scope, provenance, alasan serta waktu/biaya aktual atau estimasi berlabel. Operasi tidak menandatangani/menyetujui bisnis pihak lain tanpa mandat sah. | B BP-12/14/19; U pencatatan. Tidak mengarang hasil wawancara/tarif/validasi hukum, tidak menghubungi pihak luar dalam sesi dokumentasi. |
| BR-AGREEMENT-026 | Metrik kelengkapan/review/readiness/perubahan/masalah memakai definisi, unit scope/party/kohor/jendela dan cutoff sumber yang jelas. Pending/unknown/ditolak/dibatalkan/akses belum siap/kewajiban terbuka terpisah; agreement approved bukan kolaborasi berhasil. | B BP-16/18/19; U operasional. North Star tetap hasil kolaborasi selesai dikonfirmasi, denominator nol bukan sukses dan data privat hanya dipakai sesuai izin. |

## 6. Lifecycle dan invariant
Nama status rinci adalah U. Status baseline dokumen/ketentuan dipisahkan dari lifecycle kolaborasi, approval pihak, status hasil dan pembayaran.
| Objek / dari | Pemicu/otoritas/gate | Ke / efek |
|---|---|---|
| Baseline belum ada | Penyusun berhak membuat konteks/scope | draft; gap boleh disimpan, belum acuan kerja efektif |
| draft | Pengusul sah menetapkan versi/scope dan reviewer/keputusan wajib | in-review; pihak hanya melihat informasi berizin |
| in-review | Salah satu keputusan wajib reject/clarification | needs-revision atau tetap menunggu; alasan/owner gap, belum approved |
| in-review | Semua keputusan wajib sah atas versi sama dan checklist lengkap | approved; tidak memberi grant/active/hasil diterima |
| approved | Waktu/kondisi efektif mendatang belum terpenuhi | pending-effective; sumber waktu dan kondisi eksplisit |
| approved/pending-effective | Waktu/kondisi efektif serta hak/basis sah terpenuhi | effective pada scope; rujukan ke Join/Workspace, histori approval tetap |
| effective | Usul perubahan baru dibuat | Baseline lama tetap effective sejauh scope/hak sah; change proposed terpisah |
| change proposed | Review/approval/acceptance wajib belum lengkap atau ditolak | pending-review/rejected; tidak mengganti baseline efektif |
| change approved | Gate/waktu/kondisi versi baru lengkap | Revisi baru effective; revisi lama superseded hanya scope terkait, bukan menghapus histori |
| draf/usul belum efektif | Pihak berwenang menarik/membatalkan proses sesuai policy | withdrawn/cancelled proposal; bukan pembatalan kontrak efektif lain |
| baseline effective | Kesalahan sumber/kewenangan atau masalah terdeteksi | Review/case dan flag dampak; tidak rewrite/purge bukti efektif terdahulu |
| kolaborasi preparation | Peserta yang diperlukan/owner/scope/kriteria/terms utama dan gate Join siap | active oleh keputusan/proses yang sah; access-readiness tetap sumber grant |
| kolaborasi active | Hasil diserahkan melalui sumber Workspace/Acceptance | pemeriksaan hasil; pekerjaan selesai belum diterima |
| pemeriksaan hasil | Acceptance meminta perbaikan/hasil belum memenuhi | Siklus perbaikan/pemeriksaan pada sumber hasil, tidak mengubah terms tanpa perubahan sah |
| kolaborasi sesuai scope | Alasan/otoritas/checklist close sah dan sumber hasil/kewajiban ditinjau | closed dengan kategori/reason/gap terpisah; bukan semua hasil approved/lunas |
| kolaborasi bermasalah | Usul pause/cancel/penyelesaian masalah sah | Status/reason/penanggung jawab/tindak lanjut sesuai keputusan, bukan adjudikasi otomatis |

### Approval pihak dan sumber efektif
- Bukti keputusan pihak: requested → approved/rejected; permintaan revisi/clarification metadata terpisah. Ketentuan berubah berarti bukti lama tetap historis, belum berlaku untuk versi baru tanpa review yang diwajibkan.
- Status effective tidak ditetapkan dari urutan pesan tiba. Simpan source_revision/urutan, effective_at, recorded_at, actor/party/scope dan dasar otoritas. Jika kondisi efektif belum terbukti, tetap pending/needs-action.
- Kebijakan perubahan retroaktif/backdate, pencabutan approval, ketentuan yang tetap berlaku setelah superseded/close, serta reopen/siklus baru DEC-021/023 belum dipilih. Jangan mengubah fakta kapan orang menyetujui atau menampilkan versi usang seolah masih mutakhir.
- Jika satu paket tetap v1 dan paket lain v2, keterkaitan syarat bersama/owner/dependensi/kapasitas harus ditinjau dan ditampilkan. Penggantian baseline parsial bukan memecah/menggandakan tanggung jawab tanpa dasar.
- Approval sah sebelum mandate berakhir tetap historis; aksi baru selalu perlu hak efektif. Perubahan sumber tidak membuktikan semua tindakan lama tidak sah, tetapi harus memicu review basis terkait dan menahan aksi baru yang tak dapat dibuktikan.

## 7. Ketentuan komersial dan data — batas pencatatan P1
### 7.1 Model kompensasi
| Model yang dinyatakan blueprint | Detail yang perlu disepakati pihak | Yang tidak diasumsikan |
|---|---|---|
| Berdasar hasil | Hasil/paket/versi, pihak bayar/terima, basis nilai/mata uang, pemicu/jadwal pembayaran dan kasus perbaikan/perubahan | Hasil selesai/diterima tidak otomatis transfer dana atau semua biaya lunas |
| Berdasar waktu | Jenis/unit waktu/periode, bukti waktu yang diterima, pihak mengonfirmasi, rate/basis jika disepakati, batas/ketentuan perubahan | Waktu yang tak dicatat bukan nol, tidak mengarang rate/lembur/pajak |
| Paket layanan | Scope/include-exclude, hasil/kriteria/jadwal dan ketentuan biaya/pemicu/perubahan | Offering/katalog/quotation indikatif bukan terms final |
| Pembagian pendapatan | Dasar yang dibagi (didefinisikan pihak), sumber/jenis pendapatan, biaya dikurangkan, bagian pihak, periode/pemilik pelaporan, koreksi dan jadwal pembayaran | Tidak mengarang persen, gross/net/potongan atau skema legal/pajak, tidak otomatis menghitung/menyalurkan dana kompleks |

Angka hanya ditambahkan bila benar diberikan/disepakati pihak sah, lengkap unit/mata uang/periode/scope/sumber. Bila pemilik memang menyatakan tanpa kompensasi dalam scope tertentu, pencatatan itu perlu bukti/otoritas dan policy yang cocok; nilai kosong tidak disimpulkan gratis. Ketentuan invoice/pajak/refund/retensi/jaminan/pembayaran lintas mata uang belum dipilih, bukan default P1.
P1 memuat rujukan terms dan status bersumber yang memang tersedia; penyedia pembayaran, escrow, split payment, penagihan platform dan fee keberhasilan bukan fitur yang ditentukan selesai di sini. Event pengenaan biaya platform harus didefinisikan Commercial terpisah, tidak diturunkan dari label Agreement.

### 7.2 Penggunaan/kepemilikan hasil dan izin informasi
Daftar ketentuan per scope memuat pihak/sumber/versi, hasil yang dibahas, penggunaan yang diizinkan, rujukan pembatasan/kerahasiaan, kebutuhan izin pihak ketiga dan pemirsa. Jika dokumen eksternal bertentangan atau authority pemberi izin belum jelas, tampilkan blocker review; tidak menyimpulkan kepemilikan, lisensi atau pengalihan dari paid/active/receipt.
Hak baca proyek/hasil dan izin publikasi ringkasan/nama klien/berkas/graph terpisah. Terms bukan akses universal; perubahan pemirsa/tujuan memerlukan dasar sah per resource. Revoke membatasi pembacaan/pemakaian baru dan ekspor/delivery turunan; histori minimal/retensi/redaksi mengikuti DEC-007/015, bukan janji menghapus salinan pihak luar.

### Satu termin setelah hasil diterima

Pada usulan opsi A, pemberi dan penyedia menyepakati satu harga tetap serta satu termin setelah seluruh hasil wajib diterima. Sumber Acceptance membuktikan pemicu kewajiban. Sumber eksternal dan pemeriksa yang berwenang membuktikan dana yang benar-benar masuk. A dapat menyatakan sudah membayar sementara B belum dapat memastikan dana dari sumbernya. Proses manual meminta rujukan yang diizinkan, mencatat bagian yang cocok beserta alasannya, lalu menunjukkan sisa jika hanya sebagian terkonfirmasi.

Jika bukti dipakai ulang, hak pemeriksa berubah, atau putusan penerimaan dikoreksi, catat persoalan dan penanggung jawab. Pertahankan putusan, kewajiban dan bukti sesuai sumber masing-masing. Untuk menilai beban operasi, catat jumlah bukti yang perlu diperiksa ulang, alasan ketidakcocokan, serta waktu bantuan dengan label aktual, perkiraan atau belum diketahui. Akses, dasar konfirmasi, retensi dan koreksi menunggu keputusan pemilik. [Spesifikasi pencatatan](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal)

## 8. Alternatif, kegagalan dan operasi manual
| Keadaan | Respons yang diusulkan / pemilik | Batas |
|---|---|---|
| Minimum/hierarki sumber/otoritas belum dipilih | Penyusun simpan draft/gap; produk/pemilik bisnis menetapkan parameter | Jangan auto-approved/ambil attachment paling baru tanpa policy |
| Pihak belum merespons atau menolak | Daftar status per keputusan, alasan dan owner klarifikasi/revisi | Diam/delivery sent bukan persetujuan |
| Wakil berganti atau mandate dicabut | Identity menolak aksi baru; kaji delegasi/owner keputusan baru | Histori sah tidak ditulis ulang atas nama wakil baru; grant tidak diwariskan |
| Source terms/evaluasi/Agreement lain berbeda versi | Tahan gate terkait, perlihatkan diff/asal yang berizin dan minta rekonsiliasi | Snapshot bukan cara melewati izin atau konflik sumber |
| Kapasitas/jadwal belum pasti | Tandai asumsi/input/sumber/owner konfirmasi; tinjau pool/dependensi | Available bukan komitmen global, unit tak sebanding tak dikonversi diam-diam |
| Perubahan biaya/jadwal/pihak ditolak | Usul rejected/needs-revision; baseline lama acuan sejauh sah | Tidak memaksa pihak menerima, restriction independen tetap berlaku |
| Exit/pengganti/handoff belum siap | Join/Agreement mereview scope/tanggung jawab/gap dan persetujuan relevan | Hak efektif dicabut tidak dipertahankan demi handoff; bukan pembatalan kewajiban otomatis |
| Kualitas hasil atau biaya diperselisihkan | Kasus dengan sumber/reason/pemilik/alur eskalasi yang disepakati | Bukan auto-rating buruk, putusan hukum atau auto-pay/refund |
| Close diminta saat hasil diperbaiki/pembayaran terbuka | Perlihatkan dimensi dan tindak lanjut/reason sesuai policy | Closed bukan label diterima/lunas universal, tidak menaikkan North Star palsu |
| Konflik revisi/timeout/ack ganda | Rekonsiliasi ID aksi/sumber/hak/versi sebelum retry; satu efek sah | Tidak menimpa revisi baru atau menggandakan approval/perubahan |
| Integrasi/delivery gagal | UI proses menyatakan pending/failed/needs-action; pemilik sumber jelas | Pesan gagal tidak membatalkan keputusan sah; retry pesan tidak mengulang mutasi |

### Manual versus otomatis
Operasi P1 boleh membantu menata draf/daftar pihak, rujukan sumber, checklist minimum, jadwal review, daftar impact/gap dan rekonsiliasi. Setiap bantuan punya kasus/scope/assignee/sumber/alasan/waktu aktual atau estimasi berlabel serta hasil. Hak dukungan tidak membuka terms seluruh proyek, menandatangani pihak lain, mengisi acceptance atau memvalidasi legalitas/temuan pasar fiktif.
Sistem dapat memeriksa keberadaan/format/referensi/versi/hak/policy yang telah ditetapkan dan menampilkan daftar gap. Sistem tidak menentukan sendiri minimum segmen, angka biaya/jadwal, isi kontrak, sufficiency legal atau persetujuan pihak. Review substansi/negosiasi dimiliki pihak berwenang; otomasi lanjutan hanya setelah proses/izin/policy stabil sesuai BP-17.
Audit perubahan/keputusan minimal memuat logical_action_id, source/object/revision, actor/party/scope, otorisasi/izin, waktu efektif/rekam, result/reason dan rujukan keputusan. Mutasi penting dan bukti keputusan konsisten; jika hasil simpan unknown, rekonsiliasi sebelum retry. Log/notifikasi tidak menyalin credential/token/isi dokumen privat bebas. Kanal/retensi ID/batas ukuran/target teknis DEC-008/009 belum dipilih.
Notifikasi hanya rujukan/ringkasan minimum kepada pemirsa sah saat delivery. Penerima/tujuan/hak diperiksa lagi; approval/acceptance bukan status pengiriman. Upaya delivery boleh pending/sent/failed tersendiri, tidak menggandakan keputusan domain.

## 9. Visibilitas dan kontrak lintas modul
| Informasi | Siapa dapat melihat/bertindak | Batas |
|---|---|---|
| Konteks/paket/draf | Penyusun/reviewer/pihak terkait sesuai scope | Organisasi koordinator/admin tidak otomatis melihat seluruh dokumen pesaing/klien |
| Terms yang perlu diputus | Wakil sah pihak keputusan atas versi/scope relevan | Satu party tidak otomatis melihat terms komersial paket lain yang tidak perlu dibagikan |
| Kriteria hasil/owner/jadwal | Peserta/evaluator/pemberi penerimaan sesuai kebutuhan kerja dan izin | Hak membaca bukan hak mengubah/menyetujui/menerima hasil |
| Dokumen sumber/komersial/hak hasil | Pemilik/reviewer/party yang berhak per resource/tujuan | Pelanggan akhir yang bukan peserta tidak mendapat grant dari label nama saja |
| Approval/change/audit/history | Sesuai mandat/resource/retensi, dengan ringkasan aman bila diperlukan | Bukti historis tetap beratribusi, snapshot tidak memberi hak baca abadi |
| Ekspor/turunan/laporan | Hanya data yang menjadi hak pemohon/tujuan dan recipient saat serah | Akses parsial diberi coverage; privat bukan ranking/graph tersembunyi |

| Modul pemilik | Input/output dari Agreement | Gate/kegagalan |
|---|---|---|
| Identity | Actor/party/mandat keputusan/edit/biaya/penerimaan, revision/effective_at | Revoke segera menolak aksi baru terkait, source unavailable menahan gate; admin bukan mandat |
| Opportunity/Capability | Scope/kebutuhan/penawaran/bukti/kapasitas/harga indikatif dan versi/izin | Hanya sumber berizin; hasil seleksi/available bukan kontrak/reservasi/harga final |
| Join | Terms/minimum/versi/scope/approval efektif dan gap; rujukan participant/acceptance/exit/replace | Approval Agreement/Join acceptance bukti berbeda; baseline dapat efektif dulu, readiness kolaborasi menunggu gate kedua sumber |
| Workspace (planned) | Baseline efektif per paket/hasil/owner/criteria/jadwal, assignment/basis perubahan | Tugas harus terikat scope/versi; pending integrasi tidak diklaim baseline diterapkan, grant sumber sendiri |
| Acceptance (planned) | Criteria/owner/pemberi penerimaan/version; status hasil/rework/keputusan sah | Receipt/approved terms/pekerjaan selesai bukan hasil diterima, Join exit tidak menutup pemeriksaan hasil |
| Orchestration (planned) | Dependensi/kejadian perubahan/jadwal/tanggung jawab yang disetujui | Tidak auto-shift jadwal pihak lain; dampak/gap dan owner tindak lanjut jelas |
| Commercial/keuangan (planned) | Ketentuan kompensasi/rujukan status/sumber; biaya platform dimensi terpisah | Tidak auto-transfer/split funds/escrow; harga/fee platform dan aturan pembayaran belum ditetapkan |
| Trust (planned) | Sumber hasil/ruang lingkup/konfirmasi yang memang boleh digunakan | Terms approved bukan bukti kinerja/verified, publikasi pengalaman perlu izin |
| Operations/Insights (planned) | Kasus, sumber durasi/biaya sah, readiness/changes/status hasil/kohor | Definisi/jendela/coverage jelas, approved/closed bukan keberhasilan tanpa sumber hasil |
| Access-data/integrations/quality (planned) | ID aksi/event, source/object_revision/scope, waktu efektif/rekam, otoritas/tujuan/recipient/ack | Konseptual; tidak memilih broker/API/vendor/SLA. Duplikat/usang/conflict/unknown direkonsiliasi, event lambat tak memperpanjang hak lama |

### Konsistensi baseline dan pelaksanaan
Jika keputusan perubahan sudah efektif tetapi proyeksi Workspace/Join tertunda, tampilkan scope/source revision efektif dan readiness penerapan terpisah. Aksi yang membutuhkan basis baru tidak boleh disahkan memakai proyeksi lama tanpa rekonsiliasi. Jangan mengklaim seluruh transaksi antar modul atomik atau otomatis berhasil; tindakan yang belum siap menjadi needs-action dan pemiliknya diketahui. Grant/resource tetap memeriksa hak efektif independen, sehingga revoke tidak menunggu proyeksi lain.
Keputusan sah yang telah terjadi tetap historis. Migrasi referensi tugas/hasil yang masih berjalan ke baseline baru harus sesuai keputusan dampak; hasil yang sudah diperiksa pada versi lama tidak dihukum atau diluluskan diam-diam oleh perubahan kriteria baru.

## 10. Metrik, risiko dan contoh
Seluruh definisi adalah U, bukan target atau bukti penggunaan. Setiap ukuran menyebut unit (kolaborasi/baseline/paket/party/case), definisi version, kohor, jendela/zona, source cutoff/coverage dan exclusions.
| Ukuran usulan | Definisi/sumber | Keterbatasan |
|---|---|---|
| Kelengkapan baseline | Scope yang memenuhi checklist minimum disahkan / scope kohor review yang relevan, dari draft/checklist | Policy belum dipilih → readiness unknown, bukan100% atau nol |
| Waktu review | Dari pengajuan versi/scope sah sampai keputusan wajib lengkap; daftar pending/umur per pihak | Revisi/withdrawal/reject ditampilkan, jangan reset jam diam-diam atau menghitung retry sebagai approval baru |
| Approved ke effective | Scope approved yang memenuhi waktu/kondisi efektif / scope approved matang menurut jendela disahkan | Pending-effective, source unavailable dan kondisi belum lengkap terpisah |
| Kesiapan kolaborasi | Kolaborasi dengan gate baseline+Join+owner/criteria lengkap / kohor yang dinilai | Active peserta/akses ready saja belum kolaborasi active; angka bukan North Star |
| Beban perubahan | Jumlah usul/perubahan efektif/rejected/pending per baseline/kohor, alasan dan waktu review/impact | Satu scope/revisi/ID aksi tak dihitung berkali-kali; paket parsial dan kondisi bersama jelas |
| Masalah dan close | Case pause/cancel/keberatan dan closed menurut reason/status hasil/kewajiban terbuka | No auto-success/lunas; laporan hasil bersumber Acceptance, pembayaran sumber keuangan |
| Beban operasi | Waktu aktual atau estimasi berlabel per kasus, biaya hanya dengan dasar sah | Unknown bukan nol; tidak mengarang tarif/SLA/penghematan |

Pembilang/penyebut/coverage harus terlihat, denominator nol berarti rasio tidak terdefinisi. Unknown/pending/cancelled/hasil belum diterima/pembayaran terbuka tidak disembunyikan. North Star tetap BP-16: kolaborasi selesai dan hasil dikonfirmasi oleh pemberi persetujuan; draf/approved/effective/closed/receipt bukan penggantinya.
| Risiko/asumsi | Bukti yang perlu dikumpulkan | Respons/keputusan |
|---|---|---|
| Pihak/scope/otoritas tidak jelas | Contoh struktur pihak dan keputusan yang benar diperlukan | DEC-006/021, party/actor/grant terpisah |
| Minimum terms terlalu berat/ringan | Kebutuhan nyata segmen dan gap sebelum bekerja | DEC-019/021, checklist berjenjang per scope, bukan kontrak universal rekaan |
| Kriteria hasil berubah setelah kerja | Baseline/versi kriteria dan putusan dampak | BR005/017–019; review sebelum effective, jangan retroaktif diam-diam |
| Kompensasi dianggap angka nol atau auto-payout | Sumber ketentuan/definisi perhitungan/pemicu | DEC-022/004/010, terms bukan transfer dana atau harga platform |
| Kepemilikan/publikasi hasil disimpulkan dari pembayaran | Sumber terms/izin pihak dan scope/resource | DEC-007/015/022; tidak mengklaim legalitas |
| Keluar/pengganti menghapus tanggung jawab | Jejak scope/hasil/terms/handoff dan kewajiban tersisa | DEC-020/023 dan Join, status terpisah |
| Konsistensi lintas modul terlambat | Source revision/otoritas/waktu efektif dan gap penerapan | BR024, dependency-unavailable/needs-action tanpa hak lama palsu |
| Banyak approved tetapi pekerjaan tak berjalan | Kohor readiness/outcome sumber dan waktu bantuan | BR026, validasi nilai tetap perlu pelanggan/pilot nyata |

Ilustrasi A dari BP-11: A koordinator, B teknologi, C implementasi dan D profesional keamanan. Setiap hasil teknologi/implementasi/pengujian menyebut satu penanggung jawab utama, otoritas menerima, criteria dan dependensi. Terms B berubah sebelum teknologi siap; A mengusulkan perubahan jadwal/biaya berdampak pada C/D, bukan auto-shift semua tenggat. D menerima peran Join tidak berarti A menerima hasil keamanan. Receipt C atas dokumen B bukan pembayaran B. Kompensasi masing-masing dan sumber izin hasil dicatat jika disepakati; tidak ada angka/klien nyata/validasi pasar yang dihasilkan ilustrasi.

## 11. Skenario peninjauan bisnis
SC adalah Given/When/Then peninjauan, bukan AC fitur atau hasil uji aplikasi. ID stabil untuk turunan sesi10.
| ID | Given | When | Then / batas | BR terkait |
|---|---|---|---|---|
| SC-AGREEMENT-001 | A mengoordinasikan pekerjaan B/C/D tetapi editor hanya admin tanpa mandat kontrak | editor menyusun konteks lalu mencoba approve semua pihak | Draf berhak boleh disusun, keputusan pihak lain ditolak; organisasi koordinator/pelanggan akhir/party/peran dan scope tercatat terpisah | BR-AGREEMENT-001, BR-AGREEMENT-002, BR-AGREEMENT-003 |
| SC-AGREEMENT-002 | Satu hasil punya dua nama penanggung jawab utama atau belum ada pemberi penerimaan/kriteria hasil | baseline hendak dinyatakan siap kerja | Gate terkait ditahan sampai satu penanggung jawab dan otoritas/kriteria hasil jelas, bukan menganggap kriteria seleksi cukup | BR-AGREEMENT-004, BR-AGREEMENT-005, BR-AGREEMENT-012 |
| SC-AGREEMENT-003 | Jadwal implementasi C bergantung teknologi B, kapasitas masih deklarasi dan basis unit berbeda | para pihak meninjau komitmen jadwal | Sumber/unit/periode/pool serta kebutuhan input dikonfirmasi atau gap terlihat; tidak reserve global/menggeser tenggat/SLA otomatis | BR-AGREEMENT-006, BR-AGREEMENT-007 |
| SC-AGREEMENT-004 | Draf memakai lampiran berbeda versi dan policy minimum/hierarki sumber belum disahkan | pengajuan review atau pengesahan diminta | Draf menyimpan gap dan owner keputusan; aksi bergantung ditahan, bukan mengambil teks terbaru diam-diam sebagai terms sah | BR-AGREEMENT-008, BR-AGREEMENT-009 |
| SC-AGREEMENT-005 | B berhak approve terms v1, A mengirim notifikasi dan calon lain diam | review dipantau atau koordinator mencentang untuk pihak diam | Hanya bukti actor/party berwenang atas v1 dihitung, notifikasi/diam bukan approval atau acceptance Join/hasil | BR-AGREEMENT-002, BR-AGREEMENT-009, BR-AGREEMENT-010 |
| SC-AGREEMENT-006 | Semua approval baseline lengkap tetapi waktu/kondisi efektif belum terpenuhi | waktu sistem diperiksa lalu kondisi efektif lengkap | Approved/pending-effective tidak menjadi effective lebih awal; basis efektif tertaut dan belum membuat seluruh peserta/proyek active | BR-AGREEMENT-011, BR-AGREEMENT-012 |
| SC-AGREEMENT-007 | Baseline minimum efektif tetapi D belum menyepakati peran atau peserta wajib B belum siap | readiness kolaborasi diperiksa | Tetap preparation/gap; Agreement boleh efektif sebelum Join active, kolaborasi menunggu gate kedua sumber tanpa siklus syarat melingkar | BR-AGREEMENT-012, BR-AGREEMENT-004, BR-AGREEMENT-008 |
| SC-AGREEMENT-008 | Harga indikatif B kosong atau memakai mata uang/basis berbeda dari terms yang akan disepakati | kompensasi proyek ditinjau lalu terms diapprove | Tidak diisi nol atau dianggap harga final; pembayar/penerima/model/basis/pemicu/jadwal harus jelas, approval tidak memindahkan dana | BR-AGREEMENT-013, BR-AGREEMENT-015 |
| SC-AGREEMENT-009 | Para pihak mengusulkan revenue share tanpa dasar omzet/laba/biaya yang dikurangkan atau periode pelaporan | ketentuan terkait akan disahkan | Tahan pengesahan yang bergantung dan minta definisi/sumber/proporsi/pelaporan/jadwal, tidak mengarang persentase/pajak atau auto-payout | BR-AGREEMENT-014, BR-AGREEMENT-013, BR-AGREEMENT-015 |
| SC-AGREEMENT-010 | Bukti hasil memuat data klien privat dan pihak pernah punya grant proyek | terms penggunaan hasil atau ekspor/portofolio diminta | Izin per versi/tujuan/pemirsa/sumber diperiksa; status paid/active/grant bukan bukti kepemilikan atau izin publikasi seluruh data | BR-AGREEMENT-016, BR-AGREEMENT-023 |
| SC-AGREEMENT-011 | A mengusulkan perubahan scope/biaya/jadwal v2 dari baseline v1 | usul disimpan lalu pihak terdampak belum menyetujui | v2 masih proposal, diff/dampak/gap/pemilik terlihat; v1 tetap acuan sejauh hak sah, tanpa acceptance lama diwariskan | BR-AGREEMENT-017, BR-AGREEMENT-018, BR-AGREEMENT-010 |
| SC-AGREEMENT-012 | Paket teknologi berubah sementara hasil implementasi sudah diperiksa pada v1 dan paket keamanan tak terdampak | v2 disetujui dan diterapkan pada scope tertentu | Versi/scope/waktu efektif jelas; hasil historis tidak dinilai retroaktif diam-diam dan paket lain tetap basisnya | BR-AGREEMENT-019, BR-AGREEMENT-003, BR-AGREEMENT-005 |
| SC-AGREEMENT-013 | B keluar atau C menggantikan B menurut Join | scope/tanggung jawab/ketentuan kesepakatan ditinjau | Perubahan efektif perlu persetujuan pihak relevan dan handoff; ended/receipt Join tidak menghapus kewajiban historis/grant diturunkan ke pihak baru | BR-AGREEMENT-020, BR-AGREEMENT-018, BR-AGREEMENT-004 |
| SC-AGREEMENT-014 | Ada masalah hasil atau permintaan pause/cancel dan hak actor dicabut darurat | koordinator mengusulkan keputusan dan menindaklanjuti | Alasan/scope/otoritas/waktu/tugas terbuka tercatat, hak dicabut tetap ditolak tanpa menunggu handoff; tidak menyatakan pihak bersalah/kontrak batal/lunas otomatis | BR-AGREEMENT-021, BR-AGREEMENT-020, BR-AGREEMENT-023 |
| SC-AGREEMENT-015 | Pekerjaan ditandai selesai tetapi hasil menunggu perbaikan atau pembayaran belum selesai | kolaborasi hendak ditutup | Status hasil/penutupan/pembayaran/kewajiban terbuka dibedakan dan checklist/reason sah dipakai; tidak mengubah semua menjadi diterima/lunas | BR-AGREEMENT-022, BR-AGREEMENT-015, BR-AGREEMENT-005 |
| SC-AGREEMENT-016 | Dua approver/change reviewer memakai basis v1 dan keputusan baru v2 telah efektif, callback lama tiba | commit/retry atau callback diproses | Konflik sumber/revisi/otoritas direkonsiliasi, satu efek sah/ID aksi dan audit konsisten; versi lama tidak overwrite v2 atau menggandakan approval | BR-AGREEMENT-024, BR-AGREEMENT-011, BR-AGREEMENT-019 |
| SC-AGREEMENT-017 | Mandat/izin reader dicabut sebelum approve/ekspor atau source otorisasi tak tersedia | actor memakai tab lama/snapshot dan notifikasi pending dikirim | Tahan/tolak aksi bergantung sesuai sumber efektif serta recipient terkini, tanpa membocorkan data atau mempertahankan akses lama karena cache/delivery | BR-AGREEMENT-002, BR-AGREEMENT-023, BR-AGREEMENT-024 |
| SC-AGREEMENT-018 | Operasi ditugasi bantu checklist tetapi bukan wakil kontrak A/B | membantu review dan diminta mengisi persetujuan pihak | Sumber/gap/waktu aktual/estimasi dicatat, approval atas nama pihak tanpa mandat ditolak; bantuan bukan wawancara/legal review fiktif | BR-AGREEMENT-025, BR-AGREEMENT-010, BR-AGREEMENT-002 |
| SC-AGREEMENT-019 | Kohor punya draf/approved belum efektif/Join pending/closed-cancelled serta sumber privat tak berizin | laporan readiness/konversi/perubahan dihitung | Definisi/unit/jendela/coverage/gap/pembilang/penyebut jelas, unknown bukan nol, approved/closed bukan kolaborasi berhasil dan denominator nol tak dinyatakan sukses | BR-AGREEMENT-026, BR-AGREEMENT-022, BR-AGREEMENT-023 |
| SC-AGREEMENT-020 | Terms dan receipt handoff disetujui tetapi kualitas hasil belum diterima dan dana belum dibayar | sumber hasil/pembayaran diperbarui atau terms penggunaan ditinjau | Hanya pemilik sumber sah mengubah masing-masing dimensi; approval/receipt tidak menerima hasil, melunasi atau memindahkan hak hasil otomatis | BR-AGREEMENT-005, BR-AGREEMENT-010, BR-AGREEMENT-015, BR-AGREEMENT-016 |

## 12. Alokasi fitur aktual dan fase
Pembaruan sesi10, 10 November 2026: seluruh10 fitur kini substantif pada [SPEC-AGREEMENT](../02-features/05-agreement.md), dengan66 AC Given/When/Then positif/negatif; seluruh AC belum dieksekusi. Tabel alokasi ini mempertahankan sumber aturan bisnis sesi9. P1 pencatatan/approval/perubahan dasar adalah usulan; pembayaran kompleks/AI/skor universal/integrasi lanjutan mengikuti BP-13/17.

| ID fitur tersedia | Cakupan | BR sumber | BP sumber / fase |
|---|---|---|---|
| FEAT-AGREEMENT-001 | Konteks kolaborasi, pihak dan otoritas | BR-AGREEMENT-001, BR-AGREEMENT-002, BR-AGREEMENT-003 | BP-04/06 §6.2/07/09/12; P1 dasar usulan |
| FEAT-AGREEMENT-002 | Paket, hasil, penanggung jawab dan kriteria penerimaan | BR-AGREEMENT-003, BR-AGREEMENT-004, BR-AGREEMENT-005, BR-AGREEMENT-007 | BP-06 §6.2/08/09/11/13; P1 dasar usulan |
| FEAT-AGREEMENT-003 | Jadwal, input, dependensi dan dasar kapasitas | BR-AGREEMENT-006, BR-AGREEMENT-007 | BP-06 §6.4/09/11/13; P1 dasar usulan |
| FEAT-AGREEMENT-004 | Baseline, review, persetujuan, efektivitas dan readiness | BR-AGREEMENT-008, BR-AGREEMENT-009, BR-AGREEMENT-010, BR-AGREEMENT-011, BR-AGREEMENT-012 | BP-06 §6.2/08/09/12/13; P1 dasar usulan |
| FEAT-AGREEMENT-005 | Ketentuan kompensasi dan revenue share, batas pembayaran | BR-AGREEMENT-013, BR-AGREEMENT-014, BR-AGREEMENT-015 | BP-09/13/14/17; P1 dasar usulan |
| FEAT-AGREEMENT-006 | Penggunaan/kepemilikan hasil dan izin data | BR-AGREEMENT-016, BR-AGREEMENT-023 | BP-07/09/10/12; P1 dasar usulan |
| FEAT-AGREEMENT-007 | Usul perubahan, dampak, persetujuan dan versi efektif | BR-AGREEMENT-017, BR-AGREEMENT-018, BR-AGREEMENT-019, BR-AGREEMENT-024 | BP-08/09/11/12; P1 dasar usulan |
| FEAT-AGREEMENT-008 | Perubahan peserta, pause/pembatalan dan penanganan masalah | BR-AGREEMENT-018, BR-AGREEMENT-020, BR-AGREEMENT-021 | BP-08/09/12; P1 dasar usulan |
| FEAT-AGREEMENT-009 | Penutupan, kewajiban terbuka dan serah terima | BR-AGREEMENT-015, BR-AGREEMENT-019, BR-AGREEMENT-020, BR-AGREEMENT-022 | BP-08/09/12/16; P1 dasar usulan |
| FEAT-AGREEMENT-010 | Histori/ekspor, audit, operasi dan metrik kesiapan | BR-AGREEMENT-023, BR-AGREEMENT-024, BR-AGREEMENT-025, BR-AGREEMENT-026 | BP-12/14/16/18/19/20; P1 dasar usulan |

## 13. Keputusan pemilik, batas kesiapan dan titik lanjut
- DEC-021 (terkait DEC-006/019): unit baseline/master/paket, minimum terms/gate/readiness, required parties/otoritas/kuorum, bukti persetujuan dan hierarki dokumen/versi belum disahkan.
- DEC-022 (terkait DEC-004/007/010/015): ketentuan kompensasi/revenue share dan hak penggunaan/kepemilikan hasil/data, pembayar/penerima/sumber, batas P1 pencatatan versus pembayaran kompleks belum dipilih. Tidak ada tarif/pajak/persen/validitas hukum yang dibuat.
- DEC-023 (terkait DEC-018/020): material/minor/affected parties, efektivitas/retroaktif/scope parsial, pause/cancel/close/reopen, kondisi kewajiban tetap dan mekanisme masalah/keberatan belum disahkan.
- Rekomendasi, alternatif, pemilik fungsi dan dampak ada di [decisions](../00-governance/decisions.md); diam bukan approval. Kebijakan produksi dan integrasi modul planned tetap blocker finalisasi terkait, bukan alasan mengarang default.
Draf ini memuat tujuan/aktor/kewenangan/input-output/proses/lifecycle26 BR/20 SC, pengecualian, operasi/manual/metrik/risiko/kontrak dan alokasi10 fitur. Cukup substantif untuk review bisnis; belum approved/validasi pasar/hasil implementasi. Pembaruan sesi10: [traceability](../00-governance/traceability.md) kini menghubungkan seluruh26 aturan ke fitur/AC nyata dan20 SC ke AC pada spesifikasi; tidak mengubah isi BR.
Sesi10 SPEC-AGREEMENT selesai sebagai draf10 fitur/66 AC pada 10 November 2026; belum approved/diuji. Berikut sesi11 BUS-WORKSPACE. Pendalaman Agreement sesi35 dan rekonsiliasi43–45 tetap diperlukan setelah Workspace/Acceptance/Commercial/access-data tersedia.

## Pendalaman35 —17 November2026
[Review Agreement](../00-governance/reviews/35-agreement.md) memetakan66 AC source/10 area per-fitur/12 fixture/5 gap keputusan.26 BR/66 AC baseline tetap,review-design/not-run.
Penjelas U:approval tuple baseline/content-version/scope/party/actorauthority,pihak wajib/quorum/effect clock berbeda Join active/grant-ready. Material/partial change memerlukan diff/affected reviews,tidak mewarisi v1 consent ataurewrite criteria/putusan historis paket lain.
Money terms/revenue-share/receipt/closed bukan settlement/transfer/split/paid;quality accepted bukan ownership/publication permission. Exit participant/case resolved/pause/cancel tidak menghapus kewajiban ataugive legalverdict. Source hierarchy/conflict usage terms perlu keputusan pihak sah,not implicit rights-clear.
Source-effective/applied/delivery dancurrent authority berbeda;source/audit uncertain direkonsiliasi action ID dahulu,stale version tidak overwrite. Scope-filtered/history/export memerlukan purpose/current rights/retention termasuk saat serah.
DEC021/022/023/006/007/010/029/032 terkait tetap OPEN,tanpa kuorum/SLA/harga/tax/FX/legalmethod/retention rekaan. Review35 draf selesai setelah simpan/verify,berikutnya36 Workspace;43–45tetap perlu.
