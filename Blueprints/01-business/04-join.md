# BUS-JOIN — Pembentukan partisipasi kolaborasi

## Contoh alur bisnis

A mengundang B mengerjakan satu paket. Surel undangan sampai kepada kontak B, kemudian diteruskan kepada rekan dari C.

**Langkah kerja.** Periksa pihak tujuan undangan dan siapa yang memiliki mandat untuk menjawab. Catat respons B, keputusan pemilik dan versi syarat. Sesudah prasyarat lengkap, aktifkan partisipasi untuk paket terkait.

**Hasil yang diperiksa.** Kontak C tidak dapat memakai undangan B untuk bergabung. Sesudah B aktif, pengelola masih dapat melihat akses berkas mana yang perlu disiapkan.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/04-join.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-JOIN |
| Status | review-ready sebagai draf bisnis sesi 7; belum approved/diimplementasikan |
| Tanggal | 7 November 2026; dilengkapi 8 November; rujukan fitur diperbarui 9 November 2026 |
| Sumber | [Blueprint](../Business_Orchestration_Network.md), terutama BP-04, BP-06 §6.2, BP-07–09, BP-11–13; BP-16/19 untuk metrik/operasi |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | bb0d2af516509fa32a1a6325618b4f57405686e9 |
| Kontrak tersedia | [Identity](../02-features/01-identity.md) C-01–08; [Opportunity](../02-features/03-opportunity.md) fitur009 dan AC045–050 |
| Fase | Usulan P1 undangan/minat, persetujuan dan penerimaan dasar; AI/skor universal/pembayaran kompleks tetap lanjutan |
| Cakupan nyata | Aktor/objek, masuk/aktif/perubahan/keluar/ganti peserta, 26 BR, 20 SC bisnis, operasi/metrik/kontrak dan 10 fitur/66 AC pada spesifikasi terpisah |
| Gap produksi | Kebijakan DEC-019/020 serta Agreement/Workspace/access-data belum final; [SPEC-JOIN](../02-features/04-join.md) tersedia sebagai draf10 fitur/66 AC; belum diuji |

## 1. Tujuan, nilai dan batas
Mengubah undangan mitra dikenal atau minat kandidat menjadi partisipasi yang pihaknya jelas, disetujui pemilik berwenang dan diterima atas versi peran, lingkup serta ketentuan yang sama. Pemilik kolaborasi mengetahui siapa menerima tanggung jawab; penyedia mengetahui apa yang ia setujui dan akses apa yang dibutuhkan.

**B** menandai arah blueprint; **U** menandai detail turunan yang diusulkan; **A** ilustrasi. Nama status rinci, unit acceptance per party/paket/versi, gate aktif dan pemetaan outcome di bawah adalah U, bukan keputusan pemilik atau klaim sah hukum. Tidak ada wawancara, harga, SLA, metode tanda tangan atau validasi pelanggan yang dikarang.

Join tidak membentuk joint venture secara otomatis. Identity memiliki identitas/membership/mandat; Opportunity memiliki kriteria/evaluasi/pilihan; Join mengelola partisipasi, persetujuan dan penerimaan; Agreement memiliki komitmen dan perubahan kerja; Workspace/access-data menegakkan grant proyek. Partisipasi aktif satu pihak belum mengaktifkan seluruh kolaborasi: peserta yang diperlukan, penanggung jawab, scope, kriteria penerimaan dan ketentuan utama tetap harus lengkap menurut BP-08/09.
Pembeli layanan mengikuti organisasi koordinator BP-14; pihak yang diundang tidak otomatis membeli langganan. Harga/entitlement berada pada Commercial mendatang dan tidak membeli hak approval.

## 2. Aktor dan kewenangan
| Aktor | Tindakan | Batas |
|---|---|---|
| Pemilik kolaborasi/koordinator | Mengusulkan peserta, scope dan kebutuhan akses; memantau gap | Hak mengusulkan tidak otomatis approve atas nama organisasi lain |
| Approver pemilik | Menyetujui partisipasi/paket sesuai mandat dan policy | Admin/jabatan/membership saja tidak cukup; kuorum/anggaran belum ditetapkan |
| Wakil organisasi calon peserta | Menyatakan minat, meninjau dan menerima bila mandat sesuai | Keanggotaan harus efektif untuk representasi menurut Identity; membaca undangan bukan mandat menerima kontrak |
| Profesional independen | Menerima untuk dirinya pada scope yang disepakati | Tidak memerlukan organisasi fiktif; tidak memakai mandat perusahaan lain |
| Evaluator | Memeriksa kelayakan/basis kebutuhan dan gap | Tidak mengganti fails/unknown menjadi meets tanpa dasar atau memberi approval komersial sendiri |
| Pemilik informasi/akses proyek | Mengizinkan data seleksi dan grant sesuai tujuan/peran | Partisipasi organisasi tidak memberi seluruh anggotanya akses seluruh proyek |
| Operasi platform | Bantuan berkasus, rekonsiliasi delivery dan jejak | Tidak menerima/approve atas nama pihak tanpa otoritas yang disahkan |

Pemilik proses: pemilik kolaborasi bersama wakil pihak peserta untuk keputusannya masing-masing. Penanggung jawab nyata/kuorum harus ditetapkan pemilik bisnis, bukan diasumsikan oleh dokumen.

## 3. Objek, input dan output
| Objek/input | Informasi minimum konseptual | Output/batas |
|---|---|---|
| Permintaan masuk | ID, asal undangan/minat/handoff, kolaborasi/peluang/paket/versi, pihak pengusul dan target | Calon partisipasi, bukan active |
| Handoff Opportunity | Keputusan efektif, party/actor/otoritas, scope, versi kebutuhan/respons/evaluasi, basis kelayakan, terms/gap dan allowed_data | Basis untuk review Join; bukan otomatis persetujuan peserta |
| Tawaran peran/ketentuan | Versi peran, tanggung jawab, scope/paket, jadwal, ketentuan dan rujukan Agreement, kebutuhan akses | Paket review yang harus diterima pihak sah; field belum sepakat menjadi blocker |
| Keputusan pemilik | Actor/party, sumber otoritas, versi/paket, approve/reject/alasan/waktu | Approved berbeda dari acceptance calon |
| Penerimaan pihak | Party, actor/otoritas, versi peran/scope/terms/access yang ditinjau, hasil dan waktu | Acceptance spesifik, bukan ceklis otomatis atau klik tautan umum |
| Partisipasi | ID stabil, pihak, paket/versi efektif, status, sumber persetujuan/penerimaan | Party peserta berbeda dari akun manusia dan grant resource |
| Delivery/outcome | Logical action/event ID, sumber/urutan/waktu, penerima dan hasil | Pesan terkirim berbeda dari accepted dan active |

Informasi seleksi terbatas dapat diberikan sebelum aktif sesuai izin. Isi proyek/penawaran pesaing, berkas privat atau graph tidak ikut dibuka hanya karena ada undangan. Parameter batas field/masa berlaku/retensi tetap terbuka.

## 4. Alur bisnis masuk sampai aktif (U)
1. Koordinator menyiapkan konteks kolaborasi/paket dan pihak target. Jika dari Opportunity, cek handoff efektif dan data berizin; jalur mitra dikenal mencatat basis kebutuhan/evaluasi yang relevan tanpa menciptakan putusan seleksi palsu.
2. Pengusul berhak membuat undangan, atau calon pihak menyatakan minat. Sumber dan ID stabil dicatat; pengiriman ulang bukan permintaan baru.
3. Calon meninjau informasi seleksi yang diizinkan dan memastikan bertindak untuk party yang benar. Kontak yang diteruskan tidak mengalihkan target undangan.
4. Evaluator memeriksa kriteria berlaku, kebutuhan klarifikasi dan sumber/izin efektif. Unknown menahan gate yang bergantung; kenal lama bukan alasan melewati syarat wajib.
5. Approver pemilik menyetujui/menolak partisipasi pada lingkup dan versi tertentu dengan otoritas tercatat. Approval ini tidak menggantikan penerimaan calon.
6. Wakil calon yang berwenang meninjau lalu menerima atau menolak peran, scope, ketentuan dan akses yang diminta. Perubahan material mengharuskan review/penerimaan versi baru, bukan mencentang atas nama calon.
7. Aktifkan partisipasi hanya setelah evaluasi/persetujuan/penerimaan pada basis yang sama efektif, identitas/mandat valid dan ketentuan wajib Agreement yang diperlukan tersedia. Ketidaktersediaan policy/otorisasi menahan gate.
8. Minta grant sesuai partisipasi/peran/persetujuan yang diperlukan. Jika grant belum siap, status kesiapan akses ditampilkan pending/needs-action dan aksi proyek tetap ditolak; tidak mengklaim proyek dapat dipakai. Syarat active versus grant-ready final DEC-019.
9. Kirim outcome bersumber ke Opportunity; peluang closed tetap historis. Join aktif bukan bukti kolaborasi keseluruhan active, pekerjaan selesai, hasil diterima atau pembayaran.

Penolakan sebelum aktif menyimpan alasan yang boleh diketahui pihak terkait. Tidak merespons tetap menunggu sampai policy waktu sah menyatakan lain, tanpa persetujuan tersirat. Pembatalan usulan bukan pembatalan kontrak aktif.

## 5. Aturan bisnis
Semua detail U mengikuti sumber B yang disebut; 26 aturan berikut menjadi baseline draf bisnis untuk ditinjau, bukan persetujuan kebijakan.

| ID | Ketentuan | Sumber / alasan dan pengecualian |
|---|---|---|
| BR-JOIN-001 | Permintaan mencatat pihak pengusul dan target, aktor pengusul, dasar otoritas, kolaborasi atau paket, asal serta versi. Pengusul individu dapat bertindak atas nama sendiri dengan hak yang sah. Pengusul organisasi bertindak melalui wakil dengan mandat efektif. Kontak penerima tetap dibedakan dari pihak target. | BP-04, BP-06 §6.2, BP-07; hindari penerimaan pihak yang salah |
| BR-JOIN-002 | Setiap aksi mewakili organisasi memeriksa actor/party, membership efektif bila dipersyaratkan Identity, mandat tindakan/scope dan status saat commit; independen bertindak untuk diri. | BP-04/08/12; role admin atau grant baca bukan mandat bisnis |
| BR-JOIN-003 | Mitra dikenal, minat baru dan handoff pilihan sah boleh memakai jalur masuk berbeda, tetapi gate kelayakan/persetujuan/penerimaan tetap dipenuhi; sumber tidak direkayasa. | BP-05, BP-06 §6.2, BP-08/13; tidak membuat keputusan Opportunity fiktif pada undangan langsung |
| BR-JOIN-004 | Handoff hanya dipakai jika keputusan, versi, pihak dan izin masih efektif. Periksa bahwa pihak pemilik peluang dan pihak terpilih cocok dengan sumber. Pergantian akun atau konteks tidak mengalihkan identitas pihak. Bagikan data sesuai tujuan seleksi dan lingkup penerima. | BP-07/08/12; SPEC-OPPORTUNITY009/AC045–050; snapshot bukan hak baca abadi |
| BR-JOIN-005 | Approval pemilik dan acceptance calon adalah bukti keputusan terpisah, masing-masing oleh pihak berwenang atas versi yang sama. | BP-06 §6.2, BP-08/09; sponsor tidak menerima atas nama vendor tanpa otoritas khusus sah |
| BR-JOIN-006 | Penerimaan menyebut versi peran, scope/paket, tanggung jawab, ketentuan dan kebutuhan akses yang ditinjau; perubahan material tidak mewarisi acceptance lama. | BP-08/09/12; unit acceptance dan metode pembuktian DEC-019/DEC-006 masih OPEN |
| BR-JOIN-007 | Active partisipasi hanya bila gate wajib lengkap dan efektif; active satu peserta tidak menjamin kolaborasi/proyek active. | BP-08/09/13; ketentuan/penanggung jawab/kriteria hasil yang belum sepakat adalah blocker terkait Agreement |
| BR-JOIN-008 | Membership organisasi, mandat, partisipasi party dan grant akun/resource proyek adalah dimensi terpisah; akses minimum seleksi bukan akses pelaksanaan. | BP-04/08/12; setiap anggota tidak otomatis ikut seluruh proyek organisasi |
| BR-JOIN-009 | Declined, withdrawn/cancelled sebelum aktif, expiry dan delivery adalah dimensi/hasil beralasan; diam/terkirim/gagal kirim bukan acceptance. | BP-08/12; TTL dan aturan batas waktu DEC-012/019; tanpa policy tahan aksi bergantung |
| BR-JOIN-010 | Mutasi/keputusan mencatat actor/party/objek/versi/otoritas/waktu efektif dan rekam; logical_action_id/versi mencegah permintaan/persetujuan/grant ganda pada retry/konflik. | BP-12; mengikuti kontrak Identity; bukti keputusan konsisten dengan mutasi, timeout direkonsiliasi |
| BR-JOIN-011 | Pencabutan hak/mandat efektif segera menolak aksi baru yang bergantung; restore tidak menghidupkan acceptance/grant terminal otomatis. Perubahan hubungan aktif memerlukan kajian/otoritas/handoff, bukan edit peluang sepihak. | BP-08/09/12; detail suspend/exit/replace bagian12–14; policy DEC-020 tetap OPEN |
| BR-JOIN-012 | Outcome ke Opportunity memisahkan pending/evaluasi/approved/accepted/active/rejected menurut sumber; selected-not-joined tetap terlihat, callback duplikat/usang tidak mengubah keadaan terbaru. | BP-08/13/16; accepted metadata Opportunity tidak otomatis berarti active, pemetaan final DEC-019 |
| BR-JOIN-013 | Pergantian wakil manusia tidak mengganti party organisasi peserta. Wakil pengganti memerlukan membership/mandat dan grantnya sendiri; atribusi/acceptance sah historis wakil lama tidak dipindah atau dihapus. | BP-04, BP-07/08/12; Identity pemilik mandat, akses baru bukan warisan akun |
| BR-JOIN-014 | Perubahan peran, paket, scope, tanggung jawab, jadwal atau ketentuan setelah aktif diajukan sebagai revisi beralasan; hanya berlaku setelah approval/acceptance pihak terdampak yang dipersyaratkan dan basis Agreement cocok. | BP-08/09/12; usul bukan perubahan efektif; DEC-019/020 untuk klasifikasi/otoritas |
| BR-JOIN-015 | Perubahan/keluar/penggantian menampilkan dampak pada penanggung jawab hasil, pihak penerima hasil, dependensi, kapasitas, akses dan syarat komersial; pemilik tindak lanjut dan sumber yang belum tersedia tetap tercatat. | BP-08/09, BP-11/12; gap bukan bukti pekerjaan sudah dialihkan atau biaya nol |
| BR-JOIN-016 | Permintaan keluar mencatat pihak/scope/alasan/tanggal usul serta basis kewenangan. Exit-requested tidak sama dengan exit-effective; persetujuan atau pengecualian yang diperlukan mengikuti policy/Agreement, bukan diasumsikan dari diam. | BP-08/09/12; DEC-020 belum menetapkan hak pembatalan hukum atau masa pemberitahuan |
| BR-JOIN-017 | Pengakhiran partisipasi efektif mengakhiri hak operasional yang bergantung pada scope itu sesuai keputusan sah; tanggung jawab historis, hasil menunggu pemeriksaan, klaim atau pembayaran tetap proses terpisah pada modul pemilik. | BP-08/09/12; grant lain yang independen tidak dicabut tanpa evaluasi; tidak mengklaim kontrak lunas/hasil diterima |
| BR-JOIN-018 | Penggantian party memerlukan calon partisipasi baru/tautan replacement, evaluasi, approval, penerimaan peran/terms dan grant baru yang sah. Peserta lama tidak ditimpa ID/nama peserta baru atau diwariskan acceptance/verified/aksesnya. | BP-06 §6.2, BP-08/09; mitra baru tetap melewati gate dan kapasitas dikonfirmasi |
| BR-JOIN-019 | Serah terima tanggung jawab merekam paket, sumber dokumen/versi berizin, penerima yang sah, pekerjaan terbuka, risiko, penanggung jawab baru dan persetujuan yang diperlukan. Receipt serah terima berbeda dari penerimaan kualitas hasil. | BP-08/09, BP-11/12; Acceptance pemilik keputusan hasil, Agreement pemilik perubahan kewajiban |
| BR-JOIN-020 | Pembatasan darurat hanya dilakukan otoritas tindakan/scope yang ditetapkan, dengan dasar/waktu/jejak dan tindak lanjut review. Hak efektif yang dicabut segera menolak aksi bergantung, walau pengganti/handoff belum siap. | BP-08/12; keamanan akses tidak menunggu persetujuan handoff; bukan putusan bersalah atau auto-batal kontrak |
| BR-JOIN-021 | Setelah exit/restrict/pergantian wakil, pembacaan/ekspor/delivery baru mengevaluasi hak historis per resource/tujuan/retensi. Pernah menjadi peserta atau punya snapshot tidak memberi hak baca abadi ataupun izin publikasi bukti. | BP-07/12; DEC-007/011/015, minimal metadata sah boleh ditahan sesuai policy |
| BR-JOIN-022 | Pemulihan restriction memerlukan review/sumber otoritas efektif dan grant yang masih sah atau keputusan baru. Partisipasi ended/permintaan terminal tidak diaktifkan ulang diam-diam; kembalinya pihak memakai siklus baru tertaut sesuai policy. | BP-08/12; suspend/restrict sementara berbeda dari ended; tidak otomatis restore acceptance/grant terminal |
| BR-JOIN-023 | Penolakan perubahan/exit plan/handoff dan keberatan dicatat dengan alasan/scope/pemilik review tanpa memaksakan keputusan pihak lain. Selama belum ada keputusan efektif, versi kerja sebelumnya tetap acuan sejauh hak masih sah; restriction efektif tetap ditegakkan. | BP-09/12; sengketa bukan rating buruk otomatis, tidak mengarang adjudikasi/legalitas |
| BR-JOIN-024 | Keputusan bersaing atas exit, penggantian, perubahan dan aktivasi diperiksa terhadap revisi/otoritas terbaru dengan ID aksi stabil. Handoff/outcome memakai sumber dan urutan revisi, bukan last-arrival-wins; retry tidak menggandakan pihak/grant atau serah terima. | BP-12; kontrak Identity/Opportunity; timeout tidak membuktikan gagal atau sukses |
| BR-JOIN-025 | Operasi mencatat kasus/sumber/aktor/waktu bantuan dan gap; metrik masuk/active/exit/penggantian memakai kohor, definisi dan jendela jelas. Keluar tanpa pengganti/handoff tertunda/akses belum siap dilaporkan, bukan disamakan selesai kolaborasi. | BP-12/16/19; tidak ada target/harga/SLA rekaan, unknown bukan nol |
| BR-JOIN-026 | Perubahan atau pengakhiran sebagian paket hanya memengaruhi scope yang disetujui. Scope/peserta lain dan kapasitas/pool bersama dievaluasi eksplisit, tanpa menggandakan kapasitas atau mengakhiri seluruh kolaborasi otomatis. | BP-08/09, BP-11; unit partisipasi/paket DEC-019/020, satu party bisa punya scope efektif lain |

## 6. Lifecycle masuk dan dimensi terpisah
Nama state rinci adalah U. Matriks berikut alur masuk; perubahan/exit/penggantian dilengkapi bagian13.
| Objek / dari | Pemicu dan otoritas | Ke / efek |
|---|---|---|
| Permintaan belum ada | Pengusul/party sah, sumber/konteks valid | invited atau expressed-interest; catat ID/versi |
| invited/expressed-interest | Evaluator sah memulai peninjauan basis | evaluating; tidak memberi grant pelaksanaan |
| evaluating | Otoritas pemilik approve pada basis efektif | approved-awaiting-acceptance; belum active |
| evaluating | Otoritas pemilik menolak dengan alasan | rejected; terminal permintaan versi ini menurut usulan, tanpa menghapus histori |
| approved-awaiting-acceptance | Calon sah menerima versi peran/terms/scope dan seluruh gate siap | accepted-ready-for-activation; bukan active otomatis |
| approved-awaiting-acceptance | Calon sah menolak | declined; outcome berbeda dari kegagalan teknis |
| accepted-ready-for-activation | Gate efektif diperiksa ulang dan keputusan aktivasi sah | active partisipasi; kesiapan grant terpisah dan aksi proyek tetap diperiksa |
| permintaan belum aktif | Pihak berwenang menarik/membatalkan sesuai policy | withdrawn/cancelled dengan alasan; tidak mengakhiri kontrak lain |
| permintaan berbatas waktu | Waktu sistem melewati batas policy sah | expired; jika policy belum ada jangan mengarang expiry |
| delivery pending/failed | Retry pengiriman sama dengan penerima masih berhak | sent/failed; tidak mengulang approval/acceptance |
| active | Mandat/kelayakan actor dicabut | Aksi actor tergantung hak segera ditolak; nasib partisipasi party/dampak/grant perlu review, bukan menyamakan actor keluar dengan perusahaan otomatis keluar |

Persetujuan dapat disusun efisien untuk mitra lama tetapi bukti tiap gate tetap eksplisit. Pengajuan terms baru saat pending memerlukan versi tertaut dan menghalangi aktivasi dari versi usang. Kontrak aktif tidak dibatalkan oleh status undangan/Opportunity.

## 7. Pengecualian dan operasi manual
| Kondisi | Respons / penanggung jawab |
|---|---|
| Undangan diteruskan ke orang lain | Cek pihak/actor/otoritas target; tautan bukan kuasa; calon/pemilik konteks membetulkan target melalui proses sah |
| Anggota berganti organisasi atau mandat habis saat menerima | Tolak acceptance bergantung; koordinator minta wakil baru yang sah, histori tetap |
| Terms berubah antara approve dan accept | Tahan aktivasi; kembalikan ke review versi yang berdampak, jangan overwrite acceptance |
| Bukti/izin dicabut atau handoff ditarik | Evaluator review sumber dan kebutuhan; jangan memakai cache privat sebagai pengganti izin |
| Dukungan diminta menyetujui | Boleh membantu kasus berizin dan mencatat gap; keputusan bisnis tetap pemilik/wakil sah |
| Timeout/kirim ulang | Rekonsiliasi ID/status sumber; satu aksi logis, audit aman; delivery terpisah |
| Akses proyek belum siap | Tampilkan pending/needs-action dengan pemilik tindak lanjut; tidak menganggap active sebagai akses universal |

Operasi P1 boleh manual untuk menata pihak/scope, membantu review kelengkapan dan merekonsiliasi sumber. Catat actor, kasus/scope, sumber, alasan, durasi aktual atau estimasi berlabel dan hasil; jangan menghubungi pihak luar atau menandatangani atas nama pihak lain dalam pekerjaan dokumentasi ini. Audit/retensi/ekspor DEC-007/008/009 tetap terbuka. Notifikasi hanya metadata minimum berizin pada saat kirim; gagal kirim tidak membatalkan keputusan sah atau membuktikan acceptance.

## 8. Metrik awal, risiko dan ilustrasi
| Ukuran usulan | Definisi/sumber | Batas |
|---|---|---|
| Respons masuk | Permintaan dengan respons actor sah dalam jendela disepakati / permintaan matang pada kohor | Retry satu aksi tidak menambah penyebut/pembilang; policy jendela belum dipilih |
| Konversi partisipasi | Party/paket active dari kohor permintaan menurut definisi / permintaan matang yang relevan | Approved/accepted belum active; pending/declined/rejected/expired terpisah; unit multi-paket/kohor perlu policy DEC-019 |
| Waktu menuju active | Dari permintaan sah sampai active pertama pada versi/pihak/scope yang sama | Tampilkan pending/umur, waktu tunggu approval/acceptance/akses; jangan reset diam-diam saat terms direvisi |
| Beban bantuan | Durasi aktual/estimasi berlabel per kasus dan alasan hambatan | Unknown bukan nol, biaya hanya bila ada dasar sah; tanpa tarif/target rekaan |

North Star blueprint tetap kolaborasi selesai dengan hasil dikonfirmasi, bukan undangan/partisipasi active. Risiko utama: pihak salah menerima, mandat usang, beda versi ketentuan, akses berlebihan dan metrik menganggap selected/accepted sebagai hasil bisnis. Responsnya pemeriksaan hak/versi, bukti persetujuan terpisah dan sumber outcome jelas. Risiko/mitigasi exit/ganti peserta dan pemulihan akses dirinci bagian12–15; kebijakan final tetap memerlukan pemilik.
A dari BP-11: A mengundang B teknologi dan D profesional keamanan. Wakil B yang hanya anggota boleh membaca sesuai izin tetapi belum tentu menerima; D menerima untuk dirinya. Bila A mengubah scope setelah B approve/accept versi lama, perlu review versi baru. D active tidak membuat kolaborasi A/B/D active jika tanggung jawab/kriteria hasil belum lengkap. Ini ilustrasi, bukan kejadian klien nyata.

## 9. Skenario peninjauan bisnis
SC bukan AC fitur dan bukan hasil tes aplikasi.
| ID | Given | When | Then | BR |
|---|---|---|---|---|
| SC-JOIN-001 | Undangan target organisasi B diteruskan ke anggota tanpa mandat | Anggota menerima mewakili B | Ditolak, tidak active/grant; target dan kewenangan diperiksa | BR-JOIN-001, BR-JOIN-002, BR-JOIN-008 |
| SC-JOIN-002 | Mitra lama masuk undangan langsung, calon baru dari handoff | Pemilik memproses dua jalur | Sumber jelas dan gate wajib/persetujuan/penerimaan sama-sama dipenuhi tanpa putusan seleksi palsu | BR-JOIN-003, BR-JOIN-004 |
| SC-JOIN-003 | Pemilik approve tetapi calon belum menerima terms | Sistem memeriksa aktivasi | Tetap menunggu; diam/kirim pesan bukan acceptance | BR-JOIN-005, BR-JOIN-007, BR-JOIN-009 |
| SC-JOIN-004 | Peran/terms v1 diterima lalu diubah material ke v2 | Aktivasi dari v1 diminta | Tahan dan review/penerimaan basis baru; v1 tetap histori | BR-JOIN-006, BR-JOIN-007 |
| SC-JOIN-005 | D independen telah memenuhi gate tetapi B belum siap | D active dengan akses terbatas | Tidak perlu perusahaan fiktif dan tidak mengaktifkan seluruh kolaborasi atau memberi hak anggota lain | BR-JOIN-002, BR-JOIN-007, BR-JOIN-008 |
| SC-JOIN-006 | Acceptance timeout lalu retry dan callback lama datang | Status direkonsiliasi | Tidak ada acceptance/grant ganda, callback lama tidak menimpa outcome baru | BR-JOIN-010, BR-JOIN-012 |
| SC-JOIN-007 | Mandat actor dicabut sebelum acceptance dan notifikasi tertunda | Actor bertindak dari tab lama | Tolak aksi segera; penelusuran dampak/delivery tidak mempertahankan hak, kontrak lain tidak auto-batal | BR-JOIN-002, BR-JOIN-011 |
| SC-JOIN-008 | Selected Opportunity akhirnya menolak Join | Outcome diperbarui meski peluang closed | Declined/selected-not-joined tersumber, bukan active/hasil diterima/pembayaran | BR-JOIN-004, BR-JOIN-009, BR-JOIN-012 |
| SC-JOIN-009 | Wakil B keluar organisasi tetapi party B masih peserta | Wakil baru B ditunjuk | Aktor lama kehilangan hak bergantung, aktor baru diperiksa mandat/grantnya; ID party dan histori acceptance lama tetap | BR-JOIN-002, BR-JOIN-011, BR-JOIN-013, BR-JOIN-021 |
| SC-JOIN-010 | Scope aktif v1 akan diubah menjadi v2 | Koordinator menyimpan usul tanpa persetujuan calon/pihak terdampak | v1 tetap efektif sejauh hak sah; v2 belum berlaku dan aktivasi/akses tambahan ditahan sampai gate persetujuan/basis Agreement dipenuhi | BR-JOIN-006, BR-JOIN-014, BR-JOIN-015, BR-JOIN-023 |
| SC-JOIN-011 | Party meminta keluar pada jadwal usulan tetapi masih ada hasil menunggu pemeriksaan | Exit-requested dicatat lalu exit-effective diputuskan sah | Status usul/effective terpisah; hak bergantung berhenti saat efektif, hasil dan kewajiban tetap proses modul pemilik | BR-JOIN-016, BR-JOIN-017 |
| SC-JOIN-012 | C akan menggantikan B pada paket teknologi | Koordinator mengusulkan C dan menyiapkan penggantian | ID partisipasi C baru tertaut B, semua gate dipenuhi dan scope efektif jelas; grant/acceptance/kapasitas B tidak diwariskan | BR-JOIN-018, BR-JOIN-026, BR-JOIN-007, BR-JOIN-008 |
| SC-JOIN-013 | Dokumen serah terima dan tugas terbuka sudah didaftar tetapi sumber privat belum diizinkan atau penerima belum menerima | Handoff diklaim selesai | Tolak klaim selesai; gap/penanggung jawab tetap terlihat, receipt dokumen bukan penerimaan hasil kerja | BR-JOIN-015, BR-JOIN-019, BR-JOIN-021 |
| SC-JOIN-014 | Aktor peserta perlu dibatasi darurat dengan otoritas sah dan pengganti belum siap | Restriction efektif lebih dulu, notifikasi/dampak tertunda | Aksi tergantung hak segera ditolak; handoff perlu tindak lanjut, tidak mempertahankan akses lama atau otomatis menyatakan bersalah | BR-JOIN-011, BR-JOIN-020, BR-JOIN-021 |
| SC-JOIN-015 | Partisipasi pernah restricted, atau sudah ended | Pemulihan diminta | Restricted ditinjau pada hak/versi efektif; ended memakai siklus baru tertaut, tidak restore grant/acceptance terminal otomatis | BR-JOIN-022, BR-JOIN-013 |
| SC-JOIN-016 | Pihak terdampak menolak perubahan atau keberatan atas pembatasan | Koordinator mereview kasus | Alasan dan pemilik review tercatat; tidak memaksa acceptance, restriction sah tetap efektif dan reputasi tidak dihukum otomatis | BR-JOIN-023, BR-JOIN-014, BR-JOIN-020 |
| SC-JOIN-017 | Dua reviewer memakai versi sama untuk exit dan replacement, lalu callback lama tiba | Keduanya commit/retry | Hanya keputusan sah pada revisi efektif diterapkan; konflik direkonsiliasi, sumber lama tidak menimpa hasil terbaru dan tidak ada grant/peserta ganda | BR-JOIN-010, BR-JOIN-024, BR-JOIN-018 |
| SC-JOIN-018 | Ada approved belum accepted, active akses-pending, exit-requested dan handoff tertunda | Laporan Join disusun | Tahap/gap/cohort terpisah, retry tidak menambah konversi atau North Star; bantuan aktual/estimasi dilabeli | BR-JOIN-012, BR-JOIN-025 |
| SC-JOIN-019 | B aktif pada paket1 dan paket2 memakai pool yang sama | B keluar efektif hanya paket1 | Hak/tanggung jawab terkait paket1 ditindaklanjuti; paket2 tidak otomatis diakhiri, pool tidak digandakan dan izin tiap resource dievaluasi | BR-JOIN-017, BR-JOIN-021, BR-JOIN-026 |
| SC-JOIN-020 | Pergantian peserta/serah terima diterima tetapi hasil masih revisi dan pembayaran belum selesai | Partisipasi lama diakhiri | Riwayat penanggung jawab dan gap tetap, tidak menyatakan hasil diterima atau pembayaran selesai/kontrak lunas | BR-JOIN-017, BR-JOIN-019, BR-JOIN-015 |

## 10. Turunan fitur — spesifikasi tersedia
Sepuluh paket berikut kini substantif dalam [SPEC-JOIN](../02-features/04-join.md), 60 AC khusus+6 bersama. Nama/ID001–010 dipertahankan; seluruh AC belum dieksekusi/disahkan.
| ID spesifikasi | Cakupan | BR sumber | SC bisnis sumber |
|---|---|---|---|
| FEAT-JOIN-001 | Permintaan masuk/target/sumber/handoff | BR-JOIN-001, BR-JOIN-003, BR-JOIN-004 | SC-JOIN-001, SC-JOIN-002 |
| FEAT-JOIN-002 | Evaluasi dan approval pemilik | BR-JOIN-002, BR-JOIN-003, BR-JOIN-005 | SC-JOIN-002, SC-JOIN-003 |
| FEAT-JOIN-003 | Review/penerimaan peran/scope/terms versi tertentu | BR-JOIN-002, BR-JOIN-005, BR-JOIN-006, BR-JOIN-009 | SC-JOIN-001, SC-JOIN-003, SC-JOIN-004 |
| FEAT-JOIN-004 | Aktivasi partisipasi dan kesiapan akses | BR-JOIN-007, BR-JOIN-008, BR-JOIN-011 | SC-JOIN-004, SC-JOIN-005, SC-JOIN-007 |
| FEAT-JOIN-005 | Outcome, rekonsiliasi/audit dan bantuan awal | BR-JOIN-009, BR-JOIN-010, BR-JOIN-012 | SC-JOIN-006, SC-JOIN-008 |
| FEAT-JOIN-006 | Pergantian wakil dan kesiapan mandat/grant | BR-JOIN-002, BR-JOIN-008, BR-JOIN-011, BR-JOIN-013, BR-JOIN-021 | SC-JOIN-009, SC-JOIN-014, SC-JOIN-015 |
| FEAT-JOIN-007 | Perubahan peran/scope/terms dan persetujuan dampak | BR-JOIN-006, BR-JOIN-014, BR-JOIN-015, BR-JOIN-023, BR-JOIN-026 | SC-JOIN-010, SC-JOIN-016, SC-JOIN-019 |
| FEAT-JOIN-008 | Permintaan keluar dan pengakhiran partisipasi | BR-JOIN-011, BR-JOIN-015, BR-JOIN-016, BR-JOIN-017, BR-JOIN-021, BR-JOIN-023, BR-JOIN-026 | SC-JOIN-011, SC-JOIN-014, SC-JOIN-019, SC-JOIN-020 |
| FEAT-JOIN-009 | Penggantian peserta dan serah terima tanggung jawab | BR-JOIN-007, BR-JOIN-015, BR-JOIN-018, BR-JOIN-019, BR-JOIN-024, BR-JOIN-026 | SC-JOIN-012, SC-JOIN-013, SC-JOIN-017, SC-JOIN-020 |
| FEAT-JOIN-010 | Pembatasan/pemulihan, histori dan operasi pascaaktif | BR-JOIN-010, BR-JOIN-012, BR-JOIN-020, BR-JOIN-021, BR-JOIN-022, BR-JOIN-023, BR-JOIN-024, BR-JOIN-025 | SC-JOIN-014, SC-JOIN-015, SC-JOIN-016, SC-JOIN-017, SC-JOIN-018, SC-JOIN-019 |

## 11. Keputusan dan kesiapan
DEC-006/007/010/011/012/018/019/020 tetap relevan dan OPEN. [Daftar keputusan](../00-governance/decisions.md) merinci unit penerimaan/gate/outcome serta exit/ganti peserta/akses; diam bukan persetujuan. Semua detail proses, state dan pemetaan di dokumen ini adalah usulan turunan; arah blueprint tidak diubah.
Sesi7 kini lengkap sebagai draf bisnis untuk ditinjau: 26 BR/20 SC dan10 alokasi fitur, belum implementasi/validasi pelanggan. SPEC-JOIN/66 AC kini tersedia sebagai draf, belum diuji; SC bukan hasil uji. Langkah berikut sesi9 bisnis Agreement. Pendalaman Join sesi34 merekonsiliasi lagi setelah Agreement/Workspace/Acceptance/access-data tersedia.

## 12. Proses pascaaktif dan input/output
### 12.1 Pergantian wakil tanpa mengganti party
Pemicu: wakil lama pindah, mandat berakhir atau organisasi menunjuk wakil lain.
1. Identity menetapkan status actor/membership/mandat efektif; aksi bergantung hak lama langsung ditolak.
2. Koordinator menginventarisasi scope/keputusan/tugas wakil lama yang masih perlu pemilik, hanya metadata yang ia boleh lihat; operasi tidak membuka seluruh proyek.
3. Pihak berwenang menunjuk wakil baru dengan dasar/tindakan/scope; pemeriksaan Identity dan role/grant proyek baru dijalankan terpisah.
4. Tidak menulis ulang penerima acceptance historis atau mengganti ID party. Wakil baru meninjau keputusan/terms yang diperlukan untuk aksi barunya; histori sah lama tetap historis, bukan otomatis batal karena orang berganti.
5. Jika mandat/grant baru belum sah, tampilkan gap dan pemilik tindak lanjut; tidak menyalin login/token atau memberikan akses sementara universal.

### 12.2 Perubahan scope/ketentuan efektif
Input: partisipasi/revisi aktif, usul diff/alasan, daftar pihak/paket terdampak, sumber Agreement dan hak akses.
1. Pengusul berhak mencatat revisi proposed yang tertaut basis aktif.
2. Koordinator menilai dampak pada penanggung jawab, hasil/kriteria penerimaan, dependensi, kapasitas, biaya/ketentuan dan izin data; sumber belum tersedia diberi gap.
3. Pihak berwenang pada tiap keputusan approve/reject; calon/peserta menerima versi baru bila diwajibkan policy. Setiap bukti mencatat pihak/actor/otoritas/versi/waktu.
4. Sistem hanya menjadikan revisi baru efektif setelah gate yang diperlukan terpenuhi dan hak/versi diperiksa ulang. Basis lama tetap acuan pekerjaan yang masih sah selama usul belum berlaku; restriction efektif tetap menang atas akses lama.
5. Agreement menerima perubahan komitmen, Workspace memperbarui assignment/grant melalui keputusan sah, Orchestration kelak menerima perubahan dependensi. Bukti penerimaan terms bukan bukti penerimaan hasil.
Output: revisi efektif atau usul rejected/needs-action, jejak diff/dampak/otoritas dan tindak lanjut; tidak menganggap pengiriman notifikasi sebagai approval.

### 12.3 Keluar dan akhir partisipasi
Pemicu: party meminta keluar atau pengakhiran diajukan pihak berwenang; alasan, scope dan tanggal usul dicatat.
1. Periksa party/mandat tindakan; bedakan permintaan biasa, pengakhiran sah dan restriction darurat. Tidak menyimpulkan hak pembatalan hukum.
2. Inventarisasi tugas/hasil terbuka, penerimaan hasil, dokumen berizin, pembayaran/ketentuan yang perlu tindak lanjut, ketergantungan dan grant; beri pemilik/alasan/gap.
3. Ajukan exit plan berisi scope/waktu efektif yang diminta, kebutuhan penerus/handoff, pihak terdampak dan approval/exception policy. Jika policy belum ada, tahan keputusan yang bergantung; tidak menganggap diam setuju.
4. Setelah keputusan efektif sah, catat ended hanya pada scope terkait; hentikan hak operasional yang bergantung. Jika waktu efektif mendatang, status pending-effective dan sumber waktu sistem diperlukan, bukan jam perangkat.
5. Handoff yang belum siap tetap pending/needs-action dengan pemilik; jangan mempertahankan hak yang sudah dicabut untuk menutup gap. Pengganti boleh belum ada bila policy pengakhiran memungkinkan, tanpa menyatakan tanggung jawab terbuka sudah selesai.
6. Simpan histori sesuai hak/retensi; kewajiban/biaya/sengketa dan penerimaan hasil tetap Agreement/Acceptance/Commercial. Proyek/kolaborasi keseluruhan tidak otomatis closed atau lunas.
Output: exit-requested/rejected/pending-effective/ended pada scope, alasan/otoritas/waktu dan daftar tindak lanjut; gap tidak hilang dari laporan.

### 12.4 Penggantian party dan serah terima
Input: partisipasi lama/scope, replacement_case, calon party baru, dasar kebutuhan/kapasitas dan exit plan.
1. Hubungkan kasus penggantian ke sumber lama tanpa mengubah identitas/histori. Pergantian wakil memakai12.1, bukan membuat perusahaan baru.
2. Calon baru menjalani alur masuk/kelayakan/approval/acceptance dan grantnya sendiri. Mitra lama yang sudah dikenal tetap tidak melewati gate.
3. Koordinator menyusun paket handoff: lingkup/versi, tugas/hasil/dokumen yang boleh dibagi, status terbuka, risiko, tanggung jawab yang diteruskan, pihak menerima dan rencana transisi.
4. Pihak terdampak menyetujui perubahan tanggung jawab/terms sesuai mandat; penerima sah mencatat receipt handoff. Dokumen privat yang belum diizinkan tidak ikut disalin.
5. Periksa jadwal efektif pengakhiran lama/aktivasi baru; overlap hanya jika scope/penanggung jawab/kapasitas dan hak masing-masing disahkan, bukan duplikasi satu tanggung jawab atau pool. Jangan menyatakan perpindahan sudah efektif hanya karena calon menerima undangan.
6. Aksi handoff yang sah menghubungkan penanggung jawab lama dan baru dengan waktu efektif; kegagalan dependensi ditampilkan needs-action dan direkonsiliasi, bukan hasil palsu berhasil. Hak lama yang sudah tidak efektif tetap ditolak.
Output: participant baru tertaut, handoff accepted/pending/rejected dan sumber keputusan. Handoff accepted bukan hasil kerja accepted; Acceptance memeriksa hasil tersendiri. Pembatalan replacement sebelum efektif tidak menghapus histori atau memulihkan grant terminal.

### 12.5 Pembatasan, keberatan dan pemulihan
Pihak berotoritas bisa membatasi scope berdasarkan policy/kasus dengan reason dan waktu, tanpa menunggu pengganti/handoff. Operasi hanya membantu kasus yang ditugaskan; keputusan pembatasan/review harus punya sumber otoritas.
Pembatasan akses tidak mengakhiri kontrak/menetapkan bersalah atau menurunkan reputasi otomatis. Catat pihak terdampak dan gap kelanjutan kerja. Keberatan masuk kasus review dengan pemilik/rujukan bukti berizin; review tidak otomatis menunda pembatasan efektif.
Pemulihan memeriksa status sumber terbaru, dasar pembatasan, siapa berwenang, versi peran/terms dan grant apa yang masih sah. Jika sumber belum lengkap, tetap blocked/needs-action. Jika ended, pakai siklus baru tertaut; bila hanya restriction diangkat, jangan hidupkan mandat/grant yang secara independen sudah revoked/expired.

## 13. Lifecycle pascaaktif — U, bukan policy yang disahkan
Pisahkan perubahan, eligibility akses, partisipasi dan handoff. Label proposal tidak mengganti state domain secara tersirat.
| Objek / dari | Pemicu/aktor/gate | Ke / efek |
|---|---|---|
| Usul perubahan proposed | Review pihak berwenang terhadap basis/versi dan dampak | approved/rejected; approved belum efektif bila gate penerimaan masih kurang |
| Usul approved | Penerimaan pihak/gate Agreement dan hak efektif lengkap | effective; revisi sebelumnya historis, scope baru menjadi acuan |
| Partisipasi active | Party/pemilik sah mengajukan exit | active dengan exit-requested; kewajiban/hak masih mengikuti sumber efektif |
| Exit-requested | Approver/exception sah menetapkan waktu/scope akhir | pending-effective atau ended saat waktu efektif; tidak menganggap tersimpan berarti sudah akhir |
| Exit-requested | Ditolak/dibatalkan sebelum efektif dengan hak sah | active pada basis sah, jejak usul tidak hilang; tidak mencabut restriction independen |
| Active/pending exit | Restriction efektif oleh otoritas sesuai scope | Eligibility akses restricted; metadata partisipasi tidak membuktikan izin bertindak |
| Restricted | Review pemulihan sah dan sumber/gate efektif lengkap | Restriction dapat diangkat; grant revoked/expired/partisipasi ended tidak dipulihkan otomatis |
| Partisipasi ended | Pihak ingin kembali | Tetap ended; permintaan/siklus baru tertaut dengan gate dan grant baru |
| Replacement proposed | Calon baru diterima melalui alur masuk dan perubahan efektif sah | replacement-ready/transitioning/effective sesuai bukti; bukan menimpa peserta lama |
| Handoff proposed | Penerima sah meninjau sumber berizin dan pihak terkait approve | accepted/rejected/needs-action; receipt bukan acceptance hasil |
| Handoff needs-action | Gap berizin dilengkapi dan review ulang | accepted hanya atas versi/basis terbaru; retry tidak menggandakan receipt/assignment |

Waktu efektif direkam bersama waktu pencatatan, sumber urutan dan zona. Angka notice period, durasi grace/akses historis, TTL dan SLA belum dipilih. Status efektif mendatang perlu pemeriksaan waktu pada setiap aksi; processing event tertunda tidak memperpanjang hak lama.
Exit/penggantian satu paket tidak mengakhiri paket lain; syarat bersama dan pool harus dievaluasi ulang eksplisit. Kolaborasi aktif tidak dijamin berlanjut jika peserta wajib hilang: tandai kebutuhan review pada pemilik Agreement, tanpa mengarang transisi proyek/kontrak otomatis.

## 14. Pengecualian, hak data dan kontrak modul
| Kasus | Tindakan / pemilik | Batas |
|---|---|---|
| Pengganti belum ada, exit efektif atau revoke sudah berlaku | Koordinator menetapkan tindak lanjut/gap pada scope; hak lama tetap ditolak | Tidak memaksa orang/pihak bekerja atau mengarang pembatalan hukum |
| Calon mengganti terms saat transisi | Tahan aksi efektif yang bergantung, review ulang diff/pihak terdampak | Bukan menyalin acceptance atau assignment lama |
| Penerima handoff tidak boleh membaca dokumen sumber | Pemilik data memberi dasar izin sah atau handoff mencatat gap | Tidak membuka snapshot/berkas privat lewat akses dukungan |
| Ada keputusan exit/activate/replacement bersaing | Cek versi/otoritas efektif, satu urutan sumber; konflik perlu rekonsiliasi | Retry atau callback lama tidak menghasilkan peserta/assignment/grant ganda |
| Histori dibutuhkan setelah exit | Periksa resource/tujuan/hak historis/retensi saat baca/ekspor/serah | Pernah aktif bukan hak baca abadi, tidak auto-publish pengalaman |
| Sengketa biaya/hasil/otoritas | Kasus beralasan dengan pemilik/escalation sesuai Agreement/Identity/Acceptance | Tuduhan bukan fakta atau reputasi buruk otomatis; tidak menetapkan mekanisme arbitrase rekaan |

| Pemilik modul | Input/output konseptual Join | Aturan dampak/gagal |
|---|---|---|
| Identity | Actor/party, membership/mandat efektif, pergantian wakil/eligibility change | Revoke segera efektif pada aksi baru; ganti actor bukan ganti organisasi |
| Opportunity | Handoff009, basis seleksi/versi/scope; outcome Join bersumber | Closed tidak dibuka ulang; accepted/progress tidak disamakan active, callback usang diabaikan/direkonsiliasi |
| Agreement | Rujukan terms/komitmen, perubahan scope/tanggung jawab/exit/ganti peserta | Keputusan Join harus cocok dengan perubahan sah; jika belum final, tampilkan blocker, tidak auto-batal/lunas |
| Workspace / access-data | Rujukan partisipasi/peran/scope/otoritas/izin dan waktu efektif untuk grant/assignment | Join active bukan grant; pengakhiran hanya hak bergantung, grant independen dinilai sendiri, hak historis policy |
| Acceptance | Status hasil menunggu pemeriksaan/perbaikan/penerimaan dan pihak berwenang | Receipt handoff atau ended tidak mengubah hasil menjadi diterima |
| Capability / Trust | Konfirmasi kapasitas/bukti calon baru yang relevan/berizin | Available/verified berscope bukan jaminan kapasitas, sertifikat/score tidak dipindah antarparty |
| Orchestration (planned) | Perubahan penanggung jawab/jadwal/dependensi disetujui | Join tidak menggeser jadwal pihak lain otomatis; gap dipantau pemilik |
| Operations / Insights | Kasus, jejak, sumber durasi/gap, outcome/kohor | Audit aman, sumber parsial ditandai, approval/receipt tidak mengganti North Star |
| Integrations-events / quality-operations (planned) | logical_action_id, object/source revision, waktu efektif/rekam, otoritas dan outcome | Kontrak konseptual, bukan broker/API tersedia; timeout/duplikat/usang perlu rekonsiliasi tanpa membuka akses lama |

Operasi manual: susun exit/replace checklist bersama pemilik berwenang, inventarisasi metadata yang boleh diketahui, bantu penugasan reviewer, catat bukti/keputusan yang benar-benar ada dan waktu bantuan. Dilarang mengisi persetujuan fiktif, menghubungi pihak luar dalam sesi ini atau menyalin data privat ke audit. Notifikasi membawa rujukan minimal, dicek ulang izin saat kirim; delivery gagal dipantau terpisah dari efek domain.

## 15. Metrik, risiko dan contoh pascaaktif
| Ukuran usulan | Definisi / sumber | Batas penghitungan |
|---|---|---|
| Exit menunggu keputusan | Jumlah request exit belum efektif per scope/kohor dan umur sejak request, dari exit case/revision | Bukan jumlah perusahaan unik jika satu party banyak paket; jelaskan unit |
| Gap transisi | Kasus efektif dengan pengganti/handoff/akses belum siap beserta penanggung jawab, status dan umur | Jangan mengubah gap ke nol karena notifikasi terkirim atau tidak boleh melihat sumber; tandai coverage |
| Waktu penggantian | Dari replacement request sah sampai calon active dan handoff efektif yang diperlukan; milestone sumber terpisah | Pending/cancelled/rejected ditampilkan, tidak reset jam saat revisi atau menghitung retry sebagai transisi baru |
| Mutu handoff | Accepted/rejected/needs-action menurut scope/versi/jendela; sumber receipt sah dan daftar item terbuka | Accepted receipt bukan hasil diterima/penyelesaian kewajiban; data privat tidak masuk sinyal tersembunyi |
| Beban/konflik operasi | Waktu aktual/estimasi berlabel per kasus, reason konflik/retry/keberatan dan hasil tindak lanjut | Tidak mengarang tarif/biaya/SLA; unknown berbeda nol |

Semua laporan wajib definisi versi, unit party/paket/kasus, kohor, jendela/zona, cutoff sumber, pembilang/penyebut dan kategori unknown/pending/keluar/tak bergabung. Denominator nol tidak dihitung sukses; akses parsial diberi coverage. Jumlah undangan/active/replacement bukan kolaborasi berhasil. North Star tetap BP-16 dan membutuhkan konfirmasi hasil dari modul pemilik.
| Risiko | Bukti yang harus ditinjau | Mitigasi dan keputusan OPEN |
|---|---|---|
| Wakil baru mendapat hak aktor lama | Dasar membership/mandat/grant/atribusi | BR013/021; DEC-006/007/019 |
| Exit menyembunyikan tanggung jawab atau hasil terbuka | Exit plan, tugas, sumber hasil/komitmen, penerima | BR015–019; DEC-020 dan Agreement/Acceptance |
| Darurat ditunda demi handoff atau restore menghidupkan grant terminal | Urutan sumber hak dan case/review | BR020–022/024; DEC-011/020 |
| Pergantian party hanya rename atau pool digandakan | ID party, acceptance/versi, kapasitas/shared scope | BR018/026; DEC-014/019/020 |
| Perselisihan dianggap otomatis bersalah/lunas | Reason dan keputusan sah modul pemilik | BR023/017; DEC-010/020 |

Ilustrasi A (BP-11): B menyediakan teknologi pada dua paket; wakilnya berganti dari b1 ke b2. B tetap party peserta, b2 perlu mandat/grant sendiri. Kemudian C diusulkan menggantikan B hanya paket1. C melewati gate baru, item handoff/izin diperiksa dan penanggung jawab efektif ditetapkan. Paket2 B tidak otomatis ended; kapasitas pool yang sama tidak dihitung dua kali. Jika b1 sudah direvoke, kebutuhan handoff tidak membuat haknya tetap aktif. Dokumen diterima C bukan bukti A menerima hasil teknologi atau membayar B. Ini ilustrasi, bukan fakta klien/keputusan legal.

## 16. Batas peninjauan dan pekerjaan berikutnya
26 BR memiliki skenario bisnis dan fitur/AC langsung pada SPEC-JOIN;20 SC tetap Given/When/Then bisnis belum dijalankan, bukan AC tambahan. Pemeriksaan draf mencakup ID/rujukan/lifecycle/hak dan pemisahan status lintas modul. Spesifikasi fitur66 AC tersedia terpisah dan belum diuji.
Sesi8 telah merinci tiap FEAT-JOIN-001–010 pada SPEC-JOIN: sumber/fase/dependensi, aktor/akses, layar/aksi/field/validasi, status/normal/alternatif/gagal/retry, efek/notifikasi/audit dan AC positif/negatif termasuk scope parsial/versi/expiry/konflik/revoke. Gunakan sumber terbaru dan rekonsiliasi DEC-019/020; jangan menganggap rekomendasi disahkan. Keseluruhan proyek belum siap implementasi/approved dan audit akhir plan tetap menunggu semua modul/dokumen pendukung.

## Pendalaman34 —17 November2026
[Review lengkap](../00-governance/reviews/34-join.md):66 varian per-AC,16 fixtures dan5 isu policy.26 BR/66 AC baseline tetap,belum tes aplikasi/approved.
Penjelas U:wakil B1→B2 berbeda party B→C. Attribution/historical approval tetap actor lama,mandate/grant B2 atau participation C perlu source gates sendiri. Approval/acceptance/active/grant-ready/whole-collaboration readiness dipisah;Agreement dapat disiapkan sebelum Join active tanpa gate melingkar.
Exit-requested belum ended/free obligations;effective rights revoke/end tidak menunggu handoff/pengganti/projection. Partial package/independent rights tidak blanket revoke;shared pool danresponsibility overlap perlu coherent source transition. Receipt handoff bukan accepted hasil/paid.
Concurrent exit/activate/replace perlu current authority/base version/source ordering/known outcome;tidak menjanjikan transaksi global atau memperbolehkan duplicate effective grants. Unknown audit/effect reconcile sebelum retry;delivery bukan consent,restore restriction bukan revive terminal grants.
DEC019/020/006/007/021/023/024/029/032 terkait tetap OPEN. Review desain34 selesai setelah simpan,next35 Agreement,rekonsiliasi/simulasi/audit43–45 masih perlu.
