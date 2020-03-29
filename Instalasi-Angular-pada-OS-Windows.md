Nama : David Edy Kuncoro

NIM  : 1800016058

Tugas Praktikum Tekweb 2 

* Langkah Installasi Angular pada OS Windows :

1. Pastikan kita sudah menginstal aplikasi node js pada laptop. 

![Node js](https://user-images.githubusercontent.com/62317435/76924408-cab90780-6908-11ea-9b2f-e31385c37017.png)

2. Kemudian kita cek versi node js dan NPM pada laptop kita seperti berikut ini : 

![npm terbaru](https://user-images.githubusercontent.com/62317435/77844272-94fd0400-71cf-11ea-8b9b-f36bd56b5e44.JPG)

3. Setelah itu buka Cmd, lalu ketik " npm install -g @angular/cli " seperti berikut ini : 

![anglar](https://user-images.githubusercontent.com/62317435/77844339-371cec00-71d0-11ea-956c-8a1fc9d3f8bd.jpg)

      Gambar diatas merupakan contoh setelah selesai, menginstall angular. 

4. Setelah itu cek versi angular pada laptop anda dengan perintah " ng --version " seperti berikut ini : 

![versi](https://user-images.githubusercontent.com/62317435/77844430-ebb70d80-71d0-11ea-95b2-db62d5c39f03.jpg)

5. kemudian bikin project baru dengan perintah " ng new tekweb1800016058 "

![nomor](https://user-images.githubusercontent.com/62317435/77846903-84568900-71e3-11ea-82f0-b6cdbd1c536f.jpg)

![2](https://user-images.githubusercontent.com/62317435/77846973-dac3c780-71e3-11ea-97f4-9f6ba7bedc83.jpg)

![3](https://user-images.githubusercontent.com/62317435/77846982-eb743d80-71e3-11ea-81c6-1c2dec1271ad.jpg)

      Setelah selesai bikin project, maka otomatis akan terbuat folder seperti berikut ini : 

![folder](https://user-images.githubusercontent.com/62317435/77847132-f4194380-71e4-11ea-8328-eef0b8241978.JPG)

      Kemudian masuk kedalam folder tersebut dan lihat apakah isi filenya seperti berikut ini : 

![isi](https://user-images.githubusercontent.com/62317435/77847162-3478c180-71e5-11ea-9278-bd2675e7f048.JPG)

6. Terakhir masuk ke dalam direktori kemudian menjalankan program dengan perintah " ng serve atau ng s " seperti berikut ini : 

![ng s](https://user-images.githubusercontent.com/62317435/77847240-ac46ec00-71e5-11ea-8548-48dee7547c1c.JPG)


* Tugas nomor 3 : Buatlah file baru dengan nama "halaman-utama.html". 

Begini langkahnya : 

1. Pertama buat dulu codingan :  

< h1 > [Nama Mahasiswa] < /h1 >

< h3 >[NIM]< /h3 >

< ul >

< li >< a >Praktikum 3< /a >< /li >

< li >< a >Praktikum 4< /a >< /li >

..

[sampai dengan praktikum 10]

< ul >

      Seperti berikut ini : 

![codingan](https://user-images.githubusercontent.com/62317435/77847285-427b1200-71e6-11ea-9042-6c139c857d10.JPG)

      Jangan lupa save di folder yang sama, dengan nama halaman-utama.html


2. Kemudian buka folder project yang sudah anda bikin tadi. Lalu cari folder src, dan masuk ke folder app seperti berikut ini : 

![app](https://user-images.githubusercontent.com/62317435/77847381-dd73ec00-71e6-11ea-83db-d598bafc5c05.JPG)

3. Buka app.component.ts dengan text editor yang anda punya, sebagai contoh saya memiliki text editor sublime, jadi saya membukanya di sublime seperti berikut ini : 

![appts](https://user-images.githubusercontent.com/62317435/77847476-7acf2000-71e7-11ea-9dbe-deb63b836d49.JPG)

     Kemudian ubah bagian ini : 

   templateUrl: './app.component.html',

   styleUrls: ['./app.component.scss']

![sbelum](https://user-images.githubusercontent.com/62317435/77847537-f204b400-71e7-11ea-8b82-75ad9de1edd0.JPG)

     Menjadi : 

   templateUrl: './halaman-utama.html',

   styleUrls: ['./app.component.scss']

   seperti berikut ini : 

![appts](https://user-images.githubusercontent.com/62317435/77847476-7acf2000-71e7-11ea-9dbe-deb63b836d49.JPG)

4. Maka ketika kita mereload LocalHost:4200, akan otomatis berubah menjadi seperti berikut ini : 

![praktikun](https://user-images.githubusercontent.com/62317435/77847569-45770200-71e8-11ea-83fd-b0307fc6f114.JPG)
