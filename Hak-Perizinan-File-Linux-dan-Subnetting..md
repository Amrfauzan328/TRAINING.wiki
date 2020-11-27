# Cara Konfigurasi Permission file di Linux dan Subnetting.



1. Pertama membuat Group dengan command `$ groupadd nama_group`.

![gambar](https://1.bp.blogspot.com/-KEoDZDm9-Vg/X7Pd3VLcovI/AAAAAAAAA88/H74z6i8Bk0wv93ISm5FT73FOzzyefkahQCLcBGAsYHQ/w609-h49/group%2Badd%2Bnya.png)

2. Lalu membuat user dengan command `$ useradd nama_user`.

![gambar](https://1.bp.blogspot.com/-XqFCSLWk3r0/X7Pd2NjWohI/AAAAAAAAA8k/ALtlhYoHvGUMd52-Tgrw0LHffOEy7oXpQCLcBGAsYHQ/w535-h115/USERNYA.png)

3. Dan, sekarang kita membuat Direktori dengan command `$ mkdir nama_folder`.
   saya membuat folder dengan nama cto dan marketing.

4. lalu kita gabungkan user, dan group, dan folder dengan command `$ usermod -a nama_user -d nama_folder -G nama_grou`p .

![gambar](https://1.bp.blogspot.com/-I2caoD8y8iE/X7Pd2BlYC_I/AAAAAAAAA8g/gKZA1An_yqk6p0txBQojMqSgOdXEYTZeACLcBGAsYHQ/w524-h59/GABUNG%2BKOMISARIS.png)

![gambar](https://1.bp.blogspot.com/-XNoMWQcHqzA/X7Pd11Kkc8I/AAAAAAAAA8c/TduK0Kiy-Z4Y8-9BLMgJ-34Lnkf88OvbACLcBGAsYHQ/w583-h102/GABUNG%2BMARKETING.png)

![gambar](https://1.bp.blogspot.com/-Lg6yy8pztjM/X7Pd4v24VhI/AAAAAAAAA9Q/fzeTxN60wuo2JLNii8U3nEKs4JtiScd6ACLcBGAsYHQ/w499-h41/ni.png)

Sekarang saya akan membagi dua kerjaan nya. saya akan membuat permission nya di folder CTO terlebih dahulu. jadi saya akan masuk ke folder Cto dulu dengan command `$ cd nama_folder`.

#  CTO

1. Kita buat file dulu di dalam folder nya dengan command `$ touch nama_file`.

![gambar](https://1.bp.blogspot.com/-l4uA_66Mx2Y/X7Pd4ObG-4I/AAAAAAAAA9E/IWgD162KGfw4vRN3BwOaSyvxV-yFz1-mQCLcBGAsYHQ/w535-h212/ini%2Bya%2Bkalo%2Bbener%2Bmah%2Bfile%2Bcto.png)

2. Lalu kita membuat di setiap file ini saya akan menambah kan Permission Write di Other dengan command `$ chmod o+w nama_file`

![gambar](https://1.bp.blogspot.com/-pF3tskjmTns/X7Pd27gOelI/AAAAAAAAA8w/8qJXAXWr6TUqShr5dSR2AsUVigQmFpCkwCLcBGAsYHQ/w542-h181/cto%2Bwrite%2Bother.png)

3. saya mengganti kepemilikan file dari root menjadi nama user dengan command `$ chown -R nama_user lokasi_folder`

![gambar](https://1.bp.blogspot.com/-cCjKXbPuXSc/X7Pd4_DSMMI/AAAAAAAAA9U/ypyQdTllJT8ZJJ3cdH2gF7svbzpKq4HUQCLcBGAsYHQ/w599-h174/nih%2Bchonnya%2Bganti.png)

4. saya juga akan mengubah permission file untuk user menjadi rwx dengan command $ chmod u+rwx nama_file

![gambar](https://1.bp.blogspot.com/-fPNPUxLXDRg/X7Pd2nmyiGI/AAAAAAAAA8s/tGw9nN_e_y0XP1Sltomypu18vPj7QrhAQCLcBGAsYHQ/w623-h224/cto%2Buser%2Bnya%2Btambah%2Bx.png)

5. kita akan men test file nya dengan user lain tapi satu group dengan user pemilik file. user yang satu group tadi hanya saya beri permission Read. kita akan coba untuk menulis, apakah bisa ?

![gambar](https://1.bp.blogspot.com/-RgNkZG7tHVs/X7Pd3aLqXMI/AAAAAAAAA84/IZXpR9Ga7O4gmJjlrAZVQlweqWoJHYXLACLcBGAsYHQ/w550-h421/hana%2Bunwrite.png)

oke, file is not writeable karna user satu group tidak diizinkan untuk menulis di satu file.
bagaimana kalau kita read saja file nya apakah bisa ?

![gambar](https://1.bp.blogspot.com/-VIatspsOlUw/X7Pd3_TBhQI/AAAAAAAAA9A/XcXTP0SalOAF80sTXJ2ze4PGw3xBReYuwCLcBGAsYHQ/w552-h92/hanya%2Bbisa%2Bread.png)

ternyata bisa, karna user satu group diberikan permission untuk menread file.

Sekarang folder Marketing

# MARKETING



1. Kita bikin file dulu.

![gambar](https://1.bp.blogspot.com/-9U2qZymxaYs/X7Pd4M8jZEI/AAAAAAAAA9I/QcXY_sSuWqoaQmnvLB4YRIF6DwTP65W3ACLcBGAsYHQ/w559-h183/ini%2Bya%2Bkalo%2Bbener%2Bmah%2Bfile%2Bmarketing.png)

2. lalu kita berikan permission sesuka kalian.

![gambar](https://1.bp.blogspot.com/-D7I1bFCVsOQ/X7Pd5frVoGI/AAAAAAAAA9c/RJD-aRHinPIreH1EWupEn-yCUmXUsAkMwCLcBGAsYHQ/w554-h300/yokai.png)

3. lalu mengubah kepemilikan file

![gambar](https://1.bp.blogspot.com/-ckZAgspCMXk/X7Pd5SBIb2I/AAAAAAAAA9g/AC0-ZajIa_0-JNnZsGKxIv5ajPvdMUWAACLcBGAsYHQ/w564-h144/sammm%2Bmarketing.png)

4. lalu mengubah kepemilikan group file.

![gambar](https://1.bp.blogspot.com/-WHPoTnZSmS8/X7Pd2o7yolI/AAAAAAAAA8o/E_UKQfFN-G4_L1r_u3v0xidsD-yyBMIvwCLcBGAsYHQ/w503-h228/chgrp%2B%2Bsama%2Bchown.png)

5. lalu User othernya saya ingin menghilangkan permission write dan execute.

![gambar](https://1.bp.blogspot.com/-JUqcijbHwnk/X7Pd4cEFCtI/AAAAAAAAA9M/T8GSPT5Ma6cnZcqVBrRho74KSF9sRAo5QCLcBGAsYHQ/w520-h264/ngurangin%2Bwx.png)

6. nha, kita akan mencoba dengan menggunakan user lain yang beda group.

![gambar](https://1.bp.blogspot.com/-vmkbLAL1zfo/X7Pd3eWFlLI/AAAAAAAAA80/30liJFrPOSQgrnSDcbN3Y3z0YuSrnKxkACLcBGAsYHQ/w524-h386/denied%2Bdi%2Bother.png)

ada tulisan permission denied. karna other user tidak diberikan untuk mengeksekusi file.




# Subnetting

IP Address = 172.128.10.1/25

Rumus = 2 ^ (32 - 25 ) = 2^7 =128

Network = 172.128.10.0

Broadcast = 172.128.10.127

IP Host Minimal = 172.128.10.1

IP Host Maximal = 172.128.10.126

Range IP = 172.128.10.0 - 172.128.10.127

Subnetmask = 255.255.255.(256 - 128 ) = 255.255.255.128