# Bisnis — Identitas, organisasi, keanggotaan dan kewenangan

## Contoh alur bisnis

Seorang staf bekerja untuk A dan B. Saat hendak menyetujui pekerjaan B, ia harus bisa menjelaskan perusahaan yang diwakili, tindakan yang diizinkan dan paket yang sedang dibuka.

**Langkah kerja.** Cocokkan akun orang tersebut dengan keanggotaan aktif B. Periksa mandat persetujuan untuk B, lalu periksa izin atas paket. Bila salah satu syarat kurang, tunjukkan bagian yang perlu diminta kepada pengelola yang tepat.

**Hasil yang diperiksa.** Mintalah peninjau menelusuri tindakan melalui akun, organisasi, mandat dan izin paket. Beralih dari A ke B harus memicu penilaian ulang hak yang berlaku.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/01-identity.md).

| Metadata | Nilai |
|---|---|
| ID dokumen | BUS-IDENTITY |
| Status | review-ready untuk tinjauan bisnis; belum approved, belum spesifikasi implementasi |
| Tanggal | 31 Oktober 2026 |
| Sumber | [Blueprint utama](../Business_Orchestration_Network.md), BP-02, BP-04, BP-06 fondasi dan 6.2, BP-07, BP-08, BP-09, BP-10, BP-12, BP-13, BP-17, BP-19, BP-20 |
| Revisi sumber | blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; main saat pembacaan a5dd2cae27be9a7d00a2e186d364e3a4d2f7d2fe |
| Fase | P1: identitas, organisasi, anggota, kewenangan, batas akses, audit dan koreksi dasar |
| Dependensi | Join, kesepakatan, workspace, Trust, operasi platform, komersial; dokumen detail modul tersebut masih planned |
| Keputusan terbuka | [DEC-006, DEC-007, DEC-010, DEC-011, DEC-012](../00-governance/decisions.md) |
| Dokumen fitur | [SPEC-IDENTITY](../02-features/01-identity.md), tersedia 1 November 2026: 10 fitur dan 66 AC; review-ready, belum approved |

## 1. Tujuan dan batas proses

Menjamin setiap tindakan bisnis dapat dijawab dengan empat hal: siapa orangnya, organisasi mana yang diwakili bila ada, kewenangan apa yang dipakai, dan sumber daya mana yang boleh diakses. Organisasi pemilik proyek, vendor dan profesional memperoleh identitas yang bisa dipakai ulang tanpa membuka seluruh informasi satu sama lain.

Keberhasilan proses berarti pengguna yang berwenang dapat berkolaborasi, pengguna lain ditolak, dan perubahan kewenangan dapat ditelusuri. Pendaftaran akun bukan aktivasi pelanggan menurut BP-15 dan bukan bukti keberhasilan kolaborasi menurut BP-16.

Dalam cakupan: akun/persona profesional, organisasi, konteks bertindak, keanggotaan, undangan anggota, mandat organisasi, permintaan hak proyek, penghentian akses, koreksi dan riwayat. Pengelolaan keahlian masuk capability; bergabung dalam pekerjaan masuk Join; penetapan ruang lingkup dan pemberi penerimaan masuk agreement; akses rinci dokumen/tugas masuk workspace dan access-data. Identitas bukan sistem pembayaran, skor reputasi, atau bukti otomatis bahwa perjanjian sah.

### Asal ketentuan
- **B — ketentuan blueprint:** ringkasan kebutuhan yang dinyatakan di sumber.
- **U — usulan turunan:** rancangan untuk membuat kebutuhan dapat dijalankan; menunggu persetujuan pemilik.
- **A — asumsi kerja:** dipakai untuk contoh/dokumentasi, bukan fakta pelanggan.
Semua nama status, role operasional, prosedur bootstrap dan aturan teknis-konseptual di bawah merupakan U kecuali ditandai B. Tidak ada hasil wawancara atau validasi hukum/keamanan yang diklaim. B juga tetap memerlukan review spesifikasi turunannya.

## 2. Istilah dan objek bisnis

| Objek / istilah | Makna dan informasi minimum | Pemilik / batas |
|---|---|---|
| Akun pengguna | Identitas masuk seorang manusia; ID stabil, nama tampilan, kontak terkonfirmasi, status | Pengguna mengelola profil pribadi; autentikasi bukan verifikasi wewenang perusahaan |
| Persona profesional | Keahlian dan pengalaman yang dikaitkan ke pengguna | Dapat bertindak independen; tidak wajib membuat perusahaan fiktif |
| Organisasi | Identitas perusahaan/penyedia: ID, nama, lokasi, kontak, status operasional, metadata sumber klaim | Anggota berwenang mengelola; rincian profil kemampuan dikelola modul capability |
| Keanggotaan | Relasi akun–organisasi; ID, status, role administrasi, asal undangan, tanggal efektif | Bukan kontrak kerja atau bukti hak menandatangani |
| Undangan anggota | Permintaan masuk ke organisasi, target kontak, role yang ditawarkan, pengundang, status, masa berlaku | Terpisah dari undangan Join ke kolaborasi |
| Mandat organisasi | Kewenangan bisnis seseorang untuk tindakan tertentu mewakili organisasi; cakupan, pemberi, dasar/sumber, status dan masa berlaku bila ada | Bukan sekadar role admin; cakupan perlu dikonfirmasi pihak berwenang |
| Partisipasi kolaborasi | Organisasi atau profesional yang telah disetujui masuk suatu kerja sama | Milik Join; tidak menjadikan semua pegawainya anggota proyek |
| Penugasan peran proyek | Akun, proyek, pihak yang diwakili/independen, peran, hak yang disetujui, sumber persetujuan dan status | Milik Join/workspace; tidak otomatis berasal dari keanggotaan |
| Konteks bertindak | Pilihan akun saat melakukan aksi: pribadi, profesional independen, atau atas organisasi tertentu | Harus dicatat bersama aksi; pergantian konteks bukan penambahan hak |
| Pemeriksaan identitas | Bukti, sumber, pemeriksa, tanggal, cakupan, status pemeriksaan | Milik Trust; status aktif operasional tidak sama dengan telah diperiksa |

ID akun, organisasi, membership, mandat, dan partisipasi harus berbeda. Email/domain, kesamaan nama dan relasi graph tidak boleh menjadi pengganti keputusan otorisasi.

## 3. Aktor, pemilik proses dan kewenangan

| Aktor | Boleh dalam usulan P1 | Batas |
|---|---|---|
| Pengguna/profesional | Mengelola profil sendiri; menerima/menolak undangan; memilih konteks yang sah; meminta koreksi | Tidak dapat menyatakan diri mewakili organisasi lain tanpa proses kewenangan |
| Pemrakarsa organisasi | Membuat draf dan menjadi admin awal dengan cakupan penyiapan | Pembuatan organisasi belum memberi mandat menyetujui biaya, perjanjian atau hasil untuk organisasi |
| Administrator organisasi | Memperbarui informasi organisasi, mengundang/mengakhiri anggota, mengelola role admin sesuai kebijakan | Tidak otomatis membaca proyek privat, menyetujui penerimaan atau memberi mandat bisnis yang tidak dimilikinya |
| Pemberi mandat organisasi | Menetapkan/mencabut mandat dalam cakupan yang ia berwenang berikan | Dasar kewenangan awal harus tercatat; tidak boleh memperluas cakupannya sendiri |
| Sponsor/pemilik kebutuhan/koordinator/pemberi penerimaan | Bertindak pada peluang/kolaborasi/proyek sesuai mandat dan peran proyek | Nama jabatan saja tidak memberi hak; tiap otorisasi diperiksa sesuai tindakan |
| Pemilik akses proyek | Menyetujui penugasan dan perubahan akses proyek dalam kewenangannya | Tidak boleh menambah anggota perusahaan lain; perubahan tanggung jawab mengikuti persetujuan para pihak |
| Operasi platform | Mendampingi, memeriksa bukti sesuai prosedur, menangani klaim duplikat dan pemulihan admin | Tidak mengambil keputusan komersial/hasil atas nama peserta; akses bantuan harus dibatasi dan dicatat |

Pemilik proses bisnis di sisi pelanggan: administrator untuk keanggotaan; pemberi mandat untuk kewenangan organisasi; koordinator/pemilik akses untuk penugasan proyek. Pemilik proses platform: operasi jaringan untuk onboarding dan pemulihan, teknologi untuk penegakan akses. Nama penanggung jawab nyata belum ditetapkan.

Penerima manfaat: organisasi dan profesional memperoleh atribusi dan akses yang jelas; koordinator memperoleh pengurangan kesalahan undangan dan pergantian peserta. Pembayar mengikuti model organisasi koordinator BP-14; modul ini tidak menetapkan harga atau mewajibkan peserta undangan membeli paket.

## 4. Input, output, prasyarat dan batas akhir

| Proses | Pemicu / input | Prasyarat | Output / akhir |
|---|---|---|---|
| Identitas pribadi | Pengguna meminta akun, memasukkan kontak dan informasi minimum | Kontak dapat dikonfirmasi; pemeriksaan duplikat akun berjalan | Akun aktif atau tertunda/ditolak; persona profesional opsional |
| Penyiapan organisasi | Akun aktif meminta membuat organisasi; nama, lokasi, kontak, klaim sumber | Pengguna memahami ia membuat klaim, bukan memperoleh label verified | Draf, lalu organisasi aktif operasional dan admin penyiapan |
| Masuk organisasi | Admin mengirim undangan kepada orang tertentu dengan role yang jelas | Pengundang berwenang; target dan organisasi teridentifikasi | Undangan terminal atau membership aktif setelah penerimaan yang sah |
| Mandat | Pemberi sah mengusulkan kewenangan tertentu dan penerima menyetujuinya | Keanggotaan aktif pada organisasi yang diwakili (usulan DEC-006); sumber otoritas tercatat | Mandat aktif dalam cakupan atau ditolak; mandat awal dapat tertahan untuk pemeriksaan |
| Penugasan proyek | Join meminta penugasan seseorang mewakili pihak peserta atau independen | Partisipasi, peran, konteks dan akses disetujui sesuai BP-08 | Penugasan aktif hanya untuk cakupan yang disetujui; identity tidak mengaktifkan kolaborasi |
| Keluar/pencabutan | Anggota keluar, admin mengakhiri membership, pemberi mandat mencabut | Identitas pelaku dan otoritas diperiksa; dampak ditampilkan | Hak yang bergantung dihentikan, riwayat tetap, serah terima ditandai perlu tindakan |

Akhir proses identity tidak berarti pekerjaan selesai, hasil diterima atau pembayaran lunas.

## 5. Alur utama

### 5.1 Membentuk identitas dan organisasi
1. Pengguna mengonfirmasi kontak untuk akun. Jika akun sudah ada, arahkan ke pemulihan/akun tersebut tanpa membuat relasi perusahaan otomatis.
2. Pengguna membuat persona profesional jika diperlukan. Ia dapat memakai jalur independen.
3. Pemrakarsa mengisi draf organisasi. Sistem menampilkan kandidat organisasi mirip untuk diperiksa; nama/domain sama bukan dasar penggabungan otomatis.
4. Pemrakarsa mengonfirmasi informasi minimum dan sumber klaim. Organisasi menjadi aktif operasional dengan admin penyiapan.
5. Status pemeriksaan tetap belum diperiksa sampai proses Trust memberi hasil. Kewenangan bisnis awal diminta terpisah.
6. Jika pemrakarsa mengklaim dapat memberi mandat awal, operasi memeriksa dasar klaim melalui prosedur yang disetujui (DEC-006/011). Selama belum cukup, tindakan representasi yang membutuhkan mandat tidak boleh dilakukan; administrasi draf tetap dapat berjalan.
7. Pemberi mandat yang tercatat mengundang admin/anggota lain sesuai kebutuhan. Pemeriksaan berjenjang dapat dilakukan manual; tidak perlu skor universal.

### 5.2 Mengundang anggota dan memberi mandat
1. Admin memilih organisasi, kontak target dan role administrasi. Ringkasan menyatakan cakupan serta bahwa undangan anggota tidak membuka proyek.
2. Sistem mencatat undangan dan menyampaikan pemberitahuan minimum; kanal final mengikuti DEC-009.
3. Target masuk memakai akun yang kontaknya cocok dengan undangan. Orang berbeda tidak dapat menerima melalui tautan yang diteruskan.
4. Target meninjau organisasi, pengundang dan role; penerimaan membuat membership aktif. Penolakan tidak membuat membership aktif.
5. Bila dibutuhkan, pemberi mandat yang sah menetapkan jenis aksi, objek/cakupan, masa berlaku bila ada, dan sumber otoritas. Penerima menyetujui sebelum mandat aktif.
6. Perubahan cakupan yang memperluas mandat memerlukan persetujuan baru; role admin tidak mengubah mandat tersebut.
7. Setiap keputusan mencatat aktor, konteks, perubahan dan waktu.

### 5.3 Menghubungkan orang ke kerja sama
1. Organisasi atau profesional masuk proses Join; admin organisasi tidak dapat melewati proses ini.
2. Setelah pihak peserta disetujui, kandidat penugasan orang dan peran proyek disiapkan dengan informasi yang memang boleh dibagikan.
3. Untuk representasi organisasi, periksa membership dan mandat yang masih berlaku; profesional independen memakai identitasnya sendiri.
4. Pemilik akses proyek menyetujui penugasan dengan cakupan minimum, dan pihak terdampak menyetujui perubahan tanggung jawab bila ada.
5. Orang menerima peran/ketentuan terkait; akses aktif mengikuti keputusan Join. Status hanya kandidat memberi akses seleksi yang terbatas.
6. Tindakan proyek dievaluasi terhadap status saat itu dan konteks yang dipilih; tidak memakai hak organisasi lain atau mandat lama.
7. Hasil Join diteruskan ke workspace/agreement. Riwayat pihak yang diwakili disimpan agar perubahan pegawai tidak mengubah atribusi tindakan lampau.

### 5.4 Mengakhiri hubungan dan serah terima
1. Pelaku berwenang mengajukan keluar, penghentian atau pencabutan; sistem memperlihatkan tanggung jawab aktif dan admin pengganti yang diperlukan.
2. Jika akun diduga disalahgunakan, penangguhan pengaman dapat menghentikan akses segera melalui operasi berwenang; serah terima tidak menjadi alasan mempertahankan hak yang dicabut.
3. Saat membership berakhir, mandat dan akses representasi yang bergantung tidak lagi efektif. Akses independen lain tidak ikut dicabut jika dasarnya terpisah dan masih sah.
4. Koordinator menerima daftar tanggung jawab yang perlu dialihkan. Penanggung jawab yang tidak lagi eligible ditandai; jangan otomatis memindahkan penerimaan hasil atau menutup tugas.
5. Pengganti menerima peran melalui proses persetujuan; perubahan ruang lingkup/biaya/jadwal tetap milik agreement.
6. Orang yang kembali harus melalui undangan/persetujuan baru. Riwayat lama tidak mengaktifkan kembali hak sebelumnya.

## 6. Aturan bisnis

| ID | Ketentuan | Asal / sumber | Alasan, pengecualian dan otoritas |
|---|---|---|---|
| BR-IDENTITY-001 | Akun manusia, organisasi dan persona profesional mempunyai identitas terpisah. Satu orang dapat memiliki beberapa konteks dan peran. | B: BP-04, BP-07; ID terpisah U | Mencegah akun dianggap perusahaan; perubahan struktur perlu keputusan produk |
| BR-IDENTITY-002 | Membership organisasi, kewenangan representasi dan akses proyek diputuskan terpisah. | B: BP-04, BP-08, BP-12 | Tidak ada akses proyek otomatis untuk admin; akses eksplisit oleh pemilik akses |
| BR-IDENTITY-003 | Aksi atas nama perusahaan mencatat akun, organisasi, mandat/cakupan dan peran yang dipakai. | B: BP-06 §6.2, BP-09, BP-12; rincian U | Nama jabatan tidak cukup; kebijakan awal di DEC-006 |
| BR-IDENTITY-004 | Kontak terkonfirmasi menghubungkan undangan dengan penerima yang dimaksud, bukan membuktikan hubungan perusahaan. | U dari BP-02, BP-12 | Domain/email sama tidak memberi membership/mandat; koreksi target melalui undangan baru |
| BR-IDENTITY-005 | Organisasi aktif, akun aktif dan pemeriksaan identitas adalah status berbeda. Klaim belum diperiksa harus ditandai. | B: BP-10, BP-17 | Label verified tidak didapat karena mendaftar atau membeli paket |
| BR-IDENTITY-006 | Admin awal memiliki hak penyiapan; mandat bisnis awal membutuhkan sumber otoritas dan pemeriksaan yang tercatat. | U dari BP-04, BP-10, BP-12 | Bootstrap mencegah self-claim tanpa bukti; operasi hanya mengikuti kebijakan DEC-006/011 |
| BR-IDENTITY-007 | Undangan anggota harus memuat organisasi, pengundang, target, role dan cakupan. Membership aktif membutuhkan penerimaan sah. | U dari BP-04, BP-12 | Undangan Join bukan membership; role berisiko memakai otorisasi admin yang sesuai |
| BR-IDENTITY-008 | Undangan ditolak, dicabut atau kedaluwarsa tidak boleh mengaktifkan membership; penerimaan berulang tidak membuat membership ganda. | U dari BP-12 | Umur undangan DEC-012; admin menerbitkan undangan baru jika perlu |
| BR-IDENTITY-009 | Pemberi mandat hanya boleh memberi dalam cakupan otoritas yang masih berlaku; penerima tidak menyetujui perluasan wewenangnya sendiri. | U dari BP-04, BP-09, BP-12 | Bootstrap lewat proses 006; delegasi bertingkat belum otomatis di P1 |
| BR-IDENTITY-010 | Cakupan mandat yang dipakai harus cocok dengan aksi, organisasi dan bila dibatasi proyek; penerimaan mandat/perluasan tercatat. | U dari BP-06 §6.2, BP-08, BP-12 | Mandat proyek A tidak berlaku di B; produk/pemilik menyetujui daftar cakupan |
| BR-IDENTITY-011 | Kandidat seleksi hanya mendapat informasi seleksi; partisipasi dan peran proyek harus disetujui sebelum akses pelaksanaan. | B: BP-08, BP-12 | Jalur mitra dikenal boleh dipercepat tanpa menghapus persetujuan |
| BR-IDENTITY-012 | Akses dinilai dari status efektif saat tindakan, konteks dan grant yang relevan; organisasi berbeda tidak saling mewariskan hak. | U dari BP-04, BP-08, BP-12 | Akses tidak ditentukan hanya oleh halaman yang sedang terbuka |
| BR-IDENTITY-013 | Membership yang berakhir/ditangguhkan mematikan efektivitas mandat dan akses yang bergantung; aktivasi kembali tidak memulihkan grant lama otomatis. | U dari BP-08, BP-12 | Usulan membership aktif wajib untuk representasi; akses independen dievaluasi terpisah; DEC-006 |
| BR-IDENTITY-014 | Pencabutan hak tidak menghapus riwayat keputusan, kontrak atau hasil lampau, dan tidak menyelesaikan pekerjaan/pembayaran. | B: BP-09, BP-12; dampak pencabutan U | Atribusi historis dipertahankan sesuai kebijakan data DEC-007 |
| BR-IDENTITY-015 | Penggantian peserta/penanggung jawab yang mengubah tanggung jawab memerlukan persetujuan pihak terdampak. | B: BP-08, BP-09 | Serah terima bukan transfer hak diam-diam; koordinator mengelola keputusan |
| BR-IDENTITY-016 | Admin efektif terakhir tidak boleh menghapus hak administratifnya secara normal sebelum pengganti aktif, atau penutupan terkontrol. | U dari BP-12, BP-19 | Penangguhan pengaman tetap boleh; pemulihan melalui operasi berwenang, DEC-011 |
| BR-IDENTITY-017 | Nama/domain mirip menghasilkan kandidat pemeriksaan duplikat, bukan merge atau pengambilalihan otomatis. | U dari BP-02, BP-10, BP-12 | Sengketa identitas ditangani operasi dengan bukti dan jalur keberatan |
| BR-IDENTITY-018 | Admin organisasi dan operasi platform hanya mengakses informasi yang relevan untuk tugasnya; bantuan proyek membutuhkan dasar akses tersendiri. | B: BP-12; rincian U | Tidak ada hak superadmin bisnis universal dari role dukungan |
| BR-IDENTITY-019 | Keputusan penting/perubahan menyimpan pelaku, konteks, sumber otorisasi, objek, waktu, hasil dan alasan bila dibutuhkan. | B: BP-12; field U | Log tidak menyalin kredensial/rahasia atau membuka dokumen privat ke organisasi lain |
| BR-IDENTITY-020 | Publikasi, koreksi dan ekspor mengikuti kepemilikan/hak atas informasi; membership/admin bukan hak mengekspor semua data proyek. | B: BP-07, BP-12, BP-18 | Retensi, redaksi dan penghapusan rinci DEC-007; permintaan bukan penghapusan otomatis bukti pihak lain |
| BR-IDENTITY-021 | Profesional independen dapat berpartisipasi tanpa membership organisasi fiktif; identitas pihak dalam proyek tetap eksplisit. | B: BP-04, BP-07, BP-16 | Hak organisasi tempat ia juga bekerja tidak diwariskan ke peran independen |
| BR-IDENTITY-022 | Perubahan hak yang memakai versi lama atau otoritas yang sudah dicabut tidak berlaku; dua penerimaan/pencabutan bersaing menghasilkan satu hasil efektif yang dapat ditelusuri. | U dari BP-08, BP-12 | Pelaku meninjau keadaan terbaru; operasi tidak mengatasi konflik dengan menimpa riwayat |

## 7. Lifecycle terpisah

Nama status dan mekanisme berikut usulan desain. Semua transisi mencatat BR-019 dan memeriksa BR-012/022. Tidak boleh melakukan lompatan status yang tidak tercantum tanpa keputusan baru.

### 7.1 Akun
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Pengguna mendaftar kontak baru | pending-contact | Belum dapat bertindak dalam proyek |
| pending-contact | Pengguna membuktikan kontrol kontak | active | Dapat mengurus identitas dan menerima undangan yang cocok |
| active | Operasi berwenang menangguhkan dengan alasan | suspended | Semua aksi terautentikasi bisnis ditolak; akses pemulihan minimum terpisah |
| suspended | Operasi menyetujui pemulihan berbukti | active | Membership/mandat/grant lain tetap diperiksa; pencabutan terdahulu tidak dibatalkan |
| active/suspended | Pengguna mengajukan penutupan; dampak dan hak data ditinjau | closure-requested | Akses bisnis dihentikan dalam usulan P1; jalur pemulihan/permintaan tetap tersedia |
| closure-requested | Operasi menyelesaikan pengalihan admin dan pemeriksaan kebijakan | closed | Atribusi historis tidak hilang; retensi/penghapusan DEC-007 |

Permintaan penutupan admin terakhir masuk jalur pemulihan/serah terima, bukan menghapus organisasi tanpa pemeriksaan.

### 7.2 Organisasi (operasional, bukan hasil pemeriksaan)
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Pemrakarsa aktif membuat profil | draft | Hanya penyiapan dan pemeriksaan duplikat |
| draft | Admin awal menyelesaikan informasi minimum dan konfirmasi | active | Boleh mengelola keanggotaan; aksi representasi tetap butuh mandat |
| active | Operasi membatasi akibat klaim bermasalah dengan alasan | restricted | Hentikan aksi baru atas nama organisasi; akses historis yang diizinkan tetap terpisah |
| restricted | Operasi menyelesaikan pemeriksaan dan memulihkan | active | Hak dicabut tidak hidup kembali; batas pemeriksaan diperlihatkan |
| draft/active/restricted | Admin berwenang meminta arsip; tanggung jawab aktif diselesaikan/dialihkan dengan persetujuan | archived | Tidak menerima pekerjaan/anggota baru; riwayat sesuai akses historis |
| archived | Admin sah meminta pemulihan dan operasi meninjau | draft | Evaluasi ulang informasi/akses; tidak langsung menghidupkan proyek lama |

Pada restricted, pembacaan data historis dan langkah penyelesaian tanggung jawab hanya melalui akses yang secara eksplisit diizinkan; DEC-011 harus menetapkan kategori pembatasan sebelum implementasi.

### 7.3 Undangan anggota
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Admin sah menerbitkan untuk target/role | pending | Catat syarat, batas waktu menurut kebijakan dan pemberitahuan |
| pending | Target aktif menerima; undangan sah, role dan pengundang masih eligible | accepted | Buat/aktifkan satu membership; tidak membuat grant proyek |
| pending | Target menolak | declined | Tidak ada membership baru |
| pending | Admin sah mencabut | revoked | Tautan tidak berlaku |
| pending | Batas berlaku tercapai | expired | Tidak dapat diterima; batas numerik masih DEC-012 |

accepted/declined/revoked/expired terminal untuk undangan tersebut. Pengiriman ulang pesan pending tidak memperpanjang masa berlaku diam-diam; undangan pengganti memiliki ID baru dan mengakhiri pending lama. Jika membership sudah aktif, tampilkan hasil yang ada, jangan menambah membership kedua.

### 7.4 Membership
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Undangan diterima sah | active | Hak organisasi sesuai role; tidak ada grant proyek otomatis |
| active | Admin/operasi berwenang menangguhkan dengan alasan | suspended | Hak yang bergantung tidak efektif; tugas perlu ditinjau |
| suspended | Admin sah memulihkan dan anggota menegaskan kembali bila cakupan berubah | active | Mandat/grant yang dinonaktifkan perlu pemeriksaan/persetujuan baru |
| active/suspended | Anggota keluar atau admin sah mengakhiri; penjagaan admin terakhir berlaku | ended | Tanggal/alasan akhir; akses representasi dihentikan |

ended terminal; bergabung kembali membuat episode membership baru, bukan mengubah tanggal/riwayat episode lama.

### 7.5 Mandat organisasi
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Pemberi sah menawarkan cakupan dengan dasar | proposed | Tidak boleh dipakai mengambil keputusan bisnis |
| proposed | Penerima menerima; pemberi sah dan membership aktif | active | Berlaku sesuai cakupan dan batas waktu |
| proposed | Penerima menolak / pemberi membatalkan | declined/revoked | Tidak efektif |
| active | Pemberi sah mencabut atau dasar membership dicabut/ditangguhkan | revoked | Aksi berikutnya ditolak; riwayat tetap |
| active | Waktu berlaku selesai bila ada | expired | Perlu mandat baru |
| active | Cakupan perlu diperluas/diganti | active lama + proposed versi baru | Cakupan lama saja berlaku sampai pengganti disetujui; perubahan yang mengurangi hak dapat dilakukan lewat pencabutan dan mandat lebih sempit |

Proposed pengganti tidak boleh hidup sendiri setelah otoritas pemberi berakhir. Pemulihan akun/membership tidak membatalkan revoked/expired; mandat baru diperlukan. Kebijakan kelanjutan mandat ketika pemberinya berganti dibahas DEC-006; selama belum ditetapkan, usulan konservatif menandai mandat turunannya perlu tinjau dan menolak perluasan baru.

Lifecycle penugasan proyek didefinisikan di modul Join/workspace mendatang. Kontrak untuk modul tersebut: eligibility hilang -> akses yang bergantung tidak efektif dan handoff perlu tindakan; jangan mengubah seluruh kolaborasi menjadi selesai atau dibatalkan otomatis.

## 8. Matriks batas akses bisnis

| Informasi/aksi | Pengguna sendiri | Admin organisasi | Wakil bermandat | Peserta proyek | Operasi platform |
|---|---|---|---|---|---|
| Profil pribadi/kontak privat | Kelola sendiri | Hanya data anggota yang diperlukan | Tidak mendapat hak tambahan | Hanya informasi yang memang dibagikan | Minimum untuk kasus dukungan tercatat |
| Profil organisasi administratif | Sesuai membership/role | Kelola organisasi terkait | Hanya bila juga diberi hak kelola | Tidak otomatis | Koreksi melalui proses dan alasan |
| Daftar anggota/role organisasi | Terbatas sesuai role | Kelola organisasi terkait | Sesuai mandat yang relevan | Tidak otomatis melihat seluruh pegawai vendor | Sesuai kasus onboarding/pemulihan |
| Beri mandat | Tidak menyetujui klaim sendiri | Hanya jika juga punya otoritas pemberian | Hanya dalam cakupan yang boleh didelegasikan | Tidak otomatis | Pemeriksaan bootstrap; bukan menyetujui transaksi peserta |
| Dokumen/tugas privat proyek | Hanya jika grant proyek ada | Tidak otomatis | Mandat saja belum cukup | Sesuai grant, pihak dan sumber daya | Tidak otomatis dari role dukungan |
| Terima hasil/ubah biaya | Hanya bila penugasan relevan | Tidak otomatis | Butuh mandat cocok dan peran proyek | Butuh peran dan otorisasi yang sesuai | Tidak boleh atas nama peserta |
| Ekspor | Data yang menjadi haknya | Data organisasi yang boleh diekspor | Sesuai cakupan, bukan semua proyek | Sesuai hak atas data proyek | Kasus terotorisasi; catat audit |

Detail allow/deny per field dan data historis menjadi access-data.md. Tabel ini tidak memberikan hak baru kepada role yang kebijakannya belum disepakati.

## 9. Alur alternatif, kegagalan dan eskalasi

| Keadaan | Respons bisnis | Penanggung jawab / catatan |
|---|---|---|
| Target belum punya akun | Simpan undangan pending; sediakan onboarding sebelum menerima | Admin tidak membuat akun/menyetujui atas nama target |
| Kontak undangan salah/tautan diteruskan | Tolak penerimaan oleh akun tidak cocok; cabut undangan dan terbitkan untuk target benar | Admin; jangan mengungkap detail organisasi privat ke penerima salah |
| Undangan diterima setelah pengundang kehilangan hak | Tahan/tolak aktivasi; minta admin sah menerbitkan ulang | Evaluasi otoritas terbaru, bukan hanya saat dibuat |
| Dua admin mengubah role bersamaan | Satu perubahan berlaku sesuai versi; yang lain meninjau ulang keadaan terbaru | Tidak ada perubahan diam-diam atau grant ganda |
| Duplikat organisasi/klaim kepemilikan diperselisihkan | Tahan penggabungan/peralihan admin; operasi mengumpulkan bukti dan mencatat keputusan/keberatan | Jangan mengambil alih dari kesamaan domain; keputusan banding tercatat |
| Anggota keluar saat bertanggung jawab pada hasil | Cabut hak yang bergantung, tandai pengganti diperlukan, kirim pemberitahuan minimum | Koordinator menyiapkan pengganti dan persetujuan pihak terdampak |
| Admin terakhir tidak tersedia | Jalur pemulihan berbukti; jangan angkat admin dari permintaan email biasa | Operasi mengikuti DEC-011; detail bukti belum final |
| Pengguna bekerja untuk dua organisasi | Pilih konteks per tindakan; hak dan audit diperiksa terpisah | Tidak menampilkan data organisasi lain karena akun sama |
| Profesional berhenti di perusahaan tetapi masih bekerja independen | Peran representasi berakhir; akses independen sah dinilai terpisah | Perubahan pihak/komersial memerlukan agreement, bukan sekadar pindah konteks |
| Pemberitahuan gagal | Perubahan status yang telah sah tetap tersimpan; tampilkan hasil dan antrekan tindak lanjut | Pengiriman pesan bukan bukti persetujuan; hindari mengulang aksi pemberian hak |
| Permintaan koreksi nama/kontak | Verifikasi perubahan, catat riwayat, evaluasi pending invitation yang terdampak | Perubahan kontak bukan cara mengalihkan akun/mandat ke orang berbeda |
| Permintaan hapus akun atau bukti | Tangani melalui permintaan data dan evaluasi hak/retensi | Jangan menjanjikan hapus seluruh riwayat pihak lain; DEC-007 |

Sengketa identitas dan penyalahgunaan masuk operasi/moderasi, sengketa kualitas hasil atau pembayaran masuk mekanisme para pihak. Identitas yang diperselisihkan tidak otomatis membuktikan wanprestasi atau menurunkan skor.

## 10. Operasi manual, bukti dan audit

| Aktivitas | Manual pada P1 | Respons sistem yang dibutuhkan |
|---|---|---|
| Bootstrap kewenangan dan pemulihan | Operasi memeriksa dasar klaim dengan checklist yang disahkan; catat cakupan dan hasil | Simpan sumber, pemeriksa, waktu, keputusan, batas kewenangan dan alasan penolakan |
| Duplikat dan sengketa | Tinjau bukti, tanggapan dan banding | Tahan merge/pengambilalihan; jejak keputusan dan status terlihat pihak terkait |
| Undangan/membership/mandat | Pengguna/admin memutuskan sesuai kewenangan | Validasi target/status/cakupan; catat penerimaan dan pencabutan yang konsisten |
| Dampak pencabutan | Koordinator meninjau tanggung jawab dan memilih pengganti | Tolak akses yang tak sah, tampilkan daftar terdampak dan catat perubahan |
| Permintaan koreksi/ekspor | Operasi meninjau kasus pengecualian | Pemohon teridentifikasi, permintaan tercatat, hasil hanya untuk data yang menjadi haknya |

Audit minimum: ID aksi, aktor, konteks organisasi/independen, objek dan versi, otorisasi yang dievaluasi, keputusan berhasil/ditolak, waktu efektif, alasan bila diperlukan, sumber bukti/persetujuan, kasus dukungan bila ada. Bukan salinan bebas seluruh dokumen proyek. Visibilitas log mengikuti sumber data dan kebutuhan kasus; organisasi lain tidak mendapat log privat hanya karena berbagi proyek.

Pencatatan waktu kerja operasi mengukur beban onboarding, pemeriksaan dan pemulihan. Tidak ada SLA angka atau masa simpan yang sudah diputuskan.

## 11. Metrik dan risiko

| Metrik usulan | Definisi / sumber | Batas interpretasi |
|---|---|---|
| Konversi undangan anggota | Undangan accepted / undangan yang telah melewati jendela evaluasi pada kohor dibuat yang sama; dari lifecycle undangan | Sertakan declined, revoked, expired; pending belum matang dilaporkan terpisah. Jendela belum dipilih |
| Waktu penerimaan | Waktu accepted dikurangi created untuk accepted; median dan distribusi; pending belum diterima juga dihitung jumlah/umurnya | Jangan hanya melaporkan penerimaan cepat |
| Beban onboarding | Total menit dukungan onboarding/organisasi yang didampingi dalam periode; catatan operasi | Bukan aktivasi proyek; baca bersama jumlah kasus dan biaya |
| Beban pemulihan | Jumlah kasus pemulihan admin, penyebab, waktu penyelesaian dan backlog terbuka | Tidak menargetkan angka tanpa baseline |
| Kegagalan akses | Jumlah aksi ditolak per alasan/konteks dari audit; keluhan akses sah terpisah | Tinggi tidak otomatis serangan atau kegagalan produk |
| Handoff tertunda | Tanggung jawab yang belum punya pengganti eligible setelah pencabutan / seluruh tanggung jawab terdampak | Tidak dianggap pekerjaan selesai; sumber Join/workspace mendatang |

Risiko utama: admin disamakan dengan wakil hukum; akun multi-organisasi membocorkan data; undangan yang diteruskan mengambil alih anggota; hak lama bertahan saat orang keluar; organisasi duplikat disatukan salah; pemulihan admin menjadi pengambilalihan; riwayat dihapus demi permintaan satu pihak. Mitigasi bersumber pada BR-002–022. Kemampuan sistem menjalankan mitigasi belum diuji karena aplikasi belum dibangun.

## 12. Contoh bisnis dan skenario peninjauan

Contoh A/B/C/D mengikuti BP-11, sebagai ilustrasi proyek teknologi (A), bukan segmen yang telah dipilih. A pemilik proyek, B penyedia teknologi, C implementasi, D profesional keamanan independen.

| ID skenario bisnis | Given | When | Then / aturan yang diperiksa |
|---|---|---|---|
| SC-IDENTITY-001 | Admin B mengelola anggota tanpa grant proyek A | Ia meminta membaca dokumen privat proyek A | Ditolak; membership/admin tidak memberi akses proyek (002, 018) |
| SC-IDENTITY-002 | Akun X punya kontak berbeda dari target undangan C | X membuka tautan yang diteruskan dan menerima | Tidak ada membership aktif dan tidak ada proyek terbuka (004, 007, 008) |
| SC-IDENTITY-003 | Wakil B bermandat proyek A; ia juga anggota C | Ia memilih konteks C untuk menerima hasil atas nama B | Ditolak karena konteks/mandat tidak cocok (003, 010, 012) |
| SC-IDENTITY-004 | D telah disetujui Join sebagai independen | D menerima peran keamanan yang sah | Tidak perlu organisasi fiktif; akses terbatas proyek itu (011, 021) |
| SC-IDENTITY-005 | Pegawai C bertanggung jawab atas paket implementasi | Membership diakhiri | Akses representasi tak efektif; riwayat tetap, koordinator perlu pengganti, tugas tidak selesai otomatis (013–015) |
| SC-IDENTITY-006 | Admin terakhir C ingin keluar | Tidak ada admin pengganti aktif | Pengakhiran normal ditahan; jalur serah terima/pemulihan tersedia; penangguhan pengaman tetap mungkin (016) |
| SC-IDENTITY-007 | Undangan pending sah hanya sebelum kedaluwarsa | Penerimaan datang sesudah batas atau sesudah dicabut | Ditolak; membership tidak dibuat (008, 022) |
| SC-IDENTITY-008 | Membership dan mandat lama telah dicabut | Akun/membership dipulihkan | Mandat/grant lama tidak otomatis aktif; keputusan baru diperlukan (013) |
| SC-IDENTITY-009 | Organisasi bernama sama telah ada | Pemrakarsa membuat profil dengan domain mirip | Perlu pemeriksaan, tidak merge/takeover atau verified otomatis (005, 006, 017) |
| SC-IDENTITY-010 | Dua aksi bersaing: terima undangan dan cabut | Pencabutan lebih dahulu berlaku | Penerimaan versi lama ditolak; satu hasil efektif dan audit tetap tersedia (008, 022) |

Ini skenario bisnis, bukan hasil pengujian aplikasi. Turunan fitur dan 66 AC formal kini tersedia pada [SPEC-IDENTITY](../02-features/01-identity.md); seluruh AC belum dieksekusi.

## 13. Turunan fitur dan kontrak lintas modul

ID FEAT berikut telah dirinci dalam [SPEC-IDENTITY](../02-features/01-identity.md). Seluruhnya review-ready sebagai draf spesifikasi; belum approved/diimplementasikan. Tabel ini mempertahankan ID sesi 1. C-01–C-08 dan AC bersama pada spesifikasi berlaku lintas fitur.

| ID rencana | Paket fitur sesi 2 | BR yang harus dicakup |
|---|---|---|
| FEAT-IDENTITY-001 | Akun, kontak, persona dan pemulihan/penutupan | 001, 004, 005, 014, 016, 020, 021 |
| FEAT-IDENTITY-002 | Draf organisasi, duplikat dan status pemeriksaan | 001, 005, 006, 017, 022 |
| FEAT-IDENTITY-003 | Undangan dan penerimaan keanggotaan | 004, 007, 008, 022 |
| FEAT-IDENTITY-004 | Pengelolaan role dan lifecycle membership | 002, 013, 014, 016, 022 |
| FEAT-IDENTITY-005 | Bootstrap, pemberian, penerimaan dan pencabutan mandat | 003, 006, 009, 010, 013, 022 |
| FEAT-IDENTITY-006 | Pemilihan konteks dan pemeriksaan kewenangan tindakan | 002, 003, 010, 011, 012, 018, 021 |
| FEAT-IDENTITY-007 | Dampak pencabutan dan handoff penugasan | 013, 014, 015, 016 |
| FEAT-IDENTITY-008 | Koreksi, sengketa, pemulihan admin dan batas bantuan | 006, 016, 017, 018, 020 |
| FEAT-IDENTITY-009 | Audit dan riwayat persetujuan/hak | 003, 014, 019, 020, 022 |
| FEAT-IDENTITY-010 | Pembatasan/arsip organisasi dan permintaan hak data | 005, 012, 014, 018, 020 |

Kontrak modul mendatang:
- **Capability/Trust:** gunakan identitas stabil; klaim dan pemeriksaan terpisah; tidak menyalin akses privat ke profil publik.
- **Opportunity/Join:** undangan pekerjaan tidak menambah membership; target pihak dan orang berbeda; hanya informasi seleksi sebelum persetujuan.
- **Agreement/Acceptance:** pemberi penerimaan dan perubahan komersial memerlukan otoritas sesuai cakupan; pergantian orang tidak mengubah persetujuan historis.
- **Workspace/Orchestrator:** periksa hak efektif untuk setiap aksi; tampilkan tanggung jawab terdampak pencabutan; jangan menjadwal ulang atau mengesahkan hasil otomatis.
- **Commercial:** entitlement paket tidak menciptakan mandat atau akses data; peserta undangan tetap mengikuti akses terbatas BP-14.
- **Operations/Insights:** bantuan membutuhkan dasar akses, waktu manual dicatat, metrik pendaftaran bukan kolaborasi berhasil.
- **Access-data/Domain-model:** gunakan objek/lifecycle terpisah dan rincikan field, visibilitas, histori, batas tenant dan keputusan retensi sebelum implementasi.

## 14. Keputusan dan batas kesiapan

DEC-006 memblokir finalisasi siapa yang dapat menetapkan mandat awal, cakupan, dan delegasi. Rekomendasi: membership aktif untuk representasi, admin administrasi terpisah dari otoritas bisnis, pemeriksaan mandat awal dengan sumber dan keputusan tercatat. Ini usulan, belum disahkan.

DEC-011 memblokir kebijakan pemulihan admin, sengketa organisasi dan pembatasan darurat. Rekomendasi: prosedur berbukti, reviewer terpisah dari pemohon, alasan dan jalur keberatan, tanpa mengangkat diri sendiri hanya dari tautan email.

DEC-012 memblokir angka masa undangan/mandat dan perincian kanal kontak. Rekomendasi: configurable, waktu efektif eksplisit, tanpa perpanjangan diam-diam. Nilai numerik belum ditetapkan.

DEC-007/010 tetap menentukan retensi, ekspor, kewajiban dan batas tanggung jawab. Dokumen ini cukup untuk menurunkan spesifikasi fitur dengan penandaan asumsi; belum cukup mengesahkan implementasi otorisasi produksi atau klaim pemeriksaan legal. Keputusan pemilik dapat mengubah usulan dan perlu dicatat beserta dampaknya.


## Pembaruan rujukan sesi 2 — 1 November 2026
Spesifikasi aplikasi telah tersedia, tanpa mengubah 22 aturan bisnis atau mengesahkan keputusan yang OPEN. FEAT-IDENTITY-002 kini secara eksplisit merujuk BR-IDENTITY-022 untuk konflik versi profil; ini penelusuran aturan yang sudah ada, bukan perluasan arah bisnis. Sumber dan tanggal pada metadata awal tetap menggambarkan penulisan bisnis sesi 1; spesifikasi fitur mencatat snapshot sumber sesi 2 sendiri.

## Pendalaman31 —17 November2026
[Review mandat/pemulihan/batas akses/66 AC](../00-governance/reviews/31-identity.md) kini memuat66 varian fixture per-AC,8 kelompok race dan4 isu policy dalam DEC006/007/010/011/012 yang tetap OPEN.22 BR sumber dan10 skenario bisnis tidak diubah atau disahkan ulang.

Perincian gate source: actor/account/context/party, mandate grantor lineage/scope/accepted version/current validity, resource-action-purpose rights, source revisions dan effect certainty. Membership/admin/paid/support bukan grant; source-effective tidak menunggu projection. Aksi sah historis tidak dihapus oleh revoke sesudahnya; aksi stale sesudah revoke ditahan.

Isu produksi penting: grantor kehilangan authority sesudah mandate sudah active belum memiliki policy lineage final; request closure last-admin tidak boleh menjadi bypass invariant effective-admin lewat account-state gate yang kontradiktif. Rekomendasi/gap ada pada review, bukan kebijakan baru dipaksakan. Account closure-requested berbeda final end; project handoff berbeda successor admin. Minimum policy/source unknown menahan aksi bergantung. Data history/redaction/retention/current rights tetap DEC007/010/011, tanpa erase semua histori pihak lain atau restore terminal grants.

Status pendalaman draf, bukan app test/approval/legal/security/customer validation. Semua66 AC tetap belum dieksekusi; berikutnya32 Capability setelah checkpoint.
