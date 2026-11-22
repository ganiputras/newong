# Lembar keputusan pemilik

Draf 21 November 2026 WIB. Semua 44 keputusan masih OPEN. Tabel menyajikan rekomendasi awal dan bukti yang perlu dipertimbangkan. Penanggung jawab fungsi pada setiap kelompok bersifat usulan. Detail alternatif dan dampak tetap tersedia di [register keputusan](decisions.md) dan [paket tinjauan](owner-review.md).

Mulai dari DEC-001–003, lalu putuskan kewenangan, lingkup data, kriteria hasil dan definisi metrik yang diperlukan untuk irisan MVP. Pilih keputusan yang relevan dari tahap lanjutan ketika ruang lingkupnya akan dibangun. Untuk tiap jawaban, catat ID, pemutus dan kewenangannya, pilihan, bukti, lingkup, waktu efektif serta dokumen yang perlu direvisi.

## Urutan tinjauan untuk satu pilot

Urutan ini adalah usulan untuk kasus A sebagai koordinator dan B sebagai mitra yang sudah dikenal. Seluruh 44 ID memiliki rekomendasi dan kebutuhan bukti di bawah. Pilih keputusan yang berlaku berdasarkan tindakan yang benar-benar akan dicoba. Satu keputusan dapat berlaku sebagian, misalnya izin berbagi ringkasan dibutuhkan sekarang sedangkan skor universal dibahas pada fase lanjutan. Catat bagian yang ditunda dan pemicu peninjauannya.

| Saat keputusan diperlukan | ID register | Hasil yang perlu diperoleh |
|---|---|---|
| Memilih proyek percontohan | DEC-001, DEC-002, DEC-003 | Tentukan satu masalah berulang, organisasi koordinator, pemegang anggaran, hasil kerja dan kondisi lulus. Jika proyek nyata belum dipilih, gunakan kasus sintetis untuk memeriksa rancangan. |
| Mempersiapkan peserta dan data | DEC-005, DEC-006, DEC-007, DEC-010, DEC-011, DEC-012 | Untuk setiap wakil, sebutkan tindakan yang boleh dilakukan, siapa pemberi mandat, bukti, masa berlaku dan prosedur pencabutan. Tetapkan pemirsa berkas dan pihak yang menangani sengketa atau pemulihan. |
| Menentukan cara mencari mitra | DEC-013, DEC-014, DEC-016, DEC-017, DEC-018 | Untuk mitra yang sudah dikenal, catat kemampuan yang dibutuhkan dan bukti kelayakan. Jika seleksi membandingkan kandidat atau kapasitas bersama, tentukan dasar perbandingan, waktu penilaian dan pemutus sebelum memilih. |
| Mengaktifkan partisipasi dan kesepakatan | DEC-019, DEC-020, DEC-021, DEC-022, DEC-023 | Minta wakil pihak yang tepat menyetujui versi paket, kompensasi dan hak penggunaan. Tentukan kapan partisipasi aktif, apa yang terjadi saat wakil keluar, dan siapa menyetujui perubahan lingkup. |
| Menjalankan dan menerima pekerjaan | DEC-024, DEC-025, DEC-026, DEC-027, DEC-028, DEC-029 | Pilih satu unit hasil dan satu pemeriksa berwenang. Simpan bukti penugasan, kiriman, perbaikan dan putusan per versi. Sebelum penutupan, tunjukkan unit wajib dan kewajiban yang masih terbuka. |
| Mengelola ketergantungan dan gangguan | DEC-008, DEC-009, DEC-030, DEC-031, DEC-032, DEC-039, DEC-040 | Uji tindakan yang menunggu masukan dan tindakan dengan hasil simpan belum pasti. Tetapkan pihak penanganan dan cara membatasi akses. Parameter integrasi atau SLA ditetapkan bila kanal atau janji layanan tersebut dipakai. |
| Menggunakan bukti pengalaman | DEC-015, DEC-033, DEC-034, DEC-035 | Untuk ringkasan pengalaman, periksa kontribusi, sumber, tujuan dan izin saat dibagikan. Bila ulasan, banding atau Passport masuk cakupan, tetapkan pemeriksa dan tindak lanjut koreksi. Skor universal mengikuti fase lanjutan. |
| Menilai pembelian dan biaya layanan | DEC-004, DEC-036, DEC-037, DEC-038, DEC-041 | Jika pilot menguji minat bayar, catat pemegang anggaran dan responsnya. Jika pilot benar-benar menagihkan layanan, tetapkan penawaran, pemicu biaya, otoritas, alokasi serta koreksi. Catat biaya pelayanan yang belum diketahui secara eksplisit. |
| Menilai hasil pilot dan perluasan | DEC-042, DEC-043, DEC-044 | Pilih periode, sumber dan cara menghitung satu kolaborasi yang seluruh lingkupnya selesai dan hasilnya dikonfirmasi. Periksa izin sebelum membagikan laporan. Penilaian graph dan eksperimen AI mengikuti fase dan izin data terkait. |

**Contoh pencatatan untuk DEC-003.** Dalam hipotesis pilot integrasi, A mengundang B untuk satu paket dengan dua keluaran wajib, yaitu bukti integrasi dan panduan serah terima. Usulan kriteria lulus operasional adalah kedua keluaran memiliki kiriman berversi dan putusan sah, riwayat revisi dapat ditelusuri, serta ringkasan pengalaman hanya dibagikan sesuai izin. Keberhasilan komersial memerlukan bukti tersendiri dari calon pembeli. Untuk mengubah contoh menjadi keputusan, catat proyek yang dipilih, pihak pemberi persetujuan, tanggal berlaku, batas penggunaan data, kondisi penghentian dan keberatan yang belum terselesaikan. [Usulan MVP](../04-delivery/mvp-proposal.md)

## Produk dan komersial

[Spesifikasi dan rancangan terkait](../04-delivery/mvp-proposal.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-001 | Gunakan integrasi perangkat lunak B2B sebagai hipotesis awal. | Satu proyek dan calon koordinator yang dapat diakses, dengan masalah berulang teramati. |
| DEC-002 | Uji organisasi koordinator sebagai pembeli dan petakan pengguna per peran. | Nama fungsi pemegang anggaran, bukti minat bayar dan persetujuan pilot terpisah. |
| DEC-003 | Batasi MVP pada satu alur utuh dan satu paket kerja dengan mitra dikenal. | Lingkup, daftar fitur ditunda dan bukti lulus pilot yang disetujui. |
| DEC-004 | Tunda angka harga dan kuota sampai unit layanan serta biaya diketahui. | Katalog, unit, biaya layanan dan pilihan produk/finance. |

## Produk, pemilik akses, Trust dan teknologi

[Spesifikasi dan rancangan terkait](../03-cross-cutting/access-data.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-005 | Mulai dengan pemeriksaan bukti bersumber dan ruang lingkup terbatas. | Checklist bukti, reviewer, konflik dan jalur banding. |
| DEC-006 | Pisahkan keanggotaan, mandat dan akses resource. Gunakan mandat berlingkup dan berversi. | Matriks pihak, aksi, pemberi mandat, pencabutan dan bukti. |
| DEC-007 | Periksa izin per objek, tujuan dan pemirsa, termasuk saat serah. | Kebijakan retensi, redaksi, ekspor dan pencabutan per jenis data. |
| DEC-008 | Tetapkan target setelah profil beban dan dampak gangguan tersedia. | Profil volume, uji pemulihan, kapasitas serta biaya. |
| DEC-009 | Pilih kanal dan integrasi dari alur pelanggan yang benar-benar dipakai. | Kebutuhan, akses sumber, penanggung jawab dan bukti hasil integrasi. |
| DEC-010 | Bagi kewenangan platform, para pihak dan finance per jenis tindakan. | Keputusan tanggung jawab, prosedur sengketa dan review yang relevan. |
| DEC-011 | Gunakan recovery berbukti dengan reviewer berbeda dari pemohon. | Checklist admin terakhir, batas tindakan darurat dan proses keberatan. |
| DEC-012 | Pisahkan masa berlaku kontak, undangan dan mandat. | Sumber waktu, batas, zona dan perlakuan saat tepat kedaluwarsa. |

## Capability, Opportunity dan pemilik kebutuhan

[Spesifikasi dan rancangan terkait](../02-features/03-opportunity.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-013 | Mulai dengan katalog terbatas sesuai segmen. | Daftar kategori, minimum profil, sinonim dan pemirsa. |
| DEC-014 | Catat kapasitas dalam unit, periode dan pool yang eksplisit. | Contoh overlap, konfirmasi pemilik dan aturan data usang. |
| DEC-015 | Pisahkan atribusi, konfirmasi dan izin penggunaan ulang. | Jenis bukti, pemberi persetujuan dan cakupan izin. |
| DEC-016 | Gunakan memenuhi, gagal, atau belum diketahui untuk kriteria wajib. | Contoh ekuivalensi bukti dan keputusan atas kriteria yang belum lengkap. |
| DEC-017 | Versikan tenggat dan perubahan kriteria. | Jam, izin perpanjangan dan dampak pada respons lama. |
| DEC-018 | Gunakan keputusan manusia dan alasan terlapor untuk preferensi atau seri. | Pihak pemutus, aturan konflik dan contoh handoff ke Join. |

## Wakil pihak kolaborasi dan pemilik kesepakatan

[Spesifikasi dan rancangan terkait](../02-features/05-agreement.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-019 | Aktifkan Join per pihak, paket dan versi setelah prasyarat sah. | Gate Agreement, keputusan pihak dan grant-ready yang terpisah. |
| DEC-020 | Cabut akses aksi saat efektif dan kelola handoff terpisah. | Kebijakan keluar, pengganti, izin historis dan pekerjaan tersisa. |
| DEC-021 | Buat versi kesepakatan efektif hanya setelah keputusan pihak yang diwajibkan. | Dokumen minimum, urutan otoritas, kuorum dan bukti. |
| DEC-022 | Catat kompensasi dan hak penggunaan sebagai ketentuan terpisah. | Dasar, unit, pemicu serta persetujuan pihak dan batas eksekusi. |
| DEC-023 | Gunakan analisis dampak untuk perubahan material dan kewajiban terbuka. | Perbandingan versi, pihak terdampak dan efektivitas. |

## Pemilik lingkup, pelaksana dan pemberi putusan

[Spesifikasi dan rancangan terkait](../04-delivery/mvp-detail.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-024 | Pisahkan tugas internal, hasil dan kiriman pada workspace. | Unit, pemilik penugasan, minimum done dan minimum submission. |
| DEC-025 | Beri akses per file/versi/tujuan dan gunakan templat yang telah disanitasi. | Aturan publikasi, retensi, ekspor dan pemeriksaan file. |
| DEC-026 | Pisahkan jadwal lokal, komitmen dan kesiapan dependensi. | Sumber versi, rumus progres dan aturan buka ulang. |
| DEC-027 | Tautkan pemeriksaan ke unit hasil, versi dan kriteria yang sah. | Manifest minimum, reviewer berwenang dan aturan konflik. |
| DEC-028 | Pisahkan klarifikasi, rework, penolakan, penerimaan dan siklus pengajuan ulang. | Otoritas, kondisi transisi, keberatan dan perlakuan parsial. |
| DEC-029 | Hitung keberhasilan per kolaborasi dan cek kewajiban sebelum penutupan. | Definisi BP-16, bukti penerimaan, izin penggunaan dan dasar close. |

## Pemilik proses dan teknologi

[Spesifikasi dan rancangan terkait](../02-features/08-orchestration.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-030 | Catat syarat kesiapan, jenis dependensi dan bukti sumber. | Pemilik edge, versi dan aturan kondisi alternatif. |
| DEC-031 | Gunakan jam dan ketentuan yang disepakati untuk penilaian SLA. | Kalender, pemicu eskalasi dan aturan penundaan. |
| DEC-032 | Gunakan koordinasi manual dahulu dan rekonsiliasi hasil belum pasti sebelum retry. | Daftar aksi berizin, persetujuan, kondisi jeda dan jejak tindakan. |

## Trust dan pemilik data

[Spesifikasi dan rancangan terkait](../02-features/09-trust.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-033 | Verifikasi bukti per jenis, versi dan ruang lingkup. | Metode, standing reviewer dan kondisi pemeriksaan ulang. |
| DEC-034 | Batasi ulasan pada pihak berhak dan sediakan koreksi serta banding. | Eligibility, masa rilis, konflik penilai dan perlakuan duplikasi. |
| DEC-035 | Bagikan ringkasan Trust sesuai izin dan tunda skor universal. | Basis pengungkapan, pilihan Passport dan metode yang dapat diuji. |

## Komersial dan Finance

[Spesifikasi dan rancangan terkait](../02-features/10-commercial.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-036 | Pisahkan pelanggan, pembayar, penerima layanan dan hak fitur. | Versi penawaran, unit, periode, kuota dan aturan perubahan. |
| DEC-037 | Pisahkan tagihan, kredit, alokasi, sengketa dan konfirmasi uang. | Sumber finance, dasar refund, batas nominal dan otoritas. |
| DEC-038 | Gunakan pemicu biaya yang terukur dan scope layanan yang eksplisit. | Bukti output, aturan alokasi biaya dan dasar fee. |

## Operasi, Identity, teknologi dan Finance

[Spesifikasi dan rancangan terkait](../02-features/11-platform-operations.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-039 | Tentukan satu pemilik kasus utama dan pisahkan jalur mutu, bug dan tagihan. | Kategori intake, penugasan, eskalasi dan syarat penutupan. |
| DEC-040 | Pisahkan dugaan, pembatasan, putusan, banding dan pemulihan. | Bukti, standing, reviewer, cakupan dan batas akses saat pemulihan. |
| DEC-041 | Bedakan effort aktual, estimasi dan belum diketahui. | Unit, aturan overlap, tarif dan basis alokasi. |

## Insights, produk dan pemilik sumber

[Spesifikasi dan rancangan terkait](../02-features/12-insights.md)

| ID | Rekomendasi untuk ditinjau | Bukti atau parameter minimum |
|---|---|---|
| DEC-042 | Versikan definisi metrik, kohor, cutoff dan koreksi. | Basis BP-16, sumber dan aturan jika cakupan parsial atau penyebut nol. |
| DEC-043 | Batasi graph dan pengungkapan per sumber, tujuan dan pemirsa. | Aturan edge, inferensi, penekanan informasi yang sensitif dan hak ekspor. |
| DEC-044 | Siapkan evaluasi dengan baseline dan tinjauan manusia. Terapkan AI sesuai fase 5. | Protokol, izin data, ukuran keberhasilan, biaya dan kriteria penghentian. |

## Contoh untuk meninjau keputusan operasi dan pelaporan

Contoh berikut membantu pemilik menjelaskan kebijakan pada kasus konkret. Semua kasus bersifat sintetis. Untuk setiap jawaban, catat pihak yang mengesahkan, ruang lingkup, tanggal berlaku, dan bagian yang masih perlu ditentukan. Kriteria pada kolom terakhir menunjukkan perilaku yang perlu ditinjau sesudah jawaban tersedia.

| Keputusan | Kasus yang perlu diputuskan | Informasi yang perlu tercatat dalam jawaban | Kriteria terkait |
|---|---|---|---|
| DEC-039 | B melaporkan satu unggahan gagal, sengketa mutu dan tagihan yang keliru. Petugas telah memperbaiki unggahan. | Siapa memegang kasus utama, siapa dapat menutup tiap tindak lanjut, serta bagaimana B melihat dua masalah yang masih terbuka. | AC-PLATFORM-OPERATIONS-007 dan AC-PLATFORM-OPERATIONS-010 |
| DEC-040 | Pembatasan telah diberlakukan dan pemohon mengajukan banding. Petugas yang tersedia ikut memutus perkara awal. | Pihak yang berwenang menunjuk penelaah lain, cara mencatat konflik dan tindakan yang masih berlaku selama penelaah belum tersedia. | AC-PLATFORM-OPERATIONS-027 dan AC-PLATFORM-OPERATIONS-032 |
| DEC-041 | Satu panggilan dukungan menangani dua tiket. Waktu aktif diketahui, tetapi biaya per unit waktu belum diketahui. | Satuan aktivitas, aturan alokasi untuk dua tiket, sumber tarif serta cara menampilkan biaya yang belum dapat dihitung. | AC-PLATFORM-OPERATIONS-049 dan AC-PLATFORM-OPERATIONS-050 |
| DEC-042 | Hasil wajib dibuka kembali setelah laporan periode sebelumnya terbit. | Waktu acuan penilaian, pihak yang mengesahkan koreksi serta cara pembaca membandingkan laporan lama dan versi yang dikoreksi. | AC-INSIGHTS-007 dan AC-INSIGHTS-012 |
| DEC-043 | Nama klien disembunyikan tetapi jumlah hubungan pada hasil filter dapat mengungkap siapa kliennya. | Pemirsa dan tujuan yang diizinkan, aturan pengungkapan untuk hitungan turunan, dan tindakan bila dasar pengungkapan belum tersedia. | AC-INSIGHTS-019 dan AC-INSIGHTS-022 |
| DEC-044 | Ada usulan menguji rekomendasi AI, tetapi izin penggunaan data dan ukuran keberhasilan belum ditetapkan. | Fase yang berlaku, pemilik protokol, data yang diizinkan, pembanding, kriteria mulai dan kondisi berhenti. Pisahkan keputusan persiapan dari izin menjalankan eksperimen. | AC-INSIGHTS-029, AC-INSIGHTS-030 dan AC-INSIGHTS-033 |

Rujukan perilaku tersedia di [spesifikasi operasi](../02-features/11-platform-operations.md) dan [spesifikasi Insights](../02-features/12-insights.md). Pertanyaan lengkap serta dampaknya terhadap implementasi tetap tercatat dalam [register keputusan](decisions.md).

## Menindaklanjuti jawaban

Setelah satu keputusan tercatat secara eksplisit, periksa versi efektif dan dampaknya terhadap aksi yang bergantung. Perbarui BR, FEAT, AC, akses, dan kontrak sumber yang terdampak. Perbarui cakupan DEL/Q di [matriks verifikasi](../04-delivery/release-verification.md). Pertahankan jejak revisi dan status keputusan yang belum dicakup. Kesiapan rilis memerlukan bukti eksekusi dan penilaian pilot sesuai fase.
