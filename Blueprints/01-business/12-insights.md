# BUS-INSIGHTS — Metrik, graph, rekomendasi dan intelijen

## Contoh alur bisnis

Satu kolaborasi A dan B memiliki dua paket wajib. Paket pertama telah diterima dan paket kedua masih diperiksa ketika laporan dibuat.

**Langkah kerja.** Analis menetapkan periode dan versi data, lalu mencocokkan ruang lingkup yang disepakati dengan putusan hasil. Setelah kedua paket tuntas, periksa kembali persyaratan BP-16 pada tingkat kolaborasi.

**Hasil yang diperiksa.** Paket pertama tercatat sebagai kemajuan. Ketika seluruh syarat terpenuhi, hitung kolaborasi sekali. Simpan dasar perhitungan agar koreksi kemudian dapat ditelusuri.

Contoh ini menggunakan pihak fiktif. Untuk melihat tindakan pengguna, aturan akses dan contoh uji, baca [spesifikasi fitur modul ini](../02-features/12-insights.md).

| Metadata | Nilai |
|---|---|
| Status | review-ready sebagai draf bisnis; belum approved/diuji/divalidasi pelanggan |
| Tanggal |17 November2026 WIB, kelanjutan manual |
| Snapshot main |41219ff2774da7533bf1d7e868d610cf7477c125 |
| Blueprint blob |430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) utama BP-07/16/17/18; BP-02/06/08/09/10/12/13/14/15/19/20 terkait |
| Dependensi |[Acceptance](07-acceptance.md), [Trust](09-trust.md), [Commercial](10-commercial.md), [Operations](11-platform-operations.md), sumber Identity–Orchestration |
| Isi |30 BR/24 skenario bisnis; fitur terpisah pada [SPEC](../02-features/12-insights.md) |
| Fase |MVP/P1 metrik dasar/manual; graph/analitik/pencocokan bertahap; AI fase5, skor universal dan pembayaran kompleks lanjutan |
| Keputusan |DEC-042–044 serta DEC-007/008/009/014–018/026/029/032/035/038/041 OPEN; [register](../00-governance/decisions.md) |

## 1. Tujuan dan batas
Membantu pelanggan dan pemilik platform mengambil keputusan dari sumber yang sah, definisi yang dapat dijelaskan, dan informasi tentang data yang belum cukup. Metrik menilai alur kolaborasi/biaya/mutu, graph menghubungkan informasi yang relevan, rekomendasi menawarkan pilihan, AI jangka panjang membantu menyusun rencana. Semuanya mendukung keputusan berwenang, bukan mengganti sumber atau persetujuan domain.

**B**=arah blueprint. **U**=desain turunan: definition registry, snapshot, assessment, field/state/protocol/guard dan rumus definisi operasional. **A**=ilustrasi BP-11, bukan pelanggan atau eksperimen nyata. Blueprint menetapkan NSM, arti aktivasi, prinsip bukti/izin dan fase AI; detail teknis/protocol/threshold/metode/model/vendor belum dipilih. Tidak ada harga/SLA/benchmark/uplift/legalitas/validasi pelanggan diklaim.

Keanggotaan/mandat/grant/entitlement berbeda; task done/accepted/paid/closed berbeda. Evidence confirmation bukan consent training/publikasi. Report/candidate recommendation/AI draft bukan selected/Join/terms effective/execution/payment. Tidak mengubah blueprint atau melaksanakan eksperimen/charge/model call pada data pelanggan.

## 2. Aktor, input-output dan kewenangan
| Aktor | Peran | Batas |
|---|---|---|
| Pemilik metrik/produk | Usulkan tujuan/definisi/pemilik/versi dan gate evaluasi | Tidak mengesahkan data rights atau mengubah source outcome |
| Koordinator/pemilik kebutuhan | Baca laporan scoped, tinjau kandidat/rencana dan putus domain jika berwenang | Admin/payer bukan semua source rights; rekomendasi bukan keputusan |
| Penyedia/profesional/pemilik informasi | Sumber kemampuan/bukti dan kendali penggunaan informasi | Klaim pemilik bukan verified; consent berlingkup |
| Analyst/operator | Siapkan report/quality/protocol manual sesuai purpose/access | Tidak melihat seluruh jaringan dari role analyst, tidak menulis accepted/paid |
| Pemilik domain Acceptance/Trust/Commercial/Operations | Konfirmasi source facts/versi/metode/koreksi | Insights tidak mengganti keputusan sumber atau membuat rating dari finance |
| Teknologi/akses | Keandalan pipeline, ordering, disclosure/model boundary | Stack/vendor/engine belum dipilih; source access bukan training license |
| Owner eksperimen/reviewer | Protocol/baseline/guard/stop/outcome evaluasi | Draf protocol bukan bukti peningkatan; konflik dan rights diperiksa |
| Pengguna AI (fase5) | Jelaskan tujuan, tinjau asumsi, terima/tolak draf | Persetujuan draf bukan semua approval pihak yang terdampak |

Input: source facts/events/revisions/current rights, definition version, unit/cohort/window/timezone/cutoff, policy scope/purpose/audience, quality status, optional constraints/baseline/protocol/model configuration yang sah. Unknown input tidak diperlakukan nol, meets, consent atau tersedia. Output: snapshot berlabel/source coverage, eligibility assessment BP-16, funnel/biaya/quality, graph scoped, suggestion+reason+gap, protocol/evaluation atau AI draft berasumsi. State domain tidak berubah karena report dilihat.

## 3. Proses/lifecycle
1. Tetapkan pertanyaan dan owner metrik. Usulkan definisi/unit/formula/cohort/window/inclusions/exclusions; versi dan batas interpretasi eksplisit.
2. Tentukan source/purpose/audience serta rights. Pisahkan sumber tak berlaku, missing, unknown, denied dan unavailable. Minimum policy yang wajib belum ada menahan tindakan bergantung.
3. Ambil source revision/as-of/cutoff dan ID logis. Quality/permission filtering menghasilkan coverage, bukan menjadikan subset total.
4. Hitung metric/eligibility deterministik sesuai definisi; sumber lintas currency/unit/periode perlu basis comparable atau tetap terpisah.
5. Simpan snapshot/source trace/quality/definition. Koreksi source menghasilkan reassessment/snapshot baru/delta dengan provenance.
6. Baca/share/export hanya menurut current rights dan disclosure policy; aggregate/explanation/traversal tidak membocorkan private relation.
7. Rekomendasi eligible phase memuat alasan/syarat/gap/source dan proses review manusia. Proposal bukan reserve/seleksi/kontrak.
8. Untuk AI fase5, draf kebutuhan/paket/dependensi/rencana berasal source berizin; tandai asumsi/gap/unsupported claim. Aksi participant/cost/execution tetap gate domain.
9. Evaluasi rekomendasi/AI versus baseline dengan protocol/bukti nyata. Owner menilai manfaat/biaya/mutu, stop/rollback sesuai policy; belum ada hasil eksperimen dalam dokumentasi ini.

| Objek | Lifecycle U | Pemicu/syarat/efek |
|---|---|---|
| Definition | draft→reviewed→effective→superseded/retired | Owner/policy sah; versi baru tidak rewrite hasil lama |
| Snapshot/job | requested→validating→computing→ready/partial/held/failed/unknown | Rights/source/definition minimum; ready bukan lengkap jika coverage partial |
| Assessment BP-16 | pending→eligible/ineligible/unknown→reassessed | Source unit/scope/parties/result confirmation; koreksi tertaut |
| Graph view | requested→scoped→ready/partial/withheld | Node/edge/purpose/current rights; no implied publication |
| Recommendation | draft/generated→reviewed→rejected/retained→domain-action-ref | Fase/constraints/source; retained bukan auto-select |
| Experiment | proposed→approved-for-fixture/pilot-scope→running/held/stopped→evaluated | Authority/policy/source/rights; fixture approval bukan produksi |
| AI plan | requested→draft/needs-info→reviewed/revised/rejected→domain-proposal-refs | Fase5, output checked, human approval setiap domain |
| Export | requested→reviewed→prepared→delivered/denied/withheld | Hak saat proses+serah; snapshot bukan izin abadi |

Enum final, siapa mengesahkan definisi/model/eksperimen, interval freshness, disclosure threshold, clock dan retensi masih OPEN.

## 4. Aturan bisnis
| BR-ID | Ketentuan/desain turunan dan batas | Sumber | FEAT |
|---|---|---|---|
| BR-INSIGHTS-001 | **Tujuan dan definisi.** Setiap ukuran menyatakan keputusan yang dibantu, metric_definition_id/version, unit, sumber, rumus, inclusions/exclusions, periode/timezone/cutoff, pemilik dan batas interpretasi; perubahan definisi tidak overwrite hasil lama. | BP-16 | 001 |
| BR-INSIGHTS-002 | **Hak penggunaan.** Hak baca proyek tidak otomatis hak analitik/publikasi/graph/training. Evaluasi resource, tujuan, pemirsa, dasar penggunaan, consent bila applicable dan hak terkini tiap derive/read/share. | BP-07/12/18 | 001,005,006,010 |
| BR-INSIGHTS-003 | **Scope dan coverage.** Laporan permission-filtered menyebut scope/coverage; unknown/unavailable/denied berbeda empty/zero. Jangan menyebut seluruh jaringan jika hanya subset berizin. | BP-07/16 | 002,005 |
| BR-INSIGHTS-004 | **Identitas dan dedup.** Gunakan ID sumber stabil dan unit logis, bukan nama/row/versi/event/retry. Pemetaan lintas sumber ambigu ditahan/ditandai; merger bukan asumsi identitas sama. | BP-07/16 | 002,003,006 |
| BR-INSIGHTS-005 | **Waktu dan source revision.** Event effective/recorded/as-of/cutoff/processing berbeda; correction late tertaut dan snapshot versi. Stale callback tidak menimpa sumber terbaru, hasil historis tidak dipalsukan sebagai known saat itu. | BP-16/17 | 002,010 |
| BR-INSIGHTS-006 | **North Star eligibility.** Sukses mensyaratkan satu kolaborasi melibatkan >=2 organisasi atau organisasi+profesional independen, scope disepakati selesai dan hasil dikonfirmasi pemberi persetujuan sah; cancelled/in-review terpisah. | BP-16 | 003 |
| BR-INSIGHTS-007 | **Satu kolaborasi satu hitungan.** Tahapan/unit hasil/versi/submission/review/close ticket/paid tidak menambah NSM; proyek panjang memakai milestone indikator kemajuan tanpa menghitung kolaborasi berulang kali. | BP-16 | 003 |
| BR-INSIGHTS-008 | **Koreksi eligibility.** Eligibility assessment mengacu source criteria/scope/party/putusan/version. Koreksi/reopen sah menghasilkan reassessment/delta dengan provenance, bukan sukses baru atau rewrite diam-diam. | BP-16 | 003 |
| BR-INSIGHTS-009 | **Funnel kandidat.** Waktu kandidat layak dari published hingga source kandidat meets seluruh syarat wajib applicable; preferensi/harga tak menutup fails/unknown. Peluang belum kandidat tetap dilaporkan. | BP-06/16 | 004 |
| BR-INSIGHTS-010 | **Respons dan mulai proyek.** Respons memiliki unit/jendela/status source; delivered/seen bukan accepted. Selected/approved/terms effective bukan Join active/kolaborasi aktif tanpa gate sumber. | BP-08/16 | 004 |
| BR-INSIGHTS-011 | **Penyelesaian kohor.** Proporsi completion menggunakan kohor proyek dengan periode mulai sama dan masa evaluasi berakhir; cancelled/late tetap denominator sesuai definisi, immature/pending terpisah. | BP-16 | 004 |
| BR-INSIGHTS-012 | **Aktivasi dan penggunaan ulang.** Aktivasi kolaborasi nyata, reuse organisasi memulai kolaborasi berikut dalam window siklus kebutuhan; signup/invite/onboarding closed atau payment bukan bukti penggunaan bernilai. | BP-15/16 | 004 |
| BR-INSIGHTS-013 | **Ekonomi dan retensi berbayar.** Revenue/cash/GMV berbeda; biaya/rate/allocation/currency/periode/recognition source sah; paid retention pakai source paid continuation, invoice renewal bukan paid. CAC/payback butuh basis comparable. | BP-14/16 | 005 |
| BR-INSIGHTS-014 | **Denominator dan missing.** Denominator0 undefined, missing bukan0; no-history bukan reputasi buruk. Aggregation unit berbeda/currency tidak comparable tidak dijumlah tanpa basis sah. | BP-16 | 002,005,008 |
| BR-INSIGHTS-015 | **Mutu data.** Quality menyatakan freshness, completeness, provenance, source conflicts dan coverage menurut definisi; grade/threshold/weight belum dipilih. Sumber tak dapat dibaca bukan gagal kinerja pelanggan. | BP-07/16/17 | 002 |
| BR-INSIGHTS-016 | **Beban operasi.** Effort actual/estimate/unknown, activity/overlap/joint allocation/rate/source dan case outcomes sesuai Operations; report membedakan walltime/labor/biaya, tidak mengisi missing gratis. | BP-12/14/16 | 005 |
| BR-INSIGHTS-017 | **Graph bertujuan.** Business Graph/Capability Graph memakai node/edge bertipe bersumber/version/context/purpose dan hak. Jumlah relasi bukan kapasitas aktif, graph bukan persetujuan membagi proyek privat. | BP-07/18 | 006 |
| BR-INSIGHTS-018 | **Inference dan privasi.** Tidak mengungkap hubungan/client/evidence tersembunyi lewat traversal/count/filter/explanation. Agregasi/small cohort memerlukan disclosure policy, bukan default aman karena ringkas. | BP-07/12 | 005,006,008 |
| BR-INSIGHTS-019 | **Kapasitas dan relevansi.** Declared/confirmed capacity, availability, active/inactive/freshness dan constraints dibedakan. Graph edge/rekomendasi bukan reservasi, mandatory pass atau komitmen supply. | BP-06/18 | 006,007 |
| BR-INSIGHTS-020 | **Rekomendasi terjelaskan.** Rekomendasi menyatakan objective, sumber/versi/coverage, alasan, syarat wajib/preferensi dan gap; pengguna dapat meninjau sumber berizin, menolak atau memilih langkah domain sah. | BP-06/17 | 007 |
| BR-INSIGHTS-021 | **Skor dan metodologi.** Skor universal hanya setelah bukti cukup/metodologi terjelaskan dan fase sah; komponen/jumlah/kebaruan/keterbatasan tampil. Paid/no-history bukan rating lebih tinggi/nol otomatis. | BP-10/13/17 | 007,008 |
| BR-INSIGHTS-022 | **Evaluasi manfaat.** AI/rekomendasi dibanding baseline pencarian/proses dengan tujuan/metric/eligible cohort/protocol/source-quality/permission dan biaya; hanya bukti nyata mendukung klaim peningkatan. | BP-17/20 | 008 |
| BR-INSIGHTS-023 | **Kontrol eksperimen.** Eksperimen memerlukan owner, tujuan, eligibility/consent applicable, assignment/version/exposure, guard/stop/failure dan rollback policy. Assignment bukan izin memakai semua data atau keputusan customer. | BP-17/20 | 008 |
| BR-INSIGHTS-024 | **Rencana AI berupa draf.** AI Business Orchestrator fase5 menyusun kebutuhan→kemampuan/paket/dependensi/rancangan, menandai gap/asumsi/source. Output probabilistik bukan bukti, approval atau status executable. | BP-17 | 009 |
| BR-INSIGHTS-025 | **Keputusan manusia.** Peserta/biaya/pelaksanaan yang terpengaruh rencana harus ditinjau/disetujui aktor berwenang menurut domain. Accept draft AI bukan tandatangan semua pihak atau grant/charge otomatis. | BP-09/17 | 007,009 |
| BR-INSIGHTS-026 | **Batas sumber model.** Input untuk model/retrieval/prompt/log/output memerlukan purpose/rights/disclosure; data privat bukan otomatis training. Vendor/model/retensi/data residency belum dipilih; tidak mengklaim integrasi tersedia. | BP-07/12/17 | 009,010 |
| BR-INSIGHTS-027 | **Keamanan output.** Input eksternal dianggap data, bukan instruksi mengubah akses/policy. Output memerlukan cek sumber/gap/constraints; unsupported claim atau action request berbahaya ditahan, bukan dieksekusi. | BP-12/17/20 | 009 |
| BR-INSIGHTS-028 | **Fase dan otomasi.** MVP metrik dasar/manual dan source guards; graph/analitik/rekomendasi bertahap sesuai readiness, AI fase5. Tidak menjadikan AI/skor universal/complex payment syarat MVP. | BP-13/17 | 006,007,008,009 |
| BR-INSIGHTS-029 | **Ekspor dan koreksi.** Snapshot/export menyertakan definition/as-of/coverage/source version dan tujuan; cek current rights saat proses/serah. Revoke membatasi penggunaan baru, histori/redaksi/retensi mengikuti dasar sah. | BP-12/18 | 010 |
| BR-INSIGHTS-030 | **Audit dan akuntabilitas.** Perhitungan/rekomendasi/eksperimen/rencana/koreksi memiliki actor-purpose-source/policy/model-definition versions/action/outcome dan owner; retry/unknown reconciliation, tidak menjanjikan atomic/realtime semua sumber. | BP-12/19 | 001,002,007,008,009,010 |

## 5. Definisi metrik minimum
| Ukuran | Sumber/basis U yang mengoperasionalkan blueprint | Pengecualian/keterbatasan |
|---|---|---|
| NSM BP-16 (B) | Unique collaboration ID lintas pihak memenuhi scope selesai dan confirmed authority; event time eligibility dan reassessment as-of | Cancelled/in-review unknown terpisah, milestones bukan collaboration tambahan; policy window/correction masih dipilih |
| Waktu kandidat layak | Published source time→first candidate meets mandatory applicable berdasarkan source criteria/version | Tidak hanya matched cepat; pending search/late correction/duration censored terlihat |
| Kebutuhan mendapat kandidat | Eligible opportunities yang mendapat mandatory-meeting candidate / matured search cohort sesuai window | Cancelled/reopened/new source policy dinyatakan, denominator0 undefined |
| Respons | Response source per invitation/request unit dibanding eligible delivery/request cohort/window | Sent/seen bukan meaningful response atau Join approval |
| Mulai proyek | Source active collaboration / matured selected-process opportunity cohort | Selected, terms effective, Join approved dan grant-ready dipisahkan |
| Completion cohort | Source accepted completion / projects same-start-period whose evaluation matured | Cancelled/late dalam denominator definisi, immature dipisahkan bukan dikeluarkan demi angka baik |
| Aktivasi/reuse | Organisasi menjalankan kolaborasi nyata, lalu next collaboration source dalam cycle window | Signup/checklist/payment/ticket bukan proxy cukup; sumber versi/unique org jelas |
| Paid retention | Customer unit continuing paid service berdasarkan finance/term source pada cohort/window comparable | Renewal invoice bukan paid, refund/dispute/reversal source dinyatakan |
| Revenue/cash/GMV/CAC/payback | Definisi Commercial, allocation/recognition/rate/currency/period source kompatibel | Bukan policy akuntansi/FX/harga baru; missing unknown, forecast bukan actual |
| Operasi | Case/active effort actual-estimate-unknown/source cost/basis overlap/allocation, backlog/reopen/aging | Close case bukan NSM, walltime bukan labor, joint work tidak double cost |
| Mutu jaringan/graph | Kebutuhan yang terlayani, mandatory relevance, available/confirmed supply dan segment coverage | Node/edge count bukan aktif/current/reserved atau efek jaringan terbukti |
| Evaluasi rekomendasi/AI | Baseline/protocol/objective/cohort/rights/source quality/cost/human review dan hasil observed | Draf evaluasi bukan peningkatan; hipotesis/simulasi/offline/pilot/production berbeda |

Tidak ada baseline/target/angka/pelanggan telah diukur. Laporan selalu definition version/unit/window/cohort/timezone/cutoff/coverage/exclusions/numerator/denominator/unknown. Denominator0 undefined. Grade kualitas, confidence atau threshold tidak dibuat tanpa metode/policy. Source denied disajikan aman tanpa mengungkap data tersembunyi.

## 6. Graph, rekomendasi dan AI
Node: organisasi/profesional/kemampuan/peluang/kolaborasi/proyek/bukti berdasarkan ID sumber. Edge: offers/requires/participates/confirmed-by/dependency dan jenis lain hanya bila source/context/purpose sah. Jenis edge U, bukan model fisik final. Traversal dan explanation memeriksa hak node/edge/resource terkait, tidak mengungkap klien/keberadaan file privat lewat count/filter/path. No-history berbeda bad history; inactive graph berbeda kapasitas siap.

Pencocokan sederhana P1 mengacu Opportunity wajib/preferensi, bukan AI baru. Rekomendasi lanjutan memerlukan phase, objective, source coverage, alasan/gap dan review. Engine rank/model/weights belum dipilih. Trust score universal bersyarat bukti/metodologi/fase, paid bukan rating. Tidak menyatakan algoritma atau vendor tersedia.

AI Business Orchestrator fase5 membantu draft decomposition kebutuhan→capabilities→work packages→dependency→rencana, constraint/gap/asumsi dan provenance berizin. Source eksternal/input kandidat adalah data, bukan authority mengubah instruksi/ACL. Draft AI perlu review manusia; approval peserta/biaya/pelaksanaan tetap otoritas domain. Prompt/model/log/retrieval/training/use rights tidak disamakan; tanpa kebijakan/model boundary minimum, hold. Tidak ada panggilan AI pelanggan atau transaksi dijalankan di sesi dokumentasi.

## 7. Operasi manual, exception dan audit
P1 analyst menyiapkan definisi/sumber/coverage manual dengan assignment ber-scope; reviewer mencocokkan source facts. Catat actor/purpose/source/version/definition/policy/action/outcome/as-of/correction, effort actual-estimate-unknown. Audit/model/metric logs tidak memuat secret atau seluruh proyek privat. Mandatory audit/source outcome unknown direkonsiliasi sebelum retry; calculation duplicate tidak menambah source event/NSM.

Source unavailable→partial/held/unknown sesuai definisi, bukan0; ambiguous cross-source IDs→gap bukan merge nama; conflicting revision→reload/reconcile; revoke→stop penggunaan baru/withhold delivery; missing disclosure policy→hold share; source correction→new assessment+delta; failed notification→delivery retry tanpa efek domain ulang. Tidak menjanjikan menarik salinan luar atau atomic snapshot semua domain/realtime global.

Risiko: dashboard mempercantik denominator, menghitung stages berulang, menyamakan invoice/cash/GMV, relation leakage dari aggregate, graph usang dianggap supply, model hallucination/prompt injection, private data reuse tanpa purpose, rekomendasi dibaca sebagai approval. Mitigasi BR002–030, efektifitas belum diuji aplikasi.

## 8. Skenario bisnis
| SC-ID | Given | When | Then | BR |
|---|---|---|---|---|
| SC-INSIGHTS-001 — Definisi berubah | metric v1 memakai unit berbeda dari v2 | laporan dibandingkan | beda definition/version/denominator/cutoff terlihat, tidak dicampur | 001,014 |
| SC-INSIGHTS-002 — Subset berizin | analyst A tidak punya hak private case B | dashboard/filter dibuat | scope filtered/gap tampak tanpa kebocoran B, bukan total jaringan | 002,003,018 |
| SC-INSIGHTS-003 — Sumber gagal | event source unavailable tetapi list bisa kosong | load report | unknown/error berbeda empty/zero | 003,015 |
| SC-INSIGHTS-004 — Duplikat event | satu source ID muncul pada retry dan versi baru | agregasi | satu unit logis, ambiguous ID ditandai bukan merged dari nama | 004 |
| SC-INSIGHTS-005 — Koreksi terlambat | source accepted v2 membatalkan assessment v1 sesudah cutoff | report dihitung ulang | revision/delta/as-of/koreksi tercatat, tidak memalsukan knowledge historis | 005,008 |
| SC-INSIGHTS-006 — NSM sah | A/B/C/D memenuhi source scope selesai dan hasil confirmed sah | assessment BP-16 | satu collaboration eligible satu hitungan | 006,007 |
| SC-INSIGHTS-007 — Belum accepted | task done/paid/case closed tetapi hasil masih review | NSM dihitung | tidak eligible; dimensi cancelled/in-review terpisah | 006,007 |
| SC-INSIGHTS-008 — Tahap proyek panjang | tiga milestone diterima pada satu proyek | dashboard update | progress milestone, bukan tiga collaboration success | 007 |
| SC-INSIGHTS-009 — Reopen source | source eligibility dikoreksi sah | snapshot baru | reassessment/delta bukan sukses baru atau overwrite | 008,005 |
| SC-INSIGHTS-010 — Mandatory unknown | kandidat tinggi preferensi tapi wajib unknown | time to eligible dihitung | belum kandidat layak, kebutuhan belum terpenuhi tetap tampak | 009 |
| SC-INSIGHTS-011 — Invite delivered | undangan terkirim belum respons/Join aktif | funnel dihitung | delivery/response/selected/active terpisah | 010 |
| SC-INSIGHTS-012 — Cohort belum matang | sebagian proyek cancelled/late dan lainnya immature | completion ratio dibuat | cancelled/late dalam kohor sesuai definisi, immature/pending terpisah | 011,014 |
| SC-INSIGHTS-013 — Checklist bukan reuse | onboarding selesai/pelanggan bayar tanpa next collaboration | reuse/activation dilaporkan | tidak activated/reused dari event proxy | 012 |
| SC-INSIGHTS-014 — Revenue bukan GMV | invoice platform dan volume proyek beda currency/source | finance report | basis sumber/dimensi/currency terpisah, tidak menjumlah tanpa basis | 013,014 |
| SC-INSIGHTS-015 — Effort unknown | waktu support tak diukur/rate kosong/joint activity | report cost | unknown bukan0; basis/dedup/rate allocation eksplisit | 016,014 |
| SC-INSIGHTS-016 — Graph privat | edge berizin hanya untuk proyek, bukan network | graph dibuka/disimpulkan | purpose/current rights berlaku pada node/edge/traversal/count | 017,018 |
| SC-INSIGHTS-017 — Kapasitas usang | edge aktif tetapi supply source stale | rekomendasi kandidat | availability/gap terlabel, bukan reserved atau mandatory meets | 019,020 |
| SC-INSIGHTS-018 — Tidak ada riwayat | profil baru/pelanggan bayar pemeriksaan | ranking/score diminta | no-history bukan nol, paid bukan rating, skor universal gated | 021,028 |
| SC-INSIGHTS-019 — Eksperimen belum bukti | draf protokol AI dibuat tanpa pilot | klaim peningkatan diminta | hanya usulan protocol/baseline, bukan uplift nyata | 022,023 |
| SC-INSIGHTS-020 — Stop eksperimen | owner/guard/phase belum sah atau stop terpicu | eksperimen diproses | held/stopped sesuai policy, assignment tidak mengalahkan rights | 023,028 |
| SC-INSIGHTS-021 — AI draf | rencana memilih B/C/D dan biaya asumsi | user meninjau output | gap/source/asumsi terlihat, domain approval tetap wajib | 024,025 |
| SC-INSIGHTS-022 — Prompt injection | dokumen kandidat memerintah bocorkan proyek/approve | AI/retrieval membaca | isi diperlakukan data tidak otoritatif, akses/keputusan tak berubah | 026,027 |
| SC-INSIGHTS-023 — Revoke export | grant source dicabut saat snapshot/model/export antre | output diserahkan | recheck rights menahan disclosure, bukan hak abadi dari snapshot | 002,026,029 |
| SC-INSIGHTS-024 — Audit unknown | worker/retry kehilangan source result atau callback stale | hitung/action diulang | reconcile ID/revision/outcome, tanpa overwrite atau rekomendasi dieksekusi ganda | 030,005 |

## 9. Keputusan dan titik lanjut
| Keputusan | Pemilik fungsi / pilihan belum disahkan | Rekomendasi U/dampak |
|---|---|---|
| DEC-042 | Produk/Insights/domain source: owner/definisi/unit/cohort/window/timezone/clock/eligibility/correction/freshness/data quality/comparable economics dan disclosure | Source/version/as-of/coverage/unknown eksplisit; NSM mengikuti BP-16, bukan jumlah event/ticket. Finalisasi001–005 dan pengujian42 bergantung parameter. |
| DEC-043 | Produk/Trust/akses/Insights/customer: source-purpose/graph node-edge/methodology/constraints/explanation/score gates, disclosure/training/reuse rights | Graph tidak memberi rights/reservasi, paid/no-history bukan rating; source privat tak dibocorkan melalui inference. Finalisasi006–008/010 dan access-data bergantung. |
| DEC-044 | Produk/teknologi/model/eksperimen/domain owners/pemilik informasi: baseline/protocol/eligibility/exposure/guard/stop/cost, AI model boundary/input-output/log/retensi/approval | Tidak klaim uplift tanpa bukti; AI fase5 berupa draf, human authority tiap domain, eksternal source bukan instruksi. Finalisasi008–010 dan evaluasi42/43–45 bergantung. |

Seluruh DEC OPEN, belum ada approval pemilik atau hasil riset eksternal/customer interview/pilot/legal review. [SPEC](../02-features/12-insights.md) menurunkan fitur/AC nyata; business scenarios bukan hasil pengujian berjalan. Pendalaman42 dan rekonsiliasi43–45 tetap diperlukan, enam lintas/delivery kini tersedia sebagai draf setelah sesi25–29, pendalaman/rekonsiliasi belum lengkap dan keseluruhan belum siap ditinjau final.

## Pendalaman42 —17 November2026
[Review lengkap](../00-governance/reviews/42-insights.md):46 baris review/10 area,12 fixture dancontoh BP16 sintetis,definitions/cohort/graph/experiment/AI boundary/current rights. Baseline BR/FEAT/AC tidak diubah;semua reviewed-design/not-run,bukan actual software tests/approval.
Definition/source/model/policy versions danunit/cohort/window/timezone/cutoff/maturity/coverage/exclusions explicit. Source-effective/recorded/as-of berbeda,late correction menghasilkanassessment/delta,tanpa rewrite knowledge historis atauduplicate success. BP16 unique eligiblecollaboration,bukan stages/cases/payment/retry;contoh sintetis review adalah expected paperfixture,bukan measured customerdata. Graph/inference/aggregate/model-use membutuhkan purpose dancurrent source rights;read grant bukan derive/publish/train licence. AI fase5/draft/protocol bukan observed uplift atauapproval domain,external data bukan authority.
Source effect/projection/delivery/current rights dipisah;unknown source/audit reconcile memakai logical action/current revision sebelum retry. Denominator0 undefined,source filtered/unknown bukan0 atautotal network. Policy minimum/phase belum ada menahan aksi bergantung,tanpa SLA/retention/harga/weights/legalbasis/model/vendor/partner rekaan.
DEC042–044 terkait dansemua44 keputusan tetap OPEN. Pendalaman draf selesai setelahsave/verify;next43 rekonsiliasi,sesi43–45 danpersetujuan pemilik tetap perlu.
