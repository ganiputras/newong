# Standar dokumen dan kebutuhan

## Metadata wajib
ID dokumen, judul, status (planned/draft/review-ready/approved/blocked), tanggal, sumber bagian blueprint dan revisi sumber, dependensi, fase produk, pertanyaan terbuka. Hanya pemilik dapat memberikan status approved atau mengesahkan keputusan bisnis.

## Dokumen bisnis per modul
1. Tujuan, masalah, nilai dan batas proses.
2. Aktor, pihak pembayar/penerima manfaat jika relevan, kewenangan dan pemilik proses.
3. Istilah, input, output, prasyarat, pemicu, akhir proses.
4. Alur normal berurutan, handoff ke modul lain.
5. Alur alternatif: penolakan, pembatalan, penundaan, penggantian, perubahan dan sengketa yang relevan.
6. Aturan bisnis ber-ID BR-<MOD>-NNN; sumber, alasan, pengecualian dan otoritas keputusan.
7. State machine: status asal, pemicu, aktor, syarat, status tujuan, efek; pisahkan lifecycle entitas berbeda.
8. Operasi manual vs otomatis, dukungan/eskalasi, bukti dan audit.
9. Metrik dengan definisi dan sumber data; risiko dan asumsi.
10. Hubungan ke fitur, kasus contoh konkret, keputusan terbuka.

## Spesifikasi fitur per modul
Inventaris fitur FEAT-<MOD>-NNN. Untuk SETIAP fitur:
- Tujuan, sumber blueprint, aturan BR terkait, MVP/P2/lanjutan dan dependensi.
- Aktor, kewenangan organisasi/proyek, prasyarat dan pemicu.
- Langkah pengguna dan respons sistem, layar/aksi/input/output/validasi.
- Keadaan kosong, loading, sukses dan error yang relevan; akses ditolak, konflik perubahan, aksi ulang dan pemulihan.
- Data yang dibaca/ditulis, field penting, wajib/opsional, visibilitas, invariant.
- Transisi status, efek samping, notifikasi, audit dan integrasi bila relevan.
- Acceptance criteria AC-<MOD>-NNN dengan Given/When/Then, termasuk kasus negatif.
- Batas fitur dan keputusan yang belum final.
Gunakan tabel ringkas; jangan hanya daftar nama fitur. UI konseptual cukup sebelum desain visual; pilihan framework, database fisik dan endpoint final tidak perlu dipaksakan.

## Traceability
BP-01 sampai BP-20 mengacu ke bagian blueprint. ID modul berasal dari nama file (misalnya IDENTITY, JOIN). BR/FEAT/AC stabil ketika teks berubah. Satu kebutuhan dapat berkaitan dengan beberapa fitur, tetapi hindari menduplikasi aturan sumber. Hubungkan relatif ke dokumen sumber; file yang belum ada dicatat planned tanpa tautan rusak.

## Definisi selesai sesi
Isi substansial tersimpan di GitHub, status jujur, sumber dan keputusan terbedakan, traceability diperbarui, progres mencatat apa yang belum selesai. Template kosong atau file dengan judul saja tidak dianggap modul selesai.
