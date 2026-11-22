# CROSS-ACCESS-DATA — Akses, tujuan, visibilitas dan data

**Contoh pemeriksaan akses.** Rina menjadi anggota perusahaan A dan B. Ia boleh memeriksa hasil untuk A, lalu berpindah ke konteks B. Saat Rina membuka tautan hasil yang sama, periksa mandat dan izin atas berkas untuk B. Jika layar sudah terbuka ketika mandat dicabut, ulangi pemeriksaan saat menyimpan putusan. Catat tindakan yang ditolak tanpa menampilkan isi berkas kepada pihak yang kehilangan hak.

| Metadata | Nilai |
|---|---|
| Status |review-ready sebagai draf kontrak akses konseptual sesi26; belum approved/policy produksi/implementasi |
| Tanggal |17 November2026 WIB |
| Sumber |[Blueprint](../Business_Orchestration_Network.md) BP-04/07/08/09/10/12/13/14/17/18/19/20; [domain-model](domain-model.md) |
| Snapshot |main41219ff2774da7533bf1d7e868d610cf7477c125; Insights/domain-model draf run ini; blueprint blob430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Dependensi |Semua12 pasangan pada [README](../README.md), khusus [Identity](../02-features/01-identity.md), [Join](../02-features/04-join.md), [Trust](../02-features/09-trust.md), [Operations](../02-features/11-platform-operations.md), [Insights](../02-features/12-insights.md) |
| Fase |P1 current authority/purpose/visibility/jejak dasar; AI/training dan integrasi/complex execution mengikuti fase |
| Keputusan |DEC-006/007/009/010/011/012/015/020–025/029/032/035/036/037/040/043/044 OPEN |

## 1. Ketentuan dan batas
**B**: blueprint membedakan informasi organisasi/proyek, organisasi/proyek/peran, undangan dengan persetujuan akses, histori keputusan, kendali publikasi/koreksi/ekspor, tujuan/izin penggunaan bukti dan retensi. **U**: matriks, access evaluation, field/procedure/control/invariant di sini. Tidak ada legal basis, masa simpan, klasifikasi legal atau mekanisme autentikasi diputuskan. Tidak menyatakan kepatuhan hukum hanya karena ada consent checkbox. **A**: A/B/C/D ilustrasi.

Membership organisasi, mandate mewakili, participation aktif, resource grant, purpose-use permission dan entitlement fungsi berbeda. Pengguna dapat memenuhi sebagian tetapi tidak semua gate. Entitlement eligible tidak mengalahkan ACL; paid/customer/admin/owner case/historical participant bukan universal data access. Akses paling minimum diusulkan untuk tugas sah, bukan keputusan angka produksi.

## 2. Model keputusan akses
Input konseptual: actor/account current state, actor_context org/independen, on_behalf_of, action, resource ID/owner/source revision, resource-purpose-audience, target/recipient, membership/participation/mandate/grant state dan expiry/revoke, approval/standing, phase/entitlement jika fungsi berbayar, policy version/data retention/disclosure basis yang applicable, request/action ID.

Urutan U:
1. Identifikasi actor/context/action/tujuan; jangan memakai context organisasi lain karena akun sama.
2. Temukan source resource/parent-child dan policy applicable. Resource existence/metadata sendiri bisa privat; denied response tidak mengungkap isi tersembunyi.
3. Periksa account/current authority/standing dan mandate bila bertindak atas nama party. Admin organisasi bukan hak bisnis otomatis.
4. Periksa resource/action/target/purpose/audience rights dan lifecycle. Membership/participation saja bukan child resource read atau export/publish.
5. Untuk aksi fungsi berbayar cek entitlement dan phase, tetapi hak data tetap wajib. Invitation-only partner tidak dianggap subscriber/seat berbayar otomatis.
6. Periksa basis penggunaan/consent bila applicable, retention/redaction/disclosure dan source freshness/version. Read≠derive≠share≠publish≠export≠train.
7. Tepat sebelum commit/worker/retry/callback/serah ulangi hak/source/policy yang dapat berubah. Revoke menahan penggunaan baru tanpa menunggu indexing/projection.
8. Simpan outcome/reason/authority/policy/source/action ID minimum aman. Policy/source wajib unknown menahan aksi bergantung; jangan default allow.

Hasil U: allowed-scoped, denied, policy-required, dependency-unavailable/unknown, phase-not-enabled, conflict/reconcile. Nama final/urutan implementasi belum dipilih. Draft/intake bantuan berizin boleh disimpan dengan gap, tanpa izin source yang tidak dimiliki. Source uncertainty bukan akses sukses.

## 3. Matriks aktor × resource × aksi
Setiap “bersyarat” mensyaratkan current rights/purpose/action dan policy, bukan role otomatis. Sel kosong bukan izin. Pengguna dengan dua fungsi diperiksa sesuai fungsi/context tindakan, tidak union semua hak tanpa dasar.
| Aktor/konteks | Resource/aksi yang dapat diberikan | Gate/kondisi wajib | Ditolak tanpa dasar terpisah |
|---|---|---|---|
| Akun pemilik |Kontak/persona sendiri, request recovery/closure|Ownership/contact/auth policy dan impact/history rights|Transfer account/mandat ke orang lain, hapus seluruh histori pihak lain|
| Admin organisasi |Profil/anggota sesuai peran administrasi|Org admin current/role/subset scope; last-admin policy|Sign terms, accept result, private project/finance semua tenant|
| Wakil bermandat |Keputusan atas nama organisasi pada scope mandate|Grantor authority/acceptance/current validity/subset; resource/action rights|Mandat dari admin label saja, bertindak bagi org lain, terminal grant revival|
| Individu dalam konteks mandiri | Profil sendiri, peluang milik sendiri serta partisipasi atau putusan hasil sesuai peran proyek | Identitas mandiri terikat pada akun dan pihak yang sesuai, otoritas per aksi, serta Join dan izin sumber daya untuk aksi proyek | Kepemilikan akun saja tidak memberi hak atas peluang individu lain atau akses lintas organisasi |
| Kandidat seleksi |Peluang/info minimum/respons/offer dirinya|Selection context/purpose/criteria disclosure/source rights|Dokumen privat proyek/bid pesaing/menjadi member otomatis|
| Peserta proyek |Tugas/result/docs/discussion scope per peran|Join/mandate jika relevan/resource grant/current authority|Semua child/file/log/kompensasi/subject-private otomatis|
| Koordinator A |Koordinasi/assignment/schedule/proposal sesuai mandate|Per scope/baseline/affected parties approval; project rights|Mengubah biaya/hasil/terms B-C-D sepihak atau baca semua finance|
| Reviewer hasil |Bukti manifest/criteria/review scope|Result/unit/cycle/source rights/reviewer scope|Accepted tanpa acceptor authority atau review sebagai publication consent|
| Pemberi penerimaan |Putusan hasil pada scope/criteria sah|Mandate/authority/quorum/standing/versions; source rights|Pembayaran/ownership/publikasi otomatis dari accepted|
| Owner informasi |Koreksi/publikasi/share/export konten haknya|Author/subject/resource-purpose/audience rights dan consent applicable|Veto semua kritik/mengedit ulasan pihak lain atau file mitra|
| Moderator |Report/bukti/putusan scope sesuai policy|Standing/assignment/current rights/conflict/reason/control authority|Report=verdict, urgent bypass atau blanket ban/utang dibatalkan|
| Penilai banding |Putusan/record source yang perlu review|Eligibility/pemisahan reviewer sesuai policy/current rights|Self-review conflict dilabel independent, takeover admin dari email|
| Operator support |Case scope/checklist/draft/diagnosis minimum|Assignment dan resource/source investigation rights; purpose sah|Superuser tenant, sign/accept/pay/verify atas nama pihak tanpa mandate|
| Teknologi |Incident/reliability/source reconciliation sesuai scope|Investigation authorization/minimum/redaction/source certainty|Akses semua data bisnis atau memutus liability/mutu/uang|
| Finance/Commercial |Offer/order/invoice/source evidence/allocation/refund scope|Payer/payee/customer/beneficiary authority, source rights/policy|Proyek private atau cash/refund dari credit/approval/close case|
| Analyst/customer success |Metrics/effort/activation source/derived report berizin|Analytics purpose/definition/source coverage/disclosure|Seluruh network/training/graph/publikasi hanya karena source read|
| Pemilik/reader graph |Node/edge/path/explanation scoped|Current node-edge-purpose rights dan inference/disclosure policy|Hidden client/source lewat count/filter/explanation|
| AI/model worker (lanjutan) |Input/output minimum scope approved|Fase5/model boundary/purpose/data rights/log/retention/output checks|Training data proyek otomatis, prompt eksternal mengubah ACL/approve|
| Recipient/exporter |Keluaran yang menjadi haknya|Resource/tujuan/pemirsa/retensi dan rights recheck saat serah|Snapshot/pernah paid/assigned/participant sebagai izin abadi|

## 4. Resource, visibilitas dan pemisahan konten
| Resource | Pemisahan minimum U | Bentuk disclosure aman / gap |
|---|---|---|
| Profil organisasi/profesional |Claim pemilik, verification summary, contact, source evidence|Public summary hanya policy/izin sah; verified bukan seluruh klaim|
| Bukti kemampuan/pengalaman |Summary/file/subject/client name/relationship/context/method|Konfirmasi bukan hak publikasi; ringkasan izin tidak memberi file/link graph|
| Opportunity/selection |Kebutuhan published, internal criteria, candidate response, rival bid|Candidate melihat scope perlu, tidak bid/data pesaing|
| Agreement/terms/compensation |Baseline/required parties/change, private finance/hak penggunaan|Project membership tidak memberi semua harga/rate/terms|
| Workspace/docs/discussion/templates |Content/metadata/thread/file/manifest audience|Template sanitized tanpa client data/approval/grant warisan|
| Acceptance |Manifest/criteria/reviewer notes/putusan/receipt|Reviewer/acceptor/readership berbeda, source availability gap tidak menilai mutu buruk|
| Trust/review/moderation/appeal |Author/subject/reporter/evidence/decision/response/internal notes|Report belum terbukti, reporter identity tidak otomatis ke subject/publik|
| Invoice/payment/refund |Customer/payer/beneficiary/source bank refs/allocation/dispute|Minimum finance scoped, secret/payment refs tidak ke free notifications|
| Case/incident |Applicant/source/child/assignment/internal diagnosis|Case parent/owner tidak all-source read; incident affected scope aman|
| Audit/history |Actor/authority/source/outcome/reason; sensitive payload terpisah|Audit reader per need/purpose, log bukan public evidence repo|
| Metrics/graph/AI |Row/input/raw evidence/aggregate/path/model logs/output|Aggregate/filter/explanation/training memerlukan disclosure policy, bukan otomatis aman|

### Publikasi versus akses terbatas
Source publish/edit/share merupakan aksi berbeda dengan pemilik/authority/basis/purpose/version/audience sendiri. Data public tidak otomatis unlimited training atau endorsement atas semua klaim. Pihak yang mengonfirmasi pengalaman tidak otomatis mengizinkan nama klien/berkas/graph dipublikasikan. Paid service/rating/Passport snapshot tidak menggantikan izin.

Form consent bila applicable menyatakan konten/unit/purpose/audience/terms version/actor basis/waktu/withdrawal consequences. Konten dianggap unknown permission jika source izin wajib tak tersedia; diam bukan consent. Metode legal basis/consent validity harus diputuskan pemilik dengan review yang diperlukan, belum disahkan dokumentasi.

## 5. Perubahan akses, keluar dan pemulihan
| Kejadian | Efek akses U | Dampak domain terpisah |
|---|---|---|
| Membership/mandate dicabut |Aksi representasi yang bergantung berhenti; effective rights diperiksa sebelum source/projection|Tanggung jawab/handoff gap ke koordinator; tasks/accepted/paid tidak selesai otomatis|
| Join keluar/dibatasi |Akses scope menurut keputusan sah/history policy, bukan semua histori otomatis hilang/terbuka|Perubahan party/terms/replacement perlu persetujuan terdampak|
| Restriction darurat |Hanya dengan policy/authority/scope/reason/time/source; review/end basis|Bukan arbitrase mutu, penghapusan bukti, utang/kontrak otomatis batal|
| Restore akun/kontrol |Akses baru ditinjau sumber mandat/grant/current policy|Terminal grant/mandate tidak revived; approvals historis bukan permission baru|
| Subscription ended/overlimit |Function eligibility/overlimit disposition menurut terms/policy|Tidak default delete project/revoke semua mitra atau batalkan acceptance/utang|
| Source permission withdrawn |Tahan penggunaan baru/derive/share/model-output/delivery yang tak sah; update projections|Histori minimum/redaksi/retensi sesuai dasar sah; tidak menjanjikan tarik copy luar|
| Owner/operator/reviewer berubah |Handoff assignment ber-version dan rights penerus|Owner gap visible; revoke tidak menunggu successor/close|
| Model/experiment stop |Hold phase/action/input-output sesuai policy/right source|Draft/stored history bukan permission abadi atau undo semua source decision|

## 6. Data lifecycle, retensi, koreksi dan ekspor
Retensi belum punya angka atau klasifikasi legal final. Untuk setiap class resource, pemilik perlu memilih purpose/basis, retention trigger/event, durasi, archive/access, correction/redaction/deletion, dispute/legal-review hold jika applicable, backup/derived copy/disposal dan export rights. Ini daftar keputusan desain, bukan klaim ada kewajiban hukum tertentu.

| Tahap | Tindakan/kontrol U | Bukti/ketidakpastian |
|---|---|---|
| Collection |Minimalkan field untuk purpose; tandai sumber/actor/context/consent applicable|Input unknown tidak source claim verified|
| Use/derive |Validasi purpose/rights/phase/source version/current availability|Read source tidak izin graph/analytics/model training|
| Share/publish |Per content/audience/version/basis/authority, private child tetap terlindung|Summary permission bukan file permission|
| Correction |New source event/diff/reason/version/authority, propagasi/reassessment|Source-effective/applied berbeda, callback stale tidak rewrite|
| Restrict/archive |Evaluasi access/retention/history, preview impact aman|Archive/paid bukan izin abadi, bukan tugas/hasil/payments selesai|
| Export request |Requester/context/purpose/resource/audience/minimum dan rights|Request bukan file delivered/semua data hak pemohon|
| Export prepare/serah |Recheck sumber/hak saat proses dan tepat serah; manifest/redaction/cutoff/versions|Revoke/source unavailable menahan konten applicable, bukan gunakan snapshot izin lama|
| Delete/dispose |Scope/basis/authority/source-linked copies diputuskan sesuai policy|Tak menjamin hapus histori mitra/copy luar/backup tanpa keputusan/bukti|
| Audit |Jejak minimum untuk accountability, reader/retention/log redaction|Raw private payload/secret tidak disalin bebas ke audit|

Permintaan informasi/koreksi/ekspor/penutupan akun harus dapat direkam dengan ID/status/gap dan jalur review; hasil sesuai scope rights, bukan janji seluruh permintaan pasti dikabulkan. Masalah batas legal/tanggung jawab DEC-007/010 tetap OPEN.

## 7. Audit, pesan dan error
Audit actor/context/on-behalf-of/action/resource/source/policy/authority/purpose/audience/outcome/reason/effective+recorded time/logical ID, minimum safe. Aksi ditolak/conflict/unknown dicatat sesuai policy tanpa membocorkan source sensitif. Mandatory audit/source certainty tidak pasti bukan success; reconcile sebelum ulang.

Notification payload default U adalah ID/ringkasan tindakan yang boleh diketahui penerima, bukan file/token/private terms/reporter identity. Kanal/penerima/quiet/retensi belum dipilih DEC-009/031/032. Delivery failed tidak menggandakan invitation/approval/payment/putusan. Delivery sent/ack bukan penerimaan terms/hasil. Hak diperiksa kembali pada delivery/export/worker bukan hanya form.

Denial tidak membedakan resource privat exists/not-exists dengan cara membocorkan keberadaan. UI tetap dapat memberi alasan aman/opsi sah untuk meminta akses atau menghubungi jalur bantuan tanpa membuka data. Source unavailable/unknown tidak disamakan empty/zero/denied definitif; policy minimum gap menahan aksi bergantung. Detail auth/cache/session/token bukan dipilih dokumen ini.

## 8. Fixture negatif lintas modul dan rujukan AC nyata
| Fixture | Rujukan aktual | Hasil yang harus diuji pada implementasi |
|---|---|---|
| Account multi-org/admin tanpa grant project |Capability AC041; Operations AC061|Denied context/resource, tidak meminjam hak org lain|
| Operator assigned tetapi source private |Operations AC003/022/061; Acceptance AC058|Case bukan superuser atau mutu/cash authority|
| Forwarded invitation/terminal grant restore |Identity FEAT003/005/008; Operations AC034|Target/current validity gate, restore tidak auto-grant|
| Candidate melihat bid/private child |Opportunity AC052; Join AC066|Scope minimum/source purpose dan safe denial|
| Source read tanpa analytics/train purpose |Insights AC002/035/041|Tahan derivasi/model-use yang tanpa dasar|
| Hidden relation via count/filter/path |Insights AC019/022/045|Disclosure policy, jangan leak private clients|
| Paid verification/no-history universal score |Trust AC055; Insights AC026|Payer bukan rating dan no-history bukan nol|
| Revoke antara prepare dan serah |Operations AC058/065; Insights AC037/045|Recheck rights, withhold file/output applicable|
| Stale source callback/current rights |Operations AC062; Insights AC039/042|No overwrite atau duplicate effect|
| Histori/arsip/pernah paid |Operations AC059; Insights AC040|Purpose/retensi/redaksi/current rights tetap berlaku|

Fixture ini belum dijalankan pada aplikasi; tidak menambah748 AC formal modul. Acceptance-scenarios sesi28 perlu proses utuh/negatif berdasar matriks ini, bukan klaim compliance/security terbukti.

## 9. Keputusan dan gap
- Authority/roles/mandate/bootstrap/recovery/expiry: DEC-006/011/012/019–021/039–040.
- Source/publication/consent/purpose/data/history/export/retention: DEC-007/015/022/025/029/032/035/040/043/044.
- Private finance/entitlement/meter: DEC-036–038, tanpa default paid→ACL atau overlimit→delete.
- Analytics/graph/model/training/inference/disclosure: DEC-042–044, phase/model/vendor/retensi/baseline belum disahkan.
- Reliability/source ordering/audit/notification/quality: DEC-008/009/031/032/041; dibawa ke integrations-events/quality-operations sesi27 dan rekonsiliasi43.

Semua pilihan OPEN, rekomendasi U bukan approval. Tidak ada numeric retention/SLA/disclosure threshold/legal basis/vendor dipilih, coding/riset eksternal/kontak pihak lain atau legal/customer validation dilakukan. Dokumen ini review-ready konseptual, bukan bukti sistem aman atau siap produksi; kriteria final plan belum terpenuhi.

## Rekonsiliasi43–45 —17 November2026
[Rekonsiliasi43](../00-governance/reviews/43-cross-module.md) dan[walkthrough44](../00-governance/reviews/44-walkthrough.md) memperjelas:pinned historicalmanifest/decision bukan current permission;source quality sah dapat retained sementara konten read/export baru restricted. Read/derive/publish/train danactor/subject/content-owner rights tetap terpisah.
Graph integrity validator perlu authority pada source applicable,jika tidak dapatmemeriksa data wajib→held,gapbukan acyclic-pass. Viewer tidak diberi hidden path/count/name hanya karena validator mendeteksi konflik. Duplicate/parent-child case links tidak memberi audience akses kecaseID/reporter/other-tenant metadata. Current rights/retention/redaction saatserah tetap wajib,tidak memberi legalbasis/retentionnumeric baru. [Audit45](../00-governance/final-audit.md) menyatakan draf siapditinjau,bukan softwaresecure/approved.
