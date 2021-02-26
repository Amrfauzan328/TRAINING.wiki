# Cara menggunakan Rumus Left,Mid,Right di Excel.

Saya akan memberitahukan bagaimana cara menggunakan Rumus Left,Mid,Right di Excel. apa kegunaan dari ketiga rumus tersebut ? . gunanya adalah untuk mengambil sebuah kata atau karakter dari sebagian teks di Excel.
Rumus Left berfungsi sebagai rumus yang mengambil kata atau sebuah karakter dari sebuah teks yang di awali dari kiri.
Rumus Right adalah kebalikan dari fungsi rumus left, yaitu mengambil kata atau sebuah karakter dari sebagian teks yang di awali dari kanan.
Rumus Mid memiliki fungsi yang sama, tetapi kita bisa lebih leluasa mengambil beberapa kata kata atau sebuah karakter dari sebuah teks, kita bisa mengambil sebuah kata dari kanan maupun dari kiri. 

sekarang saya akan memperaktekkan masing masing rumus.

## Rumus Left.

Pertama, saya akan memberitahukan format dari rumus ini.
=left(teks,[jumlahkarakter])

left : nama dari rumus
teks : teks yang ingin kita ambil sebagian katanya teks ini bisa terdapat di dalam cell.
jumlahkarakter : untuk menuliskan seberapa banyak huruf atau kata atau karakter yang ingin kita ambil dari sebagian teks.

contoh : 
=left(C1,12)

yang artinya kita ingin mengambil kata kata atau sebuah karakter di cell C1 dan jumlah karakter yang ingin kita ambil adalah 12 dan diambil dimulai dari kiri.

contoh praktek : 

![gambar](https://1.bp.blogspot.com/-405TkZkVpRM/YDjn4UA4H_I/AAAAAAAABQg/1Xag04hBV48TKj0pf2NlckCAvXtR4xMLACLcBGAsYHQ/w683-h260/LEFT.png)

kalian bisa lihat disana ketika jumlah karakternya kuranng dari nol maka hasilnya akan tertulis #VALUE!

## Rumus Right.

Rumus ini hampir sama seperti left, hanya saja kata kata atau karakter yang di ambil adalah yang berawalan dari kanan.
Pertama, saya akan memberitahukan format dari rumus ini.
=right(teks,[jumlahkarakter])

right : nama dari rumus
teks : teks yang ingin kita ambil sebagian katanya teks ini bisa terdapat di dalam cell.
jumlahkarakter : untuk menuliskan seberapa banyak huruf atau kata atau karakter yang ingin kita ambil dari sebagian teks.

contoh : 
=right(C1,12)

yang artinya kita ingin mengambil kata kata atau sebuah karakter di cell C1 dan jumlah karakter yang ingin kita ambil adalah 12 dan diambil dimulai dari kanan.

contoh praktek :

![gambar](https://1.bp.blogspot.com/-GTHEDI4Z7i8/YDjn4caU-2I/AAAAAAAABQY/rS95LRLwffAssfd7yDvuqMbAL5ffBWXXQCLcBGAsYHQ/w656-h205/RIGHT.png)

kalian bisa lihat disana ketika jumlah karakternya kuranng dari nol maka hasilnya akan tertulis #VALUE!

## Rumus Mid.

di rumus ini akan sedikit berbeda karna ada tambahan value. 
oke, saya akan tuliskan format rumus nya.

=mid(teks,awalkarakter,jumlahkarakter)

mid = nama rumus
teks : teks yang ingin kita ambil sebagian katanya teks ini bisa terdapat di dalam cell.
jumlahkarakter : untuk menuliskan seberapa banyak huruf atau kata atau karakter yang ingin kita ambil dari sebagian teks.
awalkarakter : Posisi karakter pertama yang ingin kita ambil. Jika ingin mengambil dari karakter pertama sebuah teks maka AwalKarakter ini kita isi dengan nilai angka 1.

contoh : 

=mid(B1,1,12)

yang artinya kita akan menggunakan rumus mid untuk mengambil sebuah kata atau karakter dari sebuah teks di cell b1 di awalan kata 1 dan mengambil kata sebanyak 12 karakter.

contoh praktek : 

![gambar](https://1.bp.blogspot.com/-OdQpKZRO5f8/YDjn4Zt0FtI/AAAAAAAABQc/0OW6jwgPlNY8al51cpmbkK_rR-YCQNm_ACLcBGAsYHQ/w724-h290/MID.png)

seperti biasa angka yang kurang dari nol akan menghasilkan #VALUE!