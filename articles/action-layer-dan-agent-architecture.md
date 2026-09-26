# Action Layer dan Agent Architecture: Pola Utama Produk AI Modern

> Produk AI modern tidak lagi berhenti pada kemampuan menghasilkan teks. Nilai terbesar muncul ketika AI dapat memahami tujuan, memilih tindakan, menjalankan pekerjaan melalui software, lalu memeriksa hasilnya. Dua komponen yang membuat perubahan itu mungkin adalah **agent architecture** dan **action layer**.

## Dari chatbot ke operator software

Pada generasi awal, alur produk AI relatif sederhana:

```
Pengguna → Model AI → Jawaban
```

Pengguna mengajukan pertanyaan, model menghasilkan teks, dan proses selesai. Pola ini sangat berguna untuk mencari ide, merangkum dokumen, atau menjelaskan konsep. Namun model tidak benar-benar mengubah keadaan di dunia luar. Ia hanya memberi rekomendasi kepada manusia.

Produk agentic mengubah alurnya menjadi:

```
Pengguna
   ↓
Agent memahami tujuan
   ↓
Agent menyusun langkah
   ↓
Agent memilih action/tool
   ↓
Sistem menjalankan tindakan
   ↓
Agent memeriksa hasil
   ↓
Agent melanjutkan atau meminta persetujuan
```

Perbedaannya terlihat dari bentuk permintaan.

> “Buatkan daftar tugas untuk peluncuran produk.”

Chatbot mungkin hanya menghasilkan daftar.

> “Siapkan peluncuran produk saya minggu depan.”

Agent dapat membaca kalender, membuat project, menyusun task, menetapkan tenggat, membuat dokumen briefing, dan menyiapkan email tim. Dengan kata lain, AI berubah dari **penasihat** menjadi **operator software**.

## Apa yang dimaksud dengan agent architecture?

*Agent architecture* adalah rancangan sistem yang memungkinkan model AI bekerja sebagai pengambil keputusan di dalam sebuah alur kerja. Model tetap penting, tetapi model bukan keseluruhan produk. Ia menjadi satu bagian dari sistem yang memiliki memori, perencanaan, tools, kontrol, dan observabilitas.

Arsitektur sederhananya dapat digambarkan seperti ini:

```
┌──────────────┐
│    User      │  Tujuan dalam bahasa natural
└──────┬───────┘
       ↓
┌──────────────┐
│ Agent Runtime│  State, planning, reasoning, loop
└──────┬───────┘
       ↓
┌──────────────┐
│  AI Model    │  Memahami konteks dan memilih langkah
└──────┬───────┘
       ↓
┌──────────────┐
│ Action Layer  │  Kontrak aksi yang terkontrol
└──────┬───────┘
       ↓
┌──────────────┐
│ APIs / Tools  │  CRM, email, kalender, database, ERP
└──────────────┘
```

Di samping alur utama, sistem produksi memerlukan lapisan yang melintang di semua komponen:

```
Authentication · Authorization · Approval · Audit log
Rate limit · Validation · Retry · Monitoring · Sandbox
```

Agent architecture menjawab pertanyaan: **bagaimana agent berpikir dan mengatur pekerjaan?**

Action layer menjawab pertanyaan: **tindakan apa yang boleh dilakukan agent, dengan cara apa, dan dalam batas apa?**

## Action layer adalah jembatan dari niat ke dampak

Action layer adalah lapisan antara keputusan agent dan sistem bisnis yang benar-benar berubah. Ia membungkus kemampuan eksternal menjadi fungsi yang jelas, tervalidasi, dan dapat diaudit.

Contoh action:

```
create_task(title, owner, due_date)
send_email(to, subject, body)
check_inventory(product_id)
create_invoice(customer_id, items)
schedule_meeting(participants, time_range)
update_customer(customer_id, fields)
```

Tanpa action layer, model harus berhadapan langsung dengan API internal, format database, izin pengguna, dan berbagai kemungkinan error. Itu membuat sistem rapuh dan sulit diamankan.

Dengan action layer, model hanya melihat kontrak yang dibutuhkan:

```json
{
  "name": "create_task",
  "description": "Membuat tugas baru pada project yang dipilih",
  "parameters": {
    "title": "string",
    "project_id": "string",
    "due_date": "ISO-8601 date",
    "assignee_id": "string"
  },
  "requires_approval": false
}
```

Implementasi di belakang kontrak itu dapat melakukan banyak hal: memeriksa izin, mengubah format tanggal, memanggil API, menyimpan audit log, dan mengembalikan hasil dalam format yang konsisten.

## Mengapa pola ini menjadi penting?

### 1. Model saja bukan produk

Model bahasa semakin mudah diakses. Karena itu, keunggulan produk tidak hanya ditentukan oleh model yang dipakai. Pembeda yang lebih kuat sering kali berada pada workflow, data kontekstual, integrasi, dan kemampuan mengeksekusi aksi dengan aman.

Dua produk dapat menggunakan model yang serupa, tetapi hasilnya sangat berbeda jika salah satunya memiliki:

- akses ke data bisnis yang relevan,
- action yang dirancang khusus untuk domain,
- alur persetujuan yang baik,
- feedback loop untuk memeriksa hasil,
- pengalaman pengguna yang mengurangi pekerjaan manual.

### 2. Bahasa natural menjadi antarmuka software

Dalam software tradisional, pengguna membuka aplikasi, mencari menu, memilih form, mengisi kolom, lalu menekan tombol. Agent mengubah sebagian alur itu menjadi:

```
Manusia menyatakan tujuan
          ↓
Agent memilih aplikasi dan langkah
          ↓
Action layer menjalankan operasi
```

Ini tidak berarti antarmuka grafis akan hilang. Untuk pekerjaan berisiko tinggi, pengguna tetap membutuhkan tabel, preview, tombol konfirmasi, dan riwayat perubahan. Namun bahasa natural dapat menjadi lapisan orkestrasi di atas banyak aplikasi.

### 3. Nilai muncul dari penyelesaian pekerjaan

Jawaban yang bagus memiliki nilai. Pekerjaan yang selesai biasanya memiliki nilai yang lebih langsung.

Misalnya, sistem penjualan tidak hanya menjawab “pelanggan mana yang belum membayar?”, tetapi juga dapat:

1. mengambil daftar piutang,
2. mengelompokkan pelanggan berdasarkan umur tagihan,
3. membuat draf pesan yang sesuai,
4. meminta persetujuan untuk pelanggan penting,
5. mengirim pesan,
6. mencatat hasil pengiriman di CRM.

Di sinilah action layer mengubah kecerdasan model menjadi dampak operasional.

## Siklus kerja sebuah agent

Agent yang dapat diandalkan biasanya berjalan dalam siklus berikut:

### 1. Memahami tujuan

Agent mengubah permintaan bebas menjadi tujuan terstruktur. Ia perlu membedakan antara informasi, rekomendasi, dan tindakan.

```
“Cari pelanggan yang belum bayar dan kirim pengingat.”

Tujuan:
- mengambil data piutang,
- menentukan pelanggan yang memenuhi kriteria,
- menyiapkan pesan,
- mengirim pesan,
- mencatat hasil.
```

### 2. Mengambil konteks

Agent mengambil data yang diperlukan dari memori percakapan, basis pengetahuan, CRM, kalender, atau sistem lain. Konteks harus dibatasi pada data yang relevan dan diizinkan.

### 3. Menyusun rencana

Untuk tugas sederhana, agent dapat langsung memilih action. Untuk tugas panjang, ia perlu membentuk rencana sementara dan menentukan dependensi antarlangkah.

```
ambil_piutang()
   ↓
filter_pelanggan()
   ↓
buat_draf_pesan()
   ↓
request_approval()
   ↓
kirim_email()
   ↓
catat_hasil()
```

### 4. Memilih dan memanggil action

Model memilih action berdasarkan deskripsi dan skema parameter. Runtime agent kemudian memvalidasi panggilan itu sebelum meneruskannya ke action layer.

### 5. Mengamati hasil

Action tidak selalu berhasil. API dapat timeout, data dapat berubah, atau pengguna dapat kehilangan izin. Agent perlu menerima hasil terstruktur, bukan hanya pesan error bebas.

```json
{
  "ok": false,
  "error_code": "APPROVAL_REQUIRED",
  "message": "Pengiriman ke 12 pelanggan membutuhkan persetujuan",
  "retryable": false,
  "next_action": "request_user_approval"
}
```

### 6. Melanjutkan, memperbaiki, atau berhenti

Agent dapat melakukan retry untuk error sementara, memperbaiki parameter, meminta informasi yang kurang, atau berhenti ketika tindakan berisiko membutuhkan keputusan manusia.

## Action layer yang baik memiliki kontrak yang kuat

Action bukan sekadar wrapper tipis untuk endpoint API. Ia adalah unit kemampuan yang harus dapat dipahami model dan aman ketika dipanggil.

Setiap action sebaiknya memiliki:

- nama yang spesifik dan mudah dibedakan,
- deskripsi kapan action digunakan dan kapan tidak,
- skema input yang ketat,
- validasi bisnis,
- hasil sukses dan error yang terstruktur,
- informasi apakah action dapat diulang,
- level risiko,
- kebutuhan persetujuan,
- identitas pengguna dan tenant,
- audit trail.

Contoh metadata action:

```json
{
  "name": "refund_payment",
  "risk_level": "high",
  "requires_approval": true,
  "idempotent": true,
  "allowed_roles": ["finance_admin"],
  "max_amount_without_secondary_approval": 1000000
}
```

Desain ini membuat keamanan menjadi bagian dari kontrak, bukan pemeriksaan yang ditambahkan belakangan.

## Approval adalah bagian dari arsitektur, bukan gangguan

Semakin besar dampak sebuah action, semakin penting *human-in-the-loop*. Agent boleh membaca data secara otomatis, tetapi pengiriman email massal, perubahan harga, penghapusan data, dan transaksi keuangan mungkin memerlukan persetujuan.

Pola yang umum:

```
Agent menyiapkan tindakan
        ↓
Sistem menilai risiko
        ↓
Preview ditampilkan kepada pengguna
        ↓
Pengguna menyetujui / menolak / mengubah
        ↓
Action dijalankan
```

Approval yang baik tidak hanya berbunyi “Apakah Anda yakin?”. Pengguna perlu melihat apa yang akan terjadi, kepada siapa, dengan data apa, dan konsekuensi apa yang mungkin muncul.

## Contoh produk: copilot untuk distributor

Bayangkan sebuah produk AI untuk perusahaan distribusi. Pengguna berkata:

> “Cek stok laptop yang hampir habis, buatkan rekomendasi pembelian, dan kirimkan draf email ke pemasok.”

Arsitekturnya dapat terdiri dari:

```
User request
   ↓
Agent memahami tujuan
   ↓
check_inventory()
   ↓
get_sales_forecast()
   ↓
calculate_reorder_quantity()
   ↓
draft_supplier_email()
   ↓
approval pengguna
   ↓
send_email()
```

Action layer tidak harus mengekspos seluruh database kepada model. Ia cukup menyediakan kemampuan yang relevan:

```
check_inventory(product_filter)
get_demand_forecast(product_id, period)
calculate_reorder_quantity(product_id)
draft_supplier_email(supplier_id, order_items)
send_email(draft_id)
```

Hasilnya adalah produk vertikal yang memahami proses distribusi, bukan chatbot umum yang sekadar menjawab pertanyaan tentang stok.

## Cara membangun MVP

Kesalahan umum adalah mencoba membuat agent yang dapat melakukan semua hal sejak awal. MVP yang lebih sehat dimulai dari satu pekerjaan yang sering dilakukan, memiliki input jelas, dan dapat diukur hasilnya.

### Langkah pertama: pilih satu workflow

Contoh yang baik:

- mengubah email masuk menjadi task,
- membuat ringkasan rapat dan menyusun tindak lanjut,
- memeriksa status pesanan,
- membuat draf invoice,
- melakukan triase tiket support.

### Langkah kedua: definisikan action minimal

Jangan mulai dari puluhan tools. Pilih tiga sampai lima action yang membentuk satu alur utuh.

```
get_customer()
get_open_invoice()
draft_reminder()
request_approval()
send_reminder()
```

### Langkah ketiga: buat runtime dengan loop sederhana

Pseudocode minimalnya:

```python
def run_agent(user_request, user_context):
    messages = [system_prompt, user_request]

    for step in range(MAX_STEPS):
        response = model.respond(messages, tools=available_actions)

        if response.is_final:
            return response.text

        action_call = validate_action_call(response.action_call, user_context)

        if action_call.requires_approval:
            return pause_for_approval(action_call)

        result = action_layer.execute(action_call)
        messages.append(response.as_message())
        messages.append(result.as_tool_message())

    return "Pekerjaan dihentikan karena mencapai batas langkah."
```

Runtime produksi perlu menambahkan timeout, retry terbatas, idempotency key, pembatas biaya, logging, dan penanganan kegagalan yang lebih lengkap.

### Langkah keempat: ukur hasilnya

Jangan hanya mengukur apakah model menghasilkan jawaban yang terdengar baik. Ukur juga:

- persentase workflow yang selesai,
- keberhasilan action,
- jumlah intervensi manusia,
- waktu yang dihemat,
- tingkat kesalahan,
- biaya per workflow,
- jumlah tindakan yang dibatalkan,
- kepuasan pengguna.

## Tantangan yang sering diremehkan

### Halusinasi menjadi tindakan nyata

Kesalahan teks dapat dikoreksi dengan membaca ulang. Kesalahan action dapat mengirim email yang salah, mengubah data, atau menimbulkan biaya. Karena itu, action harus divalidasi di luar model.

### Hak akses terlalu luas

Agent harus bertindak atas nama identitas yang jelas dan hanya memperoleh izin minimum. Jangan memberikan akses admin penuh hanya karena integrasi lebih mudah dibuat.

### Rencana yang terlalu panjang

Semakin panjang loop, semakin besar peluang error dan biaya. Batasi jumlah langkah, simpan state secara eksplisit, dan pecah workflow besar menjadi proses yang dapat dipantau.

### Tidak ada idempotency

Jika agent mengulang panggilan setelah timeout, sistem dapat membuat invoice atau mengirim email dua kali. Action yang mengubah state perlu idempotency key dan mekanisme deduplikasi.

### Tidak ada observabilitas

Ketika workflow gagal, tim perlu mengetahui prompt, action yang dipilih, parameter yang dikirim, hasil API, izin yang digunakan, dan titik kegagalan. Tanpa trace, debugging agent menjadi tebakan.

## Prinsip desain yang dapat dijadikan pegangan

1. **Model membuat keputusan, sistem memegang kendali.** Jangan menjadikan output model sebagai otorisasi.
2. **Action harus kecil dan jelas.** Satu action sebaiknya memiliki tujuan yang mudah dijelaskan dan diuji.
3. **Pisahkan read dan write.** Membaca data umumnya memiliki risiko berbeda dari mengubah data.
4. **Gunakan persetujuan berbasis risiko.** Tidak semua langkah perlu konfirmasi, tetapi tindakan penting harus transparan.
5. **Kembalikan hasil terstruktur.** Agent lebih mudah memperbaiki proses jika error memiliki kode dan status yang konsisten.
6. **Mulai dari workflow, bukan dari model.** Cari pekerjaan yang ingin diselesaikan sebelum memilih framework agent.
7. **Uji dengan skenario nyata.** Evaluasi harus mencakup data yang tidak lengkap, izin yang ditolak, timeout, duplikasi, dan instruksi yang ambigu.

## Penutup

Agent architecture dan action layer menjadi pola penting karena keduanya menyatukan dua dunia: kemampuan memahami bahasa manusia dan kemampuan software untuk mengubah sistem nyata. Model menyediakan penalaran dan fleksibilitas. Agent runtime mengatur konteks serta langkah kerja. Action layer menyediakan kemampuan yang terukur, tervalidasi, dan aman.

Produk AI yang kuat bukan sekadar produk yang dapat berbicara dengan baik. Ia membantu pengguna menyelesaikan pekerjaan melalui data, tools, dan workflow yang benar. Karena itu, pertanyaan utama ketika membangun produk AI bukan hanya:

> “Model apa yang akan kita gunakan?”

Melainkan:

> “Pekerjaan apa yang ingin kita selesaikan, tindakan apa yang diperlukan, dan batas aman apa yang harus mengelilinginya?”

Jawaban atas pertanyaan itulah yang membentuk produk AI modern.
