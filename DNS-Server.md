**Prinsip Kerja DNS Server**

Prinsip kerja dari DNS Server adalah dengan menerjemahkan sebuah nama jaringan komputer ke dalam bentuk IP Address, bisa juga dengan memetakan nama dari jaringan komputer tadi ke dalam alamat IP.
Adapun DNS Server dan Client DNS sendiri dinamakan sebagai name servers. Client atau revolver mengirimkan sebuah permintaan menuju name servers berbent queries. Name Server sendiri nantinya memproses melalui cara pengecekan menuju local database DNS. Kemudian jika yang dicari ternyata tak ada dalam local database, sehingga name servers tadilah yang nantinya menghubungi jaringan name servers yang lainnya. Bisa juga DNS yang bertugas mengirimkan sebuah message failure apabila permintaan pada client tak ditemukan. Biasanya proses yang terjadi di atas dinamakan Forward Lookup Query, di mana permintaan client akan di proses melalui pemetaan host ke dalam IP Address.

**Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16**
1. Install DNS Server dengan perintah
* apt-get install bind9
