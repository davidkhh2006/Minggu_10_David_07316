//judul : Prediksi Input
//Tujuan : untuk mengetahui penggunaan name, nama dan nama_lengkap
//hasil : pada saat name diganti nama_lengkap.

### Uji Coba 1 (W11-01) – Menguji Input Data Normal

Pada uji coba pertama, saya mengisi formulir dengan data berupa nama David, email davidkhh10@gmail.com, dan pesan "halo". Setelah menekan tombol kirim, seluruh data berhasil ditampilkan pada halaman hasil.

**Hasil:** Berhasil. Data nama, email, dan pesan dapat diterima serta ditampilkan dengan benar.

### Uji Coba 2 (W11-02) – Menguji Penghapusan Spasi

Pada uji coba kedua, saya memasukkan nama "David" yang diikuti beberapa spasi di bagian akhir. Setelah formulir dikirim, sistem berhasil menghapus spasi tersebut sehingga nama tetap ditampilkan sebagai "David".

**Hasil:** Berhasil. Fungsi trim() dapat menghapus spasi berlebih pada bagian awal dan akhir input.

### Uji Coba 3 (W11-03) – Menguji Akses Langsung ke proses.php

Pada uji coba ketiga, saya mencoba membuka halaman `proses.php` secara langsung melalui address bar browser tanpa mengirim data melalui form. Sistem menampilkan pesan “Gunakan form untuk mengirim data.”

**Hasil:** Berhasil. Sistem dapat menolak akses langsung ke `proses.php` dan mengharuskan data dikirim melalui form.

### Uji Coba 4 (W11-04) – Mengubah Nama Input

Pada uji coba keempat, saya mengubah atribut `name` pada kolom nama dari `nama` menjadi `nama_lengkap`. Setelah formulir dikirim, bagian nama tidak menampilkan nilai atau menjadi kosong, sedangkan email dan pesan tetap berhasil ditampilkan.

**Hasil:** Berhasil. Pengujian membuktikan bahwa nama atribut input pada form harus sesuai dengan nama yang dibaca oleh program PHP agar data dapat diterima dengan benar.

### Uji Coba 5 (W11-05) – Menguji Pengiriman Tiga Data

Pada uji coba kelima, saya mengisi form dengan data nama, email, dan pesan. Setelah tombol Kirim ditekan, ketiga data tersebut berhasil diterima dan ditampilkan pada halaman hasil.

**Hasil:** Berhasil. Data nama, email, dan pesan dapat dikirim dan ditampilkan dengan benar.

### Uji Coba 6 (W11-06) – Menguji Input HTML pada Pesan

Pada uji coba keenam, saya memasukkan kode HTML `<b>Halo</b>` pada kolom pesan. Setelah data dikirim, kode tersebut ditampilkan sebagai teks biasa dan tidak dijalankan sebagai format HTML.

**Hasil:** Berhasil. Sistem menampilkan input HTML sebagai teks sehingga kode tersebut tidak dijalankan oleh browser.

### Uji Coba 7 (W11-07) – Menguji Pesan dengan Dua Baris

Pada uji coba ketujuh, saya memasukkan pesan yang terdiri dari dua baris, yaitu “Halo Kampus” dan “Saya David”. Setelah data dikirim, pesan berhasil ditampilkan dengan tetap mempertahankan dua baris tersebut.

**Hasil:** Berhasil. Sistem dapat mempertahankan baris baru pada pesan saat data ditampilkan.

### Uji Coba 8 (W11-08) – Membuka `proses.php` Langsung melalui Address Bar

Pada uji coba kedelapan, saya mencoba membuka halaman `proses.php` secara langsung melalui address bar browser tanpa mengirim data melalui form. Sistem menolak akses tersebut dan menampilkan pesan “Gunakan form untuk mengirim data.”

**Hasil:** Berhasil. Sistem dapat menolak akses langsung ke `proses.php` dan mengharuskan data dikirim melalui form.


UJI COBA LAPORAN W12

### Uji Coba 1 (W12-01) – Menguji Pengiriman Data Normal

Pada uji coba pertama Minggu 12, saya mengisi formulir dengan data normal, yaitu nama Rani, email rani@example.com, dan pesan Halo kampus. Setelah menekan tombol Kirim, sistem menerima data dan menampilkan kembali seluruh data sesuai dengan yang dimasukkan.

**Hasil:** Berhasil. Server menerima data normal dengan status HTTP 200 dan menampilkan respons sesuai dengan data yang dikirim.

### Uji Coba W12-02 – Menguji Nama yang Hanya Berisi Spasi

Pada uji coba W12-02, saya memasukkan nama yang hanya terdiri dari beberapa spasi, sedangkan email dan pesan diisi dengan data normal. Setelah formulir dikirim, spasi pada nama dihapus sehingga nilai nama menjadi kosong. Namun, sistem masih menerima data dan menampilkan halaman “Data berhasil diterima”.

**Hasil:** Belum berhasil. Sistem belum menolak nama yang hanya berisi spasi karena validasi server untuk nama kosong belum diterapkan.

### Uji Coba W12-03 – Menguji Email Tidak Valid

Pada uji coba W12-03, saya memasukkan email yang tidak valid, yaitu `david@`, sedangkan nama dan pesan diisi dengan data normal. Setelah formulir dikirim, sistem masih menerima data dan menampilkan halaman “Data berhasil diterima”.

**Hasil:** Belum berhasil. Sistem belum menolak email yang tidak valid karena validasi email pada sisi server belum diterapkan.

### Uji Coba W12-04 – Menguji Pesan Kosong atau Berisi Spasi

Pada uji coba W12-04, saya mengisi kolom nama dan email dengan data normal, sedangkan kolom pesan hanya diisi menggunakan beberapa spasi. Setelah formulir dikirim, bagian pesan menjadi kosong, tetapi sistem masih menampilkan halaman Data berhasil diterima.

**Hasil:** Belum berhasil. Sistem belum dapat menolak pesan kosong karena validasi pesan pada sisi server belum diterapkan.

Pada uji coba W12-05, saya memasukkan nama dengan panjang 80 karakter, sedangkan email dan pesan diisi dengan data normal. Setelah formulir dikirim, nama 80 karakter berhasil diterima dan ditampilkan pada halaman hasil.

Hasil: Berhasil. Nama dengan panjang 80 karakter dapat diterima dan ditampilkan oleh sistem.

### Uji Coba W12-06 – Menguji Pesan dengan Panjang 500 Karakter

Pada uji coba W12-06, saya memasukkan nama David, email davidkhh10@gmail.com, dan pesan yang terdiri dari tepat 500 huruf A. Setelah formulir dikirim, sistem berhasil menerima dan menampilkan data tersebut.

**Hasil:** Berhasil. Sistem dapat menerima pesan dengan panjang tepat 500 karakter sesuai batas maksimal yang ditentukan.

### Uji Coba W12-06 – Menguji Pesan dengan Panjang 501 Karakter

Pada uji coba ini, saya memasukkan pesan yang terdiri dari 501 huruf A. Setelah formulir dikirim, sistem menolak data dan menampilkan pesan “Pesan maksimal 500 karakter.”

**Hasil:** Berhasil. Sistem dapat menolak pesan yang melebihi batas maksimal 500 karakter.

### Uji Coba W12-07 – Menguji Email dengan Panjang 120 Karakter

Pada uji coba W12-07, saya memasukkan alamat email dengan panjang tepat 120 karakter. Nama dan pesan diisi dengan data normal. Setelah formulir dikirim, sistem berhasil menerima dan menampilkan alamat email tersebut.

**Hasil:** Berhasil. Sistem dapat menerima email dengan panjang tepat 120 karakter sesuai batas maksimal yang ditentukan.

Pada uji coba W12-07, saya memasukkan alamat email dengan panjang 121 karakter. Setelah formulir dikirim, sistem menolak data dan menampilkan pesan “Email maksimal 120 karakter.” Hasil: Berhasil. Sistem dapat membatasi panjang email maksimal 120 karakter.

Pada uji coba W12-08, saya memasukkan kode HTML `<b>Halo</b>` pada kolom pesan. Setelah data dikirim, kode tersebut ditampilkan sebagai teks biasa dan tidak dijalankan sebagai format HTML. Hasil: Berhasil. Sistem dapat menampilkan input HTML sebagai teks sehingga kode HTML dari pengguna tidak dijalankan.

### Uji Coba W12-09 – Mengakses `proses.php` Langsung dengan Metode GET

Pada uji coba W12-09, saya mencoba membuka `proses.php` secara langsung melalui address bar browser tanpa mengirim data melalui form. Sistem menolak permintaan tersebut dan menampilkan pesan “Gunakan form untuk mengirim data.”

**Hasil:** Berhasil. Sistem menolak akses langsung menggunakan metode GET dan menampilkan pesan bahwa data harus dikirim melalui form.