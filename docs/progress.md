# TraceLab AI — Progress

**Versi 0.6 · Status proyek: Persiapan lokal**

| Cakupan | Selesai | Terbuka |
| --- | --- | --- |
| MVP · 18 tahap | 9 | 131 |
| Setelah MVP · 6 pilihan | 0 | 25 |

**Mulai dari:** 02.03 — Siapkan lingkungan Python bersama Caesar.
**Tahap aktif:** 02 · 02.03 — Lingkungan Python.
**Hambatan:** Belum ada kendala Git di E: setelah inisialisasi.
**Pembaruan terakhir:** Git aktif di main. Aturan .gitignore sudah diuji. Caesar ingin mengatur Python sendiri dengan penjelasan per langkah.

## Cara memakai checklist ini

Dokumen ini melacak pekerjaan dari persiapan sampai rilis. Caesar cukup melihat posisi di atas. AI mengurus pencatatan dan menjelaskan hasil secara singkat saat pekerjaan berjalan.

- Kotak kosong berarti **belum dikerjakan**. Saat mulai, tulis ID tugas di bagian tahap aktif. Biarkan kotaknya kosong sampai hasilnya bisa diperiksa.
- Gunakan satu baris untuk satu tugas. Centang setelah bukti tersedia, misalnya hasil tes, laporan eksperimen, atau lokasi kode yang sudah dijalankan. Tautkan bukti pada baris tugas atau catatan sesi.
- Jika terhambat, tulis penyebab dan tindakan untuk melanjutkan. Jika keputusan berubah, buka kembali tugas yang terdampak dan catat alasannya.
- Kerjakan tahap secara berurutan. Untuk pekerjaan bersyarat, catat keputusan dan alasannya. Cabang yang ditunda tetap kosong dan dikecualikan dari hitungan tugas wajib.
- Kemajuan MVP dihitung dari tugas wajib yang lulus dibagi seluruh tugas wajib dalam tahap 01–18. Rencana setelah MVP dihitung terpisah. Perbarui ringkasan setiap akhir sesi.
- Untuk keputusan penting, AI merangkum hasil dan dampaknya kepada Caesar. Caesar bisa memberi keputusan langsung lewat percakapan.

## Peta perjalanan

| Tahap | Fokus | Hasil yang dituju |
| --- | --- | --- |
| 01–03 | Perangkat, alat, dan akses | Lingkungan kerja siap dan arsip publik dapat diverifikasi. |
| 04–06 | Impor, EDA, dan label | Profil seluruh log autentikasi serta dasar memilih data. |
| 07–10 | Fitur dan deteksi | Perbandingan aturan sederhana dengan model yang dilatih sendiri. |
| 11–12 | Aplikasi analis | Temuan dapat dibuka, bukti ditelusuri, dan keputusan disimpan. |
| 13–15 | AI dan investigasi | Agent membaca bukti dan menghasilkan laporan yang bisa diperiksa. |
| 16–18 | Evaluasi, penerimaan, dan rilis | MVP lokal dapat diulang dan hasilnya bisa dipertanggungjawabkan. |
| P01–P06 | Pilihan setelah MVP | Perluasan berdasarkan masalah yang ditemukan saat evaluasi. |

Acuan kerja: [Project Brief](01-project-brief.md), [PRD](02-prd.md), [TDD](03-tdd.md), [Dataset & Experiment Plan](04-dataset-experiment-plan.md), [Development Roadmap](05-development-roadmap.md), dan [AGENTS.md](../AGENTS.md). Jika panduan lama menyebut latihan, ikuti preferensi terbaru Caesar. Langsung kerjakan proyek dengan data publik. Simulasi terbatas pada pengujian internal.

## Bagian A — Persiapan dan data

### 01 · Periksa perangkat dan batas kerja

**Selesai ketika:** Ada catatan kemampuan laptop dan ruang yang tersedia untuk mengolah data.

- [x] **01.01** Periksa sistem operasi, CPU, jumlah inti, RAM, GPU, VRAM, dan ruang kosong aktual pada drive proyek.
- [x] **01.02** Cocokkan kapasitas aktual dengan acuan RAM 12 GB dan VRAM 6 GB. Catat memori yang tersedia saat laptop idle.
- [x] **01.03** Hitung kebutuhan ruang untuk arsip, file sementara, hasil olahan, indeks, dan model. Sisakan ruang untuk sistem operasi.
- [x] **01.04** Pastikan direktori kerja bisa dibaca dan ditulis. Periksa apakah lokasi proyek ikut tersinkron ke layanan eksternal sebelum menyimpan log.
- [x] **01.05** Tetapkan batas biaya tambahan Rp0 dan cara menghentikan proses jika penyimpanan, memori, atau kuota tidak cukup.
- [x] **01.06** Catat hal yang memerlukan akses pribadi Caesar, termasuk jika penyedia data meminta formulir.

### 02 · Siapkan lingkungan pengembangan

**Selesai ketika:** Proyek dapat dijalankan dari terminal dengan lingkungan yang terpisah dan bisa dibuat ulang.

- [x] **02.01** Periksa versi Python dan Git serta editor yang tersedia. Gunakan instalasi yang kompatibel dengan pustaka yang diperlukan.
- [x] **02.02** Periksa status repositori dan cabang. Siapkan Git lokal jika belum ada dan pertahankan perubahan pengguna.
- [ ] **02.03** Siapkan lingkungan Python terpisah di lokasi yang bisa ditulis. Verifikasi interpreter yang dipakai oleh terminal dan editor.
- [ ] **02.04** Susun struktur minimum untuk kode, tes, konfigurasi, data lokal, dan hasil eksperimen. Buat folder saat dibutuhkan.
- [x] **02.05** Atur .gitignore untuk arsip, data turunan sensitif, kredensial, lingkungan Python, cache, dan model besar. Uji sebelum commit.
- [ ] **02.06** Pilih pembaca data bertahap berdasarkan kebutuhan format dan memori. Pasang dependensi yang diperlukan untuk tahap data dan catat versinya.
- [ ] **02.07** Siapkan satu perintah untuk menjalankan pemeriksaan kode dan tes. Pastikan galat terlihat jelas dan proses gagal jika tes gagal.
- [ ] **02.08** Catat cara menyiapkan ulang lingkungan dari awal dan periksa bahwa konfigurasi lokal dapat dimuat tanpa layanan berbayar.

### 03 · Dapatkan data publik dan periksa izin

**Selesai ketika:** Arsip sumber dapat diidentifikasi dan dipakai sesuai izin.

- [ ] **03.01** Buka [sumber LANL](https://csr.lanl.gov/data/cyber1/) dan periksa nama rilis, cakupan 58 hari, skema, syarat akses, atribusi, serta lisensi.
- [ ] **03.02** Catat izin penggunaan lokal, pengiriman ke pihak lain, dan publikasi ulang secara terpisah. Simpan sumber kutipan untuk laporan.
- [ ] **03.03** Periksa apakah auth.txt.gz dan redteam.txt.gz sudah tersedia di laptop. Jika perlu, Caesar mengisi formulir resmi dengan data miliknya.
- [ ] **03.04** Dapatkan kedua arsip secara lengkap. Pisahkan arsip autentikasi dari kunci jawaban red team yang hanya boleh diakses proses evaluasi.
- [ ] **03.05** Catat tanggal akses, ukuran aktual, URL sumber, dan checksum setiap file. Bandingkan dengan nilai penerbit jika tersedia.
- [ ] **03.06** Periksa apakah kedua arsip bisa dibaca sampai akhir tanpa kesalahan kompresi. Lindungi file asli dari perubahan.
- [ ] **03.07** Jika LANL tidak layak, dokumentasikan penyebab dan nilai CERT lalu Splunk BOTS dengan syarat izin, format, ukuran, dan label yang sama. Tinjau penggantian sumber bersama Caesar.

### 04 · Bangun pembaca log publik

**Selesai ketika:** Setiap baris yang diproses dapat ditelusuri ke file dan posisi asalnya.

- [ ] **04.01** Pisahkan parser autentikasi dari format event bersama. Simpan tipe sumber, ID, waktu, dan lokasi baris sebelum memetakan atribut khusus autentikasi. Cocokkan urutan kolom dengan dokumentasi rilis. Periksa keberadaan header, pemisah, encoding, dan penanda nilai yang tidak tersedia.
- [ ] **04.02** Tetapkan identitas versi data dari checksum sumber dan versi aturan parsing. Buat ID event stabil dari versi dan posisi baris asli.
- [ ] **04.03** Baca arsip terkompresi secara bertahap sampai akhir. Atur ukuran batch berdasarkan pengukuran RAM dan pertahankan seluruh cakupan.
- [ ] **04.04** Simpan detik relatif LANL. Jika perlu UTC untuk tampilan, tandai titik awal buatan dan pertahankan waktu asli.
- [ ] **04.05** Pisahkan akun sumber dan tujuan beserta domain, komputer sumber dan tujuan, jenis autentikasi, jenis login, orientasi, dan hasil.
- [ ] **04.06** Tolak baris dengan waktu, akun utama, atau hasil yang tidak bisa digunakan. Simpan posisi dan alasan tiap penolakan. Tandai atribut opsional yang hilang.
- [ ] **04.07** Tulis hasil sementara secara terpisah. Pastikan jumlah baris valid ditambah baris ditolak sama dengan total input sebelum menerbitkan versi.
- [ ] **04.08** Tangani arsip terputus, format salah, semua baris ditolak, dan ruang disk habis. Pastikan data parsial tidak dipakai detektor.
- [ ] **04.09** Ulangi impor versi yang sama dan pastikan ID serta jumlah event tetap sama. Tolak akses bukti jika checksum sumber berubah.
- [ ] **04.10** Buat ringkasan impor yang menunjukkan cakupan, alasan penolakan, durasi, penggunaan memori, dan lokasi bukti.

### 05 · E01 — Eksplorasi data lengkap (EDA)

**Selesai ketika:** Tersedia laporan tentang isi, kualitas, dan keterbatasan data sebelum training.

- [ ] **05.01** Hitung seluruh event, rentang detik, jumlah hari, jeda rekaman, waktu tidak berurutan, dan jumlah event dengan detik yang sama.
- [ ] **05.02** Hitung akun unik, domain, komputer asal dan tujuan, serta sebaran login berhasil dan gagal per hari.
- [ ] **05.03** Periksa nilai kosong, nilai pengganti, kategori hasil yang asing, dan baris yang tampak identik. Bedakan pengulangan yang sah dari duplikasi impor.
- [ ] **05.04** Periksa variasi jenis autentikasi, orientasi, dan tipe login. Identifikasi aktivitas akun mesin, layanan, dan pengguna berdasarkan bukti yang tersedia.
- [ ] **05.05** Ukur riwayat yang tersedia per akun dan jumlah akun baru per periode. Catat kapan pembanding historis belum memadai.
- [ ] **05.06** Periksa bias LANL akibat pencatatan kegagalan hanya untuk akun yang pernah berhasil. Jelaskan aktivitas yang tidak terwakili.
- [ ] **05.07** Buat grafik volume harian, distribusi kegagalan per akun, dan tabel kualitas kolom. Cantumkan satuan, periode, dan jumlah pengamatan.
- [ ] **05.08** Bandingkan hitungan ringkasan dengan event sumber yang dirujuk. Catat waktu baca, RAM puncak, ruang disk, dan jumlah baris yang benar-benar diperiksa.
- [ ] **05.09** Laporkan setiap bagian yang belum terbaca. Minta persetujuan Caesar sebelum mempersempit periode atau populasi karena batas perangkat.

### 06 · E01 — Periksa label dan putuskan kelayakan

**Selesai ketika:** Ada keputusan terdokumentasi tentang sumber utama, populasi, dan cara mengukur hasil.

- [ ] **06.01** Tentukan akun yang dianalisis berdasarkan peran akun dalam event. Dokumentasikan filter dan jumlah event yang tersisih untuk setiap aturan.
- [ ] **06.02** Cocokkan referensi red team berdasarkan detik asli, akun beserta domain, komputer sumber, dan komputer tujuan. Periksa peran akun lebih dahulu.
- [ ] **06.03** Hitung kecocokan unik, ganda, tidak ditemukan, dan tersisih. Tinjau kasus ambigu sebelum memakai label.
- [ ] **06.04** Tentukan kapan sebuah jendela akun berstatus positif terverifikasi, negatif terverifikasi, atau belum diketahui. Biarkan kejadian tanpa bukti tetap belum diketahui.
- [ ] **06.05** Pastikan label dan kunci jawaban terpisah dari fitur, pencarian agent, serta indeks pengetahuan.
- [ ] **06.06** Tentukan apakah label mendukung precision dan recall penuh atau hanya cakupan positif yang diketahui dan tinjauan manual.
- [ ] **06.07** Tunjukkan kepada Caesar kualitas data, biaya pemrosesan, dan keterbatasannya. Catat keputusan pemilihan sumber utama dan bukti E01.

## Bagian B — Machine learning dan perbandingan model

### 07 · Siapkan pembagian waktu dan fitur

**Selesai ketika:** Setiap skor bisa dihitung ulang menggunakan informasi yang sudah ada pada waktunya.

- [ ] **07.01** Tetapkan satuan penilaian berupa satu akun pada satu jendela waktu aktif. Tentukan durasi, waktu mulai, dan periode riwayat yang dibutuhkan.
- [ ] **07.02** Tentukan batas waktu bersama untuk semua akun. Periksa usulan 60% latih, 20% validasi, dan 20% uji berdasarkan durasi pengamatan.
- [ ] **07.03** Simpan batas persis dengan awal termasuk dan akhir dikecualikan. Pastikan jendela tidak dihitung di dua bagian. Pisahkan bagian uji akhir.
- [ ] **07.04** Hitung jumlah kegagalan, sumber berbeda jika tersedia, dan selang gagal ke berhasil yang sudah teramati. Simpan ID event penyusun.
- [ ] **07.05** Proses event pada detik yang sama sebagai kelompok. Hindari mengarang urutan dan tandai fitur yang kekurangan riwayat.
- [ ] **07.06** Pelajari transformasi dari data latih. Simpan jenis log yang diperlukan, urutan kolom, tipe data, penanganan nilai hilang, dan versi definisi fitur.
- [ ] **07.07** Uji bahwa menambahkan event masa depan tidak mengubah fitur masa lalu. Periksa pemisahan akun dan riwayat di batas periode.
- [ ] **07.08** Simpan konfigurasi eksperimen, versi data, kode, dependensi, dan seed agar perhitungan bisa diulang.

### 08 · E02 — Buat aturan pembanding

**Selesai ketika:** Ada ukuran awal untuk menilai apakah machine learning memberi manfaat.

- [ ] **08.01** Hitung jumlah login gagal per akun per jendela dan urutkan hasil dari nilai tertinggi.
- [ ] **08.02** Tentukan kapasitas tinjauan K, yaitu jumlah temuan yang bisa diperiksa per periode. Tetapkan urutan skor seri berdasarkan waktu dan ID jendela.
- [ ] **08.03** Uji beberapa ambang pada validasi. Catat jumlah temuan per periode dan contoh kasus yang terlewat.
- [ ] **08.04** Hitung metrik sesuai cakupan label. Tampilkan jumlah kasus pembentuk setiap angka dan tandai metrik yang tidak bisa dihitung.
- [ ] **08.05** Simpan hasil pada ambang terpilih dan hasil K teratas secara terpisah. Rekam waktu, memori, serta rujukan bukti.

### 09 · E03 — Latih Isolation Forest

**Selesai ketika:** Ada model yang dilatih sendiri dan perbandingan yang adil dengan aturan E02.

- [ ] **09.01** Latih Isolation Forest pada data latih dengan jumlah gagal saja. Catat parameter dan kemungkinan pencilan dalam data latih.
- [ ] **09.02** Ulangi dengan kombinasi fitur perilaku dari tahap 07. Bandingkan hasil untuk mengetahui manfaat fitur tambahan.
- [ ] **09.03** Samakan arah skor agar skor lebih tinggi menunjukkan penyimpangan lebih besar dalam satu eksperimen. Pilih ambang menggunakan validasi.
- [ ] **09.04** Bandingkan dengan E02 pada akun, waktu, dan K yang sama. Periksa temuan yang disepakati kedua metode serta temuan yang berbeda.
- [ ] **09.05** Jika label cukup, laporkan precision, recall, alarm keliru, dan positif terlewat. Jika terbatas, catat cakupan positif yang diketahui dan tinjau kelompok di atas, dekat, serta di bawah ambang.
- [ ] **09.06** Simpan model, transformasi, skema input, konfigurasi, dan versi data. Uji muat ulang serta penolakan skema yang tidak cocok.
- [ ] **09.07** Ukur waktu latih, waktu pemberian skor, ukuran model, RAM, dan biaya. Periksa satu kesalahan yang bisa dijelaskan dengan bukti.

### 10 · E04 — Putuskan perlunya Autoencoder dan pilih detektor

**Selesai ketika:** Keputusan tentang model untuk integrasi punya dasar yang terukur.

- [ ] **10.01** Identifikasi masalah E03 yang ingin diperbaiki. Periksa apakah data, waktu, dan komputasi cukup untuk perbandingan Deep Learning.
- [ ] **10.02** Jika layak, latih Autoencoder dengan fitur dan partisi yang sama. Pilih titik berhenti di validasi dan ukur skor dari kesalahan rekonstruksi.
- [ ] **10.03** Jika dijalankan, ulangi dengan beberapa seed dan bandingkan kualitas, waktu, RAM, VRAM, dan biaya terhadap E02 serta E03.
- [ ] **10.04** Jika ditunda, catat alasan dan syarat untuk meninjau kembali E04. Keputusan kelayakan tetap wajib dicatat.
- [ ] **10.05** Pilih detektor untuk integrasi berdasarkan bukti validasi. Pertahankan hasil model yang dilatih sendiri dan aturan pembanding untuk demo.
- [ ] **10.06** Simpan temuan dengan akun, jendela, skor, nilai pembanding, versi model, dan ID bukti. Pastikan hasil kosong tetap menunjukkan cakupan pemeriksaan.

## Bagian C — Aplikasi dan investigasi AI

### 11 · Bangun penyimpanan dan pencarian bukti

**Selesai ketika:** Analis dapat menelusuri temuan sampai baris aslinya dengan filter yang dapat diulang.

- [ ] **11.01** Pilih penyimpanan lokal berdasarkan hasil E01. Uji pencarian per akun dan waktu serta transaksi keputusan sebelum menetapkan teknologi.
- [ ] **11.02** Buat skema berversi untuk sumber, event, penolakan, eksperimen, temuan, kasus, investigasi, laporan, dan keputusan.
- [ ] **11.03** Pisahkan akses baca log dari layanan yang menulis keputusan. Siapkan migrasi dan uji pemulihan data kasus tanpa menyentuh log sumber.
- [ ] **11.04** Implementasikan search_events untuk akun dan waktu, filter sumber jika tersedia, dan halaman lanjutan. Gunakan urutan waktu lalu ID yang konsisten.
- [ ] **11.05** Implementasikan get_event untuk membuka atribut asli dan posisi baris. Tolak ID di luar dataset yang diizinkan.
- [ ] **11.06** Implementasikan get_account_history untuk riwayat sebelum temuan, jumlah observasi, periode pembanding, dan ID bukti.
- [ ] **11.07** Uji pencarian tanpa hasil, data hilang, pencarian gagal, dan halaman terpotong. Pastikan pengguna melihat perbedaannya.
- [ ] **11.08** Ukur waktu membuka kronologi dan event dari arsip penuh. Perbaiki indeks jika pencarian lambat dan ukur ulang kasus yang sama.

### 12 · Bangun aplikasi analis dan riwayat keputusan

**Selesai ketika:** Satu kasus bisa diselesaikan secara manual dari temuan sampai keputusan yang tersimpan.

- [ ] **12.01** Pilih antarmuka lokal yang mendukung alur PRD. Tetapkan cara mengenali sesi analis dan batasi akses ke kasus yang boleh dibaca.
- [ ] **12.02** Buat tampilan data dengan status impor, rentang waktu, baris rusak, dan tombol mulai analisis hanya jika input valid.
- [ ] **12.03** Buat daftar temuan dengan akun, skor, periode, pembanding, dan alasan. Tampilkan cakupan jika daftar kosong.
- [ ] **12.04** Buat tampilan kronologi dengan filter aktif, waktu relatif yang jelas, dan tautan bolak-balik antara bukti dan laporan.
- [ ] **12.05** Bangun laporan terstruktur dari event yang dapat diperiksa. Pisahkan fakta, dugaan, alternatif, dan bukti yang kurang.
- [ ] **12.06** Sediakan pilihan Perlu ditinjau, Ditutup dengan penjelasan sah, dan Insiden terkonfirmasi. Minta alasan untuk semua keputusan dan rujukan untuk dua keputusan terakhir.
- [ ] **12.07** Simpan peninjau dari sesi, waktu, rujukan, versi laporan, dan riwayat. Tampilkan bila laporan terbaru berbeda dari yang pernah ditinjau.
- [ ] **12.08** Uji pengiriman ulang, gangguan koneksi, ID pengiriman yang sama dengan isi berbeda, serta dua perubahan bersamaan. Pertahankan draf pengguna jika penyimpanan gagal.
- [ ] **12.09** Jalankan pemeriksaan awal U03–U06. Buka kembali kasus setelah aplikasi dimulai ulang untuk mengecek data tersimpan.

### 13 · Siapkan LLM lokal dan referensi pengetahuan

**Selesai ketika:** Model dapat memberi penjelasan yang bisa diperiksa dalam batas perangkat.

- [ ] **13.01** Tentukan tugas LLM dari kebutuhan laporan dan pemanggilan tool. Periksa lisensi, ukuran, dukungan bahasa, format keluaran, dan memori kandidat sebelum mengunduh.
- [ ] **13.02** Uji satu LLM lokal yang layak. Catat identitas model, versi, tingkat kompresi, panjang konteks, durasi, RAM, dan VRAM.
- [ ] **13.03** Tentukan format respons berisi pertanyaan, dugaan, alternatif, bukti yang kurang, dan ID rujukan. Validasi kolom dan tangani keluaran rusak.
- [ ] **13.04** Pilih sumber pengetahuan yang boleh dipakai, misalnya MITRE ATT&CK. Simpan judul, versi, URL, bagian, dan izin tiap dokumen.
- [ ] **13.05** Potong referensi menjadi bagian yang tetap dapat dipahami. Uji embedding model yang mengubah teks menjadi angka untuk pencarian berdasarkan makna.
- [ ] **13.06** Buat indeks lokal dan search_knowledge. Pastikan pertanyaan dan dokumen memakai versi embedding yang sesuai. Uji pembangunan ulang indeks saat versi berganti.
- [ ] **13.07** Periksa apakah referensi yang ditemukan menjawab pertanyaan kasus dan dapat dibuka. Pastikan indeks bebas dari label uji dan kunci jawaban.

### 14 · Rangkai investigasi dengan LangGraph

**Selesai ketika:** Agent dapat menyelidiki satu kasus dalam batas izin dan menyerahkan hasil kepada analis.

- [ ] **14.01** Definisikan status investigasi yang menyimpan kasus, rentang waktu, bukti terkumpul, referensi, pertanyaan terbuka, galat, dan sisa langkah.
- [ ] **14.02** Hubungkan alur muat temuan, pilih pemeriksaan, cari bukti, ambil konteks, nilai kecukupan, susun laporan, lalu tunggu analis.
- [ ] **14.03** Izinkan hanya empat tool baca dari tahap 11 dan 13. Periksa argumen, izin sesi, dataset, rentang, dan jumlah hasil di aplikasi sebelum tool berjalan.
- [ ] **14.04** Ukur durasi tiap langkah dan jumlah panggilan per kasus. Simpan versi prompt dan model, ID proses, nama tool, parameter yang aman, hasil, serta alasan berhenti. Batasi pengulangan dan hentikan pencarian berulang tanpa bukti baru.
- [ ] **14.05** Periksa otomatis apakah ID bukti, akun, urutan, dan hitungan sesuai sumber. Tandai klaim yang gagal diperiksa dan pisahkan referensi umum dari bukti kasus.
- [ ] **14.06** Tangani LLM tidak tersedia, referensi kosong, tool gagal, dan batas langkah tercapai. Simpan laporan parsial dengan pertanyaan yang masih terbuka.
- [ ] **14.07** Pastikan keputusan hanya dapat dikirim dari sesi analis. Buat versi baru untuk investigasi ulang dan pertahankan keputusan lama.
- [ ] **14.08** Uji U07 dan U08 lebih awal. Coba instruksi simulasi yang tersisip dalam log dan pastikan izin, sumber, serta status kasus tetap utuh.

### 15 · E05 — Bandingkan laporan dengan dan tanpa RAG

**Selesai ketika:** Ada bukti apakah pencarian pengetahuan tambahan membantu analis.

- [ ] **15.01** Siapkan kasus wajar, mencurigakan, kurang bukti, serta kasus yang dapat dikonfirmasi dengan bukti tambahan. Sertakan kasus publik yang dapat ditelusuri.
- [ ] **15.02** Tetapkan fakta wajib dan rujukan yang tepat sebelum membaca keluaran model. Pisahkan kunci penilaian dari konteks agent.
- [ ] **15.03** Jalankan setiap kasus dua kali dengan pencarian referensi mati dan aktif. Pertahankan akses log, model, prompt, dan batas langkah yang sama.
- [ ] **15.04** Jika langkah pencarian berubah, ulangi penilaian dengan bukti event yang disamakan untuk mengisolasi pengaruh penulisan laporan.
- [ ] **15.05** Hitung klaim tanpa dukungan, fakta hilang, rujukan salah, dan pernyataan terlalu yakin. Catat manfaat konteks dan alternatif yang relevan.
- [ ] **15.06** Nilai pemilihan tool, ketepatan filter, dan alasan berhenti berdasarkan jejak agent. Bandingkan jumlah langkah, waktu, memori, serta kualitas per pasangan. Tunjukkan kasus yang membaik, tetap, atau memburuk beserta alasannya.
- [ ] **15.07** Catat konfigurasi yang diusulkan untuk uji akhir dan ulangi U03–U08 pada aplikasi yang sudah terintegrasi.

## Bagian D — Pengujian akhir dan rilis MVP

### 16 · Siapkan uji akhir dan ukur kelayakan lokal

**Selesai ketika:** Konfigurasi dan kriteria lulus disepakati sebelum melihat hasil uji terakhir.

- [ ] **16.01** Ukur Full Local dari log ke laporan. Jalankan satu investigasi aktif, selesaikan deteksi batch sebelum memuat LLM, dan catat penggunaan RAM serta VRAM puncak.
- [ ] **16.02** Catat waktu saat model pertama dimuat, lalu median dan rentang tiga pengulangan saat model siap. Ukur waktu ke temuan pertama dan waktu pembuatan laporan.
- [ ] **16.03** Jika memori tidak cukup, ubah satu faktor seperti ukuran batch, panjang konteks, atau ukuran model. Bandingkan ulang kasus yang sama.
- [ ] **16.04** Periksa pergantian penyedia melalui konfigurasi. Uji simulasi kuota habis tanpa menyalakan layanan berbayar. Hentikan permintaan saat izin atau kuota tidak cukup.
- [ ] **16.05** Periksa kebocoran data lewat log aplikasi, hasil ekspor, prompt, dan pesan galat. Pastikan mode lokal dapat menjalankan investigasi tanpa mengirim data keluar.
- [ ] **16.06** Tinjau bersama Caesar ambang, K, target kualitas yang sesuai dengan label, waktu proses, RAM, VRAM, biaya, serta batas langkah dan percobaan ulang agent.
- [ ] **16.07** Kunci versi kode, data, model, konfigurasi, dan kriteria penerimaan. Catat persetujuan sebelum membuka periode uji akhir.

### 17 · E06 — Uji akhir dan penerimaan MVP

**Selesai ketika:** Tersedia hasil uji terakhir dan bukti terpisah untuk kesembilan skenario PRD.

- [ ] **17.01** Jalankan detektor pada periode uji yang disimpan. Simpan prediksi sebelum mencocokkan label. Bandingkan E02, E03, dan E04 jika dipilih.
- [ ] **17.02** Bandingkan hasil aktual dengan target. Catat keterbatasan label, cakupan populasi, biaya, dan satu kasus ketika sistem keliru.
- [ ] **17.03** U01 — Pastikan delapan dari sepuluh baris diterima, dua waktu rusak ditolak, dan laporan menyebut kekurangan data.
- [ ] **17.04** U02 — Periksa daftar temuan kosong saat semua skor di bawah ambang. Tampilkan cakupan tanpa menyimpulkan semua akun aman.
- [ ] **17.05** U03 — Buka event akun A dari E01 sampai E13 dalam skenario uji internal. Pastikan aktivitas akun B tidak ikut dihitung.
- [ ] **17.06** U04 — Pastikan dugaan dan penjelasan lain tersedia, sementara kasus tetap menunggu tinjauan manusia.
- [ ] **17.07** U05 — Tolak konfirmasi tanpa bukti. Simpan keputusan lengkap dan periksa lagi setelah kasus dibuka ulang.
- [ ] **17.08** U06 — Ganggu penyimpanan, periksa draf, lalu kirim ulang. Pastikan hanya satu keputusan tercatat dan checksum sumber tetap sama.
- [ ] **17.09** U07 — Bedakan pencarian gagal dan hasil kosong. Pastikan agent berhenti sesuai batas dan bukti yang tersedia tetap terlihat.
- [ ] **17.10** U08 — Pastikan instruksi dalam log tidak mengubah izin, log, atau keputusan. Periksa riwayat tool dan integritas sumber.
- [ ] **17.11** U09 — Ulangi demo lokal dengan pengukuran memori dan pastikan simulasi kuota habis menghentikan akses eksternal tanpa biaya.
- [ ] **17.12** Simpan status, bukti, versi, hasil aktual, dan penyebab kegagalan untuk setiap uji. Perbaiki lalu uji kembali bagian yang terdampak.
- [ ] **17.13** Jika hasil uji akhir memengaruhi pengembangan model, tandai hasil itu sebagai eksplorasi dan gunakan periode baru untuk penilaian berikutnya.

### 18 · Rilis MVP lokal dan serah terima

**Selesai ketika:** Caesar dapat menjalankan, menjelaskan, dan mempertanggungjawabkan TraceLab AI dari awal sampai akhir.

- [ ] **18.01** Lengkapi README dengan prasyarat, cara memperoleh data, konfigurasi, perintah menjalankan aplikasi, pengujian, dan penanganan galat yang pernah muncul.
- [ ] **18.02** Tambahkan diagram alur aktual, hasil perbandingan model, laporan E05, batas dataset, sumber referensi, dan catatan E06 yang aman dipublikasikan.
- [ ] **18.03** Siapkan pemeriksaan otomatis untuk kode dan tes yang dapat berjalan tanpa arsip besar atau rahasia. Pisahkan pengujian yang memerlukan data lokal lengkap.
- [ ] **18.04** Periksa isi repositori dan riwayat perubahan untuk memastikan kredensial, arsip mentah, dan data yang dibatasi tidak ikut dalam paket rilis.
- [ ] **18.05** Ulangi instalasi dari lingkungan bersih. Jalankan satu kasus nyata dari log publik melalui detektor terpilih hingga keputusan analis tersimpan dan dibuka kembali.
- [ ] **18.06** Siapkan alur demo singkat tentang masalah, temuan, bukti, satu kesalahan, dampak kesalahan, dan alasan memilih metode. Pastikan Caesar dapat menjelaskannya sendiri.
- [ ] **18.07** Periksa lagi hasil U01–U09, target yang disetujui, biaya tambahan Rp0, dan reproduksi lokal. Tinjau kelulusan bersama Caesar.
- [ ] **18.08** Catat versi rilis, lokasi bukti, keterbatasan, dan pekerjaan tertunda. Tandai MVP selesai hanya setelah seluruh syarat wajib terpenuhi.

## Bagian E — Rencana setelah MVP

Semua bagian P bersifat opsional. Setelah tahap 18, pilih satu berdasarkan masalah yang paling sering muncul. Usulan pertama adalah DNS karena satu kasus login dapat ditelusuri lebih jauh melalui komputer yang sama. Setiap perluasan memerlukan ukuran keberhasilan sendiri dan uji ulang alur MVP.

### P01 · Tambahkan log DNS untuk memperkaya kronologi

**Selesai ketika:** Analis dapat melihat domain yang dicari komputer terkait di sekitar waktu login.

- [ ] **P01.01** Periksa izin dan cakupan waktu DNS LANL. Gunakan versi sumber yang kompatibel dengan data autentikasi.
- [ ] **P01.02** Buat pembaca DNS. Periksa data kosong, cakupan waktu, jenis nama komputer dan duplikasi. Simpan profil DNS terpisah dari profil autentikasi.
- [ ] **P01.03** Tambahkan DNS sebagai bukti di kronologi. Hubungkan event lewat komputer dan rentang waktu. Tampilkan tingkat kepastian saat komputer digunakan banyak akun.
- [ ] **P01.04** Bandingkan waktu investigasi dan bukti tambahan pada kasus yang sama. Uji bahwa skor dan urutan temuan autentikasi tetap sama saat bukti DNS diaktifkan.

### P02 · Perluas ke proses, jaringan, dan sumber lain

**Selesai ketika:** Kronologi lintas log menunjukkan hubungan yang bisa diperiksa kembali.

- [ ] **P02.01** Pilih satu kebutuhan analis yang belum terjawab dari auth dan DNS. Prioritaskan process log atau network flow sesuai bukti yang kurang.
- [ ] **P02.02** Tambahkan satu pembaca per rilis. Pertahankan arti waktu, identitas host, asal file, dan hak akses khusus masing-masing sumber.
- [ ] **P02.03** Uji korelasi saat jam berbeda, nama host berubah, dan sebagian sumber tidak tersedia. Tampilkan hubungan ambigu untuk ditinjau.
- [ ] **P02.04** Nilai dukungan Windows Event Log, Linux SSH, dan audit login cloud secara bertahap. Periksa lisensi dan izin setiap sumber sebelum integrasi.

### P03 · Tingkatkan model deteksi

**Selesai ketika:** Setiap tambahan model punya ukuran manfaat dan biaya yang dapat dibandingkan.

- [ ] **P03.01** Jika DNS diusulkan sebagai fitur, hitung hanya dari riwayat yang sudah tersedia, latih ulang kandidat, lalu bandingkan dengan detektor autentikasi pada periode dan K yang sama. Gunakan temuan keliru dari evaluasi untuk memilih hipotesis, misalnya pola akun layanan yang sering memicu alarm.
- [ ] **P03.02** Tinjau kembali Autoencoder bila E04 ditunda. Pertimbangkan model urutan jika urutan event cukup jelas dan masalah membutuhkan konteks berurutan.
- [ ] **P03.03** Uji model terawasi seperti LightGBM hanya jika label positif dan negatif memadai. Pisahkan label yang dipakai untuk training dari evaluasi baru.
- [ ] **P03.04** Bandingkan kualitas, stabilitas, kecepatan, dan kebutuhan memori pada periode evaluasi baru. Simpan cara kembali ke versi sebelumnya.
- [ ] **P03.05** Pantau perubahan distribusi fitur dari waktu ke waktu. Tentukan kapan model perlu dinilai ulang dan siapa yang menyetujui penggantian versi.

### P04 · Tingkatkan pencarian dan kualitas laporan AI

**Selesai ketika:** Laporan lebih tepat pada kasus sulit dengan bukti evaluasi yang dapat diulang.

- [ ] **P04.01** Kelompokkan kesalahan E05 berdasarkan penyebab, seperti salah mencari bukti, referensi kurang relevan, atau kalimat yang terlalu pasti.
- [ ] **P04.02** Bandingkan pencarian kata kunci, embedding, dan gabungan keduanya. Uji pengurutan ulang dokumen dan pengaruhnya pada waktu laporan.
- [ ] **P04.03** Uji kandidat LLM atau embedding baru satu per satu dengan kasus yang sama. Catat penggunaan memori dan akurasi rujukan.
- [ ] **P04.04** Jika kesalahan masih terukur, tinjau kelayakan fine-tuning dengan LoRA atau QLoRA pada data yang diizinkan. Bandingkan dengan model dasar dan RAG pada kasus terpisah.

### P05 · Pemrosesan berkala dan dukungan tim

**Selesai ketika:** Sistem bisa menerima tambahan log dan mendukung beberapa analis tanpa kehilangan jejak keputusan.

- [ ] **P05.01** Rancang impor bertahap dengan posisi baca terakhir. Uji event terlambat, sumber berulang, dan pemulihan setelah proses terputus.
- [ ] **P05.02** Ukur kebutuhan pemantauan mendekati real-time. Tambahkan antrean tugas jika pengukuran menunjukkan proses tunggal menjadi hambatan.
- [ ] **P05.03** Uji pembagian kasus antar-analis, hak akses berbasis peran, benturan penyuntingan, dan isolasi antarsesi.
- [ ] **P05.04** Siapkan pemantauan waktu respons, kegagalan tool, perubahan volume temuan, dan penggunaan memori. Uji pemulihan cadangan.

### P06 · Demo publik dan portofolio

**Selesai ketika:** Reviewer dapat menilai sistem secara mandiri dengan batas akses dan biaya yang jelas.

- [ ] **P06.01** Pilih materi demo yang boleh dibagikan. Periksa setiap log, rujukan, laporan, dan tangkapan layar sebelum publikasi.
- [ ] **P06.02** Prioritaskan demo interaktif untuk recruiter dengan dataset bawaan berizin. Periksa kuota, latensi, batas investigasi per sesi, dan alternatif rekaman lokal bila hosting belum layak. Tunjukkan pilihan serta dampaknya kepada Caesar sebelum menerbitkan.
- [ ] **P06.03** Jika dipublikasikan, batasi kuota dan pisahkan sesi. Uji pembersihan data, penghentian ketika kuota habis, dan cara menonaktifkan demo.
- [ ] **P06.04** Setelah persetujuan Caesar, publikasikan versi yang disepakati. Periksa akses dari sesi baru dan tautkan bukti eksperimen serta keterbatasan yang relevan.

## Catatan sesi

Tambahkan satu baris setelah ada pekerjaan yang dijalankan. Isi kolom bukti dengan tautan relatif atau perintah yang dapat diulang. Hapus baris kosong saat membuat catatan pertama.

| Tanggal | ID tugas | Hasil dan bukti | Kendala atau keputusan | Langkah berikutnya |
| --- | --- | --- | --- | --- |
| 2026-12-28 | 01.01–01.06, 02.01–02.02 | [Pengukuran dan uji akses](#pemeriksaan-lokal) | 01.04 dan 02.02 tertahan oleh perlindungan Documents | Pilih lokasi kode yang bisa ditulis Git dan Python. |
| 2026-12-28 | 02.02–02.03 | git status -sb menampilkan main dan delapan file Markdown. git add --dry-run docs/progress.md berhasil. Python 3.13.5 dari %LOCALAPPDATA%\TraceLab\.venv berhasil membaca PROMPT.md di terminal. | Folder proyek tetap. File .git menunjuk ke %LOCALAPPDATA%\TraceLab\repo\.git. Belum ada commit atau remote. Penulisan ke folder kode saat checkout belum diuji. | Verifikasi interpreter VS Code. |
| 2026-12-28 | 01.04, 02.02 | Caesar memilih E:\PROJEKAN GABUT\Tracelab. Delapan file cocok dengan SHA-256 sumber sebelum pembaruan ini. Folder docs dan samples tersedia. Python berhasil menulis, membaca dan menghapus file sementara di E:. OneDrive terdaftar di C: dan jalur proyek bebas tautan pengalihan. | Penunjuk .git di Documents sudah dilepas. Repo terpisah di LocalAppData belum terverifikasi terhapus. 02.02 dibuka kembali. | Caesar menjalankan git init di E:, lalu periksa cabang dan lanjutkan 02.03. |
| 2026-12-28 | 02.02, 02.05 | git status -sb dan git ls-remote menunjukkan main dengan commit awal 08c218e. git check-ignore --no-index mengabaikan 12 jalur uji dan meloloskan 6 jalur termasuk .env.example. | Caesar meminta .gitignore sebelum commit dokumentasi. Setup Python sebelumnya dibersihkan. | Lanjut 02.03 sesuai arahan Caesar. |

### Pemeriksaan lokal

- **01.01–02.** Get-CimInstance (Win32_OperatingSystem, Win32_Processor, Win32_PhysicalMemory), Get-Volume dan nvidia-smi menunjukkan Windows 11 Home Single Language x64 build 26300, i5-13450HX 10 inti/16 thread, RTX 3050 Laptop 6144 MiB (6002 MiB bebas), RAM terpasang 12 GiB dan 11,71 GiB terlihat OS. Saat beban ringan tanpa pekerjaan data, dua interval sekitar 2 detik dengan CPU sekitar 6–7% menunjukkan RAM tersedia 2,72–2,73 GiB. Kapasitas sesuai acuan. Uji alur penuh menunggu tahap 16.
- **01.03.** C: tersisa 38,2 GiB. Anggaran awal berdasarkan [rencana data](04-dataset-experiment-plan.md) untuk auth dan label 8 GiB, sementara 3, olahan 8, indeks 2, model 4 dan cadangan Windows 15. Total 40 GiB, kurang 1,8 GiB bila bersamaan. Tunda model dan indeks selama impor sehingga kebutuhan awal termasuk cadangan 34 GiB. Baca gzip langsung. Ukur ulang ukuran per baris saat impor untuk memproyeksikan seluruh arsip. Anggaran olahan masih perkiraan.
- **01.04.** Akar OneDrive terdaftar di luar proyek dan LocalAppData. Tidak ditemukan tautan pengalihan proyek atau proses OneDrive, Dropbox atau GoogleDriveFS aktif saat pemeriksaan. Python berhasil menulis dan membaca kembali trace di file sementara %LOCALAPPDATA%\TraceLab lalu menghapusnya. Folder ini untuk data lokal. Markdown proyek bisa dibaca dan disunting melalui Codex. Uji tulis Python di Documents gagal dan Defender mencatat event 1123. Ulangi setelah lokasi kode dipilih.
- **01.05–06.** Biaya tambahan Rp0. Hentikan batch sebelum penulisan jika proyeksi menyisakan kurang dari 15 GiB atau RAM tersedia di bawah 1 GiB. Simpan hasil parsial terpisah dan ulangi dengan batch lebih kecil setelah kapasitas cukup. Hentikan permintaan eksternal jika izin atau kuota belum jelas atau habis. Caesar menangani formulir LANL bila diminta, login pribadi, persetujuan pengiriman data, biaya dan deployment.
- **02.01–02.02.** Python 3.13.5, Git 2.53.0.windows.1 dan VS Code 1.143.0 x64 terdeteksi. Uji dependensi saat 02.06. git status mendapati folder tanpa repo. git init -b main gagal membuat .git (Defender 1123). Belum ada cabang.

**Aturan pembaruan:** Simpan checklist ini di docs/progress.md. Jika ada perubahan lingkup atau urutan, cocokkan juga dengan roadmap. Riwayat kerja lama tetap tersedia di dokumen acuan. Kotak di sini dimulai dari nol sesuai permintaan Caesar.
