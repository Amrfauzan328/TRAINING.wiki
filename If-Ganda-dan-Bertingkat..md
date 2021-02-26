### CARA PENGGUNAAN FORMULA IF GANDA DAN IF BERTINGKAT.

Apa itu if ganda ??? IF Ganda adalah rumus yang di dalamnya terdiri dari 2 syarat dan 3 pilihan atau lebih dari itu.
kali ini saya akan memberikan contoh bagaimana menggunakan rumus IF ganda. 
If Ganda ini memiliki 3 tipe, yaitu kita bisa menggunakan if di value true, lalu kita juga bisa menggunakannya di if value false, atau juga kita bisa menggunakan di kedua di value tersebut.
nah, kali ini saya akan memberikan 2 tipe itu kepada kalian.

## IF DI VALUE TRUE.

pertama, kita bikin formula if seperti yang sudah saya ajarkan sebelumnya. di dalam formula if terdapat dua value, yaitu false dan true, skrng saya akan memasukkan formula if di value true di dalam sebuah formula if. 

![gambar](https://1.bp.blogspot.com/-syy5lMA_mtI/YC_SuNl1VxI/AAAAAAAABMo/sPtZ4W9w0iASXP90jUlTAfkLxGzurFvbACLcBGAsYHQ/w868-h295/IF%2BGANDA%2BDI%2BTRUE.png)

penulisan formula nya seperti ini : =if(j5>78,if(j5>80,"BAIK","CUKUP"),"KURANG") formula inilogikanya seperti ini
1. formula if pertama : jika nilai rata rata (j5) lebih dari 78 maka if ke dua akan berlaku, tetapi jika kurang dari 78 maka akan berlaku value false "KURANG"
2. jika nilai rata rata (j5) lebih dari 78 maka value true atau if kedua akan berlaku yaitu jika nilai rata rata (j5) lebih dari 80 maka value true berlaku yaitu "BAIK" tapi kurang dari 80 maka value false berlaku yaitu "CUKUP.

maka hasilnya akan seperti ini.

![gambar](https://1.bp.blogspot.com/-ZJEsfwE9Ws4/YC_SuSjOEUI/AAAAAAAABMs/elMK2hqD70kKnwFQ623QSbafEij5WFQZQCLcBGAsYHQ/w1122-h357/maka%2Bhasilnya%2Bakan%2Bseperti%2Bini.png)

## IF DI VALUE FALSE.

caranya sama seperti penggunaan formula if di value true tetapi sekarang kita meletakkan formula if kedua di value false.

![gambar](https://1.bp.blogspot.com/-rFcmMs5WzeQ/YC_StsC2gjI/AAAAAAAABMg/c8SRbgXGQAoeN9_AHP9Zte5T6-BdcSAWACLcBGAsYHQ/w710-h222/IF%2BGANDA%2BDI%2BFALSE.png)

penulisan formula nya seperti ini : =if(j5>80,"BAIK",if(j5>78,"CUKUP","KURANG")) formula ini logikanya seperti ini
1. formula if pertama : jika nilai rata rata (j5) lebih dari 80 maka value true berlaku "BAIK", tetapi jika kurang dari 80 maka akan berlaku value false yaitu formula If kedua.
2. jika nilai rata rata (j5) lebih dari 80 maka value false atau if kedua akan berlaku yaitu jika nilai rata rata (j5) lebih dari 78 maka value true berlaku yaitu "CUKUP" tapi kurang dari 78 maka value false berlaku yaitu "KURANG".

Maka hasilnya seperti ini.

![gambar](https://1.bp.blogspot.com/-ZJEsfwE9Ws4/YC_SuSjOEUI/AAAAAAAABMs/elMK2hqD70kKnwFQ623QSbafEij5WFQZQCLcBGAsYHQ/w1122-h357/maka%2Bhasilnya%2Bakan%2Bseperti%2Bini.png)



