# Registration page dengan validasi menggunakan JavaScript
Berikut ini adalah bagian dari proses saya belajar coding, dan saat ini saya mencoba membuat registration page disertai dengan validasi menggunakan javascript.
## Fitur 1
Saya menggunakan referensi dari youtube untuk sedikit fitur yang saya gunakan pada registration page ini.
![Screenshot (7)](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/7702993e-18b0-4724-8564-2f2f50082890)
<br>
<br>
<br>

  - Fitur 1
    Terdapat animasi saat kursor fokus terhadap satu kolom. <br>
    Dapat dilihat dari perbedaan antara gambari 1 dan 2
    Mendapatkan inspirasi dari login page google.


    > Gambar 1
      ![Screenshot (7)](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/7702993e-18b0-4724-8564-2f2f50082890)

    > Gambar 2
      ![Screenshot (8)](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/9e82e2c3-bf0d-46c8-8102-ed07020d66b4)

    <br>
    Fitur ini hanya menggunakan css psuedo class :focus pada label dari inputbox <br>
`.inputbox input:focus~label,
.inputbox input:not(:placeholder-shown)~label{
    color: rgb(34,193,195);
    transform: translateX(10px) translateY(-9px) ;
    padding: 0 9px ;
    font-size: 0.90em ;
    background: #fff;
}`
<br>
    Dan pada tag input diberikan syntax `.inputbox input:not(:placeholder-shown)~label ` supaya pada saat kolom input diberi nilai, label pada input tetap berada diatas.
<br>
<br>
![Screenshot (9)](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/e6c0c2ce-7435-4753-8f0d-52e75206e671)
<br>
<br>
<br>
<br>
<br>
<br>
<br>
## Fitur 2
Selanjutnya adalah membuat validasi menggunakan JavaScript.<br>
seperti biasa membuat variable terlebih dahulu <br>
lalu membuat tombol submit tidak mengirimkan pesan apapun dengan `preventDefault()`<br>


![Capture](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/1c9c8bb5-c1c6-4a09-8c0f-ed20638d286e)



<br>
<br>
membuat variable setError dengan parameter element dan message dan didalamnya membuat variable yg mengambil class .error



![3](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/82e467ab-5076-42dd-b9ab-2efd81bed2bd)
<br>
selanjutnya membuat pengkondisian `validateInput()` seperti gambar dibawah ini

![2](https://github.com/Yukoendris/registration-form-with-validation/assets/108189365/3eb6937d-497f-47bd-a591-9c165650671e)
<br>
Selesai.
