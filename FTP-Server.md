-> Instalasi FTP Server

`apt-get install proftpd`

`apt-get install pure-ftpd`

`apt-get install vsftpd`

-> Masuk FTP Server

Download software FTP client seperti Winscp atau Filezilla

FTP Secara Default Login Menggunakan Linux Account

-> Membuat FTP Akun

Secara default semua user pada linux mempunya FTP account, untuk menambahkan user menggunakan bisa menggunakan perintah seperti dibawah

`adduser username`

Lalu akan diminta memasukkan password dan identitas lainnya, setelah itu directory user tersebut ada di `cd /home/username`