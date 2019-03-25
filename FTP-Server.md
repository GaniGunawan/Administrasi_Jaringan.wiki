-> Instalasi FTP Server

`apt-get install proftpd`

`apt-get install pure-ftpd`

`apt-get install vsftpd`

-> Masuk FTP Server

Download software FTP client seperti Winscp atau Filezilla

FTP Secara Default Login Menggunakan Linux Account

-> Membuat FTP Account

Secara default semua user pada linux mempunya FTP account, untuk menambahkan user bisa menggunakan perintah seperti dibawah

`adduser username`

Lalu akan diminta memasukkan password dan identitas lainnya, setelah itu directory user tersebut ada di `cd /home/username`

-> Cara Transfer File ke Server Menggunakan FTP

Dengan menggunakan aplikasi FilleZilla / WinScp Client dapat mentransfer file dari Client ke Server, hanya dengan Menjalankan Aplikasi FilleZilla lalu masukan Hostnya yaitu Ip Server, Username dan Password Server, Port FTP yaitu 21

Contoh Masukan Hostnya yaitu IP Server 192.168.5.5, username: gani, password: server, dan Port 21