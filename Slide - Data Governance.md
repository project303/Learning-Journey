# Slide 1: Cover
**Judul:** Pengantar Data Governance: Mengubah "Data Chaos" Menjadi Aset Terpercaya

**Subjudul:** Crash Course Data Governance & Implementasi OpenMetadata

**Target Peserta:** Pemula (Data Analyst, Data Engineer, IT, & Business User)

**Durasi Sesi:** 60–90 Menit

---

# Slide 2: Agenda Sesi Ini
* **Realita di Lapangan:** Kenapa sering terjadi "Data Chaos"?
* **Konsep Dasar:** Apa itu Data Governance? (Analogi & Definisi)
* **Dampak Bisnis:** Mengapa perusahaan mau berinvestasi di sini?
* **5 Pilar Utama:** Peta mental komponen Data Governance
* **Peran & Tanggung Jawab:** Siapa melakukan apa?
* **Mini-Exercise:** Uji tebak data tanpa dokumentasi
* **Jembatan Praktik:** Mengapa kita butuh OpenMetadata?

---

# Slide 3: Skenario 1 — Konflik Angka saat Rapat
**Visual:** Ilustrasi dua tim mempresentasikan grafik berbeda di ruang rapat.
* **Tim Sales:** *"Omzet bulan ini **Rp 1,2 Miliar**!"*
* **Tim Finance:** *"Catatan kami hanya **Rp 1,05 Miliar**."*
* **Akar Masalah:** Tidak ada definisi tunggal yang disepakati bersama untuk istilah **"Transaksi Berhasil"** (apakah termasuk pesanan yang belum dibayar atau retur?).
* **Dampak:** Rapat habis untuk berdebat soal validitas angka, bukan mengambil keputusan.

---

# Slide 4: Skenario 2 — Tabel "Hantu" & Insiden Keamanan
**Visual:** Tangkapan layar daftar file berantakan (`sales_final.csv`, `sales_final_v2_revisi.csv`).
* **Data Misterius:**
  * Puluhan tabel dengan nama mirip di database.
  * Tidak ada yang tahu siapa pembuatnya, sumbernya dari mana, atau apakah masih dipakai.
* **Risiko Keamanan & Privasi:**
  * Kolom sensitif (NIK, nomor HP, gaji) terbuka bebas untuk semua karyawan karena tidak ada pelabelan dan pembatasan akses.

---

# Slide 5: Apa Itu Data Governance? (Analogi Lalu Lintas)
**Visual:** Persimpangan jalan raya yang tertib lengkap dengan rambu, marka jalan, dan lampu lalu lintas.
* **Data** = Kendaraan yang melaju menuju tujuan (Dashboard, Laporan, Model AI).
* **Infrastruktur (DB / Data Lakehouse)** = Jalan tol dan aspalnya.
* **Data Governance** = **Rambu lalu lintas, aturan berkendara, SIM, dan polisi lalu lintas.**
* **Inti Utama:** Bukan birokrasi untuk melarang orang memakai data, melainkan memastikan data **aman, akurat, mudah ditemukan, dan cepat sampai tujuan** tanpa tabrakan.

---

# Slide 6: Definisi Sederhana Data Governance
> **Data Governance** adalah kerangka kerja yang mencakup **kebijakan, proses, peran, dan teknologi** untuk memastikan data perusahaan dikelola secara konsisten, aman, dan dapat dipercaya sepanjang siklus hidupnya.

* **3 Elemen Penggerak:**
  1. **People (Orang):** Pembagian peran yang jelas.
  2. **Process (Proses):** Standar aturan dan alur kerja.
  3. **Technology (Teknologi):** *Tools* untuk otomatisasi (seperti OpenMetadata).

---

# Slide 7: Mengapa Perusahaan Butuh Data Governance? (4 Dampak Bisnis)
| Aspek Dampak | Kondisi Tanpa Governance | Kondisi Dengan Governance |
| :--- | :--- | :--- |
| **Keputusan Bisnis** | Ragu-ragu, sering debat angka antar divisi | Cepat dan yakin karena satu sumber kebenaran (*Single Source of Truth*) |
| **Produktivitas Tim** | 60–70% waktu habis mencari & membersihkan data | Fokus pada analisis dan penciptaan nilai tambah |
| **Kepatuhan & Risiko** | Rentan kebocoran data & denda regulasi (UU PDP) | Data sensitif (PII) terlindungi dan teraudit |
| **Kesiapan AI** | *Garbage In, Garbage Out* (AI halusinasi/bias) | Data terkurasi dan siap melatih model AI |

---

# Slide 8: 5 Pilar Utama Data Governance
**Visual:** Diagram 5 pilar yang menopang atap "Trusted Data".
1. **Data Catalog & Discovery:** Indeks terpusat untuk mencari tahu data apa saja yang dimiliki perusahaan (seperti katalog perpustakaan).
2. **Metadata Management:** "Data tentang data"—konteks arti kolom, pemilik, dan jadwal pembaruan.
3. **Data Quality:** Memastikan data lengkap, akurat, konsisten, dan tidak duplikat.
4. **Data Lineage:** Peta perjalanan data dari sumber hulu hingga ke laporan hilir.
5. **Access Control & Security:** Mengatur siapa boleh melihat dan mengubah data apa.

---

# Slide 9: Memahami Metadata & Data Lineage dengan Analogi Restoran
**Visual:** Alur bahan baku dari pemasok $\rightarrow$ dapur $\rightarrow$ meja pelanggan.
* **Metadata = Label Kemasan Bahan Baku**
  * Menjelaskan isi kemasan, tanggal kedaluwarsa, pemasok, dan cara penyimpanan.
* **Data Lineage = Jejak Resep & Rantai Pasok**
  * Melacak dari kebun mana tomat berasal $\rightarrow$ dimasak menjadi saus di dapur mana $\rightarrow$ disajikan ke meja nomor berapa.
  * *Manfaat:* Jika ada kesalahan di *dashboard* (pelanggan komplain), kita bisa melacak tabel sumber mana yang rusak dalam hitungan detik.

---

# Slide 10: Siapa Saja yang Terlibat? (Bukan Hanya Tugas Tim IT!)
**Visual:** Piramida atau matriks kolaborasi 4 peran utama.
* **Data Owner (Pemilik Kebijakan):** Kepala unit bisnis yang bertanggung jawab atas domain data tertentu (misal: *VP of Sales* untuk data penjualan).
* **Data Steward (Penjaga Kualitas):** Eksekutor harian yang menyusun kamus istilah bisnis, deskripsi kolom, dan aturan kualitas data.
* **Data Custodian / Engineer (Pengelola Teknis):** Tim IT/Data yang membangun pipa data (*pipeline*), keamanan server, dan hak akses sistem.
* **Data Consumer (Pengguna Akhir):** *Data Analyst*, manajemen, dan *Data Scientist* yang memanfaatkan data.

---

# Slide 11: Mini-Exercise — Tebak Arti Data Ini! (10 Menit)
**Instruksi untuk Peserta:** Perhatikan cuplikan tabel di bawah ini tanpa dokumentasi apa pun.

| `cust_id` | `reg_dt` | `sts_flg` | `val_amt` |
| :--- | :--- | :--- | :--- |
| C-0091 | 20261012 | 2 | 450000 |
| C-0092 | 20261014 | 9 | 0 |

* **Pertanyaan Diskusi:**
  1. Apa arti kode angka `2` dan `9` pada kolom `sts_flg`?
  2. Apakah `val_amt` sudah termasuk pajak (PPN) atau diskon?
  3. Kepada siapa Anda harus bertanya jika angka `0` di baris kedua ternyata error?
* **Pelajaran:** Tanpa **Metadata** dan **Data Ownership**, tabel yang rapi secara teknis tetap tidak bisa langsung dipakai!

---

# Slide 12: Tantangan Manual & Jembatan Menuju OpenMetadata
* **Mengapa Cara Manual Gagal?**
  * Mendokumentasikan ribuan tabel di Excel/Confluence sangat melelahkan, terpisah dari database asli, dan cepat usang begitu ada perubahan skema.
* **Solusi Modern: OpenMetadata**
  * Platform *open-source* terpadu sebagai **pusat kendali Data Governance**.
  * **Otomatisasi Metadata & Lineage:** Menarik struktur tabel dan alur query secara otomatis dari berbagai database/data warehouse.
  * **Kolaborasi Terpusat:** Tempat *Data Owner*, *Steward*, dan *Engineer* berdiskusi, memberi label PII, dan memantau *Data Quality* di satu tempat.

---

# Slide 13: Apa yang Akan Kita Praktikkan Selanjutnya?
**Roadmap Sesi Hands-On OpenMetadata:**
1. **Eksplorasi UI & Arsitektur OpenMetadata:** Mengenal antarmuka katalog data.
2. **Metadata Ingestion:** Menghubungkan sumber data (Database / Data Warehouse) ke OpenMetadata secara otomatis.
3. **Dokumentasi & Glossary:** Menambahkan deskripsi tabel, *Glossary Terms*, dan tag data sensitif (`PII`).
4. **Menelusuri Data Lineage:** Melihat visualisasi hubungan antar tabel secara otomatis.
5. **Data Quality Test:** Membuat aturan validasi sederhana (misal: kolom tidak boleh kosong/NULL).
