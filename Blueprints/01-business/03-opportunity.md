# Bisnis — Peluang, pencarian dan seleksi mitra

## Contoh alur bisnis

A membutuhkan mitra untuk integrasi dan telah menentukan satu bukti wajib. B berminat, tetapi bukti yang dikirim belum dapat dibaca evaluator.

**Langkah kerja.** Evaluator menandai syarat yang belum diketahui dan meminta klarifikasi. Setelah bukti sah tersedia, ia menilai B menggunakan paket dan versi kriteria yang sesuai.

**Hasil yang diperiksa.** Simpan dasar penilaian dan keputusan daftar pendek. Jika A kemudian mengundang B, undangan itu memiliki riwayat dan status tersendiri di Join.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/03-opportunity.md).

| Metadata | Nilai |
|---|---|
| ID dokumen | BUS-OPPORTUNITY |
| Status | review-ready sebagai draf bisnis; belum approved/diimplementasikan; spesifikasi fitur tersedia terpisah |
| Tanggal | 4 November 2026; rujukan fitur diperbarui 6 November 2026 |
| Sumber arah | [Blueprint utama](../Business_Orchestration_Network.md), terutama BP-02–09, BP-12–19 dan BP-20 untuk risiko; BP-10 untuk bukti |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Snapshot main | 5da49c85225cd8b6700b8da1b8bf669c6a8ff4b9 |
| Fondasi tersedia | [SPEC-IDENTITY](../02-features/01-identity.md), blob 7bb099d302d336a218be842dc1b1234da55b1620; [SPEC-CAPABILITY](../02-features/02-capability.md), blob 1b9408423e536e4e4c9fa6305287a410ab1d40ba |
| Fase | P1 kebutuhan, kriteria, pencarian/evaluasi sederhana, respons, keputusan dan handoff; AI/score universal/integrasi lanjutan bertahap |
| Dependensi planned | Join, Agreement, Trust, Operations, Insights; access-data/domain-model/integrations-events/quality-operations |
| Keputusan terbuka | [DEC-001–018 yang relevan](../00-governance/decisions.md), terutama DEC-016–018 |
| Cakupan sesi | 26 aturan bisnis, 16 skenario bisnis; 10 fitur/62 AC tersedia pada spesifikasi terpisah, belum diuji |
| Spesifikasi terkait | [SPEC-OPPORTUNITY](../02-features/03-opportunity.md), review-ready sebagai draf sesi6; belum approved |

## 1. Tujuan, nilai dan batas

Mengubah kebutuhan organisasi menjadi peluang yang cukup jelas untuk mencari, membandingkan dan memilih penyedia dengan dasar yang dapat dijelaskan. Hasil utamanya adalah **kandidat yang memenuhi syarat wajib untuk kebutuhan/paket dan versi tertentu, keputusan seleksi yang sah, serta dasar serah terima ke Join**.

Pemilik proyek memperluas pilihan di luar kontak pribadi; penyedia memahami hasil/lingkup/kualifikasi yang diminta; operasi mengetahui kapan kebutuhan belum terpenuhi dan apa penyebabnya. Pelanggan dapat mengundang mitra yang sudah dikenal atau mencari penyedia baru sesuai BP-05/13/15. Jalur tersebut tetap membutuhkan persetujuan dan kewenangan.

Opportunity mengelola kebutuhan, kriteria wajib/preferensi, pemirsa, publikasi, sumber kandidat, respons/minat, klarifikasi, evaluasi, shortlist, keputusan dan alasan penutupan. Capability memiliki klaim/bukti/ketersediaan penyedia; Identity memiliki actor/party/otoritas; Join memiliki partisipasi/peran/penerimaan; Agreement memiliki komitmen, biaya dan perubahan kerja. Memilih kandidat tidak menyelesaikan alur-alur tersebut.

### B, U dan A
- **B:** arah/kebutuhan dinyatakan blueprint.
- **U:** detail yang diusulkan untuk menerjemahkannya menjadi proses; belum disahkan.
- **A:** ilustrasi, bukan fakta pelanggan atau keputusan pasar.
Nama status rinci, logika tiga nilai, paket/tenggat/versi, policy urutan kandidat dan baseline closed terminal di dokumen ini merupakan U. Tidak ada hasil wawancara, harga, kurs, angka SLA, skor AI, aturan hukum atau validasi pasar yang dibuat. Contoh teknologi berasal dari BP-11, bukan pemilihan segmen awal.

## 2. Aktor dan pemilik proses
| Aktor | Tanggung jawab / hak | Batas |
|---|---|---|
| Pemilik kebutuhan | Merumuskan hasil, paket, jadwal, syarat, bukti dan kelengkapan | Hak edit tidak otomatis publish/menentukan anggaran atau pemenang |
| Sponsor/approver | Menyetujui publikasi, ketentuan utama dan/atau keputusan sesuai mandat | Cakupan organisasi/paket/aksi eksplisit; role admin/jabatan bukan otoritas universal |
| Evaluator | Memeriksa syarat, membandingkan preferensi dan mengusulkan pilihan | Hanya bukti yang boleh dipakai; tidak mengubah unknown/fails tanpa dasar |
| Penyedia/representatif | Memberi minat/respons, lingkup/pengecualian, bukti dan klarifikasi | Actor/party dan kewenangan sesuai identity; respons bukan kontrak atau grant proyek |
| Profesional independen | Merespons untuk dirinya tanpa perusahaan fiktif | Tidak meminjam hak perusahaan tempat ia juga menjadi anggota |
| Koordinator calon kolaborasi | Menyiapkan paket dan handoff Join/Agreement | Belum mendapat akses seluruh data pelaksanaan hanya dari shortlist |
| Operasi jaringan | Membantu kebutuhan/sourcing/klarifikasi, memantau gap dan biaya bantuan | Keputusan pelanggan tidak diambil otomatis oleh petugas dukungan |
| Reviewer Trust/moderasi | Menangani bukti dipersoalkan/penyalahgunaan sesuai kasus | Status sumber dan cakupan; tuduhan bukan fakta atau pembatalan otomatis |

Pemilik proses bisnis adalah pihak pemilik kebutuhan, yaitu individu yang bertindak untuk dirinya sendiri atau organisasi yang diwakili secara sah. Hak menyusun, menerbitkan, mengevaluasi, memilih dan menutup ditetapkan per aksi dan cakupan. Produk/operasi jaringan memiliki mutu alur dan bantuan, teknologi menegakkan akses dan konsistensi. Kuorum, konflik kepentingan dan otoritas anggaran masih DEC-006/018; tidak ada nama pejabat atau struktur legal rekaan.

Pembeli layanan utama mengikuti langganan organisasi koordinator BP-14; peserta undangan tidak otomatis perlu membeli paket. Biaya sourcing/penagihan tidak ditetapkan di modul ini dan tidak memengaruhi bukti/kelayakan secara tersembunyi.

## 3. Objek, istilah dan informasi minimum
| Objek | Informasi pokok | Hubungan / batas |
|---|---|---|
| Peluang | ID, pihak pemilik (individu atau organisasi), pemilik kebutuhan, lingkup/hasil, kategori, lokasi/metode, jadwal, versi, pemirsa, tahap dan alasan penutupan | Satu kebutuhan dapat memiliki paket; bukan proyek aktif |
| Paket kebutuhan | ID/versi paket, hasil, jadwal, dependensi awal dan lingkup kandidat | Syarat bersama dan per paket harus eksplisit; bukan otomatis satu kontrak terpisah |
| Kriteria | ID/versi, wajib/preferensi, lingkup, metode/operator, nilai/unit/periode, bukti diterima, evaluator | Jenis/operator P1 dan minimum DEC-016; bukan ekspresi kode bebas atau bobot rekaan |
| Kandidat evaluasi | provider_party_id dan offering/versi, sumber pencarian/respons/undangan, lingkup paket | Kandidat tampil belum tentu layak; satu penyedia dapat memiliki beberapa offering tanpa menggandakan supply |
| Respons/minat | Actor/party, versi kebutuhan, lingkup/pengecualian, kapasitas/jadwal, bukti dan komersial yang boleh dibagi, status/versi | Tidak sama dengan menerima semua ketentuan atau menjadi peserta aktif |
| Evaluasi kriteria | Candidate+criterion+opportunity/response/evidence_version, meets/fails/unknown, sumber, izin, waktu, evaluator, alasan | Validitas terhadap versi dan hak efektif; bukan score reputasi global |
| Preferensi/perbandingan | Atribut/bukti berizin, nilai/komponen/ketidakpastian, alasan urutan | Hanya setelah wajib terpenuhi; tie/missing dijelaskan |
| Klarifikasi | Pertanyaan, target, objek/versi, tujuan, akses, respons/tanggal/status | Nonrespons bukan acceptance, bukti privat tidak dibuka lewat pertanyaan |
| Shortlist | Referensi kandidat/paket, label kelayakan/needs-info, alasan dan pemilik | Tidak memberi reservasi/kontrak/grant |
| Keputusan | ID/versi, approver/otoritas, kandidat/paket, basis evaluasi, alasan, syarat handoff dan waktu | Usulan evaluator berbeda dari keputusan disetujui |
| Handoff Join | Referensi keputusan, pihak, versi, lingkup, informasi berizin dan outcome Join | Selected-not-joined terpisah dari selected/kolaborasi aktif |
| Riwayat pencarian | Versi, sumber, perubahan, keputusan, penutupan dan relasi pencarian ulang | Denominator metrik tidak diperbesar dengan overwrite/round ambigu |

Informasi publik peluang, paket detail, kriteria, respons masing-masing penyedia, catatan evaluasi internal dan dokumen bukti mempunyai hak berbeda. ID/versi adalah identitas konseptual, belum schema database/API final.

## 4. Logika kriteria dan kandidat layak
### Penilaian wajib
| Keadaan | Hasil kriteria | Tindak lanjut |
|---|---|---|
| Syarat berlaku, definisi jelas, sumber/bukti memadai dan berizin membuktikan terpenuhi | meets | Simpan sumber, cakupan/versi, waktu dan alasan evaluator |
| Sumber/bukti memadai dan berizin membuktikan tidak terpenuhi | fails | Catat alasan terhadap kebutuhan ini; bukan kesimpulan tidak kompeten secara umum |
| Data/bukti kurang, tidak boleh dipakai, unit tak sebanding, tidak cukup baru, atau dasar penilaian belum jelas | unknown | Minta informasi/izin/konfirmasi sesuai hak atau tahan keputusan |
| Kriteria memang tidak berlaku | Dikecualikan dari himpunan yang berlaku dengan dasar/otoritas tercatat | Jangan menyebut tidak berlaku hanya untuk meloloskan kandidat; kebijakan applicability DEC-016 |

Untuk himpunan wajib yang **sudah sah dan lengkap** pada lingkup tertentu:
1. Ada fails → tidak layak untuk versi/paket tersebut.
2. Tidak ada fails tetapi ada unknown → perlu informasi, belum layak.
3. Semua wajib yang berlaku meets → layak terhadap himpunan tersebut; tidak berarti kontrak/kapasitas sudah terjamin.
4. Kriteria wajib belum ditentukan atau applicability keseluruhan belum disahkan → belum dapat menetapkan kelayakan, bukan universal pass.

Kasus himpunan kosong karena semua kriteria secara eksplisit tidak berlaku perlu keputusan policy DEC-016; P1 belum mengasumsikan otomatis layak. Kriteria dan applicability ditetapkan/dipublikasikan sebelum digunakan, perubahan melalui versi/approval. Operator, ekivalensi bukti dan ambang bukti harus dapat dijelaskan; tidak ada konversi diam-diam.

Contoh pembeda: jika syarat meminta sertifikasi aktif dan metadata berizin membuktikan sertifikat kandidat telah habis berlaku pada tanggal relevan, hasilnya fails. Jika bukti masa berlaku tidak dapat dipakai/dibaca atau keabsahan/sumbernya belum cukup, hasilnya unknown. Untuk kapasitas yang belum dikonfirmasi cukup baru, jangan menyimpulkan pasti nol atau pasti mencukupi. Evaluator mencatat alasan/bukti yang membuat hasilnya meets/fails/unknown.

### Preferensi dan penjelasan
Setelah syarat wajib terpenuhi, bandingkan pengalaman relevan, ketersediaan, kapasitas, harga dan bukti sesuai kebutuhan. Tampilkan komponen/sumber/gap yang boleh digunakan; nilai preferensi tidak dipakai untuk menghapus fails/unknown. Data preferensi hilang dapat dilaporkan sebagai gap, bukan harga nol atau skor buruk otomatis. Bobot/scoring/tie-break belum dipilih; P1 boleh perbandingan terstruktur dan keputusan manusia bersumber. AI/skor universal tetap fase lanjutan.

Kelayakan tim/paket harus mengacu subjek yang diminta: misalnya sertifikasi tiap pelaksana tidak dipenuhi dengan sertifikat satu anggota lain. Gabungan kapasitas hanya bila definisi kebutuhan membolehkan, satuan/periode sebanding, sumber berizin dan pool bersama tidak digandakan.

## 5. Pemicu, input, output dan alur normal
| Proses | Pemicu / input | Prasyarat | Output / akhir |
|---|---|---|---|
| Draf kebutuhan | Pemilik menjelaskan hasil, lingkup/paket, jadwal dan syarat | Actor/party/hak edit sah | Draf atau daftar gap; belum discovery publik |
| Publikasi | Versi/minimum, kriteria, pemirsa, aturan respons siap | Hak publish dan policy wajib tersedia | Peluang diterbitkan dalam cakupan yang disetujui |
| Pencarian/sourcing | Query kebutuhan dan atribut provider berizin | Akses pihak pencari dan mode discovery | Kandidat eksplorasi disertai sumber/relevansi/gap, bukan semua otomatis layak |
| Respons/klarifikasi | Kandidat mengirim minat/lingkup/bukti atau menjawab | Actor/party dan tenggat/policy jelas | Respons versi tertentu, pertanyaan terjawab atau tetap menunggu |
| Evaluasi | Kriteria sah dan sumber yang boleh dipakai | Evaluator berwenang | meets/fails/unknown per kriteria, kelayakan agregat dan komponen preferensi |
| Seleksi/keputusan | Shortlist/usulan dan basis evaluasi lengkap | Approver berwenang; syarat efektif ditinjau ulang | Keputusan terpilih atau kebutuhan perbaikan/review; belum partisipasi aktif |
| Handoff/penutupan | Keputusan/alasan akhir disahkan | Status/versi dan hak efektif | Rujukan Join beserta outcome terpisah, atau closed-cancelled/no-suitable |
| Pencarian ulang | Outcome berubah atau kebutuhan baru | Tidak menimpa closed/kontrak lama | Peluang baru tertaut menurut baseline P1 usulan |

### 5.1 Draf dan publikasi
1. Pemilik kebutuhan memilih konteks organisasi serta pihak yang bertanggung jawab. Periksa hak edit; hak publish/keputusan/anggaran terpisah.
2. Rumuskan hasil/lingkup dan paket jika diperlukan. Nyatakan lokasi/metode, jadwal/kapasitas dan batas komersial yang boleh dibagikan.
3. Susun syarat wajib dan preferensi, applicability, cara menilai, unit/periode serta tingkat/sumber bukti yang diterima.
4. Tetapkan pemirsa ringkasan/detail, pihak evaluator/approver, aturan respons/tenggat dan proses klarifikasi.
5. Tinjau minimum dan kesiapan. Informasi policy penting belum diputuskan membuat draf tertahan dengan alasan yang jelas.
6. Approver yang tepat menyetujui publish; simpan versi dan sumber kewenangan. Publikasikan hanya bagian yang disetujui untuk masing-masing pemirsa.

### 5.2 Menemukan kandidat dan memperoleh respons
1. Gunakan kategori/atribut yang relevan dari capability atau undang mitra yang sudah dikenal dengan scope seleksi terbatas.
2. Catat asal kandidat dan ID provider/offering; dedup identitas yang sama tanpa menyatukan organisasi/nama mirip.
3. Tampilkan alasan relevansi, lingkup offering, unit/periode/freshness dan kekurangan informasi yang boleh diketahui evaluator.
4. Kandidat memberi minat/respons atas versi kebutuhan dan party yang benar, dengan lingkup, pengecualian, kapasitas/jadwal serta bukti/komersial yang boleh dibagikan.
5. Respons/undangan tidak memesan kapasitas atau membuka ruang kerja. Candidate eligibility dan hak melihat detail tetap diperiksa.
6. Klarifikasi meminta data yang relevan dan berizin, tidak membuka penawaran pesaing atau seluruh proyek.

### 5.3 Evaluasi, perbandingan dan keputusan
1. Evaluator memeriksa versi kebutuhan dan basis kriteria yang berlaku, lalu menilai bukti yang berhak digunakan.
2. Catat meets/fails/unknown per kriteria, source/versi, alasan dan waktu; penilaian manusia bukan override tanpa dasar.
3. Bila sumber/izin/freshness berubah, tandai evaluasi terdampak perlu review sebelum keputusan berikutnya.
4. Kandidat layak dibandingkan menurut preferensi/komponen yang bisa dijelaskan. Kandidat eksplorasi/unknown boleh disimpan untuk klarifikasi dengan label yang tepat.
5. Usulan pilihan menyebut pihak/paket, basis kelayakan, alasan dan komponen yang belum disepakati untuk Join/Agreement.
6. Approver menilai otoritas, versi/izin/bukti efektif, syarat wajib dan proses seleksi; keputusan sah tercatat. Jika tidak cukup, kembali ke evaluasi/klarifikasi.
7. Untuk multi-paket, simpan keputusan per cakupan dan kelayakan bersama; tidak meminjam sertifikasi/pool dari paket lain secara implisit.

### 5.4 Handoff, perubahan dan penutupan
1. Teruskan keputusan terpilih ke Join dengan referensi scope/versi/party/basis evaluasi dan informasi yang boleh dibagi.
2. Join menjalankan approval partisipasi, peran/ketentuan dan grant; status outcome Join disimpan terpisah. Terpilih bisa menolak atau belum jadi bekerja sama.
3. Peluang dapat closed-selected pada keputusan sah, atau closed dengan alasan cancelled/no-suitable; penutupan bukan aktivasi kolaborasi/hasil diterima/pembayaran.
4. Bila kriteria, jadwal atau respons berubah sebelum closed, buat versi/putusan revisi dan tinjau ulang lingkup yang terdampak; beritahukan pihak relevan dengan isi minimum.
5. Jika keputusan terpilih perlu dicabut sebelum closed, simpan pembatalan keputusan tertaut dan kembali ke seleksi setelah approval yang diperlukan, tanpa menghapus jejak.
6. Baseline usulan P1: closed terminal; pencarian lanjutan memakai ID peluang baru tertaut dan alasan. Outcome Join terdahulu tetap dapat dilaporkan pada peluang asal.
7. Jika sudah ada komitmen/kolaborasi aktif, perubahan kontrak/tanggung jawab masuk Join/Agreement; mengubah/membatalkan peluang tidak membatalkannya otomatis.

## 6. Aturan bisnis
| ID | Ketentuan | Asal / sumber | Alasan, pengecualian dan otoritas |
|---|---|---|---|
| BR-OPPORTUNITY-001 | Peluang memiliki pihak pemilik (individu atau organisasi), pemilik kebutuhan dan pihak yang berwenang menerbitkan dan menetapkan keputusan, hasil/lingkup, kategori, lokasi/metode, jadwal dan ketentuan seleksi yang boleh dibagikan. | B: BP-01, BP-04, BP-06 §6.1, BP-07, BP-08; detail otorisasi U | Untuk individu, gunakan identitas mandiri yang terikat pada akun dan otoritas efektif per aksi. Untuk organisasi, verifikasi representasi dan mandat sesuai DEC-006. Minimum publikasi mengikuti DEC-016 dan cakupan pilot mengikuti DEC-003. |
| BR-OPPORTUNITY-002 | Kriteria wajib dan preferensi ditandai terpisah sebelum diterbitkan. Setiap kriteria memuat lingkup subjek/paket, cara menilai, satuan/periode bila relevan, bukti yang diterima dan penanggung jawab evaluasi. | B: BP-06 §6.1; struktur U | Kriteria tanpa definisi/evidence policy cukup tidak dipakai untuk menyatakan lulus pasti; DEC-016. |
| BR-OPPORTUNITY-003 | Penilaian syarat wajib per kandidat/versi/paket menggunakan meets, fails atau unknown disertai sumber dan alasan. Unknown tidak diperlakukan sebagai meets atau bukti kualitas buruk. | B: BP-06 §6.1 menyebut informasi kurang; logika tiga nilai U | Tidak dibagikan, kedaluwarsa, belum diperiksa sesuai syarat, unit tak sebanding atau sumber tak dapat dievaluasi berarti unknown kecuali ada bukti sah yang cukup untuk keputusan lain. |
| BR-OPPORTUNITY-004 | Kandidat layak untuk kebutuhan/paket tertentu hanya jika seluruh syarat wajib yang berlaku meets pada versi kebutuhan dan basis data/bukti yang boleh digunakan. Satu fails membuat tidak layak untuk versi/paket itu; unknown tanpa fails membuat menunggu informasi, bukan layak. | B: BP-06 §6.1; agregasi U | Jika syarat wajib belum lengkap/ditetapkan, jangan menyatakan universal pass. Penawaran ditampilkan bukan selalu kandidat layak; evaluasi tidak menggantikan Join. |
| BR-OPPORTUNITY-005 | Preferensi hanya membandingkan kandidat setelah syarat wajib dinyatakan memenuhi. Nilai preferensi tinggi, harga murah, mitra dikenal atau paket berbayar tidak menutup kegagalan/unknown pada syarat wajib. | B: BP-06 §6.1, BP-10; urutan U | Tie/missing preferensi dijelaskan dengan komponen yang boleh dibagi, bukan skor universal/AI yang dianggap sudah tersedia. |
| BR-OPPORTUNITY-006 | Pencarian dapat menampilkan kandidat eksplorasi yang relevan beserta alasan/gap. Sumber pencarian, respons kandidat dan undangan mitra dikenal dicatat; satu penyedia tidak dihitung berulang karena banyak profil/penawaran identik. | B: BP-03, BP-05, BP-06 §6.1, BP-13; deduplikasi U | Dedup berdasarkan identitas/lingkup yang sah, bukan merge akun/nama mirip. Offering berbeda dapat tetap dinilai dengan kapasitas/pool yang jelas. |
| BR-OPPORTUNITY-007 | Kapasitas, harga dan jadwal dibandingkan hanya jika basis, unit, mata uang, lingkup, periode/zona dan konversi yang disahkan memadai. Angka kosong/private tidak menjadi nol atau harga termurah. | B: BP-06 §6.1; aturan U | Gunakan sumber capability/DEC-014. Ketersediaan deklaratif perlu konfirmasi ulang sebelum komitmen; jangan mengarang kurs atau tarif. |
| BR-OPPORTUNITY-008 | Evaluasi hanya memakai atribut/bukti yang diizinkan untuk tujuan dan evaluator terkait. Kandidat seleksi memperoleh informasi seleksi yang diperlukan, bukan akses seluruh proyek, penawaran pesaing atau data privat organisasi. | B: BP-07, BP-08, BP-12 | Ringkasan publik bukan izin berkas/graph. Pencabutan izin dievaluasi saat baca/keputusan, tidak diatasi dengan cache/snapshot privat. |
| BR-OPPORTUNITY-009 | Keputusan evaluasi merujuk opportunity_version, criteria_version, provider/offer/response_version, bukti/izin dan waktu/aktor penilaian. Perubahan substansial memicu review basis yang terdampak, bukan menulis ulang evaluasi lama. | B: BP-12; versi U | Riwayat minimal tunduk retensi/tujuan DEC-007. Bukti/kapasitas yang berubah tidak berarti langsung memperbarui shortlist/pemenang tanpa review. |
| BR-OPPORTUNITY-010 | Publikasi mensyaratkan minimum kebutuhan, pemilik/otoritas, kriteria wajib yang dapat dijelaskan, metode seleksi, lingkup pemirsa dan aturan respons/tenggat yang diperlukan telah ditetapkan. | B: BP-06 §6.1, BP-12, BP-13; gate U | Policy wajib belum ada -> draft/needs-decision, bukan default public, all-criteria-pass atau deadline rekaan. Syarat wajib yang benar-benar tidak berlaku diberi alasan eksplisit. |
| BR-OPPORTUNITY-011 | Perubahan hasil, syarat wajib/preferensi, bukti yang diterima, jadwal, paket atau ketentuan komersial yang memengaruhi seleksi harus disetujui otoritas yang tepat, diberi versi, dinilai dampaknya dan diberitahukan secara relevan. | B: BP-09, BP-12; seleksi U | Jangan melonggarkan syarat diam-diam untuk membenarkan kandidat favorit. Perubahan minor vs material DEC-017. |
| BR-OPPORTUNITY-012 | Untuk satu kebutuhan yang diterbitkan, aturan yang berlaku konsisten bagi kandidat dengan lingkup setara. Ekivalensi bukti harus memiliki dasar yang ditetapkan dan tercatat; kriteria wajib yang gagal tidak dilewati lewat catatan override tanpa perubahan sah. | U dari BP-02, BP-06 §6.1, BP-12 | Penilaian manusia boleh mengonfirmasi fakta/kecukupan bukti sesuai policy, bukan menyulap fails/unknown menjadi meets tanpa dasar. |
| BR-OPPORTUNITY-013 | Tenggat respons dan jadwal evaluasi adalah informasi berbeda, bersumber waktu sistem dan zona yang jelas. Respons terlambat/perpanjangan mengikuti aturan yang ditetapkan sebelum dipakai; lewat tenggat tidak otomatis menutup evaluasi yang sedang berjalan. | U dari BP-06 §6.1, BP-08, BP-12 | Jika policy terlambat belum ada, tahan penerimaan terlambat untuk keputusan; jangan auto-accept/auto-reject secara tersembunyi. Nilai waktunya belum dipilih. |
| BR-OPPORTUNITY-014 | Respons kandidat mencatat penyedia yang diwakili, actor/otoritas, versi kebutuhan yang direspons, penawaran/lingkup, pengecualian, jadwal/kapasitas dan bukti/komersial yang dibagikan. | B: BP-06 §6.1, BP-06 §6.2; bentuk U | Minat awal bukan kontrak. Penerimaan ruang lingkup/biaya dan mandat lebih lanjut tetap Join/Agreement. |
| BR-OPPORTUNITY-015 | Respons dapat diperbaiki/ditarik oleh pihak sah sesuai aturan periode; versi yang dipakai penilaian tetap dapat ditelusuri. Penarikan respons menghentikan pertimbangan lanjutan yang bergantung, bukan menutup proyek yang sudah aktif. | U dari BP-08, BP-09, BP-12 | Setelah ada komitmen, perubahan hubungan wajib lewat Join/Agreement; konsekuensi di luar platform tidak disimpulkan otomatis. |
| BR-OPPORTUNITY-016 | Permintaan klarifikasi membatasi pertanyaan, pihak, objek/versi dan tujuan data; jawaban baru memicu evaluasi ulang kriteria terkait. Pesan terkirim, diam atau tak mengizinkan bukti bukan konfirmasi memenuhi. | B: BP-06 §6.1, BP-12; proses U | Berbagi informasi baru tetap perlu izin; nonrespons bukan skor kualitas negatif atau kepatuhan tersirat. |
| BR-OPPORTUNITY-017 | Shortlist dan keputusan seleksi terpisah dari kandidat ditampilkan, kandidat layak dan partisipasi aktif. Shortlist dapat menyimpan kandidat perlu informasi jika dilabeli, tetapi tidak dihitung sebagai layak atau diberi grant kerja. | B: BP-06 §6.1, BP-08; status U | Undangan mitra dikenal boleh dipercepat, namun eligibility/approval dan penerimaan peran/ketentuan tetap diperlukan. |
| BR-OPPORTUNITY-018 | Penetapan kandidat terpilih membutuhkan otoritas keputusan, pemeriksaan semua syarat wajib yang berlaku, basis data/izin efektif, alasan pilihan dan cakupan paket. Usulan evaluator bukan keputusan sah bila approver belum menyetujui. | B: BP-04, BP-06 §6.1, BP-08, BP-09; gate U | Tidak ada auto-winner dari ranking atau pembayaran. Aturan kuorum/konflik kepentingan/anggaran final DEC-018. |
| BR-OPPORTUNITY-019 | Jika pekerjaan dibagi beberapa paket, eligibility dinilai pada kriteria paket dan kriteria bersama yang berlaku. Gabungan tim tidak dianggap memenuhi sertifikasi/kapasitas per subjek hanya karena anggota lain memilikinya. | U dari BP-06 §6.1, BP-09, BP-11 | Siapa memikul syarat wajib: lead/anggota/tiap penyedia/gabungan harus eksplisit. Pool bersama tidak digandakan. Model tim/paket P1 DEC-016/018. |
| BR-OPPORTUNITY-020 | Keputusan terpilih diteruskan ke Join dengan pihak, actor/otoritas, versi kebutuhan/respons, scope, basis kelayakan, syarat komitmen dan informasi yang boleh dibagi. Terpilih/closed-selected bukan kolaborasi aktif atau jaminan kontrak. | B: BP-06 §6.2, BP-08, BP-09 | Join memeriksa penerimaan, peran/ketentuan/akses terbaru; Agreement menetapkan komitmen. Ada outcome terpisah saat terpilih tidak jadi bergabung. |
| BR-OPPORTUNITY-021 | Peluang ditutup dengan alasan dan otoritas tercatat: selected, cancelled atau no-suitable-candidate sebagai usulan kode sesuai blueprint. Tidak ada kandidat terlihat belum membuktikan tak ada supply; gap data/akses/cari harus dibedakan. | B: BP-08; kode/alasan rinci U | Penutupan selected tidak menyelesaikan pekerjaan/pembayaran. Pembatalan kebutuhan tidak membatalkan kontrak yang sudah disepakati lewat edit peluang. |
| BR-OPPORTUNITY-022 | Keputusan yang perlu diganti sebelum closed memakai perubahan/penarikan keputusan tertaut dan review sah; closed tidak dibuka/ditimpa diam-diam. Siklus pencarian baru memakai opportunity/round tertaut yang identitas dan metriknya jelas. | U dari BP-08, BP-12, BP-16 | Reopen/round policy DEC-017. Baseline P1 usulan: closed terminal, pencarian baru ID peluang baru tertaut; outcome lama tetap. Jika Join sudah aktif, perubahan kontrak lewat modul pemilik. |
| BR-OPPORTUNITY-023 | Pencarian/evaluasi manual P1 diperbolehkan dengan actor, sumber, keputusan, alasan dan waktu pelayanan tercatat. Operasi platform membantu tetapi tidak mengambil keputusan seleksi bisnis pelanggan tanpa otoritas yang disahkan. | B: BP-12, BP-14, BP-19 | Dukungan berkasus, akses minimum; tidak menghubungi pihak luar atau menyetujui atas nama pihak lain tanpa instruksi. |
| BR-OPPORTUNITY-024 | Audit keputusan/perubahan menyimpan actor, konteks, objek/versi, sumber kewenangan, waktu dan hasil; perubahan bersaing dievaluasi pada commit dan retry tidak menggandakan respons/pemenang/undangan. | B: BP-12; concurrency U | Pencabutan hak lebih dulu menolak aksi lama; keputusan sah yang selesai dulu tetap historis. Delivery gagal tidak membatalkan perubahan atau menjadi acceptance. |
| BR-OPPORTUNITY-025 | Metrik kandidat layak, tingkat respons/mulai proyek dan waktu pencarian menggunakan kohor, definisi/version dan jendela yang eksplisit. Unknown/pending, pembatalan, pencarian tak terpenuhi dan selected-not-joined dilaporkan agar tidak menyamakan pendaftaran/shortlist dengan hasil kolaborasi. | B: BP-16, BP-18; definisi operasional U | Target/jendela belum disahkan. Jangan mengulang denominator setiap perubahan versi atau menghitung satu penyedia/pool berkali-kali untuk memperbesar supply. |
| BR-OPPORTUNITY-026 | Ranking/penjelasan P1 harus dapat dipahami dari kriteria dan sumber yang boleh digunakan; tie/missing preferensi menyertakan alasan dan keputusan manusia yang berwenang. AI/skor universal, pembayaran kompleks dan integrasi lanjutan mengikuti fase blueprint. | B: BP-06 §6.1, BP-13, BP-17 | Tidak mengarang bobot, nilai normalisasi, score trust atau model ranking legal/tervalidasi. Mekanisme urutan final DEC-018. |

### Penemuan peluang dari sisi penyedia

**Usulan desain.** Individu dan perusahaan yang mencari pekerjaan dapat membuka daftar peluang yang diizinkan bagi konteks aktif. Penyedia memilih kategori, cara pelaksanaan atau lokasi, dan dapat mencari dengan kata kunci. Peluang yang masih menerima respons ditampilkan secara default. Pemilik peluang mengendalikan pemirsa dan informasi yang boleh dilihat. Membuka hasil pencarian memberi akses sesuai izin yang berlaku pada saat baca.

Peluang yang relevan dapat ditinjau lalu direspons melalui fitur pengajuan minat. Relevansi membantu menemukan peluang. Kelayakan tetap ditetapkan dari kriteria dan bukti dalam evaluasi. Penyedia tidak memperoleh akses proyek dari pencarian, pembukaan detail, atau respons. Bila kesempatan ditutup atau izin dicabut, detail dan tombol pengajuan mengikuti kondisi efektif. Pengajuan yang sudah dikirim tetap mengikuti aturan riwayat dan aksesnya sendiri.

Rancangan awal mengusulkan daftar dan filter dasar. Pemberitahuan peluang baru berbasis preferensi merupakan opsi terpisah. Keputusan DEC-003 dan DEC-013 menetapkan apakah daftar dan filter masuk pilot. Kanal dan pengiriman mengikuti DEC-009. [Spesifikasi layar dan kriteria uji](../02-features/03-opportunity.md#penemuan-peluang-oleh-penyedia)

## 7. Lifecycle terpisah
Semua nama status detail berikut U. Alur tahap utama mengikuti B: **draft → published → selection → decision → closed**. Reason, workflow approval, evaluasi kandidat dan outcome Join merupakan dimensi terpisah.

### 7.1 Peluang
| Dari | Pemicu / aktor / syarat | Ke | Efek |
|---|---|---|---|
| belum ada | Pemilik berhak membuat kebutuhan | draft | Hanya pemirsa draf, minimum/gap dicatat |
| draft | Otoritas publish menyetujui versi/minimum/kriteria/pemirsa/aturan respons | published | Discovery sesuai izin, bukan grant kerja |
| published | Evaluator memulai proses seleksi untuk versi berlaku | selection | Kandidat/respons dinilai; aturan penerimaan respons tetap mengikuti jendela yang ditetapkan |
| selection | Approver menetapkan keputusan sah atau usulan penutupan tanpa pilihan | decision | Referensi keputusan/alasan, belum berarti Join active |
| decision | Approver menutup dengan selected/cancelled/no-suitable dan alasan | closed | Tutup penerimaan respons baru; simpan rujukan outcome Join terpisah |
| draft/published/selection | Pemilik/approver sah membatalkan atau menetapkan tak dilanjutkan | decision | Catat alasan dan lanjut prosedur close, tidak menghapus sumber |
| decision | Keputusan dicabut/diminta review ulang sebelum closed dengan otoritas tepat | selection | Putusan lama tertaut, versi/basis baru dievaluasi; tidak mereset riwayat |
| closed | Tidak ada transisi pembukaan ulang pada baseline P1 usulan | closed | Perubahan metadata/outcome Join tertaut boleh tercatat dengan hak sah; pencarian baru ID baru |

Menutup draft yang dibatalkan harus mungkin tanpa memaksa melengkapi semua field publikasi; cukup identitas, otoritas dan alasan penutupan. Keterlambatan respons bukan transisi otomatis ke closed. Jika membolehkan hold/pause di masa depan, tentukan policy jelas; saat ini cukup flag needs-review yang menahan aksi terkait, tidak menciptakan tahap utama tambahan.

### 7.2 Respons dan klarifikasi
| Objek | Transisi usulan | Syarat / efek |
|---|---|---|
| Respons | draft → submitted | Penyedia sah, versi kebutuhan/party/lingkup jelas, jendela atau admission exception sah |
| Respons submitted | Versi perbaikan submitted tertaut | Aturan periode/perubahan mengizinkan; basis penilaian lama tidak ditimpa |
| Respons | draft/submitted → withdrawn | Pihak sah menarik; hentikan pertimbangan lanjutan yang bergantung, tangani komitmen melalui modul pemilik |
| Klarifikasi | requested → answered / cancelled | Target eligible menjawab untuk objek/versi/tujuan berizin atau pihak berhak membatalkan |
| Klarifikasi requested | Tetap requested jika pesan gagal/diam | Delivery terpisah; pengingat/masa akhir belum ditetapkan, tidak auto-accept |

Reviewer boleh menandai respons perlu perbaikan sebagai status evaluasi, bukan mengedit jawaban penyedia. Respons submitted belum membuktikan mandat menandatangani perjanjian/komitmen final.

### 7.3 Evaluasi dan keputusan
| Dimensi | Nilai usulan | Makna |
|---|---|---|
| applicability kriteria | berlaku / tidak berlaku dengan dasar sah / belum ditetapkan | Yang belum ditetapkan menghalangi kesimpulan layak otomatis |
| hasil wajib | meets / fails / unknown | Hanya untuk kriteria yang berlaku dan dengan sumber/versi |
| kelayakan agregat | eligible / ineligible / needs-information | Aturan bagian 4; eligibility dibatasi versi/paket, perlu review bila basis berubah |
| validity evaluasi | current / needs-review | Terpisah dari hasil; current bukan verifikasi universal atau jaminan kapasitas |
| shortlist | reference aktif/ditarik dengan label hasil | Tidak memindahkan kandidat menjadi peserta |
| keputusan | proposed → approved / rejected; approved → rescinded sebelum close sesuai policy | Approver dan dasar tercatat; pending approval bukan pemenang |
| outcome Join | pending / accepted / declined / failed-or-needs-action sebagai metadata pelaporan | Nama final diselaraskan Join nanti; bukan override state partisipasi |

Jika keputusan basisnya berubah atau izin hilang, current tidak dipertahankan hanya karena data ada pada snapshot. Evaluasi lama tetap historis sesuai hak/retensi. Pilihan pihak untuk satu paket tidak memberi akses penawaran kandidat lain atau proyek di organisasi lain.

## 8. Visibilitas, bukti dan tanggung jawab
| Informasi | Pemilik/evaluator | Kandidat | Operasi |
|---|---|---|---|
| Ringkasan peluang | Sesuai peran | Sesuai pemirsa publikasi/undangan | Sesuai tugas, bukan akses seluruh proyek |
| Detail kebutuhan/paket/kriteria | Sesuai hak, otoritas edit terpisah | Hanya yang diperlukan untuk seleksi dan disetujui | Lingkup bantuan |
| Respons/komersial kandidat | Evaluator/approver yang berhak | Milik sendiri sesuai party; tidak penawaran pesaing | Kasus/sourcing yang ditugaskan |
| Bukti kemampuan | Izin objek/tujuan/evaluator efektif | Memilih konten yang berhak dibagi | Reviewer sah sesuai kasus |
| Catatan internal preferensi/keputusan | Pemilik proses berhak | Ringkasan alasan yang diperbolehkan, tidak detail pesaing privat | Akses terkontrol dan audit |
| Riwayat/snapshot | Minimal yang sah untuk tujuan keputusan, evaluasi hak saat akses | Hak data masing-masing | Retensi/ekspor/moderasi sesuai policy |

Menilai bukti privat untuk keuntungan tersembunyi tanpa izin tujuan evaluasi tetap tidak diperbolehkan. Grant akses seleksi tidak menjadi grant pelaksanaan. Pencabutan izin berlaku pada pembacaan/penggunaan baru termasuk search, ekspor, notifikasi dan graph; hasil historis tidak menjamin pembaca dapat membuka berkasnya selamanya.

## 9. Pengecualian dan proses penanganan
| Keadaan | Respons | Pemilik |
|---|---|---|
| Kebutuhan/kriteria belum jelas | Tahan publish/kelayakan, bantu rumuskan; catat gap tanpa angka rekaan | Pemilik kebutuhan, produk/operasi |
| Syarat wajib fails atau unknown | Jangan ditutup preferensi; beri alasan terhadap versi dan minta data bila relevan | Evaluator; approver untuk perubahan sah |
| Mitra lama/undangan langsung | Boleh mempercepat discovery, tidak melewati batas syarat/approval/penerimaan peran | Pemilik kebutuhan/Join |
| Bukti kurang/privat/kedaluwarsa | Jangan bocorkan atau mengasumsikan pass/score buruk; minta izin/data sesuai kebutuhan | Kandidat, evaluator, Trust |
| Unit/harga/tanggal tidak sebanding | Tahan agregasi/perbandingan setara; minta basis/konversi yang disahkan | Pemilik kebutuhan dan penyedia |
| Kriteria/jadwal/ketentuan material berubah | Versi baru, approval, dampak/pemberitahuan relevan dan review basis kandidat | Pemilik/approver, DEC-017 |
| Kandidat memperbaiki/menarik respons | Versi/penarikan tertaut; evaluasi ulang yang relevan, bukan overwrite | Penyedia/evaluator |
| Respons terlambat atau perpanjangan | Policy/basis keputusan eksplisit; tidak mengubah cutoff diam-diam | Pemilik/approver, DEC-017 |
| Tidak ada kandidat atau semua belum dapat dinilai | Bedakan supply kurang, akses/gap data, pencarian belum memadai dan kegagalan proses | Operasi/evaluator; close beralasan |
| Dua penyedia dipilih untuk satu/lebih paket | Periksa pembagian/cakupan dan syarat per pihak/gabungan yang sah | Approver/Join; DEC-018 |
| Kandidat terpilih menolak Join | Catat selected-not-joined; tindak lanjut sesuai tahap/policy, closed lama tidak ditimpa | Pemilik kebutuhan/Join |
| Otoritas evaluator/approver dicabut saat proses | Aksi berikutnya ditolak; siapa mengganti perlu otoritas sah, riwayat tetap | Identity/organisasi |
| Konflik versi/permintaan berulang/pesan gagal | Evaluasi ulang status, tidak menggandakan respons/keputusan/grant; delivery terpisah | Sistem/operasi kasus |
| Dugaan konflik kepentingan/penilaian tidak tepat | Kasus/keberatan, jejak alasan dan reviewer berwenang, tidak tuduhan otomatis fakta | Pemilik proses/moderasi, DEC-018 |
| Kontrak sudah aktif lalu kebutuhan dibatalkan | Perubahan hubungan kerja lewat Join/Agreement; bukan auto-cancel lewat close peluang | Koordinator/para pihak |

## 10. Operasi manual, audit dan metrik
P1 boleh manual: bantu menyusun kebutuhan/kriteria, kurasi pencarian, menghubungkan sumber kandidat, memeriksa kelengkapan, meminta klarifikasi dan merangkum perbandingan. Catat sumber, pelaku/konteks, waktu/biaya pelayanan dan apa yang masih belum diketahui. Tim tidak menghubungi pihak luar atau mengambil keputusan pelanggan tanpa instruksi/otoritas.

Audit mengikuti Identity: logical_action_id, actor/party, objek/versi, sumber kewenangan/izin, waktu efektif/rekam, keputusan/alasan dan bukti acceptance yang memang ada. Bukti keputusan penting tersimpan konsisten dengan perubahan; log tidak menjadi salinan bebas dokumen pesaing/klien privat. Unknown hasil simpan ditinjau ulang sebelum retry.

| Metrik usulan | Definisi / sumber | Batas |
|---|---|---|
| Waktu ke kandidat layak | Dari published_at kohor peluang sampai evaluasi eligible pertama pada versi yang berlaku; sumber publish dan penilaian | Laporkan yang belum dapat kandidat beserta umur/statusnya; bila revisi mengubah basis, beri penanda versi dan kebijakan kohor, bukan reset jam diam-diam |
| Tingkat kebutuhan mendapat kandidat | Kebutuhan dengan eligible / kebutuhan yang melewati jendela pencarian yang disahkan | Pending belum matang terpisah; gap akses/supply/proses diketahui, pembatalan tetap terlihat menurut aturan kohor |
| Respons | Undangan/permintaan yang mendapat respons eligible actor dalam jendela / seluruh undangan/permintaan yang matang | Respons bukan layak/Join accepted; retry/duplikat tidak menambah numerator |
| Shortlist/decision conversion | Tahap kandidat relevan→eligible→shortlist→selected pada scope/versi/kohor jelas | Kandidat needs-info di shortlist diberi label dan tidak dihitung eligible |
| Mulai kolaborasi | Peluang yang menghasilkan kolaborasi aktif / peluang dengan proses seleksi telah berakhir sesuai definisi | Selected-not-joined dipisah; closed-selected belum berarti active |
| Alasan kebutuhan tidak terpenuhi | Distribusi alasan closed/gap: cancelled, no-suitable, kurang informasi, akses, proses/supply | Alasan laporan bukan fakta tunggal tentang mutu penyedia |
| Beban operasi | Menit/biaya bantuan kebutuhan, sourcing dan evaluasi per peluang/organisasi/kasus | Aktual/estimasi dilabeli, tidak mengarang tarif/target |
| Mutu keputusan | Koreksi/banding, perubahan kriteria, kelayakan yang perlu review dan outcome Join menurut kohor | Bukan skor reputasi otomatis, tidak membuka data privat lintas pihak |

Jendela, ambang dan target belum dipilih (DEC-017/018, Insights). North Star BP-16 tetap kolaborasi selesai dan hasil dikonfirmasi; banyak peluang/shortlist/keputusan bukan penggantinya. Identitas kebutuhan baru yang tertaut harus mencegah penghitungan ulang kebutuhan yang sama tanpa penjelasan.

## 11. Contoh dan skenario bisnis
A pemilik proyek implementasi, B penyedia teknologi, C implementasi dan D profesional keamanan independen mengikuti BP-11 sebagai ilustrasi. Tidak ada harga, kapasitas atau keputusan klien nyata yang dihasilkan.

| ID | Given | When | Then / batas | BR terkait |
|---|---|---|---|---|
| SC-OPPORTUNITY-001 | organisasi A punya pemilik kebutuhan namun editor hanya admin tanpa otoritas publish | ia menyusun dan menerbitkan kebutuhan | draf dapat disusun jika hak edit ada; publish/keputusan ditahan tanpa hak yang diperlukan, pihak pemilik/lingkup tercatat | BR-OPPORTUNITY-001, BR-OPPORTUNITY-010 |
| SC-OPPORTUNITY-002 | kebutuhan menyatakan kapasitas minimum per minggu dan sertifikasi wajib untuk pelaksana | kriteria ditetapkan sebelum publish | bedakan wajib/preferensi, subjek/paket, unit/periode, bukti diterima dan evaluator; kategori umum saja tidak cukup | BR-OPPORTUNITY-002, BR-OPPORTUNITY-019 |
| SC-OPPORTUNITY-003 | kandidat memenuhi dua syarat tetapi bukti syarat ketiga tidak boleh dipakai evaluator | kelayakan dinilai | syarat ketiga unknown, hasil menunggu informasi dan bukan layak; tidak membuka bukti privat atau menurunkan reputasi | BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-008 |
| SC-OPPORTUNITY-004 | kandidat gagal syarat wajib tetapi preferensi/harga sangat baik dan sudah dikenal | shortlist/keputusan hendak dibuat | preferensi tidak meloloskan wajib; shortlist bila disimpan harus dilabeli tidak layak dan keputusan terpilih ditahan | BR-OPPORTUNITY-005, BR-OPPORTUNITY-012, BR-OPPORTUNITY-017, BR-OPPORTUNITY-018 |
| SC-OPPORTUNITY-005 | kandidat punya 2 orang/hari, kebutuhan memakai jam/minggu dan harga tidak dibagikan | perbandingan diminta | tidak mengonversi unit/kurs tanpa aturan, tidak mengisi harga nol dan tidak menganggap unknown meets | BR-OPPORTUNITY-003, BR-OPPORTUNITY-007 |
| SC-OPPORTUNITY-006 | mitra B ditemukan lewat pencarian serta diundang sebagai mitra lama dengan dua offering satu pool | daftar kandidat dan metrik disusun | catat sumber terpisah tanpa menghitung B/pool dua kali sebagai supply independen; tidak membuat reservasi | BR-OPPORTUNITY-006, BR-OPPORTUNITY-025 |
| SC-OPPORTUNITY-007 | kandidat profesional D merespons atas identitas sendiri untuk kebutuhan versi v | respons dikirim dan kemudian diperbaiki sah | party/actor, versi kebutuhan, lingkup/pengecualian/bukti tercatat; perbaikan menjadi versi tertaut, bukan kontrak/grant proyek | BR-OPPORTUNITY-014, BR-OPPORTUNITY-015 |
| SC-OPPORTUNITY-008 | tenggat respons T berlalu ketika seleksi masih berjalan dan policy terlambat belum ada | respons terlambat atau extension diminta | tahan aksi yang bergantung keputusan, jangan auto-close seleksi atau menerima diam-diam; zona/aturan/perubahan dicatat | BR-OPPORTUNITY-013, BR-OPPORTUNITY-011 |
| SC-OPPORTUNITY-009 | klarifikasi meminta bukti tertentu yang relevan dan berizin | pesan terkirim tanpa jawaban lalu target menjawab | diam bukan konfirmasi; jawaban sah memperbarui evaluasi kriteria terkait dengan sumber/versi, bukan seluruh kriteria otomatis meets | BR-OPPORTUNITY-016, BR-OPPORTUNITY-003, BR-OPPORTUNITY-009 |
| SC-OPPORTUNITY-010 | kriteria v diubah agar kandidat favorit tampak memenuhi | perubahan dipublikasikan atau evaluasi lama dipakai lagi | butuh otoritas/versi/dampak/pemberitahuan dan evaluasi ulang yang relevan; tidak melonggarkan diam-diam atau menimpa keputusan lama | BR-OPPORTUNITY-009, BR-OPPORTUNITY-011, BR-OPPORTUNITY-012 |
| SC-OPPORTUNITY-011 | dua paket berbagi syarat untuk masing-masing pelaksana dan satu tim memakai pool sama | gabungan kandidat dipilih | cek syarat per subjek/paket dan kriteria bersama; sertifikasi satu pihak tidak dipinjamkan, kapasitas tak digandakan | BR-OPPORTUNITY-019, BR-OPPORTUNITY-007 |
| SC-OPPORTUNITY-012 | evaluator mengusulkan kandidat layak atau ranking seri | approver belum menyetujui | tetap usulan/shortlist; tie diberi alasan, tidak ada pemenang otomatis dari skor/harga/paket berbayar | BR-OPPORTUNITY-018, BR-OPPORTUNITY-026, BR-OPPORTUNITY-005 |
| SC-OPPORTUNITY-013 | kandidat dipilih sah lalu menolak Join atau belum menyepakati peran/ketentuan | peluang ditutup selected dan handoff dilaporkan | terpilih dan outcome Join tercatat terpisah, tidak mengaktifkan kolaborasi/tugas/pembayaran; selected-not-joined tidak hilang dari laporan | BR-OPPORTUNITY-020, BR-OPPORTUNITY-025 |
| SC-OPPORTUNITY-014 | kebutuhan dibatalkan/tidak memperoleh kandidat sesuai/ingin mencari ulang setelah closed | pemilik menutup atau mencoba membuka ulang | catat alasan/otoritas/gap, closed lama tidak ditimpa; pencarian baru tertaut dengan ID baru sesuai usulan baseline, kontrak aktif tak batal otomatis | BR-OPPORTUNITY-021, BR-OPPORTUNITY-022 |
| SC-OPPORTUNITY-015 | operasi membantu pencarian manual dan dua approver memakai versi lama saat hak salah satunya dicabut | keputusan/retry dan pengiriman pesan berjalan | catat sumber/aktor/waktu layanan; tolak keputusan usang/tak berhak, retry tak menggandakan dan pesan gagal bukan acceptance | BR-OPPORTUNITY-023, BR-OPPORTUNITY-024 |
| SC-OPPORTUNITY-016 | supply/metrik diambil dari kandidat tampil, unknown, layak dan terpilih yang berbeda | laporan dihitung atau ranking AI diminta pada P1 | gunakan definisi/kohor/jendela eksplisit beserta kasus tak terpenuhi/pending; tidak menganggap profil/shortlist sebagai kolaborasi atau memaksakan bobot/AI rekaan | BR-OPPORTUNITY-004, BR-OPPORTUNITY-025, BR-OPPORTUNITY-026 |

Ke-16 SC ini adalah skenario peninjauan bisnis, bukan hasil tes atau AC aplikasi. Sesi6 telah menurunkan AC-OPPORTUNITY-001–062 beserta alur layar/field/error pada SPEC-OPPORTUNITY; seluruhnya belum dieksekusi.

Skenario variasi SC-OPPORTUNITY-001. Seorang pemilik usaha bertindak atas nama sendiri untuk membuka pekerjaan pembuatan situs profil. Draf merujuk pihak individu. Penerbitan, pemilihan penyedia dan penyerahan ke Join masing-masing memeriksa kembali otoritas. Jika akun membuka aksi dalam konteks organisasi tanpa mandat yang sesuai, aksi ditolak dan pemilik draf tetap individu. [Simulasi lintas modul](../04-delivery/acceptance-scenarios.md#varian-del-02--individu-sebagai-pemberi-pekerjaan)

## 12. Turunan fitur dan kontrak lintas modul
Seluruh paket berikut kini substantif dalam [SPEC-OPPORTUNITY](../02-features/03-opportunity.md), 10 fitur/62 AC; bukan hasil implementasi atau approval. Pemetaan langsung ada di traceability.
| ID spesifikasi | Paket | BR yang harus dicakup | Sumber |
|---|---|---|---|
| FEAT-OPPORTUNITY-001 | Kebutuhan, paket kerja dan penyusunan draf | BR-OPPORTUNITY-001, BR-OPPORTUNITY-002, BR-OPPORTUNITY-019 | BP-04; BP-06 §6.1; BP-07; BP-09; BP-11 |
| FEAT-OPPORTUNITY-002 | Kriteria wajib/preferensi dan kebijakan evaluasi | BR-OPPORTUNITY-002, BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-005, BR-OPPORTUNITY-007, BR-OPPORTUNITY-012 | BP-02; BP-06 §6.1; BP-12 |
| FEAT-OPPORTUNITY-003 | Publikasi, pemirsa dan aturan tenggat | BR-OPPORTUNITY-008, BR-OPPORTUNITY-010, BR-OPPORTUNITY-013 | BP-06 §6.1; BP-08; BP-12; BP-13 |
| FEAT-OPPORTUNITY-004 | Pencarian, sumber kandidat dan perbandingan | BR-OPPORTUNITY-004, BR-OPPORTUNITY-005, BR-OPPORTUNITY-006, BR-OPPORTUNITY-007, BR-OPPORTUNITY-008, BR-OPPORTUNITY-026 | BP-03; BP-05; BP-06 §6.1; BP-13; BP-17 |
| FEAT-OPPORTUNITY-005 | Respons/minat kandidat dan perbaikannya | BR-OPPORTUNITY-013, BR-OPPORTUNITY-014, BR-OPPORTUNITY-015, BR-OPPORTUNITY-024 | BP-06 §6.1; BP-06 §6.2; BP-08; BP-12 |
| FEAT-OPPORTUNITY-006 | Klarifikasi, bukti dan penilaian kelayakan | BR-OPPORTUNITY-003, BR-OPPORTUNITY-004, BR-OPPORTUNITY-008, BR-OPPORTUNITY-009, BR-OPPORTUNITY-012, BR-OPPORTUNITY-016 | BP-06 §6.1; BP-07; BP-10; BP-12 |
| FEAT-OPPORTUNITY-007 | Versi kebutuhan, perubahan dan dampak seleksi | BR-OPPORTUNITY-009, BR-OPPORTUNITY-011, BR-OPPORTUNITY-012, BR-OPPORTUNITY-022, BR-OPPORTUNITY-024 | BP-08; BP-09; BP-12; BP-16 |
| FEAT-OPPORTUNITY-008 | Shortlist, persetujuan keputusan dan paket | BR-OPPORTUNITY-005, BR-OPPORTUNITY-017, BR-OPPORTUNITY-018, BR-OPPORTUNITY-019, BR-OPPORTUNITY-026 | BP-04; BP-06 §6.1; BP-08; BP-09; BP-11 |
| FEAT-OPPORTUNITY-009 | Serah terima Join dan penutupan peluang | BR-OPPORTUNITY-015, BR-OPPORTUNITY-020, BR-OPPORTUNITY-021, BR-OPPORTUNITY-022 | BP-06 §6.2; BP-08; BP-09; BP-13 |
| FEAT-OPPORTUNITY-010 | Operasi pencarian, audit, notifikasi dan metrik | BR-OPPORTUNITY-006, BR-OPPORTUNITY-013, BR-OPPORTUNITY-023, BR-OPPORTUNITY-024, BR-OPPORTUNITY-025 | BP-12; BP-14; BP-16; BP-18; BP-19 |

| Modul | Input / output | Batas |
|---|---|---|
| Identity | Pemilik/actor/party, otoritas publish/evaluasi/keputusan, hak seleksi/resource | Membership/admin bukan otoritas komersial atau grant proyek otomatis |
| Capability | Offering/versi, unit/basis/periode/freshness, sumber/bukti/izin dan informasi kurang | Unknown bukan nol; pool tidak digandakan, available bukan reservasi |
| Trust | Pemeriksaan/konfirmasi berlingkup, sumber/versi/tanggal dan batas bukti | Kelayakan terhadap syarat tidak menjadi reputasi universal; pembelian paket bukan mutu lebih tinggi |
| Join | Keputusan dan scope terpilih, pihak/actor, versi kebutuhan/respons, basis eligible dan syarat handoff | Join memeriksa approval/penerimaan/peran/akses efektif; selected-not-joined terpisah |
| Agreement | Lingkup/komersial awal dan perubahan yang berdampak | Harga indikatif/respons bukan kontrak; pembatalan peluang tidak membatalkan kewajiban otomatis |
| Operations/Insights | Gap kandidat, alasan close, outcome Join, sumber/aktor/waktu bantuan dan kohor | Definisi metrik/jendela eksplisit, tanpa pendaftaran/shortlist mengganti kolaborasi berhasil |
| Access-data/Integrations | Izin tujuan/resource, referensi perubahan/versi dan logical action | Snapshot/delivery/search tidak melewati pencabutan; kanal/API/broker belum dipilih |

## 13. Risiko, keputusan dan batas kesiapan
| Risiko/asumsi | Bukti yang perlu dikumpulkan | Respons |
|---|---|---|
| Kebutuhan terlalu umum atau syarat sulit dinilai | Contoh kebutuhan nyata dan cara pembeli menilai kecukupan bukti | DEC-001/016; minimum dan logika evaluasi terjelaskan |
| Mitra dikenal/harga/preferensi melewati syarat wajib | Kasus pilihan, alasan dan gap yang ditinjau | DEC-018; pemisahan layak, shortlist, usulan dan approved |
| Kriteria/tenggat berubah tanpa kesetaraan basis | Riwayat perubahan, kandidat terdampak, klarifikasi/keberatan | DEC-017; approval/version/review yang konsisten |
| Data privat bocor lewat evaluasi/perbandingan | Peta resource/pemirsa/tujuan termasuk catatan internal | DEC-007/015; izin efektif dan respons aman |
| Unknown dianggap kegagalan atau supply tak ada | Alasan kurang data/akses, unit, freshness, proses pencarian | Tiga nilai dan alasan aman, bukan skor buruk |
| Multi-paket/tim menggandakan kapasitas/sertifikat | Cakupan syarat per subjek dan pool yang diketahui | DEC-016/018; jangan agregasi tanpa dasar |
| Selected dianggap proyek aktif | Outcome Join dan persetujuan/peran/ketentuan | Serah terima serta status terpisah |
| Metrik membesar karena versi/round/duplikat | Kohor/ID peluang/provider, reason close dan outcome Join | DEC-017/018; jejak kebutuhan awal dan angka yang dapat dijelaskan |

DEC-016 menetapkan minimum peluang, jenis/lingkup kriteria/operator, applicability dan bukti/konversi. DEC-017 menetapkan tenggat/perpanjangan/perubahan material serta identitas pencarian ulang/kohor. DEC-018 menetapkan metode preferensi/urutan/tie, otoritas/approval/konflik kepentingan, multi-paket dan arti transisi handoff. Semuanya OPEN dan bukan syarat berhenti menulis bagian independen.

Dokumen ini memenuhi cakupan draf bisnis untuk ditinjau: aktor/otoritas, proses, lifecycle, aturan, pengecualian, operasi/metrik, contoh dan kontrak. Spesifikasi aplikasi/62 AC kini tersedia sebagai draf review-ready, belum diuji; keputusan produksi/validasi pasar tetap belum selesai. Sesi berikutnya adalah bisnis Join; pendalaman sesi 33 meninjau ulang setelah Join/Agreement/Trust/access-data tersedia.

## Pendalaman33 —17 November2026
[Review lengkap](../00-governance/reviews/33-opportunity.md) menuntaskan checkpoint parsial:62 varian per-AC,20 fixture,mandatory/basis validity,seleksi/cancel/handoff/kohor dan4 isu policy DEC016/017/018 terkait.26 BR/62 AC sumber tetap,belum software execution/approved.
Penjelas U:shortlist dapat needs-information dengan label,tetapi approve perlu current eligibility/mandate/quorum/basis berizin. Dua approver exclusive scope memakai expected revision,tidak boleh dua winner dari basis usang. Changed criteria/response/rights perlu reassessment;known/paid/preference tinggi bukan override wajib.
Cutoff respons bukan auto-close selection;late exception dan material change perlu policy/authority explicit. Baseline P1 closed terminal,new search source ID linked danround/cohort units belum dipilih. Withdraw response/rescind pre-close/cancel opportunity tidak membatalkan kontrak aktif Join/Agreement. Selected-not-joined bukan active/accepted/paid/NSM.
Report sumber/definition/unit/cohort/window/timezone/cutoff/coverage/maturity/unknown,cancelled/no-suitable/pending/late search tidak hilang demi angka bagus. Source-effective/applied/delivery danhistory-current assessment terpisah;unknown audit/effect reconcile sebelum retry.
Keputusan parameter/source rights/phase tetap OPEN,tanpa SLA/bobot/harga/kuorum/legalitas/pilot rekaan. Sesi33 review draf selesai;next34 Join setelah checkpoint,pendalaman akhir43–45 tetap perlu.
