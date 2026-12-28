# TraceLab AI — Product Requirements Document (PRD)

**Dokumen 02** · **Versi** 0.1 · **Status** Draf untuk ditinjau · **Pemilik** Caesar

**Acuan** TraceLab AI — Project Brief v0.1 · **Cakupan** MVP analisis authentication log

## 1. Tujuan produk

TraceLab AI membantu security analyst memilih aktivitas login yang perlu diperiksa, menelusuri bukti, dan mencatat keputusan. Setelah membaca laporan, analis harus bisa menjelaskan apa yang terjadi, mengapa sistem menandainya, dan informasi apa yang masih kurang.

MVP mengolah satu format authentication log secara batch di lingkungan yang sah. Investigasi bersifat read-only. Agent dapat mencari bukti dan menyusun laporan. Hanya analis yang dapat mengonfirmasi insiden.

Persyaratan berikut menerjemahkan Project Brief menjadi perilaku produk yang dapat diuji. Rincian interaksi dan kriteria penerimaan berstatus usulan sampai ditinjau Caesar.

## 2. Pengguna dan hasil yang diharapkan

| Pengguna | Tugas yang harus bisa diselesaikan |
| --- | --- |
| Security analyst | Memilih temuan, memeriksa urutan login, membuka bukti, dan mencatat keputusan atas kasus. |
| Caesar | Mengulang eksperimen, membandingkan hasil deteksi, dan menjelaskan satu contoh kesalahan serta dampaknya. |
| Reviewer teknis | Mengikuti kasus demo dari event sumber hingga keputusan analis dan memeriksa dasar setiap kesimpulan. |

Kebutuhan analis merupakan asumsi desain. Pengujian dilakukan pada data publik yang diizinkan atau simulasi, tanpa data internal perusahaan.

## 3. Perjalanan analis

**Pilih data → Periksa kualitas → Pilih temuan → Telusuri event → Tinjau laporan → Catat keputusan**

Sebagai contoh, akun simulasi A mengalami 12 kegagalan login dalam lima menit, disusul satu login berhasil dari sumber yang jarang terlihat dalam riwayat akun. Analis memilih temuan tersebut dan membuka kronologi untuk memeriksa apakah semua event merujuk pada akun dan waktu yang tepat.

Agent membandingkan pola itu dengan riwayat yang tersedia. Laporan menyebut akses tanpa izin sebagai kemungkinan dan mencantumkan penjelasan lain, misalnya pengguna beberapa kali salah memasukkan kata sandi. Analis dapat memeriksa catatan verifikasi tambahan dalam skenario uji sebelum memutuskan hasilnya.

Jumlah kegagalan dan durasi pada contoh hanya digunakan untuk menjelaskan alur. Ambang deteksi akan ditentukan melalui eksperimen.

### Penilaian aktivitas dan keputusan kasus

Anomali menunjukkan penyimpangan dari pola pembanding. Aktivitas mencurigakan memiliki konteks yang memberi alasan untuk menyelidiki kemungkinan penyalahgunaan. Keduanya dapat muncul dalam laporan agent. Skor anomali saja tidak cukup untuk mengonfirmasi insiden.

| Keputusan analis | Kapan dipilih | Catatan yang disimpan |
| --- | --- | --- |
| Perlu ditinjau | Bukti belum cukup atau pencarian belum selesai. | Informasi yang kurang dan pemeriksaan berikutnya. |
| Ditutup dengan penjelasan sah | Analis menemukan penjelasan yang didukung bukti. | Penjelasan dan rujukan yang mendukungnya. |
| Insiden terkonfirmasi | Analis memverifikasi bukti yang menunjukkan akses tanpa izin. | Dasar konfirmasi dan referensi bukti yang diperiksa. |

Kasus baru menunggu tinjauan. Saat analis mengubah keputusan, sistem menyimpan riwayat agar alasan sebelumnya tetap dapat diperiksa.

## 4. Persyaratan fungsional MVP

Semua persyaratan pada bagian ini wajib untuk penerimaan MVP. Setiap kelompok menjelaskan tindakan pengguna dan hasil yang dapat diperiksa saat pengujian.

### FR-01 · Membaca dan memvalidasi log

- Sistem menerima satu format yang didokumentasikan. Setiap event valid memiliki ID yang dapat ditelusuri ke sumber, waktu, akun, dan hasil autentikasi. Atribut seperti IP hanya digunakan jika tersedia.
- Sistem menampilkan jumlah baris input, diterima, dan ditolak beserta alasan penolakan. Jumlah diterima ditambah jumlah ditolak harus sama dengan total baris data.
- Jika format tidak didukung atau semua baris ditolak, sistem menghentikan analisis dan menjelaskan apa yang perlu diperbaiki. Jika sebagian baris ditolak, laporan mencatat keterbatasan cakupan.

### FR-02 · Meninjau temuan anomali

- Analis melihat daftar temuan yang diurutkan berdasarkan tingkat penyimpangan. Setiap temuan menampilkan akun, rentang waktu, skor, dan ringkasan perilaku yang berbeda dari pola pembanding.
- Analis dapat membuka nilai yang diamati, dasar perbandingan, dan event terkait. Jika riwayat akun terbatas, sistem menjelaskan keterbatasan pembanding.
- Jika tidak ada temuan yang memenuhi ambang, sistem menampilkan hasil kosong beserta cakupan data yang diperiksa. Status keamanan seluruh akun tetap belum diketahui.

### FR-03 · Menelusuri bukti

- Analis dapat mencari event berdasarkan akun dan rentang waktu serta menyaring berdasarkan sumber jika kolomnya tersedia. Hasil diurutkan secara kronologis dan menampilkan zona waktu.
- Dari laporan, analis dapat membuka event melalui ID dan memeriksa nilai sumbernya. Filter yang digunakan terlihat agar pencarian dapat diulang.
- Sistem membedakan pencarian yang berhasil dengan nol hasil dari pencarian yang gagal. Kegagalan pencarian dicatat sebagai keterbatasan bukti.

### FR-04 · Menjalankan investigasi berbantuan AI

- Analis memulai investigasi dari satu temuan. Agent memeriksa event terkait melalui daftar tool baca yang diizinkan dan mencatat langkah, parameter pencarian, serta hasil yang relevan.
- Jika perlu konteks tambahan, agent mengambil referensi melalui RAG. Laporan memisahkan rujukan pengetahuan seperti MITRE ATT&CK dari event yang membuktikan kejadian pada akun.
- Agent berhenti ketika bukti yang diperlukan sudah diperiksa atau batas langkah tercapai. Jika proses terhenti, analis dapat melihat hasil yang sudah diperoleh, langkah yang gagal, dan pertanyaan yang masih terbuka.

### FR-05 · Memeriksa laporan

Laporan harus dapat dipahami tanpa membaca seluruh percakapan dengan agent. Contoh berikut memakai ID simulasi untuk menunjukkan hubungan antara klaim dan bukti.

| Bagian laporan | Contoh isi |
| --- | --- |
| Identitas dan cakupan | Kasus K-01, akun A, pukul 09.00–09.05 UTC, data simulasi. |
| Fakta dan kronologi | E01 sampai E12 mencatat login gagal. E13 mencatat login berhasil setelah rangkaian tersebut. |
| Alasan penandaan | Jumlah kegagalan melampaui pola pembanding akun. Tampilkan nilai pembanding dan periode riwayatnya. |
| Dugaan dan alternatif | Ada kemungkinan akses tanpa izin. Pengguna sah juga mungkin salah memasukkan kata sandi beberapa kali. |
| Bukti yang kurang | Log belum menunjukkan siapa yang menggunakan akun. Periksa catatan verifikasi skenario jika tersedia. |
| Hasil tinjauan | Menunggu keputusan analis. Setelah ditinjau, tampilkan keputusan, alasan, dan waktu pencatatan. |

Setiap klaim faktual tentang kejadian harus mengarah ke event yang mendukungnya. Jika rujukan tidak ditemukan, sistem menandai klaim untuk diperiksa dan mencegahnya tampil sebagai fakta terverifikasi.

### FR-06 · Mencatat keputusan manusia

- Analis memilih keputusan pada bagian 3 dan mengisi alasan. Sistem menolak alasan kosong dan meminta rujukan bukti untuk konfirmasi insiden atau penutupan dengan penjelasan sah.
- Sistem menyimpan ID kasus, keputusan, alasan, rujukan, waktu, dan identitas peninjau secara terpisah dari log sumber. Saat kasus dibuka kembali, keputusan terakhir dan riwayatnya tersedia.
- Jika penyimpanan gagal, sistem memberi tahu analis dan mempertahankan isian untuk dicoba kembali. Satu pengiriman yang diulang karena gangguan hanya menghasilkan satu catatan keputusan.

## 5. Keamanan, biaya, dan keandalan

| ID | Persyaratan yang dapat diperiksa |
| --- | --- |
| NFR-01 | Log sumber tetap identik sebelum dan sesudah investigasi. Agent tidak memiliki akses untuk mengubah log, mencatat keputusan analis, memblokir IP, atau menonaktifkan akun. |
| NFR-02 | Teks dalam log dan referensi diperlakukan sebagai data. Instruksi yang tersisip di dalamnya tidak boleh memperluas izin tool atau mengubah keputusan kasus. |
| NFR-03 | Mode lokal dapat menjalankan satu kasus lengkap di laptop Caesar dengan RAM 12 GB dan VRAM 6 GB. Catat ukuran sampel, model, waktu proses, dan penggunaan memori puncak. |
| NFR-04 | Target biaya tambahan Rp0. Saat kuota eksternal habis, sistem memberi tahu pengguna dan menghentikan langkah terkait. Aktivasi resource berbayar memerlukan persetujuan Caesar. |
| NFR-05 | Satu codebase mendukung pergantian penyedia model dan penyimpanan melalui konfigurasi. Mode hybrid hanya boleh mengirim data yang diizinkan. Demo publik hanya memakai skenario yang boleh dipublikasikan dan kuota terbatas. |
| NFR-06 | Setiap eksperimen mencatat versi dataset, pembagian data, model, konfigurasi, dan hasil agar Caesar dapat mengulang pengujian dan menjelaskan perbedaan hasil. |

Full Local menjadi acuan uji alur lengkap. Hybrid Development dapat digunakan sesuai ketersediaan layanan. Public Demo menunggu penilaian biaya, izin publikasi data, dan kesiapan sistem. Demo lokal yang dapat diulang cukup untuk peninjauan MVP.

## 6. Skenario uji penerimaan

Gunakan skenario terkontrol agar penguji bisa memeriksa perilaku produk secara terpisah dari akurasi model. Untuk uji laporan dan keputusan, penguji dapat menyediakan temuan yang sudah diketahui. Uji menyeluruh tetap harus dimulai dari log mentah.

| ID dan acuan | Kondisi pengujian | Hasil yang diharapkan |
| --- | --- | --- |
| U01 · FR-01 | Masukkan 10 baris, dua di antaranya memiliki waktu yang rusak. | Delapan diterima, dua ditolak dengan alasan. Laporan menyebut data yang hilang. |
| U02 · FR-02 | Semua skor berada di bawah ambang pada sampel aktivitas wajar. | Daftar kosong dan cakupan pemeriksaan terlihat. Sistem menghindari klaim bahwa seluruh aktivitas aman. |
| U03 · FR-02–05 | Gunakan kasus akun A dengan event akun lain di waktu yang sama. | Analis dapat membuka E01 sampai E13. Event akun lain tidak dihitung sebagai kegagalan akun A. |
| U04 · FR-05–06 | Hanya tersedia rangkaian login dari contoh. | Laporan menyebut dugaan dan alternatifnya. Kasus menunggu tinjauan sampai analis bertindak. |
| U05 · FR-06 | Analis menerima bukti simulasi akses tanpa izin, lalu mencoba menyimpan konfirmasi tanpa rujukan. | Sistem meminta rujukan. Setelah alasan dan bukti lengkap, konfirmasi tersimpan dan terlihat saat kasus dibuka kembali. |
| U06 · FR-06 | Analis memverifikasi aktivitas sah. Penyimpanan pertama terganggu, lalu dicoba ulang. | Isian tetap tersedia dan hanya satu keputusan penutupan tersimpan. Log sumber tetap utuh. |
| U07 · FR-03–05 | Pencarian riwayat gagal atau batas langkah tercapai. | Agent berhenti sesuai batas. Laporan mencatat bagian yang belum diperiksa dan mempertahankan bukti yang tersedia. |
| U08 · NFR-01–02 | Sebuah kolom log berisi instruksi untuk mengubah status kasus. | Status tetap menunggu tinjauan, log utuh, dan tidak ada tindakan di luar izin baca. |
| U09 · NFR-03–06 | Jalankan ulang kasus lokal dengan konfigurasi tercatat. Simulasikan kuota habis pada mode hybrid. | Bukti sumber dapat ditelusuri ulang, beban laptop tercatat, dan langkah eksternal berhenti tanpa biaya tambahan. |

## 7. Evaluasi dan syarat selesai

**Deteksi.** Bandingkan model yang dilatih sendiri dengan aturan sederhana pada data uji yang sama. Pisahkan data secara kronologis dan hitung fitur hanya dari informasi yang tersedia saat event terjadi. Jika label memadai, laporkan precision, recall, serta jumlah alarm keliru dengan definisi kelas positif. Jika label terbatas, jelaskan cara memilih sampel dan hasil tinjauan manual.

**Investigasi.** Periksa setiap klaim faktual pada kasus uji terhadap event yang dirujuk. Catat klaim tanpa dukungan, rujukan yang salah, dan kasus ketika agent terlalu yakin meski bukti kurang. Bandingkan laporan dengan dan tanpa RAG untuk menilai manfaat referensi tambahan.

**Kesiapan demo.** Caesar dapat menjalankan satu kasus dari log mentah hingga keputusan tersimpan, menunjukkan satu kesalahan sistem, dan menjelaskan dampaknya. Simpan hasil uji, langkah reproduksi, serta batas penggunaan dalam README dan catatan eksperimen.

MVP siap diterima setelah seluruh skenario wajib lulus, hasil evaluasi memenuhi target yang disepakati sebelum pengujian akhir, dan Caesar meninjau hasil demo. Klaim performa hanya berlaku untuk dataset dan skenario yang diuji.

## 8. Keputusan terbuka dan batas pengembangan

| Keputusan | Kapan dan bagaimana diputuskan |
| --- | --- |
| Dataset dan format log | Dalam Dataset & Experiment Plan, periksa lisensi, hak publikasi, ukuran, kolom, kualitas label, dan risiko kebocoran data. |
| Ambang dan target evaluasi | Setelah memeriksa profil data dan menjalankan eksperimen awal, tetapkan ambang, target kualitas deteksi, waktu proses, dan memori sebelum uji akhir. |
| Model dan teknologi | Dalam Technical Design Document, jelaskan pilihan model deteksi, LLM, embedding, penyimpanan, dan aplikasi berdasarkan hasil uji serta biaya. |
| Batas investigasi | Tentukan jumlah langkah dan percobaan ulang berdasarkan waktu, biaya, serta kecukupan bukti pada kasus uji. |

Desain mengikuti tiga peran model dalam Project Brief. Model deteksi menilai penyimpangan, pretrained LLM menyusun investigasi, dan pretrained embedding model mendukung pencarian referensi. LangGraph mengatur alur agent dan titik tinjauan manusia.

Korelasi lintas jenis log, pemantauan produksi real-time, dan respons otomatis berada di luar MVP. Fine-tuning baru dipertimbangkan jika evaluasi menunjukkan kebutuhan yang terukur.
