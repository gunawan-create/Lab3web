# LAPORAN PRAKTIKUM 3
DAFTAR ISI
==========
- [LAPORAN PRAKTIKUM 3](#laporan-praktikum-3) 
    - [TUJUAN PRAKTIKUM](#tujuan-praktikum)
    - [LANGKAH - LANGKAH MEMBUAT LIST,TABLE DAN FORM](#langkah-langkah-membuat-list-table-dan-form)
    - [KESIMPULAN](#kesimpulan)

## TUJUAN PRAKTIKUM
Tujuan dari praktikum ini adalah agar mahasiswa memahami struktur dasar pembuatan list (daftar), tabel, dan form pada dokumen HTML, serta mampu mengimplementasikan CSS untuk memperindah tampilan elemen-elemen tersebut. Selain itu, mahasiswa juga diharapkan dapat membuat form dengan elemen tambahan berupa dropdown menu dan listbox dengan multiple selection untuk menambah variasi input data.    

## LANGKAH-LANGKAH MEMBUAT LIST,TABLE DAN FORM

### Step 1 Membuat dokumen HTML
Pertama siapkan dokumen HTML dengan nama file "lab3_list.html".

![gambar1](screenshot/code.png)

### Step 2 Membuat ordered list
setelah itu tambahkan kode pada ordered list seperti ini.

![gambar2](screenshot/code2.png)

### Hasil Tampilan 

![gambar3](screenshot/tampilan.png)

### Step 3 Membuat unorderd list
Unordered list dibuat menggunakan tag 'ul' untuk menampilkan daftar tidak terurut, dan atribut 'type="square"' digunakan untuk mengganti simbol default lingkaran menjadi kotak. Hasil tampilannya berupa daftar dengan simbol kotak di depan setiap item.

![gambar4](screenshot/code3.png)

### Hasil Tampilan

![gambar5](screenshot/tampilan1.png)

### Step 4 Membuat description list
Description list dibuat dengan tag 'dl' untuk menampilkan istilah dan penjelasan. Tag 'dt' digunakan untuk istilah utama, sedangkan 'dd' untuk deskripsi atau penjelasan dari istilah tersebut. Hasil tampilannya berupa daftar fakultas dengan jurusan-jurusan di bawahnya yang menjorok ke dalam.

![gambar6](screenshot/code4.png)

### Hasil Tampilan

![gambar7](screenshot/tampilan2.png)

### Step 5 Membuat Tabel
setelah membuat list, buatlah file baru dengan nama "lab3_tabel.html"

![gambar8](screenshot/code1.png)

Kemudian tambahkan kode untuk membuat tabel sederhana seperti berikut:

![gambar9](screenshot/code5.png)

Pada tabel ini menggunakan tag 'table' untuk menyusun data ke dalam baris dan kolom. Setiap baris ditulis dengan 'tr', sedangkan data dalam kolom menggunakan 'td', dan judul kolom menggunakan 'th'. Atribut border, cellpadding, dan cellspacing digunakan untuk memberi garis serta jarak antar sel agar tampak lebih rapi. Hasilnya adalah tabel tiga kolom berisi nomor, nama fakultas, dan program studi.

### Hasil Tampilan

![gambar10](screenshot/tampilan3.png)


### Step 6 Menambahkan Margin Dan Padding
Dalam tahap margin dan padding ini pada cel data, tambahkan atribut cellpadding dan cellspacing pada tag table.

![gambar11](screenshot/code6.png)

### Hasil Tampilan

![gambar12](screenshot/tampilan4.png)

### Step 7 Menggabungkan Sel data
Selanjutnya untuk menggabungkan sel data, gunakan atribut rowspan dan colspan. dalam atribut rowspan untuk menggabungkan baris (secara vertikal) dan colspan untuk menggabungkan kolom (secara horizontal)

![gambar13](screenshot/code7.png)

### Hasil Tampilan

![gambar14](screenshot/tampilan5.png)

### Step 8 Membuat Form
Dan bagian terakhir buat file baru dengan nama "lab3_form.html"

![gambar15](screenshot/code8.png)

Setelah membuat file form, tambahkan kode untuk membuat form sederhana seperti ini.

![gambar16](screenshot/code9.png)

Pada tab Form ini digunakan untuk menerima input dari pengguna. Elemen-elemen penting yang digunakan antara lain 'input type="text"' untuk nama, 'textarea' untuk alamat, 'input type="radio"' untuk jenis kelamin, dan 'input type="submit"' untuk tombol kirim. Form dibungkus dengan 'fieldset' untuk memberi bingkai dan 'legend' sebagai judul. Hasilnya adalah form dengan kolom pengisian nama, alamat, pilihan jenis kelamin, serta tombol “Login”.

### Hasil Tampilan

![gambar17](screenshot/tampilan6.png)

### Step 9 Menambahkan style pada form
Agar tampilan lebih menarik, bisa ditambahkan dengan CSS seperti berikut.

![gambar18](screenshot/code10.png)

Pada bagian tab CSS digunakan untuk memperindah tampilan form. Label diatur agar sejajar menggunakan 'display: inline-block' dan diberi lebar tertentu. Input dan textarea diberi border berwarna hijau, sedangkan tombol login diberi warna latar hijau dan teks putih agar menonjol. Setelah ditambahkan CSS, tampilan form menjadi lebih rapi dan profesional.

### Hasil tampilan 

![gambar19](screenshot/tampilan7.png)

### Step 10 Menambahkan Dropdown Menu dan Listbox Multiple Selection
Bagian ini menambahkan dua elemen baru pada form, yaitu dropdown menu untuk memilih jurusan dan listbox dengan multiple selection untuk memilih beberapa hobi sekaligus. Dropdown dibuat dengan tag 'select' tanpa atribut multiple, sedangkan listbox ditambahkan atribut multiple dan size="4". Hasilnya, pengguna dapat memilih satu jurusan dari menu dropdown dan lebih dari satu hobi menggunakan kombinasi tombol Ctrl atau Shift saat mengklik.

![gambar20](screenshot/code11.png)

### Hasil Tampilan

![gambar21](screenshot/tampilan8.png)

## KESIMPULAN
Dari praktikum ini dapat disimpulkan bahwa HTML memiliki berbagai elemen yang dapat digunakan untuk menyusun data dan interaksi pengguna, seperti list untuk menampilkan data berurutan, tabel untuk menyajikan data tabular, dan form untuk menerima input pengguna. Penerapan CSS sangat membantu dalam mempercantik dan merapikan tampilan form. Penambahan dropdown menu dan listbox dengan multiple selection membuat form lebih interaktif dan fleksibel dalam menerima berbagai jenis data dari pengguna.


























