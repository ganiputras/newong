# Fitur aplikasi — Profil dan jaringan kemampuan

Mulai dari [contoh alur bisnis](../01-business/02-capability.md) untuk mengenal pihak dan hasil yang dituju. Setiap fitur di bawah diawali penjelasan singkat sebelum rincian teknis dan kriteria uji. Keterangan dependensi bertanggal mencerminkan keadaan saat spesifikasi disusun. Untuk daftar dokumen yang tersedia sekarang, gunakan [indeks terpadu](../blueprint-terpadu.md).

| Metadata | Nilai |
|---|---|
| ID dokumen | SPEC-CAPABILITY |
| Status | review-ready sebagai draf spesifikasi, belum approved/diimplementasikan; AC belum diuji |
| Tanggal | 3 November 2026 |
| Sumber arah | [Blueprint utama](../Business_Orchestration_Network.md), blob 430d36693ce8c6e2fae8961ad4f275cfb855a1c6 |
| Sumber bisnis | [BUS-CAPABILITY](../01-business/02-capability.md), blob 6ec692e862e4782752e3dcaab6b578e44c34cd30, BR-CAPABILITY-001–026 dan 14 SC |
| Snapshot main | 0e38cabe72d7820f5b73dc3534d5d1f809e01d28 |
| Fondasi akses | [SPEC-IDENTITY](01-identity.md), terutama kontrak C-01–C-08; membership/mandat/grant dan izin data dipisahkan |
| Cakupan | 10 fitur substantif, 40 AC khusus + 6 AC bersama (46), pemetaan 26 BR |
| Fase | P1 dasar; pemeriksaan/otomasi lanjutan dan AI/skor universal mengikuti BP-13/17 |
| Dependensi planned | Opportunity, Join, Agreement, Acceptance, Trust, Operations, Insights; access-data, domain-model, integrations-events dan quality-operations |
| Pertanyaan terbuka | [DEC-001/003/004/005–011/013–015](../00-governance/decisions.md), khususnya kategori, unit/freshness, bukti dan izin |

## 1. Tujuan dan batas kesiapan
Tujuannya mengubah aturan capability menjadi perilaku aplikasi yang dapat ditinjau/diuji: siapa menawarkan apa, kapasitas yang dinyatakan pada periode mana, bukti bersumber dan informasi yang boleh dipakai. Semua detail UI/field/kode alasan dan prosedur di sini **U — usulan turunan**; B/U sumber bisnis tetap acuan. Tidak ada keputusan bisnis baru, data pelanggan, wawancara, harga, angka SLA, TTL, validitas hukum atau integrasi vendor yang diklaim.

Review-ready berarti isi substantif tersedia untuk tinjauan, bukan policy produksi final atau aplikasi sudah lulus tes. Nama status BUS dipertahankan; metadata delivery/kasus/kebaruan dipisahkan dari status publikasi, verifikasi, izin dan kolaborasi. Perubahan profil/shortlist tidak menciptakan komitmen, reservasi, penerimaan hasil atau pembayaran.

## 2. Kontrak bersama untuk setiap fitur
| ID | Kontrak |
|---|---|
| K-01 | Akses mengikuti identity: actor, party/konteks, status efektif dan kewenangan aksi/resource diperiksa saat baca dan commit. Profesional independen tidak memerlukan organisasi fiktif; admin/operasi/paket berbayar tidak membuka semua data. Izin membaca proyek bukan izin publish/ekspor bukti. |
| K-02 | Mutasi menyertakan versi objek yang dibaca dan logical_action_id. Konflik/otoritas berubah ditolak, bukan overwrite. Timeout dibaca ulang untuk memastikan status sebelum retry; perubahan/persetujuan tidak digandakan. Masa simpan ID aksi belum ditetapkan. |
| K-03 | Bukti keputusan penting konsisten dengan perubahan domain: actor, party, objek/versi, sumber otorisasi/izin, waktu efektif/rekam, hasil/alasan dan case/consent/confirmation_ref jika relevan. Tanpa kepastian bukti tersimpan jangan menyatakan sukses. Jangan menyalin token, kredensial atau berkas privat ke log. |
| K-04 | Setiap layar memiliki empty, loading, success, validation-error, access-denied, conflict, dependency-unavailable, policy-required dan save-unconfirmed. Empty bukan error/loading. Success hanya hasil tersimpan, bukan sekadar pesan terkirim. Data yang sudah kehilangan hak tidak ditampilkan dari cache lama. Draft input boleh dipertahankan sepanjang haknya masih sah. |
| K-05 | Notifikasi pending/sent/failed adalah metadata delivery terpisah. Kegagalan kirim tidak membatalkan perubahan sah atau memperpanjang izin. Retry pesan tidak mengeksekusi ulang perubahan. Periksa penerima/konten minimum saat kirim; diam/pesan terkirim bukan konfirmasi atau izin. Kanal akhir DEC-009. |
| K-06 | Parameter kategori/minimum, unit/presisi/konversi, periode/zona/freshness, hak reviewer dan izin tujuan/pemirsa harus disahkan sebelum dipakai sebagai policy pasti. Bila parameter wajib belum ada, tahan aksi yang bergantung, simpan draft/unknown dan tampilkan keputusan yang diperlukan. Unknown tidak berarti nol, gagal atau reputasi buruk. |
| K-07 | Publikasi offering, availability, freshness, konfirmasi, pemeriksaan Trust dan izin tiap jenis konten adalah dimensi terpisah. Versi/objek/lingkup bukti harus cocok; ringkasan berizin tidak membuka berkas/nama klien/edge graph. Pencabutan efektif membatasi pembacaan/penggunaan ulang baru termasuk indeks/ekspor/turunan, bukan menunggu delivery. |
| K-08 | Angka supply harus bersatuan/basis/periode dan sumber; pool sama tidak dihitung sebagai sumber independen. Shortlist/profil available bukan reservasi. Perubahan/penarikan capability diteruskan sebagai dampak minimum ke pihak proyek berhak, tidak auto-cancel/auto-accept/auto-pay. Harga indikatif bukan kesepakatan final; AI/skor universal bukan syarat P1. |

Kode alasan konseptual: INVALID_INPUT, ACCESS_DENIED, VERSION_CONFLICT, POLICY_REQUIRED, DEPENDENCY_UNAVAILABLE, SAVE_UNCONFIRMED dan EXPIRED_OR_REVOKED. Ini belum kontrak endpoint/status HTTP atau pilihan framework/database.

## 3. Peta fitur dan AC
| ID | Fitur | AC khusus | Fase |
|---|---|---|---|
| FEAT-CAPABILITY-001 | Profil penyedia dan penawaran kemampuan | AC-CAPABILITY-001–004 | P1 usulan |
| FEAT-CAPABILITY-002 | Katalog kategori, sinonim dan kelengkapan | AC-CAPABILITY-005–008 | P1 usulan |
| FEAT-CAPABILITY-003 | Kapasitas, ketersediaan dan konfirmasi kebaruan | AC-CAPABILITY-009–012 | P1 usulan |
| FEAT-CAPABILITY-004 | Pool bersama dan indikasi overlap supply | AC-CAPABILITY-013–016 | P1 usulan |
| FEAT-CAPABILITY-005 | Portofolio, atribusi kontribusi dan permintaan konfirmasi | AC-CAPABILITY-017–020 | P1 usulan |
| FEAT-CAPABILITY-006 | Sertifikasi dan ringkasan pemeriksaan Trust | AC-CAPABILITY-021–024 | P1 usulan |
| FEAT-CAPABILITY-007 | Visibilitas, izin per tujuan/pemirsa dan pencabutan | AC-CAPABILITY-025–028 | P1 usulan |
| FEAT-CAPABILITY-008 | Versi, publikasi, penarikan, arsip dan koreksi/moderasi | AC-CAPABILITY-029–032 | P1 usulan |
| FEAT-CAPABILITY-009 | Discovery, handoff seleksi dan kondisi komersial indikatif | AC-CAPABILITY-033–036 | P1 usulan |
| FEAT-CAPABILITY-010 | Operasi manual, audit dan mutu jaringan kemampuan | AC-CAPABILITY-037–040 | P1 usulan |


<a name="alur-feat-capability-001"></a>

## FEAT-CAPABILITY-001 — Profil penyedia dan penawaran kemampuan

Seorang penyedia menjelaskan hasil layanan yang dapat ia serahkan dan batas pekerjaannya. Pembaca profil dapat membedakan tawaran penyedia dari bukti yang sudah diperiksa.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyedia menyusun penawaran"] --> B["Tentukan subjek, hasil layanan dan batas kerja"]
  B --> C{"Editor berwenang dan isian cukup untuk terbit?"}
  C -->|Ya| D["Terbitkan versi untuk pemirsa berizin"]
  C -->|Tidak| E["Pertahankan draf dan tampilkan kekurangan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Profil penyedia dan penawaran kemampuan dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-03, BP-04, BP-05, BP-06 §6.1, BP-07, BP-13; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-001, BR-CAPABILITY-002, BR-CAPABILITY-004, BR-CAPABILITY-018; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Editor organisasi dengan hak edit/publish pada party tersebut atau profesional pemilik persona; akun/konteks efektif menurut identity. Membership saja tidak membuka data proyek. |

### Layar, aksi dan alur
Profil penyedia → Tambah penawaran: pilih party yang sah, kategori, hasil/lingkup, batas layanan, lokasi/metode dan data yang belum tersedia. Simpan draft lalu tinjau pratinjau pemirsa. Publish memeriksa minimum katalog, hak serta izin; published bukan verified atau kerja sama aktif. Edit substansial membuat versi draf baru.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| provider_party_id / type | ID+jenis wajib dari identity | Pemilik; publik hanya identitas yang diizinkan | Tepat satu organisasi/persona, tidak menerima party klien yang tidak berhak |
| offering_id / version / scope / exclusions | ID/versi sistem; lingkup dan batas wajib sebelum publish | Draf privat; hasil publikasi sesuai audience | Hasil layanan bukan hanya tag kategori; tidak kosong sesuai policy minimum |
| location / delivery_mode / completeness | lokasi/metode sesuai jenis; unknown eksplisit | Sesuai izin field | Tidak menganggap remote tersedia semua zona/lokasi; minimum DEC-013 |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** draft→published→withdrawn/archived sesuai BUS; izin dan moderation diperiksa terpisah. Minimum tidak lengkap atau publish policy belum ada: simpan draft dan jelaskan kekurangan, bukan auto-publish.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit versi/actor/party/publish dan izin; notifikasi minimum pemilik. Dependensi: Identity, katalog 002, izin 007 dan versi 008; scope kebutuhan actual milik Opportunity. DEC-006/013 masih OPEN.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-001 | akun D aktif dan persona miliknya | D membuat penawaran lingkup jelas | penawaran terkait persona D tanpa organisasi fiktif; profil memisahkan kemampuan, kapasitas, ketersediaan dan bukti | BR-CAPABILITY-001, BR-CAPABILITY-002 |
| AC-CAPABILITY-002 | editor sah mengisi hasil layanan dan batas sesuai minimum yang disahkan | ia memublikasikan versi berizin | versi published sesuai audience, tetap self-claim bila belum diperiksa; tidak memberi grant atau aktivasi kolaborasi | BR-CAPABILITY-004, BR-CAPABILITY-018 |
| AC-CAPABILITY-003 | pengguna hanya anggota perusahaan tanpa hak edit/publish | ia mengubah target party dalam permintaan simpan/publish | ditolak tanpa membuka draf privat atau mengubah kepemilikan penawaran | BR-CAPABILITY-001, BR-CAPABILITY-018 |
| AC-CAPABILITY-004 | kategori sama namun lingkup berbeda atau minimum wajib belum ditetapkan | publikasi/evaluasi diminta | jangan menyatakan semua syarat terpenuhi; draft menunggu data/policy yang diperlukan dan batas layanan tetap eksplisit | BR-CAPABILITY-002, BR-CAPABILITY-004, BR-CAPABILITY-018 |


<a name="alur-feat-capability-002"></a>

## FEAT-CAPABILITY-002 — Katalog kategori, sinonim dan kelengkapan

Jika dua penyedia menamai layanan serupa secara berbeda, kategori dan sinonim membantu pencarian. Periksa kembali isi penawaran sebelum menyimpulkan kemampuan keduanya sama.

**Alur fitur**

```mermaid
flowchart TD
  A["Editor memilih istilah kemampuan"] --> B["Cocokkan kategori dan sinonim katalog"]
  B --> C{"Pemetaan kategori jelas?"}
  C -->|Ya| D["Tautkan penawaran ke kategori"]
  C -->|Tidak| E["Ajukan penelaahan istilah"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Katalog kategori, sinonim dan kelengkapan dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-03, BP-06 §6.1, BP-12, BP-13; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-002, BR-CAPABILITY-003, BR-CAPABILITY-004, BR-CAPABILITY-024; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Pengelola katalog yang diberi otoritas mengelola katalog; editor hanya memilih kategori aktif atau mengusulkan. Kurasi manual tidak menyetujui klaim penyedia. |

### Layar, aksi dan alur
Pada Katalog pilih kategori aktif beserta definisi/versi. Istilah tak cocok masuk Usulan kategori dengan konteks kebutuhan. Pengelola meninjau sinonim/duplikat, menyimpan keputusan beralasan dan versi katalog. Perubahan minimum/kategori memberi daftar penawaran perlu tinjau, bukan mengubah kemampuan/sertifikasi otomatis.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| category_id / catalog_version / definition | ID/versi/definisi wajib saat kategori aktif | Definisi aktif boleh dibaca pemirsa katalog | Sinonim harus ditinjau; bukan bukti dua kompetensi ekuivalen |
| proposal / proposer / source_context | teks+aktor wajib untuk usulan | Pengusul dan reviewer berhak | Usulan tidak langsung kategori resmi/mandatory filter |
| minimum_rules / applicable_type / decision_ref | aturan kelengkapan berjenis+referensi keputusan wajib | Editor melihat aturan yang berlaku; kasus internal terbatas | Jangan mewajibkan sertifikasi/riwayat untuk semua penyedia tanpa policy |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Usulan operasi submitted→in-review→decided sebagai metadata, bukan lifecycle penawaran. Versi katalog lama tetap dapat dirujuk dalam evaluasi historis; kategori retired tidak otomatis memigrasikan klaim.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit kurasi/keputusan, sumber dan waktu pelayanan manual. Notifikasi editor terdampak berisi aturan/versi, bukan bukti privat. Dependensi produk/operasi dan 001/009; DEC-001/003/013 OPEN; tidak mengarang daftar industri.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-005 | kategori P1 aktif dengan definisi dan minimum per jenis | editor memilih lalu menyimpan penawaran | simpan category_id/versi dan evaluasi kelengkapan sesuai jenis; category tidak membuktikan semua kebutuhan | BR-CAPABILITY-002, BR-CAPABILITY-003, BR-CAPABILITY-004 |
| AC-CAPABILITY-006 | istilah bebas belum disetujui katalog | editor mengirim usulan | usulan tersimpan untuk review tanpa menjadi kategori resmi atau mengubah filter wajib | BR-CAPABILITY-003 |
| AC-CAPABILITY-007 | reviewer katalog berwenang memakai sumber keputusan yang jelas | ia menyetujui sinonim/versi baru secara manual | sumber/aktor/hasil/waktu layanan tercatat, dan penawaran terdampak ditandai perlu review | BR-CAPABILITY-003, BR-CAPABILITY-024 |
| AC-CAPABILITY-008 | pengguna tanpa hak kurasi atau request memakai versi lama | ia mengubah minimum kategori | tolak perubahan; jangan menimpa versi terbaru atau mewajibkan sertifikat ke seluruh profil otomatis | BR-CAPABILITY-002, BR-CAPABILITY-003 |


<a name="alur-feat-capability-003"></a>

## FEAT-CAPABILITY-003 — Kapasitas, ketersediaan dan konfirmasi kebaruan

Penyedia mencatat kapasitas dan periode ketersediaan. Jika informasi sudah lama, mintalah konfirmasi untuk periode proyek sebelum memakai angka itu dalam rencana.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyedia mencatat kapasitas"] --> B["Cantumkan unit, periode dan pembaruan terakhir"]
  B --> C{"Ketersediaan periode sudah dikonfirmasi?"}
  C -->|Ya| D["Tampilkan kapasitas dengan sumber waktu"]
  C -->|Tidak| E["Tandai kebutuhan konfirmasi ulang"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Kapasitas, ketersediaan dan konfirmasi kebaruan dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-03, BP-06 §6.1, BP-08, BP-09; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-005, BR-CAPABILITY-006, BR-CAPABILITY-007, BR-CAPABILITY-008, BR-CAPABILITY-010; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Penanggung jawab kapasitas yang sah untuk penyedia/periode; pembaca hanya atribut yang boleh dipakai. Pemilik profil tidak menyatakan sumber daya pihak lain tanpa otoritas. |

### Layar, aksi dan alur
Pada Kapasitas pilih offering, periode/zona, unit dan basis total-declared/remaining-declared/estimate/unknown. Isi angka atau unknown, deklarasi available/limited/unavailable/unknown, sumber dan konfirmasi. Validasi unit/periode sebelum simpan. Perintah Konfirmasi ulang terpisah dari edit deskripsi; hitung freshness menurut policy. Sebelum komitmen arahkan ke Join/Agreement.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| quantity / lower / upper / unit / basis | angka/rentang jika diketahui; unit+basis wajib bagi angka pembanding | Data berizin; sumber privat terpisah | Nonnegatif, lower<=upper, unit dikenali; kosong bukan nol |
| period_start / period_end / timezone / source_ref | periode dan sumber wajib saat deklarasi digunakan | Sesuai izin | end>start; interval [awal,akhir) masih usulan DEC-014 |
| availability / confirmed_at / confirmer / freshness | deklarasi+aktor/waktu; freshness hasil sistem | Pemirsa sah melihat uncertainty | Tidak memakai updated_at deskripsi untuk confirmed_at; policy belum ada bukan current |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Availability dan freshness terpisah; periode habis perlu konfirmasi, bukan bergeser otomatis. Unit tak kompatibel menahan perbandingan. Validasi gagal tidak menimpa deklarasi sah sebelumnya.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit deklarasi/konfirmasi dengan party, unit, periode, sumber. Beri dampak minimum ke pemilik terkait jika memengaruhi pekerjaan; pesan bukan konfirmasi. Dependensi 004/007/009, Join/Agreement planned. DEC-014 OPEN; tidak menjanjikan ledger/reservasi real-time.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-009 | penanggung jawab sah memasukkan angka bersatuan/periode dan sumber | ia menyimpan serta mengonfirmasi deklarasi | data beserta basis, sumber, confirmer/confirmed_at tersimpan; availability dan freshness terpisah | BR-CAPABILITY-005, BR-CAPABILITY-006, BR-CAPABILITY-010 |
| AC-CAPABILITY-010 | nilai negatif/rentang terbalik/periode invalid atau unit tak dapat dibandingkan | simpan/agregasi diminta | tolak bagian invalid/perbandingan tanpa konversi sah; unknown tidak diubah menjadi nol atau reputasi buruk | BR-CAPABILITY-005, BR-CAPABILITY-007 |
| AC-CAPABILITY-011 | data lama perlu konfirmasi atau periode berakhir | editor hanya mengubah deskripsi profil | freshness tidak diperbarui menjadi current, jadwal tidak bergeser dan available lama tidak dianggap kepastian | BR-CAPABILITY-006, BR-CAPABILITY-010 |
| AC-CAPABILITY-012 | profil available dengan kapasitas yang dinyatakan | pengguna memasukkannya ke shortlist/undangan | tidak ada reservasi atau pengurangan kapasitas otomatis; komitmen perlu konfirmasi Join/Agreement | BR-CAPABILITY-008 |


<a name="alur-feat-capability-004"></a>

## FEAT-CAPABILITY-004 — Pool bersama dan indikasi overlap supply

Jika dua penawaran mengandalkan teknisi yang sama pada minggu yang sama, tampilkan kemungkinan benturan. Koordinator perlu memeriksa kapasitas bersama sebelum menjanjikan kedua pekerjaan.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator membandingkan penawaran"] --> B["Telusuri sumber tenaga dan periode"]
  B --> C{"Ada indikasi sumber tenaga tumpang tindih?"}
  C -->|Ya| D["Minta konfirmasi kapasitas bersama"]
  C -->|Tidak| E["Gunakan informasi dalam batas bukti"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Pool bersama dan indikasi overlap supply dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-06 §6.1, BP-07, BP-16, BP-18; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-005, BR-CAPABILITY-008, BR-CAPABILITY-009, BR-CAPABILITY-025; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Pengelola kapasitas sesuai lingkup provider menghubungkan sumber daya; pembaca hanya indikasi overlap yang diizinkan, bukan nama pegawai/klien privat. |

### Layar, aksi dan alur
Pada Sumber daya bersama editor menghubungkan beberapa offering ke pool yang diketahui, periode dan unit. Tandai mapped/partially-mapped/unknown. Ringkasan supply menandai hubungan bersama dan tidak menjumlahkannya sebagai sumber independen. Bila data lintas perusahaan tidak lengkap, minta review manual sebelum komitmen, tanpa menebak relasi privat.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| pool_id / provider_party / offering_refs | ID/party dan relasi wajib bila mapped | Relasi internal privat kecuali disetujui | Editor harus berhak pada sumber; satu pool dipakai ulang bukan disalin jadi pool baru |
| quantity_basis / unit / period | deklarasi bersatuan/periode | Ringkasan sesuai scope | Agregasi hanya semantik kompatibel; dua offering satu pool bukan dua kapasitas |
| overlap_knowledge / source_ref / confirmed_at | status pengetahuan+sumber | Pemirsa berhak menerima uncertainty | Unknown bukan independen; tidak mengklaim deteksi seluruh komitmen eksternal |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Status pemetaan bukan status reservasi. Perubahan relasi menghasilkan versi; pool yang belum dipetakan tidak dianggap bebas. Status pekerjaan proyek tetap milik modul proyek.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit pemetaan/versi dan sumber manual; notifikasi pemilik kapasitas terkait tanpa nama klien privat. Dependensi 003/007/010; DEC-014 OPEN, pemetaan manual P1 bukan mesin booking global.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-013 | dua layanan berbagi pool P dengan unit/periode sama | ringkasan menampilkan keduanya | tampilkan dua jenis layanan tetapi kapasitas P dihitung sebagai satu sumber bersama, bukan dua supply independen | BR-CAPABILITY-005, BR-CAPABILITY-009, BR-CAPABILITY-025 |
| AC-CAPABILITY-014 | unit/periode berbeda atau overlap partially-mapped | agregasi jumlah diminta | jangan menyimpulkan angka total setara atau seluruh relasi independen; jelaskan ketidakpastian yang boleh dibagikan | BR-CAPABILITY-005, BR-CAPABILITY-009 |
| AC-CAPABILITY-015 | shortlist memuat dua offering pada pool sama | shortlist disimpan | tidak membuat reservasi/pengurangan supply atau klaim kapasitas ganda; komitmen tetap Join/Agreement | BR-CAPABILITY-008, BR-CAPABILITY-009 |
| AC-CAPABILITY-016 | pool internal mencantumkan orang/klien/proyek privat | pembaca hanya boleh ringkasan overlap | hasil tidak memaparkan identitas atau jadwal privat; metrik tidak menganggap setiap offering sebagai supply independen | BR-CAPABILITY-009, BR-CAPABILITY-025 |


<a name="alur-feat-capability-005"></a>

## FEAT-CAPABILITY-005 — Portofolio, atribusi kontribusi dan permintaan konfirmasi

Pada portofolio tim, penyedia menyebut bagian yang ia kerjakan dan pihak yang dapat mengonfirmasi. Catat kontribusi spesifik agar pembaca memahami siapa menghasilkan apa.

**Alur fitur**

```mermaid
flowchart TD
  A["Kontributor mengajukan portofolio"] --> B["Nyatakan unit kerja dan rujukan sumber"]
  B --> C{"Pihak berwenang mengonfirmasi kontribusi?"}
  C -->|Ya| D["Tampilkan konfirmasi sesuai lingkup"]
  C -->|Tidak| E["Pertahankan status klaim dan dasar permintaan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Portofolio, atribusi kontribusi dan permintaan konfirmasi dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-07, BP-09, BP-10, BP-12; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-011, BR-CAPABILITY-012, BR-CAPABILITY-014, BR-CAPABILITY-015; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Pemilik profil berhak menyatakan kontribusi; pihak konfirmasi harus teridentifikasi/terlibat sesuai konteks. Editor tidak menulis respons target atau izin pihak lain. |

### Layar, aksi dan alur
Pada Pengalaman tambahkan hasil/konteks, subjek, peran kontribusi, tanggal dan referensi sumber berhak. Tautan proyek privat tidak disalin otomatis. Pilih target/cakupan/versi untuk Minta konfirmasi; target meninjau lalu confirm/decline/needs-correction atau tidak merespons. Konfirmasi disimpan bersumber; publikasi ringkasan/file meminta izin terpisah pada 007.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| evidence_id / subject_party / contribution / outcome_context | ID/subjek/peran/hasil wajib bagi klaim | Pemilik/reviewer dan pemirsa berizin | Pengalaman organisasi bukan otomatis seluruh anggota; hasil selesai bukan hasil diterima |
| source_ref / date / claim_version | referensi+tanggal+versi | Berkas/sumber privat punya ACL sendiri | Pengalaman luar platform tetap self-claim, tidak membuat acceptance fiktif |
| confirmation_target / scope / response_ref | target+scope saat request; respons dari pihak eligible | Pihak request/reviewer relevan | Objek/versi dikunci pada respons; pemohon tidak self-confirm sebagai independen |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** requested→confirmed/declined/needs-correction/cancelled; koreksi substansial membuat permintaan baru tertaut. Tidak ada respons tetap requested; delivery terpisah, tidak auto-confirm.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit klaim, target, cakupan, respons dan versi; notifikasi minimum kepada target yang sah. Dependensi Identity/Trust/Acceptance/007. DEC-005/007/015 OPEN; konfirmasi keterlibatan bukan penilaian kualitas/izin publikasi.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-017 | pegawai hanya berkontribusi sebagian pada proyek C | ia menambahkan pengalaman sendiri | simpan peran pribadi dan sumber; jangan mengklaim semua hasil organisasi sebagai hasilnya atau mewariskan bukti otomatis | BR-CAPABILITY-011 |
| AC-CAPABILITY-018 | target eligible meninjau objek/versi dan cakupan tertentu | target mengonfirmasi | respons bersumber/tanggal tercatat untuk cakupan itu, terpisah dari pemeriksaan dokumen/kualitas/izin publikasi | BR-CAPABILITY-012, BR-CAPABILITY-014, BR-CAPABILITY-015 |
| AC-CAPABILITY-019 | pemohon menekan konfirmasi sendiri atau pesan belum dibalas | ia meminta label confirmed independen | tolak label tersebut; status delivery/diam tidak menjadi respons atau skor kualitas buruk | BR-CAPABILITY-014 |
| AC-CAPABILITY-020 | admin hanya punya grant baca proyek privat | ia menyalin berkas/nama klien ke portofolio publik | tahan publikasi sampai izin objek/tujuan/pemirsa dari pihak berhak tersedia; grant baca tidak cukup | BR-CAPABILITY-015 |


<a name="alur-feat-capability-006"></a>

## FEAT-CAPABILITY-006 — Sertifikasi dan ringkasan pemeriksaan Trust

Tampilkan sertifikat bersama penerbit, lingkup dan keadaan pemeriksaannya. Pemeriksaan identitas perusahaan saja belum membuktikan sertifikat suatu layanan berlaku.

**Alur fitur**

```mermaid
flowchart TD
  A["Penyedia menyertakan sertifikat"] --> B["Cocokkan subjek, bukti dan status Trust"]
  B --> C{"Ada pemeriksaan yang berlaku untuk bukti ini?"}
  C -->|Ya| D["Tampilkan ringkasan beserta masa berlaku"]
  C -->|Tidak| E["Tampilkan status bukti yang sebenarnya"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Sertifikasi dan ringkasan pemeriksaan Trust dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-02, BP-06 §6.1, BP-10, BP-17; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-007, BR-CAPABILITY-012, BR-CAPABILITY-013, BR-CAPABILITY-014, BR-CAPABILITY-023; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Editor menyampaikan klaim/bukti yang berhak; reviewer Trust ditugaskan untuk cakupan tertentu; pembaca hanya melihat ringkasan/berkas sesuai izin. |

### Layar, aksi dan alur
Pada Sertifikasi isi penerbit, subjek, lingkup, tanggal dan bukti; simpan sebagai self-claim. Ajukan pemeriksaan berlingkup atau konfirmasi pihak relevan melalui proses terpisah. Tampilkan keputusan sumber/objek/versi/pemeriksa/tanggal/batas yang sah. Evaluasi batas berlaku saat tampil/evaluasi. Koreksi/keberatan membuka kasus tertaut, tidak mengedit putusan Trust dari profil.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| issuer / subject / certificate_scope / evidence_ref | penerbit+subjek+lingkup+ref wajib bagi klaim | Ringkasan dan berkas terpisah | Tidak memakai verified organisasi untuk seluruh sertifikat |
| issued_at / expires_at | tanggal terbit; akhir jika ada | Sesuai izin | Jika keduanya ada akhir setelah awal; pada batas akhir tak dianggap aktif (usulan policy) |
| review_ref / reviewer / scope / decision_at / appeal_ref | metadata keputusan dari Trust, banding opsional | Pihak berhak, bukan editor bebas | Keputusan harus cocok objek/versi, tidak menjadi label universal |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Lifecycle pemeriksaan mengikuti Trust; capability membaca ringkasan, bukan menetapkan skor. Expired berbeda dari false/fraud; disputed berbeda dari laporan terbukti. Nonrespons bukan gagal kualitas.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit submission/referensi keputusan/tampilan status relevan; notifikasi update minimum pemilik/reviewer. Dependensi Trust/005/007/008; DEC-005/011/015 OPEN. Tidak mengklaim integrasi penerbit atau legalitas otomatis.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-021 | sertifikat berakhir pada T dengan bukti historis berizin | waktu mencapai T | hentikan klaim sertifikasi aktif; boleh tampilkan konteks historis berlingkup sesuai izin tanpa menyimpulkan penipuan | BR-CAPABILITY-013 |
| AC-CAPABILITY-022 | Trust memeriksa dokumen tertentu untuk versi v | ringkasan ditampilkan | tampilkan sumber/pemeriksa/cakupan/tanggal/batas v, bukan verified semua kemampuan; klaim/nonrespons tetap dibedakan | BR-CAPABILITY-012, BR-CAPABILITY-014 |
| AC-CAPABILITY-023 | bukti tidak tersedia/privat atau penyedia baru tanpa riwayat | pemilik kebutuhan membandingkan | tandai informasi kurang sesuai hak, bukan nol kemampuan atau reputasi buruk | BR-CAPABILITY-007 |
| AC-CAPABILITY-024 | pemilik melaporkan koreksi/keberatan atas atribusi atau pemeriksaan | kasus ditinjau reviewer berwenang | catat sumber, tanggapan dan keputusan/banding tertaut; laporan sendiri tidak menjadi fakta/larangan semua profil | BR-CAPABILITY-023 |


<a name="alur-feat-capability-007"></a>

## FEAT-CAPABILITY-007 — Visibilitas, izin per tujuan/pemirsa dan pencabutan

Pemilik menentukan siapa boleh melihat suatu bukti dan untuk tujuan apa. Saat izin dicabut, periksa lagi akses saat bukti hendak dibuka atau dibagikan.

**Alur fitur**

```mermaid
flowchart TD
  A["Pemirsa meminta bukti kemampuan"] --> B["Periksa pemirsa, objek dan tujuan saat akses"]
  B --> C{"Izin penggunaan masih berlaku?"}
  C -->|Ya| D["Tampilkan bagian yang diizinkan"]
  C -->|Tidak| E["Tahan akses atau penyerahan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Visibilitas, izin per tujuan/pemirsa dan pencabutan dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-07, BP-09, BP-12, BP-18; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-015, BR-CAPABILITY-016, BR-CAPABILITY-017, BR-CAPABILITY-022; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Pemilik informasi/pihak yang diwajibkan policy menyetujui objek/versi/tujuan/pemirsa. Admin/petugas/pembeli berbayar tidak mendapat izin universal. |

### Layar, aksi dan alur
Pada Bagikan pilih terpisah penawaran, ringkasan, berkas, nama klien dan relasi graph. Pratinjau konten/pemirsa; minta izin pihak berhak jika diperlukan. Requested tidak membuka konten. Active hanya pada cakupan yang disetujui. Revoke/expiry membatasi pembacaan dan penggunaan ulang baru pada detail/search/ekspor/graph; snapshot historis hanya dasar minimal yang masih sah.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| object_ref / version / content_scope / purpose / audience | semua wajib untuk izin | Pemohon dan pemberi sesuai hak | Audience private/selected/network/public hanya mode disahkan DEC-013/015 |
| grantor / authority_ref / consent_ref / valid_until | pemberi+otoritas+persetujuan wajib saat active; batas jika ada | Bukti izin privat | Siapa perlu menyetujui mengikuti policy; data proyek tidak otomatis milik editor |
| revoked_at / effective_state / derivative_refs | metadata sistem | Pembaca hanya alasan aman; reviewer kasus terbatas | Pemeriksaan efektif tidak menunggu pembaruan indeks; riwayat tidak menjamin konten dapat dibaca selamanya |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** requested→active/declined/cancelled; active→revoked/expired. Permintaan baru setelah terminal memakai ID baru, tidak restore. Keputusan publication berbeda dari izin file/graph.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit penerimaan/pencabutan dan scope; beri notifikasi pihak terdampak secara minimum. Keterlambatan delivery/indeks tidak mempertahankan hak. Dependensi Identity/008/009/access-data. DEC-007/015 OPEN; tidak menjamin hapus salinan pihak luar.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-025 | izin ringkasan aktif, berkas dan nama klien tidak diizinkan | pemirsa membaca profil/search | hanya ringkasan berizin terlihat; berkas/klien/relasi privat tidak terbuka otomatis | BR-CAPABILITY-015, BR-CAPABILITY-016 |
| AC-CAPABILITY-026 | pihak berhak menyetujui objek v untuk tujuan/pemirsa tertentu | sistem mengaktifkan izin | konten hanya dapat dipakai dalam scope tersebut; membership/grant proyek tidak mengganti izin | BR-CAPABILITY-015 |
| AC-CAPABILITY-027 | izin dicabut lebih dahulu namun indeks/hasil ekspor lama masih memuat referensi | pembaca meminta konten atau penggunaan ulang | tolak di luar hak efektif dan batasi turunan, tanpa menunggu indeks atau memakai tautan lama | BR-CAPABILITY-016, BR-CAPABILITY-017 |
| AC-CAPABILITY-028 | snapshot seleksi lama menunjuk bukti yang kini privat/tak berizin | pihak meminta akses historis | berikan hanya metadata/dasar minimal yang masih sah menurut retensi/tujuan; snapshot bukan salinan publik permanen | BR-CAPABILITY-022 |


<a name="alur-feat-capability-008"></a>

## FEAT-CAPABILITY-008 — Versi, publikasi, penarikan, arsip dan koreksi/moderasi

Saat deskripsi penawaran berubah, simpan versi yang dipublikasikan. Pembaca yang menelusuri pemilihan mitra perlu tahu versi yang tersedia ketika pilihan dibuat.

**Alur fitur**

```mermaid
flowchart TD
  A["Editor memperbarui penawaran"] --> B["Bandingkan revisi dan persyaratan publikasi"]
  B --> C{"Versi sumber masih sesuai?"}
  C -->|Ya| D["Simpan versi baru beserta riwayat"]
  C -->|Tidak| E["Muat ulang dan telaah konflik"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Versi, publikasi, penarikan, arsip dan koreksi/moderasi dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-08, BP-09, BP-10, BP-12, BP-20; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-018, BR-CAPABILITY-019, BR-CAPABILITY-020, BR-CAPABILITY-023; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Editor publish/withdraw pada party sendiri; reviewer kasus menetapkan hold terbatas sesuai otoritas. Koordinator menangani dampak proyek melalui grant proyek, bukan lewat kepemilikan profil. |

### Layar, aksi dan alur
Pada Riwayat penawaran bandingkan versi lalu simpan edit sebagai draft baru. Publish baru memeriksa minimum/izin dan mengganti satu versi discovery terkini. Withdraw/archive mengeluarkan offering dari discovery baru, memberi dampak minimum untuk proyek aktif. Laporkan koreksi/banding lewat kasus; hold hanya putusan reviewer berlingkup. Restore offering membuat draft baru dan evaluasi ulang.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| offering_id / version / replaces_ref / expected_version | identitas/versi wajib | Sesuai pemilik dan hak histori | Tidak menimpa konfirmasi atau atribusi versi lama; konflik tolak dan rekonsiliasi |
| publication_state / audience / impact_refs | status/pemirsa dan dampak bila ada | Discovery sesuai hak; dampak proyek hanya pihak berhak | Draft/published/withdrawn/archived bukan status proyek/hasil/pembayaran |
| moderation_state / case_ref / decision_scope | normal/held, kasus/scope wajib bila hold | Reviewer/pihak kasus; label publik sesuai policy | Laporan masuk bukan auto-hold universal; pelepasan hold tidak auto-publish |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** BUS bagian 7 berlaku: published edit→draft versi baru, withdrawn/archived→draft baru; moderation normal/held terpisah. Versi lama tidak boleh bertahan sebagai current jika sudah diketahui salah/tidak diizinkan.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit versi/publish/withdraw/hold/putusan; notifikasi editor dan koordinator berhak tanpa membuka kontrak lain. Dependensi 001/007/Trust/Join/Agreement. DEC-011/013/015 OPEN; tidak auto-cancel atau auto-accept.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-029 | published v masih sah dan editor mengubah lingkup | draft v+1 disimpan lalu publish sah | konfirmasi v tidak ditulis ulang; hanya satu versi terkini untuk discovery, dengan riwayat sesuai hak | BR-CAPABILITY-018, BR-CAPABILITY-019 |
| AC-CAPABILITY-030 | offering terkait proyek aktif | pemilik menarik/mengarsipkan | hentikan discovery baru, catat dampak minimum; kontrak, tanggung jawab, penerimaan hasil dan pembayaran tidak berubah otomatis | BR-CAPABILITY-020 |
| AC-CAPABILITY-031 | laporan atribusi belum diputus atau reviewer tidak berwenang | permintaan hold seluruh profil diajukan | jangan otomatis menganggap tuduhan benar atau melarang semua offering; kasus berlingkup dan banding tersedia | BR-CAPABILITY-023 |
| AC-CAPABILITY-032 | izin versi lama telah dicabut dan versi baru belum dipublikasikan | pembaca mencoba memakai versi lama sebagai current | batasi tampilan lama segera; draft baru tidak menjadi alasan mempertahankan data tak berizin | BR-CAPABILITY-019 |


<a name="alur-feat-capability-009"></a>

## FEAT-CAPABILITY-009 — Discovery, handoff seleksi dan kondisi komersial indikatif

Saat menemukan penawaran yang relevan, koordinator membawa rujukan versi profil ke seleksi. Harga indikatif dan ketersediaan yang tampil masih perlu dikonfirmasi sebelum membuat kesepakatan.

**Alur fitur**

```mermaid
flowchart TD
  A["Koordinator menemukan layanan"] --> B["Pilih paket dan versi profil berizin"]
  B --> C{"Informasi boleh diteruskan ke seleksi?"}
  C -->|Ya| D["Kirim rujukan penawaran ke Opportunity"]
  C -->|Tidak| E["Batasi informasi dan minta dasar izin"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Discovery, handoff seleksi dan kondisi komersial indikatif dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-05, BP-06 §6.1, BP-09, BP-12, BP-13, BP-17; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-007, BR-CAPABILITY-008, BR-CAPABILITY-016, BR-CAPABILITY-021, BR-CAPABILITY-022, BR-CAPABILITY-026; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Pemilik kebutuhan yang berhak membaca kandidat; penyedia menentukan data/harga indikatif yang boleh dibagikan. Pencarian tidak memberi grant proyek, izin bukti atau kontrak. |

### Layar, aksi dan alur
Pada Cari kemampuan pilih kategori/periode/atribut yang diizinkan. Sistem menampilkan versi offering, deklarasi/freshness/unit, ringkasan bukti yang sah dan kekurangan informasi. Buka detail sesuai hak; kirim referensi ke Opportunity untuk syarat wajib/preferensi. Bila harga diisi, tampilkan basis/mata uang/lingkup/waktu sebagai indikatif. Shortlist/Minta informasi tidak membuat reservasi atau komitmen.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| provider / offering / version / evaluation_context | ID+versi+konteks kebutuhan wajib saat handoff | Pemilik kebutuhan sesuai hak | Sumber aktual dan versi jelas; tidak memakai fakta privat tersembunyi |
| allowed_attributes / freshness / evidence_refs / gaps | atribut/sumber/kekurangan sesuai izin | Hanya scope pemirsa | Unknown tidak dianggap nol/terpenuhi; bukti wajib yang tak dapat dipakai perlu informasi tambahan |
| indicative_price / currency / basis / scope / period / source | opsional; mata uang/basis/lingkup/waktu/sumber jika harga dipakai | Sesuai izin harga | Tidak ada harga default rekaan atau tarif final; snapshot hanya dasar minimal sah |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Discovery memakai offering published yang eligible, consent dan moderation efektif. Handoff bukan keputusan kandidat layak final. Versi lama ditandai berubah/perlu tinjau bila relevan, tidak disajikan sebagai current.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit handoff/sumber/versi dan permintaan informasi penting; notifikasi penyedia hanya data kebutuhan yang boleh dibagikan. Dependensi 003/006/007/008, Opportunity planned. DEC-004/007/013/014/015 OPEN; ranking AI/skor universal ditunda.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-033 | kandidat published dan atribut boleh dibagi | pemilik kebutuhan melakukan handoff | sertakan pihak/offering/versi, atribut/unit/periode/freshness/sumber dan gap; evaluasi syarat wajib/preferensi tetap Opportunity | BR-CAPABILITY-016, BR-CAPABILITY-021 |
| AC-CAPABILITY-034 | bukti wajib tidak berizin atau kapasitas unknown | seleksi memakai profil tersebut | tidak membocorkan bukti atau menyatakan pasti memenuhi/tidak mampu; tandai kebutuhan informasi sesuai hak | BR-CAPABILITY-007, BR-CAPABILITY-016, BR-CAPABILITY-021 |
| AC-CAPABILITY-035 | shortlist dan referensi historis sudah dibuat | izin konten dicabut lalu shortlist dibuka ulang | tidak membuat reservasi atau mempertahankan pembacaan konten yang hilang haknya; snapshot minimal dievaluasi ulang | BR-CAPABILITY-008, BR-CAPABILITY-022 |
| AC-CAPABILITY-036 | harga indikatif lengkap atau harga belum dibagi dan penyedia membeli paket | hasil dibandingkan | harga kosong tetap tidak diketahui, harga terisi menampilkan mata uang/basis/cakupan/periode/sumber dan belum mengikat; tidak membuat kontrak/ranking trust/AI universal | BR-CAPABILITY-026 |


<a name="alur-feat-capability-010"></a>

## FEAT-CAPABILITY-010 — Operasi manual, audit dan mutu jaringan kemampuan

Petugas dapat menandai profil yang kurang lengkap dan meminta koreksi kepada penyedia. Riwayat perlu menunjukkan perubahan yang dilakukan serta bagian yang masih berupa klaim penyedia.

**Alur fitur**

```mermaid
flowchart TD
  A["Petugas menelaah mutu profil"] --> B["Periksa kelengkapan dan sumber klaim"]
  B --> C{"Ada kekurangan yang perlu diperbaiki?"}
  C -->|Ya| D["Kirim permintaan koreksi kepada penyedia"]
  C -->|Tidak| E["Catat hasil penelaahan"]
```


| Metadata | Spesifikasi |
|---|---|
| Tujuan | Operasi manual, audit dan mutu jaringan kemampuan dengan data dan kewenangan yang dapat ditelusuri |
| Sumber | BP-12, BP-14, BP-16, BP-18, BP-19; [BUS-CAPABILITY](../01-business/02-capability.md) bagian 6 |
| Aturan langsung | BR-CAPABILITY-010, BR-CAPABILITY-019, BR-CAPABILITY-024, BR-CAPABILITY-025; kontrak bersama K-01–K-08 berlaku |
| Fase/status | P1 dasar, review-ready sebagai usulan turunan; belum approved/diimplementasikan |
| Aktor/akses/prasyarat | Operasi jaringan/reviewer hanya lingkup kasus/kurasi yang ditugaskan; pemilik proses berwenang membaca metrik berizin. Dukungan tidak memberi diri sendiri izin pelanggan. |

### Layar, aksi dan alur
Pada Antrean bantuan pilih kasus profil/kategori/kapasitas/bukti; catat sumber, tindakan, hasil dan waktu pelayanan nyata. Perubahan tetap membutuhkan hak aktor dan persetujuan pihak terkait. Pada Mutu supply pilih segmen/periode/kohor dan definisi metrik versi tertentu; tampilkan kelengkapan, freshness, respons, overlap dan beban manual beserta unknown/backlog. Audit riwayat objek dan koreksi tertaut tanpa overwrite.

### Data, validasi dan visibilitas
Wajib berarti pada tahap/aksi terkait; bukan semua field diminta pada onboarding. ID/status/actor dari sistem tidak boleh diganti klien.
| Field konseptual | Bentuk/kewajiban | Visibilitas | Validasi/invariant |
|---|---|---|---|
| case_ref / actor / party / action / object_version / source | referensi/aktor/objek/sumber wajib untuk tindakan penting | Reviewer berhak dan pihak relevan | Bukti audit tidak menyimpan kredensial/berkas privat bebas; perubahan usang ditolak |
| work_duration / outcome / recorded_at | durasi aktual/estimasi dilabeli; hasil/waktu | Operasi berhak, agregat sesuai izin | Tidak mengarang waktu/biaya atau mengonfirmasi kapasitas dari edit administratif |
| metric_definition_version / segment / cohort / window / denominator | definisi+segmen+kohor/jendela/denominator wajib untuk rasio | Pengguna metrik berhak | Unknown/pending belum matang dipisah; minimum/jendela belum disahkan tidak menghasilkan rasio pasti |

### Status, alternatif, kondisi gagal dan efek
- **Transisi/alternatif:** Status kasus/progres dukungan berbeda dari profil dan sertifikasi. Metric current mengikuti sumber dan policy, bukan label updated_at paling baru. Koreksi menambah catatan baru; kontrak audit identity berlaku.
- **Empty/loading/sukses/error/retry:** kontrak K-04 berlaku penuh untuk layar di atas. Empty hanya setelah pembacaan berhasil; loading tidak dianggap nol/tidak ada. Sukses menampilkan ID/versi/status tersimpan. Field invalid ditunjukkan per aturan; ACCESS_DENIED tidak membuka informasi privat. Konflik harus muat ulang dan tinjau; dependency/policy kurang menahan aksi bergantung; hasil simpan tidak pasti direkonsiliasi sebelum retry. Data yang aksesnya dicabut tidak dipertahankan di tampilan sebagai fallback.
- **Efek/notifikasi/audit/dependensi/batas:** Audit setiap keputusan manual serta revisi, sumber/hasil/waktu; notifikasi pemilik kasus minimum. Dependensi Identity/002/003/007/Insights. DEC-008/009/013/014/015 OPEN; tanpa baseline/target palsu atau izin publikasi atas nama pihak lain.

### Acceptance criteria
Semua AC adalah spesifikasi uji, belum hasil tes aplikasi. Kebijakan dalam Given merupakan fixture eksplisit yang harus disahkan/dinyatakan dalam uji, bukan angka atau keputusan produksi yang sudah disetujui.
| ID | Given | When | Then | BR langsung |
|---|---|---|---|---|
| AC-CAPABILITY-037 | operasi ditugaskan pada kasus profil dengan akses cukup | ia memberi bantuan manual yang sah | catat actor/party/sumber/objek/versi/hasil/waktu pelayanan; dukungan tidak memberi persetujuan publikasi atau label verified sendiri | BR-CAPABILITY-024, BR-CAPABILITY-019 |
| AC-CAPABILITY-038 | petugas hanya memperbaiki deskripsi atau metadata operasi | dashboard freshness dibaca | confirmed_at kapasitas tidak ikut naik; kebutuhan konfirmasi ulang tetap terlihat | BR-CAPABILITY-010 |
| AC-CAPABILITY-039 | metrik menilai periode/kohor dengan definisi minimum dan pool yang sama | laporan mutu supply dihitung | denominator/sumber/version ditampilkan, unknown/pending terpisah dan pool tak digandakan; profil/edge baru bukan kolaborasi berhasil | BR-CAPABILITY-025 |
| AC-CAPABILITY-040 | dua petugas memakai versi lama atau retry hasil simpan belum pasti | perubahan/konfirmasi diulang | rekonsiliasi status/ID aksi; tolak overwrite usang dan jangan menggandakan perubahan atau riwayat keputusan | BR-CAPABILITY-019 |

## 4. Acceptance criteria bersama
Fixture harus menyatakan policy/aktor/otoritas secara eksplisit; bukan keputusan pemilik produksi. Keenam AC ini melengkapi, bukan menggantikan, AC khusus.
| ID | Given | When | Then | BR |
|---|---|---|---|---|
| AC-CAPABILITY-041 | aktor hanya punya membership/admin perusahaan A | ia memanipulasi party/ID bukti perusahaan B untuk edit/publish/baca | tolak berdasarkan hak efektif per resource; tidak meminjam konteks organisasi lain, membuka bukti atau memberi mandat/grant proyek | BR-CAPABILITY-001, BR-CAPABILITY-016 |
| AC-CAPABILITY-042 | publish/pencabutan telah sah tersimpan tetapi pesan notifikasi gagal | delivery diulang setelah status direkonsiliasi | tidak menggandakan versi/izin/konfirmasi; delivery bukan acceptance dan hak dicabut tidak bertahan karena pesan gagal | BR-CAPABILITY-014, BR-CAPABILITY-017, BR-CAPABILITY-019 |
| AC-CAPABILITY-043 | sumber waktu mencapai akhir izin/sertifikat atau periode capacity menurut fixture disahkan | halaman/detail/handoff diminta dari cache lama | nilai efektif dievaluasi ulang, klaim aktif/akses tak sah ditahan; waktu ditampilkan dengan zona, tanpa mengarang ambang freshness | BR-CAPABILITY-010, BR-CAPABILITY-013, BR-CAPABILITY-017 |
| AC-CAPABILITY-044 | policy minimum/izin/freshness yang wajib untuk aksi belum tersedia atau dasar akses gagal dibaca | sistem diminta publish/menyatakan current/memublikasikan bukti | tahan aksi bergantung dan tampilkan butuh keputusan/retry; simpan draft/unknown aman, tidak memakai default publik atau izin tak terbukti | BR-CAPABILITY-002, BR-CAPABILITY-007, BR-CAPABILITY-015, BR-CAPABILITY-018 |
| AC-CAPABILITY-045 | request simpan memakai versi usang atau respons timeout | pengguna mengulang tindakan | jangan overwrite versi terbaru; gunakan ID aksi logis dan status aktual untuk mencegah duplikasi, riwayat koreksi tetap tertaut | BR-CAPABILITY-019 |
| AC-CAPABILITY-046 | operator memiliki data privat proyek tetapi izin penggunaan untuk graph/analitik tidak ada | ringkasan/ranking/ekspor/metric diminta | jangan memakai relasi/bukti privat sebagai sinyal tersembunyi atau salinan permanen; hanya lingkup berizin dan dasar historis minimal yang sah | BR-CAPABILITY-016, BR-CAPABILITY-022, BR-CAPABILITY-025 |

## 5. Kontrak lintas modul dan keputusan terbuka
| Modul | Kontrak informasi / perilaku | Batas dan keputusan |
|---|---|---|
| Identity | actor/party, edit/publish, membership/mandat/grant dan izin resource; deny saat tidak efektif | Role konkret/otoritas masih DEC-006; tidak memberi hak perusahaan dari membership saja |
| Opportunity | offering/versi, atribut yang boleh digunakan, kapasitas/unit/periode/freshness, bukti/gap dan harga indikatif opsional | Definisi kandidat layak, syarat wajib/preferensi/ranking di modul tersebut, bukan di kategori capability |
| Join/Agreement | Konfirmasi ulang kapasitas/lingkup dan pihak sebelum komitmen; dampak perubahan profil | Tidak ada booking global otomatis; perubahan biaya/tanggung jawab butuh persetujuan yang sesuai |
| Workspace/Acceptance | Referensi konteks/hasil yang berhak digunakan sebagai pengalaman | Pekerjaan selesai berbeda dari hasil diterima; tidak menyalin proyek privat ke portofolio otomatis |
| Trust/Operations | Bukti/versi, konfirmasi, keputusan pemeriksaan, koreksi/banding dan case scope | DEC-005/011/015 untuk checklist/reviewer/hold; capability tidak membuat skor atau label legal universal |
| Access-data/Insights | Izin objek/versi/tujuan/pemirsa, sumber definisi metrik/segmen/kohor dan snapshot minimal sah | DEC-007/015; privacy gate berlaku pada turunan, jangan memakai private graph sebagai ranking tersembunyi |
| Integrasi/delivery | Referensi aksi/perubahan/konfirmasi dan sumber waktunya; kegagalan delivery terpisah | DEC-008/009; belum bukti broker/API/penerbit sertifikat/vendor tersedia |

### Parameter yang harus diputuskan
- DEC-013 (terkait DEC-001/003): kategori/sinonim/versi awal, minimum tiap jenis provider/layanan dan mode pemirsa P1. Tidak ada kategori/sertifikat universal rekaan.
- DEC-014: unit/presisi/konversi, basis total/sisa-declared/estimate, periode dan interval [awal,akhir) sebagai usulan, ambang freshness, pool/overlap dan penanggung jawab konfirmasi. Jangan mengambil TTL undangan identity untuk data kapasitas.
- DEC-015 dan DEC-005/007/010/011: atribusi/konfirmasi, checklist bukti, siapa harus memberi izin tiap konten, scope hold/moderasi/banding dan hak histori/retensi/snapshot. Memblokir finalisasi policy produksi.
- DEC-004: harga/paket komersial; nilai indikatif tidak mengikat, tidak membeli trust atau akses bukti.
- DEC-008/009: kapasitas teknis, performa/pemulihan dan kanal integrasi. Field konseptual bukan schema database fisik.
- Nilai batas teks, ukuran berkas, format/satuan yang didukung dan cara unduh aman harus diperinci pada dokumen kualitas/access-data; jangan diam-diam menganggap tak terbatas atau memilih angka palsu.

## 6. Kelengkapan dan kelanjutan
[Traceability](../00-governance/traceability.md) memetakan seluruh 26 BR ke fitur/AC langsung. Ke-46 AC ini belum dieksekusi; tidak ada aplikasi atau bukti pilot yang dihasilkan sesi ini. SC-CAPABILITY-001–014 tetap skenario bisnis sumber dan tidak dihitung sebagai AC tambahan.

Masing-masing fitur telah memuat sumber, fase, aktor/akses, alur, field/validasi/visibilitas, status, kondisi UI/error/retry, efek/notifikasi/audit, dependensi dan batas. Kebijakan yang masih OPEN tetap blocker implementasi terkait. Pendalaman capability sesi 32 akan merekonsiliasi dengan Opportunity/Join/Trust/access-data; rencana berikutnya setelah draf sesi 4 adalah bisnis Opportunity.

## Pendalaman32 —17 November2026
[Review kapasitas/pool/bukti/visibilitas](../00-governance/reviews/32-capability.md) memperdalam26 BR/10 fitur/46 AC sumber dengan46 varian per-AC,12 fixture dan4 gap policy. Baseline BR/AC tidak diubah;semuanya belum diuji aplikasi atau approved.

Penjelas U:pool source ID sama bukan penjumlahan banyak offering;konflik deklarasi pool sama perlu authority/version reconciliation,tidak memilih sum/max/arrival terbaru. Pool berbeda dengan mapping overlap partial tidak diasumsikan disjoint. Unit/basis/window/freshness harus compatible dan policy conversion eksplisit. Description updated bukan capacity confirmed;available declaration bukan fresh/reserved/komitmen. Shortlist/invite tidak reserve/decrement,komitmen ke Join/Agreement.

Ringkasan/file/client/edge graph/analytics/model-use/history punya purpose/audience/current rights terpisah. Confirmation experience bukan verification semua kemampuan atau consent publikasi. Revoke menahan penggunaan baru sebelum index update;draft v2 tidak mempertahankan v1 yang izin sudah dicabut. Claim expired aktif berbeda private/unavailable unknown dan no-history bukan0/buruk.

DEC013/014/015 dan terkait tetap OPEN:minima kategori,canonical pool source/window/unit/conversion/freshness/confirmer,consent/disclosure/inference/history serta reviewer scope/banding belum disahkan. Harga/SLA/TTL/retention/legal basis/global reservation tidak ditetapkan. Lanjut33 Opportunity sesuai checkpoint parsial;review-design bukan tes/validasi pelanggan.
