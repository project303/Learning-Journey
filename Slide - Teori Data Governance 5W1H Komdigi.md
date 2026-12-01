# Slide 1 — Pengantar Data Governance

**Judul:** Data Governance: Siapa Memutuskan Apa tentang Data?

**Subjudul:** Memahami tata kelola data melalui kerangka 5W1H

**Audiens:** Tim Data Komdigi  
**Contoh kontekstual:** Data persuratan ECMS/SIMAYA

> Fokus sesi: teori dan keputusan organisasi. Contoh ECMS dipakai sebagai ilustrasi singkat, bukan panduan langkah teknis.

---

# Slide 2 — Tujuan Pembelajaran

Setelah sesi, peserta dapat menjawab:

- **What:** Apa yang dimaksud Data Governance dan apa yang diaturnya?
- **Why:** Mengapa tata kelola diperlukan?
- **Who:** Siapa yang berwenang memutuskan dan melaksanakannya?
- **Where:** Di mana tata kelola berlaku sepanjang perjalanan data?
- **When:** Kapan kontrol dan keputusan tata kelola diperlukan?
- **How:** Bagaimana fungsi tata kelola dibangun, dijalankan, dan diukur?

---

# Slide 3 — Peta 5W1H

| Pertanyaan | Jawaban ringkas |
| :--- | :--- |
| **What** | Kerangka pengambilan keputusan dan akuntabilitas atas data. |
| **Why** | Agar data bermakna, dapat dipercaya, terlindungi, dan layak digunakan. |
| **Who** | Pimpinan, pemilik data, steward, pengelola teknis, dan pengguna. |
| **Where** | Pada seluruh domain, sistem, proses, dan aliran data yang termasuk cakupan. |
| **When** | Sejak data direncanakan hingga digunakan, dipelihara, dan diakhiri siklusnya. |
| **How** | Melalui mandat, peran, kebijakan, standar, prosedur, kontrol, serta pengukuran. |

---

# Slide 4 — WHAT: Apa Itu Data Governance?

**Definisi kerja:** Data Governance adalah fungsi organisasi yang mengarahkan, mengawasi, dan menetapkan akuntabilitas serta hak keputusan dalam pengelolaan data.

- Menentukan **keputusan** yang perlu dibuat tentang data.
- Menetapkan **pihak yang berwenang** dan pihak yang menjalankan keputusan.
- Menentukan **aturan** dan **bukti pelaksanaan** yang dapat ditinjau.

**Contoh:** Definisi resmi “jumlah surat masuk” merupakan keputusan tata kelola; perhitungan SQL untuk menghasilkan angkanya merupakan pelaksanaan teknis.

---

# Slide 5 — WHAT: Data Governance dan Data Management

| Data Governance | Data Management |
| :--- | :--- |
| Menetapkan arah, kebijakan, akuntabilitas, prioritas, serta hak keputusan. | Melaksanakan pekerjaan untuk merancang, menyimpan, mengintegrasikan, melindungi, dan menggunakan data. |
| Contoh: menyetujui definisi indikator persuratan. | Contoh: membangun pipeline dan menghasilkan laporan indikator. |

**Keduanya saling terkait:** keputusan perlu diterapkan; pelaksanaan perlu dipantau dan dievaluasi.

**Landasan teori:** DAMA-DMBOK membahas Data Governance bersama area pengelolaan data lain seperti kualitas, keamanan, arsitektur, dan metadata.

---

# Slide 6 — WHAT: Posisi Data Governance dalam DAMA-DMBOK

DAMA-DMBOK mengorganisasi pengelolaan data ke dalam **11 area pengetahuan**. Data Governance menyediakan arah dan akuntabilitas yang berhubungan dengan area lain.

**Area yang dekat dengan kebutuhan Tim Data Komdigi:**

- **Metadata Management:** Arti, konteks, dan penemuan aset.
- **Data Quality Management:** Kriteria dan pengukuran kelayakan data.
- **Data Security:** Perlindungan dan akses.
- **Data Architecture serta Integration:** Rancangan dan aliran antarsistem.

> Sebelas area pengetahuan DAMA bukan “sebelas pilar Data Governance”; masing-masing merupakan disiplin pengelolaan data.

---

# Slide 7 — WHAT: Apa yang Sebenarnya Diatur?

**Objek keputusan tata kelola:**

1. Definisi bisnis dan indikator.
2. Kepemilikan serta pertanggungjawaban aset.
3. Standar metadata dan kualitas.
4. Klasifikasi serta penggunaan data.
5. Prioritas perbaikan dan penyelesaian sengketa definisi.
6. Bukti kepatuhan terhadap kebijakan yang berlaku.

**Contoh ECMS:** Makna “surat selesai diproses” harus jelas sebelum dipakai dalam indikator layanan.

---

# Slide 8 — WHY: Mengapa Tata Kelola Diperlukan?

Tanpa definisi dan penanggung jawab yang disepakati, satu pertanyaan dapat menghasilkan beberapa angka yang sama-sama terlihat benar.

**Contoh ilustratif:** Dua laporan jumlah surat masuk berbeda karena satu menghitung seluruh catatan dan satu lagi menghitung surat valid yang unik.

**Tata kelola membantu tim menjawab:**

- Angka mana yang dipakai untuk tujuan tertentu?
- Aturan perhitungannya apa?
- Siapa yang mengesahkan perubahan definisi?

---

# Slide 9 — WHY: Nilai yang Diharapkan

| Kebutuhan | Dampak dari keputusan tata kelola yang jelas |
| :--- | :--- |
| Pengambilan keputusan | Indikator memiliki definisi, sumber, dan pemilik yang diketahui. |
| Layanan dan koordinasi | Tim dapat menemukan serta menggunakan data dengan konteks yang sama. |
| Pengendalian risiko | Data sensitif dikenali dan penggunaannya ditinjau. |
| Efisiensi kerja | Sengketa angka dan pencarian pemilik aset lebih cepat diselesaikan. |
| Audit dan evaluasi | Perubahan dan hasil kontrol mempunyai bukti yang bisa ditelusuri. |

**Catatan:** Ini merupakan tujuan yang perlu diukur, bukan manfaat yang otomatis muncul hanya karena memasang perangkat lunak.

---

# Slide 10 — WHY: Risiko Jika Tidak Ada Tata Kelola

- **Risiko makna:** Istilah yang sama digunakan untuk perhitungan berbeda.
- **Risiko kualitas:** Nilai kosong, duplikasi, atau tanggal tidak valid masuk ke laporan.
- **Risiko akses:** Informasi sensitif digunakan di luar kebutuhan atau kewenangan.
- **Risiko keterlacakan:** Tim sulit menemukan asal angka dan dampak perubahan.
- **Risiko keberlanjutan:** Pengetahuan tentang data hanya tersimpan pada individu.

**Pertanyaan diskusi:** Risiko mana yang paling mengganggu pekerjaan Tim Data Komdigi saat ini?

---

# Slide 11 — WHO: Siapa Pengambil Keputusan?

**Model peran yang dapat disesuaikan dengan mandat instansi:**

- **Pimpinan / forum pengarah:** Menetapkan prioritas strategis dan menyelesaikan isu lintas unit sesuai kewenangan.
- **Data Governance Office atau fungsi koordinasi:** Menyusun kerangka kerja, mengoordinasikan pelaksanaan, dan memantau hasil.
- **Data Owner:** Akuntabel atas keputusan mengenai data pada domain yang menjadi tanggung jawabnya.

**Prinsip:** Nama jabatan dapat berbeda; kewenangan dan jalur eskalasinya harus jelas.

---

# Slide 12 — WHO: Siapa Pelaksana dan Penggunanya?

- **Data Steward:** Memelihara definisi, metadata, serta aturan kualitas; mengoordinasikan penanganan masalah.
- **Data Custodian / pengelola teknis:** Menjaga sistem, pipeline, dan penerapan kontrol teknis sesuai mandat.
- **Data Producer:** Menghasilkan atau memasok data sesuai standar yang ditetapkan.
- **Data Consumer:** Menggunakan data sesuai tujuan, definisi, dan hak akses.

**Contoh ECMS:** Steward meninjau definisi status surat; pengelola teknis menjaga pengolahan data; analis menggunakan data Gold untuk laporan.

---

# Slide 13 — WHO: Memisahkan Keputusan dan Pelaksanaan

| Keputusan atau pekerjaan | Pihak yang perlu dilibatkan |
| :--- | :--- |
| Menyetujui definisi indikator | Data Owner; steward menyiapkan usulan. |
| Menetapkan aturan kualitas | Data Owner dan steward; pengelola teknis menilai penerapan. |
| Memperbaiki transformasi | Pengelola teknis, dengan masukan dari steward dan pemilik data. |
| Menentukan kebijakan akses | Pemilik data dan fungsi keamanan sesuai mandat. |
| Menggunakan indikator | Consumer mengikuti definisi dan batasan yang disetujui. |

**Pesan utama:** Akun platform atau hak admin teknis tidak otomatis memberi kewenangan untuk memutuskan arti bisnis data.

---

# Slide 14 — WHERE: Di Mana Data Governance Berlaku?

**Cakupan tidak berhenti di satu aplikasi:**

`Sumber data → Integrasi → Penyimpanan → Transformasi → Analitik → Penggunaan`

Pada tiap titik, tim perlu tahu data apa yang bergerak, apa artinya, siapa pemiliknya, dan aturan apa yang berlaku.

**Contoh ECMS:** Data dari sistem persuratan diproses melalui Bronze, Silver, dan Gold sebelum digunakan dalam laporan atau dashboard.

---

# Slide 15 — WHERE: Domain, Aset, dan Elemen Data Kritis

- **Domain data:** Pengelompokan menurut tanggung jawab atau proses bisnis, misalnya persuratan.
- **Aset data:** Tabel, dataset, laporan, atau sumber lain yang dikelola.
- **Elemen data kritis:** Elemen yang berdampak besar terhadap layanan, indikator, risiko, atau keputusan.

**Kandidat untuk dinilai pada ECMS:** ID surat, tanggal terima, status disposisi, dan waktu respons. Penetapan final perlu disetujui pemilik data.

**Prinsip prioritas:** Mulai dari aset dan elemen yang paling penting, lalu perluas cakupan secara bertahap.

---

# Slide 16 — WHEN: Kapan Tata Kelola Dimulai?

**Sejak perencanaan kebutuhan data.** Pertanyaan tentang tujuan penggunaan, pemilik, definisi, kualitas, dan klasifikasi perlu diajukan sebelum data dikumpulkan atau laporan dirancang.

| Tahap | Keputusan utama |
| :--- | :--- |
| Rencana | Tujuan, domain, pemilik, dan batas penggunaan. |
| Desain | Definisi, standar metadata, aturan kualitas, serta klasifikasi. |
| Implementasi | Penerapan kontrol dan pencatatan aliran data. |
| Operasi | Pemantauan kualitas, penggunaan, masalah, dan perubahan. |

---

# Slide 17 — WHEN: Pemicu Peninjauan Ulang

Tata kelola perlu ditinjau kembali ketika:

- Definisi indikator atau kebutuhan layanan berubah.
- Sumber, schema, pipeline, atau laporan berubah.
- Tes kualitas menunjukkan masalah berulang.
- Klasifikasi atau tujuan penggunaan data berubah.
- Terjadi permintaan akses baru atau insiden.

**Contoh:** Perubahan arti status disposisi menuntut peninjauan definisi, transformasi, pengujian kualitas, dan laporan terkait.

---

# Slide 18 — HOW: Model Operasi Tata Kelola

**Alur sederhana:**

1. Pimpinan memberi mandat dan prioritas.
2. Fungsi tata kelola menyusun standar dan koordinasi.
3. Data Owner membuat atau menyetujui keputusan domain.
4. Steward dan tim teknis melaksanakan sesuai peran.
5. Consumer menggunakan data dan melaporkan masalah.
6. Hasil kontrol ditinjau untuk perbaikan.

**Kunci:** Tetapkan forum keputusan, jalur eskalasi, serta frekuensi peninjauan.

---

# Slide 19 — HOW: Kebijakan, Standar, dan Prosedur

| Instrumen | Pertanyaan yang dijawab | Contoh ilustratif ECMS |
| :--- | :--- | :--- |
| **Kebijakan** | Apa prinsip dan kewajiban organisasi? | Data sensitif dikelola sesuai klasifikasi dan kewenangan. |
| **Standar** | Persyaratan minimum apa yang harus dipenuhi? | Aset prioritas memiliki owner dan definisi yang disetujui. |
| **Prosedur** | Bagaimana serta oleh siapa pekerjaan dilakukan? | Steward mencatat masalah kualitas dan mengeskalasikannya. |

> Contoh ini bukan kebijakan resmi Komdigi; isi final mengikuti mandat dan dokumen internal yang berlaku.

---

# Slide 20 — HOW: Definisi Bisnis dan Metadata

**Langkah konsep:**

1. Pilih istilah yang sering dipakai dalam keputusan atau laporan.
2. Sepakati definisi, cakupan, pengecualian, dan pemiliknya.
3. Hubungkan istilah ke tabel, kolom, dan indikator yang menggunakannya.
4. Tetapkan proses review ketika definisi berubah.

**Contoh:** “Surat masuk” perlu menjelaskan status surat, titik waktu perhitungan, dan perlakuan terhadap surat duplikat atau dibatalkan.

---

# Slide 21 — HOW: Mengelola Kualitas Data

**Siklus kerja:** Tetapkan persyaratan → profilkan data → uji aturan → analisis kegagalan → perbaiki pada sistem/proses terkait → ukur ulang.

**Dimensi yang relevan untuk persuratan:**

- Kelengkapan tanggal dan ID surat.
- Validitas nilai tanggal dan waktu respons.
- Keunikan identitas surat sesuai aturan bisnis.
- Konsistensi kode status lintas lapisan.
- Kemutakhiran data untuk jadwal pelaporan.

**Keputusan governance:** Siapa menetapkan ambang penerimaan dan siapa menerima risiko bila belum terpenuhi?

---

# Slide 22 — HOW: Lineage dan Analisis Dampak

**Lineage** menunjukkan hubungan data dari sumber hingga hasil pemanfaatannya. Hubungan ini membantu menjawab:

- Dari sumber mana angka pada laporan berasal?
- Apa akibatnya jika sebuah kolom atau aturan transformasi berubah?
- Di tahap mana masalah kualitas pertama kali muncul?

**Contoh ilustratif:** Perubahan status pada sumber ECMS dapat memengaruhi tabel Silver, agregasi Gold, dan dashboard layanan. Ketersediaan hubungan yang dapat ditelusuri bergantung pada metadata serta integrasi yang dikonfigurasi.

---

# Slide 23 — HOW: Klasifikasi dan Akses

1. Identifikasi aset atau kolom yang perlu perlindungan.
2. Tetapkan klasifikasi dan dasar kebutuhan akses.
3. Putuskan siapa boleh melihat, mengubah, atau membagikan data.
4. Terapkan kontrol pada sistem yang relevan.
5. Uji hasilnya menggunakan peran pengguna yang berbeda.

**Pembedaan penting:** Tag klasifikasi dalam katalog memberikan konteks; pembatasan nyata terhadap isi data juga harus diterapkan pada layanan dan sistem sumber yang digunakan.

---

# Slide 24 — HOW: Memulai Pilot dan Mengukurnya

**Usulan pilot:** Pilih satu domain persuratan dan beberapa aset laporan prioritas.

**Bukti kemajuan yang dapat diukur:**

- Proporsi aset prioritas dengan owner dan deskripsi.
- Proporsi istilah penting dengan definisi yang disetujui.
- Cakupan pengujian kualitas dan jumlah masalah yang ditindaklanjuti.
- Cakupan lineage untuk laporan prioritas.
- Hasil tinjauan hak akses pada aset sensitif.

**OpenMetadata** dapat membantu mencatat dan memantau sebagian bukti tersebut; keputusan, perbaikan isi data, dan pengendalian pada sistem lain tetap memerlukan proses organisasi.

---

# Slide 25 — Ringkasan 5W1H dan Diskusi

| Pertanyaan | Jawaban untuk dibawa pulang |
| :--- | :--- |
| **What** | Pengaturan keputusan, tanggung jawab, dan pengawasan atas data. |
| **Why** | Menjaga makna, kualitas, keamanan, serta keterpercayaan data. |
| **Who** | Pemilik data memutuskan; steward dan tim teknis menjalankan; pimpinan mengarahkan. |
| **Where** | Di seluruh domain serta alur data, dari sumber sampai pemanfaatan. |
| **When** | Sejak perencanaan dan setiap kali data, kebutuhan, atau risiko berubah. |
| **How** | Mandat, peran, aturan, proses, kontrol, bukti, serta perbaikan berkelanjutan. |

**Diskusi penutup:** Untuk indikator persuratan yang paling penting bagi Tim Data Komdigi, apakah definisi, pemilik, dan bukti kualitasnya sudah tersedia?

---

## Catatan Rujukan untuk Penyusun Materi

Kerangka teori diparafrasekan dari DAMA International, *The DAMA Guide to the Data Management Body of Knowledge (DAMA-DMBOK2R)*, edisi kedua revisi, 2024. Struktur 5W1H dan contoh ECMS adalah rancangan pedagogis untuk pelatihan, bukan diagram resmi DAMA.

- DAMA International, [DAMA-DMBOK2R dan informasi atribusi](https://dama.org/dmbok2r-infographics/).
- DAMA International, [What is Data Management?](https://dama.org/about-dama/what-is-data-management/).
- DAMA International, [DAMA DMBOK Revision](https://dama.org/dama-dmbok-revision/).
- DAMA International, [Gambaran DAMA-DMBOK](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/).

**Sumber konteks studi kasus:** *Bahan Diskusi Implementasi Data Governance Pemerintahan Bab 1–6*, *Materi Penjelasan Open Metadata Part 1*, dan *Panduan Pelatihan Implementasi Data Governance ECMS pada OpenMetadata v2.0.1* yang diberikan untuk pelatihan ini.
