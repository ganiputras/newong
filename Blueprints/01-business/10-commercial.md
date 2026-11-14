# BUS-COMMERCIAL — Fondasi pelanggan, paket dan batas penagihan

| Metadata | Nilai |
|---|---|
| ID | BUS-COMMERCIAL |
| Status | draft parsial sesi19; BELUM review-ready/selesai/approved |
| Tanggal | 15 November2026, WIB |
| Sumber | [Blueprint](../Business_Orchestration_Network.md), BP-14 terutama, BP-09/10/12/13/15/16/17/20 terkait |
| Snapshot main | b9335d3f521d5e805708ce85c707a1ef1ef36465 |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Fondasi aktual | [Agreement](../02-features/05-agreement.md) fitur005/006, AC025–032; [Trust](../02-features/09-trust.md) AC012/055 |
| Isi checkpoint |8 BR/6 SC bisnis,3 alokasi fitur planned fondasi; belum seluruh cakupan modul, belum spesifikasi/AC Commercial |
| Fase | P1 pencatatan dan kendali dasar; paket/rilis/komersial menunggu keputusan; pembayaran kompleks/AI/skor universal lanjutan |
| Keputusan OPEN | DEC-004/006/007/010/022/029/035 dan DEC-036 pada [decisions](../00-governance/decisions.md) |

## 1. Tujuan dan batas checkpoint
Memisahkan **siapa membeli layanan platform, penawaran versi mana, fungsi yang eligible, siapa boleh bertindak dan apa yang benar-benar ditagih/dibayar** sebelum merinci seluruh proses komersial. Arah B blueprint: langganan organisasi koordinator; peserta undangan dapat berakses terbatas; layanan tambahan sourcing/pemeriksaan/integrasi/pengelolaan proyek; success/transaction fee diuji jika pemicunya terukur; ekonomi layanan perlu diukur. Tidak ada harga/paket/kuota/trial/fee/pajak/SLA/refund yang disahkan di sini.

**B** arah blueprint; **U** detail turunan; **A** ilustrasi. Semua nama objek/status, minimum/checklist dan aturan fondasi berikut U, bukan keputusan pemilik. Checkpoint parsial karena mulai mendekati laporan pagi. Sourcing, layanan tambahan, lifecycle langganan lengkap, metering, koreksi/refund dan ekonomi masih perlu ditulis sebelum sesi19 selesai. Tidak ada coding aplikasi atau perubahan blueprint.

## 2. Aktor, input/output dan proses fondasi
| Aktor | Kewenangan / batas |
|---|---|
| Organisasi pelanggan/koordinator | Subject pembeli/manfaat; actor wakil perlu mandat pembelian dan resource grant, bukan semua admin |
| Pemesan/wakil berwenang | Meninjau penawaran versi sah, mengajukan order/perubahan sesuai scope; bukan authority terms semua mitra |
| Peserta undangan/profesional | Hak terbatas sesuai proyek dan peran; tidak wajib menjadi anggota koordinator atau memperoleh semua fungsi organisasi sendiri |
| Pemilik produk/komersial | Mengusulkan katalog/ketentuan; hanya pemilik mengesahkan harga/policy, diam bukan approval |
| Operasi/keuangan | Mencatat order/tagihan/bukti sumber/rekonsiliasi pada scope tugas; upload bukti bukan mengonfirmasi dana tanpa sumber |
| Reviewer Trust/penerima hasil | Tetap memutus scope bukti/mutu menurut domain; pembayaran layanan bukan instruksi mengubah outcome |

Input: customer party/actor/mandat, offer ID/version/scope/manfaat/unit/periode, ketentuan/persetujuan yang diperlukan dan source order/tagihan. Output fondasi: order/ref versi, entitlement eligibility berscope dan catatan tagihan/status sumber, dengan gap parameter terlihat. Sumber hak/policy yang belum bisa diperiksa menahan tindakan bergantung; draft boleh mencatat gap.

Alur: pilih konteks pelanggan → tinjau penawaran versi/kelengkapan → actor berwenang mengajukan → sumber persetujuan/efektivitas ditetapkan sesuai policy → proyeksikan entitlement → catat tagihan/status sumber → rekonsiliasi bila ada bukti sah. Setiap penggunaan fungsi tetap memeriksa hak resource. Detail aktivasi, invoice issuance, renewal/overdue/cancel/refund belum final dan tidak dieksekusi pada sesi ini.

## 3. Aturan bisnis fondasi (U)
| ID | Sumber | Ketentuan / pengecualian | FEAT planned | SC terkait |
|---|---|---|---|---|
| BR-COMMERCIAL-001 | BP-14/12 | Pembayar langganan adalah organisasi koordinator menurut arah blueprint; subject pelanggan, actor pemesan, wakil berwenang dan penerima manfaat dipisah. Membership/admin atau payer tidak otomatis memiliki mandat membeli atau membuka data proyek. | 001 | 001 |
| BR-COMMERCIAL-002 | BP-14/13 | Paket/penawaran memiliki ID/versi, manfaat, lingkup fungsi, unit kapasitas/periode, siapa eligible, dasar harga/mata uang jika dipilih, waktu berlaku dan ketentuan. Draft parameter kosong bukan gratis/unlimited; finalisasi bergantung policy/otoritas yang sah. | 001 | 002 |
| BR-COMMERCIAL-003 | BP-14/12 | Entitlement hanya eligibility fungsi/kapasitas platform. Tindakan tetap memerlukan mandat, partisipasi dan grant resource/tujuan terkini. Entitlement tidak memberi akses terms pihak lain, bukti privat, authority acceptance atau rating Trust. | 002 | 003 |
| BR-COMMERCIAL-004 | BP-14/08 | Peserta undangan dapat memperoleh akses terbatas proyek terkait sesuai blueprint. Status pembayar/nonpembayar, membership organisasi dan grant proyek terpisah; kemampuan organisasi sendiri yang berbayar tidak diasumsikan termasuk atau membuka proyek lain. | 002 | 003 |
| BR-COMMERCIAL-005 | BP-09/14/16 | Pisahkan tagihan/langganan dan pendapatan platform dari kompensasi antar pihak proyek, nilai transaksi, receipt, hasil accepted dan settlement. Terms proyek tetap sumber Agreement; paid platform bukan pembayaran vendor/hasil diterima atau North Star. | 003 | 004 |
| BR-COMMERCIAL-006 | BP-14/12 | Catatan tagihan memerlukan payer/payee, source order/offer version, scope/periode, item/unit/mata uang/nilai bila sah dan status sumber. Draft/issued/delivery/payment-reported/reconciled berbeda; bukti unggah atau pesan terkirim bukan settlement terkonfirmasi. | 003 | 004,005 |
| BR-COMMERCIAL-007 | BP-14/10/13 | Pembayaran kompleks/escrow/split/revenue-share execution/layanan keuangan bukan syarat MVP; tidak menganggap mitra/API tersedia. Pembayaran pemeriksaan profil tidak membeli rating/verified/positive review; lingkup layanan dan outcome Trust terpisah. | 003 | 005 |
| BR-COMMERCIAL-008 | BP-12/14/20 | Perubahan/pembatalan langganan atau tagihan tidak boleh diam-diam membatalkan kontrak proyek, menerima hasil, menghapus histori atau menarik hak pihak lain. Kebijakan upgrade/downgrade/renewal/overdue/refund/retensi harus dipilih pemilik; unknown ditahan untuk tindakan bergantung, bukan auto-delete/auto-charge. | 002,003 | 006 |

## 4. Lifecycle terpisah, pengecualian dan operasi
| Objek | Transisi konseptual / gate | Efek / batas |
|---|---|---|
| Offer draft | Pemilik sah mengesahkan versi/parameter/berlaku | effective version; draft bukan janji layanan/harga0 |
| Order requested | Authority/offer/terms/policy lengkap | pending/approved/effective menurut sumber, belum formula aktif final |
| Entitlement | Source effective dan scope/policy applicable | eligible/held/ended; tidak membuat project/resource grant |
| Invoice record | Draft→issued hanya dengan dasar/otoritas/versi sah | Delivery terpisah; invoice bukan dana diterima |
| Payment evidence | reported→reconciled/unknown/disputed sesuai sumber sah | Unknown bukan paid; sumber/metode settlement belum dipilih |
| Change/cancel requested | Kajian dampak/otoritas dan ketentuan yang disahkan | Permintaan bukan cancel effective/refund; kontrak proyek/histori tetap domain lain |

Pengecualian: wrong party/mandat atau child privat → deny tanpa angka bocor; parameter/policy kosong → gap bukan unlimited; source unavailable → unknown; duplicate/retry/hasil simpan tidak pasti → reconcile source/action ID sebelum mengulang; versi berubah → baca ulang tanpa overwrite. Source effective berbeda projection applied. Delivery gagal tidak mengulang order/mutation atau membatalkan putusan sah.

Operasi manual mencatat case/assignment/actor-party/scope/source-version/action/reason/outcome/gap/durasi actual-estimate-unknown; biaya hanya jika basis nyata ada. Audit keputusan penting dan mutasi harus konsisten; bila hasil/audit tidak pasti jangan klaim sukses. Notifikasi minimum penerima berhak, recheck saat kirim/serah. Operator tidak membeli/menagih pihak luar atau mengubah terms/rating tanpa mandat. Sesi ini tanpa kontak luar/riset eksternal/legal review/wawancara.

## 5. Metrik awal, risiko dan ilustrasi
Metrik fondasi: jumlah customer/order/offer version applicable dan gap, entitlement eligible/held menurut scope, tagihan issued versus reported/reconciled/unknown per mata uang/unit/periode. Revenue, nilai transaksi proyek, cash evidence dan outcome hasil dipisah; tidak dijumlah lintas mata uang tanpa basis. Definition/cohort/window/timezone/cutoff/source coverage/exclusions/numerator/denominator wajib; denominator0 undefined. Pendapatan akrual/rekognisi/pajak belum ditetapkan. Ekonomi penuh BP-14/15 harus dilanjutkan dengan definisi biaya langsung, margin kontribusi, akuisisi/aktivasi, retensi dan payback; belum ada angka/target/pilot.

Risiko: paket kosong dianggap gratis, entitlement disalahgunakan jadi akses data, invoice/delivery dianggap cash, layanan pemeriksaan membeli rating, overdue menghapus proyek, biaya manual tidak tercatat. Respons: versi/scope/otoritas/checklist/gap, dimensi sumber dan operasi berjejak. Kebijakan rinci masih DEC-036/004/022; belum divalidasi pelanggan.

A — contoh BP-11: A koordinator mengambil layanan platform; B/C dan D independen peserta proyek. Status pelanggan berbayar A tidak membuka terms B atau dokumen privat C. Tagihan A untuk platform tidak membayar jasa B/D atau menerima hasil. Bila B membeli pemeriksaan profil, reviewer tetap menilai bukti sebenarnya. Contoh bukan pelanggan atau angka komersial nyata.

## 6. Skenario bisnis fondasi, bukan AC aplikasi
| ID | Given / When / Then | BR |
|---|---|---|
| SC-COMMERCIAL-001 | Given actor admin tanpa mandat pembelian. When mengajukan order untuk organisasi. Then aksi bergantung ditahan, bukan semua admin dianggap pembeli berwenang. | 001 |
| SC-COMMERCIAL-002 | Given penawaran belum memuat unit/periode/nilai yang diperlukan. When finalisasi diminta. Then gap/policy-required tampil, bukan harga0/gratis/unlimited. | 002 |
| SC-COMMERCIAL-003 | Given A membayar platform dan B/D peserta undangan berscope proyek. When akses terms privat atau fungsi organisasi lain diminta. Then entitlement/membership/mandat/grant diperiksa terpisah, tanpa hak global. | 003,004 |
| SC-COMMERCIAL-004 | Given invoice platform issued/sent dan hasil proyek accepted sebagian. When status dana diperiksa. Then invoice/delivery/hasil/settlement tetap terpisah; tidak auto-bayar vendor atau NSM baru. | 005,006 |
| SC-COMMERCIAL-005 | Given bukti pembayaran uploaded atau layanan pemeriksaan dibayar. When rekonsiliasi/outcome dinilai. Then sumber dana belum pasti tetap unknown, Trust tidak menaikkan rating atau menjalankan escrow/split. | 006,007 |
| SC-COMMERCIAL-006 | Given cancel/overdue atau hasil callback lama belum pasti. When perubahan diminta. Then source/otoritas/versi direkonsiliasi tanpa auto-charge/refund/delete/accept kontrak proyek atau histori. | 008 |

## 7. Alokasi dan titik lanjut wajib
| FEAT planned | Fondasi tersedia / BR | Belum tersedia |
|---|---|---|
| FEAT-COMMERCIAL-001 | Pelanggan/payer/offer versi; BR001/002 | Lifecycle paket/order/renewal lengkap, minimum/kuota/harga/trial/approval final |
| FEAT-COMMERCIAL-002 | Entitlement/access boundaries; BR003/004/008 | Metering/pool/reservation/overage/upgrade/downgrade/overdue/exit/restore policy |
| FEAT-COMMERCIAL-003 | Catatan tagihan/status sumber/batas dana; BR005/006/007/008 | Issue/correction/dispute/refund/reconcile lengkap, layanan sourcing/Trust/integrasi/project management, fee trigger dan ekonomi |

Belum file fitur/AC Commercial. Lanjutkan **sisa sesi19** terlebih dahulu: (1) lifecycle subscription/change/cancel/renewal/overdue dan entitlement/metering; (2) penagihan/koreksi/dispute/refund/source reconciliation; (3) layanan tambahan dan success/transaction fee bersyarat; (4) ekonomi/biaya/kohor/risiko dan contoh lintas modul; (5) lengkapi BR/SC/alokasi serta seluruh kriteria template. ID001–008 tetap stabil dan penambahan diteruskan009+. Setelah itu baru sesi20 fitur. Sesi19 belum selesai; tidak dihitung bisnis review-ready. Pendalaman40 dan rekonsiliasi43–45 tetap diperlukan.
