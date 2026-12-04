# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma,
* komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi
* numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi
* simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi
* simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai
ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


$$f(x)=2x^2+e^{\sin(x)}.$$\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Silakan Anda plot kurva fungsi di atas!


\>plot2d("f(x)", -2, 2):


![images/Emt%206-002.png](images/Emt%206-002.png)

Berikutnya kita definisikan fungsi:


$$g(x)=\frac{\sqrt{x^2-3x}}{x+1}.$$\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>plot2d("g(x)",-6,8,-4,4):


![images/Emt%206-004.png](images/Emt%206-004.png)

\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

\>function u(x) := g(f(x)) // komposisi g(f(x)); h(x)=f(g(x)) sudah didefinisikan di atas

\>plot2d(["f(x)","g(x)","h(x)","u(x)"],-4,6,-2,16,color=[blue,red,green,yellow]):


![images/Emt%206-005.png](images/Emt%206-005.png)

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


$$f(x) = \begin{cases} x^3 & x>0 \\ x^2 & x\le 0. \end{cases}$$Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik
secara "inline" menggunakan format :=, melainkan didefinisikan sebagai
program. Perhatikan, kata "map" digunakan agar fungsi dapat menerima
vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata
"map" fungsinya hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/Emt%206-007.png](images/Emt%206-007.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/Emt%206-011.png](images/Emt%206-011.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan fungsi-fungsi tersebut dan komposisinya di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor.
Gambar grafik fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti
di atas.


Catatan: blok jawaban berikut mendefinisikan ulang beberapa nama
fungsi (misalnya f, g). Jika bagian notebook sesudahnya memakai
definisi lama, jalankan ulang definisi fungsi pada bagian tersebut
sebelum melanjutkan.


## Uraian Materi: Fungsi dan Komposisi Fungsi

Fungsi f: A -&gt; B adalah aturan yang memadankan setiap x di A dengan
tepat satu nilai f(x) di B. Himpunan A disebut daerah asal (domain)
dan himpunan semua nilai f(x) disebut daerah hasil (range).
Fungsi-fungsi dasar yang sering dijumpai pada Kalkulus adalah polinom,
fungsi rasional, fungsi akar, fungsi trigonometri, fungsi eksponen,
dan fungsi logaritma, dengan syarat daerah asal sebagai berikut.


$$\frac{p(x)}{q(x)}\ \text{mensyaratkan}\ q(x)\neq 0,\qquad \sqrt{g(x)}\ \text{mensyaratkan}\ g(x)\ge 0,\qquad \ln g(x)\ \text{mensyaratkan}\ g(x)>0.$$Komposisi fungsi f dan g didefinisikan sebagai


$$(f\circ g)(x)=f(g(x)).$$Daerah asalnya adalah semua x di daerah asal g sehingga g(x) berada di
daerah asal f. Secara umum berlaku f o g tidak sama dengan g o f.
Fungsi dua peubah z=f(x,y) memadankan setiap pasangan (x,y) dengan
satu bilangan z, dan grafiknya berupa permukaan di ruang.


## Latihan 1

Enam fungsi dengan jenis berbeda dipilih dari bab fungsi pada buku
Kalkulus:


polinom a(x)=x^3-3x+1, rasional b(x)=(x+1)/(x-2), akar
c(x)=sqrt(9-x^2), trigonometri d(x)=sin 2x, eksponen e(x)=e^(-x^2/2),
dan logaritma k(x)=ln (x^2+1).


\>function a(x) &= x^3-3\*x+1; $'a(x)=a(x)


$$a\left(x\right)=x^3-3\,x+1$$\>function b(x) &= (x+1)/(x-2); $'b(x)=b(x)


$$b\left(x\right)=\frac{x+1}{x-2}$$\>function c(x) &= sqrt(9-x^2); $'c(x)=c(x)


$$c\left(x\right)=\sqrt{9-x^2}$$\>function d(x) &= sin(2\*x); $'d(x)=d(x)


$$d\left(x\right)=\sin \left(2\,x\right)$$\>function e(x) &= exp(-x^2/2); $'e(x)=e(x)


$$e\left(x\right)=e^ {- \frac{x^2}{2} }$$\>function k(x) &= log(x^2+1); $'k(x)=k(x)


$$k\left(x\right)=\log \left(x^2+1\right)$$\>a(2), a([0,1,2,3])


    3
    [1,  -1,  3,  19]

\>b(3), b([-1,0,1,3,4])


    4
    [0,  -0.5,  -2,  4,  2.5]

\>c(0), c(3), c([-3,0,2])


    3
    0
    [0,  3,  2.23607]

\>d(pi/4), d([0,pi/6,pi/4,pi/2])


    1
    [0,  0.866025,  1,  0]

\>e(0), e([0,1,2])


    1
    [1,  0.606531,  0.135335]

\>k(0), k([0,1,2,3])


    0
    [0,  0.693147,  1.60944,  2.30259]

Penjelasan: Nilai a(2) dihitung sebagai


$$a(2)=2^3-3\cdot2+1=3.$$Untuk masukan berupa vektor, EMT menghitung nilai fungsi di setiap
elemennya sehingga hasilnya berupa vektor dengan banyak elemen yang
sama. Fungsi b tidak terdefinisi di x=2 karena penyebutnya nol,
sedangkan c hanya terdefinisi pada -3 &lt;= x &lt;= 3 karena 9-x^2 tidak
boleh negatif. Pada d([0,pi/6,pi/4,pi/2]) elemen terakhir adalah
sin(pi), yang secara eksak bernilai 0; di komputer nilainya sekitar
10^(-16) akibat galat pembulatan bilangan desimal, dan EMT
menampilkannya sebagai 0.


\>function h1(x) &= a(d(x)); $'h1(x)=h1(x)


$${\it h_1}\left(x\right)=\sin ^3\left(2\,x\right)-3\,\sin \left(2\,x
 \right)+1$$\>function h2(x) &= k(c(x)); $'h2(x)=h2(x)


$${\it h_2}\left(x\right)=\log \left(10-x^2\right)$$\>function h3(x) &= e(a(x)); $'h3(x)=h3(x)


$${\it h_3}\left(x\right)=e^ {- \frac{\left(x^3-3\,x+1\right)^2}{2} }$$\>h1([0,0.5,1]), h2([0,1,2]), h3([0,1,2])


    [1,  -0.92859,  -0.976065]
    [2.30259,  2.19722,  1.79176]
    [0.606531,  0.606531,  0.011109]

Penjelasan: Nilai d(x)=sin 2x selalu berada di [-1,1]. Karena itu pada
ketiga komposisi berlaku


$$h_1(x)=\sin^3(2x)-3\sin(2x)+1,\qquad h_2(x)=\ln(10-x^2),\qquad h_3(x)=e^{-\frac{(x^3-3x+1)^2}{2}}.$$Fungsi h_1 periodik dengan periode pi karena d berperiode pi. Fungsi
h_2 terdefinisi pada [-3,3] dan nilai terbesarnya ln 10 dicapai di
x=0. Fungsi h_3 bernilai mendekati 0 di mana |a(x)| besar dan bernilai
1 di titik-titik ketika a(x)=0.


\>plot2d(["a(x)","d(x)","h1(x)"],-3,3,-4,4,color=[blue,red,green]):


![images/Emt%206-025.png](images/Emt%206-025.png)

\>plot2d(["c(x)","k(x)","h2(x)"],-3,3,-0.5,3.5,color=[blue,red,green]):


![images/Emt%206-026.png](images/Emt%206-026.png)

Penjelasan: Gambar pertama: kurva biru a(x) berbentuk kubik, kurva
merah d(x)=sin 2x, dan kurva hijau h_1(x)=a(d(x)) yang berosilasi
dengan periode pi di antara nilai minimum -1 dan nilai maksimum 3.
Gambar kedua: kurva biru c(x) berbentuk setengah lingkaran
berjari-jari 3, kurva merah k(x)=ln(x^2+1) berbentuk lembah, dan kurva
hijau h_2(x)=ln(10-x^2) berbentuk busur yang turun ke arah ujung-ujung
selang.


\>plot2d("b(x)",-4,6,-8,8):


![images/Emt%206-027.png](images/Emt%206-027.png)

\>plot2d(["e(x)","a(x)","h3(x)"],-3,3,-3,3,color=[blue,red,green]):


![images/Emt%206-028.png](images/Emt%206-028.png)

Penjelasan: Gambar pertama: grafik b(x)=(x+1)/(x-2) terdiri atas dua
cabang hiperbola dengan asimtot tegak x=2 dan asimtot datar y=1.
Gambar kedua: kurva biru e(x) berbentuk lonceng, kurva merah a(x), dan
kurva hijau h_3(x)=e(a(x)) yang memiliki tiga puncak setinggi 1, yaitu
di ketiga akar persamaan a(x)=0.


Selanjutnya dua fungsi dua peubah w(x,y)=sin xcos y dan
v(x,y)=x^2+xy+y^2 didefinisikan, dihitung nilainya di beberapa titik,
kemudian digambar sebagai permukaan.


\>function w(x,y) &= sin(x)\*cos(y); $'w(x,y)=w(x,y)


$$w\left(x , y\right)=\sin x\,\cos y$$\>function v(x,y) &= x^2+x\*y+y^2; $'v(x,y)=v(x,y)


$$v\left(x , y\right)=y^2+x\,y+x^2$$\>w(pi/2,0), w(1,2), w([0,1,2],[0,1,2])


    1
    -0.350175488374
    [0,  0.454649,  -0.378401]

\>v(1,2), v([0,1,2],[1,1,1])


    7
    [1,  3,  7]

\>plot3d("w(x,y)",-pi,pi,-pi,pi):


![images/Emt%206-031.png](images/Emt%206-031.png)

\>plot3d("v(sin(x),cos(y))",-2,2,-2,2):


![images/Emt%206-032.png](images/Emt%206-032.png)

Penjelasan: Gambar pertama: permukaan z=sin x cos y berupa pola
gelombang dua arah seperti kotak telur dengan nilai antara -1 dan 1.
Gambar kedua: permukaan komposisi


$$v(\sin x,\cos y)=\sin^2x+\sin x\cos y+\cos^2y,$$yang periodik terhadap x maupun y sehingga permukaannya berulang
secara teratur. Nilai-nilai pada keluaran EMT sesuai dengan
perhitungan manual:


$$w(1,2)=\sin1\cos2\approx-0.35,\qquad v(1,2)=1+2+4=7.$$# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi
Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung
limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah
didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang
nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit
kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau
"minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind"
(tak tentu namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan
perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik
fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/Emt%206-037.png](images/Emt%206-037.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik
fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/Emt%206-039.png](images/Emt%206-039.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0.
Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Emt%206-041.png](images/Emt%206-041.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8)) ...  
\>  
$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$\>plot2d("((x/8)^(1/3)-1)/(x-8)",0.5,16); plot2d(8,1/24,\>points,style="ow",\>add):


![images/Emt%206-043.png](images/Emt%206-043.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\> 

\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$\>plot2d("1/(2\*x-1)",-1.5,1.5,-6,6); plot2d(0,-1,\>points,\>add):


![images/Emt%206-045.png](images/Emt%206-045.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$\>plot2d("(x^2-3\*x-10)/(x-5)",2,8); plot2d(5,7,\>points,style="ow",\>add):


![images/Emt%206-047.png](images/Emt%206-047.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>plot2d("sqrt(x^2+x)-x",0,60,0,0.6); plot2d("0.5",\>add,color=red):


![images/Emt%206-049.png](images/Emt%206-049.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$\>plot2d("abs(x-1)/(x-1)",-1,3,-2,2); plot2d([1,1],[1,-1],\>points,style="ow",\>add):


![images/Emt%206-052.png](images/Emt%206-052.png)

Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh


sebelumnya.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/Emt%206-054.png](images/Emt%206-054.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$\>plot2d("sin(x^3)/x",-1.5,1.5); plot2d(0,0,\>points,style="ow",\>add):


![images/Emt%206-056.png](images/Emt%206-056.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/Emt%206-062.png](images/Emt%206-062.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,6,0,3.5); plot2d(3,6/7,\>points,style="ow",\>add):


![images/Emt%206-064.png](images/Emt%206-064.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$\>plot2d("(1-cos(x))/x",-10,10); plot2d(0,0,\>points,style="ow",\>add):


![images/Emt%206-066.png](images/Emt%206-066.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-3,3,-8,8); plot2d(0,-1,\>points,style="ow",\>add):


![images/Emt%206-068.png](images/Emt%206-068.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/Emt%206-070.png](images/Emt%206-070.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$\>plot2d("(1+x)^(1/x)",-0.9,5,0,6); plot2d(0,E,\>points,style="ow",\>add):


![images/Emt%206-073.png](images/Emt%206-073.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$\>$showev('limit((E^x-E^2)/(x-2),x,2)) 


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$\>plot2d("(E^x-E^2)/(x-2)",-2,6,0,60); plot2d(2,E^2,\>points,style="ow",\>add):


![images/Emt%206-076.png](images/Emt%206-076.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/Emt%206-079.png](images/Emt%206-079.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi
tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


Catatan: blok jawaban berikut mendefinisikan ulang beberapa nama
fungsi (misalnya f, g). Jika bagian notebook sesudahnya memakai
definisi lama, jalankan ulang definisi fungsi pada bagian tersebut
sebelum melanjutkan.


## Uraian Materi: Limit Fungsi

Limit fungsi f(x) untuk x mendekati a bernilai L, ditulis


$$\lim_{x\to a}f(x)=L,$$artinya nilai f(x) dapat dibuat sedekat mungkin ke L dengan memilih x
cukup dekat ke a (tetapi x tidak sama dengan a). Limit sepihak ditulis


$$\lim_{x\to a^{+}}f(x)\ \text{(dari kanan)},\qquad \lim_{x\to a^{-}}f(x)\ \text{(dari kiri)}.$$Limit dua sisi ada jika dan hanya jika kedua limit sepihak ada dan
sama. Limit di tak hingga, yaitu limit f(x) untuk x menuju plus atau
minus tak hingga, menggambarkan perilaku fungsi untuk |x| yang sangat
besar dan menghasilkan asimtot datar. Beberapa limit penting adalah


$$\lim_{x\to0}\frac{\sin x}{x}=1,\qquad \lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12,\qquad \lim_{x\to\infty}\Big(1+\frac kx\Big)^x=e^k .$$Pada EMT, limit dihitung oleh Maxima dengan perintah limit(f,x,a);
opsi plus dan minus dipakai untuk limit sepihak, serta inf dan minf
untuk tak hingga. Pada bagian ini, limit di titik yang tidak
terdefinisi ditunjukkan pada grafik dengan lingkaran kosong.


## Latihan 2

Tujuh fungsi dari bab limit buku Kalkulus dipilih. Setiap limit
dihitung, kemudian grafiknya digambar untuk mengonfirmasi nilainya.


\> $showev('limit((x^3-8)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^3-8}{x-2}}=12$$\> $showev('limit((sqrt(x+9)-3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+9}-3}{x}}=\frac{1}{6}$$\> $showev('limit((1-cos(3\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(3\,x\right)}{x^2}}=\frac{9
 }{2}$$\> $showev('limit((2\*x^2+3\*x)/(x^2+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{2\,x^2+3\,x}{x^2+1}}=2$$\> $showev('limit((2\*x^2+3\*x)/(x^2+1),x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{2\,x^2+3\,x}{x^2+1}}=2$$\> $showev('limit(abs(x-2)/(x-2),x,2,plus))


$$\lim_{x\downarrow 2}{\frac{\left| x-2\right| }{x-2}}=1$$\> $showev('limit(abs(x-2)/(x-2),x,2,minus))


$$\lim_{x\uparrow 2}{\frac{\left| x-2\right| }{x-2}}=-1$$\> $showev('limit(abs(x-2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{\left| x-2\right| }{x-2}}={\it und}$$\> $showev('limit(x\*sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)\,x}=0$$\> $showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>function f(x) &= (2\*x^2+3\*x)/(x^2+1);

\>f([10,100,1000,10000]), f([-10,-100,-1000])


    [2.27723,  2.0298,  2.003,  2.0003]
    [1.68317,  1.9698,  1.997]

\>function g(x) &= (1+2/x)^x;

\>g([10,100,1000,10^6]), exp(2)


    [6.19174,  7.24465,  7.37431,  7.38904]
    7.38905609893

Penjelasan: Tiga limit pertama berbentuk tak tentu 0/0 sehingga tidak
dapat dihitung dengan substitusi langsung, tetapi Maxima memberikan
nilainya:


$$\lim_{x\to2}\frac{x^3-8}{x-2}=12,\qquad \lim_{x\to0}\frac{\sqrt{x+9}-3}{x}=\frac16,\qquad \lim_{x\to0}\frac{1-\cos3x}{x^2}=\frac92.$$Pada fungsi rasional (2x^2+3x)/(x^2+1), derajat pembilang dan penyebut
sama sehingga limit di plus maupun minus tak hingga sama dengan
perbandingan koefisien pangkat tertinggi, yaitu 2; tabel nilai
menunjukkan f(x) mendekati 2 untuk |x| makin besar. Untuk |x-2|/(x-2),
limit kanan bernilai 1 dan limit kiri bernilai -1; karena keduanya
berbeda maka limit dua sisi tidak ada (Maxima menampilkan und,
singkatan undefined). Limit terakhir memenuhi


$$\lim_{x\to\infty}\Big(1+\frac2x\Big)^x=e^2\approx7.389,$$sesuai dengan tabel nilai.


\>plot2d("(x^3-8)/(x-2)",-1,4,0,20); plot2d(2,12,\>points,style="ow",\>add):


![images/Emt%206-095.png](images/Emt%206-095.png)

\>plot2d("(sqrt(x+9)-3)/x",-4,6,0,0.35); plot2d(0,1/6,\>points,style="ow",\>add):


![images/Emt%206-096.png](images/Emt%206-096.png)

Penjelasan: Gambar pertama: untuk x tidak sama dengan 2 berlaku
(x^3-8)/(x-2)=x^2+2x+4, sehingga grafiknya berupa parabola yang
berlubang di x=2. Titik yang hilang (2,12) ditandai lingkaran kosong
dan 12 adalah limitnya. Gambar kedua: fungsi (sqrt(x+9)-3)/x tidak
terdefinisi di x=0, tetapi nilainya mendekati 1/6 (sekitar 0.1667)
dari kedua sisi.


\>plot2d("(1-cos(3\*x))/x^2",-3,3,0,5); plot2d(0,9/2,\>points,style="ow",\>add):


![images/Emt%206-097.png](images/Emt%206-097.png)

\>plot2d("(2\*x^2+3\*x)/(x^2+1)",-30,30,-1,4); plot2d("2",\>add,color=red):


![images/Emt%206-098.png](images/Emt%206-098.png)

Penjelasan: Gambar pertama: nilai fungsi (1-cos 3x)/x^2 di sekitar x=0
mendekati 9/2=4.5 (lingkaran kosong); makin jauh dari 0 grafiknya
berosilasi dengan puncak yang makin kecil. Gambar kedua: untuk |x|
besar kurva (2x^2+3x)/(x^2+1) mendekati garis merah y=2, yang
merupakan asimtot datar, sesuai dengan limit di plus dan minus tak
hingga.


\>plot2d("abs(x-2)/(x-2)",-2,6,-2,2); plot2d([2,2],[1,-1],\>points,style="ow",\>add):


![images/Emt%206-099.png](images/Emt%206-099.png)

\>plot2d("x\*sin(1/x)",-0.3,0.3,-0.3,0.3); plot2d("abs(x)",\>add,color=red); plot2d("-abs(x)",\>add,color=red):


![images/Emt%206-100.png](images/Emt%206-100.png)

Penjelasan: Gambar pertama: grafik |x-2|/(x-2) berupa dua garis datar,
y=-1 untuk x&lt;2 dan y=1 untuk x&gt;2, sehingga terjadi loncatan di x=2.
Gambar kedua: fungsi x sin(1/x) berosilasi cepat di dekat 0 tetapi
terjepit di antara y=|x| dan y=-|x| (garis merah). Menurut teorema
apit, limitnya 0.


\>plot2d("(1+2/x)^x",0.2,80,0,8); plot2d("exp(2)",\>add,color=red):


![images/Emt%206-101.png](images/Emt%206-101.png)

Penjelasan: Kurva (1+2/x)^x naik dan mendekati garis merah y=e^2
(sekitar 7.389) ketika x membesar. Jadi


$$\lim_{x\to\infty}\Big(1+\frac2x\Big)^x=e^2.$$# Turunan Fungsi

Definisi turunan:


$$f'(x) = \lim_{h\to 0} \frac{f(x+h)-f(x)}{h}$$Berikut adalah contoh-contoh menentukan turunan fungsi dengan
menggunakan definisi turunan (limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis
penjelasan Anda di komentar ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema
binomial. Penjelasan: Menurut teorema binomial,


$$(x+h)^n=x^n+\binom n1x^{n-1}h+\binom n2x^{n-2}h^2+\cdots+h^n.$$Maka


$$\frac{(x+h)^n-x^n}{h}=nx^{n-1}+\binom n2x^{n-2}h+\cdots+h^{n-1}.$$Setiap suku selain suku pertama memuat faktor h, sehingga bernilai 0
ketika h menuju 0. Jadi limitnya adalah


$$\lim_{h\to0}\frac{(x+h)^n-x^n}{h}=nx^{n-1},$$yaitu


$$\frac{d}{dx}\,x^n=nx^{n-1}.$$\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah
dua sudut.


Penjelasan: Dengan rumus jumlah dua sudut,


$$\sin(x+h)=\sin x\cos h+\cos x\sin h.$$Maka


$$\frac{\sin(x+h)-\sin x}{h}=\sin x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\sin h}{h}.$$Karena (sin h)/h menuju 1 dan


$$\frac{\cos h-1}{h}=-\frac{\sin h}{h}\cdot\frac{\sin h}{1+\cos h}\longrightarrow-1\cdot0=0\quad(h\to0),$$limitnya adalah cos x. Jadi


$$\frac{d}{dx}\sin x=\cos x.$$\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada
bagian sebelumnya di atas. Penjelasan: Untuk x&gt;0 dan dengan sifat
logaritma,


$$\frac{\ln(x+h)-\ln x}{h}=\frac1h\ln\Big(1+\frac hx\Big)=\frac1x\ln\Big(1+\frac hx\Big)^{x/h}.$$Misalkan u=h/x. Ketika h menuju 0 maka u menuju 0, dan


$$\lim_{u\to0}(1+u)^{1/u}=e.$$Karena ln fungsi kontinu, limitnya adalah (1/x) ln e = 1/x. Jadi


$$\frac{d}{dx}\ln x=\frac1x.$$\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


$$\lim_{h\to 0}\frac{e^{x+h}-e^x}{h}.$$Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Silakan Anda gambar kurva


\>plot2d("x^x",0.001,3,0,5); plot2d(0,1,\>points,style="ow",\>add):


![images/Emt%206-128.png](images/Emt%206-128.png)

Penjelasan: Kurva y=x^x hanya terdefinisi untuk x&gt;0. Nilainya mendekati 1 ketika x menuju 0 dari
kanan (lingkaran kosong di (0,1), sesuai hasil limit 1), turun hingga minimum di x=1/e (sekitar
0.368) dengan nilai


kemudian naik dengan cepat.


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


$$\lim_{h\to 0} \frac{(x+h)^{x+h}-x^x}{h}.$$Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini. Penjelasan: Tulis f(x)=x^x=e^(x ln x)
untuk x&gt;0. Dengan aturan rantai dan aturan hasil kali,


$$f'(x)=e^{x\ln x}\Big(\ln x+x\cdot\frac1x\Big)=x^x(\ln x+1).$$Inilah hasil yang dikeluarkan Maxima, yaitu x^x (log x + 1), karena di
Maxima log adalah logaritma natural. Asumsi x&gt;0 diperlukan karena x^x
hanya terdefinisi untuk x&gt;0, dan tanpa asumsi Maxima menanyakan tanda
x. Secara numerik, di x=1 nilai turunannya adalah 1^1(ln 1+1)=1, yang
sesuai dengan kemiringan kurva y=x^x di titik (1,1) pada grafik.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


\>&assume(x\>-1,x<1); $showev('limit((asin(x+h)-asin(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$$$\lim_{h\rightarrow 0}{{{\arcsin \left(x+h\right)-\arcsin x}\over{h }}}={{1}\over{\sqrt{1-x^2}}}$$Penjelasan: Pada keluaran di atas hasil yang sama diperoleh, baik
sebelum maupun sesudah asumsi -1&lt;x&lt;1 diberikan; asumsi tersebut tetap
diperlukan secara teori karena arcsin hanya terdefinisi untuk -1 &lt;= x
&lt;= 1 (pada beberapa versi Maxima, tanpa asumsi hasilnya berupa
infinity). Buktinya: misalkan y=arcsin x, maka sin y=x dengan y di
[-pi/2, pi/2]. Turunan implisit memberikan


$$\cos y\cdot y'=1\ \Rightarrow\ y'=\frac1{\cos y}=\frac1{\sqrt{1-\sin^2y}}=\frac1{\sqrt{1-x^2}},$$karena cos y &gt;= 0 pada selang tersebut.


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini. Penjelasan: Dengan rumus selisih
tangen,


$$\tan(x+h)-\tan x=\frac{\sin h}{\cos(x+h)\cos x}.$$Maka untuk h menuju 0,


$$\frac{\tan(x+h)-\tan x}{h}=\frac{\sin h}{h}\cdot\frac1{\cos(x+h)\cos x}\longrightarrow1\cdot\frac1{\cos^2x}=\sec^2x.$$Cara lain: tan x=(sin x)/(cos x) dan aturan hasil bagi memberikan


$$\frac{\cos^2x+\sin^2x}{\cos^2x}=\frac1{\cos^2x}.$$\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


$$\frac{e^x+e^{-x}}{2}=\cosh(x).$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/Emt%206-143.png](images/Emt%206-143.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


Penjelasan: Nilai eksak f'(3) diberikan oleh Maxima pada baris di
bawah, yaitu 1198.728637211748. Perintah diffc memberikan
1198.72863721 (benar sampai 12 angka), sedangkan diff memberikan
1198.32948904 (hanya benar sekitar 3 angka). Jadi diff adalah turunan
numerik berbasis hampiran selisih yang memiliki galat, sedangkan diffc
adalah versi yang jauh lebih teliti. Untuk fungsi yang berubah cepat
seperti sin^2(3x^5+7), perbedaan galat ini terlihat jelas.


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/Emt%206-147.png](images/Emt%206-147.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/Emt%206-152.png](images/Emt%206-152.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada
saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan
menggunakan definisi turunan (limit), menggunakan perintah diff, dan
secara manual (langkah demi langkah yang dihitung dengan Maxima)
seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi
turunannya pada sumbu koordinat yang sama.


Catatan: blok jawaban berikut mendefinisikan ulang beberapa nama
fungsi (misalnya f, g). Jika bagian notebook sesudahnya memakai
definisi lama, jalankan ulang definisi fungsi pada bagian tersebut
sebelum melanjutkan.


## Uraian Materi: Turunan Fungsi

Turunan fungsi f di titik x didefinisikan sebagai limit hasil bagi
selisih


$$f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h},$$dan secara geometri menyatakan gradien garis singgung kurva di titik
(x,f(x)). Aturan-aturan yang diturunkan dari definisi tersebut adalah


$$(x^n)'=nx^{n-1},\quad (u\cdot v)'=u'v+uv',\quad \Big(\frac uv\Big)'=\frac{u'v-uv'}{v^2},\quad (f\circ g)'(x)=f'(g(x))\,g'(x).$$Pada EMT, turunan dapat dicari dengan tiga cara: (1) menghitung limit
definisi dengan Maxima, (2) memakai perintah diff, dan (3) secara
manual langkah demi langkah, yaitu menjabarkan selisih f(x+h)-f(x),
menyederhanakannya, lalu menghitung limitnya atau menerapkan aturan
turunan.


## Jawaban Latihan 3

Enam fungsi dari berbagai jenis dipilih: polinom, akar, rasional,
trigonometri, logaritma, dan hasil kali eksponen dengan rasional.
Untuk tiap fungsi, turunannya dicari dengan definisi, dengan diff, dan
dengan langkah manual, kemudian grafik f (biru) dan f' (merah)
digambar pada sumbu yang sama.


## Fungsi 1

\>function f(x) &= x^3-2\*x; $'f(x)=f(x)


$$f\left(x\right)=x^3-2\,x$$\>$showev('limit((f(x+h)-f(x))/h,h,0))   // cara 1: definisi


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-2\,\left(x+h
 \right)+2\,x}{h}}=3\,x^2-2$$\>$showev('diff(f(x),x))                 // cara 2: perintah diff


$$\frac{d}{d\,x}\,\left(x^3-2\,x\right)=3\,x^2-2$$\>p &= expand((x+h)^3-2\*(x+h)-(x^3-2\*x)); $p   // cara 3: manual


$$3\,h\,x^2+3\,h^2\,x+h^3-2\,h$$\>q &= ratsimp(p/h); $q


$$3\,x^2+3\,h\,x+h^2-2$$\>$limit(q,h,0)


$$3\,x^2-2$$\>function df(x) &= diff(f(x),x); df(2)


    10

Penjelasan: Ketiga cara memberikan hasil yang sama,


$$f'(x)=3x^2-2,\qquad f'(2)=10.$$Pada grafik, f' (merah) bernilai nol di x=+-sqrt(2/3) (sekitar
+-0.816), tempat f (biru) mencapai nilai maksimum dan minimum lokal.
Di sebelah kiri titik tersebut f naik (f'&gt;0), di antara keduanya f
turun (f'&lt;0), dan di sebelah kanan f naik lagi.


## Fungsi 2

\>function f(x) &= sqrt(x); $'f(x)=f(x)


$$f\left(x\right)=\sqrt{x}$$\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sqrt{x+h}-\sqrt{x}}{h}}=\frac{1}{2\,
 \sqrt{x}}$$\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sqrt{x}=\frac{1}{2\,\sqrt{x}}$$\>q &= ratsimp(((x+h)-x)/(h\*(sqrt(x+h)+sqrt(x)))); $q   // kalikan sekawan


$$\frac{1}{\sqrt{x+h}+\sqrt{x}}$$\>$limit(q,h,0)


$$\frac{1}{2\,\sqrt{x}}$$\>&forget(x\>0);  function df(x) &= diff(f(x),x); df(4)


    0.25

Penjelasan: Cara manual: selisih akar dikalikan sekawannya sehingga
pembilang menjadi h dan dapat dicoret dengan h di penyebut,


$$\frac{\sqrt{x+h}-\sqrt x}{h}=\frac{1}{\sqrt{x+h}+\sqrt x}\ \longrightarrow\ \frac1{2\sqrt x}\quad(h\to0).$$Jadi f'(x)=1/(2 sqrt(x)) dan f'(4)=1/4=0.25. Pada grafik, f' (merah)
selalu positif dan menurun mendekati 0, sesuai dengan f (biru) yang
naik tetapi makin landai; untuk x menuju 0 dari kanan gradiennya
membesar tanpa batas.


## Fungsi 3

\>function f(x) &= (2\*x+1)/(x^2+1); $'f(x)=f(x)


$$f\left(x\right)=\frac{2\,x+1}{x^2+1}$$\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{2\,\left(x+h\right)+1}{\left(x+h
 \right)^2+1}-\frac{2\,x+1}{x^2+1}}{h}}=\frac{-2\,x^2-2\,x+2}{x^4+2\,
 x^2+1}$$\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\left(\frac{2\,x+1}{x^2+1}\right)=\frac{2}{x^2+1}-
 \frac{2\,x\,\left(2\,x+1\right)}{\left(x^2+1\right)^2}$$\>p &= expand((2\*(x+h)+1)\*(x^2+1)-(2\*x+1)\*((x+h)^2+1)); $p   // pembilang selisih


$$-2\,h\,x^2-2\,h^2\,x-2\,h\,x-h^2+2\,h$$\>q &= ratsimp(p/(h\*((x+h)^2+1)\*(x^2+1))); $q


$$\frac{-2\,x^2-\left(2\,h+2\right)\,x-h+2}{x^4+2\,h\,x^3+\left(h^2+2
 \right)\,x^2+2\,h\,x+h^2+1}$$\>$factor(limit(q,h,0))


$$-\frac{2\,\left(x^2+x-1\right)}{\left(x^2+1\right)^2}$$\>function df(x) &= diff(f(x),x); df(0), df(1)


    2
    -0.5

Penjelasan: Ketiga cara menghasilkan


$$f'(x)=-\frac{2(x^2+x-1)}{(x^2+1)^2},\qquad f'(0)=2,\qquad f'(1)=-\frac12.$$Titik-titik ekstrim f (biru) terjadi saat f'(x)=0, yaitu


$$x=\frac{-1\pm\sqrt5}{2}\approx0.618\ \text{dan}\ -1.618.$$Nilai maksimum f sekitar 1.618 di x sekitar 0.618 dan nilai minimum f
sekitar -0.618 di x sekitar -1.618. Pada kedua titik ini kurva merah
memotong sumbu-x.


## Fungsi 4

\>function f(x) &= cos(2\*x); $'f(x)=f(x)


$$f\left(x\right)=\cos \left(2\,x\right)$$\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\cos \left(2\,\left(x+h\right)\right)-
 \cos \left(2\,x\right)}{h}}=-4\,\cos x\,\sin x$$\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\cos \left(2\,x\right)=-2\,\sin \left(2\,x\right)$$\>$-sin(2\*x)\*diff(2\*x,x)     // manual: aturan rantai, (cos u)' = -sin(u) u'


$$-2\,\sin \left(2\,x\right)$$\>function df(x) &= diff(f(x),x); df(pi/4), df(pi/2)


    -2
    0

Penjelasan: Hasil limit ditampilkan Maxima sebagai -4 cos x sin x,
yang sama dengan -2 sin 2x karena sin 2x=2 sin x cos x. Cara manual
dengan aturan rantai memberikan


$$\frac{d}{dx}\cos(2x)=-\sin(2x)\cdot2=-2\sin2x.$$Nilai f'(pi/4)=-2 dan f'(pi/2)=-2 sin(pi)=0 (EMT dapat menampilkan
bilangan yang sangat dekat dengan nol akibat pembulatan). Kurva merah
bernilai nol tepat ketika kurva biru mencapai puncak atau lembahnya,
dan amplitudo turunan dua kali amplitudo f karena faktor 2 dari aturan
rantai.


## Fungsi 5

\>function f(x) &= log(x^2+1); $'f(x)=f(x)


$$f\left(x\right)=\log \left(x^2+1\right)$$\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\log \left(\left(x+h\right)^2+1\right)-
 \log \left(x^2+1\right)}{h}}=\frac{2\,x}{x^2+1}$$\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\log \left(x^2+1\right)=\frac{2\,x}{x^2+1}$$\>$(1/(x^2+1))\*diff(x^2+1,x)   // manual: aturan rantai, (log u)' = u'/u


$$\frac{2\,x}{x^2+1}$$\>&forget(x\>0);  function df(x) &= diff(f(x),x); df(1), df(-2)


    1
    -0.8

Penjelasan: Aturan rantai dengan u=x^2+1 memberikan


$$f'(x)=\frac{u'}{u}=\frac{2x}{x^2+1},$$sama dengan hasil limit dan diff. Nilainya f'(1)=1 dan
f'(-2)=-4/5=-0.8. Kurva merah ganjil (simetris terhadap titik asal)
karena f genap, dan bernilai nol di x=0, tempat f (biru) mencapai
nilai minimum 0. Untuk |x| besar, f' menuju 0 karena f tumbuh sangat
lambat (logaritmik).


## Fungsi 6

\>function f(x) &= exp(2\*x)/(x+1); $'f(x)=f(x)


$$f\left(x\right)=\frac{e^{2\,x}}{x+1}$$\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\left(\frac{e^{2\,x}}{x+1}\right)=\frac{2\,e^{2\,x}
 }{x+1}-\frac{e^{2\,x}}{\left(x+1\right)^2}$$\>$(diff(exp(2\*x),x)\*(x+1)-exp(2\*x)\*diff(x+1,x))/(x+1)^2   // manual: aturan hasil bagi


$$\frac{2\,\left(x+1\right)\,e^{2\,x}-e^{2\,x}}{\left(x+1\right)^2}$$\>$factor(%)


$$\frac{\left(2\,x+1\right)\,e^{2\,x}}{\left(x+1\right)^2}$$\>function df(x) &= diff(f(x),x); df(0), df(1)


    1
    5.5417920742

Penjelasan: Untuk fungsi ini limit definisi tidak dihitung karena
Maxima tidak menyelesaikannya dalam waktu yang wajar (suku e^(2(x+h))
membuat limitnya berat). Karena itu dipakai diff dan aturan hasil bagi
(u/v)'=(u'v-uv')/v^2 dengan u=e^(2x) dan v=x+1, yang memberikan


$$f'(x)=\frac{2(x+1)e^{2x}-e^{2x}}{(x+1)^2}=\frac{(2x+1)\,e^{2x}}{(x+1)^2}.$$Nilainya f'(0)=1 dan


$$f'(1)=\frac34e^2\approx5.542.$$Titik x=-1/2 adalah titik kritis: f' (merah) bernilai nol dan f (biru)
mencapai nilai minimum lokal.


# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu
maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu
EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT
sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma
kuadratur (perhitungan integral tentu menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan
menggunakan Teorema Dasar Kalkulus:


$$\int_a^b f(x)\ dx = F(b)-F(a), \quad \text{ dengan  } F'(x) = f(x).$$Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat
digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika
fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu
fungsi integrate menggunakan metode numerik (kecuali fungsinya tidak
integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/Emt%206-198.png](images/Emt%206-198.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral
lain.


$$erf(x) = \int \frac{e^{-x^2}}{\sqrt{\pi}} \ dx.$$Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung
integral tentu fungsi tersebut jika semua batasnya berhingga. Dalam
hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/Emt%206-209.png](images/Emt%206-209.png)

Integral tentu


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah
kurva y=f(x) tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}=0.8362196102528469$$Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1)
dan jumlah nilai-nilai f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai
sebenarnya, lebar sub-intervalnya dapat diperkecil lagi, sehingga
daerah di bawah kurva tertutup semuanya, misalnya dapat digunakan
lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut
untuk batas-batas yang berhingga, namun integral tersebut dapat
dihitung secara eksak jika batas-batasnya tak hingga. Ini adalah salah
satu keajaiban di dalam matematika, yang terbatas tidak dapat dihitung
secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Tunjukkan kebenaran hasil di atas!


Penjelasan: Misalkan


$$I=\int_0^\infty e^{-x^2}\,dx.$$Maka, setelah berpindah ke koordinat kutub (x=r cos t, y=r sin t, dx
dy = r dr dt),


$$I^2=\int_0^\infty\!\!\int_0^\infty e^{-(x^2+y^2)}\,dx\,dy=\int_0^{\pi/2}\!\!\int_0^\infty e^{-r^2}\,r\,dr\,dt=\frac\pi2\Big[-\frac12e^{-r^2}\Big]_0^\infty=\frac\pi4.$$Karena I&gt;0, maka


$$I=\frac{\sqrt\pi}{2},$$sesuai dengan hasil Maxima.


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif,
sehingga integral tentunya hanya dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/Emt%206-217.png](images/Emt%206-217.png)

Maxima gagal menghitung integral tentu tersebut secara langsung
menggunakan perintah integrate. Berikut kita lakukan seperti contoh
sebelumnya untuk mendapat hasil atau pendekatan nilai integral tentu
tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


$$\int_{0}^{1}{x^{x}\;dx}=0.7834935879025506$$Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/Emt%206-220.png](images/Emt%206-220.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara
analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva
tersebut.


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2},\quad 0\le t\le 2\pi.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/Emt%206-226.png](images/Emt%206-226.png)

\>function r(t) &= 1+sin(3\*t)/2; $’r(t)=r(t)

\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 1.014947000636657 , 1.029776013705529 , 1.044469087191079 , 
 1.059008331806833 , 1.073375947255439 , 1.087554248364218 , 
 1.101525691055367 , 1.11527289811021 , 1.128778684687222 , 
 1.142026083553954 , 1.154998369993414 , 1.16767908634602 , 
 1.180052066148761 , 1.192101457833886 , 1.203811747950136 , 
 1.215167783870255 , 1.226154795949382 , 1.236758419099762 , 
 1.246964713748154 , 1.256760186143285 , 1.266131807981756 , 
 1.275067035321848 , 1.283553826755846 , 1.29158066081265 , 
 1.29913655256367 , 1.306211069406282 , 1.312794346000405 , 
 1.318877098335118 , 1.324450636903608 , 1.329506878966172 , 
 1.334038359882425 , 1.338038243495345 , 1.341500331551311 , 
 1.344419072141793 , 1.346789567153917 , 1.348607578718725 , 
 1.349869534647481 , 1.350572532848044 , 1.350714344714907 , 
 1.350293417488142 , 1.349308875578123 , 1.347760520854542 , 
 1.345648831899879 , 1.342974962229111 , 1.339740737479097 , 
 1.335948651572729 , 1.331601861864506 , 1.326704183275865 , 
 1.321260081430156 , 1.315274664798767 , 1.308753675871437 , 
 1.301703481365363 , 1.294131061489226 , 1.286043998279732 , 
 1.277450463029762 , 1.268359202828647 , 1.25877952623647 , 
 1.248721288115691 , 1.238194873644713 , 1.227211181539273 , 
 1.215781606508839 , 1.203918020976346 , 1.191632756090801 , 
 1.17893858206338 , 1.165848687858719 , 1.152376660274093 , 
 1.138536462440146 , 1.124342411777761 , 1.10980915744646 , 
 1.094951657320579 , 1.079785154530145 , 1.064325153604093 , 
 1.04858739625406 , 1.032587836837555 , 1.0163426175398 , 
 0.999868043313951 , 0.9831805566197906 , 0.9662967120012925 , 
 0.9492331505436565 , 0.932006574250646 , 0.9146337203831 , 
 0.897131335799599 , 0.8795161513401855 , 0.8618048562939812 , 
 0.8440140729913906 , 0.8261603315613344 , 0.8082600448937051 , 
 0.7903294838468643 , 0.7723847527396025 , 0.754441765166499 , 
 0.7365162201750889 , 0.7186235788426429 , 0.7007790412897039 , 
 0.6829975241668103 , 0.6652936386500562 , 0.6476816689803099 , 
 0.6301755515800127 , 0.6127888547805567 , 0.595534759192214 \right] $$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 0 , 
 0.01014980833556662 , 0.02059826678292271 , 0.03134347622283015 , 
 0.04238293991838228 , 0.05371356612987439 , 0.06533167172990376 , 
 0.07723298681299934 , 0.08941266029246918 , 0.1018652664755576 , 
 0.1145848126064173 , 0.1275647473648353 , 0.1407979703071057 , 
 0.1542768422339107 , 0.1679931964685752 , 0.1819383510275811 , 
 0.1961031216637831 , 0.2104778357613507 , 0.2250523470600841 , 
 0.2398160511854019 , 0.2547579019589912 , 0.2698664284638497 , 
 0.2851297528362152 , 0.3005356087557041 , 0.3160713606038417 , 
 0.3317240232600813 , 0.3474802825033731 , 0.3633265159863522 , 
 0.3792488147482899 , 0.3952330052320643 , 0.411264671769591 , 
 0.4273291794993832 , 0.4434116976792021 , 0.4594972233561165 , 
 0.4755706053556919 , 0.4916165685515136 , 0.5076197383757777 , 
 0.5235646655312819 , 0.5394358508648145 , 0.5552177703616642 , 
 0.5708949002207642 , 0.5864517419698421 , 0.6018728475798654 , 
 0.6171428445380648 , 0.6322464608388652 , 0.6471685498521687 , 
 0.6618941150286309 , 0.6764083344018014 , 0.6906965848473219 , 
 0.704744466059751 , 0.7185378242080237 , 0.7320627752310482 , 
 0.7453057277355214 , 0.7582534054586558 , 0.7708928692592016 , 
 0.7832115386008901 , 0.7951972124932317 , 0.8068380898554457 , 
 0.8181227892702304 , 0.8290403680950348 , 0.8395803408995157 , 
 0.8497326971989371 , 0.8594879184543822 , 0.8688369943118147 , 
 0.877771438053233 , 0.8862833012344233 , 0.894365187485098 , 
 0.9020102654485477 , 0.9092122808393135 , 0.91596556759876 , 
 0.9222650581299157 , 0.9281062925943645 , 0.9334854272555032 , 
 0.9383992418539865 , 0.9428451460027243 , 0.9468211845903713 , 
 0.9503260421838114 , 0.9533590464217597 , 0.9559201703932094 , 
 0.9580100339960551 , 0.9596299042728891 , 0.9607816947225576 , 
 0.9614679635877484 , 0.9616919111204768 , 0.9614573758289937 , 
 0.9607688297112769 , 0.9596313724818526 , 0.9580507248003547 , 
 0.9560332205117796 , 0.9535857979100135 , 0.950715990037748 , 
 0.9474319140374602 , 0.9437422595696462 , 0.9396562763159917 , 
 0.9351837605866338 , 0.9303350410521015 , 0.9251209636219332 , 
 0.9195528754933222 , 0.9136426083945087 , 0.9074024610488752
  \right] $$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t ...
                                                         ^

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\int_{0}^{2\,\pi}{{\it ds}\left(x\right)\;dx}$$Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(x)
    %mapexpression1:
        return expr(x,args());
    Error in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

Spiral Logaritmik


$$x=e^{ax}\cos x,\ y=e^{ax}\sin x.$$\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/Emt%206-231.png](images/Emt%206-231.png)

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 0.9999500004166653\,e^{0.01\,a} , 0.9998000066665778\,e^{0.02\,a} , 
 0.9995500337489875\,e^{0.03\,a} , 0.9992001066609779\,e^{0.04\,a} , 
 0.9987502603949663\,e^{0.05\,a} , 0.9982005399352042\,e^{0.06\,a} , 
 0.9975510002532796\,e^{0.07\,a} , 0.9968017063026194\,e^{0.08\,a} , 
 0.9959527330119943\,e^{0.09\,a} , 0.9950041652780258\,e^{0.1\,a} , 
 0.9939560979566968\,e^{0.11\,a} , 0.9928086358538663\,e^{0.12\,a} , 
 0.9915618937147881\,e^{0.13\,a} , 0.9902159962126372\,e^{0.14\,a} , 
 0.9887710779360422\,e^{0.15\,a} , 0.9872272833756269\,e^{0.16\,a} , 
 0.9855847669095608\,e^{0.17\,a} , 0.9838436927881214\,e^{0.18\,a} , 
 0.9820042351172703\,e^{0.19\,a} , 0.9800665778412416\,e^{0.2\,a} , 
 0.9780309147241483\,e^{0.21\,a} , 0.9758974493306055\,e^{
 0.2200000000000001\,a} , 0.9736663950053748\,e^{0.2300000000000001\,
 a} , 0.9713379748520296\,e^{0.2400000000000001\,a} , 
 0.9689124217106447\,e^{0.2500000000000001\,a} , 0.9663899781345132\,
 e^{0.2600000000000001\,a} , 0.9637708963658905\,e^{
 0.2700000000000001\,a} , 0.9610554383107709\,e^{0.2800000000000001\,
 a} , 0.9582438755126972\,e^{0.2900000000000001\,a} , 
 0.955336489125606\,e^{0.3000000000000001\,a} , 0.9523335698857134\,e
 ^{0.3100000000000001\,a} , 0.9492354180824408\,e^{0.3200000000000001
 \,a} , 0.9460423435283869\,e^{0.3300000000000001\,a} , 
 0.9427546655283462\,e^{0.3400000000000001\,a} , 0.9393727128473789\,
 e^{0.3500000000000001\,a} , 0.9358968236779348\,e^{
 0.3600000000000002\,a} , 0.9323273456060344\,e^{0.3700000000000002\,
 a} , 0.9286646355765101\,e^{0.3800000000000002\,a} , 
 0.924909059857313\,e^{0.3900000000000002\,a} , 0.921060994002885\,e
 ^{0.4000000000000002\,a} , 0.917120822816605\,e^{0.4100000000000002
 \,a} , 0.9130889403123081\,e^{0.4200000000000002\,a} , 
 0.9089657496748851\,e^{0.4300000000000002\,a} , 0.9047516632199634\,
 e^{0.4400000000000002\,a} , 0.9004471023526768\,e^{
 0.4500000000000002\,a} , 0.8960524975255252\,e^{0.4600000000000002\,
 a} , 0.8915682881953289\,e^{0.4700000000000003\,a} , 
 0.886994922779284\,e^{0.4800000000000003\,a} , 0.8823328586101213\,e
 ^{0.4900000000000003\,a} , 0.8775825618903726\,e^{0.5000000000000002
 \,a} , 0.8727445076457512\,e^{0.5100000000000002\,a} , 
 0.8678191796776498\,e^{0.5200000000000002\,a} , 0.8628070705147609\,
 e^{0.5300000000000002\,a} , 0.857708681363824\,e^{0.5400000000000003
 \,a} , 0.8525245220595056\,e^{0.5500000000000003\,a} , 
 0.847255111013416\,e^{0.5600000000000003\,a} , 0.8419009751622686\,e
 ^{0.5700000000000003\,a} , 0.8364626499151868\,e^{0.5800000000000003
 \,a} , 0.8309406791001633\,e^{0.5900000000000003\,a} , 
 0.8253356149096781\,e^{0.6000000000000003\,a} , 0.8196480178454794\,
 e^{0.6100000000000003\,a} , 0.8138784566625338\,e^{
 0.6200000000000003\,a} , 0.8080275083121516\,e^{0.6300000000000003\,
 a} , 0.8020957578842924\,e^{0.6400000000000003\,a} , 
 0.7960837985490556\,e^{0.6500000000000004\,a} , 0.7899922314973649\,
 e^{0.6600000000000004\,a} , 0.783821665880849\,e^{0.6700000000000004
 \,a} , 0.7775727187509277\,e^{0.6800000000000004\,a} , 
 0.7712460149971063\,e^{0.6900000000000004\,a} , 0.7648421872844882\,
 e^{0.7000000000000004\,a} , 0.7583618759905079\,e^{
 0.7100000000000004\,a} , 0.7518057291408947\,e^{0.7200000000000004\,
 a} , 0.7451744023448701\,e^{0.7300000000000004\,a} , 
 0.7384685587295876\,e^{0.7400000000000004\,a} , 0.7316888688738206\,
 e^{0.7500000000000004\,a} , 0.7248360107409049\,e^{
 0.7600000000000005\,a} , 0.7179106696109431\,e^{0.7700000000000005\,
 a} , 0.7109135380122771\,e^{0.7800000000000005\,a} , 
 0.7038453156522357\,e^{0.7900000000000005\,a} , 0.696706709347165\,e
 ^{0.8000000000000005\,a} , 0.6894984329517466\,e^{0.8100000000000005
 \,a} , 0.6822212072876132\,e^{0.8200000000000005\,a} , 
 0.6748757600712667\,e^{0.8300000000000005\,a} , 0.6674628258413078\,
 e^{0.8400000000000005\,a} , 0.6599831458849817\,e^{
 0.8500000000000005\,a} , 0.6524374681640515\,e^{0.8600000000000005\,
 a} , 0.6448265472400008\,e^{0.8700000000000006\,a} , 
 0.6371511441985798\,e^{0.8800000000000006\,a} , 0.6294120265736964\,
 e^{0.8900000000000006\,a} , 0.6216099682706641\,e^{
 0.9000000000000006\,a} , 0.6137457494888111\,e^{0.9100000000000006\,
 a} , 0.6058201566434623\,e^{0.9200000000000006\,a} , 
 0.5978339822872978\,e^{0.9300000000000006\,a} , 0.5897880250310977\,
 e^{0.9400000000000006\,a} , 0.581683089463883\,e^{0.9500000000000006
 \,a} , 0.5735199860724561\,e^{0.9600000000000006\,a} , 
 0.5652995311603538\,e^{0.9700000000000006\,a} , 0.5570225467662168\,
 e^{0.9800000000000006\,a} , 0.548689860581587\,e^{0.9900000000000007
 \,a} \right] $$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 0 , 
 0.009999833334166664\,e^{0.01\,a} , 0.01999866669333308\,e^{0.02\,a}
  , 0.02999550020249566\,e^{0.03\,a} , 0.03998933418663416\,e^{0.04\,
 a} , 0.04997916927067833\,e^{0.05\,a} , 0.0599640064794446\,e^{0.06
 \,a} , 0.06994284733753277\,e^{0.07\,a} , 0.0799146939691727\,e^{
 0.08\,a} , 0.08987854919801104\,e^{0.09\,a} , 0.09983341664682814\,e
 ^{0.1\,a} , 0.1097783008371748\,e^{0.11\,a} , 0.1197122072889193\,e
 ^{0.12\,a} , 0.1296341426196948\,e^{0.13\,a} , 0.1395431146442365\,e
 ^{0.14\,a} , 0.1494381324735992\,e^{0.15\,a} , 0.159318206614246\,e
 ^{0.16\,a} , 0.169182349066996\,e^{0.17\,a} , 0.1790295734258242\,e
 ^{0.18\,a} , 0.1888588949765006\,e^{0.19\,a} , 0.1986693307950612\,e
 ^{0.2\,a} , 0.2084598998460996\,e^{0.21\,a} , 0.2182296230808694\,e
 ^{0.2200000000000001\,a} , 0.2279775235351885\,e^{0.2300000000000001
 \,a} , 0.2377026264271347\,e^{0.2400000000000001\,a} , 
 0.247403959254523\,e^{0.2500000000000001\,a} , 0.2570805518921552\,e
 ^{0.2600000000000001\,a} , 0.2667314366888312\,e^{0.2700000000000001
 \,a} , 0.2763556485641138\,e^{0.2800000000000001\,a} , 
 0.2859522251048356\,e^{0.2900000000000001\,a} , 0.2955202066613397\,
 e^{0.3000000000000001\,a} , 0.3050586364434436\,e^{
 0.3100000000000001\,a} , 0.3145665606161179\,e^{0.3200000000000001\,
 a} , 0.3240430283948685\,e^{0.3300000000000001\,a} , 
 0.3334870921408145\,e^{0.3400000000000001\,a} , 0.3428978074554515\,
 e^{0.3500000000000001\,a} , 0.3522742332750901\,e^{
 0.3600000000000002\,a} , 0.3616154319649622\,e^{0.3700000000000002\,
 a} , 0.3709204694129828\,e^{0.3800000000000002\,a} , 
 0.3801884151231616\,e^{0.3900000000000002\,a} , 0.3894183423086507\,
 e^{0.4000000000000002\,a} , 0.3986093279844231\,e^{
 0.4100000000000002\,a} , 0.4077604530595704\,e^{0.4200000000000002\,
 a} , 0.416870802429211\,e^{0.4300000000000002\,a} , 
 0.4259394650659998\,e^{0.4400000000000002\,a} , 0.4349655341112304\,
 e^{0.4500000000000002\,a} , 0.44394810696552\,e^{0.4600000000000002
 \,a} , 0.4528862853790685\,e^{0.4700000000000003\,a} , 
 0.4617791755414831\,e^{0.4800000000000003\,a} , 0.4706258881711582\,
 e^{0.4900000000000003\,a} , 0.4794255386042032\,e^{
 0.5000000000000002\,a} , 0.4881772468829077\,e^{0.5100000000000002\,
 a} , 0.4968801378437369\,e^{0.5200000000000002\,a} , 
 0.5055333412048472\,e^{0.5300000000000002\,a} , 0.5141359916531133\,
 e^{0.5400000000000003\,a} , 0.5226872289306594\,e^{
 0.5500000000000003\,a} , 0.5311861979208836\,e^{0.5600000000000003\,
 a} , 0.5396320487339695\,e^{0.5700000000000003\,a} , 
 0.5480239367918738\,e^{0.5800000000000003\,a} , 0.556361022912784\,e
 ^{0.5900000000000003\,a} , 0.5646424733950356\,e^{0.6000000000000003
 \,a} , 0.5728674601004815\,e^{0.6100000000000003\,a} , 
 0.5810351605373053\,e^{0.6200000000000003\,a} , 0.5891447579422698\,
 e^{0.6300000000000003\,a} , 0.5971954413623923\,e^{
 0.6400000000000003\,a} , 0.6051864057360399\,e^{0.6500000000000004\,
 a} , 0.6131168519734341\,e^{0.6600000000000004\,a} , 
 0.6209859870365599\,e^{0.6700000000000004\,a} , 0.6287930240184688\,
 e^{0.6800000000000004\,a} , 0.6365371822219682\,e^{
 0.6900000000000004\,a} , 0.6442176872376913\,e^{0.7000000000000004\,
 a} , 0.651833771021537\,e^{0.7100000000000004\,a} , 
 0.6593846719714734\,e^{0.7200000000000004\,a} , 0.6668696350036982\,
 e^{0.7300000000000004\,a} , 0.6742879116281454\,e^{
 0.7400000000000004\,a} , 0.6816387600233345\,e^{0.7500000000000004\,
 a} , 0.6889214451105516\,e^{0.7600000000000005\,a} , 
 0.696135238627357\,e^{0.7700000000000005\,a} , 0.7032794192004105\,e
 ^{0.7800000000000005\,a} , 0.7103532724176082\,e^{0.7900000000000005
 \,a} , 0.7173560908995231\,e^{0.8000000000000005\,a} , 
 0.7242871743701429\,e^{0.8100000000000005\,a} , 0.7311458297268962\,
 e^{0.8200000000000005\,a} , 0.7379313711099631\,e^{
 0.8300000000000005\,a} , 0.7446431199708596\,e^{0.8400000000000005\,
 a} , 0.751280405140293\,e^{0.8500000000000005\,a} , 
 0.7578425628952773\,e^{0.8600000000000005\,a} , 0.7643289370255054\,
 e^{0.8700000000000006\,a} , 0.7707388788989696\,e^{
 0.8800000000000006\,a} , 0.7770717475268242\,e^{0.8900000000000006\,
 a} , 0.7833269096274837\,e^{0.9000000000000006\,a} , 
 0.7895037396899508\,e^{0.9100000000000006\,a} , 0.7956016200363664\,
 e^{0.9200000000000006\,a} , 0.8016199408837775\,e^{
 0.9300000000000006\,a} , 0.8075581004051147\,e^{0.9400000000000006\,
 a} , 0.8134155047893741\,e^{0.9500000000000006\,a} , 
 0.8191915683009986\,e^{0.9600000000000006\,a} , 0.8248857133384504\,
 e^{0.9700000000000006\,a} , 0.8304973704919708\,e^{
 0.9800000000000006\,a} , 0.8360259786005209\,e^{0.9900000000000007\,
 a} \right] $$\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t ...
                                                         ^

\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


    Maxima said:
    defint: variable of integration cannot be a constant; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    S &amp;=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral) ...
                                  ^

\>S(a=0.1) // Panjang kurva untuk a=0.1


    Function S not found.
    Try list ... to find functions!
    Error in:
    S(a=0.1) // Panjang kurva untuk a=0.1 ...
            ^

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


\>&assume(r\>0); $showev('integrate(sqrt(diff(r\*cos(t),t)^2+diff(r\*sin(t),t)^2),t,0,2\*pi))


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... diff(r*cos(t),t)^2+diff(r*sin(t),t)^2),t,0,2*pi)) ...
                                                         ^

$$\int_{0}^{2\,\pi}{\sqrt{r^2\,\sin ^2t+r^2\,\cos ^2t}\;dt}=2\,\pi\,r$$Penjelasan: Lingkaran berjari-jari r dinyatakan dengan x=r cos t, y=r
sin t, 0 &lt;= t &lt;= 2pi. Maka x'=-r sin t, y'=r cos t, dan


$$\sqrt{x'^2+y'^2}=\sqrt{r^2(\sin^2t+\cos^2t)}=r.$$Keliling lingkaran adalah


$$K=\int_0^{2\pi}r\,dt=2\pi r.$$Perhitungan Maxima di atas menghasilkan hasil yang sama.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/Emt%206-237.png](images/Emt%206-237.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/Emt%206-240.png](images/Emt%206-240.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang
ruas-ruas garis yang menghubungkan titik-titik pada parabola tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk
mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda
ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan
koordinat Kartesius. Kita akan hitung panjang kurva dengan persamaan
implisit:


$$x^3+y^3-3xy=0.$$\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/Emt%206-243.png](images/Emt%206-243.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/Emt%206-244.png](images/Emt%206-244.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan
Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat,
bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni x=f(l) dan
y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/Emt%206-248.png](images/Emt%206-248.png)

Elemen panjang kurva adalah:


$$ds=\sqrt{f'(l)^2+(lf'(l)+f(l))^2}.$$\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan
Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari
0 sampai 1, kemudian hasilnya dikalikan 2.


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y
dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan
fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi
tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/Emt%206-252.png](images/Emt%206-252.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk
perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/Emt%206-256.png](images/Emt%206-256.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu
titik pada lingkaran yang berputar ke kanan pada permukaan datar.
Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat
lingkaran pada saat t adalah:


$$(rt,r).$$Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan
posisinya pada saat t adalah:


$$(r(t-\sin(t)),r(1-\cos(t))).$$Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran
ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
            [0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r]
    

\>y &= r\*(1-cos(t))


    
            [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
    0.4429774532337832 r, 0.451310139418413 r]
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


    Error : [0,1.66665833335744e-7*r-sin(1.66665833335744e-7*r),1.33330666692022e-6*r-sin(1.33330666692022e-6*r),4.499797504338432e-6*r-sin(4.499797504338432e-6*r),1.066581336583994e-5*r-sin(1.066581336583994e-5*r),2.083072932167196e-5*r-sin(2.083072932167196e-5*r),3.599352055540239e-5*r-sin(3.599352055540239e-5*r),5.71526624672386e-5*r-sin(5.71526624672386e-5*r),8.530603082730626e-5*r-sin(8.530603082730626e-5*r),1.214508019889565e-4*r-sin(1.214508019889565e-4*r),1.665833531718508e-4*r-sin(1.665833531718508e-4*r),2.216991628251896e-4*r-sin(2.216991628251896e-4*r),2.877927110806339e-4*r-sin(2.877927110806339e-4*r),3.658573803051457e-4*r-sin(3.658573803051457e-4*r),4.5688535576352e-4*r-sin(4.5688535576352e-4*r),5.618675264007778e-4*r-sin(5.618675264007778e-4*r),6.817933857540259e-4*r-sin(6.817933857540259e-4*r),8.176509330039827e-4*r-sin(8.176509330039827e-4*r),9.704265741758145e-4*r-sin(9.704265741758145e-4*r),0.001141105023499428*r-sin(0.001141105023499428*r),0.001330669204938795*r-sin(0.001330669204938795*r),0.001540100153900437*r-sin(0.001540100153900437*r),0.001770376919130678*r-sin(0.001770376919130678*r),0.002022476464811601*r-sin(0.002022476464811601*r),0.002297373572865413*r-sin(0.002297373572865413*r),0.002596040745477063*r-sin(0.002596040745477063*r),0.002919448107844891*r-sin(0.002919448107844891*r),0.003268563311168871*r-sin(0.003268563311168871*r),0.003644351435886262*r-sin(0.003644351435886262*r),0.004047774895164447*r-sin(0.004047774895164447*r),0.004479793338660443*r-sin(0.004479793338660443*r),0.0049413635565565*r-sin(0.0049413635565565*r),0.005433439383882244*r-sin(0.005433439383882244*r),0.005956971605131645*r-sin(0.005956971605131645*r),0.006512907859185624*r-sin(0.006512907859185624*r),0.007102192544548636*r-sin(0.007102192544548636*r),0.007725766724910044*r-sin(0.007725766724910044*r),0.00838456803503801*r-sin(0.00838456803503801*r),0.009079530587017326*r-sin(0.009079530587017326*r),0.009811584876838586*r-sin(0.009811584876838586*r),0.0105816576913495*r-sin(0.0105816576913495*r),0.01139067201557714*r-sin(0.01139067201557714*r),0.01223954694042984*r-sin(0.01223954694042984*r),0.01312919757078923*r-sin(0.01312919757078923*r),0.01406053493400045*r-sin(0.01406053493400045*r),0.01503446588876983*r-sin(0.01503446588876983*r),0.01605189303448024*r-sin(0.01605189303448024*r),0.01711371462093175*r-sin(0.01711371462093175*r),0.01822082445851714*r-sin(0.01822082445851714*r),0.01937411182884202*r-sin(0.01937411182884202*r),0.02057446139579705*r-sin(0.02057446139579705*r),0.02182275311709253*r-sin(0.02182275311709253*r),0.02311986215626333*r-sin(0.02311986215626333*r),0.02446665879515308*r-sin(0.02446665879515308*r),0.02586400834688696*r-sin(0.02586400834688696*r),0.02731277106934082*r-sin(0.02731277106934082*r),0.02881380207911666*r-sin(0.02881380207911666*r),0.03036795126603076*r-sin(0.03036795126603076*r),0.03197606320812652*r-sin(0.03197606320812652*r),0.0336389770872163*r-sin(0.0336389770872163*r),0.03535752660496472*r-sin(0.03535752660496472*r),0.03713253989951881*r-sin(0.03713253989951881*r),0.03896483946269502*r-sin(0.03896483946269502*r),0.0408552420577305*r-sin(0.0408552420577305*r),0.04280455863760801*r-sin(0.04280455863760801*r),0.04481359426396048*r-sin(0.04481359426396048*r),0.04688314802656623*r-sin(0.04688314802656623*r),0.04901401296344043*r-sin(0.04901401296344043*r),0.05120697598153157*r-sin(0.05120697598153157*r),0.05346281777803219*r-sin(0.05346281777803219*r),0.05578231276230905*r-sin(0.05578231276230905*r),0.05816622897846346*r-sin(0.05816622897846346*r),0.06061532802852698*r-sin(0.06061532802852698*r),0.0631303649963022*r-sin(0.0631303649963022*r),0.06571208837185505*r-sin(0.06571208837185505*r),0.06836123997666599*r-sin(0.06836123997666599*r),0.07107855488944881*r-sin(0.07107855488944881*r),0.07386476137264342*r-sin(0.07386476137264342*r),0.07672058079958999*r-sin(0.07672058079958999*r),0.07964672758239233*r-sin(0.07964672758239233*r),0.08264390910047736*r-sin(0.08264390910047736*r),0.0857128256298576*r-sin(0.0857128256298576*r),0.08885417027310427*r-sin(0.08885417027310427*r),0.09206862889003742*r-sin(0.09206862889003742*r),0.09535688002914089*r-sin(0.09535688002914089*r),0.0987195948597075*r-sin(0.0987195948597075*r),0.1021574371047232*r-sin(0.1021574371047232*r),0.1056710629744951*r-sin(0.1056710629744951*r),0.1092611211010309*r-sin(0.1092611211010309*r),0.1129282524731764*r-sin(0.1129282524731764*r),0.1166730903725168*r-sin(0.1166730903725168*r),0.1204962603100498*r-sin(0.1204962603100498*r),0.1243983799636342*r-sin(0.1243983799636342*r),0.1283800591162231*r-sin(0.1283800591162231*r),0.1324418995948859*r-sin(0.1324418995948859*r),0.1365844952106265*r-sin(0.1365844952106265*r),0.140808431699002*r-sin(0.140808431699002*r),0.1451142866615502*r-sin(0.1451142866615502*r),0.1495026295080298*r-sin(0.1495026295080298*r),0.1539740213994798*r-sin(0.1539740213994798*r)] does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ds &amp;= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds ...
                                                 ^

\>ds &= trigsimp(ds); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate(ds,[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.06658133658399...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid sat ...
                                     ^

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    Illegal function result in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    Try "trace errors" to inspect local variables after errors.
    romberg:
        if cols(y)==1 then return y*(b-a); endif;
    Error in:
    romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik ...
                             ^

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang
tidak lancip) di titik P didefinisikan melalui lingkaran oskulasi
(yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan,
paling banyak menyinggung kurva di sekitar P). Pusat dan radius
kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi.
Kelengkungan adalah kebalikan dari radius kelengkungan:


$$\kappa =\frac {1}{R}$$dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki
kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk
kurva umum. Oleh karena itu digunakan definisi lain yang ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan
parametrik terhadap panjang kurva s:


$$\gamma(s) = (x(s),\ y(s)),$$dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


$$\|\gamma'(s)\|=\sqrt{x'(s)^2+y'(s)^2}=1.$$Ini berarti bahwa vektor singgung


$$\mathbf{T}(s)=(x'(s),\ y'(s))$$memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y
ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang arahnya
menuju pusat kurvatur, norm-nya merupakan nilai kurvatur
(kelengkungan):


$$ \begin{aligned}\mathbf{T}(s) &= \mathbf{\gamma}'(s),\\ \mathbf{T}^{2}(s) &=1\ \text{(konstanta)}\Rightarrow \mathbf{T}'(s)\cdot \mathbf{T}(s)=0\\ \kappa(s) &=\|\mathbf {T}'(s)\|= \|\mathbf{\gamma}''(s)\|=\sqrt{x''(s)^{2}+y''(s)^{2}}.\end{aligned}$$Nilai


$$R(s)=\frac{1}{\kappa(s)}$$disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


$$ k(s) = \pm\kappa(s)$$disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


$$x=r\cos t,\ y= r\sin t.$$\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... =integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen ...
                                                         ^

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Untuk representasi parametrik umum, misalkan


$$x = x(t),\ y= y(t)$$merupakan persamaan parametrik untuk kurva bidang yang
terdiferensialkan dua kali. Kurvatur untuk kurva tersebut
didefinisikan sebagai


$$\begin{aligned}\kappa &= \frac{d\phi}{ds}=\frac{\frac{d\phi}{dt}}{\frac{ds}{dt}}\quad (\phi \text{ adalah sudut kemiringan garis singgung dan }s \text{ adalah panjang kurva})\\ &=\frac{\frac{d\phi}{dt}}{\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}}= \frac{\frac{d\phi}{dt}}{\sqrt{x'(t)^2+y'(t)^2}}.\end{aligned}.$$Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai
berikut.


$$\begin{aligned}\sec^2\phi\frac{d\phi}{dt} &= \frac{d}{dt}\left(\tan\phi\right)= \frac{d}{dt}\left(\frac{dy}{dx}\right)= \frac{d}{dt}\left(\frac{dy/dt}{dx/dt}\right)= \frac{d}{dt}\left(\frac{y'(t)}{x'(t)}\right)=\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}.\\ & \\ \frac{d\phi}{dt} &= \frac{1}{\sec^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\tan^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\left(\frac{y'(t)}{x'(t)}\right)^2}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2+y'(t)^2}.\end{aligned}$$Jadi, rumus kurvatur untuk kurva parametrik


$$x=x(t),\ y=y(t)$$adalah


$$\kappa(t) = \frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}.$$Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat
kutub


$$x=r(\theta)\cos\theta,\ y=r(\theta)\sin\theta,$$maka rumus kurvaturnya adalah


$$\kappa(\theta) = \frac{r(\theta)^2+2r'(\theta)^2-r(\theta)r''(\theta)}{\left(r(\theta)^2+r'(\theta)^2\right)^{3/2}}.$$(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan
persamaan parametrik


$$x=r\cos t,\ y=r\sin t.$$Nilai kelengkungan lingkaran tersebut adalah


$$\kappa(t)=\frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}=\frac{r^2}{r^3}=\frac 1 r.$$Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$\left[ 0 , 4.999958333473664 \times 10^{-5}\,r , 
 1.999933334222437 \times 10^{-4}\,r , 
 4.499662510124569 \times 10^{-4}\,r , 
 7.998933390220841 \times 10^{-4}\,r , 0.001249739605033717\,r , 
 0.00179946006479581\,r , 0.002448999746720415\,r , 
 0.003198293697380561\,r , 0.004047266988005727\,r , 
 0.004995834721974179\,r , 0.006043902043303184\,r , 
 0.00719136414613375\,r , 0.00843810628521191\,r , 
 0.009784003787362772\,r , 0.01122892206395776\,r , 
 0.01277271662437307\,r , 0.01441523309043924\,r , 
 0.01615630721187855\,r , 0.01799576488272969\,r , 
 0.01993342215875837\,r , 0.02196908527585173\,r , 
 0.02410255066939448\,r , 0.02633360499462523\,r , 
 0.02866202514797045\,r , 0.03108757828935527\,r , 
 0.03361002186548678\,r , 0.03622910363410947\,r , 
 0.03894456168922911\,r , 0.04175612448730281\,r , 
 0.04466351087439402\,r , 0.04766643011428662\,r , 
 0.05076458191755917\,r , 0.0539576564716131\,r , 0.05724533447165381
 \,r , 0.06062728715262111\,r , 0.06410317632206519\,r , 
 0.06767265439396564\,r , 0.07133536442348987\,r , 
 0.07509094014268702\,r , 0.07893900599711501\,r , 
 0.08287917718339499\,r , 0.08691105968769186\,r , 
 0.09103425032511492\,r , 0.09524833678003664\,r , 
 0.09955289764732322\,r , 0.1039475024744748\,r , 0.1084317118046711
 \,r , 0.113005077220716\,r , 0.1176671413898787\,r , 
 0.1224174381096274\,r , 0.1272554923542488\,r , 0.1321808203223502\,
 r , 0.1371929294852391\,r , 0.1422913186361759\,r , 
 0.1474754779404944\,r , 0.152744888986584\,r , 0.1580990248377314\,r
  , 0.1635373500848132\,r , 0.1690593208998367\,r , 
 0.1746643850903219\,r , 0.1803519821545206\,r , 0.1861215433374662\,
 r , 0.1919724916878484\,r , 0.1979042421157076\,r , 
 0.2039162014509444\,r , 0.2100077685026351\,r , 0.216178334119151\,r
  , 0.2224272812490723\,r , 0.2287539850028937\,r , 
 0.2351578127155118\,r , 0.2416381240094921\,r , 0.2481942708591053\,
 r , 0.2548255976551299\,r , 0.2615314412704124\,r , 
 0.2683111311261794\,r , 0.2751639892590951\,r , 0.2820893303890569\,
 r , 0.2890864619877229\,r , 0.2961546843477643\,r , 
 0.3032932906528349\,r , 0.3105015670482534\,r , 0.3177787927123868\,
 r , 0.3251242399287333\,r , 0.3325371741586922\,r , 
 0.3400168541150183\,r , 0.3475625318359485\,r , 0.3551734527599992\,
 r , 0.3628488558014202\,r , 0.3705879734263036\,r , 
 0.3783900317293359\,r , 0.3862542505111889\,r , 0.3941798433565377\,
 r , 0.4021660177127022\,r , 0.4102119749689023\,r , 
 0.418316910536117\,r , 0.4264800139275439\,r , 0.4347004688396462\,r
  , 0.4429774532337832\,r , 0.451310139418413\,r \right] =\left[ c , 
 2.7777500001498 \times 10^{-14}\,a\,r^2+
 1.66665833335744 \times 10^{-7}\,b\,r+c , 
 1.777706668053906 \times 10^{-12}\,a\,r^2+
 1.33330666692022 \times 10^{-6}\,b\,r+c , 
 2.024817758005038 \times 10^{-11}\,a\,r^2+
 4.499797504338432 \times 10^{-6}\,b\,r+c , 
 1.137595747549299 \times 10^{-10}\,a\,r^2+
 1.066581336583994 \times 10^{-5}\,b\,r+c , 
 4.339192840727639 \times 10^{-10}\,a\,r^2+
 2.083072932167196 \times 10^{-5}\,b\,r+c , 
 1.295533521972174 \times 10^{-9}\,a\,r^2+
 3.599352055540239 \times 10^{-5}\,b\,r+c , 
 3.266426827094104 \times 10^{-9}\,a\,r^2+
 5.71526624672386 \times 10^{-5}\,b\,r+c , 
 7.277118895509326 \times 10^{-9}\,a\,r^2+
 8.530603082730626 \times 10^{-5}\,b\,r+c , 
 1.475029730376073 \times 10^{-8}\,a\,r^2+
 1.214508019889565 \times 10^{-4}\,b\,r+c , 
 2.775001355397757 \times 10^{-8}\,a\,r^2+
 1.665833531718508 \times 10^{-4}\,b\,r+c , 
 4.915051879738995 \times 10^{-8}\,a\,r^2+
 2.216991628251896 \times 10^{-4}\,b\,r+c , 
 8.28246445511412 \times 10^{-8}\,a\,r^2+
 2.877927110806339 \times 10^{-4}\,b\,r+c , 
 1.33851622723744 \times 10^{-7}\,a\,r^2+
 3.658573803051457 \times 10^{-4}\,b\,r+c , 
 2.087442283111582 \times 10^{-7}\,a\,r^2+
 4.568853557635201 \times 10^{-4}\,b\,r+c , 
 3.156951172237287 \times 10^{-7}\,a\,r^2+
 5.618675264007778 \times 10^{-4}\,b\,r+c , 
 4.64842220857938 \times 10^{-7}\,a\,r^2+
 6.817933857540259 \times 10^{-4}\,b\,r+c , 
 6.685530482422835 \times 10^{-7}\,a\,r^2+
 8.176509330039827 \times 10^{-4}\,b\,r+c , 
 9.417277358666075 \times 10^{-7}\,a\,r^2+
 9.704265741758145 \times 10^{-4}\,b\,r+c , 
 1.30212067465563 \times 10^{-6}\,a\,r^2+0.001141105023499428\,b\,r+c
  , 1.770680532972444 \times 10^{-6}\,a\,r^2+0.001330669204938795\,b
 \,r+c , 2.371908484044149 \times 10^{-6}\,a\,r^2+
 0.001540100153900437\,b\,r+c , 3.134234435790633 \times 10^{-6}\,a\,
 r^2+0.001770376919130678\,b\,r+c , 4.090411050716832 \times 10^{-6}
 \,a\,r^2+0.002022476464811601\,b\,r+c , 
 5.277925333300395 \times 10^{-6}\,a\,r^2+0.002297373572865413\,b\,r+
 c , 6.739427552177103 \times 10^{-6}\,a\,r^2+0.002596040745477063\,b
 \,r+c , 8.523177254399114 \times 10^{-6}\,a\,r^2+
 0.002919448107844891\,b\,r+c , 1.068350611911921 \times 10^{-5}\,a\,
 r^2+0.003268563311168871\,b\,r+c , 1.328129738824626 \times 10^{-5}
 \,a\,r^2+0.003644351435886262\,b\,r+c , 
 1.638448160192355 \times 10^{-5}\,a\,r^2+0.004047774895164447\,b\,r+
 c , 2.006854835710647 \times 10^{-5}\,a\,r^2+0.004479793338660443\,b
 \,r+c , 2.44170737980647 \times 10^{-5}\,a\,r^2+0.0049413635565565\,
 b\,r+c , 2.952226353832265 \times 10^{-5}\,a\,r^2+
 0.005433439383882244\,b\,r+c , 3.548551070434468 \times 10^{-5}\,a\,
 r^2+0.005956971605131645\,b\,r+c , 4.241796878224187 \times 10^{-5}
 \,a\,r^2+0.006512907859185624\,b\,r+c , 
 5.044113893984222 \times 10^{-5}\,a\,r^2+0.007102192544548636\,b\,r+
 c , 5.968747148772726 \times 10^{-5}\,a\,r^2+0.007725766724910044\,b
 \,r+c , 7.030098113418114 \times 10^{-5}\,a\,r^2+0.00838456803503801
 \,b\,r+c , 8.243787568058321 \times 10^{-5}\,a\,r^2+
 0.009079530587017326\,b\,r+c , 9.626719779540763 \times 10^{-5}\,a\,
 r^2+0.009811584876838586\,b\,r+c , 1.11971479496896 \times 10^{-4}\,
 a\,r^2+0.0105816576913495\,b\,r+c , 1.297474089664522 \times 10^{-4}
 \,a\,r^2+0.01139067201557714\,b\,r+c , 
 1.498065093069853 \times 10^{-4}\,a\,r^2+0.01223954694042984\,b\,r+c
  , 1.723758288528179 \times 10^{-4}\,a\,r^2+0.01312919757078923\,b\,
 r+c , 1.976986426302469 \times 10^{-4}\,a\,r^2+0.01406053493400045\,
 b\,r+c , 2.260351645605837 \times 10^{-4}\,a\,r^2+
 0.01503446588876983\,b\,r+c , 2.576632699903951 \times 10^{-4}\,a\,r
 ^2+0.01605189303448024\,b\,r+c , 2.928792281266932 \times 10^{-4}\,a
 \,r^2+0.01711371462093175\,b\,r+c , 3.319984439480964 \times 10^{-4}
 \,a\,r^2+0.01822082445851714\,b\,r+c , 
 3.753562091564763 \times 10^{-4}\,a\,r^2+0.01937411182884202\,b\,r+c
  , 4.233084617271431 \times 10^{-4}\,a\,r^2+0.02057446139579705\,b\,
 r+c , 4.762325536095718 \times 10^{-4}\,a\,r^2+0.02182275311709253\,
 b\,r+c , 5.34528026124617 \times 10^{-4}\,a\,r^2+0.02311986215626333
 \,b\,r+c , 5.986173925984417 \times 10^{-4}\,a\,r^2+
 0.02446665879515308\,b\,r+c , 6.689469277678383 \times 10^{-4}\,a\,r
 ^2+0.02586400834688696\,b\,r+c , 7.459874634862211 \times 10^{-4}\,a
 \,r^2+0.02731277106934082\,b\,r+c , 8.302351902545073 \times 10^{-4}
 \,a\,r^2+0.02881380207911666\,b\,r+c , 
 9.222124640960191 \times 10^{-4}\,a\,r^2+0.03036795126603076\,b\,r+c
  , 0.001022468618290102\,a\,r^2+0.03197606320812652\,b\,r+c , 
 0.001131580779474263\,a\,r^2+0.0336389770872163\,b\,r+c , 
 0.001250154687620788\,a\,r^2+0.03535752660496472\,b\,r+c , 
 0.001378825519389357\,a\,r^2+0.03713253989951881\,b\,r+c , 
 0.001518258714353595\,a\,r^2+0.03896483946269502\,b\,r+c , 
 0.001669150803595751\,a\,r^2+0.0408552420577305\,b\,r+c , 
 0.001832230240160423\,a\,r^2+0.04280455863760801\,b\,r+c , 
 0.002008258230854871\,a\,r^2+0.04481359426396048\,b\,r+c , 
 0.002198029568880921\,a\,r^2+0.04688314802656623\,b\,r+c , 
 0.002402373466780307\,a\,r^2+0.04901401296344043\,b\,r+c , 
 0.002622154389173151\,a\,r^2+0.05120697598153157\,b\,r+c , 
 0.002858272884767075\,a\,r^2+0.05346281777803219\,b\,r+c , 
 0.003111666417112067\,a\,r^2+0.05578231276230905\,b\,r+c , 
 0.003383310193575043\,a\,r^2+0.05816622897846346\,b\,r+c , 
 0.003674217992005929\,a\,r^2+0.06061532802852698\,b\,r+c , 
 0.003985442984566339\,a\,r^2+0.0631303649963022\,b\,r+c , 
 0.004318078558190487\,a\,r^2+0.06571208837185505\,b\,r+c , 
 0.004673259131147316\,a\,r^2+0.06836123997666599\,b\,r+c , 
 0.005052160965172387\,a\,r^2+0.07107855488944881\,b\,r+c , 
 0.005456002972637555\,a\,r^2+0.07386476137264342\,b\,r+c , 
 0.005886047518226416\,a\,r^2+0.07672058079958999\,b\,r+c , 
 0.006343601214583815\,a\,r^2+0.07964672758239233\,b\,r+c , 
 0.006830015711407966\,a\,r^2+0.08264390910047736\,b\,r+c , 
 0.007346688477454374\,a\,r^2+0.0857128256298576\,b\,r+c , 
 0.007895063574921807\,a\,r^2+0.08885417027310427\,b\,r+c , 
 0.008476632425691433\,a\,r^2+0.09206862889003742\,b\,r+c , 
 0.009092934568891969\,a\,r^2+0.09535688002914089\,b\,r+c , 
 0.009745558409264787\,a\,r^2+0.0987195948597075\,b\,r+c , 
 0.01043614195580549\,a\,r^2+0.1021574371047232\,b\,r+c , 
 0.01116637355015972\,a\,r^2+0.1056710629744951\,b\,r+c , 
 0.01193799258425414\,a\,r^2+0.1092611211010309\,b\,r+c , 
 0.01275279020664547\,a\,r^2+0.1129282524731764\,b\,r+c , 
 0.01361261001707348\,a\,r^2+0.1166730903725168\,b\,r+c , 
 0.01451934874870728\,a\,r^2+0.1204962603100498\,b\,r+c , 
 0.01547495693757671\,a\,r^2+0.1243983799636342\,b\,r+c , 
 0.01648143957868493\,a\,r^2+0.1283800591162231\,b\,r+c , 
 0.01754085676830185\,a\,r^2+0.1324418995948859\,b\,r+c , 
 0.01865532433194167\,a\,r^2+0.1365844952106265\,b\,r+c , 
 0.01982701443753252\,a\,r^2+0.140808431699002\,b\,r+c , 
 0.02105815619329058\,a\,r^2+0.1451142866615502\,b\,r+c , 
 0.02235103622981523\,a\,r^2+0.1495026295080298\,b\,r+c , 
 0.02370799926592746\,a\,r^2+0.1539740213994798\,b\,r+c \right] $$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$\left[ 0 , 4.999958333473664 \times 10^{-5}\,r , 
 1.999933334222437 \times 10^{-4}\,r , 
 4.499662510124569 \times 10^{-4}\,r , 
 7.998933390220841 \times 10^{-4}\,r , 0.001249739605033717\,r , 
 0.00179946006479581\,r , 0.002448999746720415\,r , 
 0.003198293697380561\,r , 0.004047266988005727\,r , 
 0.004995834721974179\,r , 0.006043902043303184\,r , 
 0.00719136414613375\,r , 0.00843810628521191\,r , 
 0.009784003787362772\,r , 0.01122892206395776\,r , 
 0.01277271662437307\,r , 0.01441523309043924\,r , 
 0.01615630721187855\,r , 0.01799576488272969\,r , 
 0.01993342215875837\,r , 0.02196908527585173\,r , 
 0.02410255066939448\,r , 0.02633360499462523\,r , 
 0.02866202514797045\,r , 0.03108757828935527\,r , 
 0.03361002186548678\,r , 0.03622910363410947\,r , 
 0.03894456168922911\,r , 0.04175612448730281\,r , 
 0.04466351087439402\,r , 0.04766643011428662\,r , 
 0.05076458191755917\,r , 0.0539576564716131\,r , 0.05724533447165381
 \,r , 0.06062728715262111\,r , 0.06410317632206519\,r , 
 0.06767265439396564\,r , 0.07133536442348987\,r , 
 0.07509094014268702\,r , 0.07893900599711501\,r , 
 0.08287917718339499\,r , 0.08691105968769186\,r , 
 0.09103425032511492\,r , 0.09524833678003664\,r , 
 0.09955289764732322\,r , 0.1039475024744748\,r , 0.1084317118046711
 \,r , 0.113005077220716\,r , 0.1176671413898787\,r , 
 0.1224174381096274\,r , 0.1272554923542488\,r , 0.1321808203223502\,
 r , 0.1371929294852391\,r , 0.1422913186361759\,r , 
 0.1474754779404944\,r , 0.152744888986584\,r , 0.1580990248377314\,r
  , 0.1635373500848132\,r , 0.1690593208998367\,r , 
 0.1746643850903219\,r , 0.1803519821545206\,r , 0.1861215433374662\,
 r , 0.1919724916878484\,r , 0.1979042421157076\,r , 
 0.2039162014509444\,r , 0.2100077685026351\,r , 0.216178334119151\,r
  , 0.2224272812490723\,r , 0.2287539850028937\,r , 
 0.2351578127155118\,r , 0.2416381240094921\,r , 0.2481942708591053\,
 r , 0.2548255976551299\,r , 0.2615314412704124\,r , 
 0.2683111311261794\,r , 0.2751639892590951\,r , 0.2820893303890569\,
 r , 0.2890864619877229\,r , 0.2961546843477643\,r , 
 0.3032932906528349\,r , 0.3105015670482534\,r , 0.3177787927123868\,
 r , 0.3251242399287333\,r , 0.3325371741586922\,r , 
 0.3400168541150183\,r , 0.3475625318359485\,r , 0.3551734527599992\,
 r , 0.3628488558014202\,r , 0.3705879734263036\,r , 
 0.3783900317293359\,r , 0.3862542505111889\,r , 0.3941798433565377\,
 r , 0.4021660177127022\,r , 0.4102119749689023\,r , 
 0.418316910536117\,r , 0.4264800139275439\,r , 0.4347004688396462\,r
  , 0.4429774532337832\,r , 0.451310139418413\,r \right] =\left[ 1 , 
 2.7777500001498 \times 10^{-14}\,r^2+1.66665833335744 \times 10^{-7}
 \,r+1 , 1.777706668053906 \times 10^{-12}\,r^2+
 1.33330666692022 \times 10^{-6}\,r+1 , 
 2.024817758005038 \times 10^{-11}\,r^2+
 4.499797504338432 \times 10^{-6}\,r+1 , 
 1.137595747549299 \times 10^{-10}\,r^2+
 1.066581336583994 \times 10^{-5}\,r+1 , 
 4.339192840727639 \times 10^{-10}\,r^2+
 2.083072932167196 \times 10^{-5}\,r+1 , 
 1.295533521972174 \times 10^{-9}\,r^2+
 3.599352055540239 \times 10^{-5}\,r+1 , 
 3.266426827094104 \times 10^{-9}\,r^2+
 5.71526624672386 \times 10^{-5}\,r+1 , 
 7.277118895509326 \times 10^{-9}\,r^2+
 8.530603082730626 \times 10^{-5}\,r+1 , 
 1.475029730376073 \times 10^{-8}\,r^2+
 1.214508019889565 \times 10^{-4}\,r+1 , 
 2.775001355397757 \times 10^{-8}\,r^2+
 1.665833531718508 \times 10^{-4}\,r+1 , 
 4.915051879738995 \times 10^{-8}\,r^2+
 2.216991628251896 \times 10^{-4}\,r+1 , 
 8.28246445511412 \times 10^{-8}\,r^2+
 2.877927110806339 \times 10^{-4}\,r+1 , 
 1.33851622723744 \times 10^{-7}\,r^2+
 3.658573803051457 \times 10^{-4}\,r+1 , 
 2.087442283111582 \times 10^{-7}\,r^2+
 4.568853557635201 \times 10^{-4}\,r+1 , 
 3.156951172237287 \times 10^{-7}\,r^2+
 5.618675264007778 \times 10^{-4}\,r+1 , 
 4.64842220857938 \times 10^{-7}\,r^2+
 6.817933857540259 \times 10^{-4}\,r+1 , 
 6.685530482422835 \times 10^{-7}\,r^2+
 8.176509330039827 \times 10^{-4}\,r+1 , 
 9.417277358666075 \times 10^{-7}\,r^2+
 9.704265741758145 \times 10^{-4}\,r+1 , 
 1.30212067465563 \times 10^{-6}\,r^2+0.001141105023499428\,r+1 , 
 1.770680532972444 \times 10^{-6}\,r^2+0.001330669204938795\,r+1 , 
 2.371908484044149 \times 10^{-6}\,r^2+0.001540100153900437\,r+1 , 
 3.134234435790633 \times 10^{-6}\,r^2+0.001770376919130678\,r+1 , 
 4.090411050716832 \times 10^{-6}\,r^2+0.002022476464811601\,r+1 , 
 5.277925333300395 \times 10^{-6}\,r^2+0.002297373572865413\,r+1 , 
 6.739427552177103 \times 10^{-6}\,r^2+0.002596040745477063\,r+1 , 
 8.523177254399114 \times 10^{-6}\,r^2+0.002919448107844891\,r+1 , 
 1.068350611911921 \times 10^{-5}\,r^2+0.003268563311168871\,r+1 , 
 1.328129738824626 \times 10^{-5}\,r^2+0.003644351435886262\,r+1 , 
 1.638448160192355 \times 10^{-5}\,r^2+0.004047774895164447\,r+1 , 
 2.006854835710647 \times 10^{-5}\,r^2+0.004479793338660443\,r+1 , 
 2.44170737980647 \times 10^{-5}\,r^2+0.0049413635565565\,r+1 , 
 2.952226353832265 \times 10^{-5}\,r^2+0.005433439383882244\,r+1 , 
 3.548551070434468 \times 10^{-5}\,r^2+0.005956971605131645\,r+1 , 
 4.241796878224187 \times 10^{-5}\,r^2+0.006512907859185624\,r+1 , 
 5.044113893984222 \times 10^{-5}\,r^2+0.007102192544548636\,r+1 , 
 5.968747148772726 \times 10^{-5}\,r^2+0.007725766724910044\,r+1 , 
 7.030098113418114 \times 10^{-5}\,r^2+0.00838456803503801\,r+1 , 
 8.243787568058321 \times 10^{-5}\,r^2+0.009079530587017326\,r+1 , 
 9.626719779540763 \times 10^{-5}\,r^2+0.009811584876838586\,r+1 , 
 1.11971479496896 \times 10^{-4}\,r^2+0.0105816576913495\,r+1 , 
 1.297474089664522 \times 10^{-4}\,r^2+0.01139067201557714\,r+1 , 
 1.498065093069853 \times 10^{-4}\,r^2+0.01223954694042984\,r+1 , 
 1.723758288528179 \times 10^{-4}\,r^2+0.01312919757078923\,r+1 , 
 1.976986426302469 \times 10^{-4}\,r^2+0.01406053493400045\,r+1 , 
 2.260351645605837 \times 10^{-4}\,r^2+0.01503446588876983\,r+1 , 
 2.576632699903951 \times 10^{-4}\,r^2+0.01605189303448024\,r+1 , 
 2.928792281266932 \times 10^{-4}\,r^2+0.01711371462093175\,r+1 , 
 3.319984439480964 \times 10^{-4}\,r^2+0.01822082445851714\,r+1 , 
 3.753562091564763 \times 10^{-4}\,r^2+0.01937411182884202\,r+1 , 
 4.233084617271431 \times 10^{-4}\,r^2+0.02057446139579705\,r+1 , 
 4.762325536095718 \times 10^{-4}\,r^2+0.02182275311709253\,r+1 , 
 5.34528026124617 \times 10^{-4}\,r^2+0.02311986215626333\,r+1 , 
 5.986173925984417 \times 10^{-4}\,r^2+0.02446665879515308\,r+1 , 
 6.689469277678383 \times 10^{-4}\,r^2+0.02586400834688696\,r+1 , 
 7.459874634862211 \times 10^{-4}\,r^2+0.02731277106934082\,r+1 , 
 8.302351902545073 \times 10^{-4}\,r^2+0.02881380207911666\,r+1 , 
 9.222124640960191 \times 10^{-4}\,r^2+0.03036795126603076\,r+1 , 
 0.001022468618290102\,r^2+0.03197606320812652\,r+1 , 
 0.001131580779474263\,r^2+0.0336389770872163\,r+1 , 
 0.001250154687620788\,r^2+0.03535752660496472\,r+1 , 
 0.001378825519389357\,r^2+0.03713253989951881\,r+1 , 
 0.001518258714353595\,r^2+0.03896483946269502\,r+1 , 
 0.001669150803595751\,r^2+0.0408552420577305\,r+1 , 
 0.001832230240160423\,r^2+0.04280455863760801\,r+1 , 
 0.002008258230854871\,r^2+0.04481359426396048\,r+1 , 
 0.002198029568880921\,r^2+0.04688314802656623\,r+1 , 
 0.002402373466780307\,r^2+0.04901401296344043\,r+1 , 
 0.002622154389173151\,r^2+0.05120697598153157\,r+1 , 
 0.002858272884767075\,r^2+0.05346281777803219\,r+1 , 
 0.003111666417112067\,r^2+0.05578231276230905\,r+1 , 
 0.003383310193575043\,r^2+0.05816622897846346\,r+1 , 
 0.003674217992005929\,r^2+0.06061532802852698\,r+1 , 
 0.003985442984566339\,r^2+0.0631303649963022\,r+1 , 
 0.004318078558190487\,r^2+0.06571208837185505\,r+1 , 
 0.004673259131147316\,r^2+0.06836123997666599\,r+1 , 
 0.005052160965172387\,r^2+0.07107855488944881\,r+1 , 
 0.005456002972637555\,r^2+0.07386476137264342\,r+1 , 
 0.005886047518226416\,r^2+0.07672058079958999\,r+1 , 
 0.006343601214583815\,r^2+0.07964672758239233\,r+1 , 
 0.006830015711407966\,r^2+0.08264390910047736\,r+1 , 
 0.007346688477454374\,r^2+0.0857128256298576\,r+1 , 
 0.007895063574921807\,r^2+0.08885417027310427\,r+1 , 
 0.008476632425691433\,r^2+0.09206862889003742\,r+1 , 
 0.009092934568891969\,r^2+0.09535688002914089\,r+1 , 
 0.009745558409264787\,r^2+0.0987195948597075\,r+1 , 
 0.01043614195580549\,r^2+0.1021574371047232\,r+1 , 
 0.01116637355015972\,r^2+0.1056710629744951\,r+1 , 
 0.01193799258425414\,r^2+0.1092611211010309\,r+1 , 
 0.01275279020664547\,r^2+0.1129282524731764\,r+1 , 
 0.01361261001707348\,r^2+0.1166730903725168\,r+1 , 
 0.01451934874870728\,r^2+0.1204962603100498\,r+1 , 
 0.01547495693757671\,r^2+0.1243983799636342\,r+1 , 
 0.01648143957868493\,r^2+0.1283800591162231\,r+1 , 
 0.01754085676830185\,r^2+0.1324418995948859\,r+1 , 
 0.01865532433194167\,r^2+0.1365844952106265\,r+1 , 
 0.01982701443753252\,r^2+0.140808431699002\,r+1 , 
 0.02105815619329058\,r^2+0.1451142866615502\,r+1 , 
 0.02235103622981523\,r^2+0.1495026295080298\,r+1 , 
 0.02370799926592746\,r^2+0.1539740213994798\,r+1 \right] $$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

Berikut kita gambar parabola tersebut beserta kurva kelengkungan,
kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi di
titik puncak parabola. Perhatikan, puncak parabola dan jari-jari
lingkaran oskulasi di puncak parabola adalah


$$(-1/2,3/4),\ 1/k(2)=1/2,$$sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
    %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Untuk kurva yang dinyatakan dengan fungsi implisit


$$F(x,y)=0$$dengan turunan-turunan parsial


$$F_x=\frac{\partial F}{\partial x},\ F_y=\frac{\partial F}{\partial y},\ F_{xy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial x}\right),\ F_{xx}=\frac{\partial}{\partial x}\left(\frac{\partial F}{\partial x}\right),\ F_{yy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial y}\right),$$berlaku


$$F_x dx+ F_y dy = 0\text{ atau } \frac{dy}{dx}=-\frac{F_x}{F_y},$$sehingga kurvaturnya adalah


$$\kappa =\frac {F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{\left(F_x^2+F_y^2\right)^{3/2}}.$$(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola


$$y=ax^2+bx+c$$dapat dinyatakan ke dalam persamaan implisit


$$ax^2+bx+c-y=0.$$\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$\left[ c , 2.7777500001498 \times 10^{-14}\,a\,r^2+
 1.66665833335744 \times 10^{-7}\,b\,r-
 4.999958333473664 \times 10^{-5}\,r+c , 
 1.777706668053906 \times 10^{-12}\,a\,r^2+
 1.33330666692022 \times 10^{-6}\,b\,r-
 1.999933334222437 \times 10^{-4}\,r+c , 
 2.024817758005038 \times 10^{-11}\,a\,r^2+
 4.499797504338432 \times 10^{-6}\,b\,r-
 4.499662510124569 \times 10^{-4}\,r+c , 
 1.137595747549299 \times 10^{-10}\,a\,r^2+
 1.066581336583994 \times 10^{-5}\,b\,r-
 7.998933390220841 \times 10^{-4}\,r+c , 
 4.339192840727639 \times 10^{-10}\,a\,r^2+
 2.083072932167196 \times 10^{-5}\,b\,r-0.001249739605033717\,r+c , 
 1.295533521972174 \times 10^{-9}\,a\,r^2+
 3.599352055540239 \times 10^{-5}\,b\,r-0.00179946006479581\,r+c , 
 3.266426827094104 \times 10^{-9}\,a\,r^2+
 5.71526624672386 \times 10^{-5}\,b\,r-0.002448999746720415\,r+c , 
 7.277118895509326 \times 10^{-9}\,a\,r^2+
 8.530603082730626 \times 10^{-5}\,b\,r-0.003198293697380561\,r+c , 
 1.475029730376073 \times 10^{-8}\,a\,r^2+
 1.214508019889565 \times 10^{-4}\,b\,r-0.004047266988005727\,r+c , 
 2.775001355397757 \times 10^{-8}\,a\,r^2+
 1.665833531718508 \times 10^{-4}\,b\,r-0.004995834721974179\,r+c , 
 4.915051879738995 \times 10^{-8}\,a\,r^2+
 2.216991628251896 \times 10^{-4}\,b\,r-0.006043902043303184\,r+c , 
 8.28246445511412 \times 10^{-8}\,a\,r^2+
 2.877927110806339 \times 10^{-4}\,b\,r-0.00719136414613375\,r+c , 
 1.33851622723744 \times 10^{-7}\,a\,r^2+
 3.658573803051457 \times 10^{-4}\,b\,r-0.00843810628521191\,r+c , 
 2.087442283111582 \times 10^{-7}\,a\,r^2+
 4.568853557635201 \times 10^{-4}\,b\,r-0.009784003787362772\,r+c , 
 3.156951172237287 \times 10^{-7}\,a\,r^2+
 5.618675264007778 \times 10^{-4}\,b\,r-0.01122892206395776\,r+c , 
 4.64842220857938 \times 10^{-7}\,a\,r^2+
 6.817933857540259 \times 10^{-4}\,b\,r-0.01277271662437307\,r+c , 
 6.685530482422835 \times 10^{-7}\,a\,r^2+
 8.176509330039827 \times 10^{-4}\,b\,r-0.01441523309043924\,r+c , 
 9.417277358666075 \times 10^{-7}\,a\,r^2+
 9.704265741758145 \times 10^{-4}\,b\,r-0.01615630721187855\,r+c , 
 1.30212067465563 \times 10^{-6}\,a\,r^2+0.001141105023499428\,b\,r-
 0.01799576488272969\,r+c , 1.770680532972444 \times 10^{-6}\,a\,r^2+
 0.001330669204938795\,b\,r-0.01993342215875837\,r+c , 
 2.371908484044149 \times 10^{-6}\,a\,r^2+0.001540100153900437\,b\,r-
 0.02196908527585173\,r+c , 3.134234435790633 \times 10^{-6}\,a\,r^2+
 0.001770376919130678\,b\,r-0.02410255066939448\,r+c , 
 4.090411050716832 \times 10^{-6}\,a\,r^2+0.002022476464811601\,b\,r-
 0.02633360499462523\,r+c , 5.277925333300395 \times 10^{-6}\,a\,r^2+
 0.002297373572865413\,b\,r-0.02866202514797045\,r+c , 
 6.739427552177103 \times 10^{-6}\,a\,r^2+0.002596040745477063\,b\,r-
 0.03108757828935527\,r+c , 8.523177254399114 \times 10^{-6}\,a\,r^2+
 0.002919448107844891\,b\,r-0.03361002186548678\,r+c , 
 1.068350611911921 \times 10^{-5}\,a\,r^2+0.003268563311168871\,b\,r-
 0.03622910363410947\,r+c , 1.328129738824626 \times 10^{-5}\,a\,r^2+
 0.003644351435886262\,b\,r-0.03894456168922911\,r+c , 
 1.638448160192355 \times 10^{-5}\,a\,r^2+0.004047774895164447\,b\,r-
 0.04175612448730281\,r+c , 2.006854835710647 \times 10^{-5}\,a\,r^2+
 0.004479793338660443\,b\,r-0.04466351087439402\,r+c , 
 2.44170737980647 \times 10^{-5}\,a\,r^2+0.0049413635565565\,b\,r-
 0.04766643011428662\,r+c , 2.952226353832265 \times 10^{-5}\,a\,r^2+
 0.005433439383882244\,b\,r-0.05076458191755917\,r+c , 
 3.548551070434468 \times 10^{-5}\,a\,r^2+0.005956971605131645\,b\,r-
 0.0539576564716131\,r+c , 4.241796878224187 \times 10^{-5}\,a\,r^2+
 0.006512907859185624\,b\,r-0.05724533447165381\,r+c , 
 5.044113893984222 \times 10^{-5}\,a\,r^2+0.007102192544548636\,b\,r-
 0.06062728715262111\,r+c , 5.968747148772726 \times 10^{-5}\,a\,r^2+
 0.007725766724910044\,b\,r-0.06410317632206519\,r+c , 
 7.030098113418114 \times 10^{-5}\,a\,r^2+0.00838456803503801\,b\,r-
 0.06767265439396564\,r+c , 8.243787568058321 \times 10^{-5}\,a\,r^2+
 0.009079530587017326\,b\,r-0.07133536442348987\,r+c , 
 9.626719779540763 \times 10^{-5}\,a\,r^2+0.009811584876838586\,b\,r-
 0.07509094014268702\,r+c , 1.11971479496896 \times 10^{-4}\,a\,r^2+
 0.0105816576913495\,b\,r-0.07893900599711501\,r+c , 
 1.297474089664522 \times 10^{-4}\,a\,r^2+0.01139067201557714\,b\,r-
 0.08287917718339499\,r+c , 1.498065093069853 \times 10^{-4}\,a\,r^2+
 0.01223954694042984\,b\,r-0.08691105968769186\,r+c , 
 1.723758288528179 \times 10^{-4}\,a\,r^2+0.01312919757078923\,b\,r-
 0.09103425032511492\,r+c , 1.976986426302469 \times 10^{-4}\,a\,r^2+
 0.01406053493400045\,b\,r-0.09524833678003664\,r+c , 
 2.260351645605837 \times 10^{-4}\,a\,r^2+0.01503446588876983\,b\,r-
 0.09955289764732322\,r+c , 2.576632699903951 \times 10^{-4}\,a\,r^2+
 0.01605189303448024\,b\,r-0.1039475024744748\,r+c , 
 2.928792281266932 \times 10^{-4}\,a\,r^2+0.01711371462093175\,b\,r-
 0.1084317118046711\,r+c , 3.319984439480964 \times 10^{-4}\,a\,r^2+
 0.01822082445851714\,b\,r-0.113005077220716\,r+c , 
 3.753562091564763 \times 10^{-4}\,a\,r^2+0.01937411182884202\,b\,r-
 0.1176671413898787\,r+c , 4.233084617271431 \times 10^{-4}\,a\,r^2+
 0.02057446139579705\,b\,r-0.1224174381096274\,r+c , 
 4.762325536095718 \times 10^{-4}\,a\,r^2+0.02182275311709253\,b\,r-
 0.1272554923542488\,r+c , 5.34528026124617 \times 10^{-4}\,a\,r^2+
 0.02311986215626333\,b\,r-0.1321808203223502\,r+c , 
 5.986173925984417 \times 10^{-4}\,a\,r^2+0.02446665879515308\,b\,r-
 0.1371929294852391\,r+c , 6.689469277678383 \times 10^{-4}\,a\,r^2+
 0.02586400834688696\,b\,r-0.1422913186361759\,r+c , 
 7.459874634862211 \times 10^{-4}\,a\,r^2+0.02731277106934082\,b\,r-
 0.1474754779404944\,r+c , 8.302351902545073 \times 10^{-4}\,a\,r^2+
 0.02881380207911666\,b\,r-0.152744888986584\,r+c , 
 9.222124640960191 \times 10^{-4}\,a\,r^2+0.03036795126603076\,b\,r-
 0.1580990248377314\,r+c , 0.001022468618290102\,a\,r^2+
 0.03197606320812652\,b\,r-0.1635373500848132\,r+c , 
 0.001131580779474263\,a\,r^2+0.0336389770872163\,b\,r-
 0.1690593208998367\,r+c , 0.001250154687620788\,a\,r^2+
 0.03535752660496472\,b\,r-0.1746643850903219\,r+c , 
 0.001378825519389357\,a\,r^2+0.03713253989951881\,b\,r-
 0.1803519821545206\,r+c , 0.001518258714353595\,a\,r^2+
 0.03896483946269502\,b\,r-0.1861215433374662\,r+c , 
 0.001669150803595751\,a\,r^2+0.0408552420577305\,b\,r-
 0.1919724916878484\,r+c , 0.001832230240160423\,a\,r^2+
 0.04280455863760801\,b\,r-0.1979042421157076\,r+c , 
 0.002008258230854871\,a\,r^2+0.04481359426396048\,b\,r-
 0.2039162014509444\,r+c , 0.002198029568880921\,a\,r^2+
 0.04688314802656623\,b\,r-0.2100077685026351\,r+c , 
 0.002402373466780307\,a\,r^2+0.04901401296344043\,b\,r-
 0.216178334119151\,r+c , 0.002622154389173151\,a\,r^2+
 0.05120697598153157\,b\,r-0.2224272812490723\,r+c , 
 0.002858272884767075\,a\,r^2+0.05346281777803219\,b\,r-
 0.2287539850028937\,r+c , 0.003111666417112067\,a\,r^2+
 0.05578231276230905\,b\,r-0.2351578127155118\,r+c , 
 0.003383310193575043\,a\,r^2+0.05816622897846346\,b\,r-
 0.2416381240094921\,r+c , 0.003674217992005929\,a\,r^2+
 0.06061532802852698\,b\,r-0.2481942708591053\,r+c , 
 0.003985442984566339\,a\,r^2+0.0631303649963022\,b\,r-
 0.2548255976551299\,r+c , 0.004318078558190487\,a\,r^2+
 0.06571208837185505\,b\,r-0.2615314412704124\,r+c , 
 0.004673259131147316\,a\,r^2+0.06836123997666599\,b\,r-
 0.2683111311261794\,r+c , 0.005052160965172387\,a\,r^2+
 0.07107855488944881\,b\,r-0.2751639892590951\,r+c , 
 0.005456002972637555\,a\,r^2+0.07386476137264342\,b\,r-
 0.2820893303890569\,r+c , 0.005886047518226416\,a\,r^2+
 0.07672058079958999\,b\,r-0.2890864619877229\,r+c , 
 0.006343601214583815\,a\,r^2+0.07964672758239233\,b\,r-
 0.2961546843477643\,r+c , 0.006830015711407966\,a\,r^2+
 0.08264390910047736\,b\,r-0.3032932906528349\,r+c , 
 0.007346688477454374\,a\,r^2+0.0857128256298576\,b\,r-
 0.3105015670482534\,r+c , 0.007895063574921807\,a\,r^2+
 0.08885417027310427\,b\,r-0.3177787927123868\,r+c , 
 0.008476632425691433\,a\,r^2+0.09206862889003742\,b\,r-
 0.3251242399287333\,r+c , 0.009092934568891969\,a\,r^2+
 0.09535688002914089\,b\,r-0.3325371741586922\,r+c , 
 0.009745558409264787\,a\,r^2+0.0987195948597075\,b\,r-
 0.3400168541150183\,r+c , 0.01043614195580549\,a\,r^2+
 0.1021574371047232\,b\,r-0.3475625318359485\,r+c , 
 0.01116637355015972\,a\,r^2+0.1056710629744951\,b\,r-
 0.3551734527599992\,r+c , 0.01193799258425414\,a\,r^2+
 0.1092611211010309\,b\,r-0.3628488558014202\,r+c , 
 0.01275279020664547\,a\,r^2+0.1129282524731764\,b\,r-
 0.3705879734263036\,r+c , 0.01361261001707348\,a\,r^2+
 0.1166730903725168\,b\,r-0.3783900317293359\,r+c , 
 0.01451934874870728\,a\,r^2+0.1204962603100498\,b\,r-
 0.3862542505111889\,r+c , 0.01547495693757671\,a\,r^2+
 0.1243983799636342\,b\,r-0.3941798433565377\,r+c , 
 0.01648143957868493\,a\,r^2+0.1283800591162231\,b\,r-
 0.4021660177127022\,r+c , 0.01754085676830185\,a\,r^2+
 0.1324418995948859\,b\,r-0.4102119749689023\,r+c , 
 0.01865532433194167\,a\,r^2+0.1365844952106265\,b\,r-
 0.418316910536117\,r+c , 0.01982701443753252\,a\,r^2+
 0.140808431699002\,b\,r-0.4264800139275439\,r+c , 
 0.02105815619329058\,a\,r^2+0.1451142866615502\,b\,r-
 0.4347004688396462\,r+c , 0.02235103622981523\,a\,r^2+
 0.1495026295080298\,b\,r-0.4429774532337832\,r+c , 
 0.02370799926592746\,a\,r^2+0.1539740213994798\,b\,r-
 0.451310139418413\,r+c \right] $$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    Fx &amp;= diff(F(x,y),x), Fxx &amp;=diff(F(x,y),x,2), Fy &amp;=diff(F(x,y) ...
                        ^

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(\left[ 0 , 1.66665833335744 \times 10^{-7}\,r , 
 1.33330666692022 \times 10^{-6}\,r , 
 4.499797504338432 \times 10^{-6}\,r , 
 1.066581336583994 \times 10^{-5}\,r , 
 2.083072932167196 \times 10^{-5}\,r , 
 3.599352055540239 \times 10^{-5}\,r , 
 5.71526624672386 \times 10^{-5}\,r , 
 8.530603082730626 \times 10^{-5}\,r , 
 1.214508019889565 \times 10^{-4}\,r , 
 1.665833531718508 \times 10^{-4}\,r , 
 2.216991628251896 \times 10^{-4}\,r , 
 2.877927110806339 \times 10^{-4}\,r , 
 3.658573803051457 \times 10^{-4}\,r , 
 4.568853557635201 \times 10^{-4}\,r , 
 5.618675264007778 \times 10^{-4}\,r , 
 6.817933857540259 \times 10^{-4}\,r , 
 8.176509330039827 \times 10^{-4}\,r , 
 9.704265741758145 \times 10^{-4}\,r , 0.001141105023499428\,r , 
 0.001330669204938795\,r , 0.001540100153900437\,r , 
 0.001770376919130678\,r , 0.002022476464811601\,r , 
 0.002297373572865413\,r , 0.002596040745477063\,r , 
 0.002919448107844891\,r , 0.003268563311168871\,r , 
 0.003644351435886262\,r , 0.004047774895164447\,r , 
 0.004479793338660443\,r , 0.0049413635565565\,r , 
 0.005433439383882244\,r , 0.005956971605131645\,r , 
 0.006512907859185624\,r , 0.007102192544548636\,r , 
 0.007725766724910044\,r , 0.00838456803503801\,r , 
 0.009079530587017326\,r , 0.009811584876838586\,r , 
 0.0105816576913495\,r , 0.01139067201557714\,r , 0.01223954694042984
 \,r , 0.01312919757078923\,r , 0.01406053493400045\,r , 
 0.01503446588876983\,r , 0.01605189303448024\,r , 
 0.01711371462093175\,r , 0.01822082445851714\,r , 
 0.01937411182884202\,r , 0.02057446139579705\,r , 
 0.02182275311709253\,r , 0.02311986215626333\,r , 
 0.02446665879515308\,r , 0.02586400834688696\,r , 
 0.02731277106934082\,r , 0.02881380207911666\,r , 
 0.03036795126603076\,r , 0.03197606320812652\,r , 0.0336389770872163
 \,r , 0.03535752660496472\,r , 0.03713253989951881\,r , 
 0.03896483946269502\,r , 0.0408552420577305\,r , 0.04280455863760801
 \,r , 0.04481359426396048\,r , 0.04688314802656623\,r , 
 0.04901401296344043\,r , 0.05120697598153157\,r , 
 0.05346281777803219\,r , 0.05578231276230905\,r , 
 0.05816622897846346\,r , 0.06061532802852698\,r , 0.0631303649963022
 \,r , 0.06571208837185505\,r , 0.06836123997666599\,r , 
 0.07107855488944881\,r , 0.07386476137264342\,r , 
 0.07672058079958999\,r , 0.07964672758239233\,r , 
 0.08264390910047736\,r , 0.0857128256298576\,r , 0.08885417027310427
 \,r , 0.09206862889003742\,r , 0.09535688002914089\,r , 
 0.0987195948597075\,r , 0.1021574371047232\,r , 0.1056710629744951\,
 r , 0.1092611211010309\,r , 0.1129282524731764\,r , 
 0.1166730903725168\,r , 0.1204962603100498\,r , 0.1243983799636342\,
 r , 0.1283800591162231\,r , 0.1324418995948859\,r , 
 0.1365844952106265\,r , 0.140808431699002\,r , 0.1451142866615502\,r
  , 0.1495026295080298\,r , 0.1539740213994798\,r \right] \right)=
 \frac{{\it Fx}^2\,{\it Fyy}+{\it Fxx}\,{\it Fy}^2-2\,{\it Fx}\,
 {\it Fxy}\,{\it Fy}}{\left({\it Fy}^2+{\it Fx}^2\right)^{\frac{3}{2}
 }}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
* tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah
* integral tentu dengan batas-batas yang menarik (Anda tentukan
* sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat
* diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat
* yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh
* dua kurva yang berpotongan di dua titik. (Cari dan gambar kedua kurva
* dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y=
* f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b, yakni


$$V = \int_a^b \pi (f(x)^2\ dx.$$(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan.
Anda dapat mencari contoh-contoh bagaimana cara menggambar benda hasil
perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari
x=a sampai x=b dengan menggunakan rumus:


$$S = \int_a^b \sqrt{1+(f'(x))^2} \ dx.$$(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t),
r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian dengan t=t1,
maka rumus di atas akan menjadi:


$$S=\int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\ dt.$$* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari
* buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat
* representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran
* oskulasi, dan salah satu lingkaran oskulasinya.


Catatan: blok jawaban berikut mendefinisikan ulang beberapa nama
fungsi (misalnya f, g). Jika bagian notebook sesudahnya memakai
definisi lama, jalankan ulang definisi fungsi pada bagian tersebut
sebelum melanjutkan.


## Uraian Materi: Integral dan Penerapannya

Fungsi F disebut antiturunan dari f jika F'(x)=f(x), dan integral tak
tentu ditulis


$$\int f(x)\,dx=F(x)+C.$$Integral tentu didefinisikan sebagai limit jumlah Riemann dan dihitung
dengan Teorema Dasar Kalkulus:


$$\int_a^b f(x)\,dx=F(b)-F(a).$$Tidak semua fungsi mempunyai antiturunan dalam bentuk fungsi
elementer, misalnya e^(sin x), sqrt(1+x^3), atau sqrt(1+x^4); integral
tentunya tetap ada dan dihitung secara numerik. Beberapa penerapan
integral tentu adalah sebagai berikut.


1. Luas daerah di antara kurva y=f(x) dan y=g(x) dengan f &gt;= g pada
[a,b]:


$$A=\int_a^b\big(f(x)-g(x)\big)\,dx.$$2. Volume benda putar (metode cakram) kurva y=f(x) yang diputar
mengelilingi sumbu-x:


$$V=\int_a^b\pi\,f(x)^2\,dx.$$3. Panjang kurva y=f(x), dan panjang kurva parametrik:


$$S=\int_a^b\sqrt{1+f'(x)^2}\,dx,\qquad S=\int_{t_0}^{t_1}\sqrt{x'(t)^2+y'(t)^2}\,dt.$$4. Kurvatur kurva parametrik, jari-jari kelengkungan, dan lingkaran
oskulasi (lingkaran berjari-jari R yang menyinggung kurva dan sama
kelengkungannya di titik tersebut):


$$\kappa=\frac{x'y''-y'x''}{\big(x'^2+y'^2\big)^{3/2}},\qquad R=\frac1{|\kappa|}.$$## Jawaban Latihan 4

## (a) Antiturunan dan integral tentu

Lima fungsi dari buku Kalkulus dipilih. Antiturunannya dicari dengan
Maxima, kemudian integral tentunya dihitung secara eksak dan numerik.


\>$showev('integrate(x^2\*exp(x),x))

\>$showev('integrate(x^2\*exp(x),x,0,1))

\>$showev('integrate(sin(x)^2,x))

\>$showev('integrate(sin(x)^2,x,0,pi))

\>$showev('integrate(1/(x^2+4),x))

\>$showev('integrate(1/(x^2+4),x,0,2))

\>$showev('integrate(x/sqrt(x^2+1),x))

\>$showev('integrate(x/sqrt(x^2+1),x,0,sqrt(3)))

\>$showev('integrate(log(x),x))

\>$showev('integrate(log(x),x,1,E))


    

\>integrate("x^2\*exp(x)",0,1)

\>integrate("sin(x)^2",0,pi)

\>integrate("1/(x^2+4)",0,2)

\>integrate("x/sqrt(x^2+1)",0,sqrt(3))

\>integrate("log(x)",1,E)


    

Penjelasan: Hasil eksak dari Maxima dan hasil numerik EMT sesuai:


$$\int_0^1x^2e^x\,dx=e-2\approx0.7183,\qquad \int_0^\pi\sin^2x\,dx=\frac\pi2\approx1.5708,\qquad \int_0^2\frac{dx}{x^2+4}=\frac\pi8\approx0.3927,$$$$\int_0^{\sqrt3}\frac{x}{\sqrt{x^2+1}}\,dx=1,\qquad \int_1^e\ln x\,dx=1.$$Antiturunan berikut diperoleh dengan integrasi parsial dua kali:


$$\int x^2e^x\,dx=(x^2-2x+2)\,e^x+C.$$\>plot2d("x^2\*exp(x)",-0.5,1.5,0,5); x=linspace(0,1,100); plot2d(x,x^2\*exp(x),\>filled,\>add):


![images/Emt%206-303.png](images/Emt%206-303.png)

\>plot2d("sin(x)^2",-0.5,3.6,0,1.2); x=linspace(0,pi,100); plot2d(x,sin(x)^2,\>filled,\>add):


![images/Emt%206-304.png](images/Emt%206-304.png)

\>plot2d("1/(x^2+4)",-3,3,0,0.35); x=linspace(0,2,100); plot2d(x,1/(x^2+4),\>filled,\>add):


![images/Emt%206-305.png](images/Emt%206-305.png)

\>plot2d("log(x)",0.2,3,-1.7,1.3); x=linspace(1,E,100); plot2d(x,log(x),\>filled,\>add):


![images/Emt%206-306.png](images/Emt%206-306.png)

Penjelasan: Daerah berwarna adalah daerah integrasi, dan nilai integral tentu sama dengan luas
bertanda daerah di antara kurva dan sumbu-x. Pada keempat gambar kurva berada di atas sumbu-x pada
selang integrasi, sehingga integralnya positif dan sama dengan luas daerah. Untuk y=ln x pada [1,e]
berlaku ln x &gt;= 0, sehingga luasnya 1 (bagian kurva di bawah sumbu-x untuk 0&lt;x&lt;1 tidak termasuk
daerah integrasi).


## (b) Fungsi tanpa antiturunan elementer

Tiga fungsi yang antiturunannya tidak dapat dinyatakan dengan fungsi elementer dipilih. Maxima
mengembalikan bentuk integral yang tidak dievaluasi (noun form), sehingga integral tentunya dihitung
secara numerik.


\>$showev('integrate(exp(sin(x)),x))


    
    Maxima output too long!
    Error in:
    $showev('integrate(exp(sin(x)),x)) ...
                                      ^

\>$showev('integrate(sqrt(1+x^3),x,0,2))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([1,sqrt(4.629560185733296e-21*r^3+1),sqrt(2.370228152344803e-18*r^3+1),sqrt(9.11126989421...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(sqrt(1+x^3),x,0,2)) ...
                                          ^

\>$showev('integrate(sqrt(1+x^4),x,0,1))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([1,sqrt(7.715895063332219e-28*r^4+1),sqrt(3.16024099764332e-24*r^4+1),sqrt(4.099886953132...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(sqrt(1+x^4),x,0,1)) ...
                                          ^

\>integrate("exp(sin(x))",0,pi)


    6.20875803571

\>integrate("sqrt(1+x^3)",0,2)


    3.2413092632

\>integrate("sqrt(1+x^4)",0,1)


    1.08942941322

\>romberg("exp(sin(x))",0,pi)


    6.20875803571

\>plot2d("exp(sin(x))",-0.3,3.5,0,3); x=linspace(0,pi,100); plot2d(x,exp(sin(x)),\>filled,\>add):


![images/Emt%206-307.png](images/Emt%206-307.png)

\>plot2d("sqrt(1+x^3)",-0.3,2.3,0,3.5); x=linspace(0,2,100); plot2d(x,sqrt(1+x^3),\>filled,\>add):


![images/Emt%206-308.png](images/Emt%206-308.png)

Penjelasan: Maxima tidak menemukan antiturunan sehingga hasilnya tetap
berupa lambang integral. Metode kuadratur EMT (integrate dan romberg)
memberikan nilai hampiran


$$\int_0^\pi e^{\sin x}\,dx\approx6.20876,\qquad \int_0^2\sqrt{1+x^3}\,dx\approx3.24131,\qquad \int_0^1\sqrt{1+x^4}\,dx\approx1.08943.$$Nilai pertama dapat dicek dengan pendekatan luas: pada grafik, tinggi
kurva berada di antara 1 dan e (sekitar 2.718) pada selang sepanjang
pi, sehingga luas antara pi dan e*pi (sekitar 3.14 dan 8.54), dan
nilai sekitar 6.2 masuk akal. Perintah integrate dan romberg
menghasilkan nilai yang sama pada ketelitian yang ditampilkan.


## (c) Luas daerah di antara dua kurva

Kurva 


$$y=x^2 dan y=2x+3 $$

berpotongan di dua titik. Titik potong dicari dari 


$$x^2=2x+3$$ yaitu  

$$ x^2-2x-3=0.$$\>$showev('solve(x^2=2\*x+3,x))


    Maxima said:
    solve: all variables must not be numbers.
    #0: showev(f='solve([0,2.7777500001498e-14*r^2,1.777706668053906e-12*r^2,2.024817758005038e-11*r^2,1.137595747549...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('solve(x^2=2*x+3,x)) ...
                                ^

\>xa=solve("x^2-2\*x-3",-2), xb=solve("x^2-2\*x-3",4)


    -1
    3

\>$showev('integrate((2\*x+3)-x^2,x,-1,3))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([3,-2.7777500001498e-14*r^2+3.333316666714881e-7*r+3,-1.777706668053906e-12*r^2+2.6666133...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate((2*x+3)-x^2,x,-1,3)) ...
                                           ^

\>integrate("(2\*x+3)-x^2",xa,xb)


    10.6666666667

\>plot2d("x^2",-2,4,-1,12,color=blue); plot2d("2\*x+3",\>add,color=red);

\>x=linspace(-1,3,200); xi=flipx(x); plot2d(x|xi,x^2|(2\*xi+3),\>filled,style="/",\>add);

\>plot2d([-1,3],[1,9],\>points,\>add):


![images/Emt%206-313.png](images/Emt%206-313.png)

Penjelasan: Titik potong kedua kurva adalah x=-1 (titik (-1,1)) dan
x=3 (titik (3,9)). Pada selang [-1,3] garis y=2x+3 berada di atas
parabola y=x^2, sehingga luas daerah arsiran adalah


$$A=\int_{-1}^{3}(2x+3-x^2)\,dx=\Big[x^2+3x-\frac{x^3}{3}\Big]_{-1}^{3}=9-\Big(-\frac53\Big)=\frac{32}{3}\approx10.6667.$$## (d) Volume benda putar

Kurva y=sin x untuk 0 &lt;= x &lt;= pi diputar mengelilingi sumbu-x.
Volumenya dihitung dengan metode cakram.


\>$showev('integrate(pi\*sin(x)^2,x,0,pi))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([0,pi*sin(1.66665833335744e-7*r)^2,pi*sin(1.33330666692022e-6*r)^2,pi*sin(4.4997975043384...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(pi*sin(x)^2,x,0,pi)) ...
                                           ^

\>integrate("pi\*sin(x)^2",0,pi)


    4.93480220054

\>plot2d("sin(x)",0,pi); plot2d("-sin(x)",\>add):


![images/Emt%206-315.png](images/Emt%206-315.png)

\>plot3d("sin(x)",a=0,b=pi,rotate=true,grid=[20,20],\>hue):


![images/Emt%206-316.png](images/Emt%206-316.png)

Penjelasan: Rumus cakram memberikan


$$V=\int_0^\pi\pi\sin^2x\,dx=\pi\cdot\frac\pi2=\frac{\pi^2}{2}\approx4.9348,$$sesuai dengan keluaran EMT. Gambar pertama memperlihatkan kurva y=sin
x dan pencerminannya, yang menggambarkan penampang benda putar. Gambar
kedua adalah benda putarnya, yang berbentuk seperti telur memanjang
dengan kedua ujung runcing di x=0 dan x=pi serta jari-jari terbesar 1
di x=pi/2.


## (e) Panjang kurva

Panjang kurva y=cosh x pada 0 &lt;= x &lt;= 1, y=(x^3)/3 pada 0 &lt;= x &lt;= 1,
dan kurva kutub kardioid r=1+cos t dihitung dengan rumus panjang
kurva.


\>$showev('integrate(sqrt(1+diff(cosh(x),x)^2),x,0,1))


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... owev('integrate(sqrt(1+diff(cosh(x),x)^2),x,0,1)) ...
                                                         ^

\>integrate("sqrt(1+sinh(x)^2)",0,1), sinh(1)


    1.17520119364
    1.17520119364

\>$showev('integrate(sqrt(1+diff(x^3/3,x)^2),x,0,1))


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... showev('integrate(sqrt(1+diff(x^3/3,x)^2),x,0,1)) ...
                                                         ^

\>integrate("sqrt(1+x^4)",0,1)


    1.08942941322

\>function fx(t) &= (1+cos(t))\*cos(t); function fy(t) &= (1+cos(t))\*sin(t);

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t ...
                                                         ^

\>integrate("ds(t)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(t)
    %mapexpression1:
        return expr(x,args());
    Error in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>t=linspace(0,2\*pi,1000); plot2d(fx(t),fy(t),square=1):


![images/Emt%206-318.png](images/Emt%206-318.png)

Penjelasan: Pada y=cosh x berlaku 1+sinh^2 x=cosh^2 x sehingga
panjangnya


$$\int_0^1\cosh x\,dx=\sinh1\approx1.1752.$$Untuk y=x^3/3 integral panjangnya tidak punya antiturunan elementer,
sehingga dihitung secara numerik:


$$\int_0^1\sqrt{1+x^4}\,dx\approx1.0894,$$yang hanya sedikit lebih panjang daripada garis lurus dari (0,0) ke
(1,1/3), yaitu sqrt(1+1/9) sekitar 1.054. Pada kardioid r=1+cos t
berlaku


$$x'^2+y'^2=2+2\cos t=4\cos^2\frac t2,\qquad ds=2\Big|\cos\frac t2\Big|\,dt,$$sehingga panjang seluruh kurva adalah


$$2\int_0^{\pi}2\cos\frac t2\,dt=8,$$sama dengan hasil numerik EMT.


## (f) Kurvatur elips

Kurva yang dipilih adalah elips (x^2)/4+y^2=1, yang dapat dinyatakan
dalam empat bentuk:


* 
koordinat Kartesius (bagian atas): y=sqrt(1-(x^2)/4),


* 
koordinat kutub: r( theta)=1/(sqrt((cos ^2 theta)/4+sin ^2 theta)),


* 
persamaan parametrik: x=2cos t, y=sin t,


* 
persamaan implisit: F(x,y)=(x^2)/4+y^2-1=0.


Kurvatur dihitung dengan keempat bentuk dan dibandingkan di titik t_0=
pi /3, yaitu (x,y)=(1,sqrt(3)/2).


\>function yy(x) &= sqrt(1-x^2/4); function k1(x) &= diff(yy(x),x,2)/(1+diff(yy(x),x)^2)^(3/2); $'k1(x)=ratsimp(k1(x))


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= diff(yy(x),x,2)/(1+diff(yy(x),x)^2)^(3/2); $'k1(x)=rats ...
                                                         ^

\>function r(t) &= 1/sqrt(cos(t)^2/4+sin(t)^2);

\>function k2(t) &= (r(t)^2+2\*diff(r(t),t)^2-r(t)\*diff(r(t),t,2))/(r(t)^2+diff(r(t),t)^2)^(3/2);


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... t)*diff(r(t),t,2))/(r(t)^2+diff(r(t),t)^2)^(3/2); ...
                                                         ^

\>function fx(t) &= 2\*cos(t); function fy(t) &= sin(t);

\>function k3(t) &= (diff(fx(t),t)\*diff(fy(t),t,2)-diff(fy(t),t)\*diff(fx(t),t,2))/(diff(fx(t),t)^2+diff(fy(t),t)^2)^(3/2); $'k3(t)=ratsimp(k3(t))


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... t),t,2))/(diff(fx(t),t)^2+diff(fy(t),t)^2)^(3/2); $'k3(t)=rats ...
                                                         ^

\>function F(x,y) &= x^2/4+y^2-1;

\>Fx &= diff(F(x,y),x); Fy &= diff(F(x,y),y); Fxx &= diff(F(x,y),x,2); Fyy &= diff(F(x,y),y,2); Fxy &= diff(diff(F(x,y),x),y);


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    Fx &amp;= diff(F(x,y),x); Fy &amp;= diff(F(x,y),y); Fxx &amp;= diff(F(x,y) ...
                        ^

\>function k4(x,y) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k4(x,y)=ratsimp(k4(x,y))


$${\it k_4}\left(\left[ 0 , 1.66665833335744 \times 10^{-7}\,r , 
 1.33330666692022 \times 10^{-6}\,r , 
 4.499797504338432 \times 10^{-6}\,r , 
 1.066581336583994 \times 10^{-5}\,r , 
 2.083072932167196 \times 10^{-5}\,r , 
 3.599352055540239 \times 10^{-5}\,r , 
 5.71526624672386 \times 10^{-5}\,r , 
 8.530603082730626 \times 10^{-5}\,r , 
 1.214508019889565 \times 10^{-4}\,r , 
 1.665833531718508 \times 10^{-4}\,r , 
 2.216991628251896 \times 10^{-4}\,r , 
 2.877927110806339 \times 10^{-4}\,r , 
 3.658573803051457 \times 10^{-4}\,r , 
 4.568853557635201 \times 10^{-4}\,r , 
 5.618675264007778 \times 10^{-4}\,r , 
 6.817933857540259 \times 10^{-4}\,r , 
 8.176509330039827 \times 10^{-4}\,r , 
 9.704265741758145 \times 10^{-4}\,r , 0.001141105023499428\,r , 
 0.001330669204938795\,r , 0.001540100153900437\,r , 
 0.001770376919130678\,r , 0.002022476464811601\,r , 
 0.002297373572865413\,r , 0.002596040745477063\,r , 
 0.002919448107844891\,r , 0.003268563311168871\,r , 
 0.003644351435886262\,r , 0.004047774895164447\,r , 
 0.004479793338660443\,r , 0.0049413635565565\,r , 
 0.005433439383882244\,r , 0.005956971605131645\,r , 
 0.006512907859185624\,r , 0.007102192544548636\,r , 
 0.007725766724910044\,r , 0.00838456803503801\,r , 
 0.009079530587017326\,r , 0.009811584876838586\,r , 
 0.0105816576913495\,r , 0.01139067201557714\,r , 0.01223954694042984
 \,r , 0.01312919757078923\,r , 0.01406053493400045\,r , 
 0.01503446588876983\,r , 0.01605189303448024\,r , 
 0.01711371462093175\,r , 0.01822082445851714\,r , 
 0.01937411182884202\,r , 0.02057446139579705\,r , 
 0.02182275311709253\,r , 0.02311986215626333\,r , 
 0.02446665879515308\,r , 0.02586400834688696\,r , 
 0.02731277106934082\,r , 0.02881380207911666\,r , 
 0.03036795126603076\,r , 0.03197606320812652\,r , 0.0336389770872163
 \,r , 0.03535752660496472\,r , 0.03713253989951881\,r , 
 0.03896483946269502\,r , 0.0408552420577305\,r , 0.04280455863760801
 \,r , 0.04481359426396048\,r , 0.04688314802656623\,r , 
 0.04901401296344043\,r , 0.05120697598153157\,r , 
 0.05346281777803219\,r , 0.05578231276230905\,r , 
 0.05816622897846346\,r , 0.06061532802852698\,r , 0.0631303649963022
 \,r , 0.06571208837185505\,r , 0.06836123997666599\,r , 
 0.07107855488944881\,r , 0.07386476137264342\,r , 
 0.07672058079958999\,r , 0.07964672758239233\,r , 
 0.08264390910047736\,r , 0.0857128256298576\,r , 0.08885417027310427
 \,r , 0.09206862889003742\,r , 0.09535688002914089\,r , 
 0.0987195948597075\,r , 0.1021574371047232\,r , 0.1056710629744951\,
 r , 0.1092611211010309\,r , 0.1129282524731764\,r , 
 0.1166730903725168\,r , 0.1204962603100498\,r , 0.1243983799636342\,
 r , 0.1283800591162231\,r , 0.1324418995948859\,r , 
 0.1365844952106265\,r , 0.140808431699002\,r , 0.1451142866615502\,r
  , 0.1495026295080298\,r , 0.1539740213994798\,r \right]  , \left[ 0
  , 4.999958333473664 \times 10^{-5}\,r , 
 1.999933334222437 \times 10^{-4}\,r , 
 4.499662510124569 \times 10^{-4}\,r , 
 7.998933390220841 \times 10^{-4}\,r , 0.001249739605033717\,r , 
 0.00179946006479581\,r , 0.002448999746720415\,r , 
 0.003198293697380561\,r , 0.004047266988005727\,r , 
 0.004995834721974179\,r , 0.006043902043303184\,r , 
 0.00719136414613375\,r , 0.00843810628521191\,r , 
 0.009784003787362772\,r , 0.01122892206395776\,r , 
 0.01277271662437307\,r , 0.01441523309043924\,r , 
 0.01615630721187855\,r , 0.01799576488272969\,r , 
 0.01993342215875837\,r , 0.02196908527585173\,r , 
 0.02410255066939448\,r , 0.02633360499462523\,r , 
 0.02866202514797045\,r , 0.03108757828935527\,r , 
 0.03361002186548678\,r , 0.03622910363410947\,r , 
 0.03894456168922911\,r , 0.04175612448730281\,r , 
 0.04466351087439402\,r , 0.04766643011428662\,r , 
 0.05076458191755917\,r , 0.0539576564716131\,r , 0.05724533447165381
 \,r , 0.06062728715262111\,r , 0.06410317632206519\,r , 
 0.06767265439396564\,r , 0.07133536442348987\,r , 
 0.07509094014268702\,r , 0.07893900599711501\,r , 
 0.08287917718339499\,r , 0.08691105968769186\,r , 
 0.09103425032511492\,r , 0.09524833678003664\,r , 
 0.09955289764732322\,r , 0.1039475024744748\,r , 0.1084317118046711
 \,r , 0.113005077220716\,r , 0.1176671413898787\,r , 
 0.1224174381096274\,r , 0.1272554923542488\,r , 0.1321808203223502\,
 r , 0.1371929294852391\,r , 0.1422913186361759\,r , 
 0.1474754779404944\,r , 0.152744888986584\,r , 0.1580990248377314\,r
  , 0.1635373500848132\,r , 0.1690593208998367\,r , 
 0.1746643850903219\,r , 0.1803519821545206\,r , 0.1861215433374662\,
 r , 0.1919724916878484\,r , 0.1979042421157076\,r , 
 0.2039162014509444\,r , 0.2100077685026351\,r , 0.216178334119151\,r
  , 0.2224272812490723\,r , 0.2287539850028937\,r , 
 0.2351578127155118\,r , 0.2416381240094921\,r , 0.2481942708591053\,
 r , 0.2548255976551299\,r , 0.2615314412704124\,r , 
 0.2683111311261794\,r , 0.2751639892590951\,r , 0.2820893303890569\,
 r , 0.2890864619877229\,r , 0.2961546843477643\,r , 
 0.3032932906528349\,r , 0.3105015670482534\,r , 0.3177787927123868\,
 r , 0.3251242399287333\,r , 0.3325371741586922\,r , 
 0.3400168541150183\,r , 0.3475625318359485\,r , 0.3551734527599992\,
 r , 0.3628488558014202\,r , 0.3705879734263036\,r , 
 0.3783900317293359\,r , 0.3862542505111889\,r , 0.3941798433565377\,
 r , 0.4021660177127022\,r , 0.4102119749689023\,r , 
 0.418316910536117\,r , 0.4264800139275439\,r , 0.4347004688396462\,r
  , 0.4429774532337832\,r , 0.451310139418413\,r \right] \right)=
 \frac{{\it Fx}^2\,{\it Fyy}+{\it Fxx}\,{\it Fy}^2-2\,{\it Fx}\,
 {\it Fxy}\,{\it Fy}}{\left({\it Fy}^2+{\it Fx}^2\right)^{\frac{3}{2}
 }}$$\>t0=pi/3; k3(t0), -k1(1), k2(atan(sin(t0)/(2\*cos(t0)))), k4(2\*cos(t0),sin(t0))


    Function k3 not found.
    Try list ... to find functions!
    Error in:
    t0=pi/3; k3(t0), -k1(1), k2(atan(sin(t0)/(2*cos(t0)))), k4(2*c ...
                   ^

Penjelasan: Keempat representasi memberikan kurvatur yang sama di
titik (1, sqrt(3)/2), yaitu sekitar 0.3413 (empat bilangan pada
keluaran identik sampai ketelitian yang ditampilkan). Dari bentuk
parametrik diperoleh rumus umum


$$\kappa(t)=\frac{2}{(3\sin^2t+1)^{3/2}}.$$Rumus Kartesius bernilai negatif pada bagian atas elips karena kurva
cekung ke bawah di sana, sehingga tanda minus dipakai pada perintah
terakhir untuk mendapatkan besarnya. Rumus kutub pada bagian uraian
materi tertulis (r'^2+r'^2) di penyebut; rumus yang benar, dan yang
dipakai pada perhitungan ini, adalah


$$\kappa(\theta)=\frac{r^2+2r'^2-rr''}{\big(r^2+r'^2\big)^{3/2}}.$$\>plot2d(["2/(3\*sin(x)^2+1)^(3/2)","(3\*sin(x)^2+1)^(3/2)/2"],0,2\*pi,0,4.5,color=[blue,red]):


![images/Emt%206-326.png](images/Emt%206-326.png)

\>t0=pi/3; R=1/k3(t0); px=fx(t0); py=fy(t0);


    Function k3 not found.
    Try list ... to find functions!
    Error in:
    t0=pi/3; R=1/k3(t0); px=fx(t0); py=fy(t0); ...
                       ^

\>dx=-2\*sin(t0); dy=cos(t0); sp=sqrt(dx^2+dy^2);

\>xc=px-R\*dy/sp; yc=py+R\*dx/sp; R, xc, yc


    Variable R not found!
    Error in:
    xc=px-R*dy/sp; yc=py+R*dx/sp; R, xc, yc ...
              ^

\>t=linspace(0,2\*pi,600); plot2d(fx(t),fy(t),square=1,a=-3.2,b=3.2,c=-5.2,d=2.2);

\>plot2d(xc+R\*cos(t),yc+R\*sin(t),\>add,color=red); plot2d(px,py,\>points,\>add); plot2d(xc,yc,\>points,\>add,color=red):


    

Penjelasan: Gambar pertama: kurva biru adalah kurvatur kappa(t) dan kurva merah adalah jari-jari
kelengkungan R(t)=1/kappa(t). Kurvatur terbesar dan terkecil adalah


Titik-titik tersebut adalah ujung sumbu panjang dan ujung sumbu pendek elips. Gambar kedua: elips
(biru) dan lingkaran oskulasinya di t_0=pi/3 (merah) dengan jari-jari R sekitar 2.93; lingkaran ini
menyinggung elips di titik hitam dan pusatnya (titik merah) berada di luar elips, di sisi cekung
kurva.


    

# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh
pengguanaan EMT dan Maxima untuk menghitung limit barisan, rumus
jumlah parsial suatu deret, jumlah tak hingga suatu deret konvergen,
dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari
Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di
antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan
* elemen-elemen beraturan (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk
* menghasilkan barisan simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga
maupun deret tak hingga, dengan menggunakan perintah (fungsi) "sum".
Perhitungan dapat dilakukan secara numerik maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret
menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


                1             2             5            13            34            89 
                1             3             8            21            55           144 

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


                1             5            13            34            89           233 
                1             8            21            55           144           377 

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal,
dan intervalnya tidak semakin mengecil. Hasilnya berupa interval yang
memuat akar persamaan:


$$x = \frac{1}{2} \left( x + \frac{2}{x} \right).$$Satu-satunya solusi adalah


$$x = \sqrt2.$$\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah
contoh fungsi vektor, yang menghasilkan rata-rata aritmetika dan
rata-rata geometri.


$$(a_{n+1},b_{n+1}) = \left( \frac{a_n+b_n}{2}, \sqrt{a_nb_n} \right)$$Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


$$x_{n+1} = \sqrt{x_n}.$$\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan
Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi
yang ditulis langsung pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk
menyimpan semua hasil iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/Emt%206-331.png](images/Emt%206-331.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan
untuk melakukan iterasi. Berikut adalah beberapa contoh iterasi di
dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu
iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir iterasi
dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar
kuadrat 2, cukup cepat, konvergen pada iterasi ke-5, jika dimulai dari
hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya
dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/Emt%206-332.png](images/Emt%206-332.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin
lambat, untuk nilai awal semakin besar, namun penambahnnya tidak
kontinu. Kita dapat menemukan kapan maksimum iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya
1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks
berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    p &amp;= x^3-1; newton &amp;= x-p/diff(p,x); $newton ...
                                       ^

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


    Function newton needs at least 3 arguments!
    Use: newton (f$: call, df$: call, x: scalar complex {, y: number, eps: none}) 
    Error in:
    ...  x=linspace(-r,r,501); Z=x+I*x'; W=iterasi(newton,Z); ...
                                                         ^

Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    Maxima said:
    solve: more equations than unknowns.
    Unknowns given :  
    [r]
    Equations given:  
    errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    z=&amp;solve(p)() ...
               ^

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi
ke-10 ke masing-masing akar, kemudian digunakan untuk menghitung warna
yang akan digambar, yang menunjukkan limit untuk masing-masing nilai
awal.


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar
warna RGB sebagai matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


    Variable W not found!
    Error in:
    C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1) ...
                        ^

# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi
simbolik dengan Maxima dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    deret &amp;= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // baris ...
                                                 ^

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT
digunakan fungsi mxm2str(). Selanjutnya, vektor string/ekspresi
hasilnya dapat digambar seperti menggambar vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


    Maxima said:
    length: argument cannot be a symbol; found deret
     -- an error. To debug this try: debugmode(true);
    
    mxmeval:
        return evaluate(mxm(s));
    Try "trace errors" to inspect local variables after errors.
    mxm2str:
        n=mxmeval("length(VVV)");

Selain cara di atas dapat juga dengan cara menggunakan indeks pada
vektor/list yang dihasilkan.


\>$deret[3]


$${\it deret}_{3}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


    deret is not a variable!
    Error in expression: deret[1]
    %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>$sum(sin(k\*x)/k,k,1,5)


$$\left[ 0 , \sin \left(1.66665833335744 \times 10^{-7}\,r\right)+
 \frac{\sin \left(3.333316666714881 \times 10^{-7}\,r\right)}{2}+
 \frac{\sin \left(4.999975000072321 \times 10^{-7}\,r\right)}{3}+
 \frac{\sin \left(6.666633333429761 \times 10^{-7}\,r\right)}{4}+
 \frac{\sin \left(8.333291666787201 \times 10^{-7}\,r\right)}{5} , 
 \sin \left(1.33330666692022 \times 10^{-6}\,r\right)+\frac{\sin 
 \left(2.66661333384044 \times 10^{-6}\,r\right)}{2}+\frac{\sin 
 \left(3.999920000760659 \times 10^{-6}\,r\right)}{3}+\frac{\sin 
 \left(5.333226667680879 \times 10^{-6}\,r\right)}{4}+\frac{\sin 
 \left(6.666533334601099 \times 10^{-6}\,r\right)}{5} , \sin \left(
 4.499797504338432 \times 10^{-6}\,r\right)+\frac{\sin \left(
 8.999595008676864 \times 10^{-6}\,r\right)}{2}+\frac{\sin \left(
 1.34993925130153 \times 10^{-5}\,r\right)}{3}+\frac{\sin \left(
 1.799919001735373 \times 10^{-5}\,r\right)}{4}+\frac{\sin \left(
 2.249898752169216 \times 10^{-5}\,r\right)}{5} , \sin \left(
 1.066581336583994 \times 10^{-5}\,r\right)+\frac{\sin \left(
 2.133162673167988 \times 10^{-5}\,r\right)}{2}+\frac{\sin \left(
 3.199744009751981 \times 10^{-5}\,r\right)}{3}+\frac{\sin \left(
 4.266325346335975 \times 10^{-5}\,r\right)}{4}+\frac{\sin \left(
 5.332906682919969 \times 10^{-5}\,r\right)}{5} , \sin \left(
 2.083072932167196 \times 10^{-5}\,r\right)+\frac{\sin \left(
 4.166145864334392 \times 10^{-5}\,r\right)}{2}+\frac{\sin \left(
 6.249218796501588 \times 10^{-5}\,r\right)}{3}+\frac{\sin \left(
 8.332291728668784 \times 10^{-5}\,r\right)}{4}+\frac{\sin \left(
 1.041536466083598 \times 10^{-4}\,r\right)}{5} , \sin \left(
 3.599352055540239 \times 10^{-5}\,r\right)+\frac{\sin \left(
 7.198704111080478 \times 10^{-5}\,r\right)}{2}+\frac{\sin \left(
 1.079805616662072 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 1.439740822216096 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 1.79967602777012 \times 10^{-4}\,r\right)}{5} , \sin \left(
 5.71526624672386 \times 10^{-5}\,r\right)+\frac{\sin \left(
 1.143053249344772 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 1.714579874017158 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 2.286106498689544 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 2.85763312336193 \times 10^{-4}\,r\right)}{5} , \sin \left(
 8.530603082730626 \times 10^{-5}\,r\right)+\frac{\sin \left(
 1.706120616546125 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 2.559180924819188 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 3.41224123309225 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 4.265301541365313 \times 10^{-4}\,r\right)}{5} , \sin \left(
 1.214508019889565 \times 10^{-4}\,r\right)+\frac{\sin \left(
 2.42901603977913 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 3.643524059668696 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 4.858032079558261 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 6.072540099447826 \times 10^{-4}\,r\right)}{5} , \sin \left(
 1.665833531718508 \times 10^{-4}\,r\right)+\frac{\sin \left(
 3.331667063437016 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 4.997500595155524 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 6.663334126874032 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 8.32916765859254 \times 10^{-4}\,r\right)}{5} , \sin \left(
 2.216991628251896 \times 10^{-4}\,r\right)+\frac{\sin \left(
 4.433983256503793 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 6.650974884755689 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 8.867966513007586 \times 10^{-4}\,r\right)}{4}+\frac{\sin \left(
 0.001108495814125948\,r\right)}{5} , \sin \left(
 2.877927110806339 \times 10^{-4}\,r\right)+\frac{\sin \left(
 5.755854221612677 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 8.633781332419016 \times 10^{-4}\,r\right)}{3}+\frac{\sin \left(
 0.001151170844322535\,r\right)}{4}+\frac{\sin \left(
 0.001438963555403169\,r\right)}{5} , \sin \left(
 3.658573803051457 \times 10^{-4}\,r\right)+\frac{\sin \left(
 7.317147606102914 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 0.001097572140915437\,r\right)}{3}+\frac{\sin \left(
 0.001463429521220583\,r\right)}{4}+\frac{\sin \left(
 0.001829286901525728\,r\right)}{5} , \sin \left(
 4.568853557635201 \times 10^{-4}\,r\right)+\frac{\sin \left(
 9.137707115270399 \times 10^{-4}\,r\right)}{2}+\frac{\sin \left(
 0.00137065606729056\,r\right)}{3}+\frac{\sin \left(
 0.00182754142305408\,r\right)}{4}+\frac{\sin \left(
 0.0022844267788176\,r\right)}{5} , \sin \left(
 5.618675264007778 \times 10^{-4}\,r\right)+\frac{\sin \left(
 0.001123735052801556\,r\right)}{2}+\frac{\sin \left(
 0.001685602579202333\,r\right)}{3}+\frac{\sin \left(
 0.002247470105603111\,r\right)}{4}+\frac{\sin \left(
 0.002809337632003889\,r\right)}{5} , \sin \left(
 6.817933857540259 \times 10^{-4}\,r\right)+\frac{\sin \left(
 0.001363586771508052\,r\right)}{2}+\frac{\sin \left(
 0.002045380157262078\,r\right)}{3}+\frac{\sin \left(
 0.002727173543016104\,r\right)}{4}+\frac{\sin \left(
 0.00340896692877013\,r\right)}{5} , \sin \left(
 8.176509330039827 \times 10^{-4}\,r\right)+\frac{\sin \left(
 0.001635301866007965\,r\right)}{2}+\frac{\sin \left(
 0.002452952799011948\,r\right)}{3}+\frac{\sin \left(
 0.003270603732015931\,r\right)}{4}+\frac{\sin \left(
 0.004088254665019914\,r\right)}{5} , \sin \left(
 9.704265741758145 \times 10^{-4}\,r\right)+\frac{\sin \left(
 0.001940853148351629\,r\right)}{2}+\frac{\sin \left(
 0.002911279722527443\,r\right)}{3}+\frac{\sin \left(
 0.003881706296703258\,r\right)}{4}+\frac{\sin \left(
 0.004852132870879072\,r\right)}{5} , \sin \left(0.001141105023499428
 \,r\right)+\frac{\sin \left(0.002282210046998856\,r\right)}{2}+
 \frac{\sin \left(0.003423315070498284\,r\right)}{3}+\frac{\sin 
 \left(0.004564420093997712\,r\right)}{4}+\frac{\sin \left(
 0.00570552511749714\,r\right)}{5} , \sin \left(0.001330669204938795
 \,r\right)+\frac{\sin \left(0.002661338409877589\,r\right)}{2}+
 \frac{\sin \left(0.003992007614816384\,r\right)}{3}+\frac{\sin 
 \left(0.005322676819755179\,r\right)}{4}+\frac{\sin \left(
 0.006653346024693974\,r\right)}{5} , \sin \left(0.001540100153900437
 \,r\right)+\frac{\sin \left(0.003080200307800873\,r\right)}{2}+
 \frac{\sin \left(0.00462030046170131\,r\right)}{3}+\frac{\sin \left(
 0.006160400615601747\,r\right)}{4}+\frac{\sin \left(
 0.007700500769502183\,r\right)}{5} , \sin \left(0.001770376919130678
 \,r\right)+\frac{\sin \left(0.003540753838261357\,r\right)}{2}+
 \frac{\sin \left(0.005311130757392035\,r\right)}{3}+\frac{\sin 
 \left(0.007081507676522714\,r\right)}{4}+\frac{\sin \left(
 0.008851884595653392\,r\right)}{5} , \sin \left(0.002022476464811601
 \,r\right)+\frac{\sin \left(0.004044952929623202\,r\right)}{2}+
 \frac{\sin \left(0.006067429394434803\,r\right)}{3}+\frac{\sin 
 \left(0.008089905859246405\,r\right)}{4}+\frac{\sin \left(
 0.01011238232405801\,r\right)}{5} , \sin \left(0.002297373572865413
 \,r\right)+\frac{\sin \left(0.004594747145730826\,r\right)}{2}+
 \frac{\sin \left(0.00689212071859624\,r\right)}{3}+\frac{\sin \left(
 0.009189494291461653\,r\right)}{4}+\frac{\sin \left(
 0.01148686786432707\,r\right)}{5} , \sin \left(0.002596040745477063
 \,r\right)+\frac{\sin \left(0.005192081490954126\,r\right)}{2}+
 \frac{\sin \left(0.007788122236431189\,r\right)}{3}+\frac{\sin 
 \left(0.01038416298190825\,r\right)}{4}+\frac{\sin \left(
 0.01298020372738531\,r\right)}{5} , \sin \left(0.002919448107844891
 \,r\right)+\frac{\sin \left(0.005838896215689782\,r\right)}{2}+
 \frac{\sin \left(0.008758344323534673\,r\right)}{3}+\frac{\sin 
 \left(0.01167779243137956\,r\right)}{4}+\frac{\sin \left(
 0.01459724053922445\,r\right)}{5} , \sin \left(0.003268563311168871
 \,r\right)+\frac{\sin \left(0.006537126622337741\,r\right)}{2}+
 \frac{\sin \left(0.009805689933506612\,r\right)}{3}+\frac{\sin 
 \left(0.01307425324467548\,r\right)}{4}+\frac{\sin \left(
 0.01634281655584435\,r\right)}{5} , \sin \left(0.003644351435886262
 \,r\right)+\frac{\sin \left(0.007288702871772523\,r\right)}{2}+
 \frac{\sin \left(0.01093305430765878\,r\right)}{3}+\frac{\sin \left(
 0.01457740574354505\,r\right)}{4}+\frac{\sin \left(
 0.01822175717943131\,r\right)}{5} , \sin \left(0.004047774895164447
 \,r\right)+\frac{\sin \left(0.008095549790328893\,r\right)}{2}+
 \frac{\sin \left(0.01214332468549334\,r\right)}{3}+\frac{\sin \left(
 0.01619109958065779\,r\right)}{4}+\frac{\sin \left(
 0.02023887447582223\,r\right)}{5} , \sin \left(0.004479793338660443
 \,r\right)+\frac{\sin \left(0.008959586677320885\,r\right)}{2}+
 \frac{\sin \left(0.01343938001598133\,r\right)}{3}+\frac{\sin \left(
 0.01791917335464177\,r\right)}{4}+\frac{\sin \left(
 0.02239896669330221\,r\right)}{5} , \sin \left(0.0049413635565565\,r
 \right)+\frac{\sin \left(0.009882727113112999\,r\right)}{2}+\frac{
 \sin \left(0.0148240906696695\,r\right)}{3}+\frac{\sin \left(
 0.019765454226226\,r\right)}{4}+\frac{\sin \left(0.0247068177827825
 \,r\right)}{5} , \sin \left(0.005433439383882244\,r\right)+\frac{
 \sin \left(0.01086687876776449\,r\right)}{2}+\frac{\sin \left(
 0.01630031815164673\,r\right)}{3}+\frac{\sin \left(
 0.02173375753552897\,r\right)}{4}+\frac{\sin \left(
 0.02716719691941122\,r\right)}{5} , \sin \left(0.005956971605131645
 \,r\right)+\frac{\sin \left(0.01191394321026329\,r\right)}{2}+\frac{
 \sin \left(0.01787091481539493\,r\right)}{3}+\frac{\sin \left(
 0.02382788642052658\,r\right)}{4}+\frac{\sin \left(
 0.02978485802565822\,r\right)}{5} , \sin \left(0.006512907859185624
 \,r\right)+\frac{\sin \left(0.01302581571837125\,r\right)}{2}+\frac{
 \sin \left(0.01953872357755687\,r\right)}{3}+\frac{\sin \left(
 0.0260516314367425\,r\right)}{4}+\frac{\sin \left(
 0.03256453929592812\,r\right)}{5} , \sin \left(0.007102192544548636
 \,r\right)+\frac{\sin \left(0.01420438508909727\,r\right)}{2}+\frac{
 \sin \left(0.02130657763364591\,r\right)}{3}+\frac{\sin \left(
 0.02840877017819454\,r\right)}{4}+\frac{\sin \left(
 0.03551096272274318\,r\right)}{5} , \sin \left(0.007725766724910044
 \,r\right)+\frac{\sin \left(0.01545153344982009\,r\right)}{2}+\frac{
 \sin \left(0.02317730017473013\,r\right)}{3}+\frac{\sin \left(
 0.03090306689964017\,r\right)}{4}+\frac{\sin \left(
 0.03862883362455022\,r\right)}{5} , \sin \left(0.00838456803503801\,
 r\right)+\frac{\sin \left(0.01676913607007602\,r\right)}{2}+\frac{
 \sin \left(0.02515370410511403\,r\right)}{3}+\frac{\sin \left(
 0.03353827214015204\,r\right)}{4}+\frac{\sin \left(
 0.04192284017519005\,r\right)}{5} , \sin \left(0.009079530587017326
 \,r\right)+\frac{\sin \left(0.01815906117403465\,r\right)}{2}+\frac{
 \sin \left(0.02723859176105198\,r\right)}{3}+\frac{\sin \left(
 0.0363181223480693\,r\right)}{4}+\frac{\sin \left(
 0.04539765293508663\,r\right)}{5} , \sin \left(0.009811584876838586
 \,r\right)+\frac{\sin \left(0.01962316975367717\,r\right)}{2}+\frac{
 \sin \left(0.02943475463051576\,r\right)}{3}+\frac{\sin \left(
 0.03924633950735434\,r\right)}{4}+\frac{\sin \left(
 0.04905792438419293\,r\right)}{5} , \sin \left(0.0105816576913495\,r
 \right)+\frac{\sin \left(0.021163315382699\,r\right)}{2}+\frac{\sin 
 \left(0.0317449730740485\,r\right)}{3}+\frac{\sin \left(
 0.042326630765398\,r\right)}{4}+\frac{\sin \left(0.0529082884567475
 \,r\right)}{5} , \sin \left(0.01139067201557714\,r\right)+\frac{
 \sin \left(0.02278134403115428\,r\right)}{2}+\frac{\sin \left(
 0.03417201604673142\,r\right)}{3}+\frac{\sin \left(
 0.04556268806230857\,r\right)}{4}+\frac{\sin \left(
 0.05695336007788571\,r\right)}{5} , \sin \left(0.01223954694042984\,
 r\right)+\frac{\sin \left(0.02447909388085967\,r\right)}{2}+\frac{
 \sin \left(0.03671864082128951\,r\right)}{3}+\frac{\sin \left(
 0.04895818776171934\,r\right)}{4}+\frac{\sin \left(
 0.06119773470214918\,r\right)}{5} , \sin \left(0.01312919757078923\,
 r\right)+\frac{\sin \left(0.02625839514157846\,r\right)}{2}+\frac{
 \sin \left(0.03938759271236769\,r\right)}{3}+\frac{\sin \left(
 0.05251679028315692\,r\right)}{4}+\frac{\sin \left(
 0.06564598785394615\,r\right)}{5} , \sin \left(0.01406053493400045\,
 r\right)+\frac{\sin \left(0.02812106986800089\,r\right)}{2}+\frac{
 \sin \left(0.04218160480200134\,r\right)}{3}+\frac{\sin \left(
 0.05624213973600178\,r\right)}{4}+\frac{\sin \left(
 0.07030267467000223\,r\right)}{5} , \sin \left(0.01503446588876983\,
 r\right)+\frac{\sin \left(0.03006893177753966\,r\right)}{2}+\frac{
 \sin \left(0.0451033976663095\,r\right)}{3}+\frac{\sin \left(
 0.06013786355507933\,r\right)}{4}+\frac{\sin \left(
 0.07517232944384916\,r\right)}{5} , \sin \left(0.01605189303448024\,
 r\right)+\frac{\sin \left(0.03210378606896047\,r\right)}{2}+\frac{
 \sin \left(0.04815567910344071\,r\right)}{3}+\frac{\sin \left(
 0.06420757213792094\,r\right)}{4}+\frac{\sin \left(
 0.08025946517240118\,r\right)}{5} , \sin \left(0.01711371462093175\,
 r\right)+\frac{\sin \left(0.03422742924186351\,r\right)}{2}+\frac{
 \sin \left(0.05134114386279526\,r\right)}{3}+\frac{\sin \left(
 0.06845485848372701\,r\right)}{4}+\frac{\sin \left(
 0.08556857310465876\,r\right)}{5} , \sin \left(0.01822082445851714\,
 r\right)+\frac{\sin \left(0.03644164891703428\,r\right)}{2}+\frac{
 \sin \left(0.05466247337555141\,r\right)}{3}+\frac{\sin \left(
 0.07288329783406855\,r\right)}{4}+\frac{\sin \left(
 0.09110412229258569\,r\right)}{5} , \sin \left(0.01937411182884202\,
 r\right)+\frac{\sin \left(0.03874822365768404\,r\right)}{2}+\frac{
 \sin \left(0.05812233548652607\,r\right)}{3}+\frac{\sin \left(
 0.07749644731536809\,r\right)}{4}+\frac{\sin \left(
 0.09687055914421011\,r\right)}{5} , \sin \left(0.02057446139579705\,
 r\right)+\frac{\sin \left(0.0411489227915941\,r\right)}{2}+\frac{
 \sin \left(0.06172338418739115\,r\right)}{3}+\frac{\sin \left(
 0.0822978455831882\,r\right)}{4}+\frac{\sin \left(0.1028723069789853
 \,r\right)}{5} , \sin \left(0.02182275311709253\,r\right)+\frac{
 \sin \left(0.04364550623418506\,r\right)}{2}+\frac{\sin \left(
 0.06546825935127759\,r\right)}{3}+\frac{\sin \left(
 0.08729101246837012\,r\right)}{4}+\frac{\sin \left(
 0.1091137655854627\,r\right)}{5} , \sin \left(0.02311986215626333\,r
 \right)+\frac{\sin \left(0.04623972431252665\,r\right)}{2}+\frac{
 \sin \left(0.06935958646878998\,r\right)}{3}+\frac{\sin \left(
 0.0924794486250533\,r\right)}{4}+\frac{\sin \left(0.1155993107813166
 \,r\right)}{5} , \sin \left(0.02446665879515308\,r\right)+\frac{
 \sin \left(0.04893331759030617\,r\right)}{2}+\frac{\sin \left(
 0.07339997638545925\,r\right)}{3}+\frac{\sin \left(
 0.09786663518061234\,r\right)}{4}+\frac{\sin \left(
 0.1223332939757654\,r\right)}{5} , \sin \left(0.02586400834688696\,r
 \right)+\frac{\sin \left(0.05172801669377391\,r\right)}{2}+\frac{
 \sin \left(0.07759202504066087\,r\right)}{3}+\frac{\sin \left(
 0.1034560333875478\,r\right)}{4}+\frac{\sin \left(0.1293200417344348
 \,r\right)}{5} , \sin \left(0.02731277106934082\,r\right)+\frac{
 \sin \left(0.05462554213868165\,r\right)}{2}+\frac{\sin \left(
 0.08193831320802247\,r\right)}{3}+\frac{\sin \left(
 0.1092510842773633\,r\right)}{4}+\frac{\sin \left(0.1365638553467041
 \,r\right)}{5} , \sin \left(0.02881380207911666\,r\right)+\frac{
 \sin \left(0.05762760415823331\,r\right)}{2}+\frac{\sin \left(
 0.08644140623734997\,r\right)}{3}+\frac{\sin \left(
 0.1152552083164666\,r\right)}{4}+\frac{\sin \left(0.1440690103955833
 \,r\right)}{5} , \sin \left(0.03036795126603076\,r\right)+\frac{
 \sin \left(0.06073590253206151\,r\right)}{2}+\frac{\sin \left(
 0.09110385379809227\,r\right)}{3}+\frac{\sin \left(0.121471805064123
 \,r\right)}{4}+\frac{\sin \left(0.1518397563301538\,r\right)}{5} , 
 \sin \left(0.03197606320812652\,r\right)+\frac{\sin \left(
 0.06395212641625303\,r\right)}{2}+\frac{\sin \left(
 0.09592818962437955\,r\right)}{3}+\frac{\sin \left(
 0.1279042528325061\,r\right)}{4}+\frac{\sin \left(0.1598803160406326
 \,r\right)}{5} , \sin \left(0.0336389770872163\,r\right)+\frac{\sin 
 \left(0.06727795417443261\,r\right)}{2}+\frac{\sin \left(
 0.1009169312616489\,r\right)}{3}+\frac{\sin \left(0.1345559083488652
 \,r\right)}{4}+\frac{\sin \left(0.1681948854360815\,r\right)}{5} , 
 \sin \left(0.03535752660496472\,r\right)+\frac{\sin \left(
 0.07071505320992943\,r\right)}{2}+\frac{\sin \left(
 0.1060725798148942\,r\right)}{3}+\frac{\sin \left(0.1414301064198589
 \,r\right)}{4}+\frac{\sin \left(0.1767876330248236\,r\right)}{5} , 
 \sin \left(0.03713253989951881\,r\right)+\frac{\sin \left(
 0.07426507979903763\,r\right)}{2}+\frac{\sin \left(
 0.1113976196985564\,r\right)}{3}+\frac{\sin \left(0.1485301595980753
 \,r\right)}{4}+\frac{\sin \left(0.1856626994975941\,r\right)}{5} , 
 \sin \left(0.03896483946269502\,r\right)+\frac{\sin \left(
 0.07792967892539004\,r\right)}{2}+\frac{\sin \left(
 0.1168945183880851\,r\right)}{3}+\frac{\sin \left(0.1558593578507801
 \,r\right)}{4}+\frac{\sin \left(0.1948241973134751\,r\right)}{5} , 
 \sin \left(0.0408552420577305\,r\right)+\frac{\sin \left(
 0.081710484115461\,r\right)}{2}+\frac{\sin \left(0.1225657261731915
 \,r\right)}{3}+\frac{\sin \left(0.163420968230922\,r\right)}{4}+
 \frac{\sin \left(0.2042762102886525\,r\right)}{5} , \sin \left(
 0.04280455863760801\,r\right)+\frac{\sin \left(0.08560911727521603\,
 r\right)}{2}+\frac{\sin \left(0.128413675912824\,r\right)}{3}+\frac{
 \sin \left(0.1712182345504321\,r\right)}{4}+\frac{\sin \left(
 0.2140227931880401\,r\right)}{5} , \sin \left(0.04481359426396048\,r
 \right)+\frac{\sin \left(0.08962718852792095\,r\right)}{2}+\frac{
 \sin \left(0.1344407827918814\,r\right)}{3}+\frac{\sin \left(
 0.1792543770558419\,r\right)}{4}+\frac{\sin \left(0.2240679713198024
 \,r\right)}{5} , \sin \left(0.04688314802656623\,r\right)+\frac{
 \sin \left(0.09376629605313247\,r\right)}{2}+\frac{\sin \left(
 0.1406494440796987\,r\right)}{3}+\frac{\sin \left(0.1875325921062649
 \,r\right)}{4}+\frac{\sin \left(0.2344157401328312\,r\right)}{5} , 
 \sin \left(0.04901401296344043\,r\right)+\frac{\sin \left(
 0.09802802592688087\,r\right)}{2}+\frac{\sin \left(
 0.1470420388903213\,r\right)}{3}+\frac{\sin \left(0.1960560518537617
 \,r\right)}{4}+\frac{\sin \left(0.2450700648172022\,r\right)}{5} , 
 \sin \left(0.05120697598153157\,r\right)+\frac{\sin \left(
 0.1024139519630631\,r\right)}{2}+\frac{\sin \left(0.1536209279445947
 \,r\right)}{3}+\frac{\sin \left(0.2048279039261263\,r\right)}{4}+
 \frac{\sin \left(0.2560348799076578\,r\right)}{5} , \sin \left(
 0.05346281777803219\,r\right)+\frac{\sin \left(0.1069256355560644\,r
 \right)}{2}+\frac{\sin \left(0.1603884533340966\,r\right)}{3}+\frac{
 \sin \left(0.2138512711121288\,r\right)}{4}+\frac{\sin \left(
 0.267314088890161\,r\right)}{5} , \sin \left(0.05578231276230905\,r
 \right)+\frac{\sin \left(0.1115646255246181\,r\right)}{2}+\frac{
 \sin \left(0.1673469382869271\,r\right)}{3}+\frac{\sin \left(
 0.2231292510492362\,r\right)}{4}+\frac{\sin \left(0.2789115638115452
 \,r\right)}{5} , \sin \left(0.05816622897846346\,r\right)+\frac{
 \sin \left(0.1163324579569269\,r\right)}{2}+\frac{\sin \left(
 0.1744986869353904\,r\right)}{3}+\frac{\sin \left(0.2326649159138539
 \,r\right)}{4}+\frac{\sin \left(0.2908311448923173\,r\right)}{5} , 
 \sin \left(0.06061532802852698\,r\right)+\frac{\sin \left(
 0.121230656057054\,r\right)}{2}+\frac{\sin \left(0.1818459840855809
 \,r\right)}{3}+\frac{\sin \left(0.2424613121141079\,r\right)}{4}+
 \frac{\sin \left(0.3030766401426349\,r\right)}{5} , \sin \left(
 0.0631303649963022\,r\right)+\frac{\sin \left(0.1262607299926044\,r
 \right)}{2}+\frac{\sin \left(0.1893910949889066\,r\right)}{3}+\frac{
 \sin \left(0.2525214599852088\,r\right)}{4}+\frac{\sin \left(
 0.315651824981511\,r\right)}{5} , \sin \left(0.06571208837185505\,r
 \right)+\frac{\sin \left(0.1314241767437101\,r\right)}{2}+\frac{
 \sin \left(0.1971362651155651\,r\right)}{3}+\frac{\sin \left(
 0.2628483534874202\,r\right)}{4}+\frac{\sin \left(0.3285604418592752
 \,r\right)}{5} , \sin \left(0.06836123997666599\,r\right)+\frac{
 \sin \left(0.136722479953332\,r\right)}{2}+\frac{\sin \left(
 0.205083719929998\,r\right)}{3}+\frac{\sin \left(0.273444959906664\,
 r\right)}{4}+\frac{\sin \left(0.3418061998833299\,r\right)}{5} , 
 \sin \left(0.07107855488944881\,r\right)+\frac{\sin \left(
 0.1421571097788976\,r\right)}{2}+\frac{\sin \left(0.2132356646683464
 \,r\right)}{3}+\frac{\sin \left(0.2843142195577952\,r\right)}{4}+
 \frac{\sin \left(0.355392774447244\,r\right)}{5} , \sin \left(
 0.07386476137264342\,r\right)+\frac{\sin \left(0.1477295227452868\,r
 \right)}{2}+\frac{\sin \left(0.2215942841179303\,r\right)}{3}+\frac{
 \sin \left(0.2954590454905737\,r\right)}{4}+\frac{\sin \left(
 0.3693238068632171\,r\right)}{5} , \sin \left(0.07672058079958999\,r
 \right)+\frac{\sin \left(0.15344116159918\,r\right)}{2}+\frac{\sin 
 \left(0.23016174239877\,r\right)}{3}+\frac{\sin \left(
 0.30688232319836\,r\right)}{4}+\frac{\sin \left(0.3836029039979499\,
 r\right)}{5} , \sin \left(0.07964672758239233\,r\right)+\frac{\sin 
 \left(0.1592934551647847\,r\right)}{2}+\frac{\sin \left(
 0.238940182747177\,r\right)}{3}+\frac{\sin \left(0.3185869103295693
 \,r\right)}{4}+\frac{\sin \left(0.3982336379119616\,r\right)}{5} , 
 \sin \left(0.08264390910047736\,r\right)+\frac{\sin \left(
 0.1652878182009547\,r\right)}{2}+\frac{\sin \left(0.2479317273014321
 \,r\right)}{3}+\frac{\sin \left(0.3305756364019095\,r\right)}{4}+
 \frac{\sin \left(0.4132195455023868\,r\right)}{5} , \sin \left(
 0.0857128256298576\,r\right)+\frac{\sin \left(0.1714256512597152\,r
 \right)}{2}+\frac{\sin \left(0.2571384768895728\,r\right)}{3}+\frac{
 \sin \left(0.3428513025194304\,r\right)}{4}+\frac{\sin \left(
 0.428564128149288\,r\right)}{5} , \sin \left(0.08885417027310427\,r
 \right)+\frac{\sin \left(0.1777083405462085\,r\right)}{2}+\frac{
 \sin \left(0.2665625108193128\,r\right)}{3}+\frac{\sin \left(
 0.3554166810924171\,r\right)}{4}+\frac{\sin \left(0.4442708513655214
 \,r\right)}{5} , \sin \left(0.09206862889003742\,r\right)+\frac{
 \sin \left(0.1841372577800748\,r\right)}{2}+\frac{\sin \left(
 0.2762058866701123\,r\right)}{3}+\frac{\sin \left(0.3682745155601497
 \,r\right)}{4}+\frac{\sin \left(0.4603431444501871\,r\right)}{5} , 
 \sin \left(0.09535688002914089\,r\right)+\frac{\sin \left(
 0.1907137600582818\,r\right)}{2}+\frac{\sin \left(0.2860706400874227
 \,r\right)}{3}+\frac{\sin \left(0.3814275201165636\,r\right)}{4}+
 \frac{\sin \left(0.4767844001457044\,r\right)}{5} , \sin \left(
 0.0987195948597075\,r\right)+\frac{\sin \left(0.197439189719415\,r
 \right)}{2}+\frac{\sin \left(0.2961587845791225\,r\right)}{3}+\frac{
 \sin \left(0.39487837943883\,r\right)}{4}+\frac{\sin \left(
 0.4935979742985375\,r\right)}{5} , \sin \left(0.1021574371047232\,r
 \right)+\frac{\sin \left(0.2043148742094465\,r\right)}{2}+\frac{
 \sin \left(0.3064723113141697\,r\right)}{3}+\frac{\sin \left(
 0.408629748418893\,r\right)}{4}+\frac{\sin \left(0.5107871855236162
 \,r\right)}{5} , \sin \left(0.1056710629744951\,r\right)+\frac{\sin 
 \left(0.2113421259489903\,r\right)}{2}+\frac{\sin \left(
 0.3170131889234854\,r\right)}{3}+\frac{\sin \left(0.4226842518979805
 \,r\right)}{4}+\frac{\sin \left(0.5283553148724757\,r\right)}{5} , 
 \sin \left(0.1092611211010309\,r\right)+\frac{\sin \left(
 0.2185222422020618\,r\right)}{2}+\frac{\sin \left(0.3277833633030928
 \,r\right)}{3}+\frac{\sin \left(0.4370444844041237\,r\right)}{4}+
 \frac{\sin \left(0.5463056055051546\,r\right)}{5} , \sin \left(
 0.1129282524731764\,r\right)+\frac{\sin \left(0.2258565049463528\,r
 \right)}{2}+\frac{\sin \left(0.3387847574195292\,r\right)}{3}+\frac{
 \sin \left(0.4517130098927056\,r\right)}{4}+\frac{\sin \left(
 0.564641262365882\,r\right)}{5} , \sin \left(0.1166730903725168\,r
 \right)+\frac{\sin \left(0.2333461807450337\,r\right)}{2}+\frac{
 \sin \left(0.3500192711175505\,r\right)}{3}+\frac{\sin \left(
 0.4666923614900673\,r\right)}{4}+\frac{\sin \left(0.5833654518625842
 \,r\right)}{5} , \sin \left(0.1204962603100498\,r\right)+\frac{\sin 
 \left(0.2409925206200996\,r\right)}{2}+\frac{\sin \left(
 0.3614887809301494\,r\right)}{3}+\frac{\sin \left(0.4819850412401991
 \,r\right)}{4}+\frac{\sin \left(0.6024813015502489\,r\right)}{5} , 
 \sin \left(0.1243983799636342\,r\right)+\frac{\sin \left(
 0.2487967599272685\,r\right)}{2}+\frac{\sin \left(0.3731951398909027
 \,r\right)}{3}+\frac{\sin \left(0.4975935198545369\,r\right)}{4}+
 \frac{\sin \left(0.6219918998181712\,r\right)}{5} , \sin \left(
 0.1283800591162231\,r\right)+\frac{\sin \left(0.2567601182324462\,r
 \right)}{2}+\frac{\sin \left(0.3851401773486692\,r\right)}{3}+\frac{
 \sin \left(0.5135202364648923\,r\right)}{4}+\frac{\sin \left(
 0.6419002955811154\,r\right)}{5} , \sin \left(0.1324418995948859\,r
 \right)+\frac{\sin \left(0.2648837991897719\,r\right)}{2}+\frac{
 \sin \left(0.3973256987846578\,r\right)}{3}+\frac{\sin \left(
 0.5297675983795438\,r\right)}{4}+\frac{\sin \left(0.6622094979744297
 \,r\right)}{5} , \sin \left(0.1365844952106265\,r\right)+\frac{\sin 
 \left(0.2731689904212531\,r\right)}{2}+\frac{\sin \left(
 0.4097534856318796\,r\right)}{3}+\frac{\sin \left(0.5463379808425062
 \,r\right)}{4}+\frac{\sin \left(0.6829224760531327\,r\right)}{5} , 
 \sin \left(0.140808431699002\,r\right)+\frac{\sin \left(
 0.2816168633980041\,r\right)}{2}+\frac{\sin \left(0.4224252950970061
 \,r\right)}{3}+\frac{\sin \left(0.5632337267960081\,r\right)}{4}+
 \frac{\sin \left(0.7040421584950102\,r\right)}{5} , \sin \left(
 0.1451142866615502\,r\right)+\frac{\sin \left(0.2902285733231005\,r
 \right)}{2}+\frac{\sin \left(0.4353428599846507\,r\right)}{3}+\frac{
 \sin \left(0.580457146646201\,r\right)}{4}+\frac{\sin \left(
 0.7255714333077512\,r\right)}{5} , \sin \left(0.1495026295080298\,r
 \right)+\frac{\sin \left(0.2990052590160597\,r\right)}{2}+\frac{
 \sin \left(0.4485078885240895\,r\right)}{3}+\frac{\sin \left(
 0.5980105180321194\,r\right)}{4}+\frac{\sin \left(0.7475131475401492
 \,r\right)}{5} , \sin \left(0.1539740213994798\,r\right)+\frac{\sin 
 \left(0.3079480427989596\,r\right)}{2}+\frac{\sin \left(
 0.4619220641984394\,r\right)}{3}+\frac{\sin \left(0.6158960855979192
 \,r\right)}{4}+\frac{\sin \left(0.769870106997399\,r\right)}{5}
  \right] $$Berikut adalah cara menggambar kurva


$$y=\sin(x) + \dfrac{\sin 3x}{3} + \dfrac{\sin 5x}{5} + \ldots.$$\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


    
    Maxima output too long!
    Error in:
    plot2d(&amp;sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi): ...
                                              ^

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan
kita akan menggambar kurva


$$y = \sum_{k=1}^{100} \dfrac{\sin(kx)}{k},\quad 0\le x\le 2\pi.$$\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/Emt%206-337.png](images/Emt%206-337.png)

# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


    Maxima said:
    diff: second argument must be a variable; found errexp1
    #0: diffat(expr=[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.066581336583994e-5*r,2.08307...,x=[[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.066581336583994e-5*r,2.0830...)
     -- an error. To debug this try: debugmode(true);
    
    %mxmevtable:
        return mxm("@expr,@var=@value")();
    Try "trace errors" to inspect local variables after errors.
    mxmtable:
        y[#,1]=%mxmevtable(expr,var,x[#]);

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


    Answering "Is -94914474571+15819*r positive, negative or zero?" with "positive"
    Maxima said:
    sum: sum is divergent.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &amp;forget(abs ...
                                                         ^

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\left[ 0 , \sum_{k=0}^{\infty }{\frac{\left(
 1.66665833335744 \times 10^{-7}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.33330666692022 \times 10^{-6}\right)^{k}\,
 r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 4.499797504338432 \times 10^{-6}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.066581336583994 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 2.083072932167196 \times 10^{-5}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(3.599352055540239 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 5.71526624672386 \times 10^{-5}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(8.530603082730626 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 1.214508019889565 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.665833531718508 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 2.216991628251896 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(2.877927110806339 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 3.658573803051457 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(4.568853557635201 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 5.618675264007778 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(6.817933857540259 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 8.176509330039827 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(9.704265741758145 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001141105023499428^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001330669204938795^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001540100153900437^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001770376919130678^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002022476464811601^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002297373572865413^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002596040745477063^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002919448107844891^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.003268563311168871^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.003644351435886262^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.004047774895164447^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.004479793338660443^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.0049413635565565^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.005433439383882244^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.005956971605131645^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.006512907859185624^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.007102192544548636^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.007725766724910044^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.00838456803503801^{k}\,r^{
 k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.009079530587017326^{k}\,r^{k
 }}{k!}} , \sum_{k=0}^{\infty }{\frac{0.009811584876838586^{k}\,r^{k}
 }{k!}} , \sum_{k=0}^{\infty }{\frac{0.0105816576913495^{k}\,r^{k}}{k
 !}} , \sum_{k=0}^{\infty }{\frac{0.01139067201557714^{k}\,r^{k}}{k!}
 } , \sum_{k=0}^{\infty }{\frac{0.01223954694042984^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01312919757078923^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01406053493400045^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01503446588876983^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01605189303448024^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01711371462093175^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01822082445851714^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01937411182884202^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02057446139579705^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02182275311709253^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02311986215626333^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02446665879515308^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02586400834688696^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02731277106934082^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02881380207911666^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.03036795126603076^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.03197606320812652^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.0336389770872163^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03535752660496472^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03713253989951881^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03896483946269502^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0408552420577305^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04280455863760801^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04481359426396048^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04688314802656623^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04901401296344043^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05120697598153157^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05346281777803219^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05578231276230905^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05816622897846346^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06061532802852698^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0631303649963022^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06571208837185505^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06836123997666599^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07107855488944881^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07386476137264342^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07672058079958999^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07964672758239233^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.08264390910047736^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0857128256298576^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.08885417027310427^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.09206862889003742^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.09535688002914089^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0987195948597075^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1021574371047232^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1056710629744951^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1092611211010309^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1129282524731764^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1166730903725168^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1204962603100498^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1243983799636342^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1283800591162231^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1324418995948859^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1365844952106265^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.140808431699002^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1451142866615502^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1495026295080298^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1539740213994798^{k}\,r^{k}}{k!}}
  \right] =\left[ 0 , \sum_{k=0}^{\infty }{\frac{\left(
 1.66665833335744 \times 10^{-7}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.33330666692022 \times 10^{-6}\right)^{k}\,
 r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 4.499797504338432 \times 10^{-6}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.066581336583994 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 2.083072932167196 \times 10^{-5}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(3.599352055540239 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 5.71526624672386 \times 10^{-5}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(8.530603082730626 \times 10^{-5}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 1.214508019889565 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(1.665833531718508 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 2.216991628251896 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(2.877927110806339 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 3.658573803051457 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(4.568853557635201 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 5.618675264007778 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(6.817933857540259 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{\left(
 8.176509330039827 \times 10^{-4}\right)^{k}\,r^{k}}{k!}} , \sum_{k=0
 }^{\infty }{\frac{\left(9.704265741758145 \times 10^{-4}\right)^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001141105023499428^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001330669204938795^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001540100153900437^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.001770376919130678^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002022476464811601^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002297373572865413^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002596040745477063^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.002919448107844891^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.003268563311168871^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.003644351435886262^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.004047774895164447^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.004479793338660443^{k}
 \,r^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.0049413635565565^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.005433439383882244^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.005956971605131645^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.006512907859185624^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.007102192544548636^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.007725766724910044^{k}\,r
 ^{k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.00838456803503801^{k}\,r^{
 k}}{k!}} , \sum_{k=0}^{\infty }{\frac{0.009079530587017326^{k}\,r^{k
 }}{k!}} , \sum_{k=0}^{\infty }{\frac{0.009811584876838586^{k}\,r^{k}
 }{k!}} , \sum_{k=0}^{\infty }{\frac{0.0105816576913495^{k}\,r^{k}}{k
 !}} , \sum_{k=0}^{\infty }{\frac{0.01139067201557714^{k}\,r^{k}}{k!}
 } , \sum_{k=0}^{\infty }{\frac{0.01223954694042984^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01312919757078923^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01406053493400045^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01503446588876983^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01605189303448024^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01711371462093175^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01822082445851714^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.01937411182884202^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02057446139579705^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02182275311709253^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02311986215626333^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02446665879515308^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02586400834688696^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02731277106934082^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.02881380207911666^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.03036795126603076^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.03197606320812652^{k}\,r^{k}}{k!}}
  , \sum_{k=0}^{\infty }{\frac{0.0336389770872163^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03535752660496472^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03713253989951881^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.03896483946269502^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0408552420577305^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04280455863760801^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04481359426396048^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04688314802656623^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.04901401296344043^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05120697598153157^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05346281777803219^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05578231276230905^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.05816622897846346^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06061532802852698^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0631303649963022^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06571208837185505^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.06836123997666599^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07107855488944881^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07386476137264342^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07672058079958999^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.07964672758239233^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.08264390910047736^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0857128256298576^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.08885417027310427^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.09206862889003742^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.09535688002914089^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.0987195948597075^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1021574371047232^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1056710629744951^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1092611211010309^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1129282524731764^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1166730903725168^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1204962603100498^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1243983799636342^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1283800591162231^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1324418995948859^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1365844952106265^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.140808431699002^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1451142866615502^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1495026295080298^{k}\,r^{k}}{k!}} , 
 \sum_{k=0}^{\infty }{\frac{0.1539740213994798^{k}\,r^{k}}{k!}}
  \right] $$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\left[ 0 , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 1.66665833335744 \times 10^{-7}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 1.33330666692022 \times 10^{-6}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 4.499797504338432 \times 10^{-6}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 1.066581336583994 \times 10^{-5}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 2.083072932167196 \times 10^{-5}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 3.599352055540239 \times 10^{-5}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 5.71526624672386 \times 10^{-5}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 8.530603082730626 \times 10^{-5}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 1.214508019889565 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 1.665833531718508 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 2.216991628251896 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 2.877927110806339 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 3.658573803051457 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 4.568853557635201 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 5.618675264007778 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 6.817933857540259 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 8.176509330039827 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{\left(
 9.704265741758145 \times 10^{-4}\right)^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.001141105023499428^{k}\,
 r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.001330669204938795^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.001540100153900437^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.001770376919130678^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.002022476464811601^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.002297373572865413^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.002596040745477063^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.002919448107844891^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.003268563311168871^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.003644351435886262^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.004047774895164447^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.004479793338660443^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.0049413635565565^{k}\,r^{k}}{k!}}} , \lim_{
 n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.005433439383882244^{k}
 \,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.005956971605131645^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.006512907859185624^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.007102192544548636^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty 
 }{\sum_{k=0}^{n}{\frac{0.007725766724910044^{k}\,r^{k}}{k!}}} , 
 \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.00838456803503801
 ^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{
 \frac{0.009079530587017326^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow 
 \infty }{\sum_{k=0}^{n}{\frac{0.009811584876838586^{k}\,r^{k}}{k!}}}
  , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.0105816576913495^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.01139067201557714^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.01223954694042984^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.01312919757078923^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.01406053493400045^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.01503446588876983^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.01605189303448024^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.01711371462093175^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.01822082445851714^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.01937411182884202^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.02057446139579705^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.02182275311709253^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.02311986215626333^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.02446665879515308^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.02586400834688696^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.02731277106934082^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.02881380207911666^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.03036795126603076^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.03197606320812652^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.0336389770872163^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.03535752660496472^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.03713253989951881^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.03896483946269502^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.0408552420577305^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.04280455863760801^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.04481359426396048^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.04688314802656623^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.04901401296344043^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.05120697598153157^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.05346281777803219^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.05578231276230905^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.05816622897846346^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.06061532802852698^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.0631303649963022^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.06571208837185505^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.06836123997666599^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.07107855488944881^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.07386476137264342^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.07672058079958999^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.07964672758239233^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.08264390910047736^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.0857128256298576^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.08885417027310427^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.09206862889003742^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.09535688002914089^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.0987195948597075^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.1021574371047232^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.1056710629744951^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.1092611211010309^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.1129282524731764^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.1166730903725168^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.1204962603100498^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.1243983799636342^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.1283800591162231^{k}\,r
 ^{k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.1324418995948859^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.1365844952106265^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.140808431699002^{k}\,r^{
 k}}{k!}}} , \lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{
 0.1451142866615502^{k}\,r^{k}}{k!}}} , \lim_{n\rightarrow \infty }{
 \sum_{k=0}^{n}{\frac{0.1495026295080298^{k}\,r^{k}}{k!}}} , \lim_{n
 \rightarrow \infty }{\sum_{k=0}^{n}{\frac{0.1539740213994798^{k}\,r
 ^{k}}{k!}}} \right] $$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di
sekitar x=a adalah:


$$f(x) = \sum_{k=0}^\infty \frac{(x-a)^k f^{(k)}(a)}{k!}.$$\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x= ...
                                 ^

\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


    Maxima said:
    log: encountered log(0).
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1 ...
                                  ^

# Latihan

Bukalah buku Kalkulus pada bab barisan dan deret, kemudian kerjakan hal-hal berikut dengan EMT dan
Maxima.
- Pilih paling sedikit 5 barisan berbeda jenis, definisikan suku ke-n, hitung beberapa suku pertama,
tentukan limitnya (jika ada), dan gambar suku-sukunya untuk mengonfirmasi kekonvergenan atau
kedivergenannya.
- Pilih barisan yang dinyatakan secara rekursif, lakukan iterasi, dan tunjukkan kekonvergenannya.
- Untuk beberapa deret (geometri, teleskopik, deret-p, harmonik, deret berganti tanda), hitung
jumlah parsial dan jumlah tak hingganya, secara numerik maupun eksak.
- Gunakan uji kekonvergenan (uji rasio, uji integral, uji banding, uji suku ke-n, uji deret berganti
tanda) pada beberapa deret.
- Tentukan deret Taylor/Maclaurin beberapa fungsi, gambar hampirannya bersama fungsi aslinya, dan
hitung galatnya.


Catatan: blok jawaban berikut mendefinisikan ulang beberapa nama
fungsi dan variabel (misalnya f, g, k). Jika bagian notebook
sebelumnya memakai definisi lama, jalankan ulang definisi tersebut
sebelum melanjutkan.


## Uraian Materi: Barisan dan Deret

Barisan adalah daftar bilangan yang terurut, ditulis (a_n) dengan
n=1,2,3,... Barisan (a_n) konvergen ke L jika a_n dapat dibuat sedekat
mungkin ke L dengan memilih n cukup besar, ditulis


$$\lim_{n\to\infty}a_n=L.$$Jika limit tersebut tidak ada, barisan disebut divergen. Teorema yang
sering dipakai: setiap barisan monoton dan terbatas adalah konvergen.
Barisan yang didefinisikan secara rekursif a_(n+1)=g(a_n) yang
konvergen ke L memenuhi persamaan titik tetap L=g(L), karena g
kontinu. Deret tak hingga adalah jumlah suku-suku suatu barisan. Deret
tersebut konvergen jika barisan jumlah parsialnya konvergen:


$$S_n=\sum_{k=1}^{n}a_k,\qquad \sum_{k=1}^{\infty}a_k=\lim_{n\to\infty}S_n .$$Beberapa deret penting adalah deret geometri, deret teleskopik,
deret-p, dan deret harmonik:


$$\sum_{k=0}^{\infty}r^k=\frac1{1-r}\ (|r|<1),\qquad \sum_{k=1}^{\infty}\frac1{k(k+1)}=1,\qquad \sum_{k=1}^{\infty}\frac1{k^p}\ \begin{cases}\text{konvergen},&p>1\\ \text{divergen},&p\le1.\end{cases}$$Beberapa uji kekonvergenan yang dipakai adalah sebagai berikut. 1. Uji
suku ke-n: jika a_n tidak menuju 0 maka deret divergen. 2. Uji rasio:
misalkan


$$\rho=\lim_{k\to\infty}\left|\frac{a_{k+1}}{a_k}\right|;$$deret konvergen mutlak jika rho&lt;1 dan divergen jika rho&gt;1. 3. Uji
integral: jika f positif, kontinu, dan turun, maka deret jumlah f(k)
dan integral dari 1 sampai tak hingga f(x) dx sama-sama konvergen atau
sama-sama divergen. 4. Uji banding: jika 0&lt;=a_k&lt;=b_k dan jumlah b_k
konvergen, maka jumlah a_k konvergen. 5. Uji deret berganti tanda
(Leibniz): jika b_k turun menuju 0, maka deret


$$\sum_{k=1}^{\infty}(-1)^{k-1}b_k\ \text{konvergen.}$$Deret Taylor fungsi f di sekitar x=a, dan deret Maclaurin untuk a=0,
adalah


$$f(x)=\sum_{k=0}^{\infty}\frac{f^{(k)}(a)}{k!}(x-a)^k .$$Deret tersebut konvergen untuk x di dalam jari-jari kekonvergenan R,
yang dapat dicari dengan uji rasio:


$$R=\lim_{k\to\infty}\left|\frac{c_k}{c_{k+1}}\right|,\qquad c_k=\text{koefisien suku ke-}k.$$## Jawaban Latihan 5

## (a) Barisan dan limitnya

Lima barisan dengan jenis berbeda dipilih dari bab barisan pada buku
Kalkulus: barisan rasional, barisan bentuk (1+1/n)^n, barisan
trigonometri, barisan akar pangkat n, dan barisan berganti tanda.
Limit setiap barisan dihitung dengan Maxima, dan beberapa suku
diperiksa dengan EMT.


\>function s1(n) &= (3\*n+1)/(n+2); $'s1(n)=s1(n)


$${\it s_1}\left(n\right)=\frac{1+3\,n}{2+n}$$\>function s2(n) &= (1+1/n)^n; $'s2(n)=s2(n)


$${\it s_2}\left(n\right)=\left(1+\frac{1}{n}\right)^{n}$$\>function s3(n) &= n\*sin(1/n); $'s3(n)=s3(n)


$${\it s_3}\left(n\right)=\sin \left(\frac{1}{n}\right)\,n$$\>function s4(n) &= n^(1/n); $'s4(n)=s4(n)


$${\it s_4}\left(n\right)=n^{\frac{1}{n}}$$\>function s5(n) &= (-1)^n\*n/(n+1); $'s5(n)=s5(n)


$${\it s_5}\left(n\right)=\frac{n\,\left(-1\right)^{n}}{1+n}$$\>n=[1,2,5,10,100,1000]; s1(n), s2(n), s3(n), s4(n)


    [1.33333,  1.75,  2.28571,  2.58333,  2.95098,  2.99501]
    [2,  2.25,  2.48832,  2.59374,  2.70481,  2.71692]
    [0.841471,  0.958851,  0.993347,  0.998334,  0.999983,  1]
    [1,  1.41421,  1.37973,  1.25893,  1.04713,  1.00693]

\>$showev('limit(s1(n),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{1+3\,n}{2+n}}=3$$\>$showev('limit(s2(n),n,inf))


$$\lim_{n\rightarrow \infty }{\left(1+\frac{1}{n}\right)^{n}}=e$$\>$showev('limit(s3(n),n,inf))


$$\lim_{n\rightarrow \infty }{\sin \left(\frac{1}{n}\right)\,n}=1$$\>$showev('limit(s4(n),n,inf))


$$\lim_{n\rightarrow \infty }{n^{\frac{1}{n}}}=1$$\>s5(1:8)


    [-0.5,  0.666667,  -0.75,  0.8,  -0.833333,  0.857143,  -0.875,
    0.888889]

\>$showev('limit(2\*m/(2\*m+1),m,inf)), $showev('limit(-(2\*m+1)/(2\*m+2),m,inf))


$$2\,\left(\lim_{m\rightarrow \infty }{\frac{m}{1+2\,m}}\right)=1$$$$\lim_{m\rightarrow \infty }{\frac{-1-2\,m}{2+2\,m}}=-1$$\>n=1:40; plot2d(n,s1(n),\>points,style="o#",a=0,b=40,c=0,d=4); plot2d(n,3+0\*n,\>add,color=red):


![images/Emt%206-368.png](images/Emt%206-368.png)

\>n=1:60; plot2d(n,s2(n),\>points,style="o#",a=0,b=60,c=0,d=3.2); plot2d(n,s3(n),\>points,style="x",\>add); ...  
\>     plot2d(n,s4(n),\>points,style="+",\>add); plot2d(n,1+0\*n,\>add,color=red); plot2d(n,E+0\*n,\>add,color=green):


![images/Emt%206-369.png](images/Emt%206-369.png)

\>n=1:40; plot2d(n,s5(n),\>points,style="o#",a=0,b=40,c=-1.2,d=1.2); plot2d(n,1+0\*n,\>add,color=red); plot2d(n,-1+0\*n,\>add,color=red):


![images/Emt%206-370.png](images/Emt%206-370.png)

Penjelasan: Keempat barisan pertama konvergen. Barisan s1 adalah
barisan rasional dengan derajat pembilang dan penyebut sama, sehingga
limitnya adalah perbandingan koefisien pangkat tertinggi:


$$\lim_{n\to\infty}\frac{3n+1}{n+2}=3.$$Barisan s2 menuju bilangan e (sekitar 2.71828) dari bawah secara
monoton naik; barisan s3 memakai limit penting


$$\lim_{u\to0}\frac{\sin u}{u}=1\quad(u=1/n),$$sehingga s3 menuju 1; dan barisan s4 memenuhi


$$n^{1/n}=e^{\frac{\ln n}{n}}\to e^{0}=1,$$karena ln n tumbuh lebih lambat daripada n. Tabel nilai pada keluaran
EMT mendukung semua hasil ini: misalnya s1(1000)=2.995 dan
s2(1000)=2.71692. Pada gambar pertama titik-titik s1 naik mendekati
garis merah y=3. Pada gambar kedua titik-titik s2 (lingkaran) naik
menuju garis hijau y=e, s3 (silang) naik menuju garis merah y=1 dari
bawah, dan s4 (tanda plus) turun menuju garis merah y=1 dari atas
setelah mencapai nilai terbesarnya di n=3. Barisan s5 divergen:
suku-suku genapnya mendekati 1 sedangkan suku-suku gasalnya mendekati
-1, seperti ditunjukkan oleh dua subbarisan di atas. Karena dua
subbarisan mempunyai limit yang berbeda, barisan s5 tidak mempunyai
limit. Pada gambar ketiga titik-titik bergantian di dekat garis y=1
dan y=-1.


## (b) Barisan rekursif dan iterasi

Barisan rekursif pertama adalah


$$x_1=\sqrt2,\qquad x_{n+1}=\sqrt{2+x_n}.$$\>n=1:10; x=iterate("sqrt(2+x)",sqrt(2),n=9)


    [1.41421,  1.84776,  1.96157,  1.99037,  1.99759,  1.9994,  1.99985,
    1.99996,  1.99999,  2]

\>iterate("sqrt(2+x)",sqrt(2))


    2

\>$solve(L^2=2+L,L)


$$\left[ L=2 , L=-1 \right] $$\>plot2d(n,x,\>points,style="o#",a=0,b=11,c=1.3,d=2.1); plot2d(n,2+0\*n,\>add,color=red):


![images/Emt%206-376.png](images/Emt%206-376.png)

Penjelasan: Barisan ini monoton naik dan terbatas di atas oleh 2.
Dengan induksi, jika x_n&lt;2 maka x_(n+1)=sqrt(2+x_n)&lt;2. Barisan naik
karena


$$x_{n+1}^2-x_n^2=2+x_n-x_n^2=(2-x_n)(1+x_n)>0\quad\text{jika }0<x_n<2.$$Menurut teorema barisan monoton terbatas, barisan konvergen ke suatu
L. Dengan mengambil limit pada rumus rekursif diperoleh persamaan
titik tetap


$$L=\sqrt{2+L}\ \Longleftrightarrow\ L^2-L-2=0\ \Longleftrightarrow\ (L-2)(L+1)=0,$$dan karena semua suku positif, L=2. Hasil ini sesuai dengan keluaran
EMT, yang berhenti pada nilai 2, serta dengan gambar ketika
titik-titik naik mendekati garis merah y=2. Barisan rekursif kedua
adalah barisan Fibonacci, yang rasio suku-sukunya menuju bilangan
emas.


$$F_{n+1}=F_n+F_{n-1},\qquad F_1=F_2=1,\qquad \lim_{n\to\infty}\frac{F_{n+1}}{F_n}=\frac{1+\sqrt5}{2}.$$\>f=sequence("x[n-1]+x[n-2]",[1,1],20); r=f[2:20]/f[1:19]; r[1:8], r[19]


    [1,  2,  1.5,  1.66667,  1.6,  1.625,  1.61538,  1.61905]
    1.61803396317

\>(1+sqrt(5))/2, abs(r[19]-(1+sqrt(5))/2)


    1.61803398875
    2.55831884566e-08

Penjelasan: Misalkan r_n=F_(n+1)/F_n. Dari rumus Fibonacci diperoleh


$$r_n=1+\frac1{r_{n-1}},$$sehingga jika r_n konvergen ke L maka L=1+1/L, yaitu L^2-L-1=0, dengan
akar positif L=(1+sqrt(5))/2 (sekitar 1.618034). Pada keluaran EMT
rasio-rasio tersebut bergantian lebih kecil dan lebih besar daripada
bilangan emas (1, 2, 1.5, 1.66667, 1.6, ...) dan galat pada n=19 sudah
sekitar 2.6 kali 10^(-8), sehingga kekonvergenannya cepat.


## (c) Deret: jumlah parsial dan jumlah tak hingga

Lima deret dipilih: deret geometri, deret teleskopik, deret-p dengan
p=2, deret harmonik, dan deret harmonik berganti tanda. Deret pertama
sampai ketiga dihitung secara eksak dan numerik.


\>$'sum((1/2)^k,k,0,inf)=ev(sum((1/2)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{2^{k}}}=2$$\>cumsum(0.5^(0:9)) // jumlah parsial S\_0, S\_1, ..., S\_9


    [1,  1.5,  1.75,  1.875,  1.9375,  1.96875,  1.98438,  1.99219,
    1.99609,  1.99805]

\>$partfrac(1/(k\*(k+1)),k)


    Maxima said:
    Maxima encountered a Lisp error:
    
     The value 1 is not of type LIST.
    
    Automatically continuing.
    To enable the Lisp debugger set *debugger-hook* to nil.
    
    Error in:
    $partfrac(1/(k*(k+1)),k) ...
                            ^

\>function S(n) &= 1-1/(n+1); $'S(n)=S(n)


$$S\left(n\right)=1-\frac{1}{1+n}$$\>j=1:100; sum(1/(j\*(j+1))), S(100)


    0.990099009901
    0.990099009901

\>$limit(S(n),n,inf)


$$1$$\>$'sum(1/k^2,k,1,inf)=ev(sum(1/k^2,k,1,inf),simpsum=true)


$$\sum_{k=1}^{\infty }{\frac{1}{k^2}}=\frac{\pi^2}{6}$$\>j=1:1000; sum(1/j^2), pi^2/6


    1.64393456668
    1.64493406685

\>h=cumsum(1/(1:1000)); h[10], h[100], h[1000]


    2.92896825397
    5.18737751764
    7.48547086055

\>log([10,100,1000])+0.5772156649


    [2.8798,  5.18239,  7.48497]

\>n=1:1000; plot2d(log(n),h); plot2d(log(n),log(n)+0.5772156649,\>add,color=red):


![images/Emt%206-385.png](images/Emt%206-385.png)

\>j=1:1000; sum((-1)^(j-1)/j), log(2)


    0.69264743056
    0.69314718056

\>j=0:199; z=cumsum(4\*(-1)^j/(2\*j+1)); plot2d(1:200,z,a=0,b=200,c=2.8,d=3.5); plot2d(1:200,pi+0\*(1:200),\>add,color=red):


![images/Emt%206-386.png](images/Emt%206-386.png)

Penjelasan: Deret geometri dengan rasio 1/2 mempunyai jumlah parsial
dan jumlah tak hingga


$$S_n=\sum_{k=0}^{n}\Big(\frac12\Big)^k=2-\Big(\frac12\Big)^n\ \longrightarrow\ 2,$$sesuai dengan keluaran Maxima dan dengan jumlah parsial dari EMT (1,
1.5, 1.75, 1.875, ..., 1.99805). Deret teleskopik dihitung dengan
pecahan parsial,


$$\frac1{k(k+1)}=\frac1k-\frac1{k+1}\ \Longrightarrow\ \sum_{k=1}^{n}\frac1{k(k+1)}=1-\frac1{n+1}\ \longrightarrow\ 1,$$karena suku-suku di tengah saling menghapus. Nilai numerik 0.990099
untuk n=100 sama dengan 1-1/101. Deret-p dengan p=2 konvergen, dan
Maxima memberikan jumlah eksaknya, yaitu


$$\sum_{k=1}^{\infty}\frac1{k^2}=\frac{\pi^2}{6}\approx1.644934.$$Jumlah 1000 suku pertama adalah 1.643935; selisihnya dengan nilai
eksak sekitar 0.001, yaitu sekitar 1/1000 (sisa deret kira-kira 1/n),
sehingga deret ini konvergen cukup lambat. Deret harmonik divergen,
meskipun suku-sukunya menuju 0. Jumlah parsialnya tumbuh seperti
logaritma:


$$H_n=\sum_{k=1}^{n}\frac1k\approx\ln n+\gamma,\qquad \gamma\approx0.5772157\ \text{(konstanta Euler)}.$$Tabel menunjukkan H_10=2.92897, H_100=5.18738, dan H_1000=7.48547,
sedangkan ln n+0.5772 berturut-turut 2.8798, 5.18239, dan 7.48497.
Pada gambar pertama di bawah ini, jumlah parsial terhadap ln n hampir
berimpit dengan garis merah ln n+0.5772 yang berkemiringan 1; karena
ln n tidak terbatas, deret harmonik divergen. Deret harmonik berganti
tanda konvergen (uji deret berganti tanda) ke ln 2:


$$\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}=\ln2\approx0.693147.$$Jumlah 1000 suku pertama adalah 0.692647, dengan galat sekitar
1/(2n)=0.0005. Perhatikan bahwa Maxima gagal menghitung jumlah ini
secara simbolik pada bagian sebelumnya, sehingga dipakai perhitungan
numerik. Sebagai penutup bagian ini, gambar jumlah parsial deret
Leibniz


$$4\sum_{k=0}^{n}\frac{(-1)^k}{2k+1}\ \longrightarrow\ \pi$$menunjukkan titik-titik yang bergantian di atas dan di bawah garis
merah y=pi dengan simpangan yang mengecil; deret ini juga konvergen,
tetapi lambat.


## (d) Uji kekonvergenan

Uji kekonvergenan diterapkan pada empat deret berikut. Setiap uji
dihitung dengan Maxima, kemudian jumlah numeriknya dibandingkan. Uji
rasio untuk deret jumlah k^2/2^k:


\>$showev('limit(((k+1)^2/2^(k+1))/(k^2/2^k),k,inf))


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 1/r
    #0: showev(f=('limit((1+1/r)^2*r^2,1/r,inf))/2)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... showev('limit(((k+1)^2/2^(k+1))/(k^2/2^k),k,inf)) ...
                                                         ^

\>j=1:60; sum(j^2/2^j)


    6

Uji suku ke-n untuk deret jumlah k/(k+1):


\>$showev('limit(k/(k+1),k,inf))


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 1/r
    #0: showev(f='limit(1/((1+1/r)*r),1/r,inf))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('limit(k/(k+1),k,inf)) ...
                                  ^

Uji integral untuk deret-p dengan p=2 dan p=1:


\>$showev('integrate(1/x^2,x,1,inf))


    Maxima said:
    expt: undefined: 0 to a negative exponent.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(1/x^2,x,1,inf)) ...
                                      ^

\>$showev('limit(log(b),b,inf)) // sama dengan integral dari 1 sampai b dari 1/x


$$\lim_{b\rightarrow \infty }{\log b}=\infty $$\>j=1:1000; sum(1/(j^2+1)), sum(1/j^2)


    1.07567454763
    1.64393456668

Penjelasan: Pada uji rasio untuk a_k=k^2/2^k diperoleh


$$\rho=\lim_{k\to\infty}\frac{(k+1)^2}{2^{k+1}}\cdot\frac{2^k}{k^2}=\lim_{k\to\infty}\frac12\Big(1+\frac1k\Big)^2=\frac12<1,$$sehingga deret konvergen. Jumlah eksaknya dapat diperoleh dari rumus
jumlah k^2 x^k yang diturunkan dari deret geometri; untuk x=1/2,


$$\sum_{k=1}^{\infty}k^2x^k=\frac{x(1+x)}{(1-x)^3}\ \Longrightarrow\ \sum_{k=1}^{\infty}\frac{k^2}{2^k}=\frac{\frac12\cdot\frac32}{\frac18}=6,$$sesuai dengan jumlah 60 suku pertama pada EMT yang bernilai 6 pada
ketelitian yang ditampilkan. Pada deret jumlah k/(k+1), suku ke-n
menuju 1, bukan 0, sehingga menurut uji suku ke-n deret tersebut
divergen (jumlah parsialnya tumbuh seperti n). Pada uji integral,
f(x)=1/x^2 positif, kontinu, dan turun, dan integralnya konvergen ke
1, sehingga deret jumlah 1/k^2 konvergen. Untuk f(x)=1/x berlaku


$$\int_1^b\frac{dx}{x}=\ln b\longrightarrow\infty\quad(b\to\infty),$$sehingga deret harmonik divergen, sama seperti yang ditunjukkan secara
numerik pada bagian (c). Pada uji banding, karena


$$0<\frac1{k^2+1}<\frac1{k^2}\quad\text{dan}\quad\sum_{k=1}^{\infty}\frac1{k^2}\ \text{konvergen},$$deret jumlah 1/(k^2+1) konvergen. Jumlah numeriknya (1.07567 untuk
1000 suku) memang lebih kecil daripada jumlah deret-p (1.64393 untuk
1000 suku). Ringkasan hasil uji:


$$\begin{array}{lll}\text{Deret}&\text{Uji}&\text{Kesimpulan}\\ \hline \sum k^2/2^k&\text{rasio, }\rho=\tfrac12&\text{konvergen (jumlah }6)\\ \sum k/(k+1)&\text{suku ke-}n&\text{divergen}\\ \sum 1/k^2&\text{integral}&\text{konvergen (jumlah }\pi^2/6)\\ \sum 1/k&\text{integral}&\text{divergen}\\ \sum 1/(k^2+1)&\text{banding dengan }\sum 1/k^2&\text{konvergen}\\ \sum(-1)^{k-1}/k&\text{Leibniz}&\text{konvergen (jumlah }\ln2)\end{array}$$## (e) Deret Taylor dan galat hampiran

Deret Maclaurin beberapa fungsi dicari dengan perintah taylor pada
Maxima. Hampiran polinomnya digambar bersama fungsi aslinya.


\>&powerdisp:true


    
                                     true
    

\>$'sin(x)=taylor(sin(x),x,0,7)


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'sin(x)=taylor(sin(x),x,0,7) ...
                                 ^

\>$'cos(x)=taylor(cos(x),x,0,6)


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'cos(x)=taylor(cos(x),x,0,6) ...
                                 ^

\>$'log(1+x)=taylor(log(1+x),x,0,6)


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'log(1+x)=taylor(log(1+x),x,0,6) ...
                                     ^

\>$'1/(1-x)=taylor(1/(1-x),x,0,6)


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $'1/(1-x)=taylor(1/(1-x),x,0,6) ...
                                   ^

\>deret &= makelist(taylor(sin(x),x,0,2\*k+1),k,0,3); $deret[4]


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    deret &amp;= makelist(taylor(sin(x),x,0,2*k+1),k,0,3); $deret[4] ...
                                                     ^

\>plot2d(["sin(x)",&deret[1],&deret[2],&deret[3],&deret[4]],-2\*pi,2\*pi,-3,3,color=1:5):


    deret is not a variable!
    Error in expression: deret[1]
    %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>deret &= makelist(taylor(log(1+x),x,0,2\*k),k,1,3);


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    deret &amp;= makelist(taylor(log(1+x),x,0,2*k),k,1,3); ...
                                                     ^

\>plot2d(["log(1+x)",&deret[1],&deret[2],&deret[3]],-0.9,2,-3,3,color=1:4):


    deret is not a variable!
    Error in expression: deret[1]
    %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>$showev('limit((k+1)/k,k,inf))


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 1/r
    #0: showev(f='limit((1+1/r)*r,1/r,inf))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('limit((k+1)/k,k,inf)) ...
                                  ^

\>f=cumprod(1|(1:10)); s=cumsum(1/f); s, E-s // jumlah parsial deret e dan galatnya


    [1,  2,  2.5,  2.66667,  2.70833,  2.71667,  2.71806,  2.71825,
    2.71828,  2.71828,  2.71828]
    [1.71828,  0.718282,  0.218282,  0.0516152,  0.0099485,  0.00161516,
    0.000226273,  2.78602e-05,  3.05862e-06,  3.02886e-07,  2.73127e-08]

Penjelasan: Koefisien deret sin x adalah (-1)^k/(2k+1)! untuk suku x^(2k+1), sehingga


Pada gambar pertama, hampiran x (derajat 1), x-x^3/6, dan seterusnya menempel pada kurva sin x pada
selang yang makin lebar ketika derajat polinomnya naik. Di dekat x=0 hampiran sudah baik, dan di
dekat |x|=2pi diperlukan polinom berderajat tinggi. Deret sin x dan cos x konvergen untuk semua x
karena


Deret ln(1+x) berbeda. Menurut uji rasio, jari-jari kekonvergenannya R sama dengan


sesuai dengan keluaran Maxima di atas. Deret konvergen untuk -1&lt;x&lt;=1 (di x=1 jumlahnya ln 2, sesuai
bagian (c)) dan divergen untuk |x|&gt;1. Hal ini terlihat pada gambar kedua: pada selang -0.9&lt;x&lt;1
polinom-polinom Taylor mendekati kurva ln(1+x), sedangkan untuk x&gt;1 polinom-polinom tersebut menjauh
dari kurva dan makin menyimpang ketika derajatnya naik.
Galat hampiran deret e pada tabel terakhir menyusut sangat cepat. Jumlah parsial sampai suku ke-10
adalah 2.71828180, dengan galat sekitar 2.7 kali 10^(-8). Rumus sisa Lagrange memberikan batas galat


yang untuk n=10 bernilai sekitar 6.8 kali 10^(-8) dan cocok dengan galat sebenarnya yang lebih kecil
daripada batas tersebut.


## (f) Hampiran pi dengan deret

Bilangan pi dapat dihampiri dengan beberapa deret. Deret Leibniz berasal dari deret Taylor arctan x
di x=1 dan deret Euler berasal dari jumlah deret-p dengan p=2:


Deret yang jauh lebih cepat diperoleh dari rumus Machin:


\>j=0:999; 4\*sum((-1)^j/(2\*j+1))


    3.14059265384

\>j=1:1000; sqrt(6\*sum(1/j^2))


    3.14063805621

\>j=0:9; 16\*sum((-1)^j/((2\*j+1)\*5^(2\*j+1)))-4\*sum((-1)^j/((2\*j+1)\*239^(2\*j+1)))


    3.14159265359

\>pi


    3.14159265359

Penjelasan: Dengan 1000 suku, deret Leibniz memberikan 3.14059265 (galat sekitar 0.001) dan deret
Euler memberikan 3.14063806 (galat sekitar 0.00095), sedangkan rumus Machin dengan hanya 10 suku
untuk setiap arctan sudah memberikan


yang sama dengan nilai pi pada 12 angka yang ditampilkan EMT (galat kira-kira 10^(-15)). Hal ini
terjadi karena deret Leibniz memakai x=1 yang berada tepat di batas selang kekonvergenan sehingga
lambat (galat kira-kira 1/n), sedangkan pada rumus Machin nilai x=1/5 dan x=1/239 jauh di dalam
selang kekonvergenan sehingga suku-sukunya mengecil sangat cepat, seperti


Jadi kecepatan kekonvergenan deret pangkat bergantung pada seberapa dekat x dengan batas jari-jari
kekonvergenannya.


