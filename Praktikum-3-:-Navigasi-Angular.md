Nama : David Edy Kuncoro 

NIM  : 1800016058

Kelas Praktikum : E

* Langkah - Langkah Navigasi Angular : 

**Pertama : **

  Buka terlebih Git Bash di folder project [tekweb1800016058], seperti berikut ini : 

![satu](https://user-images.githubusercontent.com/62317435/78127429-5a4cd300-743e-11ea-9ef4-1c70c5547db7.jpg)

  kemudian masukan perintah seperti berikut ini : 

 * ng generate component pages/praktikum1

![Awal](https://user-images.githubusercontent.com/62317435/78122913-9892c400-7437-11ea-9ae2-f087e00675a7.jpg)

* ng generate component pages/praktikum2

![Yang kedua](https://user-images.githubusercontent.com/62317435/78123052-ced04380-7437-11ea-892b-a1a0a92a680b.jpg)

* ng generate component pages/praktikum3

![ke3](https://user-images.githubusercontent.com/62317435/78123117-e5769a80-7437-11ea-8f6e-8cb0239fedd9.jpg)

**Kedua : **

   Setelah itu cek di Folder Pages apakah sudah ada 3 folder yang baru di create tadi. Seperti berikut ini : 

![4](https://user-images.githubusercontent.com/62317435/78123130-e90a2180-7437-11ea-8d66-5f94578c58ac.jpg)

**Ketiga**

  Kemudian buka app-routing.module.ts . Seperti berikut ini : 

![5](https://user-images.githubusercontent.com/62317435/78123135-ec9da880-7437-11ea-8062-890ed7c0e0fa.jpg)

  Setelah itu buat patch seperti berikut ini : 

{
	path:'praktikum1',
	component: Praktikum1Component
},
{
	path:'praktikum2',
	component: Praktikum2Component
},
{
	path:'praktikum3',
	component: Praktikum3Component
}

![6](https://user-images.githubusercontent.com/62317435/78123148-f1625c80-7437-11ea-8da3-aa69b21e73c3.jpg)

  Berikut nya melakukan Import seperti berikut ini : 

import { Praktikum1Component } from './pages/praktikum1/praktikum1.component'

import { Praktikum2Component } from './pages/praktikum2/praktikum2.component'

import { Praktikum3Component } from './pages/praktikum3/praktikum3.component'


![7](https://user-images.githubusercontent.com/62317435/78123157-f58e7a00-7437-11ea-8b2b-2b334ed2fb51.jpg)

**Keempat**

  Buka app.modules.ts untuk melihat import dan declarations yang telah kita buat. Seperti berikut ini : 

![8](https://user-images.githubusercontent.com/62317435/78123171-f9ba9780-7437-11ea-914f-acfb08437953.jpg)

![9](https://user-images.githubusercontent.com/62317435/78123189-ff17e200-7437-11ea-8f27-573d2ae7e90c.jpg)

**Kelima**

  Buka Halaman Utama, seperti berikut ini : 

![kesepuluh](https://user-images.githubusercontent.com/62317435/78123288-253d8200-7438-11ea-85c8-13c4293ed55b.jpg)

  Kemudian Tambahkan href="" routerLink="/praktikum1" pada bagian <a>. Seperti berikut ini : 

![11](https://user-images.githubusercontent.com/62317435/78123322-2ec6ea00-7438-11ea-882c-18482b5fe171.jpg)

  Lakukan hal yang sama untuk praktikum 2 dan praktikum 3. 

![duabelas](https://user-images.githubusercontent.com/62317435/78123452-603fb580-7438-11ea-9cc7-2aa05e5ce0c4.jpg)

  Tambahkan code (< router-outlet></router-outlet >) untuk mengatur tata letak bagian, seperti berikut ini : 

![13](https://user-images.githubusercontent.com/62317435/78126957-8582f280-743d-11ea-95a0-3616ecf3284f.jpg)

  Dan tambahkan juga code <a href=""routerLink="/">Kembali < /a > untuk kembali seperti berikut ini : 

![empatbelas](https://user-images.githubusercontent.com/62317435/78126966-8ae03d00-743d-11ea-94e0-83e12659210c.jpg)

**Keenam**

  Buka Folder praktikum 1, dan buka praktikum1.component.html seperti berikut ini : 

![15](https://user-images.githubusercontent.com/62317435/78126980-90d61e00-743d-11ea-8965-9eed11789b5e.jpg)

  Lakukan hal yang sama untuk praktikum 2 : 

![16](https://user-images.githubusercontent.com/62317435/78126991-959ad200-743d-11ea-97dd-153622bab1a5.jpg)

  Lakukan hal yang sama untuk praktikum 3 :

![17](https://user-images.githubusercontent.com/62317435/78127002-9895c280-743d-11ea-8d2c-bef2e820417c.jpg)

**Ketujuh**

  Kemudian buka browser dan ketik localhost:4200. Akan muncul tampilan layar otomatis seperti berikut ini : 

![18](https://user-images.githubusercontent.com/62317435/78127009-9af81c80-743d-11ea-8af5-3c8c3682aa86.jpg)

  Kemudian kita mencoba untuk mengklik praktikum 1, dan akan muncul tampilan tambahan seperti berikut ini  : 

![19](https://user-images.githubusercontent.com/62317435/78127017-9e8ba380-743d-11ea-89b4-9373aba654dc.jpg)

  Kemudian kita mencoba untuk mengklik praktikum 2, dan akan muncul tampilan tambahan seperti berikut ini  : 

![20](https://user-images.githubusercontent.com/62317435/78127023-a1869400-743d-11ea-80a3-129875cbf0d7.jpg)

  Kemudian kita mencoba untuk mengklik praktikum 3, dan akan muncul tampilan tambahan seperti berikut ini  : 

![21](https://user-images.githubusercontent.com/62317435/78127027-a4818480-743d-11ea-80a6-eef054a4e87c.jpg)


* Langkah - Langkah Ngepush Project : 

  Pada Praktikum kemarin saya lupa melakukan push. Dan pada kali ini saya akan menjelaskan sedikit tentang cara npush : 

**Pertama**

  Masukkan perintah git init seperti berikut ini : 

![1](https://user-images.githubusercontent.com/62317435/78148501-1f0ecc00-745f-11ea-9f18-aa11fdbf8a91.JPG)

  Masukkan perintah git status seperti berikut ini : 

![2](https://user-images.githubusercontent.com/62317435/78148517-233ae980-745f-11ea-8bed-7a62a74ee1eb.JPG)

  Masukkan perintah git add . seperti berikut ini : 

![3](https://user-images.githubusercontent.com/62317435/78148521-246c1680-745f-11ea-86d7-71a7f6597cfc.JPG)

  Masukkan perintah git status lagi seperti berikut ini : 

![4](https://user-images.githubusercontent.com/62317435/78148546-29c96100-745f-11ea-94a7-8ea5278a4ae2.JPG)

  Masukkan perintah git commit -m "tekweb_uad1800016058" seperti berikut ini : 

![5](https://user-images.githubusercontent.com/62317435/78148553-2c2bbb00-745f-11ea-8f65-f7b64bd5e16a.JPG)

  Dan yang terakhir masukkan perintah git push -u origin master seperti berikut ini : 

![6](https://user-images.githubusercontent.com/62317435/78148572-31890580-745f-11ea-9bf4-3348654fe176.JPG)


