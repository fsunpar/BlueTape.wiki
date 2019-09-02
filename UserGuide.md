# Petunjuk Penggunaan BlueTape

BlueTape adalah aplikasi web yang dapat diakses di https://bluetape.azurewebsites.net untuk memudahkan berbagai urusan administrasi di FTIS UNPAR.

## Login

Untuk masuk ke aplikasi, bukalah https://bluetape.azurewebsites.net dan klik pada tombol "Login with Google". Anda akan dibawa ke halaman login milik Google, dan tergantung kondisi Anda:

* Belum pernah login menggunakan akun UNPAR: Masukkan email UNPAR Anda (xxx@student.unpar.ac.id atau yyy@unpar.ac.id) dan masukkan password jika diperlukan.
* Sudah pernah login menggunakan akun UNPAR: Pilihlah akun UNPAR Anda, dan masukkan password jika diperlukan.
* Anda terhubung otomastis dengan akun @gmail.com Anda (dan ditolak BlueTape): Buka GMail, klik avatar Anda di kanan atas, dan pilihlah akun UNPAR yang tepat atau "Add Account".

Setelah login, Anda akan menemui beberapa menu, tergantung apakah Anda adalah mahasiswa, staf TU, dll.

## Untuk Dosen

### Perubahan Kuliah

Ada kalanya Anda sebagai dosen harus mengubah jadwal kuliah secara insidentil. Anda dapat menggunakan modul ini untuk mengirimkan permintaan tersebut kepada Tata Usaha. Isilah kolom-kolom berikut seakurat mungkin:

* Kode MK (Mata Kuliah)
* Nama Mata Kuliah
* Kelas
* Jenis perubahan (diganti / tambahan / ditiadakan),
* Dari (hari/jam dan ruang), dan ke (hari/jam dan tempat)
* Keterangan.

Jika ada kolom yang belum dapat diisi (misal, dipindah ke ruang mana belum diketahui), silakan dikosongkan saja. 

Anda juga dapat membuat lebih dari 1 kelas pengganti, dengan mengklik tombol "Tambah Pertemuan Ekstra".

Setelah Anda klik "Kirim Permohonan", maka permohonan akan dikirimkan kepada Tata Usaha untuk diperiksa, disetujui, dan dicetak sebagai pengumuman. Jika Tata Usaha telah selesai mengkonfirmasi (atau menolak), maka Anda akan mendapatkan e-mail notifikasi.

Untuk saat ini, Anda tidak bisa mengubah atau membatalkan permohonan. Silakan menghubungi Tata Usaha secara langsung untuk memintanya menolak permohonan yang lama, dan Anda dapat membuat permohonan baru.

## Untuk Dosen Informatika

### Entri Jadwal Dosen

Anda dapat menggunakan menu ini untuk mengisikan jadwal mingguan Anda. Hasilnya dapat diekspor ke XLS, atau dapat dilihat oleh mahasiswa informatika melalui portal BlueTape.

#### Tambah Jadwal

Bagian paling atas adalah formulir untuk menambahkan entri jadwal, di mana Anda bisa mengisikan hari, jam mulai, durasi, label, dan jenisnya. Berikut adalah penjelasan jenis yang dapat dipilih:

* Konsultasi: Waktu yang Anda siapkan untuk konsultasi mahasiswa. Pada tabel akan diberi latar belakang warna kuning.
* Terjadwal: Kegiatan mingguan lain Anda yang telah terjadwal. Misalnya, rapat jurusan.
* Kelas: Kelas kuliah maupun praktikum.

Klik pada tombol "Tambah" untuk menambahkan.

#### Ubah/Hapus Jadwal

Klik pada jadwal yang tertera pada tabel untuk mengubahnya. Pop-up window akan terbuka dengan pilihan-pilihan yang sama seperti saat menambah jadwal baru. Pada pop-up yang sama, Anda juga bisa klik tombol "Hapus" untuk menghapus jadwal tersebut

#### Hapus Semua

Klik tombol "Delete All" untuk secara cepat menghapus seluruh jadwal yang telah Anda buat. Biasanya ini digunakan pada awal semester, di mana jadwal Anda benar-benar baru.

#### Ekspor ke XLS

Klik tombol "Ekspor ke XLS" untuk membuatkan file XLS untuk jadwal Anda.

⚠️ Saat ini sepertinya terdapat [bug](https://github.com/ftisunpar/BlueTape/issues/41) yang menyebabkan file Excel hasil ekspor _corrupted_. Silakan gunakan fitur "Ekspor XLS" pada modul "Lihat Jadwal Dosen".

## Untuk Mahasiswa

### Cetak Transkrip

Anda dapat menggunakan menu ini untuk mengirimkan permohonan cetak transkrip.

Untuk mengirimkan permohonan pencetakan transkrip, Anda dapat mengisikan kolom-kolom pada formulir "Permohonan Baru". Jangan lupa mengisi kolom "Keperluan" karena akan menentukan apakah permohonan Anda disetujui oleh Tata Usaha atau tidak.

Anda hanya dapat mengirimkan permohonan:

* Maksimal 1x dalam satu semester (kecuali jika permohonan ditolak).
* Jika masih ada permohonan yang belum dijawab

Biasanya, Tata Usaha akan mencetakkan transkrip Anda dalam waktu 1 hari kerja. Jika ada kesulitan, dapat menghubungi petugas Tata Usaha. Setelah permohonan Anda disetujui dan dicetak (atau ditolak), Anda akan mendapatkan notifikasi melalui e-mail.

## Untuk Mahasiswa Informatika

### Lihat Jadwal Dosen

Modul ini digunakan untuk melihat jadwal mingguan seluruh dosen Informatika yang telah mendaftarkan jadwalnya.

Pilihlah dosen yang ingin Anda lihat jadwalnya pada seleksi tab di atas, dan jadwal dosen ybs akan ditampilkan pada tabel di bawahnya. Di bawah tabel tersebut, terdapat informasi kapan dosen tersebut terakhir mengupdate jadwalnya. Informasi ini dapat membantu menentukan, apakah jadwal yang terlihat merupakan jadwal semester lalu, atau sudah diupdate pada semester ini.

Klik tombol "Ekspor ke XLS" untuk mendapatkan jadwal tersebut dalam format XLS, yang dapat Anda simpan atau cetak.

## Untuk Staf Tata Usaha

### Manajemen Perubahan Kuliah

Modul ini berguna untuk melakukan manajemen permintaan perubahan kuliah. Saat Anda memasuki modul ini, tabel akan menampilkan daftar permohonan, terurut tanggal.

Ada beberapa tombol yang tersedia untuk setiap permohonan:

* :eye: untuk melihat detail permohonan, berguna untuk memahami permohonan lebih lanjut dan menentukan apakah permohonan disetujui atau tidak.
* :printer: untuk membuka pop-up untuk mencetak print-out pengumuman. Cetaklah sebanyak yang dibutuhkan, serta edarkan ke staf/pekarya terkait.
* :+1: untuk mengkonfirmasi bahwa pengumuman sudah dicetak dan disebarkan.
* :-1: untuk menyatakan bahwa permohonan ini ditolak. Jangan lupa mengisikan alasan jika permohonan ini ditolak, sehingga tidak membingungkan pemohon.
* :wastebasket: untuk menghapus permohonan **secara permanen**. Usahakan untuk tidak pernah menggunakan tombol ini kecuali terpaksa.

### Manajemen Cetak Transkrip

Daftar permintaan transkrip disajikan dalam bentuk tabel. Hanya informasi penting saja yang ditampilkan, sedangkan untuk melihat selebihnya menggunakan tombol :eye: (detail). Ada dua pilihan jawaban yaitu :-1: (tolak) dan :printer: (cetak). Masing-masing memerlukan keterangan tambahan (kenapa ditolak atau komentar cetak). Jika memungkinkan, BlueTape akan menampilkan link ke halaman DPS mahasiswa yang bersangkutan di dialog cetak.

Modul ini berguna untuk melakukan manajemen permohonan pencetakan transkrip. Saat Anda memasuki modul ini, tabel akan menampilkan daftar permohonan, terurut tanggal. Anda juga bisa mencari permintaan berdasarkan NPM nya.

Ada beberapa tombol yang tersedia untuk setiap permohonan:

* :eye: untuk melihat detail permohonan, berguna untuk memahami permohonan lebih lanjut dan menentukan apakah permohonan disetujui atau tidak.
* :-1: untuk menyatakan bahwa permohonan ini ditolak. Jangan lupa mengisikan alasan jika permohonan ini ditolak, sehingga tidak membingungkan pemohon.
* :printer: untuk membuka pop-up untuk untuk mengkonfirmasi bahwa transkrip telah tercetak. Di pop-up ini juga akan tersedia link menuju halaman pencetakan transkrip pada SIAkad.
* :wastebasket: untuk menghapus permohonan **secara permanen**. Usahakan untuk tidak pernah menggunakan tombol ini kecuali terpaksa.