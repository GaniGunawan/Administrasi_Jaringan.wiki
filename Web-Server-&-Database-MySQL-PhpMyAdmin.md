-> Install Apache, Mysql, dan PhpMyAdmin dengan perintah

`apt-get install apache2 php libapache2-mod-php php-mcrypt php-mysql mysql-server phpmyadmin`

Sesudah itu akan diminta password mysql samakan saja dengan password server

Sesudah itu pada `web server to reconfigure automatically` pilih `apache 2` dengan menekan spasi lalu enter

Sesudah itu pada `configure database for phpmyadmin with dbconfig-commom` pilih Yes

Sesudah itu akan diminta masukan password samakan saja dengan password server

-> Sesudah Instalasi selesai coba test web apache dengan buka browser diclient lalu isikan URL Ip Server / dengan nama domain Server

Contoh `192.168.5.5/phpmyadmin` | `www.bem.poltektedc.org/phpmyadmin`

-> Lalu coba membuka mysql phpmyadmin dengan buka browser diclient lalu isikan URL Ip Server / dengan nama domain Server, lalu depannya tambahkan /phpmyadmin

Contoh `192.168.5.5/phpmyadmin` | `www.bem.poltektedc.org/phpmyadmin`

Sesudah masuk ke phpmyadmin nya isikan `Username: root dan Password: password server`

-> Untuk menambahkan Web kita ke server upload terlebih dahulu Web kita dengan menggunakan FileZilla / Winscp, sesudah Web kita terupload ke server lalu copykan Webnya ke `/var/www/html`

-> Sesudah itu coba jalankan webnya dengan mengisikan Ip Server / nama domain pada URL browser

Contoh `192.168.5.5/nama file webnya` | `www.bem.poltektedc.org/nama file webnya`

Kalau misalkan web kita didalam folder

Contoh `192.168.5.5/nama folder/nama file webnya` | `www.bem.poltektedc.org/nama folder/nama file webnya`

-> Kalau misalkan Web kita terhubung dengan database / menambahkan database baru diserver

Buka browser diclient isikan URL dengan alamat Ip Server / nama domain lalu depannya tambahkan /phpmyadmin 

Contoh `192.168.5.5/phpmyadmin` | `www.bem.poltektedc.org/phpmyadmin`

Lalu masukan username dan password `Username: root dan Password: password server` sesudah itu maka kita akan diarahkan ke halaman phpmyadmin lalu buatlah Database seperti biasanya 
