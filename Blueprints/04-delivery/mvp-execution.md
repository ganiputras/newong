# Pelaksanaan MVP dari keputusan sampai evaluasi pilot

Draf 21 November 2026 WIB. Paket ini mengubah [usulan MVP](mvp-proposal.md) menjadi urutan kerja yang dapat diberikan ke tim produk, implementasi, dan pengujian. Contoh memakai data sintetis. Setiap baris perlu dinilai pada irisan fase 2 BP-17 yang disetujui. [Matriks verifikasi rilis](release-verification.md)

## Siapkan satu paket kerja yang dapat ditelusuri

Gunakan organisasi A sebagai koordinator dan B sebagai penyedia yang sudah dikenal. A menyiapkan satu paket integrasi lingkungan uji. B menugaskan pelaksana untuk mengerjakan paket. Lingkup K1 memiliki dua kriteria contoh, yaitu bukti pertukaran data sintetis dan panduan serah terima. Catat empat identitas terpisah untuk wakil A, wakil B, pelaksana B dan pemberi keputusan hasil A. Nama peran dalam contoh hanya menentukan tanggung jawab fixture. Setiap tindakan memerlukan otoritas dan hak efektif pada pihak serta resource yang sesuai.

Isi referensi berikut sebelum memulai pengujian. ID pada kolom contoh memudahkan penelusuran antarlangkah.

| Data | Contoh | Dasar dan pemeriksaan |
|---|---|---|
| Kesempatan dan kriteria | OP-01 revisi pertama, paket K1, set kriteria CR-01 | Jenis kriteria dan bukti per versi disetujui. Catat ambang applicability secara eksplisit. |
| Undangan dan partisipasi | INV-01 untuk B, JOIN-01 untuk K1 | Undangan merujuk target dan cakupan tertentu. Respons, keputusan dan akses mempunyai bukti masing-masing. |
| Kesepakatan | AGR-01 V1, efektif untuk K1 pada waktu fixture | Simpan keputusan pihak, waktu efektif, kriteria dan ketentuan hak hasil. Identifikasi pihak terdampak jika versi berubah. |
| Proyek dan hasil | WS-01, TASK-01, unit hasil OUT-01 V1 dan V2 | WS-01 memakai lingkup efektif. Simpan manifest kiriman dan kriteria yang diperiksa per versi. |
| Putusan | DECISION-01 meminta perbaikan V1, DECISION-02 menerima V2 | Catat pihak, kewenangan, versi dan unit hasil yang diputuskan. Ikutkan alasan, kriteria, bukti, dan status penutupan masing-masing. |
| Bukti pengalaman dan status dana | EVIDENCE-01 berizin, bukti opsional pembayaran tagihan platform di Commercial | Kaitkan pengalaman ke putusan hasil dan izin. Simpan status tagihan platform dan status kompensasi proyek pada catatan terpisah. Catat cakupan laporan dan definisi keberhasilan. |

## Urutan pengerjaan dengan hasil dan jalur gagal

| Langkah | Modul dan hasil yang harus tersedia | Pemeriksaan sebelum lanjut | Bukti yang disimpan |
|---|---|---|---|
| 1. Identitas dan profil | FEAT-IDENTITY-005/006 menetapkan konteks dan mandat. FEAT-CAPABILITY-001/007 menyiapkan kemampuan B dan visibilitasnya. | Coba dari konteks A dan konteks lain tanpa grant. Buka profil melalui tujuan yang disetujui. | Aktor, konteks, mandat, sumber izin dan hasil akses. AC-IDENTITY-031, DEL-03. |
| 2. Kebutuhan dan jalur masuk | FEAT-OPPORTUNITY-001/002 menyimpan kebutuhan dan kriteria paket. Untuk mitra dikenal, lanjutkan dengan undangan langsung melalui Join. Untuk jalur seleksi yang dipilih, gunakan FEAT-OPPORTUNITY-006 untuk menilai bukti kandidat. | Pada jalur seleksi, kriteria wajib yang belum diketahui menahan kesimpulan layak. Pada kedua jalur, kriteria penerimaan hasil dan syarat partisipasi yang berlaku tetap diperiksa sebelum pelaksanaan. | Paket, versi kriteria, dan asal jalur. Simpan evaluasi serta alasannya jika jalur seleksi digunakan. AC-OPPORTUNITY-027, AC-JOIN-001, DEL-02/04. |
| 3. Persetujuan dan aktivasi | FEAT-JOIN-001/003/004 dan FEAT-AGREEMENT-002/004 menghasilkan partisipasi K1 dan kesepakatan efektif dengan cakupan akses. | Waktu dan keputusan pihak harus cocok dengan versi. Jika Agreement efektif tetapi grant belum siap, pertahankan status sumber dan tahan akses yang bergantung. | Referensi undangan, keputusan, versi AGR-01, waktu efektif, partisipasi dan grant. AC-AGREEMENT-021, AC-JOIN-019, DEL-04. |
| 4. Kerja dan kesiapan | FEAT-WORKSPACE-002/003/004 mencatat tugas dan kiriman. FEAT-ORCHESTRATION-003 menilai kesiapan dari input yang disyaratkan. | Terima receipt hanya pada versi dan izin yang sesuai. Uji upaya menimpa lingkup melalui formulir tugas. | Status tugas, versi receipt, referensi input dan manifest. AC-ORCHESTRATION-013, AC-WORKSPACE-011, AC-WORKSPACE-019, DEL-07. |
| 5. Pemeriksaan dan revisi | FEAT-ACCEPTANCE-001/004/005 mencatat V1, keputusan perbaikan, lalu penilaian dan penerimaan V2. | Uji V2 sebelum keputusan, pencabutan mandat sebelum simpan, dan ketidaksesuaian manifest. Pertahankan jejak V1. | Siklus, versi hasil, kriteria, putusan, bukti persetujuan dan jejak perubahan. AC-ACCEPTANCE-001, AC-ACCEPTANCE-019, AC-ACCEPTANCE-025, DEL-05/06. |
| 6. Ringkasan berizin dan pelaporan | FEAT-TRUST-003/008/009 dan FEAT-INSIGHTS-002/003 menaut pengalaman serta hasil kolaborasi ke sumber. Untuk FEAT-TRUST-009, gunakan irisan ringkasan bukti dasar. | Uji pencabutan izin sebelum penyerahan ringkasan. Periksa kelayakan satu kolaborasi berdasarkan cakupan dan putusan, termasuk saat ada beberapa milestone. | Dasar hak saat serah, versi sumber, cutoff dan alasan kelayakan BP-16. AC-TRUST-049/051, AC-INSIGHTS-009/011, DEL-08/12/13. |
| 7. Pendampingan dan pencatatan komersial | FEAT-PLATFORM-OPERATIONS-001/002 menangani kasus. FEAT-COMMERCIAL-003/005 menyediakan pencatatan bila lingkup mengaktifkannya. | Uji bug bersamaan dengan sengketa hasil dan tagihan. Uji hasil simpan yang belum diketahui sebelum mengulang tindakan. | Pemilik tiap jalur, sumber keputusan, ID aksi dan bukti pemulihan. AC-PLATFORM-OPERATIONS-010, AC-COMMERCIAL-027, DEL-10/11/16. |

ID fitur yang disingkat setelah garis miring mengikuti prefiks modul pada ID sebelumnya. Referensi AC adalah titik awal. Pilih semua AC yang berlaku di [indeks spesifikasi](../blueprint-terpadu.md) berdasarkan fitur, lingkup, dan fase yang akan dirilis.

## Simulasi meja dan pemeriksaan silang

Jalankan urutan contoh secara berurutan dengan mencatat hasil yang diharapkan. Jika variasi seleksi dipakai, langkah 2 menahan kesimpulan layak selama bukti CR-01 belum lengkap. Setelah bukti sah masuk, A dapat menilai kembali pada versi yang sama. Pada opsi A, simpan asal undangan langsung dan lanjutkan pemeriksaan Join tanpa membuat keputusan seleksi. Pada langkah 3, AGR-01 dapat disetujui berdasarkan pihak proposal. Aktivasi Join mengikuti gate. Persiapan workspace menunggu syarat yang dibutuhkan untuk aksi pertama. Dengan urutan ini, penyusunan Agreement dapat dimulai sebelum partisipasi aktif.

Pada langkah 5, V1 masih dapat diperiksa menurut manifest V1 setelah V2 dibuat. Putusan perbaikan V1 tidak menaikkan status V2. Setelah putusan V2 sah, hanya K1 pada versi itu tercatat diterima. Jika ada kewajiban terbuka, layar penutupan menyebut jenis kewajiban, pihak dan sumber statusnya. Referensi pembayaran tagihan platform hanya berlaku untuk tagihan tersebut. Gunakan contoh Commercial hanya jika pencatatan dana termasuk irisan yang disetujui.

Pada langkah 6, satu kolaborasi yang memenuhi BP-16 dihitung sekali. Jika hak ekspor dicabut, tahan ekspor sambil mempertahankan jejak internal sesuai hak. Jika hasil simpan putusan hilang, periksa sumber berdasarkan ID aksi sebelum membuat percobaan ulang. [Detail penerapan MVP](mvp-detail.md) · [Detail penagihan dan operasi](commercial-operations-metrics.md)

| Kejadian untuk uji ulang | Langkah yang terdampak | Yang harus diperiksa |
|---|---|---|
| Mandat A dicabut saat panel putusan masih terbuka | 5, 6 | Tolak simpan dengan aman dan nilai ulang hak di tindakan berikutnya. Kerjakan pengalihan penanggung jawab sesuai kebijakan. |
| AGR-01 V2 mengubah K1 saat V1 diperiksa | 3, 4, 5 | Jalur penyelesaian bergantung pada keputusan dampak dan versi efektif. Catatan lama tetap bertaut ke versi dan dasar awal. |
| Hasil simpan putusan belum diketahui | 5, 6, 7 | Tampilkan status belum pasti. Tunda proyeksi yang bergantung sampai sumber dikonfirmasi. Retry pada maksud dan ID yang sama mengikuti hasil rekonsiliasi. |
| Pembayaran parsial atau sengketa tagihan | 5, 7 | Pertahankan penerimaan hasil dan catat posisi dana berdasar sumber. Pemilik finance menangani jalur tagihan yang dirujuk. |

## Latihan rekonsiliasi untuk peninjau pilot

Variasi sintetis berikut menguji satu kolaborasi A–B dengan dua paket wajib, K1 dan K2. Gunakan satu periode pengukuran dan satu ID kolaborasi. Kedua paket tercantum pada baseline efektif. Posisi awal mencatat K1 telah dikerjakan dan dikirim untuk diperiksa, sedangkan K2 masih berjalan. Untuk latihan penagihan opsional, gunakan tagihan layanan platform sebesar 100 unit uji. Nilai ini hanya masukan perhitungan. Bukti pembayaran kompensasi proyek belum tersedia. Peserta dapat memeriksa setiap baris dengan menutup kolom hasil, memprediksi keluaran, lalu mencocokkan sumbernya.

| Urutan kejadian | Hasil yang diharapkan di sumber | Kontribusi kolaborasi ke BP-16 pada snapshot |
|---|---|---|
| 1. Pelaksana menandai tugas terakhir K1 selesai | Workspace mencatat klaim selesai. Acceptance masih memeriksa kiriman K1. | 0. Sumber belum menunjukkan ruang lingkup selesai dan hasil terkonfirmasi. |
| 2. Pemberi persetujuan berwenang menerima versi hasil K1 | Putusan menyebut K1, versi dan mandat. K2 masih berjalan. | 0. K1 dapat muncul sebagai pencapaian tahapan. |
| 3. Pembayaran tagihan layanan platform sebesar 60 unit dikonfirmasi dan dialokasikan. Referensi pembayaran yang sama diimpor ulang | Commercial mencatat satu alokasi dan sisa tagihan platform 40 unit. Status dana proyek tetap belum diketahui. | 0. Impor ulang tidak mengubah putusan hasil maupun cakupan pekerjaan. |
| 4. K2 selesai, hasil K2 diterima, dan sumber mengonfirmasi seluruh ruang lingkup efektif telah selesai | Tautkan putusan efektif K1 dan K2, otoritas tiap putusan, pihak kolaborasi dan revisi baseline. | 1. Ada satu kolaborasi lintas pihak yang memenuhi BP-16. Saldo tagihan platform tetap 40 unit. |
| 5. Ringkasan dibangun ulang dari revisi sumber yang sama | Proyeksi memakai kunci kolaborasi dan revisi sumber yang sama. Kedua putusan hasil tetap bisa ditelusuri. | 1. Dua paket, dua putusan dan pemrosesan ulang tetap mewakili satu kolaborasi. |
| 6. Pada snapshot berikutnya koreksi berwenang membuka kembali pemeriksaan hasil wajib K2 | Tautkan alasan koreksi, revisi baru dan putusan awal. Pada snapshot baru, syarat hasil terkonfirmasi untuk seluruh cakupan belum terpenuhi. | 0 pada snapshot baru. Simpan snapshot sebelumnya beserta waktunya. Perlakuan atas laporan periode yang sudah diterbitkan mengikuti kebijakan koreksi yang disetujui. |

**Bukti untuk menelusuri selisih.** Jika langkah 2 menghasilkan angka 1, periksa apakah agregasi memakai ID paket sebagai ID kolaborasi atau melewatkan pemeriksaan cakupan. Jika langkah 3 mengubah status dana proyek, telusuri jenis tagihan dan referensi alokasi. Jika langkah 6 menghilangkan angka pada snapshot lama, cocokkan versi sumber dan waktu pengambilan kedua snapshot. Catat selisih, nilai aktual dan referensi sumber saat pengujian aplikasi tersedia.

Dasar pemeriksaan adalah definisi North Star Metric di [BP-16](../Business_Orchestration_Network.md), AC-INSIGHTS-009 sampai AC-INSIGHTS-012 di [Insights](../02-features/12-insights.md), AC-ACCEPTANCE-019 di [Acceptance](../02-features/07-acceptance.md), serta AC-COMMERCIAL-027 dan AC-COMMERCIAL-047 di [Commercial](../02-features/10-commercial.md). [Contoh alokasi dan koreksi tagihan](commercial-operations-metrics.md) menjabarkan perhitungan saldo.

## Hasil simulasi dokumen dengan mitra dikenal

Penelusuran ini memakai paket fiktif integrasi perangkat lunak di lingkungan uji, dengan panduan serah terima sebagai bagian hasil. Organisasi koordinator dan perusahaan penyedia sudah saling mengenal. Skenario menguji konsistensi aturan dan urutan tindakan pada dokumen. Status tiap baris merujuk pada penelusuran rancangan.

| Langkah yang ditelusuri | Bukti atau tindakan berikutnya | Hasil simulasi dokumen |
|---|---|---|
| Wakil organisasi koordinator menyusun kebutuhan dan mengundang perusahaan penyedia. | Kebutuhan menyimpan hasil, lingkup dan rujukan pihak. Join menyimpan target, asal undangan langsung dan dasar kewenangan. | Alur dapat diikuti tanpa seleksi fiktif. Undangan yang diteruskan ke anggota tanpa mandat tetap tidak memberi hak menerima atas nama perusahaan. |
| Wakil kedua pihak menyetujui paket dan peran. | Agreement mencatat versi ruang lingkup dan kriteria. Join mencatat penerimaan peran, partisipasi serta kesiapan akses. | Ketentuan dapat efektif ketika akses berkas masih tertunda. Pelaksana belum boleh membuka berkas sampai izin untuk tindakan itu berlaku. |
| Pelaksana menjalankan tugas setelah masukan tersedia. | Koordinator menunjuk pemilik masukan untuk data uji. Workspace dan Orchestration mencatat dependensi dan kesiapan saat input yang sah diterima. | Saat data belum tersedia, pengujian tertahan. Alur kembali berjalan setelah bukti masukan sesuai versi dan izin tersedia. |
| Pelaksana menyerahkan kiriman pertama yang panduannya belum lengkap. | Kiriman versi pertama masuk pemeriksaan. Pemberi putusan yang ditetapkan meminta perbaikan pada kriteria panduan. | Status tugas selesai tetap berbeda dari hasil diterima. Permintaan perbaikan merujuk versi dan kriteria yang tepat. |
| Wakil yang sudah kehilangan mandat mencoba menerima hasil dari tab lama. | Acceptance memeriksa ulang pihak, unit, cakupan, versi dan dasar otoritas ketika menyimpan putusan. | Putusan ditahan. Setelah pemeriksa yang sah menerima versi perbaikan, histori versi pertama tetap dapat ditelusuri sesuai izin. |
| Seluruh lingkup efektif dikonfirmasi selesai. | Catat penerimaan versi akhir, dasar otoritas, serta izin penggunaan ulang ringkasan. Periksa satu kolaborasi untuk satu lingkup dan simpan status pembayaran tersendiri. | Rancangan menghasilkan satu kolaborasi yang layak dihitung dalam fixture B2B setelah seluruh hasil dikonfirmasi. Penarikan izin ringkasan menahan pembagian berikutnya sesuai hak efektif. |

**Hasil penelusuran.** Urutan dan hasil yang diharapkan dapat ditelusuri dari undangan sampai penerimaan versi akhir. Dependensi yang membutuhkan kebijakan efektif tetap terbuka, terutama mandat nyata, hak data, kriteria hasil serta dasar penilaian pilot. Bukti yang belum tersedia adalah persetujuan cakupan, peserta dan data nyata, pengamatan penggunaan, minat bayar serta hasil uji aplikasi. [Skenario lintas modul](acceptance-scenarios.md) · [Pemeriksaan kesiapan](release-verification.md#status-pilot-mitra-dikenal)

## Dari persetujuan MVP sampai keputusan pilot

- Tetapkan DEC-001/002/003 dengan pemilik berdasarkan masalah nyata, pembeli awal, cakupan, pengecualian dan definisi kelulusan. Untuk setiap aksi yang akan diuji, pilih dasar mandat, hak data, kriteria hasil, aturan waktu dan penanggung jawab yang berlaku. [Lembar keputusan](../00-governance/decision-workbook.md)
- Implementasikan langkah secara bertahap dari sumber identitas hingga laporan. Catat versi build, fixture dan daftar AC/DEL/Q yang dipilih. Tambahkan koordinasi operasi dan komersial sesuai irisan yang menggunakannya. [Backlog](implementation-backlog.md)
- Jalankan kasus utama dan gagal. Untuk setiap langkah isi ID uji, expected, actual, sumber status, bukti yang aman, hasil dan jalur tindak lanjut. Jika dasar kebijakan hilang, tandai terblokir dan catat kondisi uji ulang. [Verifikasi rilis](release-verification.md)
- Penilaian pilot memerlukan persetujuan peserta, izin data, hasil uji dan keputusan untuk melanjutkan. Kumpulkan bukti penyelesaian pekerjaan, penggunaan ulang yang sah, hambatan serta biaya pelayanan yang relevan dengan cakupan. Catat hasil, masalah, pemilik dan keputusan rilis dengan versi.

Status saat ini adalah simulasi berdasarkan dokumen. Pelaksanaan pengujian aplikasi, bukti pelanggan dan persetujuan pemilik masih tertunda.

## Penelusuran bukti opsi A

Contoh ini menggunakan organisasi A sebagai pemberi dan B sebagai penyedia. A1 adalah wakil A yang mengundang dan menyetujui paket, A2 adalah pemberi putusan hasil, B1 adalah wakil penyedia, dan B2 adalah pelaksana. Semua identitas, versi, dan keputusan di bawah bersifat sintetis. Untuk pemeriksaan ulang, gunakan kondisi awal yang sama pada setiap varian dan catat keadaan sumber sebelum dan sesudah tindakan.

| Urutan dan kondisi awal | Tindakan yang ditelusuri | Bukti dan kondisi akhir yang diharapkan |
|---|---|---|
| 1. A1 memiliki mandat. B adalah target undangan untuk paket K1. | A1 mengundang B. Ulangi dengan tautan diteruskan ke pihak C. | Asal undangan langsung dan target B tercatat pada INV-01. C ditolak tanpa akses ke detail B. Tidak tercipta keputusan seleksi. AC-JOIN-001/002. |
| 2. A1 dan B1 memiliki kewenangan. AGR-01 V1 menetapkan paket, dua kriteria hasil, dan A2 sebagai pemberi putusan. | Kedua wakil menyetujui versi yang sama. B1 menerima peran. Partisipasi B aktif, sementara izin berkas B2 masih diproses. | Catat persetujuan, penerimaan peran dan izin sebagai rekaman terpisah. B2 ditolak saat membuka berkas sampai izin yang tepat berlaku. AC-AGREEMENT-021, AC-JOIN-013/019/021, AC-WORKSPACE-002. |
| 3. B2 memiliki izin. Pengujian memerlukan masukan versi 1 dari A. | Catat pemilik masukan dan tahan pengujian. Ulangi penilaian setelah penerima berwenang merekam bukti serah terima versi 1 yang berizin. | Perubahan kesiapan merujuk versi, izin dan bukti masukan. Status penerimaan mutu belum berubah. AC-ORCHESTRATION-013. |
| 4. B2 menyelesaikan tugas, tetapi panduan pada kiriman V1 belum lengkap. | B2 menandai tugas selesai dan menyerahkan V1. A2 memberi putusan revisi pada kriteria panduan. B2 mengirim V2. | Tugas selesai tersimpan terpisah. Jejak V2 merujuk manifest, temuan dan putusan pada V1. V2 masih menunggu pemeriksaan. AC-WORKSPACE-013/019, AC-ACCEPTANCE-025. |
| 5. V2 memenuhi kriteria. Untuk varian gagal, hak A2 dicabut setelah layar dibuka dan sebelum putusan disimpan. | Dalam jalur normal, A2 menerima V2. Pada varian gagal, A2 mencoba menyimpan dengan hak lama, lalu pihak pengganti dengan dasar otoritas yang sah menilai V2 dari kondisi yang berlaku. | Putusan hanya tersimpan dari pihak berwenang atas V2. Percobaan tanpa hak tidak mengubah status atau menambah putusan. Riwayat V1 tetap dapat ditelusuri sesuai izin. AC-ACCEPTANCE-019/039/040/061. Penggantian atau pengalihan mengikuti DEC-020, penetapan pemberi putusan mengikuti DEC-027, dan tindakan koreksi jika diperlukan mengikuti DEC-028. |
| 6. K1 adalah seluruh lingkup efektif dan V2 sudah diterima. Tidak ada bukti dana proyek di dalam kasus ini. | Tinjau ringkasan keberhasilan dan ulangi pembacaan dari sumber yang sama. | Satu kolaborasi memenuhi definisi BP-16 untuk kasus organisasi A dan B. Status pembayaran tidak berubah dan tetap belum diketahui bila celah bukti itu ditampilkan. AC-INSIGHTS-009/011. |

**Hasil pemeriksaan dokumen.** Setiap langkah memiliki kondisi awal, tindakan, bukti, dan sumber AC. Ketika diimplementasikan, catat versi konfigurasi, ID sumber, putusan akses, status aktual, dan selisih terhadap ekspektasi. Jika persyaratan sumber belum tersedia, catat langkah tertahan dan pemilik tindak lanjut. Pilihan pilot, data dan peserta aktual serta hasil uji aplikasi tetap menunggu tahapnya. [Verifikasi rilis](release-verification.md#status-pilot-mitra-dikenal)

## Uji meja ketika konfirmasi penerimaan terputus

Gunakan K1 dan V2 dari opsi A. Anggap seluruh putusan wajib terpenuhi bila putusan terakhir sah tersimpan. Ulangi dari snapshot awal secara terpisah untuk setiap variasi. Bukti tiap baris adalah hasil penelusuran rancangan dengan data sintetis.

| Kondisi awal | Tindakan | Hasil yang diharapkan di sumber dan layar |
|---|---|---|
| Putusan V2 sah sudah tersimpan, tetapi respons ke A2 terputus. | Buka kembali status dari ID tindakan semula. Proyeksi Insights masih menunggu pembaruan. | Acceptance memulihkan satu putusan yang sama. Layar menyatakan keberhasilan setelah bukti simpan dapat dipastikan. Insights menyatakan keterlambatan sumber, lalu mencatat maksimal satu kolaborasi setelah seluruh syarat BP-16 terbukti. AC-ACCEPTANCE-057 dan AC-INSIGHTS-009/011/042. |
| Putusan terakhir V2 dan audit wajib tersimpan sah saat A2 masih berwenang. Respons hilang, lalu mandat A2 dicabut sebelum percobaan berikutnya. | A2 membuka kembali tab lama. Pihak yang berwenang menelusuri ID tindakan semula pada sumber dan memeriksa revisi unit. Pengganti yang ditetapkan meninjau V2 dari konteksnya sendiri. | Putusan tetap tercatat dengan atribusi A2 dan waktu sebelum pencabutan. Hak baca A2 diperiksa saat permintaan baru. Jika hak baca tidak berlaku, tolak akses beserta detail putusan. Tolak mutasi A2. Pengganti melihat hasil sesuai izinnya dan tidak membuat putusan ulang untuk keputusan wajib yang sudah terpenuhi. Insights memakai sumber terkonfirmasi dan menghitung kolaborasi sekali bila memenuhi BP-16. AC-ACCEPTANCE-039/057/061/062 dan AC-INSIGHTS-009/011/042. |
| Pemeriksaan sumber masih belum dapat memastikan hasil simpan putusan. | A2 membuka kembali panel dan meminta kepastian. Pengelola dukungan mencatat insiden bila masuk cakupan. | Putusan tetap berstatus simpan belum terkonfirmasi di layar. Insights menahan hitungan baru yang bergantung. Dukungan dapat mencatat kasus tanpa menyatakan hasil diterima. AC-ACCEPTANCE-057, AC-INSIGHTS-042, dan AC-PLATFORM-OPERATIONS-016/056. |
| Sumber mengonfirmasi aksi belum tersimpan dan mandat A2 sudah dicabut. | A2 mencoba melanjutkan dari tab lama. Setelah ada penetapan pengganti yang sah, pengganti membuka V2 dengan haknya sendiri. | Upaya A2 ditolak. Jika pengganti belum sah, V2 tetap menunggu putusan dan kebutuhan pengalihan dicatat. Sebelum dapat memutus, pengganti harus memiliki penetapan untuk unit dan tindakan itu, mandat efektif dalam konteks pihak yang tepat serta akses atas bukti yang dibutuhkan. Sistem memeriksa kembali hak dan basis versi saat menyimpan. Catat tindakan pengganti dengan identitas dan otoritasnya sendiri. AC-ACCEPTANCE-019/039/040/061. |
| Putusan V2 sah tetap berlaku, tetapi izin atas satu bukti dicabut sebelum ringkasan diserahkan. | Penerima membuka tautan ringkasan yang sudah disiapkan. | Baca ulang hak berdasarkan tujuan dan pemirsa. Tahan item yang tidak lagi berizin. Putusan V2 tetap bersumber di Acceptance. Penyerahan ulang tidak menulis ulang putusan atau menggandakan hitungan kolaborasi. AC-TRUST-051, AC-ACCEPTANCE-065, dan AC-INSIGHTS-011/045. |

Rekam ID tindakan, revisi sumber, status putusan yang dapat dibuktikan, hak saat tindakan, status proyeksi, dan hasil penyerahan sebagai kolom terpisah. Gunakan dasar keputusan DEC-007/020/027/028/029/042. Hasil simpan yang belum pasti menahan putusan ulang sampai sumber memberi kepastian. Tautkan pengalihan ke keputusan dan revisi sumber tanpa mengubah atribusi historis. [DEL-16](acceptance-scenarios.md#del-16--source-effect-unknown-stale-dan-recovery) · [Pemeriksaan Q-02/03/04/08](../03-cross-cutting/quality-operations.md)
