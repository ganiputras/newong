# Dokumentasi Business Orchestration Network

[Peta alur dan 120 node fitur](peta-alur.md) menghubungkan 12 modul dengan keputusan alur, aturan bisnis dan kriteria penerimaan.

Newong menghubungkan organisasi dan profesional yang membutuhkan mitra kerja. Ambil contoh dua perusahaan yang mengerjakan integrasi. Perusahaan A mencari kemampuan yang tepat, mengundang B, lalu kedua pihak menyepakati hasil yang harus diserahkan. B mengerjakan paket tersebut. A memeriksa hasilnya. Pengalaman itu dapat dipakai untuk mencari pekerjaan berikutnya apabila penggunaan buktinya diizinkan. [Blueprint perusahaan](Business_Orchestration_Network.md) · [Peta alur lengkap](blueprint-terpadu.md)

**Status 21 November 2026.** Sebanyak 45 paket dokumentasi tersedia sebagai draf untuk ditinjau. Ada 44 keputusan terbuka dan 748 kriteria penerimaan yang menunggu pengujian pada aplikasi. [Audit kesiapan](00-governance/final-audit.md) · [Checkpoint terbaru](00-governance/progress.md)

Pembangunan aplikasi merupakan tahap terakhir. Pemilik terlebih dahulu meninjau kelengkapan blueprint, kejelasan keputusan dan kesiapan spesifikasi. [Arahan urutan pembangunan](00-governance/decisions.md#arahan-pemilik-tentang-urutan-pembangunan--22-november-2026-wib)

[Presentasi proyek Newong](presentasi-blueprint.md) menjelaskan masalah pelanggan, contoh proyek, alur kerja, distribusi, model pendapatan dan keputusan pilot melalui tiga diagram.

Untuk meninjau batas pilot dan kesiapan sebelum membangun, gunakan [pilihan cakupan pilot](04-delivery/mvp-proposal.md#pilihan-cakupan-pilot-untuk-pemilik) dan [kriteria kesiapan](04-delivery/release-verification.md#kesiapan-sebelum-pembangunan).

Gunakan [paket keputusan sebelum pembangunan](00-governance/owner-review.md#keputusan-yang-perlu-dicatat-sebelum-pembangunan-pertama) dan [urutan pembangunan MVP](04-delivery/implementation-backlog.md#urutan-pembangunan-mvp-dengan-mitra-dikenal) untuk meninjau perubahan cakupan terhadap 12 modul.

## Pilih jalur baca

| Yang ingin Anda ketahui | Mulai di sini | Yang perlu dicari |
|---|---|---|
| Bagaimana satu proyek berjalan dari awal sampai akhir? | [Panduan pilot](04-delivery/mvp-execution.md) | Ikuti satu paket dari undangan, kesepakatan dan kiriman sampai putusan hasil. Perhatikan kapan proyek boleh dihitung berhasil. |
| Apa tanggung jawab suatu bagian bisnis? | Kolom **Bisnis** pada tabel modul | Mulai dari contoh kasus. Lanjutkan ke aktor, alur, aturan bisnis, pengecualian dan cara kerja manual. |
| Apa yang harus terjadi saat pengguna menekan tombol? | Kolom **Fitur** pada tabel modul | Baca penjelasan di bawah judul fitur, lalu cek akses, validasi, perubahan status dan kriteria penerimaan. |
| Keputusan apa yang perlu saya ambil sebagai pemilik? | [Lembar keputusan](00-governance/decision-workbook.md) · [Register](00-governance/decisions.md) | Pilih segmen, pembeli pertama, cakupan rilis dan syarat lulus pilot. Catat keputusan dan lingkup berlakunya. |
| Bagaimana menyiapkan pembangunan dan pengujian? | [Backlog](04-delivery/implementation-backlog.md) · [Verifikasi rilis](04-delivery/release-verification.md) | Pilih fitur pada fase yang disetujui, dependensi, skenario gagal dan bukti uji yang perlu dikumpulkan. |

## Dua belas pasangan modul

BUS menjelaskan proses bisnis. SPEC menjelaskan perilaku fitur. **BR** adalah aturan bisnis, **FEAT** adalah fitur yang menerapkan aturan, dan **AC** adalah kriteria untuk memeriksa hasil. Pada tabel AC, *Given* berarti kondisi awal, *When* berarti tindakan atau kejadian, dan *Then* berarti hasil yang diharapkan. Angka pada tabel menghitung definisi formal. [Peta kebutuhan BP-01–20](00-governance/traceability.md)

| Modul | Bisnis | Fitur | BR | FEAT | AC | Pendalaman |
|---|---|---|---|---|---|---|
| 01-identity | [BUS](01-business/01-identity.md) | [SPEC](02-features/01-identity.md) | 22 | 10 | 66 | [31](00-governance/reviews/31-identity.md) |
| 02-capability | [BUS](01-business/02-capability.md) | [SPEC](02-features/02-capability.md) | 26 | 10 | 46 | [32](00-governance/reviews/32-capability.md) |
| 03-opportunity | [BUS](01-business/03-opportunity.md) | [SPEC](02-features/03-opportunity.md) | 26 | 10 | 62 | [33](00-governance/reviews/33-opportunity.md) |
| 04-join | [BUS](01-business/04-join.md) | [SPEC](02-features/04-join.md) | 26 | 10 | 66 | [34](00-governance/reviews/34-join.md) |
| 05-agreement | [BUS](01-business/05-agreement.md) | [SPEC](02-features/05-agreement.md) | 26 | 10 | 66 | [35](00-governance/reviews/35-agreement.md) |
| 06-workspace | [BUS](01-business/06-workspace.md) | [SPEC](02-features/06-workspace.md) | 26 | 10 | 66 | [36](00-governance/reviews/36-workspace.md) |
| 07-acceptance | [BUS](01-business/07-acceptance.md) | [SPEC](02-features/07-acceptance.md) | 28 | 10 | 66 | [37](00-governance/reviews/37-acceptance.md) |
| 08-orchestration | [BUS](01-business/08-orchestration.md) | [SPEC](02-features/08-orchestration.md) | 26 | 10 | 66 | [38](00-governance/reviews/38-orchestration.md) |
| 09-trust | [BUS](01-business/09-trust.md) | [SPEC](02-features/09-trust.md) | 32 | 10 | 66 | [39](00-governance/reviews/39-trust.md) |
| 10-commercial | [BUS](01-business/10-commercial.md) | [SPEC](02-features/10-commercial.md) | 32 | 10 | 66 | [40](00-governance/reviews/40-commercial.md) |
| 11-platform-operations | [BUS](01-business/11-platform-operations.md) | [SPEC](02-features/11-platform-operations.md) | 30 | 10 | 66 | [41](00-governance/reviews/41-platform-operations.md) |
| 12-insights | [BUS](01-business/12-insights.md) | [SPEC](02-features/12-insights.md) | 30 | 10 | 46 | [42](00-governance/reviews/42-insights.md) |
|Total|12/12|12/12|330|120|748|31–42 tersedia|

## Enam dokumen lintas modul dan pembangunan

| Pertanyaan | Dokumen | Contoh pemakaian |
|---|---|---|
| Modul mana yang menyimpan status resmi? | [Model domain](03-cross-cutting/domain-model.md) | Telusuri kiriman ke Workspace, putusan hasil ke Acceptance dan tagihan layanan ke Commercial. |
| Siapa boleh membaca atau bertindak? | [Akses dan data](03-cross-cutting/access-data.md) | Periksa organisasi yang diwakili, mandat, objek dan tujuan sebelum membagikan berkas. |
| Bagaimana jika pengiriman terputus? | [Integrasi dan kejadian](03-cross-cutting/integrations-events.md) | Cari hasil di sumber melalui ID tindakan sebelum mencoba lagi. |
| Bagaimana gangguan dikenali dan dipulihkan? | [Mutu dan operasi](03-cross-cutting/quality-operations.md) | Periksa sumber yang terganggu, tindakan yang masih aman dan bukti pemulihan. |
| Apa yang perlu diuji bersama? | [16 skenario lintas modul](04-delivery/acceptance-scenarios.md) | Periksa alur normal, penolakan, perubahan versi dan hasil simpan yang belum diketahui. |
| Mana yang dibangun lebih dulu? | [Backlog implementasi](04-delivery/implementation-backlog.md) | Telusuri urutan fondasi, paket fitur, fase dan keputusan yang memblokirnya. |

## Batas yang penting saat membaca

- **Orang, organisasi dan proyek.** Keanggotaan menunjukkan hubungan seseorang dengan organisasi. Mandat menentukan tindakan yang boleh ia lakukan atas nama organisasi. Partisipasi proyek dan izin atas berkas diperiksa sesuai lingkup masing-masing. Hak paket langganan mengatur fasilitas layanan.
- **Pekerjaan, hasil dan dana.** Pelaksana menandai tugas selesai, penerima mencatat kiriman, lalu pemberi putusan menilai versi hasil. Status pembayaran, hak atas hasil dan izin publikasi masing-masing memerlukan dasar tersendiri.
- **Tahap produk.** Alur awal memprioritaskan kebutuhan, pemilihan mitra, Join, pekerjaan, penerimaan dan penggunaan ulang yang berizin. Pendalaman mutu dan pendapatan mengikuti fase 3, orkestrasi serta integrasi lanjutan fase 4, dan AI fase 5. Skor universal dan pembayaran kompleks menunggu kesiapan yang ditetapkan blueprint.
- **Jenis pernyataan.** B menandai ketentuan blueprint, U menandai usulan desain dan A menandai asumsi atau ilustrasi. Keputusan pemilik memerlukan jawaban eksplisit. Harga, batas layanan, kesiapan produksi dan keberhasilan pelanggan memerlukan bukti masing-masing.

## Riwayat dan standar

[Rencana 45 paket](00-governance/plan.md) dan [standar isi](00-governance/templates.md) menjelaskan cara menyusun dokumen. [Audit paket 30](00-governance/draft-audit.md) mencatat keadaan saat draf awal selesai. [Rekonsiliasi paket 43](00-governance/reviews/43-cross-module.md) memeriksa batas antarbagian, dan [simulasi paket 44](00-governance/reviews/44-walkthrough.md) menelusuri skenario berdasarkan dokumen. Untuk menilai keadaan sekarang, gunakan [audit akhir](00-governance/final-audit.md) bersama [progres terbaru](00-governance/progress.md). Rencana tanggal 14 Desember 2026 dan simulasi meja belum memberikan bukti pengesahan pemilik atau hasil pilot.
