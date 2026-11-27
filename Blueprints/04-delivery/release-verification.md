# Verifikasi rilis Business Orchestration Network

Draf 21 November 2026 WIB. Dokumen ini menghubungkan fase BP-17 dengan skenario yang harus dipilih, bukti yang harus diperiksa, dan keputusan yang masih terbuka. Dalam backlog, P1 berarti irisan produk MVP. Dalam BP-17, MVP kolaborasi adalah fase 2, sesudah validasi dan jaringan awal pada fase 1. [Blueprint sumber](../Business_Orchestration_Network.md) · [Backlog](implementation-backlog.md)

## Matriks cakupan dan bukti

| Skenario | Cakupan MVP dan batas fase | Pemeriksaan kualitas terkait | Bukti hasil yang dibutuhkan |
|---|---|---|---|
| DEL-01 | Alur kolaborasi dari kebutuhan sampai bukti yang boleh digunakan ulang | Q-01, Q-02, Q-08 | Rangkaian ID pihak, lingkup, versi kesepakatan, hasil, putusan dan izin penggunaan ulang. |
| DEL-02 | Kriteria wajib dan sourcing manual | Q-07 | Penilaian versi paket yang membedakan memenuhi, gagal dan belum diketahui. |
| DEL-03 | Akses akun multi-organisasi dan profesional independen sesuai cakupan MVP | Q-01, Q-02 | Keputusan akses pada setiap konteks dan bukti materi privat tidak tampil dalam konteks yang ditolak. |
| DEL-04 | Undangan, pencabutan, keluar dan serah terima sesuai kebijakan | Q-02, Q-06 | Waktu efektif dan dampak ke aksi baru, histori serta rujukan penugasan yang dialihkan. |
| DEL-05 | Perubahan dasar pemeriksaan dan lingkup berversi | Q-04, Q-05, Q-08 | Perbandingan versi dan hasil percobaan menyimpan putusan atas dasar yang sudah berubah. |
| DEL-06 | Tugas selesai, pengajuan ulang, penerimaan dan tampilan status pembayaran yang terpisah. Eksekusi dana kompleks mengikuti gerbang lanjutan. | Q-04, Q-08, Q-12 | Jejak versi dan putusan serta status uang dari sumbernya. |
| DEL-07 | Dependensi dan tindak lanjut sederhana. Engine SLA dan integrasi mengikuti fase 4. | Q-05, Q-06 | Perubahan kesiapan yang bisa ditelusuri ke kondisi, waktu dan sumber. |
| DEL-08 | Bukti dan moderasi manual. Verifikasi lanjutan mengikuti fase 3 dan skor universal menunggu kesiapan bukti serta metode. | Q-02, Q-09, Q-10 | Hak melihat sumber, ruang lingkup pemeriksaan, alasan koreksi dan jalur banding. |
| DEL-09 | Data penawaran, hak pakai dan pencatatan dasar. Paket berbayar produksi mengikuti fase 3 dan keputusan harga. | Q-01, Q-05, Q-12 | Versi penawaran, cakupan hak, dasar keputusan batas penggunaan dan efek perubahan yang dapat ditelusuri. |
| DEL-10 | Pencatatan bukti dana, alokasi dan sengketa. Pemindahan dana, eksekusi refund dan pembayaran kompleks mengikuti keputusan dan kesiapan fase. | Q-03, Q-04, Q-08, Q-12 | Bukti alokasi, saldo per versi, hasil retry dan sumber konfirmasi refund jika eksekusi termasuk lingkup. |
| DEL-11 | Intake dan koordinasi manual dengan jalur teknis, mutu dan penagihan yang terpisah | Q-08, Q-09, Q-11 | Pemilik dan status setiap jalur, bukti pemulihan, serta satuan dan dasar penghitungan effort. |
| DEL-12 | Ekspor dan retensi sesuai izin, termasuk pencabutan di antara persiapan dan penyerahan | Q-01, Q-02, Q-10 | Bukti keputusan hak saat diserahkan, cakupan ekspor, informasi yang ditahan dan audit. |
| DEL-13 | Metrik berbasis sumber, kohor dan koreksi dasar | Q-07, Q-08, Q-11 | Dataset uji, definisi, cutoff, coverage, hitungan ulang dan selisih versi. |
| DEL-14 | Penelusuran hubungan sumber dan pencarian dasar. Graph atau rekomendasi lanjutan membutuhkan tujuan, hak pengungkapan dan metode yang sah. | Q-01, Q-10, Q-12 | Bukti hasil pencarian berizin. Saat fitur lanjutan masuk lingkup, periksa juga ringkasan, jumlah hasil dan penjelasan atas sumber privat. |
| DEL-15 | Protokol evaluasi dapat disiapkan sejak draf. Eksekusi AI mengikuti fase 5. | Q-10, Q-12 | Saat fitur masuk lingkup, rekam baseline, versi evaluasi, hak sumber, hasil model dan persetujuan manusia atas aksi domain. |
| DEL-16 | Fondasi hasil belum pasti, retry, ordering dan pemulihan | Q-02, Q-03, Q-04, Q-05 | Satu efek bisnis per ID aksi logis, rekonsiliasi hasil simpan yang belum pasti dan penolakan revisi usang. |

Matriks mencakup DEL-01–16 dan Q-01–12. Setiap skenario punya irisan penerapan dan bukti sendiri. Pilih kondisi dan AC dari spesifikasi sumber, lalu catat bagian inti, bagian bersyarat, dan bagian yang ditunda beserta alasan. Penundaan fitur tidak menghapus perlindungan yang masih berlaku pada tindakan yang dirilis. [Skenario DEL](acceptance-scenarios.md) · [Pemeriksaan Q](../03-cross-cutting/quality-operations.md)

## Gerbang untuk maju

| Fase BP-17 | Bukti yang perlu dikumpulkan | Siapa yang meninjau dan apa yang masih terbuka |
|---|---|---|
| 1. Validasi dan jaringan | Bukti masalah berulang, pihak yang bersedia mencoba dan kapasitas melayani skenario manual | Pemilik produk dan operasi. DEC-001/002 menentukan pemilihan segmen dan pembeli. |
| 2. MVP kolaborasi | Hasil uji alur inti dan kasus gagal, aktivitas pilot, bukti penerimaan serta penggunaan ulang yang boleh dilihat, dan biaya pelayanan pada basis yang disepakati | Pemilik produk, pemilik domain dan operator pilot. DEC-003 menetapkan ruang lingkup dan kriteria. DEC-006/007/027/029 menentukan kewenangan, data, penerimaan dan keberhasilan. |
| 3. Mutu dan pendapatan | Hasil verifikasi/koreksi bukti dan pelaporan, bukti pelanggan membayar serta evaluasi mutu layanan | Trust, Finance dan produk. DEC-033–038 menetapkan metode verifikasi, penawaran dan penagihan. |
| 4. Orkestrasi | Baseline koordinasi, bukti dampak dependensi dan pemulihan, serta perbandingan hasil pada proses yang stabil | Pemilik proses dan teknologi. DEC-030–032 menetapkan kondisi, waktu, fase, otorisasi dan batas otomasi. |
| 5. Intelijen | Baseline yang dapat dibandingkan, data dan izin memadai, hasil evaluasi rekomendasi serta bukti keputusan manusia | Produk, pemilik sumber dan pemilik evaluasi. DEC-042–044 menetapkan metrik, penggunaan sumber dan kebijakan eksperimen/model. |

## Kesiapan sebelum pembangunan

| Yang diperiksa | Bukti kelengkapan rancangan | Status pada saat penyusunan |
|---|---|---|
| Tujuan dan cakupan pilot | Segmen, pembeli, pilihan jalur dan kombinasi peserta, kondisi lulus atau berhenti serta fitur yang wajib | Menunggu keputusan DEC-001/002/003. [Pilihan pilot](mvp-proposal.md#pilihan-cakupan-pilot-untuk-pemilik) |
| Jalur kerja utama | Setiap kombinasi yang dipilih punya contoh end-to-end, termasuk penolakan akses, hambatan, revisi dan penerimaan versi yang benar. | Skenario dokumentasi tersedia. [Matriks empat kombinasi](acceptance-scenarios.md#matriks-empat-kombinasi-pemberi-dan-penerima) |
| Aturan yang mengikat aplikasi | Pada fitur terpilih, otoritas, data yang boleh dibaca, syarat transisi, versi sumber dan perilaku galat punya keputusan atau batas aman yang disetujui. | Tinjau DEC-006/007/016/017/018/021/027/029 serta aturan lain sesuai fitur. Nilai terbuka yang memblokir skenario wajib dicatat sebelum pembangunan bagian yang bergantung. |
| Penemuan dan pengajuan, jika dipilih | Hasil dan hitungan hanya berisi peluang berizin. Uji akses dari tiap konteks, perubahan izin, tenggat, dan notifikasi jika diaktifkan. | Rancangan dan varian uji tersedia. Cakupan opsi dan kanal masih terbuka. [Penemuan peluang](../02-features/03-opportunity.md#penemuan-peluang-oleh-penyedia) |
| Cakupan komersial versi pertama | Harga, pemicu kewajiban, jadwal, sumber bukti dan otoritas konfirmasi dana dipilih secara eksplisit. | Usulan tersedia. DEC-003/022/029 menunggu penetapan. [Verifikasi komersial](#verifikasi-cakupan-komersial-minimum) |
| Persetujuan mulai pembangunan | Pemilik mencatat versi blueprint, keputusan yang disetujui, cakupan pembangunan dan batas pekerjaan pertama. | Menunggu pernyataan siap dari pemilik. |

Uji aplikasi, hasil pilot nyata dan bukti produksi diperoleh pada tahapan setelah pembangunan diizinkan. Status rancangan perlu dibedakan dari hasil pelaksanaan uji tersebut.

## Status pilot mitra dikenal

| Bukti | Status |
|---|---|
| Dasar rancangan | Opsi A didokumentasikan dengan kasus integrasi lingkungan uji, peran, fitur wajib dan bukti yang diharapkan. [Pilot pertama](mvp-proposal.md#pilot-pertama-dengan-mitra-dikenal) |
| Simulasi meja | Alur undangan, akses tertunda, masukan tertahan, revisi, penolakan kewenangan lama, dan hasil akhir sudah ditelusuri pada dokumen. [Hasil simulasi](mvp-execution.md#hasil-simulasi-dokumen-dengan-mitra-dikenal) · [Bukti per langkah](mvp-execution.md#penelusuran-bukti-opsi-a) |
| Persiapan sebelum pembangunan | Pemilik perlu menyatakan blueprint siap dan mengunci cakupan rilis serta aturan yang menentukan langkah wajib, terutama kewenangan, data, kriteria hasil dan metrik. |
| Pelaksanaan pilot | Nama peserta dan proyek, data berizin, dasar pembanding, ambang lanjut, hasil uji aplikasi dan penggunaan nyata menunggu bukti aktual. |

Pisahkan persetujuan pembangunan dari kelulusan pilot. Persetujuan pembangunan merujuk pada blueprint dan cakupan yang dipilih. Kelulusan pilot memakai bukti aktual yang dikumpulkan setelah aplikasi tersedia.

## Cara merekam hasil

1. Kunci revisi blueprint, backlog, aplikasi, data uji dan kebijakan. Sebut pihak, konteks, sumber dan kewenangan untuk setiap aksi. Tautkan setiap pemeriksaan ke AC, serta DEL/Q bila relevan.
2. Catat hasil per langkah dengan versi efektif, status pada sumber, audit yang boleh dilihat, efek turunan dan status pengiriman. Simpan hasil aktual terpisah dari ekspektasi.
3. Gunakan status belum dijalankan, lulus, gagal, terblokir atau ditunda. Terblokir berarti prasyarat belum terpenuhi, gagal berarti hasil aktual tidak sesuai, dan ditunda berarti di luar irisan rilis yang sedang dinilai. Catat alasan, pemilik dan kondisi uji ulang.
4. Pemilik rilis meninjau hasil bersamaan dengan bukti pilot, masalah terbuka dan kebijakan yang berlaku. Catat keputusan eksplisit, lingkup dan revisi. Untuk kasus hak berubah, hasil simpan belum pasti atau sumber berbeda versi, pastikan bukti menjelaskan apa yang ditahan dan bagaimana rekonsiliasi dilakukan.

Contoh persiapan uji DEL-06. Pada versi hasil V1 simpan putusan perbaikan, lalu ajukan V2. Periksa jejak V1, status V2 sebelum putusan, hak pemberi putusan dan status kas terpisah. Siapkan varian saat hak pemberi putusan dicabut sebelum simpan. Kolom hasil aktual tetap kosong sampai uji dijalankan. [Detail MVP](mvp-detail.md) · [Detail komersial dan operasi](commercial-operations-metrics.md)

Seluruh skenario masih berstatus dokumentasi. Keputusan pemilik dan bukti pengujian aplikasi serta pilot masih tertunda. [Register keputusan](../00-governance/decisions.md)

## Bukti pelaksanaan dan penilaian opsi A

Gunakan rancangan ini bila pemilik memilih opsi A. Tentukan pemilik bukti, periode pengamatan, sumber berizin dan cara membandingkan sebelum pelaksanaan. Pisahkan hasil uji teknis, catatan pelaksanaan nyata dan keputusan melanjutkan.

| Pertanyaan penilaian | Catatan minimum dan cara menilainya | Dasar rancangan |
|---|---|---|
| Apa yang dapat dibandingkan dengan cara kerja awal? | Catat jenis paket dan hasil yang sebanding, pihak dan peran, batas langkah, kejadian yang memulai dan mengakhiri pengamatan, serta sumber dan cakupannya. Jika data awal tidak sebanding, jelaskan perbedaannya dan laporkan observasi tanpa klaim peningkatan. | BP-13/15/16 dan DEC-001/003/042. |
| Apakah kedua pihak benar-benar memakai Newong untuk satu paket? | Simpan bukti tindakan sah dari tiap pihak, versi cakupan dan putusan Acceptance. Pisahkan pengerjaan selesai, kiriman, hasil diterima dan pembayaran. Satu paket wajib yang masih diperiksa menahan kelayakan sukses kolaborasi. | AC-ACCEPTANCE-019/054, AC-INSIGHTS-009/010, dan DEL-06/13. |
| Apakah ada alasan untuk kembali, dan apakah penggunaan ulang sudah terjadi? | Simpan alasan pengguna dan bukti pembagian ringkasan secara terpisah. Untuk penggunaan ulang aktual, catat ID organisasi, ID kolaborasi awal, ID kolaborasi berikut yang berbeda, waktu mulai dari sumber berizin, dan jendela pengamatan yang ditetapkan. Paket, tahap, atau revisi baru pada kolaborasi yang sama tidak memenuhi syarat. | DEC-003/029/042 dan AC-TRUST-049, AC-INSIGHTS-016. |
| Berapa bantuan yang diperlukan? | Catat jenis bantuan, kasus terkait, peran, durasi kerja aktif, dasar aktual atau estimasi, dan jeda secara terpisah. Untuk kerja bersama, gunakan dasar alokasi yang disetujui. Jika tarif atau dasar biaya belum tersedia, catat biaya belum diketahui. | DEC-041/042, AC-PLATFORM-OPERATIONS-049/050/051, AC-INSIGHTS-018, dan Q-11. |
| Apa bukti dari calon pembeli? | Catat pihak yang berwenang atas anggaran, manfaat yang diakui, dan tanggapan atas penawaran bila ada. Pisahkan tanggapan, keputusan membeli dan bukti dana. Status pelanggan dan pembayaran mengikuti sumber masing-masing. | BP-14/15 dan DEC-002/004/037/038. |
| Apa yang layak dibagikan saat meninjau? | Catat versi, cutoff, cakupan dan pembatasan hak pada hasil. Periksa lagi izin pembaca saat penyerahan. Gunakan referensi yang dibolehkan dan catat kekurangan bukti pada tingkat yang aman. | DEC-007/035/043, AC-TRUST-051, AC-INSIGHTS-038/045, dan DEL-12. |

Pada contoh sintetis K1, V2 diterima dan seluruh lingkup efektif selesai. Ini memberi ekspektasi satu kolaborasi yang layak dihitung. Jika jendela penggunaan ulang masih berjalan, catat pengamatan belum selesai. Jika sumber belum dapat dipastikan, laporkan status belum diketahui. Jika jendela sudah berakhir dengan cakupan data yang memadai dan tidak ada kolaborasi berikutnya, catat penggunaan ulang tidak teramati. Catat dasar pembanding, tarif, atau tanggapan pembeli yang masih belum tersedia secara terpisah. Jangan mengisi angka biaya, menghitung penggunaan ulang, atau menyatakan pilot lulus dari contoh ini. DEC-003 dan DEC-042 menetapkan ukuran, periode dan ambang sebelum hasil aktual dinilai.  
[Penelusuran kondisi akhir K1](mvp-execution.md#penelusuran-bukti-opsi-a) · [Persiapan dan hasil yang diharapkan saat simpan terputus](mvp-execution.md#uji-meja-ketika-konfirmasi-penerimaan-terputus)

## Verifikasi cakupan komersial minimum

Untuk [usulan versi pertama](mvp-proposal.md#usulan-cakupan-komersial-minimum-versi-pertama), gunakan satu paket, satu harga tetap, satu mata uang dan satu ketentuan pelunasan setelah hasil diterima. Langkah berikut adalah ekspektasi uji. Semua masih berstatus belum dijalankan pada aplikasi.

| Kondisi dan tindakan | Hasil yang diharapkan | Sumber pemeriksaan |
|---|---|---|
| A dan B meninjau penawaran. A mencoba mengesahkan paket ketika nilai atau pemicu wajib kosong, lalu kedua pihak menyetujui versi yang lengkap. | Pengesahan awal tertahan. Ketika syarat dan persetujuan lengkap, versi efektif menyimpan satu dasar harga, pihak pembayar dan penerima serta pemicu yang bisa ditelusuri. | AC-AGREEMENT-020/021/025/026. |
| Hasil sudah dikirim tetapi masuk perbaikan. B menyerahkan perbaikan, lalu pemberi putusan yang sah menerima seluruh hasil wajib. | Pengiriman dan perbaikan belum memicu pelunasan pada alur ini. Putusan sah memicu satu kewajiban sesuai terms efektif dan jatuh tempo yang disepakati. Pengulangan pembacaan putusan tidak menambah kewajiban logis. | DEL-06, AC-ACCEPTANCE-019/022/025/062, AC-AGREEMENT-029. |
| A melaporkan bukti eksternal. Pemeriksa dana berwenang menemukan bukti belum dapat diverifikasi, jumlah hanya sebagian, referensi yang sama dilaporkan ulang, atau identitas pembayar dan mata uang tidak cocok. | Pisahkan yang dilaporkan, yang terkonfirmasi, dan yang belum cocok. Bukti yang tidak cocok tidak menambah nilai terkonfirmasi. Bukti parsial yang cocok mengurangi sisa satu kali. Putusan penerimaan hasil tetap berlaku sesuai sumbernya. | AC-AGREEMENT-029/049/053, AC-ACCEPTANCE-019, DEL-16. |
| Pemeriksa dana berwenang mencocokkan bukti pembayaran penuh dengan kewajiban. Anggota yang hanya bertugas di paket mencoba membaca detail pembayaran. | Catat lunas dengan versi dan dasar konfirmasi dari sumber. Tolak pembacaan rincian tanpa hak, termasuk bukti dan metadata sensitif. Status dan tagihan platform terpisah. | AC-AGREEMENT-029/030, AC-COMMERCIAL-047. |
| Setelah kewajiban tercatat, salah satu pihak meminta perubahan harga. | Usulan dan dasar koreksi merujuk kewajiban serta versi asal. Nilai sumber tidak tertimpa melalui edit tugas atau dari satu pihak. Putusan dan bukti dana yang lama tetap punya histori. | DEL-05, AC-AGREEMENT-037/038/039. |

Catat per uji ID tindakan, ID kolaborasi, paket, versi Agreement, putusan penerimaan, rujukan kewajiban dan bukti yang boleh ditinjau, hasil aktual, serta penanggung jawab tindak lanjut. Gunakan data sintetis sebelum peserta dan bukti nyata diberi izin. Bukti transaksi parsial, pembayaran penuh dan hitungan penggunaan ulang hanya dinilai sejauh datanya dapat dibuktikan. Perilaku khusus kewajiban dan pencocokan dana paket pada tabel adalah usulan penelusuran lintas modul. Kontrak tagihan platform tidak dijadikan sumber pembayaran proyek.

### Uji koreksi dan penggunaan ulang bukti pembayaran

Gunakan kewajiban dan transaksi fiktif untuk [rancangan pencatatan Agreement](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal). Ulangi setiap varian dari snapshot awal. Catat dasar kewenangan, revisi efektif, ID aksi, referensi transaksi yang boleh digunakan dan sisa sebelum serta sesudah pemeriksaan.

| Varian | Hasil yang diharapkan |
|---|---|
| Respons konfirmasi terputus setelah perubahan tersimpan, lalu bukti yang sama dikirim dengan ID aksi baru. | Periksa hasil aksi sebelumnya dan identitas transaksi pada sumber. Pemirsa berhak melihat pengakuan yang sama. Saldo hanya berkurang sekali. DEL-16 dan AC-AGREEMENT-062 menjadi dasar pemulihan. |
| Referensi transaksi yang sudah dipakai diajukan untuk kewajiban paket lain. | Tahan konfirmasi dan sediakan tindak lanjut untuk pemeriksa berhak. Pihak yang tidak berhak menerima informasi minimum tanpa rincian kewajiban lain. AC-AGREEMENT-030 dan DEL-16 menjadi sumber pemeriksaan. |
| Penerimaan dikoreksi setelah bukti dana tercatat. | Histori putusan dan dana tetap tersedia sesuai izin. Tinjauan dampak merujuk kewajiban yang sama. Penyelesaian koreksi mengikuti otoritas dan versi yang berlaku. AC-ACCEPTANCE-044/045 dan AC-COMMERCIAL-047 menjadi dasar pembatasan efek. |
| Sumber transaksi melaporkan pembalikan setelah status keuangan menunjukkan lunas. | Tandai kebutuhan rekonsiliasi jika pembalikan masih belum pasti. Setelah pembalikan sah dikonfirmasi, telaah ulang jumlah terkonfirmasi dan sisa, pertahankan histori status lunas, dan gunakan putusan Acceptance yang berlaku. Pemrosesan ulang berita pembalikan tidak mengurangi saldo dua kali. Rujuk AC-AGREEMENT-029/053/062 dan DEL-16. |

Hasil di atas merupakan ekspektasi uji. Pemilik masih perlu menetapkan bukti eksternal yang sah, lingkup identitas transaksi, otoritas koreksi dan perlakuan kewajiban yang sudah muncul.
