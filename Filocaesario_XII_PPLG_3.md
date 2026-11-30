\# Ujian Praktik KK2: Evaluasi Pemahaman Konseptual \& Analisis Kasus

Nama  : Filocaesario

Kelas : XII-PPLG 3

Topik : Version Control System (Git \& GitHub)



========================================================================



1\. Konsep VCS \& Masalah Penumpukan File



\* Pengertian Version Control System (VCS):

&#x20; Sistem perangkat lunak yang bertugas merekam, mengelola, dan melacak setiap perubahan pada berkas kode sumber maupun dokumen secara kronologis, sehingga pengguna dapat melihat riwayat revisi atau mengembalikan berkas ke versi sebelumnya kapan saja.



\* Detail Perubahan yang Dicatat:

&#x20; 1. Isi perubahan: Baris kode atau teks yang ditambahkan, dimodifikasi, dan dihapus.

&#x20; 2. Waktu perubahan (Timestamp): Tanggal dan jam pasti saat perubahan disimpan.

&#x20; 3. Identitas pembuat (Author): Nama dan email pengguna yang melakukan perubahan.

&#x20; 4. Catatan revisi (Commit Message): Keterangan singkat mengenai alasan atau tujuan perubahan dibuat.



\* Solusi Masalah Penumpukan File (Save As):

&#x20; Pada penyusunan dokumen Tugas Akhir tanpa VCS, pengguna terpaksa menggandakan berkas secara manual (seperti Tugas\_Akhir\_Revisi1.docx, Tugas\_Akhir\_Final2.docx). Dengan VCS, pengguna cukup bekerja pada satu berkas utama yang sama. Seluruh riwayat revisi disimpan secara terkompresi sebagai catatan riwayat (snapshot) di dalam repositori tersembunyi (.git). Hal ini menjaga folder tetap rapi, menghemat ruang penyimpanan, serta mencegah kesalahan memilih versi dokumen terbaru.



\------------------------------------------------------------------------



2\. Kolaborasi Tim pada Proyek Python



Dalam pembuatan aplikasi hitung luas bangun datar (segitiga, persegi, dan trapesium) oleh tiga orang, Git memfasilitasi kerja tim melalui dua mekanisme utama:



\* Pengerjaan Paralel tanpa Antrean (Branching):

&#x20; Ketiga anggota membuat cabang (branch) terpisah dari cabang utama (main) secara bersamaan—misalnya branch fitur-segitiga, fitur-persegi, dan fitur-trapesium. Setiap anggota dapat menulis dan menguji fungsi Python masing-masing di komputer lokal secara paralel tanpa harus menunggu anggota lain selesai dan tanpa risiko merusak kode utama.



\* Penggabungan Kode Terstruktur (Merging \& Pull Request):

&#x20; Setelah masing-masing modul selesai diuji, ketiga cabang tersebut digabungkan kembali (merge) ke branch main. Git menyatukan penambahan kode dari seluruh anggota secara otomatis. Apabila dua anggota mengubah baris kode yang sama secara bersamaan, Git akan menandainya sebagai merge conflict secara spesifik sehingga tim dapat memperbaikinya dengan cepat dan akurat.



\------------------------------------------------------------------------



3\. Perbedaan Utama Git dan GitHub



\* Berdasarkan Cara Kerja dan Akses:

&#x20; Git bekerja secara lokal (offline) di komputer pengguna melalui terminal/Command Line Interface (CLI), sedangkan GitHub merupakan layanan berbasis cloud (online) yang diakses melalui web browser dan membutuhkan koneksi internet.



\* Berdasarkan Pengelolaan dan Kepemilikan:

&#x20; Git adalah perangkat lunak open-source gratis yang dikelola oleh komunitas pengembang, sedangkan GitHub adalah platform layanan komersial milik Microsoft.



\* Berdasarkan Fungsi dan Fitur Utama:

&#x20; Git berfokus pada mesin pencatat riwayat versi, percabangan (branching), dan penggabungan kode (merging). Sebaliknya, GitHub berfungsi sebagai server penyimpanan jarak jauh (remote repository) yang dilengkapi fitur kolaborasi visual seperti Pull Request, pelacakan bug (Issues), serta otomatisasi CI/CD (GitHub Actions).



\------------------------------------------------------------------------



4\. Kelebihan \& Kekurangan Git



\* Kelebihan Git:

&#x20; 1. Sistem Terdistribusi dan Cepat (Offline Capable): Setiap anggota tim memiliki salinan penuh repositori beserta seluruh riwayat perubahannya di penyimpanan lokal, sehingga aktivitas commit, perpindahan branch, dan penelusuran riwayat berjalan sangat cepat tanpa bergantung pada jaringan internet.

&#x20; 2. Keamanan dan Integritas Data Tinggi: Setiap riwayat commit dikunci menggunakan algoritma hash kriptografi (SHA-1), sehingga riwayat kode tidak dapat diubah atau dimanipulasi secara diam-diam tanpa terdeteksi oleh sistem.



\* Kekurangan Git:

&#x20; 1. Kurva Pembelajaran Cukup Tinggi: Pengguna pemula sering mengalami kesulitan memahami alur kerja berbasis perintah teks (CLI) serta konsep seperti staging area, HEAD, rebase, dan penyelesaian merge conflict.

&#x20; 2. Kurang Optimal untuk Berkas Biner Besar: Git dirancang khusus untuk melacak perubahan berbasis teks. Menyimpan berkas biner berukuran besar secara berulang (seperti video, gambar beresolusi tinggi, atau file installer) akan membuat ukuran repositori membengkak drastis dan memperlambat proses clone.



