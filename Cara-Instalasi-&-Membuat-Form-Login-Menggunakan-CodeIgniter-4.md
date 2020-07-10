   CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan. Berikut ini merupakan cara/langkah-langkah dalam menginstal dan membuat login form dengan CI 4.

****A. Instalasi CodeIgniter 4****

   1. Buka https://github.com/CodeIgniter4/framework/releases/latest untuk mendownload CI, jika sudah extract file ke folder xampp/htdocs, kemudian ubah 
      nama foldernya menjadi login atau sesuai dengan nama yang diinginkan.

      ![1 extract folder dan rename menjadi login](https://user-images.githubusercontent.com/62320918/87151828-7ee30180-c2ef-11ea-981b-f12f20ac5b68.JPG)

   2. Buka cmd, arahkan ke lokasi folder login yang sebelumnya telah dibuat kemudian masukkan perintah c:\xampp\php\php spark serve untuk memastikan 
      bahwa CI berhasil diinstal.

      ![2 buka cmd spark serve utk pstikan tlh trinstal](https://user-images.githubusercontent.com/62320918/87151836-81455b80-c2ef-11ea-8691-8175d1d5e423.JPG)

   3. Kemudian buka browser masukkan http://localhost:8080, maka tampilannya seperti berikut.

      ![3 buka localhost maka tmpilan sbb](https://user-images.githubusercontent.com/62320918/87151841-82768880-c2ef-11ea-92f4-66f8fa919819.JPG)

****B. Membuat Login Form****

   1. Buka http://localhost/phpmyadmin/ untuk membuat database yang nantinya akan dihubungkan ke CI. Buat DB dengan nama tekweblanjut atau sesuai dengan 
      nama yang diinginkan. Lalu buat tabel dengan nama tb_user. Buat kolom id_user, id_nama, id_username, dan id_password. Sebelumnya jangan lupa untuk 
      menyalakan XAMPP (MySQL & Apache).

      ![4 PHP my admin bkin db](https://user-images.githubusercontent.com/62320918/87151977-ca95ab00-c2ef-11ea-9cb8-ac8d1e007a36.JPG)

   2. Buka text editor (Notepad++/Visual Studio Code) dan drag folder login ke dalamnya. Jika menggunakan Visual Studio Code, install plugin PHP 
      Intelephense.

      ![1 install plugin](https://user-images.githubusercontent.com/62320918/87152058-f4e76880-c2ef-11ea-8095-4101012e42b2.JPG)      

   3. Kemudian buka folder app/Config/Database.php, ubah seperti berikut.

      ![AAAAA pertamanbgt hsruse](https://user-images.githubusercontent.com/62320918/87152167-2c561500-c2f0-11ea-9a6c-263c72232594.JPG)

   4. Pada bagian Models pada folder app klik kanan>new file dan beri nama M_user.php dan masukkan kode seperti berikut.

      ![2 pada models buat file Muserphp](https://user-images.githubusercontent.com/62320918/87152198-3aa43100-c2f0-11ea-9c8f-b5fb49147eaa.JPG)

   5. Pada bagian Views, klik kanan>new file dan beri nama user_form.php untuk membuat halaman login. Untuk templatenya dapat menggunakan Starter 
      template yang pertama pada bootstrap https://getbootstrap.com/docs/4.5/getting-started/introduction/ lalu copy dan paste pada file user_form.php.

      ![3 pada view buat file userformphp, template dpt diamibl dari botsteap](https://user-images.githubusercontent.com/62320918/87152342-7b9c4580-c2f0-11ea-8fe0-23f7c697a868.JPG)
     
      ![4 gabungan 3](https://user-images.githubusercontent.com/62320918/87152361-85be4400-c2f0-11ea-90ad-376ab1374fd3.JPG)

   6. Kemudian pada Controllers klik kanan>new file dan beri nama Login.php, copas strukturnya dari file Home.php dan tambahkan kode seperti berikut.

      ![5 pada controller buat login php](https://user-images.githubusercontent.com/62320918/87152433-a2f31280-c2f0-11ea-8fc9-5e48cb4ea211.JPG)

   7. Buka http://localhost:8080/login, maka tampilan dari form login seperti berikut.

      ![6 setelah itu buka localhost slahs login](https://user-images.githubusercontent.com/62320918/87152484-c027e100-c2f0-11ea-9889-51a9673f7cfe.JPG)

   8. Setelah itu, pada bagian Views buat file baru dan beri nama user_dashboard untuk membuat halaman user ketika telah berhasil melakukan login. Untuk 
      kode dapat copy dari Bootstrap kemudian search jumbotron, copy dan paste di file user_dashboard.

      ![jumbotron](https://user-images.githubusercontent.com/62320918/87152492-c322d180-c2f0-11ea-9d95-9f5811003e69.JPG)

      ![7 pada view buat file user dashboard (jumbotron)](https://user-images.githubusercontent.com/62320918/87152487-c1f1a480-c2f0-11ea-9d65-314e8025218c.JPG)

   9. Buat file User.php pada Controllers, masukkan kode sebagai berikut.

      ![8 pada controllers buat file Userphp dan koding sbb](https://user-images.githubusercontent.com/62320918/87152570-e8174480-c2f0-11ea-975e-4202405afc85.JPG)


  10. Kemudian ke MySQL untuk mengisi data sesuai yang diinginkan.

      ![9 isi db dengan yg diinginnkan](https://user-images.githubusercontent.com/62320918/87152574-e9487180-c2f0-11ea-97fe-16d1d2192dd8.JPG)

  11. Tambahkan kode berikut pada user_form.php, agar ketika user salah memasukkan password akan kembali lagi ke halaman login tersebut dan muncul 
      peringatan bahwa email/password salah.

      ![12 utk atur agar jika pass salah pd user form](https://user-images.githubusercontent.com/62320918/87152634-08470380-c2f1-11ea-8b81-ef73235a0c14.JPG)

  12. Dan tambahkan kode berikut pada Login.php.

      ![13 dan tambahkan ini pd login pp](https://user-images.githubusercontent.com/62320918/87152640-09783080-c2f1-11ea-9054-6e22b58a4a5f.JPG)

  13. Jika email/password yang dimasukkan salah maka akan muncul seperti berikut.

      ![pass salah](https://user-images.githubusercontent.com/62320918/87155668-53174a00-c2f6-11ea-9fc7-d05faf978fe9.JPG)

  14. Tambahkan kode berikut pada Login.php agar jika button Logout pada halaman user di klik akan kembali ke halaman login.

      ![logout](https://user-images.githubusercontent.com/62320918/87152684-214fb480-c2f1-11ea-9c1d-a0e3acf4ae78.JPG)

  15. Setelah itu buka http://localhost:8080/login, masukkan email dan password sesuai dengan yang ada pada database. Kemudian Submit.

      ![10 masukkan nama email](https://user-images.githubusercontent.com/62320918/87152855-6b389a80-c2f1-11ea-83e1-3471d4894ed8.JPG)

  16. Jika berhasil login maka tampilan dari halaman user seperti berikut. Tulisan pada halaman user dapat diganti sesuai dengan yang diinginkan pada 
      file user_dashboard.php.

      ![11 mka sbb, dapat ganti tulisan sesuai yg diinginkan](https://user-images.githubusercontent.com/62320918/87152862-6d9af480-c2f1-11ea-8ada-55aac07ecc27.JPG)