# Cara menggunakan rumus Vlookup dan Hlookup di Excel.

Apa itu rumus Vlookup dan Hlookup ? keduanya merupakan shortcut untuk menghitung sebuah data yang berbentuk angka. perbedaan keduanya ialah, Vlookup adalah rumus untuk menampilkan data secara Vertical. sebaliknya dengan Hlookup dapat menampilkan data secara Horizontal. rumus Vlookup dapat ditulis seperti ini 
=Vlookup(lookup_value,tabel_array,col_index_num) atau bisa di artikan seperti ini =VLOOKUP(Nilai Kunci, letak table, nomor kolom).
sama seperti Vlookup, Hlookup juga mempunyai cara menulisan rumus dan cara penulisannya sama seperti Vlookup =HLOOKUP(lookup_value, tabel_array, row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci, letak table, nomor baris).

sekarang saya akan memberikan tutorial bagaimana cara menggunakan kedua rumus tersebut.

## Vlookup
Pertama, kita akan mencoba untuk mengerjakan soal di bawah ini.

![gambar](https://1.bp.blogspot.com/-nlXZqtMx9I8/YCU7sfKIHLI/AAAAAAAABHE/xUnV0rgqH24N0t6rhPW0y-iACWOFicYDQCLcBGAsYHQ/w646-h361/CONTOH%2BSOAL.png)

Yang perlu kalian lakukan adalah menghitung setiap Kolom gaji, TOtal gaji,pajak,gaji bersih.

### Menghitung Gaji Pokok.

Untuk menghitung gaji pokok gunakan fungsi vlookup di sel D5. Setelah mengisi formula disel D5, copy formula atau drag hingga sel D9. Bentuk penulisan fungsinya sama dengan yang telah dijelaskan sebelumnya, yaitu, =VLOOKUP(lookup_value, table_array, col_index_num).
Yang perlu anda ketahui lookup_value, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data. Table_array merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca. Col_index_num, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

Catatan: karena posisi “tabel gaji” yang akan dibaca diposisinya tetap, untuk menghindari kesalahan pada saat copy formula atau drag tambahkan $, untuk mengabsolutkan sel/range. Proses pengerjaannya bisa anda lihat seperti gambar di bawah ini :

![gambar](https://1.bp.blogspot.com/-ITRfDc8UM6Y/YCU7t--cMHI/AAAAAAAABHg/qV7tORARglcIC7PoY7KWYTPCbGsSniFngCLcBGAsYHQ/w642-h313/oke%2Bgaji%2Bpokok.png)

lalu copy sampai pegawai terakhir agar terhitung otomatis.

![gambar](https://1.bp.blogspot.com/-ym3v9AQCGVo/YCU7tzl-gmI/AAAAAAAABHc/PU8JqVEf88UKpOXDGdaBcErZNEvAE8VLwCLcBGAsYHQ/w672-h337/gaji%2Bpokok%2Bdi%2Bcopy%2Bke%2Bbawah.png)

### Menghitung Tunjangan

Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9. Seperti gambar di bawah ini:

![gambar](https://1.bp.blogspot.com/-IuVOKqrgElE/YCU7vYf3ywI/AAAAAAAABH8/XmThCyoqwF0NqhWyIX_YmO9PKFakR6ymwCLcBGAsYHQ/w553-h256/tunjangan.png)

lalu copy lagi kebawah

![gambar](https://1.bp.blogspot.com/-r5wZBXPpADc/YCU7tKPfNGI/AAAAAAAABHQ/HY1_QrgMSA0pJTI84XOl4lkR_IW-wleRQCLcBGAsYHQ/w732-h338/copy%2Bkebawah%2Btunjangna.png)

### Menghitung Transportasi.

Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga sel F9. Lihat gambar di bawah ini, untuk hasilnya:

![gambar](https://1.bp.blogspot.com/-Ms1k654qAlE/YCU7sVv2uhI/AAAAAAAABHM/Mlarf9oOgT8r86KtAJTpuDqum-qzimxqQCLcBGAsYHQ/w734-h351/Transportasi.png)

lalu copy 

![gambar](https://1.bp.blogspot.com/-zMvgDeBmgkQ/YCU7vLXV-cI/AAAAAAAABH0/GRprR4lCYKMHd7DWl4bGKhn3X6T-08mygCLcBGAsYHQ/w580-h252/transport%2Bdi%2Bcopy%2Bke%2Bbawah.png)

### Menghitung Total Gaji.

Untuk menghitung total gaji gunakan fungsi SUM di sel G5, penulisan rumusnya =SUM(D5:F5). Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9. Atau bisa juga dengan langsung menjumlahkannya di sel G5 menjadi seperti ini: =D5+E5+F5, kemudian copy ke bawah.

![gambar](https://1.bp.blogspot.com/-_fE89Ja_oKU/YCU7uup-GlI/AAAAAAAABHw/TH9ZCkl14eMEtAX8NFpOL-3vwNJKKYwvQCLcBGAsYHQ/w693-h302/total%2Bgaji%2Bsum.png)

lalu copy kebawah.

![gambar](https://1.bp.blogspot.com/-8954XCgiFOU/YCU7udG-yWI/AAAAAAAABHs/Ce1HKMp1urAxVu7TQk0P7FZW_m4xAommQCLcBGAsYHQ/w642-h319/total%2Bgaji%2Bcopy%2Bkebawah.png)

## HLOOKUP

### Menghitung Pajak.

Untuk menghitung pajak gunakan fungsi HLOOKUP di sel H5, copy formula atau drag hingga sel H9. Seperti gambar di bawah ini.

![gambar](https://1.bp.blogspot.com/-96ixdQPzThk/YCU7ue9Qt_I/AAAAAAAABHo/8isLIzqhMVEmPIZNAj9L00OqFZSojhgrQCLcBGAsYHQ/w671-h304/pajak%2Bhlook%2Bup.png)

copy kebawah.

![gambar](https://1.bp.blogspot.com/-pwIPyFQVCa0/YCU7uD32QEI/AAAAAAAABHk/M93QJT1-g8wrzVIt9F1S8q4FdH22XisiQCLcBGAsYHQ/w662-h305/pajak%2Bcopy%2Bke%2Bbawah.png)

### Menghitung Gaji Bersih dan TOtal.

Gunakan fungi SUM di sel i5 seperti ini =sum(G5-H5), copy formula atau drag hingga sel I9. Atau anda juga bisa gunakan perintah =G5-H5, kemudian copy atau drag ke bawah sampai sel I9.

Perintah terakhir adalah menghitung “total” masing-masing bagian yang telah Anda kerjakan sebelumnya, dengan menggunakan fungsi SUM di sel D10, copy formula atau drag ke samping kanan sampai ke I10. Hasil akhir semua pengerjaan di atas, bisa di lihat seperti gambar di bawah ini:

![gambar](https://1.bp.blogspot.com/-Lpw8awp0BR0/YCU7tEB_KnI/AAAAAAAABHU/2MGkInyHexwtfhHVCJ3Hz8XRICXU7fiOgCLcBGAsYHQ/w596-h299/gaji%2Bbersih.png)

copy kebawah 

![gambar](https://1.bp.blogspot.com/-hojrB1KedNU/YCU7seNvXFI/AAAAAAAABHI/_5nmUIQpSbMA_5kSEuBXnv_NHcF29LxogCLcBGAsYHQ/w652-h287/copy%2Bkebawah%2Bgaji%2Bbersih.png)

Total

![gambar](https://1.bp.blogspot.com/-6Pt-0V_gbG8/YCU7vKKsVWI/AAAAAAAABH4/HcUpYhpVg2kWsZx_5avWjIaz5g7-43psQCLcBGAsYHQ/w637-h325/total%2Bsemua%2Bgaji%2Bpegawai.png)

copy 

![gambar](https://1.bp.blogspot.com/-1kxfBnAVQrc/YCU7tXdazpI/AAAAAAAABHY/bFLwY_o4GDQuPBTVC2GZptLdsUBqNNNSwCLcBGAsYHQ/w632-h297/copy%2Btotal.png)
