# BUS-JOIN — Pembentukan partisipasi kolaborasi

| Metadata | Nilai |
|---|---|
| ID | BUS-JOIN |
| Status | draft parsial sesi 7; belum review-ready/approved |
| Tanggal | 7 November 2026 |
| Sumber | [Blueprint](../Business_Orchestration_Network.md), terutama BP-04, BP-06 §6.2, BP-07–09, BP-11–13; BP-16/19 untuk metrik/operasi |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | 607075d63382c0b2c156f26a9cc660194a033570 |
| Kontrak tersedia | [Identity](../02-features/01-identity.md) C-01–08; [Opportunity](../02-features/03-opportunity.md) fitur009 dan AC045–050 |
| Fase | Usulan P1 undangan/minat, persetujuan dan penerimaan dasar; AI/skor universal/pembayaran kompleks tetap lanjutan |
| Cakupan nyata | Aktor, objek, alur masuk sampai gate aktif, 12 BR, 8 SC bisnis, operasi/metrik awal dan 5 alokasi fitur planned |
| Belum dituntaskan | Keluar/ganti peserta, perubahan pascaaktif, otoritas dan dampak grant/histori rinci, skenario lanjut dan audit modul lengkap; belum ada file fitur/AC Join |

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

## 5. Aturan bisnis awal
Semua detail U mengikuti sumber B yang disebut; aturan belum lengkap untuk modul secara keseluruhan.

| ID | Ketentuan | Sumber / alasan dan pengecualian |
|---|---|---|
| BR-JOIN-001 | Permintaan mencatat pihak pengusul/target, konteks kolaborasi/paket/asal dan versi; target pihak berbeda dari penerima kontak manusia. | BP-04, BP-06 §6.2, BP-07; hindari penerimaan pihak yang salah |
| BR-JOIN-002 | Setiap aksi mewakili organisasi memeriksa actor/party, membership efektif bila dipersyaratkan Identity, mandat tindakan/scope dan status saat commit; independen bertindak untuk diri. | BP-04/08/12; role admin atau grant baca bukan mandat bisnis |
| BR-JOIN-003 | Mitra dikenal, minat baru dan handoff pilihan sah boleh memakai jalur masuk berbeda, tetapi gate kelayakan/persetujuan/penerimaan tetap dipenuhi; sumber tidak direkayasa. | BP-05, BP-06 §6.2, BP-08/13; tidak membuat keputusan Opportunity fiktif pada undangan langsung |
| BR-JOIN-004 | Handoff hanya dipakai jika keputusan/basis versi/party/izin masih efektif; data diberikan sesuai tujuan seleksi dan lingkup penerima. | BP-07/08/12; SPEC-OPPORTUNITY009/AC045–050; snapshot bukan hak baca abadi |
| BR-JOIN-005 | Approval pemilik dan acceptance calon adalah bukti keputusan terpisah, masing-masing oleh pihak berwenang atas versi yang sama. | BP-06 §6.2, BP-08/09; sponsor tidak menerima atas nama vendor tanpa otoritas khusus sah |
| BR-JOIN-006 | Penerimaan menyebut versi peran, scope/paket, tanggung jawab, ketentuan dan kebutuhan akses yang ditinjau; perubahan material tidak mewarisi acceptance lama. | BP-08/09/12; unit acceptance dan metode pembuktian DEC-019/DEC-006 masih OPEN |
| BR-JOIN-007 | Active partisipasi hanya bila gate wajib lengkap dan efektif; active satu peserta tidak menjamin kolaborasi/proyek active. | BP-08/09/13; ketentuan/penanggung jawab/kriteria hasil yang belum sepakat adalah blocker terkait Agreement |
| BR-JOIN-008 | Membership organisasi, mandat, partisipasi party dan grant akun/resource proyek adalah dimensi terpisah; akses minimum seleksi bukan akses pelaksanaan. | BP-04/08/12; setiap anggota tidak otomatis ikut seluruh proyek organisasi |
| BR-JOIN-009 | Declined, withdrawn/cancelled sebelum aktif, expiry dan delivery adalah dimensi/hasil beralasan; diam/terkirim/gagal kirim bukan acceptance. | BP-08/12; TTL dan aturan batas waktu DEC-012/019; tanpa policy tahan aksi bergantung |
| BR-JOIN-010 | Mutasi/keputusan mencatat actor/party/objek/versi/otoritas/waktu efektif dan rekam; logical_action_id/versi mencegah permintaan/persetujuan/grant ganda pada retry/konflik. | BP-12; mengikuti kontrak Identity; bukti keputusan konsisten dengan mutasi, timeout direkonsiliasi |
| BR-JOIN-011 | Pencabutan hak/mandat efektif segera menolak aksi baru yang bergantung; restore tidak menghidupkan acceptance/grant terminal otomatis. Perubahan hubungan aktif memerlukan kajian/otoritas/handoff, bukan edit peluang sepihak. | BP-08/09/12; detail suspend/exit/replace belum dituntaskan, DEC-020 |
| BR-JOIN-012 | Outcome ke Opportunity memisahkan pending/evaluasi/approved/accepted/active/rejected menurut sumber; selected-not-joined tetap terlihat, callback duplikat/usang tidak mengubah keadaan terbaru. | BP-08/13/16; accepted metadata Opportunity tidak otomatis berarti active, pemetaan final DEC-019 |

## 6. Lifecycle awal dan dimensi terpisah
Nama state rinci adalah U. Matriks berikut hanya alur masuk; transisi pascaaktif belum lengkap.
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
| Konversi partisipasi | Party/paket active dari kohor permintaan menurut definisi / permintaan matang yang relevan | Approved/accepted belum active; pending/declined/rejected/expired terpisah; multi-paket/kohor final belum lengkap |
| Waktu menuju active | Dari permintaan sah sampai active pertama pada versi/pihak/scope yang sama | Tampilkan pending/umur, waktu tunggu approval/acceptance/akses; jangan reset diam-diam saat terms direvisi |
| Beban bantuan | Durasi aktual/estimasi berlabel per kasus dan alasan hambatan | Unknown bukan nol, biaya hanya bila ada dasar sah; tanpa tarif/target rekaan |

North Star blueprint tetap kolaborasi selesai dengan hasil dikonfirmasi, bukan undangan/partisipasi active. Risiko utama: pihak salah menerima, mandat usang, beda versi ketentuan, akses berlebihan dan metrik menganggap selected/accepted sebagai hasil bisnis. Responsnya pemeriksaan hak/versi, bukti persetujuan terpisah dan sumber outcome jelas. Risiko/mitigasi exit/ganti peserta dan pemulihan akses masih pekerjaan lanjutan.
A dari BP-11: A mengundang B teknologi dan D profesional keamanan. Wakil B yang hanya anggota boleh membaca sesuai izin tetapi belum tentu menerima; D menerima untuk dirinya. Bila A mengubah scope setelah B approve/accept versi lama, perlu review versi baru. D active tidak membuat kolaborasi A/B/D active jika tanggung jawab/kriteria hasil belum lengkap. Ini ilustrasi, bukan kejadian klien nyata.

## 9. Skenario peninjauan bisnis awal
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

## 10. Alokasi fitur awal — seluruhnya planned
Ini daftar turunan untuk sesi8, bukan fitur substantif/AC tersedia. Daftar belum lengkap untuk keluar/ganti peserta dan audit modul.
| ID planned | Cakupan | BR sumber | SC awal |
|---|---|---|---|
| FEAT-JOIN-001 | Permintaan masuk/target/sumber/handoff | BR-JOIN-001, BR-JOIN-003, BR-JOIN-004 | SC-JOIN-001, SC-JOIN-002 |
| FEAT-JOIN-002 | Evaluasi dan approval pemilik | BR-JOIN-002, BR-JOIN-003, BR-JOIN-005 | SC-JOIN-002, SC-JOIN-003 |
| FEAT-JOIN-003 | Review/penerimaan peran/scope/terms versi tertentu | BR-JOIN-002, BR-JOIN-005, BR-JOIN-006, BR-JOIN-009 | SC-JOIN-001, SC-JOIN-003, SC-JOIN-004 |
| FEAT-JOIN-004 | Aktivasi partisipasi dan kesiapan akses | BR-JOIN-007, BR-JOIN-008, BR-JOIN-011 | SC-JOIN-004, SC-JOIN-005, SC-JOIN-007 |
| FEAT-JOIN-005 | Outcome, rekonsiliasi/audit dan bantuan awal | BR-JOIN-009, BR-JOIN-010, BR-JOIN-012 | SC-JOIN-006, SC-JOIN-008 |

## 11. Keputusan dan titik lanjut sesi 7
DEC-006/007/010/012/018 tetap relevan dan OPEN. [Daftar keputusan](../00-governance/decisions.md) memuat DEC-019 tentang unit penerimaan/gate/outcome serta DEC-020 tentang exit/ganti peserta/akses yang harus dirinci, bukan disahkan.
Sesi7 belum selesai. Lanjutkan BR-JOIN-013 dan SC-JOIN-009: keluar/ganti peserta, pengalihan tanggung jawab, dampak akses/histori/pencabutan dan pemulihan, perubahan pascaaktif, exception/konflik/operasi/metrik lanjut; lengkapi kontrak Agreement/Workspace dan alokasi fitur tanpa menduplikasi Identity. Setelah audit seluruh modul baru boleh review-ready dan lanjut sesi8. Tidak ada file fitur Join atau AC-JOIN yang dihitung selesai.
