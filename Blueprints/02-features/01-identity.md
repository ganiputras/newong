# Fitur aplikasi — Identitas, organisasi dan kewenangan

Mulai dari [contoh alur bisnis](../01-business/01-identity.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID dokumen | SPEC-IDENTITY |
| Status | review-ready sebagai draf spesifikasi; belum approved, belum implementasi/hasil pengujian |
| Tanggal | 1 November 2026 |
| Sumber arah | [Blueprint utama](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Sumber aturan | [BUS-IDENTITY](../01-business/01-identity.md), BR-IDENTITY-001–022; blob saat dibaca c1e7d74555087def8c0c71756092663396b9050b |
| Snapshot main | ebf83b8ff567b29f81fd5bcd3899044b3f48489c |
| Fase | P1 untuk fondasi; otomasi pemeriksaan/delegasi kompleks, SSO/integrasi tertentu tidak otomatis masuk |
| Keputusan terbuka | [DEC-005–012 yang relevan](../00-governance/decisions.md), terutama mandat awal, kontak, recovery, hak data dan kebijakan pembatasan |
| Dependensi planned | Join, Agreement, Workspace, Trust, operasi platform; domain-model, access-data, integrations-events, quality-operations |
| Cakupan | 10 fitur substantif, 60 AC khusus fitur + 6 AC bersama, pemetaan seluruh 22 BR |

## 1. Cara membaca dan batas kesiapan
Semua detail layar, field konseptual, nama error/event dan prosedur di dokumen ini adalah **U — usulan turunan** dari sumber bisnis, bukan keputusan baru pemilik. Ketentuan B/U di BUS tetap menjadi acuan. Tidak ada pilihan framework, metode autentikasi tertentu, vendor integrasi, harga, SLA numerik, bukti legalitas atau temuan pelanggan yang diasumsikan tersedia.

Paket fitur bukan satu tombol; setiap paket menguraikan langkah dan kontrak yang dapat dipecah menjadi backlog implementasi. Review-ready berarti cukup substantif untuk ditinjau lintas bisnis/produk, bukan semua blocker selesai. Approval kebijakan dan pengujian aplikasi belum dilakukan.

Nama status domain mengikuti BUS; status UI/operasi tambahan ditandai sebagai metadata proses, bukan lifecycle baru untuk proyek/hasil/pembayaran. Keanggotaan, mandat dan grant proyek selalu terpisah. Kata server di sini berarti penegakan sisi sistem yang tidak dapat dilampaui melalui UI, bukan keputusan stack teknis.

## 2. Kontrak bersama untuk SEMUA fitur

| ID | Aturan perilaku |
|---|---|
| C-01 | BR-IDENTITY-012/018: periksa identitas aktor, konteks organisasi/independen, otorisasi objek/tindakan, status efektif dan kebijakan pada baca serta saat mutasi. Deny jika syarat wajib gagal/tidak dapat dievaluasi; jangan memakai otoritas konteks lain. Sembunyinya tombol bukan penegakan akses. |
| C-02 | BR-IDENTITY-022: mutasi memuat versi objek yang dibaca dan ID aksi logis. Konflik versi/otoritas: jangan overwrite, muat ulang hasil aman dan minta peninjauan. Retry aksi yang sama tidak menggandakan perubahan domain atau acceptance. Masa penyimpanan ID/versi belum dipilih. |
| C-03 | BR-IDENTITY-019: perubahan penting harus mempunyai bukti keputusan konsisten: actor, konteks/pihak, objek/versi, sumber otoritas, waktu efektif/rekam, hasil, alasan relevan dan referensi persetujuan. Jangan tulis token/kredensial atau isi dokumen privat ke log/notifikasi. |
| C-04 | Setiap layar memiliki empty (data benar-benar kosong), loading (belum tahu hasil), success (hasil tersimpan dan dapat ditelusuri), validation-error (field/aturan), access-denied, conflict, dependency-unavailable dan unknown-save-result. Unknown direkonsiliasi sebelum retry; draft pengguna dapat dipertahankan tanpa mempertahankan data/akses privat yang dicabut. |
| C-05 | Notifikasi adalah status terpisah: pending/sent/failed sebagai usulan metadata delivery. Pengiriman bukan acceptance, failure tidak membatalkan perubahan sah. Retry delivery tidak mengulangi perubahan domain. Penerima/isi minimum diperiksa kembali sebelum kirim; kanal final DEC-009. |
| C-06 | Semua waktu keputusan memakai sumber waktu sistem dan urutan keputusan yang konsisten. Waktu efektif di UI ditampilkan jelas zona waktunya. Angka TTL, batas teks, daftar role/cakupan, metode konfirmasi, kebijakan ekspor/retensi adalah parameter belum diputuskan, bukan nilai default rekaan. Konfigurasi yang wajib belum ada -> tahan aksi bergantung dan catat blocker. |
| C-07 | BR-IDENTITY-014/020: riwayat dan atribusi tidak ditimpa karena nama berubah/orang keluar; publikasi/koreksi/ekspor mengikuti hak dan izin data. Tidak menghapus bukti pihak lain atau menyalin data proyek ke profil publik. Status verified hanya berasal dari pemeriksaan yang sah dan cakupannya ditampilkan. |
| C-08 | Suspend/revoke yang efektif langsung menolak tindakan baru yang bergantung. Proses pencarian dampak/notifikasi boleh belum selesai, tetapi tidak mempertahankan hak lama. Perubahan yang bersaing diputuskan terhadap versi/status efektif saat commit; aksi sah yang sudah selesai sebelum revoke tetap historis. |

Kode alasan konseptual untuk komunikasi antarproses: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, EXPIRED_OR_REVOKED, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, SAVE_UNCONFIRMED. Ini belum kontrak API/HTTP final; detail pesan tidak boleh membocorkan identitas/kasus yang tak berhak dilihat pengguna.

## 3. Peta layar dan batas objek
| Layar konseptual | Aksi pokok | Batas |
|---|---|---|
| Daftar/Masuk; Profil saya; Tutup akun | Konfirmasi kontak, persona, perubahan kontak, recovery, closure | Akun manusia bukan organisasi; kredensial/metode autentikasi masih keputusan teknis/kebijakan |
| Organisasi saya; Profil organisasi | Buat draf, edit, konfirmasi klaim, lihat status | Admin awal bukan mandat bisnis; pemeriksaan Trust terpisah |
| Anggota; Undangan | Undang/terima/tolak/cabut, role, suspend/end/restore | Tidak membuat partisipasi atau grant proyek |
| Kewenangan | Dasar mandat awal, proposed/terima/tolak/revoke/ganti | Cakupan bisnis eksplisit; tidak sama dengan role administrasi |
| Pemilih konteks | Pribadi/independen/organisasi | Pilihan konteks tidak menambah hak |
| Perlu pengganti | Daftar dampak, rujuk persetujuan handoff | Admin tidak otomatis melihat isi semua proyek |
| Bantuan identitas | Kasus, bukti, putusan, keberatan | Reviewer terpisah dari pemohon; dukungan bukan pengambil keputusan proyek |
| Riwayat objek | Baca jejak, koreksi tertaut, ajukan ekspor | Field dan cakupan difilter sesuai hak |
| Status organisasi; Data saya/organisasi | Restricted/arsip/restore; permintaan data | Hak historis dan retensi belum final |

Field ID, status, actor dan source-authorization merupakan milik sistem; input klien hanya usulan aksi. Wajib/opsional di tabel fitur mengikuti tahap transisi, bukan berarti seluruh field harus diminta pada layar awal. Referensi bukti harus memiliki aturan akses sendiri; menyimpan sebuah URL/ref tidak membuat bukti publik.

## 4. Inventaris fitur
| ID | Fitur | Fase | AC khusus |
|---|---|---|---|
| FEAT-IDENTITY-001 | Akun, kontak, persona dan pemulihan/penutupan | P1 usulan | AC-IDENTITY-001–006 |
| FEAT-IDENTITY-002 | Draf organisasi, duplikat dan status pemeriksaan | P1 usulan | AC-IDENTITY-007–012 |
| FEAT-IDENTITY-003 | Undangan dan penerimaan keanggotaan | P1 usulan | AC-IDENTITY-013–018 |
| FEAT-IDENTITY-004 | Pengelolaan role dan lifecycle membership | P1 usulan | AC-IDENTITY-019–024 |
| FEAT-IDENTITY-005 | Mandat awal, pemberian, penerimaan dan pencabutan | P1 usulan | AC-IDENTITY-025–030 |
| FEAT-IDENTITY-006 | Konteks bertindak dan pemeriksaan kewenangan | P1 usulan | AC-IDENTITY-031–036 |
| FEAT-IDENTITY-007 | Dampak pencabutan dan serah terima penugasan | P1 usulan | AC-IDENTITY-037–042 |
| FEAT-IDENTITY-008 | Koreksi, sengketa, pemulihan admin dan batas bantuan | P1 usulan | AC-IDENTITY-043–048 |
| FEAT-IDENTITY-009 | Audit dan riwayat persetujuan/hak | P1 usulan | AC-IDENTITY-049–054 |
| FEAT-IDENTITY-010 | Pembatasan/arsip organisasi dan permintaan hak data | P1 usulan | AC-IDENTITY-055–060 |


<a name="alur-feat-identity-001"></a>

## FEAT-IDENTITY-001 — Akun, kontak, persona dan pemulihan/penutupan

Pemilik akun membuktikan kontaknya lalu memilih kapasitas pribadi atau wakil organisasi. Saat memulihkan akun, periksa kembali hak yang masih berlaku sebelum membuka pekerjaan lama.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengguna mendaftar"] --> B["Buktikan kontrol kontak"]
  B --> C{"Bukti kontak berlaku?"}
  C -->|Ya| D["Aktifkan akun pribadi"]
  C -->|Tidak| E["Pertahankan status menunggu konfirmasi"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Akun, kontak, persona dan pemulihan/penutupan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-02, BP-04, BP-07, BP-10, BP-12, BP-13, BP-17, BP-18; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-001, BR-IDENTITY-004, BR-IDENTITY-005, BR-IDENTITY-014, BR-IDENTITY-016, BR-IDENTITY-020, BR-IDENTITY-021; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pengguna untuk akun sendiri; operasi hanya pada kasus pemulihan/penangguhan yang ditugaskan. Akun pending/suspended/closure-requested hanya mendapat jalur konfirmasi/pemulihan/permintaan yang dibatasi. |
| Dependensi | Layanan autentikasi/konfirmasi kontak konseptual; FEAT-IDENTITY-008 untuk kasus pemulihan, 007 untuk dampak, 010 untuk hak data. Penyedia autentikasi belum dipilih (DEC-012). |

### Alur, layar dan tindakan
1. Pada Daftar/Masuk pengguna memasukkan kontak dan nama tampilan. Sistem membuat pending-contact atau memberi respons pemulihan yang tidak membocorkan keberadaan akun lain.
2. Pengguna menyelesaikan pembuktian kontrol kontak yang masih berlaku; akun menjadi active. Pengulangan konfirmasi tidak membuat akun kedua.
3. Pada Profil saya pengguna memperbarui nama dan dapat menambahkan persona profesional independen. Identitas keahlian lanjut diserahkan ke capability.
4. Perubahan kontak memakai usulan kontak baru, membuktikan kontrol baru dan otoritas atas akun lama melalui metode yang disahkan; kontak lama tidak ditimpa sebelum syarat selesai. Pending invitation tidak otomatis dipindah ke orang lain.
5. Pada Tutup akun pengguna melihat dampak/admin terakhir dan mengonfirmasi. Simpan closure-requested, hentikan aksi bisnis, buat tindak lanjut serah terima; closed hanya setelah pemeriksaan yang disyaratkan. Riwayat keputusan tidak dihapus otomatis.
6. Pemulihan suspended memerlukan kasus berwenang, bukan daftar ulang; active kembali tidak membatalkan mandat/grant yang sudah dicabut.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| display_name | teks wajib | Pengguna sendiri; label dapat ditampilkan sesuai konteks | Tidak kosong; format/panjang mengikuti parameter UI yang disahkan, bukan nama legal terverifikasi |
| contact_candidate / contact_binding | jenis+nilai+status wajib untuk konfirmasi | Privat bagi pengguna dan operasi kasus; admin hanya kontak anggota yang diperlukan | Kandidat baru pending, binding efektif terpisah; bukti konfirmasi memiliki masa berlaku konfigurasi |
| professional_persona_id | ID opsional | Pemilik; publikasi profil lewat capability | Satu persona milik akun; tidak membuat organisasi otomatis |
| closure_reason / impact_ack | teks opsional + persetujuan dampak wajib saat tutup | Pemilik/operasi kasus | Atribusi account_id lama tetap; keputusan akhir mencatat kasus dan kebijakan |

### Status, kondisi alternatif dan efek
- **Transisi:** Akun: pending-contact→active; active→suspended oleh operasi berwenang; suspended→active setelah review; active/suspended→closure-requested→closed. Pemulihan closure-requested/closed tidak diasumsikan otomatis; diarahkan ke kasus DEC-011/012.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Belum ada akun: form onboarding; sedang konfirmasi: tampilkan status menunggu tanpa hak proyek; salah/kedaluwarsa: tawarkan proses baru; kehilangan respons simpan: baca status sebelum mengulang. Suspended bukan alasan membuat akun pengganti yang mewarisi hak. Tutup akun menampilkan ringkasan dampak dengan data minimum. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit konfirmasi, perubahan kontak, status dan permintaan penutupan tanpa menyimpan bukti rahasia mentah. Pemberitahuan perubahan kontak ke pihak yang memang berhak sesuai kanal DEC-009; kegagalan pesan tidak mengaktifkan kontak baru atau membatalkan status yang sudah sah. Persona tidak memberi label verified.
- **Batas/keputusan terbuka:** DEC-007/011/012 memblokir metode autentikasi/pemulihan final, kebijakan data, masa konfirmasi dan nilai batas. SSO/MFA/penyedia tertentu tidak diklaim tersedia.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-001 | kontak baru belum dikonfirmasi | pengguna menyelesaikan pendaftaran tanpa pembuktian kontak | akun tetap pending-contact dan aksi bisnis/proyek ditolak; tidak membuat membership/mandat | BR-IDENTITY-001, BR-IDENTITY-004, BR-IDENTITY-005 |
| AC-IDENTITY-002 | akun active milik D dan tanpa perusahaan | D membuat persona independen | persona terhubung ke account_id D dan organisasi fiktif tidak dibuat; akses proyek tetap memerlukan Join | BR-IDENTITY-001, BR-IDENTITY-021 |
| AC-IDENTITY-003 | akun mempunyai kontak lama yang sah | usulan kontak baru belum lulus verifikasi atau diminta orang berbeda | kontak efektif dan kepemilikan akun tidak berganti; undangan tidak dipindah otomatis | BR-IDENTITY-004 |
| AC-IDENTITY-004 | admin efektif terakhir mengonfirmasi permintaan penutupan | closure-requested berhasil disimpan | aksi bisnis dihentikan, kasus serah terima/pemulihan dicatat, organisasi dan riwayat tidak dihapus | BR-IDENTITY-014, BR-IDENTITY-016, BR-IDENTITY-020 |
| AC-IDENTITY-005 | akun suspended mempunyai mandat revoked | operasi berwenang memulihkan akun | akun dapat active kembali tetapi mandat revoked tetap tidak efektif dan grant lama tidak hidup otomatis | BR-IDENTITY-005, BR-IDENTITY-014 |
| AC-IDENTITY-006 | permintaan pendaftaran diulang atau akun sudah ada | pengguna mengirim ulang setelah respons jaringan hilang | tidak ada akun/relasi organisasi ganda; respons publik tidak mengungkap rincian privat akun yang ada | BR-IDENTITY-001, BR-IDENTITY-004 |


<a name="alur-feat-identity-002"></a>

## FEAT-IDENTITY-002 — Draf organisasi, duplikat dan status pemeriksaan

Saat seseorang mendaftarkan perusahaan yang namanya mirip dengan perusahaan lain, simpan draf dan alasan pemeriksaan. Kesamaan nama saja belum cukup untuk menggabungkan dua perusahaan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pendiri mengisi draf organisasi"] --> B["Periksa identitas dan kandidat duplikat"]
  B --> C{"Ada indikasi duplikat?"}
  C -->|Ya| D["Teruskan ke pemeriksaan identitas"]
  C -->|Tidak| E["Lanjutkan proses pendaftaran draf"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Draf organisasi, duplikat dan status pemeriksaan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-02, BP-04, BP-07, BP-10, BP-12, BP-13, BP-17; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-001, BR-IDENTITY-005, BR-IDENTITY-006, BR-IDENTITY-017, BR-IDENTITY-022; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Akun active sebagai pemrakarsa; admin penyiapan hanya organisasi sendiri. Operasi meninjau klaim/duplikat lewat kasus 008. Pengguna lain hanya melihat informasi yang dipublikasikan. |
| Dependensi | 001 akun; 008 pemeriksaan klaim; 005 mandat awal; sumber hasil pemeriksaan Trust masih kontrak planned. |

### Alur, layar dan tindakan
1. Dari Organisasi saya pengguna memilih Buat organisasi, mengisi nama, lokasi, kontak organisasi dan sumber klaim.
2. Sistem menampilkan kandidat kemiripan dengan data publik minimum atau indikasi perlu review; tidak memperlihatkan kontak privat/anggota organisasi lain.
3. Pengguna memilih melanjutkan draf atau meminta bergabung melalui admin organisasi yang ada. Permintaan tidak otomatis memberi keanggotaan.
4. Simpan draft dengan ID terpisah dari akun; pemrakarsa menjadi admin penyiapan secara atomik.
5. Setelah minimum lengkap dan konfirmasi klaim, aktifkan operasional. Tampilkan label belum diperiksa, beserta sumber klaim sendiri.
6. Jika ingin mewakili organisasi, arahkan ke proses mandat awal. Koreksi nama tidak mengubah ID/atribusi historis; penggabungan organisasi memerlukan review terpisah.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| organization_id / version | ID+versi sistem wajib | Admin organisasi; ID publik hanya sesuai publikasi | Tidak diganti saat nama/kontak dikoreksi |
| organization_name / location | teks/lokasi wajib saat active | Draf privat; field publik hanya yang dipilih | Nama sama bukan identitas sama; lokasi cukup bagi segmen yang belum final |
| organization_contact / claim_source_ref | kontak+referensi sumber wajib saat active | Kontak privat kecuali diizinkan; bukti hanya reviewer sah | Kontak organisasi bukan kontak login; pemeriksaan terpisah |
| operational_status / verification_summary | status operasional+ringkasan pemeriksaan sistem | Tampilkan lingkup/tanggal yang boleh dibagikan | Admin tidak menulis verified; hasil pemeriksaan bertanggal dan bersumber |

### Status, kondisi alternatif dan efek
- **Transisi:** Tidak ada→draft→active operasional; restricted/archived dikelola 010. Verification_summary terpisah dan hanya diperbarui dari keputusan pemeriksaan yang sah, bukan toggle profil.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Organisasi saya kosong memberi aksi buat atau minta undangan. Pencarian duplikat loading tidak menganggap hasil nihil; error memberi retry. Konflik versi profil meminta muat ulang dan rekonsiliasi, tidak menimpa field baru. Status belum diperiksa tetap terlihat setelah aktivasi. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit pembuatan/aktivasi/koreksi dan sumber klaim; tidak memberi mandat atau grant proyek. Pemberitahuan draf hanya pemrakarsa; permintaan review ke reviewer kasus, tidak menyebarkan bukti ke semua anggota.
- **Batas/keputusan terbuka:** DEC-005/006/011 menentukan standar pemeriksaan/duplikat. Nomor legal, negara atau dokumen tertentu tidak diwajibkan universal sebelum segmen diputuskan. Tidak ada merge otomatis di P1.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-007 | akun active dan data draf valid | pengguna menyimpan organisasi | organisasi ber-ID baru dan admin penyiapan dibuat satu kali; tidak ada mandat bisnis/grant proyek | BR-IDENTITY-001, BR-IDENTITY-006 |
| AC-IDENTITY-008 | draf berisi informasi minimum dan konfirmasi klaim | admin mengaktifkan organisasi | operasional active, label belum diperiksa tetap, dan pembayaran paket tidak mengubah label | BR-IDENTITY-005 |
| AC-IDENTITY-009 | ada organisasi dengan nama/domain mirip | pengguna membuat draf lain | tampilkan kandidat publik minimum atau jalur review; tidak merge, takeover atau menampilkan anggota/kontak privat | BR-IDENTITY-017 |
| AC-IDENTITY-010 | profil telah dibaca versi v dan admin lain memperbaruinya | pengguna menyimpan memakai v | perubahan usang ditolak dengan jalur rekonsiliasi; data terbaru tidak tertimpa | BR-IDENTITY-022 |
| AC-IDENTITY-011 | admin penyiapan tanpa mandat awal yang diperiksa | ia mencoba menyetujui kontrak atau hasil | aksi ditolak dan ditawarkan proses permohonan mandat tanpa status verified rekaan | BR-IDENTITY-006 |
| AC-IDENTITY-012 | pengguna bukan admin organisasi target | ia mengubah ID target pada permintaan edit/aktivasi | server menolak tanpa membuka draf privat; tidak ada perubahan organisasi | BR-IDENTITY-001, BR-IDENTITY-005 |


<a name="alur-feat-identity-003"></a>

## FEAT-IDENTITY-003 — Undangan dan penerimaan keanggotaan

Wakil perusahaan mengirim undangan kepada orang tertentu. Setelah penerima yang dituju menyetujui, periksa bahwa ia muncul dalam daftar anggota organisasi yang benar.

**Alur fitur**

```mermaid
flowchart TD
  A["Wakil mengundang anggota"] --> B["Penerima membuka undangan dan menjawab"]
  B --> C{"Target dan undangan masih sah?"}
  C -->|Ya| D["Catat penerimaan keanggotaan"]
  C -->|Tidak| E["Tolak penerimaan dan periksa undangan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Undangan dan penerimaan keanggotaan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-02, BP-04, BP-08, BP-12, BP-13; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-004, BR-IDENTITY-007, BR-IDENTITY-008, BR-IDENTITY-022; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Admin aktif dengan izin undang dan role yang boleh diberikan; target akun aktif dengan kontak terkonfirmasi yang cocok. Undangan tidak membuktikan pekerjaan/mandat perusahaan. |
| Dependensi | 001 konfirmasi kontak; 002 organisasi eligible; 004 role/membership; 009 audit. Kebijakan masa berlaku/kanal DEC-009/012. |

### Alur, layar dan tindakan
1. Pada Anggota→Undang, admin memilih kontak target dan role dari daftar yang ia boleh berikan; sistem menampilkan organisasi, pengundang dan batas akses.
2. Konfirmasi menerbitkan pending beserta expiry_at dari konfigurasi, bukan angka tertanam. Pesan mengandung informasi minimum.
3. Target masuk/menyelesaikan akun, membaca ringkasan undangan dan menerima atau menolak. Server memeriksa target, status undangan, waktu efektif, status organisasi, role dan otoritas pengundang terbaru.
4. Penerimaan membuat satu membership aktif secara atomik; tidak membuat mandat atau grant proyek. Penolakan hanya mengubah undangan.
5. Admin dapat mencabut pending. Resend hanya mengirim ulang pesan tanpa memperpanjang expiry_at; pengganti terbit dengan ID baru setelah pending lama revoked.
6. Jika target sudah anggota active, tampilkan keadaan yang ada; jangan menjadikan undangan sebagai jalan menaikkan role diam-diam.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| organization_id / inviter_id / offered_role | ID+role wajib | Admin organisasi dan target setelah pembuktian hak melihat undangan | Role harus termasuk allowed_assignment_roles saat penerbitan dan penerimaan |
| target_contact_binding | kontak target wajib | Privat admin relevan dan target; bukan daftar kontak global | Akun berbeda atau kontak belum terbukti tidak boleh menerima |
| invitation_id / status / expiry_at | ID+status+waktu sistem wajib | Pihak relevan | Diterima hanya jika waktu efektif sebelum expiry_at; saat sama dengan batas sudah tidak berlaku (usulan DEC-012) |
| acceptance_ref / membership_id / expected_version | referensi penerimaan+ID hasil+versi | Target/admin sesuai lingkup; bukti di audit | Accepted hanya bersama membership tersimpan; satu hasil untuk permintaan ulang |

### Status, kondisi alternatif dan efek
- **Transisi:** pending→accepted/declined/revoked/expired, terminal per ID; penerimaan ulang accepted mengembalikan hasil yang sama tanpa mengubah hak. Penerbitan pengganti berbeda dari resend.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Daftar kosong berarti belum mengundang, bukan gagal memuat. Detail undangan tanpa otorisasi menampilkan pesan terbatas. Loading kirim/terima menghindari klik ganda; timeout membaca status. Undangan usang/cabut/habis memiliki aksi minta undangan baru; otoritas pengundang hilang memerlukan admin sah. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit issued/accepted/declined/revoked/expired dan konflik; notifikasi target/pengundang sesuai hak. Delivery failed terpisah dari status pending; pesan terkirim bukan penerimaan. Tidak ada auto-join proyek.
- **Batas/keputusan terbuka:** Umur undangan dan role konkret tetap DEC-006/012. Invite profesional ke pekerjaan ditangani Join, tidak membuat membership.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-013 | admin sah dan target belum menjadi anggota | target cocok dan aktif menerima pending sebelum batas | satu membership active dibuat dan undangan accepted; mandat/grant proyek tidak dibuat | BR-IDENTITY-004, BR-IDENTITY-007 |
| AC-IDENTITY-014 | tautan diteruskan ke akun berkontak berbeda atau belum terkonfirmasi | akun itu menekan Terima | ditolak tanpa membuat membership atau memperlihatkan data anggota privat | BR-IDENTITY-004 |
| AC-IDENTITY-015 | pending mempunyai batas waktu T atau sudah revoked | penerimaan terjadi pada/setelah T atau sesudah pencabutan | tidak ada aktivasi membership; status terminal yang benar terlihat pihak berhak | BR-IDENTITY-008, BR-IDENTITY-022 |
| AC-IDENTITY-016 | pending sudah diterima sah lalu respons hilang | penerimaan sama diulang | hasil membership_id yang sama dikembalikan tanpa membership/role baru | BR-IDENTITY-008 |
| AC-IDENTITY-017 | pending dibuat oleh admin yang sudah kehilangan izin | target mencoba menerima | otoritas diperiksa ulang dan penerimaan ditolak; minta admin sah menerbitkan baru | BR-IDENTITY-022 |
| AC-IDENTITY-018 | pending ingin dikirim ulang lalu diganti | admin melakukan Resend lalu Terbitkan pengganti | Resend menjaga expiry_at lama; pengganti merevoke pending lama, memiliki ID baru dan tidak menjadikan pesan sebagai acceptance | BR-IDENTITY-007, BR-IDENTITY-008 |


<a name="alur-feat-identity-004"></a>

## FEAT-IDENTITY-004 — Pengelolaan role dan lifecycle membership

Pengelola mencatat perubahan peran anggota beserta waktu berlakunya. Saat anggota mengundurkan diri, periksa juga penugasan yang masih membutuhkan pengganti.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengelola mengubah peran"] --> B["Periksa mandat dan dampak pada pengelolaan"]
  B --> C{"Perubahan diizinkan?"}
  C -->|Ya| D["Simpan peran dan waktu efektif"]
  C -->|Tidak| E["Tahan perubahan dan tampilkan syarat"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Pengelolaan role dan lifecycle membership; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-04, BP-08, BP-09, BP-12, BP-19; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-002, BR-IDENTITY-013, BR-IDENTITY-014, BR-IDENTITY-016, BR-IDENTITY-022; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Admin berizin manage_members pada organisasinya; anggota dapat meminta keluar sendiri. Penangguhan pengaman operasi memerlukan kasus/otoritas tersendiri, bukan role admin organisasi lain. |
| Dependensi | 003 membership awal; 005 mandat; 007 dampak; 008 pemulihan admin; 009 audit. Daftar role/hak pemberian DEC-006. |

### Alur, layar dan tindakan
1. Pada Anggota, admin membaca daftar terbatas organisasi dengan role/status/versi dan membuka detail yang ia boleh lihat.
2. Untuk ganti role, tampilkan role yang boleh diberikan serta dampak. Admin tidak boleh memberi role lebih luas dari otoritas pemberiannya.
3. Sebelum simpan periksa versi dan penjagaan admin efektif terakhir; admin pengganti harus sudah aktif, undangan pending tidak cukup.
4. Suspend/end mematikan eligibility representasi dan menghasilkan catatan dampak 007. Permintaan keluar normal mengikuti penjagaan admin terakhir; kejadian pengaman boleh langsung suspend dengan kasus dan tindak lanjut.
5. Restore suspended→active tidak mengaktifkan mandat/grant yang sudah dinonaktifkan; antarmuka menunjukkan perlu persetujuan baru.
6. Ended tetap historis. Rejoin memakai episode membership baru melalui 003, bukan mengubah tanggal/ID episode ended.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| membership_id / organization_id / account_id | ID sistem wajib | Admin relevan dan anggota sendiri | Satu episode active efektif untuk pasangan akun/organisasi; ended historis tetap |
| administrative_role / expected_version | role+versi wajib untuk ubah | Admin sesuai otoritas pemberian | Allowed role dan jumlah admin efektif diperiksa pada saat commit, bukan hitung UI saja |
| status / effective_at / reason | status+waktu; alasan wajib untuk admin suspend/end | Anggota terdampak dan admin sesuai kebutuhan | Aksi perubahan tidak menerima target organisasi dari konteks lain |
| restoration_ack / impact_ref | persetujuan jika role berubah + referensi dampak | Pihak terkait, bukan semua data proyek | Restore tidak memulihkan mandat/grant secara implisit |

### Status, kondisi alternatif dan efek
- **Transisi:** active→suspended→active; active/suspended→ended terminal. Role change terpisah dari status. Ended→active tidak diizinkan pada membership_id lama.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Tampilkan role berbeda dari mandat dan proyek. Admin terakhir mendapat penjelasan serta aksi undang/aktifkan pengganti; jangan memberi pesan sukses palsu. Konflik versi atau dua admin keluar bersamaan mewajibkan muat ulang. Hak baca detail dibatasi; pengguna luar tidak dapat mendaftar anggota. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit perubahan role/status dan penolakan; notifikasi minimum kepada anggota/admin/koordinator terdampak melalui 007. Tidak mengubah perjanjian, status hasil atau pembayaran; riwayat role lama bertanggal tetap.
- **Batas/keputusan terbuka:** DEC-006/011 mengatur role konkret, keadaan admin efektif dan operasi pengaman. Pengelolaan anggota bukan modul HR/kontrak kerja.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-019 | admin berizin mengelola organisasi A dan role boleh diberikan | ia mengganti role anggota A dengan versi terbaru | role administratif berubah dan tercatat; mandat serta grant proyek tidak ditambah | BR-IDENTITY-002 |
| AC-IDENTITY-020 | anggota active mempunyai mandat dan akses representasi | admin sah melakukan suspend/end | membership berubah, representasi yang bergantung langsung tidak efektif; catatan dampak dibuat dan sejarah tetap | BR-IDENTITY-013, BR-IDENTITY-014 |
| AC-IDENTITY-021 | membership suspended pernah kehilangan mandat/grant | admin memulihkan membership | status membership active saja; mandat/grant lama tetap memerlukan keputusan baru | BR-IDENTITY-013 |
| AC-IDENTITY-022 | hanya satu admin efektif tersisa tanpa pengganti aktif | permintaan keluar/demotion/end normal akan menghilangkannya | aksi normal ditolak dan jalur pengganti/pemulihan tersedia; suspend pengaman terotorisasi tetap mungkin | BR-IDENTITY-016 |
| AC-IDENTITY-023 | dua admin memakai snapshot sebelum perubahan terakhir | keduanya mencoba keluar/menurunkan role admin | invariant admin efektif terakhir tetap dijaga dan aksi usang ditolak tanpa menimpa | BR-IDENTITY-016, BR-IDENTITY-022 |
| AC-IDENTITY-024 | episode membership ended dan pengguna ingin kembali | admin mengirim undangan baru yang diterima sah | buat episode membership baru; jangan mengaktifkan ID lama atau mengembalikan hak proyek lama | BR-IDENTITY-013, BR-IDENTITY-014 |


<a name="alur-feat-identity-005"></a>

## FEAT-IDENTITY-005 — Mandat awal, pemberian, penerimaan dan pencabutan

Mandat menjawab pertanyaan “tindakan apa yang boleh saya lakukan atas nama siapa?” Periksa pemberi, penerima, ruang lingkup dan masa berlaku sebelum memakai mandat untuk menyetujui sesuatu.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemberi mengusulkan mandat"] --> B["Periksa hak pemberi dan lingkup tindakan"]
  B --> C{"Syarat pemberian dan penerimaan terpenuhi?"}
  C -->|Ya| D["Catat mandat beserta masa berlaku"]
  C -->|Tidak| E["Tahan penggunaan mandat"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Mandat awal, pemberian, penerimaan dan pencabutan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-04, BP-06 §6.2, BP-08, BP-09, BP-10, BP-12; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-003, BR-IDENTITY-006, BR-IDENTITY-009, BR-IDENTITY-010, BR-IDENTITY-013, BR-IDENTITY-022; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pemberi mandat dengan otoritas pemberian yang tercatat; penerima anggota active untuk organisasi tersebut (usulan DEC-006); reviewer kasus terpisah dari pemohon untuk mandat awal. Admin biasa tidak otomatis eligible. |
| Dependensi | 002 klaim organisasi; 004 eligibility; 008 kasus dasar mandat awal; 006 pemeriksaan aksi; 007 pencabutan; 009 audit. Standar bukti DEC-005/006/011. |

### Alur, layar dan tindakan
1. Pemrakarsa mengajukan dasar otoritas awal pada Kewenangan→Ajukan mandat awal. Sistem menyimpan kasus/bukti terbatas; belum ada mandat active.
2. Reviewer yang ditugaskan memeriksa kebijakan dan dasar otoritas. Hasil pemeriksaan bukan label legal otomatis; keputusan yang memenuhi kebijakan dapat menjadi dasar penerbitan proposed oleh otoritas yang dicatat.
3. Pemberi yang sah memilih penerima, organisasi, jenis tindakan, objek/proyek bila dibatasi, masa efektif/batas waktu jika berlaku, dasar dan cakupan pemberian.
4. Server memastikan pemberi berwenang memberi cakupan tersebut. Penerima membaca dan menerima/menolak; tidak boleh menerima usulan perluasan yang ia tetapkan sendiri.
5. Sebelum active, periksa ulang seluruh dasar/pemberi/membership dan versi. Mandat belum efektif sebelum effective_from dan sesudah expires_at bila ada.
6. Perluasan membuat proposed versi baru; mandat lama tetap lingkup lama. Saat pengganti diterima sah, hentikan versi lama dan aktifkan versi pengganti sebagai satu keputusan, tidak menumpuk cakupan keduanya. Pengurangan mendesak melalui pencabutan dahulu.
7. Pencabutan/kedaluwarsa menolak aksi berikutnya, memicu catatan dampak. Pemulihan akun/membership tidak mengaktifkan mandat terminal.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| mandate_id / organization_id / recipient_membership_id | ID wajib | Pemberi/penerima/reviewer sesuai cakupan | Penerima harus episode membership eligible, tidak ID keanggotaan organisasi lain |
| action_scopes / resource_scope | daftar cakupan wajib; batas objek bila relevan | Pihak mandat; ringkasan ke pemilik akses relevan | Subset otoritas pemberi; kosong/belum dikenal ditolak, tidak diterjemahkan sebagai semua hak |
| authority_source_ref / issuer_ref / acceptance_ref | referensi sumber+pemberi wajib; persetujuan wajib untuk active | Bukti privat hanya kasus berhak | Sumber dapat ditelusuri; reviewer bukan pemohon; self-approval perluasan ditolak |
| effective_from / expires_at / replaces_id / version | waktu awal wajib, batas opsional sesuai kebijakan; versi wajib | Pihak terkait | Batas akhir jika ada lebih besar awal; satu versi efektif setelah penggantian |

### Status, kondisi alternatif dan efek
- **Transisi:** proposed→active/declined/revoked; active→revoked/expired. Penggantian adalah proposed baru; versi lama revoked dengan alasan replaced ketika pengganti aktif. Label ini alasan, bukan status tambahan pada BUS. Dasar pemberi berubah: tinjau menurut DEC-006, jangan memberi perluasan baru otomatis.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Daftar mandat kosong memberi Ajukan dengan penjelasan admin bukan wakil otomatis. Proses awal menampilkan menunggu review, tanpa tombol aktivasi mandiri. Cakupan dan versi terlihat sebelum Terima. Error bukti/otoritas tidak cukup menahan aktivasi; konflik memerlukan review ulang, bukan klik ulang paksa. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit keputusan dasar, cakupan, pemberi, penerima, versi, acceptance dan revoke; beri notifikasi hanya pihak relevan dan koordinator terdampak. Notifikasi bukan persetujuan. Kegagalan integrasi audit kritis tidak boleh menghasilkan sukses pemberian yang tak tercatat (kontrak penyimpanan konseptual).
- **Batas/keputusan terbuka:** DEC-006 memblokir daftar cakupan/otoritas awal/kelanjutan mandat turunan. DEC-012 masa mandat. P1 tidak mencakup delegasi rekursif otomatis atau validasi legal kontrak.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-025 | pemrakarsa hanya admin penyiapan | ia mengajukan klaim mandat awal | kasus proposed/review tercatat tanpa mandat active; ia tidak dapat menyetujui klaimnya sendiri | BR-IDENTITY-006, BR-IDENTITY-009 |
| AC-IDENTITY-026 | pemberi sah menawarkan cakupan yang ia boleh berikan dan penerima eligible | penerima menyetujui versi terbaru | mandat active sesuai lingkup/waktu, dengan sumber dan acceptance; tidak otomatis menjadi grant proyek | BR-IDENTITY-003, BR-IDENTITY-009, BR-IDENTITY-010 |
| AC-IDENTITY-027 | pemberi mencoba cakupan di luar otoritasnya atau penerima menyetujui perluasan yang ia buat sendiri | aktivasi diminta | ditolak tanpa mandat tambahan atau peningkatan kewenangan | BR-IDENTITY-009 |
| AC-IDENTITY-028 | mandat lama lingkup X dan pengganti X+Y masih proposed | penerima belum menyetujui pengganti lalu menyetujuinya secara sah | sebelum persetujuan hanya X berlaku; setelah persetujuan satu versi pengganti efektif dan versi lama terminal bertanda replaced | BR-IDENTITY-010, BR-IDENTITY-022 |
| AC-IDENTITY-029 | membership penerima berakhir atau mandat dicabut/kedaluwarsa | aksi bisnis baru menggunakan mandat itu | aksi ditolak berdasarkan keadaan efektif; pemulihan membership tidak menghidupkan mandat terminal | BR-IDENTITY-013 |
| AC-IDENTITY-030 | pemberi kehilangan otoritas setelah proposed dibuat | penerima mencoba mengaktifkan usulan lama | validasi saat commit menolak aktivasi, mencatat alasan dan meminta pemberian baru oleh otoritas sah | BR-IDENTITY-009, BR-IDENTITY-022 |


<a name="alur-feat-identity-006"></a>

## FEAT-IDENTITY-006 — Konteks bertindak dan pemeriksaan kewenangan

Jika seseorang bekerja untuk dua perusahaan, ia memilih perusahaan yang diwakili sebelum bertindak. Saat berpindah perusahaan, periksa lagi izin untuk berkas atau proyek yang sedang dibuka.

**Alur fitur**

```mermaid
flowchart TD
  A["Pengguna memilih organisasi"] --> B["Periksa mandat dan izin objek untuk aksi"]
  B --> C{"Hak efektif mencakup tindakan?"}
  C -->|Ya| D["Izinkan aksi dalam konteks terpilih"]
  C -->|Tidak| E["Tolak akses dan sembunyikan data privat"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Konteks bertindak dan pemeriksaan kewenangan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-04, BP-06 §6.2, BP-07, BP-08, BP-09, BP-12, BP-13, BP-16; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-002, BR-IDENTITY-003, BR-IDENTITY-010, BR-IDENTITY-011, BR-IDENTITY-012, BR-IDENTITY-018, BR-IDENTITY-021; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pengguna aktif memilih konteks sendiri; pemilik akses/Join memasok grant yang sudah disetujui. Operasi tidak memperoleh konteks perusahaan pelanggan untuk mengambil keputusan bisnis. |
| Dependensi | 004 membership; 005 mandat; Join/Agreement/Workspace planned untuk partisipasi/grant dan resource policy. 009 log keputusan akses. Data entitlement tidak mengganti grant. |

### Alur, layar dan tindakan
1. Header menampilkan konteks aktif: pribadi, independen atau organisasi yang eligible. Nama organisasi sama dibedakan ID/atribut publik relevan.
2. Pengguna memilih konteks; sistem membuang tampilan data privat konteks lama, memuat ulang daftar yang boleh diakses, dan menampilkan label bertindak sebagai.
3. Pada setiap permintaan baca/ubah, periksa akun, organisasi bila ada, membership, mandat jika aksi representasi memerlukannya, partisipasi/grant proyek dan kebijakan resource. Gagal salah satu yang wajib berarti deny.
4. Sebelum aksi komersial/penerimaan hasil tampilkan organisasi/pihak dan cakupan otoritas untuk konfirmasi. Server menilai ulang saat simpan; UI yang menampilkan tombol bukan bukti kewenangan.
5. Kandidat hanya mendapat resource seleksi yang diizinkan; independen tidak perlu perusahaan, namun tetap memerlukan grant proyek.
6. Jika dasar akses tak dapat dievaluasi, jangan memakai hak konteks lain sebagai fallback. Jelaskan perlu muat ulang atau hubungi pihak berwenang dengan data minimum.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| acting_context / represented_party_id | jenis konteks+ID wajib per aksi | Pengguna sendiri dan audit relevan | Server tidak mempercayai label UI; party_id independen berbeda dari organisasi |
| action / resource_id / resource_version | identitas aksi/objek wajib | Kebijakan resource membatasi detail yang ditampilkan | Aksi/ID tidak dikenal ditolak; versi untuk mutasi |
| membership_ref / mandate_ref / participation_ref / grant_ref | referensi sesuai jenis aksi wajib | Rincian hanya pihak berwenang | Tidak menggabungkan grant organisasi berbeda; grant proyek saja tidak berarti boleh terima hasil |
| authorization_result / reason_code / policy_ref | hasil sistem | UI menerima alasan aman; rincian privat audit terbatas | Keputusan evaluated-again pada eksekusi, bukan hanya navigasi |

### Status, kondisi alternatif dan efek
- **Transisi:** Konteks UI berganti tidak mengubah lifecycle akun/anggota/mandat/proyek. Hasil allow/deny adalah keputusan per aksi, bukan grant baru. Resource tertunda seleksi tidak aktif hanya karena konteks dipilih.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Belum ada organisasi eligible: sediakan pribadi/independen yang sah. Loading konteks tidak menampilkan data lama sebagai hasil baru. Akses dicabut pada tab terbuka menutup detail yang tak boleh diakses dan menolak simpan. Error evaluasi menahan aksi tanpa membocorkan objek privat. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit actor/party/context/action/resource/decision/reason yang relevan, tanpa salinan isi resource. Pergantian konteks sendiri tidak mengirim notifikasi ke seluruh organisasi. Permintaan akses dapat diarahkan ke pemilik grant melalui proses Join, bukan auto-approve.
- **Batas/keputusan terbuka:** Matrix field/resource final tergantung access-data dan modul pemilik. Katalog aksi dan pihak berwenang belum disahkan DEC-006/011. Tidak membuat endpoint/framework final.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-031 | pengguna punya membership A dan B tetapi grant hanya proyek A | ia memakai konteks B membaca resource proyek A | ditolak; hak A tidak dipinjamkan ke B dan data konteks sebelumnya tidak muncul sebagai data B | BR-IDENTITY-002, BR-IDENTITY-003, BR-IDENTITY-012 |
| AC-IDENTITY-032 | admin organisasi tanpa mandat/peran penerimaan proyek | ia mencoba menerima hasil | ditolak; admin, paket berbayar dan status organisasi active tidak mengganti mandat/peran yang diperlukan | BR-IDENTITY-002, BR-IDENTITY-010 |
| AC-IDENTITY-033 | kandidat masih diseleksi | ia membuka data pelaksanaan privat | ditolak, sementara informasi seleksi yang disetujui tetap dapat dibaca sesuai grant terbatas | BR-IDENTITY-011 |
| AC-IDENTITY-034 | D independen punya partisipasi/peran proyek yang disetujui | D melakukan aksi dalam cakupannya | diizinkan atas identitas independen, tanpa membership/organisasi fiktif atau hak perusahaan lain | BR-IDENTITY-021 |
| AC-IDENTITY-035 | tab lama menampilkan aksi yang dulu diizinkan | mandat/grant dicabut sebelum permintaan disimpan | pemeriksaan saat eksekusi menolak aksi; tidak ada fallback ke organisasi lain atau otorisasi lama | BR-IDENTITY-010, BR-IDENTITY-012 |
| AC-IDENTITY-036 | operasi memegang role dukungan tetapi tidak ada kasus/grant resource | ia mencoba membaca dokumen atau mewakili perusahaan | ditolak tanpa membuat grant atau mengungkap isi dokumen privat | BR-IDENTITY-018 |


<a name="alur-feat-identity-007"></a>

## FEAT-IDENTITY-007 — Dampak pencabutan dan serah terima penugasan

Saat kewenangan seorang wakil dicabut, identifikasi pekerjaan terbuka yang memerlukan serah terima. Penggantinya perlu mempunyai mandat sendiri dan akses ke pekerjaan terkait.

**Alur fitur**

```mermaid
flowchart TD
  A["Mandat wakil berakhir"] --> B["Telusuri penugasan aktif yang bergantung"]
  B --> C{"Ada tugas yang membutuhkan pengganti?"}
  C -->|Ya| D["Teruskan daftar tugas untuk serah terima"]
  C -->|Tidak| E["Catat pencabutan dan hasil pemeriksaan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Dampak pencabutan dan serah terima penugasan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-08, BP-09, BP-12, BP-19; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-013, BR-IDENTITY-014, BR-IDENTITY-015, BR-IDENTITY-016; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pemilik perubahan membership/mandat; koordinator hanya melihat tanggung jawab proyek yang ia boleh kelola; pengganti dan pihak terdampak menyetujui melalui Join/Agreement. Admin organisasi melihat ringkasan yang diizinkan, bukan seluruh dokumen proyek. |
| Dependensi | 004/005 sumber pencabutan; 006 akses efektif; Join/Agreement/Workspace untuk penugasan dan persetujuan. 008 penanganan admin terakhir. |

### Alur, layar dan tindakan
1. Saat keluar/suspend/revoke, hitung dampak yang dapat dilihat pelaku dan catat sumber perubahan. Pemindaian yang belum lengkap ditandai belum lengkap.
2. Terapkan penghentian hak secara efektif bersama sumber perubahan. Daftar handoff boleh diproses bertahap, tetapi keterlambatan daftar tidak memperpanjang hak yang dicabut.
3. Buat item dampak per penugasan terdampak dengan pihak/koordinator dan sumber referensi; notifikasi minimum kepada pemilik tanggung jawab yang berhak.
4. Koordinator membuka daftar Perlu pengganti, mengusulkan orang eligible dan peran/lingkup yang sama atau perubahan yang ditinjau.
5. Persetujuan pihak terdampak dan penerimaan pengganti melalui modul pemilik mengaktifkan penugasan baru. Sampai sah, tidak ada pemindahan otomatis.
6. Catat handoff tertangani hanya setelah bukti persetujuan/penugasan baru ada, atau alasan tidak lagi perlu yang disetujui. Jangan tandai hasil diterima, tugas selesai, kontrak batal atau pembayaran lunas.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| impact_id / source_change_id | ID wajib | Pihak yang berkepentingan sesuai resource policy | Satu item efektif per sumber perubahan dan penugasan, retry tidak menggandakan |
| affected_assignment_ref / represented_party_id | referensi wajib | Admin mendapat ringkasan terbatas, koordinator sesuai proyek | Kaitan independen terpisah tidak ikut dicabut tanpa dasar |
| replacement_candidate / approval_refs | kandidat opsional; bukti wajib saat selesai handoff | Pihak persetujuan relevan | Kandidat eligible bukan bukti ia sudah menyetujui |
| impact_state / completeness / version | status penanganan+kelengkapan sistem | Koordinator/operasi kasus | Status handoff adalah metadata penanganan, bukan status tugas/hasil/pembayaran |

### Status, kondisi alternatif dan efek
- **Transisi:** Usulan metadata impact: identified→awaiting-decision→resolved; blocked bila data/persetujuan kurang. Bukan lifecycle proyek baru. Resolusi harus menyimpan persetujuan atau alasan sah, bukan sekadar pilih nama.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Daftar kosong dibedakan dari dampak belum berhasil dihitung. Loading dampak menampilkan akses sudah dihentikan bila benar; jangan menampilkan aman tanpa pemeriksaan. Error dependency menahan handoff, menyediakan retry/review manual. Konflik kandidat/versi memuat keadaan terbaru. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit source revoke dan resolusi handoff; notifikasi koordinator tidak menyertakan bukti personal yang privat. Integrasi proyek gagal tidak menghidupkan akses; simpan backlog dampak untuk retry terukur. Riwayat pihak semula tetap.
- **Batas/keputusan terbuka:** Akses historis DEC-007/011; persetujuan perubahan peran/kontrak diperinci Join/Agreement. Tidak mengambil alih keputusan komersial.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-037 | anggota memiliki penugasan representasi aktif | hak dasarnya dicabut saat daftar dampak belum tersedia | aksi representasi berikutnya langsung ditolak dan dampak ditandai belum lengkap, bukan menganggap tidak ada dampak | BR-IDENTITY-013 |
| AC-IDENTITY-038 | pegawai keluar dan pernah menyetujui hasil lama | catatan dampak dibuat | atribusi lama tetap sesuai kebijakan; tugas, penerimaan hasil dan pembayaran tidak otomatis selesai/berubah | BR-IDENTITY-014 |
| AC-IDENTITY-039 | koordinator memilih pengganti yang eligible | pihak terdampak atau pengganti belum menyetujui | handoff tetap menunggu, tidak ada grant/peran efektif baru | BR-IDENTITY-015 |
| AC-IDENTITY-040 | seluruh persetujuan perubahan relevan dan penerimaan pengganti tercatat | modul proyek mengonfirmasi penugasan baru | item handoff resolved dengan referensi bukti; status hasil/pembayaran tetap terpisah | BR-IDENTITY-015 |
| AC-IDENTITY-041 | admin terakhir hendak keluar normal tanpa pengganti admin aktif | ia meminta handoff proyek saja | sistem tetap menjaga syarat admin terakhir; handoff proyek tidak mengganti serah terima admin organisasi | BR-IDENTITY-016 |
| AC-IDENTITY-042 | sumber revoke diulang setelah timeout dan pengguna juga punya peran independen sah | pemrosesan dampak diulang | tidak ada item/grant ganda; hanya hubungan representasi yang bergantung dicabut, akses independen sah dievaluasi terpisah | BR-IDENTITY-013, BR-IDENTITY-014 |


<a name="alur-feat-identity-008"></a>

## FEAT-IDENTITY-008 — Koreksi, sengketa, pemulihan admin dan batas bantuan

Jika perusahaan kehilangan pengelola terakhir, petugas mencatat permintaan pemulihan dan bukti yang mendukungnya. Perubahan hak menunggu pemeriksaan oleh pihak yang berwenang.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemohon meminta pemulihan admin"] --> B["Penelaah memeriksa identitas dan dasar hak"]
  B --> C{"Bukti dan otoritas mencukupi?"}
  C -->|Ya| D["Catat tindakan pemulihan berlingkup"]
  C -->|Tidak| E["Minta bukti atau eskalasi kasus"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Koreksi, sengketa, pemulihan admin dan batas bantuan; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-02, BP-10, BP-12, BP-18, BP-19, BP-20; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-006, BR-IDENTITY-016, BR-IDENTITY-017, BR-IDENTITY-018, BR-IDENTITY-020; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pengguna mengajukan kasus miliknya; pihak terkait memberikan tanggapan terbatas; reviewer operasi yang ditugaskan meninjau dalam cakupan kasus. Reviewer bukan pemohon keputusan. |
| Dependensi | 001 pemulihan akun; 002 klaim/duplikat; 004 admin; 005 mandat; 009 audit; 010 permintaan data. Kebijakan bukti dan reviewer DEC-005/006/011/012. |

### Alur, layar dan tindakan
1. Pada Bantuan identitas pilih koreksi, sengketa organisasi, pemulihan admin terakhir atau dasar mandat awal. Identifikasi pemohon, organisasi, objek dan alasan tanpa meminta dokumen proyek yang tak relevan.
2. Kasus submitted diberi nomor dan lingkup akses. Petugas yang ditugaskan meminta bukti/tanggapan dari pihak yang perlu; bukti privat tidak dipublikasikan di profil.
3. Reviewer memeriksa kewenangan pemohon dan sumber bukti, termasuk pihak yang saat ini mengelola organisasi bila prosedur mengharuskan. Kemiripan nama/domain atau email biasa tidak cukup untuk pengambilalihan.
4. Simpan keputusan review dengan dasar, pembatasan, waktu dan reviewer; approved kasus bukan langsung mandat/grant universal. Jalankan hanya perubahan spesifik yang diotorisasi, dengan pemeriksaan terbaru.
5. Pemohon/pihak yang berhak dapat mengajukan keberatan yang menjadi record tertaut, bukan menimpa keputusan lama.
6. Jika akses bantuan proyek memang diperlukan, minta lingkup/dasar yang sah dan batasi tindakan; tidak boleh memakai kasus untuk menerima hasil atau mengubah biaya atas nama peserta.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| case_id / category / requester_id / subject_ref | ID+kategori+pemohon+subjek wajib | Pemohon dan reviewer ditugaskan; pihak lain hanya informasi yang perlu ditanggapi | Subjek diverifikasi; kategori legalitas/sengketa hasil diteruskan ke proses yang sesuai |
| evidence_refs / evidence_scope / response_refs | referensi bukti/tanggapan sesuai checklist | Reviewer berhak; bukan semua admin/anggota | Sumber/tanggal/cakupan tercatat; dokumen rahasia tidak disalin ke notifikasi |
| assigned_reviewer / decision / reason / policy_ref | reviewer+keputusan+alasan+kebijakan wajib saat putusan | Pihak menerima hasil yang boleh dibagikan | Reviewer tidak menyetujui klaim sendiri; belum ada kebijakan berarti kebutuhan keputusan, bukan auto-approve |
| authorized_change / appeal_of / version | perubahan spesifik; referensi banding opsional | Reviewer dan pemilik perubahan | Keputusan lama tetap; eksekusi perubahan dinilai ulang, tidak menjadi superadmin pelanggan |

### Status, kondisi alternatif dan efek
- **Transisi:** Usulan kasus: submitted→in-review→awaiting-evidence→in-review→decided→closed; keberatan membuat kasus tertaut. Ini status operasi, terpisah dari organization/account/mandate. Putusan dapat menyetujui/menolak/perlu keputusan, bukan menyimpulkan verified universal.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Kasus kosong memberi kategori dan bukti minimum; waiting-evidence menunjukkan yang kurang. Tidak berhak melihat kasus berarti detail tersembunyi. Loading upload/review tidak mengubah status identitas; bukti gagal tersimpan tidak dianggap tersedia. Konflik keputusan harus review versi baru. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit akses kasus, permintaan bukti, putusan, eksekusi dan banding. Notifikasi kepada pihak terkait dengan ringkasan aman. Simpan waktu operasi untuk biaya dukungan; kegagalan pesan tidak meniadakan putusan tersimpan. Tidak ada pengambilalihan otomatis.
- **Batas/keputusan terbuka:** Checklist bukti, reviewer, kategori restricted dan jalur banding menunggu DEC-011; metode pemulihan kontak DEC-012. Tidak ada klaim review hukum atau KYC yang telah tersedia.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-043 | admin terakhir tidak tersedia dan pemohon mengirim email biasa | pemohon meminta dialihkan jadi admin | kasus dibuat untuk review; tidak ada grant admin otomatis sebelum prosedur berbukti yang disahkan terpenuhi | BR-IDENTITY-016, BR-IDENTITY-017 |
| AC-IDENTITY-044 | reviewer yang sah menilai kasus dengan bukti cukup menurut kebijakan fixture | perubahan admin tertentu disetujui | hanya perubahan yang dicatat dilaksanakan setelah validasi; tidak memberi akses seluruh proyek atau mandat bisnis | BR-IDENTITY-006, BR-IDENTITY-018 |
| AC-IDENTITY-045 | reviewer adalah pemohon klaim sendiri atau tidak ditugaskan | ia mengirim putusan | ditolak tanpa perubahan identitas/otoritas dan upaya tercatat sesuai audit | BR-IDENTITY-006, BR-IDENTITY-018 |
| AC-IDENTITY-046 | dua organisasi punya nama/domain mirip | kasus duplikat belum diputuskan | riwayat/anggota tidak digabung, kepemilikan tidak dialihkan dan bukti pihak lain tetap privat | BR-IDENTITY-017 |
| AC-IDENTITY-047 | putusan koreksi diperselisihkan pihak berhak | ia mengajukan keberatan | buat record tertaut dengan dasar/tanggal; putusan lama tidak ditimpa atau dianggap otomatis batal | BR-IDENTITY-020 |
| AC-IDENTITY-048 | petugas punya akses kasus tertentu tanpa grant proyek | ia meminta dokumen proyek lain atau menerima hasil atas nama pelanggan | ditolak; role dukungan/kasus tidak memberi hak tersebut | BR-IDENTITY-018 |


<a name="alur-feat-identity-009"></a>

## FEAT-IDENTITY-009 — Audit dan riwayat persetujuan/hak

Untuk menelusuri satu persetujuan, cari siapa bertindak, untuk perusahaan mana, pada versi apa dan dengan dasar hak apa. Riwayat membantu menjelaskan keputusan meskipun mandatnya kemudian berakhir.

**Alur fitur**

```mermaid
flowchart TD
  A["Penelaah meminta histori keputusan"] --> B["Pilih objek dan rentang riwayat"]
  B --> C{"Penelaah berhak melihat rincian?"}
  C -->|Ya| D["Tampilkan aktor, versi dan dasar hak"]
  C -->|Tidak| E["Batasi tampilan menurut izin"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Audit dan riwayat persetujuan/hak; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-06 §6.2, BP-09, BP-12, BP-18; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-003, BR-IDENTITY-014, BR-IDENTITY-019, BR-IDENTITY-020, BR-IDENTITY-022; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Pihak berhak membaca jejak objeknya; admin hanya jejak administratif organisasinya; reviewer sesuai kasus. Identitas sistem menulis rekaman keputusan, tidak memberi hak bisnis kepada pembaca log. |
| Dependensi | Semua fitur identity menghasilkan audit; resource policy dan retensi DEC-007. Sistem penyimpanan konseptual belum dipilih. |

### Alur, layar dan tindakan
1. Perubahan penting memuat actor, context, sumber otorisasi, target/versi, waktu, hasil dan referensi penerimaan/keputusan yang relevan.
2. Perubahan domain dan bukti keputusan disimpan sebagai satu hasil konsisten secara konseptual. Bila bukti kritis tidak dapat dicatat, jangan menyatakan pemberian hak berhasil; rekonsiliasi status sebelum retry.
3. Pada Riwayat objek pengguna berhak memilih periode/jenis aksi dalam lingkup yang disetujui. Hasil difilter sebelum ditampilkan, bukan hanya menyembunyikan tombol.
4. Detail menampilkan perubahan aman dan sumber persetujuan tanpa kredensial, kontak penuh pihak tak relevan atau isi dokumen privat.
5. Koreksi menambah catatan penjelasan tertaut; perubahan profil hari ini tidak menulis ulang organisasi/peran yang dipakai pada keputusan lampau.
6. Ekspor riwayat menjadi permintaan hak data 010; pengiriman ulang request yang sama terkait satu aksi logis, tanpa menggandakan perubahan domain.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| audit_id / logical_action_id / actor_id / acting_context | ID+aktor+konteks wajib | Pembaca sesuai objek/kasus | Aktor historis tidak diganti setelah nama/membership berubah |
| subject_ref / before_after_safe / object_version | referensi+versi wajib; delta aman sesuai kebijakan | Data privat dapat direduksi per pembaca | Bukan snapshot bebas seluruh dokumen proyek |
| authorization_refs / consent_ref / policy_ref | sumber otoritas dan persetujuan jika relevan | Pemilik hak/reviewer sesuai cakupan | Referensi harus dapat ditelusuri, tidak menyimpan token/rahasia |
| effective_at / recorded_at / result / reason / correction_of | waktu+hasil wajib; alasan sesuai aksi; koreksi opsional | Pembaca lingkup sah | Koreksi tertaut, tidak mengubah kejadian lama; periode penahanan data DEC-007 |

### Status, kondisi alternatif dan efek
- **Transisi:** Rekaman jejak tidak menjadi status akun/proyek. Koreksi/banding adalah kejadian baru. Permintaan pembacaan gagal tidak memperluas cakupan; log penting yang belum terkonfirmasi tersimpan tidak boleh dilaporkan sukses.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Riwayat kosong dibedakan dari tidak dapat memuat; loading tidak mengklaim tidak ada perubahan. Filter tidak valid menampilkan validasi aman. Akses ditolak tidak memberi jumlah/detail objek privat; hasil terpotong diberi pagination yang konsisten, batas belum dipilih. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit logis perubahan/keputusan dan upaya sensitif relevan; akses dukungan log juga tercatat. Tidak ada notifikasi massal untuk setiap pembacaan; pemberitahuan perubahan mengikuti fitur asal. Entitlement komersial tidak membuka audit organisasi lain.
- **Batas/keputusan terbuka:** Retensi, redaksi dan akses historis belum final DEC-007/011. Dokumen tidak menyatakan append-only storage atau standar compliance tertentu telah diimplementasikan.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-049 | wakil berwenang melakukan keputusan organisasi | keputusan berhasil disimpan | jejak memuat actor, context/party, sumber otorisasi, versi, waktu dan hasil tanpa kredensial/isi dokumen privat | BR-IDENTITY-003, BR-IDENTITY-019 |
| AC-IDENTITY-050 | pegawai yang membuat keputusan lama telah keluar atau nama organisasi dikoreksi | pihak berhak membaca riwayat | atribusi kejadian lampau tetap dan koreksi tertaut; keluar tidak menghapus bukti atau menutup tugas | BR-IDENTITY-014, BR-IDENTITY-019 |
| AC-IDENTITY-051 | admin A tidak punya grant proyek/vendor B | ia mengganti filter/ID riwayat ke B | server menolak tanpa menampilkan record/jumlah privat B | BR-IDENTITY-020 |
| AC-IDENTITY-052 | pencatatan bukti keputusan kritis gagal atau status simpan belum jelas | permintaan grant diulang | tidak ada sukses palsu atau perubahan domain ganda; hasil aktual direkonsiliasi lewat logical_action_id | BR-IDENTITY-019, BR-IDENTITY-022 |
| AC-IDENTITY-053 | record lama perlu koreksi penjelasan | reviewer berwenang menambahkan koreksi | buat catatan baru bertaut, record kejadian semula tidak ditimpa | BR-IDENTITY-014, BR-IDENTITY-019 |
| AC-IDENTITY-054 | sumber audit memuat referensi dokumen/kontak privat | pembaca hanya punya hak ringkasan | tampilkan delta/ref yang diizinkan tanpa membuka konten/rahasia di luar cakupan | BR-IDENTITY-019, BR-IDENTITY-020 |


<a name="alur-feat-identity-010"></a>

## FEAT-IDENTITY-010 — Pembatasan/arsip organisasi dan permintaan hak data

Ketika organisasi diarsipkan, bedakan pembatasan tindakan baru dari penanganan riwayat lama. Permintaan mengakses atau menghapus data perlu dinilai menurut hak atas catatan yang diminta.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemilik meminta arsip organisasi"] --> B["Periksa otoritas dan kewajiban tersisa"]
  B --> C{"Prasyarat pengarsipan terpenuhi?"}
  C -->|Ya| D["Catat arsip dan batas tindakan baru"]
  C -->|Tidak| E["Tahan penutupan dan tunjuk penanggung jawab"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Pembatasan/arsip organisasi dan permintaan hak data; nilai bisnis mengikuti BUS-IDENTITY, bukan pembukaan hak otomatis |
| Sumber | BP-07, BP-10, BP-12, BP-18, BP-19, BP-20; [BUS-IDENTITY](../01-business/01-identity.md) bagian 6 |
| Aturan langsung | BR-IDENTITY-005, BR-IDENTITY-012, BR-IDENTITY-014, BR-IDENTITY-018, BR-IDENTITY-020; aturan bersama C-01–C-08 berlaku |
| Fase / status | P1, usulan turunan; review-ready untuk tinjauan, belum approved/diimplementasikan |
| Aktor, akses dan prasyarat | Operasi berwenang untuk restricted/recovery sesuai kasus; admin sah mengajukan arsip dalam organisasi sendiri; pengguna/pihak berhak mengajukan koreksi/ekspor/data. Tidak ada hak mengekspor semua proyek dari role admin. |
| Dependensi | 002 status organisasi; 004 admin; 006 akses; 007 dampak; 008 kasus; 009 audit. Policy data dan pembatasan DEC-007/010/011. |

### Alur, layar dan tindakan
1. Pada Status organisasi, admin melihat ringkasan status/dampak yang diizinkan. Operasi berkasus dapat membatasi organisasi dengan alasan/kategori yang telah disahkan; tidak mengubah label pemeriksaan menjadi kebenaran legal.
2. Restricted menolak aksi baru atas nama organisasi. Pembacaan historis/langkah penyelesaian hanya sesuai izin eksplisit; bila kebijakan belum tersedia, jangan memberi akses baru otomatis.
3. Untuk arsip, admin mengajukan dan meninjau tanggung jawab. Tolak arsip final bila masih ada tanggung jawab yang belum selesai/dialihkan dengan persetujuan; jangan menutup proyek untuk meloloskan arsip.
4. Arsip menyimpan riwayat sesuai hak, menolak pekerjaan/anggota baru. Pemulihan melalui kasus yang disetujui kembali ke draft untuk evaluasi, tidak langsung active/grant lama.
5. Pada Data saya/organisasi, pemohon memilih cakupan koreksi/ekspor/penghapusan dan alasan yang relevan. Simpan request, bukan penghapusan massal langsung.
6. Reviewer/aturan yang disahkan mengevaluasi hak setiap sumber data. Sebelum menyiapkan dan menyerahkan hasil, periksa hak terbaru, redaksi dan penerima. Jika hak dicabut, tahan hasil sampai review.
7. Serahkan hanya data yang menjadi hak pemohon melalui cara yang disetujui; permintaan selesai memiliki bukti cakupan/hasil. Data pihak lain atau bukti wajib yang belum jelas tetap needs-review, bukan janji hapus.

### Data dan validasi
Wajib berarti sebelum aksi/transisi terkait, tidak harus diisi saat draf. ID/aktor/status sistem tidak dapat diganti melalui input klien.
| Field konseptual | Bentuk / kewajiban | Visibilitas | Validasi / invariant |
|---|---|---|---|
| organization_status / restriction_category / case_ref / reason | status+sumber/alasan wajib untuk pembatasan | Admin ringkasan; bukti hanya reviewer sah | Kategori harus terdefinisi; restricted tidak sama dengan verification_failed |
| archive_impact / approvals / expected_version | dampak+referensi persetujuan wajib sebelum archived | Admin/koordinator hanya cakupan sah | Tidak ada tanggung jawab aktif tanpa penanganan; konflik dievaluasi ulang |
| data_request_id / requester / request_type / requested_scope | ID+pemohon+jenis+scope wajib | Pemohon/reviewer relevan | Scope eksplisit; admin organisasi bukan hak seluruh dokumen proyek |
| decision_policy / authorized_scope / delivery_ref / result | dasar+scope+hasil wajib saat selesai | Hanya penerima sah; link hasil tidak publik | Periksa hak saat proses dan saat serah; retensi/expiry hasil parameter belum final |

### Status, kondisi alternatif dan efek
- **Transisi:** Organisasi active→restricted→active; draft/active/restricted→archived setelah syarat; archived→draft setelah review. Usulan request data: submitted→in-review→ready→delivered/declined; needs-review jika kebijakan/bukti kurang. Status request data tidak mengubah status pembayaran/hasil.
- **UI kosong/loading/sukses/gagal dan pemulihan:** Halaman status menampilkan batas tindakan dan jalur kasus. Dampak belum termuat berbeda dari nol; arsip tidak dapat dikonfirmasi dengan asumsi kosong saat fetch gagal. Request belum punya kebijakan terlihat needs-review. Timeout unduhan tidak mengirim ulang seluruh data tanpa cek penerima/hak. Semua aturan bersama tentang sukses/error/retry berlaku.
- **Efek, notifikasi, audit dan integrasi:** Audit restriction/archive/restore dan keputusan scope data; notifikasi minimum kepada admin/pemohon/pihak terdampak. Pembatasan langsung berlaku pada akses efektif, meski notifikasi terlambat; hasil ekspor tidak dimasukkan ke pesan publik.
- **Batas/keputusan terbuka:** DEC-007/010/011 memblokir nilai retensi/expiry, hak historis dan pengecualian penyimpanan. Tidak menyatakan patuh regulasi tertentu atau menghapus bukti milik semua pihak.

### Acceptance criteria
Seluruh baris merupakan spesifikasi uji, bukan hasil tes. Konfigurasi dan otoritas dalam Given adalah fixture eksplisit yang disahkan untuk uji, bukan keputusan bisnis produksi.
| ID | Given | When | Then | BR yang dibuktikan |
|---|---|---|---|---|
| AC-IDENTITY-055 | organisasi dibatasi dengan kategori sah dan kasus tercatat | wakil mencoba aksi baru atas nama organisasi | ditolak; status aktif akun/verified profile tidak melewati restriction dan isi privat tidak terbuka | BR-IDENTITY-005, BR-IDENTITY-012 |
| AC-IDENTITY-056 | admin ingin arsip tetapi ada tanggung jawab belum ditangani atau daftar dampak gagal dimuat | ia mengonfirmasi arsip | arsip final ditahan tanpa menutup tugas/hasil/pembayaran otomatis | BR-IDENTITY-014 |
| AC-IDENTITY-057 | organisasi archived dengan akses/grant yang pernah dicabut | pemulihan sah disetujui operasi | kembali draft untuk review; proyek lama dan hak revoked tidak aktif otomatis | BR-IDENTITY-012, BR-IDENTITY-014 |
| AC-IDENTITY-058 | admin meminta ekspor seluruh proyek termasuk data pihak lain tanpa hak | request diproses | hanya scope yang menjadi haknya dapat disiapkan; scope lain ditolak/needs-review dengan alasan aman | BR-IDENTITY-018, BR-IDENTITY-020 |
| AC-IDENTITY-059 | hasil ekspor ready tetapi hak penerima dicabut sebelum serah | penerima meminta hasil | pemeriksaan ulang menahan hasil; tautan/retry tidak melewati pencabutan | BR-IDENTITY-012, BR-IDENTITY-020 |
| AC-IDENTITY-060 | pemohon mengajukan penghapusan akun/bukti yang menyangkut pihak lain dan kebijakan belum final | permintaan diterima | request tercatat needs-review tanpa menghapus seluruh riwayat atau menjanjikan retensi/penyelesaian rekaan | BR-IDENTITY-014, BR-IDENTITY-020 |

## 5. Acceptance criteria bersama
AC berikut melengkapi semua paket, bukan menggantikan AC khusus. Fixture memakai policy/otoritas yang secara eksplisit ditetapkan dalam uji; nilainya bukan kebijakan produksi yang sudah diputuskan.
| ID | Given | When | Then | BR |
|---|---|---|---|---|
| AC-IDENTITY-061 | aktor tidak berhak membaca/mengubah objek tetapi mengetahui ID-nya | permintaan diajukan langsung tanpa melalui tombol UI | server menolak tanpa mengungkap konten/jumlah privat atau mengubah objek; state UI tidak menjadi otoritas | BR-IDENTITY-012, BR-IDENTITY-018 |
| AC-IDENTITY-062 | perubahan sah telah tersimpan dan pesan notifikasi gagal | pengguna membaca hasil lalu melakukan retry | tampilkan status domain yang benar dan status delivery terpisah; tidak mengulang pemberian hak atau menganggap pesan terkirim sebagai persetujuan | BR-IDENTITY-007, BR-IDENTITY-019, BR-IDENTITY-022 |
| AC-IDENTITY-063 | pencabutan efektif lebih dahulu daripada penerimaan/aksi yang bersaing | aksi lama mencoba commit memakai otorisasi/versi sebelumnya | tolak aksi lama; bila aksi sah selesai lebih dahulu, riwayatnya tetap dan pencabutan menghentikan aksi berikutnya tanpa menulis ulang kejadian lampau | BR-IDENTITY-012, BR-IDENTITY-014, BR-IDENTITY-022 |
| AC-IDENTITY-064 | parameter wajib umur undangan/kebijakan pemulihan belum disahkan atau sumber otorisasi tidak dapat dibaca | aksi yang bergantung hendak dijalankan | tahan aksi sebagai membutuhkan keputusan/tidak dapat dievaluasi; jangan menebak durasi, menyetujui diri sendiri atau memakai hak organisasi lain | BR-IDENTITY-004, BR-IDENTITY-006, BR-IDENTITY-012 |
| AC-IDENTITY-065 | anggota dipulihkan sesudah suspend dan sistem memiliki hasil evaluasi hak lama | pengguna mencoba grant/mandat yang sudah dinonaktifkan | evaluasi baru menolak sampai ada keputusan baru yang sah; restore membership bukan restore grant | BR-IDENTITY-013 |
| AC-IDENTITY-066 | perubahan domain belum dapat dipastikan tersimpan karena timeout | UI menerima keadaan tidak diketahui | UI tidak menyatakan sukses/gagal final secara rekaan; rekonsiliasi logical_action_id/objek terbaru sebelum retry, tanpa menggandakan perubahan dan bukti | BR-IDENTITY-019, BR-IDENTITY-022 |

## 6. Kontrak antar modul dan efek
| Sumber/tujuan | Input/output konseptual | Aturan kegagalan / hak |
|---|---|---|
| Identity → Join/Workspace | Perubahan eligibility: actor/pihak, sumber membership/mandate, effective_at, change_id | Pencabutan langsung efektif; daftar dampak boleh tertunda, akses lama tidak dipertahankan; retry ber-ID yang sama |
| Join/Workspace → Identity | Referensi partisipasi/grant/peran beserta lingkup dan persetujuan | Identity memeriksa eligibility, tidak menerbitkan persetujuan proyek sebagai pengganti Join |
| Agreement/Acceptance → pemeriksaan aksi | Action, resource, pihak, mandat dan peran proyek yang diperlukan | Perubahan biaya/penerimaan memerlukan kewenangan cocok; membership/admin tidak cukup |
| Trust → ringkasan identitas | Hasil pemeriksaan bersumber, lingkup, tanggal, masa berlaku bila ada | Tanpa hasil sah tetap klaim belum diperiksa; membeli paket tidak memberi score/verified |
| Identity → Operations | Kasus bootstrap/recovery/duplikat/permintaan data, scope dan bukti yang diperlukan | Dukungan berkasus; tidak otomatis membuka seluruh proyek atau dokumen privat |
| Identity → delivery | Penerima sah, template minimum, referensi aksi, status | Kanal belum dipilih; failure/retry pesan terpisah dari perubahan domain |
| Identity → Insights | Jumlah/waktu status, alasan penolakan dan waktu dukungan yang memang boleh digunakan | Akun/anggota baru bukan kolaborasi berhasil. Definisi kohor/jendela dan kebijakan data mengikuti modul insights/DEC-007 |

Event di atas adalah kontrak informasi konseptual, bukan bukti broker/API tersedia atau nama event produksi telah disetujui. Identitas event/aksi stabil diperlukan untuk mencegah duplikasi efek; mekanisme persistensi/retry ditentukan dokumen integrasi dan kualitas nanti. Jangan menjanjikan SLA tanpa keputusan.

## 7. Parameter dan keputusan yang memblokir finalisasi
| Parameter / keputusan | Status | Perilaku sementara dalam spesifikasi |
|---|---|---|
| Daftar role, hak pemberian, katalog tindakan/mandat, pemeriksa awal dan mandat turunan | DEC-006 OPEN | Katalog eksplisit dalam fixture; di produksi belum terdefinisi -> tidak memberi hak baru |
| Checklist bukti dan tingkatan verifikasi | DEC-005/006/011 OPEN | Review manual dengan sumber/cakupan, tidak menyebut legalitas/verified universal |
| Kontak login, autentikasi, pembuktian/perubahan kontak dan pemulihan | DEC-012 OPEN | Langkah konseptual, tidak menganggap email/SMS/SSO tertentu tersedia |
| Umur undangan/bukti konfirmasi, masa mandat dan batas waktu | DEC-012 OPEN | Parameter waktu simbolik T; sebelum T berlaku, saat/setelah T tidak berlaku; usulan semantik batas perlu pengesahan |
| Reviewer, kategori restricted, pemulihan admin dan akses historis | DEC-011 OPEN | Kasus dan approval spesifik, tidak ada pengambilalihan atau grant universal |
| Retensi/redaksi, lingkup ekspor, penghapusan, umur hasil unduhan | DEC-007/010 OPEN | Request/review; jangan menyiapkan/mengirim data di luar hak atau menghapus seluruh bukti otomatis |
| Kanal notifikasi/integrasi yang dipakai | DEC-009 OPEN | Status delivery terpisah dan kontrak konseptual, tanpa klaim koneksi tersedia |
| Stack, kapasitas dan target performa/pemulihan | DEC-008 OPEN | Tidak menetapkan endpoint, DB fisik atau angka SLA |

## 8. Batas pengujian dan kelanjutan
Pemeriksaan sesi ini memvalidasi kelengkapan dokumen, ID dan hubungan sumber, bukan menjalankan aplikasi. Seluruh 66 AC **belum dieksekusi**. Uji aplikasi nantinya harus memakai kebijakan fixture yang eksplisit, akun multi-organisasi, profesional independen, admin terakhir, pencabutan bersaing dan retry/timeout.

Seluruh BR-IDENTITY-001–022 mempunyai turunan fitur dan AC di [traceability](../00-governance/traceability.md). Rantai tersebut menunjukkan cakupan rancangan identity saja. BP lain, keputusan, kebijakan field lintas modul, kualitas teknis dan implementasi belum selesai. Tahap pendalaman sesi 31 meninjau lagi kebijakan identity setelah Join/Agreement/Trust/access-data tersedia. Sesi berikutnya sesuai rencana: bisnis capability, bukan pengesahan kebijakan terbuka.

## Pendalaman31 —17 November2026: source authority dan fixture
[Review lengkap66 AC](../00-governance/reviews/31-identity.md) mempertahankan seluruh FEAT/BR/AC baseline dan menambah varian fixture spesifik per-AC,8 kelompok race serta4 isu policy. Tidak menambah jumlah66 AC atau mengklaim passed.

### Guard tambahan penjelas (U, tidak mengesahkan policy)
- Sebelum read/commit/worker/retry/delivery, periksa actor_context/party, current account/membership/mandate/source grant/resource-action-purpose rights dan source/base revisions yang applicable. Cached UI bukan authority, independent D berbeda representasi organisasi.
- Pisahkan logical_action/source effect certainty dari event/attempt/delivery. Source/audit wajib unknown→pending reconcile, bukan timeout=failed atau retry pemberian hak bebas. Same ID/payload sama recover source outcome; different intent conflict.
- Source revoke lebih dulu menahan aksi berikut tanpa menunggu projection; aksi sah committed lebih dulu tetap historical attribution. Restore account/membership bukan restore terminal mandate/grant; new membership episode tidak revive ID lama.
- Closure-requested last-admin versus final end/effective-admin count harus diselesaikan DEC011/012; bukan memakai request penutupan sebagai cara mematikan semua admin tanpa jalur source yang sah. Project handoff bukan successor org-admin.
- Mandate active dependency terhadap grantor authority hilang, lineage/subset dan replace/effective clock menunggu DEC006/012. Proposed grantor lost ditolak sesuai AC030; jangan menyimpulkan semua mandat active otomatis permanent atau revoked tanpa policy.
- History/audit/exports mengikuti current purpose/retention/redaction; audit reader summary tak mendapat raw private file/contact. Recheck saat serah walau snapshot ready, failed delivery tidak mengulang source action.

### Bukti implementasi yang belum ada
Fixture T simbolik tepat sebelum/at/sesudah expiry/revoke, concurrent last-admin end, replacement consent/source ordering, unknown effect/audit, recovery reviewer conflict, context isolation dan export-revoke perlu diuji nanti dengan expected/actual evidence. Policy fixture bukan persetujuan produksi. Semua66 AC dan review-design masih not-run aplikasi, DEC001–044 OPEN; policy approval/security/performance/legal/customer validation belum tersedia.
