# BUS-PLATFORM-OPERATIONS — Operasi platform dan akuntabilitas

## Contoh alur bisnis

B melapor bahwa unggahan gagal, hasil pekerjaan disengketakan dan jumlah tagihannya terasa keliru.

**Langkah kerja.** Petugas mencatat satu laporan awal lalu menautkan tindak lanjut teknis, keputusan hasil dan pemeriksaan tagihan ke pemilik masing-masing. Bagikan hanya bukti yang boleh diterima tiap pihak.

**Hasil yang diperiksa.** Pengguna dapat mengetahui jalur mana yang selesai dan siapa menangani sisanya. Penutupan tiket teknis tidak menyelesaikan sengketa hasil atau tagihan.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/11-platform-operations.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-PLATFORM-OPERATIONS |
| Status | review-ready sebagai draf bisnis; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | 17 November 2026 WIB, kelanjutan manual setelah checkpoint pagi |
| Sumber | [Blueprint](../Business_Orchestration_Network.md), utama BP-12/15/19/20; terkait BP-02/04/06/07/10/13/14/16/17/18 |
| Snapshot main | 64b139ce33d2a81bb08db62803c2b103e8a8580f |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Dependensi | [Identity](01-identity.md), [Opportunity](03-opportunity.md), [Join](04-join.md), [Agreement](05-agreement.md), [Acceptance](07-acceptance.md), [Trust](09-trust.md), [Commercial](10-commercial.md) |
| Isi | 30 BR, 24 skenario bisnis; [spesifikasi fitur](../02-features/11-platform-operations.md) diturunkan terpisah |
| Fase | P1/MVP bantuan manual, case dan kendali dasar; scale/otomasi/integrasi mengikuti BP-17, AI fase5 |
| Keputusan | DEC-039–041 dan DEC-005–012/015/025/029/032–038 OPEN; [register](../00-governance/decisions.md) |

## 1. Tujuan dan batas
Platform membantu pelanggan memulai kolaborasi, mengatasi hambatan penggunaan, menjaga mutu informasi dan mengetahui beban pelayanan. Setiap kasus memiliki pemilik, dasar akses, jejak tindak lanjut dan hasil bantuan yang dapat dijelaskan. Bantuan manual dipelajari sebelum otomatisasi atau perluasan.

**B**: ketentuan blueprint, termasuk dukungan manual awal, pemisahan masalah aplikasi versus hasil/ketentuan kerja, moderasi/banding, pencatatan waktu/biaya dan akuntabilitas fungsi. **U**: seluruh nama field/state, alur triage, assignment, policy gate dan definisi metrik turunan di bawah. **A**: ilustrasi A/B/C/D BP-11. Tidak ada keputusan pemilik baru; perangkapan fungsi bukan persetujuan diri sendiri. Tidak ada wawancara, outreach, riset eksternal atau penetapan harga/SLA/legalitas.

Case adalah koordinasi pelayanan, bukan sumber kebenaran semua domain. Penutupan kasus berbeda dari pekerjaan selesai, hasil diterima, pembayaran, reputasi, hak publikasi dan sukses kolaborasi. Operator tidak berhak universal atas organisasi atau proyek; organisasi pelanggan/pembayar juga tidak otomatis berhak atas bukti milik mitranya.

## 2. Aktor, kewenangan, input-output
| Aktor/fungsi | Aksi yang dapat diusulkan | Batas/otoritas |
|---|---|---|
| Pemohon/subject/pihak terdampak | Ajukan bantuan/report, lengkapi informasi, tanggapi, keberatan sesuai standing | Hanya resource/tujuan yang menjadi haknya; tidak membaca reporter/bukti pihak lain otomatis |
| Customer success/operasi jaringan | Onboarding, draf kebutuhan, pencocokan awal, checklist hambatan | Bantuan bukan penerbitan/Join/mandat/seleksi/acceptance atas nama pelanggan |
| Owner kasus | Triage, diagnosis, koordinasi, catat hasil, follow-up | Assignment memberi tanggung jawab; hak sumber terpisah dan terkini |
| Supervisor operasi | Tentukan eligible owner/kapasitas/handoff/eskalasi | Bukan kuasa menerima kontrak/hasil atau membaca semua tenant |
| Teknologi | Diagnosis aplikasi/incident/recovery dan perbaikan teknis sesuai otoritas | Tidak memutus liability, kualitas hasil, uang atau sanksi reputasi |
| Moderator/penilai banding | Review report/putusan sesuai policy/standing/source; banding terpisah sesuai policy | Dugaan bukan verdict; konflik penilai harus ditangani, tidak otomatis independen |
| Pemilik organisasi/proyek/informasi | Konfirmasi scope dan persetujuan domain sesuai mandat | Membership/admin/customer/paid berbeda dari mandat/grant resource |
| Finance/Commercial | Biaya pelayanan, invoice/source pembayaran/refund pada domain sah | Catatan durasi/close case bukan tagihan atau cash |
| Produk/kepemimpinan | Policy, prioritas layanan dan keputusan perluasan | Policy produksi dan individu/kuorum belum ditetapkan |
| Insights (planned) | Agregasi definisi/bukti/cakupan berizin | Tidak menyimpulkan aktivasi atau sukses dari jumlah bantuan |

Input minimum intake: request ID/action ID, actor/context, category awal, purpose, uraian aman, scope references yang boleh dibagikan, desired help, waktu lapor. Bukti/source/version dapat belum lengkap; gap eksplisit. Kontak/kanal pilihan hanya bila didukung policy dan hak. Triage menambah owner/domain/risk/standing/source cutoffs; minimum closure menambah hasil bantuan/reason/open obligations/follow-up references. Unknown tidak diisi nol atau success.

Output: tanda terima case, status operasional, permintaan informasi, draf/checklist, tindakan sumber yang sah atau referensinya, eskalasi, resolusi bantuan, pemberitahuan aman, effort/cost berlabel dan audit. Attachment/subject identities/private finance tidak otomatis masuk keluaran.

## 3. Proses dan handoff
1. Pemohon mengajukan kebutuhan bantuan/report dalam konteks yang benar. Simpan case ID dan acknowledgement terpisah dari diagnosis/putusan.
2. Triage cek scope, standing, source, urgensi, kelengkapan, konflik dan kemungkinan duplikasi. Report yang belum cukup bukti tetap dapat direkam dengan outcome pending.
3. Tentukan satu owner eligible; bila tak tersedia masuk unassigned/menunggu penugasan, backlog terlihat. Handoff menyebut siapa bertanggung jawab sebelum/sesudah, bukan mengandalkan pesan terkirim.
4. Owner meminta informasi minimum dan menilai bantuan yang boleh dilakukan. Kasus campuran dipecah menurut pemilik source; hak parent tidak diwariskan ke child.
5. Lakukan bantuan/diagnosis manual sesuai akses. Draf rencana boleh disiapkan operator; keputusan pelanggan dan perubahan sumber tetap oleh aktor berwenang.
6. Jika moderasi/pemulihan/finance/hasil memerlukan putusan, rujuk policy dan pemilik domain. Eskalasi menyatakan pertanyaan dan tindak lanjut; ack bukan jawaban.
7. Rekam hasil bantuan/gap/effort. Tindakan yang source effect-nya unknown direkonsiliasi sebelum retry. Notifikasi gagal tidak mengulang putusan.
8. Resolusi/close administratif menampilkan kewajiban tertunda dan cara follow-up/keberatan yang eligible. Closure bukan konfirmasi sukses proyek atau sanksi otomatis.
9. Tinjau mutu/backlog/biaya berdasarkan unit/cohort/coverage yang jelas. Perluasan/otomasi diusulkan berdasarkan bukti, bukan banyaknya case closed.

### Jalur per kategori
| Kategori | Owner sumber | Keluaran bantuan / syarat berhenti |
|---|---|---|
| Onboarding/pemulihan | Identity/Join dan customer success | Checklist/gap/source decision refs; berhenti bila akses/mandat belum sah |
| Kebutuhan/pencocokan | Opportunity/Capability | Draft/source-backed shortlist; pemilik menerbitkan/menyeleksi |
| Bug/penggunaan | Support/teknologi | Reproduksi aman/workaround/incident ref/recovery evidence; bukan acceptance mutu pekerjaan |
| Report profil/abuse | Trust/moderasi | Case alleged conduct/putusan berotoritas/banding; bukan public verdict dari report |
| Sengketa hasil/terms | Para pihak/Agreement/Acceptance | Catatan/gap/jalur eskalasi yang disepakati; tanpa arbitrase platform tersirat |
| Billing/uang | Commercial/finance | Source invoice/payment/correction refs; bukan dana berpindah dari close |
| Data/akses/ekspor | Identity/pemilik data/kontrol akses | Evaluasi hak/retensi/redaksi; tidak menjanjikan semua riwayat dihapus |

## 4. Lifecycle terpisah (U)
| Objek/status asal | Pemicu dan otoritas | Syarat | Tujuan/efek |
|---|---|---|---|
| Case baru | Submit pemohon | Intake minimum dan konteks sah; source detail boleh gap | recorded; receipt ID, bukan terbukti |
| recorded/unassigned | Triage/supervisor assign | Owner eligible, scope/version/konflik dicek | assigned; audit tanggung jawab |
| assigned/in-progress | Owner meminta informasi | Purpose dan pemirsa sah | waiting-information; clock tidak otomatis pause |
| waiting-information/escalated | Input/ack source | Validasi versi/hak/kelengkapan | in-progress atau tetap waiting; tak auto-resolved |
| in-progress | Eskalasi owner | Target domain sah/pertanyaan/bukti minimum | escalated; owner follow-up tetap eksplisit |
| in-progress | Owner resolusi | Hasil/reason/source refs/gap tersedia | resolved; tidak menulis status hasil/uang |
| resolved | Penutupan berwenang | Disposisi/follow-up dan policy closure sah | closed administratif |
| resolved/closed | Keberatan eligible | Standing/window bila diwajibkan/policy | reopen cycle atau new follow-up tertaut; histori tetap |
| Assignment aktif | Revoke/handoff | Hak dicabut berlaku segera; penerus eligible | old ended/new assignment atau owner-gap |
| Report recorded | Reviewer domain | Bukti/metode/authority | needs-info/decision source; report bukan sanction |
| Restriction proposed | Pengesah kontrol | Policy/standing/scope/reason/time | source effective, projection pending/applied terpisah |
| Restriction effective | Review/correction sah | Source putusan dan current authority | corrected/ended, tidak revive grant terminal |
| Appeal requested | Penilai banding | Standing/conflict/policy | admitted/pending/in-review/decision; tidak membatalkan putusan otomatis |
| Effort draft | Pelaksana/owner koreksi | Unit/actual-estimate-unknown/basis/source | recorded/corrected; bukan invoice |

Enum final, batas tepat waktu, admissibility, alasan wajib, auto-close, prioritas dan nilai SLA masih DEC-039–041/031. Jika policy minimum yang wajib belum ada, tahan tindakan bergantung dan jelaskan gap. Permintaan bantuan sendiri tidak harus ditolak hanya karena bukti substantif belum lengkap.

## 5. Aturan bisnis stabil
| ID | Aturan dan alasan/batas | Sumber | Pemilik/pengecualian | Fitur |
|---|---|---|---|---|
| BR-PLATFORM-OPERATIONS-001 | **Intake berlingkup.** Kasus mencatat pemohon, konteks, kategori, resource, tujuan dan hasil bantuan yang diminta; laporan boleh diterima dengan bukti belum lengkap tanpa dianggap terbukti. | BP-12/19 | Intake/triage; pemohon dan operator | 001 |
| BR-PLATFORM-OPERATIONS-002 | **Akses kasus.** Keanggotaan, admin, penugasan operator, langganan dan keberadaan kasus tidak memberi hak membaca resource sumber. Periksa dasar, purpose dan hak terkini tiap baca/aksi/serah. | BP-04/07/12 | Akses/pemilik informasi; tiada bypass support | 001,003,010 |
| BR-PLATFORM-OPERATIONS-003 | **Pemilik akuntabel.** Setiap kasus/tindak lanjut punya satu owner utama eligible dan jalur eskalasi; perangkapan fungsi dicatat. Tidak tersedia owner berarti menunggu penugasan, bukan diselesaikan. | BP-19 | Supervisor operasi; fungsi boleh dirangkap | 002 |
| BR-PLATFORM-OPERATIONS-004 | **Triage bukan putusan.** Kategori, urgensi, dampak dan dugaan dinilai dengan sumber/as-of/unknown; label urgent tidak membuktikan pelanggaran atau memberi kuasa darurat. | BP-12/20 | Triage sesuai policy; severity angka belum dipilih | 002 |
| BR-PLATFORM-OPERATIONS-005 | **Duplikasi dan keterkaitan.** Laporan berulang ditautkan tanpa menghilangkan pemohon/bukti/hak masing-masing. Parent-child atau duplicate tidak menggabungkan hak atau menghitung kerja dua kali. | BP-12/16 | Owner triage; kasus lintas tenant tetap terpisah | 001,002 |
| BR-PLATFORM-OPERATIONS-006 | **Onboarding dengan kendali.** Bantuan orientasi mencatat target, checklist dan gap; pengiriman undangan/membership/mandat/Join hanya oleh sumber berwenang. Bantuan selesai bukan organisasi verified/kolaborasi aktif. | BP-12/15 | Customer success/Identity/Join; tanpa impersonation | 003 |
| BR-PLATFORM-OPERATIONS-007 | **Bantuan kebutuhan.** Operator boleh menyusun draf kebutuhan berdasarkan input berizin; pemilik kebutuhan meninjau dan menerbitkan sendiri menurut otoritas domain. | BP-06/12/15 | Opportunity; tidak memilih vendor atas nama pelanggan | 003 |
| BR-PLATFORM-OPERATIONS-008 | **Pencocokan awal.** Sourcing manual menjelaskan kriteria wajib/preferensi, provenance, ketersediaan dan gap; rekomendasi bukan reservasi, selected, Join, atau jaminan hasil. | BP-06/12/15 | Opportunity/Capability/Commercial source | 003 |
| BR-PLATFORM-OPERATIONS-009 | **Routing masalah.** Bug/penggunaan ke support/teknologi; hasil/ketentuan kerja ke para pihak; profil/abuse ke Trust/moderasi; uang ke Commercial/finance. Kasus campuran punya child tertaut dan owner domain. | BP-12 | Triage; tidak mengadili lewat close ticket | 002,004 |
| BR-PLATFORM-OPERATIONS-010 | **Diagnosis aman.** Gunakan bukti minimum, redaksi dan lingkungan/reproduksi berizin. Jangan meminta secret melalui catatan/pesan bebas atau menyalin proyek privat ke contoh umum. | BP-07/12/19 | Support/teknologi; akses investigasi spesifik | 004 |
| BR-PLATFORM-OPERATIONS-011 | **Tindak lanjut penggunaan.** Workaround/draf perubahan ditinjau sesuai hak; operator tidak menerima hasil, menandatangani terms, mengubah membership/mandat atau mengonfirmasi dana tanpa otoritas domain terpisah. | BP-12/15 | Owner domain; bantuan bukan kuasa universal | 004 |
| BR-PLATFORM-OPERATIONS-012 | **Laporan moderasi.** Report menyimpan alleged conduct, source dan scope. Pisahkan fakta/opini/dugaan; identitas reporter dan bukti tidak otomatis terlihat subject atau publik. | BP-10/12/20 | Trust/moderasi dan pemilik informasi | 005 |
| BR-PLATFORM-OPERATIONS-013 | **Pembatasan terarah.** Pembatasan memerlukan policy, otoritas, alasan, scope, waktu efektif dan dasar tinjau/akhir. Proporsionalitas usulan; tidak menghapus bukti/mengubah hasil/utang/skor otomatis. | BP-12/20 | Pemilik kontrol akses; urgent bukan bypass | 005 |
| BR-PLATFORM-OPERATIONS-014 | **Banding.** Standing, scope putusan dan alasan banding dinilai; pemisahan reviewer mengikuti policy. Reviewer berkonflik diganti; tak tersedia penilai berarti pending, bukan self-approval. | BP-10/12 | Trust/penilai berwenang; no deadline rekaan | 006 |
| BR-PLATFORM-OPERATIONS-015 | **Koreksi dan pemulihan.** Koreksi berjejak menaut putusan lama dan dampak; pemulihan kontrol tidak menghidupkan mandat/grant terminal atau menghapus fakta historis sah. | BP-12/18 | Source Identity/Trust; restore bukan auto-grant | 006 |
| BR-PLATFORM-OPERATIONS-016 | **Eskalasi berotoritas.** Eskalasi mencatat pertanyaan, dampak, owner tujuan, source dan permintaan respons; penugasan/ack bukan putusan. Bila tujuan tak eligible, tahan dan cari jalur sah. | BP-12/19 | Owner kasus/supervisor; bukti konflik dicatat | 007 |
| BR-PLATFORM-OPERATIONS-017 | **Masalah teknologi lintas pihak.** Incident aplikasi dicatat terpisah dari sengketa bisnis; cakupan affected resources dan pemulihan diverifikasi teknologi. Tidak menganggap incident sebagai kegagalan hasil pihak tertentu. | BP-12/19/20 | Teknologi; orchestrator/domain tetap sumber status | 007 |
| BR-PLATFORM-OPERATIONS-018 | **Pemulihan identitas.** Sengketa organisasi/admin terakhir memakai checklist/pemeriksa berwenang Identity; kontak/nama/domain mirip tidak cukup takeover. Case ops hanya koordinasi dan bukti. | BP-04/12 | Identity DEC-006/011; reviewer terpisah pemohon | 006 |
| BR-PLATFORM-OPERATIONS-019 | **Jam dan janji layanan.** Clock/respons/target/jeda/kalender hanya dari terms/policy yang disahkan. Menunggu pelanggan tidak otomatis pause SLA; urgent/sent/ack bukan resolved. | BP-12/14/19 | Owner terms; parameter belum ada ditandai | 007,008 |
| BR-PLATFORM-OPERATIONS-020 | **Alasan resolusi.** Resolved memerlukan keluaran bantuan/reason/gap dan bukti; closed adalah administrasi kasus. Resolved/closed bukan accepted hasil, verified, paid, aktivasi atau kolaborasi sukses. | BP-12/15 | Owner kasus; penutupan dipisahkan domain | 008 |
| BR-PLATFORM-OPERATIONS-021 | **Reopen dan follow-up.** Keberatan atau hambatan berulang menaut case/cycle sebelumnya; reopen tidak menulis ulang hasil historis, tidak memberi hak baru atau mengulang efek uang/domain. | BP-12/20 | Owner eligible; admissibility policy OPEN | 008 |
| BR-PLATFORM-OPERATIONS-022 | **Catatan waktu.** Effort dicatat per pelaksana/activity/interval/unit/case dengan actual/estimate/unknown; koreksi tertaut, overlap dan joint work ditangani berdasarkan basis eksplisit. | BP-12/14/16 | Operasi; unknown bukan nol dan durasi bukan charge | 009 |
| BR-PLATFORM-OPERATIONS-023 | **Basis biaya.** Biaya langsung hanya dari rate/currency/period/allocation source sah dan effort kompatibel. Missing rate bukan gratis; biaya internal bukan invoice pelanggan atau pengakuan revenue. | BP-14/16 | Finance/Commercial; tanpa angka rekaan | 009 |
| BR-PLATFORM-OPERATIONS-024 | **Audit dan konsistensi.** Aksi penting mencatat actor/context/authority/source/base revision/reason/outcome/effective time/logical action. Konflik tidak overwrite; unknown direkonsiliasi sebelum pengulangan. | BP-12/19 | Owner sumber/teknologi; audit wajib gagal bukan sukses | 010 |
| BR-PLATFORM-OPERATIONS-025 | **Komunikasi minimum.** Pemirsa/tujuan/current rights diperiksa saat pesan/ekspor diserahkan; pesan minimum tanpa private payload. Delivery terpisah dari putusan dan retry tidak mengulang tindakan domain. | BP-07/12 | Operator/notifikasi; kanal belum dipilih | 010 |
| BR-PLATFORM-OPERATIONS-026 | **Akses histori dan retensi.** Akses case/history/export mengikuti dasar/hak/retensi/redaksi tiap sumber. Arsip/paid/pernah assigned bukan izin abadi; tidak menjamin menarik salinan luar platform. | BP-12/18 | Pemilik data; retensi DEC-007/025/035 | 010 |
| BR-PLATFORM-OPERATIONS-027 | **Aktivasi dan reuse.** Checklist/help/signup/undangan/pembayaran tidak membuktikan aktivasi atau reuse. Gunakan source kolaborasi nyata; NSM satu unique collaboration memenuhi BP-16, bukan jumlah ticket. | BP-15/16 | Customer success/Insights source; belum validasi pelanggan | 003,009 |
| BR-PLATFORM-OPERATIONS-028 | **Mutu dan kapasitas operasi.** Backlog/aging/owner coverage/escalation/reopen/effort/cost dilaporkan per definition/unit/cohort/window/cutoff/coverage; kosong, filtered, unavailable dan denominator0 dibedakan. | BP-12/16/19/20 | Operasi/Insights; baseline/target belum dipilih | 002,009 |
| BR-PLATFORM-OPERATIONS-029 | **Batas fase otomasi.** P1 manual+catatan/kendali dasar; otomatisasi stabil butuh owner, policy, fase, guard dan evaluasi. AI/skor universal/pembayaran kompleks tetap lanjutan, tidak memutus sengketa. | BP-13/17 | Produk/teknologi/domain; tanpa engine tersedia diklaim | 007,010 |
| BR-PLATFORM-OPERATIONS-030 | **Serah terima dan mutu penutupan.** Ganti owner mencatat acceptance penugasan, tanggung jawab tertunda dan current rights. Revoke segera menahan aksi baru; tidak menunggu pengganti atau close, laporan tidak menyembunyikan backlog. | BP-12/19 | Supervisor/domain owner; satu owner efektif | 002,008 |

## 6. Operasi manual, audit dan kegagalan
P1 dilakukan oleh orang dengan assignment dan hak terbatas. Bantuan boleh manual, tetapi keputusan penting harus punya source/actor/reason/outcome/audit yang dapat ditelusuri. Catatan “operator sudah bantu” tidak mengganti bukti persetujuan pelanggan. Restore, restriction, refund dan acceptance harus diproses pada pemilik sumber, bukan field case bebas.

Audit minimum: logical_action_id, case/cycle, actor/context, resource/source/base/policy revisions, evaluasi authority, perubahan state, outcome/effect certainty, effective/recorded time, reason, assignment/escalation refs. Hindari secret/raw payload privat dalam log. Jika audit wajib atau hasil source tidak pasti, tampilkan pending-reconciliation; jangan tampil success/failed pasti tanpa bukti. Tidak menjanjikan transaksi atomik seluruh modul.

Exception: source unavailable berbeda data kosong; konflik versi reload/reconcile tanpa overwrite; duplicate request dipulihkan lewat ID; owner kehilangan akses menyebabkan pause/handoff; reviewer konflik menyebabkan pending/reassign; salah tenant ditolak; attachment privat tidak diteruskan; delivery gagal terpisah dari state sah. Pertanyaan legal/kontrak atau sanksi di luar mandat ditahan ke owner fungsi dan tidak diklaim sah oleh dokumen.

## 7. Metrik, ekonomi dan risiko
| Ukuran U | Definisi/sumber minimum | Batas |
|---|---|---|
| Backlog dan aging | Unique case/cycle status aktif, opened/cutoff/timezone, kategori/owner/cohort/coverage | Duplikat/child tidak disatukan diam-diam; case closed bukan proyek selesai |
| Waktu respons/resolusi | Recorded event menurut definisi receipt/meaningful response/resolution, distribusi dan pending/censored | Kanal sent/ack bukan meaningful resolution; pause hanya policy |
| Handoff/escalation gap | Case tanpa eligible owner atau respons sumber, age dan outcome | Tidak mengecilkan backlog lewat reassignment/close |
| Reopen/mutu | Follow-up same issue dengan policy unit/window; source closure/gap dan alasan | Banyak reopen bukan otomatis kesalahan operator; kondisi kasus dibedakan |
| Effort per organisasi/proyek | Actual/estimate/unknown active effort berunit, dedup activity/interval, scope attribution | Satu joint activity tidak dikalikan karena banyak child; wall time berbeda labor effort |
| Biaya langsung | Effort dan rate/currency/period/allocation sah + source biaya langsung lain | Rate unknown bukan0, beda currency tidak dijumlah tanpa basis, bukan charge |
| Aktivasi/reuse | Source kolaborasi nyata/next collaboration, unique org/cohort/window | Checklist/signup/help closed bukan activated/retained |
| Mutu jaringan | Kebutuhan tak terpenuhi/kandidat memenuhi wajib/availability/responding dan segment coverage | Deklarasi kapasitas bukan ketersediaan terkonfirmasi |
| NSM BP-16 | Unique collaboration lintas >=2 organisasi atau organisasi+independen, scope selesai dan hasil dikonfirmasi sah | Ticket/phase/payment/reopen bukan tambahan sukses, cancelled/in-review terpisah |

Semua laporan menyertakan definition version/unit/cohort/window/cutoff/source coverage/exclusions, nilai unknown dan denominator. Denominator0 undefined; data filtered tidak mengaku seluruh jaringan, source unavailable bukan0. Baseline/target/hasil pilot belum tersedia. Risiko: support superuser, reporter doxxing, moderation menjadi arbitrase, close mempercantik angka, effort/cost understated, reviewer konflik, stale source/retry double effect, penahanan data demi retensi. Mitigasi BR002/009/012–015/020/022–030; efektivitas belum diuji aplikasi.

## 8. Skenario bisnis A/B/C/D — bukan pengujian berjalan
| ID | Given | When | Then | BR terkait |
|---|---|---|---|---|
| SC-PLATFORM-OPERATIONS-001 — Intake belum lengkap | A melapor error proyek tanpa log | operator triage | Kasus recorded/needs-information, unknown terlihat, bukan verified incident atau closed | 001,004 |
| SC-PLATFORM-OPERATIONS-002 — Admin tanpa grant | admin B mengelola organisasi tanpa hak file A | membuka case yang menaut file A | Boleh melihat ringkasan case yang sah; file ditolak, tanpa mengungkap keberadaan privat | 002,026 |
| SC-PLATFORM-OPERATIONS-003 — Dua pemohon | B dan C melapor incident serupa | ditautkan sebagai duplicate | Hak/report asli tetap terpisah, ringkasan tidak membocorkan pihak lain | 005 |
| SC-PLATFORM-OPERATIONS-004 — Owner keluar | operator kehilangan hak saat ada follow-up | supervisor melakukan handoff | Aksi lama ditolak segera; owner baru eligible, backlog tidak hilang | 003,030 |
| SC-PLATFORM-OPERATIONS-005 — Onboarding D | D independen perlu bantuan Join | operator menyelesaikan checklist | D tidak dibuat anggota organisasi fiktif, tidak diaktifkan atau verified otomatis | 006,027 |
| SC-PLATFORM-OPERATIONS-006 — Draf kebutuhan | operator membantu A menyusun kebutuhan | draf siap | A berwenang meninjau/menerbitkan; sumber kontribusi tercatat | 007 |
| SC-PLATFORM-OPERATIONS-007 — Sourcing belum lengkap | kandidat hanya memenuhi preferensi | shortlist manual dibuat | Syarat wajib unknown/fails terlihat; bukan selected/reserved atau janji Join | 008 |
| SC-PLATFORM-OPERATIONS-008 — Kasus campuran | error aplikasi menyertai sengketa hasil dan uang | triage membagi tindak lanjut | Owner teknologi/para pihak/finance terpisah; satu close tidak menerima hasil/membayar | 009,011 |
| SC-PLATFORM-OPERATIONS-009 — Secret dalam bukti | pemohon menaruh token di attachment | support diagnosis | Konten dibatasi dan ditangani sesuai policy; tidak diteruskan ke notifikasi/demo | 010,025 |
| SC-PLATFORM-OPERATIONS-010 — Laporan berbayar | customer membayar pemeriksaan tetapi source kurang | operator meninjau report | Report tetap dugaan, paid tidak memberi rating/verified | 012 |
| SC-PLATFORM-OPERATIONS-011 — Urgent tanpa policy | report meminta ban darurat tanpa otoritas kontrol | moderator memproses | Tahan aksi bergantung; eskalasi sah, bukan urgent bypass | 013,029 |
| SC-PLATFORM-OPERATIONS-012 — Pembatasan scoped | policy/control/authority sah untuk resource tertentu | restriction efektif | Hanya scope sah terdampak; utang/accepted/kontrak tidak dibatalkan otomatis | 013,024 |
| SC-PLATFORM-OPERATIONS-013 — Reviewer konflik | penilai awal juga diminta memutus banding sendiri | standing banding sah | Penggantian sesuai policy; bila tiada reviewer pending | 014 |
| SC-PLATFORM-OPERATIONS-014 — Restore dan grant terminal | restriction dicabut tetapi grant lama dicabut terpisah | resource diakses | Restore bukan pemulihan grant; akses tetap dievaluasi | 015 |
| SC-PLATFORM-OPERATIONS-015 — Admin terakhir | akun bernama mirip meminta takeover organisasi | operasi review | Identity proof/pemeriksa sah diperlukan; tidak mengangkat pemohon otomatis | 018 |
| SC-PLATFORM-OPERATIONS-016 — Eskalasi tak dijawab | owner tujuan belum ack atau kehilangan hak | kasus menunggu | Pending/aging/owner-gap tampak; bukan resolved | 016,030 |
| SC-PLATFORM-OPERATIONS-017 — Incident dan kontrak | aplikasi pulih setelah incident | teknologi memberi recovery evidence | Support recovery berbeda penyelesaian sengketa mutu atau liability | 017 |
| SC-PLATFORM-OPERATIONS-018 — SLA belum disahkan | customer menunggu informasi | operator memilih waiting | Tidak otomatis menghentikan clock atau menjanjikan target angka | 019 |
| SC-PLATFORM-OPERATIONS-019 — Close dan keberatan | workaround dicatat tetapi pelanggan masih punya masalah | close lalu keberatan diajukan | Closure administratif terpisah, follow-up tertaut; no default acceptance hasil | 020,021 |
| SC-PLATFORM-OPERATIONS-020 — Effort unknown | work dilakukan bersama dengan interval overlap dan rate kosong | laporan biaya dibuat | Label effort/basis dan coverage; unknown bukan0, tidak double-count atau invoice otomatis | 022,023,028 |
| SC-PLATFORM-OPERATIONS-021 — Retry unknown | save tindakan kehilangan respons | operator menekan ulang | Reconcile logical ID/source sebelum retry; tiada efek domain ganda | 024 |
| SC-PLATFORM-OPERATIONS-022 — Revoke saat delivery | hak file dicabut setelah export diminta | hasil akan diserahkan | Recheck menahan file, notifikasi aman; case close tidak melegalkan export | 025,026 |
| SC-PLATFORM-OPERATIONS-023 — Metrik bukan sukses | satu proyek punya banyak case closed | NSM dan activation dihitung | Sumber BP-16 unique collaboration, bukan ticket count; denominator0 undefined | 027,028 |
| SC-PLATFORM-OPERATIONS-024 — Otomasi tanpa fase | AI diusulkan memutus banding dan refund | aksi diminta pada MVP | Ditahan sesuai fase/otoritas; operator tak mengubah source finance/Trust | 029,011 |

## 9. Keputusan dan kontrak lintas modul
- DEC-039 (produk/operasi/teknologi/customer success): minimum intake, taxonomy, prioritas/clock, owner/kapasitas/handoff, closure/reopen/escalation dan perangkapan fungsi. Rekomendasi satu owner, clock eksplisit, bantuan tidak mengubah source outcome domain.
- DEC-040 (Trust/Identity/pemilik data/operasi): report/standing/bukti/reviewer conflict, restriction darurat yang sah, banding/pemulihan, publikasi/redaksi/retensi. Rekomendasi scope/source berjejak, pemisahan reviewer sesuai policy, urgent bukan bypass dan restore bukan auto-grant.
- DEC-041 (finance/operasi/Insights/produk): aktivitas/effort-unit/overlap/joint work/rate/allocation, meaningful response, kohor dan mutu/automation gates. Rekomendasi actual-estimate-unknown terpisah, unknown bukan0; efisiensi bukan close cepat tanpa hasil.

Keputusan ini diperinci di register; semua OPEN, rekomendasi bukan approval. Integrations/events/quality/access-data/delivery masih planned. Turunan fitur tidak mengubah BR sumber Identity/Trust/Commercial. Kontrak sumber: Identity current authority; Opportunity/Join seleksi/partisipasi; Agreement/Acceptance terms/putusan; Trust evidence/moderation/banding; Commercial uang/entitlement; Workspace/Orchestration task/readiness; Operations koordinasi; Insights agregasi berizin. Incident/help/admin/case bukan kuasa menulis seluruh domain. Sesi41 dan43–45 tetap untuk pendalaman/rekonsiliasi/audit, keseluruhan belum siap ditinjau final.

## Pendalaman41 —17 November2026
[Review lengkap](../00-governance/reviews/41-platform-operations.md):66 baris review/10 area,12 fixture dan5 gap,ownership/case/authority/moderasi/escalation/closure/effort/metrics. Baseline BR/FEAT/AC tidak diubah;semua reviewed-design/not-run,bukan actual software tests/approval.
Assignment/owner/perangkapan fungsi bukan resource grant ataubusiness mandate. Intake gap bukan laporan palsu/terbukti,duplicate case links tidakmerge hak source,close administratif tidak menutup kewajiban domain. Urgent bukan bypass,banding/recovery perlu standing/eligible reviewer/Identity proof;liftrestriction tidak revive terminalgrants. Activity/active labor/elapsed/joint overlap/case refs/rate allocation danactual-estimate-unknown terpisah;missing bukan0,closecount bukan activation/NSM.
Source effect/projection/delivery/current rights dipisah;unknown source/audit reconcile memakai logical action/current revision sebelum retry. Denominator0 undefined,source filtered/unknown bukan0 atautotal network. Policy minimum/phase belum ada menahan aksi bergantung,tanpa SLA/retention/harga/weights/legalbasis/model/vendor/partner rekaan.
DEC039–041 terkait dansemua44 keputusan tetap OPEN. Pendalaman draf selesai setelahsave/verify;next42 Insights,sesi43–45 danpersetujuan pemilik tetap perlu.
