**Tutorial Membuat Form Login Dengan Framework CodeIgniter4 Dan Tampilan Bootstrap Sederhana**

1.Untuk memulai,download framework Codeigniter4 terlebih dahulu linknya di: https://codeigniter.com/user_guide/installation/index.html


<img width="955" alt="1 1" src="https://user-images.githubusercontent.com/62320636/86607949-1edd1a00-bfd4-11ea-9906-4db6127a22f6.PNG">

2.Setelah download extract file hasil download, letakkan di document root web yang akan dibuat,copy semua file dan folder yang ada di folder framework4.0.3 lalu letakan pada (C:\xampp\htdocs\)


<img width="730" alt="1" src="https://user-images.githubusercontent.com/62320636/86608129-58158a00-bfd4-11ea-8f01-1b567591fb92.PNG">

3.Rename lah nama tersebut dengan project yang ingin kita buat


<img width="589" alt="2" src="https://user-images.githubusercontent.com/62320636/86608239-77141c00-bfd4-11ea-96ac-23f5bead8bbf.PNG">

4.Lalu nyalakan XAMPP 


<img width="504" alt="3" src="https://user-images.githubusercontent.com/62320636/86608676-0e796f00-bfd5-11ea-9a51-065071147262.PNG">

5.Untuk menjalankan gunakan command line console masuk ke folder aplikasi anda, misalnya (C:\xampp\htdocs\sistemlogin) kemudian tuliskan perintah: php spark serve


<img width="435" alt="4" src="https://user-images.githubusercontent.com/62320636/86608766-2bae3d80-bfd5-11ea-8992-06226c11ff47.PNG">

6.Isi dari file tersebut 


<img width="482" alt="5" src="https://user-images.githubusercontent.com/62320636/86608989-76c85080-bfd5-11ea-95ab-4b43e7eed8e1.PNG">

7.Ketika berhasil download Codeigniter4 maka tampilan seperti ini jika dibuka 


<img width="629" alt="6" src="https://user-images.githubusercontent.com/62320636/86609080-9bbcc380-bfd5-11ea-8389-c1fdd971216e.PNG">

8.Perintah selanjutnya adalah silahkan membuat database dengan nama sesuai project kalian,contoh disini saya menggunakan nama database (dbsistemlogin)


<img width="770" alt="7" src="https://user-images.githubusercontent.com/62320636/86609219-d58dca00-bfd5-11ea-9f64-835e9f7c2abb.PNG">

9.Buat sebuah tabel dengan nama user. Struktur tabelnya sebagai berikut 


<img width="956" alt="7 1 8" src="https://user-images.githubusercontent.com/62320636/86609273-f0f8d500-bfd5-11ea-8556-39b7308c7e15.PNG">

10.Disini saya telah membuat beberapa user nama,email dan password yang akan digunakan pada menu login nanti.


<img width="945" alt="8" src="https://user-images.githubusercontent.com/62320636/86609306-fe15c400-bfd5-11ea-954f-c41002201dcc.PNG">

11.Selanjutnya adalah menghubungkan antar database dan project Codeigniter4 dengan sesuai apa nama database yang telah dibuat,App>Config>Database


<img width="376" alt="9" src="https://user-images.githubusercontent.com/62320636/86609863-be031100-bfd6-11ea-9aa8-2cb496c5a277.PNG">

 **`info`**
Controller adalah barisan kode yang bertugas memproses request yang datang dari user melewati browser dan URL tertentu, dimana Controller mengambil data dan informasi melalui Model atau resource lainnya. Setelah itu Controller menampilkan hasil dari prosesnya ke dalam View sebagai response dari request.

12.Langkah selanjutnya adalah membuat modelnya. Buat sebuah file dengan nama M_User.php, 


<img width="537" alt="10" src="https://user-images.githubusercontent.com/62320636/86610338-67e29d80-bfd7-11ea-84d8-3c998f6159f2.PNG">


Fungsi get() berguna untuk melakukan query ke tabel user berdasarkan username yang diinput pada form login. 

13.Perintah berikutnya membuat file pada controller


<img width="151" alt="11 1" src="https://user-images.githubusercontent.com/62320636/86610871-1ab2fb80-bfd8-11ea-83dd-f99d682ef6d9.PNG">

14.Pada controller viewnya untuk mereturnnya kita membuat file terlebih dahulu untuk menampilkan tampilan login form tersebut


<img width="298" alt="17" src="https://user-images.githubusercontent.com/62320636/86611356-c2c8c480-bfd8-11ea-8c87-e31795b7fb71.PNG">

15.Lalu membuat file tersebut


<img width="165" alt="12" src="https://user-images.githubusercontent.com/62320636/86611435-daa04880-bfd8-11ea-8c9f-9f00af7207c1.PNG">

16.Disini saya menggunkan template dari bootstrap yang sederhana silahkan diakses https://getbootstrap.com/


<img width="945" alt="13" src="https://user-images.githubusercontent.com/62320636/86611543-ff94bb80-bfd8-11ea-9c99-38a5ca2194c5.PNG">

<img width="610" alt="14" src="https://user-images.githubusercontent.com/62320636/86611582-0cb1aa80-bfd9-11ea-9999-a2ba39cd41c3.PNG">

*Jika diakses maka tampilan seperti ini dengan localhost:8080/login sesuai dengan nama project kalian masing-masing


<img width="488" alt="login" src="https://user-images.githubusercontent.com/62320636/86612509-6b2b5880-bfda-11ea-9e19-5c5043342403.PNG">

17.Pada file form_login.php silahkan diisi dengan script template bootstrap tersebut


<img width="685" alt="15" src="https://user-images.githubusercontent.com/62320636/86611654-2b17a600-bfd9-11ea-81e5-837a97fdf919.PNG">

18.Lalu kasih code base_url() yang akan menghasilkan sebuah url dasar berdasarkan konfigurasi diisi pada config.php.


<img width="474" alt="baru ini" src="https://user-images.githubusercontent.com/62320636/86612695-b6456b80-bfda-11ea-9017-a72a6d45ebf6.PNG">

19.Lalu jangan lupa kasih name pada masing script untuk pemanggilan pada login form dengan database 


<img width="503" alt="16" src="https://user-images.githubusercontent.com/62320636/86612834-e987fa80-bfda-11ea-90a5-015bbe5d3942.PNG">

20.Kode dibawah ini berfungsi untuk memanggil fungsi get() yang ada di login.php controller untuk mendapatkan data user yang ada didatabase berdasarkan username dan redirect ke halaman selanjutnya 


<img width="512" alt="18" src="https://user-images.githubusercontent.com/62320636/86613254-85196b00-bfdb-11ea-8cb0-d70426f0250c.PNG">

21.Kode dibawah ini adalah untuk membuat session flashdata. Session ini sifatnya hanya sementara, jadi ketika sudah dibaca, maka akan otomatis terhapus dan memberi tahu  jika salah tetap di halaman login dan akan muncul peringatan (warning).


<img width="520" alt="19" src="https://user-images.githubusercontent.com/62320636/86613489-e17c8a80-bfdb-11ea-9c0e-c51ef259bcad.PNG">

22.Langkah Selanjutnya adalah membuat halaman baru ketika user berhasil login makan aka ke redirect ke halaman baru ,dengan langkah sebagai berikut


<img width="159" alt="20" src="https://user-images.githubusercontent.com/62320636/86613665-1e488180-bfdc-11ea-9dac-793f52a1b918.PNG">

23.Disini saya menggunakan template pada bootstrap lagi dengan tampilan seperti ini


<img width="957" alt="Jumbotron" src="https://user-images.githubusercontent.com/62320636/86613774-3d471380-bfdc-11ea-935a-a151b861b746.PNG">

24.Lalu pada views,file halaman_login.php diisi dengan script code template pada bootstrap tersebut 


<img width="687" alt="21" src="https://user-images.githubusercontent.com/62320636/86613905-67003a80-bfdc-11ea-975a-9d317dc69e0b.PNG">

25.Pada langkah 21 pada form_login untuk memunculkan warning pada tampilan yang apabila user salah memasukan email atau password kasih code sebagai berikut:


<img width="519" alt="24" src="https://user-images.githubusercontent.com/62320636/86614425-2ce36880-bfdd-11ea-9f13-1460d8d252a8.PNG">

26.Mari kita coba langkah  dengan login atau password yang salah dan keredirect kehalaman login dengan memunculkan warning


<img width="960" alt="23" src="https://user-images.githubusercontent.com/62320636/86614488-4b496400-bfdd-11ea-9247-f0aec6cca7d6.PNG">

27.Jika user melakukan email dan password yang benar maka akan ke redirect kehalaman_login.php pada views 


<img width="960" alt="26" src="https://user-images.githubusercontent.com/62320636/86614614-7a5fd580-bfdd-11ea-9445-5546e0a1292a.PNG">

28.Selanjutnya adalah jika user logout maka akan kembali ke menu login awalan tersebut dengan code:


<img width="565" alt="27 1" src="https://user-images.githubusercontent.com/62320636/86614729-a5e2c000-bfdd-11ea-95bf-52964325f5c7.PNG">

29.Pada Views juga dibuat agar button logout tersebut berhasil digunakan dengan base_url() kehalaman login form


<img width="685" alt="28" src="https://user-images.githubusercontent.com/62320636/86614900-e3dfe400-bfdd-11ea-8957-ce1442102fb2.PNG">

30.Maka hasil tampilan awalanya kembali semula seperti awal


<img width="764" alt="29" src="https://user-images.githubusercontent.com/62320636/86614990-0671fd00-bfde-11ea-8b48-d47e7e3e02f9.PNG">


**Terima Kasih,Semoga Bermanfaat 👍** 