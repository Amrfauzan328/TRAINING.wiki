# Cara Penggunaan Commandline CHMOD dan CHOWN


Halo semua, Sebelumnya saya sudah memberikan Informasi bagaimana cara Pembuatan User, Group, Folder. dan menggabungkan ketiganya menjadi satu. nah, kali ini saya akan mengajarkan bagaimana cara memberikan permission kepada file yang kita buat di dalam folder yang telah kita buat kemarin.
oke, langsung saja kita mulai tutorial nya.


Pertama, saya akan menjelaskan atau memberikan keterangan di setiap Permission.
Ada r,w, dan x.
r = read atau membaca, artinya adalah permission file yang hanya bisa di baca.
w = write atau menulis, artinya adalah permission file yang hanya bisa di tulis.
x = Execute atau eksekusi artinya adalah permission file yang hanya bisa di eksekusi.

oke dalam ketiga Permission tersebut ada nilainya 
r = 4
w = 2
x = 1

nah di dalam sebuah file atau folder Bentuknya akan seperti ini, saya akan memberikan contohnya. :
misal file A permissionnya 
-rwx-wxr--
ada tiga bagian disini yaitu rwx,  -wx, dan r--
nah bagian pertama atau rwx itu khusus Untuk user yang ada di File tersebut, kalau bagian kedua yaitu -wx itu adalah bagian khusus yang di akses oleh group, kalau bagian terakhir --r adalah  khusus untuk other.

nah bagaimana si Prakteknya ? disini saya akan praktekkan sedikit cuplikannya. 

Oke, kita masuk dulu ke satu Directory dengan Command `$ cd nama_folder`
lalu kita cek file apa saja yang ada di Folder tersebut dengan Command `$ ls -lah`

![gambar](https://1.bp.blogspot.com/-swCtMGBhv00/X6wLKnFtJSI/AAAAAAAAA6E/hFGS_cm0-kElJYfhCI3AFytv0FaFkKN8QCLcBGAsYHQ/w613-h460/ini%2B644%2Bbefore.png)
nah kita bisa lihat disini kan permission nya kalau kita hitung setiap bagiannya yaitu 644. nah sekarang saya akan mengubah nya menjadi 655 
dengan menggunakan Command `$ chmod 655 nama_file`

![gambar](https://1.bp.blogspot.com/-ggSTDffg2MM/X6wLJKKOb8I/AAAAAAAAA5o/UmsZrWhT7GwcpNua2waOVZTqlDxNu7S0wCLcBGAsYHQ/w613-h175/OKE%2BINI%2BDIA.png)

bisa dilihat disini Permissionnya berubah, nah saya akan mencoba nya dengan Nilai yang lain seperti : 644,543,654,600,500,554
777
555
504
651

Oke pertama dengan nilai 644 dengan command `$ chmod 644 nama_file`

![gambar](https://1.bp.blogspot.com/-HGPwiYhrGu4/X6wLHqtzIUI/AAAAAAAAA5M/BiWco1sHW5Y6OXtU1uwJuu3G8bGEPh0bACLcBGAsYHQ/w567-h226/644.png)

lalu nilai 543 `$ chmod 543 nama_file`

![gambar](https://1.bp.blogspot.com/-YAtpisqUp4Q/X6wLGqCBItI/AAAAAAAAA44/PMdZdbSCWDI0qfxeCxIhNX9O5F1sACWTgCLcBGAsYHQ/w520-h200/543.png)

654 dengan command yang sama 

![gambar](https://1.bp.blogspot.com/-kkCthq6nJ00/X6wLH1JnJNI/AAAAAAAAA5U/XZb5sFgTVLonchJjC3jM7yXMBiuoEZBUgCLcBGAsYHQ/w531-h224/654.png)

600 :  

![gambar](https://1.bp.blogspot.com/-B5drj6PNPW4/X6wLHf3kOKI/AAAAAAAAA5I/ZfOctTQZ5dQFuq6PxXafQ7gOkgo5U0xUgCLcBGAsYHQ/w484-h195/600.png)

500 : 

![gambar](https://1.bp.blogspot.com/-IrjlQ0yJ-40/X6wLGf-nNKI/AAAAAAAAA40/VV5M9ygtUD8JKaP7uuWvDXdYDyWvR1qSACLcBGAsYHQ/w442-h170/500.png)

554 : 

![gambar](https://1.bp.blogspot.com/-TdqYqyr2jOA/X6wLHN-KilI/AAAAAAAAA5A/yhIUUlzO0sA1oZh1Rs6VwaoE2HDz73EYACLcBGAsYHQ/w489-h214/554.png)

777 : 

![gambar](https://1.bp.blogspot.com/-Vf-k3j7gxZo/X6wLIKMQ0AI/AAAAAAAAA5Y/LLmBMLYVD_I_fj1ev2hgfXRVLae9JlkLACLcBGAsYHQ/w574-h219/777.png)

555 : 

![gambar](https://1.bp.blogspot.com/-H8_jBdlhWsE/X6wLHApbmqI/AAAAAAAAA5E/Yau3KAo4szA4fuKwWccoZmr25HJtPFH9wCLcBGAsYHQ/w597-h231/555.png)

504 : 

![gambar](https://1.bp.blogspot.com/-RkU2-4sVFZQ/X6wLGuRw1AI/AAAAAAAAA48/SBh-sE2KvWww6ayjqy-a6TNeNh4WCA_TQCLcBGAsYHQ/w583-h235/504.png)

651 : 

![gambar](https://1.bp.blogspot.com/-Poiz72t7nxA/X6wLH7DvVII/AAAAAAAAA5Q/DijRC2tCwlgiLPQg4JEUtdthHXw8jIPhQCLcBGAsYHQ/w571-h232/651.png)

nah, itu semua beberapa tampilan Permission sesuai nilainya ada yang hanya bisa di baca, ada yang bisa di tulis, dan ada yang bisa di tulis dan dibaca, dan bahkan ada yang bisa di tulis di baca dan di eksekusi sekaligus.
tetapi semua file itu belum bisa di akses dengan menggunakan User biasa, itu hanya bisa di Akses dengan User Root. bagaimana agar User biasa bisa Mengakses salah satu file tersebut ? nah disnilah kegunaan dari Command `Chown`. oke saya akan memberikan 1 contoh bagaimana chown bekerja.

untuk menggunakan chown kita bisa menggunakan command seperti ini `$ chown -R nama_user:nama_user letak_folder_user`
contoh : 

![gambar](https://1.bp.blogspot.com/-dn47Fzwa2jE/X60aND0eoiI/AAAAAAAAA7A/4inl3ZNxR3oK2uX_spXs46f3KeMWlh2nACLcBGAsYHQ/w550-h201/cilla.png)

nah kita sudah mengubah file itu khusus untuk User Cilla. kita akan masuk sebagai user Cilla dengan menggunakan command `$ su Cilla`
kalau sudah masuk, kita coba untuk menulis di file yang ada dengan menggunakan `$ nano nama_file.txt`

![gambar](https://1.bp.blogspot.com/-6jpXTDJLa9o/X60aNr3Gq4I/AAAAAAAAA7I/BMCtHRPWgLQPLSoBVEB2n8TRo_Rdf5UYQCLcBGAsYHQ/w575-h176/enter.png)


![gambar](https://1.bp.blogspot.com/-9HOuvzyU0k8/X60aOM_s_zI/AAAAAAAAA7Q/aQGmNWmv_ogQ_EvPVnUhLv02_PFDtI6GgCLcBGAsYHQ/w561-h405/test.png)


sekarang kita akan Melihat file nya dengan command `$ cat nama_file`

![gambar](https://1.bp.blogspot.com/-S_2zWdO0--8/X60aM2KaIII/AAAAAAAAA68/7Nu8QxnyjUUhHZU_yb14F82L4QRA2AtfACLcBGAsYHQ/w657-h86/baca.png)

kita bisa membacanya karna User file diberikan permission untuk membaca dan menulisnya. bagaimana jika kita mengaksesnya dengan user lain ?
 mari kita coba.

![gambar](https://1.bp.blogspot.com/-HFaw3lG181I/X60aNtYeHGI/AAAAAAAAA7E/9hNFny3iQsQEXB6YkfdpxsaGLpShG81cgCLcBGAsYHQ/w749-h82/di%2Bdenied%2Bkarna%2Bfile%2Bpermission.png)

tidak bisa di baca karna user lain atau other tidak diberikan permission untuk membacanya.


##  baiklah, cukup sekian tutorial dari saya kurang lebihnya mohon maaf. Terima kasih.







