Tahap pertama adalah membuat aplikasi angular. Melalui terminal, jalankan perintah berikut:
ng new TugasAkhirSemester
Pastikan perangkat Anda terhubung internet saat melakukan instalasi. Gambar diatas menunjukkan bahwa saat insalasi, kita juga membuat file untuk mengatur router.
Setelah selesai pembuatan aplikasi,kemudian masuk ke project aplikasi kita seperti tampilan berikut:

![2](https://user-images.githubusercontent.com/62318591/88557946-19b03f80-d055-11ea-8a0a-580c321effb5.PNG)

Membuat Halaman Baru
Halaman Login
Halaman login berfungsi untuk mengatur ke halaman mana pengguna akan diarahkan. Halaman login ter-registrasi dalam modul AppModule. Jalankan perintah berikut:
ng g c login
Perintah diatas menghasilkan struktur file seperti berikut:

![3](https://user-images.githubusercontent.com/62318591/88557949-1a48d600-d055-11ea-8e38-7ae89f64cbbd.png)

Selanjutnya kita akan membuat halaman baru untuk halaman utama buku-alamat. Jalankan perintah berikut:
ng g c buku-alamat
Perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul BukuAlamatModule.
Sesuai dengan desain awal,kita akan membuat tampilan projectuas. Jalankan perintah berikut:
ng g c buku-alamat/projectuas
Perintah diatas akan membuat folder buku-alamat/projectuas untuk menampilkan halaman daftar alamat. 
File yang dihasilkan oleh perintah diatas adalah:

![4](https://user-images.githubusercontent.com/62318591/88557954-1b7a0300-d055-11ea-8f91-a06024dd1df3.PNG)

Jalankan perintah berikut untuk memasang Material Design:
ng add @angular/material
Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang.
Buatlah file pada material/material.ts dan isi dengan kode berikut:

![5a](https://user-images.githubusercontent.com/62318591/88557957-1c129980-d055-11ea-80b6-4d483453cd7e.PNG)
![5b](https://user-images.githubusercontent.com/62318591/88557964-1d43c680-d055-11ea-8089-6d7acaff0215.PNG)

Berikutnya buka file app.module.ts dan import modul-modul material design.

![6](https://user-images.githubusercontent.com/62318591/88557970-1e74f380-d055-11ea-83cf-8cda280f5b41.PNG)

Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.
Buka file app.component.html dan sesuaikan kode seperti berikut:

![7](https://user-images.githubusercontent.com/62318591/88557974-1fa62080-d055-11ea-96d5-22f27c653146.PNG)

Kemudian buka file app.routing-module.ts dan sesuaikan kode menjadi seperti berikut:

![8](https://user-images.githubusercontent.com/62318591/88557978-216fe400-d055-11ea-92f8-2325c7cd1a67.PNG)

Halaman akan diarahkan ke path login jika tidak ada path yang terdeteksi. Sementara itu, path login akan mengarah ke komponen LoginComponent. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts.
Jalankan aplikasi maka muncul tampilan berikut:

![9](https://user-images.githubusercontent.com/62318591/88557986-2339a780-d055-11ea-857b-cae14940a86c.png)

‘Selamat Datang Angular' berada dalam file app.component.ts sedangkan ‘Login Works!' berada dalam file ‘login.component.ts'. 
Positive:
Berikutnya kita hanya akan menyisakan <router-outlet></router-outlet> pada file app.component.html.
Buka file app-routing.module.ts dan sesuaikan kode menjadi seperti berikut:

![10](https://user-images.githubusercontent.com/62318591/88557901-0bfaba00-d055-11ea-88dc-bbaed33ebe6a.PNG)

Terdapat tambahan loadChildren yang berfungsi untuk menghubungkan sebuah path dengan modul lain yakni BukuAlamatModule. Artinya, jika path /buku-alamat aktif maka modul BukuAlamatModule juga akan aktif.
Berikutnya kita perlu untuk menambahkan router pada BukuAlamatModule. Buka file buku-alamat/buku-alamat.module.ts dan sesuaikan kode seperti berikut:

![11](https://user-images.githubusercontent.com/62318591/88557908-0e5d1400-d055-11ea-9647-baf1edea66fb.PNG)

Path diatas tidak didefinisikan khusus sehingga path untuk mengaktifkan BukuAlamatModule adalah /buku-alamat.
Berikutnya adalah mengarahkan halaman default untuk aplikasi buku-alamat dengan halaman projectuas. Update file manager.module.ts menjadi seperti berikut:

![12](https://user-images.githubusercontent.com/62318591/88557910-0ef5aa80-d055-11ea-8198-4aa35d592274.PNG)

Jalankan aplikasi dengan mengakses path localhost:4200/buku-alamat maka akan muncul tampilan berikut:

![13](https://user-images.githubusercontent.com/62318591/88557912-1026d780-d055-11ea-840e-fe7db35d7ace.PNG)

Selanjutnya Desain UI Login

Buka file login.component.tsdan sesuaikan kode menjadi seperti berikut:

![14](https://user-images.githubusercontent.com/62318591/88557921-12893180-d055-11ea-8fcf-7c3633c9db68.PNG)

berikutnya buka file login.component.html:

![15](https://user-images.githubusercontent.com/62318591/88557928-1452f500-d055-11ea-8c45-f0e6baa3f985.PNG)

Jangan lupa untuk menambahkan modul FormsModule pada app.module.ts agar [(ngModel)] dapat berjalan.
Hasil perubahan kode diatas adalah sebagai berikut:

![16](https://user-images.githubusercontent.com/62318591/88557931-15842200-d055-11ea-8887-0291b8c83eb1.PNG)

Selanjutnya kita akan membuat Desain UI Aplikasi buku-alamat

Buka file buku-alamat.component.html kemudian isi dengan kode berikut:

![17](https://user-images.githubusercontent.com/62318591/88557936-161cb880-d055-11ea-9d87-db9ae292e2b3.PNG)

Buka file buku-alamat.component.css dan isi dengan kode berikut:

![18](https://user-images.githubusercontent.com/62318591/88557941-174de580-d055-11ea-97d3-d5c515a326ba.PNG)

PERHATIAN! Pastikan Anda sudah melakukan import variabel MaterialDesign dan memasangnya pada manager.module.ts. Perhatikan bagian Memasang Material Design.
Kode di atas akan menghasilkan tampilan seperti berikut ini:

![19](https://user-images.githubusercontent.com/62318591/88557943-17e67c00-d055-11ea-85a8-209838a56cbd.PNG)


