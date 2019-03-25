-> Secara Default SSH Sudah Terinstall di Ubuntu Server, Jika Belum Install Dengan Perintah

 `apt-get install openssh-server`

-> Jika sudah selesai, cek status nya, pastikan aktif.

`service ssh status`

-> Jika anda ingin konfigurasi settingan SSH mulai dari port dll, bisa edit dengan perintah.

`nano /etc/ssh/sshd_config`

-> Cara Remote Server dari Client Menggunakan SSH

Dengan menggunakan aplikasi Putty Client dapat meremote Server, hanya dengan menjalankan aplikasi Putty lalu masukan Ip Server dan Portnya yaitu 22

Contoh masukan `Ip Server 192.168.5.5 Port 22`