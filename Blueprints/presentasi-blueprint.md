# Newong — dari kebutuhan pekerjaan sampai hasil kerja mitra diterima

**Presentasi proyek · 22 November 2026 · Draf untuk pembahasan pemilik**  
ID dokumen: PRES-01. Fase: rancangan bisnis dan pilot MVP. Dasar penyusunan: [blueprint perusahaan](Business_Orchestration_Network.md), bagian 1–18 dan 20, serta [peta alur](peta-alur.md).

## 1. Mengapa proyek ini ada?

Bayangkan perusahaan A sudah mendapat proyek integrasi. Timnya paham kebutuhan klien, tetapi memerlukan teknologi dari perusahaan B. A mengenal beberapa vendor. Yang sulit adalah memastikan vendor mana yang mampu mengerjakan paket itu pada waktunya, data apa yang harus disediakan A, dan siapa yang berhak menyatakan hasilnya layak dipakai.

**Newong adalah rancangan layanan untuk menemukan kemampuan di luar perusahaan dan mengelola kerja sama sampai hasilnya dikonfirmasi.** Bagi A, nilainya adalah mendapat hasil yang bisa diperiksa. Bagi B, nilainya adalah mendapat pekerjaan dengan lingkup yang jelas dan bukti kontribusi yang dapat digunakan kembali sesuai izin. Contoh A dan B di presentasi ini adalah ilustrasi untuk memahami rancangan.

## 2. Siapa yang membutuhkan dan apa yang berubah?

| Pihak | Kesulitan dalam satu proyek | Yang bisa dilakukan melalui Newong |
|---|---|---|
| Koordinator A | Daftar kontak belum menjawab siapa yang mampu dan tersedia. | Menuliskan kebutuhan dan membandingkan pengalaman, kapasitas serta ketersediaan calon mitra. |
| Wakil A dan B | Kedua pihak bisa membaca percakapan yang sama tetapi mengharapkan keluaran berbeda. | Menyetujui versi paket yang menyebut keluaran, tanggung jawab, kriteria dan pemberi putusan. |
| Pelaksana B | Tugas terlihat terlambat padahal data uji dari A belum tersedia. | Menunjukkan masukan yang ditunggu, pemiliknya, dan pekerjaan yang terdampak. |
| Pemeriksa A | Pesan “sudah selesai” belum menunjukkan versi apa yang layak diterima. | Memeriksa kiriman terhadap kriteria, mencatat temuan, lalu menerima versi tertentu atau meminta perbaikan. |

Calon pembeli utama adalah **organisasi koordinator** yang berulang kali mengelola proyek lintas pihak. Vendor dan profesional yang diundang dapat ikut pada proyek sesuai peran. Segmen pertama dan kesediaan pembelinya membayar perlu dibuktikan melalui pilot.

### Empat kombinasi pemberi dan penerima pekerjaan

| Pemberi pekerjaan | Penerima pekerjaan | Contoh pembuatan situs profil |
|---|---|---|
| Individu | Individu | Seorang pemilik usaha menugaskan pengembang web independen untuk membuat situs profil usahanya. |
| Individu | Perusahaan | Seorang pemilik usaha menugaskan perusahaan penyedia jasa pengembangan web untuk membuat situs profil usahanya. |
| Perusahaan | Individu | Sebuah organisasi menugaskan pengembang web independen untuk membuat situs profil organisasi. |
| Perusahaan | Perusahaan | Sebuah organisasi menugaskan perusahaan penyedia jasa pengembangan web untuk membuat situs profil organisasi. |

Pemberi dan penerima sama-sama memakai Newong sejak pekerjaan dibuat sampai hasilnya diterima. Jika perusahaan menerima paket kerja, perusahaan bertanggung jawab atas hasil dan dapat menugaskan anggota tim sebagai pelaksana. Keempat kombinasi menjelaskan cakupan konsep. Pilot masih perlu menetapkan kombinasi yang diuji terlebih dahulu. [Cakupan konsep dan keputusan pilot](Business_Orchestration_Network.md#siapa-yang-bisa-memberi-dan-menerima-pekerjaan)

## 3. Bagaimana empat bagian Newong bekerja bersama?

| Sistem inti | Pertanyaan yang dijawab | Apa yang diteruskan |
|---|---|---|
| Jaringan kemampuan | Siapa yang mungkin cocok dan bukti apa yang boleh dilihat? | Kebutuhan, calon mitra dan bukti relevan untuk dinilai oleh koordinator. |
| Join dan kesepakatan | Atas nama siapa seseorang bertindak dan apa yang disetujui kedua pihak? | Peserta aktif, paket berversi, penanggung jawab, syarat dan kriteria penerimaan. |
| Operasi pekerjaan | Siapa mengerjakan apa, dan versi hasil mana yang sedang diperiksa? | Tugas, kiriman, temuan dan putusan atas hasil. |
| Orkestrasi antarperusahaan | Pihak mana menunggu masukan dan siapa yang dapat membuka hambatan? | Kebutuhan masukan, status serah terima dan tindak lanjut kepada pihak terkait. |

Keanggotaan di B menunjukkan afiliasi. Mandat menentukan apakah seseorang boleh menyepakati paket atas nama B. Akses proyek menentukan berkas dan tindakan yang tersedia baginya. Ketiganya diperiksa sesuai tindakan yang diminta. [Peta modul dan diagram tiap fitur](peta-alur.md#indeks-modul)

## 4. Bagaimana dua pihak mulai bekerja?

A membutuhkan integrasi yang berjalan di lingkungan uji beserta panduan serah terima. Kedua keluaran ini menentukan apa yang dicari saat memilih mitra dan apa yang kelak diperiksa.

```mermaid
flowchart TD
  A["A menetapkan kebutuhan dan keluaran"] --> B{"Ada calon mitra yang dikenal?"}
  B -->|Ada| C["A mengundang calon mitra"]
  B -->|Belum| D["A mencari dan menilai bukti kemampuan"]
  D --> C
  C --> E{"Calon bersedia membahas paket?"}
  E -->|Tidak| D
  E -->|Ya| F["Wakil A dan B membahas paket dan kriteria"]
  F --> G{"Versi paket disepakati oleh wakil bermandat?"}
  G -->|Perlu revisi| F
  G -->|Ya| H{"Partisipasi dan izin untuk aksi sudah efektif?"}
  H -->|Belum| I["Tahan aksi dan lengkapi syarat yang kurang"]
  I --> H
  H -->|Ya| J["Pelaksana mengakses pekerjaan sesuai peran"]
```

Kesediaan membahas paket membuka pembicaraan. Persetujuan mengikat pada versi yang disepakati. Jika paket sudah aktif tetapi izin berkas masih tertunda, tindakan pada berkas tersebut tetap tertahan. [Spesifikasi Join](02-features/04-join.md) · [Spesifikasi Agreement](02-features/05-agreement.md)

## 5. Bagaimana tim tahu proyek benar-benar menghasilkan sesuatu?

```mermaid
flowchart TD
  A{"Data uji dari A siap dipakai?"}
  A -->|Belum| B["Koordinator mencatat hambatan dan meminta data kepada A"]
  B --> A
  A -->|Ya| C["B menyelesaikan tugas dan mengirim versi hasil"]
  C --> D{"Pemeriksa A menyatakan kriteria terpenuhi?"}
  D -->|Perlu perbaikan| E["A mencatat temuan pada versi yang diperiksa"]
  E --> F["B memperbaiki dan menyerahkan versi berikutnya"]
  F --> D
  D -->|Ya| G["A mencatat penerimaan hasil dan versinya"]
  G --> H{"Seluruh lingkup yang disepakati sudah diterima?"}
  H -->|Belum| I["Lanjutkan paket yang tersisa"]
  H -->|Ya| J["Catat satu kolaborasi berhasil"]
```

Misalnya, integrasi berjalan tetapi panduan belum diserahkan. B dapat menandai tugas integrasinya selesai. A masih dapat meminta panduan dan memeriksa kiriman berikutnya. **Tugas selesai, hasil diterima, dan pembayaran memiliki bukti masing-masing.** Status dibayar memerlukan catatan keuangan tersendiri. Jika B ingin menampilkan pengalaman proyek, yang boleh dibagikan mengikuti kontribusi, tujuan dan izin. [Simulasi satu proyek](04-delivery/mvp-execution.md) · [Peta serah terima](peta-alur.md)

## 6. Bagaimana layanan ini sampai ke pelanggan?

Usulan distribusinya dimulai dari organisasi yang sudah memiliki proyek nyata. A membawa vendor yang dikenal sehingga pilot dapat berjalan sejak kebutuhan pertama. Jika masih ada kemampuan yang kurang, tim Newong membantu mencari penyedia. Saat mendampingi proyek, tim mencatat bagian yang sulit, waktu bantuan, dan biaya langsung.

```mermaid
flowchart TD
  A["Pilih segmen dan rekrut koordinator dengan proyek nyata"] --> B{"Jaringan pelanggan memenuhi kebutuhan?"}
  B -->|Ya| C["Koordinator mengundang mitra yang sesuai"]
  B -->|Belum| D["Tim membantu mencari kemampuan yang kurang"]
  D --> C
  C --> E["Dampingi proyek sampai hasil diperiksa"]
  E --> F["Amati proyek berikutnya dan uji tawaran berbayar"]
  F --> G{"Manfaat berulang dan biaya layanan mendukung perluasan?"}
  G -->|Belum jelas| H["Pelajari alasan, perbaiki layanan, uji lagi pada segmen awal"]
  G -->|Bukti memadai| I["Pertimbangkan kategori atau wilayah berikutnya"]
```

**Model pendapatan utama dalam blueprint** adalah langganan organisasi koordinator. Pencarian mitra berbantuan, pemeriksaan profil tambahan dan integrasi dapat menjadi layanan tambahan jika cakupannya jelas. Pilot perlu mengungkap manfaat mana yang pantas dibayar dan berapa besar bantuan yang dibutuhkan untuk menyediakannya. Harga dan hasil penjualan belum ditetapkan di sini. [Model komersial dan pengukuran](04-delivery/commercial-operations-metrics.md)

## 7. Bukti apa yang diperlukan sebelum melangkah lebih jauh?

**Ukuran utama adalah jumlah kolaborasi lintas pihak yang berhasil dalam satu periode.** Satu kolaborasi dihitung sekali setelah seluruh lingkup yang disepakati selesai dan hasilnya dikonfirmasi oleh pemberi persetujuan. Jumlah akun, undangan dan kiriman membantu membaca aktivitas di tengah proses.

| Pertanyaan untuk pilot | Bukti yang perlu dikumpulkan |
|---|---|
| Apakah pencarian membantu A? | Waktu sampai kandidat memenuhi syarat dan kebutuhan yang tetap tanpa kandidat. |
| Apakah koordinasi membantu pekerjaan selesai? | Jejak hambatan, pemilik masukan, kiriman berversi, putusan dan pekerjaan yang masih terbuka. |
| Apakah layanan layak dipakai berulang? | Proyek berikutnya yang benar-benar dimulai, alasan membeli atau menolak, serta waktu dan biaya pendampingan per proyek. |

Pilot berfokus pada pencarian sederhana, kesepakatan, dependensi, serah terima dan penerimaan hasil. Rekomendasi AI, skor universal dan pembayaran kompleks masuk pertimbangan fase lanjutan sesuai kebutuhan dan kesiapan proses.

## 8. Keputusan yang diminta dari pemilik

1. **Pilih titik masuk.** Segmen mana yang rutin bekerja dengan mitra, siapa pembelinya, dan jenis proyek apa yang cukup jelas untuk menjadi kasus pertama?
2. **Tetapkan batas pilot.** Alur apa yang wajib bisa dijalankan dari awal sampai akhir, siapa pemberi putusan hasil, dan bantuan apa yang boleh diberikan secara manual?
3. **Sepakati cara menilai hasil.** Bukti apa yang cukup untuk melanjutkan, memperbaiki, atau menghentikan pilot? Tentukan ambangnya sebelum menilai hasil pilot.

Blueprint dan spesifikasi tersedia sebagai draf untuk ditinjau. Pembangunan aplikasi menunggu kejelasan rancangan dan pernyataan siap dari pemilik. [Lembar keputusan pemilik](00-governance/decision-workbook.md) · [Status dan checkpoint](00-governance/progress.md)
