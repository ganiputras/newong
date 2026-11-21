# BUS-WORKSPACE — Pelaksanaan kerja, dokumen dan koordinasi proyek

## Contoh alur bisnis

Pelaksana B menyelesaikan tugas integrasi dan ingin menyerahkan berkas untuk ditinjau A.

**Langkah kerja.** Catat klaim selesai pada tugas. Kemudian kirim versi berkas, rujukan paket dan kriteria yang digunakan. Bila unggahan terhenti, telusuri kiriman yang tercatat sebelum mengulanginya.

**Hasil yang diperiksa.** Pemeriksa memperoleh daftar berkas yang tepat. Tugas dapat terlihat selesai sementara kiriman masih menunggu putusan penerimaan.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/06-workspace.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-WORKSPACE |
| Status | review-ready sebagai draf bisnis sesi11; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | Bisnis10 November2026; rujukan fitur diperbarui11 November2026 |
| Sumber arah | [Blueprint](../Business_Orchestration_Network.md), BP-06 §6.3/6.4, BP-07/08/09/11/12/13; BP-14/16/17/18/19/20 terkait |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | e9b1d4bd168cf5b720c2c3e5eb76b18bdb0bab6e |
| Fondasi | [Identity](../02-features/01-identity.md), [Join](../02-features/04-join.md), [Agreement](../02-features/05-agreement.md) §5 |
| Sumber Agreement | bisnis df4f50e6d172c0d9688b6b03540b07115dcd3dae; fitur d7526474d63c769a1946191bc4bac20bd2fd9a90 |
| Cakupan | Proses/aktor/lifecycle,26 BR/20 SC;10 fitur/66 AC nyata pada sesi12, seluruh AC belum dieksekusi |
| Fase | P1 tugas/hasil/dokumen/diskusi/jadwal/dependensi sederhana/persetujuan/templat dasar usulan; P2 orkestrasi dan integrasi lanjut, AI/skor universal/pembayaran kompleks lanjutan |
| Dependensi planned | Acceptance, Orchestration, Trust, Commercial, Operations/Insights dan6 dokumen lintas/delivery |
| Keputusan OPEN | DEC-006/007/008/009/010/019–023 terkait; DEC-024/025/026 dirinci pada [decisions](../00-governance/decisions.md) |

## 1. Tujuan, nilai dan batas proses
Membuat pekerjaan lintas pihak berjalan dengan penanggung jawab, basis komitmen dan bukti yang dapat ditelusuri. Pelaksana mengetahui apa yang dikerjakan dan input yang diperlukan; koordinator melihat hambatan; pemeriksa menerima versi hasil yang benar. Dokumen dan diskusi tidak lagi kehilangan konteks keputusan.

**B** = arah blueprint; **U** = usulan turunan; **A** = ilustrasi. Nama status, unit workspace, checklist/gate, pemetaan tugas/hasil dan formula laporan adalah U. Tidak ada keputusan pemilik baru, wawancara, uji pelanggan, harga, SLA, metode penyimpanan/antivirus/vendor, validitas hukum atau integrasi tersedia yang diklaim. Policy wajib belum dipilih menahan aksi bergantung, bukan diisi default.

Workspace mengelola pelaksanaan tugas, versi output/dokumen, diskusi, jadwal/rincian dependensi dan catatan bantuan. Agreement memiliki ketentuan/criteria/perubahan komitmen; Join memiliki partisipasi; Identity memiliki mandat/hak; Acceptance memiliki keputusan kualitas hasil. Pembuatan ruang, active peserta, task done, submission sent, handoff receipt, hasil accepted, closed, arsip dan pembayaran adalah dimensi berbeda.
Pembeli layanan platform tetap organisasi koordinator menurut BP-14; kompensasi proyek dan fee langganan tidak ditetapkan Workspace. Akses peserta undangan terbatas scope sah dan tidak otomatis menjadi pembeli paket. Workspace juga tidak menjadi mesin auto-pay/escrow, skor universal, penjadwal otonom atau AI wajib P1.

## 2. Aktor dan kewenangan
| Aktor/fungsi | Tugas/manfaat | Batas kewenangan |
|---|---|---|
| Pemilik kolaborasi/sponsor | Memastikan pelaksanaan sesuai tujuan/komitmen, keputusan dalam mandatnya | Tidak approve atas nama mitra atau otomatis membuka seluruh data pihak lain |
| Koordinator proyek | Menata ruang/tugas/jadwal/dependensi, mengusulkan tindak lanjut | Edit rencana bukan hak mengubah komitmen/criteria/biaya sepihak |
| Wakil pihak peserta | Menyetujui penugasan/perubahan yang masuk mandat party dan scope | Membership/admin/read grant berbeda dari mandat keputusan |
| Primary hasil | Menjaga akuntabilitas satu hasil dan kelengkapan serahan | Tidak otomatis menjadi pemberi penerimaan |
| Owner tugas/pelaksana | Menjalankan rincian tugas, memberi update/bukti/hambatan | Assignment bukan grant otomatis atau transfer komitmen party |
| Pemberi penerimaan hasil | Menilai versi hasil sesuai criteria melalui Acceptance | Hak menerima hasil tertentu bukan approve seluruh terms/dana |
| Pemberi/penerima input | Menyerahkan/memeriksa kesiapan input pada dependensi tertentu | Receipt input bukan penerimaan mutu final/ownership/pembayaran |
| Pemilik/reviewer dokumen | Mengelola sumber/versi/pemirsa/izin tujuan | Link/mention tidak boleh membuka data klien/pihak ketiga tanpa hak |
| Pengelola templat/SOP | Menyusun struktur berizin, applicability dan perubahan versi | Tidak menyalin bukti/approval/grant proyek asal |
| Operasi platform | Bantuan penggunaan/reconciliation berkasus, catat waktu/hasil | Tidak mengisi done/approve/accept tanpa mandat atau menilai sengketa bisnis secara otomatis |

Pemilik proses adalah pemilik/koordinator kolaborasi bersama wakil pihak dan pemilik hasil untuk tanggung jawabnya masing-masing. Fungsi dapat dirangkap hanya sesuai mandat/policy konflik; individu/kuorum belum dipilih (DEC-006/024).

## 3. Istilah, input, output dan pemicu
| Objek/input | Informasi pokok | Output/invariant |
|---|---|---|
| Workspace/proyek | ID, kolaborasi, owner/koordinator, scope/paket, readiness, fase | Ruang preparation tidak sama active collaboration atau grant-ready |
| Baseline efektif | Paket/hasil/primary/penerima/criteria/jadwal/ketentuan dan source revision | Basis eksekusi per scope, bukan dokumen current tanpa versi |
| Partisipasi/hak | Join stage/scope, actor/party, mandat/grant/effective_at | Hak saat aksi, bukan daftar nama anggota semua proyek |
| Tugas/checklist | ID/jenis/parent, hasil/baseline, owner/pelaksana, status/bukti | Rincian internal terpisah deliverable pelanggan; satu hasil tidak dihitung per subtask |
| Output/submission | Hasil/version/criteria/bukti/pengusul/target penerima, delivery/ack | Versi serahan tetap; pending ack bukan hasil diterima |
| Input/handoff | Source result/document version, kondisi penggunaan, recipient/receipt | Kesiapan pakai input berbeda dari penerimaan kualitas pelanggan |
| Dokumen | Identitas/sumber/klasifikasi/pemirsa/versi/rujukan | Revisi baru tidak overwrite bukti lama, hak pihak ketiga tetap |
| Diskusi/aktivitas | Konteks/thread/versi/penulis/pemirsa/notifikasi | Diskusi bukan bukti formal pengganti keputusan wajib |
| Jadwal/dependensi | Rencana/aktual/komitmen, zona/sumber, input/owner | Keterlambatan menampilkan dampak, tidak auto-shift tenggat |
| Templat/SOP/indikator | Struktur/versi/pemilik/izin/applicability/definisi metrik | Instans baru perlu pemetaan tanpa data/keputusan/status lama |
| Kasus/arsip/laporan | Reason/sumber/otoritas/waktu, kewajiban/histori/coverage | Arsip bukan close bisnis/success/paid; bantuan dan rasio bersumber |

Pemicu: persiapan kolaborasi, baseline efektif, pemberian tugas, progres/hambatan, bukti siap diperiksa, input siap diserahkan, perubahan baseline/peserta, adopsi templat atau arsip. Awal pekerjaan yang berkomitmen membutuhkan basis/owner/criteria/partisipasi/hak yang sah pada scope terkait. Akhir proses Workspace: update pelaksanaan tercatat; serahan tertaut ke Acceptance atau pending dengan owner gap; perubahan terkonfirmasi penerapannya; arsip administratif sesuai policy. Keputusan mutu/dana/penutupan kolaborasi tetap di sumbernya.

## 4. Proses normal dan handoff
### 4.1 Persiapan dan pembentukan kerja
1. Koordinator memilih konteks party/kolaborasi dan scope berizin, membuat ruang preparation tanpa memperluas grant. Pembuatan berulang direkonsiliasi menggunakan sumber/ID aksi.
2. Rujuk baseline Agreement efektif per paket, Join/Identity dan gap readiness. Baseline dapat efektif sebelum ruang/Join active; tidak membuat syarat melingkar.
3. Susun hasil, tugas/subtask/checklist dan jenis internal/komitmen. Tautkan primary hasil/penerima/criteria dari sumber serta satu owner tugas, pelaksana, input dan jadwal.
4. Periksa mandat/partisipasi/grant dan minimum execution per scope. Tugas belum siap tampil gap/owner; persiapan tetap terbatas aksi yang diizinkan policy.
5. Mulai kerja hanya atas otoritas/basis yang sah; peristiwa active peserta atau pembuatan ruang tidak langsung membuat semua task ready.

### 4.2 Pelaksanaan, dokumen dan koordinasi
1. Pelaksana berhak memperbarui status/ringkasan bukti, actual time yang memang diketahui, dan hambatan/input terkait. Perubahan penting mempunyai jejak.
2. Pemilik dokumen menautkan/mengunggah versi, sumber dan pemirsa. Format/ukuran/pemeriksaan wajib mengikuti policy yang ditetapkan; source unavailable/unreviewed tidak dianggap usable bila gate mewajibkan.
3. Diskusi menempel konteks tugas/hasil/dokumen; hanya pemirsa berhak dapat melihat/di-mention. Usul keputusan formal dirujuk Agreement/Acceptance, bukan auto-execute dari chat.
4. Koordinator melihat rencana/komitmen/aktual dan dependensi sederhana. Saat B terlambat, C/D melihat dampak berizin, owner gap/tindak lanjut; tenggat komitmen tidak otomatis berubah.
5. Perubahan yang melampaui kewenangan rincian operasional diajukan ke Agreement, dengan diff/impact/pihak terdampak.

### 4.3 Selesai kerja, serahan dan pemeriksaan
1. Pelaksana menyatakan done sesuai checklist/bukti, bukan hasil accepted. Primary/pengusul sah menyiapkan submission ID/versi, output/bukti/criteria/baseline dan penerima berwenang.
2. Bekukan rujukan versi serahan; kirim rujukan aman ke Acceptance. Bedakan requested/pending/ack/failed/unknown dan status mutu di sumber.
3. Rework/koreksi menghasilkan versi atau siklus tertaut, tidak mengganti bukti keputusan yang sudah dibuat. Koreksi status kerja harus beralasan/histori sesuai policy.
4. Handoff input kepada pekerjaan berikut mencatat versi dan receipt penggunaan yang diwajibkan, tanpa menandai hasil pelanggan diterima atau memberi hak publikasi.
5. Hasil Acceptance ditampilkan sebagai status bersumber/revision/cutoff; tidak dapat diedit bebas dari task board atau diturunkan dari completion checklist.

### 4.4 Perubahan, transisi, templat dan arsip
1. Revisi baseline efektif menghasilkan kajian penerapan ke scope/tugas/criteria/jadwal. Tampilkan source effective revision versus application status; aksi membutuhkan v2 ditahan jika proyeksi masih v1.
2. Exit/replace/revoke meninjau assignment/input/dokumen/handoff dan owner tanggung jawab. Revoke langsung, tidak menunggu pengganti; grant baru tetap perlu keputusan sumber.
3. Templat disusun dari struktur yang boleh dipakai, dipatok versi dan applicability. Proyek baru memetakan owner/criteria/jadwal/izin; v2 templat tidak mengubah instans v1 otomatis.
4. Arsip administratif hanya oleh otoritas/checklist policy. Hasil rework/kewajiban terbuka tetap terlihat sesuai izin; restore tidak menghidupkan grant terminal atau mengubah kontrak/hasil/dana.
5. Kasus aplikasi ke support; masalah hasil/terms ke pihak berwenang sesuai jalur disepakati. Catat sumber/durasi/batas bantuan, bukan validasi pelanggan/hukum fiktif.

## 5. Aturan bisnis
Setiap baris mempertahankan sumber B serta rincian U. Ketentuan turunan memerlukan review; bukan keputusan pemilik.
| ID | Ketentuan | Sumber/alasan/batas |
|---|---|---|
| BR-WORKSPACE-001 | **Konteks ruang kerja.** Ruang kerja mempunyai ID dan rujukan kolaborasi/proyek, pihak pemilik/koordinator dan scope paket/hasil. Satu tampilan tidak menyatukan data semua organisasi atau mengganti identitas party dengan actor. | B BP-06 §6.3/07/09; U struktur ID. Unit satu/multi proyek per kolaborasi perlu DEC-024; draf boleh gap, tidak membuat duplikat dari retry. |
| BR-WORKSPACE-002 | **Persiapan versus pelaksanaan.** Ruang persiapan dapat disusun oleh penyusun berhak sebelum kolaborasi active; pelaksanaan komitmen memerlukan baseline efektif, peserta/gate Join, primary/penerima/criteria dan akses yang sah sesuai scope. Ruang kerja ada bukan bukti proyek active. | B BP-08/13; U pembagian preparation gate. DEC-019/021/024 menentukan aksi yang boleh sebelum active; tidak mensyaratkan baseline efektif menunggu Workspace active. |
| BR-WORKSPACE-003 | **Izin resource dan konteks.** Setiap baca, edit, cari, unduh, ekspor, notifikasi dan penggunaan turunan memeriksa actor/party, mandat tindakan serta grant resource/tujuan efektif. Membership/admin/Join active/langganan tidak otomatis membuka semua proyek, paket, metadata atau berkas. | B BP-04/07/12. Revoke langsung berlaku tanpa menunggu handoff/proyeksi; snapshot/histori bukan izin abadi. DEC-006/007/025. |
| BR-WORKSPACE-004 | **Partisipasi dan otoritas tindakan.** Penugasan/pengambilan keputusan hanya kepada pihak/actor yang memenuhi scope partisipasi dan kewenangan tindakan; ganti wakil tidak ganti party. Peran operasional tidak otomatis approve komitmen, biaya, perubahan atau penerimaan hasil. | B BP-04/08/09; U referensi sumber Identity/Join. DEC-006/020/024; grant baca dan actor assignee bukan pengganti mandat bisnis. |
| BR-WORKSPACE-005 | **Tugas terikat hasil dan baseline.** Tugas yang menjalankan komitmen menautkan paket/hasil dan baseline/criteria revision yang berlaku. Tugas administratif internal boleh tidak menjadi deliverable bila diberi jenis/tujuan/owner jelas; tidak dihitung hasil pelanggan diam-diam. | B BP-06 §6.3/09/13; U klasifikasi internal versus committed. DEC-024; draf tanpa basis bukan tugas execution-ready. |
| BR-WORKSPACE-006 | **Rincian kerja dan lingkup.** Pemecahan tugas/checklist menjelaskan hasil yang didukung, include/exclude, hubungan induk-anak dan kontribusi. Rincian operasional dalam kewenangan tidak mengubah scope/criteria/biaya/jadwal komitmen tanpa proses Agreement. | B BP-06 §6.3/09; U hierarki. DEC-024/026 menentukan batas edit operasional; siklus induk atau penghitungan ganda dicegah. |
| BR-WORKSPACE-007 | **Penanggung jawab dan pelaksana.** Tugas mempunyai satu owner operasional yang jelas dan pelaksana/consulted relevan. Owner tugas berbeda dari satu primary hasil serta pemberi penerimaan pada Agreement; pergantian assignee tidak mengalihkan komitmen party atau memberi grant otomatis. | B BP-09; U owner tugas. DEC-006/020/024; penugasan berpotensi tidak siap ditandai gap, bukan dianggap diterima/active. |
| BR-WORKSPACE-008 | **Status kerja yang dapat ditelusuri.** Perubahan status tugas menyebut actor, waktu, basis/revisi, alasan relevan dan sumber kemajuan. Draf/siap/dikerjakan/selesai kerja/dibatalkan merupakan status pelaksanaan; tidak dipakai sebagai status penerimaan hasil atau settlement. | B BP-06 §6.3/08; U nama/transisi. DEC-024/026 memilih otoritas start/done/koreksi/reopen, tanpa rasio kemajuan universal. |
| BR-WORKSPACE-009 | **Hambatan dan tindak lanjut.** Hambatan/pause tugas mempunyai sebab, scope/input/dependensi terkait, owner tindak lanjut, waktu dan status penyelesaian. Status blocked tidak meniadakan tanggung jawab atau mengubah SLA/jadwal/pembayaran otomatis; unknown berbeda tidak ada hambatan. | B BP-06 §6.4/11/12; U catatan block terpisah dari status kerja. DEC-026, masalah bisnis dirujuk ke pihak berwenang. |
| BR-WORKSPACE-010 | **Klaim selesai kerja.** Menandai done membutuhkan ringkasan pekerjaan dan bukti/output menurut checklist scope yang disahkan. Done merupakan pernyataan penyelesaian kerja oleh actor sah, dapat dikoreksi berjejak sesuai policy, bukan penerimaan mutu hasil atau kewajiban lunas. | B BP-06 §6.3/08/13; U minimum done. DEC-024/026; perubahan setelah submission tidak mengubah bukti versi yang sudah diperiksa. |
| BR-WORKSPACE-011 | **Versi hasil dan pengajuan pemeriksaan.** Serahan hasil mempunyai ID/versi, baseline/criteria ref, primary/pengusul, item bukti/output berizin dan target penerima sah. Submission ke Acceptance dan penerimaan sumbernya dicatat terpisah; pending/gagal/ack bukan hasil accepted. Versi yang diajukan tidak ditimpa unggahan baru. | B BP-06 §6.3/08/09/13; U submission link. DEC-024 dan Acceptance sesi13/14; koreksi/rework membuat versi/siklus tertaut. |
| BR-WORKSPACE-012 | **Serah input antar pihak.** Handoff input/dokumen/hasil untuk pekerjaan berikut menyebut versi/scope, pemberi/penerima, kondisi penggunaan dan receipt accepted/rejected/needs-action sesuai kewenangan. Receipt kesiapan memakai input tidak menggantikan penerimaan kualitas hasil pelanggan, pembayaran atau izin publikasi. | B BP-06 §6.4/11/13; U receipt. DEC-020/024/026; grant sumber tetap mandiri dan source unavailable tidak berarti input siap. |
| BR-WORKSPACE-013 | **Dokumen dan asal informasi.** Dokumen/lampiran/rujukan menyebut ID, judul aman, pemilik/sumber, tipe/tujuan, terkait proyek/paket/tugas/hasil, versi dan klasifikasi/pemirsa. Metadata sensitif mengikuti izin resource; tautan eksternal bukan bukti file tersedia atau boleh dibagikan. | B BP-06 §6.3/07/12; U metadata. DEC-007/025; minimum/batas ukuran/format/proses pemeriksaan berkas belum dipilih. |
| BR-WORKSPACE-014 | **Versi dokumen dan bukti tetap.** Revisi dokumen yang sudah dirujuk keputusan/serahan dipertahankan identitasnya; revisi baru tertaut dengan alasan/sumber. Mengganti nama atau versi current tidak mengganti konten bukti lama; penghapusan/redaksi mengikuti policy dan tidak memalsukan histori. | B BP-12; U versioning. DEC-007/025; mode penyuntingan serentak/batas retensi belum dipilih, tanpa klaim kolaborasi realtime. |
| BR-WORKSPACE-015 | **Berbagi data dan penggunaan ulang.** Pembagian berkas/diskusi/templat mengharuskan izin resource/tujuan/pemirsa yang sah, termasuk hak pihak ketiga. Menautkan resource ke tugas bersama atau memakai templat tidak memperluas akses otomatis; ekspor/publikasi/graph memerlukan hak masing-masing. | B BP-07/12/18; U per-resource/purpose. DEC-007/015/022/025; hak efektif diperiksa sampai serah/delivery, paid/active bukan ownership. |
| BR-WORKSPACE-016 | **Diskusi dan keputusan formal.** Diskusi mengikat konteks tugas/hasil/dokumen/versi, penulis, waktu dan pemirsa; koreksi diberi jejak sesuai policy. Komentar, mention, reaction atau notulen tidak otomatis menjadi persetujuan scope/biaya/criteria atau penerimaan hasil; keputusan formal dirujuk ke sumber berwenang. | B BP-06 §6.3/09/12; U thread/edit. DEC-024/025; kalimat setuju di chat tidak menggantikan bukti keputusan yang diwajibkan. |
| BR-WORKSPACE-017 | **Aktivitas dan notifikasi.** Aktivitas/notifikasi menyebut kejadian sumber/versi dan hanya ringkasan aman ke recipient berizin saat delivery. Pengiriman/read receipt bukan persetujuan, penerimaan hasil atau pemenuhan batas respons; retry pesan tidak mengulang mutasi domain. | B BP-12; U delivery. DEC-009/025; tidak menetapkan kanal atau jam pengingat/SLA rekaan. |
| BR-WORKSPACE-018 | **Jadwal operasional dan komitmen.** Jadwal/milestone memisahkan rencana/aktual/komitmen, zona, sumber/versi dan owner. Perubahan rencana lokal yang melampaui kewenangan atau memengaruhi komitmen/pihak lain menjadi usul Agreement; tidak auto-shift tenggat bersama. | B BP-06 §6.3/6.4/09/11; U dimensi jadwal. DEC-023/026; tanpa angka SLA/kalender kerja rekaan. |
| BR-WORKSPACE-019 | **Dependensi sederhana.** Hubungan pendahulu/penerus menunjukkan hasil/input/versi, pihak, kondisi siap dan owner tindak lanjut, bukan hanya dua tanggal. Sistem menampilkan hambatan/dampak berizin; dependensi tak valid/siklis atau sumber tak diketahui menahan kesiapan terkait, bukan mengklaim hasil siap. | B BP-06 §6.4/11/13; U gate sederhana. DEC-026; otomasi/SLA/integrasi lengkap lanjutan, tidak melakukan penjadwalan otomatis. |
| BR-WORKSPACE-020 | **Penerapan perubahan baseline.** Revisi Agreement efektif diterapkan hanya pada paket/tugas/hasil yang disetujui dan ditinjau dampaknya. Versi effective sumber berbeda dari application status Workspace; proyeksi stale tidak mengesahkan aksi yang membutuhkan basis baru. Histori/hasil lama tidak dinilai ulang diam-diam. | B BP-09/12; U reconciliation. DEC-021/023/024; shared scope/cross-package dependency tetap dikaji. |
| BR-WORKSPACE-021 | **Perubahan peserta dan kelanjutan kerja.** Exit/restriction/replace dari Join memicu kajian assignment, output, input, akses, handoff dan owner gap. Revoke efektif langsung menolak aksi baru meski pekerjaan belum dialihkan. Pengganti mendapat gate/mandat/grant sendiri; ended tidak menghapus tugas/hasil/kewajiban historis. | B BP-08/09/12; U impact. DEC-020/024; mengubah assignee bukan mengganti pihak kontrak. |
| BR-WORKSPACE-022 | **Templat, SOP dan indikator.** Templat memuat versi/pemilik, struktur alur/tugas/checklist/indikator dan asumsi applicability. Instansiasi menyalin hanya struktur berizin, memetakan owner/criteria/jadwal dan memerlukan penyesuaian/persetujuan yang relevan; bukan menyalin bukti klien/approval/grant/payment atau status done proyek asal. | B BP-06 §6.3/13/18; U template lifecycle. DEC-025/026; indikator terdefinisi/sumber, tanpa KPI universal atau AI generator wajib P1. |
| BR-WORKSPACE-023 | **Arsip dan akses historis.** Arsip workspace membatasi perubahan sesuai policy, mempertahankan sumber tugas/hasil/keputusan dan kewajiban berizin. Arsip tidak menutup kolaborasi secara bisnis, menerima hasil, melunasi dana, menghapus histori atau menjamin hak baca abadi. Restore tidak menghidupkan hak terminal. | B BP-08/12; U archive. DEC-007/023/026; reopen tugas dan unarchive ruang berbeda dari putusan close/reopen kolaborasi. |
| BR-WORKSPACE-024 | **Audit, konkurensi dan rekonsiliasi.** Mutasi penting/bukti keputusan konsisten menyimpan actor/party/scope/object/base/source_revision, logical action ID, waktu efektif/rekam, hasil/alasan. Retry/duplikat/usang/timeout direkonsiliasi agar satu efek sah, tanpa overwrite revisi baru atau klaim sukses saat audit wajib gagal. | B BP-12; U mekanisme. DEC-008/009; tidak menetapkan broker/API/retensi ID atau semua modul atomik. |
| BR-WORKSPACE-025 | **Operasi manual dan dukungan.** Bantuan menata workspace/tugas/dokumen/checklist/handoff hanya per kasus/penugasan berizin dengan provenance/alasan/hasil serta durasi aktual atau estimasi berlabel. Support tidak menyatakan done/approve/accept atas nama pihak tanpa mandat, mengarang fakta, atau membuka semua proyek. | B BP-12/14/19; U case record. DEC-010/024/025; masalah aplikasi berbeda sengketa hasil/ketentuan, eskalasi ke pemilik yang benar. |
| BR-WORKSPACE-026 | **Metrik pelaksanaan dan mutu data.** Laporan status/tugas/milestone/handoff/beban bantuan memakai definisi versi, unit, kohor, jendela/zona, source cutoff/coverage dan kategori pending/unknown/cancelled/rework. Done task atau arsip bukan North Star; pembobotan progres harus disepakati dan denominator nol tidak menjadi sukses. | B BP-16/18/19/20; U formula. DEC-026; pembatasan akses tidak disamarkan menjadi data seluruh jaringan atau penilaian kinerja pihak otomatis. |

## 6. Lifecycle dan invariant lintas objek
Nama state U, bukan keputusan produksi.
| Objek/dari | Pemicu/aktor/gate | Tujuan/efek dan batas |
|---|---|---|
| Ruang belum ada | Koordinator berhak create konteks | preparation; draft boleh gap, grant tidak otomatis |
| preparation | Pemilik sah memeriksa baseline/Join/owner/criteria/hak sesuai scope | execution-ready/active sesuai policy; gap menahan, readiness akses terpisah |
| Task draft | Penyusun sah melengkapi jenis/basis/owner/input | ready jika gate lengkap, bukan otomatis mulai kerja |
| ready | Pelaksana/owner berotoritas start atas basis terbaru | in-progress; jejak waktu/sumber |
| in-progress / ready | Hambatan/input belum siap | flag blocked dengan reason/owner/followup; status kerja dipertahankan jelas, jangan jadikan blocked bukti cancel |
| in-progress | Pelaksana sah memberi bukti/minimum done | done-work; bukan accepted hasil |
| done-work | Koreksi/rework sah sesuai policy | in-progress/revised dengan alasan dan tautan versi; keputusan mutu historis tidak ditimpa |
| Task aktif | Permintaan cancel sesuai otoritas/policy/dampak | cancelled pelaksanaan, bukan batal semua kontrak atau refund |
| Serahan draft | Pengusul sah mematok hasil/baseline/criteria/output version | submitted/pending-ack ke Acceptance; keputusan mutu sumber terpisah |
| submitted | Ack dari sumber dengan ID/revisi cocok | acknowledged sebagai penerimaan pengajuan saja, bukan hasil accepted |
| submitted unknown | Timeout/ack tidak pasti | reconciliation/needs-action; bukan duplikasi serahan |
| Handoff requested | Penerima sah menilai input versi tertentu | receipt accepted/rejected/needs-action, bukan final result accepted |
| Dokumen versi d1 | Editor berhak mengoreksi konten | d2 tertaut, referensi d1 yang telah dipakai tetap stabil sesuai retensi |
| Thread posted | Penulis/moderator berhak koreksi/redaksi sesuai policy | jejak koreksi/visibility, keputusan formal tetap sumber masing-masing |
| Template draft | Pemilik templat sah meninjau struktur/izin/applicability | published versi tetap / retired; instans lama tidak ikut berubah |
| Baseline projection v1 | v2 efektif pada sumber Agreement | application pending → applied setelah rekonsiliasi scope; aksi perlu v2 tidak pakai v1 |
| Peserta active | Join/Identity revoke/exit efektif | aksi baru bergantung ditolak langsung; gap/handoff diproses terpisah |
| Ruang beroperasi | Pemilik sah mengarsip sesuai policy | archived administratif; status hasil/dana/close tidak berubah |
| archived | Pemilik sah restore sesuai policy/hak sekarang | ruang dapat dipakai sesuai hak baru, tanpa revive grant terminal |

Status hasil seperti waiting-review/rework/accepted/rejected hanya proyeksi sumber Acceptance yang dirujuk; nama final akan diturunkan sesi13/14. Tidak mengarang hasil tes yang sudah berlangsung.

## 7. Pengecualian dan operasi manual
| Kondisi | Tindakan/owner | Larangan/lanjutan |
|---|---|---|
| Baseline/Join/mandat belum siap | Penyusun catat gap/owner, tahan eksekusi terkait | Jangan default active atau membentuk gate melingkar |
| Assignment tidak sah atau owner keluar | Koordinator/party tinjau ulang assignment dan tanggung jawab | Jangan wariskan grant, primary atau atribusi ke pengganti |
| Bukti/dokumen hilang/tak berizin/versi tidak cocok | Pemilik resource/pengusul review sumber, minta versi sah | Tidak ambil cache/tautan current mengganti bukti lama |
| Gate pemeriksaan file belum ditetapkan/tak tersedia | Pemilik policy/teknologi catat blocker | Jangan mengklaim berkas aman/terverifikasi, batas format/ukuran perlu diputuskan |
| Input/dependensi invalid/siklis | Koordinator/pemilik input rekonsiliasi graph dan kondisi | Tidak auto-ready atau menetapkan SLA buatan |
| Jadwal komitmen/scope/criteria berubah | Ajukan diff/impact ke Agreement | Jangan overwrite baseline tugas/hasil historis |
| Task done dipersoalkan/rework | Koreksi/siklus tertaut sesuai policy, Acceptance berwenang memutus mutu | Done tidak membatalkan keputusan accepted atau auto-refund |
| Snapshot/hak reader dicabut | Tolak penggunaan baru, pemilik akses proses dampak | Tidak mempertahankan hak demi handoff atau ekspor |
| Timeout/concurrent edit/callback usang | Rekonsiliasi sumber/ID aksi/basis/hak dan tinjau diff | Tanpa overwrite/duplikat atau sukses palsu saat audit wajib gagal |
| Arsip diminta saat hasil/terms bermasalah | Tinjau checklist/reason/kewajiban dan owner | Arsip bukan adjudikasi sengketa, hasil accepted atau lunas |

Operasi manual boleh membantu penyusunan struktur/penautan dokumen/checklist/review gap/pemetaan templat/reconciliation. Setiap tindakan punya case/assignee/actor/party/scope, sumber alasan/hasil, waktu aktual atau estimasi berlabel/unknown, dan biaya hanya dengan basis sah. Bantuan tidak mengizinkan membaca semua proyek, mengisi done/approve/accept fiktif, menghubungi pihak lain, atau mengaku wawancara/validasi hukum. Audit/tugas bantuan tidak mencatat token/credential/isi privat bebas. Proses stabil dapat diusulkan untuk otomasi kemudian, bukan dijanjikan sekarang.

## 8. Kontrak akses dan lintas modul
| Resource/informasi | Pemirsa/tindakan | Batas |
|---|---|---|
| Ringkasan ruang/paket | Koordinator/pihak terkait sesuai grant dan mandat | Membership tidak otomatis mendapat metadata semua proyek |
| Tugas/output/criteria | Pelaksana/primary/penerima/reviewer sesuai scope | Read bukan edit, edit bukan approve biaya/hasil |
| Dokumen/attachment/preview | Per resource/tujuan/versi/pemirsa | Parent tugas shared tidak memperluas hak child berkas privat |
| Diskusi/mention/search | Anggota thread yang juga berhak resource konteks | Search snippet/judul/activity tidak membocorkan metadata privat |
| Baseline/terms/komersial | Sesuai hak Agreement per paket | Project grant tidak membuka terms pesaing/keuangan seluruh pihak |
| Histori/ekspor/turunan/templat | Sesuai hak sumber/tujuan/retensi saat proses/serah | Pernah active bukan izin abadi atau publikasi |
| Support/metrik | Case/sumber yang ditugaskan dan izin tujuan | Coverage/gap jelas, tidak membuat score kinerja otomatis |

| Modul pemilik | Pertukaran / rujukan | Gate/kegagalan |
|---|---|---|
| Identity | actor/party/membership/mandat/grant/scope/source revision/effective_at | Hak aktual di baca/commit/serah/delivery, revoke segera |
| Join | participant scope/revision, active/exit/replace, kebutuhan handoff | Active bukan grant, assignee baru tidak mewarisi hak, ended bukan hapus kewajiban |
| Agreement | baseline/criteria/owner/penerima/scope/jadwal efektif, diff dampak | Applied revision terpisah sumber effective; tahan aksi basis stale; perubahan komitmen kembali Agreement |
| Acceptance planned | submission/result_version/criteria/output refs/penerima, status putusan/rework bersumber | Ack bukan kualitas accepted, rework versi tertaut; detail penerimaan sesi13/14 |
| Orchestration planned | input/dependensi/receipt/jadwal/owner/block impact | P1 sederhana, bukan auto-shift/SLA/otomasi lanjutan |
| Commercial planned | Ketentuan proyek/status dana dan entitlement platform bersumber | Task done/receipt/arsip tidak auto-pay atau menghapus kewajiban |
| Trust/Insights planned | Bukti/sumber/izin dan definisi progres/coverage | Hanya izin tujuan; done/task count tidak sama kinerja terverifikasi/North Star |
| Operations/access-data/integrations/quality planned | Case, safe audit/event metadata, urutan sumber/ack/retensi | Konseptual, tanpa klaim vendor/API/kanal/SLA; duplikat/usang/unknown direkonsiliasi |

Pertukaran minimum U: source/object/revision, party/scope, ID aksi/peristiwa, effective_at/recorded_at dan rujukan keputusan yang sah; payload minimum sesuai izin tanpa seluruh isi dokumen. Delivery/ack bukan mutasi domain baru. Sumber otoritas unavailable menahan aksi baru terkait, bukan memakai hak lama karena event lambat. Tidak mengklaim transaksi lintas semua modul atomik.

## 9. Metrik dan risiko
Semua formula U, bukan target angka. Setiap laporan menyebut definition_version, unit, kohor, jendela/zona, source cutoff/coverage, exclusions dan status pending/unknown/cancelled/rework.
| Ukuran | Definisi/sumber | Batas penafsiran |
|---|---|---|
| Kesiapan eksekusi | Scope/tugas memenuhi gate disahkan / scope/tugas kohor yang dinilai | Policy/sumber belum ada → unknown; preparation tidak dihitung active |
| Progres tugas | Task done-work / task pelaksanaan kohor yang didefinisikan, sumber lifecycle | Task internal/subtask/hasil pelanggan dipisah; denominator dan cancelled jelas, bukan penerimaan hasil |
| Progres berbobot | Total bobot done / total bobot scope yang disepakati versi tertentu | Tanpa bobot/metode disahkan tampil unweighted/unknown; tidak rata-rata persentase lintas unit atau mereset karena scope bertambah |
| Hambatan | Jumlah/umur block terbuka per task/input/party berizin | Sebab/owner dan sumber cutoff, bukan otomatis buruknya vendor |
| Ketepatan milestone | Milestone tercapai terhadap komitmen efektif yang relevan | Rencana/aktual/versi perubahan jelas, unknown/cancelled tidak disembunyikan |
| Pengajuan dan rework | Jumlah versi submission/pending-ack/rework per outcome/kohor | Retry bukan versi baru, ack bukan accepted dan rework punya sumber Acceptance |
| Input handoff | Receipt accepted/rejected/needs-action dan umur menunggu | Kesiapan input berbeda hasil diterima oleh klien |
| Bantuan manual | Waktu aktual/estimasi berlabel per kasus, biaya hanya bila sumber sah | Unknown bukan nol, tanpa rate/SLA/penghematan rekaan |

Denominator nol → rasio tidak terdefinisi; akses parsial harus diberi coverage. North Star BP-16 tetap satu kolaborasi lintas pihak selesai dan hasil dikonfirmasi sumber berwenang; jumlah ruang/task/done/arsip/receipt tidak menggantikannya.
| Risiko/asumsi | Bukti yang perlu dikumpulkan | Respons/keputusan |
|---|---|---|
| Banyak tugas tetapi hasil tidak jelas | Contoh pembagian hasil dan pekerjaan nyata | Mapping task/outcome/criteria, DEC-024 |
| Persiapan disalahartikan proyek mulai | Gate yang dibutuhkan segmen awal | Readiness baseline/Join/grant terpisah, DEC-024/021 |
| Dokumen/komentar membocorkan data klien | Kebutuhan klasifikasi/pemirsa/versi/retensi nyata | Per resource/tujuan termasuk metadata/preview/mention, DEC-025/007 |
| Scope/criteria berubah ketika hasil diperiksa | Contoh diff dan dampak pihak | Basis versi tetap, DEC-023/024 |
| Persentase done dijadikan bukti sukses | Definisi output/hasil diterima/metric cohort | Task progress terpisah Acceptance/North Star, DEC-026 |
| Templat mengimpor hak/data/status lama | Struktur yang memang boleh dipakai lintas proyek | Sanitasi/mapping/source izin eksplisit, DEC-025 |
| Dukungan mahal atau selalu harus manual | Catatan waktu/biaya sah dan hambatan berulang | Operasi berkasus, keputusan otomasi berbukti, DEC-010/026 |

## 10. Contoh dan skenario bisnis
Ilustrasi BP-11: A koordinator, B teknologi, C implementasi, D profesional keamanan. Task B done belum berarti hasil teknologi accepted. C dapat memberi receipt atas input versi tertentu dan tetap membutuhkan pemeriksaan hasil pelanggan yang terpisah. D melihat resource keamanan berizin; tidak otomatis terms komersial B/C. Keterlambatan B memunculkan dampak ke C/D dan owner tindak lanjut, bukan auto-shift semua tenggat. Jika baseline v2 mengubah paket B, hasil C yang sudah dinilai pada v1 tidak ditimpa. Ini ilustrasi A, bukan proyek pelanggan/wawancara nyata.

SC berikut adalah skenario peninjauan bisnis Given/When/Then, bukan AC fitur atau hasil tes.
| SC-ID | Given | When | Then | BR sumber |
|---|---|---|---|---|
| SC-WORKSPACE-001 | A mempunyai mandat menyiapkan proyek tetapi D wajib belum active atau grant B belum siap | A menyiapkan ruang lalu meminta pelaksanaan | Ruang preparation boleh ada sesuai hak; execution gate ditahan dengan gap sumber, tidak memaksa Agreement menunggu Workspace active | BR-WORKSPACE-001, BR-WORKSPACE-002, BR-WORKSPACE-003 |
| SC-WORKSPACE-002 | Actor anggota/admin A hanya punya hak paket A dan tidak punya mandat/grant B | tautan tugas/dokumen/ekspor B dibuka langsung | Akses ditolak di sistem tanpa bocoran metadata/berkas, bukan sekadar tombol disembunyikan | BR-WORKSPACE-003, BR-WORKSPACE-004 |
| SC-WORKSPACE-003 | A memecah hasil teknologi B ke beberapa tugas internal dan pelaksanaan bersama | rincian dan owner tugas disimpan | Basis hasil/criteria dan satu primary hasil tetap, owner tugas eksplisit; checklist tidak membuat deliverable pelanggan ganda | BR-WORKSPACE-005, BR-WORKSPACE-006, BR-WORKSPACE-007 |
| SC-WORKSPACE-004 | Actor B berhak membaca tetapi belum ditugaskan atau wakilnya berganti | koordinator mengubah assignee | Mandat/partisipasi/grant yang relevan diperiksa; assignment tidak mengalihkan kontrak/akses atau atribusi historis | BR-WORKSPACE-004, BR-WORKSPACE-007, BR-WORKSPACE-021 |
| SC-WORKSPACE-005 | Implementasi C menunggu input teknologi B dan jadwal masih rencana | C mencatat blocked | Reason/input/owner followup jelas; tenggat komitmen C tidak bergeser atau auto-SLA, unknown dipisah dari ready | BR-WORKSPACE-008, BR-WORKSPACE-009, BR-WORKSPACE-018, BR-WORKSPACE-019 |
| SC-WORKSPACE-006 | Pelaksana sah menandai pekerjaan done dengan bukti sesuai checklist | hasil hendak diperiksa | Done tetap klaim kerja; submission versi hasil/penerima dibuat terpisah, belum accepted atau paid | BR-WORKSPACE-008, BR-WORKSPACE-010, BR-WORKSPACE-011 |
| SC-WORKSPACE-007 | Hasil v1 telah diajukan dengan criteria c1 dan dokumen d1 | B mengunggah hasil v2 atau Agreement berganti c2 | Submission v1 tetap d1/c1, revisi baru tertaut; tidak overwrite bukti atau menilai ulang histori diam-diam | BR-WORKSPACE-011, BR-WORKSPACE-014, BR-WORKSPACE-020 |
| SC-WORKSPACE-008 | Pengajuan hasil timeout dan callback/ack diterima dua kali | operator merekonsiliasi ID aksi | Satu submission sah/ack ditautkan, bukan dua hasil diterima; status unknown tidak diubah menjadi sukses palsu | BR-WORKSPACE-011, BR-WORKSPACE-024 |
| SC-WORKSPACE-009 | C menerima dokumen input B tetapi Acceptance pelanggan belum menilai mutu | C memberi receipt input | Receipt untuk penggunaan input saja, kualitas/pembayaran/izin publikasi tidak berubah dan hak resource tetap diperiksa | BR-WORKSPACE-012, BR-WORKSPACE-015, BR-WORKSPACE-019 |
| SC-WORKSPACE-010 | Dokumen privat klien d1 dirujuk oleh hasil dan tautan current sudah d2 | pembaca berizin membuka versi serahan | Sumber versi d1 tetap dapat ditelusuri sejauh izin/retensi sah; tautan terbaru tidak mengganti bukti lama | BR-WORKSPACE-013, BR-WORKSPACE-014, BR-WORKSPACE-015 |
| SC-WORKSPACE-011 | Berkas dibatasi paket B atau belum lolos pemeriksaan wajib yang dipilih policy | actor menautkan berkas ke tugas lintas pihak atau mengunduh | Link tidak memperluas akses; penggunaan yang bergantung gate pemeriksaan ditahan, metadata privat tidak bocor | BR-WORKSPACE-003, BR-WORKSPACE-013, BR-WORKSPACE-015 |
| SC-WORKSPACE-012 | Reviewer menulis setuju di diskusi tentang biaya/scope baru | koordinator mencoba memakai chat sebagai perubahan efektif | Thread berjejak tetap diskusi; keputusan formal/versi/otoritas Agreement diperlukan, sent/read receipt bukan persetujuan | BR-WORKSPACE-016, BR-WORKSPACE-017, BR-WORKSPACE-020 |
| SC-WORKSPACE-013 | Actor mention C yang tidak berhak pada thread dan hak recipient dicabut sebelum kirim | notifikasi pending dikirim ulang | Tidak membuka thread/menyalin isi privat; recipient efektif diperiksa dan retry pesan bukan perubahan domain | BR-WORKSPACE-003, BR-WORKSPACE-016, BR-WORKSPACE-017 |
| SC-WORKSPACE-014 | B mengusulkan tenggat baru yang berdampak input C/D | jadwal dan dependensi diperiksa | Rencana/usul/komitmen dipisah, dampak berizin/owner terlihat; approval pihak relevan diperlukan sebelum komitmen berubah | BR-WORKSPACE-018, BR-WORKSPACE-019, BR-WORKSPACE-020 |
| SC-WORKSPACE-015 | Dependensi membentuk siklus atau sumber input/urutan revisi belum dapat dibuktikan | readiness tugas dihitung | Gap/needs-action jelas, tidak ready palsu; callback usang tidak overwrite basis terbaru | BR-WORKSPACE-019, BR-WORKSPACE-024 |
| SC-WORKSPACE-016 | v2 efektif di Agreement dan B direvoke sementara proyeksi ruang masih v1/handoff belum siap | B memakai tab lama atau C melakukan aksi butuh v2 | B ditolak segera; aksi C yang memerlukan basis baru ditahan sampai rekonsiliasi, gap pelaksana tetap ditugaskan | BR-WORKSPACE-020, BR-WORKSPACE-021, BR-WORKSPACE-003 |
| SC-WORKSPACE-017 | Templat diambil dari proyek klien privat dengan owner, jadwal, bukti dan approval lama | A membuat proyek baru dari templat | Hanya struktur berizin tersalin, pemetaan baru wajib; tanpa data privat/grant/approval/done/payment warisan | BR-WORKSPACE-005, BR-WORKSPACE-015, BR-WORKSPACE-022 |
| SC-WORKSPACE-018 | Templat v1 sudah dipakai proyek aktif dan templat baru v2 mengubah SOP/indikator/jadwal | pemilik menerbitkan v2 | Instans lama tetap versi asal kecuali perubahan sah; indikator terdefinisi dan tidak auto-menjadwalkan ulang proyek | BR-WORKSPACE-022, BR-WORKSPACE-018, BR-WORKSPACE-026 |
| SC-WORKSPACE-019 | Tugas done, hasil rework dan dana pending ketika arsip diminta | ruang diarsip/restore menurut policy | Arsip bukan close bisnis/hasil accepted/lunas, histori dan kewajiban berizin tetap; restore tidak menghidupkan grant terminal | BR-WORKSPACE-023, BR-WORKSPACE-010, BR-WORKSPACE-011, BR-WORKSPACE-026 |
| SC-WORKSPACE-020 | Support hanya berkasus dan laporan memuat akses parsial/denominator nol/waktu estimasi | bantuan/ekspor ringkasan diminta | Penugasan/sumber/durasi berlabel/coverage jelas, rasio undefined bila nol; support tidak approve/done fiktif atau mengklaim wawancara | BR-WORKSPACE-024, BR-WORKSPACE-025, BR-WORKSPACE-026 |

## 11. Alokasi fitur aktual dan fase
Pembaruan11 November2026, sesi12: sepuluh fitur kini substantif pada [SPEC-WORKSPACE](../02-features/06-workspace.md),66 AC Given/When/Then positif/negatif, seluruhnya belum dieksekusi. Kondisi planned pada checkpoint sesi11 adalah historis. P1 dasar usulan; isi26 BR/20 SC bisnis tetap.
| FEAT tersedia | Cakupan | BR sumber | BP sumber/fase |
|---|---|---|---|
| FEAT-WORKSPACE-001 | Konteks ruang kerja, persiapan dan akses | BR-WORKSPACE-001, BR-WORKSPACE-002, BR-WORKSPACE-003 | BP-04/06 §6.3/07/08/12/13; P1 dasar usulan |
| FEAT-WORKSPACE-002 | Paket, rincian tugas dan penugasan | BR-WORKSPACE-004, BR-WORKSPACE-005, BR-WORKSPACE-006, BR-WORKSPACE-007 | BP-06 §6.3/08/09/13; P1 dasar usulan |
| FEAT-WORKSPACE-003 | Pelaksanaan, hambatan dan klaim selesai | BR-WORKSPACE-008, BR-WORKSPACE-009, BR-WORKSPACE-010 | BP-06 §6.3/6.4/08/11/13; P1 dasar usulan |
| FEAT-WORKSPACE-004 | Versi hasil, pengajuan pemeriksaan dan handoff input | BR-WORKSPACE-011, BR-WORKSPACE-012 | BP-06 §6.3/6.4/08/09/11/13; P1 dasar usulan |
| FEAT-WORKSPACE-005 | Dokumen, versi dan pembagian resource | BR-WORKSPACE-013, BR-WORKSPACE-014, BR-WORKSPACE-015 | BP-06 §6.3/07/12; P1 dasar usulan |
| FEAT-WORKSPACE-006 | Diskusi, rujukan keputusan dan aktivitas | BR-WORKSPACE-003, BR-WORKSPACE-016, BR-WORKSPACE-017 | BP-06 §6.3/09/12; P1 dasar usulan |
| FEAT-WORKSPACE-007 | Jadwal, milestone dan dependensi sederhana | BR-WORKSPACE-018, BR-WORKSPACE-019 | BP-06 §6.3/6.4/09/11/13/17; P1 dasar usulan |
| FEAT-WORKSPACE-008 | Perubahan baseline dan transisi peserta | BR-WORKSPACE-004, BR-WORKSPACE-020, BR-WORKSPACE-021 | BP-08/09/12; P1 dasar usulan |
| FEAT-WORKSPACE-009 | Templat alur, SOP dan indikator | BR-WORKSPACE-005, BR-WORKSPACE-015, BR-WORKSPACE-022 | BP-06 §6.3/12/13/18; P1 dasar usulan |
| FEAT-WORKSPACE-010 | Arsip, histori/ekspor, audit, bantuan dan metrik | BR-WORKSPACE-003, BR-WORKSPACE-023, BR-WORKSPACE-024, BR-WORKSPACE-025, BR-WORKSPACE-026 | BP-12/14/16/18/19/20; P1 dasar usulan |

## 12. Keputusan dan titik lanjut
- DEC-024: unit ruang/proyek, aksi preparation versus execution, minimum tugas/done/submission, mapping owner/primary/penerima dan otoritas koreksi. Rekomendasi per scope/versi, tugas internal dipisah, done bukan accepted.
- DEC-025: dokumen/metadata/thread/pemirsa/mention, versi/retensi/redaksi/ekspor, gate pemeriksaan file dan sanitasi templat. Rekomendasi per resource/tujuan/hak efektif, templat struktur tanpa data/keputusan/grant warisan.
- DEC-026: batas jadwal lokal versus komitmen, kondisi dependensi/receipt, koreksi/reopen/arsip dan definisi/progres/bobot/cohort. Rekomendasi sumber versi/otoritas, perubahan komitmen kembali Agreement, task count bukan North Star.
Pemilik fungsi/alternatif/dampak pada decisions; semua tetap OPEN. Sesi12 kini menyediakan10 fitur/66 AC nyata dan pemetaan langsung seluruh26 BR/20 SC. AC belum dieksekusi, bukan validasi aplikasi. Berikut sesi13 BUS-ACCEPTANCE, mengonsumsi manifest/criteria/baseline versi benar tanpa menyamakan ack/receipt dengan penerimaan mutu/dana. Pendalaman Workspace sesi36 dan rekonsiliasi43–45 perlu menyesuaikan Acceptance/Orchestration/access-data yang belum tersedia. Keseluruhan proyek belum memenuhi plan; tidak ada pengesahan karena diam.

## Pendalaman36 —17 November2026
[Review Workspace](../00-governance/reviews/36-workspace.md) memperdalam seluruh66 AC dengan varian per-AC,18 fixture,kontrak field/sanitasi templat/progres dan5 gap kebijakan.26 BR/66 AC baseline dipertahankan;review desain bukan tes aplikasi atau persetujuan pemilik.

Penjelas U:preparation berbeda execution;assignment task berbeda primary hasil dan authority. Parent/link/mention/shared thread tidak memberi child grant,termasuk metadata/preview/search. Manifest submission mematok output/criteria/baseline versi tertentu,tetapi hak baca source tetap diperiksa ketika review/serah. Dokumen current baru tidak mengganti bukti submission lama.

Templat hanya menyalin struktur yang berizin. Private client data/evidence,source account/party IDs,approvals/grants/accepted/done/payment states serta komitmen sumber harus dibuang atau dipetakan ulang secara sah. Instance baru membutuhkan owner/criteria/baseline/current rights sendiri;template v2 tidak memigrasi instance v1 aktif otomatis. Perubahan komitmen melalui Agreement.

Progress perlu unit/roll-up/weights/kategori/cohort/coverage yang disepakati;parent+subtasks/internal/cancel/rework tidak dianggap unit ekuivalen tanpa dasar. Denominator0 undefined,missing/loading/unknown bukan0,task count bukan BP16 sukses. Done/receipt/archive bukan accepted/paid/ownership/publikasi.

DEC024/025/026 terkait tetap OPEN. Source-effective/applied/delivery terpisah;revoke menahan aksi baru tanpa menunggu projection/handoff. Unknown source/audit wajib direkonsiliasi sebelum retry. Tidak memilih angka SLA/retensi/weights/vendor/stack atau legalitas. Review36 draf selesai setelah simpan/verifikasi,next37 Acceptance.
