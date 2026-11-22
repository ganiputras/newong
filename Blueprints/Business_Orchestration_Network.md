# Blueprint Perusahaan

## Business Orchestration Network

## 1. Konsep dan Arah Perusahaan

Perusahaan membangun **Business Orchestration Network**, yaitu infrastruktur digital yang membantu perusahaan menemukan kemampuan, membentuk kolaborasi, dan mengoordinasikan pekerjaan bersama profesional, vendor, serta perusahaan lain.

Kemampuan yang diakses dapat berupa keahlian individu, layanan perusahaan, teknologi, kapasitas produksi, atau sumber daya operasional. Platform menghubungkan kemampuan tersebut dengan kebutuhan bisnis dan menyediakan alur kerja dari pencarian hingga hasil kolaborasi tercatat.

**Proposisi utama:** perusahaan dapat memperluas kemampuan organisasinya melalui jaringan mitra yang relevan, dengan pembagian kerja yang jelas dan pengalaman kolaborasi yang dapat ditelusuri.

Nilai produk dibangun melalui tiga hasil:

1. perusahaan menemukan pihak yang sesuai untuk kebutuhan tertentu;
2. para pihak membentuk kerja sama dengan ruang lingkup, peran, dan ketentuan yang jelas; dan
3. pekerjaan berjalan dengan koordinasi, persetujuan, serta pencatatan hasil yang konsisten.

### Siapa yang bisa memberi dan menerima pekerjaan?

Pada tingkat konsep, individu dan perusahaan dapat berperan sebagai pemberi maupun penerima pekerjaan.

| Pemberi pekerjaan | Penerima pekerjaan | Contoh pembuatan situs profil |
|---|---|---|
| Individu | Individu | Seorang pemilik usaha menugaskan pengembang web independen untuk membuat situs profil usahanya. |
| Individu | Perusahaan | Seorang pemilik usaha menugaskan perusahaan penyedia jasa pengembangan web untuk membuat situs profil usahanya. |
| Perusahaan | Individu | Sebuah organisasi menugaskan pengembang web independen untuk membuat situs profil organisasi. |
| Perusahaan | Perusahaan | Sebuah organisasi menugaskan perusahaan penyedia jasa pengembangan web untuk membuat situs profil organisasi. |

Pemberi pekerjaan membuat pekerjaan dan menjelaskan hasil yang dibutuhkan. Ia dapat menerbitkan peluang untuk menerima pengajuan atau mengundang penyedia. Penyedia dapat menyatakan tersedia menerima pekerjaan agar bisa ditemukan, dan dapat mengajukan diri pada peluang yang boleh ia akses. Ketersediaan penyedia dan status peluang menerima pengajuan adalah dua hal yang berbeda.

Setelah hasil, lingkup, dan tanggung jawab disepakati, kedua pihak memakai Newong untuk menjalankan pekerjaan yang sama sampai hasilnya diterima. Pekerjaan dapat dibagi menjadi beberapa tugas dengan pelaksana berbeda. Jika penerima pekerjaan adalah perusahaan, wakil yang bermandat menyetujui paket atas nama perusahaan. Perusahaan bertanggung jawab atas hasil dan dapat menugaskan anggota tim sebagai pelaksana. Dalam contoh pengembangan situs profil, pemberi pekerjaan menyediakan materi, pelaksana menyerahkan tautan situs, dan pemeriksa yang berwenang meminta perbaikan jika informasi kontak tidak sesuai. Setelah diperiksa kembali, pemeriksa mencatat penerimaan versi yang memenuhi kriteria.

Perusahaan koordinator tetap menjadi fokus pasar awal. Kombinasi yang masuk pilot dan perlakuannya dalam metrik utama mengikuti keputusan cakupan rilis. [Register keputusan pilot](00-governance/decisions.md#kombinasi-pemberi-dan-penerima-pekerjaan)

## 2. Visi, Misi, dan Prinsip Perusahaan

### Visi

Menjadi infrastruktur tepercaya tempat perusahaan mengakses kemampuan dan menjalankan pekerjaan bersama di luar batas organisasinya.

### Misi

Mempercepat proses menemukan mitra, memperjelas struktur kerja sama, dan meningkatkan koordinasi pekerjaan lintas organisasi.

### Prinsip

- **Berorientasi pada hasil:** fitur dinilai dari kontribusinya terhadap pekerjaan pelanggan.
- **Kepercayaan berbasis bukti:** identitas, kemampuan, dan kinerja mempunyai sumber serta konteks yang jelas.
- **Kolaborasi dengan kendali:** peserta memahami peran, tanggung jawab, hak akses, dan cara mengambil keputusan.
- **Nilai sejak proyek pertama:** pelanggan dapat mengundang mitra yang sudah dikenal sekaligus mencari mitra baru.
- **Pertumbuhan bertahap:** perluasan mengikuti kebutuhan dan hasil penggunaan yang terbukti.
- **Retensi melalui manfaat:** hubungan kerja, efisiensi, dan mutu layanan menjadi alasan pengguna bertahan.

## 3. Masalah yang Diselesaikan

Perusahaan berbasis proyek sering memerlukan kemampuan yang tidak tersedia atau tidak cukup kapasitasnya di dalam organisasi. Mereka harus mencari penyedia, menilai kecocokan, menyepakati kerja sama, mengelola pekerjaan, dan mengevaluasi hasil.

| Masalah | Dampak bagi pelanggan | Respons produk |
|---|---|---|
| Pencarian mengandalkan kontak pribadi dan kanal terpisah | Pilihan terbatas dan waktu pencarian sulit diprediksi | Profil kemampuan, peluang, dan pencarian terstruktur |
| Informasi kandidat tidak seragam | Sulit membandingkan pengalaman, kapasitas, serta ketersediaan | Kriteria kebutuhan dan bukti profil yang konsisten |
| Peran dan ruang lingkup tersebar di percakapan | Ketidakjelasan tanggung jawab dan perubahan pekerjaan | Struktur kolaborasi serta catatan persetujuan |
| Progres antarperusahaan tidak terlihat | Keterlambatan diketahui setelah mengganggu pekerjaan berikutnya | Ruang kerja bersama, dependensi, dan peringatan |
| Pengalaman proyek tidak tersimpan dengan baik | Evaluasi mitra berikutnya mengulang proses yang sama | Konfirmasi hasil dan catatan pengalaman dengan izin |

Validasi pelanggan perlu menentukan masalah yang paling sering terjadi dan paling besar dampaknya pada segmen awal.

## 4. Pelanggan, Pengguna, dan Pasar Awal

### Pelanggan utama

Perusahaan yang menjalankan proyek dengan keterlibatan rutin dari vendor, tenaga ahli, atau subkontraktor. Pembeli layanan adalah organisasi yang memperoleh manfaat dari pencarian dan koordinasi tersebut; pengguna sehari-hari dapat berasal dari beberapa perusahaan dalam satu proyek.

### Peran pengguna

| Peran | Tanggung jawab |
|---|---|
| Sponsor atau pengambil keputusan | Menyetujui anggaran, pemilihan mitra, dan ketentuan utama |
| Pemilik kebutuhan | Menentukan ruang lingkup, kualifikasi, dan kriteria seleksi |
| Koordinator proyek | Mengelola pelaksanaan, jadwal, dependensi, dan perubahan |
| Penyedia kemampuan | Menawarkan kapasitas dan menjalankan bagian pekerjaan yang disepakati |
| Administrator organisasi | Mengelola anggota, kewenangan, dan informasi organisasi |
| Operasi platform | Mendukung onboarding, pemeriksaan profil, dan mutu jaringan |

Satu pengguna dapat memiliki beberapa peran. Keanggotaan organisasi dan kewenangan mewakili perusahaan harus dibedakan dari akses ke proyek tertentu.

### Strategi pasar awal

Mulai dengan satu kombinasi **industri, jenis pekerjaan, dan wilayah**. Kandidat segmen meliputi proyek teknologi, konstruksi, acara dan kreatif, properti, atau operasi lapangan.

Segmen dipilih berdasarkan:

- kebutuhan kolaborasi yang berulang;
- hambatan pencarian atau koordinasi yang dirasakan pelanggan;
- akses ke perusahaan pemilik proyek dan penyedia yang relevan;
- siklus proyek yang memungkinkan hasil uji diamati;
- kesediaan mencoba serta membayar; dan
- biaya dukungan operasional yang dapat ditanggung bisnis.

## 5. Proposisi Nilai dan Posisi Produk

### Untuk perusahaan pemilik proyek

Menemukan kandidat yang relevan, menilai bukti kemampuan, menyepakati struktur kerja, dan memantau pelaksanaan bersama mitra dalam satu alur.

### Untuk penyedia jasa dan profesional

Menampilkan kemampuan serta kapasitas, memperoleh peluang yang sesuai, dan membangun pengalaman yang dapat dibagikan dengan kendali atas informasinya.

### Untuk kolaborasi yang sudah terbentuk

Mengundang vendor atau profesional yang telah dikenal, memperjelas tanggung jawab, dan menyimpan keputusan serta hasil kerja tanpa harus menunggu jaringan pencarian menjadi besar.

### Positioning

**Business Orchestration Network — infrastruktur untuk menemukan kemampuan dan mengoordinasikan kolaborasi bisnis.**

Produk menghubungkan pencarian dengan pelaksanaan. Integrasi dengan perangkat pelanggan dapat dikembangkan ketika mengurangi pekerjaan berulang dan memperbaiki visibilitas lintas pihak.

## 6. Arsitektur Produk: Empat Sistem Inti

| Sistem | Fungsi utama | Hasil yang dihasilkan |
|---|---|---|
| **Talent & Capability Network** | Menyajikan kemampuan, peluang, dan pencocokan profesional maupun perusahaan | Kandidat yang memenuhi kebutuhan dan dapat dievaluasi |
| **Join & Collaboration Layer** | Membentuk peserta, peran, ruang lingkup, dan kesepakatan kerja | Struktur kolaborasi yang disetujui |
| **Enterprise Operations System** | Mengelola tugas, hasil kerja, jadwal, dokumen, dan persetujuan | Pelaksanaan serta keputusan proyek yang dapat ditelusuri |
| **Intercompany Orchestrator** | Menghubungkan dependensi dan alur kerja antarorganisasi | Visibilitas dampak, peringatan, dan koordinasi lintas pihak |

Keempat sistem memakai fondasi yang sama: identitas organisasi dan profesional, pengelolaan akses, bukti pengalaman, serta **Trust & Reputation Layer**. Pencocokan menjadi bagian dari jaringan kemampuan; kepercayaan mendukung seluruh alur.

### 6.1 Talent & Capability Network

Profil organisasi memuat layanan, bidang usaha, lokasi, kapasitas, pengalaman, dan sertifikasi yang relevan. Profil profesional memuat keahlian, portofolio, pengalaman, ketersediaan, serta bukti kompetensi.

Peluang berisi kebutuhan dan kriteria seleksi: hasil yang diharapkan, keahlian, kapasitas, lokasi, jadwal, persyaratan, serta ketentuan komersial yang boleh dibagikan.

Pencocokan membedakan **syarat wajib** dari **preferensi**. Kandidat yang memenuhi syarat wajib dapat dibandingkan berdasarkan pengalaman relevan, ketersediaan, kapasitas, harga, dan bukti kerja. Pengguna dapat melihat alasan kandidat ditampilkan dan informasi yang belum tersedia.

### 6.2 Join & Collaboration Layer

Join menyediakan jalur untuk mengundang mitra yang dikenal atau menerima minat dari kandidat baru. Bergabungnya peserta mengikuti persetujuan dan kewenangan yang ditetapkan pemilik kolaborasi.

Produk mencatat siapa yang berpartisipasi, siapa mewakili organisasi, bagian pekerjaan yang diterima, dan ketentuan yang disetujui. Bentuk hubungan serta perjanjian para pihak perlu dinyatakan dalam kesepakatan yang sesuai dengan kerja sama tersebut.

### 6.3 Enterprise Operations System

Ruang kerja berisi peserta, peran, tugas, hasil kerja, jadwal, dokumen, diskusi, persetujuan, dan riwayat perubahan. Status pekerjaan dipisahkan dari status penerimaan hasil: pekerjaan yang ditandai selesai masih dapat menunggu pemeriksaan atau perbaikan.

Pola kerja yang berulang dapat dijadikan templat alur, SOP, dan indikator kinerja sesuai jenis proyek. Templat membantu peserta memulai dengan standar yang konsisten dan tetap memungkinkan penyesuaian yang disetujui.

### 6.4 Intercompany Orchestrator

Sistem menghubungkan aktivitas antarorganisasi berdasarkan dependensi yang disepakati. Ketika satu aktivitas terlambat, pihak yang terdampak memperoleh informasi tentang pekerjaan yang terhambat, penanggung jawab, dan tindak lanjutnya.

Perubahan jadwal dan tindakan otomatis mengikuti kewenangan serta aturan persetujuan. Kemampuan ini berkembang dari dependensi sederhana menuju alur kerja, SLA, integrasi, dan otomasi yang lebih luas.

## 7. Model Informasi dan Hubungan Bisnis

Objek utama yang perlu dipahami produk:

| Objek | Informasi pokok | Hubungan utama |
|---|---|---|
| Organisasi | Identitas, layanan, kapasitas, lokasi, anggota | Menjadi pemilik kebutuhan atau penyedia |
| Profesional | Keahlian, pengalaman, ketersediaan | Dapat menjadi anggota organisasi atau peserta independen |
| Kemampuan | Jenis layanan atau keahlian dan bukti pendukung | Ditawarkan penyedia dan diminta dalam peluang |
| Peluang | Kebutuhan, syarat, jadwal, proses seleksi | Menerima respons dan menghasilkan keputusan seleksi |
| Kolaborasi | Peserta, peran, ruang lingkup, ketentuan | Menghubungkan para pihak dalam pekerjaan bersama |
| Proyek | Tahapan, tugas, hasil kerja, dependensi | Menjalankan ruang lingkup kolaborasi |
| Bukti pengalaman | Hasil, sumber konfirmasi, konteks, izin | Mendukung evaluasi kemampuan dan reputasi |

Peta hubungan tersebut membentuk **Business Graph** dan **Capability Graph**. Nilainya berasal dari informasi yang akurat dan relevan, bukan semata jumlah relasi. Data proyek yang bersifat privat hanya digunakan sesuai izin serta tujuan yang ditetapkan.

## 8. Siklus Peluang dan Kolaborasi

### Peluang

**Draf → diterbitkan → seleksi → keputusan → ditutup.**

Pemberi pekerjaan dapat membuat kebutuhan dan menerbitkan peluang untuk menerima pengajuan dari pihak yang diizinkan. Penyedia dapat ditemukan melalui profil kemampuannya atau menyatakan minat pada peluang yang boleh diakses. Setelah seleksi, pihak yang berwenang mengesahkan pemilihan dan peran sesuai alur Join.

Peluang dapat ditutup karena kandidat dipilih, kebutuhan dibatalkan, atau kandidat yang sesuai belum ditemukan. Alasan penutupan dicatat untuk memperbaiki proses pencarian.

### Partisipasi melalui Join

**Diundang atau menyatakan minat → dievaluasi → disetujui → menerima peran dan ketentuan → aktif.**

Penerimaan undangan dapat dipercepat untuk mitra yang sudah dikenal, tetapi peran dan akses tetap harus disetujui. Penolakan, pengunduran diri, dan penggantian peserta juga tercatat.

### Kolaborasi

**Persiapan → aktif → pemeriksaan hasil → ditutup.**

Kolaborasi menjadi aktif setelah peserta yang diperlukan, penanggung jawab, ruang lingkup, kriteria penerimaan, dan ketentuan utama telah disetujui. Penambahan atau penggantian peserta yang mengubah tanggung jawab memerlukan persetujuan pihak yang terdampak.

Kolaborasi dapat melalui perbaikan hasil sebelum ditutup. Status ditunda, dibatalkan, atau dalam penyelesaian masalah mempunyai alasan, penanggung jawab, dan catatan keputusan.

Persetujuan akses proyek mengikuti keikutsertaan dan peran. Kandidat yang masih diseleksi hanya memperoleh informasi yang diperlukan untuk proses seleksi.

## 9. Struktur Kolaborasi dan Ketentuan Komersial

Setiap kolaborasi perlu memiliki:

- pemilik pekerjaan dan pihak koordinator, masing-masing dapat berupa individu atau organisasi, serta relasi pelanggan akhir bila relevan;
- organisasi serta profesional yang terlibat;
- ruang lingkup dan pembagian paket pekerjaan;
- penanggung jawab pelaksanaan dan pemberi persetujuan;
- hasil kerja serta kriteria penerimaan;
- jadwal, dependensi, dan batas respons;
- proses perubahan ruang lingkup;
- ketentuan penggunaan serta kepemilikan hasil kerja; dan
- kompensasi, pembayaran, serta cara menangani masalah.

### Pembagian tanggung jawab

Setiap hasil kerja mempunyai satu penanggung jawab utama dan pihak yang berwenang menerima hasil. Pelaksana dan pihak yang perlu dikonsultasikan dapat berjumlah lebih dari satu. Struktur ini mencegah tugas bersama kehilangan penanggung jawab.

### Model komersial proyek

Para pihak dapat memilih pembayaran berdasarkan hasil kerja, waktu, paket layanan, atau pembagian pendapatan. Jika memakai pembagian pendapatan, kesepakatan harus menjelaskan dasar perhitungan, biaya yang dikurangkan, waktu pelaporan, dan jadwal pembayaran.

Platform mencatat ketentuan yang disepakati. Fitur pembayaran dikembangkan ketika diperlukan dan didukung proses yang memadai. Penerimaan hasil kerja serta penyelesaian pembayaran tetap mempunyai status terpisah.

### Perubahan pekerjaan

Perubahan ruang lingkup, biaya, atau jadwal dicatat sebagai usulan. Usulan berlaku setelah disetujui pihak yang berwenang, dengan dampak pada hasil kerja dan dependensi yang dapat dilihat peserta terkait.

## 10. Kepercayaan dan Reputasi

### Trust Profile

Profil kepercayaan menyajikan beberapa jenis bukti secara terpisah:

- identitas organisasi atau profesional yang telah diperiksa;
- kemampuan dan sertifikasi dengan sumber yang jelas;
- pengalaman dengan konfirmasi pihak terkait;
- penyelesaian, kualitas, dan ketepatan waktu dalam konteks proyek; serta
- umpan balik dari peserta yang benar-benar terlibat.

Setiap bukti mempunyai sumber, tanggal, cakupan pemeriksaan, dan masa berlaku jika relevan. Klaim yang belum diperiksa tetap ditandai sebagai informasi dari pemilik profil.

### Catatan kinerja

Penilaian harus mempertimbangkan ruang lingkup, perubahan yang disetujui, dan hambatan yang berada di luar kendali peserta. Ulasan dapat diberi tanggapan dan diajukan untuk koreksi. Informasi masalah kerja sama memerlukan konteks serta proses penanganan yang jelas.

### Trust Score dan Trust Passport

Skor dapat dikembangkan setelah terdapat cukup bukti dan metodologi yang dapat dijelaskan. Sistem perlu menampilkan komponen skor, jumlah bukti, kebaruan data, serta keterbatasan penilaian. Ketiadaan riwayat diperlakukan sebagai bukti yang belum cukup.

Trust Passport dapat menjadi ringkasan bukti yang dibagikan oleh pemiliknya. Pembayaran untuk pemeriksaan profil tidak boleh membeli penilaian kinerja yang lebih tinggi.

## 11. Contoh Kolaborasi

Perusahaan A memperoleh proyek implementasi sistem untuk klien. Perusahaan B menyediakan teknologi, perusahaan C menyediakan tim implementasi, dan profesional D menangani keahlian keamanan tertentu.

1. A menetapkan ruang lingkup, hasil kerja, dan kriteria kebutuhan.
2. A mengundang B dan mencari C serta D melalui jaringan.
3. Para pihak menyepakati paket pekerjaan, ketentuan komersial, dan pemberi persetujuan.
4. Ruang kerja menghubungkan penyediaan teknologi, implementasi, dan pengujian keamanan.
5. Jika teknologi belum siap, koordinator melihat aktivitas implementasi yang terdampak dan mengatur tindak lanjut.
6. Hasil setiap paket diperiksa berdasarkan kriteria yang telah disepakati.
7. Setelah hasil diterima, pengalaman para pihak dicatat sesuai izin.

Contoh ini menunjukkan keterkaitan pencarian, Join, pengelolaan pekerjaan, dan orkestrasi dalam satu alur.

## 12. Model Operasional dan Tata Kelola

Tim platform menjalankan onboarding, bantuan menyusun kebutuhan, pencocokan awal, pemeriksaan profil, dukungan penggunaan, moderasi, serta pengukuran mutu jaringan.

Pada fase awal, proses tersebut dapat dibantu secara manual. Waktu dan biaya pelayanan dicatat supaya perusahaan mengetahui proses mana yang layak diotomatisasi.

### Hak akses dan data

- Informasi organisasi dipisahkan dari informasi proyek yang dibagikan.
- Akses diberikan sesuai organisasi, proyek, dan peran.
- Undangan baru menyertakan persetujuan atas akses yang diperlukan.
- Keputusan penting dan perubahan mempunyai riwayat yang dapat ditelusuri.
- Pemilik informasi dapat mengatur publikasi, memperbaiki data, dan mengekspor data yang menjadi haknya.
- Masa penyimpanan serta penggunaan ulang bukti kerja mengikuti tujuan dan persetujuan yang jelas.

### Penanganan masalah

Masalah penggunaan aplikasi ditangani tim dukungan. Masalah hasil atau ketentuan kerja ditangani para pihak dengan catatan dan jalur eskalasi yang disepakati. Laporan penyalahgunaan serta keberatan atas informasi profil mempunyai proses moderasi dan banding.

## 13. MVP dan Prioritas Produk

MVP menguji satu alur lengkap: **kebutuhan → kandidat atau undangan → Join → pekerjaan → penerimaan hasil → penggunaan kembali**.

| Prioritas | Kemampuan | Bukti nilai yang dicari |
|---|---|---|
| P1 | Profil dasar dan kategori kemampuan terbatas | Pelanggan dapat mengenali penyedia yang relevan |
| P1 | Peluang dengan kriteria dan pencarian sederhana | Kebutuhan menghasilkan kandidat yang dapat dievaluasi |
| P1 | Undangan mitra yang dikenal dan respons kandidat baru | Proyek dapat dimulai dengan supply yang tersedia |
| P1 | Persetujuan peserta, peran, dan ruang lingkup | Para pihak memahami apa yang dikerjakan dan siapa bertanggung jawab |
| P1 | Tugas, hasil kerja, dokumen, status, dan persetujuan sederhana | Pelaksanaan serta keputusan dapat ditelusuri |
| P1 | Konfirmasi hasil dan umpan balik berstruktur | Pengalaman kerja tercatat dengan konteks |
| P1 | Hak akses, sumber informasi, dan jalur koreksi dasar | Informasi dapat digunakan dengan kendali yang jelas |
| P1 | Dependensi sederhana dan serah terima dengan persetujuan | Peserta memahami kapan hasil pihak lain siap digunakan |
| P2 | Dependensi, perubahan, dan peringatan yang lebih lengkap | Koordinasi lintas pihak menjadi lebih mudah |
| P2 | Integrasi dan pemeriksaan profil lanjutan | Hambatan yang berulang dapat dikurangi |

Skor universal, pembayaran yang kompleks, dan rekomendasi AI menjadi pengembangan berikutnya sesuai kebutuhan serta kesiapan proses.

### Kriteria keberhasilan MVP

Pelanggan mampu menjalankan alur utama, memperoleh hasil yang dapat dikonfirmasi, dan menunjukkan alasan konkret untuk menggunakan layanan kembali. Tim juga perlu mengetahui bantuan manual yang masih diperlukan serta biaya pelayanan per organisasi atau proyek.

## 14. Model Pendapatan dan Ekonomi Bisnis

### Pendapatan utama

**Langganan organisasi** dibayar perusahaan koordinator untuk ruang kerja kolaborasi, administrasi, pelaporan, dan fitur jaringan yang memberikan manfaat berulang. Paket dapat dibedakan menurut kapasitas penggunaan serta fungsi yang diperlukan.

Peserta yang diundang dapat memperoleh akses terbatas ke proyek terkait agar kolaborasi mudah dimulai. Fitur berbayar tambahan ditawarkan ketika peserta memerlukan fungsi bagi organisasinya sendiri.

### Pendapatan tambahan

- layanan pencarian atau sourcing dengan cakupan serta hasil layanan yang jelas;
- pemeriksaan profil tambahan;
- implementasi dan pemeliharaan integrasi; serta
- layanan pengelolaan proyek ketika kapasitas dan tanggung jawab layanan telah ditetapkan.

Biaya keberhasilan atau transaksi diuji ketika peristiwa yang dikenai biaya dapat diukur. Ketentuan perlu menjelaskan pihak pembayar, pemicu biaya, pembatalan, dan pengembalian yang berlaku.

Layanan pembayaran atau keuangan merupakan arah pengembangan melalui mitra yang sesuai, mengikuti kelayakan bisnis dan kebutuhan pelanggan.

### Ekonomi yang perlu diukur

- pendapatan per organisasi atau proyek;
- biaya mendapatkan dan mengaktifkan pelanggan;
- biaya onboarding, dukungan, pemeriksaan, dan pencocokan;
- biaya layanan digital dan integrasi;
- margin kontribusi setelah biaya langsung;
- retensi pelanggan berbayar; serta
- waktu pengembalian biaya akuisisi berdasarkan margin kontribusi.

Pertumbuhan dinilai bersama biaya pelayanan. Layanan manual yang menghasilkan proyek perlu memiliki jalur menuju proses yang efisien atau pendapatan yang menutup biayanya.

## 15. Strategi Akuisisi dan Aktivasi

1. **Pilih segmen awal:** wawancarai pembeli dan penyedia, lalu tetapkan industri, jenis proyek, dan wilayah yang paling memungkinkan untuk dilayani.
2. **Rekrut perusahaan pemilik proyek:** gunakan kebutuhan nyata untuk membentuk permintaan awal.
3. **Undang jaringan yang sudah ada:** pelanggan membawa vendor dan profesional yang telah dikenal; tim melengkapi kekurangan kemampuan dengan penyedia baru.
4. **Dampingi proyek percontohan:** amati pencarian, persetujuan peserta, pelaksanaan, serta penerimaan hasil.
5. **Uji pembayaran:** tawarkan paket dengan manfaat jelas dan catat alasan pembelian atau penolakan.
6. **Perbaiki hambatan berulang:** kurangi biaya bantuan manual dan tingkatkan peluang proyek berikutnya berjalan lebih mandiri.
7. **Perluas secara terarah:** tambah kategori atau wilayah setelah kualitas layanan pada segmen awal terjaga.

Aktivasi berarti organisasi mulai menjalankan kolaborasi yang nyata. Jumlah pendaftaran belum menunjukkan penggunaan yang bernilai.

## 16. Metrik Keberhasilan

### North Star Metric

**Jumlah kolaborasi lintas pihak yang berhasil dalam periode pengukuran.**

Kolaborasi melibatkan sedikitnya dua organisasi atau satu organisasi dan profesional independen. Kolaborasi dihitung satu kali ketika ruang lingkup yang disepakati selesai dan hasil dikonfirmasi oleh pemberi persetujuan. Proyek batal atau hasil yang masih diperiksa dicatat terpisah. Proyek panjang memakai pencapaian tahapan sebagai indikator kemajuan tanpa menghitung satu proyek berulang kali sebagai kolaborasi selesai. Cakupan konsep juga mencakup pemberi dan penerima yang sama-sama individu. Penghitungan kombinasi tersebut dalam metrik utama masih perlu diputuskan bersama batas pilot.

### Metrik pendukung

| Metrik | Definisi dan kegunaan |
|---|---|
| Waktu menuju kandidat layak | Waktu dari peluang diterbitkan sampai kandidat memenuhi syarat wajib; baca bersama peluang yang belum mendapat kandidat |
| Tingkat kebutuhan memperoleh kandidat | Peluang yang mendapat kandidat layak dibanding peluang yang telah melewati periode pencarian |
| Tingkat respons | Undangan atau permintaan yang mendapat respons dalam periode yang ditetapkan |
| Tingkat mulai proyek | Peluang yang menghasilkan kolaborasi aktif dibanding peluang yang telah selesai proses seleksinya |
| Tingkat penyelesaian | Proporsi proyek yang hasilnya diterima pada kelompok proyek dengan periode mulai yang sama dan masa evaluasi yang telah berakhir; pembatalan dan proyek terlambat tetap masuk perhitungan |
| Penggunaan ulang | Organisasi yang memulai kolaborasi berikutnya dalam periode yang sesuai dengan siklus kebutuhannya |
| Retensi berbayar | Pelanggan berbayar yang melanjutkan layanan pada periode yang sama |
| Beban operasi | Waktu dukungan dan biaya langsung per organisasi atau proyek |
| Mutu jaringan | Kecukupan penyedia yang relevan, ketersediaan, dan respons pada segmen yang dilayani |

Baseline dan target ditetapkan sebelum perluasan berdasarkan hasil percontohan. Nilai transaksi hanya dilaporkan bila sumber pencatatannya dapat dijelaskan, dan dibedakan dari pendapatan platform.

## 17. Roadmap dan Gerbang Pengembangan

| Fase | Fokus | Hasil yang menjadi dasar untuk maju |
|---|---|---|
| 1. Validasi dan jaringan awal | Segmen, kebutuhan nyata, penyedia, serta uji layanan manual | Masalah berulang, pihak yang bersedia mencoba, dan kandidat yang dapat dilayani |
| 2. MVP kolaborasi | Profil, peluang, undangan, Join, ruang kerja, serta bukti hasil dasar | Kolaborasi selesai, penggunaan ulang terlihat, dan biaya pelayanan diketahui |
| 3. Mutu dan pendapatan | Verifikasi berjenjang, koreksi, pelaporan, dan paket berbayar | Informasi membantu seleksi, pelanggan membayar, dan mutu layanan konsisten |
| 4. Orkestrasi | Dependensi, peringatan, SLA, dan integrasi | Proses lintas pihak cukup stabil dan koordinasi dapat diperbaiki secara terukur |
| 5. Intelijen | Rekomendasi, analitik, dan otomasi terbatas | Data memadai, izin jelas, dan hasil rekomendasi dapat dievaluasi |

Identitas, hak akses, serta bukti informasi dasar tersedia sejak MVP. Tahap berikutnya memperdalam kualitasnya. Rekomendasi AI diuji terhadap pencarian atau proses yang sudah digunakan untuk memastikan ada peningkatan nyata.

### AI Business Orchestrator

Arah jangka panjangnya adalah asisten yang membantu menguraikan kebutuhan bisnis menjadi kemampuan yang diperlukan, paket pekerjaan, dependensi, dan rancangan rencana pelaksanaan. Asisten dapat merekomendasikan kandidat serta menyoroti kekurangan informasi. Pengguna meninjau rencana dan menyetujui keputusan yang memengaruhi peserta, biaya, atau pelaksanaan.

## 18. Flywheel dan Keunggulan Jangka Panjang

**Kebutuhan nyata → penyedia relevan → kolaborasi berhasil → bukti pengalaman dengan izin → pencarian dan koordinasi lebih baik → penggunaan ulang → kebutuhan baru.**

Keunggulan dapat dibangun melalui kerapatan jaringan pada segmen tertentu, kualitas pengalaman yang tercatat, keandalan operasi, dan alur kerja yang digunakan berulang.

Efek jaringan terlihat ketika peserta baru meningkatkan peluang kebutuhan terpenuhi atau meningkatkan manfaat bagi peserta yang sudah ada. Relasi dan data yang tidak aktif perlu dibedakan dari kapasitas yang benar-benar dapat digunakan.

Kemudahan ekspor, hak akses yang jelas, dan integrasi mendukung kepercayaan. Pengguna bertahan karena manfaat jaringan dan pekerjaan yang terbantu.

## 19. Organisasi dan Akuntabilitas

| Fungsi | Hasil yang menjadi tanggung jawab |
|---|---|
| Kepemimpinan dan produk | Fokus pasar, prioritas, dan keputusan pengembangan |
| Teknologi | Keandalan, keamanan akses, dan kemampuan sistem |
| Operasi jaringan | Onboarding, pencocokan, serta kualitas penyedia dan kebutuhan |
| Penjualan dan kemitraan | Akuisisi pelanggan, pendapatan, dan pertumbuhan jaringan yang relevan |
| Keberhasilan pelanggan | Aktivasi, penggunaan ulang, dan penyelesaian hambatan penggunaan |
| Keuangan dan dukungan legal | Ketentuan layanan, biaya, penagihan, serta dukungan kewajiban operasional |

Pada tahap awal fungsi dapat dirangkap, tetapi setiap hasil dan keputusan harus mempunyai pemilik yang jelas.

## 20. Risiko dan Keputusan Strategis

| Risiko atau asumsi | Bukti yang perlu dikumpulkan | Respons |
|---|---|---|
| Masalah pelanggan tidak cukup mendesak | Frekuensi kebutuhan, dampak, dan alasan mau mencoba | Persempit atau ubah masalah yang dilayani |
| Kandidat relevan terlalu sedikit | Permintaan yang tidak terpenuhi dan alasan ketidakcocokan | Fokus wilayah atau kategori; perkuat supply |
| Pengguna sulit memulai kerja bersama | Titik berhenti antara seleksi, Join, dan proyek aktif | Perjelas peran, ketentuan, undangan, serta onboarding |
| Nilai ruang kerja belum cukup kuat | Penggunaan saat pelaksanaan dan alasan kembali memakai kanal lain | Perbaiki alur yang penting atau integrasikan perangkat yang dipakai |
| Reputasi tidak akurat atau tidak adil | Koreksi, keberatan, dan bukti sumber | Perbaiki metodologi, moderasi, serta kontrol publikasi |
| Biaya pelayanan terlalu besar | Waktu dan biaya operasi per proyek | Sederhanakan proses, otomatisasi pola stabil, atau sesuaikan layanan |
| Pelanggan tidak bersedia membayar | Konversi berbayar dan alasan penolakan | Uji pembeli, paket, serta manfaat yang dikenai biaya |
| Informasi proyek dibagikan terlalu luas | Evaluasi akses dan laporan pengguna | Perbaiki batas proyek, kewenangan, serta persetujuan |

Keputusan awal yang harus diambil adalah segmen pertama, pembeli layanan, jenis pekerjaan, ruang lingkup MVP, dan model pendapatan utama. Keputusan berikutnya mengikuti bukti penggunaan serta ekonomi bisnis pada segmen tersebut.

**Deskripsi perusahaan:** platform yang membantu perusahaan menemukan kemampuan, membentuk kolaborasi, dan mengoordinasikan pekerjaan bersama dalam satu jaringan tepercaya.