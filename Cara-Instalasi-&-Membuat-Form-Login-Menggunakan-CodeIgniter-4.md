    CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan. Berikut ini merupakan cara/langkah-langkah dalam menginstal dan membuat login form dengan CI 4.

A. Instalasi CodeIgniter 4

   1. Buka https://github.com/CodeIgniter4/framework/releases/latest untuk mendownload CI, jika sudah extract file ke folder xampp/htdocs, kemudian ubah 
      nama foldernya menjadi login.
   2. Buka cmd, arahkan ke lokasi folder login yang sebelumnya telah dibuat kemudian masukkan perintah c:\xampp\php\php spark serve untuk memastikan 
      bahwa CI berhasil diinstal.
   3. Kemudian buka browser masukkan http://localhost:8080, maka tampilannya seperti berikut.

B. Membuat Login Form

   1. Buka http://localhost/phpmyadmin/ untuk membuat database yang nantinya akan dihubungkan ke CI. Buat DB dengan nama tekweblanjut atau sesuai dengan nama yang diinginkan. Lalu buat tabel dengan nama tb_user. Buat kolom id_user, id_nama, id_username, dan id_password. Sebelumnya jangan lupa untuk menyalakan xampp (MySQL & Apache).
   2. Buka text editor (Notepad++/Visual Studio Code) dan drag folder login ke dalamnya. Kemudian buka folder app/Config/Database.php, ubah seperti berikut.
   3. Pada bagian Models pada folder app klik kanan>new file dan beri nama M_user.php dan masukkan kode seperti berikut.
   4. Kemudian pada Controllers klik kanan>new file dan beri nama Login.php, copas strukturnya dari file Home.php dan tambahkan kode.
   5. Pada bagian View, klik kanan>new file dan beri nama user_form.php. Untuk templatenya dapat menggunakan Starter template pada bootstrap https://getbootstrap.com/docs/4.5/getting-started/introduction/ lalu copy dan paste pada file user_form.php.
   6. Buka bootstrap lagi dan search Form kemudian copy kode pertama dan paste pada user_form.php seperti berikut.
   7. Untuk merapikan maka ubah dan tambahkan kode seperti berikut
   8. 



