# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang  

koordinat


  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
sumbu-x dan y adalah -r sd r


  plotPoint (P, "P"): menggambar titik P dan diberi label "P"


  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


  plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.  

ax+by=c.


  lineWithDirection(A,v): garis melalui A searah vektor v


  getLineDirection(g): vektor arah (gradien) garis g


  getNormal(g): vektor normal (tegak lurus) garis g


  getPointOnLine(g):  titik pada garis g


  perpendicular(A, g):  garis melalui A tegak lurus garis g


  parallel (A, g):  garis melalui A sejajar garis g


  lineIntersection(g, h):  titik potong garis g dan h


  projectToLine(A, g):   proyeksi titik A pada garis g


  distance(A, B):  jarak titik A dan B


  distanceSquared(A, B):  kuadrat jarak A dan B


  quadrance(A, B): kuadrat jarak A dan B


  areaTriangle(A, B, C):  luas segitiga ABC


  computeAngle(A, B, C):   besar sudut &lt;ABC


  angleBisector(A, B, C): garis bagi sudut &lt;ABC


  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r


  getCircleCenter(c):  pusat lingkaran c


  getCircleRadius(c):  jari-jari lingkaran c


  circleThrough(A,B,C):  lingkaran melalui A, B, C


  middlePerpendicular(A, B): titik tengah AB


  lineCircleIntersections(g, c): titik potong garis g dan lingkaran c


  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan
c2


  planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan  

y dengan titik A pada


  sisi positif (kanan/atas) garis


  quad(A,B): kuadrat jarak AB


  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan


  alpha sudut yang menghadap sisi a.


  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk
suatu segitiga


  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
sa=sin(phi)^2 spread a.


## Uraian Materi: Dasar-dasar Geometri Analitik dan Geometri Rasional

1. Garis. Garis yang melalui A(x1,y1) dan B(x2,y2) dinyatakan EMT
sebagai vektor [a,b,c], yang berarti persamaan ax+by=c, dengan


$$a=-(y_2-y_1),\qquad b=x_2-x_1,\qquad c=ax_1+by_1 .$$Vektor (a,b) adalah vektor normal garis, sehingga garis tegak lurus
dibentuk dengan memutar vektor ini. Jarak titik P(x0,y0) ke garis
tersebut adalah


$$d(P,g)=\frac{|ax_0+by_0-c|}{\sqrt{a^2+b^2}} ,$$dan ruas kiri ax+by-c dibagi akar(a^2+b^2) disebut bentuk Hesse
apabila titik acuan dipilih di sisi positif garis.


2. Luas segitiga. Untuk segitiga ABC dengan titik-titik sudut
A(xA,yA), B(xB,yB), C(xC,yC),


$$L_{\triangle ABC}=\frac12\left|(x_B-x_A)(y_C-y_A)-(x_C-x_A)(y_B-y_A)\right| .$$Fungsi areaTriangle menghasilkan nilai tanpa tanda mutlak, sehingga
tandanya bergantung pada orientasi titik (hasil negatif berarti urutan
A, B, C searah jarum jam). Luas adalah nilai mutlaknya. Rumus Heron
untuk sisi a, b, c dan s=(a+b+c)/2 adalah


$$L=\sqrt{s(s-a)(s-b)(s-c)} .$$3. Lingkaran luar dan lingkaran dalam. Pusat lingkaran luar adalah
titik potong garis-garis sumbu sisi, dan pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut. Jari-jari R dan r memenuhi


$$R=\frac{abc}{4L},\qquad r=\frac{L}{s},\qquad OI^2=R^2-2Rr\quad(\text{rumus Euler}) ,$$dengan O pusat lingkaran luar dan I pusat lingkaran dalam. Titik berat
M, titik tinggi H, dan pusat lingkaran luar O terletak segaris pada
garis Euler, dengan


$$MH=2\,MO .$$4. Irisan kerucut sebagai tempat kedudukan titik. Parabola adalah
himpunan titik yang berjarak sama ke sebuah titik (fokus) dan sebuah
garis (direktriks). Elips dengan fokus P dan Q adalah himpunan titik M
dengan MP+MQ=2a (konstan), sedangkan hiperbola adalah himpunan titik M
dengan |MP-MQ|=2a. Jika jarak kedua fokus 2c, maka


$$\text{elips: }\ \frac{x^2}{a^2}+\frac{y^2}{b^2}=1,\ b^2=a^2-c^2;\qquad \text{hiperbola: }\ \frac{x^2}{a^2}-\frac{y^2}{b^2}=1,\ b^2=c^2-a^2 .$$5. Trigonometri rasional (N.J. Wildberger). Quadrance dua titik adalah
kuadrat jaraknya, dan spread dua garis adalah kuadrat sinus sudut di
antara keduanya:


$$Q(A,B)=(x_B-x_A)^2+(y_B-y_A)^2,\qquad s=\sin^2\theta .$$Pada segitiga dengan quadrance sisi a, b, c dan spread s_a, s_b, s_c
di titik-titik sudut yang berhadapan, berlaku teorema Pythagoras
(a+b=c untuk segitiga siku-siku), hukum silang, hukum spread, dan
aturan triple spread:


$$(b+c-a)^2=4bc(1-s_a),\qquad \frac{a}{s_a}=\frac{b}{s_b}=\frac{c}{s_c},\qquad (s_a+s_b+s_c)^2=2(s_a^2+s_b^2+s_c^2)+4s_as_bs_c .$$6. Titik Fermat. Titik F yang meminimumkan MA+MB+MC. Jika semua sudut
segitiga kurang dari 120°, F berada di dalam segitiga dan melihat
setiap sisi dengan sudut 120°; jika ada sudut yang tidak kurang dari
120°, F adalah titik sudut tersebut.


7. Geometri bola. Posisi di bumi dinyatakan dengan (lintang, bujur).
Jarak lingkaran besar pada bola berjari-jari R antara posisi (f1,l1)
dan (f2,l2) adalah


$$d=R\arccos\!\big(\sin\varphi_1\sin\varphi_2+\cos\varphi_1\cos\varphi_2\cos(\lambda_2-\lambda_1)\big) ,$$dan luas segitiga bola dengan sudut-sudut alpha, beta, gamma adalah


$$L=R^2(\alpha+\beta+\gamma-\pi) \quad(\text{kelebihan sudut}) .$$## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarlah.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran. Format garis adalah [a,b,c], yang menyatakan garis dengan
persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang melalui A dan tegak lurus BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarlah titik tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/Emt%207-012.png](images/Emt%207-012.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang gambar lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/Emt%207-014.png](images/Emt%207-014.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat
lingkaran dalam adalah titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/Emt%207-015.png](images/Emt%207-015.png)

Penjelasan: Garis h melalui A dan tegak lurus BC, sehingga titik D
adalah kaki tinggi dari A dan AD merupakan tinggi segitiga terhadap
alas BC. Luas yang dihitung dengan setengah kali alas kali tinggi,
dengan fungsi areaTriangle, dan dengan jarak AD yang dikalikan BC
semuanya bernilai 1.5, sehingga ketiga cara konsisten. Sudut di C
adalah arccos(4/5), yaitu 36°52'11.63'', karena vektor CA=(-1,-2) dan
CB=(-2,-1) memberikan hasil kali titik 4 dan panjang masing-masing
akar(5).


Segitiga ABC sama kaki dengan CA=CB=akar(5) dan AB=akar(2). Akibatnya
pusat lingkaran luar O=(7/6,7/6) dan pusat lingkaran dalam
P=(0.8604,0.8604) berada pada garis y=x, yaitu garis bagi sudut C
sekaligus garis sumbu AB. Jari-jari lingkaran luarnya R=1.1785 dan
jari-jari lingkaran dalamnya r=0.5097.


## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


## Jawaban Latihan Contoh 1

Soal 1. Titik singgung lingkaran dalam dengan sisi-sisi segitiga
adalah proyeksi pusat lingkaran dalam P pada masing-masing sisi.


\>D1=projectToLine(P,lineThrough(A,B)); // titik singgung pada sisi AB

\>D2=projectToLine(P,lineThrough(B,C)); // titik singgung pada sisi BC

\>D3=projectToLine(P,lineThrough(C,A)); // titik singgung pada sisi CA

\>D1, D2, D3


    [0.5,  0.5]
    [0.632456,  1.31623]
    [1.31623,  0.632456]

Soal 2. Segitiga D1D2D3 digambar dengan menghubungkan ketiga titik
singgung.


\>color(3); plotSegment(D1,D2); plotSegment(D2,D3); plotSegment(D3,D1); ...  
\>     plotPoint(D1,"D1"); plotPoint(D2,"D2"); plotPoint(D3,"D3"); color(1):


![images/Emt%207-016.png](images/Emt%207-016.png)

\>norm(D1-D2), norm(D2-D3), norm(D3-D1)


    0.826905214631
    0.966999966873
    0.826905214631

Penjelasan: Panjang D1D2 sama dengan D1D3, sedangkan D2D3 lebih
panjang. Jadi segitiga singgung D1D2D3 adalah segitiga sama kaki. Hal
ini wajar karena ABC sendiri sama kaki (CA=CB), dan seluruh
konfigurasi simetris terhadap garis y=x, yang melalui D1 dan titik
tengah D2D3.


Soal 3. Luas segitiga D1D2D3 (diambil nilai mutlaknya) dan
perbandingannya dengan luas ABC.


\>LD=abs(areaTriangle(D1,D2,D3))


    0.324341649025

\>LD/areaTriangle(A,B,C), r/(2\*R)


    0.216227766017
    0.216227766017

Penjelasan: Luas segitiga singgung adalah 0.3243, atau 21.62% dari
luas ABC. Perbandingan ini sama dengan r/(2R), karena untuk sebarang
segitiga luas segitiga singgungnya sama dengan


$$L_{D_1D_2D_3}=\frac{r}{2R}\,L_{\triangle ABC} .$$Soal 4. Garis bagi sudut yang ketiga (di titik B) diperiksa melalui P
dengan memotongkannya dengan garis bagi di A, lalu membandingkannya
dengan P.


\>g3=angleBisector(A,B,C); // garis bagi <ABC

\>Q=lineIntersection(g3,g); round(Q-P,10)


    [0,  0]

\>color(2); plotLine(g3); color(1):


![images/Emt%207-018.png](images/Emt%207-018.png)

Penjelasan: Selisih Q-P bernilai nol (pada ketelitian 10 angka
desimal), sehingga garis bagi sudut di B, garis bagi di A, dan garis
bagi di C bertemu di satu titik P. Ini sesuai dengan teorema bahwa
ketiga garis bagi sudut segitiga bertemu di titik pusat lingkaran
dalam, yaitu titik yang berjarak sama ke ketiga sisi.


Soal 5. Jari-jari lingkaran dalam adalah ruas garis dari P ke ketiga
titik singgung.


\>color(2); plotSegment(P,D1); plotSegment(P,D2); plotSegment(P,D3); color(1):


![images/Emt%207-019.png](images/Emt%207-019.png)

\>norm(P-D1), norm(P-D2), norm(P-D3)


    0.509653732104
    0.509653732104
    0.509653732104

Penjelasan: Ketiga ruas garis sama panjang dan sama dengan r=0.5097.
Setiap jari-jari tegak lurus pada sisi yang disinggungnya di titik
singgung, sebab titik singgung adalah proyeksi P pada sisi tersebut.


Soal 6. Luas lingkaran luar dan lingkaran dalam, serta hubungannya
dengan luas segitiga.


\>Lc=pi\*R^2, Ld=pi\*r^2


    4.36332312999
    0.81601903655

\>L=areaTriangle(A,B,C); Lc/L, Ld/L


    2.90888208666
    0.544012691033

\>s=(norm(A-B)+norm(B-C)+norm(C-A))/2; r\*s, norm(A-B)\*norm(B-C)\*norm(C-A)/(4\*L)


    1.5
    1.17851130198

\>norm(O-P)^2, R^2-2\*R\*r


    0.187623522129
    0.187623522129

Penjelasan: Luas lingkaran luar adalah 4.3633 dan luas lingkaran dalam
adalah 0.8160, yaitu masing-masing 2.909 kali dan 0.544 kali luas
segitiga ABC. Kedua perbandingan ini tidak konstan untuk sebarang
segitiga, karena bergantung pada bentuk segitiga. Hubungan yang
berlaku untuk semua segitiga adalah


$$L=r\,s,\qquad L=\frac{abc}{4R},\qquad OI^2=R^2-2Rr .$$Perhitungan di atas menunjukkan r*s=1.5=L, abc/(4L)=R=1.1785, dan
OI^2=R^2-2Rr=0.1876. Dari rumus Euler diperoleh R&gt;=2r (sebab OI^2&gt;=0),
dan pada segitiga ini R/r=2.312 sehingga ketaksamaan tersebut
dipenuhi.


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan
Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak
lagi) di Maxima. Dengan demikian, sekarang kita dapat melakukan
perhitungan simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja sama seperti
fungsi-fungsi Euler, tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat dengan mudah memperoleh persamaan suatu garis.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

Penjelasan: Dengan Maxima, hasil perhitungan berupa bilangan eksak.
Garis c melalui B dan C memiliki persamaan -x+2y=2, atau y=x/2+1.
Garis h melalui A dan tegak lurus c adalah 2x+y=2, dan titik potongnya
dengan c adalah Q=(2/5,6/5). Jarak AQ adalah 3/akar(5)=1.3416, sama
dengan tinggi AD pada Contoh 1 (karena Q=D). Lingkaran luar memiliki
pusat (7/6,7/6) dan jari-jari 5/(3 akar(2))=1.1785, dan sudut ACB sama
dengan arccos(4/5). Garis bagi sudut ACB adalah y=x, dan titik potong
dua garis bagi sudut adalah ((akar(10)+2)/6, (akar(10)+2)/6), yang
jika dievaluasi sama dengan hasil numerik 0.860379610028.


## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat menentukan titik potong garis dengan
lingkaran, dan lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Titik potong garis dengan lingkaran menghasilkan dua titik dan
banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/Emt%207-034.png](images/Emt%207-034.png)

Hal yang sama dengan Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama
adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/Emt%207-036.png](images/Emt%207-036.png)

Penjelasan: Garis l adalah x+y=3 dan lingkaran c berpusat di (1,0)
dengan jari-jari 4. Titik potongnya adalah (2+akar(7),
1-akar(7))=(4.6458,-1.6458) dan (2-akar(7),
1+akar(7))=(-0.6458,3.6458), dengan banyak titik potong f=2. Sudut
P1CP2 bernilai 69°17'42.68'' untuk kedua posisi titik C pada
lingkaran, karena keduanya adalah sudut keliling yang menghadap busur
yang sama (busur P1P2). Ini sesuai dengan teorema sudut keliling:
sudut keliling yang menghadap busur yang sama adalah sama besar.


## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut.
Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus)
AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/Emt%207-037.png](images/Emt%207-037.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat
umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik potongnya cukup rumit. Namun kita dapat
menyederhanakannya jika diselesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Hasil ini ternyata sama dengan garis sumbu, yang dihitung dengan cara
yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


Penjelasan: Garis sumbu AB dibentuk dari dua titik potong kedua
lingkaran. Titik-titik potong tersebut berjarak sama ke A dan B,
sehingga garis yang melaluinya adalah tempat kedudukan titik yang
berjarak sama ke A dan B, yaitu garis sumbu. Pada koordinat umum
diperoleh bahwa persamaan garis melalui kedua titik potong sama dengan
persamaan garis sumbu yang dihitung dengan fungsi middlePerpendicular.
Hasil kali gradien garis g (garis sumbu) dan garis h (garis AB) adalah
-1, sehingga keduanya saling tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/Emt%207-046.png](images/Emt%207-046.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Ambil solusi y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , \left[ 1 , 0 , 4 \right] \right)=\frac{a\,\left| 
 {\it ysol}\right| }{2}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\left| {\it ysol}\right| $$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    Variable or function ysol not found.
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5 ...
            ^

Jelas pula bahwa ini adalah segitiga dengan luas maksimum untuk dua
sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


    Variable or function ysol not found.
    Error in expression: 3*abs(ysol)/2
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Kasus umumnya juga dapat diselesaikan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $solve(diff(H(a,b,c)^2,c)=0,c) ...
                                  ^

Sekarang kita cari himpunan semua titik yang memenuhi b+c=d untuk
suatu konstanta d. Telah diketahui bahwa himpunan ini berupa elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    s1 &amp;= subst(d-c,b,sol[2]); $s1 ...
                             ^

Dan jadikan hasilnya fungsi.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$0$$$$0$$Sekarang kita dapat menggambar himpunan tersebut. Panjang sisi b
bervariasi dari 1 sampai 4. Telah diketahui bahwa kita memperoleh
elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/Emt%207-051.png](images/Emt%207-051.png)

Kita dapat memeriksa persamaan umum elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,$$dengan (xm,ym) adalah titik pusat, dan u serta v adalah setengah
panjang sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$\frac{a^2}{d^2}$$Kita lihat bahwa tinggi, dan dengan demikian luas segitiga, maksimum
untuk x=0. Jadi luas segitiga dengan a+b+c=d maksimum apabila segitiga
tersebut sama sisi. Kita ingin menurunkannya secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{a\,{\it ysol}^2}{2}=0 , 0=0 \right] $$Kita memperoleh beberapa minimum, yaitu segitiga dengan salah satu
sisinya 0, dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=0 , b={\it \%r_1} \right]  \right] $$Ada pula metode Lagrange, yang memaksimumkan H(a,b,c)^2 terhadap
a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

Kita dapat membuat gambar situasi ini.


Pertama, tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian tentukan rentang gambar, dan gambar titik-titik tersebut.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    ... otPoint(mxmeval("C"),"C"); plotPoint(mxmeval("A"),"A"): ...
                                                         ^

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    plotSegment(mxmeval("A"),mxmeval("C")); plotSegment(mxmeval("B ...
                            ^

Hitung garis-garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat lingkaran luarnya.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{\sqrt{{\it a_2}^2+{\it a_1}^2}\,\sqrt{{\it a_2}^2+{\it a_1}^2
 -2\,a\,{\it a_1}+a^2}}{2\,\left| {\it a_2}\right| }$$Mari kita tambahkan ini ke gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    Variable a2 not found!
    Use global variables or parameters for string evaluation.
    Error in ^
    Error in expression: [a/2,(a2^2+a1^2-a*a1)/(2*a2)]
    Error in:
    plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmev ...
                 ^

Dengan geometri, kita turunkan rumus sederhana


untuk jari-jari tersebut. Kita dapat memeriksa kebenarannya dengan Maxima. Maxima hanya akan
memfaktorkannya jika kita kuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$\left[ \frac{{\it a_2}^2+{\it a_1}^2}{{\it a_2}^2} , 0 , \frac{16\,
 \left({\it a_2}^2+{\it a_1}^2\right)}{{\it a_2}^2} \right] $$Penjelasan: Dengan menyelesaikan sistem x^2+y^2=b^2 dan (x-a)^2+y^2=c^2 diperoleh tinggi y dan rumus
Heron. Misalnya, untuk sisi 2, 5, 6 luasnya 3 akar(39)/4=4.6837. Untuk segitiga siku-siku 3, 4, 5
luasnya 6, dan kurva H(3,4,x) mencapai maksimum 6 di x=5 sebab untuk dua sisi yang diketahui luas
maksimum dicapai saat keduanya tegak lurus, yaitu x=akar(3^2+4^2)=5. Solusi umumnya c=±akar(a^2+b^2)
atau c=0 (segitiga yang menjadi garis).


Himpunan titik A dengan b+c=d konstan adalah elips dengan fokus B dan C, sebab jumlah jarak A ke
kedua titik B dan C konstan. Pusatnya (a/2,0), setengah sumbu mayornya d/2, dan setengah sumbu
minornya akar(d^2-a^2)/2; hal ini dibuktikan oleh hasil ratsimp bernilai 1. Dengan keliling tetap,
luas maksimum dicapai oleh segitiga sama sisi a=b=c=d/3, sebagaimana ditunjukkan oleh solusi sistem
persamaan dengan metode turunan parsial dan metode Lagrange. Solusi lain adalah segitiga yang salah
satu sisinya 0, yang merupakan titik minimum.


Rumus jari-jari lingkaran luar yang diperoleh adalah
R=abc/akar((a+b+c)(-a+b+c)(a-b+c)(a+b-c))=abc/(4L). Bilangan imajiner i muncul pada keluaran Maxima
karena akar(c-b-a) bernilai imajiner pada segitiga, namun faktor i pada pembilang dan penyebut
saling menghapus. Hasil terakhir menunjukkan bahwa c^2/sin^2(B)=(2R)^2, yaitu aturan sinus
a/sin(A)=2R.


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sebarang segitiga yang tidak sama sisi. Garis ini
merupakan garis pusat segitiga, dan melalui beberapa titik penting segitiga, antara lain titik
tinggi (ortosentrum), pusat lingkaran luar, titik berat (centroid), titik Exeter, dan pusat
lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada suatu segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita gunakan definisi yang tampak
pada ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, kita siapkan bidang gambar dan menambahkan titik-titik ke dalamnya.
Semua gambar objek geometri ditambahkan pada gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/Emt%207-060.png](images/Emt%207-060.png)

Berikut luas segitiga dengan rumus determinan. Tentu saja, kita harus mengambil nilai mutlak hasil
ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien-koefisien sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga memperoleh rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik yang berada di sisi positif bentuk Hesse.
Substitusi titik tersebut menghasilkan jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita hitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambar lingkaran dan titik pusatnya. Cu dan U bersifat simbolik; kita evaluasi ekspresi-ekspresi ini
untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/Emt%207-067.png](images/Emt%207-067.png)

Kita dapat menghitung titik potong tinggi-tinggi segitiga ABC (ortosentrum) secara numerik dengan
perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan ke gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/Emt%207-070.png](images/Emt%207-070.png)

Titik berat harus terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/Emt%207-072.png](images/Emt%207-072.png)

Teori menyatakan MH=2*MO. Kita perlu menyederhanakannya dengan radcan untuk mendapatkannya.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi geometri juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan ini ke gambar.


\>color(5); plotCircle(LD()):


![images/Emt%207-077.png](images/Emt%207-077.png)

Penjelasan: Titik tinggi H=(11/7,2/7), pusat lingkaran luar O=(3/14,5/14), dan titik berat
M=(2/3,1/3) terletak pada satu garis, yaitu garis Euler dengan persamaan -x/14-19y/14=-1/2.
Substitusi M ke persamaan garis menghasilkan -1/2=-1/2 sehingga M berada pada garis Euler, dan
perbandingan jarak MH/MO=2 sesuai teori bahwa M membagi OH dengan perbandingan OM:MH=1:2. Luas
segitiga adalah |-7/2|=3.5, sudut ACB=arccos(4/(akar(5)akar(13)))=60°15'18.43'', dan jarak C ke
garis AB adalah 7/akar(10).


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/Emt%207-079.png](images/Emt%207-079.png)

Ini seharusnya berupa suatu fungsi, tetapi pemecah (solver) bawaan Maxima hanya dapat menemukan
solusinya jika persamaannya dikuadratkan. Akibatnya, kita memperoleh solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


maxima: akar[1]


Dengan menambahkan solusi pertama ke gambar, terlihat bahwa kurva tersebut memang tempat kedudukan
yang kita cari. Teori menyatakan bahwa kurva ini adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/Emt%207-080.png](images/Emt%207-080.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.
Sekarang kita pilih titik T yang lain, misalnya pada x=-3, kemudian bandingkan jarak T ke C dan
jarak T ke garis AB.


\>T2=[-3,g(-3)]; T2


    [-3,  2.5963]

\>distance(T2,C)


    4.04420196397

\>distance(T2,projectToLine(T2,lineThrough(A,B)))


    4.04420196397

Penjelasan: Kedua jarak bernilai sama (4.0442), yaitu jarak T2 ke titik C dan jarak T2 ke garis AB.
Dengan demikian T2 juga berada pada tempat kedudukan titik-titik yang berjarak sama ke titik dan
garis, yaitu parabola dengan fokus C dan garis arah AB. Kurva ini berupa parabola yang miring
(diputar) karena garis arah AB tidak sejajar sumbu koordinat.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi dari ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions", Wildberger
mengusulkan untuk mengganti konsep klasik jarak dan sudut dengan quadrance dan spread. Dengan
keduanya, banyak contoh yang memang dapat diselesaikan tanpa fungsi trigonometri dan tetap
"rasional".


Berikut ini diperkenalkan konsep-konsepnya dan diselesaikan beberapa masalah. Di sini digunakan
perhitungan simbolik Maxima, yang menyembunyikan keunggulan utama trigonometri rasional, yaitu bahwa
perhitungannya dapat dilakukan hanya dengan pensil dan kertas. Anda dipersilakan memeriksa hasilnya
tanpa komputer.


Intinya, perhitungan rasional simbolik sering menghasilkan hasil yang sederhana. Sebaliknya,
trigonometri klasik menghasilkan hasil trigonometri yang rumit, yang hanya dapat dievaluasi sebagai
hampiran numerik.


\>load geometry;


Sebagai pengantar, digunakan segitiga siku-siku dengan perbandingan Mesir yang terkenal, yaitu 3, 4,
dan 5. Perintah-perintah berikut adalah perintah Euler untuk menggambar geometri bidang yang
terdapat di file Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/Emt%207-087.png](images/Emt%207-087.png)

Tentu saja,


dengan wa adalah sudut di A. Cara yang biasa untuk menghitung sudut ini adalah dengan invers sinus.
Hasilnya berupa sudut yang tidak "rapi", yang hanya dapat dicetak secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama trigonometri rasional adalah quadrance, yang menggantikan jarak. Quadrance sebenarnya
hanyalah kuadrat jarak. Berikut ini, a, b, dan c menyatakan quadrance sisi-sisinya.


Dengan demikian teorema Pythagoras menjadi sederhana: a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua trigonometri rasional adalah spread. Spread mengukur besar bukaan antara dua garis.
Nilainya 0 jika kedua garis sejajar, dan 1 jika kedua garis tegak lurus. Spread sama dengan kuadrat
sinus sudut antara kedua garis.


Spread garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah quadrance sebarang segitiga siku-siku yang salah satu titik sudutnya di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudutnya. Namun sifat bahwa sudut mudah dijumlahkan
menjadi hilang.


Tentu saja, kita dapat mengubah nilai hampiran sudut wa menjadi spread dan mencetaknya sebagai
pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum silang" (cross law) berikut.


Di sini a, b, dan c adalah quadrance sisi-sisi segitiga, dan sa adalah spread di titik sudut A. Sisi
a, seperti biasa, berhadapan dengan titik sudut A.


Hukum-hukum ini sudah diimplementasikan dalam file geometry.e yang telah kita muat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$Pada kasus kita diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang ini untuk mencari spread di A. Untuk itu, kita buat hukum silang
untuk quadrance a, b, dan c, kemudian kita selesaikan untuk spread sa yang tidak diketahui.


Hal ini mudah dilakukan dengan tangan, tetapi di sini digunakan Maxima. Tentu saja, kita memperoleh
hasil yang sudah kita ketahui.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Hasil ini sudah kita ketahui. Definisi spread merupakan kasus khusus dari hukum silang.


Kita juga dapat menyelesaikannya untuk a, b, c umum. Hasilnya adalah rumus untuk menghitung spread
suatu sudut segitiga bila diketahui quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$Hasil tersebut dapat dijadikan fungsi. Fungsi seperti itu sudah didefinisikan di file geometry.e
milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita gunakan untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya rasional, yang tidak mudah diperoleh dengan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Berikut ini sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lainnya

Sekarang, mari kita coba contoh yang lebih sulit.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Emt%207-096.png](images/Emt%207-096.png)

Dengan teorema Pythagoras, mudah menghitung jarak dua titik. Pertama digunakan fungsi distance dari
file Euler untuk geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi untuk quadrance antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiganya bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, kita hitung sudut dengan cara tradisional. Fungsi computeAngle menggunakan cara biasa
berdasarkan hasil kali titik dua vektor. Hasilnya berupa hampiran bilangan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan pensil dan kertas, kita dapat melakukan hal yang sama dengan hukum silang. Kita substitusikan
quadrance a, b, dan c ke hukum silang dan selesaikan untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Itulah yang dilakukan fungsi spread yang didefinisikan di "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama dengan trigonometri biasa jika dipaksa. Maxima menyederhanakan
bentuk sin(arccos(...)) menjadi pecahan. Kebanyakan siswa tidak dapat melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memperoleh spread di B, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


menurut definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat dengan program geometri C.a.R., yang dapat menggambar quadrance dan spread.


image: (20) Rational_Geometry_CaR.png


Menurut definisi, panjang ha adalah akar kuadrat dari quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita bekerja dengan quadrance!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di B untuk segitiga dengan sisi a, b, dan c. Kemudian kita hitung kuadrat
luasnya ("quadrea"), memfaktorkannya dengan Maxima, dan kita peroleh rumus Heron yang terkenal.


Harus diakui, ini sulit dilakukan dengan pensil dan kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

Kelemahan spread adalah bahwa spread tidak lagi dijumlahkan sederhana seperti sudut. Namun, ketiga
spread suatu segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sebarang tiga sudut yang jumlahnya 180°.


Karena spread dari


sama besar, aturan triple spread juga benar jika


Karena spread sudut negatif sama dengan spread sudut positifnya, aturan triple spread juga berlaku
jika


Sebagai contoh, kita dapat menghitung spread sudut 60°, yaitu 3/4. Persamaan tersebut mempunyai
solusi kedua, yaitu ketiga spread sama dengan 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread sudut 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, spread keduanya memenuhi persamaan
triple spread dengan a, b, 1. Dari perhitungan berikut diperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena spread sudut 180°-t sama dengan spread sudut t, rumus triple
spread juga berlaku jika salah satu sudut sama dengan jumlah atau
selisih dua sudut lainnya.


Dengan demikian kita dapat menentukan spread sudut rangkap. Perhatikan
bahwa terdapat dua solusi lagi. Kita jadikan hasilnya fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang telah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Emt%207-117.png](images/Emt%207-117.png)

Mari kita hitung panjang garis bagi sudut di A, dengan a, b, c umum.


\>&remvalue(a,b,c);


Pertama kita hitung spread sudut yang dibagi dua di A dengan rumus
triple spread.


Masalah pada rumus ini muncul lagi: terdapat dua solusi, dan kita
harus memilih yang benar. Solusi yang lain berkaitan dengan sudut
180°-wa yang dibagi dua.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Mari kita periksa untuk segitiga siku-siku Mesir.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudutnya di Euler setelah mengubah spread menjadi
radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/Emt%207-122.png](images/Emt%207-122.png)

Mari kita periksa sudut-sudutnya pada contoh ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita gunakan aturan sinus pada segitiga APC. Aturan ini menyatakan
bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku pada setiap segitiga. Jika dikuadratkan, aturan ini menjadi
"hukum spread"


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_c}$$dengan a, b, c adalah quadrance.


Karena spread CPA adalah 1-sa2, dari hukum tersebut diperoleh
bisa/1=b/(1-sa2) sehingga kita dapat menghitung bisa (quadrance garis
bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P dengan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan yang diperoleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/Emt%207-127.png](images/Emt%207-127.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread
bagi sudut-sudut di pusat O terhadap r. Dengan demikian kita
memperoleh rumus untuk kuadrat jari-jari lingkaran luar dalam
quadrance sisi-sisinya.


Kali ini Maxima menghasilkan beberapa nol kompleks, yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan r. Ini adalah teorema
sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Sebenarnya spread tersebut adalah b/(4r), dan kita lihat bahwa sudut
tali busur (sudut keliling) dari tali busur b adalah setengah sudut
pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$Penjelasan: Pada segitiga siku-siku 3, 4, 5 diperoleh spread di A
sebesar 9/25, yaitu sin^2(A)=(3/5)^2, sedangkan sudutnya sendiri hanya
dapat dicetak sebagai hampiran 36°52'11.63''. Hukum silang dengan a=9,
b=16, c=25 memberikan 1024=1024, dan jika diselesaikan untuk spread
diperoleh x=9/25. Pada segitiga dengan sisi a, a, 4a/7 spread-nya
rasional yaitu 6/7, sehingga sudutnya 67°47'32.44''.


Pada contoh kedua (A(1,2), B(4,3), C(0,4)) diperoleh quadrance c=10,
b=5, a=17. Karena b+c=15 tidak sama dengan a=17, segitiganya bukan
segitiga siku-siku. Spread di B adalah 49/170 sehingga kuadrat tinggi
ha adalah c*sb=49/17 dan luasnya akar(49/17)akar(17)/2=7/2, sama
dengan hasil rumus determinan. Rumus Heron muncul sebagai hasil
memfaktorkan (quadrea)=(-a+b+c)(a-b+c)(a+b-c)(a+b+c)/16.


Aturan triple spread memberikan spread sudut 60° yaitu 3/4, spread
sudut 90° yaitu 1 dengan a+b=1 untuk dua sudut yang berjumlah 90°, dan
spread sudut rangkap doublespread(a)=4a(1-a). Panjang garis bagi sudut
di A pada segitiga 3, 4, 5 adalah 4.21637, sama dengan jarak AP yang
dihitung langsung, dan P=(0,4/3). Rumus jari-jari lingkaran luar
periradius menghasilkan 1 untuk titik-titik pada lingkaran satuan, dan
teorema sudut tali busur menyatakan bahwa spread di keliling sama
dengan b/(4r), yaitu spread tali busur b dibagi 4r, sehingga sudut
keliling adalah setengah sudut pusat.


# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang memadankan sebuah titik M pada bidang dengan jarak AM ke
suatu titik tetap A mempunyai garis-garis kontur yang sangat
sederhana, yaitu lingkaran-lingkaran dengan pusat A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/Emt%207-131.png](images/Emt%207-131.png)

dan grafiknya juga sederhana: bagian atas sebuah kerucut.


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/Emt%207-132.png](images/Emt%207-132.png)

Tentu saja nilai minimum 0 dicapai di A.


## Dua Titik

Sekarang kita lihat fungsi MA+MB dengan A dan B titik-titik tetap.
Sebagai "fakta yang telah diketahui", kurva-kurva tingkatnya berupa
elips dengan titik-titik fokus A dan B; kecuali nilai minimum AB yang
konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/Emt%207-133.png](images/Emt%207-133.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/Emt%207-134.png](images/Emt%207-134.png)

Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/Emt%207-135.png](images/Emt%207-135.png)

## Tiga Titik

Sekarang persoalannya tidak sesederhana itu: kurang dikenal bahwa
MA+MB+MC mencapai minimum di satu titik pada bidang, tetapi
menentukannya tidak sederhana:


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya di A),
maka minimum dicapai tepat di titik sudut itu (sehingga nilai
minimumnya AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/Emt%207-136.png](images/Emt%207-136.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Emt%207-137.png](images/Emt%207-137.png)

2) Tetapi jika semua sudut segitiga ABC kurang dari 120°, minimum
dicapai di titik F di dalam segitiga, yaitu satu-satunya titik yang
melihat sisi-sisi segitiga ABC dengan sudut yang sama (masing-masing
120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/Emt%207-138.png](images/Emt%207-138.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Emt%207-139.png](images/Emt%207-139.png)

Menarik untuk mewujudkan gambar di atas dengan perangkat lunak
geometri; misalnya, ada perangkat lunak berbasis Java yang memiliki
perintah "garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre
de Fermat, yang menulis surat kepada para amatir lain seperti pastor
Marin Mersenne dan Blaise Pascal. Karena itu titik tunggal F yang
membuat FA+FB+FC minimum disebut titik Fermat segitiga. Namun
tampaknya beberapa tahun sebelumnya, Torricelli dari Italia telah
menemukan titik ini lebih dulu daripada Fermat. Bagaimanapun, tradisi
menyebut titik ini F...


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan meminimumkan
MA+MB+MC+MD. Misalkan Anda operator TV kabel dan ingin mencari lokasi
antena agar dapat melayani empat desa dengan kabel sesingkat mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/Emt%207-140.png](images/Emt%207-140.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/Emt%207-141.png](images/Emt%207-141.png)

Masih ada nilai minimum, dan nilai itu tidak dicapai di titik A, B, C,
maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini koordinat titik optimumnya rasional atau
hampir rasional...


Sekarang ABCD adalah persegi, sehingga kita perkirakan titik
optimumnya adalah pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/Emt%207-142.png](images/Emt%207-142.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/Emt%207-143.png](images/Emt%207-143.png)

Penjelasan: Fungsi jarak ke satu titik tetap memiliki garis kontur
berupa lingkaran dan grafik berupa kerucut. Jumlah jarak ke dua titik
tetap memiliki garis kontur berupa elips dengan fokus A dan B, dengan
nilai minimum AB yang konstan pada ruas AB. Untuk tiga titik, jika
semua sudut segitiga kurang dari 120° maka minimum berada di titik
Fermat F di dalam segitiga; jika ada sudut lebih dari 120° maka
minimum berada di titik sudut tersebut (pada contoh pertama di titik
A). Untuk empat titik, minimum tidak berada di titik sudut; pada
contoh pertama hasil neldermin adalah titik (0.142858,0.142857),
mendekati (1/7,1/7), dan untuk persegi minimum berada di pusat persegi
karena kesimetrian.


# Contoh 7: Bola Dandelin dengan Povray

Demonstrasi ini dapat dijalankan jika Povray terpasang dan
pvengine.exe ada di path program.


Pertama kita hitung jari-jari bola-bola tersebut.


Jika Anda perhatikan gambar di bawah, kita memerlukan dua lingkaran
yang menyinggung dua garis pembentuk kerucut, dan satu garis yang
membentuk bidang pemotong kerucut.


Kita gunakan file geometry.e milik Euler untuk ini.


\>load geometry;


Pertama, dua garis pembentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambar semuanya sampai di sini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/Emt%207-144.png](images/Emt%207-144.png)

Sekarang kita ambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Dan temukan pusat-pusat kedua lingkaran, yaitu ketika jarak-jaraknya
sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua solusi.


Kita evaluasi solusi-solusi simbolik tersebut, dan kita peroleh kedua
pusat serta kedua jari-jari.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambar lingkaran-lingkaran tersebut pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/Emt%207-148.png](images/Emt%207-148.png)

## Gambar dengan Povray

Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda
dapat mengubah perintah mana pun pada rangkaian perintah Povray
berikut, dan menjalankan ulang semua perintah dengan Shift-Return.


Pertama kita muat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur adegan (scene) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita tuliskan kedua bola ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran-lingkaran tempat bola
menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola-bola menyinggung bidang.
Kedua titik ini adalah titik-titik fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita hitung titik potong P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu pada tempat bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Untuk mendapatkan anaglif, kita perlu memasukkan semuanya ke dalam fungsi scene. Fungsi ini akan
dipakai dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/cyan untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

Penjelasan: Bola Dandelin adalah dua bola yang menyinggung kerucut dan bidang pemotong. Titik-titik
tempat bola menyinggung bidang adalah fokus irisan kerucut berupa elips. Untuk a=2 diperoleh dua
pusat u=1/3 dan u=1 pada sumbu, dengan jari-jari 0.149071 dan 0.447214. Jumlah jarak sebarang titik
pada elips ke kedua titik singgung tersebut sama dengan jarak antara kedua lingkaran singgung yang
diukur sepanjang garis pelukis kerucut, sehingga konstan. Inilah bukti bahwa irisan bidang dengan
kerucut yang berbentuk elips memenuhi definisi elips sebagai tempat kedudukan titik yang jumlah
jarak ke dua titik fokus konstan.


# Contoh 8: Geometri Bumi

Pada bagian ini kita akan melakukan beberapa perhitungan pada bola. Fungsi-fungsinya terdapat di
file "spherical.e" pada folder examples. Kita perlu memuat file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita gunakan vektor dengan dua koordinat dalam radian (utara dan
timur; nilai negatif untuk selatan dan barat). Berikut adalah koordinat Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat dicetak dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lain pada bola ideal. Vektor ini berbentuk
[arah, jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan jari-jari bumi pada
lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini merupakan hampiran yang baik. Rutin-rutin berikut menggunakan hampiran yang lebih baik lagi.
Pada jarak sependek ini hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Ada fungsi untuk arah (heading) yang memperhitungkan bentuk bumi yang elips. Sekali lagi, kita cetak
dengan cara yang lebih baik.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut suatu segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat dipakai untuk menghitung luas segitiga. Catatan: untuk segitiga kecil, hasilnya kurang
akurat karena galat pengurangan asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Ada fungsi khusus untuk ini, yang memakai lintang rata-rata segitiga
untuk menghitung jari-jari bumi, dan mengatasi galat pembulatan untuk
segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke suatu posisi. Vektor memuat arah
dan jarak, keduanya dalam radian. Untuk memperoleh vektor kita gunakan
svector. Untuk menambahkan vektor ke posisi, kita gunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, yaitu Tugu Jogja dan
Monas Jakarta (koordinatnya dicari dengan Google Earth).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429.66 km. Kita memperoleh hampiran
yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arahnya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika arah dan jarak tersebut ditambahkan
ke posisi semula. Hal ini karena fungsi invers tidak dihitung secara eksak, melainkan memakai
hampiran jari-jari bumi di sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Meskipun demikian, galatnya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah yang sama dari satu tujuan ke tujuan lain jika
ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah timur laut dari sebarang titik di
bumi; Anda akan berputar spiral menuju kutub utara. Lingkaran besar tidak mengikuti arah yang
konstan!


Perhitungan berikut menunjukkan bahwa kita menyimpang dari tujuan yang benar jika memakai arah yang
sama sepanjang perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak, dengan arah ke Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya meleset dari tujuan.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, ambil dua titik di bumi pada lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukan lingkaran lintang 30°, melainkan lintasan yang berawal
sekitar 10° lebih ke utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Tetapi jika kita mengikuti arah kompas ini, kita akan berputar spiral menuju kutub utara! Jadi kita
harus menyesuaikan arah di sepanjang jalan. Untuk keperluan kasar, kita sesuaikan setiap 1/10 dari
jarak total.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya belum tepat, sebab terjadi sedikit galat jika kita mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hampiran yang baik jika arah disesuaikan setiap 1/100 dari jarak total dari Tugu ke
Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS di sepanjang lingkaran besar ke
Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis fungsi yang menggambar bumi, kedua posisi, dan posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/Emt%207-149.png](images/Emt%207-149.png)

Atau gunakan plot3d untuk mendapatkan tampilan anaglif. Tampilan ini sangat bagus dengan kacamata
merah/cyan.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/Emt%207-150.png](images/Emt%207-150.png)

Penjelasan: Jarak FMIPA UNY-Solo adalah 53.89 km dan FMIPA UNY-Semarang adalah 88.01 km. Jarak Tugu
Jogja-Monas Jakarta menurut esdist adalah 431.57 km, sedangkan menurut Google Earth 429.66 km,
sehingga selisihnya sekitar 0.44%. Jumlah sudut segitiga FMIPA-Solo-Semarang adalah 180°0'10.77'',
jadi kelebihan sudutnya (spherical excess) 10.77'', dan luasnya sekitar 2123.7 km^2. Perintah luas
dengan asum-pi memakai rearth(48°); karena lintang segitiga sekitar 7°, sebaiknya dipakai
rearth(7°), tetapi selisihnya kecil (sekitar 0.2%) karena jari-jari bumi hanya berubah sedikit
antara kedua lintang, sehingga hasil esarea() yang memakai lintang rata-rata hampir sama.


Jika arah awal ke Monas dipertahankan selama 10 langkah, posisi akhir meleset 1.529 km dari Monas
karena lingkaran besar tidak memiliki arah konstan. Jika arah disesuaikan setiap 1/100 jarak, sisa
jaraknya 0.000 km. Pada contoh P1 (30°,10°) dan P2 (30°,50°), arah awal 79.69° berubah bertahap
menjadi 98.33° di akhir, karena lintasan terpendek pada bola melengkung ke utara lalu turun kembali.


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke
titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang
* melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisintya
merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya
bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung apabila hasil kali
panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu elips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
elips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan
ke Q selalu sama (konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
elips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang selisih jarak ke P dan
ke Q selalu sama (konstan).


## Jawaban Latihan

Soal 1. Segi-n beraturan dengan pusat O dan jari-jari lingkaran luar
r. Sudut pusat tiap sisi 360°/n, sehingga titik-titik sudutnya


$$V_k=\big(O_x+r\cos(\varphi+k\tfrac{2\pi}{n}),\ O_y+r\sin(\varphi+k\tfrac{2\pi}{n})\big),\quad k=0,1,\dots,n-1,$$dengan sudut awal phi=pi/2 untuk n ganjil (satu titik sudut di atas)
dan phi=0 untuk n genap (dua titik sudut di kanan dan kiri lurus
dengan pusat).


\>function segin (O,n,r) ...


      if mod(n,2)==1 then t=pi/2+(0:n-1)*2*pi/n;
      else t=(0:n-1)*2*pi/n; endif;
      return (O[1]+r*cos(t))' | (O[2]+r*sin(t))';
    endfunction
</pre>
\>function gambarsegin (O,n,r) ...


      V=segin(O,n,r);
      for i=1 to n; plotSegment(V[i],V[mod(i,n)+1]); end;
      plotPoint(O);
    endfunction
</pre>
\>setPlotRange(-2,17,-2,2); ...  
\>     for n=3 to 8; gambarsegin([3\*(n-3),0],n,1.2); end; insimg;


![images/Emt%207-152.png](images/Emt%207-152.png)

Untuk memeriksa hasilnya, titik sudut pertama segi-5 beraturan dengan jari-jari 1 dan pusat di titik
asal harus berada di atas, dan sisi segi-6 dengan r=2 harus sama dengan r.


\>V=segin([0,0],5,1); round(V[1],10)


    [0,  1]

\>V=segin([0,0],6,2); norm(V[1]-V[2]), 2\*2\*sin(pi/6)


    2
    2

\>6\*2^2\*sin(2\*pi/6)/2 // luas segi-6 beraturan dengan r=2


    10.3923048454

Penjelasan: Segi-3 sampai segi-8 beraturan tergambar berjajar,
masing-masing dengan pusat berjarak 3 satuan dari pusat sebelumnya.
Panjang sisi segi-n beraturan adalah 2 r sin(pi/n) dan luasnya


$$L=\frac n2\,r^2\sin\frac{2\pi}{n} ,$$sehingga pada segi-6 dengan r=2 sisinya 2 dan luasnya
6*4*sin(60°)/2=10.3923, sesuai dengan hasil EMT. Untuk n yang besar,
luas segi-n mendekati luas lingkaran pi r^2.


Soal 2. Parabola melalui tiga titik A(-2,3), B(0,-1), C(3,4). Dengan
persamaan y=ax^2+bx+c, substitusi ketiga titik memberikan sistem
persamaan linear


$$\begin{cases}4a-2b+c=3\\ c=-1\\ 9a+3b+c=4\end{cases}$$\>A=[-2,3]; B=[0,-1]; C=[3,4];

\>M=[A[1]^2,A[1],1; B[1]^2,B[1],1; C[1]^2,C[1],1]; v=[A[2];B[2];C[2]];

\>abc=M\\v


         0.733333 
        -0.533333 
               -1 

\>$solve([4\*a-2\*b+c=3,c=-1,9\*a+3\*b+c=4],[a,b,c])


$$\left[ \left[ a=\frac{11}{15} , b=-\frac{8}{15} , c=-1 \right] 
  \right] $$\>function f(x) := abc[1]\*x^2+abc[2]\*x+abc[3];

\>f(-2), f(0), f(3)


    3
    -1
    4

\>setPlotRange(-4,5,-3,8); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>     plot2d("f(x)",add=1,color=blue):


![images/Emt%207-156.png](images/Emt%207-156.png)

\>-abc[2]/(2\*abc[1]), f(-abc[2]/(2\*abc[1])) // titik puncak


    0.363636363636
    -1.09696969697

Penjelasan: Penyelesaian sistem menghasilkan a=11/15, b=-8/15, c=-1,
sehingga parabolanya


$$y=\frac{11}{15}x^2-\frac{8}{15}x-1 .$$Nilai f(-2)=3, f(0)=-1, dan f(3)=4 menunjukkan bahwa kurva melalui
ketiga titik. Karena a&gt;0, parabola terbuka ke atas, dengan titik
puncak di x=-b/(2a)=4/11=0.3636 dan y=c-b^2/(4a)=-1.0970, yang
merupakan nilai minimum. Tiga titik yang tidak segaris dengan absis
berbeda selalu menentukan tepat satu parabola, sebab determinan
matriks M (determinan Vandermonde) tidak nol.


Soal 3. Segi-4 garis singgung. Dipilih A(0,0), B(8,0), C(5,4), D(3,4),
yaitu trapesium sama kaki. Keempat garis bagi sudut digambar, dan
titik-titik potongnya dibandingkan.


\>A=[0,0]; B=[8,0]; C=[5,4]; D=[3,4];

\>setPlotRange(-1,9,-1,5); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D"); ...  
\>     plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A);

\>gA=angleBisector(D,A,B); gB=angleBisector(A,B,C); ...  
\>     gC=angleBisector(B,C,D); gD=angleBisector(C,D,A);

\>color(5); plotLine(gA); plotLine(gB); plotLine(gC); plotLine(gD); color(1):


![images/Emt%207-158.png](images/Emt%207-158.png)

\>I1=lineIntersection(gA,gB), I2=lineIntersection(gC,gD)


    [4,  2]
    [4,  2]

\>r=norm(I1-projectToLine(I1,lineThrough(A,B)))


    2

\>norm(I1-projectToLine(I1,lineThrough(B,C))), norm(I1-projectToLine(I1,lineThrough(C,D))), ...  
\>     norm(I1-projectToLine(I1,lineThrough(D,A)))


    2
    2
    2

\>plotCircle(circleWithCenter(I1,r),"Lingkaran dalam"):


![images/Emt%207-159.png](images/Emt%207-159.png)

\>norm(A-B)+norm(C-D), norm(B-C)+norm(D-A) // jumlah sisi berhadapan


    10
    10

\>norm(A-B)\*norm(C-D), norm(B-C)\*norm(D-A) // hasil kali sisi berhadapan


    16
    25

Sebagai pembanding, titik D diganti D2=[1,4] sehingga CD2 dan D2A tidak lagi sama panjang.


\>D2=[1,4];

\>hA=angleBisector(D2,A,B); hB=angleBisector(A,B,C); hC=angleBisector(B,C,D2); hD=angleBisector(C,D2,A);

\>lineIntersection(hA,hB), lineIntersection(hC,hD)


    [3.12311,  2.43845]
    [3.43845,  0.876894]

\>norm(A-B)+norm(C-D2), norm(B-C)+norm(D2-A)


    12
    9.12310562562

Penjelasan: Pada trapesium ABCD keempat garis bagi sudut bertemu di
satu titik I=(4,2), dan jarak I ke keempat sisi sama, yaitu r=2,
sehingga ada lingkaran dalam yang menyinggung keempat sisi. Jadi ABCD
adalah segi-4 garis singgung. Jumlah sisi-sisi berhadapan sama:
AB+CD=8+2=10 dan BC+DA=5+5=10. Pada segi-4 pembanding (D2) garis bagi
di A dan B bertemu di (3.1231,2.4384) sedangkan garis bagi di C dan D2
bertemu di (3.4384,0.8769), dua titik yang berbeda, sehingga bukan
segi-4 garis singgung; jumlah sisi berhadapannya pun tidak sama (12
dan 9.1231).


Syarat segi-4 garis singgung (teorema Pitot): jumlah panjang sisi-sisi
yang berhadapan sama, bukan hasil kali. Buktinya: jika lingkaran dalam
menyinggung sisi AB, BC, CD, DA di titik-titik W, X, Y, Z, maka dua
garis singgung dari satu titik sudut ke lingkaran sama panjang, yaitu
AW=AZ=p, BW=BX=q, CX=CY=s, DY=DZ=t. Akibatnya


$$AB+CD=(p+q)+(s+t)=(q+s)+(t+p)=BC+DA .$$Sebaliknya, jika AB+CD=BC+DA pada segi-4 konveks maka terdapat
lingkaran dalam. Perhitungan di atas menunjukkan bahwa hasil kali sisi
berhadapan tidak sama (16 dan 25) meskipun ABCD segi-4 garis singgung,
sehingga yang benar adalah jumlah, sesuai teorema Pitot.


Soal 4. Elips dengan fokus P(-3,0) dan Q(3,0) dan jumlah jarak konstan
10, yaitu himpunan titik M dengan MP+MQ=10.


\>P=[-3,0]; Q=[3,0]; setPlotRange(-7,7,-5,5); plotPoint(P,"P"); plotPoint(Q,"Q"); ...  
\>     plot2d("sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)",level=10,add=1,contourcolor=6):


![images/Emt%207-161.png](images/Emt%207-161.png)

\>distance([0,4],P)+distance([0,4],Q), distance([5,0],P)+distance([5,0],Q)


    10
    10

\>a=5; c=3; b=sqrt(a^2-c^2), c/a


    4
    0.6

Penjelasan: Kurva yang digambar adalah garis tingkat 10 dari fungsi
MP+MQ. Titik (0,4) dan titik (5,0) sama-sama memenuhi MP+MQ=10, jadi
berada pada elips. Dari definisi, 2a=10 sehingga a=5, jarak fokus 2c=6
sehingga c=3, dan b=akar(a^2-c^2)=4, jadi persamaan elipsnya


$$\frac{x^2}{25}+\frac{y^2}{16}=1,\qquad e=\frac ca=0.6 .$$Untuk memperoleh persamaan tersebut dari definisi, tulis
akar((x+3)^2+y^2)+akar((x-3)^2+y^2)=10, pindahkan salah satu akar,
kuadratkan dua kali, dan hasilnya (a^2-c^2)x^2+a^2y^2=a^2(a^2-c^2).


Soal 5. Hiperbola dengan fokus P(-5,0) dan Q(5,0) dan selisih jarak
konstan 6, yaitu himpunan titik M dengan MP-MQ=6 (cabang kanan) atau
MP-MQ=-6 (cabang kiri).


\>P=[-5,0]; Q=[5,0]; setPlotRange(-10,10,-8,8); plotPoint(P,"P"); plotPoint(Q,"Q");

\>f="sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2)";

\>plot2d(f,level=6,add=1,contourcolor=6); plot2d(f,level=-6,add=1,contourcolor=3):


![images/Emt%207-163.png](images/Emt%207-163.png)

\>distance([3,0],P)-distance([3,0],Q), distance([5,16/3],P)-distance([5,16/3],Q)


    6
    6

\>a=3; c=5; b=sqrt(c^2-a^2), b/a, c/a


    4
    1.33333333333
    1.66666666667

Penjelasan: Kedua cabang hiperbola digambar sebagai garis tingkat 6
dan -6 dari fungsi selisih jarak MP-MQ. Titik (3,0) dan (5,16/3)
memiliki selisih jarak ke kedua fokus sama dengan 6, jadi berada pada
cabang kanan. Dari definisi, 2a=6 sehingga a=3, jarak fokus 2c=10
sehingga c=5, dan b=akar(c^2-a^2)=4, jadi persamaan hiperbolanya


$$\frac{x^2}{9}-\frac{y^2}{16}=1,\qquad e=\frac ca=\frac53 ,$$dengan asimtot y=±(b/a)x=±(4/3)x. Perbedaan dengan elips: pada elips
yang konstan adalah jumlah jarak ke fokus dan berlaku b^2=a^2-c^2
(c&lt;a), sedangkan pada hiperbola yang konstan adalah selisih jarak dan
berlaku b^2=c^2-a^2 (c&gt;a).


