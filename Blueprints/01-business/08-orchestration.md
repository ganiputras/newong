# BUS-ORCHESTRATION — Dependensi, dampak dan koordinasi lintas pihak

## Contoh alur bisnis

Tim B baru dapat mulai pengujian setelah A menyerahkan data contoh dengan izin pakai yang sesuai.

**Langkah kerja.** Koordinator mencatat syarat, sumber masukan, versi dan penerima. Setelah ada tanda terima, periksa kecocokan versi dan izin. Bila masukan terlambat, teruskan hambatan kepada pemiliknya.

**Hasil yang diperiksa.** B dapat melihat apakah syarat mulai sudah terpenuhi. Pemeriksaan mutu hasil akhir tetap dilakukan ketika hasil diajukan.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/08-orchestration.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-ORCHESTRATION |
| Status | review-ready sebagai draf bisnis sesi15, diperbarui rujukan fitur sesi16; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | 13 November 2026, WIB |
| Sumber arah | [Blueprint](../Business_Orchestration_Network.md) BP-06 §6.4; BP-07/09/11/12/13/16/17; konteks BP-01/02/03/04/08/14/18/19/20 |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | 5cea5338a560c04cac4914b8870302e7683e89fc |
| Dependensi aktual | [Agreement](../02-features/05-agreement.md), [Workspace](../02-features/06-workspace.md), [bisnis Acceptance](07-acceptance.md), [fitur Acceptance](../02-features/07-acceptance.md); Identity/Join menguasai mandat dan akses |
| Fase | P1 dependensi sederhana/serah terima berpersetujuan; P2 pendalaman perubahan/peringatan; roadmap fase4 workflow/SLA/integrasi, fase5 intelijen/otomasi terbatas |
| Isi | 26 BR/20 skenario bisnis tetap;10 fitur/66 AC nyata tersedia pada sesi16, seluruh AC belum dieksekusi |
| Keputusan OPEN | DEC-030/031/032 dan DEC-006/007/008/009/020/023/026/027/028/029 pada [decisions](../00-governance/decisions.md) |

## 1. Tujuan dan batas
Membantu koordinator dan peserta melihat pekerjaan yang bergantung pada pihak lain, kapan input dapat digunakan, apa yang terhambat, siapa menindaklanjuti dan bagaimana perubahan disetujui. Nilai bisnisnya adalah koordinasi yang dapat ditelusuri; penghematan waktu/biaya belum terbukti tanpa pilot.

**B** adalah arah eksplisit blueprint; **U** adalah detail turunan untuk ditinjau; **A** adalah ilustrasi/asumsi, bukan data pelanggan. B: dependensi disepakati, pihak terdampak mengetahui hambatan/owner/tindak lanjut, perubahan dan otomasi tunduk kewenangan. U: nama status, bentuk record, aturan evaluasi, guard dan skenario di bawah. Tidak ada keputusan pemilik baru; seluruh DEC tetap OPEN. Dokumen ini bukan perubahan blueprint, penetapan angka SLA, legal review, jaminan integrasi atau pelaksanaan tes aplikasi.

P1 tidak memerlukan scheduler kompleks atau AI. Penilaian sumber tidak mengubah sumber itu: task selesai, hasil diterima, penggunaan input diizinkan, kewajiban komersial dan pembayaran tetap berbeda. Pihak pembayar langganan mengikuti arah BP-14 perusahaan koordinator; penerima manfaat juga mitra/profesional yang mengoordinasikan pekerjaannya. Harga/paket/entitlement tidak ditetapkan di modul ini.

## 2. Aktor dan kewenangan
| Aktor | Tanggung jawab / hak bersyarat | Batas |
|---|---|---|
| Koordinator kolaborasi | Mengusulkan relasi, meninjau dampak, menugaskan tindak lanjut dan mengajukan perubahan sesuai mandat/grant | Bukan otomatis penandatangan semua pihak atau penerima semua hasil |
| Primary/penanggung jawab paket asal | Menjelaskan kondisi input, memperbarui sumber pelaksanaan, memperbaiki hambatan miliknya | Task done bukan acceptance; tidak memberi grant pihak lain sendiri |
| Pemilik aktivitas penerus/penerima input | Menentukan kebutuhan penggunaan, mengonfirmasi receipt sesuai kewenangan, menyampaikan dampak | Receipt bukan putusan mutu hasil kecuali mandat/objek putusan memang sesuai |
| Pemberi penerimaan hasil | Menilai/menetapkan putusan di Acceptance pada scope/versi yang sah | Reviewer/rekomendasi berbeda dari authority putusan; graph tidak menambah mandat |
| Wakil organisasi / profesional independen | Bertindak untuk party dalam scope mandat dan partisipasi sah | Membership, partisipasi, mandat dan project/resource grant diperiksa terpisah |
| Pemilik informasi dan pengelola akses | Menetapkan tujuan/pemirsa dan grant sesuai kewenangan | Efek turunan/ekspor tidak boleh mengabaikan hak child atau persetujuan reuse |
| Support/operasi platform | Membantu struktur, mencatat kasus, merekonsiliasi masalah aplikasi pada scope bantuan | Tidak mengubah komitmen, menerima mutu, memutus sengketa atau menghubungi pihak luar tanpa instruksi |
| Pemilik rule/teknologi | Menyiapkan usulan aturan/guard dan pemulihan teknis sesuai fase | Enable rule tidak menggantikan persetujuan bisnis; vendor/API belum dipilih |

Pemilik fungsi yang perlu memberi keputusan adalah produk/bisnis bersama pihak terdampak untuk DEC-030/031, dan pemilik akses/teknologi/operasi bersama pemilik domain tindakan untuk DEC-032. Nama individu, kuorum dan batas tindakan masih perlu ditetapkan.

## 3. Istilah, masukan dan keluaran
| Istilah / objek | Input minimum dan sumber | Output / batas validasi |
|---|---|---|
| Dependency edge | Scope kolaborasi/proyek, from/to activity/result/unit/version, owner pihak, tujuan input, condition, agreement/baseline revision, status, authority | Relasi teridentifikasi; referensi harus ada, scope/versi cocok, bukan self-loop; minimum final DEC-030 |
| Input assessment | Edge effective, sumber Workspace receipt/status dan Acceptance decision jika disyaratkan, izin penggunaan, required policy, cutoff | ready/not-ready/needs-assessment dengan alasan dan coverage; status turunan tidak menulis putusan sumber |
| Schedule basis | Baseline/versi efektif, rencana lokal/forecast/aktual, zona/kalender dan asumsi jika ada | Risiko/overdue/dampak berlabel; tidak menciptakan kalender/durasi default |
| Blocker case | Relasi/scope, reason, sumber/bukti, owner, aksi/tindak lanjut, status/riwayat | Catatan koordinasi dan rujukan modul; satu kasus tidak otomatis menutup kasus domain lain |
| Alert episode | Kondisi/edge/versi, reason, penerima berhak, jejak pengiriman dan respons | queued/sent/failed berbeda open/acknowledged/resolved; dedup/policy DEC-031 |
| SLA basis/assessment | Ketentuan yang disepakati, clock/threshold/calendar/exclusions, versi dan evidence | assessed/unassessable/disputed beserta hasil sesuai rule; tidak ada target numerik di sini |
| Automation rule/attempt | Action/scope/versi, owner, persetujuan, guard, input sumber, logical action ID, hasil diketahui/unknown | Jejak simulasi/izin/percobaan/rekonsiliasi; tersedia sesuai fase, bukan API aktif yang diklaim |
| Change proposal | Diff versi lama/baru, dampak/required parties/approval, alasan dan effective source | Pending/rejected/effective terpisah; source of truth Agreement |
| Manual assistance | Case, actor/party/scope/penugasan, sumber, hasil/gap, durasi actual/estimate/unknown | Bukti bantuan dan biaya hanya jika dasarnya benar tersedia |

Prasyarat: partisipasi/akses/otoritas sesuai tindakan, sumber paket dan baseline yang relevan tersedia, kondisi/pihak pengesah diketahui untuk aktivasi. Ruang persiapan boleh merekam gap/usul sesuai kebijakan domain; belum boleh mengaku ready/effective. Pemicu: pembentukan edge, perubahan sumber/versi/akses/jadwal, evaluasi pada cutoff, keluhan atau permintaan perubahan. Akhir satu proses adalah assessment/case/disposisi yang tercatat; bukan otomatis akhir proyek atau settlement.

## 4. Proses normal dan handoff
1. Koordinator bersama owner asal/penerus mengidentifikasi kebutuhan input serta kondisi dan versi penggunaannya. Mereka menautkan dasar kesepakatan dan otoritas; sumber privat hanya dibagikan sesuai tujuan.
2. Pengelola berwenang memeriksa scope, referensi, kondisi, kelengkapan, hak dan graph. Relasi proposed menjadi effective hanya dengan basis sah; kebutuhan perubahan komitmen dirujuk ke Agreement.
3. Pelaksana memperbarui pekerjaan/dokumen/hasil di Workspace. Penerima input mencatat receipt sesuai scope; bila condition mensyaratkan mutu, gunakan decision Acceptance yang sah, bukan kesimpulan dari task done.
4. Evaluasi menyajikan status input per edge dan coverage gabungannya. Data unknown atau izin/gate kurang terlihat aman, tidak diisi optimistis.
5. Pada risiko/overdue, koordinator melihat jalur berizin dan menunjuk owner kasus. P1 follow-up dapat manual; peringatan lengkap/escalation/SLA engine mengikuti tahap produk.
6. Para pihak menilai alternatif: menunggu, memperbaiki, mengganti input/peserta atau mengusulkan perubahan. Perubahan yang belum efektif tetap proyeksi; graf tidak memindahkan jadwal komitmen sendiri.
7. Bukti pemulihan diproduksi pemilik sumber; assessment diperbarui. Ack alert bukan resolusi; resolving blocker tidak sama dengan putusan mutu.
8. Saat pause/cancel/close/archive, pemilik domain menentukan disposisi kasus/relasi/rule/kewajiban. Histori/ekspor/izin reuse tetap dikendalikan. Sukses BP-16 berasal dari kolaborasi selesai dan hasil dikonfirmasi, bukan banyaknya edge hijau.

## 5. Lifecycle terpisah (U, menunggu keputusan kebijakan)
| Objek / asal | Pemicu / aktor dan syarat | Tujuan / efek |
|---|---|---|
| Edge proposed | Pihak berwenang mengesahkan condition/basis, valid graph dan akses | effective; mulai dipakai menilai input, tanpa memberi grant |
| Edge effective | Usul perubahan ditinjau pihak terdampak | Tetap effective versi lama selama pending; revisi baru effective hanya setelah sumber sah |
| Edge effective | Retire/pause sesuai disposisi berwenang | paused/retired; jejak dan kewajiban domain tetap |
| Edge paused/retired | Permintaan restore dengan sumber/hak/basis diperiksa | effective revisi sah atau tetap gap; tidak otomatis bangun rule lama |
| Assessment needs-assessment/not-ready | Sumber/kondisi/izin wajib menjadi lengkap | ready pada scope/cutoff tertentu; bukan acceptance/pay |
| Assessment ready | Revoke, koreksi versi, rework atau sumber invalid | not-ready/needs-assessment sesuai sebab; pemilik menilai dampak, tanpa rollback hasil otomatis |
| Case open | Owner menerima tugas tindak lanjut | in-progress; tidak menandakan input pulih |
| Case in-progress | Bukti sumber pulih/disposisi sah dan pemeriksa berwenang | resolved/cancelled beralasan; reopen tertaut jika kondisi berulang |
| Alert open | Penerima sah acknowledge | acknowledged, kondisi underlying tetap |
| Alert acknowledged/open | Bukti pemulihan kondisi atau disposisi sah | resolved/superseded beralasan; bukan delivery status |
| Delivery queued | Kanal mengonfirmasi kirim atau gagal; hak diperiksa ulang | sent/failed; tidak membuktikan dibaca/ditindak/applied |
| SLA assessment pending | Rule/clock/bukti lengkap atau belum cukup | assessed/unassessable/disputed; hasil tidak otomatis penalti |
| Rule proposed | Simulasi, persetujuan/action allowlist/guard disahkan sesuai fase | enabled versi tertentu; tanpa izin tidak aktif |
| Rule enabled | Owner berwenang pause/disable atau guard gagal | paused/disabled/held; tidak menghapus hasil historis |
| Attempt queued/running | Hasil sumber terkonfirmasi, gagal pasti, atau konfirmasi hilang | applied/failed/unknown; unknown direkonsiliasi sebelum retry |

Status draft di atas adalah vocabulary U, bukan enum API final. Transactional ordering lintas modul tidak dijanjikan. Revocation memblokir tindakan berikutnya meski proyeksi lama belum berubah. Saat race perubahan sumber, periksa versi terbaru, catat konflik dan minta keputusan yang relevan.

## 6. Aturan bisnis
Seluruh detail berikut U yang menurunkan B pada kolom sumber; pengecualian memerlukan sumber/otoritas sah, tidak memberi jalan bypass diam-diam. Rujukan fitur kini menunjuk spesifikasi nyata sesi16; isi26 BR tidak diubah.
| ID | Fokus / sumber | Ketentuan, alasan dan batas | Pengecualian / owner keputusan | Alokasi fitur |
|---|---|---|---|---|
| BR-ORCHESTRATION-001 | Kepemilikan proses; BP-06/07/09 | Orchestration merangkum dependensi dan mengoordinasikan tindak lanjut; perubahan komitmen tetap Agreement, pelaksanaan Workspace, putusan mutu Acceptance, mandat/grant Identity/Join. Tidak ada status orkestrasi yang menggantikan status sumber. | Koordinator meminta koreksi kepada pemilik sumber; support tidak memberi persetujuan substansi. | 001 |
| BR-ORCHESTRATION-002 | Identitas relasi; BP-06/07/11 | Setiap dependensi mencatat ID stabil, kolaborasi/proyek, aktivitas atau hasil asal dan tujuan beserta unit/versi, pemilik kedua sisi, kebutuhan input, tujuan penggunaan, sumber kesepakatan dan revisi. Relasi lintas proyek perlu dasar pembagian dan hak masing-masing. | Referensi hilang atau versi tak diketahui ditandai gap, bukan dibuat cocok dari nama mirip. | 001 |
| BR-ORCHESTRATION-003 | Otoritas dan akses; BP-08/12 | Mencatat/mengaktifkan/mengubah relasi memerlukan mandat tindakan dan grant sumber/tujuan yang masih berlaku. Membership organisasi, undangan, assignment, admin dan simpul graph tidak otomatis memberikan akses proyek atau dokumen. | Pihak independen D memakai identitas/mandat sendiri; support hanya scope bantuan yang diizinkan. | 002 |
| BR-ORCHESTRATION-004 | Kondisi disepakati; BP-06/09/13 | Relasi proposed belum menjadi dasar operasional effective. Kondisi input dan pihak yang mengesahkannya harus eksplisit pada baseline/versi sah: misalnya input tersedia dengan receipt atau hasil versi tertentu telah accepted; perubahan kondisi mengikuti persetujuan pihak terdampak. | Unknown authority/condition menahan aktivasi; tidak menganggap diam atau klik koordinator sebagai konsensus. | 001 |
| BR-ORCHESTRATION-005 | Kesiapan per dimensi; BP-06/09/13 | Work done, submission ack, input receipt, quality accepted, readiness penerus, dan pembayaran adalah dimensi berbeda. Ready hanya bila kondisi relasi efektif dipenuhi sumber sah dan syarat pemakaian/akses berlaku. | Input boleh ready sebelum quality acceptance hanya bila kondisi penggunaan itu memang disepakati; accepted tanpa izin pakai belum membuktikan ready. | 003 |
| BR-ORCHESTRATION-006 | Gabungan input dan unknown; BP-06/11 | Evaluasi readiness menyebut relasi wajib/opsional/alternatif, unit, kondisi dan coverage. Semua input wajib yang telah ditetapkan harus terpenuhi; kebijakan alternatif/hard-soft yang belum diputus tidak boleh diinferensikan. Unknown berbeda blocked dan ready. | Sumber unavailable, input baru belum diklasifikasi atau policy gabungan kosong menghasilkan needs-assessment dengan gap; tidak diasumsikan semua lengkap. | 003 |
| BR-ORCHESTRATION-007 | Validitas graph; BP-06/07 | Tolak self-dependency dan relasi yang membentuk siklus pada graph prasyarat yang dipakai mengevaluasi readiness. Tampilkan konflik hanya kepada pemirsa sah; pembetulan oleh pihak pemilik relasi tetap tercatat. | Loop umpan balik bisnis dapat dimodelkan sebagai iterasi/versi terpisah yang disepakati; jangan menghapus edge diam-diam atau mengklaim urutan eksekusi sah saat siklus belum terurai. | 002 |
| BR-ORCHESTRATION-008 | Waktu dan komitmen; BP-06/09 | Bedakan baseline jadwal yang disepakati, rencana lokal, forecast dan aktual, masing-masing dengan zona/versi/sumber. Prediksi pergeseran bukan perubahan komitmen; perubahan jadwal yang memengaruhi pihak lain melalui Agreement. | Kalender/durasi/lead time tidak tersedia berarti estimasi belum dapat dihitung, bukan memakai angka baku rekaan. | 004 |
| BR-ORCHESTRATION-009 | Deteksi keterlambatan; BP-06/11 | Bandingkan kondisi hasil aktual dengan batas waktu pada sumber efektif dan cutoff yang dinyatakan. Bedakan actual overdue, forecast risk, tidak dinilai, paused dan cancelled; sumber lama tidak cukup untuk klaim kondisi terkini. | Batas tepat T dan pause mengikuti kebijakan eksplisit; belum ada policy berarti belum dinilai, bukan otomatis breach. | 004 |
| BR-ORCHESTRATION-010 | Dampak yang dapat dijelaskan; BP-06/11/12 | Tunjukkan jalur dependensi efektif, aktivitas terdampak, pemilik tindak lanjut, sumber/versi, cutoff dan asumsi. Jalur memungkinkan dampak tidak membuktikan sebab tunggal, kesalahan peserta, nilai kerugian atau penalti. | Bagian jalur privat diringkas hanya jika izin mengizinkan ringkasan; jika tidak, tampilkan gap aman tanpa membocorkan identitas/metadata privat. | 004 |
| BR-ORCHESTRATION-011 | Kasus hambatan; BP-06/11/12 | Kasus blocker memiliki ID, scope/relasi, alasan terstruktur, bukti sah, owner tindak lanjut, status dan riwayat. Pisahkan input belum tersedia, mutu/rework, konflik kesepakatan, hak akses, data unknown dan gangguan aplikasi. | Koordinator menugaskan follow-up, pemilik sumber memperbaiki substansi; penyelesaian tiket support tidak otomatis menyelesaikan blocker bisnis. | 005 |
| BR-ORCHESTRATION-012 | Episode peringatan; BP-06/13 | Peringatan terkait episode kondisi/relasi/versi dan alasan; kejadian sumber berulang memperbarui episode yang sama agar tidak menggandakan follow-up. Kondisi kembali bermasalah setelah pulih dapat menjadi episode baru tertaut. | Kunci dedup, pembukaan ulang dan jendela penggabungan perlu kebijakan DEC-031; tidak membuat frekuensi notifikasi produksi. | 006 |
| BR-ORCHESTRATION-013 | Penerima dan pengiriman; BP-06/12 | Penerima peringatan dipilih berdasarkan dampak, peran dan hak efektif saat pengiriman serta saat membuka konten. Status queued/sent/failed delivery terpisah dari kondisi bisnis dan respons penerima. | Grant revoked sebelum delivery menahan isi privat; kegagalan kanal tercatat dan ditangani sesuai jalur yang diizinkan, tanpa beralih ke kontak luar otomatis. | 006 |
| BR-ORCHESTRATION-014 | Respons dan eskalasi; BP-06/12/19 | Acknowledge berarti mengetahui peringatan, bukan input sudah ready atau masalah selesai. Resolusi memakai bukti pemulihan kondisi sumber; eskalasi, suppression, quiet period dan pengingat mengikuti pemilik/kanal/aturan yang disepakati. | Snooze tidak mengubah komitmen atau menghentikan clock SLA kecuali ada ketentuan sah; tanpa policy eskalasi tetap follow-up manual tercatat. | 006 |
| BR-ORCHESTRATION-015 | Dasar SLA; BP-06/09/17 | SLA bisnis memakai ketentuan pihak yang disepakati: scope/versi, kewajiban, ukuran, pemicu start/stop/pause, kalender/zona, batas, pengecualian, sumber bukti dan owner penilaian. Pisahkan dari target keandalan teknis platform. | Tidak ada angka SLA/kalender default yang disahkan di sesi ini; record ketentuan P1 tidak berarti mesin SLA tersedia. | 007 |
| BR-ORCHESTRATION-016 | Penilaian SLA; BP-06/09/17 | Hasil SLA menyebut aturan/versi, interval yang dinilai, bukti dan coverage; unknown/incomplete tidak dianggap compliant atau breach. Keberatan/koreksi mengikuti para pihak dengan riwayat. | Jam lewat tidak menerima hasil, memutus sengketa, memberi skor universal, memotong pembayaran atau menetapkan tanggung jawab hukum otomatis. | 007 |
| BR-ORCHESTRATION-017 | Perubahan dan dampaknya; BP-06/09 | Usulan perubahan menyajikan diff relasi/kondisi/jadwal, pihak terdampak dan kondisi pending versus effective. Hanya sumber persetujuan sah mengaktifkan perubahan; re-evaluasi memakai versi efektif baru tanpa menulis ulang sejarah. | Penolakan atau approval parsial tidak memberlakukan seluruh usul. Race versi harus dibaca ulang dan direkonsiliasi sebelum menerapkan. | 008 |
| BR-ORCHESTRATION-018 | Koreksi hasil dan rework; BP-06/09/11 | Rework, resubmission, correction atau supersession dari Acceptance/Workspace memicu evaluasi input/versi dan dampak ke penerus; hasil v1 tidak otomatis diganti v2 tanpa basis penggunaan yang tepat. | Jangan menghapus receipt/keputusan historis, membuka ulang seluruh pekerjaan atau membatalkan hasil penerus otomatis; pihak berwenang menilai dampak aktual. | 003,008 |
| BR-ORCHESTRATION-019 | Keluar dan pencabutan; BP-08/12 | Pisahkan pergantian orang wakil, perubahan party dan penarikan grant/mandat. Revocation berlaku pada tindakan berikutnya tanpa menunggu graph dihitung ulang; kewajiban, bukti historis dan owner tindak lanjut direkonsiliasi. | Pengganti tidak mewarisi grant/mandat karena nama/peran sama; Join dan Agreement menentukan transisi partisipasi/komitmen. | 005,008 |
| BR-ORCHESTRATION-020 | Batas otomasi; BP-06/13/17 | Aturan otomasi punya scope, versi, pemilik, tindakan allowlist, input/basis, guard kewenangan, persetujuan, cara pause/disable dan jejak simulasi. Enable rule bukan izin permanen melewati otoritas tindakan. | P1 sederhana/manual; pendalaman workflow/SLA/integrasi fase orkestrasi, AI/otomasi intelijen fase5. Tidak ada auto-accept/pay/ubah komitmen atau AI wajib MVP. | 009 |
| BR-ORCHESTRATION-021 | Percobaan dan pemulihan; BP-06/12/17 | Identitas aksi logis, target/versi, rule/actor, waktu, otoritas dan hasil harus dapat direkonsiliasi. Accepted/queued/running bukan applied; failed dan unknown berbeda. Retry unknown memeriksa sumber dahulu agar tidak menggandakan efek. | Pencabutan/race versi menahan aksi; compensation yang memengaruhi bisnis kembali ke persetujuan pemilik domain, bukan rollback uang/keputusan otomatis. | 009,010 |
| BR-ORCHESTRATION-022 | Sumber dan integrasi; BP-06/12/17 | Proyeksi menyimpan sumber/versi, urutan, cutoff dan coverage; duplicate/stale tidak menurunkan versi sah. Event bukan otoritas baru. Integrasi unavailable menimbulkan gap yang terlihat, bukan success/ready palsu. | API/vendor/broker belum dipilih atau dinyatakan tersedia; kontrak konseptual tidak menjamin transaksi lintas modul atomik. | 009 |
| BR-ORCHESTRATION-023 | Pause dan penutupan; BP-09/12 | Pause/cancel/close/archive mengikuti scope dan sumber berwenang; retiring edge/rule menghentikan evaluasi/aksi mendatang sesuai aturan, tidak membatalkan kontrak atau mengubah accepted/paid. Restore perlu evaluasi sumber/hak/policy terbaru. | Kasus, kewajiban dan pengiriman pending harus punya disposisi/owner; archived bukan bukti sukses atau izin memulai ulang otomasi. | 008,010 |
| BR-ORCHESTRATION-024 | Privasi dan histori; BP-07/12/18 | Graph, turunan dampak, audit, ekspor dan catatan bantuan mengikuti hak resource/tujuan/versi. Hak melihat proyek tidak selalu hak melihat semua child/biaya/pihak lain. Publikasi/penggunaan ulang bukti memerlukan izin tersendiri. | Audit dapat mencatat penolakan secara aman tanpa membuka payload rahasia. Retensi/redaksi/ekspor mengikuti DEC-007/015/032, belum ada angka retensi disahkan. | 002,010 |
| BR-ORCHESTRATION-025 | Operasi manual; BP-12/19 | Bantuan memiliki case, scope, penugasan, actor/party, mandat bila relevan, sumber, tindakan, alasan, hasil/gap dan durasi actual/estimate/unknown. Dukungan aplikasi dan sengketa mutu/terms disalurkan ke pemilik berbeda. | Support membantu struktur/rekonsiliasi, bukan mengarang keputusan pihak. Biaya hanya dicatat jika basis nyata tersedia; tanpa kontak pihak luar atau wawancara fiktif. | 010 |
| BR-ORCHESTRATION-026 | Metrik dan batas klaim; BP-12/16/20 | Setiap metrik menyatakan definisi/versi, unit/kohor, periode/zona/cutoff, source coverage, numerator/denominator, exclusions dan unknown. Pembilang tidak berasal dari alert ack/edge ready sebagai pengganti kolaborasi berhasil. | Denominator nol tidak terdefinisi; BP-16 hanya kolaborasi lintas pihak selesai dan hasil dikonfirmasi sumber sah, dihitung unik, bukan per edge/hasil/versi/alert. | 010 |

## 7. Alternatif, kegagalan dan operasi manual
| Keadaan | Tindak lanjut dan pemilik | Jejak / pemulihan / batas |
|---|---|---|
| Input belum tersedia atau rework | Owner sumber memperbaiki; owner penerus menilai dampak; koordinator menata follow-up | Versi/gap/alasan; no auto-accept atau mengubah baseline |
| Input alternatif belum disepakati | Pihak terdampak menetapkan condition/approval melalui dasar yang tepat | Usul tetap pending; biaya/jadwal tak diasumsikan sama |
| Data/akses tidak tersedia | Pemilik akses/sumber menilai izin atau gangguan; UI ringkasan hanya sebatas hak | Unknown bukan zero/ready; jangan membocorkan nama/payload privat |
| Relasi siklik/ref hilang | Owner relasi mengoreksi model dan pihak mengesahkan bila komitmen berubah | Tahan aktivasi; jangan silently drop edge agar jadwal tampak sah |
| Event duplicate/stale/terbalik | Teknologi/support merekonsiliasi sumber dan versi | ID aksi/versi/cutoff, hasil unknown ditahan; no efek ganda |
| Delivery gagal atau penerima keluar | Owner kasus meninjau penerima berhak dan kanal yang disetujui | Delivery gagal bukan bisnis gagal; tidak menghubungi pihak luar otomatis |
| SLA diperselisihkan | Pihak sesuai jalur sengketa/keberatan meninjau rule/bukti/clock | Nilai sebelum/sesudah koreksi dan alasan; tidak menetapkan kesalahan hukum |
| Automation guard gagal/unknown | Tahan/pause, rekonsiliasi sumber, owner tindakan memutus retry/disposisi | Catat intent/attempt/actual; compensation bisnis perlu kewenangan baru |
| Cancel/replace/close | Join/Agreement/Acceptance menetapkan substansi masing-masing | Disposisi kewajiban/owner/akses historis dan kasus terbuka eksplisit |

Catatan bantuan wajib membedakan apa yang diperiksa operator dan apa yang diputus pihak berwenang. Durasi/biaya unknown tidak diisi nol. Bukti audit minimum: actor/party/mandat dan scope, action/target/version, alasan, source/cutoff, before/after yang aman, logical action/attempt ID, outcome known/unknown, korelasi perubahan/approval dan waktu. Kegagalan pencatatan jejak keputusan tidak boleh disamarkan sebagai sukses; detail pemulihan konseptual direkonsiliasi di sesi27/43. Support boleh membantu navigasi/struktur pada scope izin, bukan mengganti penilai bisnis. Sesi ini tidak melakukan kontak luar/riset eksternal; keputusan konkret bersumber blueprint/repo, bukan temuan pelanggan.

## 8. Metrik dan kualitas bukti
| Ukuran | Definisi / sumber | Pencegahan klaim keliru |
|---|---|---|
| Readiness input | Edge effective dengan kondisi dinilai ready / edge effective applicable dalam kohor; sumber assessment/basis/izin | Laporkan unknown/not-ready/excluded dan coverage; bukan persentase mutu atau proyek selesai |
| Umur hambatan | Waktu dari start case/episode sah sampai cutoff/resolved sesuai clock definisi | Open belum resolved; pause/calendar/timezone harus dipilih; jangan mencampur umur case dan SLA |
| Dampak delay | Aktivitas penerus dengan jalur terdampak yang dapat dijelaskan; actual vs forecast terpisah | No double count per path, tidak membuktikan kesalahan/kerugian; bagian privat/unknown dinyatakan |
| Noise/respons peringatan | Episode unik, repeat events, delivery failures, ack interval dan resolution interval terpisah | Ack bukan resolution, dedup tidak menghapus bukti; target angka belum dipilih |
| Coverage SLA | Unit kewajiban assessed / applicable beserta compliant/breach/disputed/unknown menurut rule versi | Ketentuan tidak lengkap tidak disisihkan diam-diam agar hasil bagus; belum menetapkan target produksi |
| Mutu otomasi | Aksi logis confirmed applied / aksi eligible attempted, failed/unknown/reconciled ditampilkan | Retry tidak menambah sukses; hanya sesuai fase, simulasi bukan produksi |
| Beban operasi | Durasi actual/estimate/unknown dan biaya langsung dengan basis tersedia per case/org/proyek | Tanpa rate/harga/penghematan fiktif; unknown bukan gratis |
| Hasil kolaborasi | Referensi BP-16 dari sumber Acceptance/Agreement yang sah per collaboration ID | Edge/case/alert/versi tidak menambah North Star; belum ada data pilot |

Semua laporan menyebut definition_version, unit, kohor, jendela/zona, cutoff/coverage sumber dan exclusions. Denominator nol → tidak terdefinisi. Hasil tersaring hak hanya cakupan pemirsa, bukan total jaringan. Koreksi sumber memperbarui hasil tertaut tanpa memalsukan kejadian historis. Belum ada baseline/target atau hasil pengukuran pelanggan.

## 9. Risiko dan contoh ilustratif
| Risiko / asumsi | Bukti yang diperlukan / respons usulan |
|---|---|
| False-ready dari task done atau bukti lama | Condition per edge, receipt/decision/version dan hak pakai eksplisit; simulasi negatif sebelum build |
| Graph terlalu kompleks atau loop | P1 sederhana, periksa siklus, iterasi berversi; usability/pilot belum dilakukan |
| Alert fatigue / kebocoran turunan | Episode/penerima/kanal/quiet policy dan uji revocation; tidak memilih ambang frekuensi sekarang |
| Forecast dipakai menghukum pihak | Actual/forecast/source/assumptions jelas, perubahan/keberatan oleh otoritas sah |
| SLA kosong dianggap janji platform | Pisah kewajiban bisnis dan quality teknis; clock/batas belum disahkan → unassessable |
| Otomasi melampaui izin atau efek ganda | Allowlist/guard/current authority, pause, intent/attempt/reconcile; tanpa autonomous accept/pay |
| Bantuan manual menyembunyikan biaya | Case/durasi/basis biaya nyata; uji layanan manual dan biaya melalui pilot nanti |
| Kualitas data/ketentuan belum lengkap | Unknown dan owner gap terbuka; tidak mengarang wawancara/validasi/harga/legalitas |

**A — contoh BP-11, bukan pelanggan nyata.** A mengoordinasikan proyek; B menyediakan teknologi, C implementasi, D profesional keamanan. Paket teknologi B menjadi input implementasi C; hasil implementasi C menjadi input pemeriksaan D. Untuk ilustrasi, pihak menyepakati bahwa C boleh mulai dengan receipt teknologi versi v1 beserta hak pakai, sedangkan D memerlukan unit hasil implementasi yang diterima pada kriteria terkait. Pilihan condition ini A/U, bukan ketentuan universal blueprint.

B menandai pekerjaannya done tetapi v1 belum tersedia: C belum ready. Saat v1 dan receipt sah tersedia, C dapat ready sesuai condition walau status mutu akhir B masih terpisah. Bila B memperkirakan terlambat, A melihat jalur ke C/D, menugaskan follow-up dan mengusulkan perubahan; jadwal C/D tidak bergeser otomatis. Jika source B hilang, tampil unknown; jangan menyimpulkan B bersalah. Jika hasil C diminta rework, D dinilai ulang pada versi tepat tanpa membatalkan hasil historis. Semua pihak tetap memiliki akses terbatas; D independen tidak otomatis anggota A. SLA/pembayaran/Trust Score tidak disimpulkan dari edge siap atau alert selesai.

## 10. Skenario peninjauan bisnis
Skenario ini bukan AC aplikasi yang sudah ditulis/diuji. Tiap Given/When/Then berikut bersifat rancangan; fixture/otoritas/policy perlu disahkan untuk implementasi.
| ID | Kasus dan Given/When/Then | BR terkait |
|---|---|---|
| SC-ORCHESTRATION-001 | Kondisi input sah — Diberikan relasi efektif B→C mensyaratkan receipt input versi v1 dan hak pakai sah; Ketika receipt dicatat pemilik yang berwenang; Maka readiness input C dapat terpenuhi tanpa menyatakan mutu akhir B accepted atau pembayaran selesai. | 004,005 |
| SC-ORCHESTRATION-002 | Done belum ready — Diberikan syarat relasi adalah hasil accepted v1; Ketika B hanya menandai task done atau submission acknowledged; Maka prasyarat C tetap belum terpenuhi. | 005,006 |
| SC-ORCHESTRATION-003 | Admin tanpa grant — Diberikan admin organisasi belum memiliki grant proyek/mandat relasi; Ketika ia mencoba mengaktifkan edge atau membaca dokumen child; Maka tindakan ditolak tanpa menambah akses atau membocorkan sumber. | 003,024 |
| SC-ORCHESTRATION-004 | Relasi tanpa dasar — Diberikan usulan B→C tanpa kondisi dan otoritas pengesah; Ketika koordinator hendak mengaktifkannya; Maka gap ditampilkan dan usul belum efektif. | 001,002,004 |
| SC-ORCHESTRATION-005 | Alternatif belum dipilih — Diberikan input wajib A sudah terpenuhi dan input B belum diklasifikasi; Ketika readiness dinilai; Maka cakupan belum lengkap ditampilkan, tidak menebak OR/AND agar ready. | 006 |
| SC-ORCHESTRATION-006 | Siklus — Diberikan graph B→C→D; Ketika diusulkan D→B pada graph prasyarat yang sama; Maka konflik siklus ditolak/ditahan dengan jalur aman; iterasi baru memerlukan versi dan dasar terpisah. | 007,024 |
| SC-ORCHESTRATION-007 | Forecast bukan komitmen — Diberikan teknologi B diperkirakan terlambat dengan asumsi durasi yang dinyatakan; Ketika dampak ke C/D ditinjau; Maka forecast ditandai perkiraan dan baseline para pihak tetap sampai perubahan sah efektif. | 008,010,017 |
| SC-ORCHESTRATION-008 | Aktual unknown — Diberikan sumber status B tidak tersedia pada cutoff; Ketika deadline evaluasi lewat; Maka keadaan unknown/coverage ditampilkan, tanpa klaim B sudah ready, pasti breach atau pasti penyebab delay. | 009,010,022 |
| SC-ORCHESTRATION-009 | Blocker berbeda domain — Diberikan C tak bisa membuka input karena grant dicabut; Ketika support menyelesaikan gangguan aplikasi lain; Maka blocker akses C tidak ditutup sebagai selesai mutu dan owner yang tepat tetap ditunjuk. | 011,019,025 |
| SC-ORCHESTRATION-010 | Dedup dan ack — Diberikan episode terlambat B sudah memiliki alert; Ketika event sama diulang lalu koordinator acknowledge; Maka episode tidak menggandakan hitungan dan kondisi sumber tetap blocked sampai bukti pemulihan. | 012,014,026 |
| SC-ORCHESTRATION-011 | Grant berubah saat kirim — Diberikan alert antre untuk anggota yang grant-nya dicabut; Ketika delivery diproses; Maka konten privat ditahan; status pengiriman dan kondisi bisnis tidak dicampur. | 003,013,019 |
| SC-ORCHESTRATION-012 | SLA belum lengkap — Diberikan ketentuan menyebut kewajiban tetapi kalender/start/pause belum disepakati; Ketika penilaian diminta; Maka hasil belum dapat dinilai, bukan memilih nilai SLA atau menyatakan patuh/breach. | 015,016 |
| SC-ORCHESTRATION-013 | SLA bukan uang — Diberikan clock bisnis sah melampaui batas menurut aturan yang disepakati; Ketika hasil penilaian dicatat; Maka bukti/versi/keberatan tersedia tanpa auto-accept, penalti, transfer dana atau putusan hukum. | 015,016 |
| SC-ORCHESTRATION-014 | Perubahan ditolak — Diberikan perubahan jadwal pending memengaruhi C dan D; Ketika salah satu persetujuan wajib belum sah/ditolak; Maka baseline lama tetap dan proyeksi pending dibedakan dari effective. | 017,008 |
| SC-ORCHESTRATION-015 | Hasil dikoreksi — Diberikan C memakai v1 dengan dasar sah dan Acceptance menerbitkan koreksi v2; Ketika perubahan diterima proyeksi; Maka pemilik dampak menilai kebutuhan rework C/D tanpa menghapus histori v1 atau reopen otomatis. | 018,005 |
| SC-ORCHESTRATION-016 | Pergantian peserta — Diberikan wakil B diganti orang baru; Ketika mapping owner diperbarui; Maka histori pihak/kewajiban tetap dan grant/mandat orang baru harus diperiksa tersendiri. | 019,003 |
| SC-ORCHESTRATION-017 | Retry unknown — Diberikan percobaan aksi terotorisasi kehilangan konfirmasi; Ketika retry diminta; Maka rekonsiliasi sumber mendahului pengulangan; queued/ack bukan applied, dan revoke sebelum commit menahan aksi. | 020,021,022 |
| SC-ORCHESTRATION-018 | Retire dan restore — Diberikan edge/rule dipause lalu kolaborasi diarsip; Ketika restore diminta; Maka hak/baseline/gap dievaluasi lagi, tidak menghidupkan rule/utang/kontrak atau mengklaim kolaborasi sukses otomatis. | 023,020,001 |
| SC-ORCHESTRATION-019 | Ekspor dan bantuan — Diberikan koordinator boleh melihat ringkasan tetapi bukan bukti privat B; Ketika meminta ekspor dan bantuan; Maka keluaran mengikuti hak tujuan, dukungan mencatat scope/hasil/durasi unknown bila tidak diukur tanpa mengarang biaya. | 024,025 |
| SC-ORCHESTRATION-020 | Metrik nol dan unik — Diberikan cohort kosong atau satu kolaborasi memiliki banyak edge/episode; Ketika laporan dibentuk; Maka denominator nol tidak terdefinisi dan hitungan kolaborasi berhasil hanya dari sumber hasil sah, bukan jumlah edge/alert. | 026,012 |

## 11. Hubungan fitur sesi16 dan batas selesai
[SPEC-ORCHESTRATION](../02-features/08-orchestration.md) kini memuat10 fitur substantif/66 AC Given/When/Then positif dan negatif. Setiap fitur mempunyai sumber/fase/dependensi/akses, alur normal-alternatif-gagal, layar/data-validasi/status/efek/notifikasi/audit. Seluruh26 BR memiliki AC langsung dan20 SC dipetakan; semua AC belum dieksekusi. Definisi BR/SC sesi15 tetap; penyebutan planned/belum AC pada log checkpoint sesi15 bersifat historis.
| Fitur aktual | Paket / fase | BR terkait | AC khusus |
|---|---|---|---|
| FEAT-ORCHESTRATION-001 | Register dependensi dan kondisi; P1/MVP dependensi sederhana | 001,002,004 | 001–006 |
| FEAT-ORCHESTRATION-002 | Graph sah dan hak akses; P1 relasi sederhana dan validasi; graph/eksplorasi lanjutan P2 | 003,007,024 | 007–012 |
| FEAT-ORCHESTRATION-003 | Readiness dan serah terima input; P1 dependensi/receipt sederhana; kombinasi lanjutan hanya setelah policy dipilih | 005,006,018 | 013–018 |
| FEAT-ORCHESTRATION-004 | Jadwal, keterlambatan dan dampak; P1 tampilan sederhana/tinjauan manual; propagasi/analisis lengkap P2 dan fase4 | 008,009,010 | 019–024 |
| FEAT-ORCHESTRATION-005 | Kasus hambatan dan tindak lanjut; P1 manual terstruktur; eskalasi kompleks setelah policy/fase | 011,019 | 025–030 |
| FEAT-ORCHESTRATION-006 | Peringatan, pengiriman dan respons; P1 catatan/tindak lanjut sederhana dan manual; engine warning/dedup/escalation lengkap P2/fase4 | 012,013,014 | 031–036 |
| FEAT-ORCHESTRATION-007 | Ketentuan dan penilaian SLA; P1 rujukan ketentuan yang disepakati; engine SLA/clock/assessment otomatis fase4, bukan syarat MVP | 015,016 | 037–042 |
| FEAT-ORCHESTRATION-008 | Perubahan dan disposisi dependensi; P1 usul/perubahan/disposisi sederhana/manual; propagasi lengkap P2/fase4 | 017,018,019,023 | 043–048 |
| FEAT-ORCHESTRATION-009 | Aturan otomasi, percobaan dan rekonsiliasi; Spesifikasi batas tersedia sekarang; workflow/integrasi fase4, AI/intelijen/otomasi terbatas fase5; bukan otomasi aktif P1 | 020,021,022 | 049–054 |
| FEAT-ORCHESTRATION-010 | Operasi, histori, ekspor dan metrik; P1 histori/bantuan/ekspor/metrik dasar; analitik otomasi/SLA mendalam mengikuti fase | 021,023,024,025,026 | 055–060 |

## 12. Keputusan dan kelanjutan
- DEC-030: produk/bisnis/koordinator/owner asal-penerus perlu memilih minimum edge, condition/versi, otoritas, required/optional/alternative, loop/iterasi dan bentuk readiness. Rekomendasi: basis eksplisit, unknown terlihat, domain sumber tetap; memblokir finalisasi fitur001–005/008.
- DEC-031: pihak pemilik kewajiban dan produk/operasi perlu memilih kalender/clock/batas, actual vs forecast, aturan episode/dedup/penerima/eskalasi/suppression dan keberatan. Rekomendasi: tanpa nilai SLA/penalti default, ack bukan pulih; memblokir finalisasi004/006/007.
- DEC-032: produk/teknologi/pemilik tindakan/informasi/operasi perlu memilih fase/action allowlist/guard/approval/pause, ordering/reconciliation, retensi/ekspor dan metrik. Rekomendasi: P1 koordinasi sederhana/manual, aksi bisnis tetap otorisasi domain, unknown reconcile sebelum retry; memblokir finalisasi009/010 dan lintas modul.
- DEC-006/007/008/009/020/023/026–029 tetap berlaku; kuorum, metode bukti, batas waktu, retensi dan kebijakan produksi tidak disahkan karena diam.

26 BR seluruhnya mempunyai fitur/AC langsung dan skenario bisnis pada [traceability](../00-governance/traceability.md). Sesi16 SPEC-ORCHESTRATION selesai sebagai draf; berikutnya sesi17 BUS-TRUST, belum dimulai. Pendalaman sesi38 serta rekonsiliasi43–45 masih diperlukan. Bisnis dan fitur modul ini dapat ditinjau sebagai draf, belum approved/diuji; keseluruhan kriteria kesiapan plan belum terpenuhi.

## Pendalaman38 —17 November2026
[Review Orchestration](../00-governance/reviews/38-orchestration.md):66 baris review/10 area per-fitur,16 fixture dan5 gap keputusan.26 BR/66 AC baseline tetap;reviewed-design/not-run,bukan actual engine tests/approval.

Penjelas U:source identity/unit/version/condition/required approvals berbeda label nama. Cycle validation memakai graph applicable terkini,termasuk path privat serta dua proposal yang masing-masing valid saat preview tetapi gabungannya siklik. Source integrity harus terjaga tanpa membocorkan hidden metadata;cara concurrency/transaction fisik belum dipilih.

Readiness mengikuti condition penggunaan yang disepakati,receipt/accepted/rights berbeda. Mandatory classification/combination/source coverage yang belum ada tidak menjadi optional/default OR/AND/ready. Plan/forecast/actual/committed date dancustomer contractual SLA berbeda target kualitas platform. Missing clock/evidence menghasilkan unassessable,bukan compliant/breach pasti. Ack bukan resolve,snooze bukan pause clock,impact bukan penentuan fault/penalti/legalitas.

Source-effective/applied/delivery terpisah;enabled rule/queued intent bukan izin abadi. Simulasi bukan production effect;unknown attempt direkonsiliasi memakai source/action ID sebelum retry. Business compensation memerlukan owner domain,tidak inverse otomatis. Restore tidak menghidupkan terminal grants/rules/terms.

P1 manual/simple record/guard berbeda engine workflow/SLA/integrasi fase4 danAI fase5. DEC030/031/032 terkait tetap OPEN,tidak memilih SLA/retention/vendor/DB/broker ataujanji global atomicity. Review38 draf selesai setelah save/verify,next39 Trust.
