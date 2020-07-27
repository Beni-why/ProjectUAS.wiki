Tahap pertama adalah membuat aplikasi angular. Melalui terminal, jalankan perintah berikut:
ng new TugasAkhirSemester
1.
Pastikan perangkat Anda terhubung internet saat melakukan instalasi. Gambar diatas menunjukkan bahwa saat insalasi, kita juga membuat file untuk mengatur router.
Setelah selesai pembuatan aplikasi,kemudian masuk ke project aplikasi kita seperti tampilan berikut:
2
Membuat Halaman Baru
Halaman Login
Halaman login berfungsi untuk mengatur ke halaman mana pengguna akan diarahkan. Halaman login ter-registrasi dalam modul AppModule. Jalankan perintah berikut:
ng g c login
Perintah diatas menghasilkan struktur file seperti berikut:
3
Selanjutnya kita akan membuat halaman baru untuk halaman utama buku-alamat. Jalankan perintah berikut:
ng g c buku-alamat
Perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul BukuAlamatModule.
Sesuai dengan desain awal,kita akan membuat tampilan projectuas. Jalankan perintah berikut:
ng g c buku-alamat/projectuas
Perintah diatas akan membuat folder buku-alamat/projectuas untuk menampilkan halaman daftar alamat. 
File yang dihasilkan oleh perintah diatas adalah:
4
Jalankan perintah berikut untuk memasang Material Design:
ng add @angular/material
Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang.
Buatlah file pada material/material.ts dan isi dengan kode berikut:
5
Berikutnya buka file app.module.ts dan import modul-modul material design.
6
Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.
Buka file app.component.html dan sesuaikan kode seperti berikut:
7
Kemudian buka file app.routing-module.ts dan sesuaikan kode menjadi seperti berikut:
8
Halaman akan diarahkan ke path login jika tidak ada path yang terdeteksi. Sementara itu, path login akan mengarah ke komponen LoginComponent. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts.
Jalankan aplikasi maka muncul tampilan berikut:
9
‘Selamat Datang Angular' berada dalam file app.component.ts sedangkan ‘Login Works!' berada dalam file ‘login.component.ts'. 
Positive:
Berikutnya kita hanya akan menyisakan <router-outlet></router-outlet> pada file app.component.html.
Buka file app-routing.module.ts dan sesuaikan kode menjadi seperti berikut:
10
Terdapat tambahan loadChildren yang berfungsi untuk menghubungkan sebuah path dengan modul lain yakni BukuAlamatModule. Artinya, jika path /buku-alamat aktif maka modul BukuAlamatModule juga akan aktif.
Berikutnya kita perlu untuk menambahkan router pada BukuAlamatModule. Buka file buku-alamat/buku-alamat.module.ts dan sesuaikan kode seperti berikut:
11
Path diatas tidak didefinisikan khusus sehingga path untuk mengaktifkan BukuAlamatModule adalah /buku-alamat.
Berikutnya adalah mengarahkan halaman default untuk aplikasi buku-alamat dengan halaman projectuas. Update file manager.module.ts menjadi seperti berikut:
12
Jalankan aplikasi dengan mengakses path localhost:4200/buku-alamat maka akan muncul tampilan berikut:
13
Selanjutnya Desain UI Login
Buka file login.component.tsdan sesuaikan kode menjadi seperti berikut:
14
berikutnya buka file login.component.html:
15
Jangan lupa untuk menambahkan modul FormsModule pada app.module.ts agar [(ngModel)] dapat berjalan.
Hasil perubahan kode diatas adalah sebagai berikut:
16
Selanjutnya kita akan membuat Desain UI Aplikasi buku-alamat
Buka file buku-alamat.component.html kemudian isi dengan kode berikut:
17
Buka file buku-alamat.component.css dan isi dengan kode berikut:
18
PERHATIAN! Pastikan Anda sudah melakukan import variabel MaterialDesign dan memasangnya pada manager.module.ts. Perhatikan bagian Memasang Material Design.
Kode di atas akan menghasilkan tampilan seperti berikut ini:
19

