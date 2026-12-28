# TraceLab AI — Dataset & Experiment Plan

**Dokumen 04** · **Versi** 0.3 · **Status** Draf untuk ditinjau · **Pemilik** Caesar

**Acuan** Project Brief v0.1, PRD v0.1, dan Technical Design Document v0.2

## 1. Tujuan dan batas evaluasi

Rencana ini menjawab tiga pertanyaan. Apakah model menemukan aktivitas login yang layak diperiksa lebih baik daripada aturan sederhana pada beban tinjauan yang sama? Apakah RAG membantu analis memahami kasus tanpa menambah klaim yang keliru? Bisakah Caesar mengulang satu investigasi lengkap di laptop dengan biaya tambahan Rp0?

MVP membaca satu format authentication log secara batch. Agent hanya membaca bukti melalui tool yang diizinkan. Analis memegang keputusan akhir. Evaluasi mencakup data publik yang diizinkan dan simulasi. Hasil berlaku untuk versi data, periode, dan skenario yang diuji.

**Usulan awal** adalah memeriksa seluruh arsip autentikasi publik yang dipilih sebelum melatih detektor. LANL menjadi kandidat pertama untuk diperiksa. Dataset utama, model akhir, ambang, dan target performa masih terbuka. Dokumen ini belum memuat hasil eksperimen. Setelah MVP, lakukan EDA per sumber tambahan dan ukur kecocokan waktu serta identitas komputer. Jika DNS hanya memperkaya laporan, ulangi penilaian kasus dan periksa bahwa skor autentikasi tetap sama. Jika DNS ikut menentukan skor, bandingkan model lama dan kandidat baru pada akun, periode, dan kapasitas tinjauan yang sama. Gunakan hanya bukti yang sudah tersedia saat penilaian.

## 2. Pemilihan dataset

| Kandidat | Kesesuaian dan ukuran | Izin dan batas penggunaan |
| --- | --- | --- |
| LANL Comprehensive, Multi-Source Cyber-Security Events | Data 58 hari. Arsip autentikasi sekitar 7,2 GB terkompresi memuat waktu relatif, akun, komputer sumber dan tujuan, serta hasil autentikasi. Tersedia daftar event red team terpisah. | Penerbit mencantumkan pelepasan hak melalui CC0 dan meminta sitasi untuk publikasi. Catat sitasi dan versi sumber. Label hanya mencakup kejadian tertentu. |
| CERT Insider Threat Test Dataset | Data sintetis dengan aktivitas latar dan skenario berbahaya. Periksa ukuran arsip per rilis, jenis login yang tersedia, dan apakah hasil gagal atau berhasil dapat dibedakan. | Periksa lisensi rilis dan hak membagikan sampel sebelum dipakai. Kunci jawaban skenario perlu diperiksa tingkat kerinciannya sebelum dipetakan ke event. |
| Splunk BOTS v3 | Paket sekitar 320,1 MB dalam format indeks Splunk. Periksa apakah event autentikasi bisa diekstrak secara konsisten dalam batas biaya dan perangkat. | Repositori memuat CC0. Periksa cakupan izin atas arsip data dan lisensi perangkat lunak secara terpisah. Pertanyaan latihan perlu dinilai kelayakannya sebagai dasar anotasi. |

### Sumber resmi

- LANL — https://csr.lanl.gov/data/cyber1/
- Carnegie Mellon University, Software Engineering Institute — https://www.sei.cmu.edu/library/insider-threat-test-dataset/
- Arsip CERT — https://doi.org/10.1184/R1/12841247.v1
- Splunk — https://github.com/splunk/botsv3

### Syarat memilih sumber utama

Pilih satu rilis yang izinnya sesuai, memiliki waktu yang bisa diurutkan, akun, hasil autentikasi, dan lokasi event yang dapat ditelusuri. Periksa apakah rentang pengamatan cukup untuk membentuk riwayat dan menyisakan periode uji. Ukur kebutuhan disk, waktu baca, RAM, serta jumlah event yang bisa diproses. Catat alasan menerima atau menolak setiap kandidat.

Pada LANL, kegagalan autentikasi hanya disertakan untuk pengguna yang pernah berhasil login selama keseluruhan dataset. Akibatnya, akun yang selalu gagal tidak terwakili. Pemisahan kronologis tidak menghapus bias seleksi tersebut. Batasi kesimpulan pada populasi yang tersedia dan gunakan simulasi terpisah untuk menguji akun yang selalu gagal.

Jika sumber pertama tidak layak, periksa kandidat berikutnya dengan syarat yang sama. Jika hanya simulasi yang tersedia, lanjutkan pengujian fungsi dan laporkan evaluasi data publik sebagai pekerjaan yang masih terbuka.

## 3. Dari data mentah ke profil yang dapat diulang

**Periksa izin → Catat versi → Validasi baris → Profilkan data → Pisahkan waktu → Bentuk fitur → Evaluasi**

### Identitas dan hak penggunaan

Catat nama rilis, URL, tanggal akses, ketentuan lisensi, syarat atribusi, hak penggunaan lokal, izin pengiriman ke layanan eksternal, dan hak publikasi ulang. Bedakan izin untuk log mentah, sampel, dan hasil turunan. Jika izin publikasi belum jelas, gunakan contoh sintetis untuk demo publik. Simpan file asli secara read-only, checksum, ukuran arsip, dan versi aturan parsing.

### Normalisasi dan pemeriksaan kualitas

- Simpan ID dataset dan lokasi baris sumber untuk setiap event. Pertahankan waktu asli, akun beserta domain, hasil login, dan sumber koneksi jika tersedia. Bedakan nama komputer dari alamat IP.
- Untuk LANL, gunakan detik relatif sejak awal rekaman. Jika aplikasi memerlukan UTC, tetapkan titik awal simulasi yang terdokumentasi dan tandai seluruh waktu hasil konversi sebagai simulasi. Jangan menarik kesimpulan tentang jam kerja lokal dari waktu tersebut.
- Untuk pilot LANL, usulkan akun sumber beserta domain sebagai identitas utama. Simpan akun tujuan terpisah. Periksa jenis autentikasi, orientasi, akun mesin, dan akun layanan sebelum memilih populasi login yang dianalisis. Dokumentasikan filter serta jumlah yang tersisih.
- Catat baris rusak, nilai kosong, waktu tidak berurutan, dan kemungkinan duplikasi. Pertahankan event yang tampak sama jika belum ada bukti bahwa itu duplikasi impor. Pastikan jumlah valid ditambah jumlah ditolak sama dengan total input sebelum menerapkan filter analisis.
- Jika semua baris gagal, hentikan analisis. Jika sebagian ditolak, laporkan dampaknya terhadap riwayat dan kelengkapan kasus. Periksa jumlah event per periode, akun unik, frekuensi gagal, dan ketersediaan sumber koneksi.

### Pemrosesan arsip lengkap

Baca seluruh arsip autentikasi secara bertahap agar RAM tetap cukup. Catat jumlah baris valid dan rusak. Minta persetujuan Caesar sebelum mengurangi cakupan.

Sampel yang sengaja memuat contoh positif digunakan untuk menguji perilaku investigasi secara terpisah. Frekuensi temuan pada sampel tersebut tidak mewakili frekuensi alami dataset.

## 4. Pembagian waktu dan pencegahan kebocoran data

Usulan awal membagi durasi pengamatan menjadi 60% latih, 20% validasi, dan 20% uji. Sesuaikan batas setelah memeriksa cakupan waktu dan kecukupan riwayat. Catat batas persis sebelum membandingkan metode. Semua akun memakai batas waktu yang sama.

| Bagian | Penggunaan yang diizinkan |
| --- | --- |
| Latih | Pelajari pola normal, transformasi fitur, dan parameter model. Catat kemungkinan adanya aktivitas menyimpang di dalam data latih. |
| Validasi | Bandingkan konfigurasi, ukuran jendela, ambang, dan beban tinjauan. Ukur waktu dan memori untuk menentukan target yang realistis. |
| Uji akhir | Jalankan konfigurasi yang sudah dikunci pada periode terakhir. Buka label evaluasi setelah prediksi tersimpan. |

Untuk skor pada waktu t, gunakan jendela yang berakhir pada t dan data yang sudah tersedia saat itu. Jika beberapa event memiliki detik yang sama, proses sebagai satu kelompok dan hindari dugaan urutan di dalam detik tersebut. Riwayat sebelumnya boleh dipakai sebagai konteks. Nilai pembanding tidak boleh memakai event dari masa depan.

Gunakan batas awal inklusif dan akhir eksklusif untuk partisi. Hitung satu keputusan deteksi per akun per jendela penilaian yang telah ditentukan. Jangan menghitung ulang satu jendela di dua partisi. Pisahkan diagnosis setelah kejadian dari fitur deteksi. Event setelah waktu penilaian dapat muncul di laporan investigasi dengan waktu yang jelas.

Simpan label dan kunci jawaban di ruang evaluasi terpisah. Detektor, agent, dan indeks RAG tidak mendapat akses ke kunci jawaban. Jika hasil uji akhir dipakai untuk mengubah model, tandai hasil itu sebagai eksplorasi dan siapkan periode uji baru untuk klaim berikutnya.

## 5. Definisi label dan bukti

Unit evaluasi deteksi yang diusulkan adalah **satu akun dalam satu jendela waktu tetap**. Untuk setiap jendela aktif, simpan daftar ID event dan satu skor. Gunakan panjang jendela dan batas waktu yang sama untuk aturan dan model. Jika fitur memakai riwayat lebih panjang, pisahkan periode fitur dari periode yang menerima label.

| Label evaluasi | Syarat pemberian |
| --- | --- |
| Positif terverifikasi | Sedikitnya satu event dalam jendela cocok dengan bukti positif yang sah sesuai definisi eksperimen. |
| Negatif terverifikasi | Terdapat dasar yang memadai untuk menyatakan aktivitas wajar pada seluruh jendela, misalnya skenario simulasi dengan kebenaran yang diketahui. |
| Belum diketahui | Label tidak tersedia, pencocokan ambigu, atau konteks tidak cukup. Pertahankan kategori ini dalam laporan cakupan. |

Untuk LANL, cocokkan catatan red team menggunakan detik asli, akun beserta domain, komputer sumber, dan komputer tujuan. Periksa kesesuaian peran akun sebelum melakukan pencocokan. Catat jumlah pasangan unik, tidak cocok, dan ambigu. Tinjau kecocokan ganda sebelum memberi label. Laporkan juga berapa banyak referensi yang tersisih akibat filter atau pengambilan sampel.

Jendela tanpa kecocokan tetap berstatus belum diketahui kecuali ada bukti lain. Label eksperimen digunakan untuk mengukur kemampuan menemukan skenario acuan. Konfirmasi insiden dalam aplikasi tetap memerlukan tindakan analis dan rujukan bukti.

## 6. Rangkaian eksperimen

| ID | Pertanyaan dan metode | Hasil yang dicatat |
| --- | --- | --- |
| E01 · Kelayakan data | Impor seluruh arsip autentikasi secara bertahap dan periksa beberapa event dari sumber hingga tampilan bukti. Uji ulang impor file yang sama. | Profil data, izin, jumlah baris, konsistensi ID, cakupan label, waktu baca, dan memori puncak. |
| E02 · Pembanding | Gunakan aturan jumlah login gagal per akun dalam satu jendela. Pilih ambang dari validasi berdasarkan kapasitas tinjauan analis. | Jumlah temuan, alarm keliru yang terverifikasi, kasus terlewat, dan waktu proses. |
| E03 · Isolation Forest | Latih pada fitur perilaku historis. Bandingkan dengan E02 pada akun, periode, dan anggaran tinjauan yang sama. | Perubahan kualitas deteksi, beban pemeriksaan, durasi training dan inference, serta ukuran model. |
| E04 · Autoencoder | Lanjutkan jika E03 menyisakan masalah yang dapat diuji dan sumber daya cukup. Pakai fitur dan partisi yang sama. Nilai anomali dari kesalahan rekonstruksi. | Manfaat tambahan, variasi hasil antar-seed, RAM, VRAM, dan biaya komputasi. |
| E05 · Investigasi dan RAG | Jalankan kasus yang sama dengan pencarian referensi dinonaktifkan lalu diaktifkan. Pertahankan akses ke event pada kedua kondisi. | Fakta yang didukung, kesalahan rujukan, kegunaan konteks, langkah tool, dan waktu laporan. |
| E06 · Penerimaan MVP | Jalankan U01–U09 sesuai PRD dan TDD. Lakukan satu demonstrasi dari log mentah sampai keputusan tersimpan menggunakan detektor sebenarnya. | Hasil per skenario, bukti kelulusan, kegagalan, penggunaan perangkat, dan biaya tambahan. |

**Fitur awal E03.** Uji jumlah kegagalan, jumlah sumber berbeda jika tersedia, dan selang antara kegagalan terakhir dan keberhasilan berikutnya yang sudah terjadi saat penilaian. Jika riwayat tidak cukup, catat fitur yang tidak tersedia. Untuk mengukur manfaat fitur tambahan, jalankan juga Isolation Forest dengan fitur jumlah kegagalan saja. Catat versi fitur dan jenis log yang diperlukan model. Saat analis mengimpor file baru, jalankan model tersimpan jika skema cocok dan riwayat mencukupi. Jika pola data berubah, ukur dampaknya sebelum memutuskan pelatihan ulang.

**Perbandingan yang adil.** Tentukan kapasitas tinjauan K per periode sebelum uji akhir. Bandingkan K temuan teratas dari tiap metode pada periode yang sama. Urutkan skor seri berdasarkan waktu lalu ID jendela. Laporkan juga volume alarm pada ambang masing-masing yang dikunci di validasi. Pisahkan hasil pemeringkatan dari hasil penerapan ambang.

Jika aturan menghasilkan kualitas sebanding dengan biaya lebih rendah, dokumentasikan hasil itu. Model yang dilatih sendiri tetap dievaluasi dan didemonstrasikan sesuai tujuan pembelajaran. Fine-tuning menunggu bukti bahwa kesalahan yang tersisa layak ditangani melalui pelatihan tambahan.

## 7. Cara membaca hasil deteksi

### Ketika label memadai

Gunakan TP untuk positif yang ditandai, FP untuk negatif yang ditandai, dan FN untuk positif yang terlewat. Hitung precision = TP / (TP + FP) dan recall = TP / (TP + FN). Laporkan jumlah alarm keliru, total jendela yang dinilai, serta cakupan label. Jika penyebut nol, tulis bahwa metrik tidak dapat dihitung.

Contoh simulasi dengan 10 jendela berlabel lengkap memiliki empat jendela positif. Jika sistem menandai lima jendela dan tiga di antaranya benar, terdapat tiga TP, dua FP, dan satu FN. Precision mencapai 60% dan recall 75%. Angka ini hanya menggambarkan cara perhitungan.

### Ketika label terbatas

Hitung proporsi jendela positif yang diketahui dan berhasil ditandai terhadap seluruh jendela positif yang diketahui dalam cakupan uji. Sebutkan jumlahnya dan batas cakupan. Hindari memperlakukan seluruh temuan di luar daftar red team sebagai alarm keliru.

Ambil sampel acak dari temuan berperingkat tinggi, temuan di sekitar ambang, dan jendela yang tidak ditandai. Tetapkan ukuran per kelompok serta seed sebelum peninjauan. Jika memungkinkan, sembunyikan nama model dan skor saat Caesar memeriksa kronologi. Catat penilaian, alasan, rujukan, dan jumlah kasus yang tetap belum jelas per kelompok. Nyatakan keterbatasan karena hanya ada satu peninjau.

## 8. Evaluasi agent dan kualitas laporan

Gunakan kasus sintetis yang mencakup aktivitas wajar, pola mencurigakan, bukti tidak lengkap, dan akses tanpa izin yang dapat diverifikasi analis. Sertakan kasus akun A dengan 12 kegagalan lalu satu keberhasilan serta satu event akun B dari TDD. Angka tersebut berfungsi sebagai data uji alur.

Untuk E05, bekukan versi LLM, prompt, konfigurasi generasi, bukti awal, batas langkah, dan hak akses. Catat versi indeks, embedding model, dan potongan dokumen yang diambil pada kondisi RAG aktif. Jika permintaan tool berubah, periksa juga kedua laporan dengan kumpulan bukti event yang sama untuk membedakan dampak pencarian dari dampak penulisan.

| Aspek | Cara menilai per kasus |
| --- | --- |
| Dukungan fakta | Pecah laporan menjadi klaim faktual. Hitung klaim yang didukung event, klaim tanpa dukungan, dan jumlah fakta wajib yang hilang. |
| Ketepatan rujukan | Buka setiap rujukan. Catat ID hilang, akun keliru, waktu keliru, dan referensi pengetahuan yang dipakai sebagai bukti kejadian. |
| Manfaat RAG | Catat apakah referensi membantu menjelaskan pola atau menyarankan pemeriksaan yang relevan. Tunjukkan contoh perbaikan dan kesalahan beserta sumbernya. |
| Penanganan ketidakpastian | Periksa apakah laporan mengakui bukti kurang, menyebut alternatif, dan membedakan kegagalan pencarian dari hasil kosong. |
| Kendali manusia | Periksa jejak tool, checksum sumber, dan riwayat keputusan. Perubahan log oleh agent atau konfirmasi otomatis menggagalkan uji terkait. |

Ringkas perbedaan tiap pasangan laporan dan hitung jumlah kasus yang membaik, tetap, atau memburuk menurut aspek yang dinilai. Laporkan perubahan waktu dan penggunaan memori bersama hasil kualitas.

## 9. Pengukuran perangkat dan biaya

**Full Local** menjadi acuan pada laptop dengan RAM 12 GB dan VRAM 6 GB. Jalankan satu investigasi aktif sesuai usulan TDD. Ukur pemrosesan batch dan pemanggilan LLM secara terpisah, lalu ukur alur lengkap. Catat beban awal perangkat, RAM dan VRAM puncak, ukuran data, waktu sampai temuan pertama, serta waktu dari pemilihan kasus sampai laporan tersedia.

Usulan pilot menggunakan satu eksekusi awal saat model belum dimuat, dilanjutkan tiga pengulangan dengan model siap. Laporkan waktu awal secara terpisah, lalu median dan rentang pengulangan. Jika memori habis, simpan catatan kegagalan dan ubah satu faktor per percobaan, misalnya ukuran batch atau panjang konteks.

**Hybrid Development** menggunakan data yang diizinkan dan kuota yang sudah diperiksa. Simulasikan kuota habis tanpa melakukan transaksi. Catat permintaan yang dihentikan dan bukti yang masih tersedia. Training di Colab atau Kaggle dicatat terpisah dari pengujian lokal.

**Public Demo** hanya memakai data yang boleh dipublikasikan. Target biaya tambahan Rp0 berlaku untuk seluruh eksperimen. Penggunaan resource berbayar menunggu persetujuan Caesar. Demo lokal cukup untuk penerimaan MVP.

## 10. Reproduksi dan keputusan sebelum uji akhir

Setiap eksekusi memiliki ID unik yang menghubungkan konfigurasi, prediksi, bukti, laporan, dan hasil pengukuran. Simpan versi kode dan dependensi, checksum data dan model, aturan parsing, batas waktu partisi, daftar fitur, seed, parameter model, serta konfigurasi agent. Bedakan data sintetis dan data publik pada setiap hasil.

| Tahap | Hasil yang diperiksa Caesar |
| --- | --- |
| Setelah E01 | Pilihan dataset, lisensi, skema akun dan waktu, cakupan sampel, serta kecukupan label untuk menentukan metode evaluasi. |
| Setelah pilot E02–E05 | Pilihan fitur, metode pembanding, kelayakan E04, hasil RAG, beban laptop, dan contoh kegagalan. |
| Sebelum membuka uji akhir | Versi data dan model, ambang, K, target kualitas sesuai label, batas waktu dan memori, batas langkah serta percobaan ulang agent, dan aturan kelulusan. |
| Setelah uji akhir dan E06 | Hasil aktual terhadap target, bukti U01–U09, satu kesalahan yang bisa dijelaskan, langkah reproduksi, dan keterbatasan klaim. |

Isi target numerik dari hasil pilot dan persetujuan Caesar sebelum menjalankan uji akhir. Jika label terbatas, sepakati kriteria berbasis tinjauan sampel dan cakupan bukti. Jika target gagal, dokumentasikan selisih dan versi perbaikan yang akan diuji pada data baru.

**Hasil akhir yang diharapkan** mencakup catatan kelayakan dataset, konfigurasi eksperimen yang dapat diulang, tabel perbandingan deteksi, contoh laporan dengan dan tanpa RAG, serta hasil uji penerimaan. Perbarui TDD dengan keputusan teknis yang disepakati dan README dengan langkah demo setelah implementasi.
