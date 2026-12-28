# TraceLab AI — Project Brief

*An Agentic AI Platform for Security Log Analysis, Anomaly Detection, and Automated Incident Investigation.*

**Pemilik proyek** Caesar · **Tahap** Project Preparation · **Versi** 0.1 · **Status** Draf untuk ditinjau

## 1. Ringkasan proyek

TraceLab AI membantu security analyst menentukan aktivitas login mana yang perlu diperiksa dan menjelaskan alasannya. Versi pertama (MVP) mengolah authentication log, menandai pola yang menyimpang dari kebiasaan, lalu menyusun laporan yang bisa ditelusuri hingga ke event sumber. Analis memegang keputusan akhir atas setiap kasus.

Caesar mengembangkan proyek ini secara mandiri sebagai sarana belajar dan portofolio AI Engineering. Hasil yang dituju adalah demo yang dapat diulang, disertai hasil eksperimen dan penjelasan tentang pilihan teknis, biaya, serta keterbatasannya.

## 2. Masalah dan pengguna

Satu baris log bisa menunjukkan bahwa login berhasil. Untuk menilai apakah login itu perlu diperiksa, analis perlu melihat kejadian sebelumnya, kebiasaan akun, dan bukti lain yang tersedia. Jika sistem hanya memberi skor, analis masih harus mencari sendiri alasan di balik peringatan tersebut.

| Pengguna | Pertanyaan yang perlu dijawab |
| --- | --- |
| Security analyst | Apa yang berubah, event mana yang mendukung dugaan saya, dan apa yang masih perlu diperiksa? |
| Caesar sebagai pengembang | Bagaimana data memengaruhi hasil deteksi dan bagaimana saya menguji kesimpulan agent? |
| Recruiter atau reviewer teknis | Bisakah saya mengikuti satu kasus dari log mentah hingga laporan dan menilai kualitas hasilnya? |

Kebutuhan analis di atas merupakan asumsi awal untuk desain. Evaluasi menggunakan data publik atau simulasi yang sah. Proyek ini tidak melibatkan wawancara, observasi lapangan, atau data internal perusahaan.

## 3. Contoh investigasi

Misalkan data simulasi mencatat 12 login gagal pada akun yang sama dalam lima menit, lalu satu login berhasil dari sumber yang jarang digunakan akun tersebut. Angka ini hanya ilustrasi. Ambang deteksi akan ditentukan melalui eksperimen.

| Penilaian | Dasar penilaian dan tindak lanjut |
| --- | --- |
| Anomali | Frekuensi kegagalan menyimpang dari riwayat akun. Sistem menampilkan pola pembanding dan event terkait. |
| Aktivitas mencurigakan | Urutan gagal lalu berhasil dari sumber yang jarang terlihat memberi alasan untuk menyelidiki akses tanpa izin. Analis juga perlu mempertimbangkan kemungkinan pengguna salah memasukkan kata sandi. |
| Insiden terkonfirmasi | Analis memverifikasi bukti tambahan, misalnya catatan investigasi dalam skenario uji yang membuktikan akses tanpa izin. Analis mencatat dasar konfirmasi. |

Jika hanya log tadi yang tersedia, laporan menyatakan bahwa akses tanpa izin masih berupa dugaan. Jika pemeriksaan menemukan penjelasan yang sah, analis dapat menutup kasus dengan mencatat alasannya. Ketika bukti kurang, kasus tetap terbuka untuk ditinjau.

## 4. Batas MVP

**Termasuk dalam MVP**

- Membaca satu format authentication log yang dipilih, memeriksa kualitas data, dan menyeragamkan waktu serta identitas event.
- Menghitung fitur perilaku, misalnya jumlah login gagal per akun dalam rentang waktu tertentu, lalu memberi skor anomali dengan model yang dilatih sendiri.
- Menyediakan pencarian event secara read-only berdasarkan akun, waktu, dan atribut lain yang tersedia dalam dataset.
- Menampilkan temuan, kronologi, referensi event, konteks pengetahuan, kemungkinan penjelasan lain, dan bukti yang masih kurang dalam satu laporan.
- Memberi analis kesempatan untuk memeriksa laporan dan mencatat keputusan beserta alasannya secara terpisah dari log sumber.

**Di luar MVP**

Korelasi lintas jenis log, pemantauan produksi secara real-time, pemblokiran IP, penonaktifan akun, dan respons otomatis berada di luar cakupan awal. Fine-tuning dan deployment publik menunggu evaluasi manfaat, biaya, serta kesiapan demo.

## 5. Alur kerja dan peran AI

**Log autentikasi → Validasi data → Deteksi anomali → Investigasi → Laporan → Tinjauan analis**

1. Sistem memeriksa kelengkapan kolom dan format waktu. Baris bermasalah dicatat agar analis mengetahui bagian data yang hilang.
2. Model deteksi membandingkan perilaku dengan pola yang dipelajari dari data latih. Sistem mengaitkan skor dengan rentang waktu dan event asal.
3. AI Investigation Agent memilih pencarian yang relevan, misalnya memeriksa login sebelum dan sesudah temuan. Agent hanya dapat membaca data yang diizinkan.
4. Agent mencari referensi yang relevan, menyusun kronologi, dan memisahkan fakta dari dugaan. Jika pencarian gagal atau batas langkah tercapai, laporan mencatat keterbatasan itu.
5. Analis membuka event yang dirujuk, memeriksa penjelasan alternatif, lalu memutuskan apakah kasus dapat ditutup, perlu ditinjau lagi, atau dapat dikonfirmasi.

| Komponen | Tanggung jawab |
| --- | --- |
| Model deteksi anomali | Model ML atau Deep Learning yang dilatih Caesar bersama AI untuk menemukan penyimpangan perilaku. |
| Pretrained LLM | Menafsirkan pertanyaan, memilih tool yang diizinkan, dan menyusun laporan berdasarkan hasil pencarian. |
| Pretrained embedding model | Mengubah pertanyaan dan potongan referensi menjadi vektor agar sistem bisa mencari teks dengan makna serupa. |
| RAG | Mengambil referensi dari basis pengetahuan, misalnya MITRE ATT&CK, untuk membantu LLM menjelaskan pola. Bukti kejadian tetap berasal dari data kasus. |
| LangGraph | Mengatur urutan kerja agent, menyimpan status investigasi, membatasi pengulangan, dan mengarahkan hasil ke analis. |
| Database dan tools | Menyimpan data serta menyediakan pencarian yang hasilnya bisa diperiksa kembali melalui ID event. |

## 6. Kriteria keberhasilan MVP

Tabel berikut mengusulkan cara menerima hasil MVP. Target angka untuk performa model, waktu proses, dan penggunaan memori akan ditetapkan sebelum pengujian akhir setelah profil dataset dan kemampuan perangkat diketahui.

| Aspek | Bukti yang harus tersedia saat peninjauan |
| --- | --- |
| Data | Contoh event dapat ditelusuri dari laporan ke sumber. Jumlah baris yang diterima dan ditolak sesuai dengan total input. |
| Deteksi | Model dibandingkan dengan aturan sederhana pada data uji yang sama. Jika label memadai, laporkan precision, recall, dan jumlah alarm keliru. Jika label terbatas, laporkan hasil tinjauan sampel beserta batasnya. |
| Investigasi | Uji mencakup aktivitas wajar, aktivitas mencurigakan, dan bukti yang tidak lengkap. Setiap klaim faktual tentang kasus memiliki rujukan event yang sesuai. |
| Kendali analis | Uji menunjukkan bahwa agent tidak dapat mengubah log atau menetapkan insiden terkonfirmasi sendiri. Percobaan menjalankan instruksi yang tersisip dalam log harus ditolak. |
| Demo dan pemahaman | Caesar dapat mengulang satu kasus dari awal, menjelaskan alasan model menandainya, menunjukkan satu kesalahan sistem, dan menjelaskan dampaknya. |

Precision mengukur berapa banyak temuan yang benar dari seluruh temuan yang ditandai. Recall mengukur berapa banyak kasus berlabel positif yang berhasil ditemukan. Definisi label positif harus dicatat agar pembaca tahu apa yang diukur. Kesimpulan evaluasi hanya berlaku pada dataset dan skenario yang diuji.

## 7. Batas sumber daya dan cara menjalankan sistem

Target biaya tambahan adalah **Rp0**. Perangkat utama menggunakan Intel Core i5 generasi ke-13 HX, RTX 3050 dengan VRAM 6 GB, dan RAM 12 GB. Satu codebase modular harus memungkinkan pergantian penyedia model dan penyimpanan melalui konfigurasi.

| Mode | Penggunaan yang dituju |
| --- | --- |
| Full Local | Menjalankan alur lengkap di laptop dengan sampel data dan model yang muat di memori. |
| Hybrid Development | Menjalankan sebagian komponen di laptop dan menggunakan layanan eksternal sesuai kuota yang tersedia. Data yang dikirim harus aman untuk dibagikan. |
| Public Demo | Memberi recruiter akses ke skenario terbatas dengan data yang boleh dipublikasikan dan batas penggunaan yang jelas. |

Colab atau Kaggle dapat dipertimbangkan untuk eksperimen berat. Penggunaan AWS bergantung pada jenis akun, kredit, dan estimasi biaya. Aktivasi resource berbayar memerlukan persetujuan Caesar.

## 8. Keputusan yang masih terbuka

Arah yang sudah ditetapkan mencakup fokus authentication log, investigasi read-only, tiga peran model, RAG, LangGraph untuk alur agent, dan keputusan akhir oleh manusia. Pilihan berikut masih perlu diuji.

| Keputusan | Dasar pemilihan |
| --- | --- |
| Dataset utama | Bandingkan kandidat seperti LANL, CERT, dan Splunk BOTS berdasarkan jenis event, ukuran, lisensi, hak publikasi ulang, kualitas label, dan kelengkapan waktu. Pisahkan data latih dan uji secara kronologis untuk mencegah informasi masa depan masuk ke pelatihan. |
| Model deteksi | Mulai dengan aturan sederhana sebagai pembanding. Uji Isolation Forest dan pertimbangkan Autoencoder jika perbandingan layak dari sisi data dan komputasi. |
| LLM dan retrieval | Bandingkan kualitas rujukan, waktu respons, kebutuhan memori, dan biaya. Uji manfaat RAG terhadap LLM dasar sebelum mempertimbangkan fine-tuning. |
| Aplikasi dan infrastruktur | Evaluasi kandidat seperti FastAPI, PostgreSQL dengan pgvector, dan Next.js berdasarkan kebutuhan demo, kemudahan perawatan, dan beban perangkat. |

Risiko utama adalah terlalu banyak alarm keliru, laporan yang melebih-lebihkan bukti, dan kehabisan memori saat beberapa model aktif. Catat contoh kesalahan, periksa rujukan terhadap log asli, serta ukur beban setiap komponen sebelum menjalankan semuanya sekaligus.

## 9. Cara kerja dan tahapan proyek

Alokasi belajar Caesar adalah **50% AI Engineering, 30% Machine Learning Engineering, dan 20% Software Engineering serta DevOps**. AI berperan sebagai mentor dan coding agent utama untuk riset, desain, implementasi, pengujian, debugging, dan evaluasi. Caesar menyiapkan akses, meninjau keputusan penting, dan mempelajari bagian kode yang menentukan hasil.

Pada akhir setiap tahap, AI menjelaskan tujuan, alasan pemilihan metode, hubungan antarbagian, kode yang perlu dipahami, serta hasil dan keterbatasannya. Caesar meninjau hasil sebelum menyetujui keputusan berikutnya.

| Tahap | Hasil dan syarat untuk melanjutkan |
| --- | --- |
| Persiapan | Caesar menyetujui tujuan, batas MVP, dan peran analis dalam Project Brief. PRD kemudian merinci skenario pengguna dan kriteria penerimaan. |
| Riset data dan desain | Dataset & Experiment Plan mencatat kelayakan data dan metode evaluasi. Technical Design Document menjelaskan bagaimana komponen akan bekerja dalam batas perangkat dan biaya. |
| Perencanaan implementasi | Development Roadmap mengurutkan pekerjaan berdasarkan dependensi. AGENTS.md mencatat aturan kerja dan keputusan yang perlu diikuti lintas sesi. |
| Implementasi dan evaluasi | Alur dari log ke laporan dapat dijalankan ulang. README dan catatan eksperimen memuat cara menjalankan demo, hasil pengujian, serta contoh kegagalan. |

**Keputusan terdekat** adalah menyepakati bahwa MVP selesai ketika analis dapat menelusuri satu temuan hingga ke event sumber, menilai kecukupan bukti, dan mencatat keputusan dengan alasan yang jelas. Kriteria pada bagian 6 menjadi dasar penyusunan PRD.
