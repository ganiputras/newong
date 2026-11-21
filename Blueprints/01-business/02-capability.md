# Bisnis — Profil dan jaringan kemampuan

## Contoh alur bisnis

B menawarkan jasa integrasi. A ingin tahu apa yang dapat diserahkan B dan apakah tenaga yang diperlukan tersedia pada minggu proyek.

**Langkah kerja.** B mencatat hasil layanan, kapasitas pada periode yang diminta dan bukti pengalaman yang boleh dilihat A. Jika dua tawaran memakai tenaga yang sama, koordinator meminta konfirmasi kapasitas.

**Hasil yang diperiksa.** A dapat membawa versi penawaran ke tahap seleksi. Informasi yang masih berupa klaim atau perlu dikonfirmasi tetap terlihat agar A dapat menindaklanjutinya.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/02-capability.md).

| Metadata | Nilai |
|---|---|
| ID dokumen | BUS-CAPABILITY |
| Status | review-ready sebagai draf bisnis; belum approved, belum spesifikasi fitur/hasil implementasi |
| Tanggal | 2 November 2026 |
| Sumber | [Blueprint utama](../Business_Orchestration_Network.md), terutama BP-02, BP-03, BP-04, BP-05, BP-06 §6.1, BP-07, BP-08, BP-09, BP-10, BP-12, BP-13, BP-14, BP-16, BP-17, BP-18, BP-19, BP-20 |
| Revisi blueprint | blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot repo saat membaca | main b6066679bcdd73b0c55d4735fed6a3f8b43e9178 |
| Sumber lintas modul | [BUS-IDENTITY](01-identity.md), blob eda8b4d0e0a697cc494288e6b81e4570e204a34d; [SPEC-IDENTITY](../02-features/01-identity.md), blob 7bb099d302d336a218be842dc1b1234da55b1620 |
| Fase | P1 profil dasar, kategori terbatas, kapasitas/ketersediaan, bukti dan izin dasar; penilaian/otomasi lanjutan mengikuti BP-13/17 |
| Dependensi planned | Opportunity, Join, Agreement, Acceptance, Trust, operasi platform, insights; domain-model/access-data dan integrasi |
| Pertanyaan terbuka | [DEC-001, DEC-003, DEC-005–011, DEC-013–015](../00-governance/decisions.md) |
| Hasil sesi | 26 BR, 14 skenario bisnis dan 10 paket turunan fitur planned |
| Dokumen fitur | [SPEC-CAPABILITY](../02-features/02-capability.md), tersedia 3 November 2026: 10 fitur dan 46 AC; review-ready, belum approved/diuji |

## 1. Tujuan, nilai dan batas

Membuat penyedia dapat menjelaskan **apa yang mampu dikerjakan, oleh pihak mana, dalam lingkup apa, kapan tersedia, berapa kapasitas yang dinyatakan, dan bukti apa yang boleh dinilai**. Pembeli memperoleh informasi yang dapat dibandingkan dengan konteks, bukan daftar nama tanpa penjelasan.

Penyedia dapat berupa perusahaan yang menawarkan layanan, teknologi, kapasitas produksi/sumber daya operasional, atau profesional independen yang menawarkan keahlian. Data kemampuan tidak dibatasi menjadi lowongan kerja/CV. Profesional juga dapat menjadi anggota organisasi, tetapi penawaran pribadinya tetap berbeda dari penawaran organisasi.

Manfaat langsung:
- Pemilik kebutuhan dapat menyusun kandidat berdasarkan atribut dan bukti yang relevan.
- Penyedia mengendalikan klaim, periode ketersediaan dan informasi yang dibagikan.
- Koordinator dapat menemukan ketidakpastian kapasitas sebelum menetapkan kerja sama.
- Operasi platform mengetahui kategori/supply yang kurang dan biaya bantuan yang masih diperlukan.

Batas modul ini adalah profil, penawaran, kapasitas/ketersediaan yang dinyatakan, portofolio/sertifikasi, rujukan pemeriksaan, publikasi/izin, dan handoff discovery. Penetapan syarat wajib/preferensi/ranking berada di Opportunity; komitmen dan reservasi pekerjaan di Join/Agreement; hasil diterima di Acceptance; keputusan verifikasi/reputasi di Trust; pembayaran di Commercial. Mengubah profil tidak boleh menggantikan persetujuan perubahan proyek.

### Asal ketentuan
**B** adalah kebutuhan yang dinyatakan blueprint. **U** adalah detail proses/aturan turunan yang diusulkan dan belum disahkan. **A** adalah contoh/asumsi untuk peninjauan. Nama field, status, unit ilustrasi, model pool dan bentuk izin di bawah adalah U kecuali disebut B. Tidak ada wawancara, benchmark, validasi pasar atau klaim kepatuhan/verifikasi legal yang dilakukan.

## 2. Aktor, kewenangan dan pemilik proses

| Aktor | Peran bisnis | Hak / batas |
|---|---|---|
| Profesional independen | Menyatakan kemampuan dan pengalaman sendiri | Akun active mengelola persona miliknya; tidak otomatis memiliki hak atas bukti proyek perusahaan |
| Editor profil organisasi | Memelihara penawaran, kategori dan kapasitas perusahaan | Harus memiliki hak edit/publish pada organisasi yang aktif sesuai identity. Keanggotaan saja tidak cukup; administrasi bukan mandat menyepakati kontrak |
| Penanggung jawab kapasitas | Mengonfirmasi kapasitas/periode dan sumber data organisasi | Cakupan konfirmasi tercatat; tidak boleh menjanjikan tenaga pihak lain tanpa dasar. Peran/cakupan final DEC-006/014 |
| Pemilik kebutuhan | Menilai kemampuan terhadap kebutuhan | Hanya melihat data yang dipublikasikan/diizinkan untuknya; syarat seleksi tetap milik Opportunity |
| Pemilik informasi / pihak pemberi izin | Menentukan pemakaian bukti, identitas klien, berkas dan relasi | Dapat berbeda dari editor/pelaksana; siapa yang diperlukan mengikuti objek/perjanjian/kebijakan DEC-007/015 |
| Pihak pengonfirmasi pengalaman | Mengonfirmasi keterlibatan/hasil tertentu | Identitas dan keterlibatannya diperiksa; konfirmasi terbatas cakupannya, bukan endorse seluruh bisnis |
| Reviewer Trust / operasi kasus | Memeriksa bukti/atribusi, koreksi dan laporan | Ditugaskan, akses minimum, sumber dan keputusan tercatat; tidak mengambil alih pemilik kontrak atau membuat klaim legal universal |
| Pengelola katalog / operasi jaringan | Menjaga kategori, sinonim, mutu data dan kecukupan supply | Tidak membuat bukti menjadi verified atau mengubah klaim pemilik tanpa jejak/dasar |
| Koordinator proyek | Menangani perubahan kemampuan yang berdampak pada pekerjaan aktif | Perlu grant/peran proyek; daftar pegawai/proyek lain tidak terbuka dari profil |

Pemilik proses pelanggan: pemilik profil dan penanggung jawab kapasitas. Pemilik proses platform: produk/operasi jaringan untuk katalog dan onboarding, Trust/operasi kasus untuk pemeriksaan/koreksi, teknologi untuk akses dan konsistensi. Nama orang/fungsi yang merangkap belum ditetapkan; keputusan tetap perlu pemilik yang jelas sesuai BP-19.

Pembayar mengikuti BP-14 (langganan organisasi koordinator, layanan tambahan sesuai kebutuhan), bukan otomatis semua profesional. Memeriksa/membayar profil tidak membeli reputasi lebih tinggi atau hak membaca bukti privat. Harga paket dan syarat komersial masih terbuka.

## 3. Istilah, objek dan informasi pokok

| Objek | Informasi minimum konseptual | Pemilik / pembeda |
|---|---|---|
| Profil penyedia | provider_party_id, tipe organisasi/profesional, identitas dasar, lokasi/metode layanan dan informasi kontak yang boleh ditampilkan | Identitas stabil dari identity; lokasi bukan otorisasi dan nama sama tidak berarti pihak sama |
| Penawaran kemampuan | offering_id, provider_party_id, versi, kategori, deskripsi hasil/lingkup, batas layanan, status publikasi dan pemirsa | Bisa beberapa penawaran pada satu penyedia; kategori tidak membuktikan kecocokan semua proyek |
| Kategori | category_id, definisi, sinonim/relasi, versi dan status katalog | Katalog P1 terbatas; bahasa/sinonim bebas tidak menciptakan ekuivalensi kompetensi otomatis |
| Pernyataan kapasitas | Jumlah/rentang, unit, periode, pool bila diketahui, sumber, penanggung jawab dan confirmed_at | Deklarasi supply, bukan janji/reservasi; satuan harus dapat dipahami pembeli |
| Ketersediaan | Periode, metode/lokasi layanan, available/limited/unavailable/unknown, batas dan waktu konfirmasi | Periode kapasitas dan periode ketersediaan perlu cocok; boolean tersedia tanpa waktu tidak cukup untuk keputusan proyek |
| Pool sumber daya | ID internal/relasi sumber yang dipakai beberapa penawaran, cakupan dan catatan overlap | P1 dapat manual dan privat; tidak perlu membuka nama anggota atau proyek yang memakai pool |
| Bukti portofolio/pengalaman | evidence_id, subjek, kontribusi, hasil, konteks, sumber/tanggal, referensi proyek bila berhak | Bukan salinan otomatis dokumen proyek; pekerjaan selesai berbeda dari hasil diterima |
| Sertifikasi | Bukti, penerbit, subjek, lingkup, tanggal terbit/akhir bila ada dan referensi pemeriksaan | Pernyataan pemilik berbeda dari hasil pemeriksaan; identitas organisasi verified tidak memverifikasi semua sertifikat |
| Permintaan konfirmasi | Pemohon, objek/versi, pihak target yang relevan, cakupan, status dan respons bersumber | Pesan terkirim/diam tidak sama dengan persetujuan; konfirmasi tidak sekaligus izin publikasi |
| Hasil pemeriksaan | Sumber/objek/versi, pemeriksa, lingkup, tanggal dan batas/masa berlaku | Ditentukan Trust dengan prosedur, bukan field editable bebas di profil |
| Izin penggunaan/publikasi | Pemberi berhak, objek/versi, tujuan, pemirsa, cakupan konten, waktu berlaku dan riwayat pencabutan | Ringkasan, berkas dan graph punya lingkup sendiri; grant proyek bukan izin publikasi |
| Referensi evaluasi | Penyedia/penawaran/versi, atribut yang boleh digunakan, freshness, sumber bukti dan keputusan kebutuhan informasi | Milik handoff Opportunity; snapshot tidak melewati hak data |
| Harga indikatif opsional | Nilai/mata uang, basis unit/lingkup, waktu relevan, sumber dan batas | Bukan kontrak final; nilai tidak diketahui/tidak dibagikan tetap eksplisit |

Setiap objek memiliki ID/versi yang sesuai, actor, konteks pihak, tanggal dan dasar perubahan yang dapat ditelusuri. Field di tabel merupakan kebutuhan informasi bisnis, belum schema database/API final.

### Perbandingan yang harus dipertahankan
| Pertanyaan | Informasi yang menjawab | Bukan kesimpulan otomatis |
|---|---|---|
| Bisa melakukan apa? | Penawaran dan lingkup kemampuan | Semua anggota perusahaan memiliki keahlian itu |
| Berapa kapasitas? | Pernyataan kapasitas bersatuan dan berperiode | Seluruhnya bebas untuk proyek baru |
| Kapan tersedia? | Deklarasi per periode dan konfirmasi kebaruan | Sudah menerima undangan atau menyediakan reservasi |
| Apa dasarnya? | Bukti/konfirmasi/pemeriksaan dengan sumber/cakupan | Semua klaim sudah verified atau performanya tinggi |
| Siapa boleh melihat? | Izin objek/tujuan/pemirsa serta akses efektif | Semua data bukti terbuka karena ringkasannya publik |
| Sudah berkomitmen? | Kesepakatan dan keputusan Join/Agreement | Profil bertanda available atau masuk shortlist |

## 4. Pemicu, input, output dan akhir proses

| Proses | Pemicu/input | Prasyarat | Output/akhir |
|---|---|---|---|
| Menyiapkan profil/penawaran | Penyedia ingin menawarkan kemampuan; identitas, kategori, lingkup dan lokasi/metode | Akun/konteks serta hak edit sesuai identity | Draf valid atau daftar informasi kurang; tidak langsung terpublikasi |
| Menyatakan kapasitas | Penyedia mengisi jumlah/unit/periode/sumber | Penanggung jawab dan semantik unit jelas | Deklarasi bertanggal dengan uncertainty, bukan reservasi |
| Mengelola bukti | Bukti pengalaman/sertifikasi ditambahkan atau hasil lama hendak dipakai ulang | Atribusi, sumber dan hak atas konten dapat dijelaskan | Klaim/bukti tertaut, status pemeriksaan/konfirmasi terpisah |
| Meminta konfirmasi | Penyedia menunjuk pihak yang terlibat untuk objek/versi tertentu | Target berhak/eligible dan informasi permintaan boleh dibagikan | Permintaan tercatat lalu respons berstatus atau tetap belum dijawab |
| Memublikasikan | Editor memilih versi, pemirsa, konten dan tujuan | Minimum data, hak publish dan izin konten terpenuhi | Versi published untuk pemirsa tertentu; status trust tidak naik otomatis |
| Memperbarui/menarik | Data kapasitas/izin/lingkup berubah atau penawaran tidak ditawarkan lagi | Aktor berhak, versi dan dampak ditinjau | Versi baru/penarikan, discovery diperbarui, pihak proyek terdampak dirujuk |
| Handoff pencarian | Pemilik kebutuhan memeriksa penyedia | Hanya data yang boleh diakses/diterima | Referensi kandidat/atribut/periode/versi/kekurangan informasi ke Opportunity |
| Koreksi/keberatan | Atribusi, klaim, hak data atau pemeriksaan dipersoalkan | Pemohon teridentifikasi, kasus dan lingkup akses | Keputusan/koreksi/banding tertaut; bukan pengambilalihan kontrak |

Akhir proses capability berarti informasi dapat dipahami/digunakan sesuai hak atau jelas mengapa belum dapat digunakan. Tidak berarti kandidat pasti memenuhi syarat, kolaborasi aktif, hasil diterima atau pembayaran lunas.

## 5. Alur normal dan serah terima

### 5.1 Menyiapkan dan menerbitkan penawaran
1. Editor memilih konteks organisasi atau persona profesional miliknya. Identity mengevaluasi actor, party, hak edit dan status efektif.
2. Editor memilih kategori dari katalog P1 dan menjelaskan hasil/layanan, lingkup, batas, metode/lokasi kerja dan informasi yang belum tersedia.
3. Jika kategori belum ada, simpan usulan untuk review; jangan menambah kategori resmi/atribut wajib hanya dari teks bebas.
4. Penanggung jawab mengisi kapasitas/periode dan deklarasi ketersediaan, termasuk satuan/pool/sumber yang diketahui. Unknown tetap boleh dinyatakan, dengan dampak pada evaluasi kandidat.
5. Editor menambahkan bukti/sertifikasi yang boleh dimiliki/direferensikan serta atribusi. Konten privat tidak otomatis disalin dari proyek ke profil.
6. Jika meminta konfirmasi/pemeriksaan, simpan proses dan cakupan terpisah. Klaim tetap self-declared sampai hasil relevan tercatat.
7. Editor memilih konten/versi/tujuan/pemirsa. Periksa hak publish dan izin yang diperlukan; tampilkan ringkasan apa yang benar-benar akan terlihat.
8. Terbitkan versi yang memenuhi minimum dan izin. Penawaran boleh mengandung klaim sendiri yang ditandai jika kebijakan P1 mengizinkan; sertifikasi tidak wajib universal.
9. Discovery hanya memaparkan atribut yang diizinkan dan freshness yang relevan. Handoff ke Opportunity memuat subjek, versi, periode, unit, sumber/ketidakpastian yang boleh dibagikan.
10. Pemilik kebutuhan dapat meminta informasi tambahan atau mengundang lewat Join. Penawaran tidak menjadi komitmen tanpa proses kerja sama.

### 5.2 Memperbarui kapasitas dan mencegah supply ganda
1. Penanggung jawab memilih penawaran, periode dan pool jika sumber daya digunakan beberapa layanan.
2. Sistem/operasi meminta unit, waktu, sumber dan apakah deklarasi menunjukkan total, sisa yang dinyatakan atau perkiraan; basis tidak boleh disamakan diam-diam.
3. Jika data berasal dari proyek, hanya gunakan bagian yang berhak digunakan; jadwal klien/proyek lain tidak dibuka lewat angka kapasitas.
4. Tinjau overlap pada pool/periode yang diketahui. Dua penawaran yang mengandalkan tim yang sama tidak menambah dua tim.
5. Simpan konfirmasi versi baru dengan waktu/sumber. Deskripsi profil berubah bukan konfirmasi ulang kapasitas.
6. Jika komitmen/periode berubah, tandai penawaran yang perlu konfirmasi; lakukan koordinasi ke proyek terkait melalui hak yang sesuai.
7. Sebelum menerima pekerjaan, pemilik Join/Agreement meminta konfirmasi kapasitas untuk periode/lingkup aktual. P1 tidak mengklaim mengetahui booking di luar platform.
8. Jika pool/ledger belum lengkap, tampilkan ketidakpastian dan lakukan pemeriksaan manual, bukan mengisi ketersediaan dengan asumsi optimistis.

### 5.3 Menautkan pengalaman dan konfirmasi
1. Penyedia menyebut proyek/hasil/konteks, apa kontribusinya, kapan dilakukan dan sumber buktinya. Referensi proyek ditampilkan hanya bila pemirsa berhak.
2. Untuk pengalaman di luar platform, catat self-claim dan sumber; jangan memberi hasil penerimaan proyek platform fiktif.
3. Pilih pihak yang benar-benar relevan untuk konfirmasi, objek/versi dan cakupan yang diminta. Informasi permintaan sendiri harus boleh dibagikan.
4. Target meninjau dan dapat mengonfirmasi, menolak, meminta koreksi atau tidak merespons. Pemohon tidak mengubah respons target.
5. Konfirmasi menyimpan identitas target, konteks keterlibatan, cakupan dan tanggal. Konfirmasi keterlibatan tidak berarti penilaian kualitas/ketepatan waktu.
6. Pemeriksaan Trust, bila dilakukan, tetap terpisah dari konfirmasi. Perubahan klaim substantif tidak memindahkan label pemeriksaan lama ke klaim baru tanpa tinjau.
7. Persetujuan membagikan ringkasan/file/nama klien/relasi graph diminta terpisah sesuai hak masing-masing.
8. Penolakan/nonrespons tidak otomatis menurunkan reputasi. Masalah atribusi masuk jalur koreksi/moderasi, sengketa hasil kontrak tetap pada para pihak.

### 5.4 Perubahan izin, penarikan dan pekerjaan aktif
1. Pihak berhak mengubah/mencabut izin; sistem mencatat objek/versi/pemirsa/tujuan yang terdampak dan waktu efektif.
2. Pembacaan serta penggunaan ulang baru mengevaluasi hak saat itu. Turunan pencarian/ringkasan/ekspor tidak boleh menjadi jalan pintas jika indeks belum diperbarui.
3. Riwayat evaluasi/keputusan hanya menyimpan dasar minimal yang diizinkan; retensi/redaksi/akses historis menunggu kebijakan DEC-007/015.
4. Menarik penawaran menghentikan discovery baru. Bila penawaran diketahui sudah tidak akurat/tidak sah, jangan mempertahankan versi lama sebagai informasi terkini hanya karena versi baru masih draf.
5. Penawaran aktif pada proyek tidak membatalkan kontrak saat profil ditarik. Koordinator pihak berhak menerima dampak minimum dan meninjau penggantian/lingkup sesuai Join/Agreement.
6. Sertifikat habis berlaku, bukti diperselisihkan atau anggota keluar memicu pemeriksaan eligibility/dampak yang sesuai, bukan penerimaan hasil atau pembatalan otomatis.
7. Publikasi ulang memerlukan pemeriksaan minimum/izin/hak terbaru; versi withdrawn/archived tidak hidup kembali tanpa keputusan.

## 6. Aturan bisnis

| ID | Ketentuan | Asal / sumber | Alasan, pengecualian dan otoritas |
|---|---|---|---|
| BR-CAPABILITY-001 | Kemampuan harus menunjuk tepat satu subjek penyedia: organisasi atau persona profesional, menggunakan ID identity yang stabil. Identitas akun/editor berbeda dari subjek kemampuan. | B: BP-04, BP-06 §6.1, BP-07; rincian ID U | Menghindari jasa perusahaan dianggap otomatis milik pegawai; hak edit mengikuti identity, bukan kepemilikan akun yang mengunggah. |
| BR-CAPABILITY-002 | Profil profesional dan organisasi memisahkan klaim layanan/keahlian, lokasi/metode layanan, kapasitas, ketersediaan, pengalaman dan sertifikasi. Informasi belum tersedia ditandai eksplisit. | B: BP-03, BP-06 §6.1; bentuk minimum U | Pembeli dapat membandingkan dengan konteks. Field/ambang wajib per segmen diputuskan DEC-013; tidak memaksa semua penyedia punya sertifikat. |
| BR-CAPABILITY-003 | P1 menggunakan kategori kemampuan terbatas dengan definisi dan versi; sinonim mengarah ke kategori yang ditinjau, bukan membuat klaim ekuivalensi otomatis. | B: BP-13; aturan pengelolaan U dari BP-06 §6.1 | Produk/operasi mengelola katalog sesuai segmen DEC-001/013. Kategori bebas usulan boleh tersimpan untuk review, tidak otomatis masuk filter wajib. |
| BR-CAPABILITY-004 | Penawaran kemampuan menyebut hasil/jenis layanan dan batas tanggung jawab/lingkup. Satu kategori tidak berarti memenuhi semua kebutuhan atau syarat wajib dalam kategori itu. | B: BP-05, BP-06 §6.1; rincian U | Opportunity mengevaluasi syarat aktual; layanan teknologi, produksi, tenaga ahli dan sumber daya operasional tidak dipaksa menjadi CV tenaga kerja. |
| BR-CAPABILITY-005 | Kapasitas numerik memuat jumlah/rentang, satuan, periode, zona waktu bila relevan, subjek/pool, sumber dan waktu konfirmasi. Nilai berbeda satuan/periode tidak dijumlahkan atau dibandingkan sebagai setara tanpa aturan konversi. | U dari BP-03, BP-06 §6.1, BP-07 | DEC-014 menentukan unit dan presisi. Nilai negatif, rentang terbalik atau periode akhir sebelum awal ditolak; angka contoh bukan fakta supply. |
| BR-CAPABILITY-006 | Ketersediaan menyatakan periode dan konteks penawaran: available, limited, unavailable atau unknown sebagai usulan status per periode. Tanpa informasi yang memadai jangan menganggap tersedia. | B: BP-06 §6.1 menyebut ketersediaan; status U | Kapasitas terpasang dan niat menerima proyek berbeda. Freshness diperiksa terpisah menurut DEC-014. |
| BR-CAPABILITY-007 | Informasi tidak diketahui, tidak dibagikan atau sudah perlu konfirmasi tidak diperlakukan sebagai kapasitas nol, ketidakmampuan, kegagalan kerja atau reputasi buruk. | U dari BP-06 §6.1, BP-10 | Pencocokan menampilkan kekurangan data kepada pemirsa berhak, tidak memakai data privat sebagai sinyal tersembunyi. |
| BR-CAPABILITY-008 | Pernyataan kapasitas/ketersediaan bukan reservasi atau komitmen proyek. Minat/undangan/shortlist tidak mengurangi kapasitas secara otomatis; penerimaan pekerjaan melalui Join/Agreement dengan konfirmasi ulang. | B: BP-06 §6.2, BP-08, BP-09; dampak kapasitas U | Ledger komitmen otoritatif dan sinkronisasi lintas proyek belum tersedia; jangan menjanjikan kalender/reservasi real-time P1. |
| BR-CAPABILITY-009 | Penawaran yang memakai sumber daya bersama harus menyatakan pool/rantai ketergantungan yang diketahui atau menandai belum terpetakan. Kapasitas dua penawaran yang mengacu pool sama tidak boleh dijumlahkan sebagai supply independen. | U dari BP-06 §6.1, BP-07, BP-18 | P1 dapat mencatat pool manual dan overlap warning. Hubungan privat tidak boleh membuka nama pegawai/proyek; tidak mengklaim tahu seluruh komitmen eksternal. |
| BR-CAPABILITY-010 | Konfirmasi ulang kapasitas menyimpan aktor berwenang, waktu, periode dan sumber. Waktu pembaruan deskripsi profil atau mengirim ulang pesan tidak otomatis memperbarui freshness kapasitas/bukti. | U dari BP-02, BP-06 §6.1, BP-10 | DEC-014 menentukan ambang kedaluwarsa. Jadwal berakhir tidak digeser otomatis, unknown/stale perlu konfirmasi bukan auto-zero. |
| BR-CAPABILITY-011 | Bukti pengalaman/portofolio mencatat hasil, konteks, subjek yang mengerjakan, peran/kontribusi, sumber dan tanggal. Pengalaman organisasi tidak otomatis menjadi bukti semua anggotanya, atau sebaliknya. | B: BP-07, BP-10; atribusi rinci U | Penyedia dapat mencatat peran pribadi vs organisasi pada pengalaman yang sama dengan dasar konfirmasi masing-masing, bukan menggandakan klaim hasil identik sebagai supply baru. |
| BR-CAPABILITY-012 | Klaim sendiri, pemeriksaan dokumen, konfirmasi pihak proyek dan kualitas hasil adalah jenis bukti berbeda. Hasil pemeriksaan menyebut cakupan, sumber, pemeriksa, tanggal dan batas, bukan label verified universal. | B: BP-02, BP-10, BP-17 | Trust menjadi pemilik keputusan pemeriksaan; editor profil tidak menetapkan pemeriksaannya sendiri. P1 tidak mensyaratkan skor universal. |
| BR-CAPABILITY-013 | Sertifikasi/bukti yang mempunyai masa berlaku mempertahankan penerbit, subjek, jenis/lingkup dan tanggal berlaku. Setelah batas berlaku tidak ditampilkan sebagai sertifikasi aktif; riwayat yang boleh dipertahankan diberi konteks historis. | B: BP-10; semantik batas U | Belum ada integrasi penerbit atau klaim keabsahan legal. DEC-005/015 menentukan pemeriksaan dan bukti yang cukup. |
| BR-CAPABILITY-014 | Konfirmasi pihak terkait memerlukan identitas/keterlibatan dan kewenangan sesuai konteks. Permintaan konfirmasi, pesan terkirim atau diam bukan konfirmasi; self-claim tidak berubah menjadi konfirmasi independen oleh klik sendiri. | B: BP-07, BP-10; prosedur U | Pihak dapat menolak, minta koreksi atau tidak merespons; jangan mengubah nonrespons menjadi nilai negatif otomatis. |
| BR-CAPABILITY-015 | Izin publikasi/penggunaan ulang bukti ditetapkan untuk objek/versi, tujuan, pemirsa dan masa berlaku bila ada. Keanggotaan atau grant membaca proyek tidak otomatis memberi izin memublikasikan hasil, nama klien, dokumen atau relasi bisnis. | B: BP-07, BP-09, BP-12, BP-18 | Pemilik informasi/pihak berhak menyetujui sesuai lingkup. Siapa harus menyetujui ditentukan DEC-007/015, bukan diasumsikan editor tunggal. |
| BR-CAPABILITY-016 | Visibilitas penawaran, ringkasan bukti, berkas bukti dan relasi graph adalah keputusan terpisah. Publikasi ringkasan tidak membuka file/relasi privat. Pencarian, detail, ekspor dan notifikasi mengikuti hak efektif saat diakses. | B: BP-07, BP-12; rincian U | Gunakan kontrak identity; role admin/operasi dan paket berbayar tidak melewati hak resource/izin. Data publik tetap perlu benar-benar disetujui publik. |
| BR-CAPABILITY-017 | Jika izin dicabut/berakhir, gunakan pembatasan efektif untuk menolak pembacaan/penggunaan ulang baru di luar hak; hentikan penayangan pada hasil pencarian/ringkasan/turunan yang bergantung. Riwayat sah dikelola menurut kebijakan retensi, bukan otomatis hilang atau tetap publik. | B: BP-12; dampak turunan U | DEC-007 menentukan retensi/snapshot; penyegaran indeks tertunda tidak boleh membocorkan objek. Tidak menjanjikan menghapus salinan yang sudah dimiliki pihak di luar kendali platform. |
| BR-CAPABILITY-018 | Publikasi profil/penawaran tidak sama dengan pemeriksaan bukti atau persetujuan kolaborasi. Draf harus memenuhi minimum terdefinisi serta otorisasi publikasi; perubahan pengakuan tidak boleh menaikkan status trust. | B: BP-06 §6.1, BP-10, BP-13; proses publikasi U | Izin publish dan katalog peran menunggu DEC-006/013. Penawaran boleh terbit dengan klaim sendiri yang ditandai bila kebijakan P1 memperbolehkan. |
| BR-CAPABILITY-019 | Perubahan substansial kemampuan, sumber daya, bukti, izin atau lingkup membuat versi/referensi baru yang dapat ditelusuri. Pembaca/seleksi mengetahui versi yang dinilai; koreksi tidak menulis ulang konfirmasi yang bersumber pada versi lama. | U dari BP-07, BP-10, BP-12 | Perubahan bersaing memakai versi terbaru, retry tidak menggandakan. Pengurangan hak/penarikan segera membatasi tayangan; draf edit tidak boleh mempertahankan publikasi yang sudah tidak diizinkan. |
| BR-CAPABILITY-020 | Menarik/mengarsipkan penawaran menghentikan discovery baru sesuai kebijakan, tetapi tidak membatalkan proyek, memindahkan tanggung jawab, menyelesaikan hasil atau melunasi pembayaran. | B: BP-08, BP-09; dampak penawaran U | Perubahan kemampuan/kapasitas yang memengaruhi pekerjaan aktif diteruskan ke koordinator/Agreement untuk keputusan, bukan mengubah kontrak lewat edit profil. |
| BR-CAPABILITY-021 | Handoff ke Opportunity membawa subjek/penawaran/versi, kecocokan atribut yang boleh dibagikan, satuan/periode/freshness dan sumber bukti. Syarat wajib dan preferensi dievaluasi di modul pencarian; data hilang memerlukan evaluasi, bukan klaim otomatis memenuhi. | B: BP-06 §6.1; bentuk handoff U | Kandidat layak perlu definisi di Opportunity. Akses privat tidak menjadi keunggulan tersembunyi; matching belum menggunakan AI/ranking universal. |
| BR-CAPABILITY-022 | Rujukan historis keputusan dapat menyimpan dasar minimal yang sah sesuai tujuan/izin dan kebijakan retensi. Snapshot seleksi tidak menjadi salinan publik permanen atau cara membaca bukti privat setelah hak dicabut. | U dari BP-07, BP-10, BP-12 | DEC-007 menentukan apa yang tetap boleh direkam; simpan referensi/metadata minimal bila konten tak boleh disalin. Akses historis dinilai ulang. |
| BR-CAPABILITY-023 | Koreksi, keberatan atas atribusi dan laporan penyalahgunaan mempunyai sumber, alasan, penanggung jawab dan jalur tinjau/banding. Perubahan label/hold sesuai keputusan berwenang, bukan tuduhan otomatis dianggap fakta. | B: BP-10, BP-12, BP-20 | Operasi menangani kasus dan Trust menentukan status bukti; dukungan tidak mengambil alih kontrak. Penolakan bukti tidak otomatis larangan seluruh profil tanpa dasar. |
| BR-CAPABILITY-024 | P1 dapat memakai bantuan manual untuk kurasi kategori, pemetaan pool, pemeriksaan kelengkapan dan permintaan konfirmasi; setiap tindakan mencatat pelaku/konteks/sumber/hasil serta waktu pelayanan yang relevan. | B: BP-12, BP-14, BP-19; rincian U | Reviewer perlu akses kasus yang sah; tidak menyetujui izin publikasi atas nama pihak lain tanpa otoritas. Otomasi hanya setelah pola dan biaya diketahui. |
| BR-CAPABILITY-025 | Jumlah profil, bukti dan relasi bukan ukuran supply layak atau kolaborasi berhasil. Ukur kecukupan, kebaruan, respons dan biaya pada segmen/periode yang jelas, tanpa menghitung pool yang sama berulang sebagai kapasitas independen. | B: BP-16, BP-18; definisi terukur U | Target/baseline belum ada. Metrik completion wajib menggunakan denominator/kriteria kelengkapan yang disahkan; data privat hanya digunakan sesuai tujuan/izin. |
| BR-CAPABILITY-026 | Harga indikatif/ketentuan komersial yang dibagikan mencatat satuan, mata uang, cakupan, periode dan sumber bila diisi; tidak dianggap penawaran mengikat, tarif final atau bukti kualitas. AI/skor universal dan pemeriksaan lanjutan mengikuti fase blueprint. | B: BP-06 §6.1, BP-09, BP-13, BP-17; detail harga U | Harga boleh belum dibagikan; jangan mengarang harga default atau mengutamakan profil berbayar sebagai lebih terpercaya. Agreement/Commercial menetapkan komitmen final. |

## 7. Lifecycle dan dimensi status

Seluruh nama/transisi status berikut U. Dimensi di bawah dipisahkan; jangan membentuk satu status besar yang menyamakan published, available, confirmed, verified dan consented.

### 7.1 Publikasi per versi penawaran
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Editor sah membuat penawaran untuk subjek eligible | draft | Tidak masuk discovery eksternal |
| draft | Editor berhak publish; minimum/kategori/izin sesuai pemirsa terpenuhi | published | Versi dan cakupan pemirsa tercatat; status trust tidak berubah |
| published | Editor sah menarik, atau izin efektif/eligibility publikasi hilang sesuai policy | withdrawn | Tidak ditawarkan ke discovery baru; proyek aktif tidak diubah otomatis |
| draft/published/withdrawn | Pemilik berhak mengarsipkan | archived | Riwayat minimal sesuai hak; tidak ditawarkan untuk pekerjaan baru |
| withdrawn/archived | Pemilik ingin menawarkan kembali | draft versi baru | Nilai/izin/eligibility dikaji ulang; bukan restore hak/pemeriksaan lama |

Edit substansial pada published menghasilkan draft versi baru. Published lama boleh tetap terlihat hanya selama masih akurat, diizinkan dan tidak ditarik/dibatasi. Setelah versi baru diterbitkan, simpan satu versi yang dianggap terkini untuk discovery; versi sebelumnya hanya referensi historis sesuai hak, bukan tambahan supply. Versi historis menggunakan metadata penggantian, bukan menulis ulang isi lama. Perubahan yang mengurangi hak atau memperbaiki informasi salah segera membatasi tampilan lama; tidak menunggu publikasi draf baru.

### 7.2 Moderasi pada lingkup yang ditentukan
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| normal | Laporan/bukti cukup menurut kebijakan dan reviewer berwenang memutus hold | held | Batasi discovery/publikasi pada objek/lingkup yang diputuskan; simpan alasan/kasus |
| held | Review/banding selesai dan reviewer berwenang mengizinkan | normal | Publish/izin/eligibility tetap diperiksa ulang; tidak otomatis membuka seluruh profil |
| normal/held | Koreksi atau putusan lain | tetap normal/held sesuai keputusan | Catatan koreksi/keputusan baru tertaut; tidak menulis ulang tuduhan sebagai fakta |

Laporan masuk sendiri tidak otomatis memberi status held atau menghapus semua penawaran. Pemilik dan reviewer tetap bisa mengakses informasi kasus yang menjadi haknya. Kategori, pemicu dan cakupan hold menunggu DEC-005/011/015.

### 7.3 Ketersediaan dan kebaruan per periode
| Dimensi | Nilai usulan | Pemicu dan aturan |
|---|---|---|
| availability_declaration | available / limited / unavailable / unknown | Diisi/diubah penanggung jawab; nilai tanpa periode/sumber yang diperlukan tidak dipakai sebagai kepastian |
| freshness | current / needs-reconfirmation / unknown | Diturunkan dari confirmed_at, periode relevan dan policy kebaruan yang disahkan; tidak disamakan dengan availability |
| quantity_basis | total-declared / remaining-declared / estimate / unknown | Basis harus jelas untuk membandingkan; remaining-declared tetap pernyataan, bukan sisa ledger booking terverifikasi |
| overlap_knowledge | mapped / partially-mapped / unknown | Menyatakan kelengkapan pemetaan pool, bukan jumlah kapasitas |

Available+needs-reconfirmation berarti penyedia pernah menyatakan tersedia tetapi perlu konfirmasi lagi. Unknown bukan unavailable. Periode yang sudah berakhir tidak bergeser/berulang otomatis. Policy freshness belum ada berarti jangan menampilkan current seolah tervalidasi; labeli belum dapat dievaluasi. Angka dan batas waktu mengikuti DEC-014, bukan masa undangan identity DEC-012.

### 7.4 Konfirmasi bukti dan pemeriksaan
| Objek | Transisi usulan | Syarat / efek |
|---|---|---|
| Permintaan konfirmasi | requested → confirmed | Target eligible mengonfirmasi cakupan objek/versi; identitas/keterlibatan dan waktu tercatat |
| Permintaan konfirmasi | requested → declined / needs-correction / cancelled | Respons target atau pembatalan pemohon yang berhak; alasan sesuai hak; bukan bukti kualitas buruk |
| Permintaan needs-correction | Permintaan baru tertaut setelah klaim diperbaiki | Versi sebelumnya tidak ditimpa; konfirmasi lama tidak otomatis berlaku ke klaim baru |
| Belum ada respons | Tetap requested, atau cancelled oleh pihak berhak | Tidak auto-confirm; pengingat dan ambang operasi belum ditetapkan |
| Pemeriksaan Trust | Mengikuti proses Trust; status sumber/objek/versi, belum diperiksa/periksa terbatas/diperselisihkan/habis berlaku bila relevan | Nama status Trust final ditentukan modul Trust; capability hanya membaca ringkasan berlingkup, bukan memutuskan sendiri |

Confirmed tidak membuktikan seluruh kinerja dan bukan izin publikasi. Sertifikat yang pernah valid dapat menjadi catatan pengalaman historis dengan label waktu/lingkup bila hak mengizinkan, tetapi tidak lagi memenuhi klaim sertifikasi aktif.

### 7.5 Izin objek/pemirsa/tujuan
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Pemohon meminta izin pihak berhak untuk objek/versi/cakupan | requested | Konten belum boleh dibagikan berdasarkan permintaan itu |
| requested | Pihak berhak menyetujui menurut otoritas/kebijakan | active | Hanya cakupan/tujuan/pemirsa yang ditetapkan |
| requested | Pihak berhak menolak / pemohon membatalkan | declined / cancelled | Tidak membuka konten |
| active | Pihak berhak mencabut atau batas waktu mencapai akhir bila ada | revoked / expired | Tolak pemakaian baru yang bergantung dan batasi turunan |
| revoked/expired/declined/cancelled | Pemakaian ulang diajukan lagi | requested dengan ID/versi baru | Tidak restore izin lama otomatis |

Waktu berlaku adalah waktu sumber sistem yang ditampilkan dengan zona jelas; masa berlaku numerik, kecukupan persetujuan beberapa pihak, retensi dan pengecualian ditetapkan DEC-007/015. P1 tidak menjanjikan otomatis mengetahui seluruh pemilik hak materi eksternal; jika tidak cukup jelas, batasi pemakaian sampai review.

## 8. Kapasitas, satuan dan relasi supply

### Konvensi minimum usulan
- Jumlah harus nonnegatif; jika rentang digunakan batas bawah tidak melebihi batas atas. Nol adalah deklarasi eksplisit, bukan nilai pengganti data kosong.
- Unit wajib untuk angka yang digunakan membandingkan. Contoh unit dapat berupa jam, orang dengan cakupan jam/shift yang jelas, slot tim, unit produksi atau paket layanan. Unit contoh belum katalog resmi.
- Periode memakai awal/akhir dengan zona waktu relevan; akhir harus setelah awal. Semantik interval [awal, akhir) diusulkan untuk mencegah tumpang tindih batas, perlu disahkan DEC-014.
- Perbandingan/konversi hanya dengan definisi yang disetujui. Dua orang tanpa informasi alokasi/jam tidak otomatis setara sejumlah jam profesional.
- Periode dan lokasi/metode penyampaian layanan bisa membatasi kapasitas. Ketersediaan jarak jauh tidak otomatis berarti tersedia di semua zona waktu/lokasi onsite.
- Pool/commitment eksternal yang belum diketahui diberi uncertainty, bukan estimasi sisa pasti. Jangan menjumlahkan rentang atau memakai batas atas sebagai jaminan.
- Satu persona yang juga dicantumkan pada kapasitas perusahaan tidak menjadi dua orang independen. Jika relasi/poolnya privat, berikan indikasi overlap yang boleh dibagikan tanpa identitas/detail proyek privat.
- Data komitmen yang berasal dari platform hanya digunakan bila sumber, izin dan definisinya jelas. Profil tidak mengubah kapasitas yang sudah disepakati pada proyek tanpa alur persetujuan.

### Contoh angka A, bukan fakta pelanggan
Perusahaan C menyatakan pool implementasi P sebanyak 80 jam untuk satu minggu ilustratif. Penawaran instalasi dan pelatihan sama-sama mengacu P. Discovery boleh menampilkan dua jenis layanan, tetapi tidak boleh menyimpulkan C punya 160 jam independen. Shortlist keduanya tidak menciptakan reservasi. Jika C menyatakan 30 jam telah dialokasikan, angka sisa 50 jam hanya dapat menjadi remaining-declared untuk periode/unit yang sama dengan sumber/konfirmasi, bukan hasil ledger otomatis. Jika izin memperlihatkan alokasi tidak ada, jangan tampilkan klien/proyek alokasi itu.

Pihak lain menyatakan dua orang/hari. Jangan mengubahnya menjadi jam/minggu tanpa dasar. Profesional D menyatakan kapasitas belum diketahui; jangan tampilkan nol atau menolaknya sebagai tidak mampu. Opportunity memutuskan apakah kekurangan informasi perlu dilengkapi untuk syarat wajib tertentu.

## 9. Visibilitas dan penggunaan bukti

Pilihan pemirsa berikut U: private (pemilik/petugas berhak), selected-parties (pihak/proyek tertentu), network (anggota jaringan dengan syarat yang ditetapkan), public (publikasi yang secara eksplisit disetujui). Ketersediaan mode dan minimum P1 masih DEC-013/015; tidak ada publikasi default seluruh data.

| Informasi | Editor/pemilik | Pemilik kebutuhan / publik | Operasi/Trust | Batas utama |
|---|---|---|---|---|
| Identitas dasar penyedia | Sesuai hak edit identity | Hanya field yang benar-benar dipublikasikan/diizinkan | Sesuai tugas/kasus | Kontak privat dan membership tidak terbuka otomatis |
| Penawaran/kapasitas | Kelola sesuai party/role | Versi/lingkup yang boleh dilihat; uncertainty terlihat sesuai konteks | Kurasi/dukungan terbatas | Detail pool dan komitmen proyek lain tidak menjadi field publik otomatis |
| Ringkasan pengalaman | Isi/atribusi dengan sumber | Sesuai izin ringkasan dan tujuan | Review sesuai kasus | Ringkasan publik bukan izin unduh bukti |
| Berkas portofolio/sertifikasi | Hanya yang berhak akses/unggah | Periksa izin berkas saat akses/ekspor | Reviewer yang ditugaskan | URL/reference bukan bukti semua orang boleh membukanya |
| Nama klien/rekan/relasi graph | Tidak boleh memublikasikan hanya dari membership | Hanya relasi dan tujuan yang diizinkan | Review terbatas | Graph tidak mengekspor relasi privat untuk ranking tersembunyi |
| Konfirmasi/pemeriksaan | Tidak dapat menulis respons/putusan pihak lain | Ringkasan dengan sumber/cakupan/tanggal yang boleh dibagikan | Reviewer sesuai otoritas | Pembayaran paket tidak memberi pemeriksaan lebih tinggi |
| Catatan sengketa | Memberi tanggapan sesuai kasus | Hanya label/konteks yang sah ditayangkan menurut policy | Moderasi/banding | Tuduhan bukan fakta otomatis atau larangan universal |
| Riwayat basis seleksi | Akses sesuai hak/tujuan historis | Tidak melewati pencabutan untuk konten privat | Sesuai kasus/retensi | Snapshot minimal, bukan publikasi permanen |

Pemirsa pencarian dan pemirsa proyek berbeda. Jika bukti tidak boleh dilihat pembeli, sistem tidak boleh menyatakan syarat wajib terbukti berdasarkan bukti privat yang belum diizinkan penggunaannya untuk evaluasi tersebut. Kebutuhan informasi tambahan disampaikan dengan alasan aman, tanpa mengungkap isi bukti/identitas klien yang tidak berhak.

## 10. Pengecualian, kegagalan dan eskalasi

| Keadaan | Respons bisnis | Pemilik tindak lanjut |
|---|---|---|
| Penyedia baru belum punya pengalaman/sertifikasi | Tandai self-claim/riwayat belum cukup; jangan mengarang verified atau nilai buruk | Penyedia melengkapi, pemilik kebutuhan menentukan syarat |
| Kategori tidak cocok atau usulan duplikat | Simpan usulan, operasi tinjau definisi/sinonim/versi; tidak merge klaim otomatis | Pengelola katalog; DEC-013 |
| Unit/periode tak dapat dibandingkan | Jangan agregasi/ranking kuantitatif setara; minta unit/konversi/konfirmasi | Penanggung jawab kapasitas dan Opportunity |
| Kapasitas negatif/rentang terbalik/akhir periode invalid | Tolak perubahan bersangkutan dengan alasan field/aturan | Editor memperbaiki, bukan operasi mengisi angka rekaan |
| Sumber pool/komitmen luar belum lengkap | Nyatakan overlap/unknown, lakukan review manual sebelum komitmen | Penyedia/koordinator; tidak menjanjikan deteksi global |
| Profesional keluar dari perusahaan | Cabut hak edit/representasi yang bergantung sesuai identity; atribusi lampau dan izin bukti tetap dievaluasi menurut hak | Admin/Trust/Agreement sesuai objek; pengalaman perusahaan tidak otomatis berpindah |
| Sertifikasi kedaluwarsa/dipertanyakan | Hentikan klaim aktif/verified di luar lingkup, tampilkan konteks yang boleh dibagikan dan tinjau dampak kebutuhan | Trust dan koordinator proyek bila relevan |
| Target menolak/tidak merespons konfirmasi | Catat status tanpa menganggap terkonfirmasi atau reputasi buruk | Penyedia dapat memperbaiki/mengajukan sumber lain |
| Bukti proyek privat belum berizin | Tahan publikasi/penggunaan ulang di luar scope; tawarkan ringkasan yang sah/redaksi bila disetujui | Pemilik informasi/pihak berhak; DEC-007/015 |
| Konfirmasi atau data lama diubah pemilik klaim | Buat versi/koreksi baru; hasil lama tidak diedit seolah pihak lain menyetujui versi baru | Penyedia dan pihak pengonfirmasi/Trust |
| Izin dicabut, indeks/search cache belum segar | Tolak pembacaan/penggunaan ulang tak sah lewat pemeriksaan hak efektif; tandai turunan perlu penyegaran | Sistem/operasi; hak tidak menunggu indeks |
| Penawaran ditarik dengan proyek berjalan | Hentikan discovery baru, kirim dampak minimum ke pihak berhak, lanjut lewat perubahan proyek | Koordinator/Join/Agreement, bukan auto-cancel |
| Dua editor/konfirmasi bersaing | Evaluasi versi/otoritas saat keputusan; tolak yang usang dan minta review, retry tidak membuat duplikasi | Pemilik perubahan; jejak audit |
| Reviewer tak berhak atau tidak dapat membaca dasar | Jangan mengesahkan pemeriksaan/izin; jelaskan butuh review/akses sah | Operasi kasus, tidak memakai role dukungan universal |
| Pesan konfirmasi gagal terkirim | Status delivery terpisah dari keputusan; retry pesan tidak mengonfirmasi bukti | Operasi/pemilik request; kanal DEC-009 |
| Dugaan klaim palsu/atribusi salah | Kasus, bukti, tanggapan, keputusan berlingkup dan banding | Moderasi/Trust; sengketa kontrak diserahkan para pihak |

## 11. Operasi manual, audit dan metrik

| Aktivitas | Manual P1 | Respons pencatatan yang diperlukan |
|---|---|---|
| Onboarding profil | Bantu memilih kategori, merumuskan lingkup dan data kurang | Editor/pemberi data, party, sumber, perubahan dan waktu dukungan; bantuan bukan pernyataan klien palsu |
| Pemetaan kapasitas/pool | Konfirmasi basis/unit/periode serta overlap yang diketahui | ID pool privat bila perlu, freshness, uncertainty dan pemilik konfirmasi |
| Kelengkapan/atribusi bukti | Periksa objek, kontribusi, sumber, pihak relevan dan hak publikasi | Jenis pemeriksaan/konfirmasi terpisah dengan cakupan dan batas |
| Koreksi/moderasi | Tinjau laporan/tanggapan dan jalur banding | Case_id, reviewer, keputusan, alasan, objek/versi dan batas penayangan |
| Pemakaian ulang hasil | Bantu memisahkan ringkasan, berkas, nama klien dan graph | Izin pihak berhak, tujuan/pemirsa, versi dan pencabutan |
| Pengukuran mutu supply | Kategorikan kebutuhan tidak terpenuhi, data kurang dan biaya pelayanan | Definisi segmen/periode/kohor yang jelas, tanpa membuka detail privat |

Audit mengikuti BR-IDENTITY-019/022: aktor, konteks pihak, objek/versi, sumber otorisasi/izin, tanggal efektif/rekam, hasil/alasan dan referensi kasus/konfirmasi. Perubahan penting tidak dinyatakan sukses tanpa bukti keputusan tersimpan yang konsisten. Kredensial/dokumen privat tidak disalin bebas ke log. Retry mengacu aksi logis yang sama; notifikasi bukan keputusan.

| Metrik usulan | Definisi / sumber | Batas |
|---|---|---|
| Kelengkapan profil relevan | Penawaran yang memenuhi kriteria minimum versi tertentu / penawaran pada segmen dan kohor peninjauan yang sama | Minimum belum disahkan DEC-013; jangan menganggap field sertifikasi wajib untuk semua |
| Kecukupan supply per kebutuhan | Kebutuhan yang memperoleh kandidat memenuhi syarat wajib / kebutuhan yang sudah melewati jendela pencarian | Definisi kandidat/jendela milik Opportunity/Insights; pisahkan belum dievaluasi dari tidak memenuhi |
| Kebaruan kapasitas | Deklarasi dengan periode relevan dan konfirmasi sesuai policy / seluruh deklarasi yang dipakai untuk evaluasi pada periode sama | Laporkan unknown/stale dan policy belum tersedia; profil baru diedit bukan kapasitas baru |
| Respons konfirmasi | Request yang mendapat respons eligible / request yang telah melewati jendela evaluasi yang sama | Pisahkan confirmed, declined, needs-correction dan pending; nonrespons bukan skor kualitas |
| Overlap terpetakan | Penawaran berbagi pool yang sudah ditandai / penawaran yang diketahui/ditinjau memakai pool bersama | Bukan jaminan seluruh overlap ditemukan; jangan agregasi kapasitas lintas unit |
| Beban operasi | Menit/biaya langsung dukungan profil, bukti dan kapasitas per penyedia/kasus yang dilayani | Sumber catatan operasi; tidak mengarang tarif/target margin |
| Koreksi informasi | Kasus koreksi/keberatan, jenis, hasil, umur dan backlog menurut kohor | Laporan masuk bukan kasus terbukti; jangan mengubahnya menjadi skor reputasi otomatis |

Target dan baseline ditetapkan setelah pilot, bukan dari angka draf ini. Jumlah profil/evidence/edge tidak menggantikan North Star kolaborasi selesai dengan hasil dikonfirmasi BP-16. Data biaya/graph mengikuti hak dan tujuan yang diizinkan.

## 12. Risiko, asumsi dan keputusan terbuka

| Risiko / asumsi | Bukti yang masih dibutuhkan | Respons / rujukan |
|---|---|---|
| Katalog terlalu luas/tidak cocok segmen | Kebutuhan berulang dan istilah yang dipakai calon pembeli/penyedia | DEC-001/013; gunakan kategori terbatas dan review usulan |
| Angka kapasitas menyesatkan | Definisi unit, basis, periode, overlap dan konfirmasi supply nyata | DEC-014; unknown eksplisit, tanpa reservasi/ranking otomatis |
| Klaim pengalaman/sertifikasi berlebihan | Sumber, atribusi kontribusi, keterlibatan pihak dan checklist pemeriksaan | DEC-005/015; jenis bukti terpisah, lingkup diperlihatkan |
| Bukti privat bocor lewat profil/search/graph | Evaluasi hak objek, izin tujuan/pemirsa dan turunan | DEC-007/015; publikasikan hanya bagian yang sah, re-check pencabutan |
| Review manual mahal | Waktu/biaya operasi, respons konfirmasi dan penggunaan ulang | BP-12/14/19, DEC-008; sederhanakan pola stabil |
| Profil ditarik dianggap membatalkan kerja | Skenario proyek aktif, perubahan kemampuan dan tanggung jawab | BP-08/09; handoff koordinator, tanpa auto-cancel/auto-accept |
| Skor/ranking prematur | Data cukup, izin dan evaluasi manfaat dibanding proses sederhana | BP-13/17; AI/skor universal ditunda sesuai fase |

Asumsi contoh sektor teknologi berasal dari BP-11 dan DEC-001, bukan keputusan pasar awal. Tidak ada preferensi industri, unit universal, daftar sertifikat wajib, harga atau policy legal yang ditetapkan secara diam-diam. Rekomendasi U: katalog terbatas, unit/periode eksplisit dan izin terpisah untuk tiap jenis konten. Keputusan pemilik tetap diperlukan sebelum finalisasi implementasi yang bergantung.

## 13. Contoh dan skenario peninjauan bisnis

A pemilik proyek implementasi, B penyedia teknologi, C penyedia implementasi dan D profesional keamanan independen mengikuti ilustrasi BP-11. Kuantitas dalam contoh adalah A (ilustrasi), bukan data pelanggan.

| ID | Given | When | Then / batas yang diperiksa | BR terkait |
|---|---|---|---|---|
| SC-CAPABILITY-001 | Organisasi B menawarkan teknologi dan D profesional keamanan independen | editor menyimpan penawaran masing-masing | subjek dan ID penyedia berbeda, tidak perlu organisasi fiktif untuk D; minimum profil/batas layanan jelas | BR-CAPABILITY-001, BR-CAPABILITY-002, BR-CAPABILITY-004 |
| SC-CAPABILITY-002 | kategori usulan belum masuk katalog P1 dan penawaran self-claim memenuhi minimum | penyedia meminta publikasi | kategori usulan ditinjau; publikasi tidak membuat kategori wajib baru atau label verified otomatis | BR-CAPABILITY-003, BR-CAPABILITY-018, BR-CAPABILITY-024 |
| SC-CAPABILITY-003 | kapasitas A 80 jam/minggu, B 2 orang/hari dan C unknown sebagai angka ilustrasi | pemilik kebutuhan membandingkan | A/B tidak dijumlahkan tanpa konversi; C ditandai belum diketahui, bukan nol atau gagal | BR-CAPABILITY-005, BR-CAPABILITY-007, BR-CAPABILITY-025 |
| SC-CAPABILITY-004 | kapasitas pernah dikonfirmasi tetapi periode berakhir atau melewati ambang freshness fixture | editor hanya mengganti deskripsi profil | konfirmasi kapasitas tidak dianggap baru; tandai perlu konfirmasi, bukan available otomatis | BR-CAPABILITY-006, BR-CAPABILITY-010 |
| SC-CAPABILITY-005 | dua layanan C memakai pool tim yang sama | keduanya masuk shortlist | tandai ketergantungan/overlap; tidak menjumlahkan pool sebagai supply independen dan tidak membuat reservasi dari shortlist | BR-CAPABILITY-008, BR-CAPABILITY-009 |
| SC-CAPABILITY-006 | pegawai C mengerjakan sebagian proyek organisasi C | ia menambahkan pengalaman ke profil profesionalnya | catat peran kontribusi dan sumber/konfirmasi terkait; hasil seluruh organisasi tidak otomatis diklaim sebagai hasil pribadi | BR-CAPABILITY-011, BR-CAPABILITY-012 |
| SC-CAPABILITY-007 | pemohon mengirim permintaan konfirmasi yang belum dijawab | pesan terkirim atau pemohon menekan konfirmasi sendiri | status tetap bukan konfirmasi independen; nonrespons tidak dihitung sebagai kualitas buruk | BR-CAPABILITY-007, BR-CAPABILITY-014 |
| SC-CAPABILITY-008 | sertifikat mempunyai batas berlaku T dan pemeriksaan terbatas pada dokumen tertentu | waktu mencapai T atau data substansial berubah | tidak ditampilkan sertifikasi aktif/terverifikasi universal; konteks historis/lingkup tetap sesuai izin | BR-CAPABILITY-012, BR-CAPABILITY-013, BR-CAPABILITY-019 |
| SC-CAPABILITY-009 | proyek privat menghasilkan portofolio yang ingin dipublikasikan oleh admin | admin hanya mempunyai grant baca proyek | publikasi nama klien/berkas/relasi ditolak sampai izin pihak berhak untuk tujuan/objek/pemirsa tersedia | BR-CAPABILITY-015, BR-CAPABILITY-016 |
| SC-CAPABILITY-010 | izin berkas dicabut tetapi indeks atau snapshot lama masih mempunyai referensi | pembaca meminta hasil/search/detail/ekspor | akses/penggunaan ulang yang tidak sah ditolak; snapshot tidak melewati pencabutan dan riwayat minimal tunduk kebijakan | BR-CAPABILITY-017, BR-CAPABILITY-022 |
| SC-CAPABILITY-011 | penawaran yang dinilai versi v kemudian berubah kapasitas/lingkup atau ditarik | penyedia menyimpan versi baru | basis keputusan v tetap tercatat sesuai izin, pihak terdampak tahu perlu review; proyek/tanggung jawab/hasil/pembayaran tidak diubah otomatis | BR-CAPABILITY-019, BR-CAPABILITY-020, BR-CAPABILITY-021 |
| SC-CAPABILITY-012 | bukti kontribusi diperselisihkan dan reviewer operasi punya akses kasus terbatas | laporan masuk lalu ditinjau | catat alasan, sumber, keputusan/banding dan waktu pelayanan; tuduhan tidak menjadi fakta atau akses universal reviewer | BR-CAPABILITY-012, BR-CAPABILITY-023, BR-CAPABILITY-024 |
| SC-CAPABILITY-013 | kandidat memiliki klaim yang bisa dilihat tetapi bukti wajib privat/tidak tersedia untuk pemilik kebutuhan | handoff seleksi dilakukan | sertakan yang boleh dibagikan, versi/freshness dan kekurangan informasi tanpa bocor dokumen; tidak menyatakan syarat wajib pasti terpenuhi | BR-CAPABILITY-007, BR-CAPABILITY-016, BR-CAPABILITY-021 |
| SC-CAPABILITY-014 | harga indikatif belum final dan pelanggan membeli paket/pemeriksaan | profil dibandingkan dengan penyedia baru tanpa riwayat | harga/paket tidak menjadi komitmen kerja atau penilaian trust lebih tinggi; skor AI/universal tidak dipaksakan ke P1 dan metrik tidak menganggap pendaftaran sebagai kolaborasi | BR-CAPABILITY-012, BR-CAPABILITY-025, BR-CAPABILITY-026 |

Skenario di atas merupakan uji konsistensi bisnis yang dirancang, **bukan hasil tes aplikasi atau AC fitur formal**. Turunan alur UI/data/validasi dan AC-CAPABILITY-001–046 kini tersedia dalam SPEC-CAPABILITY, seluruhnya belum diuji.

## 14. Turunan fitur dan kontrak lintas modul

Seluruh FEAT-CAPABILITY di bawah kini dirinci substantif pada [SPEC-CAPABILITY](../02-features/02-capability.md), review-ready sebagai draf, belum approved/diimplementasikan. ID sesi 3 dipertahankan; daftar ini bukan daftar fitur aplikasi yang sudah berjalan.

| ID rencana | Paket fitur | BR-CAPABILITY yang harus dicakup | Sumber blueprint |
|---|---|---|---|
| FEAT-CAPABILITY-001 | Profil penyedia dan penawaran kemampuan | BR-CAPABILITY-001, BR-CAPABILITY-002, BR-CAPABILITY-004, BR-CAPABILITY-018 | BP-03; BP-04; BP-05; BP-06 §6.1; BP-07; BP-13 |
| FEAT-CAPABILITY-002 | Katalog kategori, sinonim dan kelengkapan | BR-CAPABILITY-002, BR-CAPABILITY-003, BR-CAPABILITY-004, BR-CAPABILITY-024 | BP-03; BP-06 §6.1; BP-12; BP-13 |
| FEAT-CAPABILITY-003 | Kapasitas, ketersediaan dan konfirmasi kebaruan | BR-CAPABILITY-005, BR-CAPABILITY-006, BR-CAPABILITY-007, BR-CAPABILITY-008, BR-CAPABILITY-010 | BP-03; BP-06 §6.1; BP-08; BP-09 |
| FEAT-CAPABILITY-004 | Pool bersama dan indikasi overlap supply | BR-CAPABILITY-005, BR-CAPABILITY-008, BR-CAPABILITY-009, BR-CAPABILITY-025 | BP-06 §6.1; BP-07; BP-16; BP-18 |
| FEAT-CAPABILITY-005 | Portofolio, atribusi kontribusi dan permintaan konfirmasi | BR-CAPABILITY-011, BR-CAPABILITY-012, BR-CAPABILITY-014, BR-CAPABILITY-015 | BP-07; BP-09; BP-10; BP-12 |
| FEAT-CAPABILITY-006 | Sertifikasi dan ringkasan pemeriksaan Trust | BR-CAPABILITY-007, BR-CAPABILITY-012, BR-CAPABILITY-013, BR-CAPABILITY-014, BR-CAPABILITY-023 | BP-02; BP-06 §6.1; BP-10; BP-17 |
| FEAT-CAPABILITY-007 | Visibilitas, izin per tujuan/pemirsa dan pencabutan | BR-CAPABILITY-015, BR-CAPABILITY-016, BR-CAPABILITY-017, BR-CAPABILITY-022 | BP-07; BP-09; BP-12; BP-18 |
| FEAT-CAPABILITY-008 | Versi, publikasi, penarikan, arsip dan koreksi/moderasi | BR-CAPABILITY-018, BR-CAPABILITY-019, BR-CAPABILITY-020, BR-CAPABILITY-023 | BP-08; BP-09; BP-10; BP-12; BP-20 |
| FEAT-CAPABILITY-009 | Discovery, handoff seleksi dan kondisi komersial indikatif | BR-CAPABILITY-007, BR-CAPABILITY-008, BR-CAPABILITY-016, BR-CAPABILITY-021, BR-CAPABILITY-022, BR-CAPABILITY-026 | BP-05; BP-06 §6.1; BP-09; BP-12; BP-13; BP-17 |
| FEAT-CAPABILITY-010 | Operasi manual, audit dan mutu jaringan kemampuan | BR-CAPABILITY-010, BR-CAPABILITY-019, BR-CAPABILITY-024, BR-CAPABILITY-025 | BP-12; BP-14; BP-16; BP-18; BP-19 |

| Modul | Kontrak informasi/proses | Batas |
|---|---|---|
| Identity | provider_party_id, actor/context, hak edit/publish, status akun/organisasi/membership/mandat dan izin resource | Keanggotaan bukan hak publish bukti proyek; keluarnya pegawai tidak memindahkan bukti perusahaan ke pribadi |
| Opportunity | Penawaran/versi, atribut yang boleh digunakan, kapasitas/unit/periode/freshness, bukti berlingkup dan data kurang | Matching memisahkan syarat wajib/preferensi; tidak mengarang kecocokan dari kategori/privat |
| Join/Agreement | Konfirmasi kapasitas/lingkup aktual, pihak yang berkomitmen, dampak perubahan penawaran | Shortlist/profil bukan reservasi; perubahan kontrak tidak lewat edit profil |
| Workspace/Acceptance | Referensi hasil/konteks dan keputusan penerimaan yang boleh digunakan | Selesai kerja bukan diterima; jangan menyalin dokumen/hasil privat otomatis |
| Trust | Bukti/versi, permintaan konfirmasi, pemeriksa, sumber/cakupan/tanggal/batas keputusan | Capability tidak membuat skor/verified universal atau membeli reputasi |
| Operations | Kurasi, gap supply, kasus koreksi/izin, review manual dan beban pelayanan | Reviewer berkasus, tidak mendapat akses seluruh proyek dari role dukungan |
| Commercial | Harga indikatif opsional dengan basis/mata uang/cakupan dan status belum final | Tidak mengikat tanpa agreement; paket/biaya pemeriksaan tidak menaikkan trust |
| Insights/Business Graph | Data atribut/relasi yang diizinkan untuk tujuan analitik dan definisi mutu jaringan | Edge privat bukan bahan ranking tersembunyi atau bukti supply independen |
| Access-data/Integrations | Keputusan izin efektif, objek/versi/tujuan/pemirsa, referensi perubahan/konfirmasi dan status turunan | Retry/notifikasi/indeks tidak melewati pencabutan; retensi/snapshot belum final |

Kontrak di atas konseptual, belum bukti integrasi/API/broker tersedia. P1 dapat melakukan review/konfirmasi manual dalam aplikasi/operasi terkontrol. Sinkronisasi ledger kapasitas lintas perusahaan dan rekomendasi AI tidak diasumsikan wajib P1.

## 15. Batas kesiapan dan titik lanjut

Dokumen bisnis sudah memuat proses, otoritas, informasi pokok, alur/pengecualian, lifecycle terpisah, 26 aturan, operasi/metrik dan skenario peninjauan. Status review-ready berarti siap untuk ditinjau dan diturunkan, bukan semua asumsi tervalidasi.

Keputusan khusus:
- **DEC-013:** kategori awal, definisi/sinonim, minimum profil dan mode discovery P1; pemilik produk/operasi jaringan.
- **DEC-014:** unit/basis kapasitas, konvensi periode, freshness, pool dan tanggung jawab konfirmasi; pemilik produk bersama operasi dan calon penyedia.
- **DEC-015:** atribusi pengalaman, konfirmasi, jenis bukti, izin konten/graph serta scope moderasi; pemilik bisnis/Trust/operasi, terkait DEC-005/007/010/011.

Seluruhnya OPEN; rekomendasi ada di decisions.md. Dokumentasi dapat lanjut dengan usulan terlabel, tetapi katalog/otoritas/izin dan policy kapasitas produksi belum final. Pembaruan sesi 4: SPEC-CAPABILITY tersedia dengan FEAT-CAPABILITY-001–010 dan 46 AC formal positif/negatif, tetap mengikuti batas identity; berikutnya bisnis Opportunity. Peninjauan ulang capability sesi 32 dilakukan setelah Opportunity/Join/Trust/access-data tersedia.

## Pendalaman32 —17 November2026
[Review kapasitas/pool/bukti/visibilitas](../00-governance/reviews/32-capability.md) memperdalam26 BR/10 fitur/46 AC sumber dengan46 varian per-AC,12 fixture dan4 gap policy. Baseline BR/AC tidak diubah;semuanya belum diuji aplikasi atau approved.

Penjelas U:pool source ID sama bukan penjumlahan banyak offering;konflik deklarasi pool sama perlu authority/version reconciliation,tidak memilih sum/max/arrival terbaru. Pool berbeda dengan mapping overlap partial tidak diasumsikan disjoint. Unit/basis/window/freshness harus compatible dan policy conversion eksplisit. Description updated bukan capacity confirmed;available declaration bukan fresh/reserved/komitmen. Shortlist/invite tidak reserve/decrement,komitmen ke Join/Agreement.

Ringkasan/file/client/edge graph/analytics/model-use/history punya purpose/audience/current rights terpisah. Confirmation experience bukan verification semua kemampuan atau consent publikasi. Revoke menahan penggunaan baru sebelum index update;draft v2 tidak mempertahankan v1 yang izin sudah dicabut. Claim expired aktif berbeda private/unavailable unknown dan no-history bukan0/buruk.

DEC013/014/015 dan terkait tetap OPEN:minima kategori,canonical pool source/window/unit/conversion/freshness/confirmer,consent/disclosure/inference/history serta reviewer scope/banding belum disahkan. Harga/SLA/TTL/retention/legal basis/global reservation tidak ditetapkan. Lanjut33 Opportunity sesuai checkpoint parsial;review-design bukan tes/validasi pelanggan.
