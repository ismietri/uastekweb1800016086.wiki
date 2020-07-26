## Membuat Rest Api
1. Melakukan Instalasi CodeIgniter 4. Download file Codeigniter 4 pada link berikut: **https://codeigniter.com** . Kemudian extract dan copy folder, kemudian paste pada **xampp/htdocs** kemudian rename menjadi **Restapi**.

![31](https://user-images.githubusercontent.com/62318609/88481519-2023b600-cf86-11ea-8d40-f794c4923217.JPG)

2. Memuat Database dan Table. Buat sebuah database baru dengan SQLyog atau sejenisnya. Buat database dengan nama buku_tamu. Kemudian membuat sebuah table dengan nama tamu. Selanjutnya, insert beberapa data kedalam table tamu.

![32](https://user-images.githubusercontent.com/62318609/88481520-20bc4c80-cf86-11ea-80bb-d6a9c0105ff2.JPG)

3. Membuat koneksi ke database. membuka file “Database.php” yang terdapat pada folder “app/Config”, kemudian isi username dan database seperti pada gambar

![33](https://user-images.githubusercontent.com/62318609/88481522-231ea680-cf86-11ea-864d-8604f1c8e58b.JPG)

Agar memiliki interface yang baik untuk menangani error, temukan file env pada root project, kemudian rename (ganti nama) menjadi .env dan open file tersebut. Ubah production menjadi development seperti pada gambar.

![34](https://user-images.githubusercontent.com/62318609/88481524-244fd380-cf86-11ea-8138-e167b4fa7e1e.JPG)

4. Membuat file Model. Memuat sebuah file model bernama “MyModel.php” pada folder “app/Models”, kemudian ketikan kode berikut:

![35](https://user-images.githubusercontent.com/62318609/88481526-25810080-cf86-11ea-8aae-382236f80236.JPG)

5. Membuat file Controller. Membuat sebuah file controller bernama “Buku.php” pada folder “app/Controllers”, kemudian ketikan kode berikut:

![36](https://user-images.githubusercontent.com/62318609/88481527-26b22d80-cf86-11ea-8804-5c1fb0c89466.JPG)

6. Konfigurasi Routes.php. Melakukan sedikit konfigurasi pada file Routes.php yang terdapat pada folder “app/Config”. Buka file “Routes.php” pada folder “app/Config”, kemudian temukan kode berikut: $routes->get('/', 'Home::index'); . Kemudian ganti menjadi seperti pada gambar

![37](https://user-images.githubusercontent.com/62318609/88481529-287bf100-cf86-11ea-8702-9a52ad4bad1d.JPG)

Konfigurasi tersebut memungkinkan kita mengakses EndPoint berikut:

![Image-3](https://user-images.githubusercontent.com/62318609/88481947-86a9d380-cf88-11ea-9969-50d4d1d26b9b.png)

7. Jalankan project dengan mengetikkan perintah berikut pada Terminal / Command Prompt

![38](https://user-images.githubusercontent.com/62318609/88481531-29148780-cf86-11ea-839d-b4e3ccb7c17a.JPG)

8. Testing. Untuk menguji coba API yang telah dibuat, ada banyak tools yang dapat digunakan. Saya menggunakan POSTMAN. Dapat di download di link : https://www.getpostman.com/ . Download dan Install POSTMAN kemudian open.

- Get All Product (GET) ketikan URL berikut pada kolom URL Postman: http://localhost:8080/Buku . Pilih method GET, kemudian klik tombol Send, maka Akan terlihat hasilnya seperti gambar berikut:

![39](https://user-images.githubusercontent.com/62318609/88481514-1d28c580-cf86-11ea-9f61-f97ccf2054e2.JPG)

Pada gambar diatas dapat dilihat bahwa EndPoint untuk GET semua data product berjalan dengan baik.

- Create New Product (POST) Ketikan URL berikut pada kolom URL untuk meng-create: http://localhost:8080/Buku . Pilih method POST => Body => form-urlencoded => Masukan KEY dan VALUE => klik Send. Seperti gambar berikut:

![40](https://user-images.githubusercontent.com/62318609/88481515-1ef28900-cf86-11ea-878c-9ddc05cf2a27.JPG)

Jika mendapatkan response dengan status 201 seperti gambar diatas, maka data berhasil tersimpan di database.

- Update Product (PUT) . Ketikan URL berikut pada kolom URL untuk meng-create : http://localhost:8080/Buku/0 . Pilih method PUT => Body => form-urlencoded => Masukan KEY dan VALUE => klik Send. Seperti gambar berikut:

![41](https://user-images.githubusercontent.com/62318609/88481517-1ef28900-cf86-11ea-847d-5296a94d586d.JPG)

Jika  mendapatkan response dengan status 200 seperti gambar diatas, maka data berhasil terupdate di database sesuai dengan id yang di update.

- Delete Product (DELETE). Ketikan URL berikut pada kolom URL untuk meng-create new product: http://localhost:8080/Buku/1 . Pilih method DELETE, kemudian klik Send. Seperti gambar berikut:

![42](https://user-images.githubusercontent.com/62318609/88481518-1f8b1f80-cf86-11ea-9ee2-de532d2b8396.JPG)

Jika  mendapatkan response dengan status 200 seperti gambar diatas, maka data berhasil terhapus di database.