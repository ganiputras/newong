# BUS-COMMERCIAL — Langganan, entitlement, layanan dan ekonomi platform

## Contoh alur bisnis

A membayar sebagian tagihan layanan platform. Pada proyek yang sama, A juga mempunyai kesepakatan kompensasi terpisah dengan B.

**Langkah kerja.** Petugas keuangan mencocokkan bukti dana dengan pelanggan, referensi, mata uang dan tagihan layanan platform. Cek alokasi yang sudah ada sebelum memproses bukti yang dikirim ulang.

**Hasil yang diperiksa.** Laporan menunjukkan sisa tagihan layanan. Untuk mengetahui apakah B sudah dibayar, cari bukti dari sumber kompensasi proyek yang berwenang.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/10-commercial.md).

| Metadata | Nilai |
|---|---|
| ID | BUS-COMMERCIAL |
| Status | review-ready sebagai draf bisnis sesi19, rujukan fitur diperbarui sesi20; belum approved/diimplementasikan/divalidasi pelanggan |
| Tanggal | 16 November2026; rujukan fitur diperbarui17 November2026, WIB |
| Sumber | [Blueprint](../Business_Orchestration_Network.md), terutama BP-14; BP-08/09/10/12/13/15/16/17/18/19/20 terkait |
| Snapshot main dibaca | 6f20ddecbbe648579b5a6f4edd59696e40929e1a |
| Blueprint blob | 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Checkpoint dasar | BUS-COMMERCIAL blob d23efca6d94179f24d6772543acb330f62c6319d;8 BR/6 SC dipertahankan, penambahan009–032/007–024 |
| Fondasi aktual | [Identity](../02-features/01-identity.md) C-01–08; [Join](../02-features/04-join.md) J-01–08; [Agreement](../02-features/05-agreement.md) fitur005/006/007/010 dan AC025–032; [Trust](../02-features/09-trust.md) AC012/055 dan T-01–08 |
| Revisi fondasi | Identity 7bb099d302d336a218be842dc1b1234da55b1620; Join 9bd1630f205fd5b186166cbbd0d0574b71e28678; Agreement d7526474d63c769a1946191bc4bac20bd2fd9a90; Trust ac698a61c89ee4b34666756f3bc9c6544893e745 |
| Isi |32 BR/24 SC bisnis tetap;10 fitur/66 AC nyata tersedia pada sesi20, seluruh AC belum dieksekusi |
| Fase | P1 pencatatan/kendali/operasi manual dasar; paket/rilis berbayar sesuai kesiapan fase3; fee bersyarat diuji sesudah trigger sah; pembayaran kompleks/skor universal/AI lanjutan |
| Keputusan OPEN | DEC-036/037/038 serta DEC-004/006/007/008/009/010/022/029/035 pada [decisions](../00-governance/decisions.md) |
| Dependensi planned | Platform Operations/Insights, domain-model/access-data/integrations-events/quality-operations dan delivery |

## 1. Tujuan, nilai dan batas
Menjelaskan siapa membeli layanan platform, penawaran versi mana, manfaat/kapasitas yang eligible, otoritas tindakan, kewajiban layanan serta apa yang ditagih/diakui/dibayar berdasarkan sumber yang tepat. Pelanggan dapat meninjau perubahan/cancel/dispute; operasi mengetahui owner dan gap; pemilik bisnis dapat mengukur biaya pelayanan sebelum memperluas layanan.

**B** adalah arah blueprint: organisasi koordinator membayar langganan, peserta undangan dapat berakses terbatas, pendapatan tambahan sourcing/pemeriksaan/integrasi/pengelolaan proyek, fee keberhasilan/transaksi diuji bila terukur, serta pertumbuhan dinilai bersama biaya pelayanan. **U** adalah desain turunan, termasuk nama state/field/policy/ledger/case/metrik/rumus usulan di sini. **A** adalah ilustrasi, bukan pelanggan/wawancara. Tidak ada keputusan pemilik baru; diam bukan approval.

Paket/kuota/harga/trial/grace/prorata/fee/pajak/kurs/SLA/refund/retensi/gateway/mitra keuangan belum disahkan. Unknown bukan gratis/unlimited atau cash confirmed. Tidak mengubah blueprint, coding aplikasi, menetapkan kebijakan legal/akuntansi atau mengklaim validasi pasar. BP-15 mengarahkan eksperimen/pilot kelak, bukan bukti wawancara/pembayaran pelanggan yang telah terjadi.

### Batas tiga hubungan
| Hubungan | Pembayar/manfaat/sumber | Hal yang tidak diwariskan |
|---|---|---|
| Langganan platform | Organisasi pelanggan/koordinator dan pemegang fungsi yang eligible, offer/order/term versi sah | Entitlement bukan mandat/grant data, penerimaan mutu atau kompensasi mitra |
| Order layanan tambahan | Customer/payer/penerima output layanan, scope/owner/trigger/biaya dari terms layanan | Delivery sourcing bukan selected/Join, paid verification bukan rating, project-management bukan semua otoritas |
| Kolaborasi proyek | Pihak/payer/payee/kompensasi/dana menurut Agreement/Acceptance dan sumber keuangan yang tepat | Invoice/langganan platform tidak membayar vendor; accepted/paid/ownership/publikasi/NSM tetap berbeda |

Pelanggan yang membayar dan pemanfaat fungsi dapat berbeda. B/C atau profesional D yang diundang dapat mendapat hak terbatas proyek sesuai blueprint tanpa berlangganan fungsi organisasi sendiri. Biaya layanan platform dan nilai transaksi proyek tidak dicampur; pelanggan tetap memerlukan hak resource/tujuan saat menggunakan fungsi berbayar.

## 2. Aktor, objek, input-output dan proses
### 2.1 Aktor dan kewenangan
| Aktor / pemilik fungsi | Tanggung jawab bersyarat | Batas |
|---|---|---|
| Organisasi pelanggan/koordinator | Subject pelanggan/payer dan manfaat langganan | Organisasi berbeda actor; tidak memiliki semua terms/data peserta |
| Actor pemesan/wakil berwenang | Meninjau offer/terms, mengajukan order/change/cancel/dispute sesuai mandat | Admin/membership/payer bukan mandat pembelian universal |
| Peserta undangan/profesional | Menggunakan fungsi proyek sesuai scope/role/resource grants | Tidak otomatis anggota koordinator, seat billable, pelanggan sendiri atau pemegang semua fungsi |
| Produk/komersial | Menyiapkan katalog/version/minimum/policy dan penawaran untuk approval pemilik | Tidak mengesahkan harga/quota/trigger dengan asumsi atau mengubah order historis |
| Keuangan/rekonsiliator | Meninjau source invoice/payment/allocation/correction/refund dan basis laporan pada scope tugas | Screenshot/pesan bukan cash confirmed; bukan otoritas hukum/pajak/seluruh terms proyek |
| Pemilik entitlement/meter/teknologi | Menjaga policy eligibility/source ledger/current revision/projection/reconciliation | Tidak memberi grant data/authority bisnis atau menganggap source stale valid |
| Operasi pemilik sourcing/service | Mencatat scope/output/effort/capacity/delivery/gap; rujuk keputusan pihak | Tidak menjamin kandidat/proyek, memalsukan wawancara, menerima/menandatangani tanpa mandat |
| Reviewer Trust/penerima mutu | Menilai bukti/mutu menurut domain/otoritasnya | Payment/order layanan tidak memerintahkan outcome checked/accepted/positive rating |
| Pemilik informasi/akses | Dasar penggunaan konten/tujuan/pemirsa dan hak historis/ekspor | Payer/entitlement tidak menghapus hak pihak ketiga atau retensi |
| Support/peninjau sengketa | Kasus aplikasi dan rujukan owner terms/dana, sesuai standing/scope | Tidak mengarang refund rights/arbitrase, mengontak pihak luar atau memutus kewajiban tanpa mandat |
| Pemilik bisnis/Insights | Meninjau definisi ekonomi/kohor/coverage dan kebutuhan bukti eksperimen | Registration/invoice/retention proxy bukan bukti aktivasi/kemauan membayar/keberhasilan |

Fungsi boleh dirangkap BP-19, tetapi actor/mandat/assignment/scope keputusan tetap jelas. Individu/kuorum/pemisahan approval keuangan final belum ditetapkan; tanpa gate wajib, catat gap dan tahan aksi terkait.

### 2.2 Objek, minimum dan keluaran (U)
| Objek | Masukan minimum pada tahap bergantung | Keluaran / invariant |
|---|---|---|
| Customer context | Customer/payer/beneficiary party, actor/context/mandat/contact reference berizin | Identitas pembeli dan pemanfaat jelas, bukan global admin |
| Offer/quote | ID/version/source authority, scope/manfaat/eligibility/unit/periode/basis harga-currency jika dipilih, terms/berlaku | Draft/effective revision; quote indikatif belum final atau0 |
| Subscription/order/term | Customer/source offer/terms, approvals/authority/gates, scope/period/zona, change/cancel basis | requested/approved/effective/end dan projection refs terpisah |
| Entitlement/meter | Scope fungsi/unit/pool/time-window/reset/exclusions, definition revision, source usage/reservation/action IDs | Eligible/held/usage-known/unknown/reconciled; bukan ACL atau kapasitas mitra |
| Invoice/adjustment | Source order/service version, payer/payee, item/unit/quantity/price basis/currency/period/due jika terms sah, source status | Draft/issued/corrected/void/credit tertaut; bukan cash atau tax legal validity |
| Payment/allocation | Source ref/payer/payee/amount/currency/time jika sah, invoice item mapping/basis/authority/version | Reported/partial/unmatched/confirmed/reversed/disputed/unknown sesuai source; no cash invented |
| Dispute/refund | Standing/object/source-version/scope/reason/evidence, owner/approval/beneficiary/value/basis | Requested/approved/execution-confirmed terpisah, kredit bukan transfer |
| Service order | Scope/kriteria/output/owner/capacity/limits/input obligations/fee basis/trigger/approval/change/cancel/data rights | Delivery/gap/method-cost evidence; bukan outcome domain lain atau API tersedia |
| Conditional fee event | Terms/source trigger version, payer/payee/unit/basis/currency/effective time, unique event/correction refs | Assessable fee record hanya bila event/basis sah, bukan fee otomatis tersembunyi |
| Economics/audit case | Definition/unit/cohort/window/timezone/cutoff/coverage, source revenue-cost-allocation/basis, actor/action/reason/outcome | Known/estimate/unknown terpisah, numerator/denominator/exclusions dan jejak aman |

Field actor/status/waktu/otoritas otoritatif berasal sumber sistem; pengguna mengusulkan aksi/data, bukan memaksakan status pihak lain. Minimum final/mata uang/billing-unit/retensi/nomor invoice/batas data/clock masih policy OPEN. Sumber tak bisa dibuktikan menahan gate yang perlu sumber itu, bukan mengarang nilai.

### 2.3 Proses subscription dan entitlement
1. Pilih konteks customer/payer/beneficiary dan actor dengan mandat yang benar; membership/actual participation/resource grants tetap dari Identity/Join.
2. Tinjau offer/version/terms/eligibility/kapasitas/periode/basis biaya serta known gaps. Draft incomplete boleh direkam, final/aksi bergantung menunggu minimum/approval sah.
3. Ajukan subscription/order pada versi yang ditinjau; catat required approvals dan gate aktivasi sesuai policy, bukan default 'harus paid' atau 'selalu active'.
4. Sumber keputusan efektif dan rentang term jelas; entitlement diproyeksikan pada scope fungsi/unit. Pending projection tidak diklaim applied; fungsi yang perlu basis baru ditahan bila belum reconcile.
5. Saat admission/use, periksa eligibility/meter dan current authority/resource-purpose grants. Concurrent usage/unknown/reservation memakai source/action/revision, bukan kuota0/unlimited.
6. Change/renewal/overdue/cancel/end ditinjau menurut source/policy/disposisi; existing resource, utang layanan, riwayat/ekspor dan kontrak proyek tetap punya owner/status masing-masing.

### 2.4 Proses penagihan, dana dan koreksi
1. Tentukan source order/service/trigger yang sah dan siapa payer/payee; patok scope/version/periode/unit/currency/basis nilai.
2. Tinjau kelengkapan/aritmetika/otoritas/gate dan issue record bila sah. Delivery pending/sent/failed terpisah; bukan dana diterima atau keputusan mutu.
3. Catat bukti/status dana dari source yang dapat dijelaskan; reported berbeda reconciled confirmed. Unknown/unmatched/partial/duplicate/reversed/disputed tidak dipaksa lunas.
4. Rekonsiliator berwenang memeriksa source/allocation/revisi dan ID aksi. Tidak menggeser uang/claim lintas tenant/currency tanpa basis, retry unknown menunggu hasil source.
5. Koreksi/void/credit/dispute/refund menautkan item/record lama-baru dan reason/authority/basis. Requested/approved/recorded/executed/confirmed berbeda; credit bukan cash transfer dan cancel bukan refund otomatis.
6. Laporan menyebut cutoff/coverage/basis dan sisa owner; case finance tidak mengubah hasil/terms/ownership proyek atau Trust rating.

### 2.5 Proses layanan tambahan dan ekonomi
1. Sourcing/verification/integrasi/project management dibuat sebagai service order berscope, output/keterbatasan/owner/capacity/data rights/biaya-trigger/change/cancel yang disepakati.
2. Operasi melaksanakan hanya tindakan yang sah; delivery layanan tidak menjamin shortlisted→selected→Join atau verified/accepted. Jika input/kandidat/API/capacity belum ada, tampil gap, bukan klaim layanan tersedia.
3. Jika fee success/transaksi kelak diuji, sepakati event/attribution/source/basis/unique ID/correction sebelum penilaian; tidak membuat fee dari registration/invitation/task done semata.
4. Catat waktu/biaya layanan dengan actual/estimate/unknown, rule alokasi dan basis currency/periode. Ukur dampak biaya manual dan pendapatan yang benar-benar mempunyai basis; tanpa wawancara/pilot fiktif.
5. Tinjau retensi/activation/CAC/contribution/payback hanya dengan definition/cohort/window/cutoff/coverage yang cukup. Hasil menjadi bahan keputusan pemilik, bukan pengesahan paket/harga/metodologi otomatis.

## 3. Aturan bisnis ber-ID (U)
BR001–008 dari checkpoint15 November dipertahankan persis; penambahan009–032 melengkapi lifecycle, layanan dan ekonomi. Arah B pada kolom sumber diturunkan menjadi detail U. Pengecualian/gate/otoritas mengikuti role§2, lifecycle§4 dan DEC-036–038; policy belum disahkan menahan aksi bergantung, bukan bypass. FEAT kini menunjuk spesifikasi nyata sesi20; SC bisnis tetap bukan AC.
| ID | Sumber | Ketentuan / pengecualian | FEAT aktual | SC terkait |
|---|---|---|---|---|
| BR-COMMERCIAL-001 | BP-14/12 | Pembayar langganan adalah organisasi koordinator menurut arah blueprint; subject pelanggan, actor pemesan, wakil berwenang dan penerima manfaat dipisah. Membership/admin atau payer tidak otomatis memiliki mandat membeli atau membuka data proyek. | 001 | 001 |
| BR-COMMERCIAL-002 | BP-14/13 | Paket/penawaran memiliki ID/versi, manfaat, lingkup fungsi, unit kapasitas/periode, siapa eligible, dasar harga/mata uang jika dipilih, waktu berlaku dan ketentuan. Draft parameter kosong bukan gratis/unlimited; finalisasi bergantung policy/otoritas yang sah. | 001 | 002 |
| BR-COMMERCIAL-003 | BP-14/12 | Entitlement hanya eligibility fungsi/kapasitas platform. Tindakan tetap memerlukan mandat, partisipasi dan grant resource/tujuan terkini. Entitlement tidak memberi akses terms pihak lain, bukti privat, authority acceptance atau rating Trust. | 002 | 003 |
| BR-COMMERCIAL-004 | BP-14/08 | Peserta undangan dapat memperoleh akses terbatas proyek terkait sesuai blueprint. Status pembayar/nonpembayar, membership organisasi dan grant proyek terpisah; kemampuan organisasi sendiri yang berbayar tidak diasumsikan termasuk atau membuka proyek lain. | 002 | 003 |
| BR-COMMERCIAL-005 | BP-09/14/16 | Pisahkan tagihan/langganan dan pendapatan platform dari kompensasi antar pihak proyek, nilai transaksi, receipt, hasil accepted dan settlement. Terms proyek tetap sumber Agreement; paid platform bukan pembayaran vendor/hasil diterima atau North Star. | 003 | 004 |
| BR-COMMERCIAL-006 | BP-14/12 | Catatan tagihan memerlukan payer/payee, source order/offer version, scope/periode, item/unit/mata uang/nilai bila sah dan status sumber. Draft/issued/delivery/payment-reported/reconciled berbeda; bukti unggah atau pesan terkirim bukan settlement terkonfirmasi. | 003 | 004,005 |
| BR-COMMERCIAL-007 | BP-14/10/13 | Pembayaran kompleks/escrow/split/revenue-share execution/layanan keuangan bukan syarat MVP; tidak menganggap mitra/API tersedia. Pembayaran pemeriksaan profil tidak membeli rating/verified/positive review; lingkup layanan dan outcome Trust terpisah. | 003 | 005 |
| BR-COMMERCIAL-008 | BP-12/14/20 | Perubahan/pembatalan langganan atau tagihan tidak boleh diam-diam membatalkan kontrak proyek, menerima hasil, menghapus histori atau menarik hak pihak lain. Kebijakan upgrade/downgrade/renewal/overdue/refund/retensi harus dipilih pemilik; unknown ditahan untuk tindakan bergantung, bukan auto-delete/auto-charge. | 002,003 | 006 |
| BR-COMMERCIAL-009 | BP-14/12 | Penawaran efektif dan quote/order menyimpan versi katalog, pihak yang mengesahkan, scope/manfaat/unit/periode/nilai/mata uang bila dipilih, ketentuan dan rentang berlaku. Perubahan katalog membuat revisi baru, bukan menimpa harga/basis order lama. Owner komersial harus mengesahkan parameter; kosong/indikatif bukan final/gratis. | 001 | 007 |
| BR-COMMERCIAL-010 | BP-14/08/12 | Permintaan subscription menautkan customer party/payer/beneficiary, actor/mandat, offer/terms revision, scope/periode dan persetujuan yang diwajibkan. Order requested/approved tidak sama service effective, entitlement applied, Join active atau proyek siap. Source/policy mandatory kurang menahan gate bergantung, bukan membentuk approval karena diam. | 004 | 008 |
| BR-COMMERCIAL-011 | BP-14/12/17 | Aktivasi subscription memerlukan sumber keputusan/ketentuan efektif dan clock/periode/zona yang jelas, serta gate pembayaran hanya jika memang disepakati. Effective source berbeda projection entitlement applied; paid sendiri bukan aktivasi universal. Operasi menelusuri gap, tidak menandai active dari invoice sent atau callback usang. | 004 | 008 |
| BR-COMMERCIAL-012 | BP-14/07 | Definisi kapasitas/meter mencantumkan unit, scope org/project/pool, periode/reset/calendar, objek/kejadian yang dihitung, exclusions, data source dan definition version. Seat/member/invite/proyek aktif/storage tidak diasumsikan unit setara atau semua dihitung; meter billing berbeda ledger kapasitas kemampuan mitra. Policy dipilih produk/komersial sebelum evaluasi pasti. | 002 | 009 |
| BR-COMMERCIAL-013 | BP-14/12/20 | Pemakaian/reservasi kapasitas diputus terhadap ledger/revisi/policy dan aksi logis yang sah; duplicate tidak menggandakan konsumsi. Permintaan bersaing/hasil unknown direkonsiliasi sebelum reservasi/retry; source meter unavailable bukan nol atau quota unlimited. Batas durabilitas/umur reservation/window/rate belum dipilih, bukan jaminan kapasitas real-time global. | 002 | 009,010 |
| BR-COMMERCIAL-014 | BP-14/12 | Over-limit/usage-unknown/entitlement-ended dan access-denied adalah alasan berbeda. Policy menentukan tindakan baru mana yang held, perilaku existing resource/read/export dan jalur perubahan paket. Tidak otomatis menghapus data/mengakhiri proyek/memulihkan grant atau menagih overage; source hak tetap wajib untuk aksi yang diizinkan. Produk/akses menetapkan daftar tindakan, bukan label paid sebagai bypass. | 002 | 010 |
| BR-COMMERCIAL-015 | BP-14/09 | Upgrade/downgrade/scope change memakai diff offer/terms/period/kuota/cost basis, dampak objek aktif/usage, required approvals dan waktu efektif. Pending bukan applied. Prorata/credit/retroactivity/grandfathering hanya jika policy disepakati; tidak mengarang rumus atau mengubah histori invoice/order lama. Owner komersial/pelanggan berwenang memilih disposisi over-limit. | 004 | 011 |
| BR-COMMERCIAL-016 | BP-14/15 | Renewal/trial/perpanjangan harus memiliki dasar penawaran/otoritas/periode dan pemicu/notice/consent/metode penagihan yang dipilih. Tidak ada auto-renew/auto-charge/trial gratis atau masa grace default; nonrespons bukan persetujuan. Nonrenewal/cancel ditautkan ke term yang tepat, renewal bukan membuat kolaborasi baru atau success BP-16. | 004 | 012 |
| BR-COMMERCIAL-017 | BP-14/12 | Overdue/unpaid/disputed/unknown direkonsiliasi ke sumber tagihan/dana dan jatuh tempo yang sah sebelum pembatasan komersial menurut policy. Pengingat/frekuensi/pause/dunning/restore memerlukan authority dan source versi; bukti bayar terlambat/callback lama tidak membuat transisi ganda. Tidak ada angka grace/SLA/auto-delete atau asumsi hold legal; kontrak proyek tetap terpisah. | 004 | 013 |
| BR-COMMERCIAL-018 | BP-14/12/18 | Cancel/end subscription punya scope/term/reason/authority/effective date dan disposisi renewal, resource aktif, case/utang layanan, export/retention serta entitlement. Cancel requested bukan effective/refund; end tidak menghapus kewajiban/histori/izin pihak lain. Restore/rejoin perlu policy/source/current rights baru, tidak menghidupkan consent/grant terminal. | 004 | 014 |
| BR-COMMERCIAL-019 | BP-14/12 | Issue invoice platform menautkan source order/layanan versi sah, payer/payee, item/scope/periode/quantity/unit/price basis/mata uang, penyesuaian dan due date hanya bila terms menetapkan. Uji kelengkapan/aritmetika/metode pembulatan menurut policy, jangan mengarang pajak/kurs/rekognisi pendapatan atau menggabungkan currency tak sebanding. Draft bukan issued/cash. | 003 | 015 |
| BR-COMMERCIAL-020 | BP-14/12 | Koreksi/void/credit tagihan issued menyimpan rujukan asal, scope/item/reason, versi lama-baru, otoritas, nilai dasar dan efek yang disahkan; histori issued tidak ditulis ulang diam-diam. Credit record tidak sama refund cash. Race invoice correction/payment allocation memakai sumber/revisi terkini; metode invoice legal/nomor/pajak masih keputusan terbuka. | 003 | 015 |
| BR-COMMERCIAL-021 | BP-14/12 | Bukti/status dana platform mencatat source/payment reference, payer/payee, nilai/mata uang/waktu/metode bila sah, case/otoritas pemeriksa dan confidence/coverage. Reported/screenshot/queue ACK berbeda settlement confirmed; sumber tak dapat diverifikasi tetap unknown. P1 boleh rekonsiliasi manual berbukti, tanpa menganggap gateway/bank/API/mitra terpasang. | 005 | 016 |
| BR-COMMERCIAL-022 | BP-14/12 | Rekonsiliasi mencatat allocation per payment-invoice-item dan revisi, unmatched/partial/overpayment/duplicate/reversal/disputed secara terpisah. Tidak memaksa semua menjadi paid, mengalokasikan ke tenant lain atau mengonversi currency tanpa basis. Aksi logis yang diulang satu efek; owner keuangan meninjau sumber untuk hasil unknown sebelum retry. | 005 | 016 |
| BR-COMMERCIAL-023 | BP-14/12/20 | Sengketa tagihan/dana mencatat pihak standing/scope/reason/source, owner, status, respons dan keputusan/koreksi tertaut; disputed bukan otomatis unpaid/penipuan/kontrak batal. Penanganan dana/terms oleh pihak/keuangan berwenang, gangguan aplikasi oleh support; tidak mengarang chargeback rights, arbitrase atau finalitas hukum. | 005 | 017 |
| BR-COMMERCIAL-024 | BP-14/12 | Refund memisahkan requested/approved/credit-or-adjustment-recorded/refund-execution-reported/confirmed/failed/unknown sesuai sumber. Nilai/currency/beneficiary/trigger/approval/basis kebijakan perlu sah; cancelled atau credit issued bukan transfer otomatis. Kelebihan/refund/reversal harus direkonsiliasi tanpa melebihi dasar sah/double refund; hak/metode/biaya/jangka tidak diarang. | 005 | 017 |
| BR-COMMERCIAL-025 | BP-14/15/06 | Order layanan sourcing menjelaskan kebutuhan/segmen/scope, kriteria, output layanan, owner/keterbatasan, kewajiban pemberi input, basis biaya/payer/trigger/cancel dan metode konfirmasi delivery yang dipilih. Shortlist/delivery layanan bukan kandidat terpilih, Join active, reservasi kapasitas atau jaminan proyek berhasil. Operasi mencatat effort/manual cost dan gap, tanpa mengarang wawancara/kandidat nyata. | 006 | 018 |
| BR-COMMERCIAL-026 | BP-14/10 | Order pemeriksaan profil mematok subjek/evidence/version/scope/metode/keluaran layanan dan basis biaya terpisah dari reviewer/outcome Trust. Customer acceptance atas layanan administratif bukan memerintahkan checked/positive review; evidence insufficient tetap dapat menjadi hasil layanan yang terbatas jika sesuai terms sah. Pembayaran tidak membeli rating/hak bukti privat. | 007 | 019 |
| BR-COMMERCIAL-027 | BP-14/12/17/19 | Implementasi/pemeliharaan integrasi dan pengelolaan proyek tambahan hanya ditawarkan dengan scope/deliverable/owner/capacity, batas tanggung jawab/approval/data rights, maintenance/change/exit dan biaya/trigger yang jelas. Tidak menjanjikan konektor tersedia, SLA numerik, operator universal atau menerima hasil/menandatangani bagi pelanggan tanpa mandat. Kelengkapan kebijakan yang belum ada menahan penawaran bergantung. | 007 | 020 |
| BR-COMMERCIAL-028 | BP-14/16/20 | Success/transaction fee hanya usulan eksperimen setelah event biaya dapat diukur dan terms payer/payee/basis/unit/currency/trigger/source/effective version/cancel/refund disetujui. Registration, shortlist, invitation, accepted unit atau payment report tidak otomatis trigger. Event logis unik/correction/reversal dan attribution eksplisit mencegah fee ganda; belum ada rate yang ditetapkan. | 008 | 021 |
| BR-COMMERCIAL-029 | BP-09/13/14/17 | Pencatatan kompensasi/revenue share proyek bukan execution transfer/escrow/split/financing. Commercial platform tidak menambahkan fee atau hak atas dana proyek dari Agreement tersirat. Pembayaran kompleks/mitra keuangan hanya pengembangan lanjutan setelah kelayakan/proses/otoritas disahkan, tanpa klaim legalitas/integrasi tersedia; accepted, ownership dan paid tetap dimensi sumber terpisah. | 008 | 021 |
| BR-COMMERCIAL-030 | BP-14/15/12 | Ekonomi memisahkan pendapatan platform yang basis pengakuannya disahkan, invoiced amount, cash confirmed, biaya langsung dan nilai proyek. Catat onboarding/support/verification/sourcing/digital/integration/service effort per org/proyek/case dengan periode, allocation rule dan actual/estimate/unknown. Margin kontribusi usulan=pendapatan basis sah dikurangi biaya langsung applicable pada basis/currency/periode sama; missing bukan0, tanpa rate/pajak/target rekaan. | 009 | 022 |
| BR-COMMERCIAL-031 | BP-14/15/16 | Acquisition/activation cost, retensi berbayar dan payback memerlukan definition/cohort/window/source coverage serta eligible denominator. Registration bukan aktivasi; pelanggan/order/renewal/versi dedup sesuai unit. Retensi paid bukan sekadar invoice renewed; payback usulan kumulatif contribution margin terhadap biaya akuisisi hanya jika basis sebanding cukup, belum tertutup→belum payback, denominator0 undefined. Tidak mengklaim willingness-to-pay/hasil pilot tanpa bukti. | 009 | 023 |
| BR-COMMERCIAL-032 | BP-12/14/18/19/20 | Semua keputusan komersial penting mempunyai actor/party/scope/object/source/policy/base revisions, authority/current rights, reason/effective-at/recorded-at dan action/attempt ID serta audit konsisten. Private finance/third-party terms/report/export per tujuan/hak sampai serah, tanpa secret di log. Source unknown/audit gagal tidak sukses; retry reconcile, stale tak overwrite; delivery terpisah. Operasi mencatat assignment/source/hasil/gap/durasi berlabel tanpa kontak luar atau menulis keputusan pihak lain. | 010 | 024 |

## 4. Lifecycle, pengecualian dan operasi manual
### 4.1 Transisi terpisah (U, bukan enum/API final)
| Objek / asal | Pemicu / actor dan syarat | Tujuan / efek / batas |
|---|---|---|
| Offer draft | Pemilik berwenang mengesahkan versi/minimum/terms/rentang berlaku | effective version; parameter kosong bukan final/gratis/unlimited |
| Offer effective | Revisi katalog/retire oleh owner sah | Versi baru/retired untuk order baru; basis order lama tetap tertaut |
| Subscription requested | Required approvals/authority/source terms version terpenuhi | approved/pending menurut source; bukan entitlement applied atau proyek active |
| Subscription approved | Gate efektivitas/clock/period dan payment jika memang terms mensyaratkan | effective; projection entitlement bisa masih pending, tidak false-ready |
| Entitlement projection pending | Source/current revision/policy applicable sah dan applied terkonfirmasi | eligible/applied scope tertentu; bukan grant/mandat/publikasi |
| Meter usage/reservation pending | Admission terhadap source ledger/action ID/revisi/policy sah | recorded/confirmed/held/unknown; unknown perlu reconcile, bukan konsumsi0 |
| Resource usage over-limit | Policy daftar aksi/owner/disposisi diketahui | Gate aksi baru sesuai policy; tidak delete resource/kontrak atau auto-charge |
| Change requested | Diff/affected resources/terms/approval/effective source sah | Revisi baru pending/effective/applied terpisah; no prorata/credit default |
| Term approaching end | Renewal dasar/consent/notice/periode/metode yang dipilih | Renewal proposed/approved/effective atau nonrenewal; diam bukan auto-charge |
| Invoice draft | Source order/service/item/value/currency/period/authority lengkap | issued version; delivery/cash tetap dimensi berbeda |
| Invoice issued | Delivery melalui kanal dipilih dan recipient current rights | sent/failed delivery; pesan retry bukan issue ulang atau payment confirmed |
| Invoice issued | Koreksi/void/credit oleh authority dengan scope/reason/basis | Record penyesuaian tertaut; sumber lama tidak ditimpa, credit bukan refund |
| Payment reported | Pemeriksa sah menelusuri source/periode/amount/currency/allocation | confirmed/partial/unmatched/duplicate/disputed/reversed/unknown sesuai sumber |
| Commercial overdue | Due/terms/source dana/current revision dan policy pembatasan terbukti | Reminder/restriction/disposisi scope sah atau held gap; bukan proyek batal/data hilang |
| Dispute submitted | Standing/reason/source/owner tersedia | in-review/needs-evidence/resolved beralasan; bukan chargeback/utang terbukti otomatis |
| Refund requested | Basis nilai/beneficiary/terms/otoritas disetujui | approved/declined; approval belum cash executed/confirmed |
| Refund approved/reported | Source execution terkonfirmasi atau belum pasti | confirmed/failed/unknown, reconcile dahulu sebelum retry; tidak transfer oleh dokumentasi |
| Subscription cancel requested | Kajian term/scope/owner/resource/obligations dan source decision sah | end scheduled/effective sesuai policy; requested tidak refund/delete/cancel project |
| Subscription ended/held | Rejoin/restore dengan dasar policy/source/hak terkini | Term/eligibility baru jika sah, tidak revive consent/grant terminal |
| Service order agreed | Owner/capacity/scope/output/input/rights/basis biaya sah | in-progress/delivered/gap/accepted-service menurut terms; outcome domain lain terpisah |
| Fee event candidate | Measurable source/terms/trigger/effective version/unique ID sah | assessable/corrected/reversed event sesuai policy; bukan default platform fee |
| Action/delivery/projection unknown | Source/ID/otoritas/revisi dapat direkonsiliasi | confirmed source result atau held; no last-write-wins atau retry efek buta |

Nama state/urutan waktu usulan untuk review, bukan janji auto-renew/dunning/billing engine sudah ada. Batas tepat T/clock/zona/pause/notice mengikuti fixture/policy eksplisit, tidak diberi nilai produksi. Hak dicabut menolak tindakan baru yang bergantung tanpa menunggu propagation. Source effective belum projection applied tidak disamakan seluruh modul atomik.

### 4.2 Jalur alternatif/gagal dan pemulihan
| Kondisi | Owner / tindakan | Batas |
|---|---|---|
| Wrong customer/payer/mandat atau finance scope privat | Identity/owner mandat/akses, pelanggan berwenang | Deny aman; payer/admin/entitlement tidak membuka seluruh terms |
| Minimum offer/approval/clock/kuota belum dipilih | Produk/komersial mencatat gap dan meminta keputusan | Draft boleh, gate final/admission tergantung ditahan, no gratis/unlimited |
| Meter unavailable/concurrent/duplicate/unknown | Teknologi/owner meter menelusuri source/action ID/revisi | Tidak mengasumsikan reserved/0/realtime global, tidak menggandakan konsumsi |
| Downgrade melebihi kuota baru | Pelanggan/produk/akses memilih disposisi | Diff/terms/approval berlaku, no erase data/charge otomatis atau bypass grant |
| Overdue tetapi pembayaran partial/disputed/unknown | Keuangan/source owner merekonsiliasi dengan policy due/restriction | Jangan menyamakan semua unpaid pasti atau memilih grace default |
| Payment bukti duplikat/unmatched/wrong currency | Keuangan memeriksa source/allocation dan standing | Tidak lunas otomatis atau memindah saldo antar tenant/currency tanpa basis |
| Invoice salah setelah issued | Authority keuangan mencatat adjustment/reason/reference | Histori lama tertaut; credit/void bukan uang kembali atau pajak legal yang diklaim |
| Refund requested/approval/confirmation race | Owner finance menilai source/base revision/authority/allocation | Hasil unknown reconcile sebelum retry; no double refund/auto-charge |
| Input sourcing/kandidat/capacity/connector belum cukup | Owner service mencatat gap/effort dan disposisi agreed scope | Tidak mengarang output/wawancara/jaminan atau integrasi tersedia |
| Trust outcome tidak positif sesudah layanan dibayar | Reviewer Trust tetap memakai bukti/scope | Bayar tidak membeli verified/review positif/rating; dispute layanan bukan edit outcome |
| Source correction/rights revoked saat export/delivery | Owner sumber/akses menahan serah di luar hak terkini | Snapshot/cache bukan izin abadi; output hanya scope sah |
| Audit/hasil mutation tidak pasti | Owner teknis/operator reconcile intent/source/action/attempt ID | SAVE_UNCONFIRMED/unknown, audit wajib gagal tidak dianggap sukses |
| Cancel/end dengan proyek/kewajiban aktif | Pelanggan/komersial/domain owners menetapkan disposisi | End layanan bukan accepted/paid/ownership atau hilangnya kewajiban pihak lain |

### 4.3 Operasi manual dan audit
P1 dapat memakai case/reference dan pemeriksaan manual yang berotoritas; tidak mensyaratkan payment gateway/vendor/API terpasang. Operator menata intake/checklist/assignment dan rujukan bukti yang diizinkan; pemilik domain/keuangan/pelanggan berwenang memutus substansi. Masalah aplikasi ke support; terms/kompensasi/mutu/dana ke pihak pemilik sumber. Tidak menghubungi pihak luar atau mengirim invoice/charge/refund dalam sesi dokumentasi ini.

Audit minimal: actor/party/customer/payer/payee, resource/scope/base-source-policy versions, authority/rights, action/attempt/case IDs, reason/outcome known-unknown, effective_at/recorded_at, reference consent/approval/adjustment bila relevan. Tidak ada credential/token/payload private terms dalam log/feed bebas. ID sama payload sama satu efek logis, payload berbeda konflik; source version lama tidak overwrite baru.

Catatan bantuan: assignment/tindakan/source/hasil/gap/duration value+kind actual/estimate/unknown dan basis biaya jika benar ada. Unknown bukan0/gratis atau karyawan tidak bekerja. Notifikasi minimum/rujukan aman, current recipient rights saat kirim/serah; delivery pending/sent/failed berbeda persetujuan/receipt/putus mutu/dana. Retensi/batas file/presisi/kanal/jendela retry/masa ID/clock belum dipilih, bukan unlimited.

## 5. Ekonomi, metrik, risiko dan ilustrasi
### 5.1 Definisi ekonomi usulan, tanpa nilai faktual
| Ukuran | Definisi/basis yang perlu ditetapkan | Batas dan sumber |
|---|---|---|
| Pendapatan per organisasi/proyek | Pendapatan platform pada basis pengakuan yang disahkan / unit org atau proyek applicable dalam kohor | Pisahkan invoice issued, cash confirmed, revenue basis dan GMV; currency/periode/coverage sama; policy pengakuan/akuntansi belum ditetapkan |
| Biaya pelayanan langsung | Onboarding/support/verification/sourcing/digital/integration/project-management costs yang attributable dengan source/allocation rule | Waktu actual/estimate/unknown, rate/basis biaya bila ada; shared cost dialokasikan sekali, bukan semua dibebankan ganda ke tiap proyek |
| Margin kontribusi (U) | Revenue basis sah minus direct cost applicable pada currency/periode yang sebanding | Jika biaya/revenue belum lengkap tampil coverage/unknown atau partial berlabel, bukan menganggap missing0. Overhead/allocation/classification policy tetap OPEN |
| Acquisition cost (U) | Biaya akuisisi kohor menurut definition dan source / pelanggan baru eligible pada definisi yang dipilih | Lead/signup/order bukan otomatis paid customer; biaya unknown bukan gratis; denominator0 undefined |
| Activation cost (U) | Biaya onboarding/aktivasi attributable / organisasi yang benar mulai kolaborasi nyata menurut definisi BP-15/16 | Registration/payment/invoice saja bukan aktivasi; cohort window/lag/source coverage diperlukan |
| Retensi berbayar | Pelanggan paid eligible yang berlanjut menurut source/payment definition dan periode yang sama / eligible paid cohort awal | Pisahkan renewal ordered/invoiced/reconciled paid, unknown/churn/cancel/pause; versi/order ganda tidak menambah customer |
| Payback akuisisi (U) | Waktu ketika cumulative contribution margin comparable kohor menutup biaya akuisisi applicable menurut definition | Belum tercapai→belum payback; basis/period/source kurang→unknown, bukan0 bulan atau proyeksi pasti. Forecast terpisah dari aktual |
| Service economics | Effort/cost/delivery/gap dan revenue basis per layanan/segmen/kohor | Sourcing menghasilkan shortlist bukan proyek sukses; verification outcome buruk tidak berarti rating harus dibeli; belum ada target margin/kapasitas |
| Monetization experiment | Offer/price hypothesis version, target payer/scope, event pembelian/penolakan beserta alasan jika benar dikumpulkan | Tidak ada hasil wawancara/willingness-to-pay/pilot di sini; ini kebutuhan bukti untuk keputusan pemilik kelak |

Tidak menjumlah mata uang berbeda atau mengonversi tanpa basis/source/rule yang disahkan. Tidak memilih rate tenaga kerja, harga paket, kurs, pajak, aturan rekognisi pendapatan, periode legal atau return/refund rights. Tujuan tabel: kontrak definisi/source dan gap sebelum implementasi/validasi, bukan nasihat keuangan/akuntansi yang diklaim berlaku.

### 5.2 Metrik operasi dan produk
| Ukuran | Definisi/sumber | Pencegahan klaim keliru |
|---|---|---|
| Offer/order conversion | Customer/order eligible per offer-version/scope/window dan known gaps | Draft/submitted/approved/effective/applied/paid terpisah; jangan klaim mau membayar dari registration |
| Entitlement/usage | Applicable scope/unit/periode/pool/definition dan eligible/held/over-limit/unknown/reconciled | Unknown bukan0/unlimited, members/invites bukan unit default, meter bukan kapasitas kemampuan mitra |
| Billing/payment coverage | Invoice item/amount/currency/period issued/corrected, payment reported/allocated/partial/unmatched/reversed/unknown | Invoice sent bukan cash/revenue; adjustment bukan refund; duplicate/retry tidak menambah billable event |
| Case/operational burden | Case/reason/owner/outcome/source age dan effort actual-estimate-unknown | Close tiket bukan hasil diterima/dana settled; clocks/targets belum dipilih |
| Service delivery | Order/output/gap/method/owner/basis biaya per layanan | Delivery/bayar bukan selected/Join/quality verified/positive rating/available integration |
| Conditional fee | Unique eligible event/terms/basis/source/correction coverage | Satu source event tidak bill berkali-kali, belum ada biaya universal atau auto-trigger |
| Keberhasilan BP-16 | Unik collaboration ID dengan sedikitnya dua organisasi atau satu organisasi+profesional independen; scope selesai/hasil dikonfirmasi sah | Payment/subscription renewal/invoice/shortlist/service delivery/accepted unit/retry bukan sukses baru |

Semua laporan menyebut definition_version/unit/cohort/window/timezone/cutoff/source coverage/exclusions/numerator/denominator/unknown, sesuai hak pemirsa. Denominator0 tidak terdefinisi, filtered rights bukan total jaringan, partial/forecast bukan hasil lengkap aktual. Baseline/target tidak dibuat; belum ada hasil pilot/validasi pelanggan. Reconciliation/correction sumber tertaut tanpa memalsukan kejadian historis.

### 5.3 Risiko dan kebutuhan bukti
| Risiko/asumsi | Respons U / bukti yang diperlukan |
|---|---|
| Customer/payer/beneficiary salah scope | Context/mandat/pihak dan reference terms, uji admin tanpa hak/participant-only |
| Paket belum jelas dianggap gratis/unlimited | Minimum/version/approval/gap eksplisit; keputusan produk/komersial sebelum rilis |
| Paid/entitlement mengalahkan akses data | Current rights resource/tujuan, simulasi revoke/child privat/case historis |
| Concurrent/metering stale menimbulkan salah admission/bill | Definition/source ledger/action ID/reconciliation, uji duplicate/unknown/batas T; no realtime global claim |
| Churn/overdue menyebabkan proyek/histori hilang | Disposisi end/change per domain; no auto-delete/accept/cancel kontrak |
| Bukti uang/credit/refund disamakan cash | Source confidence/allocation/version dan unknown, anti-duplicate/reversal/dispute tracking |
| Layanan dijual melebihi capacity/otoritas | Scope/owner/deliverable/maintenance/exit/data rights dan actual effort; policy wajib kurang→tahan janji |
| Success fee/GMV disamakan revenue | Trigger/terms/unique event dan basis pendapatan terpisah, tanpa hidden fee |
| Biaya manual/partial source membuat margin semu | Allocation/cost basis/unknown/coverage; jangan isi0 atau mengklaim unit economics terbukti |
| Monetization tanpa kebutuhan nyata | BP-15 pilot/willingness-to-pay evidence nanti, bukan wawancara/pembayaran rekaan |

### 5.4 Contoh A/B/C/D (A, bukan pelanggan nyata)
A koordinator mempertimbangkan offer o1; B/C dan D profesional independen peserta proyek. Actor A yang punya mandat meninjau scope/period/unit/terms; admin tanpa mandat tidak otomatis membeli. Saat source term efektif tetapi entitlement belum applied, label pending reconciliation terlihat, bukan semua fungsi sudah aktif. B/D dapat berakses terbatas proyek sesuai sumber grant dan policy, bukan otomatis paid seat atau anggota A.

A meminta downgrade ketika usage melampaui definisi kapasitas baru. Usul/diff/approval/waktu efektif/disposisi harus jelas; tidak menghapus dokumen atau menagih overage otomatis. Jika A cancel, proyek dan kewajiban kompensasi B/C/D tetap ditinjau pemilik Agreement, hasil Acceptance dan dana source masing-masing. Unknown/revoke tidak ditutup dengan cache/hak lama.

Invoice platform untuk o1 tidak membayar vendor B. Upload bukti A yang partial/unmatched tidak otomatis lunas. Koreksi invoice menghasilkan reference adjustment yang berotoritas; kredit tercatat bukan transfer refund. Refund requested/approved/confirmed tetap berbeda, termasuk saat timeout/duplicate. Tidak ada nilai rupiah/pajak/kurs/periode pembayaran yang diasumsikan.

Jika A memesan sourcing, output bisa shortlist/gap sesuai scope; bukan jaminan C terpilih/Join aktif. Bila B membayar pemeriksaan, Trust tetap menilai bukti yang nyata, tidak menerima instruksi positive rating. Integrasi/pengelolaan proyek hanya scope/capacity/mandat yang benar-benar disepakati. Effort manual dicatat actual/estimate/unknown; biaya baru dihitung bila basisnya tersedia. Hipotesis offer/biaya/retensi/payback harus diuji melalui bukti nyata kelak, bukan dianggap tervalidasi oleh contoh ini.

## 6. Skenario peninjauan bisnis, bukan AC aplikasi
SC001–006 checkpoint sebelumnya dipertahankan;007–024 melengkapi proses. Semua Given/When/Then adalah rancangan peninjauan, bukan tes aplikasi lulus. Policy/authority pada fixture harus dinyatakan, tidak berarti keputusan produksi sudah approved.
| ID | Given / When / Then | BR |
|---|---|---|
| SC-COMMERCIAL-001 | Given actor admin tanpa mandat pembelian. When mengajukan order untuk organisasi. Then aksi bergantung ditahan, bukan semua admin dianggap pembeli berwenang. | 001 |
| SC-COMMERCIAL-002 | Given penawaran belum memuat unit/periode/nilai yang diperlukan. When finalisasi diminta. Then gap/policy-required tampil, bukan harga0/gratis/unlimited. | 002 |
| SC-COMMERCIAL-003 | Given A membayar platform dan B/D peserta undangan berscope proyek. When akses terms privat atau fungsi organisasi lain diminta. Then entitlement/membership/mandat/grant diperiksa terpisah, tanpa hak global. | 003,004 |
| SC-COMMERCIAL-004 | Given invoice platform issued/sent dan hasil proyek accepted sebagian. When status dana diperiksa. Then invoice/delivery/hasil/settlement tetap terpisah; tidak auto-bayar vendor atau NSM baru. | 005,006 |
| SC-COMMERCIAL-005 | Given bukti pembayaran uploaded atau layanan pemeriksaan dibayar. When rekonsiliasi/outcome dinilai. Then sumber dana belum pasti tetap unknown, Trust tidak menaikkan rating atau menjalankan escrow/split. | 006,007 |
| SC-COMMERCIAL-006 | Given cancel/overdue atau hasil callback lama belum pasti. When perubahan diminta. Then source/otoritas/versi direkonsiliasi tanpa auto-charge/refund/delete/accept kontrak proyek atau histori. | 008 |
| SC-COMMERCIAL-007 | Given offer o1 disahkan dengan unit/periode/source ketentuan, sementara katalog baru o2 berubah. When order lama ditinjau atau penawaran baru difinalkan dengan parameter kosong. Then o1 tetap basis historis dan o2 perlu pengesahan/kelengkapan sendiri; kosong bukan gratis/unlimited/final. | 002,009 |
| SC-COMMERCIAL-008 | Given actor berwenang menyetujui subscription sesuai offer/policy effective, tetapi entitlement projection belum applied. When aktivasi/fungsi bergantung diminta. Then source approval/effective/period/gate pembayaran yang memang disepakati diperiksa dan applied terpisah; order/paid tidak membuat Join/proyek active atau false-ready. | 001,010,011 |
| SC-COMMERCIAL-009 | Given definisi unit scope/periode/exclusions disahkan dan source ledger memiliki event identik diulang atau unavailable. When konsumsi/metering dievaluasi. Then hitungan mengikuti unit/version applicable sekali, sumber unavailable unknown bukan0/unlimited; member/invite bukan otomatis seat dan meter bukan kapasitas mitra. | 003,012,013 |
| SC-COMMERCIAL-010 | Given dua permintaan bersaing pada kapasitas tersisa terbatas atau hasil reservation unknown. When admission/retry diproses. Then revisi/policy/ledger direkonsiliasi tanpa overbooking/efek ganda yang tak sah; over-limit/unknown dibedakan access-denied tanpa auto-delete/overage charge/grant baru. | 013,014 |
| SC-COMMERCIAL-011 | Given downgrade/upgrade pending mengubah scope/kuota dan mungkin ada resource aktif. When pihak meminta efek/prorata. Then diff/approval/source effective/applied dan disposisi usage ditinjau, versi lama tidak ditimpa dan tidak ada rumus prorata/credit default. | 015,008 |
| SC-COMMERCIAL-012 | Given term mendekati akhir tetapi dasar renewal/consent/trial/notice/metode billing belum dipilih. When renewal/auto-charge diminta. Then gate policy menahan aksi, bukan consent karena diam atau trial gratis/grace otomatis; renewal bukan kolaborasi sukses baru. | 016 |
| SC-COMMERCIAL-013 | Given invoice menurut sumber terlihat overdue namun bukti dana/source terbaru belum dapat direkonsiliasi. When pengingat/restriction diproses. Then current source/clock/policy/otoritas dicek, unknown/disputed dibedakan, tanpa grace rekaan/auto-delete atau callback lama menimpa status baru. | 017,006 |
| SC-COMMERCIAL-014 | Given pelanggan meminta cancel/end dan masih ada kewajiban layanan/proyek/resource historis. When disposisi ditinjau atau restore diminta. Then requested/effective/renewal/end/utang/refund dan hak histori terpisah; tidak cancel proyek/accept hasil/delete bukti atau revive grant terminal otomatis. | 008,018 |
| SC-COMMERCIAL-015 | Given invoice issued mengacu order o1/item/periode/currency dan ditemukan kesalahan. When koreksi/credit dibuat. Then authority/aritmetika/policy dan rujukan lama-baru/reason diperiksa, bukan overwrite issued/pajak/kurs rekaan; credit record bukan cash refund. | 006,019,020 |
| SC-COMMERCIAL-016 | Given satu payment reference diklaim untuk dua invoice/tenant atau nilainya partial/berbeda currency/unmatched. When allocation/retry dilakukan. Then sumber/otoritas/version/amount/currency direkonsiliasi, duplicate tidak menggandakan saldo dan partial/unknown tidak dipaksa paid atau dialihkan lintas tenant. | 021,022 |
| SC-COMMERCIAL-017 | Given sengketa tagihan dan refund requested dengan source dana belum pasti. When case/approval/refund execution dinilai. Then standing/reason/basis/beneficiary/current source diperiksa, requested/approved/credit/executed-confirmed terpisah; tidak double refund/chargeback rekaan atau kontrak batal otomatis. | 023,024 |
| SC-COMMERCIAL-018 | Given pelanggan memesan sourcing dengan scope/kriteria/output/owner/basis biaya yang sah. When shortlist/delivery dilaporkan atau kandidat belum ditemukan. Then hasil/gap/effort layanan dicatat menurut terms, bukan selected/Join active/reservasi/jaminan proyek atau wawancara/kandidat fiktif. | 025 |
| SC-COMMERCIAL-019 | Given layanan pemeriksaan profil dibayar tetapi bukti belum cukup. When service delivery dan Trust outcome ditinjau. Then scope/order/cost terpisah dari reviewer/outcome/izin; tidak membeli checked/positive review/rating lebih tinggi atau data privat. | 007,026 |
| SC-COMMERCIAL-020 | Given rencana integrasi/pengelolaan proyek belum memiliki capacity/owner/data rights/approval/maintenance/exit yang disepakati. When penawaran/eksekusi diminta. Then gap menahan janji bergantung, tanpa mengklaim API/vendor/SLA atau operator berwenang menerima/menandatangani bagi pelanggan. | 027 |
| SC-COMMERCIAL-021 | Given event success/transaction fee atau pembagian dana proyek belum memiliki trigger/basis/payer/source/policy sah. When invoice/transfer/retry diminta. Then gate tertahan tanpa fee tersirat/escrow/split; bila event eksperimen sah diduplikasi, satu event logis tertaut/correction mencegah tagihan ganda, bukan semua accepted/registered otomatis dikenai biaya. | 007,028,029 |
| SC-COMMERCIAL-022 | Given data invoice/cash/revenue-cost tersedia dalam basis/mata uang/periode berbeda dan bantuan manual ada duration unknown. When margin/biaya layanan dihitung. Then basis/coverage/allocation/actual-estimate-unknown dipisah, missing bukan0 dan tidak dijumlah currency/biaya dua kali atau mengarang rate/rekognisi pendapatan. | 005,030 |
| SC-COMMERCIAL-023 | Given organisasi registered tetapi belum menjalankan kolaborasi, atau invoice renewal issued tanpa source paid dan biaya akuisisi belum kembali. When activation/retention/payback/NSM dilaporkan. Then unit/kohor/source/denominator0/cutoff dijelaskan; tidak mengaku aktivasi/paid retention/payback/sukses atau validasi willingness-to-pay dari event itu saja. | 031,005 |
| SC-COMMERCIAL-024 | Given actor hanya berhak scope bantuan/export tertentu dan grant dicabut sebelum serah, atau action/audit/source revision unknown. When laporan/delivery/retry/callback diproses. Then current rights dan source/action ID direkonsiliasi tanpa data privat/secret bocor/overwrite/efek ganda; audit gagal bukan sukses dan bantuan mencatat sumber/hasil/gap/durasi jujur. | 032 |

## 7. Hubungan spesifikasi fitur sesi20
[SPEC-COMMERCIAL](../02-features/10-commercial.md) kini10 fitur substantif/66 AC Given/When/Then positif dan negatif. Setiap fitur memuat sumber BP/BR/fase/dependensi/akses/prasyarat, alur normal-alternatif-gagal, layar/aksi/data-validasi/status/efek/notifikasi/audit.32 BR seluruhnya memiliki AC langsung dan24 SC dipetakan, semua AC belum dieksekusi. Definisi32 BR/24 SC tetap; planned/belum AC pada checkpoint sesi19 adalah historis.
| ID fitur aktual | Paket / fase | BR terkait | AC khusus |
|---|---|---|---|
| FEAT-COMMERCIAL-001 | Pelanggan, katalog dan penawaran berversi; P1 pencatatan/kendali dasar; paket/rilis berbayar menurut persetujuan dan kesiapan fase3 | 001,002,009 | 001–006 |
| FEAT-COMMERCIAL-002 | Entitlement, kapasitas dan metering; P1 eligibility guard dasar/manual; metering/pool/reservation/overage lanjutan setelah policy/keandalan cukup | 003,004,008,012,013,014 | 007–012 |
| FEAT-COMMERCIAL-003 | Tagihan platform dan koreksi; P1 reference/manual invoice record; issuance/adjustment menurut policy; bukan payment execution kompleks | 005,006,007,008,019,020 | 013–018 |
| FEAT-COMMERCIAL-004 | Lifecycle subscription dan perubahan; P1 pencatatan/gate manual; otomasi renewal/dunning/billing tidak diasumsikan tersedia | 010,011,015,016,017,018 | 019–024 |
| FEAT-COMMERCIAL-005 | Bukti dana, allocation, sengketa dan refund; P1 record/rekonsiliasi manual; execution pembayaran kompleks hanya lanjutan setelah policy/proses/mitra sah | 021,022,023,024 | 025–030 |
| FEAT-COMMERCIAL-006 | Order layanan sourcing; Layanan manual terstruktur menurut scope/capacity/approval; bukan pencocokan/hasil terjamin | 025 | 031–036 |
| FEAT-COMMERCIAL-007 | Pemeriksaan, integrasi dan layanan kelola; P1 pemeriksaan dasar/manual; integrasi/maintenance/pengelolaan hanya bila capacity/proses/otoritas cukup | 026,027 | 037–042 |
| FEAT-COMMERCIAL-008 | Fee bersyarat dan batas dana proyek; Eksperimen setelah event/terms/source terukur sah; pembayaran kompleks/financial partner execution lanjutan, bukan MVP | 028,029 | 043–048 |
| FEAT-COMMERCIAL-009 | Ekonomi, retensi dan pengukuran; P1 catatan biaya/metrik dasar; analitik/proyeksi lanjut setelah basis, data dan izin cukup | 030,031 | 049–054 |
| FEAT-COMMERCIAL-010 | Audit, operasi, akses dan laporan; P1 case/audit/current rights/ekspor/metrik operasi dasar; quality/integrasi lanjut menurut policy | 032 | 055–060 |

## 8. Keputusan, sumber lintas modul dan kelanjutan
| Keputusan / pemilik fungsi | Pilihan yang perlu disahkan | Rekomendasi U / dampak |
|---|---|---|
| DEC-036/004/006/007; produk/komersial/customer berwenang/akses/owner meter | Offer minimum/version/clock/price-unit-currency, subscription gate/change/renewal/trial/overdue/end, metering/admission/over-limit/disposisi | Eligibility bukan ACL, source effective berbeda applied, unknown/gap tidak diisi default; finalisasi001/002/004 bergantung keputusan |
| DEC-037/004/010/022/029; keuangan/komersial/payer-payee/customer berwenang/teknologi | Issue/adjustment/payment-source/allocation/dispute/refund/current authority/clock/audit/retensi, currency/precision dan basis pengakuan | Record/source terpisah, credit bukan refund, no double allocation/charge/refund; finalisasi003/005/010 dan financial reporting tergantung policy |
| DEC-038/004/010/022/035; produk/komersial/service owners/Trust/operasi/Insights/keuangan | Service scope/capacity/owner/fee basis/change/cancel/data rights, measurable success fee trigger, cost allocation/cohorts/retention/payback | Deliverable bukan jaminan domain lain, payer bukan rating, sumber event/biaya/unknown jujur; finalisasi006–009 bergantung pilihan |

[Identity](../02-features/01-identity.md)/[Join](../02-features/04-join.md) tetap sumber actor-party/mandat/partisipasi/grant; Commercial hanya membaca eligibility/kewenangan yang sah. [Agreement](../02-features/05-agreement.md) tetap pemilik kompensasi/terms/perubahan proyek; tidak ada hidden platform fee atau transfer dana tersirat. [Trust](../02-features/09-trust.md) menerima reference service/evidence scope, bukan instruksi outcome atau data privat bebas. Hasil/criteria/accepted dan kelayakan BP-16 tetap sumber Acceptance/Agreement, bukan invoice/payment. Platform Operations/Insights/lintas modul masih planned; referensi kontrak konseptual bukan API atau vendor yang sudah tersedia.

Semua DEC-001–038 tetap OPEN; tidak ada keputusan pemilik baru, harga/pajak/SLA/legalitas/retensi/hasil pilot yang dibuat. Sumber snapshot/checkpoint lama dicatat metadata; BR001–008 dan SC001–006 tetap. Tabel/BR/SC dan [traceability](../00-governance/traceability.md) menunjukkan32 aturan mempunyai SC dan fitur/AC langsung yang nyata pada spesifikasi, belum hasil tes.

Sesi20 SPEC-COMMERCIAL telah tersedia sebagai draf; berikutnya sesi21 BUS-PLATFORM-OPERATIONS. Pendalaman Commercial40, rekonsiliasi43–45 dan approval pemilik tetap diperlukan. Bisnis dan fitur review-ready sebagai draf, belum approved/diimplementasikan/diuji/divalidasi; keseluruhan belum memenuhi kriteria siap ditinjau plan. Tidak ada coding aplikasi, riset eksternal/wawancara/kontak pihak luar atau penagihan/transfer yang dilakukan sesi dokumentasi ini.

## Pendalaman40 —17 November2026
[Review Commercial](../00-governance/reviews/40-commercial.md):66 AC/10 area,16 fixture dan6 gap policy.32 BR/66 AC baseline tetap,review desain bukan actual tests/owner approval.
Penjelas U:customer/payer/payee/beneficiary/actor,purchasing mandate,function entitlement danresource ACL berbeda. Meter units/pool/window/exclusions bukan vendor capacity ataudefault billable membership;source unknown bukan0/reserved/unlimited. Concurrency memakai source ledger/policy/versions,duplicate tidak consume dua kali.
Issued invoice/credit/cancel/refund approval/service delivered/payment reported bukan source cash confirmed/refund execution/accepted/NSM. Source evidence/amount/currency/beneficiary/current basis danauthority dicek sebelumallocation/refund/retry;unknown reconcile dahulu,credit bukan cash,no double allocation/refund ataustale overwrite.
Offer/term versions danconsent clock explicit;no default auto-renew/charge/prorata/trial/grace/overage/delete. End/restore/overlimit tidak membatalkan proyek/menghapus bukti ataurevive grants. Paid services tidak menjamin selection/Join/verification/rating ataukonektor tersedia. Conditional fee memerlukan approved measurable unique event/version/correction danphase,bukan fee universal atauexecution darirevenue-share terms.
Economics/retention memakai comparable source currency/period/recognition/allocation/cohort,actual-estimate-unknown danforecast dipisah. Missing rate/cost bukan0,denominator0 undefined,renewal invoice bukan paid retention,signup bukan activation. DEC036/037/038 terkait tetap OPEN,tanpa harga/tax/FX/accounting/legal form/vendor/SLA/retention dipilih. Review40 draf selesai setelahsave/verify,next41 Operations.
