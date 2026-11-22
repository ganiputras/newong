# SPEC-COMMERCIAL — Langganan, entitlement, tagihan, layanan dan ekonomi

Mulai dari [contoh alur bisnis](../01-business/10-commercial.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID | SPEC-COMMERCIAL |
| Status | review-ready sebagai draf spesifikasi sesi20; belum approved/diimplementasikan, seluruh AC belum dieksekusi |
| Tanggal | 17 November2026, WIB |
| Arah | [Blueprint](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6; terutama BP-14, terkait BP-07/08/09/10/12/13/15/16/17/18/19/20 |
| Aturan sumber | [BUS-COMMERCIAL](../01-business/10-commercial.md) §3/6/7;32 BR/24 SC, blob 208e9519f0512e469f07f0a9f7a202b6021f073b |
| Snapshot main dibaca | ca784c9a53ea540013c59bd2de2f3fea918a7a0b |
| Fondasi aktual | [Identity](01-identity.md) C-01–08; [Join](04-join.md) J-01–08; [Agreement](05-agreement.md) G-01–08/fitur005/006/007/010 dan AC025–032; [Trust](09-trust.md) T-01–08/AC012/055 |
| Revisi fondasi | Identity 7bb099d302d336a218be842dc1b1234da55b1620; Join 9bd1630f205fd5b186166cbbd0d0574b71e28678; Agreement d7526474d63c769a1946191bc4bac20bd2fd9a90; Trust ac698a61c89ee4b34666756f3bc9c6544893e745 |
| Cakupan |10 fitur substantif;60 AC khusus+6 bersama=66, seluruh32 BR mempunyai AC langsung dan24 SC dipetakan |
| Fase | P1 catatan/guard/manual dasar; paket/rilis berbayar sesuai kesiapan fase3; fee eksperimen hanya setelah trigger/terms sah, pembayaran kompleks/skor universal/AI lanjutan |
| Dependensi planned | Platform Operations/Insights, domain-model/access-data/integrations-events/quality-operations dan delivery |
| Keputusan OPEN | [DEC-036/037/038](../00-governance/decisions.md), terkait004/006/007/008/009/010/022/029/032/035; tidak ada keputusan pemilik baru |

## 1. Cara membaca dan batas sumber
**B** adalah arah blueprint/sumber BR pada BUS; **U** adalah desain turunan; **A** adalah ilustrasi. Nama layar/status/field/kode alasan, gate/ledger/checklist, policy fixture dan rumus laporan di sini U. Diam bukan approval; hanya pemilik mengesahkan. Tidak mengubah blueprint, melakukan coding aplikasi, menagih/mentransfer/mengembalikan uang atau menghubungi pihak luar dalam sesi dokumentasi ini.

Customer/payer/beneficiary berbeda actor, membership, mandat pembelian, actual participation dan grant resource. Langganan/entitlement hanya eligibility fungsi/kapasitas, bukan akses semua terms/dokumen atau authority menerima hasil. Peserta undangan dapat punya akses terbatas proyek sesuai blueprint; bukan otomatis member/subscriber/billable seat.

Offer/order/approval/source effective/projection applied, usage/reservation, invoice/delivery, payment reported/reconciled confirmed, allocation/credit/refund, service delivered, Trust outcome, mutu Acceptance, kepemilikan/izin publikasi dan sukses BP-16 tetap terpisah. Revenue platform, invoiced amount, cash confirmed dan nilai transaksi proyek tidak dicampur tanpa basis.

### Fase dan parameter yang belum dipilih
P1 pencatatan/gate/reference/rekonsiliasi manual bersumber tidak mensyaratkan gateway/mitra/API/vendor terpasang. Menulis AC lanjutan tidak berarti auto-renew/dunning/metering kompleks/transfer/refund execution sudah tersedia. Fase/rule yang diperlukan harus explicitly enabled pada fixture. Complex payment/escrow/split/financing, universal score dan AI bukan gate MVP; AI fase5 mengikuti blueprint.

Harga/kuota/trial/grace/notice/prorata/rate fee/pajak/kurs/recognition/currency precision/retensi/SLA/metode legal/partner belum disahkan. Mandatory policy/source kurang menahan aksi bergantung; draft/gap boleh dicatat sesuai hak. Tidak membuat angka0/gratis/unlimited/default atau klaim legal/akuntansi/customer validation. Rumus ekonomi BUS§5 tetap U untuk review, bukan kebijakan yang berlaku universal.

## 2. Kontrak COM-01–COM-08 berlaku untuk SETIAP fitur
| ID | Perilaku bersama |
|---|---|
| COM-01 | Periksa actor/party/context, membership bila representasi, mandat tindakan/scope, customer/payer/beneficiary, standing/partisipasi bila relevant dan resource-purpose grants pada baca/cari/preview/mutasi/proses/delivery/serah export. Paid/admin/assignment/invite/eligible bukan authority atau hak child. Revoke menahan aksi berikutnya tanpa menunggu proyeksi/meter/indeks; sumber hak tak terbukti menahan tindakan bergantung. |
| COM-02 | Mutation membawa object/base/source_revision dan logical_action_id, cek ulang hak/versi saat efek. Same ID+payload satu efek sah, ID sama isi berbeda konflik. Keputusan penting/audit wajib konsisten; audit gagal bukan success. Timeout unknown → SAVE_UNCONFIRMED dan source/action ID reconcile sebelum retry. Stale callback tidak overwrite; tidak menjanjikan transaksi semua modul atomik. |
| COM-03 | Audit aman actor/party/customer/payer/payee/scope/resource/base/source/policy versions, authority/current rights, reason/outcome/limitations/effective_at/recorded_at/action-attempt IDs dan references approval/adjustment/allocation yang benar ada. Atribusi historis tetap. Tanpa credentials/token/private finance payload bebas; retensi/ukuran/umur ID masih OPEN. |
| COM-04 | Delivery pending/sent/failed terpisah dari order/approval/issue/cash/refund/effect. Recipient current rights dicek saat kirim/serah, hanya ringkasan minimum/ref aman. Gagal kirim tidak membatalkan decision sah atau memperpanjang consent; retry pesan tidak mengulang domain. Sent/read/diam bukan persetujuan/confirmation. Kanal DEC-009 OPEN; tidak fallback mengontak pihak luar otomatis. |
| COM-05 | Semua layar membedakan empty sah+aksi boleh, loading/belum tahu, success ID/revisi tersimpan, validation per field, denied aman, conflict, source-unavailable, policy-required dan save-unconfirmed. Unknown bukan0/gratis/unlimited/paid. Konflik muat basis berizin/tinjau diff/reconcile, bukan overwrite. Draft lokal hanya selama hak sah; payload dicabut tidak dipertahankan lewat cache. |
| COM-06 | Minimum/authority/clock/unit/kuota/rate/precision/standing/consent/retensi/rule belum dipilih→POLICY_REQUIRED, fase belum tersedia→PHASE_NOT_ENABLED, source tak dapat diperiksa→DEPENDENCY_UNAVAILABLE untuk aksi bergantung. Status/waktu/aktor otoritatif dari sumber sistem, zona/urutan/cutoff jelas. Batas T memakai fixture/policy eksplisit sebelum/tepat/sesudah, bukan angka atau semantik produksi rekaan. |
| COM-07 | Order/offer/terms/invoice/item/payment/allocation/refund/service/event/cost basis harus cocok customer/party/scope/unit/currency/periode/version/tujuan. Current v2 tidak mengganti v1 diam-diam atau mewarisi approval/hak. Source effective berbeda projection applied; tindakan perlu basis baru ditahan saat belum reconcile. Duplicate/stale/correction/reversal mempertahankan jejak dan current rights. |
| COM-08 | Fitur hanya memutasi objek miliknya; uang/proyek/hasil/izin domain lain butuh sumber/otoritas sendiri. Invoice/credit/cancel/delivery/paid service/renewal bukan cash refund/accepted/ownership/score/publish/NSM. End/over-limit tidak otomatis delete data/cancel proyek/revive grant. Bayar pemeriksaan tidak membeli rating; fee/transfer tidak tersirat dari Agreement. |

Kode konseptual bukan endpoint/HTTP/database schema final. Batas file/field/presisi/kuota/rate/durability/retensi/clock/masa ID harus dipilih sebelum implementasi gate yang bergantung, bukan diasumsikan unlimited. Shared061–066 melengkapi seluruh fitur applicable; alur/validasi khusus tetap ditulis per kartu.

## 3. Inventaris fitur
| ID | Fitur | AC khusus | Fase |
|---|---|---|---|
| FEAT-COMMERCIAL-001 | Pelanggan, katalog dan penawaran berversi | AC-COMMERCIAL-001–006 | P1 pencatatan/kendali dasar; paket/rilis berbayar menurut persetujuan dan kesiapan fase3 |
| FEAT-COMMERCIAL-002 | Entitlement, kapasitas dan metering | AC-COMMERCIAL-007–012 | P1 eligibility guard dasar/manual; metering/pool/reservation/overage lanjutan setelah policy/keandalan cukup |
| FEAT-COMMERCIAL-003 | Tagihan platform dan koreksi | AC-COMMERCIAL-013–018 | P1 reference/manual invoice record; issuance/adjustment menurut policy; bukan payment execution kompleks |
| FEAT-COMMERCIAL-004 | Lifecycle subscription dan perubahan | AC-COMMERCIAL-019–024 | P1 pencatatan/gate manual; otomasi renewal/dunning/billing tidak diasumsikan tersedia |
| FEAT-COMMERCIAL-005 | Bukti dana, allocation, sengketa dan refund | AC-COMMERCIAL-025–030 | P1 record/rekonsiliasi manual; execution pembayaran kompleks hanya lanjutan setelah policy/proses/mitra sah |
| FEAT-COMMERCIAL-006 | Order layanan sourcing | AC-COMMERCIAL-031–036 | Layanan manual terstruktur menurut scope/capacity/approval; bukan pencocokan/hasil terjamin |
| FEAT-COMMERCIAL-007 | Pemeriksaan, integrasi dan layanan kelola | AC-COMMERCIAL-037–042 | P1 pemeriksaan dasar/manual; integrasi/maintenance/pengelolaan hanya bila capacity/proses/otoritas cukup |
| FEAT-COMMERCIAL-008 | Fee bersyarat dan batas dana proyek | AC-COMMERCIAL-043–048 | Eksperimen setelah event/terms/source terukur sah; pembayaran kompleks/financial partner execution lanjutan, bukan MVP |
| FEAT-COMMERCIAL-009 | Ekonomi, retensi dan pengukuran | AC-COMMERCIAL-049–054 | P1 catatan biaya/metrik dasar; analitik/proyeksi lanjut setelah basis, data dan izin cukup |
| FEAT-COMMERCIAL-010 | Audit, operasi, akses dan laporan | AC-COMMERCIAL-055–060 | P1 case/audit/current rights/ekspor/metrik operasi dasar; quality/integrasi lanjut menurut policy |


<a name="alur-feat-commercial-001"></a>

## FEAT-COMMERCIAL-001 — Pelanggan, katalog dan penawaran berversi

Saat menyusun penawaran, sebutkan pelanggan, pembayar dan penerima manfaat. Cocokkan versi harga dan syarat yang disetujui dengan pihak yang berwenang membeli.

**Alur fitur**

```mermaid
flowchart TD
  A["Wakil pelanggan meninjau penawaran"] --> B["Periksa pembayar, penerima dan versi syarat"]
  B --> C{"Mandat pembelian dan persetujuan lengkap?"}
  C -->|Ya| D["Simpan versi penawaran efektif"]
  C -->|Tidak| E["Tahan pembelian dan tunjukkan syarat"]
```

Sumber: BP-14/12/13; konteks BP-04; BR-COMMERCIAL-001, BR-COMMERCIAL-002, BR-COMMERCIAL-009; BUS§3/6/7.
Fase: P1 pencatatan/kendali dasar; paket/rilis berbayar menurut persetujuan dan kesiapan fase3. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mengikat customer, payer, beneficiary, actor berwenang dan versi penawaran, agar order memakai terms yang benar dan parameter kosong tidak menjadi janji gratis/unlimited. |
| Dependensi / prasyarat | Identity/Join actor-party/representasi/mandat/resource grants; katalog/approval policy DEC-036; subscription004 dan invoice003 membaca referensi versi sah. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Pemilik katalog dengan mandat scope mengusulkan/mengesahkan versi menurut policy; wakil pelanggan meninjau quote/order sesuai mandat pembelian. Admin/membership/payer tidak otomatis berwenang membeli atau membaca terms semua pihak. |
| Pemicu / alur normal | 1. Pilih customer party/payer/beneficiary pada konteks yang sah. 2. Buka katalog berizin dan pilih offer version. 3. Isi/tinjau manfaat, scope fungsi, eligibility, unit/periode/currency/basis nilai dan known gaps. 4. Simpan draft quote atau ajukan pengesahan katalog/penawaran dengan required authority/source terms. 5. Jika minimum/approval/rentang berlaku sah, versi menjadi effective untuk pemakaian baru. 6. Order mengunci offer/terms revision yang ditinjau; perubahan katalog menerbitkan revisi baru, bukan mengedit basis order lama. |
| Alternatif | Draft/indikatif boleh ber-gap dan berlabel, bukan final. Customer/payer/beneficiary berbeda dapat dicatat dengan dasar otoritas masing-masing. Offer retired menghentikan pemakaian baru menurut policy, histori/order lama tetap tertaut; grandfathering belum default. |
| Gagal / konflik / retry | Customer/scope/mandat tidak terbukti → ACCESS_DENIED/gap aman. Minimum harga/unit/periode/currency/approval yang wajib belum dipilih → POLICY_REQUIRED pada finalisasi, bukan0/gratis/unlimited. Versi berubah saat pengesahan/order → VERSION_CONFLICT, muat dan tinjau diff; hasil simpan unknown direkonsiliasi. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Pemilih customer context, daftar offer/effective revision, form draft quote/offer dan checklist minimum, detail terms/rentang berlaku/otoritas, diff revisi dan rujukan order. Aksi tambah draft, tinjau, ajukan, sahkan bila mandat, retire, buka sumber. Empty sah berbeda source unavailable; loading bukan harga0. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | customer_party/payer/payee-benefit context, actor/authority refs, offer_id/revision/terms_ref, benefit/function_scope/eligibility, capacity_unit/period/calendar, price_basis/value/currency jika dipilih, valid_from/until dan approval_refs wajib sesuai tahap; quote_id/source_order_refs/base_revision/action_id. Nilai status/aktor/clock sumber sistem; satuan/range/tanggal dan referensi harus cocok. Batas field/format serta policy final bukan angka rekaan. |
| Status / invariant | offer/quote draft→proposed/effective/retired sesuai otoritas; approval/request/effect berbeda. Effective version tidak memberi project grant/Join aktif atau membuat invoice/cash. Order basis lama tidak ditimpa revised catalog. |
| Efek / notifikasi / audit | Audit customer/actor/mandat/offer/version/source/approval/reason; notifikasi rujukan minimum kepada pihak berhak. Delivery failure tidak membatalkan versi sah atau menerbitkan order ulang. Tidak mengirim quote/menagih pihak luar pada sesi dokumentasi ini. |
| Keputusan terbuka | DEC-036/004/006/007: minimum/payer authority/price-unit-period/version/berlaku/approval; belum ada harga/kuota/trial yang disahkan. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur001
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-001 | BR-COMMERCIAL-001 | **Given** admin organisasi memiliki membership tetapi tidak mandat pembelian scope pelanggan. **When** ia mencoba mengajukan order atau mengesahkan pembelian. **Then** aksi bergantung ditolak/ditahan tanpa menganggap admin/payer berwenang universal atau membuka terms privat. |
| AC-COMMERCIAL-002 | BR-COMMERCIAL-001, BR-COMMERCIAL-002, BR-COMMERCIAL-009 | **Given** actor berwenang dan offer/terms minimum serta approval fixture sah tersedia. **When** penawaran difinalkan untuk customer/payer/beneficiary yang tepat. **Then** effective version/source/otoritas/unit/periode/currency-basis nilai tercatat, tanpa memberikan akses proyek atau aktivasi kolaborasi. |
| AC-COMMERCIAL-003 | BR-COMMERCIAL-002 | **Given** penawaran final membutuhkan unit/periode/nilai tetapi data/policy itu belum ada. **When** finalisasi diminta. **Then** draft/gap tetap jujur dan gate ditahan, bukan harga0/gratis/unlimited atau angka produksi yang direka. |
| AC-COMMERCIAL-004 | BR-COMMERCIAL-009 | **Given** order lama mengunci o1 dan katalog kemudian memiliki o2. **When** order o1 ditinjau atau o2 diterbitkan. **Then** o1/source terms historis tetap, o2 perlu versi/approval sendiri; harga/basis lama tidak ditimpa atau consent diwariskan. |
| AC-COMMERCIAL-005 | BR-COMMERCIAL-001, BR-COMMERCIAL-009 | **Given** customer/payer berbeda scope atau mandat actor dicabut sebelum commit. **When** quote/order/pengesahan hendak disimpan. **Then** current authority/source context dicek dan tindakan ditolak/reconciled, tanpa memindahkan hak dari party lain. |
| AC-COMMERCIAL-006 | BR-COMMERCIAL-002, BR-COMMERCIAL-009 | **Given** offer source berubah setelah editor membaca base_revision. **When** permintaan pengesahan memakai basis lama. **Then** konflik versi ditampilkan dengan diff berizin untuk ditinjau, bukan last-write-wins atau quote indikatif dianggap final. |


<a name="alur-feat-commercial-002"></a>

## FEAT-COMMERCIAL-002 — Entitlement, kapasitas dan metering

Hak layanan menjelaskan fasilitas yang termasuk dalam paket. Saat pemakaian dicatat, periksa satuan dan periode agar kejadian yang sama tidak mengurangi kuota dua kali.

**Alur fitur**

```mermaid
flowchart TD
  A["Layanan menerima kejadian pemakaian"] --> B["Cocokkan hak paket, periode dan ID kejadian"]
  B --> C{"Kejadian sah dan belum dihitung?"}
  C -->|Ya| D["Catat pemakaian pada kuota yang tepat"]
  C -->|Tidak| E["Telusuri duplikasi atau hak yang kurang"]
```

Sumber: BP-14/07/08/12/20; BR-COMMERCIAL-003, BR-COMMERCIAL-004, BR-COMMERCIAL-008, BR-COMMERCIAL-012, BR-COMMERCIAL-013, BR-COMMERCIAL-014; BUS§3/6/7.
Fase: P1 eligibility guard dasar/manual; metering/pool/reservation/overage lanjutan setelah policy/keandalan cukup. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mengevaluasi fungsi/kapasitas yang eligible tanpa memberi hak data, dengan unit/source ledger yang jelas dan penanganan concurrent/unknown yang aman. |
| Dependensi / prasyarat | Subscription004 source effective/projection applied; Identity/Join actual roles/mandat/grants; offer001/definition policy; meter ledger/event source dan readiness/quality planned. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Pemirsa/owner entitlement menurut scope organisasi/proyek; perubahan definisi oleh owner berwenang. Setiap tindakan tetap memerlukan mandat/partisipasi/resource-purpose rights. Peserta undangan/D independen bukan semua anggota/customer atau seat berbayar otomatis. |
| Pemicu / alur normal | 1. Buka entitlement scope dan definisi fungsi/unit/periode/pool. 2. Sistem membaca source subscription/effect/applied serta meter revision/cutoff/coverage. 3. Pada tindakan applicable, cek eligibility, policy admission dan resource rights terkini. 4. Validasi objek/kejadian/exclusions/reset menurut definition version, lalu catat intent/reservation/usage pada sumber yang sah. 5. Tampilkan eligible/held/over-limit/usage-unknown beserta reason terpisah dari denied. 6. Retry/concurrent diputus terhadap source revision/action ID dan reconcile; jika basis belum pasti, tahan aksi yang bergantung dan rujuk perubahan paket. |
| Alternatif | Meter billing berbeda kapasitas kemampuan mitra. Member/invite/seat/storage/project bukan unit setara; unit/counting policy belum dipilih tidak boleh ditebak. Existing resource/read/export/disposisi over-limit mengikuti policy dan current rights, bukan auto-delete/auto-charge. Entitlement baru tidak revive grant terminal. |
| Gagal / konflik / retry | Source meter unavailable/hasil reserve unknown → usage unknown/held untuk aksi bergantung, bukan0/unlimited atau klaim reserved. Dua permintaan bersaing memerlukan penilaian source ledger/revisi terkini, bukan angka UI lama. ID sama payload beda konflik; duplicate tidak menggandakan konsumsi. Revocation tetap menolak tindakan walau label eligible masih cache. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Panel entitlement/function_scope/term, definisi meter dan source coverage, usage/reservation timeline berizin, reason held/over-limit/denied berbeda, aksi reconcile/minta perubahan paket. Empty definisi bukan unlimited; loading belum tahu konsumsi. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | entitlement_id/source_subscription+offer revisions/scope/function/phase, definition_id/revision/unit/pool/window/calendar/reset/exclusions/source_event mapping, capacity_basis, usage/reservation logical IDs/base_revision/status/cutoff/coverage; actor/context/rights refs. Nilai quota/rate/durability/expiry reservation hanya policy sah, bukan default. Satuan/period/scope dan object identity wajib cocok saat admission. |
| Status / invariant | source effective→projection pending/applied terpisah; evaluation eligible/held/ended/over-limit/usage-unknown bukan permission. Reservation pending/confirmed/unknown/reconciled sesuai source, tanpa jaminan global realtime. End layanan tak menghapus data/hasil/kontrak. |
| Efek / notifikasi / audit | Audit definition/source/actor/rights/action/usage/reconciliation reason; notifikasi minimum owner berhak. Tidak menagih overage, menerima hasil, mengubah kompensasi atau memberi izin publikasi dari meter/paid. Delivery retry tidak menghitung usage ulang. |
| Keputusan terbuka | DEC-036/004/007/008/029: unit/pool/exclusions/ledger/admission/concurrency/disposisi over-limit/restore; tidak memilih quota atau window produksi. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur002
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-007 | BR-COMMERCIAL-003, BR-COMMERCIAL-004 | **Given** A membayar platform dan B/D hanya peserta undangan proyek berscope. **When** mereka meminta terms privat atau fungsi organisasi sendiri. **Then** entitlement/membership/mandat/grant diperiksa terpisah; paid atau undangan tidak memberi akses global, seat billable atau membership otomatis. |
| AC-COMMERCIAL-008 | BR-COMMERCIAL-012 | **Given** definisi unit/scope/periode/pool/exclusions/source disahkan pada fixture. **When** pemakaian dievaluasi. **Then** hitungan mengikuti definition version applicable; member/invite tidak diasumsikan seat dan meter bukan kapasitas kemampuan vendor. |
| AC-COMMERCIAL-009 | BR-COMMERCIAL-013 | **Given** source ledger unavailable atau hasil reservation belum terkonfirmasi. **When** admission/retry diminta. **Then** usage unknown/held sesuai ketergantungan ditampilkan, bukan0/unlimited/confirmed reserve; sumber diperiksa sebelum mengulang efek. |
| AC-COMMERCIAL-010 | BR-COMMERCIAL-013 | **Given** dua admission memakai revision sama pada kapasitas terbatas dan satu event diduplikasi. **When** proses source/reconcile berjalan. **Then** current ledger/policy menentukan hasil tanpa overbooking yang tidak sah atau konsumsi ganda dari duplicate; hasil unknown tidak dipaksa sukses. |
| AC-COMMERCIAL-011 | BR-COMMERCIAL-014, BR-COMMERCIAL-008 | **Given** usage over-limit/entitlement ended tetapi resource/kontrak aktif masih ada. **When** tindakan baru/read/export dievaluasi. **Then** reason dan disposisi mengikuti policy serta current rights, tanpa auto-delete proyek, overage charge, acceptance atau restore grant. |
| AC-COMMERCIAL-012 | BR-COMMERCIAL-003, BR-COMMERCIAL-014 | **Given** entitlement terlihat eligible di cache tetapi grant resource dicabut sebelum aksi. **When** user menjalankan fungsi berbayar. **Then** cek hak efektif menolak tindakan dan tidak memakai paid/eligible sebagai bypass; over-limit/unknown tetap alasan terpisah dari access-denied. |


<a name="alur-feat-commercial-003"></a>

## FEAT-COMMERCIAL-003 — Tagihan platform dan koreksi

Tagihan layanan platform merujuk penawaran dan periode yang berlaku. Jika ada koreksi, tautkan penyesuaian ke tagihan asal sehingga pelanggan dapat mengikuti perubahan saldo.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menyiapkan tagihan layanan"] --> B["Cocokkan periode dan dasar penawaran"]
  B --> C{"Tagihan memerlukan koreksi?"}
  C -->|Ya| D["Tautkan penyesuaian ke tagihan asal"]
  C -->|Tidak| E["Terbitkan tagihan sesuai otoritas"]
```

Sumber: BP-09/10/12/13/14/16/20; BR-COMMERCIAL-005, BR-COMMERCIAL-006, BR-COMMERCIAL-007, BR-COMMERCIAL-008, BR-COMMERCIAL-019, BR-COMMERCIAL-020; BUS§3/6/7.
Fase: P1 reference/manual invoice record; issuance/adjustment menurut policy; bukan payment execution kompleks. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menghubungkan invoice/adjustment ke order/layanan versi sah dan menjaga issued, delivery, cash, dana proyek serta hasil domain lain tetap terpisah. |
| Dependensi / prasyarat | Offer001/subscription004/service006–008; authority/current rights Identity; source payment/allocation005 terpisah; Agreement pemilik terms kompensasi proyek, Trust pemilik outcome. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Actor finance/komersial dengan mandat issue/adjust scope pelanggan/layanan; pelanggan/payer hanya data yang berhak, bukan seluruh terms mitra. Read grant/admin tidak otomatis authority invoice/credit/refund. |
| Pemicu / alur normal | 1. Pilih source order/service/trigger versi yang sah. 2. Isi/tinjau payer/payee, item/scope/periode/quantity/unit/price basis/currency, adjustment dan due jika terms menetapkan. 3. Validasi minimum, aritmetika/precision/pembulatan menurut policy dan current authority. 4. Simpan draft atau issue revision berjejak bila gate lengkap. 5. Delivery pending/sent/failed dicatat terpisah. 6. Bila salah, ajukan koreksi/void/credit bertaut asal/item/reason/basis dan otoritas; jangan overwrite issued. Allocation/refund source terbaru dicek sebelum efek penyesuaian. |
| Alternatif | Draft/indikatif punya known gaps, bukan invoice final gratis. Credit/void record tidak memindahkan uang; refund lewat005 dan source terkonfirmasi. Invoice platform tidak memasukkan kompensasi/vendor fee dari Agreement tersirat. P1 tidak memerlukan gateway/escrow/split yang belum tersedia. |
| Gagal / konflik / retry | Required source/value/unit/currency/period/authority kurang → gate held, bukan pajak/kurs/nomor legal rekaan. Currency tak sebanding tidak digabung. Concurrent correction/payment allocation memakai current source/base revision; unknown save reconcile source/action ID. Recipient revoke saat delivery menahan isi privat. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Daftar invoice berizin, form source/items/basis, checklist issue, detail issued revision/delivery/payment reference terpisah, diff adjustment/void/credit/reason/source. Empty invoice bukan tidak ada kewajiban; loading cash bukan paid. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | invoice_id/revision/order-or-service_ref/version/tenant/customer/payer/payee, item_ids/scope/period/quantity/unit/price_basis/value/currency/adjustment refs/due_basis bila ada, policy precision/rounding/approval, delivery status; correction_id/original/item/reason/old-new/basis/authority/base_revision/action_id. Nilai tax/exchange/recognition tidak diisi tanpa source/policy, field status/waktu otoritatif sistem. |
| Status / invariant | draft→issued; delivery pending/sent/failed dan payment reported/reconciled bukan transisi yang sama. Issued→linked corrected/void/credit record sesuai policy, bukan rewrite histori. Credit issued bukan refund/transfer atau kontrak proyek batal. |
| Efek / notifikasi / audit | Audit item/source/order version/basis/currency/authority/old-new/reason; notifikasi ringkasan berizin sesuai kanal yang dipilih. Retry delivery tidak issue ulang. Tidak auto-accept/pay vendor/score/verified/hapus hak dari invoice atau penyesuaian. |
| Keputusan terbuka | DEC-037/004/010/022/029 dan036: minimum issue/correction/void/credit/currency/precision/source payment; tidak menentukan pajak, legal form atau harga. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur003
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-013 | BR-COMMERCIAL-006, BR-COMMERCIAL-019 | **Given** source order/service versi sah, payer-payee/item/unit/period/currency/value basis dan authority lengkap pada fixture. **When** invoice di-issue. **Then** issued revision/source/basis/item/otoritas tercatat dan delivery/payment tetap terpisah. |
| AC-COMMERCIAL-014 | BR-COMMERCIAL-006, BR-COMMERCIAL-019 | **Given** unit/value/currency/source minimum atau precision/rounding policy wajib belum tersedia. **When** finalisasi/issue diminta. **Then** draft gap/gate held ditampilkan, tanpa nilai0, pajak/kurs/nomor legal/basis pengakuan rekaan atau menjumlah currency berbeda. |
| AC-COMMERCIAL-015 | BR-COMMERCIAL-005, BR-COMMERCIAL-006 | **Given** invoice platform issued/sent dan hasil proyek baru accepted sebagian tanpa source settlement. **When** status tagihan/dana/hasil dibaca. **Then** invoice/delivery/reported cash/accepted unit/kompensasi vendor/NSM tetap terpisah, tidak auto-lunas atau membayar vendor. |
| AC-COMMERCIAL-016 | BR-COMMERCIAL-020, BR-COMMERCIAL-008 | **Given** invoice issued o1 salah dan authority correction/basis item/reason sah tersedia. **When** credit/adjustment dibuat. **Then** record lama-baru tertaut dengan reason/authority, issued lama tidak ditimpa; credit bukan cash refund, kontrak batal atau hasil accepted. |
| AC-COMMERCIAL-017 | BR-COMMERCIAL-007, BR-COMMERCIAL-005 | **Given** layanan pemeriksaan dibayar atau terms proyek memuat revenue share tetapi tidak ada integrasi pembayaran sah. **When** pemirsa mencoba mewariskan rating/verified atau eksekusi escrow/split dari tagihan. **Then** gate domain/fase menahan efek tersebut; payer tidak membeli outcome Trust dan invoice platform bukan transfer kompensasi proyek. |
| AC-COMMERCIAL-018 | BR-COMMERCIAL-020, BR-COMMERCIAL-006 | **Given** payment allocation/source invoice berubah ketika editor menyiapkan koreksi dari revision lama. **When** koreksi disimpan atau callback lama datang. **Then** source/base version diperiksa dan konflik/unknown direkonsiliasi, tanpa overwrite issued/allocation atau penyesuaian ganda. |


<a name="alur-feat-commercial-004"></a>

## FEAT-COMMERCIAL-004 — Lifecycle subscription dan perubahan

Untuk perubahan langganan, catat waktu berlaku dan hak layanan sebelum serta sesudahnya. Periksa aturan yang disepakati untuk pekerjaan yang sedang berjalan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelanggan meminta perubahan langganan"] --> B["Periksa versi paket dan waktu transisi"]
  B --> C{"Perubahan telah sah dan waktunya tiba?"}
  C -->|Ya| D["Berlakukan hak layanan versi baru"]
  C -->|Tidak| E["Catat permintaan atau waktu efektif mendatang"]
```

Sumber: BP-08/09/12/14/15/17/18; BR-COMMERCIAL-010, BR-COMMERCIAL-011, BR-COMMERCIAL-015, BR-COMMERCIAL-016, BR-COMMERCIAL-017, BR-COMMERCIAL-018; BUS§3/6/7.
Fase: P1 pencatatan/gate manual; otomasi renewal/dunning/billing tidak diasumsikan tersedia. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menelusuri request, approval, efektivitas, applied entitlement dan perubahan term dengan gate/dampak yang disepakati, tanpa auto-renew/charge/delete atau pembatalan proyek otomatis. |
| Dependensi / prasyarat | Customer/offer001, entitlement/meter002, invoice003 dan payment source005, Identity current authority; Agreement/Join/domain owners untuk dampak proyek dan sumber standing. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Wakil pelanggan/owner komersial dengan mandat scope dapat request/change/cancel; approval sesuai required parties/policy, finance/source owner merekonsiliasi due/payment. Operator bantuan bukan pemilik semua keputusan atau resource pelanggan. |
| Pemicu / alur normal | 1. Pilih customer/payer/beneficiary dan offer/terms revision, scope/period/zone serta gate aktivasi sesuai policy. 2. Ajukan subscription dan required approvals. 3. Catat source approval/effect, lalu pantau entitlement applied terpisah. 4. Untuk change, tampilkan diff versi/kuota/period/basis cost dan dampak usage/resource aktif. 5. Renewal/trial/overdue ditinjau hanya bila notice/consent/source/clock/policy yang diperlukan tersedia. 6. Cancel/end mematok term/reason/effective source/disposisi renewal/resource/case/utang/export, restore memerlukan basis/hak terkini baru. |
| Alternatif | Payment gate hanya jika terms memang mensyaratkan, bukan paid selalu active atau semua wajib paid. Pending change mempertahankan basis efektif lama sampai sumber sah; prorata/grandfathering/credit hanya policy eksplisit. Nonrenewal tidak sama cancel kontrak proyek. Undangan/peserta tidak otomatis pelanggan/subscriber sendiri. |
| Gagal / konflik / retry | Source terms/approval/clock/paid status/gate wajib kurang → held dengan gap. Effective source belum applied → pending reconciliation untuk fungsi perlu basis baru. Overdue dengan source partial/disputed/unknown perlu reconcile sebelum restriction; tidak memilih grace/window. Cancel/restore race dengan grant revoke/late callback memakai current revision/authority, tidak revive izin terminal. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Daftar subscription dan term, panel gate approved/effective/applied, diff upgrade/downgrade, renewal/trial/notice details, due/dispute/unknown status source, checklist cancel/end/disposition dan restore request. Empty/loading/source-unavailable dibedakan; request bukan success effect. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | subscription/order/term IDs, customer/payer/beneficiary/actor/authority, offer/terms/base/source revisions, function_scope/unit/capacity/period/calendar/timezone/gate policy/approval_refs/effective_from-until bila sah, projection_applied_revision/status, change_diff/reason/affected resource refs, renewal-consent/notice refs, due/payment source refs, cancel/end dispositions/owner/retention/export basis. Nilai prorata/trial/grace/time-boundary tidak diisi default. |
| Status / invariant | requested→approved→effective sesuai source/policy; entitlement pending/applied terpisah. Change/renewal/cancel requested berbeda effective; held/ended/rejoin tidak mengubah Join/Agreement/Acceptance/paid atau menghapus kewajiban. Rejoin/restore bukan revive grants. |
| Efek / notifikasi / audit | Audit term/gate/current source/diff/approval/authority/disposition, notifikasi minimum pihak berhak. Tidak menagih/renew otomatis dari diam, tidak auto-refund/accept/pay/cancel proyek/hapus bukti. Failed delivery tidak memperpanjang consent atau mengulang lifecycle mutation. |
| Keputusan terbuka | DEC-036/037/004/006/007/022/029: approval/effect/time/renewal/trial/change/overdue/cancel/end/restore dan source payment/retensi; no default policy produksi. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur004
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-019 | BR-COMMERCIAL-010 | **Given** actor berwenang dan customer/payer/beneficiary/offer-terms version/scope/period/approval policy lengkap. **When** subscription diajukan dan approval source sah tercatat. **Then** requested/approved tersimpan menurut gate yang benar, bukan consent karena diam, Join/proyek active atau entitlement applied otomatis. |
| AC-COMMERCIAL-020 | BR-COMMERCIAL-011 | **Given** terms/gate/clock/periode sah menunjukkan source effective tetapi entitlement projection belum applied. **When** aktivasi/fungsi perlu basis baru diminta. **Then** effective dan applied/cutoff/gap dibedakan, fungsi bergantung ditahan sampai reconcile; invoice sent/paid saja bukan aktivasi universal. |
| AC-COMMERCIAL-021 | BR-COMMERCIAL-015 | **Given** upgrade/downgrade mengubah kuota dan ada resource aktif. **When** usul perubahan ditinjau. **Then** diff/basis version/approval/efektif/disposisi usage ditampilkan; pending tidak overwrite basis lama dan prorata/credit/grandfathering tidak dihitung default. |
| AC-COMMERCIAL-022 | BR-COMMERCIAL-016 | **Given** term mendekati akhir tanpa consent/notice/trial/metode billing/renewal policy wajib yang dipilih. **When** auto-renew/auto-charge/perpanjangan diminta. **Then** gate policy menahan aksi, tanpa trial gratis/grace rekaan atau diam sebagai persetujuan; renewal tidak menambah NSM. |
| AC-COMMERCIAL-023 | BR-COMMERCIAL-017 | **Given** invoice tampak overdue tetapi source dana partial/disputed/unknown atau callback usang. **When** pengingat/restriction/restore dievaluasi. **Then** current due/source/clock/authority/policy direkonsiliasi dahulu, unknown tidak dipaksa unpaid pasti dan tidak auto-delete atau memilih angka grace. |
| AC-COMMERCIAL-024 | BR-COMMERCIAL-018 | **Given** customer meminta cancel/end dan masih ada resource/kewajiban proyek/utang layanan. **When** disposisi atau restore ditinjau. **Then** requested/effective/end/renewal/refund/hak histori terpisah, scope/owner/source/hak terkini diperiksa; tidak cancel proyek/accept hasil/delete bukti atau revive grants otomatis. |


<a name="alur-feat-commercial-005"></a>

## FEAT-COMMERCIAL-005 — Bukti dana, allocation, sengketa dan refund

Cocokkan bukti dana dengan pelanggan, mata uang dan tagihan. Bila pembayaran baru sebagian, tampilkan sisa saldo dan simpan rujukan yang mencegah alokasi ganda.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menerima referensi dana"] --> B["Cocokkan pelanggan, mata uang dan alokasi"]
  B --> C{"Bukti sah serta alokasi belum tercatat?"}
  C -->|Ya| D["Catat alokasi dan hitung saldo tersisa"]
  C -->|Tidak| E["Tandai duplikat atau minta rekonsiliasi"]
```

Sumber: BP-12/14/20; BR-COMMERCIAL-021, BR-COMMERCIAL-022, BR-COMMERCIAL-023, BR-COMMERCIAL-024; BUS§3/6/7.
Fase: P1 record/rekonsiliasi manual; execution pembayaran kompleks hanya lanjutan setelah policy/proses/mitra sah. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menjaga sumber dana dan allocation dapat ditelusuri, termasuk partial/unmatched/disputed/refund unknown, tanpa menganggap screenshot, kredit atau approval sebagai transfer terkonfirmasi. |
| Dependensi / prasyarat | Invoice003/source issued-adjustment revision, subscription004 jika payment menjadi gate, current authority/finance rights; sumber bukti/metode/manual reconciliation sah, gateway/bank API tidak diasumsikan tersedia. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Reporter mengajukan bukti miliknya sesuai rights; rekonsiliator/approver finance bertindak hanya scope/mandat/currency/payer-payee yang sah. Case dispute/refund perlu standing/authority/beneficiary dan source basis, tidak mengambil uang/terms tenant lain. |
| Pemicu / alur normal | 1. Buka invoice/payment source berizin dan catat reported evidence/source/payment reference beserta payer/payee/amount/currency/time/coverage. 2. Rekonsiliator meninjau sumber yang dapat dijelaskan dan kecocokan item/period/basis. 3. Catat allocation/version/outcome confirmed/partial/unmatched/duplicate/reversed/disputed/unknown sesuai bukti. 4. Case dispute menautkan standing/reason/source/owner/respons/disposisi. 5. Refund request memerlukan policy basis/value/currency/beneficiary/approval serta allocation yang relevan. 6. Approved/credit/refund execution reported/confirmed/failed/unknown dipisah dan direkonsiliasi sebelum repeat. |
| Alternatif | Manual source-based reconciliation P1 boleh tanpa integrasi yang diklaim aktif. Bukti incomplete/unverifiable tetap reported/unknown; credit issued bukan cash. Overpayment/reversal/unmatched punya owner/disposisi, bukan saldo otomatis tenant lain. Pembayaran proyek tetap sumber Agreement, bukan allocation platform ini. |
| Gagal / konflik / retry | Wrong tenant/currency/payer/beneficiary/standing/approval/source basis → deny/gap, tanpa angka privat bocor. Partial dan source unavailable tidak dipaksa paid. Duplicate/race correction-allocation-refund/timeout memerlukan current revision/action ID/source reconciliation; tidak double allocate/refund atau melebihi basis sah. Chargeback/refund rights/legal finality tidak dibuat. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Payment evidence intake, reconciliation/allocations panel per invoice-item, status source confidence/coverage, case dispute/response timeline, form refund basis/beneficiary/approval dan execution-status reference. Tombol operasional hanya sesuai scope/fase; empty evidence bukan unpaid pasti; loading settlement bukan confirmed. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | payment/evidence/source_ref/source_revision/payer/payee/amount/currency/source_time/method_if_known/confidence/coverage, invoice-item allocation IDs/version/value, unmatched/overpayment/reversal refs; dispute case/standing/scope/reason/owner/response/decision refs; refund_id/basis/value/currency/beneficiary/approval/execution_ref/outcome/attempt/base_revision/action_id. Wajib menurut transisi, numeric arithmetic/precision dan per-currency basis dari policy; credentials tidak menjadi evidence/log publik. |
| Status / invariant | reported→reconciled confirmed/partial/unmatched/unknown/reversed/disputed sesuai source; invoice paid hanya derivasi sumber/rule sah. Refund requested/approved/credit-recorded/execution-reported/confirmed/failed/unknown terpisah. Unknown bukan failed pasti dan approval bukan uang pindah. |
| Efek / notifikasi / audit | Audit authority/standing/source/allocation/version/beneficiary/value/basis/outcome/reason dengan payload minimum. Notifikasi current recipient rights; retry delivery tidak mengulang finance decision. Tidak mengeksekusi charge/refund/escrow/split/transfer dalam dokumentasi atau memberi hak akses proyek dari cash. |
| Keputusan terbuka | DEC-037/004/007/008/009/010/022/029/032: source/metode confidence/allocation/reversal/dispute/refund/retensi/authority/precision; semua OPEN. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur005
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-025 | BR-COMMERCIAL-021, BR-COMMERCIAL-022 | **Given** source payment sah dan actor finance berwenang, invoice-item/currency/payer-payee/basis cocok. **When** rekonsiliasi dan allocation dicatat. **Then** confirmed source/allocation revision/amount/coverage/otoritas tersimpan pada scope benar; bukan payment proyek atau label accepted baru. |
| AC-COMMERCIAL-026 | BR-COMMERCIAL-021 | **Given** hanya screenshot/upload atau queue ACK tersedia dan source tidak dapat diverifikasi. **When** status dana ditinjau. **Then** reported/unknown/source gap tetap terlihat, bukan confirmed/lunas; tidak menganggap bank/gateway API terpasang. |
| AC-COMMERCIAL-027 | BR-COMMERCIAL-022 | **Given** payment reference duplikat/partial/unmatched/reversed atau currency/tenant berbeda ditemukan. **When** allocation/retry berjalan. **Then** kategori/source/current revision dipisah, duplicate tidak menambah saldo, partial tidak dipaksa paid dan tidak dialihkan/conversion lintas tenant-currency tanpa basis. |
| AC-COMMERCIAL-028 | BR-COMMERCIAL-023 | **Given** pihak dengan standing mengajukan sengketa scope tagihan dengan reason/source. **When** case ditinjau owner finance yang sah. **Then** dispute/response/source/disposition tertaut, bukan otomatis fraud/unpaid/kontrak batal/chargeback rights atau arbitrase. |
| AC-COMMERCIAL-029 | BR-COMMERCIAL-024 | **Given** refund mempunyai policy basis/value/currency/beneficiary/approval sah tetapi source execution belum confirmed. **When** request/approval/credit/status refund dibaca. **Then** requested/approved/credit-recorded/execution-reported/unknown tetap terpisah, tidak mengklaim cash kembali dari cancel/credit saja. |
| AC-COMMERCIAL-030 | BR-COMMERCIAL-022, BR-COMMERCIAL-024 | **Given** refund/allocation sebelumnya berstatus unknown atau basis invoice berubah saat retry dengan risiko over-refund. **When** aksi lanjutan diminta. **Then** source/current authority/revision/action ID direkonsiliasi sebelum repeat dan batas basis sah dicek; tidak double refund, beneficiary salah atau overwrite koreksi baru. |


<a name="alur-feat-commercial-006"></a>

## FEAT-COMMERCIAL-006 — Order layanan sourcing

Untuk pesanan bantuan mencari mitra, catat keluaran layanan yang dijanjikan. Penyelesaian pesanan dinilai dari keluaran tersebut, sementara pemilihan mitra diputuskan oleh pemilik kebutuhan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelanggan memesan bantuan pencarian"] --> B["Sepakati keluaran dan lingkup layanan"]
  B --> C{"Bukti keluaran layanan tersedia?"}
  C -->|Ya| D["Catat serah terima untuk penilaian"]
  C -->|Tidak| E["Teruskan pekerjaan atau klarifikasi kekurangan"]
```

Sumber: BP-06/14/15; BR-COMMERCIAL-025; BUS§3/6/7.
Fase: Layanan manual terstruktur menurut scope/capacity/approval; bukan pencocokan/hasil terjamin. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menetapkan output dan batas layanan pencarian beserta biaya/effort/gap, tanpa menjadikan shortlist sebagai seleksi/Join/reservasi atau mengarang supply pelanggan. |
| Dependensi / prasyarat | Customer/offer001 dan terms service, kebutuhan/kriteria sumber Opportunity sesuai scope, source candidate/rights yang benar-benar ada, invoice003/payment005, operasi owner/capacity dan delivery confirmation policy. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Pemesan dengan mandat membeli layanan, operator sesuai assignment/scope bahan, pemeriksa delivery service sesuai terms. Authority memilih kandidat/Join/hasil tetap domain lain; project grant bukan izin publikasi kandidat/klien. |
| Pemicu / alur normal | 1. Pilih jenis sourcing/customer/scope dan source kebutuhan/kriteria. 2. Tetapkan output layanan, owner/capacity, batas/kewajiban input, basis biaya-payer-trigger, change/cancel dan metode konfirmasi delivery. 3. Tinjau kelengkapan/otoritas lalu simpan service order agreed atau draft gap. 4. Operator mencatat pencarian/shortlist/referensi/effort yang benar ada dalam scope hak. 5. Delivery atau gap dinyatakan terhadap terms/version, oleh pemeriksa berwenang. 6. Invoice/biaya/reference follow source; selected/Join/reservasi tidak dihasilkan oleh service delivery. |
| Alternatif | Jika belum ada kandidat atau input customer berubah, catat gap/reason/effort dan usul perubahan/cancel menurut terms. Layanan dapat berscope rekomendasi/manual, bukan guarantee proyek atau requirement customer yang direka. Known limitation tetap terlihat; tidak mengklaim wawancara/supplier nyata jika tidak ada sumber. |
| Gagal / konflik / retry | Kriteria/output/owner/capacity/metode delivery/basis biaya minimum belum tersedia → draft/gate held, tanpa janji final. Data candidate/resource private tidak disalin ke output/audience yang tak berhak. Delivery dispute/retry dari revisi lama → current terms/reason/case reconcile, bukan tagih/kirim ulang/selected otomatis. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Form service order sourcing dengan checklist scope/output/input-owner/limits/cost basis/terms, worklog/candidate refs berizin, delivery/gap review, change/cancel/dispute refs dan report effort. Empty kandidat bukan proyek gagal atau hasil fiktif; loading search bukan no supply. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | service_order/version/customer/payer/actor/authority, requirement_ref/criteria_revision/segment/scope, promised_output/limitations/owner/capacity/input_obligations, cost_basis/unit/currency/value_if_agreed/trigger/cancel_terms, delivery_method/assessor/source_output refs/status/reason, effort duration actual-estimate-unknown/gap/disposition and base/action IDs. Biaya/terms kosong bukan0 atau gratis; source candidate bukan label bebas. |
| Status / invariant | draft/proposed→agreed→in-progress→delivered/gap/accepted-service sesuai terms; change/cancel/request-dispute terpisah. Delivered/accepted-service bukan selected/Join active/input reserved/accepted proyek/NSM. |
| Efek / notifikasi / audit | Audit service scope/version/input/owner/output/gap/cost-source/assessor; notifikasi ringkasan minimum berizin. Billing trigger hanya terms sah, bukan semua shortlist. Tidak menghubungi kandidat atau menjalankan pencarian luar dalam sesi dokumentasi ini. |
| Keputusan terbuka | DEC-038/004/006/007/010/022/029: scope/output/capacity/payer/trigger/cancel/confirmation/effort; tanpa harga/jaminan pelanggan rekaan. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur006
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-031 | BR-COMMERCIAL-025 | **Given** customer/actor/terms scope-kriteria-output-owner-capacity-input obligations dan basis biaya-trigger/delivery sah pada fixture. **When** order sourcing disepakati. **Then** service version/source/limitations/authority tercatat, tidak menjamin kandidat dipilih/proyek berhasil. |
| AC-COMMERCIAL-032 | BR-COMMERCIAL-025 | **Given** required output/kriteria/owner/basis biaya atau metode confirmation layanan belum dipilih. **When** finalisasi order/penagihan diminta. **Then** draft/gap/gate held ditampilkan tanpa output final/harga0/biaya universal yang diasumsikan. |
| AC-COMMERCIAL-033 | BR-COMMERCIAL-025 | **Given** operator mencatat shortlist/delivery layanan sesuai source yang benar. **When** status service dan kolaborasi dibaca. **Then** delivery/output/gap terpisah dari selected/Join active/reservasi kapasitas/quality acceptance/NSM. |
| AC-COMMERCIAL-034 | BR-COMMERCIAL-025 | **Given** input kurang atau kandidat sesuai belum ditemukan dalam scope layanan. **When** operator melaporkan hasil/effort. **Then** source/reason/gap/durasi berlabel dicatat dengan jalur change/cancel menurut terms, bukan kandidat/wawancara atau janji supply fiktif. |
| AC-COMMERCIAL-035 | BR-COMMERCIAL-025 | **Given** candidate/client evidence private hanya berizin untuk tujuan internal tertentu. **When** output sourcing dibagikan ke pemirsa lain. **Then** current purpose/audience/resource rights ditinjau dan output dibatasi/ditahan, bukan link/paid/order membuka data privat. |
| AC-COMMERCIAL-036 | BR-COMMERCIAL-025 | **Given** customer mengubah kriteria setelah agreed scope atau delivery diperselisihkan. **When** revisi/cancel/retry dievaluasi. **Then** terms lama-baru/reason/approval/disposition tertaut, service trigger tidak digandakan atau hasil domain lain diubah otomatis. |


<a name="alur-feat-commercial-007"></a>

## FEAT-COMMERCIAL-007 — Pemeriksaan, integrasi dan layanan kelola

Pada pesanan pemeriksaan atau integrasi, sebutkan kegiatan, keluaran dan bukti serah terima. Catat keputusan pemeriksaan secara terpisah dari status tagihan jasa.

**Alur fitur**

```mermaid
flowchart TD
  A["Pelanggan memesan pemeriksaan atau integrasi"] --> B["Tetapkan pemilik dan syarat keluaran"]
  B --> C{"Keluaran berizin memenuhi ketentuan order?"}
  C -->|Ya| D["Catat hasil layanan beserta bukti"]
  C -->|Tidak| E["Catat kekurangan dan penanggung jawab"]
```

Sumber: BP-10/12/14/17/19; BR-COMMERCIAL-026, BR-COMMERCIAL-027; BUS§3/6/7.
Fase: P1 pemeriksaan dasar/manual; integrasi/maintenance/pengelolaan hanya bila capacity/proses/otoritas cukup. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mengikat layanan tambahan ke scope/owner/capacity dan output yang nyata, sambil menjaga outcome Trust, keputusan proyek dan hak data tetap pada sumber yang berwenang. |
| Dependensi / prasyarat | Customer/offer001, service terms/operations capacity, Trust evidence/case/outcome dan current rights, Agreement/Join mandate untuk kegiatan proyek; invoice003/payment005; vendor/connector/source hanya bila benar tersedia dan dipilih. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Pemesan/owner service dengan mandat scope; reviewer Trust tetap ditugaskan menurut metode/konflik, operator integrasi/project-management hanya role/action/data scope yang disahkan. Payer tidak mendapat global project authority atau positive outcome. |
| Pemicu / alur normal | 1. Pilih jenis service verification/integration-maintenance/project management dan customer. 2. Patok subject/evidence version/metode untuk verification, atau scope/deliverable/owner/capacity/input/maintenance-change-exit untuk layanan lain. 3. Rekam batas tanggung jawab/approval/data rights serta basis biaya/payer/trigger/cancel. 4. Validasi minimum/source/phase/otoritas sebelum agreed/menjanjikan kemampuan. 5. Catat worklog/output/limitations/delivery-service menurut terms dan source domain. 6. Perubahan/maintenance/exit menautkan disposal akses/obligation/reason, bukan operator mengambil alih keputusan customer. |
| Alternatif | Pemeriksaan menghasilkan outcome terbatas/insufficient evidence sesuai Trust dan terms layanan; accepted-service administratif bukan verified/positive review. Integrasi bisa perlu discovery/manual checklist, tidak berarti API/vendor ready. Project-management menyediakan bantuan yang kapasitasnya jelas, bukan menandatangani/menerima semua hasil otomatis. |
| Gagal / konflik / retry | Owner/capacity/data/approval/maintenance/exit/minimum scope belum ada → tahan penawaran/aksi bergantung dan tampil gap. Credentials tidak disalin ke worklog/report, private source tetap ACL. Perubahan evidence/source atau service terms saat review → reconcile revision; failed delivery tidak mengubah Trust outcome/mengulang billing. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Service type/scope intake, verification case ref/outcome berlabel, deliverable/capacity/authority matrix, integration/maintenance/exit checklist dan worklog/output review. Aksi agreed/request change/open Trust case/dispose access menurut hak; empty connector bukan connected/available. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | service_id/version/type/customer/payer/source_terms/authority, verification subject/evidence_ref+revision/method/reviewer_ref/outcome_ref; integration-management scope/deliverable/owner/capacity/limits/approval/data-purpose rights/maintenance/change/exit; cost_basis/trigger/delivery_assessor/output/gap/effort refs. Field mandatory tergantung jenis/transisi. SLA/price/connector/provider credentials/retensi tidak ditentukan tanpa policy/source sah. |
| Status / invariant | draft/proposed→agreed→in-progress/delivered/gap/accepted-service sesuai terms; Trust submitted/checked/needs-evidence/disputed dan project accepted terpisah. Service maintenance/change/end bukan platform/domain grant global atau penghapusan histori. |
| Efek / notifikasi / audit | Audit scope/type/source/version/authority/capacity/delivery/current rights/reviewer outcome reference aman. Notifikasi owner/pelanggan/reviewer berhak minimum; no auto-verified/score/contract approve/refund dari payment/service status. Tidak menjalankan integrasi/penagihan/kontak pihak luar dalam sesi dokumentasi ini. |
| Keputusan terbuka | DEC-038/037/004/006/007/010/035: service capacity/responsibility/Trust independence/maintenance/exit/data rights; tidak mengklaim legalitas atau SLA. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur007
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-037 | BR-COMMERCIAL-026 | **Given** service verification mempunyai subject/evidence v1/metode/output-scope/basis biaya dan rights sah. **When** order/delivery ditinjau. **Then** service reference/version/delivery administrative terpisah dari reviewer/outcome Trust dan izin publikasi. |
| AC-COMMERCIAL-038 | BR-COMMERCIAL-026 | **Given** service pemeriksaan dibayar tetapi evidence insufficient atau customer menghendaki positive rating. **When** hasil layanan dibuat. **Then** source Trust tetap jujur berscope, pembayaran/accepted-service tidak membeli checked/positive review/rating/data privat. |
| AC-COMMERCIAL-039 | BR-COMMERCIAL-027 | **Given** scope/deliverable/owner/capacity/authority/data rights/maintenance-change-exit dan cost trigger sah tersedia. **When** service integrasi/pengelolaan disepakati. **Then** scope/owner/limits/output/basis tersimpan tanpa memberikan mandat di luar tindakan yang disahkan atau menjanjikan semua konektor/SLA tersedia. |
| AC-COMMERCIAL-040 | BR-COMMERCIAL-027 | **Given** capacity/owner/source connector/approval/data rights/exit yang diwajibkan belum dapat dibuktikan. **When** penawaran final atau aksi service diminta. **Then** gate held/known gaps ditampilkan tanpa API/vendor/kapasitas/SLA numerik atau operator universal rekaan. |
| AC-COMMERCIAL-041 | BR-COMMERCIAL-027 | **Given** operator service tidak punya mandat menandatangani kontrak/menerima hasil atau bukti source privat tak boleh dibagi. **When** ia mencoba menjalankan tindakan atau membagikan output. **Then** current authority/purpose rights menolak efek tersebut tanpa credential/payload privat bocor; service paid bukan bypass. |
| AC-COMMERCIAL-042 | BR-COMMERCIAL-026, BR-COMMERCIAL-027 | **Given** subject evidence/service scope/version berubah atau maintenance/exit diminta setelah agreed. **When** change/disposisi delivery dinilai. **Then** old-new/basis/authority/owner/limitations dan source domain tertaut, tanpa mewarisi verified/approval/grant terminal atau menggandakan layanan/billing dari retry. |


<a name="alur-feat-commercial-008"></a>

## FEAT-COMMERCIAL-008 — Fee bersyarat dan batas dana proyek

Sebelum membebankan biaya berbasis kejadian, cocokkan kejadian dengan pemicu pada syarat yang efektif. Untuk dana proyek, periksa juga fase, kewenangan dan proses pelaksanaan yang tersedia.

**Alur fitur**

```mermaid
flowchart TD
  A["Sumber melaporkan kejadian pemicu biaya"] --> B["Cocokkan kejadian dengan versi syarat"]
  B --> C{"Pemicu biaya sah dan belum diperhitungkan?"}
  C -->|Ya| D["Catat dasar biaya untuk proses tagihan"]
  C -->|Tidak| E["Tahan pembebanan atau deduplikasi"]
```

Sumber: BP-09/13/14/16/17/20; BR-COMMERCIAL-028, BR-COMMERCIAL-029; BUS§3/6/7.
Fase: Eksperimen setelah event/terms/source terukur sah; pembayaran kompleks/financial partner execution lanjutan, bukan MVP. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Mendefinisikan kapan fee layak dinilai dan bagaimana event/koreksi didedup, tanpa menyisipkan biaya platform atau hak atas kompensasi/dana proyek. |
| Dependensi / prasyarat | Offer/terms/subscription/service sources yang sah, event source identity/unit/attribution, invoice003/correction dan payment005 sebagai reference; Agreement terms kompensasi/revenue share tetap sumber, partner/proses lanjutan belum dipilih. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Owner komersial/customer berwenang menetapkan terms eksperimen sebelum event dikenai biaya; penilai fee perlu mandat scope/rights source. Terms proyek terlihat hanya bagi yang berhak; metode pembayaran/financing memerlukan fase/otoritas tersendiri. |
| Pemicu / alur normal | 1. Buka Usulan fee experiment, tetapkan jenis source event/unit/attribution/payer/payee/basis/currency/terms revision/effective scope dan cancel/refund. 2. Periksa minimum/approval dan apakah event benar dapat diukur. 3. Pada fase/policy yang disahkan, nilai candidate event dengan source version/cutoff/coverage dan unique logical event ID. 4. Catat assessable/held/corrected/reversed berikut alasan, bukan transfer uang. 5. Referensikan event eligible ke invoice003 hanya sesuai trigger terms sah. 6. Dedup/correction/reversal menautkan event lama-baru dan efek adjustment/dispute/refund sesuai source; jangan mengubah Agreement/Acceptance. |
| Alternatif | Tanpa basis/event cukup, usulan tetap desain/eksperimen held; registration/shortlist/invitation/accepted unit/payment report bukan trigger universal. Revenue share proyek dapat dicatat di Agreement dengan basis lengkap tanpa eksekusi split. Paid/accepted/ownership tetap terpisah; invoice fee platform bukan hak otomatis atas dana mitra. |
| Gagal / konflik / retry | Rate/basis/attribution/approval/source event/phase/cancel-refund wajib belum tersedia → POLICY_REQUIRED/PHASE_NOT_ENABLED; tidak mengarang persentase/fee. Duplicate/stale event tidak bill ulang atau membatalkan source historis; missing measurement bukan0 atau event success palsu. Integrasi partner unavailable tak diganti cash confirmed. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Kartu experiment terms/phase/basis/source, candidate-event ledger berizin dengan unique/source/cutoff/coverage/reason, assessment detail, correction/reversal/linked invoice preview dan batas payment execution. Empty eligible events bukan semua gratis/semua billable; loading source bukan success. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | fee_terms/experiment_id/revision/phase/customer/payer/payee/scope, source_event_type/id/version/unit/attribution/effective_window, rate_or_value_basis/currency jika sah, approval_refs/cancel_refund_rules, logical_event_id/correction_parent/source_cutoff/coverage/assessment/outcome/reason/invoice_ref. Tidak memberi rate/default tax/transfer instructions; project-compensation refs hanya read sesuai scope. |
| Status / invariant | proposed/held→assessable sesuai policy/source; candidate/duplicate/corrected/reversed/unknown terpisah. Assessable bukan invoice paid, transfer executed atau project success. Complex payment feature ditahan sampai fase/proses/source sah. |
| Efek / notifikasi / audit | Audit terms/event/attribution/unique ID/revision/approval/basis/assessment/adjustment refs; notifikasi minimum berizin. Tidak auto-charge/escrow/split/finance/ubah hasil/score/publish dari event, dan tidak menghubungi mitra keuangan pada sesi ini. |
| Keputusan terbuka | DEC-038/037/004/010/022/029: measurable trigger/rate/basis/cancel-refund/unique ID/fase/process/partner, tanpa legal/fee tersirat. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur008
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-043 | BR-COMMERCIAL-028 | **Given** experiment fee terms/payer-payee/basis/unit/currency/trigger/effective version/approval dan source event terukur sah pada fixture. **When** candidate event eligible dinilai. **Then** assessable record/source/attribution/cutoff/coverage tersimpan menurut terms, bukan rate atau biaya universal baru. |
| AC-COMMERCIAL-044 | BR-COMMERCIAL-028 | **Given** trigger/basis/approval/rate/source measurement/cancel-refund atau fase wajib belum tersedia. **When** fee assessment/invoice diminta. **Then** held/policy-phase gap ditampilkan tanpa persentase/harga/trigger rekaan atau menagih karena registration saja. |
| AC-COMMERCIAL-045 | BR-COMMERCIAL-028 | **Given** event identik/correction/reversal source version terkait sudah pernah dinilai. **When** event atau callback lama diproses ulang. **Then** unique logical event tidak bill berkali-kali, correction/reversal tertaut dan source revision baru tidak ditimpa lama. |
| AC-COMMERCIAL-046 | BR-COMMERCIAL-028 | **Given** hanya shortlist/invitation/accepted unit/payment-reported tersedia tanpa terms trigger yang berlaku. **When** candidate fee dievaluasi. **Then** kejadian itu tidak otomatis billable/success atau menjadi basis fee tersirat; gap source/terms terlihat. |
| AC-COMMERCIAL-047 | BR-COMMERCIAL-029 | **Given** Agreement mencatat kompensasi/revenue share proyek tetapi tidak ada fase/proses/otoritas/partner execution yang sah. **When** aktor meminta transfer/escrow/split dari Commercial. **Then** execution ditahan, tidak menambahkan platform fee/hak dana atau mengubah accepted/paid/ownership; catatan terms bukan eksekusi uang. |
| AC-COMMERCIAL-048 | BR-COMMERCIAL-028, BR-COMMERCIAL-029 | **Given** fee source dikoreksi/disputed atau payment/partner source unavailable. **When** status biaya/dana/komitmen ditinjau. **Then** assessment/invoice adjustment/refund request/source settlement tetap terpisah dan gap terlihat, bukan refund/transfer otomatis atau jaminan mitra/API/legalitas. |


<a name="alur-feat-commercial-009"></a>

## FEAT-COMMERCIAL-009 — Ekonomi, retensi dan pengukuran

Untuk menilai ekonomi layanan, pilih periode, mata uang dan dasar biaya yang sebanding. Tampilkan sumber yang kurang agar pembaca memahami batas perhitungan margin.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis memilih periode ekonomi"] --> B["Bandingkan sumber pendapatan dan biaya langsung"]
  B --> C{"Dasar biaya dan mata uang sebanding?"}
  C -->|Ya| D["Hitung margin beserta versi definisi"]
  C -->|Tidak| E["Tampilkan kekurangan dasar perhitungan"]
```

Sumber: BP-12/14/15/16; BR-COMMERCIAL-030, BR-COMMERCIAL-031; BUS§3/6/7.
Fase: P1 catatan biaya/metrik dasar; analitik/proyeksi lanjut setelah basis, data dan izin cukup. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Membandingkan revenue, biaya layanan dan kohor pelanggan dengan basis/currency/periode/coverage yang jujur, tanpa menganggap missing0 atau registration/invoice sebagai bukti nilai ekonomi. |
| Dependensi / prasyarat | Order/subscription/invoice/payment/service sources001–008, manual effort/cost audit010, source basis pengakuan/definitions/allocation rules disahkan; BP-16 kelayakan source Agreement/Acceptance; Insights detail planned. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Pemirsa finance/produk/operasi/Insights sesuai scope/tujuan; revenue pihak lain/third-party terms dan biaya pribadi tidak dibuka oleh paket/payer. Export memakai current rights sampai serah, filtered coverage bukan seluruh jaringan. |
| Pemicu / alur normal | 1. Pilih definition_version/unit/kohor/window/timezone/cutoff dan comparable currency/period. 2. Ambil revenue basis yang dipilih, invoiced amount/cash/GMV terpisah serta biaya direct applicable/effort actual-estimate-unknown. 3. Terapkan allocation rule berjejak tanpa double count shared cost. 4. Sajikan contribution margin usulan hanya pada basis comparable dan coverage jelas. 5. Acquisition/activation cost dan paid retention/payback memakai eligible denominator/source definition yang dipilih, actual versus forecast terpisah. 6. Tampilkan exclusions/unknown/partial/denominator0 dan kebutuhan bukti eksperimen, bukan klaim pelanggan tervalidasi. |
| Alternatif | Jika basis kurang, tampilkan partial berlabel/unknown atau tidak dihitung, bukan0. Payback belum tercapai dilabel belum payback; proyeksi bukan aktual pasti. Paid retention memerlukan source paid sesuai definisi, bukan invoice renewal. Registration bukan aktivasi kolaborasi nyata atau willingness-to-pay. |
| Gagal / konflik / retry | Currency/period/basis revenue/cost tak sebanding → jangan aggregate/convert tanpa source policy. Rate biaya/recognition/allocation wajib belum ada → gap, bukan rate/pajak/periode rekaan. Denominator0 undefined. Source rights revoked/unavailable membatasi output dengan coverage aman; callback lama tidak overwrite laporan current. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Pemilih kohor/definition/basis/cutoff/currency, tabel revenue-invoiced-cash-GMV terpisah, direct cost/allocation/effort evidence, panel margin/CAC/activation/paid retention/payback actual-vs-forecast beserta unknown/exclusions. Empty cohort berbeda loading/error; aksi buka source berizin/ubah scope/export/report gap. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | metric_definition/revision/unit/cohort/eligibility/window/timezone/cutoff/source_coverage/exclusions/numerator/denominator, recognition_basis_ref, currency/period, revenue/invoice/cash/GMV refs, direct_cost/allocation rule/source/effort duration+kind/rate_basis_if_known, customer/term dedup/source paid/activation refs, cumulative margin/acquisition cost horizon and actual_forecast label. Rumus usulan dari BUS§5 bukan policy legal/akuntansi final. |
| Status / invariant | requested→calculated/partial/unassessable/restricted sesuai source/policy; undefined denominator0 bukan0%/100%. Economic report bukan approval harga/target/produk-market fit, customer renewed bukan collaboration success. |
| Efek / notifikasi / audit | Audit definition/source/version/cohort/basis/filter/coverage/calculation reason dan output scope; notifikasi laporan minimum berizin. Tidak menagih/mengubah terms/rating/NSM dari laporan. Dokumentasi tidak melakukan wawancara/validasi pelanggan/penghitungan faktual tanpa source. |
| Keputusan terbuka | DEC-038/037/004/029/032: recognition/cost/allocation/currency/comparable basis/activation/retention/CAC/payback/cohorts/targets, tanpa nilai aktual rekaan. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur009
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-049 | BR-COMMERCIAL-030 | **Given** revenue basis sah dan direct-cost allocation applicable punya currency/periode comparable serta source lengkap. **When** margin kontribusi dihitung menurut definition fixture. **Then** revenue minus direct cost sesuai basis tertelusur, sementara invoice/cash/GMV tetap berbeda; bukan policy pajak/akuntansi universal. |
| AC-COMMERCIAL-050 | BR-COMMERCIAL-030 | **Given** cost/effort/rate/recognition basis hilang atau actual-estimate-unknown bercampur. **When** laporan biaya/margin disusun. **Then** coverage/partial/unknown terlihat, missing tidak0/gratis dan rate/rekognisi/penghematan tidak dibuat. |
| AC-COMMERCIAL-051 | BR-COMMERCIAL-030 | **Given** source beda currency/periode atau shared cost dialokasikan ke beberapa layanan. **When** aggregation diminta. **Then** perbandingan hanya basis/rule sah dan shared cost tidak dihitung ganda, tanpa conversion/kurs atau sum tak sebanding. |
| AC-COMMERCIAL-052 | BR-COMMERCIAL-031 | **Given** customer registered belum menjalankan kolaborasi atau invoice renewed belum paid menurut source definition. **When** activation/paid retention/cohort report dibentuk. **Then** status/source eligible dipisah, tidak mengklaim activation/retention/kemauan membayar/NSM dari signup atau invoice saja; customer/order/versi didedup menurut unit. |
| AC-COMMERCIAL-053 | BR-COMMERCIAL-031 | **Given** acquisition/activation denominator0 atau coverage biaya-kohor tidak cukup. **When** CAC/activation cost/payback diminta. **Then** undefined atau unknown ditampilkan sesuai gap, bukan0 bulan/0%/100% atau kohor lengkap palsu. |
| AC-COMMERCIAL-054 | BR-COMMERCIAL-031 | **Given** cumulative contribution margin comparable belum menutup acquisition cost, atau tersedia forecast terpisah. **When** payback/hasil eksperimen ditinjau. **Then** actual belum payback/unknown tetap jujur dan forecast berlabel, bukan hasil pasti/target atau validasi pelanggan yang direka. |


<a name="alur-feat-commercial-010"></a>

## FEAT-COMMERCIAL-010 — Audit, operasi, akses dan laporan

Saat pelanggan meminta laporan, periksa peran pemohon dan batas data keuangannya. Ringkasan harus dapat ditelusuri kembali ke versi tagihan, alokasi dan koreksi.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon meminta laporan keuangan"] --> B["Periksa cakupan pelanggan dan tujuan"]
  B --> C{"Pemohon berhak atas rincian terpilih?"}
  C -->|Ya| D["Serahkan laporan dengan jejak sumber"]
  C -->|Tidak| E["Batasi atau redaksi rincian privat"]
```

Sumber: BP-12/14/18/19/20; BR-COMMERCIAL-032; BUS§3/6/7.
Fase: P1 case/audit/current rights/ekspor/metrik operasi dasar; quality/integrasi lanjut menurut policy. COM-01–08 berlaku seluruhnya; ini draf spesifikasi, bukan implementasi.

| Aspek | Spesifikasi |
|---|---|
| Tujuan / batas | Menjaga keputusan dan data komersial dapat ditelusuri serta bantuan/ekspor berscope, terutama ketika akses berubah atau hasil simpan belum pasti. |
| Dependensi / prasyarat | Semua fitur Commercial source/action IDs, Identity/Join current rights, private finance/source terms/report/external evidence grants, quality/access-data/integrations-events dan Platform Operations/Insights detail planned. Policy/otoritas/source/rights wajib untuk transisi terkait tersedia; bila belum, gap dan gate held, bukan default approval. |
| Aktor / akses | Operator bantuan hanya case assignment/scope/tujuan sah; finance/owner domain memutus substansi. Pembaca histori/export sesuai rights resource/tujuan sampai proses/serah, bukan admin/paid/ex-peserta universal. Atribusi actor/party historis tidak dialihkan. |
| Pemicu / alur normal | 1. Buka Case bantuan/Histori/Laporan pada scope sah. 2. Pilih object/source/policy/base revision/action/attempt atau definisi laporan/kohor/cutoff. 3. Tampilkan outcome/reason/authority/coverage dengan private payload minimum. 4. Catat assignment/source/tindakan/hasil/gap/durasi actual-estimate-unknown, biaya hanya jika basis tersedia. 5. Unknown/audit failed direkonsiliasi source/action ID sebelum retry; stale/duplicate ditangani sesuai current revision. 6. Export meminta scope/purpose/audience, memeriksa hak child saat proses dan serah, delivery status terpisah. |
| Alternatif | Retensi/redaksi dapat membatasi payload lama tetapi metadata minimum yang masih sah menjaga atribusi/jejak; historis bukan hak baca abadi. Batas ukuran/retensi/kanal/masa ID belum dipilih, bukan unlimited. Close case aplikasi bukan resolve finance/accepted/settled/domain sukses. |
| Gagal / konflik / retry | Audit wajib gagal/hasil save unknown → SAVE_UNCONFIRMED, bukan toast success. Revoke sebelum commit/delivery/export menolak efek dan tidak menggunakan cache privat. Duplicate action same payload satu efek, payload beda konflik, callback usang tidak overwrite. Source unavailable bukan empty/coverage100%. COM-02/05 mengatur unknown/denied/reconcile tanpa overwrite. |
| Layar / aksi / output | Timeline action/source/reason berizin, attempt/unknown/reconcile panel, form case assignment/duration-kind/gap, export status pending/ready/failed/restricted dan safe reports. Empty sah+aksi boleh, loading/denied/conflict/source unavailable/save-unconfirmed/success ID terpisah. Sukses menampilkan ID/revisi/cakupan dan source tersimpan. |
| Data / wajib / validasi | case/audit/action/attempt IDs, actor/party/customer/scope/resource/base/source/policy versions, authority/rights/standing, reason/outcome/effective_at/recorded_at, assistance assignment/source/action/result/gap/duration_value+kind/cost_basis_if_any; export_id/scope/purpose/audience/current_rights/cutoff/output_ref; report definition/coverage/exclusions/unknown. Tidak log credentials/secret/private finance payload bebas. |
| Status / invariant | Case submitted/assigned/in-progress/closed beralasan tidak domain acceptance/settlement; action pending/applied/failed/unknown/reconciled terpisah; export pending/ready/failed/restricted dengan rights recheck. Delivery pending/sent/failed bukan decision/effect. |
| Efek / notifikasi / audit | Audit mutation/source-read/export safe, notifikasi current recipient scope minimal; retry delivery tidak mengulang order/invoice/allocation/refund. Tidak menghubungi luar, menulis keputusan pihak lain atau melakukan charge/refund aktual dari tugas dokumentasi. |
| Keputusan terbuka | DEC-036–038/007/008/009/010/029/032: standing/quality/source ordering/retensi/ukuran/ekspor/kanal/clock dan beban manual; tanpa SLA/biaya rekaan. Fixture tidak mengesahkan policy produksi atau pilihan biaya. |

### Acceptance criteria fitur010
Seluruh AC belum dieksekusi. Policy/fase/source pada Given adalah fixture eksplisit, bukan bukti approval pemilik/pelanggan.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-055 | BR-COMMERCIAL-032 | **Given** operator punya case scope terbatas dan source tindakan/hasil/gap tersedia tetapi durasi/basis biaya tidak diukur. **When** catatan bantuan disimpan. **Then** assignment/actor-party/source/action/result/gap/duration unknown tercatat, bukan0/gratis/rate rekaan atau keputusan finance/pihak lain yang ditulis support. |
| AC-COMMERCIAL-056 | BR-COMMERCIAL-032 | **Given** mutasi penting timeout atau bukti audit wajib tidak dapat dipastikan. **When** pengguna/retry memeriksa hasil. **Then** SAVE_UNCONFIRMED/unknown dan jalur source/action ID reconciliation tersedia; audit gagal tidak dinyatakan success dengan efek diulang buta. |
| AC-COMMERCIAL-057 | BR-COMMERCIAL-032 | **Given** action ID sama payload sama/beda atau callback lama tiba setelah source revision baru. **When** pemrosesan/retry berlangsung. **Then** payload sama satu efek, isi beda konflik, source baru tidak overwrite oleh lama; delivery retry tidak menjalankan mutation domain lagi. |
| AC-COMMERCIAL-058 | BR-COMMERCIAL-032 | **Given** pemirsa hanya berhak subset finance/case dan ada private child/third-party terms/secret. **When** history/report/export disusun. **Then** output/log/notifikasi hanya metadata/payload yang sah dan minimum, tanpa credential/private terms bocor atau klaim total jaringan dari filter. |
| AC-COMMERCIAL-059 | BR-COMMERCIAL-032 | **Given** grant/purpose right actor atau recipient dicabut setelah export diminta atau pesan antre. **When** commit/proses/serah/delivery baru hendak dilakukan. **Then** current rights membatasi/menolak keluaran, tanpa memakai cache/snapshot/paid/admin sebagai hak abadi atau revive grant terminal. |
| AC-COMMERCIAL-060 | BR-COMMERCIAL-032 | **Given** case aplikasi closed dan delivery sent tetapi source dana/business outcome masih unknown. **When** status operasi dan histori ditinjau. **Then** case/delivery/source outcome dibedakan dengan owner/gap/source version dan atribusi historis tetap, tidak auto-settle/accept/NSM atau menyembunyikan unknown. |

## 4. Acceptance criteria bersama
Berlaku lintas fitur applicable, termasuk worker/ledger/attempt/callback/delivery/export. Bukan hanya menonaktifkan tombol. Fixture gate mandatory yang belum dipilih diuji sebagai gap.
| AC | Sumber BR langsung | Given / When / Then |
|---|---|---|
| AC-COMMERCIAL-061 | BR-COMMERCIAL-001, BR-COMMERCIAL-003, BR-COMMERCIAL-004, BR-COMMERCIAL-032 | **Given** actor/recipient kehilangan mandat/resource-purpose grant pada T sementara entitlement/indeks/proyeksi lama masih terlihat. **When** salah satu fitur membaca, memutasi, memproses, mengirim atau menyerahkan ekspor sesudah T. **Then** current authority/source context menahan tindakan bergantung tanpa bocoran; admin/membership/payer/invite/paid/eligible bukan global rights atau grant terminal yang hidup kembali. |
| AC-COMMERCIAL-062 | BR-COMMERCIAL-013, BR-COMMERCIAL-020, BR-COMMERCIAL-022, BR-COMMERCIAL-024, BR-COMMERCIAL-032 | **Given** aksi reservation/adjustment/allocation/refund atau mutation penting timeout, audit wajib tak pasti, ID/payload terulang atau callback usang. **When** retry/reconciliation diproses. **Then** source/current revision/action ID diperiksa sebelum repeat; payload sama satu efek logis, isi beda konflik, stale tak overwrite, audit gagal bukan success dan unknown bukan cash/reserved/failed pasti. |
| AC-COMMERCIAL-063 | BR-COMMERCIAL-005, BR-COMMERCIAL-006, BR-COMMERCIAL-007, BR-COMMERCIAL-008, BR-COMMERCIAL-018, BR-COMMERCIAL-026, BR-COMMERCIAL-029, BR-COMMERCIAL-031 | **Given** invoice sent, payment reported, credit issued, cancel requested, service delivered, paid verification atau subscription renewed ada. **When** status lintas fitur/domain atau NSM ditinjau. **Then** dimensi sumber tetap terpisah; tidak auto-accept/pay vendor/refund cash/cancel proyek/delete bukti/verified/rating/publikasi/ownership atau menambah sukses dari event itu saja. |
| AC-COMMERCIAL-064 | BR-COMMERCIAL-002, BR-COMMERCIAL-009, BR-COMMERCIAL-010, BR-COMMERCIAL-011, BR-COMMERCIAL-012, BR-COMMERCIAL-014, BR-COMMERCIAL-015, BR-COMMERCIAL-016, BR-COMMERCIAL-017, BR-COMMERCIAL-019, BR-COMMERCIAL-021, BR-COMMERCIAL-027, BR-COMMERCIAL-028, BR-COMMERCIAL-030, BR-COMMERCIAL-031 | **Given** policy minimum/clock/unit/kuota/rate/precision/consent/standing/fase/metode atau source yang diwajibkan belum ada. **When** aksi bergantung/assessment/perhitungan diminta. **Then** POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE sesuai sebab menahan gate; tidak memilih harga0/unlimited/trial/grace/prorata/pajak/kurs/SLA/API/partner atau recognition/rate rekaan. |
| AC-COMMERCIAL-065 | BR-COMMERCIAL-003, BR-COMMERCIAL-018, BR-COMMERCIAL-023, BR-COMMERCIAL-032 | **Given** history/case/export/delivery mengandung private finance/terms pihak lain atau hak penerima berubah. **When** keluaran dibuat atau diserahkan. **Then** scope/purpose/audience/current rights dan retensi ditaati, hanya ringkasan minimum aman; snapshot/paid/restore tidak memberi baca abadi, gagal delivery tidak membatalkan decision sah atau mengulang domain. |
| AC-COMMERCIAL-066 | BR-COMMERCIAL-030, BR-COMMERCIAL-031, BR-COMMERCIAL-032 | **Given** scope empty sah, loading, source unavailable, versi konflik atau cohort denominator0/coverage parsial. **When** layar/save/report dibuka dan diproses. **Then** state empty+aksi sah dibedakan loading/denied/error/unknown, success hanya ID/revisi tersimpan; konflik reconcile tanpa overwrite, input privat dicabut tidak dicache, durasi/cost unknown bukan0 dan denominator0 undefined. |

## 5. Source of truth, data dan urutan lintas modul
| Pemilik sumber | Data/keluaran yang dihubungkan | Batas |
|---|---|---|
| Identity/Join | Actor/party/context/mandat/current resource-purpose grants/standing/participation/exit revisions | Commercial tidak membuat membership/grant proyek dari subscription, seat, assignment atau payment; revoke berlaku sebelum projection baru |
| Offer/customer Commercial001 | Offer/quote/terms/customer-payer-beneficiary version dan approval refs | Katalog baru tidak mengubah order lama; customer/payer/beneficiary/actor berbeda |
| Subscription/entitlement004/002 | Source approval/effect/term versus applied function eligibility, meter definition/ledger revision/cutoff | Eligible tidak mengalahkan ACL, unknown bukan0/reserved/unlimited; meter bukan supply capacity mitra |
| Invoice/payment003/005 | Source order/item/version/period/currency, issued/delivery/adjustment/source evidence/allocation/refund states | Invoice/credit/approval/report bukan cash confirmed; tidak mengambil dana/terms tenant lain atau mengarang tax/FX |
| Agreement | Kompensasi/terms/revenue-share/source perubahan proyek dan hak penggunaan | Fee platform/transfer/escrow/split/ownership tidak tersirat; Commercial memberi rujukan record, bukan approval kontrak baru |
| Trust | Case/evidence/subject/version/method/outcome/source rights | Paid service/accepted-service bukan verified/rating/positive review atau publikasi; reviewer domain tetap otoritatif |
| Acceptance/Workspace/Orchestration (kontrak sumber proyek) | Result/unit/criteria/decision/actual/correction/receipt/status berizin yang memang tersedia | Commercial tidak menulis accepted/work done, reschedule/close atau NSM dari invoice/payment; source private tetap restricted |
| Service006/007 dan fee008 | Terms scope/output/owner/capacity/delivery/gap/cost/trigger/unique event corrections | Sourcing delivered bukan selected/Join/reserved; integration service bukan connector tersedia; fee hanya terms/source sah |
| Economics009/operations010 | Definition/unit/cohort/source/basis/current rights/coverage/audit/effort berlabel | Laporan filtered bukan semua jaringan; missing bukan0; report bukan validasi pasar atau keputusan harga |
| Platform Operations/Insights/lintas modul (planned) | Rujukan case/assignment/metric definitions/quality/access/events yang akan direkonsiliasi | Kontrak konseptual, bukan API/gateway/vendor/financial partner/integrasi aktif atau transaksi seluruh modul atomik |

### 5.1 Data wajib dan ketergantungan tahap
- Object IDs/base/source/policy revisions dan logical_action_id wajib untuk mutasi terkait. Actor/status/waktu efektif/rekam/authority dan source outcome dari sistem; klien menyampaikan aksi/isi, bukan status otoritatif bebas.
- Draft boleh ber-gap; effective/issue/admission/allocation/approval membutuhkan minimum/standing/source/rights yang applicable. Currency/unit/periode/tenant/party harus cocok; label nama sama tidak cukup sebagai identity sumber.
- Meter definition menyatakan unit/scope/pool/window/reset/exclusions/source-events. Capacity/usage/reservation dan fee/revenue basis berbeda; jangan menjumlah unit/scope/periode tanpa aturan yang sah.
- Money record menyimpan basis/source/currency/period/precision policy, bukan floating formula atau tax/FX/default accounting yang dipilih dokumen. Price/rate unknown berbeda0; credit/adjustment/refund memiliki source/sign/basis menurut policy, bukan aturan positif/negatif universal yang direka.
- Not-applicable/unknown/missing/expired/denied/over-limit/partial/disputed berbeda. Reason/cutoff/coverage terlihat dengan disclosure yang aman; source unavailable tidak disamarkan menjadi daftar kosong atau paid.
- Private finance, terms, client/candidate evidence, bank/payment references, case, audit dan report punya pemirsa/tujuan berbeda. Parent/project/admin/payer/paid bukan akses child atau izin ekspor/publikasi; payload/secret tidak masuk notifikasi/log bebas.

### 5.2 Urutan konseptual dan race
Tentukan actor/party/customer/payer/purpose → cek current authority/standing/resource rights → cek phase/policy minimum → muat expected source revision/coverage/basis → validasi invariants unit/currency/tenant/term dan gate → simpan intent/outcome serta audit konsisten → konfirmasi source effect atau unknown → projection/delivery/export terpisah dengan rights recheck.

Concurrent admission-reservation, correction-allocation, refund-retry, due/restriction-late payment, renewal-cancel, effect-projection dan export-revoke harus diuji dengan versi/hak sumber terkini. Hasil sah historis tidak dihapus callback lama. Unknown reconcile dahulu sebelum efek diulang. Pause/cancel/end/rule source effective tidak menjamin pembatalan efek yang sudah sah committed; business compensation perlu keputusan owner domain.

Source effective berbeda projection applied. UI yang memerlukan basis baru menampilkan pending reconciliation dan menahan aksi bergantung bila belum terapan. Revoke menahan penggunaan baru tanpa menunggu propagation. Detail implementasi durability/locking/broker/DB/API/retensi ID belum dipilih; tidak dijanjikan atomisitas lintas modul atau realtime global.

## 6. Definisi laporan, operasi dan kebutuhan bukti
| Ukuran | Sumber/definisi minimum | Batas klaim |
|---|---|---|
| Offer/order/subscription funnel | Offer/source version, unit customer/order/term, draft/request/approval/effect/applied/source-paid dan window | Event berbeda tidak digabung success; signup bukan activation/willingness-to-pay |
| Entitlement/usage | Function/definition version/unit/scope/pool/window, eligible/held/over-limit/unknown/reserved/consumed/reconciled | Jangan default member/invite=seat; source unavailable bukan usage0; no overage charge tersirat |
| Invoice/payment | Issued item/adjustment per currency/period, evidence reported/confirmed/partial/unmatched/duplicate/reversed/disputed/unknown | Invoice amount/cash/revenue/GMV berbeda; credit bukan refund, retry bukan event baru |
| Refund/dispute | Standing/source basis/value/currency/beneficiary/approval/execution confirmation dan case outcomes | Requested/approved/closed-case bukan transfer confirmed atau legal verdict |
| Service economics | Scope/output/gap/owner/delivery/cost-basis/actual-estimate-unknown effort menurut order version | Delivery sourcing bukan customer project success; paid verification bukan rating; no SLA/harga jaminan rekaan |
| Revenue/cost/margin (U) | Basis recognition yang disahkan dan direct-cost/allocation source comparable currency/period | Missing bukan0; kontribusi=source revenue applicable minus direct cost applicable hanya jika basis cukup; bukan policy accounting universal |
| CAC/activation (U) | Biaya acquisition/onboarding attributable, eligible denominator/cohort/window dan source activation nyata | Registration/payment saja bukan activation; denominator0 undefined, source kurang unknown |
| Paid retention/payback (U) | Source paid/continuation definition/unit dedup, cumulative comparable contribution versus acquisition cost | Invoice renewal bukan paid-retained; actual belum tertutup→belum payback, forecast bukan hasil pasti |
| BP-16 | Unik collaboration ID melibatkan sedikitnya dua organisasi atau satu organisasi+profesional independen, scope selesai dan hasil dikonfirmasi sumber sah | Subscription/payment/service/fee/accepted unit/renewal/version/retry tidak menambah sukses baru |

Setiap laporan menyebut definition_version/unit/cohort/window/timezone/cutoff/source coverage/exclusions/numerator/denominator/unknown dan permission-filtered scope. Denominator0 tidak terdefinisi; partial/forecast/manual estimate berbeda actual lengkap. Koreksi sumber tertaut tanpa memalsukan histori waktu/nilai. Baseline/target/hasil pilot/CAC/margin/retensi/payback pelanggan nyata belum dihitung dalam dokumentasi ini.

Operasi P1: operator mencatat assignment/scope/source/action/hasil/gap/duration-kind dan membantu checklist/reconcile pada hak terbatas, bukan menandatangani/menerima/mengonfirmasi cash/menulis keputusan pihak lain tanpa mandat. Finance source/terms dispute ke owner keuangan/pihak berwenang; masalah aplikasi ke support, outcome Trust/hasil proyek ke pemilik domain. Biaya hanya dari basis nyata; unknown bukan gratis. Tidak ada external contact, invoice sending, charge/transfer/refund, riset eksternal/wawancara/legal review atau validasi pelanggan dilakukan.

## 7. Pemetaan24 SC bisnis ke AC nyata
SC pada BUS§6 tetap skenario peninjauan bisnis, bukan menambah66 AC atau bukti tes aplikasi berjalan. Nomor suffix COMMERCIAL-NNN.
| SC-COMMERCIAL | AC-COMMERCIAL terkait |
|---|---|
| 001 | 001, 005, 061 |
| 002 | 003, 014, 064 |
| 003 | 007, 012, 061 |
| 004 | 015, 063 |
| 005 | 015, 017, 026, 063 |
| 006 | 016, 023, 024, 057, 062, 063 |
| 007 | 002, 003, 004, 006 |
| 008 | 002, 019, 020 |
| 009 | 007, 008, 009, 010 |
| 010 | 009, 010, 011, 012 |
| 011 | 011, 021, 063 |
| 012 | 022, 064 |
| 013 | 015, 023, 026, 062 |
| 014 | 011, 024, 063, 065 |
| 015 | 013, 014, 016, 018 |
| 016 | 025, 026, 027, 030, 062 |
| 017 | 028, 029, 030, 065 |
| 018 | 031, 032, 033, 034, 035, 036 |
| 019 | 017, 037, 038, 042, 063 |
| 020 | 039, 040, 041, 042 |
| 021 | 017, 043, 044, 045, 046, 047, 048, 063 |
| 022 | 015, 049, 050, 051, 066 |
| 023 | 015, 052, 053, 054, 063, 066 |
| 024 | 055, 056, 057, 058, 059, 060, 061, 062, 065, 066 |

## 8. Keputusan, fixture dan kelanjutan
| Keputusan / pemilik fungsi | Pilihan belum disahkan | Rekomendasi U / dampak |
|---|---|---|
| DEC-036/004/006/007/008/009/022; produk/komersial/customer berwenang/akses/owner meter | Offer minimum/value-unit-currency/approval/berlaku, subscription gates/term/clock, unit/pool/exclusions/reset/admission/reservation/unknown, over-limit/disposisi/read-export, change/renewal/trial/notice/overdue/cancel/end/restore | Eligibility terpisah dari ACL, effective berbeda applied, unknown bukan0/unlimited/gratis. Finalisasi001/002/004 tertahan pada parameter terkait. |
| DEC-037/004/007/008/009/010/022/029/032; finance/komersial/customer-payer-payee/teknologi/akses | Minimum source invoice/item/period/currency/precision/authority, correction/void/credit, payment source/confidence/allocation/reversal, dispute/refund beneficiary/basis/approval/execution source, quality/audit/retensi | Source records dan current revision, unknown reconcile sebelum retry, no double allocation/refund atau cash dari credit. Finalisasi003/005/010 serta basis laporan memerlukan keputusan. |
| DEC-038/004/010/022/029/035; produk/komersial/service owners/Trust/operasi/Insights/finance | Service scope/capacity/owner/output/input/limits/fee/change/cancel/data rights, event attribution/measurable trigger/dedup/correction, revenue/cost/allocation/activation/paid-retention/CAC/payback/cohorts | Delivery bukan jaminan hasil, payer bukan rating, fee hanya approved/source event, missing bukan0. Finalisasi006–009 dan rekonsiliasi lintas modul bergantung policy. |

### Fixture sebelum AC dapat dieksekusi
1. Gunakan A/B/C dan D profesional independen BP-11 sebagai ilustrasi, bukan pelanggan/wawancara. Customer/payer/beneficiary/actor/role/mandat berbeda; admin tanpa mandat, invitation-only, revoked grant, read-only finance, private child dan recipient scope terbatas.
2. Siapkan offer o1/o2/retired, terms r1/r2, quote draft/indikatif, order/term requested-approved-effective, entitlement pending/applied dan payment gate yang dinyatakan eksplisit. Tanpa minimum/phase policy uji held, bukan fixture disamakan approval produksi.
3. Meter unit/scope/pool/window/reset/exclusions/capacity/source ledger/revision/action IDs dipilih pada fixture; concurrent limited admission, duplicate/unknown reserve, unavailable source dan over-limit dengan resource aktif. Existing resource policy tidak ditebak dari label paid.
4. Waktu T/calendar/zona/urutan/notice/consent/due/grace/renewal/trial/change/cancel/end/restore diuji sebelum/tepat/sesudah menurut fixture eksplisit, bukan angka produksi atau semantik auto-renew default.
5. Invoice draft/issued/sent/corrected/void/credit, source order/service/item/version/currency/quantity/precision policy, reported/confirmed/partial/unmatched/overpaid/duplicate/reversed/disputed/unknown payment dan multi-invoice allocation; salah currency/tenant/beneficiary harus punya kasus negatif.
6. Refund request/approval/source execution reported/confirmed/failed/unknown dan invoice correction bersaing; no double refund/exceed source basis atau menganggap credit sebagai transfer. P1 source-record/manual reconciliation diuji terpisah dari complex execution yang fase/mitranya belum tersedia.
7. Sourcing dengan input/candidate/output gap berizin, verification insufficient source meski paid, integrasi tanpa connector/capacity/owner/data rights/maintenance/exit, operator tanpa mandat accept/sign; bukan klaim kandidat/API atau hasil nyata.
8. Conditional fee candidate/unique source event/attribution/terms/rate-or-value basis/cancel-refund/correction/reversal bila kelak eligible; tanpa itu PHASE_NOT_ENABLED/POLICY_REQUIRED. Registration/shortlist/accepted unit bukan default trigger dan Agreement revenue-share bukan payment execution.
9. Economics source berbeda currency/periode, shared-cost allocations, actual-estimate-unknown effort/rate, missing recognition basis, signup belum activated, renewal invoice belum paid, cohort denominator0/filtered rights, cumulative margin belum menutup CAC dan forecast terpisah.
10. Lost result/audit unavailable/duplicate payload same-or-different/stale callback/current source revision, grant revoke pada commit/delivery/export, histori restricted menurut retensi. Reconcile harus membuktikan satu efek logis, bukan janji retry aman umum.

Semua66 AC terspesifikasi tetapi BELUM DIEKSEKUSI; aplikasi/test suite/pilot belum dibangun dalam pekerjaan ini.32 BR semuanya punya AC langsung,24 SC dipetakan pada [traceability](../00-governance/traceability.md). Semua DEC-001–038 OPEN; tidak ada harga/kuota/SLA/prorata/grace/pajak/kurs/recognition/retensi/partner/metode legal atau angka pelanggan disahkan/direka. Hanya pemilik mengesahkan.

Berikutnya sesi21 BUS-PLATFORM-OPERATIONS: onboarding/dukungan/moderasi/eskalasi/akuntabilitas/operasi manual dan batas otoritas lintas domain, dengan source case/roles yang sah. Pendalaman Commercial40, rekonsiliasi43–45 dan approval pemilik tetap diperlukan sesudah modul/lintas/delivery tersedia. Keseluruhan belum memenuhi kriteria siap ditinjau plan.

## Pendalaman40 —17 November2026
[Review Commercial](../00-governance/reviews/40-commercial.md):66 AC/10 area,16 fixture dan6 gap policy.32 BR/66 AC baseline tetap,review desain bukan actual tests/owner approval.
Penjelas U:customer/payer/payee/beneficiary/actor,purchasing mandate,function entitlement danresource ACL berbeda. Meter units/pool/window/exclusions bukan vendor capacity ataudefault billable membership;source unknown bukan0/reserved/unlimited. Concurrency memakai source ledger/policy/versions,duplicate tidak consume dua kali.
Issued invoice/credit/cancel/refund approval/service delivered/payment reported bukan source cash confirmed/refund execution/accepted/NSM. Source evidence/amount/currency/beneficiary/current basis danauthority dicek sebelumallocation/refund/retry;unknown reconcile dahulu,credit bukan cash,no double allocation/refund ataustale overwrite.
Offer/term versions danconsent clock explicit;no default auto-renew/charge/prorata/trial/grace/overage/delete. End/restore/overlimit tidak membatalkan proyek/menghapus bukti ataurevive grants. Paid services tidak menjamin selection/Join/verification/rating ataukonektor tersedia. Conditional fee memerlukan approved measurable unique event/version/correction danphase,bukan fee universal atauexecution darirevenue-share terms.
Economics/retention memakai comparable source currency/period/recognition/allocation/cohort,actual-estimate-unknown danforecast dipisah. Missing rate/cost bukan0,denominator0 undefined,renewal invoice bukan paid retention,signup bukan activation. DEC036/037/038 terkait tetap OPEN,tanpa harga/tax/FX/accounting/legal form/vendor/SLA/retention dipilih. Review40 draf selesai setelahsave/verify,next41 Operations.
