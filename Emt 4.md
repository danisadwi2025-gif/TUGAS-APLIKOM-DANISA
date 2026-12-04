# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Basic Plots

There are very basic functions of plots. There are screen coordinates,
which always range from 0 to 1024 in each axis, no matter if the
screen is square or not. Ant there are plot coordinates, which can be
set with setplot(). The mapping between the coordinates depends on the
current plot window. E.g., the default shrinkwindow() leaves space for
axis labels and a plot title.


In the example, we just draw a few random lines in various colors. For
details on these functions, study the core functions of EMT.


## Grafik Dasar

Terdapat fungsi-fungsi dasar untuk plot. Terdapat koordinat layar
(screen coordinates), yang selalu berada pada rentang 0 hingga 1024
pada setiap sumbu, terlepas dari apakah layar berbentuk persegi atau
tidak. Terdapat pula koordinat plot (plot coordinates), yang dapat
diatur menggunakan setplot(). Pemetaan antara kedua koordinat tersebut
bergantung pada jendela plot (plot window) yang sedang digunakan.
Sebagai contoh, fungsi shrinkwindow() bawaan menyisakan ruang untuk
label sumbu dan judul plot.


Pada contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk penjelasan lebih rinci mengenai fungsi-fungsi
tersebut, silakan pelajari fungsi-fungsi inti (core functions) pada
EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/Emt%204-001.png](images/Emt%204-001.png)

\>reset;


Penggunaan perintah hold pada grafik diperlukan, karena perintah
plot() akan menghapus jendela plot (plot window).


Untuk menghapus seluruh hasil yang telah dibuat, digunakan perintah
reset().


Untuk menampilkan gambar hasil plot pada layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah dengan
mengakhiri perintah plot2d() menggunakan titik koma (;), kemudian
menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan
(inset) di dalam plot lainnya. Hal ini dilakukan dengan mendefinisikan
jendela plot yang lebih kecil. Perlu diperhatikan bahwa jendela ini
tidak menyediakan ruang untuk label sumbu di luar jendela plot. Kita
perlu menambahkan margin untuk keperluan tersebut sesuai kebutuhan.
Perlu diperhatikan pula bahwa kita menyimpan dan memulihkan (save and
restore) jendela penuh (full window), serta menahan (hold) plot yang
sedang aktif ketika kita menggambar plot sisipan tersebut.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/Emt%204-002.png](images/Emt%204-002.png)

\>hold off;

\>window(ow);


Plot yang memuat beberapa gambar dapat dibuat dengan cara yang sama.
Untuk keperluan ini, tersedia


fungsi utilitas ‘figure()‘.


## Aspek Plot

Plot bawaan menggunakan jendela plot (plot window) berbentuk persegi.
Hal ini dapat diubah dengan menggunakan fungsi aspect(). Jangan lupa
untuk mengatur ulang (reset) aspek tersebut setelahnya. Nilai bawaan
ini juga dapat diubah melalui menu dengan memilih “Set Aspect” untuk
menentukan rasio aspek tertentu atau menyesuaikannya dengan ukuran
jendela grafik saat ini.


Namun, aspek juga dapat diubah hanya untuk satu plot. Untuk keperluan
ini, ukuran area plot saat ini diubah, dan jendela diatur sedemikian
rupa sehingga label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/Emt%204-003.png](images/Emt%204-003.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan bawaan plot, termasuk rasio
aspek (aspect ratio).


## Plot 2D pada Euler

EMT (Euler Math Toolbox) memiliki fitur plot 2D, baik untuk data
maupun fungsi. EMT menggunakan fungsi plot2d. Fungsi ini dapat
menggambar plot fungsi maupun data.


Plot juga dapat dibuat di Maxima menggunakan Gnuplot, atau di Python
menggunakan Matplotlib.


Euler dapat membuat plot 2D dari:


-Ekspresi


-fungsi, variabel, atau kurva parametrik (parameterized curves)


-vektor nilai x-y


-kumpulan titik pada bidang (clouds of points


-kurva implisit dengan level atau daerah level (level regions),


-fungsi kompleks.


Gaya plot (plot styles) meliputi berbagai gaya untuk garis dan titik,
plot batang (bar plots), dan plot berarsir (shaded plots).


## Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam “x” (misalnya 4*x^2) atau nama sebuah
fungsi (misalnya f) menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh yang paling mendasar, yang menggunakan rentang
bawaan (default range) dan menetapkan rentang y yang sesuai agar
sesuai dengan plot fungsi tersebut.


Catatan: Apabila baris perintah diakhiri dengan titik dua (:), plot
akan disisipkan ke dalam jendela teks. Jika tidak, tekan TAB untuk
melihat plot apabila jendela plot tertutup.


\>plot2d("x^2"):


![images/Emt%204-004.png](images/Emt%204-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/Emt%204-005.png](images/Emt%204-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/Emt%204-006.png](images/Emt%204-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot (plot range) ditetapkan dengan parameter-parameter
berikut:


-rentang x (bawaan: -2,2)


-c,d: rentang y (bawaan: menyesuaikan skala dengan nilai)


-r: sebagai alternatif, berupa radius di sekitar titik pusat plot


-cx,cy: koordinat titik pusat plot (bawaan: 0,0)


\>plot2d("x^3-x",-1,2):


![images/Emt%204-007.png](images/Emt%204-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/Emt%204-008.png](images/Emt%204-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/Emt%204-009.png](images/Emt%204-009.png)

Alternatif selain titik dua (:) adalah perintah insimg(lines), yang
menyisipkan plot dengan menempati sejumlah baris teks tertentu.


Pada bagian opsi (options), plot dapat diatur agar ditampilkan:


-pada jendela terpisah yang ukurannya dapat diubah (resizable window),


-pada jendela notebook.


Gaya (style) yang lebih beragam dapat diperoleh dengan perintah plot
yang spesifik.


Dalam keadaan apa pun, tekan tombol tabulator (TAB) untuk melihat plot
apabila plot tersebut tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Pada contoh ini, kita menggambar plot x^1 hingga x^4 ke
dalam 4 bagian jendela. Perintah figure(0) mengatur ulang jendela ke
pengaturan bawaan (default window).


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/Emt%204-010.png](images/Emt%204-010.png)

Pada plot2d(), tersedia gaya-gaya alternatif (alternative styles)
dengan grid=x. Sebagai gambaran umum, berbagai gaya grid (grid styles)
ditampilkan dalam satu gambar (lihat perintah figure() di bawah). Gaya
grid=0 tidak disertakan. Gaya tersebut tidak menampilkan grid maupun
bingkai (frame).


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/Emt%204-011.png](images/Emt%204-011.png)

Apabila argumen pada plot2d() berupa sebuah ekspresi yang diikuti oleh
empat angka, maka keempat angka tersebut merupakan rentang x dan
rentang y untuk plot.


Sebagai alternatif, a, b, c, d dapat ditetapkan sebagai parameter yang
diberi nilai (assigned parameters), misalnya a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya grid (grid style), menambahkan
label, dan menggunakan label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/Emt%204-012.png](images/Emt%204-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/Emt%204-013.png](images/Emt%204-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks
disimpan pada direktori yang sama dengan notebook, secara bawaan pada
subdirektori bernama “images”. Gambar-gambar tersebut juga digunakan
oleh ekspor HTML.


Setiap gambar dapat ditandai dan disalin ke clipboard dengan menekan
Ctrl-C. Selain itu, grafik yang sedang ditampilkan dapat diekspor
menggunakan fungsi-fungsi pada menu File.


Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif (adaptive).
Untuk kecepatan yang lebih tinggi, nonaktifkan plot adaptif dengan
&lt;adaptive dan tentukan jumlah subinterval dengan n=.... Hal ini hanya
diperlukan pada kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/Emt%204-014.png](images/Emt%204-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/Emt%204-015.png](images/Emt%204-015.png)

Perlu diperhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi
plot2d menangkap kesalahan (error) ini, dan mulai menggambar plot
segera setelah fungsi tersebut terdefinisi. Hal ini berlaku untuk
semua fungsi yang mengembalikan NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


![images/Emt%204-016.png](images/Emt%204-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis
sehingga hasilnya berupa jendela plot yang berbentuk persegi. Perlu
diperhatikan bahwa secara bawaan, Euler menggunakan ruang berbentuk
persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/Emt%204-017.png](images/Emt%204-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/Emt%204-018.png](images/Emt%204-018.png)

Apabila diperlukan ruang yang lebih besar untuk label sumbu y
(y-labels), panggil shrinkwindow() dengan parameter smaller, atau
tetapkan nilai positif untuk smaller pada plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/Emt%204-019.png](images/Emt%204-019.png)

Ekspresi simbolik (symbolic expressions) juga dapat digunakan, karena
disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/Emt%204-020.png](images/Emt%204-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/Emt%204-021.png](images/Emt%204-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/Emt%204-022.png](images/Emt%204-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/Emt%204-023.png](images/Emt%204-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/Emt%204-024.png](images/Emt%204-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/Emt%204-025.png](images/Emt%204-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/Emt%204-026.png](images/Emt%204-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/Emt%204-027.png](images/Emt%204-027.png)

# Fungsi dengan Satu Parameter

fungsi plot yang paling penting untuk plot planar (bidang datar)
adalah plot2d(). Fungsi ini diimplementasikan dalam bahasa Euler pada
berkas “plot.e”, yang dimuat pada saat program dijalankan.


Berikut beberapa contoh yang menggunakan sebuah fungsi. Seperti biasa
pada EMT, untuk fungsi yang bekerja pada fungsi atau ekspresi lain,
parameter tambahan (selain x) yang bukan merupakan variabel global
dapat diteruskan ke fungsi tersebut dengan parameter titik koma
(semicolon parameters) atau dengan koleksi pemanggilan (call
collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/Emt%204-028.png](images/Emt%204-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/Emt%204-029.png](images/Emt%204-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/Emt%204-030.png](images/Emt%204-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/Emt%204-031.png](images/Emt%204-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/Emt%204-032.png](images/Emt%204-032.png)

Berikut ringkasan fungsi-fungsi yang diterima:


-ekspresi atau ekspresi simbolik dalam x (expressions or symbolic
expressions in x)


-fungsi atau fungsi simbolik dengan nama berupa "f"


-fungsi simbolik cukup dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
cukup menggunakan namanya saja.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/Emt%204-033.png](images/Emt%204-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabel saja
sudah cukup untuk menggambar plotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/Emt%204-034.png](images/Emt%204-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/Emt%204-035.png](images/Emt%204-035.png)

Untuk gaya garis (line style) tersedia berbagai opsi.


-Style="...". Pilih salah satu dari "-", "--", "-.", ".", ".-.",
"-.-".


-color: Lihat penjelasan warna di bawah.


-thickness: Nilai bawaan adalah 1.


Warna dapat dipilih sebagai salah satu warna bawaan (default colors),
atau sebagai warna RGB.


* 
0..15: indeks warna bawaan.
* -konstanta warna (color constants): white, black, red, green, blue,
* cyan, olive, lightgray, gray, darkgray, orange, lightgreen, turquoise,
* lightblue, lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan real pada interval
* [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/Emt%204-036.png](images/Emt%204-036.png)

Berikut adalah tampilan warna-warna yang telah ditentukan sebelumnya
(predefined colors) pada EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/Emt%204-037.png](images/Emt%204-037.png)

Namun, warna apa pun dapat digunakan.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/Emt%204-038.png](images/Emt%204-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Menggambar lebih dari satu fungsi (multiple functions) ke dalam satu
jendela dapat dilakukan dengan beberapa cara. Salah satu caranya
adalah menggunakan &gt;add pada beberapa pemanggilan plot2d, pada semua
pemanggilan kecuali pemanggilan yang pertama. Fitur ini telah kita
gunakan pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/Emt%204-039.png](images/Emt%204-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/Emt%204-040.png](images/Emt%204-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/Emt%204-041.png](images/Emt%204-041.png)

Kita menambahkan titik potong (intersection point) beserta label pada
posisi "cl" (singkatan dari center left, yaitu tengah kiri), kemudian
menyisipkan hasilnya ke dalam notebook. Kita juga menambahkan judul
pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/Emt%204-042.png](images/Emt%204-042.png)

Pada demo berikut, kita menggambar fungsi sinc(x)=sin(x)/x beserta
ekspansi Taylor (Taylor expansion) ke-8 dan ke-16. Ekspansi ini
dihitung menggunakan Maxima melalui ekspresi simbolik (symbolic
expressions).


Plot ini dibuat dalam perintah multibaris (multi-line command) berikut
dengan tiga pemanggilan plot2d(). Pemanggilan yang kedua dan ketiga
menggunakan penanda &gt;add, yang membuat plot menggunakan rentang
sebelumnya.


Kita menambahkan kotak label (label box) yang menjelaskan
fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/Emt%204-044.png](images/Emt%204-044.png)

Pada contoh berikut, kita membangkitkan polinomial Bernstein
(Bernstein polynomials).


$$B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}$$Cara kedua adalah dengan menggunakan sepasang matriks nilai x dan
matriks nilai y yang berukuran sama. Kita membangkitkan sebuah matriks
nilai dengan satu polinomial Bernstein (Bernstein polynomial) pada
setiap barisnya. Untuk keperluan ini, kita cukup menggunakan vektor
kolom (column vector) dari i. Silakan merujuk pada pendahuluan
mengenai bahasa matriks (matrix language) untuk mempelajari rincian
lebih lanjut.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/Emt%204-046.png](images/Emt%204-046.png)

Cara kedua adalah dengan menggunakan sepasang matriks nilai x dan
matriks nilai y yang berukuran sama.


Kita membangkitkan sebuah matriks nilai dengan satu polinomial
Bernstein (Bernstein polynomial) pada setiap barisnya. Untuk keperluan
ini, kita cukup menggunakan vektor kolom (column vector) dari i.
Silakan merujuk pada pendahuluan mengenai bahasa matriks (matrix
language) untuk mempelajari rincian lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/Emt%204-047.png](images/Emt%204-047.png)

Perlu diperhatikan bahwa parameter color dapat berupa sebuah vektor
(vector). Dalam hal ini, setiap warna digunakan untuk setiap baris
pada matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/Emt%204-048.png](images/Emt%204-048.png)

Metode lain adalah dengan menggunakan sebuah vektor ekspresi (vector
of expressions) berupa string. Selanjutnya, dapat digunakan sebuah
larik warna (color array), larik gaya (array of styles), dan larik
ketebalan (array of thicknesses) yang memiliki panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/Emt%204-049.png](images/Emt%204-049.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/Emt%204-050.png](images/Emt%204-050.png)

Kita dapat memperoleh vektor semacam itu dari Maxima dengan
menggunakan makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/Emt%204-051.png](images/Emt%204-051.png)

Alternatif lainnya adalah dengan menggunakan bahasa matriks (matrix
language) pada Euler.


Apabila sebuah ekspresi menghasilkan matriks fungsi, dengan satu
fungsi pada setiap barisnya, maka semua fungsi tersebut akan digambar
ke dalam satu plot.


Untuk keperluan ini, gunakan vektor parameter (parameter vector) dalam
bentuk vektor kolom (column vector). Apabila larik warna (color array)
ditambahkan, maka larik tersebut akan digunakan untuk setiap baris
pada plot.


\>cn=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/Emt%204-052.png](images/Emt%204-052.png)

Metode lain adalah dengan menggunakan sebuah vektor ekspresi (vector
of expressions) berupa string. Selanjutnya, dapat digunakan sebuah
larik warna (color array), larik gaya (array of styles), dan larik
ketebalan (array of thicknesses) yang memiliki panjang yang sama.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/Emt%204-053.png](images/Emt%204-053.png)

Sebagai alternatif, gunakan sebuah koleksi (collection) yang berisi
nama fungsi beserta semua parameter tambahan. Daftar khusus ini
disebut koleksi pemanggilan (call collections), dan merupakan cara
yang disarankan untuk meneruskan argumen ke sebuah fungsi yang itu
sendiri diteruskan sebagai argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan perulangan (loop) untuk
menggambar beberapa fungsi (lihat tutorial mengenai pemrograman
perulangan for).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/Emt%204-054.png](images/Emt%204-054.png)

Hasil yang sama dapat diperoleh dengan cara berikut menggunakan bahasa
matriks (matrix language) pada EMT. Setiap baris pada matriks f(x,a)
merupakan satu fungsi. Selain itu, kita dapat menetapkan warna untuk
setiap baris pada matriks tersebut. Klik ganda (double click) pada
fungsi getspectral() untuk memperoleh penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/Emt%204-055.png](images/Emt%204-055.png)

## Label Teks

Dekorasi sederhana (simple decorations) dapat berupa:


-judul dengan title="..."


-label sumbu x dan y dengan xl="...", yl="..."


-label teks lainnya dengan label("...",x,y)


Perintah label akan menggambar ke dalam plot yang sedang aktif pada
koordinat plot (x,y). Perintah ini dapat menerima argumen posisional
(positional argument).


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/Emt%204-056.png](images/Emt%204-056.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/Emt%204-057.png](images/Emt%204-057.png)

Terdapat pula fungsi labelbox(), yang dapat menampilkan fungsi-fungsi
beserta sebuah teks. Fungsi ini menerima vektor string dan warna, satu
item untuk setiap fungsi


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/Emt%204-058.png](images/Emt%204-058.png)

Secara bawaan, kotak (box) diletakkan pada sudut kanan atas, tetapi
&gt;left akan meletakkannya pada sudut kiri atas. Kotak tersebut dapat
dipindahkan ke posisi mana pun yang diinginkan. Posisi jangkar
(anchor) adalah sudut kanan atas dari kotak, dan angka-angka yang
digunakan merupakan pecahan dari ukuran jendela grafik. Lebar kotak
ditentukan secara otomatis.


Untuk plot titik (point plots), kotak label (label box) juga dapat
digunakan. Tambahkan parameter &gt;points, atau sebuah vektor penanda
(flags), satu untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi. Dengan demikian, kita
dapat menggunakan string sebagai pengganti vektor string. Kita
menetapkan warna teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/Emt%204-059.png](images/Emt%204-059.png)

Gaya plot ini juga tersedia pada statplot(). Seperti pada plot2d(),
warna dapat ditetapkan untuk setiap baris pada plot. Terdapat pula
plot-plot khusus lainnya untuk keperluan statistik (lihat tutorial
mengenai statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/Emt%204-060.png](images/Emt%204-060.png)

Fitur serupa adalah fungsi textbox().


Secara bawaan, lebar kotak ditentukan berdasarkan lebar maksimal dari
baris-baris teks. Namun, lebar tersebut juga dapat ditetapkan oleh
pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/Emt%204-061.png](images/Emt%204-061.png)

Label teks (text labels), judul, kotak label (label boxes), dan teks
lainnya dapat berisi string Unicode (lihat sintaks EMT untuk informasi
lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/Emt%204-062.png](images/Emt%204-062.png)

Label pada sumbu x dan sumbu y (x- and y-axis labels) dapat
berorientasi vertikal, demikian pula sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/Emt%204-063.png](images/Emt%204-063.png)

## LaTeX

Formula LaTeX juga dapat digambar apabila sistem LaTeX telah dipasang.
Disarankan untuk menggunakan MiKTeX. Lokasi (path) berkas biner latex
dan dvipng harus berada pada system path, atau LaTeX harus diatur
terlebih dahulu pada menu opsi (options menu).


Perlu diperhatikan bahwa proses penguraian (parsing) LaTeX berjalan
lambat. Apabila LaTeX hendak digunakan pada plot animasi, fungsi
latex() sebaiknya dipanggil satu kali sebelum perulangan (loop),
kemudian hasilnya digunakan (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu x dan y,
sebuah label, sebuah kotak label (label box), serta judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/Emt%204-064.png](images/Emt%204-064.png)

Sering kali, kita menginginkan jarak yang tidak konformal
(non-conformal spacing) dan label teks pada sumbu x. Kita dapat
menggunakan xaxis() dan yaxis() seperti yang akan ditunjukkan nanti.


Cara termudah adalah membuat plot kosong (blank plot) dengan bingkai
menggunakan grid=4, kemudian menambahkan grid dengan ygrid() dan
xgrid(). Pada contoh berikut, kita menggunakan tiga string LaTeX untuk
label pada sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/Emt%204-065.png](images/Emt%204-065.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter map membantu penggunaan fungsi untuk vektor (vectors). Untuk
plot ini, hal tersebut sebenarnya tidak diperlukan. Namun, untuk
menunjukkan bahwa vektorisasi (vectorization) bermanfaat, kita
menambahkan beberapa titik kunci (key points) pada plot di x=-1, x=0,
dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kode
tersebut kita gunakan untuk dua label dan sebuah kotak teks (text
box). Tentu saja, LaTeX hanya dapat digunakan apabila LaTeX telah
dipasang dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/Emt%204-066.png](images/Emt%204-066.png)

## Interaksi Pengguna

Ketika menggambar plot sebuah fungsi atau ekspresi, parameter &gt;user
memungkinkan pengguna untuk memperbesar atau memperkecil tampilan
(zoom) dan menggeser plot menggunakan tombol kursor (cursor keys) atau
mouse. Pengguna dapat:


-memperbesar atau memperkecil tampilan dengan + atau -


-menggeser plot dengan tombol kursor


-memilih jendela plot dengan mouse


-mengatur ulang tampilan dengan tombol spasi


-keluar dengan tombol return


Tombol spasi akan mengatur ulang plot ke jendela plot semula.


Ketika menggambar plot data, penanda &gt;user hanya akan menunggu
penekanan tombol (key stroke).


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/Emt%204-067.png](images/Emt%204-067.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/Emt%204-068.png](images/Emt%204-068.png)

Berikut ini mendemonstrasikan cara interaksi pengguna tingkat lanjut
(advanced way of user interaction; lihat tutorial mengenai pemrograman
untuk penjelasan lebih rinci).


Fungsi bawaan (built-in function) mousedrag() menunggu kejadian
(event) dari mouse atau papan ketik. Fungsi ini melaporkan penekanan
tombol mouse (mouse down), pergerakan mouse (mouse moved), pelepasan
tombol mouse (mouse up), serta penekanan tombol papan ketik (key
presses). Fungsi dragpoints() memanfaatkan hal ini, dan memungkinkan
pengguna untuk menyeret titik mana pun pada sebuah plot.


Pertama-tama, kita memerlukan sebuah fungsi plot. Sebagai contoh, kita
melakukan interpolasi pada 5 titik dengan sebuah polinomial. Fungsi
tersebut sebaiknya menggambar plot pada area plot yang tetap (fixed
plot area).


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma (semicolon parameters) pada plot2d (d
dan xp), yang diteruskan ke proses evaluasi fungsi interp(). Tanpa hal
ini, kita harus menulis fungsi plotinterp() terlebih dahulu, yang
mengakses nilai-nilai tersebut secara global.


Selanjutnya, kita membangkitkan beberapa nilai acak (random values),
dan membiarkan pengguna menyeret titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/Emt%204-069.png](images/Emt%204-069.png)

Terdapat pula sebuah fungsi yang menggambar plot fungsi lain
bergantung pada sebuah vektor parameter (vector of parameters), dan
memungkinkan pengguna untuk menyesuaikan parameter-parameter tersebut.


Pertama-tama, kita memerlukan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Selanjutnya, kita memerlukan nama-nama parameter (names for the
parameters), nilai awal (initial values), dan sebuah matriks rentang
(matrix of ranges) berukuran nx2, serta secara opsional sebuah baris
judul (heading line).


Terdapat penggeser interaktif (interactive sliders) yang memungkinkan
pengguna menetapkan nilai. Fungsi dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/Emt%204-070.png](images/Emt%204-070.png)

Nilai yang diseret dapat dibatasi pada bilangan bulat (integers).
Sebagai contoh, kita menulis sebuah fungsi plot yang menggambar
polinomial Taylor (Taylor polynomial) berderajat n untuk fungsi
kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Selanjutnya, kita mengizinkan derajat n bervariasi dari 0 hingga 20
dalam 20 langkah (stops). Hasil dari dragvalues() digunakan untuk
menggambar sketsa (sketch) dengan nilai n tersebut, serta untuk
menyisipkan plot ke dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/Emt%204-071.png](images/Emt%204-071.png)

Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot (plot window), sehingga
meninggalkan jejak berupa titik-titik (trace of points).


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menghitung tanda sumbu (axis ticks) secara otomatis
dan menambahkan label pada setiap tanda tersebut. Hal ini dapat diubah
dengan parameter grid. Gaya bawaan dari sumbu dan label dapat
dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara
manual. Untuk mengembalikan ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/Emt%204-072.png](images/Emt%204-072.png)

Parameter &lt;frame menonaktifkan bingkai (frame), dan framecolor=blue
mengatur bingkai menjadi berwarna biru.


Apabila diinginkan tanda sumbu (ticks) sendiri, dapat digunakan
style=0, kemudian semuanya ditambahkan setelahnya.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/Emt%204-073.png](images/Emt%204-073.png)

Untuk judul plot (plot title) dan label sumbu (labels of the axes),
lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/Emt%204-074.png](images/Emt%204-074.png)

Sumbu dapat digambar secara terpisah menggunakan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/Emt%204-075.png](images/Emt%204-075.png)

Teks pada plot dapat ditetapkan dengan label(). Pada contoh berikut,
"lc" berarti lower center (tengah bawah). Kode ini menetapkan posisi
label relatif terhadap koordinat plot (plot coordinates).


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/Emt%204-076.png](images/Emt%204-076.png)

Terdapat pula kotak teks (text boxes).


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/Emt%204-077.png](images/Emt%204-077.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/Emt%204-078.png](images/Emt%204-078.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/Emt%204-079.png](images/Emt%204-079.png)

Untuk kendali yang lebih besar, sumbu x dan sumbu y dapat dibuat
secara manual.


Perintah fullwindow() memperluas jendela plot (plot window) karena
kita tidak lagi memerlukan ruang untuk label di luar jendela plot.
Gunakan shrinkwindow() atau reset() untuk mengembalikan ke pengaturan
bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/Emt%204-080.png](images/Emt%204-080.png)

Berikut contoh lainnya, yang menggunakan string Unicode dan sumbu yang
berada di luar area plot (plot area).


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/Emt%204-081.png](images/Emt%204-081.png)

# Plot Data 2D

Apabila x dan y merupakan vektor data (data vectors), maka data
tersebut akan digunakan sebagai koordinat x dan y dari sebuah kurva.
Dalam hal ini, a, b, c, dan d, atau sebuah radius r dapat ditentukan,
atau jendela plot (plot window) akan menyesuaikan diri secara otomatis
terhadap data. Sebagai alternatif, &gt;square dapat ditetapkan untuk
mempertahankan rasio aspek persegi (square aspect ratio).


Menggambar plot sebuah ekspresi hanyalah singkatan dari plot data.
Untuk plot data, diperlukan satu baris atau lebih nilai x, dan satu
baris atau lebih nilai y. Dari rentang dan nilai-nilai x tersebut,
fungsi plot2d akan menghitung data yang akan digambar, secara bawaan
dengan evaluasi adaptif (adaptive evaluation) terhadap fungsi. Untuk
plot titik (point plots) gunakan &gt;points, sedangkan untuk gabungan
garis dan titik gunakan &gt;addpoints.


Namun, data juga dapat dimasukkan secara langsung.


-Gunakan vektor baris (row vectors) untuk x dan y bagi satu fungsi.


-Matriks untuk x dan y digambar baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/Emt%204-082.png](images/Emt%204-082.png)

Data juga dapat digambar sebagai titik. Gunakan points=true untuk
keperluan ini. Plot bekerja seperti poligon (polygons), tetapi hanya
menggambar titik-titik sudutnya.


-style="...": Pilih salah satu dari "[]", "&lt;&gt;", "o", ".", "..", "+",
"*", "[]#", "&lt;&gt;#", "o#", "..#", "#", "|".


Untuk menggambar himpunan titik (sets of points), gunakan &gt;points.
Apabila warna berupa vektor warna, setiap titik akan mendapatkan warna
yang berbeda. Untuk matriks koordinat dan sebuah vektor kolom, warna
berlaku untuk setiap baris pada matriks tersebut.


Parameter &gt;addpoints menambahkan titik pada segmen garis untuk plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/Emt%204-083.png](images/Emt%204-083.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/Emt%204-084.png](images/Emt%204-084.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya berupa poligon (polygons). Kita juga dapat
menggambar kurva atau kurva berisi warna (filled curves).


-filled=true mengisi plot dengan warna.


-style="...": Pilih salah satu dari "#", "/", "\", "\/".


-fillcolor: Lihat penjelasan di atas untuk warna yang tersedia.


Warna isian (fill color) ditentukan oleh argumen fillcolor, dan
&lt;outline yang bersifat opsional mencegah penggambaran garis batas
(boundary) untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/Emt%204-085.png](images/Emt%204-085.png)

Pada contoh-contoh berikut, kita menggambar sebuah elips berisi warna
(filled ellipse) dan dua segi enam (hexagons) berisi warna dengan
menggunakan kurva tertutup (closed curve) dengan 6 titik dan gaya
isian (fill style) yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/Emt%204-086.png](images/Emt%204-086.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/Emt%204-087.png](images/Emt%204-087.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/Emt%204-088.png](images/Emt%204-088.png)

Contoh lainnya adalah segi tujuh (septagon), yang kita buat dengan 7
titik pada lingkaran satuan (unit circle).


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/Emt%204-089.png](images/Emt%204-089.png)

Berikut adalah himpunan nilai maksimal dari empat kondisi linear
(linear conditions) yang kurang dari atau sama dengan 3. Ini berarti
A[k].v&lt;=3 untuk semua baris pada A. Agar diperoleh sudut-sudut yang
halus, kita menggunakan n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/Emt%204-090.png](images/Emt%204-090.png)

Poin utama dari bahasa matriks (matrix language) adalah bahwa bahasa
ini memungkinkan pembuatan tabel fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor x dan y yang berisi nilai-nilai. Fungsi
plot2d() dapat menggambar nilai-nilai tersebut sebagai kurva yang
menghubungkan titik-titik. Plot tersebut dapat diisi dengan warna.
Dalam hal ini, hasilnya menjadi baik karena adanya aturan lilitan
(winding rule) yang digunakan untuk pengisian warna.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/Emt%204-091.png](images/Emt%204-091.png)

Sebuah vektor interval (vector of intervals) digambar terhadap
nilai-nilai x sebagai daerah berisi warna (filled region) di antara
nilai batas bawah dan batas atas dari interval tersebut.


Hal ini dapat berguna untuk menggambar galat (errors) dari suatu
komputasi. Namun, hal ini juga dapat digunakan untuk menggambar galat
statistik (statistical errors).


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/Emt%204-092.png](images/Emt%204-092.png)

Apabila x merupakan vektor yang terurut (sorted vector) dan y
merupakan vektor interval, maka plot2d akan menggambar rentang
interval yang berisi warna (filled ranges) pada bidang. Gaya isian
(fill styles) sama dengan gaya pada poligon (polygons).


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/Emt%204-093.png](images/Emt%204-093.png)

Daerah nilai (regions of values) untuk suatu fungsi tertentu dapat
diisi dengan warna. Untuk keperluan ini, level harus berupa matriks
berukuran 2xn. Baris pertama berisi batas bawah (lower bounds) dan
baris kedua berisi batas atas (upper bounds).


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Emt%204-094.png](images/Emt%204-094.png)

Kita juga dapat mengisi rentang nilai (ranges of values) seperti


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/Emt%204-096.png](images/Emt%204-096.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/Emt%204-097.png](images/Emt%204-097.png)

# Grafik Fungsi Parametrik

Nilai-nilai x tidak harus terurut. (x,y) hanya mendeskripsikan sebuah
kurva. Apabila x terurut, maka kurva tersebut merupakan grafik dari
sebuah fungsi.


Pada contoh berikut, kita menggambar spiral


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))$$Kita perlu menggunakan titik yang sangat banyak agar tampilan kurva
halus, atau menggunakan fungsi adaptive() untuk mengevaluasi ekspresi
tersebut (lihat fungsi adaptive() untuk penjelasan lebih rinci).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/Emt%204-099.png](images/Emt%204-099.png)

Sebagai alternatif, dua ekspresi dapat digunakan untuk menggambar
kurva. Berikut ini menggambar kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/Emt%204-100.png](images/Emt%204-100.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/Emt%204-101.png](images/Emt%204-101.png)

Pada contoh berikutnya, kita menggambar kurva


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2}.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/Emt%204-104.png](images/Emt%204-104.png)

# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks (array of complex numbers) juga dapat
digambar. Dalam hal ini, titik-titik grid akan dihubungkan. Apabila
jumlah garis grid ditentukan (atau sebuah vektor 1x2 berisi garis
grid) pada argumen cgrid, maka hanya garis grid tersebut yang
terlihat.


Matriks bilangan kompleks akan otomatis digambar sebagai grid pada
bidang kompleks (complex plane).


Pada contoh berikut, kita menggambar bayangan (image) dari lingkaran
satuan (unit circle) di bawah fungsi eksponensial (exponential
function). Parameter cgrid menyembunyikan sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/Emt%204-105.png](images/Emt%204-105.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/Emt%204-106.png](images/Emt%204-106.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/Emt%204-107.png](images/Emt%204-107.png)

Vektor bilangan kompleks (vector of complex numbers) secara otomatis
digambar sebagai kurva pada bidang kompleks (complex plane) dengan
bagian real (real part) dan bagian imajiner (imaginary part).


Pada contoh ini, kita menggambar lingkaran satuan (unit circle) dengan


$$\gamma(t) = e^{it}$$\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/Emt%204-109.png](images/Emt%204-109.png)

# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah
satu plot yang sering digunakan adalah plot kolom (column plot).


Jumlah kumulatif (cumulative sum) dari nilai-nilai yang berdistribusi
normal 0-1 (0-1-normal distributed values) menghasilkan jalan acak
(random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/Emt%204-110.png](images/Emt%204-110.png)

Penggunaan dua baris (two rows) menampilkan jalan acak (random walk)
dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/Emt%204-111.png](images/Emt%204-111.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/Emt%204-112.png](images/Emt%204-112.png)

Plot ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/Emt%204-113.png](images/Emt%204-113.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/Emt%204-114.png](images/Emt%204-114.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/Emt%204-115.png](images/Emt%204-115.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/Emt%204-116.png](images/Emt%204-116.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/Emt%204-117.png](images/Emt%204-117.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/Emt%204-118.png](images/Emt%204-118.png)

Untuk menggambar distribusi statistik eksperimental (experimental
statistical distribution), dapat digunakan distribution=n pada plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/Emt%204-119.png](images/Emt%204-119.png)

Atau, distribusi dapat dihitung dari data, kemudian hasilnya digambar
dengan &gt;bar pada plot3d, atau dengan plot kolom (column plot).


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/Emt%204-120.png](images/Emt%204-120.png)

Fungsi statplot() menetapkan gaya (style) dengan sebuah string
sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/Emt%204-121.png](images/Emt%204-121.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/Emt%204-122.png](images/Emt%204-122.png)

Selain itu, data dapat digambar sebagai batang (bars). Dalam hal ini,
x harus terurut dan memiliki satu elemen lebih panjang daripada y.
Batang akan membentang dari x[i] hingga x[i+1] dengan nilai y[i].
Apabila x memiliki ukuran yang sama dengan y, maka x akan diperpanjang
satu elemen dengan jarak (spacing) terakhir.


Gaya isian (fill styles) dapat digunakan sama seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/Emt%204-123.png](images/Emt%204-123.png)

Data untuk plot batang (bar plots, bar=1) dan histogram (histogram=1)
dapat diberikan secara eksplisit pada xv dan yv, atau dapat dihitung
dari distribusi empiris (empirical distribution) pada xv dengan
&gt;distribution (atau distribution=n). Histogram dari nilai-nilai xv
akan dihitung secara otomatis dengan &gt;histogram. Apabila &gt;even
ditentukan, maka nilai-nilai xv akan dihitung dalam interval bilangan
bulat (integer intervals).


\>plot2d(normal(10000),distribution=50):


![images/Emt%204-124.png](images/Emt%204-124.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/Emt%204-125.png](images/Emt%204-125.png)

\>columnsplot(m,k):


![images/Emt%204-126.png](images/Emt%204-126.png)

\>plot2d(random(600)\*6,histogram=6):


![images/Emt%204-127.png](images/Emt%204-127.png)

Untuk distribusi (distributions), tersedia parameter distribution=n,
yang menghitung nilai-nilai secara otomatis dan menampilkan distribusi
relatif (relative distribution) dengan n subinterval (sub-intervals).


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/Emt%204-128.png](images/Emt%204-128.png)

Dengan parameter even=true, hal ini akan menggunakan interval bilangan
bulat (integer intervals).


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/Emt%204-129.png](images/Emt%204-129.png)

Perlu diperhatikan bahwa terdapat banyak plot statistik (statistical
plots) yang mungkin berguna. Silakan merujuk pada tutorial mengenai
statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/Emt%204-130.png](images/Emt%204-130.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/Emt%204-131.png](images/Emt%204-131.png)

Terdapat pula banyak plot khusus untuk statistika. Sebuah boxplot
(diagram kotak-garis) menampilkan kuartil (quartiles) dari distribusi
tersebut beserta sejumlah besar pencilan (outliers). Menurut
definisinya, pencilan pada boxplot adalah data yang melebihi 1,5 kali
rentang 50% bagian tengah (middle 50% range) dari plot tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/Emt%204-132.png](images/Emt%204-132.png)

# Fungsi Implisit

Plot implisit (implicit plots) menampilkan garis tingkat (level lines)
yang menyelesaikan f(x,y)=level, dengan level dapat berupa sebuah
nilai tunggal atau sebuah vektor nilai. Apabila level="auto", akan
terdapat nc garis tingkat yang tersebar secara merata di antara nilai
minimum dan nilai maksimum fungsi. Warna yang lebih gelap atau lebih
terang dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi.
Untuk fungsi implisit, xv harus berupa sebuah fungsi atau ekspresi
dari parameter x dan y, atau sebagai alternatif, xv dapat berupa
sebuah matriks nilai.


Euler dapat menandai garis tingkat (level lines)


$$f(x,y) = c$$dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau beberapa konstanta
c, dapat digunakan plot2d() dengan plot implisitnya pada bidang.
Parameter untuk c adalah level=c, dengan c dapat berupa vektor garis
tingkat. Selain itu, skema warna (color scheme) dapat digambar pada
latar belakang untuk menunjukkan nilai fungsi pada setiap titik dalam
plot. Parameter n menentukan tingkat kehalusan (fineness) plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/Emt%204-134.png](images/Emt%204-134.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/Emt%204-135.png](images/Emt%204-135.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/Emt%204-136.png](images/Emt%204-136.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/Emt%204-137.png](images/Emt%204-137.png)

Hal ini juga berlaku untuk plot data (data plots). Namun, rentang
(ranges) untuk label sumbu (axis labels) harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/Emt%204-138.png](images/Emt%204-138.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/Emt%204-139.png](images/Emt%204-139.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/Emt%204-140.png](images/Emt%204-140.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/Emt%204-141.png](images/Emt%204-141.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/Emt%204-142.png](images/Emt%204-142.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/Emt%204-143.png](images/Emt%204-143.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/Emt%204-144.png](images/Emt%204-144.png)

Himpunan


$$a \le f(x,y) \le b$$juga dapat diisi dengan warna menggunakan rentang tingkat (level
range).


Daerah nilai (regions of values) untuk suatu fungsi tertentu dapat
diisi dengan warna. Untuk keperluan ini, level harus berupa matriks
berukuran 2xn. Baris pertama berisi batas bawah (lower bounds) dan
baris kedua berisi batas atas (upper bounds).


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Emt%204-146.png](images/Emt%204-146.png)

Plot implisit (implicit plots) juga dapat menampilkan rentang tingkat
(ranges of levels). Dalam hal ini, level harus berupa matriks 2xn yang
berisi interval tingkat (level intervals), dengan baris pertama berisi
awal dan baris kedua berisi akhir dari setiap interval. Sebagai
alternatif, sebuah vektor baris sederhana dapat digunakan untuk level,
dan parameter dl memperluas nilai-nilai tingkat tersebut menjadi
interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/Emt%204-147.png](images/Emt%204-147.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/Emt%204-148.png](images/Emt%204-148.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/Emt%204-149.png](images/Emt%204-149.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/Emt%204-150.png](images/Emt%204-150.png)

Suatu daerah


$$a \le f(x,y) \le b.$$juga dapat ditandai. Hal ini dilakukan dengan menambahkan level dengan
dua baris (two rows).


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/Emt%204-152.png](images/Emt%204-152.png)

Suatu tingkat (level) tertentu dapat ditetapkan. Sebagai contoh, kita
dapat menggambar solusi dari persamaan seperti


$$x^3-xy+x^2y^2=6$$\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/Emt%204-154.png](images/Emt%204-154.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Pada plot ini tidak terdapat grid maupun tanda sumbu (axis ticks).
Selain itu, kita menggunakan seluruh jendela (full window) untuk plot.


Kita memanggil reset sebelum menguji plot ini untuk mengembalikan
pengaturan bawaan grafik (graphics defaults). Hal ini tidak diperlukan
apabila Anda yakin bahwa plot Anda berfungsi dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/Emt%204-155.png](images/Emt%204-155.png)

Terkadang, kita mungkin ingin menggambar sesuatu yang tidak dapat
dilakukan oleh plot2d, tetapi hampir bisa.


Pada fungsi berikut, kita membuat plot impuls logaritmik (logarithmic
impulse plot). Fungsi plot2d dapat membuat plot logaritmik, tetapi
tidak untuk batang impuls (impulse bars).


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita mengujinya dengan nilai-nilai yang berdistribusi
eksponensial (exponentially distributed values).


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/Emt%204-156.png](images/Emt%204-156.png)

Mari kita menganimasikan sebuah kurva 2D menggunakan plot langsung
(direct plots). Perintah plot(x,y) hanya menggambar sebuah kurva ke
dalam jendela plot (plot window). Perintah setplot(a,b,c,d) menetapkan
jendela tersebut.


Fungsi wait(0) memaksa plot untuk ditampilkan pada jendela grafik
(graphics windows). Jika tidak, penggambaran ulang (redraw) hanya
terjadi pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa pun untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter logplot untuk skala logaritmik (logarithmic
scales). Plot logaritmik dapat digambar dengan menggunakan skala
logaritmik pada sumbu y dengan logplot=1, atau menggunakan skala
logaritmik pada sumbu x dan y dengan logplot=2, atau pada sumbu x
dengan logplot=3.


* 
logplot=1: logaritmik pada sumbu y (y-logarithmic)

* 
logplot=2: logaritmik pada sumbu x dan y (x-y-logarithmic)

* 
logplot=3: logaritmik pada sumbu x (x-logarithmic)


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/Emt%204-157.png](images/Emt%204-157.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/Emt%204-158.png](images/Emt%204-158.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/Emt%204-159.png](images/Emt%204-159.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/Emt%204-160.png](images/Emt%204-160.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/Emt%204-161.png](images/Emt%204-161.png)

Hal ini juga berlaku untuk plot data (data plots).


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/Emt%204-162.png](images/Emt%204-162.png)

\>load "C:\\Users\\ASUS\\Euler\\EulerTemp.e"


    Could not open C:\Users\ASUS\Euler\EulerTemp.e!
    Error in:
    load "C:\Users\ASUS\Euler\EulerTemp.e" ...
                                          ^

# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi serbaguna untuk plot pada bidang (plot 2D). Fungsi ini dapat membuat
plot fungsi satu peubah, plot data, kurva pada bidang, plot batang, grid
bilangan kompleks, dan plot implisit fungsi dua peubah.


Parameter




x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : daerah plot (default a=-2, b=2)


r         : jika r diberikan, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau vektor [rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : tentukan rentang y secara otomatis (default)


square    : jika benar, usahakan rentang x-y tetap persegi


n         : banyak selang (default bersifat adaptif)


grid      : 0 = tanpa grid dan label,


            1 = hanya sumbu,


            2 = grid normal (lihat di bawah untuk banyak garis grid)


            3 = sumbu di dalam


            4 = tanpa grid


            5 = grid penuh termasuk margin


            6 = tanda (tick) pada bingkai


            7 = hanya sumbu


            8 = hanya sumbu, dengan sub-tanda


frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan grid


margin    : bilangan antara 0 dan 0.4 untuk margin di sekitar plot


color     : Warna kurva. Jika berupa vektor warna, vektor tersebut akan dipakai


            untuk setiap baris matriks plot. Pada plot titik, vektor tersebut


            sebaiknya berupa vektor kolom. Jika vektor baris atau matriks warna


            penuh dipakai untuk plot titik, warna tersebut dipakai untuk setiap


            titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini dapat lebih kecil dari 1 untuk garis yang sangat tipis.


style     : Gaya plot untuk garis, penanda, dan isian.


            Untuk titik gunakan


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (bentuk terisi)


            "[]w", "&lt;&gt;w", "ow" (tidak transparan)


            Untuk garis gunakan


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            Untuk poligon terisi atau plot batang gunakan


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : gambar titik-titik tunggal, bukan ruas garis


addpoints : jika benar, gambar ruas garis dan titik


add       : tambahkan plot ke plot yang sudah ada


user      : aktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : plot batang (x adalah batas selang, y adalah nilai selang)


histogram : gambar frekuensi x pada n subselang


distribution=n : gambar distribusi x dengan n subselang


even      : pakai nilai bulat (integer) untuk histogram otomatis.


steps     : gambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : pakai plot adaptif (n adalah banyak langkah minimal)


level     : gambar garis tinggi (level) fungsi implisit dua peubah


outline   : gambar batas rentang level.




Jika nilai level berupa matriks 2xn, rentang level akan digambar


dengan warna memakai gaya isian yang diberikan. Jika outline benar,


batasnya akan digambar dengan warna kontur. Dengan fitur ini, daerah


f(x,y) di antara batas-batas tertentu dapat ditandai.




hue       : tambahkan warna hue pada plot level untuk menunjukkan nilai


            fungsi


contour   : pakai plot level dengan level otomatis


nc        : banyak garis level otomatis


title     : judul plot (default "")


xl, yl    : label untuk sumbu-x dan sumbu-y


smaller   : jika &gt;0, akan ada lebih banyak ruang di kiri untuk label.


vertical  :


  Menyalakan atau mematikan label vertikal. Ini mengubah variabel global


  verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur teks


  vertikal, nilai 2 memakai label numerik vertikal pada sumbu y.


filled    : isi plot kurva


fillcolor : warna isian untuk batang dan kurva terisi


outline   : batas untuk poligon terisi


logplot   : atur plot logaritmik


            1 = logplot pada y,


            2 = logplot pada xy,


            3 = logplot pada x


own       :


  String yang menunjuk ke rutin plot buatan sendiri. Dengan &gt;user, Anda


  memperoleh interaksi pengguna yang sama seperti pada plot2d. Rentang akan


  diatur sebelum setiap pemanggilan fungsi Anda.


maps      : petakan ekspresi (0 lebih cepat), fungsi selalu dipetakan.


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping  : mengaktifkan/menonaktifkan pemotongan (default: aktif)


title     :


  Ini dapat dipakai untuk menjelaskan plot. Judul akan muncul di atas


  plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan


  xl="string" atau yl="string". Label lain dapat ditambahkan dengan


  fungsi label() atau labelbox(). Judul dapat berupa string unicode


  atau gambar rumus LaTeX.


cgrid     :


  Menentukan banyak garis grid untuk plot grid kompleks. Sebaiknya


  merupakan pembagi dari ukuran matriks dikurangi 1 (banyak


  subselang). cgrid dapat berupa vektor [cx,cy].


Ikhtisar


Fungsi ini dapat menggambar


* 
ekspresi, kumpulan pemanggilan (call collection), atau fungsi satu peubah,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
plot batang,

* 
grid bilangan kompleks,

* 
poligon.


Jika fungsi atau ekspresi diberikan untuk xv, plot2d() akan menghitung


nilai pada rentang yang diberikan memakai fungsi atau ekspresi tersebut. Ekspresi


harus berupa ekspresi dalam peubah x. Rentang harus ditentukan pada parameter a


dan b, kecuali rentang default [-2,2] hendak dipakai. Rentang y akan dihitung


secara otomatis, kecuali c dan d ditentukan, atau jari-jari r, yang menghasilkan


rentang [-r,r] untuk x dan y. Untuk plot fungsi, plot2d secara default memakai


evaluasi fungsi yang adaptif. Untuk mempercepat plot fungsi yang rumit, matikan


hal ini dengan &lt;adaptive, dan jika perlu kurangi banyak selang n. Selain itu,


plot2d() secara default memakai pemetaan (mapping), yaitu menghitung elemen plot


satu per satu. Jika ekspresi atau fungsi Anda dapat menangani vektor x, Anda


dapat mematikannya dengan &lt;maps agar evaluasi lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen. 


Jika fungsi atau ekspresi untuk xv maupun untuk yv ditentukan,


plot2d() akan menghitung kurva dengan nilai xv sebagai koordinat-x


dan nilai yv sebagai koordinat-y. Dalam hal ini, rentang harus


ditentukan untuk parameter dengan xmin, xmax. Ekspresi yang termuat


dalam string harus selalu berupa ekspresi dalam peubah parameter x.


