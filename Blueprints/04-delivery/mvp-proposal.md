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

## Bukti kelulusan yang diusulkan

- **Alur utama.** Given dua pihak dengan kewenangan yang sah dan kriteria satu paket sudah disepakati, When mitra mengirim hasil dan penerima menyetujui versi tersebut, Then ruang lingkup yang diterima dapat ditelusuri ke versi kesepakatan, hasil, bukti, aktor dan waktu keputusan.
- **Akses.** Given anggota tanpa mandat atau akses sumber sudah dicabut, When ia mencoba memutuskan penerimaan atau membuka ringkasan, Then tindakan ditolak dan materi privat tidak ditampilkan.
- **Perbaikan.** Given hasil dikembalikan untuk perbaikan, When versi baru dikirim, Then riwayat versi sebelumnya tetap dapat ditelusuri sesuai hak dan tidak muncul penerimaan tanpa keputusan baru.
- **Kepastian pencatatan.** Given respons penyimpanan keputusan tidak pasti, When permintaan diproses ulang, Then status diperiksa dari sumber dan hasil yang sama tidak dihitung dua kali.
- **Pilot nyata.** Catat baseline cara kerja, kasus yang benar-benar diamati, apakah pihak berwenang mampu menyelesaikan alur, hambatan dan alasan lanjut atau berhenti. Tetapkan ambang lulus dengan pemilik sebelum pilot dan simpan bukti. Pemeriksaan dokumen 16 DEL dan kriteria di atas belum dijalankan terhadap aplikasi.

## Keputusan pemilik yang dibutuhkan

Catat untuk DEC-001 industri, jenis proyek dan wilayah. Catat untuk DEC-002 pihak pembeli, pemegang anggaran dan pengguna awal. Catat untuk DEC-003 pilihan cakupan, pengecualian dan persyaratan pilot. Formulir dan keputusan terkait tersedia di [tinjauan pemilik](../00-governance/owner-review.md). Setelah keputusan tercatat, rekonsiliasi aturan dan rencana uji yang terdampak. Izin sebelumnya mencakup dokumentasi; pembangunan aplikasi dan pilot belum dimulai.

[Urutan tinjauan 44 keputusan](../00-governance/decision-workbook.md#urutan-tinjauan-untuk-satu-pilot) menjelaskan keputusan yang diperlukan saat memilih proyek, menjalankan paket dan menilai hasil. Gunakan lingkup pilot yang disepakati untuk menentukan fitur dan kebijakan yang perlu difinalkan terlebih dahulu.
