# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


$$6x^{-3}y^5\times -7x^2y^{-9}$$\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$## Baris Perintah

Satu baris perintah Euler terdiri atas satu atau beberapa perintah
Euler yang diakhiri dengan titik koma ";" atau koma ",". Titik koma
mencegah pencetakan hasil. Koma setelah perintah terakhir boleh
dihilangkan.


Baris perintah berikut hanya akan mencetak hasil ekspresinya, bukan
pemberian nilai (assignment) maupun perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut mencetak kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris-baris perintah dijalankan sesuai urutan saat pengguna menekan
Enter. Jadi Anda memperoleh nilai baru setiap kali menjalankan baris
kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris tersebut selalu
dijalankan bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga cara yang baik untuk memecah perintah yang panjang menjadi
dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk membagi
satu baris menjadi dua pada posisi kursor, dan Ctrl+Back untuk
menggabungkannya kembali.


Untuk melipat semua baris majemuk (multi-line) tekan Ctrl+L. Setelah
itu baris-baris lanjutan hanya terlihat jika salah satunya mendapat
fokus. Untuk melipat satu baris majemuk, awali baris pertamanya dengan
"%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% sama sekali tidak terlihat.


    81

Euler mendukung pengulangan (loop) pada baris perintah, selama
pengulangan tersebut muat dalam satu baris atau satu baris majemuk.
Pada program, batasan ini tentu tidak berlaku. Untuk informasi lebih
lanjut, lihat pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Boleh menggunakan baris majemuk. Pastikan baris diakhiri dengan "
...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Ketika Anda menjalankan suatu perintah, kursor dapat berada pada
posisi mana pun pada baris perintah. Anda dapat kembali ke perintah
sebelumnya atau melompat ke perintah berikutnya dengan tombol panah,
atau mengklik bagian komentar di atas perintah untuk menuju ke
perintah tersebut.


Ketika Anda menggerakkan kursor sepanjang baris, pasangan tanda kurung
buka dan tutup akan disorot. Perhatikan juga baris status: setelah
tanda kurung buka fungsi sqrt(), baris status akan menampilkan teks
bantuan untuk fungsi tersebut. Jalankan perintah dengan tombol Return.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan
dengan F1. Di sana Anda dapat mengetikkan teks yang dicari. Pada baris
kosong, akan ditampilkan bantuan untuk jendela bantuan itu sendiri.
Tekan Escape untuk menghapus baris atau menutup jendela bantuan.


Anda dapat mengklik ganda perintah mana pun untuk membuka bantuan bagi
perintah tersebut. Cobalah mengklik ganda perintah exp pada baris
perintah berikut.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler dengan
Ctrl-C dan Ctrl-V. Untuk menandai teks, seret mouse atau gunakan Shift
bersama tombol kursor. Selain itu, Anda dapat menyalin tanda kurung
yang disorot.


## Sintaks Dasar

Euler mengenal fungsi-fungsi matematika yang biasa. Seperti yang telah
Anda lihat di atas, fungsi trigonometri bekerja dalam radian atau
derajat. Untuk mengubah ke derajat, tambahkan simbol derajat (dengan
tombol F7) pada nilainya, atau gunakan fungsi rad(x). Fungsi akar
kuadrat bernama sqrt dalam Euler. Tentu saja x^(1/2) juga dapat
digunakan.


Untuk memberi nilai pada variabel, gunakan "=" atau ":=". Agar lebih
jelas, pengantar ini menggunakan bentuk yang kedua. Spasi tidak
berpengaruh, tetapi satu spasi di antara perintah diperlukan. Beberapa
perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma
menyembunyikan keluaran perintah. Di akhir baris perintah, tanda ","
dianggap ada jika ";" tidak ada.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


$$e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)$$Anda harus memasang tanda kurung yang benar dan menggunakan / untuk
pecahan. Perhatikan tanda kurung yang disorot sebagai bantuan.
Perhatikan bahwa bilangan Euler e dinamakan E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


$$\left(\frac{\frac17 + \frac18 + 2}{\frac13 + \frac12}\right)^2 \pi$$Anda perlu memasukkannya dalam bentuk satu baris.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Berhati-hatilah memberi tanda kurung pada subekspresi yang harus
dihitung terlebih dahulu. EMT membantu Anda dengan menyorot ekspresi
yang diakhiri oleh tanda kurung tutup. Anda juga harus mengetikkan
nama "pi" untuk huruf Yunani pi.


Hasil perhitungan ini berupa bilangan floating point. Secara default
bilangan tersebut dicetak dengan ketelitian sekitar 12 digit. Pada
baris perintah berikut, kita juga belajar cara merujuk ke hasil
sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Suatu perintah Euler dapat berupa ekspresi atau perintah primitif.
Ekspresi tersusun dari operator dan fungsi. Jika perlu, ekspresi harus
memuat tanda kurung agar urutan pengerjaan benar. Jika ragu, memasang
tanda kurung adalah ide yang baik. Perhatikan bahwa EMT menampilkan
tanda kurung buka dan tutup ketika Anda mengedit baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


+ operator plus (tanda positif)


- operator minus (tanda negatif)


*, /


. perkalian matriks


a^b pangkat untuk a positif atau b bilangan bulat (a**b juga dapat
digunakan)


n! operator faktorial


dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan. Masih
banyak fungsi lainnya.


sin,cos,tan,atan,asin,acos,rad,deg


log,exp,log10,sqrt,logbase


bin,logbin,logfac,mod,floor,ceil,round,abs,sign


conj,re,im,arg,conj,real,complex


beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle


bitand,bitor,bitxor,bitnot


Beberapa perintah memiliki alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ada
keraguan tentang urutan pengerjaan! Bentuk berikut tidak sama dengan
(2^3)^4, yang merupakan nilai default untuk 2^3^4 di EMT (beberapa
sistem numerik melakukannya dengan cara sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama di Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi biner internalnya memakai 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Untai Karakter)

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau dengan +. Hal ini juga berlaku
untuk bilangan, yang dalam kasus ini diubah menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat
menerima banyak digit dan banyak tempat desimal (0 untuk keluaran
padat), dan secara opsional satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dihasilkan oleh
beberapa fungsi ketika hasilnya tidak penting. (String ini dihasilkan
secara otomatis jika fungsi tidak memiliki perintah return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string
tersebut. Hal ini juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor-vektor string
dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini
memuat kode UTF-8. Untuk membuat string seperti ini, gunakan u"..."
dan salah satu entitas HTML. String Unicode dapat digabungkan seperti
string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

Pada komentar, entitas yang sama seperti α, β, dan
seterusnya dapat digunakan. Hal ini dapat menjadi alternatif cepat
pengganti LaTeX. (Keterangan lebih lanjut tentang komentar ada di
bawah.)


Ada beberapa fungsi untuk membuat atau menganalisis string Unicode.
Fungsi strtochar() akan mengenali string Unicode dan menerjemahkannya
dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor bilangan Unicode. Fungsi inversnya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string yang memuat entitas pada suatu
variabel menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean dinyatakan dengan 1=benar (true) atau 0=salah (false) di
Euler. String dapat dibandingkan seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada
bahasa C. (Kata "and" dan "or" hanya dapat digunakan pada syarat di
dalam "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen
tertentu dari suatu vektor. Pada contoh ini, kita menggunakan syarat
isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran default EMT mencetak 12 digit. Agar kita yakin melihat
format default, kita atur ulang format tersebut.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double
dengan ketelitian sekitar 16 digit desimal. Untuk melihat seluruh
digitnya, gunakan perintah "longestformat", atau operator "longest"
untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal suatu bilangan
double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Nilai default-nya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi-fungsi seperti "shortestformat", "shortformat", dan
"longformat" bekerja pada vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12), tetapi hal ini dapat
diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai rujukan, berikut adalah daftar format keluaran yang
terpenting.


shortestformat shortformat longformat, longestformat


format(length,digits) goodformat(length)


fracformat(length)


defformat


Ketelitian internal EMT sekitar 16 tempat desimal, yaitu standar IEEE.
Bilangan disimpan dalam format internal ini.


Namun format keluaran EMT dapat diatur dengan fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Nilai default-nya adalah defformat().


\>defformat; // default


Ada operator pendek yang hanya mencetak satu nilai. Operator "longest"
akan mencetak semua digit yang valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator pendek untuk mencetak hasil dalam format pecahan.
Kita telah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menyimpan bilangan secara biner, nilai 0.1
tidak dapat direpresentasikan secara tepat. Galatnya terakumulasi
sedikit demi sedikit, seperti terlihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Tetapi dengan "longformat" default, Anda tidak akan menyadarinya. Demi
kenyamanan, keluaran bilangan yang sangat kecil dicetak sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika,
yang dapat dievaluasi oleh EMT. Untuk itu, gunakan tanda kurung
setelah ekspresi. Jika Anda ingin memakai string sebagai ekspresi,
gunakan konvensi penamaan "fx" atau "fxy" dan seterusnya. Ekspresi
diutamakan daripada fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter diberikan kepada x, y, dan z secara berurutan. Parameter
tambahan dapat ditambahkan dengan parameter bernama (assigned
parameter).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi selalu menggunakan variabel global, walaupun
di dalam fungsi ada variabel dengan nama yang sama. (Jika tidak,
evaluasi ekspresi di dalam fungsi dapat memberi hasil yang
membingungkan bagi pengguna yang memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin memakai nilai "at" yang berbeda dari nilai globalnya,
Anda perlu menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai rujukan, perlu dicatat bahwa kumpulan panggilan (call
collection, dibahas di bagian lain) dapat memuat ekspresi. Jadi contoh
di atas dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi. Perhatikan bahwa
mendefinisikan fungsi dengan nama yang sama dengan ekspresi simbolik
global akan menghapus variabel tersebut agar tidak terjadi kerancuan
antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamakan
fx, fxy, dan seterusnya. Skema penamaan ini tidak boleh dipakai untuk
fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Suatu bentuk khusus ekspresi mengizinkan variabel apa pun sebagai
parameter tanpa nama pada evaluasi ekspresi, tidak hanya "x", "y", dan
sebagainya. Untuk itu, awali ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan kita memanipulasi ekspresi dalam variabel lain
bagi fungsi-fungsi EMT yang memerlukan ekspresi dalam "x".


Cara paling dasar untuk mendefinisikan fungsi sederhana adalah
menyimpan rumusnya dalam ekspresi simbolik atau numerik. Jika variabel
utamanya x, ekspresi tersebut dapat dievaluasi seperti fungsi.


Seperti terlihat pada contoh berikut, variabel global terlihat selama
evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi
dengan parameter bernama.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi tidak harus simbolik. Hal ini diperlukan jika ekspresi memuat
fungsi yang hanya dikenal oleh kernel numerik, bukan oleh Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk
rinciannya, mulailah dengan tutorial berikut, atau lihat referensi
Maxima. Pengguna Maxima yang ahli perlu memperhatikan bahwa ada
perbedaan antara sintaks asli Maxima dan sintaks default ekspresi
simbolik di EMT.


Matematika simbolik terintegrasi dengan mulus ke dalam Euler melalui
tanda &amp;. Ekspresi apa pun yang diawali dengan &amp; adalah ekspresi
simbolik, yang dievaluasi dan dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat
menangani bilangan yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak.
Mari kita hitung


$$C(44,10) = \frac{44!}{34! \cdot 10!}$$\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini
(demikian juga bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut suatu fungsi, klik ganda fungsi
tersebut. Misalnya, coba klik ganda "&amp;binomial" pada baris perintah
sebelumnya. Perintah ini membuka dokumentasi Maxima yang disediakan
oleh penulis program tersebut.


Anda akan mengetahui bahwa perintah berikut juga dapat digunakan.


$$C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}$$\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan suatu nilai tertentu, gunakan
"with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu Anda dapat menggunakan solusi suatu persamaan pada
persamaan lainnya.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya
adalah adanya bendera (flag) simbolik khusus pada string.


Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan
berikutnya, jika LaTeX terpasang, Anda dapat mencetak ekspresi
simbolik dengan LaTeX. Jika tidak, perintah berikut akan menghasilkan
pesan galat.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp;
(atau &amp; boleh dihilangkan) sebelum perintah. Jangan jalankan perintah
Maxima dengan $ jika LaTeX belum terpasang.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik di-parse oleh Euler. Jika Anda memerlukan sintaks
yang kompleks dalam satu ekspresi, Anda dapat mengapit ekspresi
tersebut dengan "...". Menggunakan lebih dari satu ekspresi sederhana
mungkin dilakukan, tetapi sangat tidak dianjurkan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, ekspresi simbolik dapat digunakan di dalam program,
tetapi harus diapit tanda kutip. Lagi pula, jauh lebih efektif
memanggil Maxima pada saat kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk ke hasil sebelumnya.


Agar lebih mudah, kita simpan solusi ke dalam variabel simbolik.
Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Perintah Maxima juga dapat dimasukkan secara langsung. Awali baris
perintah dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT
(disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli Maxima, Anda mungkin ingin menggunakan sintaks asli
Maxima. Hal ini dapat dilakukan dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat digunakan pada ekspresi simbolik lainnya.
Perhatikan bahwa pada perintah berikut, ruas kanan &amp;= dievaluasi
sebelum diberikan kepada Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai-nilai variabel tertentu, Anda
dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi ekspresi secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk memperoleh kode LaTeX suatu ekspresi, Anda dapat menggunakan
perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, hal ini tidak dapat dilakukan karena Maxima
tidak mendukungnya. Sebagai gantinya, gunakan sintaks "with" (bentuk
yang lebih baik dari perintah at(...) pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Pemberian nilai juga dapat berupa nilai simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik untuk suatu variabel di
Maxima. Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan
nilai awal dan, secara opsional, nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik tersebut. Euler akan melewati pemberian nilai x= dan
sebagainya. Jika Anda tidak memerlukan hasil numerik untuk perhitungan
selanjutnya, Anda juga dapat meminta Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk memperoleh solusi simbolik tertentu, Anda dapat menggunakan
"with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan.
Hasilnya berupa vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki bendera (flag), yang menunjukkan
perlakuan khusus di Maxima. Beberapa bendera dapat digunakan sebagai
perintah, tetapi yang lain tidak. Bendera ditambahkan dengan "|"
(bentuk yang lebih baik dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi

Di EMT, fungsi adalah program yang didefinisikan dengan perintah
"function". Fungsi dapat berupa fungsi satu baris atau fungsi banyak
baris. Fungsi satu baris dapat berupa numerik atau simbolik. Fungsi
satu baris numerik didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, kita tunjukkan semua kemungkinan definisi fungsi
satu baris. Fungsi dapat dievaluasi seperti fungsi bawaan Euler.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor, sesuai dengan bahasa matriks
Euler, karena ekspresi yang digunakan dalam fungsi tersebut sudah
divektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambar. Sebagai ganti ekspresi, kita hanya perlu
menuliskan nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
ditulis dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan,
Anda harus menambahkan kata kunci "overwrite". Menimpa fungsi bawaan
berbahaya dan dapat menimbulkan masalah pada fungsi lain yang
bergantung padanya.


Anda masih dapat memanggil fungsi bawaan dengan "_...", jika fungsi
tersebut berada di inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita hapus redefinisi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini dihilangkan, nilai default digunakan.


\>f(4)


    16

Jika parameter diberi nilai, nilai default ditimpa.


\>f(4,5)


    80

Parameter bernama (assigned parameter) juga menimpanya. Hal ini
digunakan oleh banyak fungsi Euler seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel tersebut harus bersifat
global. Fungsi satu baris dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Tetapi parameter bernama menimpa nilai global.


Jika argumen tidak termasuk dalam daftar parameter yang sudah
ditentukan, argumen tersebut harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di
Euler dan Maxima, dan bekerja di kedua dunia. Ekspresi
pendefinisiannya diproses oleh Maxima sebelum didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu
saja, hal ini hanya berfungsi jika EMT dapat menafsirkan semua yang
ada di dalam fungsi.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau
ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga berfungsi, karena Euler menggunakan ekspresi
simbolik pada fungsi g jika tidak menemukan variabel simbolik g, dan
jika ada fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$\left(2\,x-1\right)^4$$$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$\left(2\,x-1\right)^4+\left(x+2\right)^3$$$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$\left(2\,x-1\right)^4-\left(x+2\right)^3$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$$$16\,x^7+64\,x^6+24\,x^5-120\,x^4-15\,x^3+102\,x^2-52\,x+8$$$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$$$\frac{16\,x^4}{x+2}-\frac{32\,x^3}{x+2}+\frac{24\,x^2}{x+2}-\frac{8
 \,x}{x+2}+\frac{1}{x+2}$$$$\frac{\left(2\,x-1\right)^4}{x+2}$$\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;=, fungsi bersifat simbolik dan dapat digunakan pada ekspresi
simbolik lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan :=, fungsi bersifat numerik. Contoh yang baik adalah integral
tentu seperti


$$f(x) = \int_1^x t^t \, dt,$$yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi
tersebut dapat digunakan untuk vektor x. Secara internal, fungsi
dipanggil sekali untuk setiap nilai x, dan hasilnya disimpan dalam
suatu vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter bernama juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat,
dan untuk elemen individual di tempat lain. Hal ini dimungkinkan
dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik seperti itu dapat digunakan untuk variabel simbolik.


Tetapi fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada juga fungsi simbolik murni, yang tidak dapat digunakan secara
numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Tetapi tentu saja fungsi tersebut dapat digunakan pada ekspresi
simbolik atau pada definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Untuk merangkum:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi simbolik murni.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik dan simbolik.


Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat
menggunakan fungsi solve(). Fungsi ini memerlukan nilai awal untuk
memulai pencarian. Secara internal, solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Hal ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi
berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita cari titik tempat polinomial bernilai 2. Pada solve(),
nilai target default y=0 dapat diubah dengan variabel bernama. Kita
gunakan y=2 dan memeriksanya dengan mengevaluasi polinomial di hasil
sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan
daftar solusi. Kita gunakan penyelesai simbolik solve() yang
disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk memperoleh nilai numeriknya adalah dengan
mengevaluasi solusi tersebut secara numerik seperti ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik pada ekspresi lain, cara
termudah adalah dengan "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Sistem persamaan dapat diselesaikan secara simbolik dengan vektor
persamaan dan penyelesai simbolik solve(). Jawabannya berupa daftar
dari daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Tetapi sering kali kita
ingin menggunakan parameter lokal. Misalkan kita ingin menyelesaikan


$$x^a-a^x=0.1$$dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara memberikan parameter tambahan kepada f() adalah dengan
menggunakan daftar yang memuat nama fungsi dan parameternya (cara lain
adalah dengan parameter setelah titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Hal ini juga berlaku untuk ekspresi. Tetapi dalam kasus ini harus
digunakan elemen daftar bernama. (Keterangan lebih lanjut tentang
daftar ada pada tutorial sintaks EMT.)


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1
  \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0
  \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)
  \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9
  \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks
Euler.


Vektor dan matriks dimasukkan dengan tanda kurung siku;
elemen-elemennya dipisahkan dengan koma, dan baris-barisnya dipisahkan
dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Inti bahasa matriks adalah bahwa semua fungsi dan operator bekerja
elemen demi elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen.
Hal yang sama berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan berupa vektor atau skalar, operan tersebut
diperluas dengan cara yang wajar.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operannya berupa vektor kolom, elemen-elemennya
diterapkan pada semua baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika berupa vektor baris, vektor tersebut diterapkan pada semua kolom.


\>A\*[2,3]


                2             6 
                6            12 

Kita dapat membayangkan perkalian ini seolah-olah vektor baris v telah
digandakan sehingga membentuk matriks yang berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, yang satu vektor baris dan yang
lain vektor kolom. Kita hitung i*j untuk i, j dari 1 sampai 5. Triknya
adalah mengalikan 1:5 dengan transposnya. Bahasa matriks Euler secara
otomatis membuat tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi syarat
tertentu dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan seperti "==", yang memeriksa
kesamaan. Kita memperoleh vektor 0 dan 1, dengan 1 menyatakan benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "nonzeros" memilih elemen-elemen yang tidak
nol. Pada kasus ini, kita memperoleh indeks semua elemen yang lebih
besar daripada 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk memperoleh
nilai-nilai yang bersesuaian pada t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat bilangan 1 sampai 1000
yang bersisa 5 modulo 11 dan bersisa 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat, karena
secara internal menggunakan floating point presisi ganda. Namun, EMT
sering kali sangat berguna.


Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak
bilangan berbentuk kuadrat ditambah 1 yang prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, ada
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang tidak nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengubah elemen-elemen menjadi
suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengubah elemen pada indeks-indeks tersebut
menjadi entri-entri matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Elemen-elemen tersebut juga dapat diambil dalam bentuk vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai
minimum dan maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakannya untuk mengambil nilai maksimum pada setiap
baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, hasilnya sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Tetapi dengan mget(), kita dapat mengambil indeks-indeks dan
menggunakannya untuk mengambil elemen pada posisi yang sama dari
matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi-fungsi Matriks Lain (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas
matriks lainnya. Jika banyak kolomnya tidak sama, matriks yang lebih
pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menempelkan matriks pada sisi matriks lain,
jika banyak barisnya sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika banyak barisnya tidak sama, matriks yang lebih pendek diisi
dengan 0. Ada satu pengecualian dari aturan ini: bilangan real yang
ditempelkan pada matriks akan digunakan sebagai kolom yang seluruh
elemennya bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Kita dapat membuat matriks dari vektor-vektor baris dan kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utamanya adalah menafsirkan vektor ekspresi untuk vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk memperoleh ukuran A, kita dapat menggunakan fungsi-fungsi
berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, ada length().


\>length(2:10)


    9

Ada banyak fungsi lain yang membangkitkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk
memperoleh vektor dengan bilangan selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibangkitkan dengan random
(distribusi seragam) atau normal (distribusi Gauß).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi berguna lainnya, yang menyusun ulang
elemen-elemen suatu matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan hal ini beserta fungsi
dup untuk menulis fungsi rep(), yang mengulang suatu vektor sebanyak n
kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu
matriks. Artinya, flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan indeks i dari
vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk ke indeks elemen pada
v, bukan nilai elemen-elemennya. Jika Anda ingin menghapus elemen
berdasarkan nilainya, Anda harus mencari elemen tersebut terlebih
dahulu. Fungsi indexof(v,x) dapat digunakan untuk mencari elemen x
pada vektor v yang terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, tidak masalah jika menyertakan indeks di luar
jangkauan (seperti 0), indeks ganda, atau indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur diagonal atau membangkitkan
matriks diagonal. Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita memperoleh
matriks baru sebagai hasil setdiag(). Berikut adalah fungsi yang
mengembalikan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Untuk
mendemonstrasikannya, kita susun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa
matriks memastikan bahwa vektor kolom d diterapkan pada matriks baris
demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk masukan matriks dan
vektor, selama hal itu masuk akal.


Misalnya, fungsi sqrt() menghitung akar kuadrat semua elemen vektor
atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah
satu cara menggambar fungsi (cara lainnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat
dibangkitkan dengan mudah.


Pada contoh berikut, kita bangkitkan vektor nilai t[i] dengan jarak
0.1 dari -1 sampai 1. Kemudian kita bangkitkan vektor nilai fungsi


$$s = t^3-t$$\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang wajar. Misalnya, vektor kolom dikalikan vektor baris diperluas
menjadi matriks jika suatu operator diterapkan. Pada contoh berikut,
v' adalah vektor yang ditranspos (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa hal ini sangat berbeda dari perkalian matriks.
Perkalian matriks dinyatakan dengan tanda titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A'
menyatakan transpos. Matriks 1x1 dapat digunakan seperti bilangan
real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita gunakan tanda petik tunggal
(apostrof).


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung hasil kali matriks A dengan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dengan
v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa
vektor 1x1, yang bekerja seperti bilangan real.


\>v.v'


    30

Ada juga fungsi norm (beserta banyak fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.


Berikut adalah ringkasan aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks diterapkan pada
* setiap elemen.

* 
Operator yang bekerja pada dua matriks berukuran sama diterapkan
* pada pasangan elemen yang seletak.

* 
Jika kedua matriks berukuran berbeda, keduanya diperluas dengan cara
* yang wajar sehingga berukuran sama.


Misalnya, skalar dikalikan vektor mengalikan nilai tersebut dengan
setiap elemen vektor. Atau matriks dikalikan vektor (dengan *, bukan
.) memperluas vektor menjadi seukuran matriks dengan menggandakannya.


Berikut adalah kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Vektor baris dikalikan vektor
kolom memperluas keduanya dengan menggandakannya.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks,
bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Berikut adalah daftar singkatnya.
Anda sebaiknya membaca dokumentasi untuk informasi lebih lanjut
tentang perintah-perintah ini.


sum,prod menghitung jumlah dan hasil kali elemen pada setiap baris


cumsum,cumprod melakukan hal yang sama secara kumulatif


menghitung nilai ekstrem pada setiap baris


extrema mengembalikan vektor berisi informasi ekstrem


diag(A,i) mengembalikan diagonal ke-i


setdiag(A,i,v) mengatur diagonal ke-i


id(n) matriks identitas


det(A) determinan


charpoly(A) polinomial karakteristik


eigenvalues(A) nilai-nilai eigen


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : membangkitkan vektor baris dengan jarak yang sama, secara
opsional dengan ukuran langkah.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, ada operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks dirujuk dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor.
Untuk matriks, v[i] mengembalikan baris ke-i secara lengkap.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris yang berisi indeks. Tanda :
menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah dengan menghilangkan indeks sama sekali.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses
seolah-olah elemen-elemen vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flatten) dengan fungsi redim(). Hal ini
diimplementasikan pada fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita atur ulang ke
format default, lalu menghitung tabel nilai sinus dan kosinus.
Perhatikan bahwa sudut dinyatakan dalam radian secara default.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita tambahkan kolom-kolom pada suatu matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan bahasa matriks, kita dapat membuat beberapa tabel dari beberapa
fungsi sekaligus.


Pada contoh berikut, kita hitung t[j]^i untuk i dari 1 sampai n. Kita
memperoleh matriks yang setiap barisnya adalah tabel t^i untuk satu
nilai i, yaitu matriks dengan elemen


$$a_{i,j}=t_j^i,\qquad 1\le j\le101,\qquad 1\le i\le n.$$Fungsi yang tidak dapat bekerja untuk masukan vektor harus
"divektorisasi". Hal ini dapat dilakukan dengan kata kunci "map" pada
definisi fungsi. Dengan demikian fungsi akan dievaluasi untuk setiap
elemen parameter vektor.


Integral numerik integrate() hanya bekerja untuk batas selang berupa
skalar. Jadi kita perlu memvektorisasinya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Sekarang fungsi akan bekerja
untuk vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris matriks secara lengkap.


\>A[2]


    [4,  5,  6]

Pada vektor baris atau vektor kolom, hal ini mengembalikan satu elemen
vektor.


\>v=1:3; v[2]


    2

Agar pasti memperoleh baris pertama untuk matriks 1xn maupun mxn,
tentukan semua kolom dengan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeksnya berupa vektor indeks, Euler akan mengembalikan
baris-baris matriks yang bersesuaian. Di sini kita ingin baris pertama
dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat menyusun ulang A dengan vektor indeks. Tepatnya,
kita tidak mengubah A di sini, tetapi menghitung versi A yang telah
disusun ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks ini juga berlaku untuk kolom. Contoh ini memilih semua
baris A beserta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Atau, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan memberi nilai pada
submatriks A. Hal ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberi nilai pada satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberi nilai pada submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa singkatan diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks di luar batas mengembalikan matriks kosong atau
pesan galat, tergantung pada pengaturan sistem. Defaultnya adalah
pesan galat. Namun ingat bahwa indeks negatif dapat digunakan untuk
mengakses elemen matriks dengan menghitung dari belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Mengurutkan dan Mengacak

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks vektor yang telah terurut pada vektor aslinya. Hal ini
dapat digunakan untuk menyusun ulang vektor lain dengan cara yang sama. Mari kita acak suatu
vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang tepat dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut berisi elemen-elemen unik suatu vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang (sparse), atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss,
matriks invers, atau fit linear. Operator A\b menggunakan versi
algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


          -4.00 
           4.50 

Sebagai contoh lain, kita bangkitkan matriks 200x200 dan jumlah
baris-barisnya. Kemudian kita selesaikan Ax=b dengan matriks invers.
Kita ukur galatnya sebagai simpangan maksimum semua elemen dari 1,
yang tentu saja merupakan solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      1.177724584522366e-12 

Jika sistem tidak memiliki solusi, fit linear meminimumkan norma galat
Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


           1.00        2.00        3.00 
           4.00        5.00        6.00 
           7.00        8.00        9.00 

Determinan matriks ini adalah 0.


\>det(A)


           0.00 

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan
untuk masalah aljabar linear sederhana seperti ini. Kita dapat
mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, lalu
menggunakannya dalam ekspresi simbolik. Bentuk [...] yang biasa untuk
mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan
matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan
pada ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
vektor yang berisi dua vektor: nilai-nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang
cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler seperti
ekspresi simbolik lainnya.


\>A(a=4,b=5)


           1.00        4.00 
           5.00        2.00 

Pada ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris-baris matriks simbolik bekerja seperti pada matriks
numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat memuat pemberian nilai (assignment), dan hal
itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks.
Untuk itu, lihat dokumentasi Maxima atau tutorial Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


          -2.00        1.00 
           1.50       -0.50 

Euler juga memiliki fungsi xinv() yang andal, yang berusaha lebih
keras dan memperoleh hasil yang lebih eksak.


Perhatikan bahwa dengan &amp;:= matriks B telah didefinisikan sebagai
simbolik pada ekspresi simbolik dan sebagai numerik pada ekspresi
numerik. Jadi kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai-nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


          16.12       -1.12       -0.00 

Atau secara simbolik. Lihat tutorial Maxima untuk rinciannya.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang memuat ekspresi. Jika kita
ingin mendefinisikan nilai untuk ekspresi simbolik sekaligus untuk
ekspresi numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


           1.00        3.14 
           4.00        5.00 

Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Ketika
matriks dipindahkan ke bentuk simbolik, hampiran pecahan untuk
bilangan real akan digunakan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindarinya, ada fungsi "mxmset(variabel)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan bilangan floating point, bahkan
dengan bilangan floating point besar (big float) dengan 32 digit.
Namun evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.414213562373095048801688724209698078569671875376948073176679737990732478462107038850387534327641573
 _B \times 10^{0}$$$$1.414213562373095$$Ketelitian bilangan floating point besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan pada ekspresi simbolik mana pun
dengan "@var". Perhatikan bahwa hal ini hanya diperlukan jika variabel
tersebut didefinisikan dengan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga

Berikut ini kita gunakan Euler Math Toolbox (EMT) untuk menghitung
suku bunga. Kita lakukan secara numerik dan simbolik untuk menunjukkan
bagaimana Euler dapat digunakan menyelesaikan masalah kehidupan nyata.


Misalkan Anda memiliki modal awal 5000 (misalnya dalam dolar).


\>K=5000


        5000.00 

Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan
satu kali bunga sederhana dan menghitung hasilnya.


\>K\*1.03


        5150.00 

Euler juga memahami sintaks berikut.


\>K+K\*3%


        5150.00 

Tetapi lebih mudah menggunakan faktor.


\>q=1+3%, K\*q


           1.03 
        5150.00 

Untuk 10 tahun, kita cukup mengalikan faktor-faktornya dan memperoleh
nilai akhir dengan bunga majemuk.


\>K\*q^10


        6719.58 

Untuk keperluan kita, format dapat diatur menjadi 2 digit di belakang
tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang dibulatkan ke 2 digit dalam satu kalimat
lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1
sampai tahun ke-9? Untuk itu, bahasa matriks Euler sangat membantu.
Anda tidak perlu menulis pengulangan, cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 menghasilkan
vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada
vektor elemen demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K,
dan kita memperoleh vektor nilai-nilainya.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung bunga ini adalah
dengan membulatkan ke sen terdekat setiap tahun. Mari kita tambahkan
fungsi untuk itu.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus
melakukan pengulangan sepanjang tahun. Euler menyediakan banyak cara
untuk itu. Cara termudah adalah fungsi iterate, yang mengiterasi suatu
fungsi sebanyak beberapa kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang lebih rapi, menggunakan format
kita dengan tempat desimal tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengambil elemen tertentu dari vektor, kita gunakan indeks dalam
kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3
menghasilkan vektor [1,2,3]. Mari kita bandingkan elemen terakhir dari
nilai yang dibulatkan dengan nilai yang penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Selisihnya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita gunakan fungsi yang lebih lanjut, yang menambahkan
sejumlah uang tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R pada definisi fungsi. Nilai-nilai
tersebut baru perlu ditentukan ketika perintah dijalankan. Kita pilih
R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita lihat bahwa uangnya menurun. Jelas, jika kita hanya memperoleh
bunga 150 pada tahun pertama tetapi mengambil 200, kita kehilangan
uang setiap tahun.


Bagaimana kita menentukan berapa tahun uang tersebut akan bertahan?
Kita perlu menulis pengulangan untuk itu. Cara termudah adalah
mengiterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama
dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah nonzeros(VKR&lt;0) mengembalikan vektor indeks i yang
memenuhi VKR[i]&lt;0, dan min menghitung indeks minimumnya. Karena vektor
selalu dimulai dari indeks 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima
syarat berhenti sebagai argumen. Fungsi kemudian mengembalikan nilai
dan banyaknya iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih tidak pasti. Misalkan
kita tahu bahwa nilainya 0 setelah 50 tahun. Berapa suku bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di
bawah ini kita akan menurunkan rumus-rumus yang diperlukan. Kemudian
Anda akan melihat bahwa tidak ada rumus mudah untuk suku bunga. Tetapi
untuk saat ini, kita menargetkan solusi numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi
sebanyak n kali. Kita tambahkan semua parameter pada fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


$$x_{n+1} = x_n \cdot \left(1+ \frac{P}{100}\right) + R$$Tetapi sekarang kita tidak lagi menggunakan nilai global R pada
ekspresi kita. Fungsi seperti iterate() memiliki trik khusus di Euler:
Anda dapat memberikan nilai variabel pada ekspresi sebagai parameter
setelah titik koma. Dalam kasus ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil
indeks [-1].


Mari kita coba uji.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya
adalah 3.15% per tahun. Kita ambil nilai awal 3% untuk algoritma
tersebut. Fungsi solve() selalu memerlukan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan
berikut: berapa banyak yang dapat kita ambil per tahun agar modal awal
habis setelah 20 tahun dengan suku bunga 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat menyelesaikan untuk banyaknya tahun,
karena fungsi kita menganggap n sebagai bilangan bulat.


## Solusi Simbolik Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah
ini. Pertama kita definisikan fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang kita dapat mengiterasi fungsi ini.


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat suatu pola. Setelah n periode kita memperoleh


$$K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R$$Rumus tersebut adalah rumus jumlah deret geometri, yang dikenal oleh
Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Hal ini agak rumit. Jumlah tersebut dievaluasi dengan bendera
"simpsum" untuk menyederhanakannya menjadi hasil bagi.


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya,
tetapi lebih efektif.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapan
modal kita habis? Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menyatakan bahwa nilainya akan negatif setelah 21 tahun.


Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung
rumus-rumus pembayaran.


Misalkan kita memperoleh pinjaman sebesar K, dan membayar n kali
angsuran sebesar R (dimulai setelah tahun pertama) dengan sisa utang
Kn (pada saat angsuran terakhir). Rumusnya jelas sebagai berikut.


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini dinyatakan dalam


$$i = \frac{P}{100}$$\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan untuk angsuran R secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti yang dapat Anda lihat dari rumusnya, fungsi ini menghasilkan
galat floating point untuk i=0. Euler tetap menggambarnya.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Tentu saja, kita memiliki limit berikut. Jelas, tanpa bunga kita harus
membayar kembali 10 angsuran sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya lebih
rapi jika kita terapkan penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$# Latihan Soal Aljabar

Pada bagian ini dikerjakan soal-soal Aljabar yang dipilih dari file
AlgebraExcercises.pdf (Exercise Set pada Bab R, Bab 9, dan Mid-Chapter
Mixed Review), menggunakan perintah-perintah EMT yang telah dipelajari
pada notebook ini. Setiap soal ditulis dalam format LaTeX, diikuti
perintah EMT, hasil, dan penjelasannya. Hasil eksak atau simbolik
ditampilkan dengan format LaTeX (perintah diawali $&amp;).


## A. Eksponen Bulat, Notasi Ilmiah, dan Urutan Operasi (Exercise Set

R.2)


Uraian Materi: Untuk bilangan real a tidak nol serta bilangan bulat m
dan n berlaku sifat-sifat eksponen


$$a^{-n}=\frac1{a^n},\qquad a^m\cdot a^n=a^{m+n},\qquad \frac{a^m}{a^n}=a^{m-n},\qquad (a^m)^n=a^{mn},\qquad a^0=1.$$Notasi ilmiah menulis suatu bilangan positif sebagai


$$N=m\times10^{e},\qquad 1\le m<10,\quad e\in\mathbb{Z},$$dengan e=floor(log10 N) dan m=N/10^e. Urutan operasi: kurung, pangkat,
perkalian dan pembagian (dari kiri ke kanan), lalu penjumlahan dan
pengurangan.


Soal R.2 no. 1: Tulis ekspresi yang ekuivalen tanpa eksponen negatif.


$$3^{-7}$$\>$&3^(-7)


$$\frac{1}{2187}$$Penjelasan: Menurut definisi eksponen negatif,


$$3^{-7}=\frac1{3^7}=\frac1{2187}.$$Soal R.2 no. 21: Sederhanakan.


$$2x^3\cdot3x^2$$\>$&2\*x^3\*3\*x^2


$$6\,x^5$$Penjelasan: Koefisien dikalikan dan pangkat dari basis yang sama
dijumlahkan:


$$2x^3\cdot3x^2=(2\cdot3)\,x^{3+2}=6x^5.$$Soal R.2 no. 25: Sederhanakan.


$$\left(6x^{-3}y^5\right)\left(-7x^2y^{-9}\right)$$\>$&(6\*x^(-3)\*y^5)\*(-7\*x^2\*y^(-9))


$$-\frac{42}{x\,y^4}$$Penjelasan: Koefisien dan masing-masing basis dikerjakan terpisah:


$$6\cdot(-7)\cdot x^{-3+2}\cdot y^{5-9}=-42x^{-1}y^{-4}=-\frac{42}{x\,y^4}.$$Soal R.2 no. 43: Sederhanakan.


$$\left(-5c^{-1}d^{-2}\right)^{-2}$$\>$&(-5\*c^(-1)\*d^(-2))^(-2)


$$\frac{c^2\,d^4}{25}$$Penjelasan: Setiap faktor dipangkatkan -2:


$$(-5)^{-2}\,(c^{-1})^{-2}\,(d^{-2})^{-2}=\frac1{25}\,c^{2}d^{4}=\frac{c^2d^4}{25}.$$Soal R.2 no. 47: Sederhanakan.


$$\left(\frac{2x^{-3}y^7}{z^{-1}}\right)^3$$\>$&(2\*x^(-3)\*y^7/z^(-1))^3


$$\frac{8\,y^{21}\,z^3}{x^9}$$Penjelasan: Karena 1/z^(-1) = z, dan setiap faktor dipangkatkan 3,


$$\left(2x^{-3}y^7z\right)^3=2^3x^{-9}y^{21}z^3=\frac{8y^{21}z^3}{x^9}.$$Soal R.2 no. 51 dan 53: Ubah ke notasi ilmiah.


$$16{,}500{,}000\qquad\text{dan}\qquad 0.000000437$$\>e=floor(log10(16500000)), m=16500000/10^e


           7.00 
           1.65 

\>e=floor(log10(0.000000437)), m=0.000000437/10^e


          -7.00 
           4.37 

Penjelasan: Eksponen e adalah bagian bulat dari logaritma basis 10,
dan mantisa m diperoleh dengan membagi bilangan dengan 10^e. Jadi


$$16{,}500{,}000=1.65\times10^{7},\qquad 0.000000437=4.37\times10^{-7}.$$Soal R.2 no. 61 dan 62: Ubah ke notasi desimal.


$$7.6\times10^{5}\qquad\text{dan}\qquad 3.4\times10^{-6}$$\>7.6\*10^5, 3.4\*10^-6


      760000.00 
           0.00 

Penjelasan: Eksponen positif menggeser koma desimal ke kanan, eksponen
negatif menggesernya ke kiri:


$$7.6\times10^5=760{,}000,\qquad 3.4\times10^{-6}=0.0000034.$$Soal R.2 no. 71, 75, dan 79: Hitung dan tuliskan jawaban dalam notasi
ilmiah.


$$\left(4.2\times10^{7}\right)\left(3.2\times10^{-2}\right),\qquad \frac{6.4\times10^{-7}}{8.0\times10^{6}},\qquad \frac{51.2\times10^{9}}{76\times10^{6}}$$\>4.2e7\*3.2e-2, 6.4e-7/8.0e6, 51.2e9/76e6


     1344000.00 
           0.00 
         673.68 

Penjelasan: Mantisa dioperasikan sendiri dan eksponen sepuluh
dioperasikan dengan sifat eksponen:


$$(4.2)(3.2)\times10^{7-2}=13.44\times10^{5}=1.344\times10^{6},$$$$\frac{6.4}{8.0}\times10^{-7-6}=0.8\times10^{-13}=8.0\times10^{-14},$$$$\frac{51.2\times10^{9}}{76\times10^{6}}\approx0.6737\times10^{3}\approx6.74\times10^{2}.$$Pada soal terakhir (sampah di jalan raya AS), rata-rata terdapat
sekitar 674 buah sampah per mil.


Soal R.2 no. 83: Jarak ke bintang. Bintang terdekat, Alpha Centauri C,
berjarak sekitar 4.22 tahun cahaya, dan satu tahun cahaya sekitar 5.88
x 10^12 mil. Berapa mil jarak Bumi ke bintang tersebut?


$$4.22\times\left(5.88\times10^{12}\right)$$\>4.22\*5.88e12


    24813600000000.00 

Penjelasan: Karena 4.22 x 5.88 = 24.8136,


$$4.22\times5.88\times10^{12}=24.8136\times10^{12}\approx2.48\times10^{13}\ \text{mil}.$$Soal R.2 no. 87 dan 89: Hitung.


$$5\cdot3+8\cdot3^2+4(6-2),\qquad 16\div4\cdot4\div2\cdot256$$\>5\*3+8\*3^2+4\*(6-2)


         103.00 

\>16/4\*4/2\*256


        2048.00 

Penjelasan: Pangkat dihitung lebih dahulu, kemudian perkalian dan
pembagian dari kiri ke kanan, baru penjumlahan:


$$15+8\cdot9+4\cdot4=15+72+16=103,$$$$16\div4=4,\quad 4\cdot4=16,\quad 16\div2=8,\quad 8\cdot256=2048.$$## B. Perkalian Polinomial (Exercise Set R.3)

Uraian Materi: Perkalian polinomial memakai sifat distributif.
Rumus-rumus hasil kali istimewa yang sering dipakai adalah


$$(A+B)(A-B)=A^2-B^2,\qquad (A\pm B)^2=A^2\pm2AB+B^2.$$Pada EMT, perintah expand menjabarkan hasil kali menjadi jumlah
suku-suku.


Soal R.3 no. 17: Kalikan.


$$(a-b)\left(2a^3-ab+3b^2\right)$$\>$&expand((a-b)\*(2\*a^3-a\*b+3\*b^2))


$$-3\,b^3+4\,a\,b^2-2\,a^3\,b-a^2\,b+2\,a^4$$Penjelasan:


$$(a-b)\left(2a^3-ab+3b^2\right)=a\cdot(2a^3-ab+3b^2)-b\cdot(2a^3-ab+3b^2)=2a^4-a^2b+3ab^2-2a^3b+ab^2-3b^3=2a^4-2a^3b-a^2b+4ab^2-3b^3.$$Soal R.3 no. 19: Kalikan.


$$(y-3)(y+5)$$\>$&expand((y-3)\*(y+5))


$$y^2+2\,y-15$$Penjelasan:


$$(y-3)(y+5)=y^2+5y-3y-15=y^2+2y-15.$$Soal R.3 no. 25: Kalikan.


$$(2x+3y)(2x+y)$$\>$&expand((2\*x+3\*y)\*(2\*x+y))


$$3\,y^2+8\,x\,y+4\,x^2$$Penjelasan:


$$(2x+3y)(2x+y)=4x^2+2xy+6xy+3y^2=4x^2+8xy+3y^2.$$Soal R.3 no. 33: Kalikan.


$$(2x+3y)^2$$\>$&expand((2\*x+3\*y)^2)


$$9\,y^2+12\,x\,y+4\,x^2$$Penjelasan:


$$(2x+3y)^2=(2x)^2+2(2x)(3y)+(3y)^2=4x^2+12xy+9y^2.$$Soal R.3 no. 43: Kalikan.


$$(2x+3y+4)(2x+3y-4)$$\>$&expand((2\*x+3\*y+4)\*(2\*x+3\*y-4))


$$9\,y^2+12\,x\,y+4\,x^2-16$$Penjelasan:


$$(2x+3y+4)(2x+3y-4)=(2x+3y)^2-4^2=4x^2+12xy+9y^2-16.$$Soal R.3 no. 45: Kalikan.


$$(x+1)(x-1)\left(x^2+1\right)$$\>$&expand((x+1)\*(x-1)\*(x^2+1))


$$x^4-1$$Penjelasan:


$$(x+1)(x-1)\left(x^2+1\right)=\left(x^2-1\right)\left(x^2+1\right)=x^4-1.$$## C. Pemfaktoran (Exercise Set R.4)

Uraian Materi: Strategi pemfaktoran: (1) keluarkan faktor persekutuan
terbesar; (2) dua suku: selisih kuadrat, jumlah atau selisih kubik;
(3) tiga suku: kuadrat binomial atau trinomial; (4) empat suku atau
lebih: pengelompokan. Pemfaktoran harus dilakukan selengkap mungkin.
Pada EMT digunakan perintah factor dari Maxima.


Soal R.4 no. 13: Faktorkan.


$$24x^3-36x^2+72x-108$$\>$&factor(24\*x^3-36\*x^2+72\*x-108)


$$12\,\left(2\,x-3\right)\,\left(x^2+3\right)$$Penjelasan:


$$24x^3-36x^2+72x-108=12\left(2x^3-3x^2+6x-9\right)=12\left[x^2(2x-3)+3(2x-3)\right]=12(2x-3)\left(x^2+3\right).$$Soal R.4 no. 15: Faktorkan.


$$x^3-x^2-5x+5$$\>$&factor(x^3-x^2-5\*x+5)


$$\left(x-1\right)\,\left(x^2-5\right)$$Penjelasan:


$$x^3-x^2-5x+5=x^2(x-1)-5(x-1)=(x-1)\left(x^2-5\right).$$Soal R.4 no. 19: Faktorkan.


$$w^2-7w+10$$\>$&factor(w^2-7\*w+10)


$$\left(w-5\right)\,\left(w-2\right)$$Penjelasan:


$$w^2-7w+10=(w-2)(w-5),\quad\text{karena}\ (-2)(-5)=10\ \text{dan}\ (-2)+(-5)=-7.$$Soal R.4 no. 22: Faktorkan.


$$x^2-8x+12$$\>$&factor(x^2-8\*x+12)


$$\left(x-6\right)\,\left(x-2\right)$$Penjelasan:


$$x^2-8x+12=(x-2)(x-6),\quad\text{karena}\ (-2)(-6)=12\ \text{dan}\ (-2)+(-6)=-8.$$Catatan: pada soal no. 15, faktor x^2-5 tidak dapat difaktorkan lagi
dengan koefisien bulat (tidak ada dua bilangan bulat yang hasil
kalinya -5 dan jumlahnya 0), sehingga pemfaktoran sudah lengkap.


## D. Persamaan Linear dan Kuadrat, Rumus (Exercise Set R.5)

Uraian Materi: Persamaan linear satu variabel berbentuk ax+b=0 (a
tidak nol), dan persamaan kuadrat berbentuk ax^2+bx+c=0 dengan
penyelesaian rumus kuadrat


$$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}.$$Prinsip-prinsip penyelesaian persamaan: prinsip penjumlahan, prinsip
perkalian, prinsip hasil kali nol (jika pq=0 maka p=0 atau q=0), dan
prinsip akar kuadrat (jika x^2=k maka x=+-akar k). Pada EMT, persamaan
diselesaikan secara eksak dengan solve dari Maxima, atau secara
numerik dengan solve yang memerlukan nilai awal.


Soal R.5 no. 31: Selesaikan.


$$7(3x+6)=11-(x+2)$$\>$&solve(7\*(3\*x+6)=11-(x+2),x)


$$\left[ x=-\frac{3}{2} \right] $$Penjelasan: Setelah dijabarkan,


$$21x+42=9-x\ \Longrightarrow\ 22x=-33\ \Longrightarrow\ x=-\frac32.$$Soal R.5 no. 35: Selesaikan.


$$x^2+3x-28=0$$\>$&solve(x^2+3\*x-28=0,x)


$$\left[ x=4 , x=-7 \right] $$\>solve("x^2+3\*x-28",3), solve("x^2+3\*x-28",-8)


           4.00 
          -7.00 

Penjelasan: Persamaan difaktorkan menjadi


$$(x+7)(x-4)=0\ \Longrightarrow\ x=-7\ \ \text{atau}\ \ x=4.$$Penyelesai numerik solve memberikan nilai yang sama jika diberi nilai
awal di dekat masing-masing akar.


Soal R.5 no. 45 dan 47: Selesaikan.


$$3y^2+8y+4=0\qquad\text{dan}\qquad 12z^2+z=6$$\>$&solve(3\*y^2+8\*y+4=0,y)


$$\left[ y=-\frac{2}{3} , y=-2 \right] $$\>$&solve(12\*z^2+z=6,z)


$$\left[ z=-\frac{3}{4} , z=\frac{2}{3} \right] $$Penjelasan: Persamaan pertama difaktorkan,


$$3y^2+8y+4=(3y+2)(y+2)=0\ \Longrightarrow\ y=-\frac23\ \ \text{atau}\ \ y=-2.$$Persamaan kedua dengan rumus kuadrat, dengan a=12, b=1, c=-6:


$$z=\frac{-1\pm\sqrt{1+288}}{24}=\frac{-1\pm17}{24}\ \Longrightarrow\ z=\frac23\ \ \text{atau}\ \ z=-\frac34.$$Soal R.5 no. 51: Selesaikan.


$$14=x(x-5)$$\>$&solve(14=x\*(x-5),x)


$$\left[ x=7 , x=-2 \right] $$Penjelasan: Persamaan diubah menjadi bentuk baku lalu difaktorkan:


$$x^2-5x-14=0\ \Longrightarrow\ (x-7)(x+2)=0\ \Longrightarrow\ x=7\ \ \text{atau}\ \ x=-2.$$Soal R.5 no. 87: Selesaikan persamaan suku banyak berikut.


$$3x^3+6x^2-27x-54=0$$\>$&factor(3\*x^3+6\*x^2-27\*x-54)


$$3\,\left(x-3\right)\,\left(x+2\right)\,\left(x+3\right)$$\>$&solve(3\*x^3+6\*x^2-27\*x-54=0,x)


$$\left[ x=-3 , x=-2 , x=3 \right] $$Penjelasan: Dengan pengelompokan,


$$3x^3+6x^2-27x-54=3\left[x^2(x+2)-9(x+2)\right]=3(x+2)(x-3)(x+3)=0,$$sehingga akar-akarnya adalah


$$x=-2,\qquad x=3,\qquad x=-3.$$Soal R.5 no. 65 dan 69: Selesaikan rumus untuk huruf yang diminta.
(Pada soal asli luas trapesium ditulis dengan huruf A; di sini
digunakan Luas agar tidak bertabrakan dengan variabel matriks A yang
sudah didefinisikan di notebook ini.)


$$\text{Luas}=\frac12h\left(b_1+b_2\right)\ \text{untuk}\ h,\qquad F=\frac95C+32\ \text{untuk}\ C$$\>$&solve(Luas=h\*(b1+b2)/2,h)


$$\left[ h=\frac{2\,{\it Luas}}{{\it b_2}+{\it b_1}} \right] $$\>$&solve(F=9/5\*C+32,C)


$$\left[ C=\frac{5\,F-160}{9} \right] $$Penjelasan: Pada rumus pertama, kedua ruas dikalikan 2 lalu dibagi
(b1+b2):


$$2\,\text{Luas}=h\left(b_1+b_2\right)\ \Longrightarrow\ h=\frac{2\,\text{Luas}}{b_1+b_2}.$$Pada rumus konversi suhu, 32 dikurangkan dari kedua ruas lalu
dikalikan 5/9:


$$F-32=\frac95C\ \Longrightarrow\ C=\frac59(F-32).$$## E. Ekspresi Rasional (Exercise Set R.6)

Uraian Materi: Penjumlahan dan pengurangan ekspresi rasional dilakukan
dengan menyamakan penyebut (kelipatan persekutuan terkecil), kemudian
pembilangnya dijumlahkan atau dikurangkan:


$$\frac pq\pm\frac rs=\frac{ps\pm qr}{qs}.$$Pada EMT digunakan perintah ratsimp atau factor (melalui flag |
ratsimp seperti pada contoh di atas) untuk menyederhanakan hasilnya.


Soal R.6 no. 65: Jumlahkan dan sederhanakan.


$$\frac1{x-3}+\frac2{x+3}$$\>$&1/(x-3)+2/(x+3) | ratsimp


$$\frac{3\,x-3}{x^2-9}$$\>$&factor(%)


$$\frac{3\,\left(x-1\right)}{\left(x-3\right)\,\left(x+3\right)}$$Penjelasan: Penyebut persekutuannya adalah (x-3)(x+3), sehingga


$$\frac{(x+3)+2(x-3)}{(x-3)(x+3)}=\frac{3x-3}{x^2-9}=\frac{3(x-1)}{(x-3)(x+3)}.$$Soal R.6 no. 66: Kurangkan dan sederhanakan.


$$\frac5{x+1}-\frac3{x-2}$$\>$&5/(x+1)-3/(x-2) | ratsimp


$$\frac{2\,x-13}{x^2-x-2}$$Penjelasan: Penyebut persekutuannya adalah (x+1)(x-2) = x^2-x-2,
sehingga


$$\frac{5(x-2)-3(x+1)}{(x+1)(x-2)}=\frac{5x-10-3x-3}{(x+1)(x-2)}=\frac{2x-13}{x^2-x-2}.$$Soal R.6 no. 71 dan 72: Sederhanakan hasil bagi selisih (ekspresi
seperti ini muncul pada definisi turunan).


$$\frac{(x+h)^2-x^2}{h},\qquad \frac{\frac1{x+h}-\frac1x}{h}$$\>$&expand(((x+h)^2-x^2)/h) | ratsimp


$$2\,x+h$$\>$&((1/(x+h)-1/x)/h) | ratsimp


$$-\frac{1}{x^2+h\,x}$$Penjelasan: Untuk soal pertama,


$$\frac{(x+h)^2-x^2}{h}=\frac{x^2+2xh+h^2-x^2}{h}=\frac{h(2x+h)}{h}=2x+h.$$Untuk soal kedua,


$$\frac{\frac1{x+h}-\frac1x}{h}=\frac{\frac{x-(x+h)}{x(x+h)}}{h}=\frac{-h}{h\,x(x+h)}=-\frac1{x(x+h)}=-\frac{1}{x^2+hx}.$$## F. Sistem Persamaan Linear Tiga Variabel (Exercise Set 9.2)

Uraian Materi: Sistem tiga persamaan linear dengan tiga variabel dapat
ditulis dalam bentuk matriks Mx=r dengan M matriks koefisien, x vektor
variabel, dan r vektor ruas kanan. Jika determinan M tidak nol, sistem
mempunyai solusi tunggal


$$\mathbf{x}=M^{-1}\mathbf{r}.$$Jika determinan M sama dengan nol, sistem tidak mempunyai solusi atau
mempunyai tak hingga banyak solusi. Pada EMT solusi numerik diperoleh
dengan operator M\r, sedangkan solusi eksak diperoleh dengan solve
dari Maxima.


Soal 9.2 no. 1: Selesaikan sistem persamaan.


$$\begin{cases}x+y+z=2\\6x-4y+5z=31\\5x+2y+2z=13\end{cases}$$\>$&solve([x+y+z=2,6\*x-4\*y+5\*z=31,5\*x+2\*y+2\*z=13],[x,y,z])


$$\left[ \left[ x=3 , y=-2 , z=1 \right]  \right] $$\>M1=[1,1,1;6,-4,5;5,2,2]; r1=[2;31;13]; M1\\r1


           3.00 
          -2.00 
           1.00 

\>det(M1)


          27.00 

Penjelasan: Sistem ini mempunyai determinan


$$\det M=27\ne0,$$sehingga solusinya tunggal, yaitu


$$x=3,\qquad y=-2,\qquad z=1.$$Pemeriksaan: 3-2+1=2; 18+8+5=31; 15-4+2=13.


Soal 9.2 no. 7: Selesaikan sistem persamaan.


$$\begin{cases}x+2y-z=-8\\2x-y+z=4\\8x+y+z=2\end{cases}$$\>$&solve([x+2\*y-z=-8,2\*x-y+z=4,8\*x+y+z=2],[x,y,z])


$$\left[  \right] $$\>M2=[1,2,-1;2,-1,1;8,1,1]; det(M2)


           0.00 

Penjelasan: Determinan matriks koefisien adalah


$$\det\begin{pmatrix}1&2&-1\\2&-1&1\\8&1&1\end{pmatrix}=1(-2)-2(-6)+(-1)(10)=-2+12-10=0.$$Karena determinannya nol, matriks tidak mempunyai invers dan operator
\ tidak dapat dipakai. Maxima mengembalikan daftar kosong [], yang
berarti sistem tidak mempunyai solusi (sistem inkonsisten): dua
persamaan pertama dijumlahkan menghasilkan 3x+y=-4, sedangkan
persamaan ketiga memberi 8x+y+z=2 yang tidak konsisten dengan
keduanya.


Soal 9.2 (Contoh 4): Penjualan perlengkapan olahraga salju (snow
sports) pada tahun 2006, 2007, dan 2008 berturut-turut adalah 296,
423, dan 402 (juta dolar). Dengan x = banyak tahun setelah 2006,
tentukan fungsi kuadrat yang melalui ketiga titik data, lalu taksir
penjualan pada tahun 2009.


$$f(x)=ax^2+bx+c,\qquad f(0)=296,\quad f(1)=423,\quad f(2)=402.$$\>M3=[0,0,1;1,1,1;4,2,1]; r3=[296;423;402]; abc=M3\\r3


         -74.00 
         201.00 
         296.00 

\>$&solve([c=296,a+b+c=423,4\*a+2\*b+c=402],[a,b,c])


$$\left[ \left[ a=-74 , b=201 , c=296 \right]  \right] $$\>abc[1]\*3^2+abc[2]\*3+abc[3]


         233.00 

Penjelasan: Substitusi ketiga titik ke f(x) menghasilkan sistem


$$c=296,\qquad a+b+c=423,\qquad 4a+2b+c=402,$$dengan solusi a=-74, b=201, c=296. Jadi


$$f(x)=-74x^2+201x+296,\qquad f(3)=-74\cdot9+201\cdot3+296=233.$$Penjualan pada tahun 2009 (3 tahun setelah 2006) diperkirakan sebesar
233 juta dolar.


## G. Operasi Matriks (Mid-Chapter Mixed Review, Bab 9)

Uraian Materi: Perkalian matriks pada umumnya tidak komutatif, yaitu
AB tidak sama dengan BA. Akibatnya, rumus hasil kali istimewa pada
bilangan tidak selalu berlaku pada matriks. Misalnya


$$(A+B)^2=A^2+AB+BA+B^2\ \ne\ A^2+2AB+B^2\quad\text{(jika }AB\ne BA\text{)},$$$$(A+B)(A-B)=A^2-AB+BA-B^2.$$Soal no. 52 dan 53: Tunjukkan bahwa kedua rumus di atas berlaku,
dengan contoh berikut.


$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix},\qquad B=\begin{pmatrix}0&1\\1&0\end{pmatrix}$$\>A1=[1,2;3,4]; B1=[0,1;1,0];

\>(A1+B1).(A1+B1)


          13.00       15.00 
          20.00       28.00 

\>A1.A1+2\*A1.B1+B1.B1


          12.00       12.00 
          23.00       29.00 

\>A1.A1+A1.B1+B1.A1+B1.B1


          13.00       15.00 
          20.00       28.00 

\>(A1+B1).(A1-B1)


           7.00       13.00 
          12.00       20.00 

\>A1.A1-A1.B1+B1.A1-B1.B1


           7.00       13.00 
          12.00       20.00 

\>A1.B1, B1.A1


           2.00        1.00 
           4.00        3.00 
           3.00        4.00 
           1.00        2.00 

Penjelasan: Hasil perhitungan menunjukkan bahwa


$$(A+B)^2=\begin{pmatrix}13&15\\20&28\end{pmatrix}\ne A^2+2AB+B^2=\begin{pmatrix}12&12\\23&29\end{pmatrix},$$tetapi sama dengan A^2+AB+BA+B^2 (matriks hasil ketiga). Selanjutnya


$$(A+B)(A-B)=\begin{pmatrix}7&13\\12&20\end{pmatrix}=A^2-AB+BA-B^2,$$yang sesuai dengan sifat distributif perkalian matriks. Penyebab
perbedaan di atas adalah AB tidak sama dengan BA. Untuk contoh ini,


$$AB=\begin{pmatrix}2&1\\4&3\end{pmatrix},\qquad BA=\begin{pmatrix}3&4\\1&2\end{pmatrix}.$$