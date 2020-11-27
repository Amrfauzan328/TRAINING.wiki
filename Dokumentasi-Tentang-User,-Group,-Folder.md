# MEMBUAT USER, GROUP, FOLDER MENJADI SATU DI LINUX.


Nama : Amr Fauzan
Kelas  : XI TKJ A

Saya akan membuatnya seperti Contoh Struktur yang ada di Perusahaan.

Jadi Pertama saya akan membuat 10 user terlebih dahulu, dengan mengetikkan Perintah seperti ini 
`$ useradd nama_user`  : 
![Gambar](https://1.bp.blogspot.com/--RN7KPN8okU/X6gPyUToh6I/AAAAAAAAA2E/7T5NmP7dab4m5juwpG1AvSqzvLefnmZPwCLcBGAsYHQ/s544/useradd.png)

Kalau kalian ingin memeriksa nya kalian bisa mengetikkan perintah `$  cat /etc/group`.

Ketika sudah membuat beberapa user saya akan membuat 10 Directory yang akan digabungkan dengan masing masing user sesuai dengan bidang mereka masing masing.
Nah untuk membuat Directory saya mengetikkan perintah seperti ini `$ mkdir nama_direktori` 

![gambar](https://1.bp.blogspot.com/-7m3ks5oJl5A/X6gQuPm0HhI/AAAAAAAAA2Q/gm6Nslwe7jMzLDgXGu_bqABSYTo-BXi4ACLcBGAsYHQ/w400-h208/mkdir.png)

Kalian juga bisa memeriksa Directory apa saja yang telah kalian buat di sana, dengan mengetikkan perintah `$ ls –l`. :![gambar](https://1.bp.blogspot.com/-DzsBjCd32u4/X6gRFx2tL9I/AAAAAAAAA2g/0MAuFAKCLMs5qc3i79O17605Mak2ujvhwCLcBGAsYHQ/w400-h144/folder%2Bny.png) 

Seperti ini contoh nya.

Lalu, berikutnya adalah membuat groupnya, kalian bisa mengtikkan perintah `$ groupadd nama_group` :
![gambar](https://1.bp.blogspot.com/-YVQvr75Gp4c/X6gRCjVfDUI/AAAAAAAAA2c/Qm8Gr1jKm2ET5y3RVf9OPGHstASt67FeACLcBGAsYHQ/w400-h223/group.png)
Dan kalian juga bisa menceknya dengan mengetikkan perintah `$ cat /etc/group `

Nah, setelah itu kita akan menyatukan ketiganya yaitu User, Direktori, dan Folder. Dengan cara mengetikkan perintah  `$   -a   nama_user   –d   nama_direktori  -G   nama _group` :
Seperti salah satu contoh disini
![gambar](https://1.bp.blogspot.com/-v0F6ghfIUPw/X6gRAC2HW1I/AAAAAAAAA2Y/X8erxN_VhL0LszNJZwEpV6dW6J4tXSd6gCLcBGAsYHQ/w640-h42/menyatukan.png)
 

Nah, kalau sudah menggabungkan semuanya, kita akan melihat apa yang berubah dengan cara mengetikkan perinta `$  cat  /etc/group` :

![gambar](https://1.bp.blogspot.com/-S2CfBnu4xZs/X6gQgF6FcSI/AAAAAAAAA2M/z0-HCnRlvsMR3UDClOv7NvSpe0PxEUmWwCLcBGAsYHQ/w400-h190/penggabungan.png)
 
Nah, sekarang semuanya sudah tersatukan dengan total 10.


##  Sekian, terimakasih.
