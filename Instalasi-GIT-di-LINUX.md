# Instalasi Git di Linux

halo, nama saya Amr Fauzan, Di case kali ini saya ingin mengajarkan atau memberi tahu bagaimana cara menginstall git di LINUX
disini saya memakai Linux Debian 9.7. langsung saja kita mulai caranya.

Pertama kita mencek repostori kita terlebih dahulu.
kalian bisa menggunakan Command/Perintah seperti ini `$ nano /etc/apt/sources.list` :

![gambar](https://1.bp.blogspot.com/-kRcbnEWZhds/X6qabPtI79I/AAAAAAAAA4c/c0CQoWnN2owr3znnhhwg5y7GwwFvkX39gCLcBGAsYHQ/w650-h315/cek%2Brepo.png)

nah kalau kalian belum memiliki Repostori lokal, kalian bisa mencari nya di berbagai web.

oke selanjutnya kita update dengan menggunakan command `$ apt-get update`:
![gambar](https://1.bp.blogspot.com/-8uuo5Jt-kvA/X6qabrxBxoI/AAAAAAAAA4g/rRiQMnLiLekNQNAtofpvvnC4Fn17obgiACLcBGAsYHQ/w646-h182/update.png)

jika sudah sekarang kita akan menginstall GIT nya dengan menggunakan command `$ apt-get install git`:
![gambar](https://1.bp.blogspot.com/-_-6nxL1iQbU/X6qaa7DMhLI/AAAAAAAAA4U/hLqLNEXnoSYlNGyRuIpkPjQLZHez9qooQCLcBGAsYHQ/w676-h116/install.png)
karena saya sudah menginstallnya maka tampilannya seperti ini, kalau belum terinstall kalian akan diberikan pertanyaan kurang lebih seperti ini "Apakah anda yakin ingin melanjtkan penginstalan ini ? (y/n) " kalian cukup mengetik Y atau N. karna kita ingin menginstall nya kita pilih Y.


nah, sekarang kita sudah menginstall git nya, kalian bisa menggunakan command `$ git --version` untuk mengetahui git versi berapa yang kalian pakai.

![gambar](https://1.bp.blogspot.com/-ZJAcfbVZOHU/X6qabLhOwHI/AAAAAAAAA4Y/4aTOd0H-eI8HPRBXBZAAttqtxqH0_W0rwCLcBGAsYHQ/w673-h81/udah.png)

## yap, sekian pada kali ini kurang lebihnya mohon maaf, terima kasih.