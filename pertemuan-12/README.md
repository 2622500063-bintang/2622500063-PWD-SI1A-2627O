# Pertemuan 12 - CRUD - CREATE: Penyimpanan Data  dengan MySQLi Prepared Statement

=== Fitur dan Pengembangan ===
[Baseline P11] : Hasil kerja pertemuan-11 digandakan ke folder pertemuan-12 sebagai titik awal, dan kodenya belum diubah pada tahap ini.

[Laragon] : Laragon dijalankan dengan Apache dan MySQL aktif sehingga aplikasi P12 bisa dibuka lewat localhost.

[Cek Database] : Database db_pwd_2622500003 dan tabel tbl_kontak_2622500003 dicek ulang di phpMyAdmin, termasuk sembilan atribut, primary key id, dan data yang tampil di Browse.

[Konsep Create] : Dipelajari operasi CREATE, yaitu alur dari pengisian formulir sampai data baru tersimpan di tabel, melalui pengiriman POST, validasi di PHP, lalu perintah INSERT.

[SQL Injection] : Dipahami bahwa menempelkan input pengguna langsung ke teks kueri berbahaya karena bisa mengubah maksud kueri, sehingga nilai input harus dipisahkan dari struktur SQL.

[Prepared Statement] : Dipelajari empat fungsi MySQLi, yaitu mysqli_prepare(), mysqli_stmt_bind_param(), mysqli_stmt_execute(), dan mysqli_stmt_close(), beserta placeholder tanda tanya dan kode tipe s (string) serta i (integer).

[Ambil Data] : Data POST diambil saat permintaan bertipe POST dan dirapikan dengan trim(), dengan nilai awal string kosong bila data tidak ada.

[Validasi] : Setiap masukan diperiksa di sisi PHP, dan pesan kesalahannya dikumpulkan ke larik $errors. Aturannya: nama 3 sampai 50 karakter, email valid, semester 1 sampai 14, tanggal valid, jenis pesan pertanyaan atau saran, prodi SI atau TI, dan pesan maksimal 300 karakter.

[Checkbox Minat] : Pilihan minat[] diambil sebagai larik, hanya nilai HTML atau CSS yang diterima, minimal satu harus dipilih, lalu digabung menjadi satu teks dengan implode().

[Uji Validasi] : Validasi PHP diuji dengan data valid dan tidak valid. Validasi sisi klien di script.js dinonaktifkan sementara lewat atribut data-validation, lalu dikembalikan setelah pengujian.

[Kueri Insert] : Disusun kueri INSERT INTO tbl_kontak_2622500003 untuk delapan kolom data formulir dengan delapan placeholder, tanpa kolom id karena terisi otomatis.

[Prepare] : Kueri disiapkan dengan mysqli_prepare($koneksi, $sqlInsert) dan hasilnya disimpan di $stmt, dengan penanganan bila persiapan gagal.

[Bind Param] : Delapan nilai diikat ke placeholder dengan mysqli_stmt_bind_param(), dengan semester bertipe integer dan tujuh parameter lain bertipe string.

[Execute] : Statement dijalankan dengan mysqli_stmt_execute(). Bila berhasil, pesan sukses disimpan ke session dan data lama dihapus. Bila gagal, pesan kesalahan dan data lama disimpan agar formulir bisa diisi ulang.

[Close] : Statement ditutup dengan mysqli_stmt_close($stmt) setelah hasil eksekusi diperiksa, di dalam kondisi if ($stmt).

[Uji Insert] : Penyimpanan diuji dengan mengirim data valid, lalu mencocokkan baris baru di tabel lewat phpMyAdmin dan memeriksa penanganan bila eksekusi gagal.

[PRG] : Setelah POST selesai diproses, browser dialihkan ke halaman GET dengan header("Location: index.php#contact") dan exit, sehingga submit tidak terulang saat halaman dimuat ulang.

[Flash Message] : Pesan hasil proses disimpan di $_SESSION lalu ditampilkan sekali di bagian formulir setelah pengalihan, baik pesan sukses maupun daftar kesalahan.

[Old Input] : Data formulir sebelumnya disimpan di $_SESSION["old_input"] dan dipakai untuk mengisi ulang kolom ketika validasi atau penyimpanan gagal, termasuk status radio dan checkbox.

[Amankan Output] : Nilai lama dan pesan yang tampil dibersihkan dengan htmlspecialchars() melalui fungsi bersihkan() agar karakter khusus tidak dibaca sebagai kode HTML.

[Uji PRG] : Alur PRG diuji dengan mengirim data valid dan tidak valid, memuat ulang halaman, serta memeriksa pesan dan nilai formulir yang tampil.

[Ekspor Ulang] : Database diekspor ulang (Quick, SQL) menjadi db_pwd_2622500003.sql di folder pertemuan-12 agar memuat data praktikum terbaru.

=== Langkah Pengujian dan Hasil Aktual ===
[Baseline P11] : [LANGKAH PENGUJIAN : Pastikan semua berkas P11 ada di pertemuan-12 dan aplikasi bisa dibuka, termasuk profil, navigasi, formulir Kontak, dan data kontak dari database.] [HASIL AKTUAL : Berhasil. Isi pertemuan-12 sama dengan pertemuan-11 dan seluruh tampilan beserta data kontak berjalan seperti sebelumnya.]

[Laragon] : [LANGKAH PENGUJIAN : Buka Laragon, klik Start All, pastikan Apache dan MySQL berjalan, lalu buka aplikasi pertemuan-12 lewat localhost.] [HASIL AKTUAL : Berhasil. Apache dan MySQL berjalan dan aplikasi P12 terbuka di browser.]

[Cek Database] : [LANGKAH PENGUJIAN : Buka phpMyAdmin, cek db_pwd_2622500003 dan tbl_kontak_2622500003, lalu lihat tab Structure dan Browse.] [HASIL AKTUAL : Berhasil. Database dan tabel tersedia, sembilan atribut sesuai rancangan, id berupa PRIMARY KEY dengan AUTO_INCREMENT, dan data kontak tampil di Browse.]

[Konsep Create] : [LANGKAH PENGUJIAN : Baca bagian C dan cocokkan tujuh tahap alur CREATE dengan peran formulir, PHP, dan MySQL.] [HASIL AKTUAL : Berhasil. Alur dari formulir HTML sampai data tersimpan di tbl_kontak_2622500003 sudah dipahami.]

[SQL Injection] : [LANGKAH PENGUJIAN : Bandingkan kueri yang menempelkan variabel langsung dengan kueri yang memakai placeholder.] [HASIL AKTUAL : Berhasil. Dipahami bahwa kueri dengan nilai langsung rawan injeksi, sedangkan placeholder memisahkan struktur SQL dari nilai input.]

[Prepared Statement] : [LANGKAH PENGUJIAN : Cocokkan fungsi mysqli_prepare(), mysqli_stmt_bind_param(), mysqli_stmt_execute(), dan mysqli_stmt_close() dengan fungsinya, serta kode tipe s dan i.] [HASIL AKTUAL : Berhasil. Fungsi dan kode tipe data sudah dipahami dan dicatat.]

[Ambil Data] : [LANGKAH PENGUJIAN : Periksa bagian awal pemrosesan POST di index.php, pastikan tiap data diambil dengan trim() dan memiliki nilai awal string kosong.] [HASIL AKTUAL : Berhasil. Kedelapan data formulir terambil dan dirapikan tanpa kesalahan penulisan.]

[Validasi] : [LANGKAH PENGUJIAN : Periksa aturan validasi di index.php, lalu uji masukan yang memenuhi dan tidak memenuhi, seperti nama terlalu pendek, email salah, semester di luar rentang, tanggal tidak valid, dan pesan kosong atau lebih dari 300 karakter.] [HASIL AKTUAL : Berhasil. Masukan valid lolos tanpa pesan kesalahan, sedangkan masukan tidak valid memunculkan pesan seperti "Nama harus diisi 3 sampai 50 karakter.", "Alamat email tidak valid.", "Semester harus berupa angka 1 sampai 14.", "Tanggal kunjungan tidak valid.", dan "Pesan harus diisi dan maksimal 300 karakter."]

[Checkbox Minat] : [LANGKAH PENGUJIAN : Kirim formulir dengan satu topik, lalu dua topik, lalu tanpa topik, dan lihat nilai minat yang diproses.] [HASIL AKTUAL : Berhasil. Hanya nilai HTML atau CSS yang diproses, dua topik menjadi "HTML, CSS", dan tanpa pilihan muncul pesan "Pilih minimal satu topik yang diminati."]

[Uji Validasi] : [LANGKAH PENGUJIAN : Ubah sementara atribut data-validation="contact" pada formulir menjadi nilai lain, kirim data valid dan tidak valid, lalu kembalikan atribut ke "contact".] [HASIL AKTUAL : Berhasil. Data valid tidak menghasilkan pesan kesalahan, data tidak valid menghasilkan pesan sesuai aturan, dan atribut sudah dikembalikan ke nilai semula.]

[Kueri Insert] : [LANGKAH PENGUJIAN : Periksa kueri $sqlInsert di index.php, cocokkan nama tabel dan delapan kolom dengan phpMyAdmin, dan pastikan jumlah placeholder sama dengan jumlah kolom.] [HASIL AKTUAL : Berhasil. Kueri memakai tbl_kontak_2622500003 dengan delapan kolom dan delapan placeholder, tanpa kolom id.]

[Prepare] : [LANGKAH PENGUJIAN : Periksa pemanggilan mysqli_prepare() dengan $koneksi dan $sqlInsert, serta penanganan bila statement gagal disiapkan.] [HASIL AKTUAL : Berhasil. Statement tersimpan di $stmt, dan bila gagal disiapkan muncul pesan "Kueri penyimpanan data gagal disiapkan."]

[Bind Param] : [LANGKAH PENGUJIAN : Periksa jumlah tipe data dan variabel yang diikat, pastikan urutannya sama dengan kolom pada kueri INSERT.] [HASIL AKTUAL : Berhasil. Terdapat delapan parameter dengan semester bertipe i dan tujuh lainnya bertipe s, urutannya sesuai kolom.]

[Execute] : [LANGKAH PENGUJIAN : Periksa pemanggilan mysqli_stmt_execute() dengan kondisi if, lalu uji kondisi berhasil dan gagal.] [HASIL AKTUAL : Berhasil. Saat eksekusi berhasil muncul pesan "Data berhasil disimpan ke database." dan saat gagal muncul "Data gagal disimpan ke database." beserta nilai formulir sebelumnya.]

[Close] : [LANGKAH PENGUJIAN : Pastikan mysqli_stmt_close($stmt) berada setelah pemeriksaan hasil eksekusi dan di dalam kondisi if ($stmt).] [HASIL AKTUAL : Berhasil. Statement ditutup setelah hasil eksekusi diperiksa dan alur penyimpanan tetap berjalan.]

[Uji Insert] : [LANGKAH PENGUJIAN : Isi formulir dengan data valid, kirim, lalu buka phpMyAdmin dan lihat tab Browse pada tbl_kontak_2622500003.] [HASIL AKTUAL : Berhasil. Satu record baru tersimpan dengan nilai sesuai isian dan id terisi otomatis.]

[PRG] : [LANGKAH PENGUJIAN : Kirim formulir valid, lalu muat ulang halaman dan amati apakah browser meminta pengiriman ulang data.] [HASIL AKTUAL : Berhasil. Setelah submit, halaman dialihkan ke bagian formulir lewat permintaan GET dan memuat ulang halaman tidak mengirim data POST lagi.]

[Flash Message] : [LANGKAH PENGUJIAN : Kirim data valid dan tidak valid, lalu lihat pesan pada bagian formulir, dan muat ulang halaman.] [HASIL AKTUAL : Berhasil. Pesan sukses atau daftar kesalahan tampil setelah pengalihan dan hilang saat halaman dimuat ulang.]

[Old Input] : [LANGKAH PENGUJIAN : Kirim data tidak valid, lihat apakah kolom, pilihan radio, dan checkbox terisi kembali, lalu ulangi dengan data valid.] [HASIL AKTUAL : Berhasil. Saat data tidak valid, semua nilai sebelumnya tetap terisi di formulir, dan setelah data valid tersimpan formulir kembali kosong.]

[Amankan Output] : [LANGKAH PENGUJIAN : Periksa bahwa nilai lama dan pesan tampil melalui bersihkan() yang memakai htmlspecialchars().] [HASIL AKTUAL : Berhasil. Karakter khusus ditampilkan sebagai teks biasa dan tidak dieksekusi sebagai HTML.]

[Uji PRG] : [LANGKAH PENGUJIAN : Uji dua skenario. Pertama, data valid: kirim, cek pesan sukses, cek data di tbl_kontak_2622500003, dan muat ulang. Kedua, data tidak valid: nonaktifkan sementara validasi sisi klien, kirim, cek pesan kesalahan dan nilai terisi ulang, lalu kembalikan data-validation ke "contact".] [HASIL AKTUAL : Berhasil. Data valid tersimpan dan pesan sukses tampil tanpa pengiriman ulang. Data tidak valid menampilkan pesan kesalahan dengan nilai formulir tetap terisi, dan atribut sudah dikembalikan.]

[Ekspor Ulang] : [LANGKAH PENGUJIAN : Pilih db_pwd_2622500003, buka tab Export, pilih Quick dan SQL, simpan db_pwd_2622500003.sql ke pertemuan-12, lalu buka di VS Code dan cari CREATE TABLE dan INSERT INTO.] [HASIL AKTUAL : Berhasil. Berkas db_pwd_2622500003.sql ada di pertemuan-12 dan memuat struktur tbl_kontak_2622500003 beserta data praktikum terbaru.]

=== Riwayat Pengembangan (COMMIT) ===
[pertemuan-12] : menyalin artefak pertemuan-11 ke pertemuan-12 sebagai baseline
[pertemuan-12] : menyiapkan direktori dan lingkungan pengembangan pertemuan-12
[pertemuan-12] : memeriksa kesiapan basis data dan tabel kontak P12
[pertemuan-12] : menerapkan validasi sisi peladen pada formulir P12
[pertemuan-12] : mengolah dan memvalidasi pilihan checkbox P12
[pertemuan-12] : menguji validasi dan normalisasi data formulir P12
[pertemuan-12] : menentukan kueri INSERT data kontak P12
[pertemuan-12] : menyiapkan statement INSERT menggunakan mysqli_prepare
[pertemuan-12] : mengikat parameter kueri INSERT menggunakan MySQLi
[pertemuan-12] : menjalankan kueri INSERT menggunakan MySQLi
[pertemuan-12] : menutup statement setelah proses INSERT P12
[pertemuan-12] : menguji penyimpanan data dan penanganan INSERT P12
[pertemuan-12] : Menerapkan PRG flash message dan old input P12