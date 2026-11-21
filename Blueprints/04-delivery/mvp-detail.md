# Detail penerapan MVP dan penelusuran uji

Draf 21 November 2026 WIB. Rancangan ini memperinci [usulan MVP](mvp-proposal.md) dengan data sintetis. Field dan label layar adalah usulan konseptual. Ketentuan domain mengikuti [model domain](../03-cross-cutting/domain-model.md), [akses](../03-cross-cutting/access-data.md) dan spesifikasi masing-masing modul.

## Satu contoh kerja lengkap

Organisasi A meminta satu paket integrasi lingkungan uji. Organisasi B menjadi mitra pelaksana. Kriteria wajib paket K1 terdiri dari bukti pertukaran data sintetis dan panduan serah terima. A menunjuk wakil untuk menyetujui lingkup dan pemberi putusan untuk memeriksa hasil. B menunjuk wakil untuk menyetujui lingkup dan pelaksana untuk menyerahkan hasil. Dalam contoh ini, identitas setiap fungsi terpisah. Kewenangan produksi, jumlah reviewer, dan standar bukti masih menunggu DEC-006, DEC-021 dan DEC-027.

| Tahap dan layar | Aksi dan data minimum | Pemeriksaan sebelum simpan | Hasil yang dapat diperiksa |
|---|---|---|---|
| Pemilih konteks dan detail kebutuhan | Wakil A membuat kebutuhan. Simpan ID pihak, tujuan, paket K1, kriteria dan versi. | Cocokkan akun, pihak aktif dan mandat membuat kebutuhan. Validasi ID kriteria unik pada versi paket, kriteria wajib lengkap menurut kebijakan yang berlaku. | Draf punya ID dan versi. Tampilkan kekurangan publikasi. Draf tidak memberikan akses proyek. |
| Panel kandidat dan undangan | Wakil A memilih B dan mengundang target yang jelas. Catat versi kebutuhan, target, sumber keputusan dan batas respons jika disahkan. | Kandidat dinilai pada versi yang sama. Syarat wajib gagal atau belum diketahui tidak diperlakukan sebagai terpenuhi. Cek hak atas bukti saat dibaca. | Undangan tercatat untuk target. Pisahkan status pengiriman pesan, respons calon dan persetujuan pemilik. |
| Detail Join dan perbandingan kesepakatan | Pihak A dan B meninjau K1, tanggung jawab, kriteria dan versi kesepakatan. | Persetujuan hanya berlaku untuk pihak, lingkup dan versi yang ditampilkan. Perubahan material memerlukan evaluasi persetujuan terdampak. Cek kesiapan grant sebelum mengizinkan kerja. | Partisipasi aktif hanya setelah prasyarat sumber terpenuhi. Tampilkan kesiapan akses proyek secara terpisah. |
| Workspace dan formulir serah terima | Pelaksana B menyelesaikan tugas lalu mengirim hasil V1. Simpan ID paket, versi hasil, daftar bukti, versi kriteria dan target penerima. | Cek akses aksi dan file. Versi bukti harus cocok dengan manifest dan paket. Jika bukti wajib hilang, beri daftar kekurangan dan tahan penyerahan formal. | Tugas dapat selesai sebelum hasil terkirim. Bukti penerimaan kiriman merujuk ke V1 dan belum memutus mutu. |
| Panel pemeriksaan dan revisi | Pemberi putusan A meninjau V1 dan meminta revisi atas panduan yang kurang. B mengirim V2 dengan perubahan dan rujukan V1. | Reviewer harus sah pada paket dan versi. Setiap temuan menunjuk kriteria, catatan dan bukti yang boleh dilihat. V2 memulai pemeriksaan pada siklus tertaut. | V1 dan putusan revisinya tetap terlacak. V2 menunggu putusan atas kriterianya sendiri. |
| Panel putusan dan penutupan | Pemberi putusan A menerima K1 pada V2 setelah bukti lengkap. Pemilik meninjau sisa kewajiban dan izin penggunaan ulang. | Periksa kembali kewenangan, versi, kecukupan bukti dan keputusan yang diwajibkan. Periksa izin pada saat menyiapkan dan menyerahkan ringkasan. | Catat K1 diterima pada V2. Pembayaran, kepemilikan hasil, publikasi dan penutupan masing-masing tetap mengikuti sumber berkewenangan. |

## Data dan jejak tindakan

| Referensi | Hubungan yang harus dipertahankan | Validasi penyerahan ke modul berikutnya |
|---|---|---|
| Konteks tindakan | Akun, pihak aktif, dasar kewenangan, resource dan aksi | Identitas pihak berasal dari konteks yang sah. Tetap cek hak efektif saat aksi, termasuk setelah peran berubah. |
| Kebutuhan dan undangan | ID kebutuhan, versi paket, ID kriteria, ID target dan versi yang dirujuk | Target yang berbeda tidak memakai respons orang lain. Perubahan kriteria tidak mengubah bukti keputusan versi lama. |
| Kesepakatan dan akses | ID kesepakatan, versi, pihak, lingkup, keputusan pihak, ID partisipasi dan dasar akses | Versi efektif bisa dilacak. Keanggotaan dan persetujuan bisnis tidak menggantikan hak resource. |
| Hasil dan putusan | ID unit hasil, versi, ID kiriman, manifest, siklus, versi kriteria dan ID putusan | Preview dan submit harus merujuk versi yang sama. Putusan mengikat versi yang diperiksa dan ruang lingkup yang dicatat. |
| Audit dan pemberitahuan | ID aksi logis, waktu, aktor, dasar, versi dan hasil sumber; status pengiriman terpisah | Retry mempertahankan ID aksi yang sama untuk maksud yang sama. Perubahan payload pada ID yang sama diperlakukan sebagai konflik. Pesan hanya memuat ringkasan yang boleh diketahui penerima. |

Tampilan perlu membedakan data kosong, sumber belum tersedia, akses ditolak, konflik versi dan hasil simpan belum pasti. Untuk konflik, tampilkan versi yang berlaku dan minta review ulang. Untuk hasil belum pasti, tampilkan status yang dapat dipastikan dan rujukan tindak lanjut. Untuk penolakan, tampilkan alasan yang boleh dilihat tanpa mengungkap objek privat. [Kontrak integrasi](../03-cross-cutting/integrations-events.md)

## Skenario pemeriksaan detail

| ID fixture | Given | When | Then | Sumber |
|---|---|---|---|---|
| MVP-R01 | Satu pengguna anggota A dan B, akses proyek hanya untuk konteks A | Ia membuka proyek A dari konteks B | Akses ditolak. Data proyek dari konteks A tidak terlihat pada konteks B. | AC-IDENTITY-031, DEL-03 |
| MVP-R02 | Gate aktivasi sah lengkap untuk K1 | Wakil yang berwenang mengaktifkan partisipasi K1 | Partisipasi K1 aktif dengan basis dan waktu tercatat. Lingkup lain tetap dinilai sendiri. | AC-JOIN-019, DEL-01 |
| MVP-R03 | Pelaksana sah menyerahkan V1 dengan manifest lengkap | Intake mencatat kiriman | Kiriman muncul dengan referensi siklus dan tanda terima. Status mutu menunggu putusan. | AC-ACCEPTANCE-001, DEL-06 |
| MVP-R04 | Putusan V1 meminta perbaikan dan V2 diserahkan dengan perubahan | Intake mencatat V2 | Siklus dan temuan V1 tetap tertaut. V2 menunggu pemeriksaan atas data V2. | AC-ACCEPTANCE-025, DEL-06 |
| MVP-R05 | Semua kriteria wajib dan keputusan relevan untuk K1/V2 terpenuhi | Pemberi putusan terakhir menyatakan menerima | K1/V2 diterima dengan dasar dan aktor tercatat. Status uang dan kepemilikan tetap mengikuti sumber masing-masing. | AC-ACCEPTANCE-019, DEL-06 |
| MVP-R06 | Waktu respons telah disepakati dan putusan belum ada | Batas waktu mencapai titik yang ditentukan | UI mengikuti status waktu kebijakan. Timer tidak menciptakan penerimaan. | AC-ACCEPTANCE-031, DEL-06 |
| MVP-R07 | Hak penerima ringkasan dicabut setelah ekspor dipersiapkan | Berkas akan diserahkan | Periksa ulang hak dan tahan materi yang tidak lagi boleh diserahkan. | DEL-12 |
| MVP-R08 | Respons penyimpanan putusan hilang sesudah permintaan | Operator hendak mengulang aksi | Periksa hasil sumber dengan ID aksi yang sama. Jika hasil belum pasti, tahan pengulangan dan tampilkan kebutuhan rekonsiliasi. | DEL-16 |

Catat setiap eksekusi kelak dengan ID fixture, versi data dan kebijakan, aktor, langkah yang dijalankan, bukti hasil aktual dan selisih dari ekspektasi. Delapan fixture ini memperinci pemeriksaan meja dan belum dijalankan pada aplikasi. Status seluruh keputusan tetap terbuka. Prioritas tinjauan mencakup DEC-024/025 untuk kesiapan dan dokumen, DEC-027/028 untuk penerimaan, serta DEC-029 untuk kewajiban, penutupan dan penggunaan ulang. [Keputusan](../00-governance/decisions.md)
