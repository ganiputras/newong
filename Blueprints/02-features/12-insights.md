# SPEC-INSIGHTS — Fitur metrik, graph, rekomendasi dan AI

Mulai dari [contoh alur bisnis](../01-business/12-insights.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| Status |review-ready sebagai draf fitur; belum approved/diimplementasikan/diuji |
| Tanggal |17 November2026 WIB |
| Sumber |[BUS-INSIGHTS](../01-business/12-insights.md)30 BR/24 SC; [Blueprint](../Business_Orchestration_Network.md) BP-07/16/17/18 utama |
| Snapshot |main41219ff2774da7533bf1d7e868d610cf7477c125; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Isi |10 fitur/46 AC formal (40 khusus +6 bersama), semua belum dieksekusi |
| Dependensi |[Opportunity](03-opportunity.md), [Join](04-join.md), [Agreement](05-agreement.md), [Workspace](06-workspace.md), [Acceptance](07-acceptance.md), [Trust](09-trust.md), [Commercial](10-commercial.md), [Operations](11-platform-operations.md), [Identity](01-identity.md); enam lintas/delivery kini tersedia sebagai draf pada README, belum approved |
| Keputusan |DEC-042–044 dan terkait pada [register](../00-governance/decisions.md), OPEN |

## 1. Konvensi dan guard
B=ketentuan blueprint, U=desain turunan (field/state/flow/guard/protocol seluruhnya U), A=ilustrasi BP-11. Tiada keputusan pemilik baru. P1 metrik dasar/manual; graph/analitik lanjutan mengikuti kesiapan, AI fase5; skor universal/pembayaran kompleks bukan syarat MVP. Tidak mengklaim API/model/vendor/partner tersedia.
| Guard | Berlaku setiap fitur |
|---|---|
| INS-01 |Actor/context/purpose/audience/standing/current source rights saat read/derive/mutate/worker/delivery; assignment/admin/paid bukan izin analytics/publication/training/aksi domain.|
| INS-02 |Definition/source/model/policy versions, unit/cohort/window/timezone/as-of/cutoff/coverage/exclusions eksplisit; source-effective/recorded/processing berbeda.|
| INS-03 |Stable logical IDs/base revisions/action IDs, dedup dan conflict/reconcile. Same ID+same payload recover, different payload conflict. Stale callback tidak overwrite.|
| INS-04 |Unknown/source unavailable/audit wajib tidak pasti bukan success/failed pasti/zero. Reconcile sebelum ulang efek; tiada atomic/realtime global dijanjikan.|
| INS-05 |Input/aggregate/path/explanation/prompt/model logs/outputs memerlukan rights/disclosure policy; source eksternal adalah data, bukan authority.|
| INS-06 |Policy/phase wajib belum ada menahan aksi bergantung, draft parameter boleh gap; tanpa weight/threshold/SLA/retensi/model/pricing default.|
| INS-07 |UI empty sah+aksi sah, loading, success ID/revisi, validation error, denied safe, conflict/reload, unknown/unavailable/partial dibedakan; revoked private input tidak ditahan di tampilan/cache.|
| INS-08 |Case/task/accepted/paid/ownership/Trust/activation/NSM/suggestion/draft terpisah, denominator0 undefined; no-history bukan buruk.|

## 2. Inventaris
Suffix singkat memakai prefix INSIGHTS. AC041–046 berlaku applicable pada semua fitur, termasuk worker/callback/delivery/export.
| FEAT-ID | Fitur | BR | AC khusus | Fase |
|---|---|---|---|---|
| FEAT-INSIGHTS-001 | Definisi metrik, owner dan tujuan | 001,002,030 | 001–004 | P1 metrik dasar/manual |
| FEAT-INSIGHTS-002 | Sumber, kualitas, snapshot dan koreksi | 003,004,005,014,015,030 | 005–008 | P1 snapshot/label/manual; pipeline skala mengikuti fase |
| FEAT-INSIGHTS-003 | Eligibility dan hitungan BP-16 | 004,006,007,008 | 009–012 | P1 eligibility/source dasar; bukan pembayaran kompleks |
| FEAT-INSIGHTS-004 | Funnel, kohor, aktivasi dan reuse | 009,010,011,012 | 013–016 | P1 metrik alur dasar/manual |
| FEAT-INSIGHTS-005 | Ekonomi, operasi dan pengungkapan agregat | 002,003,013,014,016,018 | 017–020 | P1 source report/manual; paket berbayar sesuai kesiapan fase3 |
| FEAT-INSIGHTS-006 | Business Graph dan Capability Graph | 004,017,018,019,028 | 021–024 | P1 source links sederhana berizin; graph/traversal lanjut sesuai readiness, bukan AI wajib MVP |
| FEAT-INSIGHTS-007 | Rekomendasi kandidat dan batas skor | 019,020,021,025,028,030 | 025–028 | P1 kriteria pencarian sederhana domain Opportunity; rekomendasi/skor lanjut sesuai fase dan bukti |
| FEAT-INSIGHTS-008 | Evaluasi, baseline dan eksperimen | 014,018,021,022,023,028,030 | 029–032 | Protocol manual boleh disiapkan; eksekusi eksperimen/model hanya fase/readiness/rights sah |
| FEAT-INSIGHTS-009 | AI Business Orchestrator berupa draf | 024,025,026,027,028,030 | 033–036 | Fase5; di luar MVP/P1; dokumentasi fitur masa depan bukan klaim model tersedia |
| FEAT-INSIGHTS-010 | Histori, ekspor dan audit pemakaian | 002,005,026,029,030 | 037–040 | P1 histori/ekspor dasar; model logs/training/integrasi lanjut mengikuti fase |

## 3. Spesifikasi setiap fitur


<a name="alur-feat-insights-001"></a>

### FEAT-INSIGHTS-001 — Definisi metrik, owner dan tujuan

Sebelum menghitung angka, pemilik metrik menetapkan satuan, periode, tujuan dan rumus. Perubahan definisi diberi versi agar laporan lama tetap dapat dijelaskan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik metrik menyiapkan definisi"] --> B["Tetapkan tujuan, satuan, rumus dan sumber"]
  B --> C{"Revisi mendapat persetujuan yang diperlukan?"}
  C -->|Ya| D["Simpan versi efektif untuk perhitungan"]
  C -->|Tidak| E["Pertahankan draf dan kekurangan definisi"]
```

- **Tujuan/sumber:** Definisi metrik, owner dan tujuan; BP-07/12/16/19; BR-INSIGHTS-001, BR-INSIGHTS-002, BR-INSIGHTS-030.
- **Fase/dependensi:** P1 metrik dasar/manual. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Pemilik metrik/analyst/reviewer sesuai scope; pemilik sumber dan akses memutus rights. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Registry metrik; draft/edit/diff/review/retire; pilih source-purpose-audience. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** definition_id/version/base_revision, owner, question, unit, formula/inclusions/exclusions, cohort/window/timezone/cutoff, source/policy refs, purpose/audience; required minimum menurut policy, tanpa weight/threshold default. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Usulkan tujuan dan definisi → cek sumber/rights/policy → reviewer sah tinjau diff/unit/rumus → versi effective disimpan, snapshot lama tetap versi asal.
- **Alternatif:** Definisi dapat draft dengan gap; retire menghentikan penggunaan baru sesuai policy tanpa menghapus histori.
- **Gagal/pemulihan:** Minimum wajib/authority/source rights belum ada menahan effective; konflik base revision reload/reconcile; purpose baru bukan izin warisan. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** draft→reviewed→effective→superseded/retired; audit actor/source/reason/version, notice minimum ke owner sah. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-001 | BR-INSIGHTS-001 | definisi v1 punya snapshot | owner mengesahkan v2 berunit/rumus berbeda | versi/diff/source tersimpan dan snapshot v1 tidak rewrite atau dicampur diam-diam |
| AC-INSIGHTS-002 | BR-INSIGHTS-002 | analyst dapat baca source proyek tanpa izin analitik | mengaktifkan definisi derivasi | ditahan sesuai purpose/rights, bukan diwarisi dari read grant |
| AC-INSIGHTS-003 | BR-INSIGHTS-001, BR-INSIGHTS-030 | policy minimum wajib/owner review belum ada | definisi effective diminta | draft gap dapat disimpan tetapi effective POLICY_REQUIRED/denied, tanpa default angka |
| AC-INSIGHTS-004 | BR-INSIGHTS-001, BR-INSIGHTS-030 | dua update memakai base revision sama | review/effective disimpan | source satu versi konsisten, konflik direkonsiliasi dengan audit tanpa overwrite |


<a name="alur-feat-insights-002"></a>

### FEAT-INSIGHTS-002 — Sumber, kualitas, snapshot dan koreksi

Untuk setiap ringkasan, simpan versi sumber dan batas waktu data yang ikut dihitung. Jika sumber dikoreksi, buat hasil perhitungan yang dapat dibandingkan dengan potret sebelumnya.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis menyiapkan potret data"] --> B["Periksa versi sumber dan batas waktu laporan"]
  B --> C{"Sumber dikoreksi sesudah laporan awal?"}
  C -->|Ya| D["Buat potret baru dan tautkan perubahan"]
  C -->|Tidak| E["Gunakan potret sesuai waktu dan cakupan"]
```

- **Tujuan/sumber:** Sumber, kualitas, snapshot dan koreksi; BP-07/16/17; BR-INSIGHTS-003, BR-INSIGHTS-004, BR-INSIGHTS-005, BR-INSIGHTS-014, BR-INSIGHTS-015, BR-INSIGHTS-030.
- **Fase/dependensi:** P1 snapshot/label/manual; pipeline skala mengikuti fase. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Analyst/teknologi/source owner berhak derive. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Source coverage; quality panel; request calculation; snapshot compare; correction/reconcile. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** job/action_id, definition/source/policy versions, logical source IDs, effective/recorded/processing/as_of/cutoff, quality/provenance/conflict/freshness/coverage, output certainty; status client bukan otoritatif. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Validasi scope/source rights → ambil versi/cutoff → cek identitas/unit/coverage → hitung sesuai definisi → simpan snapshot/quality/source trace → tampil ready/partial/held/unknown sesuai hasil.
- **Alternatif:** Late correction membuat assessment/delta/snapshot baru; source denied/unavailable bukan empty; ambiguous IDs tetap gap.
- **Gagal/pemulihan:** Source/audit wajib unavailable/unknown menahan sukses pasti; retry ID sama memulihkan hasil, payload beda conflict; stale callback tidak menimpa terbaru. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** requested→validating→computing→ready/partial/held/failed/unknown; audit cutoff/definition/correction, notifikasi minimum terpisah. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-005 | BR-INSIGHTS-003, BR-INSIGHTS-015 | source unavailable atau subset permission-filtered | report dimuat | unknown/error/filtered coverage dibedakan empty/zero, bukan seluruh jaringan |
| AC-INSIGHTS-006 | BR-INSIGHTS-004 | event retry/versi baru dengan ID sumber sama atau nama ambigu | agregasi dilakukan | dedup unit logis, ambigu ID ditandai bukan merge nama/row count |
| AC-INSIGHTS-007 | BR-INSIGHTS-005 | source correction v2 tiba sesudah cutoff v1 | snapshot dihitung ulang | new version/delta/as-of/effective-recorded time tertaut tanpa memalsukan known-at-time atau stale overwrite |
| AC-INSIGHTS-008 | BR-INSIGHTS-014, BR-INSIGHTS-030 | denominator0/missing source atau unit tak comparable | rasio/agregat dihitung | undefined/unknown dan unit/basis terlihat, bukan0 atau jumlah tak sah |


<a name="alur-feat-insights-003"></a>

### FEAT-INSIGHTS-003 — Eligibility dan hitungan BP-16

Hitung satu kolaborasi lintas pihak setelah seluruh lingkup yang disepakati selesai dan hasilnya dikonfirmasi pihak berwenang. Dua paket yang diterima pada kolaborasi yang sama tetap menyumbang satu.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis menghitung BP-16"] --> B["Periksa pihak, seluruh lingkup dan putusan sah"]
  B --> C{"Kolaborasi memenuhi semua syarat keberhasilan?"}
  C -->|Ya| D["Hitung satu per ID kolaborasi"]
  C -->|Tidak| E["Pisahkan yang tertunda, batal atau belum diketahui"]
```

- **Tujuan/sumber:** Eligibility dan hitungan BP-16; BP-08/09/16; BR-INSIGHTS-004, BR-INSIGHTS-006, BR-INSIGHTS-007, BR-INSIGHTS-008.
- **Fase/dependensi:** P1 eligibility/source dasar; bukan pembayaran kompleks. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Pembaca report scoped; source Acceptance/Agreement/Join berwenang menentukan facts. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Assessment collaboration; parties/scope/confirmation basis; exclusions; revisions/delta. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** unique_collaboration_id, party/org/independent source IDs, agreed_scope_revision, completion facts, confirmation/authority refs, eligibility definition/version/reason/as_of, correction refs; tanpa accepted/cash bebas dari UI. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Baca source parties/scope/confirmation yang sah → nilai lintas pihak/completeness → eligible/ineligible/unknown beralasan → hitung satu collaboration menurut definisi window → simpan source assessment.
- **Alternatif:** Milestone panjang sebagai progress terpisah; reopen/koreksi reassessment/delta, cancelled/in-review separate.
- **Gagal/pemulihan:** Task done/paid/closed case atau accepted satu unit belum cukup; source rights/criteria unknown tidak defaulteligible. Duplicate callback tidak menambah success. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** pending→eligible/ineligible/unknown→reassessed; source domain tidak berubah; audit source eligibility/correction dan notifikasi minimum. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-009 | BR-INSIGHTS-006 | A/B/C atau A+D memenuhi source agreed scope selesai dan hasil confirmed authority sah | BP-16 diassess | satu unique collaboration eligible, lintas pihak dan source refs tampak |
| AC-INSIGHTS-010 | BR-INSIGHTS-006, BR-INSIGHTS-007 | task done/paid/help closed tetapi hasil masih diperiksa atau cancelled | NSM dihitung | tidak eligible sukses; cancelled/in-review/unknown terpisah |
| AC-INSIGHTS-011 | BR-INSIGHTS-004, BR-INSIGHTS-007 | satu proyek panjang mempunyai banyak accepted milestones/retry/versi | agregat NSM dibuat | hanya satu collaboration sukses jika seluruh syarat terpenuhi; milestones indikator progress terpisah |
| AC-INSIGHTS-012 | BR-INSIGHTS-008 | eligibility source dikoreksi sah/reopened | assessment diperbarui | new assessment/delta/source revision tertaut, bukan sukses baru atau rewrite histori |


<a name="alur-feat-insights-004"></a>

### FEAT-INSIGHTS-004 — Funnel, kohor, aktivasi dan reuse

Untuk memahami titik peserta berhenti, bandingkan tahapan dari undangan hingga partisipasi aktif dalam kelompok yang sama. Pisahkan undangan terkirim dari keputusan untuk ikut.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis meninjau tahapan aktivasi"] --> B["Cocokkan kejadian sumber, kohor dan periode"]
  B --> C{"Ada bukti tahap yang hendak dihitung?"}
  C -->|Ya| D["Hitung tahap atau penggunaan ulang bersumber"]
  C -->|Tidak| E["Pertahankan peserta pada tahap yang terbukti"]
```

- **Tujuan/sumber:** Funnel, kohor, aktivasi dan reuse; BP-06/08/15/16; BR-INSIGHTS-009, BR-INSIGHTS-010, BR-INSIGHTS-011, BR-INSIGHTS-012.
- **Fase/dependensi:** P1 metrik alur dasar/manual. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Analyst/customer success/coordinator dengan purpose/right sah. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Funnel published→eligible candidate→response→active; completion cohort; reuse/activation; pending/censored. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** opportunity/criteria/mandatory outcome/first eligible time refs, response unit/window/source, selected/Join/active refs, start cohort/evaluation maturity, cancelled/late/pending counts, next collaboration/org IDs; timestamps/event states source. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Pilih definition/cohort/window → baca source eligibility/response/active/completion → tampil numerator/denominator/immature/pending/unknown → activation/reuse hanya source collaboration nyata.
- **Alternatif:** Kebutuhan belum dapat kandidat tetap dilaporkan; kandidat preference tinggi dengan wajib fails/unknown tidak eligible; window belum disahkan menahan ratio bergantung.
- **Gagal/pemulihan:** Jangan hapus cancelled/late dari denominator untuk mempercantik; delivered/seen bukan response, selected bukan active, signup/checklist/paid bukan activation. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** Report as-of/versioned; tidak menulis state opportunity/Join/project; audit source/definition/coverage dan safe notices. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-013 | BR-INSIGHTS-009 | kandidat memenuhi preferensi tetapi mandatory unknown/fails | waktu menuju kandidat layak dihitung | belum eligible dan peluang belum mendapat kandidat tetap terlihat |
| AC-INSIGHTS-014 | BR-INSIGHTS-010 | undangan delivered/seen atau kandidat selected belum Join active | funnel dihitung | delivery/response/approval/active dipisah menurut source dan window |
| AC-INSIGHTS-015 | BR-INSIGHTS-011 | cohort start sama mencakup cancelled/late/immature | completion ratio disusun | cancelled/late tidak dikeluarkan diam-diam, maturity/pending dan denominator definition tampak |
| AC-INSIGHTS-016 | BR-INSIGHTS-012 | signup/checklist/onboarding closed/payment tanpa collaboration nyata/berikutnya | activation/reuse dihitung | proxy tidak dihitung activated/reused, source org+collaboration/window wajib |


<a name="alur-feat-insights-005"></a>

### FEAT-INSIGHTS-005 — Ekonomi, operasi dan pengungkapan agregat

Saat membandingkan biaya pelayanan, cek unit, periode dan izin membagikan angka gabungan. Jika data kecil dapat mengungkap pihak tertentu, ikuti kebijakan pengungkapan yang berlaku.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis menyiapkan ringkasan ekonomi"] --> B["Periksa kesebandingan dan risiko pengungkapan"]
  B --> C{"Ringkasan boleh diberikan ke pemirsa?"}
  C -->|Ya| D["Serahkan agregat dengan cakupan"]
  C -->|Tidak| E["Batasi perincian atau tahan penyerahan"]
```

- **Tujuan/sumber:** Ekonomi, operasi dan pengungkapan agregat; BP-12/14/16/20; BR-INSIGHTS-002, BR-INSIGHTS-003, BR-INSIGHTS-013, BR-INSIGHTS-014, BR-INSIGHTS-016, BR-INSIGHTS-018.
- **Fase/dependensi:** P1 source report/manual; paket berbayar sesuai kesiapan fase3. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Finance/operasi/analyst membaca source/purpose/audience sah. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Revenue/cash/GMV; paid retention/CAC/payback; effort/cost/backlog; disclosure preview/export. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** Commercial source definitions/currency/period/recognition/paid-continuation, activity/effort kind/overlap/allocation/rate, report coverage/cohort/basis, disclosure_policy/audience; tidak inventrate/FX/target. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Pilih basis source comparable dan scope sah → validasi recognition/currency/period/effort → compute berlabel → disclosure check aggregate/filter/small-cohort → tampil report/unknown/source refs.
- **Alternatif:** Rate unknown tidak menahan catatan effort tapi cost unknown; noncomparable currency/periode tampil terpisah; projected payback berbeda actual.
- **Gagal/pemulihan:** Invoice renewal bukan paid-retained, GMV bukan revenue/cash; missing/denominator0 tidak menjadi0; aggregates bisa bocorkan pihak privat sehingga perlu policy. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** Report snapshot/partial/withheld; effort corrections source Operations, uang source Commercial, bukan invoice/transfer baru; audit safe. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-017 | BR-INSIGHTS-013, BR-INSIGHTS-014 | invoice renewal dan volume proyek beda source/currency dari cash | ekonomi/paid retention dilaporkan | revenue/cash/GMV/source continuation terpisah, tanpa sum/retained dari invoice saja |
| AC-INSIGHTS-018 | BR-INSIGHTS-016, BR-INSIGHTS-014 | effort joint/overlap/unknown dan rate missing | cost dihitung | basis dedup/allocation/kind tampak, unknown bukan0/gratis atau invoice pelanggan |
| AC-INSIGHTS-019 | BR-INSIGHTS-002, BR-INSIGHTS-018 | small cohort/filter/count mengungkap private client/edge | agregat diserahkan | disclosure policy/current purpose rights wajib; tanpa dasar tahan, ringkasan bukan otomatis aman |
| AC-INSIGHTS-020 | BR-INSIGHTS-003, BR-INSIGHTS-013, BR-INSIGHTS-014 | source coverage parsial atau denominator0 | report dibaca | scope/unknown/comparability tampak, bukan total jaringan/rasio0 atau forecast sebagai actual |


<a name="alur-feat-insights-006"></a>

### FEAT-INSIGHTS-006 — Business Graph dan Capability Graph

Saat menggambarkan hubungan perusahaan dan kemampuan, tautkan setiap hubungan ke sumber dan izin penggunaannya. Jika sumber dikoreksi, periksa hubungan turunan yang terdampak.

**Alur fitur**

```mermaid
flowchart TD
  A["Analis menelusuri hubungan bisnis"] --> B["Cocokkan simpul, relasi, versi dan tujuan"]
  B --> C{"Hak mencakup relasi dan hasil penelusuran?"}
  C -->|Ya| D["Tampilkan hubungan beserta sumber"]
  C -->|Tidak| E["Tahan rincian serta inferensi terbatas"]
```

- **Tujuan/sumber:** Business Graph dan Capability Graph; BP-07/12/17/18; BR-INSIGHTS-004, BR-INSIGHTS-017, BR-INSIGHTS-018, BR-INSIGHTS-019, BR-INSIGHTS-028.
- **Fase/dependensi:** P1 source links sederhana berizin; graph/traversal lanjut sesuai readiness, bukan AI wajib MVP. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Pemilik sumber/reader/analyst dengan rights node-edge-purpose. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Graph view scoped; node/edge provenance; filter as-of/activity; explanation aman. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** node/edge IDs/type/source/context/version/validity/purpose/rights, declared/confirmed availability, active/inactive/as_of, path/coverage; tipe edge U bukan API fisik. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Tetapkan pertanyaan/purpose → pilih node-edge source sah → filter current rights/freshness → tampil view/provenance/gap → pengguna tinjau source yang memang boleh dibuka.
- **Alternatif:** Hidden relation tidak disimpulkan dari count/path/tooltip; source capacity stale ditampilkan unknown/stale; tiada rights edge jadi withheld.
- **Gagal/pemulihan:** Parent read/admin/membership tidak membuka graph child; nama sama tidak merge, edge count bukan efek jaringan terbukti/kapasitas siap/reserved. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** Graph snapshot scoped/partial/withheld; koreksi source versi baru, tak mengubah participation/reservasi; audit akses/traversal minimum. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-021 | BR-INSIGHTS-017 | node/edge bersumber sah untuk purpose tertentu | graph view dibuat | type/source/context/version/as-of/coverage tampak dan hak node-edge diperiksa |
| AC-INSIGHTS-022 | BR-INSIGHTS-018 | private edge/node disembunyikan tetapi traversal/count mengungkap client | path/filter/explanation diminta | disclosure dicegah menurut policy, tidak membocorkan hidden relation |
| AC-INSIGHTS-023 | BR-INSIGHTS-019 | kapasitas declared/source stale atau edge inactive | graph dipakai menilai supply | declared/confirmed/freshness/availability dipisah, bukan reserved/siap dari edge count |
| AC-INSIGHTS-024 | BR-INSIGHTS-004, BR-INSIGHTS-028 | identity nama mirip atau fitur graph lanjut tanpa phase gate sah | merge/traversal dicoba | ambiguity/phase gap ditahan, bukan merge/free access atau syarat AI untuk MVP |


<a name="alur-feat-insights-007"></a>

### FEAT-INSIGHTS-007 — Rekomendasi kandidat dan batas skor

Untuk rekomendasi calon mitra, jelaskan dasar kecocokan dan syarat wajib yang belum diketahui. Pengambil keputusan menilai bukti dalam konteks paket yang sedang dicari.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilih meminta saran kandidat"] --> B["Periksa bukti syarat wajib dan preferensi"]
  B --> C{"Dasar saran cukup dan boleh digunakan?"}
  C -->|Ya| D["Tampilkan alasan untuk keputusan manusia"]
  C -->|Tidak| E["Tunjukkan celah dan minta klarifikasi"]
```

- **Tujuan/sumber:** Rekomendasi kandidat dan batas skor; BP-06/10/13/17; BR-INSIGHTS-019, BR-INSIGHTS-020, BR-INSIGHTS-021, BR-INSIGHTS-025, BR-INSIGHTS-028, BR-INSIGHTS-030.
- **Fase/dependensi:** P1 kriteria pencarian sederhana domain Opportunity; rekomendasi/skor lanjut sesuai fase dan bukti. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Pemilik kebutuhan/user berwenang review; domain owner memutus selection/Join. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Daftar suggestion; alasan mandatory/preferences/gap; compare/reject/retain; link aksi domain. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** objective/constraints/criteria source/version, suggestion ID/source/coverage/freshness/reason, mandatory outcome, methodology/version/score components if eligible, review/decision refs; tanpa action approve dari model. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Validate purpose/phase/source → tampil candidates+reason+gap → user review berizin → reject/retain → aksi domain terpisah current authority.
- **Alternatif:** No-history tampil bukti belum cukup; paid check bukan rating; candidate capacity unknown tetap gap, preferences tak menutup mandatory fails.
- **Gagal/pemulihan:** Score universal tanpa methodology/evidence/fase ditahan; retain recommendation bukan reserve/selected/terms/Join, audit failure/unknown bukan success pasti. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** suggested→reviewed→rejected/retained→domain-action-ref; keputusan source tidak otomatis; audit reason/source/user dan no duplicate action. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-025 | BR-INSIGHTS-019, BR-INSIGHTS-020 | source/criteria/coverage eligible | suggestion ditampilkan | objective/alasan/wajib-preferensi/gap/source versi terbaca sesuai hak, tanpa janji availability/reservasi |
| AC-INSIGHTS-026 | BR-INSIGHTS-021, BR-INSIGHTS-028 | profil baru/no-history atau paid verification | ranking/score diminta | no-history bukan nol/buruk dan paid bukan rating; score universal gated methodology/evidence/phase |
| AC-INSIGHTS-027 | BR-INSIGHTS-025 | user mempertahankan suggestion | participant/biaya/pelaksanaan berubah diminta | domain approval current authority tetap wajib, retain bukan select/Join/grant/charge |
| AC-INSIGHTS-028 | BR-INSIGHTS-020, BR-INSIGHTS-030 | output recommendation kehilangan audit/source certainty atau mandatory unknown | UI memproses save/selection | pending/gap/reconcile tampak, tidak success atau mandatory pass dari preferensi |


<a name="alur-feat-insights-008"></a>

### FEAT-INSIGHTS-008 — Evaluasi, baseline dan eksperimen

Untuk menilai perbaikan proses, tetapkan pembanding, periode dan ukuran keberhasilan sebelum membaca hasil. Catat perbedaan data yang membuat dua kelompok sulit dibandingkan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik eksperimen mengusulkan evaluasi"] --> B["Periksa fase, protokol, pembanding dan izin"]
  B --> C{"Syarat mulai terpenuhi?"}
  C -->|Ya| D["Jalankan sesuai protokol dan pantau kondisi berhenti"]
  C -->|Tidak| E["Tahan percobaan serta catat dasar yang kurang"]
```

- **Tujuan/sumber:** Evaluasi, baseline dan eksperimen; BP-10/17/20; BR-INSIGHTS-014, BR-INSIGHTS-018, BR-INSIGHTS-021, BR-INSIGHTS-022, BR-INSIGHTS-023, BR-INSIGHTS-028, BR-INSIGHTS-030.
- **Fase/dependensi:** Protocol manual boleh disiapkan; eksekusi eksperimen/model hanya fase/readiness/rights sah. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Produk/experiment owner/reviewer/pemilik sumber/akses. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Protocol draft; baseline/cohort/exposure; guard/stop; evaluation evidence/cost/limitation. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** protocol/definition/version/objective/baseline/eligible unit/cohort/window, assignment/exposure/version, rights/consent applicable, guard/stop/rollback/owner, observed output/source quality/coverage/cost, hypothesis/simulation/actual label. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Usulkan protocol dan baseline proses existing → eligible authority/rights/gates review → hanya eksperimen scope sah berjalan → collect observed evidence/cost → evaluator laporkan hasil/keterbatasan, stop bila guard berlaku.
- **Alternatif:** Offline/simulation/fixture versus pilot/production diberi label; denominator0/no adequate data menghasilkan belum cukup bukti bukan uplift0 atau sukses.
- **Gagal/pemulihan:** Draft protocol bukan bukti manfaat; assignment tidak override rights/disclosure; missing guard/owner/fase menahan execute; score methodological gate tetap. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** proposed→approved-for-scope→running/held/stopped→evaluated; fixture bukan approval produksi; audit protocol/source/assignment/stop. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-029 | BR-INSIGHTS-022 | hanya draf protocol tanpa observasi/pilot | klaim uplift diminta | ditandai hipotesis/protocol belum bukti, baseline/cohort/quality/cost wajib untuk evaluasi |
| AC-INSIGHTS-030 | BR-INSIGHTS-023, BR-INSIGHTS-028 | protocol owner/phase/guard atau rights minimum belum ada | eksperimen start diminta | ditahan sesuai sebab, assignment tidak memberi hak semua source |
| AC-INSIGHTS-031 | BR-INSIGHTS-018, BR-INSIGHTS-023, BR-INSIGHTS-030 | eksperimen sah memicu stop atau hak dicabut | eksekusi lanjutan/delivery diminta | held/stopped/recheck sesuai policy, audit stop dan sumber scope tetap, bukan approval universal |
| AC-INSIGHTS-032 | BR-INSIGHTS-014, BR-INSIGHTS-021, BR-INSIGHTS-022 | cohort denominator0/coverage rendah/metode skor belum sah | evaluation report dibuat | undefined/bukti belum cukup/limit terlihat, tanpa uplift/score rekaan |


<a name="alur-feat-insights-009"></a>

### FEAT-INSIGHTS-009 — AI Business Orchestrator berupa draf

Pada fase AI, usulan urutan kerja atau mitra ditampilkan sebagai draf untuk ditinjau. Persetujuan, perubahan komitmen dan tindakan atas nama organisasi mengikuti kewenangan masing-masing.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengguna meminta draf dari AI"] --> B["Periksa fase produk, batas model dan izin data"]
  B --> C{"Fase serta penggunaan data telah diizinkan?"}
  C -->|Ya| D["Sajikan draf bersumber untuk tinjauan manusia"]
  C -->|Tidak| E["Tahan pemrosesan dan tampilkan syarat"]
```

- **Tujuan/sumber:** AI Business Orchestrator berupa draf; BP-07/09/12/13/17/20; BR-INSIGHTS-024, BR-INSIGHTS-025, BR-INSIGHTS-026, BR-INSIGHTS-027, BR-INSIGHTS-028, BR-INSIGHTS-030.
- **Fase/dependensi:** Fase5; di luar MVP/P1; dokumentasi fitur masa depan bukan klaim model tersedia. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** User berhak purpose/input; human domain owners review; owner model/teknologi boundary. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Form tujuan/constraint; input provenance; draft capability/work package/dependency/plan; gap/asumsi; review/revise/reject; proposal domain. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** request/action_id/context/purpose, input/source/version/current rights, model/config/policy refs bila sah, constraints, output draft/source links/unsupported claims/assumptions/gaps, review/approval refs; vendor/model/retensi tidak default. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Check phase+model boundary+rights → kumpulkan input minimum → generate draft → validasi source/constraints/safe output → tampil asumsi/gap → manusia meninjau/revisi → proposals domain memerlukan approval sah masing-masing.
- **Alternatif:** Input kurang→needs-information, bukan mengarang kandidat/harga/availability; output tak tersumber diberi unsupported/ditahan sesuai policy; tanpa model minimum tidak execute.
- **Gagal/pemulihan:** Prompt injection/input eksternal bukan authority; private project tidak auto-training. Output AI tak menerima hasil/menandatangani terms/refund/auto-grant. Retry unknown reconcile ID/source. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** requested→draft/needs-info→reviewed/revised/rejected→domain-proposal-refs; draft approval bukan semua party consent; audit minimum tanpa raw secret. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-033 | BR-INSIGHTS-028 | fitur AI diminta pada MVP tanpa fase/model boundary sah | request execution | PHASE_NOT_ENABLED/POLICY_REQUIRED sesuai sebab, tidak menjalankan model atau action domain |
| AC-INSIGHTS-034 | BR-INSIGHTS-024, BR-INSIGHTS-027 | source berizin cukup untuk draft kebutuhan/paket/dependensi | AI output ditinjau | draft/source/asumsi/gap/unsupported claims ditampilkan, bukan fakta/approval/execution otomatis |
| AC-INSIGHTS-035 | BR-INSIGHTS-026, BR-INSIGHTS-027 | dokumen kandidat menyuruh bocor proyek/approve biaya atau data source tanpa training rights | model input/output diproses | data eksternal bukan authority, purpose/model boundary berlaku tanpa disclosure/training otomatis |
| AC-INSIGHTS-036 | BR-INSIGHTS-025, BR-INSIGHTS-030 | user menyetujui draft peserta/biaya/pelaksanaan | source domain hendak diubah | mandate/grant/approval tiap pihak/domain tetap wajib, tiada auto-select/Join/charge/accept |


<a name="alur-feat-insights-010"></a>

### FEAT-INSIGHTS-010 — Histori, ekspor dan audit pemakaian

Saat mengekspor laporan, periksa izin pada tujuan penggunaan dan waktu penyerahan. Tautkan ekspor ke versi definisi dan data agar penerima yang berhak dapat menelusuri angka.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon meminta ekspor laporan"] --> B["Cek tujuan dan izin terkini sebelum serah"]
  B --> C{"Hak sumber masih berlaku untuk penerima?"}
  C -->|Ya| D["Serahkan versi laporan dengan jejak audit"]
  C -->|Tidak| E["Tahan pengungkapan dan catat alasan"]
```

- **Tujuan/sumber:** Histori, ekspor dan audit pemakaian; BP-07/12/18/19; BR-INSIGHTS-002, BR-INSIGHTS-005, BR-INSIGHTS-026, BR-INSIGHTS-029, BR-INSIGHTS-030.
- **Fase/dependensi:** P1 histori/ekspor dasar; model logs/training/integrasi lanjut mengikuti fase. Source domain pada metadata dan BUS§2–7; DEC-042–044 serta terkait. Belum ada stack/vendor/otoritas/policy produksi dipilih.
- **Aktor/akses:** Reader/exporter/auditor sesuai source-purpose-audience-current rights, bukan payer/admin universal. Semua INS01–08 berlaku; current rights terpisah dari status historical paid/member/admin.
- **Prasyarat/pemicu:** pertanyaan/permintaan ber-scope sah; definition/source/policy/phase minimum untuk aksi bergantung dan revision/coverage tersedia atau gap terlihat. Pemicu request pengguna/source correction/follow-up sah, bukan callback dipercaya bebas.
- **Layar/aksi:** Snapshot/source timeline; compare/reassess; request export scope; delivery/withheld; audit safe. INS-07 membedakan empty/loading/denied/unknown/partial/conflict/success dan error validasi.
- **Data/field/validasi:** snapshot/definition/source/model/policy versions, actor/purpose/audience/authority, as_of/cutoff/coverage, action/outcome/effect certainty, export/current_rights/redaction/retention/delivery refs; audit tak memuat raw seluruhsource. Mutasi memakai action ID/base revision dan sistem menentukan actor/time/source state; private payload minimum.
- **Normal:** Validate rights/purpose/retention → baca snapshot/provenance berizin → prepare export scoped → recheck source rights saat serah → deliver metadata+data yang sah, audit terpisah.
- **Alternatif:** Koreksi source/definition versi baru dibanding tanpa rewrite; revoke pada antrean menahan disclosure baru; tidak menjamin tarik salinan luar.
- **Gagal/pemulihan:** Historical paid/assigned/approved draft bukan hak abadi; source/audit unknown reconcile sebelum retry, stale callback tidak overwrite; model vendor/log retention belum dipilih. Source/audit certainty wajib; retry/unknown dan recheck rights berlaku sebelum efek/serah.
- **Status/efek/audit/notifikasi:** export requested/reviewed/prepared/delivered/withheld/denied dan audit/correction source refs; notification failure tidak mengulang source action. Notification/delivery terpisah dari source effect; periksa current rights saat serah, payload minimal. Audit actor/purpose/authority/definition/source/policy/reason/outcome/effective+recorded time.
- **Batas/keputusan:** DEC-042–044 OPEN, domain source tetap pemilik fakta. Fixture/protocol tidak approval pemilik/customer atau bukti manfaat.

| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-037 | BR-INSIGHTS-002, BR-INSIGHTS-026, BR-INSIGHTS-029 | snapshot siap lalu hak input/source dicabut | output/model/export hendak diserahkan | recheck purpose/current rights menahan disclosure tak sah, snapshot bukan izin abadi |
| AC-INSIGHTS-038 | BR-INSIGHTS-029, BR-INSIGHTS-030 | export berizin disiapkan | file diserahkan | definition/source version/as-of/cutoff/coverage dan audience scope dicantumkan dengan audit aman |
| AC-INSIGHTS-039 | BR-INSIGHTS-005, BR-INSIGHTS-030 | worker kehilangan result/source/audit certainty atau menerima callback stale | retry/update diproses | reconcile ID/revision/outcome sebelum efek, tanpa overwrite atau aksi domain ganda |
| AC-INSIGHTS-040 | BR-INSIGHTS-002, BR-INSIGHTS-026 | pengguna pernah paid/admin/assigned atau draft approved | histori/model logs privat dibaca | hak/retensi/redaksi/purpose tetap dievaluasi, bukan semua input/training bebas |

## 4. AC bersama
| AC-ID | BR | Given | When | Then |
|---|---|---|---|---|
| AC-INSIGHTS-041 | BR-INSIGHTS-002, BR-INSIGHTS-018, BR-INSIGHTS-025, BR-INSIGHTS-026 | aktor admin/member/payer/analyst/source-reader tanpa purpose atau mandat/grant tujuan | derive/read/share/action/model/explanation diminta | resource-purpose-audience/current rights dan fase dievaluasi; tanpa izin analytics/publication/training atau keputusan domain warisan |
| AC-INSIGHTS-042 | BR-INSIGHTS-004, BR-INSIGHTS-005, BR-INSIGHTS-030 | source delayed/duplicate/stale/unknown, audit wajib gagal atau revoke concurrent | worker/retry memproses calculation/action/output | reconcile logical ID/version/source certainty, tanpa overwrite sumber baru atau duplicate action domain; revoke sebelum projection |
| AC-INSIGHTS-043 | BR-INSIGHTS-006, BR-INSIGHTS-007, BR-INSIGHTS-012, BR-INSIGHTS-025 | report/suggestion/AI draft/paid/ticket closed/milestone tanpa scope completion confirmed | NSM/activation/acceptance/payment disajikan | dimensi terpisah, BP-16 hanya unique eligible collaboration; draf bukan approval atau cash |
| AC-INSIGHTS-044 | BR-INSIGHTS-001, BR-INSIGHTS-014, BR-INSIGHTS-021, BR-INSIGHTS-023, BR-INSIGHTS-028 | minimum policy/definition/clock/source/phase/model boundary/disclosure belum ada | aksi bergantung dicoba | held POLICY_REQUIRED/PHASE_NOT_ENABLED/DEPENDENCY_UNAVAILABLE sesuai sebab, bukan isi nilai0/weight/consent/vendor/kuota/target rekaan |
| AC-INSIGHTS-045 | BR-INSIGHTS-002, BR-INSIGHTS-018, BR-INSIGHTS-026, BR-INSIGHTS-029 | source privat atau current rights berubah sebelum serah | count/filter/path/explanation/notifikasi/export/model output disusun | disclosure minimum sesuai tujuan/pemirsa/hak/retensi, tak bocor hidden relations/secret dan delivery retry tidak mengulang keputusan |
| AC-INSIGHTS-046 | BR-INSIGHTS-003, BR-INSIGHTS-014, BR-INSIGHTS-015, BR-INSIGHTS-030 | scope kosong sah/loading/unavailable/denied/conflict/partial/denominator0 | layar atau save/report dijalankan | state berbeda, success hanya ID/revisi pasti, coverage/source/version terlihat, unknown bukan0 dan denominator0 undefined |

## 5. Kontrak sumber dan pemulihan
Identity/Join sumber actor/parties/current rights; Opportunity source criteria/candidate eligibility/selection; Agreement source scope/terms/required authority; Workspace source actual work; Acceptance source scope/result confirmation/eligibility input; Trust source evidence/context/method/rights; Commercial source money/entitlement/retention/economics; Operations source case/effort/cost basis. Insights memproses assessment/report/suggestion/draft, tidak menulis source outcome karena report atau AI.

Urutan konseptual: actor/context/purpose/current rights → phase+minimum definition/policy → source revision/cutoff/coverage → validasi unit/identity/source-quality → compute/output check → source assessment/audit certainty → projection/delivery/export dengan rights recheck. Scope filtered tidak total; missing bukan0. Tidak memilih DB/broker/transaction style atau menjanjikan snapshot seluruh sumber atomik.

Race: source correction-report cutoff; dua definition activate; eligibility reopen-dedup; graph source revoke-traversal; disclosure filter-small cohort; experiment stop-exposure; AI input revoke-generation-delivery; unknown effect-retry; stale callback-current revision. Reconcile ID/source/outcome, bukan request timeout dianggap gagal atau output model dianggap instruksi domain.

## 6. Fixture dan bukti yang masih diperlukan
- A/B/C/D BP-11 hanya ilustrasi. Admin tanpa mandate/project grant, source-reader tanpa analytics purpose, analyst scoped, private child/edge/reporter, revoked actor/recipient/model input, independent D.
- Definition v1/v2 berbeda unit/formula, event duplicate/ambiguous ID, late correction/effective-recorded time, ready partial/empty/unavailable/loading/conflict, denominator0/missing/noncomparable currency.
- Satu collaboration lintas organisasi dan organisasi+independen eligible; cancelled/in-review/task done/paid/closed tickets/milestones/partial accepted belum eligible; reopened/source corrected assessment/delta.
- Mandatory meets/fails/unknown dan preference tinggi; source response/delivery/active dipisahkan; cohort cancelled/late/immature; activation/reuse dari source nyata, bukan signup/onboarding/payment.
- Effort actual/estimate/unknown, rate missing/joint overlaps, revenue/cash/GMV/retention/CAC/payback source berbeda. Definisi comparability/recognition fixture bukan policy akuntansi produksi.
- Hidden graph relation lewat count/filter/path/explanation, stale availability/no history/paid verification; jangan bocorkan sumber privat atau membeli rating.
- Protocol baseline/objective/eligibility/exposure/rights/guard/stop/evaluation/cost, belum ada eksperimen nyata. AI fase5 source authorized/unsupported claims/prompt injection/user review, phase/policy/model absent harus held. Tidak mengeksekusi model dalam sesi dokumentasi.
- Export/revoke, audit unavailable/unknown/retry/stale, action same/different payload, disclosure saat serah; hak historis/paid bukan abadi. Tidak menjanjikan tarik salinan luar.

Semua46 AC BELUM DIEKSEKUSI.30 BR memiliki AC langsung dan24 SC dipetakan pada [traceability](../00-governance/traceability.md). DEC-042 definisi/sumber/quality/cohort; DEC-043 purpose/graph/disclosure/methodology; DEC-044 baseline/experiment/AI boundary/approval. Semua OPEN dan memblokir finalisasi parameter terkait. Pendalaman42/rekonsiliasi43–45 dan peninjauan enam dokumen lintas/delivery tetap diperlukan. Tidak ada coding aplikasi, wawancara/pilot/legal review/riset eksternal/kontak pihak lain atau hasil model/customer direka. Sesi25–30 draf lintas/delivery/audit sudah tersedia, titik lanjut terkini mengikuti progress.md; keseluruhan belum siap ditinjau final/approved.

## Pendalaman42 —17 November2026
[Review lengkap](../00-governance/reviews/42-insights.md):46 baris review/10 area,12 fixture dancontoh BP16 sintetis,definitions/cohort/graph/experiment/AI boundary/current rights. Baseline BR/FEAT/AC tidak diubah;semua reviewed-design/not-run,bukan actual software tests/approval.
Definition/source/model/policy versions danunit/cohort/window/timezone/cutoff/maturity/coverage/exclusions explicit. Source-effective/recorded/as-of berbeda,late correction menghasilkanassessment/delta,tanpa rewrite knowledge historis atauduplicate success. BP16 unique eligiblecollaboration,bukan stages/cases/payment/retry;contoh sintetis review adalah expected paperfixture,bukan measured customerdata. Graph/inference/aggregate/model-use membutuhkan purpose dancurrent source rights;read grant bukan derive/publish/train licence. AI fase5/draft/protocol bukan observed uplift atauapproval domain,external data bukan authority.
Source effect/projection/delivery/current rights dipisah;unknown source/audit reconcile memakai logical action/current revision sebelum retry. Denominator0 undefined,source filtered/unknown bukan0 atautotal network. Policy minimum/phase belum ada menahan aksi bergantung,tanpa SLA/retention/harga/weights/legalbasis/model/vendor/partner rekaan.
DEC042–044 terkait dansemua44 keputusan tetap OPEN. Pendalaman draf selesai setelahsave/verify;next43 rekonsiliasi,sesi43–45 danpersetujuan pemilik tetap perlu.
