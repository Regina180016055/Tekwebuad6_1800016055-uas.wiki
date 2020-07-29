**Nama : Regina Fitriani**
**Nim : 1800016055**
**Kelas : B**

# Cara Membuat Aplikasi Daftar Mahasiswa Dengan Menggunakan Angular Dan CodeIgniter 4 Sebagai Rest Api
Tugas kali ini adalah tugas uas yang harus membuat suatu aplikasi atau project sederhana yang mengandung CRUD dan dapat terhubung dengan halaman login yang telah dibuat. CodeIgniter untuk project saat ini digunakan membuat Rest Api yang berfungsi untuk komunikasi dengan database yang akan dibuat. Nah tanpa basa basi lagi langsung aja kita mulai eksekusinya 💯 

## Persiapan 
Apapun yang kita kerjakan pasti ada persiapannya kan, nah sekarang persiapan kita dalam membuat project ini adalah : 🥇 
1. Download CodeIgniter 4
2. Menyiapkan Angular
3. Menyiapkan aplikasi untuk membuat database
4. menyiapkan xampp

## Langkah Pembuatan 👍 
### A. Membuat Rest Api Menggunakan CodeIgniter 4
1. Menyiapkan codeigniter 4 serta menjalankannya php spark serve
![image](https://user-images.githubusercontent.com/62317330/88730010-4e102280-d15f-11ea-8fed-49747e2a5546.png)

2. Mengubah nama env menjadi .env dan mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)
![image](https://user-images.githubusercontent.com/62317330/88730173-b3fcaa00-d15f-11ea-8c73-59926effa634.png)

3. Membuat database baru
![image](https://user-images.githubusercontent.com/62317330/88730450-40a76800-d160-11ea-9240-3a68e60f9874.png)

4. Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini :
![image](https://user-images.githubusercontent.com/62317330/88730233-d7bff000-d15f-11ea-9555-1bf2f1f27371.png)

5. Pada folder Models silahkan buat file baru dengan nama Mtodo.php kemudian isi dengan kode berikut :
![image](https://user-images.githubusercontent.com/62317330/88730591-9f6ce180-d160-11ea-84ac-c27fa5d36e02.png)

6. Pada folder Controllers buat sebuah file dengan nama Todo.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut :
![image](https://user-images.githubusercontent.com/62317330/88730632-b90e2900-d160-11ea-8e75-efc36456b17c.png)

7. Buka file Routes.php pada folder app kemudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut :
![image](https://user-images.githubusercontent.com/62317330/88730695-e65ad700-d160-11ea-9d2e-545834954c50.png)

8. Buka file Mtodo.php dan tambahkan fungsi berikut ini :
![image](https://user-images.githubusercontent.com/62317330/88731421-48b3d780-d161-11ea-9096-66db8451601f.png)

9. Kemudian buka controller Todo.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.
![image](https://user-images.githubusercontent.com/62317330/88732111-7bf66680-d161-11ea-863b-31ddb4f9e065.png)

10. Menambahkan fungsi show dan edit pada controller
![Screenshot (203)](https://user-images.githubusercontent.com/62317330/88733368-e3141b00-d161-11ea-9e87-00dab6a7a6e4.png)

![Screenshot (204)](https://user-images.githubusercontent.com/62317330/88733378-e4454800-d161-11ea-85c6-12863068400f.png)

11. Menambah fungsi update pada file model Mtodo.php kemudian tambahkan fungsi updateTodo untuk melakukan update pada data.
![Screenshot (206)](https://user-images.githubusercontent.com/62317330/88735891-b3b1de00-d162-11ea-91f9-df460973b231.png)

12. Kemudian bukan file Todo.php dan tambahkan fungsi update berikut : 
![Screenshot (207)](https://user-images.githubusercontent.com/62317330/88735897-b44a7480-d162-11ea-8b87-51f123bc212c.png)

13. Menambahkan fungsi delete untuk menghapus data, buka Mtodo.php dan tambahkan fungsi deleteTodo berikut : 
![image](https://user-images.githubusercontent.com/62317330/88738913-a6e1ba00-d163-11ea-843f-e112c8e72b1b.png)

14. Kemudian pada controllernya tambahkan fungsi delete.
![Screenshot (208)](https://user-images.githubusercontent.com/62317330/88736872-01c6e180-d163-11ea-9bb7-211528206cf9.png)

15. Melakukan pengecekan rest api yang telah dibuat dengan menggunakan aplikasi postman, sebagai berikut : 
![Screenshot (205)](https://user-images.githubusercontent.com/62317330/88734820-5fa6f980-d162-11ea-92fb-2039d9950aeb.png)

### B. Membuat Project Angular
1. Membuat project baru dengan membuka cmd dan mengisi perintah _ng new projectuas_ pastikan koneksi internet sudah diaktifkan

2. Menjalankan project dengan input perintah _ng serve_ pada cmd
![Screenshot (200)](https://user-images.githubusercontent.com/62317330/88739110-ed371900-d163-11ea-83ed-cc7184f4fe01.png)

3. Coba menjalankan project dengan membuka _http://localhost:4200/_ pada google crome
![Screenshot (199)](https://user-images.githubusercontent.com/62317330/88739215-4010d080-d164-11ea-9c1b-8db9f15e33e4.png)

4. Membuat halaman yaitu login dengan menjalankan perintah _ng g c login_, kemudian akan terbuat file beserta isinya sebagai berikut :

5. Membuat halaman project utama dengan menjalankan perintah _ng g c tambah-data_

6. Membuat halaman project utama dengan menjalankan perintah _ng g c todo_

7. Selanjutnya, memasang template/material dengan menginputkan perintah _ng add @angular/material_

![Screenshot (201)](https://user-images.githubusercontent.com/62317330/88739271-60d92600-d164-11ea-8c64-836530c3e630.png)

8. Membuat folder material dan didalamnya terdapat file material.ts dengan codingan sebagai berikut : 
(![Screenshot (212)](https://user-images.githubusercontent.com/62317330/88739735-7438c100-d165-11ea-9281-ef7c22695897.png)

9. Gambar struktur folder dan file yang telah dibuat
![Screenshot (211)](https://user-images.githubusercontent.com/62317330/88739518-f5dc1f00-d164-11ea-834c-880f761f6778.png)

10. Membuat kodingan pada login sebegai berikut : 
- Login.component.ts
![Screenshot (215)](https://user-images.githubusercontent.com/62317330/88739913-f32df980-d165-11ea-888a-3066ecfcf982.png)

- Login.component.html
![Screenshot (214)](https://user-images.githubusercontent.com/62317330/88739886-e5787400-d165-11ea-8604-bc4fb27f2dea.png)
- Login.component.css
![Screenshot (213)](https://user-images.githubusercontent.com/62317330/88739884-e1e4ed00-d165-11ea-837d-0eadc081ae50.png)

11. Membuat struktur kodingan pada todo, sebagai berikut : 
- todo.component.css
![Screenshot (216)](https://user-images.githubusercontent.com/62317330/88740146-8e26d380-d166-11ea-929d-d1c82affecdf.png)

- todo.component.html
![Screenshot (217)](https://user-images.githubusercontent.com/62317330/88740149-9121c400-d166-11ea-8c52-6c50a8a0386d.png)

- todo.component.ts
![Screenshot (218)](https://user-images.githubusercontent.com/62317330/88740152-954de180-d166-11ea-81ad-959f133f8323.png)

12. Membuat Struktur kodingan pada tambah-data, sebagai berikut : 
- tambah-data.component.css
tidak ditambahkan css

- tambah-data.component.html
![Screenshot (219)](https://user-images.githubusercontent.com/62317330/88740605-d4306700-d167-11ea-833d-6dc3e771bf3c.png)

- tambah-data.component.ts
![Screenshot (220)](https://user-images.githubusercontent.com/62317330/88740620-de526580-d167-11ea-80d5-617f421b2b9e.png)

13. Membuat struktur kosing pada file berikut ini : 
- app.component.html
![Screenshot (225)](https://user-images.githubusercontent.com/62317330/88740906-7b150300-d168-11ea-9370-83ddfee69551.png)

- app-routing.module.ts
![Screenshot (224)](https://user-images.githubusercontent.com/62317330/88740878-69336000-d168-11ea-9652-f265be02e4b4.png)

- app.component.ts
![Screenshot (223)](https://user-images.githubusercontent.com/62317330/88740843-5882ea00-d168-11ea-9ef6-8c2ad9197274.png)

- app.module.ts
![Screenshot (222)](https://user-images.githubusercontent.com/62317330/88740791-430dc000-d168-11ea-91e3-9e0282cfbdba.png)

### C. Koneksi Project dengan Rest Api
1. Pindahkan file rest api yang telah kita buat kedalam xampp/htdoct dan ubah namanya dengan rest-apii
![Screenshot (226)](https://user-images.githubusercontent.com/62317330/88742377-3ee3a180-d16c-11ea-86d9-3c5dd16b8a55.png)

2. Aktifkan xampp
![Screenshot (227)](https://user-images.githubusercontent.com/62317330/88742509-9b46c100-d16c-11ea-9ae3-dd6d9afc28a3.png)

3. Membuat service
![Screenshot (221)](https://user-images.githubusercontent.com/62317330/88740712-1b1e5c80-d168-11ea-958e-82efa0fec19b.png)

4. Menambahkan kodingan pada api.service.ts, sehingga menjadi seperti berikut : 
![Screenshot (228)](https://user-images.githubusercontent.com/62317330/88742708-10b29180-d16d-11ea-8d1c-329c0a322884.png)

5. Kemudian buka localhost dan buka fitur pengembangan kemudian buka network untuk melihat database yang terkoneksi
![Screenshot (229)](https://user-images.githubusercontent.com/62317330/88743035-e6150880-d16d-11ea-9148-fe5cab7aa60f.png)

### D. Hasil Pengerjaan
- Login

![image](https://user-images.githubusercontent.com/62317330/88743419-dc3fd500-d16e-11ea-8f8c-5d9012d1b7dc.png)

- Berhasil Login

![todo](https://user-images.githubusercontent.com/62317330/88752066-92191c80-d18b-11ea-8e88-6ccf56dbece1.png)

- Tambah

![image](https://user-images.githubusercontent.com/62317330/88752428-706c6500-d18c-11ea-8e07-d33fb1e0c182.png)

Setelah penambahan data : 

![hasil tambah](https://user-images.githubusercontent.com/62317330/88752603-ed97da00-d18c-11ea-9151-28e9d099bbba.png)

- Edit

![image](https://user-images.githubusercontent.com/62317330/88753824-dad2d480-d18f-11ea-96c9-79821c8f31de.png)

- Hapus

![fix](https://user-images.githubusercontent.com/62317330/88753711-80397880-d18f-11ea-92c1-2418972c2592.png)

### E. Penutup
Terima kasih untuk dosen dan asisten praktikum yang telah sabar mengajarkan kami sehingga dapat membuat project ini dengan baik. Semoga menjadi berkah dan menjadi ladang pahala. Semoga project ini dapat mendadi bermanfaat bagi semua 👍 