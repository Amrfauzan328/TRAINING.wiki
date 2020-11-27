 
# Konfirgurasi Webserver Apche2



Oke kali ini adalah tentang pembelajaran cara konfigurasi Webserver Vhost Apache2.

1. Aktifkan Interface kedua dengan menggunakan Command `$ ifconfig enp0s8 up` setelah itu test dengan cara ping ke domain Google.

![gambar](https://1.bp.blogspot.com/-Fzqy_gXVgkQ/X7-rJ7sbZqI/AAAAAAAABBg/ouyi5S_LQeQCG5TptLW0AS8HjROCqbcOwCLcBGAsYHQ/w676-h154/bengek.png)

2. lalu Edit /etc/hosts di Linux seperti ini dengan menggunakan command `$ cd /etc/hosts`

![gambar](https://1.bp.blogspot.com/-RlXQDNIitkE/X7-rKP9k1fI/AAAAAAAABBk/t6cqrBKRZW8fDxkgvAvF8shzsbNIBZH_wCLcBGAsYHQ/w567-h171/bengekngehe.png)

3. lalu buat file /var/www dengan menggunakan command `$ mkdir -p /var/www/nama_domain_host/`

![gambar](https://1.bp.blogspot.com/-Qe3wHAmUO1A/X7-rMlt4KGI/AAAAAAAABCU/0bTqMsq48pcOM4lmCKvhnzqqZi75LXEZQCLcBGAsYHQ/w675-h104/mkdiran%2Bbeneran.png)

4. buat permission file 755 di /var/www dengan menggunakan command `$ chmod -R 755 /var/www/`

![gambar](https://1.bp.blogspot.com/-xkDiCWl1VHU/X7-rKtMyNhI/AAAAAAAABBw/S2zMFz_YbyAnAXXQD3O7xbtppp2ssba4QCLcBGAsYHQ/w588-h44/chmoda.png)

5. lalu masuk ke salah satu file /var/www dengan menggunakan command `$ cd /var/www/nama_domain_host/`

![gambar](https://1.bp.blogspot.com/-diZLCCAQUZU/X7-rKEfDvzI/AAAAAAAABBo/9xF7OjMX0_st0yFjVe1eWY5mZoFEmLf9ACLcBGAsYHQ/w762-h69/cdin.png)

6. lalu buat file index.html di /var/www dengan menggunakan command `$ touch index.html`

![gambar](https://1.bp.blogspot.com/--EpZQD-79_E/X7-rOXuEcBI/AAAAAAAABCw/ww5lejmdr_8ZV0osmzJILr_rmRnsndo1gCLcBGAsYHQ/w557-h47/toches.png)

7. lalu tulis beberapa kata dengan menggunakan nano di index `$ nano index.html`

![gambar](https://1.bp.blogspot.com/-6FOOCGomNpY/X7-rM46vsWI/AAAAAAAABCY/sZwo8PceB3Y3Pw9mxxEVpfihcLHCWeT3gCLcBGAsYHQ/w602-h207/nano%2Bgey.png)

8. lalu lakukan hal yang sama di file /var/www/ lainnya. 

masuk file 

![gambar](https://1.bp.blogspot.com/-oah2wJU92Yw/X7-rO-Zbq4I/AAAAAAAABC4/NlLPJjLlrnghMWdK8w19tPNC1RV7uUcSQCLcBGAsYHQ/w674-h42/wakatta.png)

buat file lalu tulis beberapa kata sperti tadi.

![gambar](https://1.bp.blogspot.com/-A_yERGzppkA/X7-rNZslRuI/AAAAAAAABCg/m4Mm4Lescpgkt22RMIDoOjK09zefV_4eACLcBGAsYHQ/w546-h119/okeh.png)

9. setelah itu masuk ke konfigurasi sites available di /etc/apache2

![gambar](https://1.bp.blogspot.com/-Obhvq1S11yM/X7-rMisTc7I/AAAAAAAABCQ/ySzYIOwJgl8C2ZDckB7pWwNmLFGjXEjvwCLcBGAsYHQ/w691-h69/masuk%2Bsites.png)

10. lalu copy konfigurasi file 000-default.conf ke 2 file konfigurasi domain dengan command $ cp 000-default.conf file_domain_conf

![gambar](https://1.bp.blogspot.com/-4RqLyzxB72w/X7-rLY_M2tI/AAAAAAAABB4/6QJfgMTUGScuZXFJbbzEzvYpcYS8j72uQCLcBGAsYHQ/w552-h50/cp%2Bdef.png)

11. lalu lakukan konfigurasi kedua file domain seperti ini menggunakan nano.

![gambar](https://1.bp.blogspot.com/-yizBbyoyPjg/X7-rNLBVTuI/AAAAAAAABCc/1o-RM2udbDY5QQgExoMntGw2Ed4oQKjJACLcBGAsYHQ/w588-h200/oke%2Bini%2Bconfig%2B2.png)

![gambar](https://1.bp.blogspot.com/-6iMmfsQCbZU/X7-rKxvqlkI/AAAAAAAABB0/Jg3hyzti97A02UtpX7hsyQtUErl2rf6BwCLcBGAsYHQ/w641-h251/config%2B1.png)

12. lalu liat status Webserver Apache2 nya dengan command `$ netstat -tlpn`

![gambar](https://1.bp.blogspot.com/-AcHsX8bnUP8/X7-rNuNu_CI/AAAAAAAABCk/GdmyAA3z9aEottwaTcyH9vfivI9UKluqgCLcBGAsYHQ/w594-h102/okes%2Blisten.png)

13. lalu gunakan command a2ensite di kedua file domain konfigurasi dengan command $ a2ensite nama_file_domain_konfigurasi.

![gambar](https://1.bp.blogspot.com/-b8HuSJ6Snio/X7-rJcB4bJI/AAAAAAAABBc/FSsv5QeCU7cXi2Fz2s0R0q0yZGODMof7QCLcBGAsYHQ/w573-h91/OKE%2BYA%2BA2ENSITE%2B2.png)

![gambar](https://1.bp.blogspot.com/-QqZQYW0h3dY/X7-rJZ1940I/AAAAAAAABBU/QFn7h3jpJXctWRCZJ9-n3OzyegJZmePVwCLcBGAsYHQ/w671-h69/a2ensite.png)

14. install lynx untuk testing nantinya.` $ apt-get install lynx`

![gambar](https://1.bp.blogspot.com/-uE3H-3inCKo/X7-rPcC-tiI/AAAAAAAABC8/z8vCzR9TlKE-K4trxGK9Bxh9ofhoNA1dACLcBGAsYHQ/w639-h226/yokatta.png)

15. lalu reload apache2 nya dengan command `$ systemctl reload apache2`

![](https://1.bp.blogspot.com/-Ulm2ODtB9Hg/X7-rONdJI3I/AAAAAAAABCo/u2_BJmONF1cWYXy2e-eMaPqDvks3p4pIwCLcBGAsYHQ/w587-h58/reload.png)

### Testing LYNX

Test dengan command `$ lynx nama_domain_host` contoh : `$ lynx amrfauzan.com`

![gambar](https://1.bp.blogspot.com/-DrstN9Jr1ls/X7-rMKhv0zI/AAAAAAAABCM/D8P908pT2g8zpZoJYy6fCijPCmx8JTehwCLcBGAsYHQ/w510-h530/link%2B1.png)

![gambar](https://1.bp.blogspot.com/-GtkRykMgpVo/X7-rJRwgIzI/AAAAAAAABBY/chNbDYpfrH8F0art-eYHWu0XrW31NribwCLcBGAsYHQ/w547-h576/asik%2B2.png)

### Testing by IP di web browser

![gambar](https://1.bp.blogspot.com/-GALvkfd2438/X7-rODQg1aI/AAAAAAAABCs/O7l9BP5CNsIDpgTY0-N_MtDtnKu0XP51QCLcBGAsYHQ/w593-h176/test%2Bby%2Bip%2Bserver.png)