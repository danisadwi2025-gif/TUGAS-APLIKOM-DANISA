# Menggambar Plot 3D dengan EMT
Bagian ini adalah pengenalan plot 3D di Euler. Plot 3D diperlukan
untuk memvisualisasikan fungsi dua


peubah.


Untuk menggambar fungsi seperti itu, Euler memakai algoritma
pengurutan agar bagian yang berada di


belakang tersembunyi. Secara umum Euler menggunakan proyeksi sentral.
Tampilan bawaannya melihat


dari kuadran x-y positif menuju titik asal x=y=z=0, sedangkan angle=0°
melihat searah sumbu y. Sudut


pandang dan tinggi pandangan dapat diatur sesuai kebutuhan.


Euler dapat menggambar:


- permukaan berarsir lengkap dengan garis level atau rentang level,


- awan titik (point cloud),


- kurva parametrik,


- permukaan implisit.


Grafik 3D sebuah fungsi dibuat dengan plot3d. Cara paling mudah adalah
memasukkan ekspresi dalam x dan y. Parameter r menetapkan rentang plot
di sekitar titik (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/EMT%205-001.png](images/EMT%205-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/EMT%205-002.png](images/EMT%205-002.png)

# Fungsi Dua Variabel

Untuk membuat grafik suatu fungsi, kita dapat memakai:


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua peubah,

* 
atau matriks data.


Tampilan bawaannya berupa kisi kawat yang terisi, dengan warna berbeda
pada kedua sisi permukaan.


Perlu diingat bahwa jumlah interval grid bawaan adalah 10, tetapi
permukaan dibangun dari 40x40 persegi


panjang. Kedua nilai ini bisa diubah.


* 
n=40, n=[40,40]: banyak garis kisi pada tiap arah (kerapatan
* permukaan)

* 
grid=10, grid=[10,10]: banyak garis grid yang ditampilkan pada tiap
* arah.


Pada contoh ini dipakai nilai bawaan n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/EMT%205-003.png](images/EMT%205-003.png)

Interaksi pengguna dimungkinkan lewat parameter &gt;user. Pengguna dapat
menekan tombol-tombol


berikut.


* 
panah kiri, kanan, atas, bawah: memutar sudut pandang

* 
+, -: memperbesar atau memperkecil tampilan

* 
a: membuat anaglif (lihat bagian bawah)

* 
l: mengaktifkan/menonaktifkan pemutaran sumber cahaya (lihat bagian
* bawah)

* 
spasi: mengembalikan ke pengaturan bawaan

* 
return (Enter): mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/EMT%205-004.png](images/EMT%205-004.png)

Rentang plot untuk fungsi dapat ditentukan dengan:


* 
a,b: rentang x

* 
c,d: rentang y

* 
r: persegi simetris di sekitar (0,0)

* 
n: banyak subinterval pada plot.


Ada beberapa parameter untuk mengatur skala fungsi atau mengubah
tampilan grafik:


* 
fscale: menyesuaikan skala terhadap nilai fungsi (bawaannya &lt;fscale)

* 
scale: bilangan atau vektor 1x2 untuk penskalaan arah x dan y

* 
frame: jenis bingkai (bawaan 1)


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/EMT%205-005.png](images/EMT%205-005.png)

Tampilan dapat diubah dengan berbagai cara:


* 
distance: jarak pandang ke plot

* 
zoom: nilai pembesaran

* 
angle: sudut terhadap sumbu y negatif (dalam radian)

* 
height: tinggi pandangan (dalam radian).


Nilai bawaan dapat dilihat atau diubah memakai fungsi view(), yang
mengembalikan parameter-parameter


di atas dengan urutan yang sama


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan zoom yang lebih kecil. Efeknya
mirip lensa sudut lebar.


Pada contoh berikut, angle=0 dan height=0 berarti memandang dari arah
sumbu y negatif. Dalam kasus


ini label sumbu y tidak ditampilkan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/EMT%205-006.png](images/EMT%205-006.png)

Pandangan selalu diarahkan ke pusat kubus plot. Pusat ini dapat
digeser dengan parameter cente


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/EMT%205-007.png](images/EMT%205-007.png)

Plot otomatis diskalakan supaya muat dalam kubus satuan, sehingga
jarak pandang dan zoom tidak perlu


disesuaikan dengan ukuran plot. Meski begitu, label sumbu tetap
menunjukkan ukuran yang sebenarnya.


Jika penskalaan ini dimatikan dengan scale=false, kita sendiri yang
harus memastikan plot tetap masuk


ke jendela gambar, yaitu dengan mengatur jarak pandang atau zoom,
serta menggeser pusat tampilan


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/EMT%205-008.png](images/EMT%205-008.png)

Plot polar juga tersedia. Parameter polar=true menggambar plot dalam
koordinat polar, namun fungsinya


tetap ditulis sebagai fungsi x dan y. Parameter fscale mengatur skala
fungsi secara tersendiri; bila tidak


dipakai, fungsi diskalakan agar muat dalam kubus


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/EMT%205-009.png](images/EMT%205-009.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/EMT%205-010.png](images/EMT%205-010.png)

Parameter rotate memutar grafik fungsi dalam x mengelilingi sumbu
koordinat.


* 
rotate=1: memutar mengelilingi sumbu x

* 
rotate=2: memutar mengelilingi sumbu z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/EMT%205-011.png](images/EMT%205-011.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/EMT%205-012.png](images/EMT%205-012.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/EMT%205-013.png](images/EMT%205-013.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/EMT%205-014.png](images/EMT%205-014.png)

Berikut plot yang dibentuk dari tiga fungsi (ekspresi untuk koordinat
x, y, dan z)


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/EMT%205-015.png](images/EMT%205-015.png)

# Plot Kontur

Pada plot biasa Euler menambahkan garis grid. Sebagai gantinya kita
dapat memakai garis level dan rona


(hue) satu warna, atau rona berwarna spektral. Euler dapat
menggambarkan ketinggian fungsi pada plot


dengan arsiran. Pada semua plot 3D, Euler juga dapat membuat anaglif
merah/cyan.


* 
&gt;hue: mengaktifkan arsiran halus sebagai pengganti kawat

* 
&gt;contour: menggambar garis kontur otomatis pada plot

* 
level=... (atau levels): vektor nilai untuk garis kontur.


Nilai bawaannya level="auto", yang menghitung beberapa garis level
secara otomatis. Seperti tampak


pada plot, ”level” tersebut sebenarnya berupa rentang level.


Gaya bawaan dapat diubah. Pada plot kontur berikut kita memakai grid
yang lebih rapat (100x100 titik),


mengatur skala fungsi dan plot, serta memakai sudut pandang yang
berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/EMT%205-016.png](images/EMT%205-016.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/EMT%205-017.png](images/EMT%205-017.png)

Arsiran bawaan berwarna abu-abu, tetapi rentang warna spektral juga
tersedia.


* 
&gt;spectral: memakai skema spektral bawaan

* 
color=...: memakai warna khusus atau skema spektral tertentu.


Pada plot berikut kita memakai skema spektral bawaan dan menambah
jumlah titik supaya tampilannya


sangat halus.


th look.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/EMT%205-018.png](images/EMT%205-018.png)

Selain garis level otomatis, nilai garis level juga bisa kita tentukan
sendiri. Hasilnya berupa garis level yang


tipis, bukan rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/EMT%205-019.png](images/EMT%205-019.png)

Pada plot berikut dipakai dua pita level yang sangat lebar, yaitu dari
-0.1 sampai 1 dan dari 0.9 sampai 1.


Pita ini dimasukkan sebagai matriks dengan batas-batas level sebagai
kolomnya.


Selain itu, kita menumpangkan grid dengan 10 interval pada tiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/EMT%205-020.png](images/EMT%205-020.png)

Pada contoh berikut kita menggambar himpunan titik yang memenuhi


$$f(x,y) = x^y-y^x = 0$$Untuk garis levelnya dipakai satu garis tipis


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/EMT%205-022.png](images/EMT%205-022.png)

Kita juga dapat menampilkan bidang kontur di bawah plot. Warna dan
jaraknya terhadap plot bisa


ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/EMT%205-023.png](images/EMT%205-023.png)

Berikut beberapa gaya tambahan. Bingkai selalu dimatikan, dan berbagai
skema warna dipakai untuk plot


maupun grid.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/EMT%205-024.png](images/EMT%205-024.png)

Masih ada beberapa skema spektral lain yang bernomor 1 sampai 9. Kita
juga bisa memakai color=nilai,


dengan nilai berupa:


* 
spectral: rentang warna dari biru ke merah

* 
white: rentang warna yang lebih pudar

* 
yellowblue, purplegreen, blueyellow, greenred

* 
blueyellow, greenpurple, yellowblue, redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/EMT%205-025.png](images/EMT%205-025.png)

Sumber cahaya dapat diubah dengan tombol l dan tombol panah selama
interaksi pengguna. Sumber cahaya juga bisa diatur lewat parameter:


* 
light: arah datangnya cahaya

* 
amb: cahaya sekitar (ambient), bernilai antara 0 dan 1.


Perlu dicatat bahwa program tidak membedakan sisi-sisi plot dan tidak
membuat bayangan. Untuk bayan?gan, diperlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/EMT%205-026.png](images/EMT%205-026.png)

Parameter color mengubah warna permukaan. Warna garis level pun dapat
diganti


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/EMT%205-027.png](images/EMT%205-027.png)

Warna bernilai 0 memberikan efek pelangi yang khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/EMT%205-028.png](images/EMT%205-028.png)

Permukaan juga dapat dibuat transparan


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/EMT%205-029.png](images/EMT%205-029.png)

# Plot Implisit

Euler juga menyediakan plot implisit dalam tiga dimensi. Euler membuat
irisan-irisan pada objek tersebut.


Fitur plot3d sudah mencakup plot implisit, yang menampilkan himpunan
nol suatu fungsi tiga peubah.


Penyelesaian dari


$$f(x,y,z) = 0$$dapat divisualisasikan dalam irisan yang sejajar bidang x-y, x-z, dan
y-z.


* 
implicit=1: irisan sejajar bidang y-z

* 
implicit=2: irisan sejajar bidang x-z

* 
implicit=4: irisan sejajar bidang x-y
* Nilai-nilai ini boleh dijumlahkan. Pada contoh ini kita menggambar
* himpunan


$$M = \{ (x,y,z) : x^2+y^3+zy=1 \}$$\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/EMT%205-032.png](images/EMT%205-032.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/EMT%205-033.png](images/EMT%205-033.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/EMT%205-034.png](images/EMT%205-034.png)

# Menggambar Data 3D

Seperti plot2d, perintah plot3d juga dapat menerima data. Untuk objek
3D, kita perlu menyediakan


matriks nilai x, y, dan z, atau tiga fungsi/ekspresi fx(x, y), fy(x,
y), fz(x, y).


$$\gamma(t,s) = (x(t,s),y(t,s),z(t,s))$$Karena x, y, z berupa matriks, diasumsikan (t,s) bergerak pada grid
persegi. Dengan demikian kita dapat menggambar bayangan sebuah persegi
panjang di dalam ruang.


Bahasa matriks Euler dapat dimanfaatkan untuk membentuk koordinat
dengan efisien.


Pada contoh berikut, vektor baris nilai t dan vektor kolom nilai s
dipakai untuk memparameterkan per?mukaan bola. Pada gambar kita bisa
menandai suatu daerah; di sini yang ditandai adalah daerah kutub


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/EMT%205-036.png](images/EMT%205-036.png)

Berikut contoh yang merupakan grafik sebuah fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/EMT%205-037.png](images/EMT%205-037.png)

Namun kita dapat membuat berbagai macam permukaan. Berikut permukaan
yang sama, tetapi ditulis sebagai


$$x = y \, z$$\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/EMT%205-039.png](images/EMT%205-039.png)

Dengan sedikit usaha tambahan, banyak permukaan lain dapat dibuat.


Pada contoh berikut kita membuat tampilan berarsir dari sebuah bola
yang terdistorsi. Koordinat bola


yang lazim adalah


$$\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))$$dengan


$$0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.$$Bola ini kita distorsi dengan faktor


$$d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.$$\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/EMT%205-043.png](images/EMT%205-043.png)

Tentu saja awan titik juga bisa digambar. Untuk memplot data titik di
ruang, kita memerlukan tiga vektor


yang berisi koordinat titik-titik tersebut.


Gaya titiknya sama seperti pada plot2d dengan points=true


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/EMT%205-044.png](images/EMT%205-044.png)

Kurva dalam 3D juga dapat digambar. Untuk itu, lebih mudah jika
titik-titik kurva dihitung lebih dulu.


Untuk kurva, kita memakai barisan koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/EMT%205-045.png](images/EMT%205-045.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/EMT%205-046.png](images/EMT%205-046.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/EMT%205-047.png](images/EMT%205-047.png)

EMT juga dapat menggambar dalam mode anaglif. Untuk melihat plot
semacam ini diperlukan kacamata


merah/cyan.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/EMT%205-048.png](images/EMT%205-048.png)

Skema warna spektral sering dipakai pada plot karena dapat menonjolkan
perbedaan tinggi fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/EMT%205-049.png](images/EMT%205-049.png)

Euler dapat pula menggambar permukaan parametrik, yaitu ketika
parameternya berupa nilai x, y, dan z dari bayangan grid persegi
panjang di dalam ruang.


Pada demo berikut, kita menyiapkan parameter u dan v, lalu
membangkitkan koordinat ruang dari keduanya.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/EMT%205-050.png](images/EMT%205-050.png)

Berikut contoh yang lebih rumit, yang tampak sangat menawan bila
dilihat dengan kacamata merah/cyan


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/EMT%205-051.png](images/EMT%205-051.png)

# Plot Statistik

Plot batang juga dapat dibuat. Untuk itu kita harus menyediakan:


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai berukuran nxn.


Matriks z boleh lebih besar, tetapi hanya nilai berukuran nxn yang
dipakai.


Pada contoh ini, kita menghitung nilai-nilainya lebih dahulu. Setelah
itu x dan y disesuaikan sehingga


setiap batang berpusat pada nilai yang dipakai


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/EMT%205-052.png](images/EMT%205-052.png)

Plot sebuah permukaan dapat dipecah menjadi dua bagian atau lebih


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/EMT%205-053.png](images/EMT%205-053.png)

Jika kita memuat atau membangkitkan matriks data M dari sebuah file
dan ingin menggambarnya dalam


3D, matriks itu dapat diskalakan ke [-1,1] dengan scale(M), atau
diskalakan dengan &gt;zscale. Cara ini


bisa digabung dengan faktor skala individual yang diberlakukan
tambahan


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/EMT%205-054.png](images/EMT%205-054.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/EMT%205-055.png](images/EMT%205-055.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/EMT%205-056.png](images/EMT%205-056.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva hati mengelilingi sumbu y. Berikut ekspresi
yang mendefinisikan bentuk hati


tersebut:


$$f(x,y)=(x^2+y^2-1)^3-x^2.y^3.$$Selanjutnya kita misalkan


$$x=r.cos(a),\quad y=r.sin(a).$$\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Dengan demikian kita dapat mendefinisikan fungsi numerik yang mencari
r untuk a yang diberikan. Dengan


fungsi itu, hati yang diputar dapat digambar sebagai permukaan
parametrik


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/EMT%205-061.png](images/EMT%205-061.png)

Berikut plot 3D dari gambar di atas yang diputar mengelilingi sumbu z.
Pertama kita definisikan fungsi


yang menggambarkan objeknya


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/EMT%205-062.png](images/EMT%205-062.png)

# Plot 3D khusus

Fungsi plot3d sangat berguna, tetapi tidak memenuhi semua kebutuhan.
Selain rutin-rutin dasar, kita


dapat membuat plot berbingkai untuk objek apa saja yang diinginkan.


Meskipun Euler bukan program 3D, beberapa objek dasar dapat
digabungkan. Kita coba memvisualisasikan


sebuah paraboloid beserta garis singgungnya


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Selanjutnya framedplot() menyediakan bingkai dan mengatur sudut
pandangnya


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/EMT%205-063.png](images/EMT%205-063.png)

Dengan cara serupa, bidang kontur juga dapat digambar secara manual.
Perlu diingat bahwa plot3d()


secara bawaan mengatur jendela menjadi fullwindow(), sedangkan
plotcontourplane() mengandaikan


hal tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/EMT%205-064.png](images/EMT%205-064.png)

# Animasi

Euler dapat memakai frame untuk menghitung animasi lebih dulu.


Salah satu fungsi yang memakai teknik ini adalah rotate. Fungsi ini
mengubah sudut pandang lalu


menggambar ulang plot 3D, dengan memanggil addpage() untuk setiap plot
baru. Pada akhirnya plot-plot


tersebut dianimasikan.


Silakan pelajari kode sumber rotate untuk melihat rinciannya.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/EMT%205-065.png](images/EMT%205-065.png)

*Menggambar dengan Povray


Dengan bantuan file Euler povray.e, Euler dapat menghasilkan file
Povray. Hasilnya sangat indah dipandang.


Anda perlu memasang Povray (versi 32bit atau 64bit) dari
  <a href="http://www.povray.org/, lalu menambahkan">http://www.povray.org/, lalu menambahkan</a>


subdirektori ”bin” milik Povray ke dalam environment path, atau
mengatur variabel defaultpovray dengan path lengkap menuju
pvengine.exe.


Antarmuka Povray pada Euler membuat file Povray di direktori home
pengguna, kemudian memang?gil Povray untuk memproses file tersebut.
Nama file bawaannya current.pov dan direktori bawaannya


eulerhome(), biasanya c:\Users\Username\Euler. Povray menghasilkan
file PNG yang dapat dimuat Euler ke dalam notebook. Untuk membersihkan
file-file ini, gunakan povclear().


Fungsi pov3d memiliki semangat yang sama dengan plot3d. Fungsi ini
dapat menggambar grafik fungsi f(x,y), atau permukaan dengan koordinat
X, Y, Z dalam bentuk matriks, termasuk garis level opsional. Raytracer
dijalankan otomatis, dan hasil gambarnya dimuat ke dalam notebook
Euler.


Selain pov3d(), ada banyak fungsi lain yang menghasilkan objek Povray.
Fungsi-fungsi ini mengembalikan


string berisi kode Povray untuk objek tersebut. Untuk memakainya,
mulailah file Povray dengan povstart(), lalu tulis objek ke file scene
dengan writeln(...), dan akhiri file dengan povend(). Secara bawaan


raytracer akan berjalan dan PNG hasilnya disisipkan ke notebook Euler.


Fungsi-fungsi objek memiliki parameter look, yang berisi string kode
Povray untuk tekstur dan finishing objek. String ini dapat dibuat
dengan fungsi povlook(), yang memiliki parameter untuk warna,
transparansi,


Phong shading, dan sebagainya.


Perhatikan bahwa Povray memakai sistem koordinat yang berbeda.
Antarmuka ini menerjemahkan semua koordinat ke sistem Povray, sehingga
kita tetap dapat berpikir dalam sistem koordinat Euler dengan sumbu


z mengarah vertikal ke atas dan sumbu x, y, z mengikuti kaidah tangan
kanan. Sebelum dipakai, file povray


perlu dimuat terlebih dahulu


\>load povray;


Pastikan direktori bin Povray sudah ada di path. Jika belum, ubah
variabel berikut agar berisi path menuju


file eksekusi povray


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai kesan pertama, kita gambar sebuah fungsi sederhana. Perintah
berikut membuat file povray di


direktori pengguna dan menjalankan Povray untuk me-ray-trace file
tersebut.


Ketika perintah berikut dijalankan, GUI Povray seharusnya terbuka,
memproses file, lalu menutup sendiri.


Demi keamanan, Anda akan ditanya apakah file exe boleh dijalankan.
Tekan cancel untuk menghentikan


pertanyaan berikutnya. Mungkin Anda juga perlu menekan OK di jendela
Povray untuk mengakui dialog


pembuka Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/EMT%205-066.png](images/EMT%205-066.png)

\>pov3d("x^2+y^2",zoom=3);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Fungsi dapat dibuat transparan dengan finishing yang lain, dan garis
level juga bisa ditambahkan pada


plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kadang kita perlu mencegah penskalaan otomatis dan mengatur skala
fungsi secara manual.


Kita gambar himpunan titik pada bidang kompleks yang hasil kali
jaraknya ke 1 dan ke -1 sama dengan 1.


 is equal to 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

# Plot dengan koordinat

Selain memakai fungsi, kita dapat menggambar dengan koordinat. Seperti
pada plot3d, diperlukan tiga


matriks untuk mendefinisikan objek.


Pada contoh ini, sebuah fungsi diputar mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Pada contoh berikut kita menggambar gelombang teredam. Gelombangnya
dibangkitkan dengan bahasa matriks Euler.


Ditunjukkan pula cara menambahkan objek lain ke dalam scene pov3d.
Pembuatan objek dijelaskan pada


contoh-contoh berikutnya. Perlu diingat bahwa plot3d menskalakan plot
agar muat dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Dengan metode shading lanjutan milik Povray, sangat sedikit titik pun
dapat menghasilkan permukaan yang sangat mulus. Trik ini hanya akan
terlihat pada tepi permukaan dan bagian bayangan.


Untuk itu, kita perlu menambahkan vektor normal pada setiap titik
matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita hitung turunan terhadap x
dan y, kemudian hasil kali silang keduanya dijadikan vektor normal


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Normal didefinisikan sebagai hasil kali silang kedua turunan tersebut,
lalu kita definisikan fungsi-fungsi koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya memakai 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Berikut simpul Trefoil yang dibuat oleh A. Busser di Povray. Versi
yang lebih baik tersedia pada folder


contoh.


  <a href="Examples\Trefoil Knot.html">Trefoil Knot</a>  

Agar tampilannya bagus tanpa memerlukan banyak titik, di sini
ditambahkan vektor normal. Vektor normal


dihitung dengan Maxima. Pertama, tiga fungsi koordinat ditulis sebagai
ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang vektor normal, yaitu hasil kali silang dari kedua turunan
tersebut.


\>dn &= crossproduct(dx,dy);


Selanjutnya semuanya dievaluasi secara numerik


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal adalah hasil evaluasi ekspresi simbolik dn[i]
untuk i=1,2,3. Sintaksnya adalah &amp; "ekspresi"(parameter). Ini
merupakan alternatif dari cara pada contoh sebelumnya, ketika ekspresi


simbolik NX, NY, NZ didefinisikan lebih dahulu


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita juga dapat membuat grid dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Dengan povgrid(), kurva juga dapat digambar


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Povray

Di atas kita memakai pov3d untuk menggambar permukaan. Antarmuka
povray pada Euler juga dapat menghasilkan objek Povray. Objek-objek
ini disimpan sebagai string di Euler dan perlu ditulis ke file Povray.


Keluaran dimulai dengan povstart().


l


dihitung dengan Maxima. Pertama, tiga fungsi koordinat ditulis sebagai
ekspresi simbolik.


\>povstart(zoom=4);


Pertama kita definisikan tiga silinder dan menyimpannya sebagai string
di Euler.


Fungsi povx() dan sejenisnya hanya mengembalikan vektor [1,0,0], yang
sebenarnya dapat dipakai langsung.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang untuk saat ini belum perlu
kita pahami.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti terlihat, objek-objek diberi tekstur dalam tiga warna berbeda.


Hal itu dilakukan oleh povlook(), yang mengembalikan string berisi
kode Povray yang relevan. Kita dapat memakai warna bawaan Euler atau
mendefinisikan warna sendiri, menambahkan transparansi, atau mengubah
cahaya sekitar.


a, tiga fungsi koordinat ditulis sebagai ekspresi simbolik.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita definisikan objek irisan dan menuliskan hasilnya ke
file.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga silinder sulit dibayangkan jika belum pernah melihatnya.


 saw it before.


\>povend;


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fungsi-fungsi berikut membangkitkan fraktal secara rekursif.


Fungsi pertama memperlihatkan cara Euler menangani objek Povray
sederhana. Fungsi povbox() mengem?balikan string berisi koordinat
kotak, tekstur, dan finishing.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Selisih (difference) memungkinkan satu objek dipotong oleh objek lain.
Seperti irisan, selisih termasuk objek CSG pada Povray.


\>povstart(light=[5,-5,5],fade=10);


Pada demonstrasi ini, objek didefinisikan di dalam Povray, bukan
sebagai string di Euler. Definisi langsung


ditulis ke file.


Koordinat kotak -1 berarti [-1,-1,-1]


\>povdefine("mycube",povbox(-1,1));


Objek ini dapat dipakai pada povobject(), yang seperti biasa
mengembalikan sebuah string.


\>c1=povobject("mycube",povlook(red));


Kita buat kubus kedua, lalu diputar dan diskalakan sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita ambil selisih kedua objek tersebut


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Fungsi Implisit

Povray dapat menggambar himpunan titik dengan f(x,y,z)=0, sama seperti
parameter implicit pada plot3d, tetapi hasilnya jauh lebih bagus.


Sintaks fungsinya sedikit berbeda. Keluaran Maxima atau ekspresi Euler
tidak dapat dipakai.


$$((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d$$\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan sintaks ekspresi yang berbeda.


sion.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Mesh

Pada contoh ini ditunjukkan cara membuat objek mesh dan
menggambarkannya dengan informasi tambahan.


Kita ingin memaksimumkan xy dengan syarat x+y=1, sekaligus
memperlihatkan bahwa garis level menyinggung kendala.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Objek ini tidak dapat disimpan sebagai string seperti sebelumnya
karena terlalu besar. Karena itu objek didefinisikan di file Povray
memakai #declare, yang dilakukan otomatis oleh povtriangle(). Fungsi
ini dapat menerima vektor normal seperti pov3d().


Berikut pendefinisian objek mesh, yang langsung ditulis ke file.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita definisikan dua cakram yang akan diiriskan dengan
permukaan


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi kedua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis kedua irisannya


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis sebuah titik pada posisi maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu lalu selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Anaglif pada Povray

Untuk membuat anaglif bagi kacamata merah/cyan, Povray harus
dijalankan dua kali dari posisi kamera yang berbeda. Dua file Povray
dan dua file PNG dihasilkan, lalu dimuat dengan fungsi loadanaglyph().


Tentu saja Anda memerlukan kacamata merah/cyan agar contoh-contoh
berikut terlihat dengan benar.


Fungsi pov3d() memiliki sakelar sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Jika membuat scene berisi objek, pembuatan scene harus ditaruh dalam
sebuah fungsi dan dijalankan dua kali dengan nilai parameter anaglif
yang berbeda


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua itu. Parameternya seperti
gabungan povstart() dan povend()


\>povanaglyph("myscene",zoom=4.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

# Mendefinisikan Objek Sendiri

Antarmuka povray Euler memuat banyak objek, tetapi kita tidak terbatas
pada objek tersebut. Kita dapat membuat objek sendiri, baik dengan
menggabungkan objek lain maupun yang benar-benar baru.


Sebagai contoh kita buat torus. Perintah Povray untuk itu adalah
torus, sehingga kita mengembalikan string berisi perintah dan
parameternya. Perhatikan bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut torus pertama kita


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita pakai objek ini untuk membuat torus kedua yang digeser dan
diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang objek-objek ini kita tempatkan ke dalam scene. Untuk
tampilannya dipakai Phong shading


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

akan memanggil program Povray. Akan tetapi, bila terjadi galat, galat
tersebut tidak ditampilkan. Karena itu sebaiknya gunakan


 &gt;povend(&lt;exit);  

jika ada yang tidak berjalan. Dengan begitu jendela Povray tetap
terbuka


\>povend(h=320,w=480);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Berikut contoh yang lebih rumit. Kita selesaikan


$$Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}$$dan menampilkan titik-titik layak serta titik optimum pada plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini punya solusi


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, solusinya ada.


Berikutnya kita definisikan dua objek. Yang pertama adalah bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Then we define the intersection of all half spaces and a cube.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
We can now plot the scene.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
The following is a circle around the optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


And an error in the direction of the optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


We add text to the screen. Text is just a 3D object. We need to place
and turn it according to our view.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Contoh Lainnya

Beberapa contoh Povray lainnya dalam Euler dapat ditemukan pada
file-file berikut


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

# Contoh Penyelesaian Masalah Menggambar Kurva/Plot 3D

Contoh-contoh berikut disusun dari materi Kalkulus, Aljabar, dan
Geometri ruang. Soal ditulis dalam


format LaTeX, disertai kode EMT, gambar hasil, dan penjelasannya.


## Soal 1 - Kalkulus: Permukaan Fungsi Dua Variabel (Paraboloid)

Gambarlah grafik fungsi


$$f(x,y) = x^2 + y^2, \qquad x, y \in [-2,2],$$dengan skema warna spektral agar perbedaan tinggi z terlihat jelas,
lengkap dengan garis kontur


otomatis dan n = 100 agar permukaan tampak mulus


\>reset;

\>plot3d("x^2+y^2", r=2, n=100, \>spectral, \>contour, title="Paraboloid z = x^2 + y^2"):


![images/EMT%205-070.png](images/EMT%205-070.png)

Penjelasan: r=2 membatasi x, y ? [-2, 2]. n=100 memakai 100
subinterval pada tiap arah sehingga permukaan halus.


- &gt;spectral mewarnai permukaan menurut tinggi


- z(biru untuk rendah, merah untuk tinggi), dan


- &gt;contour menambahkan garis kontur.


Gambar yang dihasilkan adalah paraboloid melingkar yang titik
terendahnya di titik asal. Garis kontur berupa lingkaran konsentris
karena


adalah lingkaran. Nilai z maksimum di sudut daerah adalah 8, yaitu


## Soal 2 - Geometri: Permukaan Parametrik (Torus)

Sebuah torus didefinisikan secara parametrik oleh


$$x(u,v) = (3 + \cos u) \cos v, \quad y(u,v) = (3 + \cos u) \sin v, \quad z(u,v) = \sin u,$$dengan


$$u, v \in [0,2\pi]$$Gambarlah torus tersebut sebagai jaring kawat berarsir


\>reset;

\>u = linspace(0, 2\*pi, 60);

\>v = linspace(0, 2\*pi, 60)';

\>X = (3 + cos(u)) \* cos(v);

\>Y = (3 + cos(u)) \* sin(v);

\>Z = sin(u);

\>plot3d(X, Y, Z, \>hue, \>wire, scale=1.5, title="Torus Parametrik"):


![images/EMT%205-073.png](images/EMT%205-073.png)

Penjelasan: u adalah vektor baris dan v vektor kolom. Saat keduanya
dioperasikan, EMT membentuk


matriks 60 × 60 yang elemennya dihitung untuk setiap pasangan (u, v),
sehingga X, Y, Z berisi koordinat


seluruh titik permukaan. Pada torus ini, jari-jari besar R = 3 dan
jari-jari tabung r = 1. &gt;hue mengaktifkan arsiran, &gt;wire menampilkan
jaring kawat, dan scale=1.5 memperbesar tampilan. Hasilnya


berupa benda berbentuk donat yang terbentang pada bidang-xy.


Soal 3 - Geometri Ruang: Permukaan Implisit


Gambarlah permukaan implisit


$$f(x,y,z)= x^2 + y^2 + 4x^2 - 1 = 0$$pada rentang r = 1.5, dengan irisan sejajar bidang x-y, x-z, dan y-z
(implicit=7).


\>reset;

\>plot3d("x^2 + y^2 + 4\*z^2 - 1", r=1.5, implicit=7, zoom=3, title="Ellipsoid Implisit"):


![images/EMT%205-075.png](images/EMT%205-075.png)

Penjelasan: persamaan


$$x^2 + y^2 + 4z^2 = 1$$dapat ditulis


$$\frac{x^2}{1} + \frac{y^2}{1} + \frac{z^2}{1/4} = 1$$yaitu elipsoid dengan setengah sumbu 1, 1, dan 1/2


Karena itu elipsoid ini lebih pipih pada arah z (tingginya hanya dari
-0.5 sampai 0.5). Opsi implicit=7 berarti 1 + 2 + 4, yaitu ketiga arah
irisan dipakai sekaligus. r=1.5 membatasi kubus evaluasi pada [-1.5,
1.5] di tiap sumbu, dan zoom=3 memperbesar objek.


