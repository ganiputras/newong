# Keputusan, asumsi dan pertanyaan terbuka

Disiapkan 30 Oktober 2026; diperinci dan diverifikasi sampai 18 November 2026. Semua item berikut OPEN; rekomendasi adalah usulan untuk ditinjau, bukan keputusan pemilik.

| ID | Status | Pertanyaan / usulan kerja | Dampak / kapan diperlukan |
|---|---|---|---|
| DEC-001 | OPEN | Industri, jenis proyek dan wilayah awal belum dipilih. Pakai contoh proyek teknologi dari BP-11 untuk contoh dokumentasi, tetap tandai asumsi. | Memblokir klaim product-market fit dan penetapan detail vertikal. |
| DEC-002 | OPEN | Siapa pembeli pertama dan kapan bersedia membayar? Blueprint mengarah ke organisasi koordinator. | Paket dan proses penjualan. |
| DEC-003 | OPEN | Batas release pertama dan kriteria lulus pilot perlu disahkan. Gunakan P1 BP-13 sebagai usulan baseline. | Prioritas pembangunan. |
| DEC-004 | OPEN | Paket, kuota, harga, trial, penagihan dan biaya layanan belum diputuskan. | Implementasi komersial. Jangan membuat harga faktual. |
| DEC-005 | OPEN | Tingkat verifikasi, bukti yang diterima, penanggung jawab pemeriksaan dan banding. | Trust dan operasi. |
| DEC-006 | OPEN | Pemetaan kewenangan wakil perusahaan, katalog role/cakupan, delegasi, organisasi koordinator, pemberi penerimaan, mekanisme mandat awal, dan nasib mandat turunan ketika pemberi kehilangan otoritas. | Identitas, akses dan persetujuan. Rekomendasi U: pemberian subset otoritas, reviewer awal berbeda dari pemohon, serta satu versi efektif saat mandat diganti; belum keputusan bisnis. |
| DEC-007 | OPEN | Kebijakan penggunaan bukti, publikasi, retensi, pencabutan akses dan ekspor. | Data dan kepercayaan; angka durasi masih usulan. |
| DEC-008 | OPEN | Target kapasitas, performa, ketersediaan, pemulihan, biaya hosting serta batas penyimpanan ID aksi/versi belum diketahui. | Kebutuhan kualitas dan pilihan teknis. Retry/konflik tetap konseptual; finalisasi pada quality-operations/integrations-events tanpa klaim stack atau SLA. |
| DEC-009 | OPEN | Sistem pelanggan, kanal notifikasi dan integrasi autentikasi/Trust/proyek yang benar-benar perlu dipakai. | Kontrak integrasi. Bedakan status domain dari delivery; pesan terkirim bukan acceptance dan kegagalan kirim tidak menggandakan grant. Jangan menganggap akun atau API tersedia. |
| DEC-010 | OPEN | Batas tanggung jawab platform atas kontrak, sengketa, pembayaran dan layanan manual. | Ketentuan bisnis memerlukan review pemilik dan bila perlu pihak kompeten. |
| DEC-011 | OPEN | Kebijakan dan bukti pemulihan admin terakhir, sengketa organisasi, kategori pembatasan darurat, akses historis, reviewer dan jalur keberatan. | Memblokir finalisasi pemulihan/restricted/archived. Rekomendasi U: kewenangan spesifik per kasus dan reviewer terpisah dari pemohon; role dukungan tidak membuka seluruh proyek. |
| DEC-012 | OPEN | Jenis/perubahan kontak, masa berlaku undangan dan konfirmasi, masa mandat serta batas waktu efektif. | Memblokir nilai konfigurasi dan detail pemulihan. TTL tetap parameter OPEN; perubahan kontak bukan pemindahan akun ke orang berbeda. Jangan mengarang durasi atau kanal. |
| DEC-013 | OPEN | Katalog kategori/sinonim awal, minimum profil/penawaran dan mode discovery P1 sesuai segmen. | Memblokir katalog/minimum yang mengikat dan mode publikasi final. Rekomendasi: kategori terbatas berdefinisi/versi; private sampai izin publikasi terpenuhi. |
| DEC-014 | OPEN | Unit/basis/periode kapasitas, freshness, pool bersama, overlap dan penanggung jawab konfirmasi. | Memblokir perhitungan/konversi dan klaim tersedia terkini. Rekomendasi: unit/periode/sumber eksplisit, unknown terpisah dari nol, deklarasi bukan reservasi. |
| DEC-015 | OPEN | Atribusi pengalaman, konfirmasi pihak, jenis bukti, izin penggunaan ulang/graph dan lingkup moderasi. | Memblokir finalisasi bukti dan discovery turunannya; terkait DEC-005/007/010/011. Rekomendasi: ringkasan/file/relasi dipisah, konfirmasi bukan izin publikasi. |
| DEC-016 | OPEN | Minimum peluang, jenis/operator/lingkup kriteria, applicability, bukti/ekivalensi dan kelayakan per paket/tim. | Rekomendasi: wajib vs preferensi terpisah, tiga nilai meets/fails/unknown dan seluruh wajib berlaku harus meets. Himpunan wajib kosong belum otomatis pass. |
| DEC-017 | OPEN | Jendela respons/evaluasi, admission terlambat, perpanjangan, perubahan material serta siklus pencarian ulang/kohor. | Rekomendasi: aturan/versi/otoritas eksplisit, gap diketahui; closed terminal pada baseline P1 dengan peluang baru tertaut, bukan overwrite. |
| DEC-018 | OPEN | Urutan/preferensi/tie, otoritas keputusan/kuorum/konflik kepentingan, multi-paket dan serah terima ke Join. | Rekomendasi: perbandingan terjelaskan dan keputusan manusia berwenang; selected bukan Join active, preferensi/harga tidak menutup syarat wajib. |
| DEC-019 | OPEN | Unit penerimaan per party/paket/versi, minimum Agreement, gate aktif, kesiapan grant dan outcome Join. | Rekomendasi approval pemilik/acceptance calon/active/grant-ready terpisah; BR-JOIN-001–012/013/022/026, policy produksi belum final. |
| DEC-020 | OPEN | Perubahan hubungan aktif, keluar normal/darurat, ganti wakil/party, handoff, restriction/restore dan akses historis. | Rekomendasi kajian dampak/scope/otoritas/versi, gate penerus terpisah dan revoke efektif tanpa menunggu handoff; BR-JOIN-011/013–026. |
| DEC-021 | OPEN | Unit baseline/master/paket, minimum terms/readiness, required parties, otoritas/kuorum/bukti persetujuan dan hierarki dokumen. | Rekomendasi versi/scope/keputusan eksplisit dan minimum yang disahkan, Agreement efektif dapat mendahului Join active tanpa gate melingkar. |
| DEC-022 | OPEN | Ketentuan kompensasi/revenue share dan hak penggunaan/kepemilikan hasil/data; batas pencatatan versus pembayaran kompleks. | Rekomendasi sumber/party/basis/unit/periode/pemicu/izin jelas, kosong bukan nol dan approval/hasil/paid bukan pemindahan dana/hak otomatis. |
| DEC-023 | OPEN | Perubahan material/minor/affected parties, waktu efektif/retroaktif/scope parsial, pause/cancel/close/reopen dan kewajiban terbuka. | Rekomendasi diff/impact/approval/versi efektif serta sumber hasil/kewajiban terpisah; policy hukum/biaya tidak diasumsikan. |
| DEC-024 | OPEN | Unit workspace/proyek, gate persiapan/eksekusi, task internal/hasil, minimum done/submission dan otoritas assignment/koreksi. | Rekomendasi scope/versi/owner/primary/penerima terpisah; done/ack bukan accepted. Memblokir finalisasi pelaksanaan dan submission. |
| DEC-025 | OPEN | Kebijakan dokumen/metadata/thread/pemirsa/versi/retensi/ekspor, pemeriksaan berkas dan sanitasi templat. | Rekomendasi per resource/tujuan/hak efektif, templat struktur tanpa data/approval/grant warisan. Memblokir finalisasi pembagian data/reuse. |
| DEC-026 | OPEN | Jadwal lokal/komitmen, readiness dependensi/receipt, reopen/arsip serta formula progres/bobot/kohor. | Rekomendasi versi sumber dan otoritas; tidak auto-shift komitmen, arsip/task done bukan hasil sukses. |
| DEC-027 | OPEN | Unit hasil/cycle/manifest/minimum pemeriksaan, basis criteria/bukti serta reviewer/pemberi putusan/kuorum/konflik. | Rekomendasi scope/versi/mandat dan rencana keputusan eksplisit; ack/unknown akses bukan putusan mutu. Memblokir finalisasi intake/review/otoritas Acceptance. |
| DEC-028 | OPEN | Kebijakan accepted/rework/rejected/clarification, partial/conditional/waiver, resubmit, deadline/withdrawal/koreksi/keberatan. | Rekomendasi penerimaan unit jelas, tanpa silent default; koreksi/cycle tertaut, tanpa rewrite histori atau arbitrase otomatis. Memblokir finalisasi keputusan dan exception. |
| DEC-029 | OPEN | Kelengkapan hasil untuk close, kewajiban/dana/usage input, eligibility BP-16, izin pengalaman dan definisi metrik/bantuan. | Rekomendasi sumber per dimensi, satu kolaborasi tidak dihitung per tahap/versi; accepted/closed bukan paid/publikasi. Memblokir agregasi close/keberhasilan/reuse final. |
| DEC-030 | OPEN | Minimum edge/versi/kondisi, owner/otoritas pengesah, required/optional/alternative, graph/iterasi dan readiness belum ditetapkan. Rekomendasi: basis eksplisit dan unknown terlihat; done/receipt/accepted/ready/paid terpisah. | OPEN; produk/bisnis dan pihak asal-penerus perlu memilih sebelum finalisasi Orchestration001–005/008. |
| DEC-031 | OPEN | Kalender/clock/batas SLA, actual vs forecast, episode/dedup/penerima/eskalasi/suppression dan keberatan belum dipilih. Rekomendasi: perjanjian menjadi dasar; ack bukan resolusi; tanpa angka/penalti default. | OPEN; pihak pemilik kewajiban dan produk/operasi; memblokir finalisasi Orchestration004/006/007. |
| DEC-032 | OPEN | Fase/action allowlist/approval/guard/pause otomasi, attempt/unknown/reconcile/ordering, hak histori/ekspor/retensi dan definisi metrik perlu dipilih. Rekomendasi: P1 sederhana/manual, aksi bisnis otorisasi domain, unknown direkonsiliasi sebelum retry. | OPEN; produk/teknologi, pemilik tindakan/informasi/operasi; memblokir finalisasi Orchestration009/010 dan kontrak lintas modul. |
| DEC-033 | OPEN | Jenis/minimum/provenance/metode/checklist/reviewer/conflict/validity/recheck dan standing/unit konfirmasi Trust perlu dipilih. Rekomendasi: scope/versi/outcome terbatas, unknown bukan verified/fraud, konfirmasi bukan acceptance/izin. | OPEN; produk/Trust/operasi dan pemilik sumber/subject; memblokir finalisasi Trust001–004/010. |
| DEC-034 | OPEN | Eligibility/unit/timing/dimensi/skala/rilis/response/edit/withdraw ulasan, dedup/insentif, report/hold/penilai/standing/banding/disposisi belum disahkan. Rekomendasi: peserta nyata, fakta/opini/konteks terpisah, dugaan bukan verdict dan banding dengan pemisahan peran. | OPEN; produk/Trust, peserta/author/subject/moderator/penilai banding; memblokir finalisasi Trust005–007. |
| DEC-035 | OPEN | Dasar penggunaan tiap konten/tujuan/pemirsa/author-subject rights, retensi/redaksi/akses kasus, Passport subset/as-of/share/format, gate metodologi skor/coverage dan metrik perlu ditetapkan. Rekomendasi: izin terpisah/current rights, ringkasan terseleksi, no-history bukan nol, bayar bukan rating; skor universal lanjutan bersyarat. | OPEN; pemilik informasi/akses, produk/Trust/teknologi/komersial/Insights; memblokir finalisasi Trust008–010 dan lintas modul. |
| DEC-036 | OPEN | Pelanggan/payer/mandat pembelian, offer/version/unit/periode/kuota/trial/entitlement, efek lifecycle/overdue/cancel serta source penagihan/rekonsiliasi dan batas data belum disahkan. Rekomendasi: versi/scope eksplisit, parameter kosong bukan gratis/unlimited, entitlement bukan grant, invoice/reported bukan cash. | OPEN; produk/komersial/keuangan/pemilik akses dan pelanggan berwenang; memblokir finalisasi Commercial fondasi. Harga/SLA/refund/pajak/metode pembayaran tidak ditetapkan. |
| DEC-037 | OPEN | Dasar issue/correction/void/credit invoice, source dana/allocation/dispute/refund, payer-beneficiary authority, clock/currency/precision/retensi/audit dan basis pengakuan belum dipilih. Rekomendasi: record/version/source terpisah, unknown reconcile sebelum retry, credit bukan cash refund; tidak membuat pajak/kurs/chargeback atau metode legal. | OPEN; keuangan/komersial/customer berwenang/payer-payee/teknologi/akses; memblokir finalisasi Commercial003/005/010 dan reporting terkait. |
| DEC-038 | OPEN | Scope/capacity/owner/output/data rights/change/cancel layanan tambahan, measurable fee trigger serta revenue-cost allocation/cohort/activation/paid retention/payback belum disahkan. Rekomendasi: delivery bukan jaminan hasil domain lain, payer bukan rating, fee dari unique event terms sah, missing cost bukan0. | OPEN; produk/komersial/service owners/Trust/operasi/Insights/keuangan; memblokir finalisasi Commercial006–009, tanpa angka harga/SLA/rate/hasil pilot rekaan. |

## Perincian sesi 1 — seluruhnya OPEN

Catatan berikut menggambarkan status sesi 1. Rujukan fitur yang kala itu planned telah dirinci pada sesi 2; kebijakan tetap OPEN. Pembaruan terkini ada di bagian sesi 2.

### DEC-006 — otoritas mewakili organisasi
- Sumber: BP-04, 6.2, 08, 09, 12; [BUS-IDENTITY](../01-business/01-identity.md), BR-IDENTITY-002, 003, 006, 009, 010, 013.
- Pemilik keputusan: pemilik produk/bisnis; penanggung jawab operasional nyata belum ditetapkan.
- Alternatif: admin sekaligus wakil bisnis; atau role admin terpisah dari mandat/cakupan tindakan.
- Rekomendasi U: pisahkan keduanya, wajibkan membership aktif untuk representasi; profesional independen memakai jalur berbeda. Mandat awal membutuhkan dasar dan keputusan pemeriksaan tercatat, tidak berasal otomatis dari pembuatan organisasi. Delegasi bertingkat bukan otomasi P1.
- Belum diputuskan: siapa pemeriksa pertama, bukti yang cukup, siapa boleh memberi cakupan apa, masa mandat, dan nasib mandat turunan bila pemberi berganti.
- Dampak: FEAT-IDENTITY-005/006 masih planned dan akan memakai asumsi eksplisit; implementasi mandat final tertahan. Tidak ada klaim sah secara hukum dari pemeriksaan operasional.

### DEC-011 — pemulihan, sengketa dan pembatasan
- Sumber: BP-10, 12, 19, 20; BUS-IDENTITY BR-IDENTITY-006, 016, 017, 018; lifecycle akun/organisasi.
- Pemilik keputusan: pemilik bisnis dan operasi platform, dengan dukungan pihak kompeten bila diperlukan.
- Alternatif: pemulihan otomatis berbasis kontak saja; atau review bukti, konteks dan keputusan operasional terkontrol.
- Rekomendasi U: jalur review untuk admin terakhir/duplikat/takeover; reviewer bukan pemohon, alasan tercatat dan ada keberatan; saat risiko akses muncul, penangguhan tidak perlu menunggu serah terima.
- Belum diputuskan: checklist bukti, level review, kategori restricted, tindakan penyelesaian yang masih boleh dilakukan, akses historis dan prosedur pemulihan organisasi archived.
- Dampak: FEAT-IDENTITY-008/010 dan aturan dukungan belum final. Perusahaan bernama/domain sama tidak digabung otomatis. Operasi tidak mendapat akses universal ke proyek.

### DEC-012 — kontak dan masa berlaku
- Sumber: turunan kebutuhan BP-02, 12; BUS-IDENTITY BR-IDENTITY-004, 007, 008, 010, 022.
- Pemilik keputusan: produk bersama operasi dan teknologi.
- Alternatif: undangan tanpa batas; atau batas berlaku eksplisit dengan penerbitan baru setelah habis.
- Rekomendasi U: gunakan batas yang dapat dikonfigurasi, target kontak terkonfirmasi, status terminal per undangan, tidak memperpanjang melalui kirim ulang pesan. Tidak menetapkan angka hari di dokumentasi sebelum diputuskan.
- Belum diputuskan: jenis kontak yang didukung, nilai masa undangan, metode pemulihan kontak dan kapan mandat wajib memiliki tanggal akhir. Kanal integrasi tetap DEC-009.
- Dampak: nilai konfigurasi dan acceptance criteria batas waktu perlu parameter, bukan angka rekaan. FEAT-IDENTITY-001/003/005 masih planned.

DEC-007 dan DEC-010 tetap OPEN: retensi, penghapusan, redaksi dan ekspor tidak dapat disimpulkan dari hak admin; dokumen identitas tidak menggantikan perjanjian atau kajian kewajiban. Tidak ada keputusan baru pemilik pada sesi ini.

## Prosedur
Tambahkan sumber, alternatif, rekomendasi, pemilik keputusan, status dan dampak ketika item diperinci. Respons pengguna yang nyata menjadi bukti keputusan; cantumkan tanggal dan ringkasannya. Jangan mengubah OPEN menjadi APPROVED karena tidak ada respons. Pekerjaan independen berlanjut memakai asumsi yang ditandai; implementasi yang bergantung tetap flagged blocked.


## Perincian sesi 2 — 1 November 2026, belum ada keputusan pemilik baru

[Spesifikasi identity](../02-features/01-identity.md) kini tersedia: 10 fitur dan 66 AC. Review-ready tidak mengubah DEC menjadi APPROVED dan tidak membuktikan aplikasi sudah diuji.

| Keputusan | Temuan/detail yang perlu ditetapkan | Rekomendasi usulan dan dampak |
|---|---|---|
| DEC-007/010 | Hak per sumber data, retensi/redaksi, penghentian akun dan penyerahan ekspor saat hak berubah. | Request/review lingkup eksplisit; periksa hak saat proses dan serah. Tidak menjanjikan penghapusan semua bukti pihak lain. Memblokir policy produksi fitur 001/009/010. |

Pemilik keputusan tetap seperti sesi 1. Nilai fixture dalam acceptance criteria hanya prasyarat pengujian yang harus dinyatakan, bukan harga/angka/policy yang sudah disepakati. Rekomendasi ini cukup untuk lanjut dokumentasi modul independen; kebijakan produksi yang bergantung tetap blocked.


## Perincian sesi 3 — 2 November 2026, seluruhnya OPEN

Sumber: [BUS-CAPABILITY](../01-business/02-capability.md), 26 BR dan 14 skenario bisnis. Rekomendasi berikut U, bukan keputusan pemilik atau bukti validasi supply. FEAT-CAPABILITY-001–010 masih planned; AC formal belum ditulis.

### DEC-013 — katalog dan profil minimum
- Pemilik keputusan: produk dan operasi jaringan; segmen pertama tetap DEC-001, batas release tetap DEC-003.
- Alternatif: kategori bebas/universal; atau kategori P1 terbatas berdefinisi, sinonim dan versi, dengan usulan kategori baru ditinjau.
- Rekomendasi: alternatif terbatas; pisahkan identitas provider organisasi/profesional, lingkup penawaran dan data yang belum tersedia. Jangan mewajibkan semua penyedia punya sertifikat/riwayat.
- Perlu ditetapkan: daftar kategori pertama, definisi/versi, minimum per jenis kemampuan dan mode private/selected-parties/network/public mana yang tersedia di P1. Tidak ada daftar industri atau mode publikasi default yang disahkan sekarang.
- Dampak: BR-CAPABILITY-001–004/018, paket fitur 001/002/007/009. Dokumentasi boleh lanjut terlabel; filter dan publication gate produksi belum final.

### DEC-014 — kapasitas, ketersediaan dan pool
- Pemilik keputusan: produk bersama operasi jaringan dan calon penyedia yang relevan; penanggung jawab nyata belum ditunjuk. Hubungan otoritas konfirmasi mengikuti DEC-006.
- Alternatif: boolean tersedia/angka bebas; atau deklarasi bersatuan, basis, periode/zona, sumber/confirmed_at dan overlap yang diketahui.
- Rekomendasi: alternatif kedua. Bedakan total-declared, remaining-declared, estimate, unknown; bedakan availability dari freshness; tidak menyimpulkan remaining dari komitmen yang belum bersumber/berizin.
- Perlu ditetapkan: unit/presisi/konversi, konvensi interval (usulan [awal, akhir)), ambang freshness per kategori, expiry deklarasi, bentuk pool privat dan siapa berhak mengonfirmasi. Nilai numerik belum dibuat.
- Dampak: BR-CAPABILITY-005–010/025; paket fitur 003/004/009/010. Dua layanan satu pool bukan dua supply independen; pencatatan manual overlap P1 bukan ledger/reservasi global. Komitmen aktual tetap Join/Agreement.

### DEC-015 — bukti, atribusi dan izin turunan
- Pemilik keputusan: bisnis/Trust/operasi dengan pemilik informasi sesuai objek; terkait DEC-005/007/010/011, tidak menggantikan keputusannya.
- Alternatif: satu label verified dan izin profil umum; atau pemeriksaan/konfirmasi berlingkup serta izin objek/versi/tujuan/pemirsa terpisah.
- Rekomendasi: alternatif kedua. Pengalaman perusahaan tidak otomatis dimiliki semua pegawai; konfirmasi keterlibatan bukan konfirmasi kualitas atau izin menampilkan nama klien/berkas/edge graph.
- Perlu ditetapkan: siapa harus menyetujui penggunaan ulang tiap jenis materi, checklist bukti/target konfirmasi, lingkup hold/moderasi dan banding, hak histori/snapshot serta metadata minimal yang boleh disimpan setelah pencabutan.
- Dampak: BR-CAPABILITY-011–017/019/022/023; paket fitur 005/006/007/008/009. Pencabutan harus membatasi penggunaan baru yang bergantung termasuk search/ekspor/graph, tanpa menjanjikan penghapusan salinan pihak luar. Retensi final tetap DEC-007.

DEC-008/009 tetap memblokir angka kapasitas teknis dan pilihan integrasi, bukan alasan mengarang SLA/kanal. DEC-005/006/007/010/011 tetap berlaku untuk hak editor/reviewer dan data privat. Harga indikatif, jika disediakan, masih opsional dan tidak menjadi kontrak final (BR-CAPABILITY-026); paket/harga bisnis mengikuti DEC-004.


## Perincian sesi 4 — 3 November 2026, seluruh keputusan tetap OPEN

[SPEC-CAPABILITY](../02-features/02-capability.md) kini merinci 10 fitur dan 46 AC. Status planned dalam catatan historis sesi 3 tidak lagi menjadi status fitur terkini; kebijakan belum disahkan. Tidak ada keputusan pemilik baru.

- DEC-013: publication gate dan kelengkapan membutuhkan katalog/minimum per jenis serta mode pemirsa yang disahkan. Jika policy wajib belum ada, simpan draft dan tahan publish, bukan memilih default publik atau sertifikasi wajib universal.
- DEC-014: unit/presisi/konversi, basis, periode/zona, freshness, pool dan konfirmasi masih parameter. Semantik batas waktu dalam fixture bukan angka policy produksi; jangan mengambil umur undangan identity untuk data kapasitas. Remaining-declared bukan hasil ledger booking.
- DEC-015 bersama DEC-005/007/010/011: sumber/cakupan pemeriksaan, pihak pemberi izin, hold/banding dan histori/snapshot tetap harus ditetapkan. Konfirmasi keterlibatan bukan izin publikasi/kualitas; data privat tidak menjadi sinyal ranking tersembunyi. Revoke berlaku pada pembacaan/penggunaan ulang baru termasuk search/ekspor/graph.
- DEC-006: editor/publisher/reviewer harus memiliki otoritas spesifik pada party/resource; membership/admin/paket berbayar bukan mandat bisnis atau akses universal.
- DEC-008/009: batas field/berkas, penyimpanan ID aksi/versi, keamanan hasil unduhan, target teknis dan kanal integrasi perlu diperinci pada kualitas/access-data. Tidak menetapkan angka/stack/vendor tanpa kebutuhan yang diputuskan.
- DEC-004: harga indikatif opsional memerlukan mata uang/basis/cakupan/periode/sumber bila digunakan, tetap bukan kontrak/harga paket final dan tidak membeli trust.

Draf cukup untuk review dan kelanjutan bisnis Opportunity; implementasi yang bergantung policy di atas tetap tertahan. Seluruh AC belum dieksekusi pada aplikasi.


## Perincian sesi 5 — 4 November 2026, seluruhnya OPEN

Sumber: [BUS-OPPORTUNITY](../01-business/03-opportunity.md). Dokumen bisnis tersedia dengan 26 BR/16 SC; FEAT-OPPORTUNITY-001–010 planned, belum AC aplikasi. Tidak ada keputusan pemilik baru.

### DEC-016 — definisi kebutuhan dan kelayakan
- Pemilik: produk bersama pemilik kebutuhan/operasi jaringan; segmen dan minimum release tetap DEC-001/003.
- Alternatif: kategori/skor agregat untuk semua syarat; atau kriteria wajib/preferensi eksplisit dengan subjek/paket, operator/bukti dan tiga nilai.
- Rekomendasi U: alternatif kedua. Candidate eligible hanya pada versi/paket dan set wajib sah ketika semua meets; fails menghalangi, unknown perlu informasi. Sertifikat diketahui expired bisa fails terhadap syarat aktif; bukti tak dapat dipakai/dibaca menjadi unknown, bukan pass.
- Perlu dipilih: minimum publish, jenis/operator P1, unit/konversi yang boleh, evidence threshold/self-claim yang diterima, applicability termasuk himpunan wajib kosong, dan syarat per lead/anggota/tiap penyedia/gabungan.
- Dampak: BR-OPPORTUNITY-001–004/007/010/012/019; fitur 001/002/003/006/008. Kategori/policy capability DEC-013/014/015 dan otoritas DEC-006 tetap berlaku.

### DEC-017 — waktu, perubahan dan pencarian ulang
- Pemilik: produk dan organisasi pemilik kebutuhan, dengan operasi/Insights untuk kohor dan sumber waktu.
- Alternatif: perubahan kriteria/tenggat tanpa riwayat dan reopen closed; atau version/approval/impact dan siklus baru tertaut.
- Rekomendasi U: versi, dampak kandidat, aturan respons terlambat/perpanjangan dan pemberitahuan relevan; baseline P1 closed terminal, pencarian baru memakai ID peluang baru tertaut, outcome Join lama tetap historis.
- Perlu dipilih: minor/material, siapa menyetujui perubahan, deadline/zona/cutoff, syarat admission exception, kebutuhan pause, kebijakan baru/round vs kebutuhan asal serta jendela pencarian/metrik. Tidak menetapkan durasi/target angka.
- Dampak: BR-OPPORTUNITY-009/011/013/015/022/025, fitur 003/005/007/009/010. Closed-selected bukan bukti kontrak atau kolaborasi aktif; perubahan komitmen masuk Join/Agreement.

### DEC-018 — keputusan dan tata seleksi
- Pemilik: bisnis/produk serta sponsor/pemilik kebutuhan; fungsi pemegang otoritas nyata belum ditetapkan.
- Alternatif: winner otomatis dari harga/skor; atau perbandingan yang dijelaskan dan approved manusia sesuai mandat.
- Rekomendasi U: preferensi setelah wajib meets, komponen/gap terlihat pada pemirsa sah, tie beralasan, usulan evaluator berbeda dari approved keputusan. Mitra dikenal tidak melewati gate wajib/approval.
- Perlu dipilih: metode urutan/bobot bila diperlukan, tie-break, katalog otoritas/kuorum/anggaran, prosedur konflik kepentingan/keberatan dan batas P1 multi-paket/tim. Tidak mengarang score universal/AI.
- Dampak: BR-OPPORTUNITY-005/017–020/026 dan fitur 004/008/009. Handoff membawa dasar kelayakan/scope/versi dan syarat yang belum menjadi komitmen; Join mengesahkan partisipasi/peran/ketentuan terbaru.

Keputusan lama DEC-005/006/007/009/010/011/013/014/015 tetap memblokir bukti, otoritas, data/retensi, kanal dan kategori/kapasitas yang belum final. Keputusan/kerja dokumentasi berikutnya dapat berlanjut memakai usulan terlabel; tidak menganggap diam sebagai approval.


### Penajaman sesi 6 parsial — 5 November 2026
DEC-006/007/013–018 tetap OPEN; tidak ada keputusan pemilik baru. SPEC-OPPORTUNITY fitur001–002 memakai struktur layar/field/revisi sebagai usulan desain. Draf parsial dapat disimpan, sedangkan tanpa katalog operator/minimum/applicability yang disepakati tidak boleh menganggap siap publikasi atau otomatis eligible saat wajib berlaku kosong. Rekomendasi DEC-016: pemilik bisnis menetapkan minimum dan perlakuan not-applicable dengan dasar/otoritas sebelum implementasi gate seleksi. DEC-014/015: konversi unit dan izin bukti harus eksplisit; bukti kedaluwarsa yang jelas gagal berbeda dari bukti tak cukup/unknown. Tidak ada angka SLA, bobot, harga, validasi hukum/pelanggan atau wawancara yang ditambahkan.

## Penyelesaian sesi 6 — 6 November 2026, seluruh keputusan tetap OPEN
[SPEC-OPPORTUNITY](../02-features/03-opportunity.md) lengkap sebagai draf10 fitur/62 AC. Catatan planned/parsial sesi5–6 sebelumnya bersifat historis, bukan status fitur terkini. Tidak ada keputusan pemilik baru; detail layar/field/versi, tiga nilai dan baseline closed terminal tetap U.
- **DEC-016 (produk/pemilik kebutuhan/operasi):** tetapkan minimum publish, katalog operator/evidence, applicability dan perlakuan himpunan wajib kosong. Rekomendasi semua wajib berlaku meets pada versi/paket sah; fails/unknown tidak ditutup preferensi, not-applicable perlu dasar/otoritas. Memblokir policy produksi fitur001/002/003/006/008.
- **DEC-017 (produk/pemilik kebutuhan/operasi/Insights):** pilih cutoff/zona/batas tepat T, late admission/extension, minor/material, waktu efektif/dampak/pemberitahuan dan kohor pencarian ulang. Rekomendasi versi/approval/needs-review dan ID pencarian baru tertaut setelah closed; bukan reset histori/jam metrik. Fixture t<T hanya contoh prasyarat pengujian, bukan policy baru disahkan. Memblokir finalisasi003/005/007/009/010.
- **DEC-018 (sponsor/pemilik kebutuhan/bisnis-produk):** tetapkan katalog approver/kuorum/anggaran/konflik kepentingan, tie dan multi-paket serta pemetaan outcome Join. Rekomendasi perbandingan komponen berizin setelah wajib memenuhi, keputusan manusia bermandat, pemeriksaan efektif saat commit dan satu keputusan efektif per cakupan eksklusif sesuai policy; tanpa auto-winner/AI/skor universal. Memblokir policy004/008/009 dan rekonsiliasi Join berikutnya.
- **DEC-006/007/014/015:** otoritas actor/party terpisah dari membership/grant; izin tujuan/objek/versi diperiksa pada baca/keputusan/delivery/ekspor. Unit/periode/freshness/pool dan bukti expired jelas gagal vs bukti tak cukup unknown tetap dibedakan. Histori bukan akses selamanya, tarif/waktu retensi tidak diisi rekaan.
- **DEC-008/009:** mutasi/bukti keputusan konsisten, operasi ber-ID dan hasil belum diketahui perlu rekonsiliasi; kanal/vendor/API, retensi ID dan target teknis tetap belum dipilih. Handoff pending/delivery bukan persetujuan Join. Kontrak outcome/urutan callback final perlu sesi7/8 dan integrations-events.
- **DEC-010/017/018:** penarikan respons/pembatalan peluang tidak otomatis membatalkan kontrak aktif. Work selesai, hasil diterima dan pembayaran tetap status berbeda.
Rekomendasi urutan keputusan: minimum/applicability/operator dahulu; waktu/perubahan/kohor; lalu otoritas/tie/multi-paket/handoff bersama Join. Dokumentasi Join dapat lanjut dengan parameter terlabel OPEN; implementasi yang bergantung belum dianggap siap produksi. Tidak ada wawancara, validasi pelanggan, penetapan harga/SLA atau klaim legalitas.


## Sesi 7 parsial — 7 November 2026, keputusan tetap OPEN
Sumber: [BUS-JOIN parsial](../01-business/04-join.md). Tidak ada approval pemilik baru; DEC-001–018 tetap OPEN.
### DEC-019 — unit penerimaan, gate aktif dan outcome Join
- Pemilik fungsi: produk/bisnis, pemilik kolaborasi dan wakil calon peserta; orang nyata belum ditunjuk.
- Pilihan: penerimaan undangan tunggal dianggap semua selesai; atau bukti terpisah approval pemilik/acceptance calon atas party/paket/versi peran-scope-terms-access yang sama.
- Rekomendasi U: pilihan kedua; active partisipasi berbeda dari kolaborasi active dan grant-ready. Grant belum siap tidak boleh membuka aksi proyek atau ditampilkan seolah akses siap.
- Perlu diputuskan: minimum Agreement untuk aktivasi, siapa/kuorum boleh menerima, unit per pihak/paket/versi, urutan approval/acceptance, expiry serta pemetaan accepted/active/outcome ke Opportunity. Tidak memilih metode tanda tangan/aturan hukum.
- Dampak: BR-JOIN-001–010/012, lima paket fitur planned awal dan kontrak Opportunity009. Rekomendasi dapat ditulis/ditinjau; gate produksi belum final.
### DEC-020 — perubahan hubungan aktif, keluar dan penggantian peserta
- Pemilik fungsi: pemilik kolaborasi/pihak terdampak bersama produk dan pemilik akses; terkait DEC-006/007/010/011/018.
- Pilihan: langsung mengganti participant/actor dan mewariskan grant; atau usulan penggantian/keluar dengan dasar, dampak tanggung jawab, persetujuan pihak relevan, handoff dan hak baru terpisah.
- Rekomendasi U: pilihan kedua. Revoke hak efektif langsung menolak aksi bergantung tanpa menunggu daftar dampak; perubahan kontrak/kewajiban tidak diputus sepihak melalui edit undangan. Restore tidak otomatis memulihkan grant terminal.
- Perlu diputuskan: otoritas keluar darurat/normal, kelanjutan kerja saat pengganti belum ada, syarat handoff, akses historis/retensi, sengketa dan dampak biaya. Ini daftar investigasi tersisa, bukan proses lengkap atau keputusan hukum.
- Dampak awal BR-JOIN-011; detail BR/SC exit/replace belum dibuat dan sesi7 tetap parsial. Rekomendasi: tuntaskan kajian ini sebelum finalisasi bisnis Join, lalu selaraskan Agreement/Workspace.


## Penyelesaian bisnis Join — 8 November 2026, belum approval
[BUS-JOIN](../01-business/04-join.md) sekarang review-ready sebagai draf26 BR/20 SC/10 alokasi fitur planned. Catatan parsial7 November historis; policy produksi tetap OPEN dan file fitur/AC Join belum tersedia.
- **DEC-019:** unit party/paket/versi, urutan approval/acceptance, minimum Agreement dan gate active versus grant-ready tetap perlu dipilih pemilik bisnis/produk/wakil pihak. Rekomendasi: catat masing-masing bukti dan sumber/versi; tidak mengaktifkan kolaborasi seluruhnya dari satu peserta active. Re-entry setelah ended memakai siklus baru tertaut, bukan reset histori. Dampak BR007/008/012/013/018/022/026.
- **DEC-020:** exit-requested berbeda dari exit-effective, pengganti party baru berbeda dari pergantian wakil. Rekomendasi usulan perubahan → kajian tanggung jawab/hasil/dependensi/kapasitas/akses/ketentuan → persetujuan/penerimaan relevan → keputusan efektif → tindak lanjut handoff/akses. Revoke efektif tidak menunggu pengganti; gap tanggung jawab tetap ditugaskan dan dilaporkan. Receipt handoff bukan penerimaan hasil/penyelesaian pembayaran.
- Alternatif yang tetap perlu diputuskan DEC-020: apakah exit dapat efektif sebelum pengganti/handoff siap pada kondisi tertentu; siapa approver/pihak terdampak/exception darurat; notice/masa transisi dan aturan overlap; akses historis/retensi; klasifikasi material/minor; proses keberatan dan pemulihan. Tanpa policy wajib tahan keputusan bergantung, bukan menetapkan hak hukum pihak atau memaksa kerja.
- **DEC-006/007/010/011/014/015/018:** wakil baru memerlukan mandat/grant sendiri, histori atribusi tetap; ended satu scope tidak mencabut grant independen tanpa kajian; pool tidak digandakan. Kebijakan biaya/kewajiban/penerimaan hasil tetap Agreement/Commercial/Acceptance. Pembatasan bukan putusan bersalah atau score buruk otomatis. Tidak ada angka notice/SLA/harga/tarif/aturan legal yang ditetapkan.
- **DEC-008/009:** rekonsiliasi mutasi/bukti keputusan, timeout, ID aksi dan urutan sumber/callback berlaku pada exit/replace/restore; kanal/retensi ID/target teknis dan kontrak integrasi final masih belum dipilih. Sesi8 dapat menyusun perilaku/AC memakai fixture eksplisit, bukan klaim policy approved.
Pemilik fungsi tetap seperti DEC-019/020; individu/kuorum belum ditetapkan. Rekomendasi prioritas: unit/gate dan minimum Agreement; otoritas perubahan/exit/exception; handoff/grant/histori serta kohor pelaporan. Tidak ada persetujuan karena diam, wawancara, validasi pelanggan atau kontak pihak lain.


## Sesi 8 — spesifikasi Join, 9 November 2026
[SPEC-JOIN](../02-features/04-join.md) kini10 fitur/66 AC, sumber26 BR/20 SC bisnis. Planned/belum fitur pada log sesi7 adalah kondisi historis. Seluruh DEC-001–020 tetap OPEN, tidak ada approval pemilik baru.
- DEC-019: penerimaan tetap party/paket/versi peran-scope-terms-access, bukti approval pemilik terpisah dari acceptance calon. Active partisipasi berbeda dari kesiapan grant/kolaborasi active. Rekomendasi sementara U: gate efektif lengkap, access-readiness pending bila grant belum sah; tindakan proyek tetap menolak tanpa hak. Minimum Agreement, urutan/kuorum/unit acceptance dan mapping outcome final perlu pemilik produk/bisnis serta wakil pihak, bukan disimpulkan dari UI.
- DEC-020: perilaku fitur007–010 merinci usul versus effective, scope parsial, exit-requested versus ended, calon pengganti ID/gate/grant baru, receipt handoff bukan penerimaan hasil, restriction efektif segera, restore tidak menghidupkan ended/grant terminal. Material/minor, notice/overlap, exception sebelum pengganti siap, otoritas/pihak terdampak, review sengketa dan hak histori tetap belum disahkan.
- DEC-006/018: katalog mandat/evaluator/approver/recipient dan kuorum tetap parameter fixture; admin/anggota/support tidak otomatis boleh approve/accept/restore atau membuka proyek. Pergantian wakil tidak mengganti party; histori atribusi sah tidak dipindah ke wakil baru.
- DEC-007/011/015: baca/proses/delivery/serah ekspor/histori/turunan memeriksa resource/tujuan/hak efektif; snapshot bukan izin selamanya. Retensi/redaksi/ukuran/unduhan dan reviewer belum final; pengakhiran satu scope tidak mencabut grant independen tanpa kajian.
- DEC-008/009: source revision/urutan, ID aksi, bukti mutasi konsisten dan rekonsiliasi timeout/duplikat/usang diwajibkan konseptual; belum memilih API/broker/vendor/kanal/TTL ID/SLA. Payload outcome minimal dengan stage accepted/active terpisah; ack/delivery bukan acceptance.
- DEC-010/012/014/016: komitmen/kewajiban, expiry/batas waktu, kapasitas/pool/evidence tetap mengikuti policy dan modul pemilik. Tidak ada harga/tarif/notice/TTL/konversi/legalitas rekaan; fixture T bukan angka atau policy produksi yang disahkan.
Rekomendasi prioritas keputusan tetap unit/gate/minimum Agreement, kemudian otoritas perubahan/exit/exception, lalu handoff/grant/histori dan kohor. Sesi9 bisnis Agreement dapat lanjut dengan parameter OPEN; implementasi produksi yang bergantung belum dianggap siap. Tidak ada wawancara/validasi pelanggan/kontak pihak lain.


## Sesi 9 — bisnis Agreement, 10 November 2026, seluruhnya OPEN
Sumber: [BUS-AGREEMENT](../01-business/05-agreement.md), 26 BR/20 SC bisnis/10 paket fitur planned. Tidak ada approval pemilik baru; seluruh DEC-001–023 OPEN.
### DEC-021 — baseline, minimum dan kewenangan
- Pemilik fungsi: produk/bisnis, organisasi pemilik/koordinator dan wakil pihak peserta; individu/kuorum belum dipilih. Terkait DEC-006/018/019.
- Alternatif: satu dokumen universal/koordinator approve semua; atau baseline/term-set per scope dengan required parties/keputusan, sumber/versi dan otoritas eksplisit.
- Rekomendasi U: alternatif kedua; minimum per jenis scope dan hierarki dokumen eksternal versus rekaman aplikasi ditetapkan dahulu. Draf parsial boleh, gate wajib belum ada menahan pengesahan/efektivitas. Jangan mengambil attachment terbaru atau jabatan/admin sebagai sumber persetujuan.
- Perlu dipilih: unit master/paket/lampiran, minimum pihak/owner/criteria/terms, bukti metode persetujuan, prioritas dokumen/konflik versi, required versus optional participants, kuorum/self-approval serta kondisi/waktu efektif.
- Dampak BR-AGREEMENT-001–012, fitur001–004 planned. Rekomendasi minimum Agreement dapat efektif sebelum Join active, readiness kolaborasi menunggu kedua gate; hindari lingkaran syarat tanpa mengubah sumber Join atau menganggap policy disahkan.
### DEC-022 — ketentuan komersial, hasil dan data
- Pemilik fungsi: pemilik kebutuhan/komersial dan wakil pihak pembayar/penerima/pemilik informasi, dengan dukungan kompeten bila diperlukan; terkait DEC-004/007/010/015.
- Alternatif: harga indikatif/paid/active menyimpulkan terms/hak; atau ketentuan per scope/sumber/versi dengan pembayar/penerima/model/basis/mata uang/unit/periode/pemicu/jadwal dan izin hasil/data terpisah.
- Rekomendasi U: alternatif kedua. Revenue share harus mendefinisikan pendapatan yang dibagi, biaya dikurangkan, bagian pihak, sumber/periode/pemilik laporan dan jadwal pembayaran; tidak mengarang persentase, rate, pajak, kurs atau legalitas.
- Perlu dipilih: model P1/field minimum, sumber status keuangan, penanganan koreksi/masalah, batas catatan terms versus transfer/escrow/split funds, sumber penggunaan/kepemilikan hasil/izin pihak ketiga, kerahasiaan/retensi/ekspor.
- Dampak BR013–016/023, fitur005/006 planned. Terms approved/hasil diterima/receipt/closed tidak auto-pay/lunas/pindah hak; biaya proyek berbeda harga langganan/fee platform.
### DEC-023 — perubahan, masalah dan penutupan
- Pemilik fungsi: produk/bisnis dan pihak yang berwenang/terdampak di kolaborasi, koordinator proses; terkait DEC-018/020/010.
- Alternatif: edit baseline berlaku segera/reopen atau tutup semuanya; atau proposed diff/impact/required approval dan revisi efektif per scope/waktu yang dapat ditelusuri.
- Rekomendasi U: alternatif kedua; perubahan criteria tidak retroaktif diam-diam, scope tidak terdampak tetap basisnya. Exit/replace Join memicu kajian tanggung jawab/terms dan handoff, bukan menghapus kewajiban/hasil/pembayaran.
- Perlu dipilih: material/minor, daftar pihak/keputusan, kuorum/penarikan approval, backdate/kondisi efektif/supersession, scope parsial/shared terms, pause/cancel/issue escalation dan checklist close/reopen/siklus baru serta kewajiban yang masih berlangsung.
- Dampak BR017–022/024/026, fitur007–010 planned. Revoke akses tetap segera berlaku walau kasus/handoff/proyeksi tertunda; pengakhiran/pembatalan bukan penetapan hak hukum/putus sengketa atau lunas otomatis.
Dokumentasi boleh lanjut ke sesi10 memakai parameter/fixture OPEN. Implementasi produksi yang bergantung tetap tertahan. Rekomendasi prioritas: minimum/unit/hierarki/otoritas, komersial-data per scope, lalu perubahan/efektivitas/close serta kontrak lintas modul. Tidak ada wawancara, validasi pelanggan, kontak pihak lain, harga/SLA atau metode hukum yang diklaim.

## Sesi10 — spesifikasi Agreement, 10 November 2026, kelanjutan manual
[SPEC-AGREEMENT](../02-features/05-agreement.md) memuat10 fitur/66 AC nyata bersumber26 BR/20 SC. Rujukan planned pada log sesi9 adalah historis. Semua DEC-001–023 tetap OPEN; tidak ada keputusan pemilik baru.
- DEC-021/006/019: fixture harus menyatakan unit master/paket, minimum per scope, hierarki dokumen, required decisions/parties, mandat/kuorum/self-approval, metode bukti dan kondisi efektif. Rekomendasi: approval terikat versi/isi, Agreement dapat effective sebelum Join active, readiness global menggabungkan kedua sumber. Policy belum ada menahan gate, bukan mengarang default. Pemilik produk/bisnis dan wakil pihak perlu menetapkan; memblokir finalisasi fitur001–004.
- DEC-022/004/010: pihak komersial pembayar/penerima perlu memilih model/basis/rumus/sumber status/pemicu/jadwal. Revenue share memerlukan dasar, potongan, bagian, sumber/pemilik/periode laporan dan jadwal; kosong bukan nol. P1 catatan/reference, tanpa transfer/escrow/split atau fee platform tersirat. Memblokir finalisasi005/009.
- DEC-022/007/015: pemilik informasi/pihak relevan perlu menetapkan sumber penggunaan/kepemilikan, izin pihak ketiga, tujuan/pemirsa/retensi/ekspor. Rekomendasi resource/versi/tujuan eksplisit, cek hak saat proses/serah/delivery; paid/active/grant bukan ownership/publikasi. Memblokir finalisasi006/010.
- DEC-023/018/020: pihak terdampak dan produk/bisnis perlu memilih material/minor/required approval, penarikan keputusan, partial/shared scope, efektivitas/backdate serta pause/cancel/issues/close/reopen dan kewajiban tersisa. Rekomendasi diff/impact/approval/effective terpisah, histori tidak dinilai retroaktif diam-diam; exit/receipt bukan hapus kewajiban. Memblokir finalisasi007–009.
- DEC-008/009/014: mutu audit/ordering/ukuran/retensi ID/kanal dan unit/pool/freshness tetap OPEN. Perilaku retry/source unavailable/revoke/unknown pada spesifikasi adalah kontrak konseptual; belum ada vendor/API/SLA atau reservasi global yang disahkan.
Prioritas rekomendasi tetap minimum/unit/hierarki/otoritas → komersial/hak hasil/data → perubahan/efektivitas/close dan kontrak lintas modul. Diam tidak mengesahkan. Tidak ada wawancara, riset eksternal, kontak pihak lain, angka harga/persen/pajak/SLA atau klaim validitas hukum. Dokumentasi dapat lanjut sesi11; implementasi produksi yang bergantung keputusan ini belum siap.

## Sesi11 — bisnis Workspace, 10 November 2026, seluruhnya OPEN
Sumber [BUS-WORKSPACE](../01-business/06-workspace.md),26 BR/20 SC/10 fitur planned. Semua DEC-001–026 OPEN, tidak ada approval baru.
### DEC-024 — unit pelaksanaan dan gate kerja
- Pemilik fungsi: produk/bisnis, koordinator dan wakil pihak/primary/penerima hasil; individu/kuorum belum ditetapkan. Terkait DEC-006/019/020/021/023.
- Alternatif: ruang dibuat langsung mengaktifkan semua task dan assignment memberi hak; atau ruang preparation dengan gate eksekusi per scope/basis/partisipasi/otoritas/resource serta owner tugas berbeda dari primary hasil.
- Rekomendasi U: alternatif kedua. Tugas internal bukan deliverable pelanggan; task done dan submission ack bukan kualitas accepted. Pengajuan mematok versi output/criteria/baseline, rework/koreksi tertaut.
- Perlu dipilih: satu/multi proyek per kolaborasi, aksi sebelum active, minimum task/done/submission/receipt, siapa start/done/koreksi/submit, assignee acceptance, pengalihan owner versus komitmen pihak, alur rework/putus Acceptance.
- Dampak BR-WORKSPACE-001/002/004–012/020/021, fitur001–004/008 planned. Policy wajib belum ada menahan gate, bukan membuat lingkaran baseline butuh Workspace active.
### DEC-025 — dokumen, diskusi dan penggunaan ulang
- Pemilik fungsi: pemilik informasi/akses dari pihak terkait, produk/teknologi, pengelola templat; terkait DEC-007/008/009/015/022.
- Alternatif: semua isi mengikuti parent proyek/link/mention/templat; atau klasifikasi/izin per resource/tujuan/pemirsa/versi termasuk metadata/preview/search dan ekspor.
- Rekomendasi U: alternatif kedua. Versi bukti tetap, diskusi bukan keputusan formal; recipient haknya dicek saat kirim/serah. Templat menyalin struktur berizin tanpa bukti klien, owner/grant/approval/done/payment proyek asal.
- Perlu dipilih: minimum metadata/format/ukuran, gate pemeriksaan berkas dan penanggung jawab kegagalan, edit/redaksi thread/dokumen, versi/retensi/histori/ekspor, pembagian child privat pada parent shared, mention/kanal, sanitasi/publikasi/retire templat dan applicability.
- Dampak BR003/013–017/022/023, fitur005/006/009/010 planned. Tidak memilih antivirus/vendor/ukuran/retensi/SLA atau menjamin file aman tanpa bukti.
### DEC-026 — jadwal, progres dan arsip
- Pemilik fungsi: koordinator/primary/pihak terdampak, produk/Insights dan pemilik akses; terkait DEC-014/020/023/024.
- Alternatif: status done/sent/arsip menjadi sukses dan tenggat otomatis bergeser; atau rencana/aktual/komitmen, input/receipt/kualitas dan arsip/close dipisah bersumber.
- Rekomendasi U: alternatif kedua. Dependency sederhana menampilkan gap/dampak/owner, perubahan komitmen melalui Agreement; metric scope/cohort/version/coverage jelas, bobot hanya bila disepakati, denominator nol undefined.
- Perlu dipilih: jenis hubungan/kondisi siap/siklus, edit jadwal operasional yang boleh, kalender/zona/respons yang disepakati, reopen/koreksi/cancel tugas, checklist arsip/restore/read-only, definisi progress/indikator/bobot dan kohor.
- Dampak BR008/009/018/019/022/023/026, fitur003/007/009/010 planned. Restore tidak menghidupkan grant terminal, arsip bukan hasil accepted/paid/North Star.
Prioritas rekomendasi: gate pelaksanaan/submission → klasifikasi/versi/reuse data → jadwal/progres/arsip. Dokumentasi dapat lanjut dengan fixture eksplisit; implementasi produksi terkait masih memerlukan keputusan pemilik. Tanpa wawancara, kontak pihak luar, harga/SLA atau klaim legalitas/pilot yang dikarang.

## Sesi12 — spesifikasi Workspace, 11 November 2026
[SPEC-WORKSPACE](../02-features/06-workspace.md) memuat10 fitur/66 AC bersumber26 BR/20 SC. Planned/belum AC pada log sesi11 bersifat historis. Semua DEC-001–026 tetap OPEN; tidak ada approval pemilik baru.
- DEC-024/006/019/021: produk/bisnis, koordinator dan wakil pihak/primary/penerima perlu menetapkan unit ruang/proyek, aksi preparation, required gate eksekusi, minimum task/done/manifest/submission/receipt, otoritas assign/start/done/koreksi/submit dan kebutuhan konfirmasi assignment. Rekomendasi U: basis/scope/partisipasi/hak eksplisit, owner task terpisah primary/penerima, done/ack bukan accepted. Memblokir finalisasi fitur001–004/008.
- DEC-025/007/008/009/015/022: pemilik informasi/akses, produk/teknologi dan pengelola templat perlu menetapkan minimum metadata/format/ukuran/proses pemeriksaan file, audience thread/mention/search, revisi/redaksi/retensi/ekspor serta sanitasi/publish/retire templat. Rekomendasi U: per resource/tujuan termasuk metadata/preview, versi manifest tetap namun hak baca/retensi tetap berlaku; parent/link/mention tidak memberi grant. Templat hanya struktur berizin, tanpa private proof/approval/grant/done/payment asal. Memblokir finalisasi005/006/009/010; tidak memilih antivirus/vendor/kuota/retensi/SLA atau mengklaim file aman.
- DEC-026/014/020/023: koordinator/primary/pihak terdampak, produk/Insights dan pemilik akses perlu menetapkan tipe/kondisi dependensi/receipt, kalender/respons/edit jadwal lokal, koreksi/reopen/cancel task, checklist arsip/restore serta definisi/bobot/progres/kohor. Rekomendasi U: rencana/aktual/komitmen berbeda, perubahan komitmen melalui Agreement; arsip bukan close bisnis, restore bukan revive grant terminal. Metrik menyebut unit/kategori/cutoff/coverage, denominator nol undefined, task count bukan North Star. Memblokir finalisasi003/007/009/010.
- DEC-008/009: source ordering, bukti mutasi/audit konsisten, rekonsiliasi unknown/duplicate/stale dan hak saat delivery/serah dirinci konseptual. API/broker/kanal/retensi ID/target mutu belum dipilih. Tidak menganggap task done/ack/receipt/arsip memberi putusan mutu, settlement atau ownership.
Prioritas rekomendasi tetap gate kerja/submission → klasifikasi/versi/reuse → jadwal/progres/arsip. Pemilik fungsi dan alternatif pada sesi11 tetap berlaku, individu/kuorum belum ditetapkan. Dokumentasi lanjut sesi13 dengan parameter OPEN, implementasi produksi yang bergantung belum siap. Tidak ada wawancara, kontak pihak luar, harga/SLA, legalitas atau hasil validasi pelanggan yang dikarang.

## Sesi13 — bisnis Acceptance, 12 November 2026, seluruhnya OPEN
Sumber [BUS-ACCEPTANCE](../01-business/07-acceptance.md),28 BR/24 SC/10 paket fitur planned. Semua DEC-001–029 tetap OPEN; tidak ada approval pemilik baru. Spesifikasi fitur/AC Acceptance belum tersedia pada checkpoint ini.
### DEC-027 — unit, basis dan otoritas pemeriksaan
- Pemilik fungsi: produk/bisnis, pemilik/koordinator kolaborasi, wakil pihak penyedia/primary dan pemberi penerimaan/pemilik informasi. Individu/kuorum belum dipilih; terkait DEC-006/007/021/024/025.
- Alternatif: satu task/current attachment dan koordinator dianggap cukup menerima semua pihak; atau unit outcome/paket/tahap eksplisit dengan manifest/result/submission/baseline/criteria version, reviewer berbeda dari decision authority dan required decision set.
- Rekomendasi U: alternatif kedua. Ack intake hanya proses; bukti/izin/metode tidak cukup → gap/unknown/clarification, bukan mutu fail atau pass. Rujukan d1/c1/b1 tetap meski current d2/c2, tetapi hak baca/retensi tetap sumbernya.
- Perlu dipilih: unit penerimaan/master/paket/tahap/cycle, minimum manifest/intake, hierarchy source, metode/bukti/applicability/not-applicable, reviewer/required decision/pemberi penerimaan, kuorum/self-review/delegasi, gate pemeriksaan file dan hak pihak ketiga.
- Dampak BR-ACCEPTANCE-001–010/025/026; fitur001–004/007/010 planned. Policy wajib/sumber belum tersedia menahan aksi terkait; tidak mengarang kontrak/metode tanda tangan/validitas hukum.
### DEC-028 — putusan, siklus dan exception
- Pemilik fungsi: pihak pemberi penerimaan dan penyedia/primary serta produk/bisnis/koordinator; reviewer kasus sesuai penugasan, terkait DEC-010/020/023/024/026/027.
- Alternatif: satu label selesai/diterima, comment/sent/timeout/withdrawal menimpa semua status; atau keputusan per unit/versi dengan temuan/reason/otoritas, rework/resubmit tertaut dan case koreksi/keberatan terpisah.
- Rekomendasi U: alternatif kedua. P1 menerima unit yang syaratnya jelas, tidak default conditional/waiver atau silent acceptance. Rework berbeda reject/clarification, evidence administratif unknown bukan quality-fail. Requested withdrawal/koreksi bukan effective atau putusan lama batal.
- Perlu dipilih: agregasi kriteria wajib/waiver dan applicability, partial/conditional acceptance yang mungkin diperlukan, terminalitas rejection/kuota atau syarat resubmit, reuse temuan lama, kalender/batas respons/clock pause/escalation, otoritas withdrawal sebelum/sesudah putusan, race dan efek koreksi/keberatan/reopen pada hasil/tugas.
- Dampak BR008–019/026, fitur003–008 planned. Perubahan criteria/scope/biaya/jadwal lewat Agreement; revoke efektif langsung, callback usang tak overwrite. Tidak membuat hak hukum pembatalan/deemed acceptance, jumlah revisi gratis, SLA numerik atau arbitrase.
### DEC-029 — penutupan, dampak dan keberhasilan
- Pemilik fungsi: pemilik/koordinator dan pihak terdampak, produk/Insights/Trust, pemilik informasi/keuangan/operasi; terkait DEC-007/010/015/022/023/026/028.
- Alternatif: setiap accepted/receipt/closed otomatis paid, publikasi dan satu sukses baru; atau source status per dimensi, completeness summary ke close bisnis, unique collaboration eligibility BP-16 serta izin reuse terpisah.
- Rekomendasi U: alternatif kedua. Acceptance memutus mutu/cycle, Agreement/proses berwenang memutus close bisnis, Workspace arsip. Partial/rework/cancelled/kewajiban/dana terbuka tetap terlihat. Receipt input bukan final mutu; koreksi accepted memunculkan impact/owner tindak lanjut, bukan auto-shift/refund.
- Perlu dipilih: checklist/reason/otoritas close dengan kewajiban terbuka, scope snapshot/success eligibility dan koreksi count/cutoff, kondisi penggunaan input setelah keputusan/koreksi, source settlement/ownership/izin pengalaman, unit/kohor/jendela/metrik operasional serta batas/waktu bantuan.
- Dampak BR014/020–025/027/028, fitur007/009/010 planned. BP-16 memerlukan sedikitnya dua organisasi atau satu organisasi+profesional independen, scope selesai dan hasil dikonfirmasi, satu hitungan; tahap/versi/resubmit tidak menggandakan. Tidak ada harga/fee/pajak/pembayaran kompleks/score atau pilot tervalidasi yang dibuat.
Prioritas rekomendasi: unit/basis/otoritas dan akses bukti → keputusan/perbaikan/exception/koreksi → close/impact/eligibility/izin pengalaman. Dokumentasi dapat lanjut sesi14 dengan fixture OPEN; implementasi produksi yang bergantung masih memerlukan keputusan pemilik. Tanpa wawancara, kontak pihak lain, legal review atau validasi pelanggan yang direka.

## Sesi14 — spesifikasi Acceptance, 12 November2026, kelanjutan manual
[SPEC-ACCEPTANCE](../02-features/07-acceptance.md) kini10 fitur/66 AC nyata, seluruh28 BR punya AC langsung dan24 SC dipetakan. Planned/belum AC pada checkpoint sesi13 adalah historis; semua DEC-001–029 tetap OPEN, tanpa approval pemilik baru.
- DEC-027/006/021/024/025: produk/bisnis, koordinator/penyedia/primary/pemberi penerimaan/pemilik informasi perlu menetapkan unit/minimum intake/manifest, hierarchy criteria/metode/applicability/izin bukti, reviewer/authority/required set/kuorum/conflict. Rekomendasi U: scope/versi/mandat eksplisit, intake ack bukan mutu, source d1/c1/b1 tidak diganti current, hak/retensi tetap aktual. Memblokir finalisasi001–004/007, bukan alasan mengarang default.
- DEC-028/010/020/023/026: pihak penerima/penyedia dan produk/koordinator perlu memilih agregasi putusan, rework/rejected/clarification, partial/conditional/waiver, retest/reuse/resubmit, deadline/clock/pause/withdrawal serta koreksi/keberatan/suspensi/reopen/race. Rekomendasi U: accepted hanya unit/versi yang seluruh gate/required decisions sah; rekomendasi/diam/timeout bukan putusan. Keputusan wajib berbeda/menolak tidak diselesaikan dengan last-arrival/majoritas tanpa policy. Request koreksi/withdrawal belum effective, correction/supersession tertaut dengan dampak sah. Memblokir finalisasi003–008.
- DEC-029/007/015/022/023/026: pemilik/pihak terdampak, produk/Insights/Trust, informasi/keuangan/operasi perlu menetapkan completeness close/kewajiban/input usage, source dana/ownership, eligibility/correction count/cutoff, izin pengalaman dan definisi kohor/bantuan. Rekomendasi U: mutu/receipt/close/arsip/dana/publikasi terpisah; BP-16 satu kolaborasi lintas pihak selesai/dikonfirmasi, bukan setiap unit/tahap/versi. Metrik coverage/category/denominator jujur, correction tidak memalsukan kejadian historis. Memblokir finalisasi007/009/010.
- DEC-008/009: bukti mutation/audit wajib konsisten dan source ordering/ID aksi direkonsiliasi pada duplicate/stale/unknown/race; recipient haknya diperiksa saat delivery/serah. Vendor/API/broker/retensi ID/kanal/target mutu belum dipilih; tanpa janji transaksi seluruh modul atomik atau angka SLA.
Pemilik fungsi/alternatif sesi13 tetap berlaku; individu/kuorum belum ditetapkan. Prioritas rekomendasi: unit/basis/otoritas/akses bukti → putusan/perbaikan/exception/koreksi → close/dampak/eligibility/izin reuse. Sesi15 dokumentasi Orchestration dapat lanjut memakai parameter OPEN; implementasi produksi terkait belum dianggap siap. Tidak ada wawancara, kontak pihak luar, harga/kuota revisi gratis/legalitas/SLA atau validasi pelanggan yang dibuat.


## Perincian sesi15 — Orchestration, 13 November 2026
Sumber [BUS-ORCHESTRATION](../01-business/08-orchestration.md),26 BR/20 skenario;10 paket fitur planned, belum AC. DEC-030–032 baru seluruhnya OPEN; DEC-001–029 tidak berubah status. Diam bukan approval.

### DEC-030 — kondisi, unit dan kewenangan dependensi
Pemilik fungsi: produk/bisnis, koordinator dan pemilik input asal/penerus, dengan pemilik akses. Pilihan yang perlu ditetapkan: minimum edge, from/to scope/unit/versi, otoritas pengesah dan perubahan, required/optional/alternative/hard-soft, iterasi/siklus, syarat penggunaan dan kombinasi readiness.
Alternatif: setiap input wajib accepted versus condition sesuai kebutuhan penggunaan yang disepakati; semua node satu proyek versus relasi lintas proyek dengan dasar izin terpisah. Rekomendasi U: mulai sederhana dengan condition/basis/versi eksplisit per relasi; semua wajib yang diketahui terpenuhi, gap kebijakan/coverage menghasilkan needs-assessment; bukan universal accepted-gate maupun optimisme unknown-ready. Siklus graph prasyarat ditahan, feedback loop dimodelkan iterasi berversi bila disepakati. Membership/assignment/edge tidak memberi mandat/grant. Agreement tetap sumber komitmen, Workspace receipt/pelaksanaan, Acceptance mutu. Dampak: finalisasi001–005/008 dan fixture sesi16/38 tertahan pada pilihan ini.

### DEC-031 — waktu, dampak, peringatan dan SLA
Pemilik fungsi: pihak pemilik kewajiban, koordinator, produk/operasi. Pilihan: zona/kalender/clock start-stop-pause/exclusions, batas tepat T, sumber aktual/forecast dan freshness, policy dedup/episode/reopen, kanal/penerima/quiet/snooze/escalation/keberatan. Alternatif: koordinasi manual dasar lebih dahulu versus engine lengkap setelah rule stabil; alert per event versus episode yang memperbarui kondisi.
Rekomendasi U: P1 follow-up sederhana/manual, peringatan lengkap P2/fase4; actual/forecast/unknown terpisah, episode mencegah spam, penerima diperiksa haknya saat kirim/buka. Ack/delivery bukan pemulihan atau applied. SLA bisnis berdasarkan ketentuan sah, bukan target keandalan platform; tanpa basis lengkap unassessable, tanpa angka/penalti/auto-accept/pay/putusan hukum. Prediksi jalur tidak membuktikan sebab/kesalahan/kerugian. Dampak: finalisasi004/006/007, aspek clock sesi27/38/43.

### DEC-032 — batas otomasi, pemulihan dan bukti
Pemilik fungsi: produk/teknologi, pemilik domain tindakan, pemilik informasi/akses, operasi/Insights. Pilihan: fase dan action allowlist, pihak persetujuan, enable/pause/disable/guard, simulasi, source ordering/ID/retry/unknown reconciliation, disposisi kasus/rule pada close/restore, retensi/ekspor/coverage dan definisi metrik.
Alternatif: manual dengan jejak dulu versus otomasi pada tindakan terotorisasi yang cukup stabil; retry langsung versus reconcile sumber ketika hasil unknown. Rekomendasi U: P1 koordinasi sederhana/manual; workflow/SLA/integrasi fase4, AI/intelijen fase5 mengikuti blueprint. Tidak memilih vendor/API/retensi/angka SLA atau mengklaim integrasi aktif. Current authority diperiksa pada efek, unknown reconcile sebelum repeat; compensation bisnis memerlukan keputusan pemilik, tidak rollback pembayaran/hasil otomatis. Audit aman per resource/tujuan, durasi bantuan actual/estimate/unknown, metrik episode/edge terpisah dari BP-16 unik kolaborasi selesai/dikonfirmasi. Dampak:009/010, sesi27/38/43 dan backlog final.

Keputusan terkait DEC-006/007/008/009/020/023/026/027/028/029 tetap OPEN. Rekomendasi urutan pilihan pemilik: condition/otoritas/versi → clock/episode/SLA → allowlist/guard/reconcile/retensi/metrik. Dokumentasi berikut boleh melanjutkan dengan parameter OPEN yang jelas; produksi tidak dianggap siap. Tidak ada wawancara, kontak luar, harga, validasi pelanggan atau pengesahan hukum dibuat.


## Sesi16 — spesifikasi Orchestration, 13 November 2026, kelanjutan manual
[SPEC-ORCHESTRATION](../02-features/08-orchestration.md) kini10 fitur/66 AC nyata;26 BR seluruhnya mempunyai AC langsung dan20 SC dipetakan. Penyebutan planned/belum AC pada checkpoint sesi15 adalah historis. DEC-001–032 tetap OPEN; tidak ada approval pemilik baru.

| Keputusan / pemilik fungsi | Rincian yang diperlukan / rekomendasi U | Dampak finalisasi |
|---|---|---|
| DEC-030/006/021/024/026/027; produk/bisnis, koordinator, owner asal/penerus dan akses | Pilih minimum edge/condition/required authority/versi, required/optional/alternative/hard-soft dan iterasi. Rekomendasi: condition penggunaan eksplisit, coverage/unknown terlihat, graph applicable divalidasi termasuk hidden path namun respons aman; cek ulang dua aktivasi concurrent agar tidak membentuk siklus. Done/receipt/accepted/ready/paid berbeda. |001–005/008 dan fixture38; gap kebijakan menahan aksi bergantung, bukan default siap. |
| DEC-031/009/023/028; pemilik kewajiban, produk/operasi | Pilih calendar/clock/batas tepat T, actual/forecast/freshness, dedup/episode/reopen/recipient/kanal/quiet/snooze/escalation/keberatan. Rekomendasi P1 sederhana/manual, engine warning/SLA sesuai fase. Ack/sent bukan recovery, snooze bukan clock pause tanpa terms, no SLA/penalti default. |004/006/007, clock dan delivery lintas modul. |
| DEC-032/007/008/015/026/029; produk/teknologi/pemilik tindakan/informasi/operasi/Insights | Pilih fase/action allowlist/guard/approval/pause/disable, sumber urutan/attempt/retry/unknown reconciliation, disposisi restore/close, retensi/redaksi/ekspor/batas data serta definisi metrik. Rekomendasi: current authority pada efek, unknown reconcile dahulu, source effective berbeda applied. Simulasi bukan produksi; revoke tidak menunggu proyeksi. |009/010 dan sesi27/38/43; engine/integrasi belum diklaim tersedia. |

Alternatif/pemilik fungsi pada sesi15 tetap berlaku; individu/kuorum belum ditetapkan. Prioritas tetap condition/otoritas/versi → clock/episode/SLA → allowlist/guard/reconcile/retensi/metrik. Tidak auto-accept/pay/ubah komitmen, tidak menetapkan legal effect/skor universal/publikasi dari graph atau SLA. Tiap fitur menguji empty/loading/denied/conflict/source-unavailable/unknown dan event/receipt/status sumber terpisah.66 AC belum dieksekusi; fixture parameter OPEN bukan approval produksi. Tidak ada wawancara, kontak luar, riset eksternal, harga/SLA/vendor/API/retensi/legalitas atau validasi pelanggan yang dibuat. Dokumentasi dapat lanjut sesi17 Trust; produksi yang bergantung kebijakan masih tertahan.


## Sesi17 — bisnis Trust, 13 November 2026, seluruhnya OPEN
Sumber [BUS-TRUST](../01-business/09-trust.md),32 BR/24 skenario bisnis/10 paket fitur planned; belum file spesifikasi atau AC Trust. Semua DEC-001–035 OPEN; tidak ada approval pemilik baru.

### DEC-033 — scope, metode, pemeriksa dan konfirmasi
Pemilik fungsi: produk/Trust/operasi, pemilik sumber/subject dan pihak pemberi konfirmasi. Individu/katalog otoritas/kuorum belum dipilih. Terkait DEC-005/006/015/025/027/029.
- Pilih jenis/minimum evidence dan label scope, sumber/versi/internal-eksternal, method/checklist/reviewer kompetensi/penugasan/conflict, outcome/tanggal/expiry/freshness/recheck, unit/target/standing/otoritas konfirmasi serta pengendalian revisi material.
- Alternatif: badge umum dari status organisasi/paid versus bukti dan hasil per scope; self-check dianggap independen versus penugasan/konflik jujur; issuer/integrasi otomatis langsung versus pemeriksaan dasar manual yang benar-benar dapat dilakukan.
- Rekomendasi U: provenance/scope/versi eksplisit; self-claim, checked, confirmed, expired, unavailable dan disputed berbeda. Nonrespons bukan confirmation/kualitas buruk, konfirmasi bukan acceptance/izin publikasi. Expiry T mengikuti usulan capability tanpa menambah angka. Konflik reviewer menahan independent outcome; tidak membuat nama reviewer/issuer/API tersedia.
- Dampak: BR001–011/027/028, finalisasi fitur001–004/010 dan pendalaman39. Kebijakan minimum yang belum ada menahan pengesahan bergantung, bukan menutup seluruh dokumentasi.

### DEC-034 — ulasan, tanggapan, moderasi dan banding
Pemilik fungsi: produk/Trust, peserta/author/subject, moderator/penilai banding dan operasi; terkait DEC-005/010/011/015/020/028/029.
- Pilih actual-involvement eligibility/unit/author authority/periode, dimensi/skala/factual evidence/opini, timing/release/response/edit/withdraw, dedup/incentive/conflict, standing report/temporary hold/reviewer/method/outcome serta pemisahan banding/disposisi dan jalur keberatan.
- Alternatif: ulasan hanya hasil berhasil/subjek boleh veto versus pengalaman peserta nyata termasuk scope cancelled/rework sesuai policy dan proses koreksi/moderasi beralasan; label otomatis dari delay/SLA versus kinerja contextual baseline/perubahan/hambatan.
- Rekomendasi U: tidak menghilangkan kritik karena negative/cancelled atau persetujuan subjek semata, sekaligus tidak memberi hak membocorkan bukti privat/tuduhan tidak terbukti. Pisahkan fakta/opini dan dugaan/verdict, temporary hold scope/reason/otoritas, reviewer banding memenuhi pemisahan. Tanpa penilai sah pending/gap, tidak mengarang independensi.
- Dampak: BR012–021, fitur004–007 dan sesi39/41/43. Tidak menetapkan bintang/bobot, blind-review default, jendela hari/kuota/biaya banding/sanksi atau finalitas hukum. Substansi mutu/kontrak tetap pemilik domain, bukan arbitrase Trust.

### DEC-035 — penggunaan bukti, Passport, batas skor dan mutu
Pemilik fungsi: pemilik informasi/akses, produk/Trust/teknologi/komersial, author/subject/pihak ketiga terkait dan Insights/operasi; terkait DEC-007/015/022/025/029/032.
- Pilih dasar penggunaan per jenis isi/versi/tujuan/pemirsa (ringkasan/file/client name/komentar/graph), hak author-subject dan pihak ketiga, retensi/redaksi/ekspor/case standing bekas peserta, current-right check/propagasi correction, subset/format/as-of/share/freshness Passport, metodologi skor/coverage jika layak kelak, metric cohorts dan pencatatan operasi.
- Alternatif: semua mengikuti grant/accepted/paid atau pemilik profil memberi izin seluruhnya versus dasar terpisah sesuai sumber konten; Passport seolah lengkap/live versus ringkasan terseleksi/as-of; skor0 untuk profil baru versus bukti belum cukup; bayar menaikkan rating versus service reference terpisah dari outcome.
- Rekomendasi U: hak tindakan/claim/confirmation/acceptance/publication berbeda; revoke berlaku pada penggunaan baru read/search/delivery/export/graph, snapshot bukan grant abadi. Hak subjek tidak otomatis veto semua kritik, hak penulis bukan izin memakai file klien. Passport subset tidak membocorkan item yang dihilangkan atau mengklaim semua verified; tidak menjanjikan menarik kembali salinan luar. Skor universal lanjutan hanya cukup bukti/metodologi terjelaskan, AI fase5; tidak mengarang bobot/threshold. Tidak ada riwayat/expired/unavailable bukan nol/buruk/fraud. Pembayaran pemeriksaan tidak membeli performance rating.
- Dampak: BR022–032 dan003, finalisasi008–010, sesi26/27/39/40/42/43. Retensi/ukuran/kanal/clock/harga/SLA/metode legal belum disahkan. Audit/ID/unknown reconciliation dan denominator0/coverage wajib jujur; semua504 AC sebelumnya tetap belum dieksekusi.

Prioritas rekomendasi: provenance/scope/metode/otoritas → ulasan/konteks/tanggapan/koreksi/banding → dasar sharing/Passport/retensi/mutu/metodologi. Dokumentasi dapat lanjut sesi18 dengan parameter OPEN dan fixture eksplisit, bukan persetujuan karena diam. Tidak ada riset eksternal/wawancara/kontak pihak luar/harga/angka SLA/validitas hukum/validasi pelanggan yang dibuat. Perapian jeda tabel DEC-030 menyatukan daftar keputusan agar barisnya ter-render sebagai tabel; isi/status keputusan lama tidak diubah.


## Sesi18 — spesifikasi Trust, 14 November 2026
[SPEC-TRUST](../02-features/09-trust.md) kini10 fitur/66 AC nyata; seluruh32 BR punya AC langsung dan24 SC dipetakan. Planned/belum AC pada checkpoint sesi17 adalah historis. DEC-001–035 tetap OPEN; tidak ada keputusan pemilik baru.

| Keputusan / pemilik fungsi | Pilihan yang masih diperlukan / rekomendasi U | Dampak finalisasi |
|---|---|---|
| DEC-033/005/006/015; produk/Trust/operasi/pemilik sumber/subject/pihak konfirmasi | Pilih minimum evidence/provenance/scope/metode/checklist/reviewer-conflict/expiry/recheck, target/unit/standing/independensi konfirmasi. Rekomendasi: outcome berscope, external self-claim tanpa proyek palsu, nonrespons bukan confirmation/buruk, recheck/versi material tak mewarisi pass, bayar tidak menentukan hasil. |001–004/010 dan fixture39 memerlukan dasar ini; wajib belum ada menahan aksi bergantung, bukan mengarang source/metode/API. |
| DEC-034/005/010/011/015/020/028/029; produk/Trust, peserta/author/subject, moderator/penilai banding | Pilih eligibility/unit/periode/dimensi/skala/timing/rilis/response/edit/withdraw/dedup/incentive, report/temporary measure/reviewer/appeal/disposisi. Rekomendasi: feedback peserta nyata termasuk scope cancelled/rework sesuai policy, fakta/opini/limitation terpisah, kritik tidak ditolak hanya negatif/subjek tidak suka; report bukan verdict dan banding butuh penilai sah terpisah. |004–007 belum final tanpa policy; tidak memilih bintang/bobot/window hari/fee/kuota/penalti/finalitas hukum atau memberi subject veto semua kritik. |
| DEC-035/007/015/022/025/029/032; pemilik informasi/akses/author-subject, produk/Trust/teknologi/komersial/Insights | Pilih dasar tiap content/version/purpose/audience/third-party right/retensi/redaksi/standing histori, Passport subset/as-of/format/share/current checks serta sufficient-evidence/metodologi skor/coverage/metric cohorts. Rekomendasi: current rights saat baca/proses/serah, revocation tak menunggu indeks; Passport bukan lengkap/live/izin abadi; no-history/expired/unavailable bukan0/buruk/fraud; skor universal tidak MVP. |008–010 dan lintas modul tertahan pada parameter terkait. Tidak mengarang retensi/ukuran/vendor/model AI/harga atau menjanjikan recall salinan luar. |

Pemilik fungsi/alternatif sesi17 tetap berlaku; individu/kuorum belum ditetapkan. Shared T-01–08 dan AC061–066 merinci current authority, audit/unknown/reconcile, delivery terpisah, versi/retensi/hak child dan state UI. Response-withdraw, edit-release, correction-revoke, decide-appeal dan export-revoke memakai revisi/hak terkini tanpa overwrite/callback usang. Penulisan fixture bukan approval policy produksi. Confirmation, checked, accepted, report/dispute, review release, publication rights, Passport dan payment tetap dimensi terpisah.

Prioritas tetap provenance/scope/metode/otoritas → actual involvement/konteks/review/koreksi/banding → dasar sharing/Passport/retensi/mutu/metodologi. Tidak ada penelitian eksternal/wawancara/kontak luar, harga/SLA/legal review atau validasi pelanggan dibuat.66 AC Trust dan total570 AC spesifikasi belum dieksekusi; implementasi/pilot tidak dilakukan. Dokumentasi dapat lanjut sesi19 Commercial, produksi yang bergantung kebijakan belum dianggap siap.


## Sesi19 parsial — 15 November2026
[BUS-COMMERCIAL](../01-business/10-commercial.md) draft8 BR/6 SC/3 alokasi planned fondasi, bukan modul selesai/AC. DEC-036 ditambahkan OPEN, DEC-001–035 tetap OPEN. Pemilik fungsi produk/komersial/keuangan/akses/pelanggan berwenang perlu memilih offer minimum/otoritas/unit/periode/kuota/efektivitas, entitlement/metering/change/overdue/cancel dan dasar invoice/evidence/reconciliation. Alternatif semua ikut admin/paid versus sumber eligibility/authority/grant/status terpisah; rekomendasi alternatif kedua. Jangan invent harga/trial/grace/SLA/refund/pajak/auto-charge atau aturan legal. Dampak BR001–008 dan planned001–003; lifecycle/layanan tambahan/ekonomi masih harus ditulis pada sisa sesi19 sebelum sesi20. DEC-004/006/007/010/022/029/035 tetap relevan. Checkpoint terbatas karena mulai mendekati06:00; bukan approval atau validasi pelanggan. Tidak menghubungi pihak lain/riset eksternal.


## Kelanjutan sesi19 — bisnis Commercial, 16 November2026
[BUS-COMMERCIAL](../01-business/10-commercial.md) kini32 BR/24 SC bisnis/10 planned FEAT, review-ready sebagai draf. BR001–008/SC001–006 dari checkpoint15 November tetap persis;009–032/007–024 melengkapi lifecycle/metering/finance/services/economics. Planned3/belum selesai pada log parsial adalah historis; spesifikasi/AC Commercial tetap belum tersedia.

### DEC-036 diperinci — subscription, entitlement dan admission
Pemilik fungsi produk/komersial/customer berwenang/akses/owner meter; terkait DEC-004/006/007/008/009/022.
- Pilih offer/minimum/version/clock/unit/periode/kuota/eligibility/source authority, subscription approval-effective gates, metering definitions/pool/exclusions/reset, reservation/concurrency/unknown, over-limit/usage unknown existing-resource/read/export dispositions, change/renewal/trial/notice/overdue/cancel/end/restore.
- Alternatif: paid/admin memberi seluruh hak dan unknown meter dianggap0 versus eligibility/mandat/grant/source ledger terpisah; auto-renew/prorata/grace baku versus policy eksplisit per terms/effective version.
- Rekomendasi U: alternatif kedua, tidak membuat gratis/unlimited/auto-charge/auto-delete atau ketentuan angka baru; source effective berbeda entitlement applied. Pihak undangan punya batas proyek sesuai grant/policy, bukan otomatis billable seat/member atau pelanggan sendiri. Cancel layanan tidak membatalkan kontrak/hasil/dana/hak histori domain lain.
- Dampak BR001–004/008–018, finalisasi fitur001/002/004 dan fixture40; gate wajib yang belum ada menahan tindakan bergantung, bukan mengesahkan policy karena diam.

### DEC-037 — tagihan, sumber dana, koreksi dan refund
Pemilik fungsi keuangan/komersial/customer-payer-payee berwenang/teknologi/akses; terkait DEC-004/007/008/009/010/022/029/032.
- Pilih minimum source order/item/unit/currency/amount/period/due, issue/correction/void/credit authority, source confidence/metode pencatatan dana, allocation/unmatched/partial/duplicate/overpayment/reversal, dispute standing/reason/owner, refund beneficiary/value/basis/request-approve-execution-confirmation, retry/source ordering/audit dan retensi.
- Alternatif: invoice/screenshot/queue ACK dianggap cash dan credit dianggap refund versus source record/reconcile/effect terpisah; overwrite issued versus adjustment lama-baru tertaut.
- Rekomendasi U: sumber/otoritas/revisi/ID aksi/currency/periode harus cocok; unknown reconcile sebelum retry, tidak menggandakan saldo/refund atau memindah tenant tanpa basis. Pendapatan/invoiced/cash/nilai proyek dipisah. Tidak memilih pajak/kurs/rekognisi pendapatan/metode legal/chargeback rights atau menganggap gateway/API/mitra tersedia.
- Dampak BR005–008/019–024/032, fitur003/005/010 dan basis reporting; tidak ada transfer/refund/penagihan pihak luar dilakukan dalam sesi dokumentasi ini.

### DEC-038 — service orders, conditional fee dan ekonomi
Pemilik fungsi produk/komersial/service owners/Trust/operasi/Insights/keuangan/customer berwenang; terkait DEC-004/010/022/029/035.
- Pilih scope/output/input obligations/owner/capacity/limits/basis biaya-trigger/approval/change/cancel/data rights pada sourcing, pemeriksaan, integrasi-maintenance dan project management. Pilih event/basis/attribution/source/unique ID/correction-refund untuk eksperimen success/transaction fee; complex payments tetap lanjutan.
- Alternatif: jaminan selected/Join/verified dari delivery/payment versus output layanan berlingkup dan keputusan domain terpisah; fee universal tersirat versus measurable event/terms disetujui. Rekomendasi alternatif kedua, bayar pemeriksaan tidak membeli rating dan operator tidak menerima/menandatangani bagi pelanggan tanpa mandat.
- Pilih revenue/cost recognition basis, direct-cost/allocation rules actual-estimate-unknown, comparable currency/period/cohorts/activation/paid retention/CAC/payback; rumus dalam BUS§5 adalah U untuk review, bukan policy akuntansi/legal yang diklaim berlaku. Missing source bukan0, denominator0 undefined, belum payback/unknown tidak diganti proyeksi pasti.
- Dampak BR025–031 dan007, fitur006–009 serta Insights/lintas modul. Tidak ada harga/rate/SLA/target/biaya pelanggan/pilot/willingness-to-pay atau wawancara rekaan.

DEC-001–038 seluruhnya OPEN; individu/kuorum/policy produksi belum dipilih. Prioritas: offer/otoritas/eligibility/meter/term lifecycle → invoice/source dana/adjustment/dispute/refund → service scope/fee events/economic definitions. Dokumentasi dapat lanjut sesi20 memakai parameter OPEN/fixture eksplisit, implementasi yang bergantung belum dianggap siap. Tanpa riset eksternal/kontak luar/legal review/validasi pelanggan.


## Sesi20 — spesifikasi Commercial, 17 November2026
[SPEC-COMMERCIAL](../02-features/10-commercial.md) kini10 fitur/66 AC nyata,32 BR seluruhnya punya AC langsung dan24 SC dipetakan. Planned/belum AC pada checkpoint bisnis sesi19 historis. DEC-001–038 tetap OPEN; tidak ada harga/policy/otoritas produksi disahkan karena diam.

| Keputusan / pemilik fungsi | Pilihan masih diperlukan / rekomendasi U | Dampak finalisasi |
|---|---|---|
| DEC-036/004/006/007/008/009/022; produk/komersial/customer berwenang/akses/owner meter | Minimum offer-version/basis value-unit-currency/approval/berlaku, term/activation source-effect-applied, meter unit/pool/exclusions/reset/reservation/concurrency/unknown/over-limit/disposisi, change/renewal/trial/notice/overdue/end/restore. Rekomendasi: eligibility bukan ACL, source ledger/current rights, unknown bukan0/gratis/unlimited; no default auto-charge/prorata/grace/delete. |001/002/004 dan fixture40; gate wajib belum ada menahan tindakan bergantung, bukan semua dianggap active. |
| DEC-037/004/007/008/009/010/022/029/032; finance/komersial/customer-payer-payee/teknologi/akses | Source invoice/item/unit/period/currency/precision/rounding/authority, issue/correction/void/credit, source confidence/allocation/reversal/dispute/refund beneficiary/value/basis/approval/execution confirmation, audit/retry/retensi. Rekomendasi: invoice/credit/report/approval bukan cash/refund, unknown reconcile sebelum retry, no double allocation/refund/lintas tenant atau stale overwrite. |003/005/010 serta reporting terkait; tidak menentukan pajak/kurs/recognition/legal form/chargeback rights/gateway terpasang. |
| DEC-038/004/010/022/029/035; produk/komersial/service owners/Trust/operasi/Insights/finance | Scope/output/input/owner/capacity/data rights/limits/fee/change/cancel/delivery untuk sourcing/verification/integrasi/maintenance/pengelolaan; measurable fee event/attribution/unique ID/correction; economics comparable basis/allocation/cohort/activation/retention/CAC/payback. Rekomendasi: delivery bukan jaminan domain lain, payer bukan rating, fee hanya trigger terms sah dan missing source bukan0; actual/estimate/unknown/forecast terpisah. |006–009 serta lintas modul; no rate/harga/SLA/target/bobot/partner/hasil pilot yang dibuat. |

COM-01–08 dan AC061–066 berlaku lintas fitur applicable, termasuk ledger/worker/retry/callback/delivery/export. Kasus concurrent admission-reservation, correction-allocation, refund-retry, overdue-late payment, renewal-cancel dan export-revoke memakai source/hak/revisi terkini dengan output aman. Bukti audit tidak pasti bukan success; tidak menjanjikan transaksi seluruh modul atomik, default tax/FX/kuota/retensi atau permission global dari paid. Compensation/Acceptance/Trust/ownership/publication/NSM tetap pemilik source masing-masing.

Pemilik fungsi/alternatif sesi19 tetap berlaku; individu/kuorum/policy produksi belum dipilih. Fixture policy/fase yang eksplisit bukan approval pelanggan/produksi; P1 catatan/manual/source references dibedakan complex execution lanjutan. Tidak ada transfer/charge/refund/kontak luar/riset eksternal/wawancara/legal review/validasi pelanggan dilakukan.66 AC Commercial dan636 AC total belum dieksekusi. Dokumentasi dapat lanjut sesi21 bisnis Platform Operations, produksi yang tergantung keputusan ini belum siap.

## Sesi21–22 — operasi platform, 17 November 2026, kelanjutan manual
[Bisnis](../01-business/11-platform-operations.md)30 BR/24 SC dan [spesifikasi](../02-features/11-platform-operations.md)10 fitur/66 AC. Semua usulan di bawah OPEN, individu/kuorum belum ditetapkan; diam bukan approval.

| ID | Status | Pemilik fungsi / pilihan yang perlu disahkan | Rekomendasi U / dampak |
|---|---|---|---|
| DEC-039 | OPEN | Produk/operasi/customer success/teknologi: taxonomy dan minimum intake, standing pemohon, priority/impact/clock/calendar, eligible owner/kapasitas/perangkapan/handoff/escalation, closure/auto-close/reopen dan meaningful response | Satu owner utama efektif, intake sah dapat recorded dengan gap, unknown tidak resolved; support mengoordinasikan bukan mengambil kuasa domain. Memblokir finalisasi Operations001–004/007/008 dan fixture41. |
| DEC-040 | OPEN | Trust/Identity/operasi/pemilik data/kontrol akses: report/standing/evidence/checklist/reviewer conflict, source restriction/urgent/review/end, appeal admissibility/pemisahan penilai/recovery, reporter disclosure/redaction/retention | Dugaan bukan verdict; urgent bukan bypass, restriction scoped dan restore bukan auto-grant; source putusan tetap domain. Memblokir Operations005/006/010 serta access-data/quality; terkait DEC-005–012/015/034/035. |
| DEC-041 | OPEN | Operasi/finance/Insights/produk: activity/effort unit/overlap/joint work/allocation/rate/currency/cohort/window, response/resolution/aging/mutu/activation source dan automation gates | Actual-estimate-unknown terpisah, missing cost bukan0/invoice, denominator0 undefined, close bukan NSM/activation. Memblokir Operations009 dan reporting/fixture41/Insights; terkait DEC-008/029/032/036–038. |

DEC-001–041 OPEN. Fitur001–010 mengacu source domain dan66 AC belum dieksekusi; total702 AC spesifikasi. Tidak ada SLA/harga/retensi/sanksi/otoritas legal atau hasil pilot ditetapkan, coding aplikasi/riset eksternal/kontak pihak luar tidak dilakukan. Berikutnya sesi23 bisnis Insights; pendalaman41/rekonsiliasi43–45 tetap diperlukan.

## Sesi23–27 — Insights dan lintas modul,17 November2026, kelanjutan manual
[BUS-INSIGHTS](../01-business/12-insights.md)30 BR/24 SC dan [SPEC](../02-features/12-insights.md)10 fitur/46 AC aktual. Domain-model/access-data/integrations-events/quality-operations memetakan kontrak12 modul, bukan implementasi/tes. Semua keputusan baru OPEN; individu/kuorum belum ditetapkan.
| ID | Status | Pemilik fungsi / pilihan belum disahkan | Rekomendasi U / dampak |
|---|---|---|---|
| DEC-042 | OPEN | Produk/Insights/owner source/finance/operasi: definisi/version/unit/formula/inclusions/exclusions/cohort/window/timezone/clock/as-of/quality/freshness/eligibility BP-16/correction/comparability/meaningful response | Source/version/coverage/unknown eksplisit; NSM satu kolaborasi eligible, denominator0 undefined, missing bukan0. Finalisasi Insights001–005, Operations metrics, fixture42 dan implementasi laporan tertahan pada parameter. |
| DEC-043 | OPEN | Produk/Trust/pemilik data/akses/Insights/customer: source-purpose-audience/use/derive/graph node-edge/inference/disclosure/small-cohort/methodology/score-gates/reuse/training rights | Hak source read bukan analytics/publish/train, graph bukan reservasi, paid/no-history bukan rating; fase skor universal tetap lanjutan. Finalisasi Insights006–008/010 dan access-data memerlukan pilihan. Tidak membuat threshold/legal basis/consent validity. |
| DEC-044 | OPEN | Produk/teknologi/model/experiment owner/source owners/pemilik informasi: protocol/baseline/eligibility/assignment/exposure/guard/stop/cost/review; AI phase/model boundary/input-output/log/retrieval/training/retention/vendor/data handling/approval | AI fase5 draf, unsupported claims/gap terlihat, source eksternal bukan authority; approval tiap domain manusia. Draft protocol bukan uplift/hasil pilot. Finalisasi Insights008–010/evaluasi42/rekonsiliasi43–45 tertahan. |

DEC-001–044 seluruhnya OPEN. Tidak memilih stack/schema fisik/broker/vendor/angka SLA/RTO/RPO/retensi/harga/disclosure thresholds atau legalitas; tidak mengklaim akun/integrasi/model/partner tersedia. Cross docs memberi behavior/fixture dan daftar parameter owner, bukan readiness produksi. Semua748 AC formal belum dieksekusi. Berikutnya sesi28 acceptance-scenarios lalu29 backlog,30 audit draf dan31–45 pendalaman.

## Sesi28–30 — delivery dan audit draf,17 November2026
Enam dokumen lintas/delivery dan12 pasangan modul tersedia substantif. Backlog mencakup120 FEAT/748 AC belum dieksekusi;16 DEL/Q/INV adalah fixture kontrak, bukan actual test atau AC formal tambahan. Audit draft-audit.md merangkum330 BR,source rights/status/phase/clock/unknown/correction dan gap.

DEC-001–044 tetap OPEN tanpa approval baru. Urutan rekomendasi backlog: segmen/MVP/authority/data minimum→workflow criteria/terms/hasil→quality/ops/Trust→finance/service policy→Insights/disclosure/AI. Semua pemilik fungsi/alternatif/dampak pada register tetap berlaku. Estimasi S/M/L/XL hanya relatif berdasarkan kompleksitas/asumsi, bukan harga/hari komitmen. Finalisasi/pembangunan yang bergantung policy belum ready; pendalaman31–45 tetap perlu.

## Pendalaman31 — Identity,17 November2026
[Review66 AC](reviews/31-identity.md) dan append BUS/SPEC Identity memperjelas source context/authority/retry/revoke/restore/history, tidak mengubah22 BR/66 AC atau menambah ID DEC.
| Keputusan yang tetap OPEN | Pilihan/gap spesifik | Rekomendasi U / dampak |
|---|---|---|
| DEC-006 |Mandate sudah active ketika grantor kehilangan authority: dependency/lineage/subset/efek turunan belum dipilih. Proposed sebelum active sudah current-authority recheck menurut AC030.|Taut source basis/lineage, tahan aksi baru bila authority tak dapat dievaluasi. Jangan mengarang semua active mandates otomatis revoked atau permanent. Memblokir finalisasi Identity005–007/worker/revoke lineage.|
| DEC-011/012 bersama006 |Account closure-requested last-admin versus final end/effective-admin count: account gate dapat membuat admin tidak efektif sebelum successor, sementara normal exit menjaga last-admin.|Pisahkan request/final/source-dependent rights, pilih fungsi akun terbatas/jalur handoff/recovery dan pengaman terotorisasi. Jangan memakai request closure sebagai bypass last-admin. Pemilik harus memutus semantik akun/role/state dan reviewer. Memblokir Identity001/004/007/008.|
| DEC-006/011/012 |Role/subset/issuer eligibility/perangkapan/effective admin count/source clock/T/replace boundary.|Source/version/acceptance/current validity eksplisit; resend bukan TTL reset. Variasi T simbolik sebelum/tepat/sesudah tanpa TTL angka rekaan.|
| DEC-007/010/011 |Minimal retained attribution/raw history/payload redaction/erase/appeal/access basis dan archive restore draft.|Source corrections tertaut,current rights saat baca/serah, jangan menghapus seluruh histori pihak lain atau revive terminal grants. Implementasi Identity008–010/access-data menunggu policy.|

Seluruh DEC-001–044 tetap OPEN, tiada owner approval/legal validation. Pendalaman31 draf selesai dengan66 fixture varian/8 race groups, semua source AC belum dieksekusi. Sesi43–45 tetap merekonsiliasi pilihan pemilik dan source kontrak terkini.

## Pendalaman32 dan awal33 —17 November2026,kelanjutan manual
- [Review32](reviews/32-capability.md):26 BR/10 fitur/46 AC baseline tetap,46 varian fixture per-AC,12 kasus pool/freshness/permission/source ordering dan4 gap policy;review desain selesai sebagai draf,bukan actual app tests.
- [Review33 parsial](reviews/33-opportunity.md):truth table mandatory/preference/applicability/needs-review,8 fixture awal,handoff Capability dan daftar sisa review62 AC/seleksi/cancel/cohort.33 BELUM selesai;next tetap33,bukan34.
- DEC013:minimum per jenis/kategori/version/audience belum dipilih. DEC014:canonical pool source/conflicting declarations/comparability/overlap/window/freshness/confirmer belum dipilih;rekomendasi reconcile authority/version,bukan sum/max/arrival atau hidden remaining dari proyek privat.
- DEC015 bersama007/035/043:summary/file/client/graph/analytics/model/history permission/disclosure berbeda;aggregate/count/overlap summary bukan otomatis aman/current permission. DEC005/006/033/034/040:confirmation scope/reviewer/banding bukan blanket verification atau report=ban.
- DEC016:mandatory set/applicability/subject lead/tiap anggota/gabungan/empty set/ekuivalensi harus explicit source;unknown bukan fails/pass,eligible historical basis tidak selalu current.
- DEC017/018:cutoff/material change/cancel/new search/denominator,tie/kuorum/conflict/budget tetap perlu diperdalam33;tidak ada nilai/otoritas dipilih sekarang.
Seluruh DEC001–044 OPEN,tiada keputusan pemilik baru/harga/SLA/TTL/conversion/legalitas/global ledger/model/vendor/pilot/wawancara/kontak luar/riset eksternal. Draf/policy fixture bukan approved produksi.

## Penyelesaian33–35 —17 November2026,kelanjutan manual
[Opportunity33](reviews/33-opportunity.md) kini lengkap review62 AC/20 fixture,menuntaskan checkpoint parsial. [Join34](reviews/34-join.md)66 AC/16 fixture dan5 isu, [Agreement35](reviews/35-agreement.md)66 AC/12 fixture/10 area dan5 isu. Semua reviewed-design/not-run,bukan app tests atau194 AC baru.
- DEC016:mandatory/applicability/empty set/evidence equivalence/current source basis tetap policy OPEN. DEC017/018:late response/material change/rescind/closed/new search/cohort root-need versussearch ID,censoring/tie/quorum/conflict/budget belum dipilih. Approval exclusive scope bersaing harus coherent source revision,bukan dua winner dari stale base.
- DEC019/020:party-package-terms-access version,approval/candidate acceptance/active/grant-ready/whole readiness,representative versusparty replacement,scope partial/overlap/pool/source-clock/owner-gap/history rights. Exit-requested bukan ended/free obligations;revoke tidak menunggu successor/handoff. Receipt bukan accepted hasil.
- DEC021:baseline content-version/scope/party/required approval/quorum/effective time danhierarki sumber. Preparation/effective Agreement dapat mendahului Join active tanpa gate melingkar. DEC022:money/usage/ownership sumber terpisah,terms/revenue share/receipt/closed bukan settlement/transfer/publication/legal verdict. DEC023:material/partial/retroactive/cancel/close/reopen/affected-party scope belum dipilih,no historical rewrite atauhapus kewajiban.
Semua DEC001–044 OPEN. Ini penajaman keputusan existing,bukan keputusan pemilik baru/kuorum/harga/SLA/pajak/FX/legalmethod/retention/model/vendor/global atomicity disahkan. Gate bergantung policy/source unavailable ditahan;draft/intake sah boleh gap.

## Pendalaman36–38 —17 November2026,semua tetap OPEN
[Workspace36](reviews/36-workspace.md),[Acceptance37](reviews/37-acceptance.md),[Orchestration38](reviews/38-orchestration.md) memperdalam source/failure/authority/phase,bukan app tests atau keputusan produksi.
| DEC | Pemilik fungsi / pilihan diperjelas | Rekomendasi U dan dampak |
|---|---|---|
|024|Produk/pihak eksekusi/pemilik hasil/akses:unit project/task/internal,primary versusowner,preparation/execution,done/submission/receiver/manifest minimum|Gate per-scope/source;task breakdown tidak menggandakan deliverable,manifest version pinning berbeda permission pinning. Dependent execution tanpa minimum/current rights tetap held.|
|025|Pemilik informasi/template/teknologi:metadata-child rights/inspection/edit-redaction/history,source structure reuse/sanitization/adoption/migration|Whitelist struktur berizin;drop/reset client data/account-party IDs/approval/grant/status/commitment asal,remap target explicit. Link/mention/shared parent bukanchild access;tidak mengklaim safety file ataudata licence dari copy structure.|
|026|Koordinator/source owners/Insights:plan-actual-commitment,receipt condition,progress unit/parent-child roll-up/weights,cancel/rework/exclusions/cohort,archive/restore|No denominator inflation dari parent+subtasks;weights unknown tidak dibuat,denominator0 undefined. Archive bukan close/accepted/paid/NSM,restore bukan revive terminal grants.|
|027|Penerima/submitter/primary/akses/produk:unit/cycle/manifest/criteria/hierarchy/applicability,reviewer versusrequired decision authority/quorum/conflict|Version manifest tetap tetapirights dinilai terkini;unavailable evidence bukan qualityfail/pass,reviewer finding bukan finaldecision. Tidak memilih mayoritas/unanimity/koordoverride tanpa policy.|
|028|Penerima/submitter/owner koreksi:waiver/conditional/partial/terminal reject/resubmit/reuse retest,batas clock/pause,withdraw-before-after decision,correction/suspension/standing|No silentacceptance/timerpass/revisionfree-unlimited. Request withdrawal/koreksi bukan effect;race uses source base/current revisions,source correction menaut original tanpa erasehistory/auto-refund.|
|029|Close owner/finance/usage/Trust/Insights:remaining scope/kewajiban/source funds/rights/eligibility/correction-as-of|Partialaccepted/cycleclosed/closedcancelled/archive berbedafullycompleteconfirmed. De-scope butuh source Agreement/affected approvals,bukan metric-only menghilangkan sisa agar sukses. BP16 unique collaboration,paid bukan gate universal.|
|030|Koordinator/source input/produk/akses:edge identities/versions/condition/required approvals,optional/alternative/iteration,applicable graph|Commit source validation menjaga invariant saat dua proposals gabungannya cyclic;hidden graph tetap diperiksa tanpa leak. Classification/policy gap bukan default optional/OR/AND/ready.|
|031|Pemilik terms/ops:clock/calendar/cutoff/start-pause/exceptions,forecast/actual/freshness,episode/dedup/reopen/recipients/snooze/dispute|Contractual SLA bukan platform quality target. Evidence kurang→unassessable,bukan compliant/breach pasti. Ack bukan resolved,snooze bukanpause,no penalty/legaljudgment otomatis.|
|032|Teknologi/owner domain tindakan/akses/ops/Insights:phase/allowlist/guards/pause-disable,source certainty/ordering/retry/callback/disposisi/retention|P1 simple/manual berbedaengine fase4/AI fase5. Enabledrule/queuedintent bukan permission abadi,simulation bukan production effects. Unknown source reconcile sebelumretry,business compensation olehowner domain,no globalatomicity claim.|

Individu/kuorum/parameter numeric,signature/legal basis/retention/harga/vendor/stack belumdipilih;seluruh44 DEC tetap OPEN. Fixture/10 area perfitur/review per-AC bukan proof implementasi atauapproval. Sesi39–45 tetap perlu. Tidak ada outreach/riset eksternal/wawancara/legal/security/performance/customer validation direka.

## Pendalaman39–40 —17 November2026,semua keputusan OPEN
[Trust39](reviews/39-trust.md) dan[Commercial40](reviews/40-commercial.md) memperdalam existing decisions;tidak mengesahkanpolicy/angka/otoritas baru.
- DEC033:source/jenis/metode/reviewer/standing/conflict/validity/recheck,confirmation actual involvement danindependensi per-scope. Unknown/private/expired bukan fraud ataucheckeddefault,paid check bukanrating.
- DEC034:author eligibility/fakta-opini/timing/release/review unit/dedup/insentif/negative kritik,report-control/standing/appeal/reviewer separation. Kritik nonsuccess tidak otomatis disembunyikan,subject bukan veto author/source owner. Report bukanverdict,appeal pending bila reviewer belum eligible,bukan self-approval.
- DEC035 terkait007/043:content-owner/author/subject rights,summary/file/client/graph/analytics/model/history/retention,Passport selected subset/as-of/cutoff/disclosure danscore method/source gates. No-history bukan0,private omissions tidak leak,item revoke menahan new usage tanpa recall copy luar dijanjikan.
- DEC036 terkait004/006:offer/customer-payer-beneficiary/mandate/terms/consent version,effective-applied,unit/pool/window/limits/exclusions/reset/reservation/overlimit/term-clock/change/end/restore. No default seat dari invite/member,unknown bukan0/unlimited,reserve bukanconfirmed daritimeout. Entitlement bukanresource ACL.
- DEC037:invoice/item/source/currency/period/precision/authority/correction/credit,source paymentconfidence/matching/allocation/reversal/dispute/refund beneficiary/basis/amount/approval/executionconfirmation/audit/retry. Credit bukan cash refund,unknown reconcile dulu,no double allocation/refund. Tidak memilih tax/FX/recognition/legalnumber/chargeback/gateway.
- DEC038:service scope/output/input obligations/owner/capacity/data rights/change/cancel/limits/fee trigger,conditionalfee uniqueevent attribution/correction/phase,cost recognition/allocation/effortkind/cohort/activation/paid-retention/CAC/payback. Service delivery bukanprojectsuccess/Trust rating,missing cost bukan0,forecast bukan observed proof.

Semua44 DEC tetap OPEN;orang/kuorum/policy angka/harga/SLA/retention/weights/legal basis/vendor/model/partner belum dipilih. No coding/outreach/riset eksternal/wawancara/pilot/legal/security/performance/customer validation diklaim.

## Pendalaman41–42 —17 November2026,seluruh44 keputusan OPEN
[Operations41](reviews/41-platform-operations.md) dan[Insights42](reviews/42-insights.md) memperjelas source/policy boundaries,tanpa memilih parameter produksi.
- DEC039:taxonomy/intake/standing/priority/eligibleowner/perangkapan/handoff/capacity/clock/meaningfulresponse/resolution/close/reopen/incident. Satu accountableowner denganrights terpisah,owner-gap/backlog visible;closure bukan consent/activation/domain outcome.
- DEC040 terkaitIdentity/Trust:report/control authority/urgent scope/reviewer separation/appeal/recovery/proof/data disclosure/retention. Urgent bukan bypass,reporterprivasi/subjectstanding/sourceownership terpisah,reviewerconflict pendingbukan selfapprove/takeoverdefault.
- DEC041:activity units/labor/elapsed/jointwork/overlap/dedup/allocation/rate/period/currency/kind/sourcecohort. Missing bukan0,efficiency review membaca mutu/reopen/backlog bukan closecount saja.
- DEC042:metric owner/definition/version/unit/formula/inclusion-exclusion/cohort/maturity/timezone/window/cutoff/source quality/freshness/NSM eligibility/correction-as-of. Contoh BP16 COL-A/COL-B danlainnya di review42 syntheticexpected,bukan observed result atauproductionperiod policy.
- DEC043:resource-purpose-audience/use/derive/share/publish/train,direct daninference disclosure/count/filter/path/smallcohort,graph node-edge/dedup/methodology/scoregates/history. Source read bukansemua reuse rights,aggregate tidakdefaultaman,no-history bukan0.
- DEC044:baseline/protocol/eligibility/assignment/exposure/rights/guard/stop/cost/quality/evaluation,AI phase5/model boundary/input-output/log/retrieval/training/retention/vendor handling/human domain approval. Draft/protocol/simulation bukan uplift,prompt eksternal bukan authority.
44 DEC OPEN,orang/kuorum/policy angka/legal basis/SLA/retention/pricing/vendor/model/partner belumdipilih. Next43–45 merekonsiliasi/source-walkthrough/audit,tidak menganggap draf tests/validation/pilot/security/compliance atauapp approved.

## Rekonsiliasi43,walkthrough44 danaudit45 —17 November2026
[Rekonsiliasi43](reviews/43-cross-module.md) mencatat12 source contracts/10 invariant/20 BP/6 opengapgroups. [Walkthrough44](reviews/44-walkthrough.md)16 expected synthetic traces/negative branches/policy blockers,bukan actual app/runtime/pilot. [Audit45](final-audit.md) menyatakan draf dokumentasi siap ditinjau sesuai plan,bukan approved/production-ready. [Owner-review](owner-review.md) mengelompokkan seluruh44 DEC danpertanyaan prioritas.

Tidak ada keputusan ditutup olehpenyelesaian45 paket. Semua DEC001–044 OPEN. Remaining design tensions antara lainactive-mandate lineage/last-admin closure,canonical pool source/comparability/empty-applicability,partialscope/requireddecision/time/correction/sourcecertainty,privacy/retention/disclosure/training,financeconfidence/refund/economics danactual value/quality/evaluation. Pemilik perlu memilihscope/otoritas/basis/waktu efektif danapproval eksplisit;diam bukanapproval.

Klarifikasi source existing:manifest/quality history retained bukan current contentpermission;duplicate/parent-childcase links bukan licence untukcaseID/reporter/other-tenant metadata;source correction memerlukanassessment/delta/as-of,tanpa rewrite knowledgehistoris/duplicateNSM. Ini memperjelas constraint BR/AC yangada,tanpa mengubahblueprint ataulegal/businesspolicy baru.

Prioritas berikut:segmen/pembeli/MVP/pilot criteria→authority/data/recovery minima→workflow/bukti/terms/results/clock→finance/services/quality/sourcecontracts→metric/method/model/evaluation. Detailper-ID/owner/rekomendasi/dampak pada register tetap berlaku. Owner approval dokumentasi terpisahizin coding/deploy/rilis;tidak ada harga/SLA/retention/tax/FX/weights/kuorum/model/vendor/partner/keabsahan hukum/customerproof direka.

## Arahan pemilik tentang urutan pembangunan — 22 November 2026 WIB

Pemilik menetapkan pembangunan aplikasi sebagai tahap terakhir, setelah blueprint siap dan jelas. Sebelum beralih ke implementasi, selesaikan peninjauan proses bisnis, fitur, hubungan antarmodul, ruang lingkup, kriteria penerimaan dan keputusan yang memengaruhi pembangunan. Catat hal yang masih terbuka beserta dampaknya agar pemilik dapat menilai kesiapan. Arahan ini mengatur urutan pekerjaan. Jawaban untuk DEC-001 sampai DEC-044 dicatat per keputusan ketika tersedia.

## Kombinasi pemberi dan penerima pekerjaan

Pemilik menegaskan pada 22 November 2026 bahwa individu dan perusahaan dapat berperan di kedua sisi pekerjaan. Pemberi dan penerima menggunakan Newong untuk melacak pekerjaan yang sama dari pembuatan sampai hasil diterima. Organisasi penerima dapat menugaskan pelaksana tanpa mendelegasikan kewenangan untuk menyepakati paket.

**DEC-003 tetap terbuka.** Pilih kombinasi yang masuk pilot. Sebelum memasukkan individu → individu ke metrik utama atau mengubah hasil perbandingan antarperiode, tetapkan definisi, kohor dan aturan pelaporannya. Rekomendasi untuk ditinjau: pertahankan fokus akuisisi pada organisasi koordinator yang membawa proyek nyata dan laporkan kombinasi peserta secara terpisah selama pilot. Periksa juga kebutuhan kewenangan individu sebagai pemberi pekerjaan dan cara penyedia menemukan peluang berizin, termasuk filter serta notifikasi jika masuk cakupan. [Empat kombinasi pada blueprint](../Business_Orchestration_Network.md#siapa-yang-bisa-memberi-dan-menerima-pekerjaan)

**Tindak lanjut rancangan.** Jalur individu sebagai pemberi kini dijabarkan untuk pembuatan draf, publikasi, pemilihan dan serah terima ke Join, lalu ditelusuri sampai penerimaan hasil dalam [varian DEL-02](../04-delivery/acceptance-scenarios.md#varian-del-02--individu-sebagai-pemberi-pekerjaan). DEC-003 tetap terbuka untuk cakupan pilot dan penghitungan individu → individu. Penemuan peluang dari sisi penyedia dicatat sebagai kebutuhan terpisah.

**Rekonsiliasi alur.** [Varian DEL-02](../04-delivery/acceptance-scenarios.md#varian-del-02--individu-sebagai-pemberi-pekerjaan) kini merujuk ketentuan handoff Join, koordinator individu pada Agreement dan otoritas penerimaan dalam konteks mandiri. DEC-003 masih menentukan kombinasi yang akan diuji pada pilot serta dampaknya terhadap metrik BP-16. Rancangan ini belum menetapkan kebijakan pilot atau kesiapan aplikasi.

## Cakupan penemuan peluang dan syarat mulai pembangunan

DEC-001/002/003 tetap OPEN. Tinjau [pilihan pilot](../04-delivery/mvp-proposal.md#pilihan-cakupan-pilot-untuk-pemilik) untuk menetapkan segmen, pembeli, alur wajib, kombinasi peserta dan bukti kelulusan. Rekomendasi awal adalah membuktikan kerja bersama dengan mitra dikenal. Tambahkan pencarian mandiri apabila hipotesis pilot mencakup penemuan peluang oleh penyedia. Tentukan apakah pemberitahuan berbasis preferensi diperlukan dan pilih kanal melalui DEC-009/013. Kunci aturan publikasi serta tenggat sesuai DEC-016/017. Jika pilot menerima individu → individu, putuskan klasifikasi metrik dengan DEC-042. Sebelum mulai membangun, catat persetujuan pemilik pada versi dan cakupan yang dipilih. Lihat [kesiapan sebelum pembangunan](../04-delivery/release-verification.md#kesiapan-sebelum-pembangunan).

## Dasar kerja pilot dengan mitra dikenal

Atas arahan untuk menyiapkan pilot dan simulasi, opsi A dipakai sebagai dasar pengerjaan dokumentasi. [Rancangan pilot pertama](../04-delivery/mvp-proposal.md#pilot-pertama-dengan-mitra-dikenal) memakai hipotesis proyek pengembangan atau integrasi perangkat lunak dengan organisasi koordinator sebagai calon pembeli. Identitas peserta, kasus dan data nyata, ambang lanjut serta persetujuan pembangunan memerlukan bukti atau penetapan tersendiri. DEC-001/002/003 tetap terbuka untuk hal tersebut. Lihat [hasil simulasi dokumen](../04-delivery/mvp-execution.md#hasil-simulasi-dokumen-dengan-mitra-dikenal) dan [status kesiapan](../04-delivery/release-verification.md#status-pilot-mitra-dikenal).

**Penajaman opsi A · 23 November 2026 WIB.** [Usulan aturan minimum](../04-delivery/mvp-proposal.md#usulan-aturan-minimum-untuk-opsi-a) menautkan keputusan akses, undangan, kesepakatan, penerimaan, penggunaan data dan bukti keberhasilan ke dampaknya pada satu paket. Konfirmasikan keputusan yang berlaku sebelum tahap bergantung. Opsi A tetap dasar simulasi. DEC-001/002/003 dan ketentuan domain terkait tetap terbuka.

## Penilaian dan rekonsiliasi opsi A — 24 November 2026 WIB

DEC-001/002/003 tetap OPEN. Untuk menilai satu kasus, rekomendasikan pencatatan baseline yang sebanding, sumber putusan hasil, alasan memakai kembali, bukti proyek berikutnya bila ada, bantuan per aktivitas dan tanggapan calon pembeli. DEC-041/042 menentukan satuan, batas periode, basis biaya dan cara mengungkap data belum tersedia. DEC-007/035/043 menentukan hak sumber dan pemirsa. Pemilik masih perlu menetapkan cakupan, peserta, dasar pembanding, ukuran dan ambang penilaian. [Bukti penilaian](../04-delivery/release-verification.md#bukti-pelaksanaan-dan-penilaian-opsi-a)

Untuk DEC-020/027/028, tentukan siapa yang boleh mengambil alih putusan ketika mandat awal dicabut, termasuk jika hasil simpan belum pasti. Rekomendasi rancangan adalah memeriksa hasil dari sumber sebelum memproses aksi berikutnya, lalu menilai otoritas pengganti atas aksi dan versi yang berlaku. DEC-029/042 menentukan kapan laporan boleh memakai hasil yang sudah dikonfirmasi. [Uji meja](../04-delivery/mvp-execution.md#uji-meja-ketika-konfirmasi-penerimaan-terputus)

## Rekonsiliasi putusan dan paket lintas bidang — 27 November 2026 WIB

- DEC-020/027/028 tetap terbuka. Tentukan pihak yang berhak menetapkan pengganti dan cakupan mandatnya. Rekomendasi rancangan adalah memastikan hasil tindakan sebelumnya pada sumber, mempertahankan putusan sah sesuai atribusinya, dan memeriksa otoritas serta hak akses pengganti sebelum keputusan baru yang masih diperlukan. [Skenario konfirmasi terputus](../04-delivery/mvp-execution.md#uji-meja-ketika-konfirmasi-penerimaan-terputus)
- Untuk DEC-003/022/027/029/042, putuskan jenis paket, dasar harga, pemicu dan termin yang wajib pada versi pertama, termasuk sumber dan otoritas konfirmasi dana proyek. Rekomendasi untuk opsi A adalah membuktikan satu paket dengan dasar kompensasi dan pemicu pembayaran yang dapat diperiksa serta status dana yang dirujuk ke sumber. Per unit, per tahap dan per periode diuji sesuai lingkup yang dipilih. Pelaksanaan pembayaran otomatis mengikuti fase blueprint. [Paket kerja lintas bidang](../04-delivery/acceptance-scenarios.md#paket-kerja-lintas-bidang)
- Untuk DEC-029/042, tetapkan jendela dan sumber kemudian cocokkan ID organisasi dan ID kolaborasi berikut yang berbeda. Laporan memisahkan pengamatan yang belum selesai, data yang belum bisa dipastikan, dan periode lengkap tanpa kolaborasi berikut. [Bukti penilaian pilot](../04-delivery/release-verification.md#bukti-pelaksanaan-dan-penilaian-opsi-a)

## Rumusan cakupan komersial awal — 27 November 2026 WIB

Untuk DEC-003/022/027/029, rekomendasi kerja adalah opsi A dengan satu paket harga tetap, satu pelunasan setelah penerimaan penuh dan konfirmasi manual berbasis bukti pembayaran eksternal. Ketentuan yang masih harus dipilih meliputi peserta dan pembeli pilot, otoritas penerimaan dan keuangan, sumber bukti serta izin dan koreksinya. DEC-007 berlaku pada pemirsa dan retensi bukti. DEC-037 dipakai untuk tagihan platform apabila masuk lingkup. DEC-042 tetap mengatur ukuran pilot dan penggunaan ulang. Model lain, harga aktual dan persetujuan pembangunan belum ditetapkan. [Usulan cakupan versi pertama](../04-delivery/mvp-proposal.md#usulan-cakupan-komersial-minimum-versi-pertama)

## Batas pencatatan dana proyek untuk opsi A — 28 November 2026 WIB

DEC-007/022/027/029 tetap terbuka. Pilih pihak yang memiliki catatan kewajiban dan kewenangan konfirmasi, sumber eksternal yang dapat dipakai, kepastian identitas transaksi, jumlah bukti minimum, retensi dan akibat koreksi penerimaan setelah kewajiban tercatat. Rekomendasi rancangan adalah memakai identitas termin yang stabil, mencocokkan sumber transaksi selain ID aksi pengguna, dan mencatat tindak lanjut berwenang ketika fakta penerimaan atau status dana dikoreksi. DEC-037 tetap berlaku pada invoice layanan platform. [Usulan pencatatan Agreement](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal)
