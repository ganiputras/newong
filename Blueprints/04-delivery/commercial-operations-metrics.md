# Detail penagihan, sengketa, pemulihan dan metrik

Draf 21 November 2026 WIB. Contoh memakai data sintetis dan memperluas [alur inti MVP](mvp-detail.md). Pencatatan manual dan pengujian meja dapat dirancang bersama fondasi. Penerbitan tagihan, transfer dana, refund dan perubahan akses produksi mengikuti fase, kewenangan dan kebijakan yang berlaku. [Backlog](implementation-backlog.md)

## Penagihan dan rekonsiliasi

A memakai platform untuk berkolaborasi dengan B. Tagihan layanan platform kepada A dan kewajiban A kepada B berasal dari dua ruang lingkup. Simpan manfaat layanan, payer dan payee secara eksplisit. Sumber penerimaan K1 tetap di Acceptance. Sumber tagihan, alokasi dan bukti penyelesaian dana tetap di Commercial sesuai jenis transaksi.

| Layar dan aksi | Data dan validasi | Status, efek dan penanganan gagal |
|---|---|---|
| Rincian tagihan | Finance melihat pelanggan, pembayar, penerima dana, versi penawaran, periode, baris biaya, nominal dan mata uang. Sebelum issue, cocokkan dasar tagihan dan otoritas. | Draf bermasalah menampilkan alasan penahanan. Tagihan terbit memiliki versi yang bisa ditelusuri. Pengiriman ke pihak berizin dicatat terpisah. |
| Pencocokan dana | Finance memilih sumber dana terkonfirmasi dan mengalokasikannya ke baris tagihan. Cek ruang lingkup pelanggan, payer/payee, mata uang, jumlah tersedia dan revisi sumber. | Bukti dilaporkan, terkonfirmasi, alokasi sebagian, sengketa dan pembalikan tampil terpisah sesuai sumber. Perubahan bersaing memerlukan review atas revisi terbaru. |
| Koreksi dan sengketa tagihan | Pemohon yang berhak memilih baris dan menyertakan alasan serta bukti yang boleh dibaca reviewer. Finance menautkan keputusan atau koreksi ke baris, versi dan ruang lingkup awal. | Sengketa memiliki status sendiri. Koreksi menambah catatan tertaut dengan alasan dan aktor. Status dana mengikuti sumber dan sisa saldo dihitung ulang pada versi yang berlaku. |
| Persetujuan dan pencatatan refund | Finance memeriksa dasar, nilai maksimum yang masih bisa dikembalikan, mata uang, penerima, persetujuan dan versi alokasi. | Pisahkan pengajuan, persetujuan, kredit, laporan eksekusi dan konfirmasi dana. Hasil belum pasti masuk rekonsiliasi dengan ID tindakan sebelum percobaan ulang. |

Contoh hitung dalam satu mata uang sintetis. Tagihan 100 unit memiliki sumber pembayaran terkonfirmasi 60 unit yang dialokasikan seluruhnya. Saldo terbuka 40 unit pada versi itu. Impor ulang referensi yang sama menghasilkan saldo 40 unit. Kredit sah 10 unit yang diterapkan pada saldo terbuka menghasilkan saldo 30 unit dengan uang terkonfirmasi tetap 60 unit. Bila keputusan refund kemudian dibuat, catat statusnya terpisah sampai sumber eksekusi diketahui. Skenario ini mengasumsikan tidak ada pajak, kurs atau biaya tambahan dalam data uji. [Spesifikasi Commercial](../02-features/10-commercial.md)

## Sengketa dan pemulihan operasi

| Layar dan aksi | Data dan validasi | Hasil yang bisa diperiksa |
|---|---|---|
| Intake bantuan | Catat pemohon, kategori, dampak yang dilaporkan, referensi tugas/tagihan/hasil dan bukti. Cek hak pengajuan dan batasi informasi pemohon bagi tiap penerima. | Kasus dapat tercatat dengan kekurangan bukti yang terlihat. Dugaan dan temuan terkonfirmasi punya status sendiri. |
| Triage dan serah terima | Jika satu laporan memuat bug, sengketa hasil dan tagihan, buat jalur terkait dengan pemilik masing-masing. Catat siapa menerima tanggung jawab dan kapan berlaku. | Support mengoordinasi tindak lanjut. Perbaikan teknis, putusan Acceptance, dan putusan finance ditutup berdasarkan sumber masing-masing. Jika belum ada pemilik yang memenuhi syarat, tampilkan kekosongan itu. |
| Insiden dan rekonsiliasi | Teknologi mencatat sumber terdampak, rentang dampak, bukti pemulihan dan tindakan dengan hasil belum pasti. Cocokkan ID tindakan, revisi aktif dan kewenangan sebelum pemulihan atau ulang aksi. | Pemulihan teknis tercatat setelah bukti tersedia. Tindakan yang masih belum pasti tetap tertahan. Keputusan domain yang sudah sah tetap dapat ditelusuri ke versinya. |
| Pemulihan identitas dan banding | Support menautkan permintaan, bukti dan reviewer yang memenuhi syarat. Identity memutus pemulihan sesuai ruang lingkup dan hak efektif. | Catat keputusan serta alasannya di sumber. Grant yang sudah berakhir memerlukan dasar pemberian baru. Saat kasus ditutup, tampilkan jalur lain yang masih terbuka. |

Saat serah terima, informasi yang boleh diketahui tim teknologi, pemberi putusan hasil, dan finance dinilai per jalur. Notifikasi membawa status dan langkah berikutnya yang boleh dilihat. Audit memuat relasi kasus, aktor, waktu, versi, keputusan, dan hasil dengan ruang lingkup akses yang sesuai. [Spesifikasi Operations](../02-features/11-platform-operations.md) · [Kontrak kualitas](../03-cross-cutting/quality-operations.md)

## Layar metrik dan contoh hitung

Simpan versi definisi, unit, kohor, awal/akhir periode, zona waktu, cutoff, waktu efektif dan waktu pencatatan, sumber, cakupan, pengecualian dan jumlah yang belum diketahui. Tampilkan filter aktif dan dasar hak membaca laporan. Ekspor menggunakan versi yang sama dan menjalani pemeriksaan izin saat penyerahan.

| Metrik atau pemeriksaan | Basis contoh dan keluaran yang diharapkan |
|---|---|
| Kolaborasi berhasil BP-16 | Kolaborasi A–B memenuhi syarat pada cutoff serta memiliki dua milestone dan satu percobaan ulang pencatatan. Hitung satu kolaborasi. Kolaborasi yang masih diperiksa tetap tercatat sebagai belum memenuhi syarat. |
| Rasio penyelesaian | Untuk contoh kohor dengan dua kolaborasi yang sudah cukup umur dan keduanya termasuk denominator yang dipilih, satu selesai dan satu batal, hasilnya 1/2. Tampilkan yang batal dalam rincian. Untuk denominator kosong, rasio tampil sebagai tidak terdefinisi. |
| Koreksi terlambat | Simpan snapshot pertama dan waktu pengetahuan saat itu. Jika koreksi sah tiba belakangan, buat snapshot versi baru, tunjukkan selisih dan alasan, serta tautkan ke versi pertama. |
| Biaya dukungan dan pendapatan | Alokasikan satu aktivitas bersama dengan aturan yang tercatat. Jika tarif yang diperlukan belum ada, tampilkan biaya belum diketahui. Pertahankan ukuran tagihan, kas dan biaya pada basis masing-masing. |

Contoh rasio menguji definisi tertentu. Pemilik masih perlu menetapkan definisi yang dipakai untuk perbandingan, target dan pilot. [Spesifikasi Insights](../02-features/12-insights.md)

## Skenario pemeriksaan tambahan

| Fixture | Given | When | Then | Sumber |
|---|---|---|---|---|
| COM-OPS-R01 | Alokasi 60 pada tagihan 100 sudah tercatat | Referensi dana yang sama diproses ulang | Total alokasi tetap 60 dan saldo tetap 40. | AC-COMMERCIAL-025, AC-COMMERCIAL-027, DEL-10 |
| COM-OPS-R02 | Kredit sah telah dicatat dan refund belum dikonfirmasi sumber | Finance melihat ringkasan | Kredit dan status refund tampil terpisah. Dana kembali belum terkonfirmasi. | AC-COMMERCIAL-016, AC-COMMERCIAL-029, DEL-10 |
| COM-OPS-R03 | Pihak dengan standing menyanggah satu baris tagihan | Finance meninjau kasus | Alasan, bukti, reviewer dan disposisi tertaut hanya pada ruang lingkup tagihan tersebut. | AC-COMMERCIAL-028, DEL-10 |
| COM-OPS-R04 | Laporan bersama memuat bug, masalah kualitas dan sengketa tagihan | Triage mengalokasikan jalur dan teknologi memulihkan layanan | Teknologi menyimpan bukti pemulihan. Dua putusan domain lainnya tetap menunggu sumber masing-masing. | AC-PLATFORM-OPERATIONS-010, AC-PLATFORM-OPERATIONS-039, DEL-11 |
| COM-OPS-R05 | Hasil eksekusi refund sebelumnya belum diketahui dan revisi alokasi berubah | Finance mencoba aksi lanjutan | Rekonsiliasi ID dan revisi sumber dilakukan sebelum ulang. Basis jumlah dan penerima dicek lagi. | AC-COMMERCIAL-030, DEL-16 |
| COM-OPS-R06 | Snapshot V1 sudah diterbitkan dan koreksi sah diterima lewat cutoff | Insights menghitung ulang | Snapshot V2 memuat versi, delta dan waktu yang dapat ditelusuri. V1 tetap mencerminkan pengetahuan saat cutoff awal. | AC-INSIGHTS-007, DEL-13 |
| COM-OPS-R07 | Satu kolaborasi memenuhi BP-16 dengan dua milestone diterima dan satu kasus bantuan ditutup | Agregat sukses dihitung | Hasilnya satu kolaborasi sukses. Milestone dan kasus bantuan tetap indikator terpisah. | AC-INSIGHTS-011, AC-PLATFORM-OPERATIONS-063, DEL-13 |
| COM-OPS-R08 | Filter yang sah menghasilkan denominator nol | Rasio dihitung | Rasio tidak terdefinisi dan filter serta cakupan tampil. | AC-INSIGHTS-008, DEL-13 |

Fixture ini menelusuri AC yang sudah ada. Statusnya pemeriksaan dokumentasi. Eksekusi pada aplikasi dan pengujian dengan pelanggan masih tertunda.

## Parameter yang perlu diputuskan

- DEC-036/037/038 mencakup identitas pembayar, dasar penerbitan tagihan, bukti dana, aturan kredit/refund, batas layanan dan biaya. Finance dan produk perlu menetapkan versi kebijakan sebelum proses yang bergantung dipakai.
- DEC-039/040/041 mencakup prioritas, pemilik jalur, pemulihan, banding dan alokasi biaya operasi. Operasi, pemilik domain dan finance perlu menetapkan bukti serta cakupannya.
- DEC-029/042 mencakup unit hasil, prasyarat sukses, cutoff dan koreksi, serta definisi kohor dan sumber. Pemilik produk dan sumber perlu mengesahkan parameter sebelum hasil digunakan untuk evaluasi pilot.

[Register keputusan](../00-governance/decisions.md) · [Tinjauan pemilik](../00-governance/owner-review.md)
