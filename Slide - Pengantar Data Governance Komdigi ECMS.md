# Slide 1: Cover
**Judul:** Pengantar Data Governance untuk Tim Data Komdigi  
**Subjudul:** Dari pengelolaan data persuratan menuju data yang dapat dipercaya  
**Studi kasus:** Sistem Persuratan Elektronik (ECMS/SIMAYA)  
**Durasi:** 60–90 menit (sesi overview)

---

# Slide 2: Agenda Sesi
1. Dua masalah tata kelola pada data persuratan.
2. Pengertian dan tujuan Data Governance di lingkungan pemerintahan.
3. Lima kapabilitas penting dan pembagian peran.
4. Latihan membaca data tanpa definisi bisnis.
5. Penerapan konsep melalui OpenMetadata dan studi kasus ECMS.

---

# Slide 3: Skenario 1 — Mengapa Angka Persuratan Berbeda?
**Contoh ilustratif:** Dua laporan menyebut jumlah surat masuk pada periode yang sama, tetapi menghasilkan angka berbeda.

- Laporan A menghitung seluruh surat yang terekam di sumber, termasuk duplikasi dan surat yang dibatalkan.
- Laporan B menghitung surat valid dan unik pada data mart Gold.
- Pertanyaan penting: apa definisi *surat masuk*, kapan periode dihitung, status mana yang termasuk, dan siapa yang menyetujui definisinya?
- **Dampak:** Pembahasan kinerja layanan tersendat karena angka belum memiliki definisi dan sumber yang disepakati.

**Pesan utama:** Definisi indikator, aturan kualitas, dan penanggung jawab harus terdokumentasi.

---

# Slide 4: Skenario 2 — Aset Tidak Dikenal dan Data Sensitif
**Contoh ilustratif:** Tim menemukan beberapa tabel surat dengan nama mirip, tetapi belum tahu mana yang digunakan untuk laporan resmi.

- Tanpa katalog, sumber, pemilik, deskripsi, dan hubungan antartabel sulit ditelusuri.
- Data mentah dapat memuat anomali: duplikasi, nilai kosong, atau tanggal tidak valid.
- Identitas pengirim, penerima, atau informasi isi surat dapat memerlukan klasifikasi dan pembatasan akses sesuai kebijakan instansi.
- **Dampak:** Risiko salah memilih data, salah menafsirkan hasil, atau memperlihatkan informasi yang semestinya dibatasi.

**Pertanyaan diskusi:** Bagaimana membedakan tabel Bronze, Silver, dan Gold serta menentukan siapa yang boleh mengaksesnya?

---

# Slide 5: Apa Itu Data Governance? (Analogi Lalu Lintas)
- **Data ECMS** = kendaraan yang bergerak dari aplikasi sumber ke laporan dan analitik.
- **Hive/Spark dan lakehouse** = infrastruktur tempat data disimpan dan diproses.
- **Data Governance** = aturan, penanggung jawab, pemeriksaan, dan mekanisme pengawasan agar perjalanan data tertib.
- **OpenMetadata** = salah satu perangkat untuk mencatat aset, definisi, kualitas, lineage, dan informasi tata kelola.

**Intinya:** Data yang digunakan untuk layanan dan pengambilan keputusan perlu jelas maknanya, dapat ditelusuri, terjaga kualitasnya, dan dikelola aksesnya.

---

# Slide 6: Definisi dan Tiga Unsur Pelaksanaan
> **Data Governance** adalah pengaturan peran, kebijakan, proses, dan pengawasan agar data dikelola secara konsisten, aman, serta dapat dipertanggungjawabkan sepanjang siklus hidupnya.

1. **Orang:** menetapkan siapa yang membuat keputusan, menjaga definisi, dan mengelola platform.
2. **Proses:** menyepakati definisi, standar metadata, pengujian kualitas, klasifikasi, dan penanganan masalah.
3. **Teknologi:** menggunakan katalog, profiling, quality test, dan lineage sebagai bukti pelaksanaan.

**Dalam konteks pemerintahan:** Kaitkan dengan kebutuhan Satu Data Indonesia, SPBE, dan kebijakan pelindungan data yang berlaku; kebijakan organisasi tetap ditetapkan oleh pihak berwenang.

---

# Slide 7: Mengapa Tim Data Komdigi Membutuhkannya?
| Kebutuhan | Tanpa pengelolaan yang jelas | Dengan Data Governance |
| :--- | :--- | :--- |
| Definisi indikator | Jumlah surat atau waktu disposisi ditafsirkan berbeda | Definisi, cakupan, periode, dan pemilik indikator terdokumentasi |
| Penemuan aset | Tim menebak tabel mana yang layak dipakai | Katalog membantu menemukan data dan konteksnya |
| Kualitas data | Duplikasi dan tanggal tidak valid terbawa ke laporan | Profiling dan pengujian mendeteksi masalah lebih awal |
| Ketertelusuran | Sulit mengetahui sumber angka pada dashboard | Lineage menghubungkan sumber, transformasi, dan keluaran |
| Akses | Informasi sensitif berpotensi dilihat tanpa kebutuhan yang jelas | Klasifikasi serta kebijakan akses dapat diuji dan ditinjau |

---

# Slide 8: Lima Kapabilitas Utama pada Kasus ECMS
1. **Data Catalog & Discovery:** Menemukan tabel ECMS dan memilih aset yang tepat untuk analisis.
2. **Metadata & Definisi Bisnis:** Menjelaskan arti kolom, owner, status surat, serta indikator persuratan.
3. **Data Quality:** Menguji nilai kosong, duplikasi, validitas tanggal, dan aturan lainnya.
4. **Data Lineage:** Menelusuri perjalanan data dari Bronze ke Silver, Gold, lalu dashboard.
5. **Klasifikasi & Kontrol Akses:** Menandai sensitivitas data dan menguji hak akses sesuai peran.

**Penghubung:** Kelima kapabilitas menghasilkan bukti yang dapat ditinjau oleh pengelola tata kelola data.

---

# Slide 9: Metadata dan Lineage pada Alur Persuratan
**Alur studi kasus:** `ECMS/SIMAYA → Bronze → Silver → Gold → laporan/dashboard`

- **Metadata teknis:** Nama schema, tabel, kolom, tipe data, dan sumber.
- **Metadata bisnis:** Definisi *surat masuk*, status disposisi, klasifikasi arsip, serta penanggung jawab.
- **Metadata operasional:** Informasi pemutakhiran dan penggunaan aset jika tersedia dari integrasi.
- **Lineage:** Hubungan antaraset untuk melihat asal indikator, dampak perubahan, dan lokasi masalah.

**Contoh pertanyaan:** Jika angka SLA disposisi pada dashboard berubah, tabel dan transformasi mana yang perlu diperiksa lebih dahulu?

---

# Slide 10: Siapa Melakukan Apa?
| Peran | Tanggung jawab dalam tata kelola ECMS |
| :--- | :--- |
| **Data Governance Council / pimpinan terkait** | Memberi arahan dan memutuskan kebijakan atau prioritas sesuai kewenangannya. |
| **Data Governance Office / Leader** | Mengoordinasikan standar, pelaksanaan, pemantauan, dan pelaporan. |
| **Data Owner** | Menyetujui definisi, aturan penggunaan, dan keputusan atas aset pada domainnya. |
| **Data Steward** | Mendokumentasikan istilah dan metadata, memeriksa kualitas, serta menindaklanjuti masalah. |
| **Data Custodian / Processor** | Menjaga layanan teknis, koneksi, ingestion, dan pelaksanaan pipeline. |
| **Data Consumer** | Memilih serta menggunakan data sesuai definisi dan hak akses yang diberikan. |

**Catatan praktik:** Panduan ECMS mensimulasikan akun `hwf_processor`, `hwf_steward`, dan `hwf_consumer`; peran admin tata kelola dikelola pada jalur terpisah.

---

# Slide 11: Mini-Exercise — Bolehkah Data Ini Langsung Dipakai? (10 Menit)
**Cuplikan sintetis untuk diskusi; bukan data surat sebenarnya.**

| `surat_id` | `tgl_terima` | `status_disposisi` | `respon_jam` |
| :--- | :--- | :--- | ---: |
| S-101 | 2026-11-12 | 2 | 24 |
| S-101 | 2026-11-12 | 2 | 24 |
| S-102 | kosong | 9 | -3 |

**Diskusikan:**
1. Apakah dua baris `S-101` adalah duplikasi atau riwayat peristiwa yang sah?
2. Apa arti kode status `2` dan `9`, dan siapa yang menetapkan definisinya?
3. Apakah `respon_jam = -3` valid untuk indikator SLA disposisi?
4. Apakah tabel ini berada di Bronze atau sudah layak digunakan sebagai Gold?

**Kesimpulan:** Tanpa definisi, owner, aturan kualitas, dan konteks lapisan data, angka pada tabel belum dapat langsung dipakai.

---

# Slide 12: Menghubungkan Tata Kelola dengan OpenMetadata
- **Metadata ingestion:** Mengumpulkan struktur tabel Hive/Spark ke katalog; panduan kasus menyiapkan 6 tabel Bronze, 7 Silver, dan 3 Gold.
- **Dokumentasi dan ownership:** Menjelaskan arti aset, menetapkan pemilik, serta menautkan istilah bisnis sesuai kewenangan.
- **Profiling dan data quality:** Membandingkan Bronze–Silver dan memantau hasil pengujian.
- **Lineage:** Menghubungkan aset dari sumber hingga laporan untuk analisis dampak.
- **Tagging dan akses:** Memberi klasifikasi dan memeriksa kemampuan tiap akun pada lingkungan latihan.

**Batas platform:** OpenMetadata membantu mencatat dan menguji tata kelola metadata; perbaikan isi data dan penerapan akses pada sistem sumber tetap memerlukan proses serta kontrol pada sistem terkait.

---

# Slide 13: Apa yang Akan Dipraktikkan pada Pelatihan?
1. **Kenali aset:** Telusuri 16 tabel ECMS dalam schema Bronze, Silver, dan Gold.
2. **Periksa profil:** Bandingkan nilai kosong, keunikan, dan anomali di Bronze dan Silver.
3. **Uji kualitas:** Jalankan test case dan bahas hasil atau insiden yang muncul.
4. **Telusuri lineage:** Amati asal data mart Gold dan dampak perubahan pada aset hilir.
5. **Kurasi penggunaan:** Dokumentasikan query analitik Gold dan konteks bisnisnya.
6. **Uji kontrol:** Terapkan tag sensitivitas dan verifikasi akses akun processor, steward, serta consumer.

**Pertanyaan penutup:** Bukti apa yang perlu ditunjukkan Tim Data Komdigi agar sebuah dataset persuratan dipercaya untuk digunakan?
