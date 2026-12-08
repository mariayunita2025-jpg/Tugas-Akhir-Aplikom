# TugasAplikom4Maria25030630018
Euler Math Toolbox Notebook


    

# Menggambar Kurva dan Grafik 2D dengan Euler Math Toolbox (EMT)

Catatan Belajar Pekan 5-6


 Nama      : Maria Yunita Risanti Lake  
 NIM       : 25030630018  



Cara memakai notebook ini: tekan ENTER pada setiap baris yang diawali
tanda "&gt;" untuk menjalankan perintah. Ubah angka atau rumusnya, lalu
tekan ENTER lagi untuk melihat perubahan hasilnya. Baris tanpa tanda
"&gt;" adalah catatan.


Perintah dasar yang dipakai pada semua bagian: plot2d(), yaitu
perintah EMT untuk menggambar kurva dan grafik pada bidang koordinat
(2 dimensi).


\>reset;


## 1. Grafik Fungsi Satu Variabel dalam Bentuk Ekspresi Langsung

Teori: Fungsi satu variabel y = f(x) adalah aturan yang mengaitkan
setiap x di domain dengan tepat satu nilai y. Grafiknya adalah
himpunan titik (x, f(x))pada bidang kartesius. Di EMT, rumus fungsi
dapat ditulis langsung sebagai string (ekspresi) di dalam plot2d,
dengan variabel x sebagai peubah.


Bentuk umum: plot2d("rumus", a, b) menggambar grafik pada interval a
&lt;= x &lt;= b. Jika interval tidak ditulis, EMT memakai interval bawaan
[-2, 2].


*** Contoh 1: grafik y = x^2 pada interval bawaan.


\>plot2d("x^2"):


![images/TugasAplikom4Maria25030630018-001.png](images/TugasAplikom4Maria25030630018-001.png)

Penjelasan: Hasilnya parabola terbuka ke atas dengan titik puncak
(0,0). Sumbu y adalah sumbu simetri.




*** Contoh 2: grafik y = sin(x) pada interval [-2pi, 2pi].


\>plot2d("sin(x)",-2\*pi,2\*pi):


![images/TugasAplikom4Maria25030630018-002.png](images/TugasAplikom4Maria25030630018-002.png)

Penjelasan: Kurva sinus berulang dengan periode 2pi, nilai maksimum 1
dan minimum -1. Ia memotong sumbu x di x = k*pi.




*** Contoh 3: mengatur jendela gambar dengan plot2d("f(x)",a,b,c,d),
dengan[a,b] interval x dan [c,d] interval y.


\>plot2d("x^3-3\*x",-3,3,-4,4):


![images/TugasAplikom4Maria25030630018-003.png](images/TugasAplikom4Maria25030630018-003.png)

Penjelasan: Fungsi kubik dengan titik balik di x = -1 (maksimum lokal,
y = 2)dan x = 1 (minimum lokal, y = -2). Mengatur batas y membuat
bentuk kurva terlihat utuh.




*** Contoh 4: parameter r untuk jendela simetris, r=3 berarti x dan y
dari -3 ke 3.


\>plot2d("exp(-x^2)",r=3):


![images/TugasAplikom4Maria25030630018-004.png](images/TugasAplikom4Maria25030630018-004.png)

Penjelasan: Kurva lonceng (Gauss) dengan puncak (0,1), simetri
terhadap sumbu y, dan mendekati sumbu x ketika |x| membesar.


## 2. Grafik Fungsi Satu Variabel dengan Rumus Disimpan dalam Variabel

Ekspresi


Teori: Rumus dapat disimpan sebagai ekspresi di dalam variabel,
sehingga dapat dipakai ulang tanpa menulis ulang rumusnya. Ada dua
cara:


 (a) Ekspresi string biasa:  &gt;g="x^2-4"


 (b) Ekspresi simbolik dengan operator &amp;=  &gt;g &amp;= x^2-4  (bisa
diturunkan, diintegralkan, dll. oleh Maxima).


*** Contoh 1: ekspresi string.


\>g="x^2-4";

\>plot2d(g,-3,3):


![images/TugasAplikom4Maria25030630018-005.png](images/TugasAplikom4Maria25030630018-005.png)

*** Contoh 2: ekspresi simbolik dengan &amp;=.


\>h &= x^3-6\*x^2+9\*x


    
                                3      2
                               x  - 6 x  + 9 x
    

\>plot2d(h,-1,5):


![images/TugasAplikom4Maria25030630018-006.png](images/TugasAplikom4Maria25030630018-006.png)



Penjelasan: Ekspresi h dapat dipakai langsung di plot2d. Karena
simbolik, kita bisa mencari turunannya lalu menggambar keduanya.


\>hd &= diff(h,x)


    
                                  2
                               3 x  - 12 x + 9
    

\>plot2d([h,hd],-1,5,color=[blue,red]):


![images/TugasAplikom4Maria25030630018-007.png](images/TugasAplikom4Maria25030630018-007.png)

Penjelasan: Kurva biru adalah h(x) dan kurva merah adalah h'(x). Di
titik tempat kurva merah memotong sumbu x (x = 1 dan x = 3), kurva
biru memiliki titik ekstrem lokal.




*** Contoh 3: menyisipkan nilai ekspresi lain dengan tanda &amp;.


\>k &= sin(x)/x

\>plot2d(k,-20,20):


    
    Penjelasan: Fungsi sinc. Di x = 0 nilainya tidak terdefinisi (limit = 1), dan
    amplitudo mengecil ketika |x| bertambah.
    
    # 3. Grafik Fungsi Satu Variabel yang Didefinisikan sebagai Fungsi Numerik
    
    Teori: Fungsi numerik didefinisikan dengan kata kunci function dan operator :=
    Fungsi ini dihitung secara numerik dan dapat memakai pernyataan pemrograman,
    sehingga fleksibel (bisa memakai if, loop, dst.). Bedakan dengan fungsi
    simbolik (bagian 4).
    
    Bentuk: &gt;function f(x) := rumus
    
    Contoh 1: fungsi numerik sederhana.
    

Penjelasan: Fungsi sinc. Di x = 0 nilainya tidak terdefinisi (limit =
1), dan amplitudo mengecil ketika |x| bertambah.


## 3. Grafik Fungsi Satu Variabel yang Didefinisikan sebagai Fungsi

Numerik




Teori: Fungsi numerik didefinisikan dengan kata kunci function dan
operator :=


Fungsi ini dihitung secara numerik dan dapat memakai pernyataan
pemrograman, sehingga fleksibel (bisa memakai if, loop, dst.). Bedakan
dengan fungsi simbolik (bagian 4).




Bentuk: &gt;function f(x) := rumus




*** Contoh 1: fungsi numerik sederhana.


\>function f(x) := x^2\*sin(x)

\>plot2d("f",-2\*pi,2\*pi):


![images/TugasAplikom4Maria25030630018-008.png](images/TugasAplikom4Maria25030630018-008.png)

Catatan: plot2d("f", ...) memakai nama fungsi, atau plot2d("f(x)",
...).


\>plot2d("f(x)",-2\*pi,2\*pi):


![images/TugasAplikom4Maria25030630018-009.png](images/TugasAplikom4Maria25030630018-009.png)

Penjelasan: Osilasi sinus dengan amplitudo yang membesar mengikuti
x^2.




*** Contoh 2: fungsi numerik dengan program (fungsi bercabang).


\>function p(x) ...


    
    endfunction
</pre>
  if x&lt;0 then return -x;  
   else return x^2;  
   endif;  
 endfunction  



Fungsi p dapat menerima skalar saja, sehingga untuk digambar pakai
ekspresi yang mendukung vektor. Cara yang mendukung vektor:


\>function q(x) := (x<0)\*(-x) + (x\>=0)\*(x^2)

\>plot2d("q",-3,3):


![images/TugasAplikom4Maria25030630018-010.png](images/TugasAplikom4Maria25030630018-010.png)

Penjelasan: Untuk x &lt; 0 grafiknya garis y = -x, dan untuk x &gt;= 0
berupa parabola y = x^2. Ungkapan logika (x&lt;0) bernilai 1 jika benar
dan 0 jika salah.




*** Contoh 3: fungsi dengan parameter tambahan.


\>function gelombang(x,a,w) := a\*sin(w\*x)

\>plot2d("gelombang(x,2,3)",0,2\*pi):


![images/TugasAplikom4Maria25030630018-011.png](images/TugasAplikom4Maria25030630018-011.png)

Penjelasan: Amplitudo 2 dan frekuensi sudut 3, sehingga periodenya
2pi/3.


## 4. Grafik Fungsi Satu Variabel yang Didefinisikan sebagai Fungsi

Simbolik




Teori: Fungsi simbolik didefinisikan dengan operator &amp;= . Maxima
menyimpan rumusnya, sehingga bisa diturunkan, diintegralkan,
disederhanakan, dsb. dan sekaligus dapat dipakai sebagai fungsi
numerik.




Bentuk: &gt;function f(x) &amp;= rumus




*** Contoh 1:


\>function f(x) &= x^3-3\*x+1


    
                                  3
                                 x  - 3 x + 1
    

\>plot2d("f(x)",-3,3):


![images/TugasAplikom4Maria25030630018-012.png](images/TugasAplikom4Maria25030630018-012.png)

*** Contoh 2: turunan dan integral simbolik.


\>function df(x) &= diff(f(x),x)


    
                                      2
                                   3 x  - 3
    

\>function F(x) &= integrate(f(x),x)


    
                                 4      2
                                x    3 x
                                -- - ---- + x
                                4     2
    

\>$f(x), $df(x), $F(x)


$$\frac{x^4}{4}-\frac{3\,x^2}{2}+x$$![images/TugasAplikom4Maria25030630018-014.png](images/TugasAplikom4Maria25030630018-014.png)

![images/TugasAplikom4Maria25030630018-015.png](images/TugasAplikom4Maria25030630018-015.png)

Penjelasan: Ketiga rumus ditampilkan dalam bentuk LaTeX. df adalah
turunan f, dan F adalah antiturunan f (tanpa konstanta).


\>plot2d(["f(x)","df(x)","F(x)"],-3,3,color=[blue,red,green]):


![images/TugasAplikom4Maria25030630018-016.png](images/TugasAplikom4Maria25030630018-016.png)

Penjelasan: Biru adalah f, merah adalah turunannya, hijau adalah
antiturunannya. Di tempat f naik, df positif, dan di tempat f mencapai
ekstrem, df = 0.




*** Contoh 3: fungsi rasional dengan asimtot.


\>function r(x) &= 1/(x-1)


    
                                      1
                                    -----
                                    x - 1
    

\>plot2d("r(x)",-3,5,-5,5):


![images/TugasAplikom4Maria25030630018-017.png](images/TugasAplikom4Maria25030630018-017.png)

Penjelasan: Terdapat asimtot tegak di x = 1 dan asimtot datar y = 0.


## 5. Menggambar Beberapa Kurva Sekaligus (Beberapa Gambar)



Teori: Perintah figure(baris,kolom) membagi jendela gambar menjadi
sejumlah bagian (subplot). Setelah itu setiap perintah plot2d akan
mengisi satu bagian secara berurutan. Perintah figure(0) mengembalikan
ke satu gambar penuh.




*** Contoh 1: empat grafik dalam susunan 2 x 2.


\>figure(2,2);

\>plot2d("x");

\>plot2d("x^2");

\>plot2d("x^3");

\>plot2d("sqrt(x)",0,4);

\>figure(0);


Penjelasan: Keempatnya tampil sekaligus. Terlihat perbedaan bentuk
garis lurus, parabola, kubik, dan akar kuadrat.




*** Contoh 2: fungsi trigonometri dalam susunan 1 x 3.


\>figure(1,3);

\>plot2d("sin(x)",0,2\*pi);

\>plot2d("cos(x)",0,2\*pi);

\>plot2d("tan(x)",-1.4,1.4,-5,5);

\>figure(0);


## 6. Menggambar Beberapa Kurva dalam Satu Bidang Koordinat



Teori: Ada beberapa cara menggambar beberapa kurva dalam satu bidang:


 (a) Memberi vektor ekspresi: plot2d(["f1","f2"],a,b)


 (b) Memakai &gt;add untuk menambah kurva ke gambar yang sudah ada


 (c) Memberi matriks nilai y dengan satu vektor x.




Cara (a):


\>plot2d(["sin(x)","cos(x)"],0,2\*pi):


![images/TugasAplikom4Maria25030630018-018.png](images/TugasAplikom4Maria25030630018-018.png)

Cara (b): perintah pertama menggambar, perintah berikutnya memakai
&gt;add.


\>plot2d("x^2",-2,2,-1,4);

\>plot2d("x^3",\>add,color=red);

\>plot2d("abs(x)",\>add,color=green):


![images/TugasAplikom4Maria25030630018-019.png](images/TugasAplikom4Maria25030630018-019.png)

Penjelasan: Ketiga kurva berpotongan di titik-titik tertentu. Misalnya
x^2 dan x^3 berpotongan di (0,0) dan (1,1).


 Cara (c): vektor x dan matriks y (setiap baris adalah satu kurva).  

\>x=linspace(0,2\*pi,200);

\>plot2d(x,[sin(x);sin(2\*x);sin(3\*x)]):


![images/TugasAplikom4Maria25030630018-020.png](images/TugasAplikom4Maria25030630018-020.png)

Penjelasan: Tiga gelombang sinus dengan frekuensi 1, 2, 3 digambar
sekaligus.


## 7. Label Sumbu, Label Kurva, dan Keterangan Kurva (Legend)

 Teori: Label membuat grafik komunikatif. Perintah yang sering  

dipakai:


 - title("teks")           judul gambar


 - xlabel("teks")          label sumbu x


 - ylabel("teks")          label sumbu y


 - label("teks",x,y)       menulis teks di posisi (x,y) pada gambar


 - labelbox(teks,gaya,warna)  kotak keterangan (legend)


 Contoh 1: judul dan label sumbu.  

\>plot2d("sin(x)",0,2\*pi,title="Grafik Sinus");

\>xlabel("x (radian)");

\>ylabel("y = sin x"):


![images/TugasAplikom4Maria25030630018-021.png](images/TugasAplikom4Maria25030630018-021.png)

Contoh 2: label teks pada titik tertentu.


\>plot2d("x^2-4",-3,3);

\>label("puncak",0,-4);

\>label("akar",2,0):


![images/TugasAplikom4Maria25030630018-022.png](images/TugasAplikom4Maria25030630018-022.png)

Penjelasan: Teks "puncak" diletakkan di sekitar titik (0,-4) yaitu
titik minimum parabola, dan "akar" di titik (2,0).


 Contoh 3: legend dengan labelbox.  

\>plot2d(["sin(x)","cos(x)"],0,2\*pi,color=[blue,red],title="sin dan cos");

\>labelbox(["sin x","cos x"],["-","-"],[blue,red]):


![images/TugasAplikom4Maria25030630018-023.png](images/TugasAplikom4Maria25030630018-023.png)

Penjelasan: Kotak keterangan menunjukkan warna biru untuk sin x dan
merah untuk cos x. Legend juga dapat dibuat dengan parameter legend
pada plot2d:


\>plot2d("x^2","x^3",-1,2,legend=["x^2","x^3"]):


    Argument legend not in parameter list of function plot2d.
    
    Parameters:
    xv, yv, btest, a, b, c, d, xmin, xmax, r, n, logplot, grid,  ..
    frame, framecolor, square, color, thickness, style, auto,  ..
    add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..
    distribution, even, steps, own, adaptive, hue, level, contour,  ..
    nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor,  ..
    contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..
    cgrid, vertical, smaller, dl, niveau, levels
    
    Error in:
    plot2d("x^2","x^3",-1,2,legend=["x^2","x^3"]): ...
                                                 ^

## 8. Mengatur Ukuran Gambar, Format (Style), dan Warna Kurva

 Teori: plot2d memiliki parameter pengatur tampilan:  
 - color=warna       warna kurva (black, red, green, blue, gray,  

lightgray, ...)


 - style="..."       gaya garis: "-" (utuh), "--" (putus-putus), "."
(titik),


                     "-.", "-&gt;" dst.


 - thickness=n       ketebalan garis


 - grid=n            bentuk grid (0 = tanpa grid dan tanpa sumbu)


 - a,b,c,d atau r=   jendela koordinat


 - aspect(rasio)     perbandingan lebar : tinggi gambar


 Contoh 1: warna, gaya, dan ketebalan.  

\>plot2d("x^2",-2,2,color=red,style="--",thickness=3):


![images/TugasAplikom4Maria25030630018-024.png](images/TugasAplikom4Maria25030630018-024.png)

Contoh 2: ukuran/aspek gambar. Lingkaran akan terlihat bulat jika
aspect = 1.


\>aspect(1);

\>t=linspace(0,2\*pi,300);

\>plot2d(cos(t),sin(t),r=1.5):


![images/TugasAplikom4Maria25030630018-025.png](images/TugasAplikom4Maria25030630018-025.png)

\>aspect();


Penjelasan: aspect(1) membuat satuan sumbu x dan y sama panjang, dan
aspect()mengembalikan ke ukuran bawaan.


 Contoh 3: beberapa gaya sekaligus.  

\>plot2d(["x","x^2","x^3"],-1.5,1.5,color=[black,red,blue],style=["-","--","."],thickness=2):


![images/TugasAplikom4Maria25030630018-026.png](images/TugasAplikom4Maria25030630018-026.png)

Contoh 4: tanpa grid.


\>plot2d("sin(x)",0,2\*pi,grid=0):


![images/TugasAplikom4Maria25030630018-027.png](images/TugasAplikom4Maria25030630018-027.png)

## 9. Menggambar Sekumpulan Kurva dengan Satu Perintah plot2d



Teori: Sekumpulan kurva (keluarga kurva), misalnya y = sin(kx) untuk
beberapa nilai k, dapat digambar sekaligus. Caranya, buat vektor
parameter lalu gunakan operasi matriks pada argumen.


 Contoh 1: keluarga y = sin(kx), k = 1,2,3,4.  

\>x=linspace(0,2\*pi,300);

\>k=(1:4)';

\>plot2d(x,sin(k\*x)):


![images/TugasAplikom4Maria25030630018-028.png](images/TugasAplikom4Maria25030630018-028.png)

Penjelasan: k berupa vektor kolom sehingga k*x berupa matriks 4 baris.
Setiap baris menghasilkan satu kurva dan semuanya digambar bersamaan.


 Contoh 2: keluarga parabola y = x^2 + c.  

\>x=linspace(-3,3,200);

\>c=(-2:2)';

\>plot2d(x,x^2+c):


![images/TugasAplikom4Maria25030630018-029.png](images/TugasAplikom4Maria25030630018-029.png)

Penjelasan: Kelima parabola adalah hasil pergeseran vertikal parabola
y= x^2.


 Contoh 3: keluarga y = a*x.  

\>x=linspace(-2,2,100);

\>a=[-2,-1,0,1,2]';

\>plot2d(x,a\*x):


![images/TugasAplikom4Maria25030630018-030.png](images/TugasAplikom4Maria25030630018-030.png)

## 10. Gambar Kurva yang Bersifat Interaktif



Teori: Dengan parameter &gt;user, gambar dapat diubah secara interaktif
memakai tombol panah/kursor: geser dan zoom. Pada versi EMT yang
mendukung, tombol kursor menggeser dan tombol + atau - mengubah skala.
Tekan spasi atau ENTER untuk keluar.


 Contoh 1:  

\>plot2d("sin(x)\*x",-10,10,\>user,title="Tekan panah/kursor, spasi untuk selesai"):


![images/TugasAplikom4Maria25030630018-031.png](images/TugasAplikom4Maria25030630018-031.png)

 Contoh 2: Interaksi parameter dengan perulangan sederhana, misalnya  
 mengamati pengaruh parameter a pada y = sin(ax).  

\>function animasi() ...


    
    endfunction
</pre>
  for a=1 to 5;  
     plot2d("sin(a*x)",0,2*pi,title="a = "+a);  
     wait(1);  
   end;  
 endfunction  

\>animasi()


Penjelasan: Setiap detik gambar berganti dan memperlihatkan bahwa
kenaikan a memadatkan gelombang (periode = 2pi/a).




Catatan: EMT juga memiliki fasilitas slider/dialog untuk parameter.
Untuk latihan, cukup gunakan &gt;user dan fungsi seperti di atas.


## 11. Menggambar Kurva Fungsi Parametrik



Teori: Kurva parametrik dinyatakan dengan x = x(t), y = y(t) untuk t
di interval [a,b]. Di EMT, buat dulu vektor nilai t dengan linspace,
hitung x dan y, lalu plot2d(x,y). Atau dengan string:
plot2d("x(t)","y(t)",a,b).


 Contoh 1: lingkaran x = cos t, y = sin t.  

\>t=linspace(0,2\*pi,300);

\>aspect(1);

\>plot2d(cos(t),sin(t),r=1.5):


![images/TugasAplikom4Maria25030630018-032.png](images/TugasAplikom4Maria25030630018-032.png)

Contoh 2: elips x = 3 cos t, y = 2 sin t, memakai bentuk string.


\>plot2d("3\*cos(t)","2\*sin(t)",0,2\*pi,r=4):


    Error : 3*cos(t) does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Penjelasan: Elips berpusat di (0,0), setengah sumbu mendatar 3 dan
tegak 2.


 Contoh 3: kardioid x = (1 - cos t) cos t, y = (1 - cos t) sin t.  

\>t=linspace(0,2\*pi,500);

\>r=1-cos(t);

\>plot2d(r\*cos(t),r\*sin(t),r=2.5):


![images/TugasAplikom4Maria25030630018-033.png](images/TugasAplikom4Maria25030630018-033.png)

Penjelasan: Kurva berbentuk hati dengan satu titik lancip (cusp) di
titik asal.


 Contoh 4: kurva Lissajous x = sin(3t), y = sin(2t).  

\>t=linspace(0,2\*pi,500);

\>plot2d(sin(3\*t),sin(2\*t),r=1.2):


![images/TugasAplikom4Maria25030630018-034.png](images/TugasAplikom4Maria25030630018-034.png)

Contoh 5: sikloid x = t - sin t, y = 1 - cos t.


\>t=linspace(0,6\*pi,500);

\>plot2d(t-sin(t),1-cos(t)):


![images/TugasAplikom4Maria25030630018-035.png](images/TugasAplikom4Maria25030630018-035.png)

Penjelasan: Lintasan sebuah titik pada lingkaran yang menggelinding
pada garis lurus. Terlihat serangkaian busur dengan titik lancip yang
menyentuh sumbu x.


 Contoh 6: kurva polar r = 2 sin(3 theta) (mawar tiga kelopak).  

\>t=linspace(0,2\*pi,600);

\>r=2\*sin(3\*t);

\>plot2d(r\*cos(t),r\*sin(t),r=2.5):


![images/TugasAplikom4Maria25030630018-036.png](images/TugasAplikom4Maria25030630018-036.png)

## 12. Menggambar Kurva Fungsi Implisit

Teori: Kurva implisit dinyatakan sebagai F(x,y) = c. Di EMT digunakan
plot2d("F(x,y)",r=...,level=c), yaitu menggambar kurva kontur(garis
tinggi)F(x,y) = c. Untuk F(x,y) = 0 gunakan level=0.


 Contoh 1: lingkaran x^2 + y^2 = 4.  

\>aspect(1);

\>plot2d("x^2+y^2-4",r=3,level=0,n=100):


![images/TugasAplikom4Maria25030630018-037.png](images/TugasAplikom4Maria25030630018-037.png)

Contoh 2: hiperbola x^2 - y^2 = 1.


\>plot2d("x^2-y^2-1",r=4,level=0,n=100):


![images/TugasAplikom4Maria25030630018-038.png](images/TugasAplikom4Maria25030630018-038.png)

Penjelasan: Dua cabang hiperbola terbuka ke kiri dan kanan, dengan
asimtot y = x dan y = -x.


 Contoh 3: Folium Descartes x^3 + y^3 = 3xy.  

\>plot2d("x^3+y^3-3\*x\*y",r=3,level=0,n=100):


![images/TugasAplikom4Maria25030630018-039.png](images/TugasAplikom4Maria25030630018-039.png)

Contoh 4: lemniskat (x^2+y^2)^2 = 2(x^2-y^2).


\>plot2d("(x^2+y^2)^2-2\*(x^2-y^2)",r=2,level=0,n=100):


![images/TugasAplikom4Maria25030630018-040.png](images/TugasAplikom4Maria25030630018-040.png)

 Contoh 5: beberapa kurva kontur sekaligus, F(x,y) = x^2 + y^2 untuk  
 nilai 1, 4, 9 (lingkaran konsentris).  

\>plot2d("x^2+y^2",r=4,level=[1,4,9],n=100):


![images/TugasAplikom4Maria25030630018-041.png](images/TugasAplikom4Maria25030630018-041.png)

Penjelasan: Setiap level menghasilkan satu lingkaran dengan jari-jari
akar dari nilai level, yaitu 1, 2, 3.


## 13. Menggambar Kurva Fungsi Kompleks



Teori: Bilangan kompleks z = x + iy dapat dipandang sebagai titik
(x,y) pada bidang kompleks. Jika kita memberi plot2d sebuah vektor
bilangan kompleks, maka EMT menggambar kurva dengan sumbu mendatar =
bagian real, dan sumbu tegak = bagian imajiner. Satuan imajiner di EMT
ditulis I.


 Contoh 1: lingkaran satuan z = e^(it).  

\>t=linspace(0,2\*pi,300);

\>z=exp(I\*t);

\>aspect(1);

\>plot2d(z,r=1.5):


![images/TugasAplikom4Maria25030630018-042.png](images/TugasAplikom4Maria25030630018-042.png)

Contoh 2: bayangan lingkaran satuan oleh fungsi w = z^2.


\>plot2d(z^2,r=1.5):


![images/TugasAplikom4Maria25030630018-043.png](images/TugasAplikom4Maria25030630018-043.png)

Penjelasan: Lingkaran dipetakan kembali ke lingkaran satuan, tetapi
dilintasi dua kali.


 Contoh 3: bayangan oleh w = z + 1/z (peta Joukowski).  

\>z=1.2\*exp(I\*t);

\>plot2d(z+1/z,r=3):


![images/TugasAplikom4Maria25030630018-044.png](images/TugasAplikom4Maria25030630018-044.png)

Penjelasan: Lingkaran berjari-jari 1,2 dipetakan menjadi elips dengan
setengah sumbu mendatar 1,2 + 1/1,2 dan tegak 1,2 - 1/1,2.


 Contoh 4: spiral z = t e^(it).  

\>t=linspace(0,6\*pi,600);

\>z=t\*exp(I\*t);

\>plot2d(z):


![images/TugasAplikom4Maria25030630018-045.png](images/TugasAplikom4Maria25030630018-045.png)

 Contoh 5: akar-akar kompleks dari z^5 = 1 (titik-titik sudut segi  

lima).


\>k=0:4;

\>w=exp(2\*I\*pi\*k/5);

\>plot2d(w,\>points,style="o",r=1.5):


![images/TugasAplikom4Maria25030630018-046.png](images/TugasAplikom4Maria25030630018-046.png)

Penjelasan: Kelima akar membagi lingkaran satuan menjadi lima busur
sama.


## 14. Menggambar Daerah yang Dibatasi oleh Beberapa Kurva



Teori: Luas daerah di antara dua kurva y = f(x) dan y = g(x) pada
[a,b] dengan f(x) &gt;= g(x) adalah integral dari a ke b untuk (f(x) -
g(x)) dx. Untuk menggambar daerah tersebut, gambar kedua kurva, lalu
isi poligon yang dibentuk oleh batas atas (maju) dan batas bawah
(mundur).


 Contoh 1: daerah antara y = x dan y = x^2 pada [0,1].  

\>x=linspace(0,1,200);

\>plot2d(x|reverse(x), x|reverse(x^2), \>filled, style="/", fillcolor=gray, r=1.2);


    Function reverse not found.
    Try list ... to find functions!
    Error in:
    plot2d(x|reverse(x), x|reverse(x^2), &gt;filled, style="/", fillc ...
                       ^

\>plot2d("x",\>add,color=blue);

\>plot2d("x^2",\>add,color=red):


![images/TugasAplikom4Maria25030630018-047.png](images/TugasAplikom4Maria25030630018-047.png)

Penjelasan: Daerah yang diarsir dibatasi garis y = x (atas) dan
parabola y = x^2 (bawah). Luasnya adalah integral dari 0 sampai 1
untuk (x - x^2) dx = 1/6. Periksa dengan:


\>integrate("x-x^2",0,1)


    0.166666666667

Contoh 2: daerah di bawah kurva y = sin x pada [0,pi].


\>x=linspace(0,pi,200);

\>plot2d(x|pi|0, sin(x)|0|0, \>filled, style="/", fillcolor=gray, r=1.5):


![images/TugasAplikom4Maria25030630018-048.png](images/TugasAplikom4Maria25030630018-048.png)

\>plot2d("sin(x)",0,pi,\>add,color=red,thickness=2):


![images/TugasAplikom4Maria25030630018-049.png](images/TugasAplikom4Maria25030630018-049.png)

Penjelasan: Daerah di antara kurva dan sumbu x. Luasnya sama dengan 2.


\>integrate("sin(x)",0,pi)


    2

Contoh 3: daerah antara y = sin x dan y = cos x pada [pi/4, 5pi/4].


\>x=linspace(pi/4,5\*pi/4,200);

\>plot2d(x|reverse(x), sin(x)|reverse(cos(x)), \>filled, style="/", fillcolor=lightgray);


    Function reverse not found.
    Try list ... to find functions!
    Error in:
    plot2d(x|reverse(x), sin(x)|reverse(cos(x)), &gt;filled, style="/ ...
                       ^

\>plot2d("sin(x)",pi/4,5\*pi/4,\>add,color=blue);


Penjelasan: Kedua kurva berpotongan di x = pi/4 dan x = 5pi/4. Luas
daerah:


\>plot2d("cos(x)",pi/4,5\*pi/4,\>add,color=red):


![images/TugasAplikom4Maria25030630018-050.png](images/TugasAplikom4Maria25030630018-050.png)

Penjelasan: Kedua kurva berpotongan di x = pi/4 dan x = 5pi/4. Luas
daerah:


\>integrate("sin(x)-cos(x)",pi/4,5\*pi/4)


    2.82842712475

Hasilnya 2*sqrt(2), yaitu sekitar 2,828.


## 15. Menggambar Segi Banyak (Poligon)



Teori: Poligon digambar dengan mengurutkan titik-titik sudutnya
(x1,y1), (x2,y2), ..., lalu mengulang titik pertama di akhir agar
kurva menutup. Poligon beraturan dengan n sisi memiliki titik sudut
pada lingkaran: x = cos(2*pi*k/n), y = sin(2*pi*k/n), k = 0,...,n.


 Contoh 1: segitiga dengan titik (0,0), (4,0), (2,3).  

\>aspect(1);

\>plot2d([0,4,2,0],[0,0,3,0],r=5,color=blue,thickness=2):


![images/TugasAplikom4Maria25030630018-051.png](images/TugasAplikom4Maria25030630018-051.png)

Contoh 2: persegi panjang diwarnai.


\>plot2d([0,4,4,0,0],[0,0,2,2,0],\>filled,fillcolor=lightgray,r=5):


![images/TugasAplikom4Maria25030630018-052.png](images/TugasAplikom4Maria25030630018-052.png)

 Contoh 3: segi lima beraturan.  

\>t=linspace(0,2\*pi,6);

\>plot2d(cos(t),sin(t),r=1.3,thickness=2):


![images/TugasAplikom4Maria25030630018-053.png](images/TugasAplikom4Maria25030630018-053.png)

Contoh 4: segi enam beraturan, diisi warna.


\>t=linspace(0,2\*pi,7);

\>plot2d(cos(t),sin(t),\>filled,fillcolor=lightgray,r=1.3):


![images/TugasAplikom4Maria25030630018-054.png](images/TugasAplikom4Maria25030630018-054.png)

Contoh 5: membandingkan segi-n beraturan dengan n = 3,4,5,6,8 dalam
satu gambar.


\>function segi(n) ...


    
    endfunction
</pre>
   t=linspace(0,2*pi,n+1);  
   return cos(t)|sin(t);  
 endfunction  

\>plot2d(cos(linspace(0,2\*pi,4)),sin(linspace(0,2\*pi,4)),r=1.3);

\>plot2d(cos(linspace(0,2\*pi,5)),sin(linspace(0,2\*pi,5)),\>add,color=red);

\>plot2d(cos(linspace(0,2\*pi,7)),sin(linspace(0,2\*pi,7)),\>add,color=blue);

\>plot2d(cos(linspace(0,2\*pi,9)),sin(linspace(0,2\*pi,9)),\>add,color=green):


![images/TugasAplikom4Maria25030630018-055.png](images/TugasAplikom4Maria25030630018-055.png)

<pre class="udf">    $f(x) = x^2 - 4x + 3$$
</pre>
Penjelasan: Semakin banyak sisi, poligon semakin mendekati lingkaran.


## 16. Soal-Soal Latihan dan Penyelesaiannya (dari Buku Kalkulus,

Aljabar, Trigonometri)


*** Soal 1 (Aljabar): Gambarlah grafik fungsi kuadrat


$$f(x) = x^2 - 4x + 3$$ dan tentukan titik potong dengan sumbu x dan
titik puncaknya.


\>function f(x) &= x^2-4\*x+3


    
                                  2
                                 x  - 4 x + 3
    

\>plot2d("f(x)",-1,5,-2,4);

\>label("puncak (2,-1)",2,-1);

\>plot2d([1,3],[0,0],\>points,style="o",\>add):


![images/TugasAplikom4Maria25030630018-056.png](images/TugasAplikom4Maria25030630018-056.png)

Penjelasan: Akar diperoleh dari faktor (x - 1)(x - 3) = 0, yaitu x = 1
dan x = 3. Titik puncak berada di x = -b/(2a) = 2 dengan f(2) = -1.
Parabola terbuka ke atas karena a &gt; 0.


\>solve("f(x)",0.5)


    1

\>solve("f(x)",4)


    3

<pre class="udf">    $y = 2\sin\left(x - \frac{\pi}{3}\right) + 1,\quad 0 \le x \le 2\pi$$
</pre>
*** Soal 2 (Trigonometri): Gambarlah grafik




dan tentukan amplitudo, periode, serta pergeserannya.


\>plot2d("2\*sin(x-pi/3)+1",0,2\*pi,title="y = 2 sin(x - pi/3) + 1");

\>plot2d("sin(x)",\>add,color=red,style="--"):


![images/TugasAplikom4Maria25030630018-057.png](images/TugasAplikom4Maria25030630018-057.png)

<pre class="udf">    $f(x) = \frac{x^2 - 1}{x - 1}$$
</pre>
Penjelasan: Amplitudo = 2, periode = 2pi, kurva bergeser ke kanan
sejauh pi/3 dan ke atas sejauh 1. Garis putus-putus merah adalah y =
sin x sebagai pembanding.


*** Soal 3 (Kalkulus): Gambarlah fungsi


 dan jelaskan perilaku di x = 1.  

\>plot2d("(x^2-1)/(x-1)",-3,3,-2,5):


![images/TugasAplikom4Maria25030630018-058.png](images/TugasAplikom4Maria25030630018-058.png)

<pre class="udf">    $f(x) = x^3 - 3x + 2$$
</pre>
 Penjelasan: Karena (x^2 - 1)/(x - 1) = x + 1 untuk x tidak sama  

dengan 1,


 grafiknya berupa garis y = x + 1 dengan lubang di titik (1,2). Limit
di


 x = 1 sama dengan 2, tetapi f(1) tidak terdefinisi.


*** Soal 4 (Kalkulus): Gambarlah fungsi dan garis singgungnya di x =
1:


\>function f(x) &= x^3-3\*x+2


    
                                  3
                                 x  - 3 x + 2
    

\>function df(x) &= diff(f(x),x)


    
                                      2
                                   3 x  - 3
    

\>$df(x)


$$3\,x^2-3$$\>plot2d("f(x)",-3,3,-2,6);

\>plot2d("f(1)+df(1)\*(x-1)",\>add,color=red):


![images/TugasAplikom4Maria25030630018-060.png](images/TugasAplikom4Maria25030630018-060.png)

<pre class="udf">    $y = 4 - x^2 \quad\text{dan}\quad y = x + 2$$
</pre>
Penjelasan: Karena f'(1) = 0, garis singgung di x = 1 mendatar yaitu y
= 0.


Titik (1,0) adalah minimum lokal.


*** Soal 5 (Kalkulus): Gambarlah daerah yang dibatasi


 lalu hitung luasnya.  

Titik potong: 4 - x^2 = x + 2 menghasilkan x = -2 dan x = 1.


\>x=linspace(-2,1,200);

\>plot2d(x|reverse(x),(4-x^2)|reverse(x+2),\>filled,style="/",fillcolor=gray,r=[-3,3,-1,5]);


    Function reverse not found.
    Try list ... to find functions!
    Error in:
    plot2d(x|reverse(x),(4-x^2)|reverse(x+2),&gt;filled,style="/",fil ...
                       ^

\>plot2d("4-x^2",\>add,color=blue);

\>plot2d("x+2",\>add,color=red):


![images/TugasAplikom4Maria25030630018-061.png](images/TugasAplikom4Maria25030630018-061.png)

\>integrate("(4-x^2)-(x+2)",-2,1)


    4.5

<pre class="udf">    $(x-2)^2 + (y+1)^2 = 9$$
</pre>
Penjelasan: Luas daerah sama dengan 9/2 = 4,5 satuan luas.


*** Soal 6 (Aljabar): Gambarlah lingkaran


$$(x-2)^2 + (y+1)^2 = 9$$


\>aspect(1);

\>plot2d("(x-2)^2+(y+1)^2-9",r=[-2,6,-5,3],level=0,n=100):


    Setplot needs a 1x4 vector!
    setplot:
        return _setplot([arg1,arg2,arg3,arg4]);
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        setplot(a,b,c,d);

<pre class="udf">    $x = \cos^3 t,\quad y = \sin^3 t,\quad 0 \le t \le 2\pi$$
</pre>
Penjelasan: Lingkaran berpusat di (2,-1) dengan jari-jari 3.


*** Soal 7 (Kurva Parametrik): Gambarlah astroid


$$x = \cos^3 t,\quad y = \sin^3 t,\quad 0 \le t \le 2\pi$$


\>t=linspace(0,2\*pi,500);

\>aspect(1);

\>plot2d(cos(t)^3,sin(t)^3,r=1.3):


![images/TugasAplikom4Maria25030630018-062.png](images/TugasAplikom4Maria25030630018-062.png)

Penjelasan: Kurva berbentuk bintang dengan empat titik lancip di
(Â±1,0) dan(0,Â±1).


*** Soal 8 (Trigonometri): Gambarlah y = sin x, y = cos x, dan y = tan
x


dalam satu bidang koordinat, lalu tentukan titik potong sin dan cos
pada


[0, 2pi].


\>plot2d(["sin(x)","cos(x)","tan(x)"],0,2\*pi,-3,3,color=[blue,red,green]);

\>labelbox(["sin","cos","tan"],["-","-","-"],[blue,red,green]):


![images/TugasAplikom4Maria25030630018-063.png](images/TugasAplikom4Maria25030630018-063.png)

\>solve("sin(x)-cos(x)",0.8)


    0.785398163397

\>solve("sin(x)-cos(x)",4)


    3.92699081699

Penjelasan: Titik potong sin dan cos terjadi di x = pi/4 (sekitar
0,7854) dan x = 5pi/4 (sekitar 3,927).


*** Soal 9 (Fungsi Eksponen dan Logaritma): Gambarlah y = e^x, y = ln
x, dan y = x dalam satu bidang. Tunjukkan bahwa e^x dan ln x simetris
terhadap garis y = x.


\>aspect(1);

\>plot2d(["exp(x)","log(x)","x"],-2,4,-2,4,color=[blue,red,black],style=["-","-","--"]):


![images/TugasAplikom4Maria25030630018-064.png](images/TugasAplikom4Maria25030630018-064.png)

Penjelasan: Fungsi eksponen dan logaritma adalah invers satu sama
lain, sehingga grafiknya merupakan pencerminan terhadap garis y = x.




*** Soal 10 (Nilai Mutlak): Gambarlah y = |x - 2| + |x + 1|.


\>plot2d("abs(x-2)+abs(x+1)",-4,5):


![images/TugasAplikom4Maria25030630018-065.png](images/TugasAplikom4Maria25030630018-065.png)

Penjelasan: Grafik berupa lembah dengan dasar mendatar y = 3 pada -1
&lt;= x &lt;= 2, karena jarak ke dua titik tetap bernilai 3 di antara titik
itu.


## Penutup



Ringkasan perintah:


 - plot2d("f(x)",a,b)          grafik fungsi ekspresi


 - plot2d([..],a,b)            beberapa kurva sekaligus


 - &gt;add                        menambah kurva ke gambar yang ada


 - figure(m,n)                 subplot


 - title, xlabel, ylabel, label, labelbox     teks dan legend


 - color, style, thickness, r, a-b-c-d       tampilan


 - plot2d(x,y)                 kurva parametrik dan kumpulan kurva


 - level=0                     kurva implisit


 - plot2d(z)                   kurva kompleks


 - &gt;filled                     daerah terarsir/poligon


 - aspect(1)                   skala sumbu sama




Catatan penting: Jika sebuah perintah menampilkan galat pada versi EMT
Anda (misalnya terkait parameter &gt;filled atau &gt;user), periksa bantuan
dengan menekan F1 atau ketik help plot2d, lalu sesuaikan nama
parameter-nya.


