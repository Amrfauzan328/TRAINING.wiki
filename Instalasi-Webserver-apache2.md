# CARA INSTALASI WEBSERVER APACHE2



1. ping google.com 

![gambar](https://1.bp.blogspot.com/-gTjovLA8hIE/X7tlyhcBSDI/AAAAAAAABAU/-TfuVNt4mKo5vfHqdtpcxfbC1OPpEPPvACLcBGAsYHQ/w573-h159/ping%2Bgoogle.png)

2. Update repositrory `$ apt-get update`

![gambar](https://1.bp.blogspot.com/-ay4Yyn-JuQ8/X7tlz9f0sEI/AAAAAAAABAs/JYuIV3G5O5Qn7LMTSGXu9Sf1XeJcg8y9QCLcBGAsYHQ/w643-h193/update%2Brepo.png)

3. Install Apache2 nya `$ apt-get install apache2 -y`

![gambar](https://1.bp.blogspot.com/-h-hROo8gT-g/X7tlx2rXxkI/AAAAAAAABAI/-VpsZ8l3I3w1WqKXVKJ17zeNCymLJcykgCLcBGAsYHQ/w574-h343/installapache.png)

4. lalu cek status nya `$ systemctl status apache2`

![gambar](https://1.bp.blogspot.com/-Nf1Do1xPOao/X7tlzb9B6iI/AAAAAAAABAo/kcunJbFcZ6Yl5yofdoohpLVNoTWbFL4QQCLcBGAsYHQ/w646-h206/systemctl.png)

5. kalau sudah di cek, sekarang kita cek port nya. ada 443 dan 80 cara cek nya `$ cd /etc/apache2`
lalu kita periksa file atau folder yang ada di apache2 `$ ls -lah` nah disini ada dua file sites-available dan sites-enable pertama kita masuk ke sites-available `$ cd sites-available` lalu periksa file disana.

![gambar](https://1.bp.blogspot.com/-r5_D1j12zn8/X7tlzV55SiI/AAAAAAAABAg/iWKfjninkJ84ptVksOSLpdooXRsS-VdmwCLcBGAsYHQ/w635-h127/sites%2Bavail.png)

6. kita masuk ke salah satu file disana ada 000-default.conf(80) dan default.ssl.conf(443) oke, yang angka dalam kurung itu adalah port. 

![gambar](https://1.bp.blogspot.com/-3VE2J1Sk2xE/X7tlyxGOo9I/AAAAAAAABAY/XbeSylw95mYAybL0IgaUj85iznLERmPGQCLcBGAsYHQ/w580-h455/port%2B80.png)

![gambar](https://1.bp.blogspot.com/-hKGADFyfVAY/X7tly635LFI/AAAAAAAABAc/8ChtbRrpIu8HgX6GOOAH8cx_vISY2QvtQCLcBGAsYHQ/w597-h407/port%2B443.png)

7. setelah dari sites-available, kita masuk ke sites-enable. lalu ke file 000-default.conf(80)

![gambar](https://1.bp.blogspot.com/-R6yG54VennM/X7tlzZ4BFII/AAAAAAAABAk/fD8L_Kf7XvoMf_dVSJFrE3ssHN7X46gxwCLcBGAsYHQ/w633-h502/sites%2Benab.png)

8. kalau sudah, kita kembali ke direktori home, dan kita periksa ip linux dengan command `$ ip a` atau `$ ifconfig`

![gambar](https://1.bp.blogspot.com/-SRXKOvFId6g/X7tlxmrnbvI/AAAAAAAABAM/tzqi3Cj5AsQ5FQGW6uBolOM0FqU7WF_EACLcBGAsYHQ/w585-h219/ip.png)

9. nah kita akan memasukkan ip atau domain linux kita ke web untuk verifikasi. dengan contoh dengan menulis ip linux kita di web.

![gambar](https://1.bp.blogspot.com/-J0KVhhuDVJA/X7tlx2RakuI/AAAAAAAABAQ/JBPpnY8_bIY2WVPbeKLyJnnjuyrQaxkUgCLcBGAsYHQ/w546-h273/aski.png)



# SEKIAN, TERIMA KASIH.