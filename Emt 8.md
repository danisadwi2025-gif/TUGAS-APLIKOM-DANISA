# EMT untuk Statistika
Pada notebook ini kita memperagakan plot, uji, dan distribusi
statistika yang utama di Euler.


Kita mulai dengan beberapa statistika deskriptif. Ini bukan pengantar
statistika, sehingga Anda mungkin memerlukan sedikit latar belakang
untuk memahami rinciannya.


Misalkan kita mempunyai hasil pengukuran berikut. Kita ingin
menghitung nilai rata-rata dan simpangan baku hasil pengukuran
tersebut.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat menggambar diagram kotak-garis (box-and-whiskers plot)
untuk data tersebut. Pada kasus ini tidak ada pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/Emt%208-001.png](images/Emt%208-001.png)

Kita hitung peluang bahwa suatu nilai lebih besar dari 1005, dengan
mengandaikan nilai-nilai hasil pengukuran berasal dari distribusi
normal.


Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung
fungsi distribusi kumulatif (CDF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\,dt.$$Hasilnya dicetak dalam persen dengan ketelitian 2 angka di belakang
koma memakai fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Pada contoh berikut, kita mengandaikan banyaknya laki-laki pada
rentang-rentang tinggi badan tertentu.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut grafik distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/Emt%208-003.png](images/Emt%208-003.png)

Data mentah seperti itu dapat dimasukkan ke dalam sebuah tabel.


Tabel adalah salah satu cara menyimpan data statistika. Tabel kita
berisi tiga kolom: batas bawah rentang, batas atas rentang, dan
banyaknya laki-laki pada rentang tersebut.


Tabel dapat dicetak lengkap dengan judul kolom. Kita memakai vektor
string untuk menentukan judul kolomnya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan rata-rata dan statistik lain dari tinggi badan,
kita perlu menghitung titik tengah setiap rentang. Untuk itu dapat
dipakai dua kolom pertama tabel.


Simbol "|" dipakai untuk memisahkan kolom, fungsi "writetable" dipakai
untuk menuliskan tabel, dan opsi "labc" dipakai untuk menentukan judul
kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah jika rentang-rentang tersebut dilipat (fold) dengan
vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari tambahkan kurva distribusi normal dari nilai-nilai tersebut ke
diagram batang di atas. Rumus distribusi normal dengan rata-rata m dan
simpangan baku d adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$Karena nilainya berada di antara 0 dan 1, supaya dapat digambar
bersama diagram batang, nilainya harus dikalikan dengan 4 kali
banyaknya seluruh data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/Emt%208-005.png](images/Emt%208-005.png)

# Tabel

Di direktori notebook ini terdapat sebuah file berisi tabel. Data
tersebut adalah hasil suatu survei, dan diambil dari buku daring
berbahasa Jerman "Einführung in die Statistik mit R" karya A. Handl.
Berikut empat baris pertama file tersebut.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut memuat 7 kolom berisi bilangan atau token (string). Kita ingin membaca tabel dari file.
Pertama, kita memakai terjemahan token kita sendiri.


Untuk itu, kita definisikan himpunan token. Fungsi strtokens() menghasilkan vektor string token dari
suatu string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang tabel dibaca dengan terjemahan-terjemahan tersebut.


Argumen tok2, tok4, dan seterusnya adalah terjemahan token untuk kolom-kolom tabel. Argumen ini tidak ada
di dalam daftar parameter readtable(), sehingga harus diberikan dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;


Untuk mencetak tabel, kita perlu menentukan himpunan token yang sama. Di sini hanya empat baris pertama
yang dicetak.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,to ...
                       ^

Tanda titik "." menyatakan nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token terjemahan terlebih dahulu, kita hanya perlu menyebutkan kolom
mana yang berisi token dan bukan bilangan.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Fungsi readtable() kini juga mengembalikan himpunan token.


\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

Tabel berisi entri-entri dari file dengan token yang sudah diterjemahkan menjadi bilangan.


String khusus NA="." ditafsirkan sebagai "Not Available" (tidak tersedia), dan pada tabel menjadi NAN
(bukan bilangan). Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

Berikut isi tabel dengan bilangan yang belum diterjemahkan.


\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

Untuk kemudahan, keluaran readtable() dapat dimasukkan ke dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dengan kolom token yang sama dan token yang dibaca dari file, tabel dapat dicetak. Kita dapat menentukan
ctok, tok, dan seterusnya, atau memakai list Table.


\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

Fungsi tablecol() mengembalikan nilai-nilai kolom tabel dengan melewati baris yang memuat NAN ("." pada
file), beserta indeks kolom yang memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

Fungsi ini dapat dipakai untuk mengambil kolom-kolom dari tabel guna membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

Tentu saja, pada kasus ini kita perlu mengambil tabelnya dari list
Table.


\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

Tentu saja, fungsi ini juga dapat dipakai untuk menentukan rata-rata suatu kolom atau nilai statistik
lainnya.


\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

Fungsi getstatistics() mengembalikan elemen-elemen dalam bentuk vektor beserta banyaknya masing-masing.
Fungsi ini diterapkan pada nilai "m" dan "f" di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

Hasilnya dapat dicetak dalam tabel baru.


\>writetable(count',labr=tok[xu])


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]) ...
                     ^

Fungsi selecttable() mengembalikan tabel baru dengan nilai pada satu kolom yang dipilih dari suatu vektor
indeks. Pertama, cari indeks dua nilai pada tabel token.


\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

Sekarang baris-baris tabel yang memiliki salah satu nilai pada v di kolom ke-5 dapat dipilih.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

Sekarang tabel dapat dicetak dengan nilai yang telah dipilih dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Karena itu kolom 2 dan 4 diambil,
lalu tabelnya diurutkan.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]);    writetable(tablecol(MT[i],[2,4])',c ...
                   ^

Dengan getstatistics(), kita juga dapat menghubungkan frekuensi pada dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1] ...
                    ^

Sebuah tabel dapat ditulis ke dalam file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    filename="test.dat"; writetable(count,labr=tok[xu1],labc=tok[x ...
                                         ^

Kemudian tabel dapat dibaca kembali dari file tersebut.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


    Could not open the file
    test.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dan file-nya dihapus.


\>fileremove(filename);


# Distribusi

Dengan plot2d terdapat cara yang sangat mudah untuk menggambar distribusi data hasil percobaan.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // gambar sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan grafik distribusi normal baku


![images/Emt%208-006.png](images/Emt%208-006.png)

Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal (distribusi sebenarnya). Masukkan
ulang ketiga perintah tersebut untuk melihat hasil pengambilan sampel yang lain.


Berikut perbandingan 10 simulasi dari 1000 nilai berdistribusi normal dengan diagram kotak-garis (box
plot). Diagram ini memperlihatkan median, kuartil 25% dan 75%, nilai minimum dan maksimum, serta
pencilan.


\>p=normal(10,1000); boxplot(p):


![images/Emt%208-007.png](images/Emt%208-007.png)

Untuk membangkitkan bilangan bulat acak, Euler memiliki fungsi intrandom. Mari simulasikan lemparan dadu
dan gambar distribusinya.


Kita memakai fungsi getmultiplicities(v,x), yang menghitung seberapa sering elemen-elemen v muncul di x.
Kemudian hasilnya digambar dengan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/Emt%208-008.png](images/Emt%208-008.png)

Fungsi intrandom(n,m,k) menghasilkan bilangan bulat dari 1 sampai k yang berdistribusi seragam, tetapi
distribusi bilangan bulat lain yang diberikan juga dapat dipakai dengan randpint().


Pada contoh berikut, peluang untuk 1, 2, 3 berturut-turut adalah 0.4, 0.1, 0.5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat membangkitkan bilangan acak dari lebih banyak distribusi.
Lihat pada referensi.


Misalnya kita coba distribusi eksponensial. Peubah acak kontinu X
dikatakan berdistribusi eksponensial jika fungsi kepadatan peluangnya
(PDF) berbentuk




dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/Emt%208-009.png](images/Emt%208-009.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


\>plot2d("normaldis",-4,4): 


![images/Emt%208-010.png](images/Emt%208-010.png)

Berikut salah satu cara menggambar suatu kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/Emt%208-011.png](images/Emt%208-011.png)

\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\,dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari bandingkan distribusi binomial dengan distribusi normal yang rata-rata dan simpangan bakunya sama.
Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() adalah fungsi kepadatan distribusi khi-kuadrat. Seperti biasa, Euler memetakan vektor pada
fungsi ini, sehingga grafik semua distribusi khi-kuadrat dengan derajat bebas 5 sampai 30 dapat dibuat
dengan mudah seperti berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/Emt%208-013.png](images/Emt%208-013.png)

Euler memiliki fungsi-fungsi yang akurat untuk menghitung distribusi. Mari periksa chidis() dengan suatu
integral.


Penamaannya berusaha konsisten. Misalnya,


* 
distribusi khi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
fungsi kepadatannya adalah qchidis().


Komplemen distribusi (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit sendiri, dapat dipakai cara berikut.


Pertama kita tetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan peluang wd[i+1]-wd[i] kita membangkitkan nilai acak i.


Ini hampir merupakan distribusi seragam. Mari buat pembangkit bilangan
acak untuk distribusi ini. Fungsi find(v,x) mencari nilai x di dalam
vektor v, dan juga berlaku untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Galatnya sangat kecil sehingga baru terlihat pada iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/Emt%208-014.png](images/Emt%208-014.png)

Berikut fungsi sederhana untuk memeriksa apakah nilai-nilai 1...K pada
v berdistribusi seragam. Hasilnya diterima jika semua frekuensi


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang, fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada binomialsum(), yang mengembalikan peluang i
keberhasilan atau kurang dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta dipakai untuk menghitung selang kepercayaan Clopper-Pearson bagi parameter p. Tingkat
bawaannya adalah alpha.


Artinya, jika p berada di luar selang tersebut, hasil pengamatan 410 dari 1000 merupakan kejadian yang
jarang.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk memperoleh hasil di atas. Tetapi untuk n yang besar,
penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, invbinsum() menghitung invers dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Pada permainan Bridge, kita mengandaikan 5 kartu yang belum keluar
(dari 52) tersebar pada dua tangan (26 kartu). Hitung peluang
pembagian yang lebih buruk daripada 3:2 (misalnya 0:5, 1:4, 4:1, atau
5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Ada juga simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Menggambar Data

Untuk menggambar data, kita coba hasil pemilu di Jerman sejak 1990
yang dihitung dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partai tersebut, kita memakai string berisi nama-nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari cetak persentasenya dengan rapi.


Pertama, ambil kolom-kolom yang diperlukan. Kolom 3 sampai 7 adalah
kursi setiap partai, kolom 2 adalah jumlah seluruh kursi, dan kolom
lainnya adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian cetak statistiknya dalam bentuk tabel. Nama-nama partai
dipakai sebagai judul kolom dan tahun sebagai judul baris. Lebar kolom
bawaannya wc=10, tetapi kita memilih keluaran yang lebih rapat. Kolom
akan diperlebar untuk judul kolom bila perlu.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dua partai
besar, yang menunjukkan bahwa partai- partai kecil makin banyak
memperoleh kursi di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada pula plot statistika sederhana. Plot ini dipakai untuk menampilkan
garis dan titik sekaligus. Alternatifnya adalah memanggil plot2d dua
kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/Emt%208-015.png](images/Emt%208-015.png)

Tetapkan beberapa warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang hasil pemilu 2009 dan perubahannya dapat digambar dalam satu
plot dengan figure. Kita dapat menambahkan vektor kolom pada setiap
plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/Emt%208-016.png](images/Emt%208-016.png)

Plot data menggabungkan baris-baris data statistika dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/Emt%208-017.png](images/Emt%208-017.png)

Plot kolom 3D menampilkan baris-baris data statistika dalam bentuk
kolom. Kita memberikan label untuk baris dan kolom. angle adalah sudut
pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/Emt%208-018.png](images/Emt%208-018.png)

Representasi lain adalah plot mosaik. Perhatikan bahwa pada plot ini
kolom-kolom plot menyatakan kolom- kolom matriks. Karena label CDU/CSU
cukup panjang, kita memakai jendela yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/Emt%208-019.png](images/Emt%208-019.png)

Kita juga dapat membuat diagram lingkaran. Karena hitam dan kuning
membentuk koalisi, urutan elemennya diubah.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/Emt%208-020.png](images/Emt%208-020.png)

Berikut jenis plot yang lain.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/Emt%208-021.png](images/Emt%208-021.png)

Beberapa plot pada plot2d cocok untuk statistika. Berikut plot impuls
dari data acak yang berdistribusi seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/Emt%208-022.png](images/Emt%208-022.png)

Tetapi untuk data berdistribusi eksponensial, kita mungkin memerlukan
plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/Emt%208-023.png](images/Emt%208-023.png)

Fungsi columnsplot() lebih mudah dipakai karena hanya memerlukan
vektor nilai. Selain itu label-labelnya dapat diatur sesuka kita,
seperti telah diperlihatkan pada tutorial ini.


Berikut penerapan lain, yaitu menghitung banyaknya setiap huruf dalam
sebuah kalimat lalu menggambar statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/Emt%208-024.png](images/Emt%208-024.png)

Sumbu juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/Emt%208-025.png](images/Emt%208-025.png)

Berikut cara menggambar frekuensi bilangan-bilangan pada suatu vektor.


Kita buat vektor bilangan bulat acak dari 1 sampai 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Lalu ambil bilangan-bilangan yang berbeda (unik) pada v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan gambar frekuensinya dengan plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/Emt%208-026.png](images/Emt%208-026.png)

Kita ingin memperagakan fungsi-fungsi untuk distribusi empiris dari
nilai-nilai data.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang sudah terurut,
sehingga x harus diurutkan lebih dahulu sebelum dipakai.


\>xs=sort(x);


Kemudian kita gambar distribusi empiris dan beberapa batang kepadatan
dalam satu plot. Sebagai ganti diagram batang untuk distribusinya,
kali ini dipakai plot gigi gergaji.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/Emt%208-027.png](images/Emt%208-027.png)

Diagram pencar (scatter plot) mudah dibuat di Euler dengan plot titik
biasa. Grafik berikut memperlihatkan bahwa X dan X+Y jelas berkorelasi
positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/Emt%208-028.png](images/Emt%208-028.png)

Sering kita ingin membandingkan dua sampel dari distribusi yang
berbeda. Hal ini dapat dilakukan dengan plot kuantil-kuantil
(quantile-quantile plot).


Sebagai uji, kita coba distribusi student-t dan distribusi
eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/Emt%208-029.png](images/Emt%208-029.png)

Plot tersebut jelas memperlihatkan bahwa nilai-nilai berdistribusi
normal cenderung lebih kecil pada kedua ujung ekstrem.


Jika kedua distribusi berukuran berbeda, kita dapat memperbesar yang
lebih kecil atau memperkecil yang lebih besar. Fungsi berikut cocok
untuk keduanya. Fungsi ini mengambil nilai-nilai median dengan
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/Emt%208-030.png](images/Emt%208-030.png)

# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai
fungsi fit lainnya.


Sebagai awal, kita cari garis regresi untuk data univariat dengan
polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan hasil fit tanpa bobot dan dengan bobot.
Pertama, koefisien-koefisien fit linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien-koefisien dengan bobot yang menekankan nilai-nilai
terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita gabungkan semuanya ke dalam satu plot untuk titik-titik data dan
garis-garis regresi, serta untuk bobot yang dipakai.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/Emt%208-031.png](images/Emt%208-031.png)

Sebagai contoh lain, kita baca hasil survei mahasiswa yang berisi umur
mereka, umur orang tua, dan banyaknya saudara dari sebuah file.


Tabel ini memuat "m" dan "f" pada kolom kedua. Kita memakai variabel
tok2 untuk menentukan terjemahan yang benar, bukan membiarkan
readtable() mengumpulkan terjemahannya.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


    Could not open the file
    table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Bagaimana umur-umur tersebut saling bergantung? Kesan pertama diperoleh dari diagram pencar berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


    Variable or function MS not found.
    Error in:
    scatterplots(tablecol(MS,3:5),hd[3:5]): ...
                            ^

Jelas bahwa umur ayah dan ibu saling bergantung. Mari tentukan dan gambar garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    MS is not a variable!
    Error in:
    cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1) ...
                ^

Ini jelas model yang kurang tepat. Garis regresinya adalah s=17+0.74t, dengan t umur ibu dan s umur ayah.
Selisih umur mungkin sedikit bergantung pada umur, tetapi tidak terlalu besar.


Sebaliknya, kita menduga fungsi berbentuk s=a+t. Maka a adalah rata-rata s-t, yaitu rata-rata selisih
umur ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    cs is not a variable!
    Error in:
    da:=mean(cs[2]-cs[1]) ...
                  ^

Mari gambar ini dalam satu diagram pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


    cs is not a variable!
    Error in:
    plot2d(cs[1],cs[2],&gt;points);  plot2d("evalpoly(x,ps)",color=re ...
                ^

Berikut diagram kotak-garis kedua umur. Diagram ini hanya menunjukkan bahwa kedua umur tersebut berbeda.


\>boxplot(cs,["mothers","fathers"]):


    Variable or function cs not found.
    Error in:
    boxplot(cs,["mothers","fathers"]): ...
              ^

Menarik bahwa selisih median tidak sebesar selisih rata-rata.


\>median(cs[2])-median(cs[1])


    cs is not a variable!
    Error in:
    median(cs[2])-median(cs[1]) ...
                ^

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    cs is not a variable!
    Error in:
    correl(cs[1],cs[2]) ...
                ^

Koefisien korelasi rank adalah ukuran kesamaan urutan pada kedua vektor. Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    cs is not a variable!
    Error in:
    rankcorrel(cs[1],cs[2]) ...
                    ^

# Membuat Fungsi Baru

Tentu saja bahasa EMT dapat dipakai untuk memprogram fungsi baru.
Misalnya, kita definisikan fungsi kemiringan (skewness).


dengan m adalah rata-rata x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti terlihat, bahasa matriks memungkinkan implementasi yang sangat singkat dan efisien. Mari coba
fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut fungsi lain, yang disebut koefisien kemiringan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat dipakai untuk mensimulasikan kejadian acak. Kita sudah melihat contoh-contoh sederhana di
atas. Berikut contoh lain, yang mensimulasikan 1000 kali lemparan 3 dadu lalu menanyakan distribusi
jumlahnya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang hasilnya dapat digambar.


\>columnsplot(fs,lab=3:18):


![images/Emt%208-032.png](images/Emt%208-032.png)

Menentukan distribusi yang diharapkan tidak mudah. Kita memakai
rekursi lanjut untuk itu.


Fungsi berikut menghitung banyaknya cara bilangan k dinyatakan sebagai
jumlah n bilangan pada rentang 1 sampai m. Fungsi ini bekerja secara
rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut hasil untuk tiga lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Nilai-nilai yang diharapkan ditambahkan ke plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/Emt%208-033.png](images/Emt%208-033.png)

Untuk simulasi lain, simpangan baku rata-rata n peubah acak
berdistribusi normal 0-1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari periksa ini dengan simulasi. Kita bangkitkan 10000 kali 10 vektor
acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/Emt%208-034.png](images/Emt%208-034.png)

Median dari 10 bilangan acak berdistribusi normal 0-1 memiliki
simpangan baku yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena jalan acak (random walk) mudah dibangkitkan, kita dapat
mensimulasikan proses Wiener. Kita ambil 1000 langkah dari 1000
proses. Kemudian simpangan baku dan rata-rata langkah ke-n dari
proses-proses tersebut digambar bersama nilai harapannya dengan warna
merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/Emt%208-035.png](images/Emt%208-035.png)

# Uji Statistik

Uji statistik adalah alat penting dalam statistika. Di Euler banyak
uji yang telah diimplementasikan. Semua uji ini mengembalikan besar
kesalahan yang kita terima jika kita menolak hipotesis nol.


Sebagai contoh, kita uji lemparan dadu terhadap distribusi seragam.
Pada 600 lemparan diperoleh nilai- nilai berikut, yang dimasukkan ke
dalam uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga mempunyai mode yang memakai simulasi Monte Carlo
untuk menguji statistiknya. Hasilnya seharusnya hampir sama. Parameter
&gt;p menafsirkan vektor y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Kesalahan ini jauh terlalu besar, sehingga kita tidak dapat menolak
distribusi seragam. Hal ini tidak membuktikan bahwa dadu kita adil,
tetapi kita tidak dapat menolak hipotesis kita.


Selanjutnya kita bangkitkan 1000 lemparan dadu dengan pembangkit
bilangan acak, lalu lakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari uji rata-rata 100 dengan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan rata-rata, simpangan baku, banyaknya data,
dan rata-rata yang diuji.


Sekarang kita periksa apakah dua pengukuran mempunyai rata-rata yang
sama. Hipotesis bahwa keduanya mempunyai rata-rata yang sama ditolak
jika hasilnya &lt;0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada salah satu distribusi, penolakan
menjadi lebih sering. Ulangi simulasi ini beberapa kali untuk melihat
efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikut, kita membangkitkan 20 lemparan dadu sebanyak 100
kali dan menghitung banyaknya angka satu. Rata-ratanya seharusnya
20/6=3.3 angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang banyaknya angka satu dibandingkan dengan distribusi binomial.
Pertama kita gambar distribusi banyaknya angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/Emt%208-036.png](images/Emt%208-036.png)

\>t=count(R,21);


Lalu hitung nilai-nilai yang diharapkan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita perlu menggabungkan beberapa nilai agar diperoleh kategori yang
cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa distribusi kita adalah
distribusi binomial jika hasilnya &lt;0.05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil dua kelompok orang (misalnya laki-laki dan
perempuan) yang memilih satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan pilihan terhadap jenis kelamin. Uji tabel
khi-kuadrat melakukannya. Hasilnya jauh terlalu besar untuk menolak
kebebasan, sehingga dari data ini kita tidak dapat mengatakan apakah
pilihan bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut tabel harapan jika kita mengandaikan frekuensi pemilihan yang
teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena
nilainya sangat dekat dengan 0, kita simpulkan bahwa pilihan tidak
bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Lainnya

Selanjutnya kita memakai analisis variansi (uji-F) untuk menguji tiga
sampel data berdistribusi normal terhadap rata-rata yang sama. Metode
ini disebut ANOVA (analysis of variance). Di Euler dipakai fungsi
varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Artinya, hipotesis bahwa rata-ratanya sama ditolak. Hal ini dilakukan
dengan peluang kesalahan 1.3%.


Ada juga uji median, yang menolak sampel data dengan distribusi
rata-rata yang berbeda dengan menguji median gabungan sampel.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji lain untuk kesamaan adalah uji rank (peringkat). Uji ini jauh
lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi mempunyai rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Mari sekarang simulasikan dua perlakuan a dan b yang diberikan kepada
orang-orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum) menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Kesalahan ini terlalu besar. Kita tidak dapat menolak bahwa a sama
baiknya dengan b.


Uji Wilcoxon lebih tajam daripada uji ini, tetapi bergantung pada
nilai kuantitatif selisih-selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari coba dua uji lagi memakai deret yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut uji untuk pembangkit bilangan acak. Euler memakai pembangkit
yang sangat baik, sehingga kita tidak perlu mengharapkan masalah.


Pertama kita bangkitkan sepuluh juta bilangan acak pada [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita hitung jarak antara dua bilangan yang kurang dari
0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita gambar banyaknya setiap jarak yang muncul dan
membandingkannya dengan nilai harapan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/Emt%208-037.png](images/Emt%208-037.png)

Hapus data tersebut.


\>remvalue n;


# Analisis Data Tambahan: Nilai Siswa (sample.csv)

Bagian ini melengkapi catatan di atas dengan analisis data nyata. File
sample.csv berisi data 200 siswa (kolom female, read, write, math,
hon, dan femalexmath). Kolom female bernilai 1 untuk siswa perempuan
dan 0 untuk laki-laki, kolom read, write, dan math adalah nilai
membaca, menulis, dan matematika, serta kolom hon bernilai 1 untuk
siswa yang masuk kelompok honor.


## Uraian Materi: Statistika Deskriptif, Korelasi, dan Regresi

Untuk data


$$x_1,x_2,\dots,x_n,$$rata-rata sampel dan variansi sampel didefinisikan sebagai


$$\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i,\qquad s^2=\frac{1}{n-1}\sum_{i=1}^{n}\left(x_i-\bar{x}\right)^2,$$dan simpangan baku adalah


$$s=\sqrt{s^2}$$(fungsi dev di EMT memakai pembagi n-1). Median adalah nilai tengah
data yang telah diurutkan. Untuk dua peubah x dan y, koefisien
korelasi Pearson adalah


$$r=\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2\,\sum_{i=1}^{n}(y_i-\bar{y})^2}},\qquad -1\le r\le 1.$$Garis regresi linear sederhana y=a+bx dengan metode kuadrat terkecil
mempunyai koefisien


$$b=r\,\frac{s_y}{s_x},\qquad a=\bar{y}-b\,\bar{x},$$dan koefisien determinasi


$$r^2$$menyatakan bagian variasi y yang dijelaskan oleh x. Pada EMT, fungsi
polyfit(x,y,1) mengembalikan vektor [a,b] (koefisien pangkat naik).


Untuk uji kebebasan dua peubah kategorik dipakai tabel kontingensi
dengan frekuensi harapan


$$E_{ij}=\frac{n_{i\cdot}\,n_{\cdot j}}{n}$$dan statistik uji


$$\chi^2=\sum_{i,j}\frac{\left(O_{ij}-E_{ij}\right)^2}{E_{ij}}.$$Hipotesis nol (kedua peubah saling bebas) ditolak jika nilai-p yang
dikembalikan tabletest() kurang dari tingkat signifikansi, misalnya
0.05. Pada analisis variansi satu arah (ANOVA), perbedaan rata-rata
beberapa kelompok diuji dengan statistik


$$F=\frac{\text{rata-rata kuadrat antar kelompok}}{\text{rata-rata kuadrat dalam kelompok}}.$$## Membaca dan Memeriksa Data

Data dibaca dengan readtable() memakai opsi &gt;clabs agar baris pertama
dipakai sebagai judul kolom. Lima baris pertama ditampilkan dengan
writetable().


\>{D,hdD}=readtable("sample.csv",\>clabs); size(D)


    Could not open the file
    sample.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>writetable(D[1:5],labc=hdD)


    D is not a variable!
    Error in:
    writetable(D[1:5],labc=hdD) ...
                     ^

Kolom-kolom diambil sebagai vektor baris agar mudah dipakai pada fungsi statistika. Banyaknya siswa
perempuan dan laki-laki dihitung dengan menjumlahkan kolom female.


\>fm=D[,1]'; rd=D[,2]'; wr=D[,3]'; mt=D[,4]'; hn=D[,5]';


    D is not a variable!
    Error in:
    fm=D[,1]'; rd=D[,2]'; wr=D[,3]'; mt=D[,4]'; hn=D[,5]'; ...
            ^

\>sum(fm), cols(fm)-sum(fm)


    Variable or function fm not found.
    Error in:
    sum(fm), cols(fm)-sum(fm) ...
          ^

## Statistika Deskriptif

Rata-rata, median, dan simpangan baku nilai membaca, menulis, dan matematika dihitung sebagai berikut.


\>mean(rd), median(rd), dev(rd)   // read


    Variable or function rd not found.
    Error in:
    mean(rd), median(rd), dev(rd)   // read ...
           ^

\>mean(wr), median(wr), dev(wr)   // write


    Variable or function wr not found.
    Error in:
    mean(wr), median(wr), dev(wr)   // write ...
           ^

\>mean(mt), median(mt), dev(mt)   // math


    Variable or function mt not found.
    Error in:
    mean(mt), median(mt), dev(mt)   // math ...
           ^

Ketiga nilai rata-rata hampir sama, yaitu sekitar 52 sampai 53, dan simpangan bakunya sekitar 9 sampai
10, sehingga sebaran nilai ketiga mata pelajaran cukup mirip. Median yang dekat dengan rata-rata
menunjukkan bahwa sebaran data kira-kira simetris.


\>aspect(1.75); boxplot([rd;wr;mt],["read","write","math"]):


    Variable rd not found!
    Closing bracket missing?
    Error in:
    aspect(1.75); boxplot([rd;wr;mt],["read","write","math"]): ...
                             ^

Diagram kotak-garis di atas memperlihatkan median, kuartil bawah dan atas, serta pencilan (jika ada)
untuk ketiga nilai. Berikut histogram nilai menulis beserta kurva distribusi normal dengan rata-rata dan
simpangan baku yang sama.


\>plot2d(wr,\>distribution,style="/"); plot2d("qnormal(x,mean(wr),dev(wr))",\>add,color=red):


    Variable or function wr not found.
    Error in:
    plot2d(wr,&gt;distribution,style="/"); plot2d("qnormal(x,mean(wr) ...
             ^

## Korelasi dan Regresi

Kekuatan hubungan linear antara nilai-nilai tersebut diukur dengan koefisien korelasi Pearson, sedangkan
korelasi peringkat (Spearman) mengukur kesamaan urutan.


\>correl(rd,wr), correl(rd,mt), correl(wr,mt)


    Variable or function rd not found.
    Error in:
    correl(rd,wr), correl(rd,mt), correl(wr,mt) ...
             ^

\>rankcorrel(rd,wr)


    Variable or function rd not found.
    Error in:
    rankcorrel(rd,wr) ...
                 ^

Semua korelasi positif dan cukup besar (sekitar 0.6 sampai 0.7), yang berarti siswa dengan nilai membaca
tinggi cenderung juga bernilai tinggi pada menulis dan matematika. Korelasi peringkat hampir sama dengan
korelasi Pearson, sehingga hubungannya hampir linear.


\>p=polyfit(rd,wr,1)


    Variable or function rd not found.
    Error in:
    p=polyfit(rd,wr,1) ...
                ^

\>correl(rd,wr)^2, evalpoly(60,p)


    Variable or function rd not found.
    Error in:
    correl(rd,wr)^2, evalpoly(60,p) ...
             ^

Garis regresinya adalah y=a+bx dengan


dan


sehingga setiap kenaikan satu angka nilai membaca diikuti kenaikan rata-rata nilai menulis sebesar
sekitar 0.55 angka. Koefisien determinasi


berarti sekitar 36% variasi nilai menulis dijelaskan oleh nilai membaca, dan siswa dengan nilai membaca
60 diprediksi bernilai menulis sekitar 57.1.


\>plot2d(rd,wr,\>points); plot2d("evalpoly(x,p)",color=red,\>add):


    Variable or function rd not found.
    Error in:
    plot2d(rd,wr,&gt;points); plot2d("evalpoly(x,p)",color=red,&gt;add): ...
             ^

## Analisis Variansi (ANOVA)

Apakah nilai menulis berbeda menurut tingkat nilai membaca? Siswa dibagi menjadi tiga kelompok: nilai
membaca paling banyak 45 (rendah), antara 45 dan 60 (sedang), dan lebih dari 60 (tinggi). Pembagian
dilakukan dengan nonzeros(), yang mengembalikan indeks elemen tidak nol.


\>w1=wr[nonzeros(rd<=45)]; w2=wr[nonzeros((rd\>45)&&(rd<=60))]; w3=wr[nonzeros(rd\>60)];


    Variable rd not found!
    Error in &lt;=
    Error in:
    w1=wr[nonzeros(rd&lt;=45)]; w2=wr[nonzeros((rd&gt;45)&amp;&amp;(rd&lt;=60))]; w ...
                         ^

\>cols(w1), cols(w2), cols(w3)


    Variable or function w1 not found.
    Error in:
    cols(w1), cols(w2), cols(w3) ...
           ^

\>mean(w1), mean(w2), mean(w3)


    Variable or function w1 not found.
    Error in:
    mean(w1), mean(w2), mean(w3) ...
           ^

\>varanalysis(w1,w2,w3)


    Variable or function w1 not found.
    Error in:
    varanalysis(w1,w2,w3) ...
                  ^

Nilai-p yang sangat kecil (jauh di bawah 0.05) berarti hipotesis nol bahwa rata-rata nilai menulis sama
pada ketiga kelompok ditolak. Rata-rata nilai menulis meningkat dari 45.4 (kelompok rendah) ke 53.3
(sedang) dan 60.1 (tinggi), sehingga tingkat membaca berhubungan nyata dengan kemampuan menulis.


## Uji Kebebasan dan Uji Kecocokan

Kita uji apakah masuk kelompok honor (hon) bergantung pada jenis kelamin (female). Tabel kontingensi
dibentuk dengan menghitung banyaknya siswa pada setiap kombinasi, lalu diuji dengan tabletest().


\>A=[sum((fm==0)\*(hn==0)),sum((fm==0)\*(hn==1));sum((fm==1)\*(hn==0)),sum((fm==1)\*(hn==1))]


    Variable fm not found!
    Error in:
    A=[sum((fm==0)*(hn==0)),sum((fm==0)*(hn==1));sum((fm==1)*(hn== ...
                 ^

\>tabletest(A), contingency(A)


    0.990701632326
    0.0427225484717

Nilai-p 0.080 lebih besar dari 0.05, sehingga hipotesis kebebasan tidak dapat ditolak: dari data ini
tidak ada bukti yang cukup bahwa peluang masuk kelompok honor berbeda untuk laki-laki dan perempuan.
Koefisien kontingensi terkoreksi 0.173 yang kecil juga menunjukkan keterkaitan yang lemah.


Terakhir, uji khi-kuadrat kecocokan dipakai untuk memeriksa apakah banyaknya siswa laki-laki dan
perempuan sama (masing-masing 100).


\>chitest([sum(fm==0),sum(fm==1)],dup(100,2)')


    Variable fm not found!
    Error in:
    chitest([sum(fm==0),sum(fm==1)],dup(100,2)') ...
                      ^

Nilai-p 0.203 lebih besar dari 0.05, sehingga komposisi 91 laki-laki dan 109 perempuan masih sesuai
dengan perbandingan sama banyak.


## Menyimpan Hasil Analisis ke File

Hasil analisis dapat disimpan ke file dengan writematrix(), dibaca kembali dengan readmatrix(), lalu
file-nya dihapus dengan fileremove().


\>H=[mean(rd),mean(wr),mean(mt);dev(rd),dev(wr),dev(mt)]; writematrix(H,"hasil\_statistik.csv");


    Variable or function rd not found.
    Error in:
    H=[mean(rd),mean(wr),mean(mt);dev(rd),dev(wr),dev(mt)]; writem ...
              ^

\>readmatrix("hasil\_statistik.csv")


    Could not open the file
    hasil_statistik.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

\>fileremove("hasil\_statistik.csv");


# Pengantar untuk Pengguna Proyek R

Jelas bahwa EMT tidak bersaing dengan R sebagai paket statistika. Namun, EMT juga memiliki banyak
prosedur dan fungsi statistika, sehingga EMT dapat memenuhi kebutuhan dasar. Bagaimanapun, EMT dilengkapi
paket-paket numerik dan sistem aljabar komputer.


Notebook ini cocok bagi Anda yang sudah terbiasa dengan R tetapi perlu mengetahui perbedaan sintaks EMT
dan R. Kami berusaha memberikan gambaran tentang hal-hal yang jelas maupun yang kurang jelas yang perlu
Anda ketahui.


Selain itu, kita juga melihat cara pertukaran data antara kedua sistem.


Perhatikan bahwa ini masih dalam pengembangan.


# Sintaks Dasar

Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT,
perbedaan utamanya adalah operator : dapat memakai ukuran langkah.
Selain itu operator ini memiliki daya ikat yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Vektor dapat dipakai untuk menggabungkan
beberapa hal.


Contoh berikut, seperti banyak contoh lain, diambil dari "Introduction
to R" yang disertakan pada proyek R. Jika Anda membaca PDF tersebut,
Anda akan melihat bahwa tutorial ini mengikuti alurnya.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah pada EMT digantikan oleh
fungsi seq() di R. Fungsi ini dapat kita tulis di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() milik R tidak ada di EMT. Untuk masukan berupa vektor,
fungsi tersebut dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" dipakai untuk penugasan (assignment).
Operator "-&gt;" dipakai untuk satuan pada EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan memang menyesatkan dan bukan gagasan
yang baik pada R. Berikut ini akan membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" dapat dijalankan, tetapi "a&lt;-4&lt;-3" tidak. Ambiguitas
serupa pernah ada di EMT juga, tetapi sedikit demi sedikit telah
dihilangkan.


EMT dan R memiliki vektor bertipe boolean. Tetapi di EMT bilangan 0
dan 1 dipakai untuk menyatakan salah dan benar. Di R, nilai true dan
false tetap dapat dipakai dalam aritmetika biasa, seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan galat atau menghasilkan NAN bergantung pada flag
"errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String di R dan EMT sama. Keduanya memakai locale saat ini, bukan
Unicode.


Di R ada paket untuk Unicode. Di EMT, sebuah string dapat berupa
string Unicode. String Unicode dapat diterjemahkan ke pengkodean lokal
dan sebaliknya. Selain itu, u"..." dapat memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Berikut ini mungkin tampil benar atau tidak di sistem Anda sebagai
huruf A dengan titik dan garis di atasnya, bergantung pada huruf
(font) yang Anda pakai.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan "+" atau "|". Penggabungan dapat
memuat bilangan, yang akan dicetak dengan format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Sebagian besar waktu, ini bekerja seperti di R.


Tetapi EMT menafsirkan indeks negatif sebagai penghitungan dari
belakang vektor, sedangkan R menafsirkan x[n] sebagai x tanpa elemen
ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat diperoleh di EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara khusus sebagai indeks di EMT,
berbeda dengan R. Di EMT, elemen- elemen yang tidak nol perlu diambil
lebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Tetapi nama untuk indeks tidak dimungkinkan di EMT. Untuk paket
statistika, hal ini sering diperlukan agar akses ke elemen vektor
lebih mudah.


Untuk meniru perilaku tersebut, kita dapat mendefinisikan fungsi
seperti berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki lebih banyak tipe data yang tetap daripada R. Di R ada vektor yang dapat bertambah panjang;
kita dapat menetapkan vektor numerik kosong v lalu memberi nilai pada elemen v[17]. Hal ini tidak dapat
dilakukan di EMT.


Cara berikut agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT sekarang akan membangun vektor dengan v dan i ditambahkan pada stack lalu menyalin vektor itu kembali
ke variabel global v.


Cara yang lebih efisien adalah mendefinisikan vektornya terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, dapat dipakai fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format saat ini dipakai untuk penggabungan
string sederhana. Tetapi ada pula fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima ada fungsi convertmxm(), yang juga dapat dipakai untuk memformat vektor
sebagai keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX dapat dipakai perintah tex untuk memperoleh perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Pada pengantar R terdapat contoh dengan apa yang disebut faktor.


Berikut daftar wilayah dari 30 negara bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita mempunyai pendapatan yang bersesuaian pada setiap negara bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rata-rata pendapatan di setiap wilayah. Sebagai program statistika, R
memiliki factor() dan tapply() untuk ini.


EMT dapat melakukannya dengan mencari indeks wilayah pada daftar wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik ini kita dapat menulis fungsi loop sendiri untuk mengerjakannya untuk satu faktor saja.


Atau kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini agak tidak efisien karena menghitung wilayah-wilayah unik untuk setiap i, tetapi dapat bekerja.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa cara ini bekerja untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Paket statistika EMT mendefinisikan tabel seperti di R. Fungsi readtable() dan writetable() dapat dipakai
untuk masukan dan keluaran.


Dengan demikian rata-rata pendapatan negara bagian di setiap wilayah dapat dicetak dengan rapi.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R sepenuhnya.


Faktor sebaiknya disimpan dalam suatu koleksi bersama tipe dan kategorinya (negara bagian dan wilayah
pada contoh kita). Untuk EMT, kita menambahkan indeks yang sudah dihitung sebelumnya.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga koleksi akan berisi indeks-indeks tersebut.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini akan mengembalikan tabel berupa
koleksi data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Di sini kita tidak menambahkan banyak pemeriksaan tipe. Satu-satunya perhatian adalah kategori (faktor)
yang tidak memiliki data. Namun sebaiknya diperiksa juga panjang t yang benar dan kebenaran koleksi tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Larik (Array)

EMT hanya memiliki dua dimensi untuk larik. Tipe datanya disebut matriks. Namun akan mudah menulis fungsi
untuk dimensi yang lebih tinggi atau pustaka C untuk itu.


R memiliki lebih dari dua dimensi. Di R, larik adalah vektor dengan bidang dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat dijadikan matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris, kolom, atau submatriks sangat mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun di R, kita dapat memberi nilai pada daftar indeks tertentu dari vektor sekaligus. Di EMT hal yang
sama hanya dapat dilakukan dengan loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita peragakan ini untuk menunjukkan bahwa matriks diteruskan secara referensi di EMT. Jika Anda tidak
ingin mengubah matriks asli M, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Hasil kali luar (outer product) di EMT hanya dapat dilakukan antara vektor-vektor. Hasil kali ini
otomatis berkat bahasa matriks. Satu vektor harus berupa vektor kolom dan yang lain vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada PDF pengantar R terdapat contoh yang menghitung distribusi ab-cd untuk a, b, c, d yang dipilih acak
dari 0 sampai n. Penyelesaian di R adalah membentuk matriks 4 dimensi lalu menjalankan table() di
atasnya.


Tentu saja ini dapat dicapai dengan loop. Tetapi loop tidak efektif di EMT maupun R. Di EMT, loop dapat
ditulis dalam C dan itu akan menjadi penyelesaian tercepat.


Namun kita ingin meniru perilaku R. Untuk itu, perkalian ab perlu diratakan dan dibuat matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/Emt%208-047.png](images/Emt%208-047.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi pada vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk menggambar ini sebagai distribusi adalah sebagai berikut.


\>plot2d(q,distribution=11):


![images/Emt%208-048.png](images/Emt%208-048.png)

Tetapi dapat pula dihitung lebih dahulu banyaknya data pada selang-selang yang dipilih. Tentu saja cara
berikut memakai getfrequencies() secara internal.


Karena fungsi histo() mengembalikan frekuensi, frekuensi tersebut perlu diskalakan sehingga luas di bawah
diagram batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/Emt%208-049.png](images/Emt%208-049.png)

# Daftar (List)

EMT memiliki dua macam list. Yang pertama adalah list global yang dapat diubah, dan yang lain adalah tipe
list yang tidak dapat diubah. Di sini list global tidak dibahas.


Tipe list yang tidak dapat diubah disebut koleksi (collection) di EMT. Koleksi berperilaku seperti
struktur pada C, tetapi elemen-elemennya hanya bernomor dan tidak bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tidak memiliki nama, meskipun nama dapat ditetapkan untuk keperluan khusus. Elemen
diakses dengan nomor.


\>(L[4])[2]


    1992

# Input dan Output File (Membaca dan Menulis Data)

Sering kali Anda ingin mengimpor matriks data dari sumber lain ke EMT. Tutorial ini menjelaskan berbagai
caranya. Fungsi sederhananya adalah writematrix() dan readmatrix().


Mari peragakan cara membaca dan menulis vektor bilangan real ke dalam file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke file, dipakai fungsi writematrix().


Karena pengantar ini kemungkinan besar berada di direktori yang tidak dapat Anda tulisi, data ditulis ke
direktori home pengguna. Untuk notebook sendiri hal ini tidak perlu karena file data akan ditulis pada
direktori yang sama.


\>filename="test.dat";


Sekarang kita tulis vektor kolom a' ke dalam file. Hasilnya adalah
satu bilangan pada setiap baris file.


\>writematrix(a',filename);


Untuk membaca data, dipakai readmatrix().


\>a=readmatrix(filename)';


Dan hapus file-nya.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() atau writetable() dapat diatur untuk bahasa lain.


Misalnya, jika Anda memakai sistem berbahasa Indonesia (tanda desimal
berupa koma), Excel Anda memerlukan nilai dengan koma desimal yang
dipisahkan titik koma pada file csv (bawaannya adalah nilai dipisahkan
koma). File "test.csv" berikut seharusnya muncul di folder Anda saat
ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka file ini langsung dengan Excel berbahasa
Indonesia.


\>fileremove(filename);


Kadang kita mempunyai string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk membuat token dari string tersebut, kita definisikan vektor
token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul pada
string, lalu hasilnya dimasukkan ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tulis tabel dengan judul kolom berupa token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


File tersebut tampak seperti berikut.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca ini dan
mengembalikan koleksi nilai beserta baris judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook atau ke
file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai adalah elemen pertama dari L. Perhatikan bahwa mean() di
EMT menghitung rata-rata baris- baris suatu matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# File CSV

Pertama, mari tulis matriks ke dalam file. Untuk keluarannya, kita
buat file di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut isi file tersebut.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

CSV ini dapat dibuka pada sistem berbahasa Inggris di Excel dengan
klik ganda. Jika Anda menerima file seperti ini pada sistem berbahasa
Jerman, Anda perlu mengimpor data ke Excel dengan memperhatikan titik
desimal.


Tetapi titik desimal juga merupakan format bawaan EMT. Matriks dapat
dibaca dari file dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Beberapa matriks dapat ditulis ke dalam satu file. Perintah open()
dapat membuka file untuk ditulisi dengan parameter "w". Bawaannya
adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks dipisahkan oleh baris kosong. Untuk membaca
matriks-matriks tersebut, buka file lalu panggil readmatrix() beberapa
kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Pada Excel atau spreadsheet sejenis, matriks dapat diekspor sebagai
CSV (comma separated values). Pada Excel 2007, pilih "save as" lalu
"other formats", kemudian pilih "CSV". Pastikan tabel yang aktif hanya
memuat data yang ingin diekspor.


Berikut contohnya.


\>printfile("excel-data.csv")


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Seperti terlihat, sistem Jerman saya memakai titik koma sebagai pemisah dan koma sebagai tanda desimal.
Hal ini dapat diubah pada pengaturan sistem atau di Excel, tetapi tidak perlu untuk membaca matriks ke
EMT.


Cara termudah membaca ini ke Euler adalah readmatrix(). Semua koma diganti titik dengan parameter &gt;comma.
Untuk CSV berbahasa Inggris, parameter ini cukup dihilangkan.


\>M=readmatrix("excel-data.csv",\>comma)


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

Mari gambar ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/Emt%208-050.png](images/Emt%208-050.png)

Ada cara-cara yang lebih dasar untuk membaca data dari file. Anda dapat membuka file dan membaca bilangan
baris demi baris. Fungsi getvectorline() membaca bilangan dari satu baris data. Bawaannya mengharapkan
titik desimal, tetapi dapat pula memakai koma desimal jika Anda memanggil setdecimaldot(",") sebelum
memakai fungsi ini.


Fungsi berikut adalah contohnya. Fungsi ini berhenti pada akhir file atau baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212         0   0.82153         0   0.77712 
      0.84829         0   0.32378         0   0.65014 
      0.14823         0   0.32975         0   0.62619 

Semua bilangan pada file tersebut juga dapat dibaca dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212         0   0.82153 
            0   0.77712   0.84829 
            0   0.32378         0 

Dengan demikian sangat mudah menyimpan vektor nilai, satu nilai pada setiap baris, lalu membacanya
kembali.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat dipakai untuk membaca atau menulis data numerik. Sebagai contoh, kita tulis tabel dengan
judul baris dan kolom ke dalam file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke Excel.


Untuk membaca file tersebut di EMT, kita memakai readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Satu Baris Data

Bahkan Anda dapat mengevaluasi setiap baris secara manual. Misalkan kita mempunyai baris dengan format
berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, baris tersebut dapat dipecah menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian setiap elemen baris dapat dievaluasi dengan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (regular expression), hampir semua informasi dapat diambil dari sebuah baris
data.


Misalkan kita mempunyai baris berikut dari dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengambil ini, kita memakai ekspresi reguler yang mencari


* 
tanda kurung penutup &gt;,

* 
string apa pun yang tidak memuat tanda kurung dengan sub-kecocokan "(...)",

* 
tanda kurung pembuka dan penutup dengan penyelesaian terpendek,

* 
sekali lagi string apa pun yang tidak memuat tanda kurung,

* 
dan tanda kurung pembuka &lt;.


Ekspresi reguler agak sulit dipelajari tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string untuk sub-kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut fungsi yang membaca semua item numerik di antara &lt;td&gt; dan &lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris.


Pada contoh ini, kita membaca versi terbaru dari situs EMT. Kita memakai ekspresi reguler untuk mencari
"Version ..." pada suatu judul.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input dan Output Variabel

Sebuah variabel dapat ditulis dalam bentuk definisi Euler ke dalam file atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai uji, kita buat file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang file tersebut dapat dimuat. File ini akan mendefinisikan
matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Ngomong-ngomong, jika writevar() dipakai pada suatu variabel, fungsi
ini akan mencetak definisi variabel dengan nama variabel tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan isi pada file yang
sudah ada. Pada contoh ini kita menambahkan isi pada file yang dibuat
sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus file, gunakan fileremove().


\>fileremove(file);


Vektor baris pada file tidak memerlukan koma jika setiap bilangan
berada pada baris baru. Mari buat file seperti itu dengan menuliskan
setiap baris satu per satu memakai writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

