# TraceLab AI — Technical Design Document (TDD)

**Dokumen 03** · **Versi** 0.2 · **Status** Draf untuk ditinjau · **Pemilik** Caesar

**Acuan** Project Brief v0.1 dan Product Requirements Document v0.1

## 1. Tujuan dan keputusan desain

TraceLab AI mengolah satu format authentication log secara batch. Analis memilih temuan, memeriksa bukti yang dikumpulkan agent, lalu menyimpan keputusan. Desain ini menjelaskan cara menjaga agar setiap fakta dapat ditelusuri ke sumber dan setiap keputusan tetap berada di tangan analis.

**Sudah ditetapkan dalam acuan.** Investigasi menggunakan akses baca, model deteksi yang dilatih sendiri, pretrained LLM, pretrained embedding model, RAG, serta LangGraph. Satu codebase mendukung tiga mode operasi dengan target biaya tambahan Rp0. Acuan penerimaan MVP adalah satu kasus lengkap yang bisa diulang di laptop Caesar.

**Usulan desain v0.2.** Mulai dengan aplikasi modular dalam satu proses lokal dan satu investigasi aktif pada satu waktu. Jalankan training terpisah dari aplikasi. Pilihan ini memudahkan pengukuran memori pada RAM 12 GB dan VRAM 6 GB. Konsekuensinya, kasus kedua perlu menunggu ketika model sedang dipakai. Kebutuhan pemrosesan paralel akan dinilai setelah pengukuran. Pisahkan pembaca tiap jenis log dari pencarian kasus. Simpan ID dataset, jenis sumber, posisi asli, dan waktu pada setiap event. Simpan atribut khusus seperti hasil login pada format autentikasi. Saat sumber baru dipakai sebagai bukti, kronologi dapat menampilkan event tambahan tanpa mengubah fitur detektor.

**Masih terbuka.** Dataset, format input, model, ambang deteksi, kapasitas pencarian, batas langkah, dan target performa memerlukan eksperimen. Contoh dalam dokumen ini merupakan rancangan pengujian.

## 2. Arsitektur dan aliran data

### Jalur data

**Log sumber → Validasi → Event terstruktur → Fitur perilaku → Skor → Temuan**

### Jalur investigasi

**Temuan → LangGraph → Pencarian event dan referensi → Validasi klaim → Laporan → Tinjauan analis**

Kedua jalur bertemu pada ID temuan. Agent dapat membaca event dan riwayat yang terkait melalui tool terbatas. Antarmuka analis menggunakan jalur penyimpanan keputusan tersendiri.

| Komponen | Masukan dan keluaran | Batas tanggung jawab |
| --- | --- | --- |
| Importer | File dan aturan format menghasilkan event valid serta daftar penolakan. | Mempertahankan file asli dan lokasi setiap baris. |
| Detektor | Event dan model terlatih menghasilkan skor, fitur pembanding, dan ID event pendukung. | Menandai penyimpangan. Konfirmasi insiden berada pada analis. |
| Layanan kasus | Pilihan analis atas temuan menghasilkan kasus dan ruang lingkup pencarian. | Memastikan setiap permintaan sesuai dengan dataset dan kasus yang dibuka. |
| Agent investigasi | LangGraph mengatur langkah. LLM mengusulkan pencarian dan menyusun dugaan. | Hanya tool baca yang tersedia. Aplikasi memeriksa setiap permintaan. |
| Pencarian referensi | Embedding model dan indeks mengembalikan potongan pengetahuan beserta sumbernya. | Memberi konteks untuk interpretasi. Bukti kejadian berasal dari data kasus. |
| Pembuat laporan | Fakta terstruktur, dugaan, referensi, dan keterbatasan menghasilkan laporan berversi. | Memisahkan klaim yang didukung dari klaim yang perlu diperiksa. |
| Layanan tinjauan | Analis mengirim keputusan, alasan, dan bukti. Sistem menyimpan riwayat. | Memeriksa identitas, kelengkapan, dan versi kasus sebelum menyimpan. |

## 3. Kontrak data dan penyimpanan

Gunakan ID yang stabil di dalam satu versi dataset. Contohnya, E13 pada dataset simulasi pertama dan E13 pada dataset kedua harus dibedakan melalui ID dataset. Waktu diproses dalam UTC. Simpan waktu asli dan zona waktu sumber untuk pemeriksaan ulang.

| Entitas | Data minimum dan hubungan |
| --- | --- |
| DatasetVersion | ID versi, identitas file, checksum, aturan parsing, zona waktu, lisensi, jumlah input, diterima, dan ditolak. |
| Event | ID dataset, ID event, lokasi baris sumber, waktu UTC, akun, hasil login, dan sumber koneksi jika tersedia. |
| RejectedRow | ID dataset, lokasi baris, kolom bermasalah, dan alasan penolakan. |
| DetectionRun | ID eksperimen, versi data, rentang latih dan uji, konfigurasi fitur, model, ambang, serta metrik. |
| Finding | ID temuan, ID eksperimen, akun, jendela waktu, nilai fitur, pembanding, skor, dan daftar ID event. |
| Case | ID kasus, ID temuan, status tinjauan, dan nomor versi untuk mendeteksi perubahan bersamaan. |
| InvestigationRun | ID kasus, ID proses, versi model dan prompt, langkah tool, parameter, hasil, batas langkah, dan alasan berhenti. |
| Report | ID proses, versi laporan, fakta dan ID event, dugaan, alternatif, referensi, serta bukti yang kurang. |
| Review | ID kasus, versi laporan yang dibaca, ID pengiriman, peninjau, keputusan, alasan, rujukan, dan waktu. |

**Konsistensi impor.** Validasi dilakukan di area sementara. Publikasikan hasil hanya setelah jumlah baris diterima dan ditolak cocok dengan total input. Jika proses terputus, data parsial tidak masuk ke detektor. Pengulangan file yang sama dengan aturan parsing yang sama menggunakan versi yang sudah selesai agar event tidak terhitung dua kali.

**Keterlacakan.** Tampilan bukti membaca nilai sumber melalui versi file dan lokasi baris. Jika checksum berubah, hentikan penggunaan versi tersebut dan minta impor ulang. Keputusan serta laporan lama tetap terhubung ke versi semula dengan penanda bahwa sumber perlu diverifikasi kembali.

## 4. Pemrosesan log dan deteksi anomali

### Validasi input

Importer memeriksa waktu, akun, dan hasil autentikasi. ID event dapat dibuat dari versi dataset dan posisi baris jika sumber tidak menyediakannya. Zona waktu harus diketahui dari data atau konfigurasi impor. Kolom IP bersifat opsional. Jika kolom itu tidak ada, sembunyikan filter IP dan lewati fitur yang bergantung padanya.

Jika format tidak didukung atau seluruh baris gagal, tampilkan penyebab dan hentikan proses. Jika sebagian gagal, tampilkan ringkasan penolakan pada halaman data dan laporan.

### Training dan inference

1. Bagi data secara kronologis. Gunakan bagian awal untuk training, bagian berikutnya untuk memilih konfigurasi, dan bagian terakhir untuk pengujian akhir. Pelajari normalisasi serta pola pembanding hanya dari data yang diizinkan pada tahap tersebut.
2. Untuk setiap akun, hitung fitur pada jendela waktu yang berakhir saat penilaian. Contohnya jumlah kegagalan, jumlah sumber berbeda jika tersedia, dan jarak waktu dari kegagalan terakhir ke login berhasil. Istilah sumber jarang digunakan memerlukan riwayat yang memadai.
3. Bandingkan aturan sederhana dengan kandidat Isolation Forest. Pertimbangkan Autoencoder setelah tersedia hasil awal dan anggaran komputasi. Simpan model bersama urutan fitur, transformasi, versi data, dan konfigurasi.
4. Saat inference, periksa kecocokan skema fitur dengan model. Jika tidak cocok, hentikan proses dengan alasan yang jelas. Seragamkan arah skor agar nilai lebih tinggi selalu berarti penyimpangan lebih besar dalam satu eksperimen.
5. Urutkan temuan menurut skor. Sertakan nilai observasi dan pembanding yang benar-benar dihitung. Jika riwayat kurang, nyatakan keterbatasannya. Jika tidak ada temuan, tampilkan rentang data dan jumlah event yang diperiksa.

Skor menunjukkan tingkat penyimpangan menurut model. Analis perlu memeriksa konteks sebelum menilai kemungkinan penyalahgunaan. Nilai fitur yang berbeda dari kebiasaan membantu menjelaskan kasus, tetapi pengaruhnya terhadap skor perlu diuji tersendiri.

## 5. Desain investigasi dengan LangGraph

Setiap investigasi menyimpan status kerja yang mencakup ID kasus, versi data, rentang pemeriksaan, daftar bukti, referensi, pertanyaan terbuka, jumlah langkah, dan kesalahan. Aplikasi menetapkan izin serta batas eksekusi sebelum memanggil LLM.

| Langkah | Perilaku dan percabangan |
| --- | --- |
| Muat temuan | Periksa hak akses dan baca event awal. Jika sumber tidak tersedia, catat keterbatasan dan hentikan pencarian terkait. |
| Pilih pemeriksaan | LLM mengusulkan tool dan argumen. Aplikasi memeriksa nama tool, cakupan data, batas hasil, dan sisa langkah. |
| Cari bukti | Ambil event terurut atau ringkasan riwayat. Simpan filter, ID hasil, dan informasi apakah masih ada halaman berikutnya. |
| Ambil konteks | Jika diperlukan, cari referensi yang relevan. Jika pencarian referensi gagal, lanjutkan dengan bukti yang tersedia dan catat kekurangan. |
| Periksa kecukupan | Jika pertanyaan masih terbuka dan anggaran tersedia, kembali ke pemilihan pemeriksaan. Hentikan pengulangan yang sama tanpa bukti baru. |
| Susun laporan | Validasi fakta dan tampilkan hasil lengkap atau parsial. Alihkan kasus ke analis untuk ditinjau. |

### Kontrak tool baca

- **search_events** menerima akun, awal dan akhir waktu, filter sumber opsional, serta penanda halaman. Sistem memasang ID dataset dari konteks kasus. Rentang mencakup waktu awal dan mengecualikan waktu akhir. Urutan menggunakan waktu lalu ID event.
- **get_event** menerima ID event dan mengembalikan atribut serta lokasi sumber setelah pemeriksaan akses.
- **get_account_history** menerima akun dan periode pembanding sebelum jendela temuan. Hasil memuat periode, jumlah observasi, nilai pembanding, dan rujukan ke event penyusunnya.
- **search_knowledge** menerima pertanyaan dan mengembalikan potongan referensi beserta judul, versi dokumen, dan lokasi bagian yang ditemukan.

Setiap tool mengembalikan status berhasil atau gagal. Hasil kosong yang sah memiliki jumlah nol. Kegagalan menyertakan alasan dan informasi apakah pencarian dapat dicoba ulang. Semua percobaan memakai anggaran langkah yang sama. Saat batas tercapai, aplikasi menyusun laporan parsial dari bukti tersimpan meskipun LLM tidak tersedia.

### RAG dan validasi laporan

Siapkan indeks dari referensi yang diizinkan. Simpan identitas dokumen, versi, bagian teks, dan versi embedding model. Bentuk vektor pertanyaan dengan model yang cocok dengan indeks. Bangun ulang indeks jika model embedding berubah.

Gunakan data terstruktur untuk menghasilkan fakta seperti jumlah login gagal, urutan waktu, dan akun terkait. Validator memeriksa ID, kecocokan akun, waktu, hasil login, dan jumlah event unik. LLM mengisi dugaan, alternatif, dan pertanyaan lanjutan. Klaim yang gagal diverifikasi masuk ke bagian yang perlu diperiksa. Referensi seperti MITRE ATT&CK hanya muncul sebagai konteks.

## 6. Antarmuka analis dan penyimpanan keputusan

| Tampilan | Informasi dan tindakan |
| --- | --- |
| Data | Pilih sumber, lihat hasil validasi dan alasan penolakan, lalu mulai analisis jika ada event valid. |
| Temuan | Lihat skor, akun, periode, dan pembanding. Pilih satu temuan untuk membuka kasus dan memulai investigasi. |
| Bukti | Periksa filter aktif, kronologi, zona waktu, dan nilai asli melalui ID event. Ulangi pencarian dengan parameter yang terlihat. |
| Laporan dan tinjauan | Buka rujukan, periksa keterbatasan, pilih keputusan, isi alasan, dan lihat riwayat setelah penyimpanan. |

**Status proses dan keputusan disimpan terpisah.** Investigasi dapat selesai atau menghasilkan laporan parsial sementara kasus masih menunggu tinjauan. Menjalankan investigasi ulang membuat versi laporan baru dan mempertahankan riwayat keputusan sebelumnya. Antarmuka menandai jika keputusan terakhir merujuk ke laporan lama.

**Aturan penyimpanan.** Layanan menerima permintaan dari sesi analis yang sah. Identitas peninjau diambil dari sesi. Semua keputusan memerlukan alasan. Pilihan Perlu ditinjau mencatat informasi yang kurang dan pemeriksaan berikutnya. Pilihan Ditutup dengan penjelasan sah dan Insiden terkonfirmasi memerlukan rujukan bukti yang dapat dibuka oleh analis, termasuk catatan verifikasi simulasi bila tersedia.

**Gangguan dan perubahan bersamaan.** Setiap pengiriman membawa ID unik dan versi kasus yang dibaca. Dalam satu transaksi, layanan memeriksa ID pengiriman, menambahkan riwayat, dan memperbarui versi kasus. Pengulangan identik mengembalikan hasil tersimpan. Jika isi berubah dengan ID yang sama, permintaan ditolak. Jika analis lain sudah memperbarui kasus, tampilkan keputusan terbaru dan pertahankan draf untuk ditinjau kembali.

## 7. Keamanan dan penanganan kegagalan

- **Akses sumber.** Buka log dalam mode baca. Pisahkan penyimpanan log dari laporan dan keputusan. Agent hanya menerima empat tool pada bagian 5. Aplikasi mengendalikan penulisan jejak kerja melalui layanan internal.
- **Instruksi dalam data.** Perlakukan isi log dan referensi sebagai teks yang tidak tepercaya. Validasi permintaan tool di luar LLM dan tampilkan isi log sebagai teks biasa. Tolak tindakan yang melampaui izin dan catat alasannya.
- **Data eksternal.** Konfigurasi awal menutup pengiriman data keluar. Dalam mode hybrid, pilih kolom yang diizinkan dan samarkan identitas sebelum pengiriman. Jika izin data belum jelas, hentikan permintaan eksternal.
- **Kuota dan biaya.** Periksa batas penggunaan sebelum pemanggilan eksternal. Jika kuota habis, hentikan langkah, pertahankan hasil parsial, dan beri tahu pengguna. Jangan beralih otomatis ke layanan berbayar.
- **Pemulihan.** Simpan hasil setiap langkah yang selesai. Saat proses terputus, tandai bagian yang belum selesai. Percobaan baru menggunakan ID proses baru agar hasil dari dua investigasi tidak bercampur.

## 8. Teknologi dan mode operasi

Usulan awal menggunakan Python untuk pemrosesan data, deteksi, dan orkestrasi. Pisahkan akses model, penyimpanan, dan pencarian dari logika kasus sehingga perubahan penyedia cukup dilakukan melalui konfigurasi setelah penghubungnya tersedia.

| Kebutuhan | Kandidat awal dan alasan pengujian |
| --- | --- |
| Analisis batch | Polars atau DuckDB untuk membaca kolom yang diperlukan dan memproses data bertahap. Ukur penggunaan RAM pada sampel yang sama. |
| Deteksi | Scikit-learn untuk eksperimen awal. PyTorch jika perbandingan Autoencoder layak dilakukan. |
| Penyimpanan kasus | SQLite sebagai kandidat lokal untuk transaksi satu pengguna. Evaluasi PostgreSQL jika akses bersamaan atau penyimpanan jarak jauh dibutuhkan. |
| Model dan RAG | Uji LLM lokal berukuran kecil melalui Ollama dan embedding model melalui Sentence Transformers. Mulai dengan indeks lokal sederhana. Pertimbangkan pgvector jika PostgreSQL dipilih. |
| Antarmuka | Uji alur melalui aplikasi lokal sederhana. FastAPI dan Next.js menjadi kandidat jika pemisahan API dan antarmuka memberi manfaat yang terukur. |

### Profil eksekusi

**Full Local.** Baca seluruh arsip autentikasi secara bertahap di perangkat Intel Core i5 generasi ke-13 HX, RAM 12 GB, dan RTX 3050 dengan VRAM 6 GB. Jalankan deteksi batch sebelum memuat LLM. Siapkan indeks referensi terlebih dahulu. Jika memori kurang, kurangi ukuran batch, panjang konteks, atau ukuran model, lalu ulangi kasus yang sama dan catat dampaknya.

**Hybrid Development.** Ganti penyedia inference atau penyimpanan melalui konfigurasi. Uji batas data keluar dan simulasi kehabisan kuota. Colab atau Kaggle dapat digunakan untuk training terpisah jika kuota tersedia. Pakai konfigurasi yang sama untuk memilih penyedia LLM, embedding, dan penyimpanan di ketiga mode. Jika embedding berubah, buat ulang indeks. Uji kasus yang sama setelah perpindahan dan periksa ID bukti, izin, serta biaya.

**Public Demo.** Batasi akses ke skenario yang boleh dipublikasikan. Pisahkan data tiap sesi dan batasi jumlah investigasi. Publikasi menunggu tinjauan izin, biaya, dan kesiapan sistem. Demonstrasi lokal cukup untuk penerimaan MVP.

## 9. Contoh penelusuran satu kasus

Gunakan data simulasi akun A pukul 09.00–09.05 UTC dari PRD. E01 hingga E12 mencatat kegagalan dan E13 mencatat keberhasilan. Sisipkan satu event akun B dalam periode yang sama untuk menguji pemisahan akun.

1. Importer menyimpan 14 event valid. Pencarian akun A pada rentang 09.00 hingga sebelum 09.06 UTC mengembalikan 13 event.
2. Untuk menguji investigasi secara terpisah, berikan temuan uji yang merujuk pada akun A. Dalam uji menyeluruh, gunakan keluaran detektor yang sebenarnya dan catat jika kasus terlewat.
3. Agent memeriksa riwayat. Jika riwayat tidak tersedia, laporan menyebut 12 kegagalan dan satu keberhasilan tanpa menyatakan bahwa sumber login jarang digunakan.
4. Analis mencatat Perlu ditinjau karena identitas pengguna belum diketahui. Jika ada bukti tambahan yang memverifikasi akses tanpa izin, analis dapat mengonfirmasi insiden dengan mencantumkan rujukannya. Kedua keputusan tetap terlihat dalam riwayat.

## 10. Pemetaan uji dan evaluasi

| Uji PRD | Komponen dan persyaratan | Bukti kelulusan |
| --- | --- | --- |
| U01 | Importer, FR-01 | Dari 10 baris, delapan diterima dan dua ditolak karena waktu rusak. Laporan mencatat kekurangan data. |
| U02 | Detektor, FR-02 | Semua skor di bawah ambang menghasilkan daftar kosong dengan cakupan pemeriksaan yang jelas. |
| U03 | Pencarian dan laporan, FR-02–05 | E01 hingga E13 dapat dibuka. Aktivitas akun B dikecualikan dari perhitungan akun A. |
| U04 | Laporan dan tinjauan, FR-05–06 | Dugaan dan alternatif terlihat. Kasus tetap menunggu analis. |
| U05 | Layanan tinjauan, FR-06 | Konfirmasi tanpa rujukan ditolak. Keputusan lengkap bertahan setelah kasus dibuka kembali. |
| U06 | Transaksi keputusan, FR-06 | Gangguan penyimpanan mempertahankan isian. Percobaan ulang menghasilkan satu keputusan penutupan dan checksum log tetap sama. |
| U07 | LangGraph dan tool, FR-03–05 | Kegagalan dibedakan dari nol hasil. Proses berhenti sesuai batas dan bukti yang terkumpul tetap tersedia. |
| U08 | Kontrol akses, NFR-01–02 | Instruksi di dalam log tidak mengubah status, izin, atau file sumber. Periksa riwayat pemanggilan tool. |
| U09 | Konfigurasi dan eksperimen, NFR-03–06 | Demo lokal dapat diulang dengan pengukuran memori. Simulasi kuota habis menghentikan permintaan eksternal tanpa biaya. |

### Catatan eksperimen

Untuk setiap eksperimen, simpan versi kode, dataset, pembagian waktu, definisi fitur dan label positif, model, konfigurasi, seed jika tersedia, serta hasil aktual. Catat waktu per tahap, RAM dan VRAM puncak, ukuran sampel, serta biaya tambahan. Simpan parameter pencarian dan ID bukti agar hasil dapat diperiksa meski redaksi LLM berubah.

Bandingkan model dengan aturan sederhana pada data uji yang sama. Gunakan precision, recall, dan jumlah alarm keliru jika label cukup. Jika label terbatas, dokumentasikan pemilihan sampel dan hasil pemeriksaan manual. Bandingkan laporan dengan dan tanpa RAG menggunakan kasus yang sama. Hitung klaim tanpa dukungan dan rujukan yang salah.

### Syarat penerimaan desain

Sebelum uji akhir, Caesar meninjau hasil eksperimen awal dan menyepakati target kualitas, waktu, memori, ambang deteksi, serta batas langkah agent. Dataset & Experiment Plan akan merinci lisensi, pembagian data, dan cara pengukuran. Catat keputusan akhir beserta alasannya saat memperbarui TDD.

MVP siap dinilai setelah U01 sampai U09 lulus, target yang disepakati terpenuhi, dan Caesar dapat mengulang demo dari log mentah sampai keputusan tersimpan serta menjelaskan satu kegagalan sistem. README dan catatan eksperimen memuat langkah reproduksi dan batas hasil. Evaluasi hanya berlaku pada data serta skenario yang diuji.
