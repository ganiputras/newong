# BUS-ACCEPTANCE — Pemeriksaan, perbaikan dan penerimaan hasil

## Contoh alur bisnis

A menemukan panduan yang diwajibkan belum ada di kiriman pertama B. B kemudian mengirim versi kedua.

**Langkah kerja.** Pemeriksa mencatat temuan dan putusan perbaikan pada versi pertama. B menautkan kiriman kedua ke temuan itu. Pemberi putusan memeriksa bukti dan kewenangannya untuk unit terkait.

**Hasil yang diperiksa.** Tunjukkan versi mana yang diterima dan alasan putusannya. Pertahankan temuan awal serta posisi tagihan pada sumber masing-masing.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/07-acceptance.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-ACCEPTANCE |
| Status | review-ready sebagai draf bisnis sesi13; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | 12 November 2026 |
| Sumber arah | [Blueprint](../Business_Orchestration_Network.md), terutama BP-06 §6.3/6.4, BP-08/09/11/12/13/16; BP-02/04/07/10/14/17/18/19/20 terkait |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main dibaca | ae77c2c9d3c3a32fce392f63e3abe9689dcbe02d |
| Fondasi | [BUS-AGREEMENT](05-agreement.md), [SPEC-AGREEMENT](../02-features/05-agreement.md) fitur002/004/007–010; [BUS-WORKSPACE](06-workspace.md), [SPEC-WORKSPACE](../02-features/06-workspace.md) fitur003/004/005/008/010; [Join](../02-features/04-join.md) §5 |
| Revisi sumber | Agreement bisnis df4f50e6d172c0d9688b6b03540b07115dcd3dae / fitur d7526474d63c769a1946191bc4bac20bd2fd9a90; Workspace bisnis1a91a1e03744aa6713c38798a88337212ab2def2 / fitur c20a4ea7fff9a1b9652fa3a489cedb83d085f44a |
| Cakupan substantif |28 BR/24 SC bisnis tetap;10 fitur/66 AC nyata tersedia pada sesi14, seluruh AC belum dieksekusi |
| Fase | P1 pemeriksaan/perbaikan/penerimaan sederhana, bukti dasar dan kendali akses; conditional/waiver/otomasi/integrasi lebih jauh memerlukan policy dan fase, AI/skor universal/pembayaran kompleks lanjutan BP-13/17 |
| Fitur aktual / dependensi planned | [SPEC-ACCEPTANCE](../02-features/07-acceptance.md) tersedia sesi14; Orchestration/Trust/Commercial/Operations/Insights dan6 lintas/delivery masih planned |
| Keputusan OPEN | DEC-006/007/008/009/010/015/020–026 terkait; DEC-027/028/029 pada [decisions](../00-governance/decisions.md) |

## 1. Tujuan, nilai dan batas
Memastikan pekerjaan yang dinyatakan selesai dapat **diperiksa terhadap hasil/kriteria yang disepakati, diperbaiki bila perlu, dan diputus oleh pihak yang benar pada versi bukti yang jelas**. Penyedia memahami kekurangan yang harus ditindaklanjuti; pemberi penerimaan mengetahui dasar putusan; koordinator melihat hasil mana masih terbuka sebelum penutupan.

**B** = ketentuan/arah blueprint; **U** = usulan detail turunan; **A** = ilustrasi. Unit case/cycle, nama status, formulir penilaian, struktur kuorum/gate/manifest, alur koreksi/keberatan dan formula metrik di sini U. Bukan perubahan arah blueprint atau keputusan pemilik. Tidak ada wawancara, uji pelanggan, harga, angka SLA/TTL, hak hukum pembatalan/deemed acceptance, metode tanda tangan, vendor/integrasi atau validitas legal yang diklaim. Diam bukan approval kebijakan.

### Batas kepemilikan proses
- Agreement memiliki komitmen, scope/criteria/primary/penerima, ketentuan komersial/hak hasil serta perubahan dan keputusan close bisnis menurut policy.
- Workspace memiliki pelaksanaan, done-work, output/dokumen, manifest submission dan handoff input. Intake Acceptance memberi ack sumber proses dan rujukan pemeriksaan; bukan mengganti versi manifest di Workspace.
- Acceptance memiliki pemeriksaan/temuan, putusan mutu per unit/versi, rework dan koreksi putusan. Ia menyiapkan ringkasan kesiapan/hasil terbuka untuk penutupan, bukan menutup kontrak/dana dengan satu status accepted.
- Join/Identity memiliki peserta/wakil/mandat/grant, Orchestration memiliki koordinasi dependensi; Trust/Capability penggunaan pengalaman/konfirmasi/ulasan; Commercial/keuangan sumber settlement dan fee platform; Insights pengukuran kohor/keberhasilan agregat.
- **Done-work ≠ submission ack ≠ receipt input ≠ rekomendasi reviewer ≠ accepted mutu ≠ closed kolaborasi ≠ arsip ≠ paid ≠ izin publikasi/ownership.** P1 boleh sederhana tetapi dimensi ini tidak disatukan.

Pembeli layanan platform tetap organisasi koordinator BP-14; penerima mutu dapat pihak lain sesuai mandat. Membayar layanan/pemeriksaan tidak membeli putusan mutu/skor. Peserta undangan tidak otomatis pelanggan berbayar. Scope diterima dapat mempunyai pemicu komersial berdasarkan terms, tetapi Acceptance tidak mengeksekusi pembayaran.

## 2. Aktor, kewenangan dan pemilik proses
| Aktor/fungsi | Tanggung jawab/nilai | Batas kewenangan |
|---|---|---|
| Primary hasil/pihak penyedia | Menjaga akuntabilitas, menyiapkan serahan dan perbaikan | Satu primary sesuai Agreement; tidak otomatis memberi putusan atas hasil sendiri |
| Pengusul/submitter | Mengajukan versi hasil atas mandat scope/party | Actor berbeda party; hak submit berbeda accept dan grant baca |
| Koordinator/pemilik kolaborasi | Memantau kelengkapan review, gap/owner/tenggat, mengusulkan close/perubahan | Tidak mewakili seluruh approver pihak atau mengubah criteria/terms sepihak |
| Reviewer/pemeriksa | Menguji/menilai kriteria sesuai penugasan dan metode, memberi temuan/rekomendasi | Reviewer bukan otomatis decision-maker; akses per resource/scope |
| Pemberi penerimaan | Memutus mutu unit/versi dalam mandat dan required decision set | Mandat biaya/pemilihan vendor tidak otomatis menerima semua hasil |
| Pemilik informasi/izin | Memastikan bukti/preview/ekspor/tujuan/pemirsa sah, retensi/redaksi bersumber | Review grant bukan izin publikasi/graph, hak pihak ketiga tetap perlu sumber |
| Pemberi/penerima input berikut | Menilai kesiapan penggunaan input versi tertentu dan dampak koreksi | Receipt input bukan mutu final pelanggan atau transfer hak/dana |
| Wakil pengganti/pihak baru | Melanjutkan review/pekerjaan sesuai gate baru yang sah | Wakil baru berbeda party baru; tidak mewarisi mandat/grant/atribusi |
| Reviewer kasus keberatan | Mengkaji koreksi/keberatan dan dampak sesuai penugasan | Tidak mengaku pengadilan/arbiter; permohonan belum membatalkan putusan |
| Operasi platform | Bantuan intake/checklist/rekonsiliasi/kasus, catat beban layanan | Berkasus, tanpa menerima/menolak/menandatangani pihak lain tanpa mandat |
| Pemilik close/Insights/Trust | Menutup bisnis/mengukur hasil/menggunakan pengalaman sesuai fungsi | Masing-masing mengambil rujukan berizin; bukan semua bukti bebas atau satu state sukses universal |

Pemilik proses mutu adalah pihak pemberi penerimaan atas unit hasil yang disepakati bersama primary/pihak penyedia; koordinator menjaga kelancaran, platform menjaga alur/jejak. Individu/kuorum/konflik kepentingan dan siapa boleh memutus koreksi tetap DEC-006/027/028. Fungsi dapat dirangkap jika policy membolehkan, bukan diasumsikan semua orang harus berbeda atau self-approval selalu sah.

## 3. Istilah, input, output, pemicu dan prasyarat
| Objek/input | Informasi minimum konseptual | Output/invariant |
|---|---|---|
| Unit penerimaan | Kolaborasi/paket/outcome/tahap/primary/scope/include-exclude | Scope jelas, bukan task/subtask baru sebagai pelanggan/outcome ganda |
| Basis kerja | Baseline/criteria/method/evidence requirement/acceptor authority revision, hierarchy/policy | Versi yang berlaku bagi hasil, bukan attachment current/criteria seleksi |
| Serahan/manifest | Submission/result_version/document revisions/bukti/source actor-party/target | Rujukan versi tetap, intake/ack terpisah dari putusan |
| Case/cycle review | ID, target unit/versi, rencana reviewer/decisions, jadwal/gap/owner | Siklus yang dapat diulang tertaut tanpa menghapus riwayat |
| Temuan | Criterion ref, assessment, evidence, reason/limitation, reviewer/time | Meets/fails/unknown/not-applicable bersumber/policy |
| Putusan | Decision ID, actor/party/mandat, scope/version/criteria/required set, result/reason/time | Putusan mutu beratribusi, bukan dukungan/komentar atau status delivery |
| Perbaikan/resubmit | Kriteria yang belum sesuai, scope perubahan, primary/followup owner, syarat resubmit/versi baru | Jejak perubahan/cycle tertaut, tidak mewarisi pass diam-diam |
| Klarifikasi/blocked | Info/izin/input kurang, sebab/source, owner/pihak penjawab, clock impact | Unknown/blocked eksplisit; waktu pause hanya bila disepakati |
| Koreksi/keberatan | Putusan asal/case/sumber/alasan/pemohon/otoritas/reviewer/dampak | Requested terpisah dari koreksi efektif, tanpa menghapus bukti lama |
| Close summary | Scope/hasil/putusannya, remaining obligations/rework/cancelled/dana/handoff/owner/cutoff | Kesiapan penutupan dan alasan, bukan accepted/paid universal |
| Rujukan hasil/Trust/metrik | Source keputusan/version, izin tujuan/pemirsa, definition/cohort/window/coverage | Pengalaman/North Star hanya sesuai sumber dan syarat sah |

Pemicu: serahan siap, ack intake, review ditugaskan, bukti/klarifikasi tersedia, temuan/perbaikan/putusan, pengajuan ulang, waktu respons tercapai, request withdrawal/correction, perubahan baseline/peserta, atau permintaan ringkasan close.
Prasyarat putusan: unit/basis/versi/primary/penerima/rencana keputusan wajib jelas, bukti yang diperlukan dapat dinilai sesuai izin/metode, mandat dan hak efektif serta sumber policy yang dibutuhkan tersedia. Draf/kasus boleh menyimpan gap; aksi yang bergantung gate belum jelas ditahan, bukan mengarang default.
Akhir modul: putusan/cycle/tindak lanjut tercatat dengan sumber dan status terbuka, atau ringkasan hasil ke close/Workspace/Insights/Trust sesuai izin. Bukan otomatis seluruh kolaborasi sukses, dana selesai atau bukti boleh dipublikasikan.

## 4. Proses normal dan handoff
### 4.1 Intake serahan dan basis pemeriksaan
1. Workspace/pengusul sah mengirim rujukan submission/outcome/result_version/manifest. Periksa source revision, hak/mandat submit, unit/primary/criteria/penerima dan minimum.
2. Rekonsiliasi ID aksi/submission bila sudah tercatat. Intake sah mengeluarkan ack/reference case; gap administratif/source/izin menahan intake/review yang bergantung, tanpa mengklaim kualitas lulus/gagal.
3. Patok referensi baseline b1/criteria c1/result v1/document d1 untuk cycle. Jika current berubah ke d2, serahan tetap d1. Jika d1 tidak berizin/tersedia, catat gap/restricted, jangan ganti dengan d2.
4. Bentuk rencana review: pemeriksa/criteria scope/keputusan wajib/otoritas/kuorum/policy konflik, jadwal/batas respons disepakati dan owner gap. Kandidat penerima tidak diberi grant seluruh proyek karena ditugaskan.
5. Policy minimum/hierarki/otoritas/kuorum yang diperlukan belum dipilih → needs-decision, bukan review-ready palsu.

### 4.2 Pemeriksaan, temuan dan keputusan
1. Reviewer sah membuka hanya resource/version yang diizinkan, mengikuti metode disepakati dan mencatat temuan/limitation per kriteria.
2. Bedakan meets/fails/unknown; not-applicable hanya berdasar policy/ketentuan sah. Bukti hilang atau izin belum ada menimbulkan clarification/blocked, bukan quality reject otomatis.
3. Temuan/rekomendasi disampaikan kepada pemberi putusan; tidak menjadi approval hanya karena reviewer mengisi checklist.
4. Pemberi putusan memeriksa criteria/temuan/basis/version serta mandat/hak efektif saat commit. Semua keputusan wajib yang benar dibutuhkan harus lengkap pada scope/basis yang cocok.
5. Putusan accepted hanya pada unit/version dan syarat yang disepakati; usulan P1 tidak menganggap conditional acceptance/waiver implicit. Jika perlu mengubah scope/criteria/komitmen, ajukan Agreement terlebih dahulu.
6. Putusan rework/rejection/clarification menyebut reason/bukti/scope/owner/lanjutan sesuai policy. Terbitkan rujukan aman ke Workspace/primary/pihak terkait, status delivery terpisah.

### 4.3 Perbaikan dan pengajuan ulang
1. Primary/owner menerima daftar gap/ketidaksesuaian dan syarat resubmit. Workspace menangani task perbaikan, bukan mengedit status putusan lama.
2. Koreksi output menghasilkan v2/d2 dan manifest/cycle baru tertaut dengan diff dan rujukan temuan/c1/b1 atau basis baru yang memang disahkan.
3. Tentukan kriteria yang perlu diperiksa ulang dan reuse temuan yang secara eksplisit masih berlaku; accepted/pass v1 tidak diwariskan bebas.
4. Jalankan review/putusan ulang yang sah, mempertahankan alasan/waktu/actor versi sebelumnya. Retry/delivery bukan cycle/rework baru.
5. Perubahan scope/biaya/jadwal/criteria selama perbaikan kembali ke Agreement/pihak berwenang, tanpa biaya nol atau tenggat bergeser default.

### 4.4 Klarifikasi, waktu, withdrawal dan kasus
1. Permintaan klarifikasi/blocked mencatat kebutuhan/sumber/alasan/owner; umur/jadwal tetap bersumber, pause/reset hanya ketentuan disepakati.
2. Reminder/escalation hanya sesuai policy/kewenangan/recipient sah; t melewati batas T tidak membuat hasil auto-accepted atau putusan bersalah.
3. Withdrawal/cancel-review sebagai request dinilai scope/revisi/otoritas dan dampaknya, termasuk bila bersaing keputusan. Tidak menghapus bukti/putusan sudah terjadi.
4. Keberatan/koreksi putusan membuat kasus tertaut. Status requested/pending berbeda koreksi sah; penangguhan efek atau perubahan putusan memerlukan dasar/otoritas policy, bukan permohonan saja.
5. Kesalahan aplikasi ditangani support berkasus, sengketa mutu/terms oleh pihak sesuai jalur eskalasi yang disepakati; tanpa arbitrase otomatis.

### 4.5 Perubahan sumber, input, penutupan dan pengalaman
1. Perubahan baseline b2/c2 ditinjau dampaknya terhadap cycle/hasil/dokumen lama. Applied revision penerimaan terpisah dari source effective; tahan aksi yang butuh basis baru jika proyeksi belum benar.
2. Exit/revoke/ganti reviewer/party memicu review plan/otoritas/handoff. Revoke langsung menolak tindakan baru meski pengganti belum siap; putusan sah sebelum revoke tetap historis.
3. Keputusan/koreksi status hasil dikirim ke Workspace/Orchestration dengan result/submission/decision/source version, scope dan reason aman. Receipt input tetap dimensi lain, successor mengecek kondisi/izin sendiri.
4. Ringkas scope/hasil diterima dan yang masih pending/rework/rejected/cancelled/kewajiban/dana/handoff beserta owner untuk proses close Agreement. Close review-cycle bukan close bisnis atau arsip Workspace.
5. Insights memakai sumber eligibility BP-16 tanpa menggandakan versi/tahap; Trust/Capability hanya menerima rujukan pengalaman/konfirmasi yang boleh dipakai. Putusan accepted bukan izin publikasi atau score otomatis.

## 5. Aturan bisnis
Kolom sumber membedakan B dan U; rincian turunan belum disahkan pemilik.
| ID | Ketentuan | Sumber/alasan/batas |
|---|---|---|
| BR-ACCEPTANCE-001 | **Identitas hasil dan unit pemeriksaan.** Setiap kasus penerimaan mengacu kolaborasi/paket/outcome, primary party, result_version, submission/manifest dan baseline/criteria revision yang tepat. Unit hasil/paket/tahap yang dapat diterima harus eksplisit; task/subtask internal bukan hasil pelanggan baru. | B BP-06 §6.3/07/09/16; U unit/case ID. DEC-027/028 menetapkan granularitas/minimum, tanpa menyamakan satu task dengan satu kontrak. |
| BR-ACCEPTANCE-002 | **Kewenangan pemeriksaan dan putusan.** Pengusul, pemeriksa dan pemberi putusan mempunyai identitas aktor dan pihak, dasar otoritas untuk tindakan dan lingkup, serta izin sumber daya yang efektif. Pemberi individu bertindak dalam konteks dirinya jika peran penerimaan untuk unit tersebut telah ditetapkan dalam kesepakatan. Wakil organisasi memerlukan mandat efektif. Membership/admin/koordinator/payer/Join active/grant baca tidak otomatis boleh menerima hasil atau memutus atas nama seluruh pihak. | B BP-04/08/09/12. U pengecekan saat aksi sesuai Identity; profesional mewakili diri, kuorum/self-approval/delegasi DEC-006/027. |
| BR-ACCEPTANCE-003 | **Basis kriteria dan minimum.** Pemeriksaan memakai scope/include-exclude, criteria/metode/bukti dan pihak penerima pada baseline kerja yang disepakati dan berlaku untuk hasil tersebut. Minimum/basis/hierarki sumber yang belum jelas menahan putusan bergantung; kriteria seleksi kandidat bukan kriteria mutu hasil. | B BP-08/09/13; U gate/checklist. DEC-021/024/027, jangan memilih attachment paling baru sebagai basis secara diam-diam. |
| BR-ACCEPTANCE-004 | **Penerimaan pengajuan berbeda dari mutu.** Intake memeriksa identitas/sumber/versi/target serta minimum submission. Ack menyatakan pengajuan tercatat/diterima proses, bukan bahwa hasil memenuhi mutu. Intake kurang lengkap, akses terhalang atau source unavailable dicatat gap/clarification, bukan otomatis keputusan mutu buruk. | B BP-06 §6.3/08/13; U admission/ack dari kontrak Workspace004. DEC-024/027, ack/delivery/diam bukan accepted. |
| BR-ACCEPTANCE-005 | **Manifest dan versi tetap.** Rujukan output/dokumen/bukti yang diajukan dipatok pada result/manifest revision; revisi baru menjadi versi/siklus tertaut. Mengganti current, nama file atau tanggal tidak menimpa bukti/putusan historis; hak baca/retensi versi tetap mengikuti sumber sah. | B BP-12; U versioning dari Workspace011/014. DEC-007/025/027; jika d1 tak boleh dibaca tampil restricted/gap, bukan diam-diam memakai d2. |
| BR-ACCEPTANCE-006 | **Penugasan reviewer dan konflik.** Rencana review menyebut pemeriksa, pihak pemberi putusan, scope/kriteria yang ditugaskan serta policy kuorum/konflik kepentingan. Reviewer dapat memberi temuan/rekomendasi tetapi tidak otomatis memutus; pergantian pemeriksa memerlukan otoritas baru, tidak mengalihkan histori. | B BP-09/12/19; U review plan. DEC-006/027 memilih self-review/independensi/kuorum; ketiadaan policy wajib menahan tindakan terkait, bukan mewajibkan semua fungsi orang berbeda tanpa keputusan. |
| BR-ACCEPTANCE-007 | **Bukti dan keterbatasan pemeriksaan.** Pemeriksa menggunakan bukti berizin pada versi/tujuan yang sesuai, mencatat asal/metode/tanggal/cakupan dan keterbatasan. Bukti hilang/tidak dapat diakses/di luar scope tidak dianggap lulus atau kegagalan mutu tanpa pemeriksaan; gate pemeriksaan berkas yang diwajibkan harus terpenuhi. | B BP-02/07/09/12/13; U per-criterion evidence. DEC-007/025/027; tidak mengklaim berkas aman atau verifikasi legal tanpa sumber. |
| BR-ACCEPTANCE-008 | **Temuan per kriteria.** Temuan membedakan memenuhi, tidak memenuhi, belum dapat dinilai dan tidak berlaku hanya bila applicability/pengecualian sah ditetapkan. Tiap temuan menunjuk kriteria/versi, bukti/alasan dan pemeriksa; unknown tidak dihitung pass/fail, dan skor rata-rata tidak menutup kriteria wajib yang belum terpenuhi. | B BP-09/13; U status penilaian. DEC-027/028 memilih aturan applicability/agregasi/waiver, tanpa formula skor universal. |
| BR-ACCEPTANCE-009 | **Putusan formal dan agregasi.** Putusan mencatat aktor, pihak, konteks, dasar otoritas, lingkup, unit hasil, versi kiriman, baseline, kriteria, temuan, keputusan, alasan dan waktu. Bukti otoritas mencatat konteks mandiri dan penetapan peran penerimaan untuk individu, atau rujukan mandat efektif untuk wakil organisasi. Semua keputusan wajib sesuai rencana/kuorum harus lengkap pada basis yang sama; rekomendasi, komentar, notifikasi atau satu approval parsial tidak mewakili semua pihak. | B BP-06 §6.3/08/09/12; U decision record. DEC-027/028; perubahan konten tidak mewarisi putusan, source/otoritas tak terbukti menahan putusan baru. |
| BR-ACCEPTANCE-010 | **Penerimaan hasil.** Hasil diterima hanya melalui putusan pihak berwenang pada unit/versi dan syarat penerimaan yang disepakati. Gate kriteria wajib/keputusan/otoritas harus terpenuhi; tindakan yang memerlukan waiver atau penerimaan bersyarat tidak diizinkan secara default sebelum dasar/policy/approval terkait jelas. | B BP-08/09/13; U gate accepted. DEC-028 membedakan accepted unit eksplisit versus conditional/waiver; tanpa auto-accept dari done, receipt, timeout, pembayaran atau skor. |
| BR-ACCEPTANCE-011 | **Perbaikan versus penolakan.** Permintaan perbaikan menyebut kriteria/gap, bukti/alasan, scope yang perlu diubah, primary/followup owner serta syarat pengajuan ulang yang disepakati. Penolakan hasil dan klarifikasi administratif dibedakan dari rework; keputusan tidak membatalkan kontrak, menghukum profil atau mengembalikan dana otomatis. | B BP-08/09/12/13; U jenis keputusan/reason. DEC-028 menetapkan terminalitas/peluang resubmit/exception; jangan mengarang hak pembatalan atau batas jumlah revisi. |
| BR-ACCEPTANCE-012 | **Pengajuan ulang dan siklus terkait.** Perbaikan/pembaruan hasil membentuk versi dan cycle yang menautkan temuan/serahan sebelumnya serta bukti perubahan, tanpa memindahkan accepted lama ke versi baru. Bagian yang diuji ulang atau tetap memakai temuan lama harus eksplisit sesuai basis/izin/policy, bukan inheritance lulus diam-diam. | B BP-06 §6.3/08/12; U cycle/diff. DEC-027/028; pekerjaan rework dirujuk Workspace, biaya/scope/jadwal berubah melalui Agreement. |
| BR-ACCEPTANCE-013 | **Klarifikasi dan pemeriksaan tertahan.** Permintaan klarifikasi atau pemeriksaan tertahan mencatat informasi yang kurang, sebab, owner, pihak yang perlu menjawab dan dampak waktu/akses. Keadaan tidak dapat dinilai tidak disembunyikan sebagai lulus/tolak final; clock/pause/penjadwalan mengikuti ketentuan yang benar disepakati. | B BP-09/12; U clarification/blocked. DEC-027/028, tanpa SLA/default pause atau reset jam diam-diam. |
| BR-ACCEPTANCE-014 | **Penerimaan parsial dan tahap.** Penerimaan sebagian hanya pada unit/subscope/milestone yang definisinya dan pemberi putusannya sah; sisa kriteria/hasil/kewajiban tetap terbuka. Penerimaan paket B atau satu tahap tidak otomatis menerima C/D, menutup proyek, melunasi dana atau menghitung kolaborasi penuh berhasil. | B BP-08/09/11/16; U partial scope/rollup. DEC-021/028/029, jangan membagi outcome saat putusan hanya untuk menyembunyikan kegagalan. |
| BR-ACCEPTANCE-015 | **Batas respons dan keterlambatan.** Jadwal review/batas respons mempunyai sumber, zona, scope, aktor dan syarat hitung yang disepakati. Reminder/escalation boleh mengikuti policy sah; lewat batas/diam/pesan terkirim/read receipt bukan persetujuan otomatis dalam usulan P1 ini, tanpa menetapkan angka SLA atau hak hukum deemed acceptance. | B BP-09/12, BP-06 §6.4; U no-silent-default. DEC-028/009 menentukan kalender/clock/pause/exception dan aturan final, tidak dianggap approved. |
| BR-ACCEPTANCE-016 | **Penarikan/pembatalan proses.** Penarikan serahan atau pembatalan review menyebut otoritas, scope/result/cycle, alasan/waktu dan dampak pemeriksaan/pekerjaan/terms. Requested bukan effective, dan penarikan tak boleh menghapus putusan/bukti yang sudah terjadi atau membatalkan komitmen bisnis sepihak. | B BP-08/09/12; U withdrawal/cancel-review. DEC-023/028 memilih sebelum/sesudah putusan, race/notice dan otoritas; close/paid/ownership tidak ikut berubah otomatis. |
| BR-ACCEPTANCE-017 | **Perubahan baseline/kriteria.** Perubahan scope/criteria/biaya/jadwal tetap milik Agreement; penerapan ke cycle terbuka atau hasil yang sudah diputus membutuhkan keputusan dampak, scope/versi/waktu sah. Kriteria baru tidak menilai ulang hasil lama diam-diam, projection stale tidak membenarkan putusan atas basis yang tidak dapat dibuktikan. | B BP-09/12; U change impact mengikuti Agreement019/Workspace020. DEC-023/027/028; hak darurat tetap terpisah dari migrasi basis pemeriksaan. |
| BR-ACCEPTANCE-018 | **Pergantian pihak, wakil dan akses.** Exit/restriction/replacement Join atau mandat reviewer berakhir memicu kajian owner/penerima/review plan/handoff/hak. Revoke efektif langsung menolak aksi baru terkait tanpa menunggu pengganti/handoff; pihak baru perlu gate/mandat/grant sendiri, putusan sah sebelumnya tetap beratribusi historis. | B BP-04/08/09/12; U impact contract. DEC-020/027; ended tidak menghapus hasil/rework/kewajiban atau otomatis membatalkan putusan lama. |
| BR-ACCEPTANCE-019 | **Koreksi putusan dan keberatan.** Koreksi kesalahan fakta/prosedur atau keberatan atas putusan dibuat sebagai kasus tertaut dengan alasan/bukti, actor pemohon, reviewer/otoritas putusan dan dampak yang jelas. Putusan historis tidak dihapus/diubah diam-diam; permohonan belum berarti putusan dibatalkan atau accepted ditarik. | B BP-12 dan prinsip bukti BP-02; U proses keberatan hasil bisnis, berbeda banding Trust. DEC-028/010 memilih kewenangan, suspensi efek, koreksi/reopen dan jalur pihak, tanpa arbitrase/legal judgment otomatis. |
| BR-ACCEPTANCE-020 | **Serah input dan efek ke pekerjaan berikut.** Receipt kesiapan input milik handoff Workspace/Orchestration berbeda dari putusan mutu hasil. Acceptance mengirim rujukan status/version/scope yang boleh digunakan; status accepted pada satu hasil tidak otomatis membuat semua successor ready atau memperluas izin menggunakan/publikasi data. | B BP-06 §6.4/11/13; U dampak berizin. DEC-026/029 menetapkan kondisi penggunaan dan tindak lanjut; perubahan/koreksi putusan menampilkan gap pihak terdampak, bukan auto-shift jadwal. |
| BR-ACCEPTANCE-021 | **Pembayaran, kepemilikan dan kewajiban terpisah.** Penerimaan mutu, penolakan/rework, close atau receipt tidak memindahkan dana, mengubah settlement/lunas/refund atau kepemilikan/publikasi hasil otomatis. Pemicu komersial boleh dirujuk sesuai terms, tetapi sumber/status pembayaran dan ketentuan hak tetap milik modul/pihak berwenang. | B BP-09/12/13/14/17; U pemisahan efek. DEC-022/029/010; pembayaran kompleks/escrow/split funds lanjutan, tanpa harga/tarif/pajak/kurs rekaan. |
| BR-ACCEPTANCE-022 | **Kelengkapan penerimaan dan penutupan bisnis.** Acceptance menyediakan ringkasan hasil/scope diterima, masih diperiksa/rework/rejected/cancelled, serta kewajiban/followup kepada proses penutupan kolaborasi. Close-review-cycle, close scope/kolaborasi bisnis Agreement dan arsip Workspace terpisah; keputusan close oleh otoritas policy tidak mengubah hasil terbuka menjadi accepted. | B BP-08/09/16; U ownership handoff penutupan mengikuti Agreement022/Workspace023. DEC-023/029 mengatur alasan/checklist/close dengan kewajiban terbuka/reopen, bukan menunggu settlement universal buatan. |
| BR-ACCEPTANCE-023 | **Kelayakan keberhasilan kolaborasi.** Sumber penerimaan mendukung satu hitungan kolaborasi lintas pihak berhasil hanya saat scope yang disepakati selesai dan hasil dikonfirmasi pemberi persetujuan, sesuai BP-16. Sedikitnya dua organisasi atau satu organisasi+profesional independen, proyek batal/hasil masih diperiksa terpisah; tahap/versi/resubmit bukan proyek berhasil baru. | B BP-16. U eligibility/correction references dikoordinasi Insights. DEC-029 menentukan scope snapshot/cutoff/koreksi count tanpa rewrite histori; accepted satu paket/close-cancelled tidak cukup. |
| BR-ACCEPTANCE-024 | **Konfirmasi pengalaman dan penggunaan ulang.** Hasil/konfirmasi yang sah dapat menjadi sumber pengalaman dengan konteks/version/party/izin; penerimaan mutu tidak otomatis memberi review publik, label verified universal, skor atau hak membagikan dokumen klien. Trust/Capability mengelola atribusi, konfirmasi/ulasan/koreksi dan publikasi sesuai tujuannya. | B BP-07/10/11/12/18; U rujukan handoff. DEC-005/007/015/029; pembayaran pemeriksaan tidak membeli mutu/skor, AI/skor universal bukan P1. |
| BR-ACCEPTANCE-025 | **Visibilitas, histori dan ekspor.** Hak baca/preview/search/thread/ekspor/notifikasi/turunan pemeriksaan mengikuti actor/party/resource/scope/tujuan/retensi efektif sampai delivery/serah. Grant review satu hasil tidak membuka bukti/komersial pesaing atau semua proyek; snapshot/putusan historis bukan izin abadi. | B BP-07/12; U matriks per resource. DEC-007/025/027; data privat tidak menjadi sinyal score/graph tersembunyi, metadata juga difilter. |
| BR-ACCEPTANCE-026 | **Audit, versi dan keputusan bersaing.** Pengajuan/review/putusan/koreksi penting menyimpan bukti konsisten dengan mutasi: actor/party/object/scope/result/submission/criteria/base/source_revision, mandat/izin, waktu efektif/rekam, hasil/alasan dan logical action ID. Duplicate/stale/unknown/concurrent diputus berdasar sumber/versi, bukan arrival order; audit wajib gagal bukan sukses palsu. | B BP-12; U reconciliation. DEC-008/009/027/028; retry satu aksi satu efek, isi berbeda konflik, tidak mengklaim transaksi semua modul atomik atau retensi ID angka. |
| BR-ACCEPTANCE-027 | **Operasi manual dan batas dukungan.** Operasi dapat membantu intake/checklist/review plan, menata bukti/gap, rekonsiliasi dan tindak lanjut kasus sesuai penugasan/hak. Catat sumber/alasan/hasil serta waktu aktual/estimasi berlabel/unknown, biaya hanya bila bersumber. Support tidak menerima/menolak hasil atau mengisi persetujuan pihak tanpa mandat sah. | B BP-12/14/19; U case record. DEC-010/027/029; masalah aplikasi berbeda sengketa mutu/terms, tanpa wawancara/validasi pelanggan/legalitas atau kontak pihak luar rekaan. |
| BR-ACCEPTANCE-028 | **Metrik mutu, siklus dan keterbatasan.** Laporan review/rework/acceptance/penutupan/beban bantuan menggunakan definisi versi, unit hasil/cycle/kolaborasi, kohor, jendela/zona, source cutoff/coverage dan pending/unknown/rejected/cancelled yang jelas. Denominator nol bukan sukses, retry/versi/tahap tidak menggandakan hasil/kolaborasi; metrik bukan penilaian kinerja pihak tanpa konteks perubahan/hambatan. | B BP-10/16/18/19/20; U formula operasional. DEC-029/026, tidak mengarang target atau menganggap data privat/parsial seluruh jaringan. |

## 6. Lifecycle per objek dan invariant
Nama status di bawah U. Putusan mutu per unit/versi tidak disamakan status cycle/komitmen/pembayaran.
| Objek / dari | Pemicu / aktor / gate | Tujuan / efek dan batas |
|---|---|---|
| Serahan belum tercatat | Pengusul sumber sah, minimum/version/hak sesuai | Intake acknowledged dan case ref; bukan quality accepted |
| Serahan kurang lengkap | Source/minimum/izin belum cukup | Intake gap/clarification dengan owner; jangan quality-fail otomatis |
| Cycle pending | Otoritas/plan/basis/bukti siap | In-review; hak resource tetap dicek saat baca |
| In-review | Reviewer sah mencatat criterion findings | Findings meets/fails/unknown/not-applicable bersumber, bukan putusan final |
| In-review | Bukti/input/izin kurang | Clarification/blocked; owner/jadwal impact, clock tak reset otomatis |
| Temuan tersedia | Pemberi putusan/required set/basis/otoritas lengkap | Decision recorded pada scope/version: accepted, rework-required atau rejected sesuai policy |
| Decision sebagian pihak | Keputusan lain wajib belum ada | Pending decision set, bukan accepted semua pihak |
| Unit B diterima | Unit/scope parsial memang disepakati | B accepted, C/D/sisa tetap statusnya; bukan proyek sukses baru |
| Rework-required | Primary/owner memperbaiki dan pengusul sah submit v2 | Cycle/manifest baru tertaut; v1/temuan/putusan tetap historis |
| Rejected | Resubmit/continuation sesuai policy pihak | Siklus baru/gap/terminalitas eksplisit, bukan cancel kontrak otomatis |
| Review terbuka | Withdrawal/cancel-review diminta | Requested; belum effective |
| Withdrawal/cancel-review requested | Otoritas/policy/versi/race/dampak sah | Withdrawn/cancelled-cycle dengan reason/followup; bukti/putusan sebelumnya tidak dihapus |
| Decision recorded | Keberatan/koreksi diminta | Case pending, decision asal tetap beratribusi; efek tak berubah hanya karena request |
| Correction case pending | Putusan koreksi sah dan impact ditetapkan | Correction/superseding decision tertaut sesuai scope; bukan rewrite histori |
| Baseline b1 | b2 efektif di Agreement | Impact-review/application-pending → applied scope sah; jangan retroaktif c2 pada v1 diam-diam |
| Reviewer/pihak berhak | Revoke/exit effective pada T | Aksi baru terkait ditolak saat t≥T meski handoff/proyeksi tertunda |
| Hasil accepted | Input diteruskan ke C | Source status/ref tersedia, receipt/kondisi penggunaan/grant C tetap mandiri |
| Cycle punya putusan/lanjutan | Otoritas menutup cycle menurut policy | Cycle administratively closed; bukan close kolaborasi/paid |
| Kolaborasi akan close | Summary completeness dan keputusan close sah di Agreement | Reason/hasil/kewajiban/dana terpisah; cancelled/partial bukan accepted penuh |
| Eligibility sukses | BP-16 scope selesai/hasil dikonfirmasi/komposisi lintas pihak terpenuhi | Kandidat hitungan unik kolaborasi ke Insights, bukan setiap accepted/tahap/versi |

Reviewer mengganti party/mandat tidak mengubah nama/actor putusan lama. Waktu efektif/sumber/recorded berbeda dari pesan tiba; snapshot tidak memberi akses selamanya. Putusan baru perlu basis/hak saat aksi, sedangkan review dugaan ketidaksahan putusan lama lewat koreksi/keberatan, bukan otomatis menghapus semua masa lalu.

## 7. Pengecualian dan operasi
| Kondisi | Tindakan/owner | Larangan/lanjutan |
|---|---|---|
| Minimum/criteria/hierarki sumber tak jelas | Owner scope/policy rekonsiliasi Agreement dan intake | Tidak pakai criteria seleksi/current attachment sebagai pengganti |
| Reviewer tak berhak bukti atau file gate pending | Pemilik resource/izin dan koordinator cari jalur sah | Unknown/blocked, tanpa membuka snapshot atau mengklaim file aman |
| Self-review/kuorum belum dipilih | Pemilik bisnis/pihak tetapkan review plan/mandat | Jangan otomatis self-approve atau mengharuskan role fiktif |
| Temuan wajib fail/unknown tapi usul conditional/waiver | Pihak berwenang review dasar/policy/perubahan Agreement | Jangan menutupi dengan skor rata-rata atau label diterima umum |
| Pending pihak/delivery gagal/diam | Koordinator/owner followup sesuai policy | Bukan deemed acceptance atau bukti pihak salah |
| Biaya/scope/jadwal rework berubah | Usul Agreement diff/impact/approval | Jangan biaya nol/gratis/SLA baru atau mengubah kontrak lewat temuan |
| Revoke/exit saat review | Sumber hak langsung menolak, owner kaji pengganti/handoff | Tidak mempertahankan hak demi review, tidak mewariskan grant |
| Perubahan b2/c2 ketika v1 diperiksa | Decision impact/version/application reconcilation | Jangan retroaktif/luluskan/gagalkan histori diam-diam |
| Concurrent decide/withdraw/correct | Periksa base/source revision/authority/logical action, rekonsiliasi | Tanpa last-arrival-wins/putusan ganda atau sukses palsu saat audit wajib gagal |
| Case keberatan/koreksi belum diputus | Track reason/pemilik/efek yang disepakati | Request bukan revoke accepted, refund, rating buruk atau arbitrase |
| Hasil diterima tapi dana/ownership belum jelas | Sumber komersial/hak masing-masing | Tidak auto-pay/publish, unknown dana bukan nol/lunas |
| Close-cancelled/rework/kewajiban terbuka | Summary/kategori/owner dan decision close policy | Closed/arsip bukan sukses BP-16 atau bukti semua accepted |

### Manual versus sistem
Sistem dapat memeriksa referensi/format/versi/policy/hak yang disahkan, mengumpulkan ack/temuan/decision, menampilkan gap dan meneruskan rujukan aman. Pihak reviewer/pemberi penerimaan menilai substansi sesuai kriteria/metode/otoritas; sistem tidak membuat konsensus, metode hukum atau putusan kualitas dari jumlah klik.
Support dapat membantu checklist/intake/struktur review/dokumentasi gap/rekonsiliasi, hanya case ditugaskan. Minimal catatan: case/scope/assignee/actor/party, sumber/provenance, alasan, tindakan/hasil/gap, durasi aktual/estimasi berlabel/unknown dan basis biaya jika ada. Waktu tak dicatat bukan nol; tarif/SLA/biaya tidak direka. Support tak boleh mengisi accepted/rejected/approve pihak tanpa mandat, menghubungi pihak luar dalam sesi dokumentasi atau mengarang wawancara/validasi pelanggan/legal review.

### Jejak, delivery dan kegagalan
Audit keputusan penting dan mutasi harus konsisten. Metadata minimum U: object/result/submission/manifest/criteria/baseline/cycle/decision revision, actor/party/scope, sumber mandat/izin/policy, effective_at/recorded_at, result/reason, logical_action_id/source ordering. Audit tidak menyalin token/credential/isi privat bebas.
Timeout hasil belum diketahui tampil unconfirmed dan direkonsiliasi sebelum retry. ID/payload sama satu efek, ID sama isi beda konflik, callback usang tak overwrite putusan baru. Jika audit wajib gagal, jangan mengaku sukses; penanganan teknis rinci di quality-operations/integrations mendatang. Semua modul tidak diasumsikan satu transaksi atomik.
Delivery pending/sent/failed terpisah dari keputusan. Isi notifikasi minimum/rujukan berizin, recipient/tujuan/hak dicek lagi saat kirim/serah; gagal pesan tidak membatalkan keputusan sah dan retry pesan tidak mengulang putusan. Kanal/retensi ID/ukuran data/target mutu belum ditetapkan DEC-008/009/025.

## 8. Kontrak akses dan lintas modul
| Resource | Pemirsa/tindakan | Batas |
|---|---|---|
| Intake/manifest/case | Pengusul/koordinator/reviewer/pemberi putusan sesuai scope | Nama/metadata berkas dan pihak juga sesuai izin, bukan semua member proyek |
| Criteria/metode/terms | Reviewer/decision-maker sesuai kebutuhan/mandat dan hak sumber | Read criteria bukan approve perubahan biaya/terms |
| Bukti/output/preview | Resource/version/tujuan berizin | Parent case tidak membuka child privat, gate file wajib tetap |
| Temuan/rekomendasi | Pihak reviewer/decision sesuai scope; ringkasan yang boleh dibagi ke pengusul | Catatan internal/privat tidak otomatis seluruh peserta atau pesaing |
| Putusan/perbaikan/keberatan | Actor berwenang dan pihak terdampak sesuai tujuan | Request/komentar tidak menjadi keputusan, sumber putusan historis bukan hak abadi |
| Ekspor/histori/notifikasi/turunan | Hak saat proses/serah/delivery dan retensi sah | Snapshot/paid/active bukan izin publikasi/graph atau seluruh dokumen |
| Dukungan/metrik/Trust | Case/source/tujuan yang ditugaskan/diizinkan | Coverage parsial jelas; privat bukan score tersembunyi |

| Modul pemilik | Rujukan pertukaran | Gate/kegagalan |
|---|---|---|
| Identity | actor/party/membership/mandat/grant/resource/effective time/revision | Hak saat baca/commit/delivery/ekspor; revoke segera, unavailable menahan aksi baru terkait |
| Join | participant/peran/scope/exit/replace/wakil dan handoff | Ganti wakil berbeda ganti party; ended bukan hapus hasil/putusan/kewajiban |
| Agreement | Unit/primary/penerima/criteria/metode/baseline/terms/change/close policy dan revision | Criteria/komitmen tak diubah Acceptance, sumber effective vs applied dibedakan |
| Workspace → Acceptance | Submission/outcome/result_version/manifest/dokumen/bukti refs, pengusul-target/otoritas | Intake ack berbeda mutu, output/criteria refs tetap, source/ID aksi direkonsiliasi |
| Acceptance → Workspace | Case/cycle/decision/source_revision/result/submission/scope/criteria/result/reason aman | Task board hanya proyeksi sumber; resubmit/rework tertaut, callback lama tak overwrite status terbaru |
| Orchestration planned | Status hasil/ref/input readiness/receipt/dampak/owner | Receipt input dan accepted mutu terpisah, koreksi tak otomatis shift/menutup dependensi semua pihak |
| Commercial/keuangan planned | Referensi accepted/scope/terms trigger dan status dana bersumber | Tidak auto-pay/refund/escrow/split, transaksi proyek bukan pendapatan platform |
| Trust/Capability planned detail Trust | Konfirmasi hasil/version/konteks/party/izin, bukan semua bukti | Konfirmasi bukan publikasi/ownership/skor universal, izin tujuan tetap |
| Insights planned | Eligibility/correction refs BP-16 dan metrik unit/cycle/cohort/window/coverage | Satu kolaborasi tidak digandakan per versi/tahap; incomplete/cancelled terpisah, bukan global data privat |
| Operations/access-data/integrations/quality planned | Case/provenance, safe audit/event/source order/ack/hak/retensi | Kontrak konseptual, vendor/API/SLA belum dipilih, partial/unknown jujur |

Payload konseptual aman: source/object/revision, collaboration/package/outcome/result/submission/cycle/decision refs, party/scope, status/reason yang boleh dibagi, effective_at/recorded_at dan logical_action/event ID. Isi dokumen/private notes/terms keuangan tidak disebar bebas. Consumer menyimpan source version dan projection/applied status, cek hak untuk penggunaan tujuan masing-masing. Ack/proyeksi belum siap bukan accepted baru atau izin memakai hak/basis usang.

## 9. Metrik, risiko dan kebutuhan bukti
Semua definisi berikut U, bukan target/pilot aktual. Wajib definition_version, unit, kohor, jendela/zona, source cutoff/coverage, exclusions, pembilang/penyebut dan kategori pending/unknown/rework/rejected/withdrawn/cancelled.
| Ukuran | Definisi/sumber | Batas/kategori wajib |
|---|---|---|
| Kelengkapan intake | Submission yang memenuhi minimum disahkan / submission kohor yang dinilai, sumber case/manifest | Missing policy → unknown, gap administratif bukan kualitas fail |
| Waktu review | Keputusan wajib lengkap dikurangi intake/awal review yang definisinya dipilih | Pending tampil umur/owner, clarification/blocked/pause sesuai source; jangan reset karena resubmit tanpa label |
| Siklus perbaikan | Jumlah cycle rework/resubmit per outcome/kohor dan alasan kriteria | Retry bukan cycle baru, rejected/clarification beda rework mutu |
| Tingkat accepted hasil | Unit hasil accepted sesuai definisi / unit hasil kohor matang dalam jendela dipilih | Hasil masih diperiksa/rework/rejected/cancelled/withdrawn dipisah, jangan keluarkan yang buruk diam-diam |
| Respons pemeriksaan | Respons berwenang terhadap kewajiban respons matang / kewajiban matang kohor | Sent/read bukan response decision, tanpa default SLA atau silent accept |
| Kesiapan close | Scope dengan sumber hasil/obligation checklist disahkan lengkap / scope yang ditinjau | Closed-cancelled/kewajiban terbuka bukan accepted seluruhnya/sukses |
| Koreksi/keberatan | Kasus requested/pending/putusan sah per decision/result/scope/kohor | Request bukan putusan dibatalkan atau kesalahan pihak otomatis |
| Keberhasilan BP-16 | Kolaborasi unik lintas pihak, scope selesai dan hasil dikonfirmasi, dari source eligibility | Minimal dua organisasi atau satu+independen; tahap/versi/cycle bukan kolaborasi baru; koreksi/ref histori jelas |
| Beban bantuan | Durasi aktual/estimasi berlabel/unknown per case-scope-actor; biaya bila sumber sah | Unknown bukan nol, tanpa tarif/penghematan/validasi rekaan |

Rasio dengan denominator nol tidak terdefinisi. Unit outcome/cycle/project/task tidak dicampur. Daftar accepted parsial belum count kolaborasi sukses. Proyek panjang boleh indikator tahap tanpa count selesai berulang. Koreksi eligibility melaporkan perubahan/cutoff/rujukan, tidak memalsukan peristiwa sebelumnya; policy final bersama Insights DEC-029.
| Risiko/asumsi | Bukti yang perlu dikumpulkan | Respons/keputusan |
|---|---|---|
| Keputusan oleh pihak yang salah | Contoh struktur mandat/required decision/kuorum/penerima nyata | DEC-006/027, role/grant terpisah mandate |
| Bukti/criteria berubah sesudah diperiksa | Contoh manifest/diff/time/source | Version tetap, impact melalui Agreement, DEC-023/027 |
| Review macet karena bukti privat/akses hilang | Kebutuhan sharing/pemirsa/metode/retensi yang sah | DEC-007/025/027, blocked/unknown dan owner bukan bypass/fail |
| Rework tanpa batas/biaya/jadwal jelas | Contoh syarat resubmit dan komitmen pihak | DEC-028/023, tidak mengarang kuota revisi/gratis/notice/SLA |
| Penerimaan parsial/bersyarat dianggap lulus penuh | Definisi unit/waiver/putusan/remaining obligations | DEC-028/029, accepted scope jelas, tanpa default conditional |
| Koreksi accepted memengaruhi pekerjaan lain | Contoh impact input/status/jadwal/kasus | DEC-028/029, source revision dan followup owner, bukan auto-shift/refund |
| Banyak accepted tetapi tidak ada hasil kolaborasi selesai | Sumber scope/outcome dan kohor BP-16 | DEC-029, hitung unik/cancelled/pending jelas, perlu validasi pilot nyata |
| Dukungan terlalu berat/klaim kepercayaan keliru | Catatan bantuan/time/cost sah dan izin reuse | DEC-010/015/029, beban manual bukan bukti pasar/hukum yang direka |

## 10. Contoh dan skenario bisnis
Ilustrasi A (BP-11): A koordinator, B teknologi, C implementasi, D profesional keamanan. B menyerahkan teknologi v1 dengan criteria c1/dokumen d1, reviewer sah menemukan satu gap yang perlu rework. Intake ack v1 bukan accepted. B mengajukan v2 tertaut, C dapat memberi receipt kesiapan input sesuai versi/kondisi, tetapi putusan mutu oleh penerima tetap terpisah. D hanya melihat bukti keamanan berizin. Jika A mengubah criteria ke c2, dampak terhadap serahan/cycle lama harus diputus sah di Agreement. Setelah semua unit hasil scope selesai/dikonfirmasi, sumber eligibility BP-16 tersedia; dana/publikasi tetap per terms/sumber masing-masing. Tidak ada harga, organisasi pelanggan atau wawancara aktual dalam ilustrasi.

SC berikut adalah Given/When/Then peninjauan bisnis, bukan AC fitur atau hasil tes aplikasi.
| SC-ID | Given | When | Then / batas | BR sumber |
|---|---|---|---|---|
| SC-ACCEPTANCE-001 | Task B done dan Workspace mengirim submission outcome O/result v1 | intake mengakui pengajuan bersumber | Case/manifest/ref tercatat sebagai ack proses saja, bukan hasil diterima/lunas | BR-ACCEPTANCE-001, BR-ACCEPTANCE-004 |
| SC-ACCEPTANCE-002 | Manifest v1 menyebut d1/c1/b1 tetapi current document d2 | pemeriksa membuka serahan v1 | Basis d1/c1/b1 tetap, jika hak/retensi d1 tidak memungkinkan tampil gap/restricted, bukan d2 menggantikan bukti | BR-ACCEPTANCE-005, BR-ACCEPTANCE-001 |
| SC-ACCEPTANCE-003 | Admin A/koordinator/payer memiliki read grant tetapi tanpa mandat menerima hasil B | actor mencoba memberi putusan melalui tautan langsung | Tolak putusan tanpa mandat/scope; tidak membuka dokumen paket lain atau mewakili semua pihak | BR-ACCEPTANCE-002, BR-ACCEPTANCE-006, BR-ACCEPTANCE-025 |
| SC-ACCEPTANCE-004 | Submission hanya punya kriteria seleksi kandidat atau lampiran bertentangan | review dimulai/putusan diminta | Minta baseline/criteria/metode/hierarki hasil yang sah, tahan putusan bergantung tanpa menebak attachment terbaru | BR-ACCEPTANCE-003 |
| SC-ACCEPTANCE-005 | Bukti wajib privat klien tidak dapat dibaca reviewer atau pemeriksaan file wajib pending | reviewer menilai hasil | Tertahan/unknown dan owner gap, bukan fail/pass otomatis; izin tidak dibypass dari snapshot | BR-ACCEPTANCE-007, BR-ACCEPTANCE-013, BR-ACCEPTANCE-025 |
| SC-ACCEPTANCE-006 | Satu kriteria wajib fails/unknown sementara nilai rata-rata terlihat tinggi | sistem merangkum temuan dan approver hendak menerima | Temuan per kriteria bersumber, rata-rata tak menutup gate wajib; waiver/conditional perlu dasar policy/keputusan sah | BR-ACCEPTANCE-008, BR-ACCEPTANCE-010 |
| SC-ACCEPTANCE-007 | Satu reviewer merekomendasikan pass tetapi pihak putusan wajib C belum memutus atau policy kuorum belum ada | koordinator ingin menandai accepted semua pihak | Gate ditahan, rekomendasi/comment bukan putusan C, kuorum/policy belum ada tidak jadi default setuju | BR-ACCEPTANCE-009, BR-ACCEPTANCE-010, BR-ACCEPTANCE-006 |
| SC-ACCEPTANCE-008 | Pengusul menerima daftar ketidaksesuaian mutu dan satu kekurangan administratif | pemberi putusan meminta perbaikan atau menolak | Pisahkan temuan mutu, rework ber-owner/scope/syarat resubmit, clarification dan rejection; tidak auto-cancel/refund/rating buruk | BR-ACCEPTANCE-011, BR-ACCEPTANCE-013 |
| SC-ACCEPTANCE-009 | Hasil v1 perlu rework dan v2 memperbaiki beberapa item | v2 diajukan ulang | Cycle/diff/temuan/bukti versi baru tertaut, tidak mewarisi accepted atau menghapus v1; reuse temuan butuh dasar eksplisit | BR-ACCEPTANCE-005, BR-ACCEPTANCE-012, BR-ACCEPTANCE-011 |
| SC-ACCEPTANCE-010 | Clarification menunggu akses data pihak ketiga, ketentuan pause clock belum ditetapkan | umur review dilaporkan | Gap/owner/umur/sumber tampil, tidak auto-pause/reset jam atau mengklaim SLA terpenuhi | BR-ACCEPTANCE-013, BR-ACCEPTANCE-015 |
| SC-ACCEPTANCE-011 | Unit tahap B disepakati dapat diterima tetapi hasil C/D belum diterima | B diputus accepted | Hanya scope B diterima; sisa terbuka, seluruh kolaborasi tidak closed/success/paid otomatis | BR-ACCEPTANCE-014, BR-ACCEPTANCE-010, BR-ACCEPTANCE-022 |
| SC-ACCEPTANCE-012 | Batas respons T disepakati dan penerima diam/pesan terbaca | waktu melewati T atau reminder dikirim | Overdue/escalation menurut policy sah, tanpa auto-accept/silence dianggap setuju atau angka SLA rekaan | BR-ACCEPTANCE-015, BR-ACCEPTANCE-009 |
| SC-ACCEPTANCE-013 | Penarikan pengajuan dan keputusan hasil bersaing pada basis sama | sumber/otoritas/versi diperiksa saat commit | Satu hasil aksi sah direkonsiliasi; requested belum effective, keputusan/bukti yang sudah terjadi tidak dihapus | BR-ACCEPTANCE-016, BR-ACCEPTANCE-026 |
| SC-ACCEPTANCE-014 | b2/c2 efektif di Agreement sementara cycle v1 terikat b1/c1 dan dampak belum diputus | pemeriksa meminta memakai kriteria terbaru | Tahan aksi perlu basis baru/rekonsiliasi dampak, jangan menilai ulang v1 diam-diam atau mengklaim proyeksi applied | BR-ACCEPTANCE-017, BR-ACCEPTANCE-003, BR-ACCEPTANCE-005 |
| SC-ACCEPTANCE-015 | Mandat reviewer B dicabut pada T, handoff pengganti belum selesai | B memutus saat t≥T dari tab lama | Tolak aksi baru segera; owner gap dan mandat/grant pengganti terpisah, putusan sah sebelum T tetap historis | BR-ACCEPTANCE-018, BR-ACCEPTANCE-002 |
| SC-ACCEPTANCE-016 | Pengusul mengajukan keberatan terhadap rejection atau accepted terdahulu | kasus keberatan dicatat | Permohonan/source/reason/reviewer ditautkan, putusan lama belum dibatalkan dan tidak ada arbitrase/refund otomatis | BR-ACCEPTANCE-019 |
| SC-ACCEPTANCE-017 | Koreksi putusan v1 disahkan setelah C memakai input dan callback putusan lama datang | dampak dan sumber status diperbarui | Riwayat koreksi beratribusi/scope jelas, C mendapat gap/tindak lanjut berizin, callback lama tidak overwrite terbaru atau auto-shift jadwal | BR-ACCEPTANCE-019, BR-ACCEPTANCE-020, BR-ACCEPTANCE-026 |
| SC-ACCEPTANCE-018 | C memberi receipt input B diterima pakai tetapi belum ada putusan mutu pelanggan | status hasil/dep diperiksa | Receipt tidak dijadikan accepted final; successor siap hanya menurut kondisi input/hak sah, bukan semua otomatis ready | BR-ACCEPTANCE-020, BR-ACCEPTANCE-010 |
| SC-ACCEPTANCE-019 | Hasil diterima sah tetapi settlement belum ada dan terms hak hasil privat | ringkasan keuangan/publikasi diminta | Mutu accepted tetap, dana unknown/pending menurut sumber dan ownership/publikasi tidak diwariskan; tanpa auto-pay/refund | BR-ACCEPTANCE-021 |
| SC-ACCEPTANCE-020 | Kolaborasi closed-cancelled atau boleh closed dengan kewajiban terbuka menurut policy, hasil masih rework | ringkasan close diterbitkan | Reason/checklist/hasil terbuka/owner dan dana terpisah, closed/arsip bukan accepted atau North Star berhasil | BR-ACCEPTANCE-022, BR-ACCEPTANCE-023, BR-ACCEPTANCE-014 |
| SC-ACCEPTANCE-021 | Kolaborasi A+B atau A+D punya beberapa tahap/versi/rework, salah satu hasil masih diperiksa | eligibility keberhasilan dihitung | Belum satu sukses penuh sampai scope selesai dikonfirmasi; ketika sah dihitung satu kali, versi/tahap bukan kolaborasi baru | BR-ACCEPTANCE-023, BR-ACCEPTANCE-028 |
| SC-ACCEPTANCE-022 | Hasil diterima tetapi bukti klien dan identitas relasi privat tanpa izin penggunaan ulang | Trust/portofolio/graph atau ekspor diminta | Hanya sumber/tujuan berizin dipakai, konfirmasi mutu bukan publikasi/verified universal/score; izin saat serah diperiksa | BR-ACCEPTANCE-024, BR-ACCEPTANCE-025 |
| SC-ACCEPTANCE-023 | Support ditugasi intake kasus A, tanpa mandat mutu B, waktu bantuan estimasi | operator membantu lalu diminta mengisi accepted B | Sumber/case/estimasi berlabel disimpan, putusan B ditolak tanpa mandat; tidak mengaku wawancara/legal review | BR-ACCEPTANCE-027, BR-ACCEPTANCE-002 |
| SC-ACCEPTANCE-024 | Laporan punya source parsial/stale/unknown, retry ganda dan denominator nol | analis menyusun metrik/ekspor | Definisi/unit/kohor/jendela/coverage/cutoff/kategori jelas, rasio undefined dan duplikat tidak dihitung; privat bukan sinyal tersembunyi | BR-ACCEPTANCE-028, BR-ACCEPTANCE-025, BR-ACCEPTANCE-026 |

## 11. Alokasi fitur aktual dan fase
Pembaruan sesi14, 12 November2026: sepuluh fitur kini substantif pada [SPEC-ACCEPTANCE](../02-features/07-acceptance.md),66 AC Given/When/Then positif/negatif; seluruhnya belum dieksekusi. Kondisi planned pada checkpoint bisnis sesi13 adalah historis.28 BR/24 SC bisnis tidak diubah, SC bukan hasil tes. P1 sederhana BP-13, perluasan otomasi/integrasi/AI/skor/pembayaran mengikuti BP-17 dan kesiapan proses.
| FEAT tersedia | Cakupan | BR sumber | BP/fase |
|---|---|---|---|
| FEAT-ACCEPTANCE-001 | Identitas hasil, intake dan manifest versi | BR-ACCEPTANCE-001, BR-ACCEPTANCE-003, BR-ACCEPTANCE-004, BR-ACCEPTANCE-005 | BP-06 §6.3/07/08/09/12/13; P1 dasar usulan |
| FEAT-ACCEPTANCE-002 | Rencana review, kewenangan dan bukti berizin | BR-ACCEPTANCE-002, BR-ACCEPTANCE-006, BR-ACCEPTANCE-007, BR-ACCEPTANCE-025 | BP-04/06 §6.3/07/09/12/19; P1 dasar usulan |
| FEAT-ACCEPTANCE-003 | Pemeriksaan kriteria, temuan dan klarifikasi | BR-ACCEPTANCE-003, BR-ACCEPTANCE-007, BR-ACCEPTANCE-008, BR-ACCEPTANCE-013 | BP-02/06 §6.3/09/12/13; P1 dasar usulan |
| FEAT-ACCEPTANCE-004 | Putusan penerimaan, penolakan dan scope parsial | BR-ACCEPTANCE-009, BR-ACCEPTANCE-010, BR-ACCEPTANCE-011, BR-ACCEPTANCE-014 | BP-06 §6.3/08/09/11/13/16; P1 dasar usulan |
| FEAT-ACCEPTANCE-005 | Perbaikan dan pengajuan ulang versi tertaut | BR-ACCEPTANCE-005, BR-ACCEPTANCE-011, BR-ACCEPTANCE-012, BR-ACCEPTANCE-013 | BP-06 §6.3/08/09/12/13; P1 dasar usulan |
| FEAT-ACCEPTANCE-006 | Batas respons, reminder dan penarikan proses | BR-ACCEPTANCE-015, BR-ACCEPTANCE-016 | BP-06 §6.4/08/09/12; P1 dasar usulan |
| FEAT-ACCEPTANCE-007 | Perubahan basis, peserta dan dampak penggunaan hasil | BR-ACCEPTANCE-017, BR-ACCEPTANCE-018, BR-ACCEPTANCE-020 | BP-04/08/09/11/12; P1 dasar usulan |
| FEAT-ACCEPTANCE-008 | Koreksi putusan, keberatan dan rekonsiliasi | BR-ACCEPTANCE-019, BR-ACCEPTANCE-026 | BP-02/08/12; P1 dasar usulan |
| FEAT-ACCEPTANCE-009 | Kelengkapan hasil, penutupan dan keberhasilan kolaborasi | BR-ACCEPTANCE-014, BR-ACCEPTANCE-020, BR-ACCEPTANCE-021, BR-ACCEPTANCE-022, BR-ACCEPTANCE-023 | BP-06 §6.3/6.4/08/09/13/14/16/17; P1 dasar usulan |
| FEAT-ACCEPTANCE-010 | Histori/ekspor, konfirmasi pengalaman, bantuan dan metrik | BR-ACCEPTANCE-023, BR-ACCEPTANCE-024, BR-ACCEPTANCE-025, BR-ACCEPTANCE-026, BR-ACCEPTANCE-027, BR-ACCEPTANCE-028 | BP-07/10/12/14/16/18/19/20; P1 dasar usulan |

## 12. Keputusan, batas kesiapan dan titik lanjut
- DEC-027: unit pemeriksaan/manifest/minimum, basis criteria/hierarki/applicability, reviewer/decision-maker/kuorum/self-review, bukti/izin/gate dan sumber otoritas belum disahkan. Rekomendasi versi/scope/mandat eksplisit; gap menahan gate terkait, bukan quality fail atau lulus rekaan.
- DEC-028: accepted/rework/rejected/clarification, partial/conditional/waiver, reuse temuan/resubmit, respons/clock/withdrawal/race, koreksi/keberatan/reopen dan dampaknya belum disahkan. Rekomendasi P1 accepted unit jelas, tidak auto-accept dari diam/done/ack; koreksi tertaut bukan rewrite histori.
- DEC-029: completeness close dan ownership lintas Agreement/Workspace, kewajiban tersisa/dana/usage input, eligibility/correction BP-16, metrik/cohort/izin Trust dan bantuan belum final. Rekomendasi ringkasan bersumber per dimensi, hitung satu kolaborasi, publikasi/dana tetap izin/sumber mandiri.
Pemilik fungsi, alternatif, rekomendasi/dampak pada decisions; semua tetap OPEN. Draf ini cukup substantif untuk review bisnis, belum approved/divalidasi/diimplementasikan.28 BR/24 SC kini dipetakan ke10 fitur/66 AC nyata pada [traceability](../00-governance/traceability.md), seluruh AC belum dieksekusi.
Sesi14 SPEC-ACCEPTANCE selesai sebagai draf10 fitur/66 AC, bukan approved/diimplementasikan/diuji. Berikut sesi15 BUS-ORCHESTRATION: dependensi, dampak, peringatan dan batas otomasi/SLA sesuai fase. Pendalaman Acceptance37 dan rekonsiliasi43–45 tetap diperlukan sesudah modul terkait tersedia; keseluruhan belum memenuhi kriteria plan.

## Pendalaman37 —17 November2026
[Review Acceptance](../00-governance/reviews/37-acceptance.md) memetakan66 AC dengan varian spesifik,18 fixture dan5 gap kebijakan.28 BR/66 AC baseline tetap;belum actual application tests/approval.

Penjelas U:pinned manifest d1/c1/b1 bukan permission abadi atau alasan mengganti d1 dengan current d2. Reviewer,primary,pemberi putusan,case owner danreader berbeda authority. Temuan criterion bukan final accepted;mandatory unknown/fails tidak diluluskan average tinggi,waiver/conditional/N-A/quorum/self-review membutuhkan policy yang sah.

Clarification administratif berbeda rework mutu. Resubmit v2/cycle baru menaut v1 dandiff,tanpa mewarisi pass atau menimpa putusan lama. Withdrawal/correction requested bukan effective;putusan/correction bersaing memakai source/base version danlogical action. Source correction tertaut original,tidak menghapus actor/time/history atau otomatis refund/reopen semua hasil.

Partial B accepted bukan scope C/D lengkap. Receipt input bukan mutu final/successor ready. Close/arsip/closed-cancelled bukan BP16 sukses,settlement,ownership atau izin publikasi. De-scope atau perubahan baseline membutuhkan source Agreement/approval/eligibility basis,bukan operasi metrik untuk menghilangkan sisa kewajiban. BP16 unique collaboration lintas pihak,scope selesai danconfirmed sah,tidak percycle/versi/milestone ataumensyaratkan paid universal.

DEC027/028/029 terkait tetap OPEN. Revoke/current rights berlaku saat read/commit/worker/serah meski projection/handoff tertunda. Unknown source/audit reconcile dahulu,delivery retry tidak mengulang putusan. Review37 draf selesai setelah save/verify,next38 Orchestration.
