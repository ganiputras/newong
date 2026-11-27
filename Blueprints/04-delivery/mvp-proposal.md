# Usulan keputusan awal dan paket pembangunan MVP

Status 21 November 2026 WIB. Usulan untuk ditinjau pemilik. DEC-001, DEC-002, dan DEC-003 tetap OPEN. Sumber utama [BP-11, BP-13, BP-15–17](../Business_Orchestration_Network.md), [tinjauan pemilik](../00-governance/owner-review.md), [backlog](implementation-backlog.md), dan [skenario penerimaan](acceptance-scenarios.md).

| Keputusan | Usulan kerja | Bukti yang diperlukan sebelum diputuskan |
|---|---|---|
| DEC-001, segmen | Kolaborasi proyek implementasi atau integrasi perangkat lunak B2B di Indonesia, dengan organisasi yang sudah punya mitra kerja. Mulai dari satu paket hasil yang bisa diperiksa, misalnya satu integrasi lingkungan uji beserta dokumentasi serah terima. | Identifikasi organisasi koordinator nyata, satu proyek yang cocok, proses mereka saat ini, dan jenis bukti hasil yang mereka bersedia kelola. Segmen ini hipotesis berdasarkan contoh BP-11, belum hasil penelitian pelanggan. |
| DEC-002, pembeli dan pengguna | Calon pembeli adalah organisasi koordinator. Pengguna awal termasuk koordinator proyek, wakil mitra, pelaksana dan pemberi keputusan penerimaan. Pemberi otorisasi pembelian dan pemberi penerimaan hasil bisa berbeda. | Nama fungsi yang memegang anggaran dan alasan mereka membayar. Catat persetujuan pilot dan minat bayar secara terpisah. Harga, kuota dan komitmen pembelian tetap terbuka. |
| DEC-003, rilis awal | Satu alur organisasi koordinator dan satu mitra yang dikenal, dari kebutuhan sampai penerimaan dan penggunaan kembali ringkasan hasil sesuai izin. Sourcing manual cukup untuk uji pertama. | Persetujuan ruang lingkup, peserta dan data pilot, kriteria penerimaan, kondisi penghentian serta kewenangan penandatangan keputusan pilot. |

Alternatif bila proyek integrasi belum bisa diakses adalah memilih satu jenis pekerjaan B2B lain dengan paket hasil dan penerima yang jelas. Pilih berdasarkan akses ke pelaku nyata dan kemampuan mengamati proses utuh. Penambahan marketplace terbuka, pencocokan canggih, AI, skor universal dan pemindahan dana kompleks mengikuti fase blueprint.

| Urutan pembangunan yang diusulkan | Hasil yang bisa diperiksa | Pemeriksaan dan keputusan terkait |
|---|---|---|
| 1. Identitas dan kewenangan | Dua organisasi, wakil yang diberi mandat terbatas, dan akses proyek yang berlaku terpisah dari keanggotaan. Catat aktor, ruang lingkup dan versi sumber pada tindakan penting. | DEL-03/04/12. DEC-006/007/011/012 untuk mandat, data, pemulihan dan masa berlaku. |
| 2. Kebutuhan dan undangan | Koordinator menyimpan kebutuhan, satu paket kerja dan kriteria wajib. Ia dapat mengundang mitra dikenal melalui akses yang dibatasi pada target. | DEL-01/02/04. DEC-016–019 untuk kriteria, tenggat, keputusan seleksi dan Join. |
| 3. Join dan Agreement | Kedua pihak menyatakan keputusan pada versi lingkup, hasil, tanggung jawab dan kriteria yang sama. Aktifkan partisipasi dan berikan akses proyek sesuai aturan sumber. | DEL-04/05. DEC-019–023 untuk persetujuan, perubahan dan hak atas hasil. |
| 4. Workspace dan Acceptance | Pelaksana menyelesaikan tugas dan mengirim versi hasil. Penerima mengembalikan untuk perbaikan atau menerima lingkup tertentu. Tampilkan status tugas, hasil dan pembayaran sebagai tiga hal terpisah. | DEL-05/06/16. DEC-024–029 untuk proses kerja, penyimpanan bukti, penerimaan dan koreksi. |
| 5. Penggunaan kembali dan pilot | Simpan ringkasan hasil yang diizinkan. Periksa hak saat membaca atau menyerahkan ringkasan. Catat satu hasil kolaborasi untuk unit yang memenuhi definisi BP-16. | DEL-08/12/13/16. DEC-007/029/033–035/042 untuk bukti, akses, koreksi dan penghitungan. |

## Pilihan cakupan pilot untuk pemilik

| Pilihan | Jalur yang harus dibuktikan | Dampak pada pekerjaan dan evaluasi |
|---|---|---|
| A. Kerja bersama dengan mitra dikenal | Satu organisasi koordinator dan mitra yang dikenal. Undangan, kesepakatan, tugas, serah terima, revisi, penerimaan dan penggunaan kembali bukti sesuai izin. | Membatasi biaya pendampingan dan menguji apakah kedua pihak mau memakai Newong sampai hasil diterima. Pencarian peluang mandiri belum menjadi syarat kelulusan opsi ini. |
| B. Tambahkan penemuan peluang mandiri | Jalur A ditambah publikasi berizin, daftar dan filter untuk penyedia, serta pengajuan dari hasil pencarian. | Menambah validasi pemirsa, kontrol hak pada pencarian dan detail, serta verifikasi hasil pencarian. Pemberitahuan berbasis preferensi hanya masuk jika disebut eksplisit. |
| C. Tambahkan individu sebagai pemberi pada pilot | Jalur A atau B dapat diperluas ke salah satu atau kedua kombinasi dengan pemberi individu. Tentukan pasangan peserta yang wajib. | Menambah pemeriksaan jalur kewenangan mandiri, penolakan lintas konteks dan perlakuan metrik pada individu → individu. |

**Rekomendasi usulan.** Gunakan A untuk membuktikan kerja bersama lebih dulu. Pilih B jika hipotesis yang ingin dibuktikan sejak awal juga mencakup penyedia menemukan pekerjaan yang cocok. Pilih C jika bukti kebutuhan menunjukkan individu sebagai pemberi perlu diuji sejak awal. Semua kombinasi tetap ada pada cakupan konsep berdasarkan BP-01. Tidak ada pilihan, ambang atau pengecualian yang dianggap disetujui dari tabel ini.

**Catatan keputusan yang harus diisi pemilik.** Segmen dan kasus pilot (DEC-001), pembeli dan pengguna (DEC-002), opsi A/B/C serta kombinasi, akses data, pihak berwenang, bukti kelulusan dan pemicu penghentian (DEC-003). Catat apakah bukti fitur penemuan dan waktu atau biaya bantuan menjadi bagian evaluasi. Jika individu → individu dipilih, tetapkan cara pelaporan dengan DEC-042. [Matriks empat kombinasi](acceptance-scenarios.md#matriks-empat-kombinasi-pemberi-dan-penerima)

## Pilot pertama dengan mitra dikenal

Gunakan **opsi A sebagai dasar penyusunan dan simulasi dokumen**. Segmen usulan adalah organisasi di Indonesia yang rutin mengerjakan proyek pengembangan atau integrasi perangkat lunak dengan penyedia yang sudah dikenal. Calon pembeli layanan adalah organisasi koordinator. Pengguna dari organisasi koordinator adalah wakil yang berwenang dan pemeriksa hasil. Pengguna dari penyedia adalah wakil dan pelaksana. Satu orang dapat merangkap peran apabila memiliki kewenangan untuk tiap tindakan.

**Kasus simulasi.** Organisasi koordinator mengundang perusahaan penyedia untuk menghasilkan satu integrasi pada lingkungan uji beserta panduan serah terima. Hasil simulasi dapat diperiksa tanpa data pelanggan nyata. Pilot aktual memerlukan konfirmasi organisasi, penyedia, paket kerja, data berizin, serta siapa yang berwenang menyetujui lingkup dan menerima hasil.

| Keputusan rancangan | Usulan dasar untuk pilot |
|---|---|
| Alur wajib | Undangan langsung, penerimaan peran, persetujuan paket dan kriteria, pemberian akses terbatas, penugasan, pencatatan masukan tertunda, kiriman berversi, revisi, penerimaan dan penggunaan kembali ringkasan sesuai izin. |
| Di luar persyaratan kelulusan opsi A | Penemuan peluang mandiri, notifikasi berbasis preferensi, pembayaran kompleks, dan pengujian kombinasi dengan pemberi individu. Peluang berizin dan kombinasi lain tetap tercakup dalam rancangan produk. |
| Bukti minimum satu kasus | Kedua pihak menyelesaikan perannya pada paket yang sama. Ada satu jalur normal lengkap dan satu putaran revisi. Pemeriksa yang sah menerima versi perbaikan. Percobaan tanpa hak ditahan. Simpan jejak sumber dan izin yang sesuai. |
| Bukti nilai dan biaya | Catat cara kerja sebelum pilot, langkah yang dapat dijalankan oleh tiap pihak, waktu bantuan, hambatan, alasan untuk memakai kembali, serta tanggapan calon pembeli. Tetapkan ambang lanjut yang terukur setelah tersedia dasar pembanding dan sebelum membaca hasil pilot. |
| Penghentian kasus | Hentikan tindakan yang bergantung jika kewenangan, kriteria penerimaan, izin data atau bukti sumber tidak dapat dikonfirmasi. Catat pemilik tindak lanjut dan hasil pemulihan sebelum kasus dilanjutkan. |

Status opsi A adalah dasar kerja simulasi. Persetujuan cakupan pembangunan, konfirmasi peserta pilot, dan ambang lulus aktual dicatat terpisah dalam DEC-001/002/003. [Hasil simulasi dokumen](mvp-execution.md#hasil-simulasi-dokumen-dengan-mitra-dikenal)

### Usulan aturan minimum untuk opsi A

| Keputusan yang terlibat | Rancangan minimum untuk ditinjau | Jika syarat belum terpenuhi |
|---|---|---|
| DEC-006/012/019 · kewenangan dan undangan | Setiap organisasi menetapkan wakil yang boleh menyetujui paket. Undangan menyebut pihak target dan lingkup. Pelaksana mendapat akses terpisah setelah perannya ditetapkan. | Tolak tindakan atas nama organisasi tanpa mandat. Pertahankan status partisipasi dan kesiapan izin secara terpisah. Jangan menganggap undangan yang kedaluwarsa masih berlaku. |
| DEC-020/021/024/027/028 · lingkup dan hasil | Satu paket berversi menetapkan hasil, bukti minimum, pelaksana dan pemberi putusan. Pemeriksa dapat menyatakan diterima atau meminta revisi dengan rujukan kriteria sesuai kebijakan. Periksa penetapan peran, mandat efektif dan hak atas sumber saat pemberi putusan diganti. Putusan yang sah sebelum pencabutan tetap memiliki atribusi awal. | Tahan putusan jika kriteria, versi atau otoritas tidak dapat dipastikan. Simpan alasan dan pihak yang perlu menindaklanjuti. |
| DEC-007/025/035 · data dan penggunaan ulang | Pengujian meja memakai data sintetis. Pilot aktual memakai data yang disetujui untuk pemirsa dan tujuan yang jelas. Ringkasan pengalaman hanya dibagikan jika ada dasar izin untuk tujuan itu dan hak masih berlaku saat diserahkan. | Batasi pembacaan, ekspor dan pembagian. Konfirmasikan izin sebelum menerima data aktual. |
| DEC-026/029/030/042 · dependensi dan bukti keberhasilan | Pilih satu masukan wajib yang diketahui pemiliknya dan satu unit hasil untuk kasus pertama. Catat kapan masukan siap, hasil diterima, apakah seluruh lingkup efektif selesai, dan apakah ada bantuan manual. | Laporkan hasil parsial, data yang belum tersedia, dan kebutuhan keputusan secara eksplisit. Ambang keberhasilan pilot aktual mengikuti penetapan pemilik. |

Baris ini mendefinisikan usulan minimum untuk opsi A. Rincian mandat, tenggat, retensi, kelulusan dan peserta aktual tetap ditetapkan melalui register keputusan. [Penelusuran bukti opsi A](mvp-execution.md#penelusuran-bukti-opsi-a)

## Usulan cakupan komersial minimum versi pertama

**Status.** Rekomendasi untuk opsi A, menggunakan paket kerja umum dan mitra yang sudah dikenal. Satu organisasi koordinator, satu penyedia dan satu paket dipakai untuk membuktikan alur. Pilihan segmen, pembeli, mitra aktual dan persetujuan versi pertama mengikuti DEC-001/002/003. [Contoh paket kerja umum](acceptance-scenarios.md#paket-kerja-lintas-bidang)

| Yang didukung pada versi pertama | Perilaku yang diusulkan |
|---|---|
| Harga dan lingkup | Satu harga tetap untuk satu paket, dalam satu mata uang yang dicatat. Penawaran menyebut pihak, lingkup, keluaran, pengecualian dan jadwal. Nominal dan mata uang berasal dari para pihak. Kedua pihak yang berwenang mengesahkan versi Agreement yang sama, termasuk nilai, pembayar, penerima, pemicu dan tanggal jatuh tempo atau cara menentukannya. Harga indikatif tetap pada rujukan penawaran. |
| Termin | Satu pelunasan setelah seluruh hasil wajib pada paket diterima oleh pihak berwenang. Gunakan putusan penerimaan yang sah pada unit dan versi yang berlaku sebagai pemicu. Tugas selesai, kiriman masuk atau revisi diminta belum memenuhi pemicu. Catat saat kewajiban muncul dan kapan jatuh tempo sesuai kesepakatan. |
| Perubahan | Sebelum pemicu terpenuhi, perubahan lingkup, nilai atau jadwal memerlukan versi baru dan persetujuan pihak terdampak. Sejak pemicu sah sudah tercatat, koreksi kewajiban ditangani melalui proses perubahan atau koreksi berwenang, dengan rujukan kewajiban dan versi asal. |
| Pembayaran | Pembayar membayar di luar Newong. Newong mencatat pernyataan dan referensi bukti pada kewajiban paket. Penerima dana atau wakilnya yang ditunjuk memeriksa sumber yang berizin, kemudian mencatat konfirmasi apabila dana benar-benar diterima. Hak mengerjakan paket, memeriksa hasil dan memeriksa dana ditetapkan per tindakan. |
| Status dan bukti | Simpan ID paket dan kewajiban, revisi Agreement, pembayar dan penerima, mata uang, jumlah yang dilaporkan, tanggal, referensi sumber, serta aktor dan waktu pelaporan atau konfirmasi. Cocokkan konteks dan alokasi bukti dengan kewajiban. Bukti yang belum dapat dicocokkan tetap dilaporkan atau perlu diperiksa. Jika hanya sebagian dana terkonfirmasi, tampilkan bagian dan sisa. Status lunas memerlukan bukti terkonfirmasi yang meliputi seluruh kewajiban. Referensi yang diproses ulang dihitung satu kali. |
| Visibilitas | Para pihak menunjuk pemirsa keuangan yang berhak. Utamakan rujukan minimum yang cukup untuk rekonsiliasi. Ketentuan penyimpanan, pembagian dan retensi bukti aktual mengikuti keputusan data dan kebijakan yang berlaku. |

**Ditunda dari cakupan wajib.** Uang muka, beberapa termin terjadwal, harga per unit atau waktu, tarif per periode, pembagian pendapatan, pemindahan dana, escrow dan refund otomatis. Bukti dana parsial tetap dapat dicatat sebagai kejadian aktual atas satu kewajiban. Tagihan layanan platform dilacak terpisah apabila masuk lingkup yang disetujui. Tahap atau periode lain tetap ada dalam contoh model umum.

**Syarat lingkup siap ditetapkan.** Pemilik memilih pihak dan kasus pilot, kewenangan penandatangan, pemeriksa hasil dan pengonfirmasi dana, rujukan bukti yang bisa dipakai, dasar pembanding dan ukuran keberhasilan. Uji alur undangan sampai putusan hasil beserta versi revisi, pemicu pelunasan tunggal, bukti belum pasti, bukti penuh, dan pengulangan bukti. Catat bantuan serta hasil aktual pada pilot. Status hasil diterima dan penggunaan ulang dinilai melalui definisinya masing-masing. [Verifikasi cakupan komersial minimum](release-verification.md#verifikasi-cakupan-komersial-minimum)

[Spesifikasi pencatatan](../02-features/05-agreement.md#pencatatan-kewajiban-paket-dan-bukti-eksternal) merinci aksi pelaporan, pemeriksaan, pencocokan dan koreksi. Gunakan [uji varian bukti](release-verification.md#uji-koreksi-dan-penggunaan-ulang-bukti-pembayaran) untuk meninjau kondisi saat simpan terputus, rujukan transaksi dipakai kembali, atau penerimaan dikoreksi.

## Bukti kelulusan yang diusulkan

- **Alur utama.** Given dua pihak dengan kewenangan yang sah dan kriteria satu paket sudah disepakati, When mitra mengirim hasil dan penerima menyetujui versi tersebut, Then ruang lingkup yang diterima dapat ditelusuri ke versi kesepakatan, hasil, bukti, aktor dan waktu keputusan.
- **Akses.** Given anggota tanpa mandat atau akses sumber sudah dicabut, When ia mencoba memutuskan penerimaan atau membuka ringkasan, Then tindakan ditolak dan materi privat tidak ditampilkan.
- **Perbaikan.** Given hasil dikembalikan untuk perbaikan, When versi baru dikirim, Then riwayat versi sebelumnya tetap dapat ditelusuri sesuai hak dan tidak muncul penerimaan tanpa keputusan baru.
- **Kepastian pencatatan.** Given respons penyimpanan keputusan tidak pasti, When permintaan diproses ulang, Then status diperiksa dari sumber dan hasil yang sama tidak dihitung dua kali.
- **Pilot nyata.** Catat baseline cara kerja, kasus yang benar-benar diamati, apakah pihak berwenang mampu menyelesaikan alur, hambatan dan alasan lanjut atau berhenti. Tetapkan ambang lulus dengan pemilik sebelum pilot dan simpan bukti. Pemeriksaan dokumen 16 DEL dan kriteria di atas belum dijalankan terhadap aplikasi.

## Keputusan pemilik yang dibutuhkan

Catat untuk DEC-001 industri, jenis proyek dan wilayah. Catat untuk DEC-002 pihak pembeli, pemegang anggaran dan pengguna awal. Catat untuk DEC-003 pilihan cakupan, pengecualian dan persyaratan pilot. Formulir dan keputusan terkait tersedia di [tinjauan pemilik](../00-governance/owner-review.md). Setelah keputusan tercatat, rekonsiliasi aturan dan rencana uji yang terdampak. Izin sebelumnya mencakup dokumentasi; pembangunan aplikasi dan pilot belum dimulai.

Gunakan [contoh paket lintas bidang](acceptance-scenarios.md#paket-kerja-lintas-bidang) untuk meninjau dasar harga, termin dan bukti hasil sebelum mengunci kebutuhan versi pertama. Cakupan sektor pilot tetap mengikuti keputusan pemilik.

Evaluasi pilot mengikuti [bukti pelaksanaan dan penilaian opsi A](release-verification.md#bukti-pelaksanaan-dan-penilaian-opsi-a). Tentukan cara memperoleh pembanding, alasan kembali, penggunaan ulang aktual, bantuan dan tanggapan calon pembeli sebelum menafsirkan hasil. Pilihan serta ambang menunggu jawaban pemilik.

[Urutan tinjauan 44 keputusan](../00-governance/decision-workbook.md#urutan-tinjauan-untuk-satu-pilot) menjelaskan keputusan yang diperlukan saat memilih proyek, menjalankan paket dan menilai hasil. Gunakan lingkup pilot yang disepakati untuk menentukan fitur dan kebijakan yang perlu difinalkan terlebih dahulu.
