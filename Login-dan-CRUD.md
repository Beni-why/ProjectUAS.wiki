Sedikit penjelasan tentang angular dan codeigniter
Angular adalah AngularJS adalah open source web application framework. Ini awalnya dikembangkan tahun 2009 oleh Misko Hevery dan Adam Abrons. dan sekarang dikelola oleh Google. Sedangkan codeigniter adalah aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal.

pertama kita membuat folder TugasAkhirSemester melalui command line(cmd) dengan perintah ng new TugasAkhirSemester,nama folder tidak boleh mengunakan garis bawah.

kemudian akan muncul Would you like to add Angular routing? (y/N).

 maka selanjutnya ketik y kemudian enter.

kemudian pilih css kemudian enter lagi.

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

selanjutnya kita akan membuat CRUD di bagian projectuasnya

Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan tambahkan import {MatToolbarModule} from '@angular/material/toolbar'; dan MatToolbarModule seperti pada kode program berikut:

![4](https://user-images.githubusercontent.com/62318591/79060835-d6071500-7cb3-11ea-9429-3d20753352b6.PNG)

selanjutnya buka buku-alamat.component.html kemudian tambah kode program seperti berikut,tampilan ini di gunakan untuk mengubah tampilan utama pada web buku alamat.

![5](https://user-images.githubusercontent.com/62318591/79060836-d7d0d880-7cb3-11ea-8a17-404b87fe5bba.PNG)

selanjutnya membuat toolbar yaitu kita akan menambahkan tombol buat alamat.pertama buka buku-alamat.component.css kemudian tambahkan kode program berikut:

![6](https://user-images.githubusercontent.com/62318591/79060837-d8696f00-7cb3-11ea-9701-96b0b84e2cf4.PNG)

pada app.module.ts tambahkan import {MatButtonModule} from '@angular/material/button'; dan MatButtonModule, seperti pada gambar:

![7](https://user-images.githubusercontent.com/62318591/79060838-d9020580-7cb3-11ea-822b-6eed6ea12ee0.PNG)

kemudian buka buku-alamat.component.html kemudian tambahkan kode program seperti berikut ini:

![8](https://user-images.githubusercontent.com/62318591/79060839-da333280-7cb3-11ea-8169-f9331aa9904e.PNG)

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![9](https://user-images.githubusercontent.com/62318591/79060840-dacbc900-7cb3-11ea-81a1-81570eac7acb.PNG)

Membuat desain card pada app.component.html seperti kode program di bawah. Gambar pada matListAvatar mengarah pada folder src/assets.Anda perlu memindahkan gambar dengan nama avatar.png ke dalam foldef buku-alamat >> src >> assets agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![10](https://user-images.githubusercontent.com/62318591/79060841-dc958c80-7cb3-11ea-90a7-a547f8e30ebb.PNG)

Agar tampilan lebih menarik maka tambahkan CSS pada buku-alamat.component.css. CSS container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![11](https://user-images.githubusercontent.com/62318591/79060842-ddc6b980-7cb3-11ea-92ab-6c2b0fc9a2cc.PNG)

Membuat List Menu List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file buku-alamat.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode import {MatMenuModule} from '@angular/material/menu'; dan MatMenuModule pada bagian berikut ini: Pada app.module.ts

![12](https://user-images.githubusercontent.com/62318591/79060843-def7e680-7cb3-11ea-9a64-9e2de96ee9d6.PNG)

sedangkan pada buku-alamat.component.html tambahkan kode seperti berikut:

![13](https://user-images.githubusercontent.com/62318591/79060845-e0291380-7cb3-11ea-9a36-1bb596484321.PNG)

Dialog Penambahan Alamat Aplikasi ini menggunakan MatDialog untuk menambahkan data baru.Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts seperti gambar di bawah

![14](https://user-images.githubusercontent.com/62318591/79060847-e1f2d700-7cb3-11ea-9dd3-9fd5fb798d66.PNG)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah ng generate buku-alamat/tambah-alamat.Pastikan terminal sudah mengarah pada project Angular.

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru yaitu import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component'; Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts

![16](https://user-images.githubusercontent.com/62318591/79060849-e5865e00-7cb3-11ea-9cc7-b40e87c776d0.PNG)

selanjutnya membuat desain tampilan pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![17](https://user-images.githubusercontent.com/62318591/79060851-e7502180-7cb3-11ea-8da4-a9711fbe70d5.PNG)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file buku-alamat.component.ts.

![18](https://user-images.githubusercontent.com/62318591/79060853-e919e500-7cb3-11ea-9aaf-b9513e940d6e.PNG)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file buku-alamat.component.html.

![19](https://user-images.githubusercontent.com/62318591/79060854-e9b27b80-7cb3-11ea-820c-6e7517a32f49.PNG)

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut: Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal. ng generate component detail-alamat Tambahkan kode HTML berikut ini pada detail-alamat.component.html:


![20](https://user-images.githubusercontent.com/62318591/79060855-eae3a880-7cb3-11ea-9710-5e4a0339a4db.PNG)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada buku-alamat.component.ts dan buat juga fungsi untuk membuka dialog.

![21](https://user-images.githubusercontent.com/62318591/79060797-ace68480-7cb3-11ea-81cd-3c22be438558.PNG)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![22](https://user-images.githubusercontent.com/62318591/79060798-af48de80-7cb3-11ea-8a04-372d259655c6.PNG)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular. ng g c buku-alamat/dialog-konfirmasi Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada buku-alamat.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![23](https://user-images.githubusercontent.com/62318591/79060799-b07a0b80-7cb3-11ea-9a17-06b652b32fef.PNG)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![24](https://user-images.githubusercontent.com/62318591/79060800-b243cf00-7cb3-11ea-9998-a81007f5d484.PNG)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![25](https://user-images.githubusercontent.com/62318591/79060801-b40d9280-7cb3-11ea-98bf-afdf1abd7e1e.PNG)

selanjutnya adalah membuat Api mwngunakan codeigniter mewajibkan untuk memiliki aplikasi xampp yang di dalam nya sudah ada apache dan mysql. 

![52](https://user-images.githubusercontent.com/62318591/79085357-7156c380-7d62-11ea-8a26-6e86d88731f8.PNG)

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. pidahkan file ke dalam fokdel htdoc yang berada di folder xampp kemudian remane menjaid rest-api.

Mengatur Koneksi HTTP Angular Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![26](https://user-images.githubusercontent.com/62318591/79060802-b53ebf80-7cb3-11ea-9f9a-c78f393dc3aa.PNG)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api melalui terminal. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.Selanjutnya adalah membuat fungsi pada api.service.ts.

![27](https://user-images.githubusercontent.com/62318591/79060803-b66fec80-7cb3-11ea-8a7d-f66631709b00.PNG)

Setelah itu, memanggil data pada server melalui komponen buku-alamat.component.ts. Tambahkan kode berikut ini pada file buku-alamat.component.ts.

![28](https://user-images.githubusercontent.com/62318591/79060804-b7a11980-7cb3-11ea-804d-6adcf4657f5f.PNG)

Terdapat tiga bagian kode yang harus ditambahkan pada file buku.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network apabila status terlihat "OK" berarti aplikasi angular sudah berjalan dengan baik.

Menampilkan Data Server Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular.

Menyediakan Data pada API Kita kembali pada aplikasi API Codeigniter.

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.kemudian buat tabel seperti pada gambar berikut kemudian Buatlah data sample dengan mengeksekusi kode sql berikut ini: INSERT INTO alamat (id, nama, hp, email, alamat, kota, propinsi,kodepos) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

![29](https://user-images.githubusercontent.com/62318591/79060805-b8d24680-7cb3-11ea-89e4-7965b7a9846d.PNG)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![30](https://user-images.githubusercontent.com/62318591/79060806-ba037380-7cb3-11ea-8e4c-6af739c8f867.PNG)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![31](https://user-images.githubusercontent.com/62318591/79060807-ba9c0a00-7cb3-11ea-9747-ac9bf6338160.PNG)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

Menampilkan Data pada Aplikasi Angular Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular.

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

![32](https://user-images.githubusercontent.com/62318591/79060808-bb34a080-7cb3-11ea-8419-e7bd7c4d0c6c.PNG)

kedua, Update file buku-alamat.component.ts.

![33](https://user-images.githubusercontent.com/62318591/79060809-bcfe6400-7cb3-11ea-96e4-99504ff46530.PNG)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![34](https://user-images.githubusercontent.com/62318591/88561217-4f572780-d059-11ea-838c-9a2314469121.PNG)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:

![35](https://user-images.githubusercontent.com/62318591/79060812-bec82780-7cb3-11ea-8cf1-3edf1795172c.PNG)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

![46](https://user-images.githubusercontent.com/62318591/88561222-5120eb00-d059-11ea-9db9-bd5b28c13e41.PNG)

Menambahkan Data Baru Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![37](https://user-images.githubusercontent.com/62318591/79060814-c12a8180-7cb3-11ea-9997-4d525a317308.PNG)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![38](https://user-images.githubusercontent.com/62318591/79060815-c25bae80-7cb3-11ea-8eea-b6f3413dcf95.PNG)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:



![39](https://user-images.githubusercontent.com/62318591/79060816-c38cdb80-7cb3-11ea-8bbb-e76c2b1494bd.PNG)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan import { FormsModule, ReactiveFormsModule } from '@angular/forms';

Membuat List Daftar Alamat Otomatis Diperbarui Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.tsdan tambahkan kode berikut : buatAlamat() { const dialogRef = this.dialog.open(TambahAlamatComponent, { width: '450px',
}); dialogRef.afterClosed().subscribe(result => { this.getData(); // data diambil lagi dari server saat dialog tertutup }); }

Menampilkan Data Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![40](https://user-images.githubusercontent.com/62318591/79060817-c4257200-7cb3-11ea-8268-07e2495c9765.PNG)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![41](https://user-images.githubusercontent.com/62318591/79060818-c687cc00-7cb3-11ea-8931-2e617f8e0b30.PNG)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data. Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![42](https://user-images.githubusercontent.com/62318591/79060819-c8518f80-7cb3-11ea-9787-e346a5284f8b.PNG)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML. Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![43](https://user-images.githubusercontent.com/62318591/79060820-c982bc80-7cb3-11ea-97ae-6364a3608f4f.PNG)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

Memperbarui Data Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![44](https://user-images.githubusercontent.com/62318591/79060822-ca1b5300-7cb3-11ea-88d3-286dd4a346d2.PNG)

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![45](https://user-images.githubusercontent.com/62318591/79060823-cb4c8000-7cb3-11ea-9c84-43506c59db70.PNG)

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![46](https://user-images.githubusercontent.com/62318591/79060824-cbe51680-7cb3-11ea-84b9-6bc194b7e2f2.PNG)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![47](https://user-images.githubusercontent.com/62318591/79060825-cd164380-7cb3-11ea-9a9f-a3e372ad545e.PNG)

Menghapus Data Untuk menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![48](https://user-images.githubusercontent.com/62318591/79060826-cee00700-7cb3-11ea-87c6-07dd1855e9da.PNG)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![49](https://user-images.githubusercontent.com/62318591/79060828-d0113400-7cb3-11ea-95f9-649bf6bf1256.PNG)

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini: ng build --base-href ./

![50](https://user-images.githubusercontent.com/62318591/79060829-d1426100-7cb3-11ea-88cf-130543a3464c.PNG)

untuk contoh tampilan awal dari web adalah seperti berikut :

untuk masuk gunakan email beniwahyono@gmail.com

![log](https://user-images.githubusercontent.com/62318591/88645361-39477680-d0ee-11ea-8471-55fa1047f640.PNG)

sedangkan tampilan setelah masuk adalah seperti berikut:

![46](https://user-images.githubusercontent.com/62318591/88561222-5120eb00-d059-11ea-9db9-bd5b28c13e41.PNG)


Untuk tutorial membuat rest api pertama kita buat dulu database yang akan kita gunakan,dan buat tabel alamat di dalamnya seperti tampilan berikut:

![20](https://user-images.githubusercontent.com/62318591/88642553-d6081500-d0ea-11ea-916b-f5f1163b0d0d.PNG)

Kemudian buka file code igniter yang sudah kita download sebelumnya,kemudian buka folder app > kemudian folder config > buka file database.php dan ubah menjadi seperti berikut:

![21](https://user-images.githubusercontent.com/62318591/88642557-d7394200-d0ea-11ea-97a5-46bcfc00d451.PNG)

Disini akan menghubungkan ke database
Seelanjutnya kita buat fungsi CRUD nya di dalam folder controller,buatlah controller dengan nama Api.php,dan ketikan coding seperti berikut:


![22](https://user-images.githubusercontent.com/62318591/88642546-d30d2480-d0ea-11ea-959c-3eff94f86b1c.PNG)

Ketika kita akan membuat validasi login,kita juga perlu membuat controller login juga,jadi fungsi rest api disini sebagai jembatan dari aplikasi web yang kita buat dengan databasenya.



