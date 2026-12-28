# TraceLab AI — Development Roadmap

**Dokumen 05** · **Versi** 0.5 · **Status** Draf · **Pemilik** Caesar

**Acuan** Project Brief v0.1, PRD v0.1, TDD v0.2, dan Dataset & Experiment Plan v0.2.

## 1. Posisi proyek dan tujuan MVP

Mulai dari pemeriksaan alat, izin, dan ketersediaan data publik. Gunakan progress.md untuk melihat tugas aktif dan bukti terbaru. Enam tahap di sini merangkum 18 tahap MVP di checklist.

MVP selesai ketika Caesar dapat mengulang satu investigasi di laptop, mulai dari log autentikasi mentah hingga keputusan analis tersimpan. Caesar juga dapat membuka bukti setiap temuan, menjelaskan satu kesalahan sistem, dan menunjukkan hasil pengujian terhadap target yang telah disepakati.

**Urutan kerja** dimulai dari persiapan perangkat dan impor log autentikasi publik, lalu EDA, perbandingan detektor, investigasi, tinjauan analis, dan demo lokal. Tinjau hasil yang dapat diulang sebelum maju.

## 2. Cara belajar dan bekerja bersama

AI menangani riset, implementasi, pengujian, dan dokumentasi. Caesar belajar lewat hasil proyek dan meninjau pilihan yang berdampak pada ruang lingkup, akses data, biaya, atau penilaian hasil.

Langsung kerjakan tugas proyek. Gunakan bahasa Indonesia sederhana dan singkat. Caesar akan bertanya saat perlu penjelasan.

**Cara kerja.** Hindari tutorial dan latihan pemanasan. Gunakan log publik untuk analisis dan simulasi untuk pengujian internal.

Alokasi belajar mengikuti Project Brief dengan 50% AI Engineering, 30% Machine Learning Engineering, dan 20% Software Engineering serta DevOps. Gunakan proporsi ini untuk meninjau keseimbangan seluruh proyek. Setiap sesi dapat berfokus pada satu keterampilan.

## 3. Peta pengembangan

| Tahap | Hasil yang bisa dicoba Caesar | Syarat untuk maju |
| --- | --- | --- |
| 1 · Log pertama | Telusuri satu event publik ke baris aslinya. | Jumlah event benar, baris rusak terlihat, dan impor ulang tidak menggandakan data. |
| 2 · Kelayakan dataset | Periksa seluruh log autentikasi publik yang diizinkan. | Sumber, izin, populasi, batas waktu, serta cara menilai label tercatat dalam E01. |
| 3 · Deteksi | Bandingkan daftar temuan dari aturan sederhana dan model yang dilatih sendiri. | E02 dan E03 dapat diulang pada validasi yang sama. Keputusan tentang E04 tercatat. |
| 4 · Kasus dan bukti | Pilih temuan, buka event, dan simpan keputusan sebagai analis. | Bukti bisa ditelusuri dan riwayat keputusan bertahan saat kasus dibuka kembali. |
| 5 · Agent dan RAG | Bandingkan dua laporan untuk kasus yang sama dengan dan tanpa referensi tambahan. | E05 memperlihatkan perubahan kualitas, waktu, dan penggunaan memori. Izin baca telah diuji. |
| 6 · Uji akhir dan demo | Jalankan seluruh alur dengan detektor sebenarnya dan jelaskan hasilnya. | Target disepakati sebelum uji akhir, U01–U09 lulus, dan demo lokal bisa diulang. |

E01–E06 adalah eksperimen pada Dataset & Experiment Plan. U01–U09 adalah uji penerimaan pada PRD. ID event seperti E01 dalam contoh TDD selalu ditulis bersama nama akun atau kasus agar mudah dibedakan dari ID eksperimen.

## 4. Rincian pekerjaan tiap tahap

### Tahap 1 · Dari log mentah ke kronologi

**Tujuan belajar.** Memahami arti satu event, cara memisahkan akun, dan hubungan antara hasil hitungan dengan bukti asli.

- Periksa alat, izin, integritas arsip, dan skema sumber. Buat pembaca autentikasi yang memproses seluruh arsip secara bertahap dan mencatat alasan penolakan.
- Pertahankan ID dan lokasi baris asli. Tampilkan waktu, akun, dan hasil autentikasi. Gunakan kasus sintetis U01 untuk memeriksa penolakan waktu rusak secara internal.
- Periksa bahwa pencarian satu akun hanya menghitung event akun itu dan setiap event dapat ditelusuri ke sumber.

**Bukti selesai.** Jumlah valid dan ditolak cocok dengan total input publik. Impor ulang mempertahankan ID dan checksum. U01 diuji terpisah dengan delapan baris valid dan dua baris ditolak.

### Tahap 2 · Memilih data untuk eksperimen

**Tujuan belajar.** Mengetahui bagaimana batas suatu dataset memengaruhi kesimpulan model.

- AI memeriksa LANL terlebih dahulu, kemudian CERT atau Splunk BOTS jika diperlukan. Periksa izin, ukuran, ruang penyimpanan, waktu, identitas akun, jenis login, dan cakupan label sebelum memilih sumber utama.
- Jalankan E01 pada seluruh arsip autentikasi secara bertahap. Catat versi, checksum, jumlah baris, dan cakupan label.
- Tunjukkan satu contoh event yang memiliki bukti acuan dan satu yang statusnya belum diketahui. Caesar meninjau pilihan dataset beserta konsekuensinya melalui contoh tersebut.

**Bukti selesai.** Ada catatan sumber dan izin, profil data, serta rancangan pembagian kronologis. Usulan awal 60% latih, 20% validasi, dan 20% uji mengikuti durasi pengamatan. Jika sumber publik belum layak, lanjutkan uji fungsi pada simulasi dan tandai evaluasi publik sebagai tertunda.

### Tahap 3 · Membandingkan cara menemukan anomali

**Tujuan belajar.** Melihat mengapa pola yang berbeda dari kebiasaan perlu diperiksa dan bagaimana mengukur kualitas deteksi.

- Jalankan E02 dengan aturan jumlah login gagal per akun dalam satu rentang waktu. Tunjukkan perubahan jumlah temuan saat ambang dinaikkan atau diturunkan pada data validasi.
- Jalankan E03 dengan Isolation Forest. Bandingkan fitur jumlah kegagalan saja dengan kombinasi fitur yang tersedia. Gunakan informasi yang sudah ada saat penilaian. Pisahkan kunci jawaban dari masukan model.
- Bandingkan kedua metode pada waktu, akun, dan jumlah temuan yang mampu diperiksa analis per periode yang sama. Simpan model, konfigurasi, skor, ID bukti, dan penggunaan sumber daya.
- Pertimbangkan E04 dengan Autoencoder jika ada pertanyaan yang belum terjawab dan perangkat memadai. Catat manfaat yang ingin diuji atau alasan menundanya.

**Bukti selesai.** Caesar dapat membuka satu temuan dan menjelaskan pola pembandingnya. Bila label lengkap, tampilkan precision, recall, serta alarm keliru. Bila label terbatas, tunjukkan cakupan positif yang diketahui, hasil tinjauan sampel, dan kasus yang belum jelas. U02 memeriksa kondisi ketika semua skor di bawah ambang.

### Tahap 4 · Membuat alur tinjauan analis

**Tujuan belajar.** Memahami cara memisahkan fakta, dugaan, dan keputusan manusia sebelum agent menyusun laporan.

- Hubungkan daftar temuan ke halaman kasus. Sediakan pencarian berdasarkan akun, waktu, dan sumber jika tersedia. Dari kronologi, analis dapat membuka nilai asli melalui ID event.
- Buat laporan awal dari perhitungan yang dapat diperiksa. Pisahkan fakta, kemungkinan penyebab, penjelasan lain, dan bukti yang masih kurang. Bedakan hasil pencarian kosong dari pencarian yang gagal.
- Sediakan keputusan untuk melanjutkan tinjauan, menutup kasus dengan penjelasan sah, atau mengonfirmasi insiden. Simpan alasan, peninjau, waktu, versi laporan, dan riwayat secara terpisah dari log. Wajibkan bukti untuk penutupan atau konfirmasi.
- Simulasikan kegagalan saat menyimpan. Pertahankan isian dan gunakan ID pengiriman yang sama saat mencoba ulang agar satu keputusan hanya tercatat sekali.

**Bukti selesai.** Caesar dapat melacak hitungan ke akun yang benar, mencoba konfirmasi tanpa bukti, dan membuka kembali keputusan tersimpan. Jalankan pemeriksaan awal U03–U06 dan ulangi setelah agent terhubung.

### Tahap 5 · Menghubungkan agent dan menguji RAG

**Tujuan belajar.** Melihat kapan LLM memerlukan bukti dari log dan kapan referensi pengetahuan membantu menjelaskan pola.

- Hubungkan LangGraph ke empat tool baca dalam TDD untuk pencarian event, pembukaan satu event, pemeriksaan riwayat akun, dan pencarian referensi. Batasi langkah dan percobaan ulang. Catat parameter, hasil pencarian, dan alasan berhenti.
- Gunakan LLM untuk mengusulkan pemeriksaan dan menyusun dugaan. Aplikasi memeriksa izin tool dan mencocokkan fakta laporan dengan event. Jika bukti kurang atau kuota habis, tampilkan hasil parsial beserta keterbatasannya.
- Gunakan embedding model untuk mencari referensi yang diizinkan. Jalankan E05 pada kasus yang sama dengan RAG mati dan aktif. Periksa rujukan salah, fakta hilang, klaim tanpa dukungan, manfaat penjelasan, waktu, dan memori.
- Uji instruksi yang tersisip dalam log serta pencarian gagal. Periksa apakah sumber tetap utuh dan agent hanya menjalankan tindakan baca yang diizinkan.

**Bukti selesai.** Caesar dapat menunjuk satu fakta dari log dan satu penjelasan dari referensi. U03–U08 dijalankan pada alur terintegrasi. Agent berhenti sesuai batas, menyimpan bukti yang tersedia, dan menyerahkan keputusan kepada analis.

### Tahap 6 · Menguji MVP dan menyiapkan demo

**Tujuan belajar.** Menjelaskan hasil proyek dengan angka yang dapat diulang, termasuk satu kesalahan beserta dampaknya.

1. Tunjukkan hasil awal kepada Caesar melalui contoh kasus dan tabel ringkas. Sepakati versi data, model, ambang, jumlah temuan yang ditinjau, target kualitas, waktu, memori, serta batas langkah agent. Simpan keputusan sebelum membuka hasil uji akhir.
2. Jalankan konfigurasi yang disepakati pada periode uji terakhir. Simpan prediksi sebelum membuka label. Jika hasil dipakai untuk mengubah model, siapkan periode baru untuk penilaian akhir berikutnya.
3. Jalankan E06 dan catat bukti U01–U09. Ukur RAM dan VRAM puncak, waktu sampai temuan pertama, durasi laporan, serta biaya tambahan. Uji kuota habis dengan simulasi.
4. Siapkan README berisi cara menjalankan demo dan catatan eksperimen yang menghubungkan versi kode, data, konfigurasi, dan hasil. Ulangi satu investigasi lengkap dari log mentah sampai riwayat keputusan terbuka kembali.

**Bukti selesai.** Semua uji penerimaan lulus, target yang disepakati tercapai, dan Caesar bisa mendemonstrasikan alur serta menjelaskan satu kegagalan. Jika ada syarat yang belum terpenuhi, catat hasil aktual dan pekerjaan perbaikan sebelum menyatakan MVP selesai.

## 5. Batas perangkat dan prioritas

**Full Local** menjadi prioritas pada laptop dengan RAM 12 GB dan VRAM 6 GB. Mulai dengan satu investigasi aktif dan proses data bertahap. Jika memori kurang, ubah satu faktor pada setiap percobaan, lalu ukur ulang dengan kasus yang sama.

**Hybrid Development** digunakan jika membantu pengembangan dan izin data serta kuota sudah diperiksa. Target biaya tambahan Rp0. Resource berbayar memerlukan persetujuan Caesar.

**Public Demo** menunggu pemeriksaan hak publikasi, kuota, dan kesiapan sistem. Demo lokal yang dapat diulang cukup untuk penerimaan MVP. Fine-tuning, pemantauan real-time, dan korelasi lintas jenis log berada di luar pekerjaan inti tahap ini.

## 6. Menjaga konteks antar-sesi

Markdown lokal menjadi acuan terbaru agar setiap sesi dapat melanjutkan pekerjaan dari folder proyek. Ikuti [PROMPT.md](../PROMPT.md) dan [AGENTS.md](../AGENTS.md). Periksa posisi di [progress.md](progress.md) bersama kode serta bukti pengujian.

| Jika ada perubahan | Acuan yang diperbarui |
| --- | --- |
| Tujuan, batas MVP, atau peran pengguna | Project Brief dan bagian PRD yang terdampak. |
| Perilaku aplikasi atau cara menguji fitur | PRD dan pemetaan uji dalam TDD. |
| Pilihan komponen, alur data, atau batas akses | TDD dan aturan kerja di AGENTS.md jika relevan. |
| Dataset, izin, metrik, atau konfigurasi eksperimen | Dataset & Experiment Plan dan catatan hasil eksperimen. |
| Urutan tugas atau kemajuan yang sudah terbukti | Development Roadmap untuk urutan dan progress.md untuk kemajuan. |

Catat alasan perubahan, sesuaikan versi, dan periksa rujukan antarfile Markdown pada sesi yang sama. Google Docs dapat tertinggal selama pengembangan. Setelah seluruh proyek selesai dan Caesar meminta penyelarasan akhir, gunakan Markdown terbaru untuk memperbarui kelima Google Docs. Periksa suntingan Caesar sebelum menimpa isi yang berbeda.

Di akhir tahap, ringkas hasil nyata, alasan metode, dan satu keterbatasan yang dapat dijelaskan saat interview. Caesar akan bertanya bila perlu penjelasan lebih mendalam.

## 7. Catatan untuk sesi berikutnya

**Posisi awal (v0.4).** Sesi diskusi memperbarui rencana kerja. File latihan telah dihapus. Seluruh tugas implementasi di progress.md dimulai dari status belum dikerjakan.

**Langkah berikutnya.** Saat Caesar meminta implementasi, periksa tugas pertama yang masih terbuka di progress.md. Mulai dengan 01.01 jika belum ada perkembangan. Periksa akses LANL setelah alat dan lokasi data siap.

**Cara memperbarui catatan.** Simpan ID tugas, bukti, hambatan, serta tindakan berikutnya di progress.md. Perbarui roadmap saat lingkup atau urutan kerja berubah.
