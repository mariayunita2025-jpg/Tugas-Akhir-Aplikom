# CATATAN BELAJAR KALKULUS DENGAN EULER MATH TOOLBOX (EMT)
Notebook terpadu: teori ringkas, contoh soal, perhitungan numerik dan
simbolik (Maxima), visualisasi, serta pembahasan hasil.


Nama : Maria Yunita Risanti Lake


NIM  : 25030630018


Mata kuliah : Aplikasi Komputer (Kalkulus dengan EMT)


## DAFTAR ISI



A. Fungsi: aljabar, trigonometri, eksponensial, logaritma, komposisi,
invers


B. Limit: definisi, limit sepihak, limit tak hingga, kekontinuan


C. Turunan: definisi, aturan, analisis kurva, optimasi, laju terkait


D. Integral tak tentu: rumus, substitusi, parsial, pecahan parsial


E. Integral tentu: Riemann, luas, volume, panjang busur, tak wajar


F. Barisan dan deret: konvergensi, uji deret, deret pangkat, Taylor


G. Fungsi multivariabel: grafik, turunan parsial, ekstrem, integral
ganda


H. Pengayaan: kurva parametrik, kutub, kurvatur, persamaan diferensial


I. Soal latihan terpadu bergaya buku kalkulus


J. Rangkuman rumus dan pemeriksaan silang


K. Referensi


---

# A. FUNGSI

## A.1 Pengertian, domain, dan range Fungsi f dari himpunan D ke R

adalah aturan yang memasangkan tiap x di D dengan tepat satu nilai
f(x). D disebut domain, sedangkan himpunan semua nilai f(x) disebut
range. latex: f:D\to\mathbb R,\qquad R_f=\{f(x):x\in D\}. Uji garis
tegak: kurva adalah grafik fungsi jika setiap garis tegak memotongnya
paling banyak satu kali.


## A.2 Fungsi aljabar

*** Contoh A1 - fungsi kuadrat dan titik puncak Soal: untuk
g(x)=x^2-4x+3 tentukan akar, titik puncak, dan grafiknya. latex:
g(x)=x^2-4x+3=(x-1)(x-3)=(x-2)^2-1.


\>function gkuad(x) := x^2-4\*x+3

\>gkuad(0:4)


    [3,  0,  -1,  0,  3]

\>$solve(x^2-4\*x+3=0,x)


$$\left[ x=3 , x=1 \right] $$\>plot2d("gkuad(x)",-1,5); plot2d(2,-1,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-002.png](images/TugasAplikom6Maria25030630018-002.png)

Pembahasan: akar x=1 dan x=3. Puncak (2,-1) adalah titik minimum,
sehingga range g adalah [-1,tak hingga). Sumbu simetri x=2.


*** Contoh A2 - polinom derajat empat yang genap
Soal: analisis p(x)=x^4-5x^2+4.


\>function ppol4(x) := x^4-5\*x^2+4

\>ppol4(-3:3)


    [40,  0,  0,  4,  0,  0,  40]

\>$factor(x^4-5\*x^2+4)


$$\left(x-2\right)\,\left(x-1\right)\,\left(x+1\right)\,\left(x+2  \right)$$\>plot2d("ppol4(x)",-3,3):


![images/TugasAplikom6Maria25030630018-004.png](images/TugasAplikom6Maria25030630018-004.png)

Pembahasan: empat akar -2,-1,1,2. Karena p(-x)=p(x), p fungsi genap
dan grafiknya simetris terhadap sumbu y. Nilai p(0)=4.


*** Contoh A3 - fungsi rasional dan asimtot
Soal: tentukan domain dan asimtot r(x)=(2x-1)/(x+3).


\>function rras(x) := (2\*x-1)/(x+3)

\>rras([-6,-4,-2,0,1,5])


    [4.33333,  9,  -5,  -0.333333,  0.25,  1.125]

\>$partfrac((2\*x-1)/(x+3),x)


$$2-\frac{7}{x+3}$$\>plot2d(none,-9,5,-10,10); plot2d("rras(x)",-9,-3.15,\>add); ...  
\>     plot2d("rras(x)",-2.85,5,\>add):


![images/TugasAplikom6Maria25030630018-006.png](images/TugasAplikom6Maria25030630018-006.png)

Pembahasan: asimtot tegak x=-3 dan asimtot datar y=2. Fungsi
turun ketat pada tiap cabang karena bentuk 2-7/(x+3).


*** Contoh A4 - fungsi akar
Soal: tentukan domain dan range s(x)=sqrt(x+4).


\>function sakar(x) := sqrt(x+4)

\>sakar([-4,0,5,12])


    [0,  2,  3,  4]

\>plot2d("sakar(x)",-4,12):


![images/TugasAplikom6Maria25030630018-007.png](images/TugasAplikom6Maria25030630018-007.png)

Pembahasan: nilai 0,2,3,4. Kurva adalah setengah parabola mendatar
yang digeser empat satuan ke kiri.


*** Contoh A5 - fungsi nilai mutlak
Soal: gambarkan m(x)=|x-1|+|x+2| dan tentukan nilai minimumnya.


\>function mabs(x) := abs(x-1)+abs(x+2)

\>mabs(-4:3)


    [7,  5,  3,  3,  3,  3,  5,  7]

\>plot2d("mabs(x)",-4,3):


![images/TugasAplikom6Maria25030630018-008.png](images/TugasAplikom6Maria25030630018-008.png)

Pembahasan: m(x)=3 konstan pada [-2,1], itulah nilai minimum.
Di luar interval itu grafik naik dengan gradien +/-2.


## A.3 Fungsi trigonometri

*** Contoh A6 - amplitudo, periode, dan pergeseran
Soal: analisis y=3cos(2x-pi/2)+1.


Amplitudo 3, periode pi, pergeseran fase pi/4 ke kanan, naik 1.


\>function ycos(x) := 3\*cos(2\*x-pi/2)+1

\>ycos([0,pi/4,pi/2,3\*pi/4,pi])


    [1,  4,  1,  -2,  1]

\>plot2d("ycos(x)",-pi,2\*pi); plot2d("1",\>add,color=red):


![images/TugasAplikom6Maria25030630018-009.png](images/TugasAplikom6Maria25030630018-009.png)

Pembahasan: maksimum 4 di x=pi/4 dan minimum -2 di x=3pi/4.
Range [-2,4]; garis tengah y=1 (merah).


*** Contoh A7 - tangen dan asimtot tegaknya
Soal: gambarkan y=tan(x) dan tentukan asimtotnya.


\>plot2d("tan(x)",-1.5,1.5,-6,6):


![images/TugasAplikom6Maria25030630018-010.png](images/TugasAplikom6Maria25030630018-010.png)

\>plot2d("tan(x)",1.65,4.6,-6,6):


![images/TugasAplikom6Maria25030630018-011.png](images/TugasAplikom6Maria25030630018-011.png)

Pembahasan: periode pi, asimtot tegak di x=pi/2+k*pi,
dan range seluruh bilangan real.


## A.4 Fungsi eksponensial dan logaritma

*** Contoh A8 - peluruhan eksponensial
Soal: zat radioaktif N(t)=80*(1/2)^(t/5) gram. Hitung N pada
t=0,5,10,15 dan tentukan waktu paruhnya.


\>function Nluruh(t) := 80\*(1/2)^(t/5)

\>Nluruh([0,5,10,15])


    [80,  40,  20,  10]

\>plot2d("Nluruh(x)",0,25); plot2d([5,10,15],[40,20,10],\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-012.png](images/TugasAplikom6Maria25030630018-012.png)

Pembahasan: massa berkurang separuh tiap 5 satuan waktu,
jadi waktu paruh 5. Grafik turun ke arah asimtot y=0.


*** Contoh A9 - logaritma berbagai basis
Soal: bandingkan ln x, log2 x, dan log10 x.


\>function logdua(x) := log(x)/log(2)

\>function logsep(x) := log(x)/log(10)

\>logdua(8), logsep(1000), log(exp(3))


    3
    3
    3

\>plot2d(["log(x)","logdua(x)","logsep(x)"],0.1,10,color=[blue,red,green]):


![images/TugasAplikom6Maria25030630018-013.png](images/TugasAplikom6Maria25030630018-013.png)

Pembahasan: semua kurva melalui (1,0) dan naik. Basis kecil membuat
kurva lebih curam. Nilai log2(8)=3 dan log10(1000)=3.


*** Contoh A10 - eksponen dan logaritma saling invers
Soal: tunjukkan exp(ln x)=x dan ln(exp x)=x serta simetri
grafik terhadap garis y=x.


\>exp(log(5)), log(exp(2.5))


    5
    2.5

\>plot2d(["exp(x)","log(x)","x"],-2,4,-2,4,color=[blue,red,black],\>square):


![images/TugasAplikom6Maria25030630018-014.png](images/TugasAplikom6Maria25030630018-014.png)

Pembahasan: grafik e^x dan ln x merupakan cermin satu sama lain
terhadap garis y=x.


## A.5 Transformasi grafik

Soal: dari y=x^2 buat y=(x-2)^2+1, y=-x^2, dan y=2x^2.


\>plot2d(["x^2","(x-2)^2+1","-x^2","2\*x^2"],-3,5,-6,10,color=[black,red,blue,green]):


![images/TugasAplikom6Maria25030630018-015.png](images/TugasAplikom6Maria25030630018-015.png)

Pembahasan: hitam asal, merah digeser (2,1), biru dicerminkan
terhadap sumbu x, hijau diregangkan faktor 2 secara vertikal.


## A.6 Komposisi fungsi

Soal: u(x)=sqrt(x) dan v(x)=x^2-9. Tentukan u(v(x)) dan v(u(x)).


\>function ukomp(x) := sqrt(x)

\>function vkomp(x) := x^2-9

\>function uvkomp(x) := ukomp(vkomp(x))

\>function vukomp(x) := vkomp(ukomp(x))

\>uvkomp(5), vukomp(16)


    4
    7

\>plot2d("vukomp(x)",0,10); plot2d("uvkomp(x)",3,10,\>add,color=red):


![images/TugasAplikom6Maria25030630018-016.png](images/TugasAplikom6Maria25030630018-016.png)

Pembahasan: u(v(5))=4 dan v(u(16))=7. Domain komposisi dibatasi
oleh domain fungsi dalam dan luar sehingga u o v tidak sama dengan v o u.


## A.7 Fungsi invers

Soal: cari invers y=(2x+3)/(x-1).


\>$solve(y=(2\*x+3)/(x-1),x)


$$\left[ x=\frac{y+3}{y-2} \right] $$\>function finv1(x) := (2\*x+3)/(x-1)

\>function finv2(x) := (x+3)/(x-2)

\>finv2(finv1(4)), finv1(finv2(5))


    4
    5

\>plot2d("finv1(x)",1.2,8,0,8); plot2d("finv2(x)",2.2,8,\>add,color=red); ...  
\>     plot2d("x",1.2,8,\>add,color=green):


![images/TugasAplikom6Maria25030630018-018.png](images/TugasAplikom6Maria25030630018-018.png)

Pembahasan: dengan memilih x=4 dan x=5 kita memperoleh kembali 4 dan 5,
jadi dua fungsi saling invers. Grafiknya simetris terhadap y=x.


## A.8 Fungsi genap dan ganjil

Soal: periksa x^4-3x^2 (genap), x^5-x (ganjil), dan x^2+x.


\>function gen1(x) := x^4-3\*x^2

\>function gan1(x) := x^5-x

\>function cmp1(x) := x^2+x

\>gen1(2)-gen1(-2), gan1(2)+gan1(-2), cmp1(2)-cmp1(-2), cmp1(2)+cmp1(-2)


    0
    0
    4
    8

Pembahasan: selisih pertama dan jumlah kedua bernilai 0, sedangkan
fungsi ketiga tidak genap maupun ganjil (kedua hasil tidak nol).


## A.9 Rangkuman fungsi

Tiap keluarga fungsi memiliki domain, range, dan perilaku khas.
Pemeriksaan domain wajib dilakukan sebelum evaluasi.


# B. LIMIT FUNGSI

## B.1 Definisi limit

Limit kiri dan kanan:


Limit ada jika dan hanya jika kedua limit sepihak ada dan sama.


*** Contoh B1 - epsilon-delta untuk fungsi linear
Soal: buktikan lim(x-&gt;2)(3x-1)=5 dan cari delta untuk epsilon=0.01.


\>epsB=0.01; deltaB=epsB/3


    0.00333333333333

\>abs(3\*(2+deltaB/2)-1-5), abs(3\*(2-deltaB/2)-1-5)


    0.005
    0.005

Pembahasan: jarak ke 2 kurang dari delta menyebabkan jarak nilai
fungsi ke 5 kurang dari epsilon, sehingga limitnya 5.


*** Contoh B2 - limit numerik bentuk 0/0
Soal: hitung lim(x-&gt;0)(sqrt(x+9)-3)/x.


\>hB=10^-(1:6); (sqrt(hB+9)-3)/hB


    [0.166206,  0.16662,  0.166662,  0.166666,  0.166667,  0.166667]

\>(sqrt(9-hB)-3)/(-hB)


    [0.167132,  0.166713,  0.166671,  0.166667,  0.166667,  0.166667]

\>$showev('limit((sqrt(x+9)-3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+9}-3}{x}}=\frac{1}{6}$$Pembahasan: tabel dari kanan dan kiri mendekati 0.1666..., sama
dengan 1/6 dari hasil simbolik.


*** Contoh B3 - faktorisasi pangkat tiga
Soal: hitung lim(x-&gt;2)(x^3-8)/(x-2).


\>$factor(x^3-8)


$$\left(x-2\right)\,\left(x^2+2\,x+4\right)$$\>$showev('limit((x^3-8)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^3-8}{x-2}}=12$$\>plot2d("(x^3-8)/(x-2)",0,4); plot2d(2,12,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-022.png](images/TugasAplikom6Maria25030630018-022.png)

Pembahasan: titik (2,12) adalah "lubang" pada grafik karena
f(2) tidak terdefinisi walaupun limitnya ada.


*** Contoh B4 - limit sepihak dan lompatan
Soal: periksa |x-3|/(x-3) di x=3, dan h(x)=x^2 (x&lt;1), 3-x (x&gt;=1) di x=1.


\>$showev('limit(abs(x-3)/(x-3),x,3,minus))


$$\lim_{x\uparrow 3}{\frac{\left| x-3\right| }{x-3}}=-1$$\>$showev('limit(abs(x-3)/(x-3),x,3,plus))


$$\lim_{x\downarrow 3}{\frac{\left| x-3\right| }{x-3}}=1$$\>$showev('limit(x^2,x,1,minus))


$$\lim_{x\uparrow 1}{x^2}=1$$\>$showev('limit(3-x,x,1,plus))


$$\lim_{x\downarrow 1}{3-x}=2$$\>plot2d("(x<1)\*x^2+(x\>=1)\*(3-x)",-1,3):


![images/TugasAplikom6Maria25030630018-027.png](images/TugasAplikom6Maria25030630018-027.png)

Pembahasan: kasus pertama limit tidak ada (-1 lawan 1). Kasus
kedua limit kiri 1 dan kanan 2, ada lompatan setinggi 1 di x=1.


*** Contoh B5 - limit trigonometri istimewa
Soal: hitung lim tan(3x)/x, lim (1-cos 2x)/x^2, lim sin(5x)/sin(2x).


\>$showev('limit(tan(3\*x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\tan \left(3\,x\right)}{x}}=3$$\>$showev('limit((1-cos(2\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(2\,x\right)}{x^2}}=2$$\>$showev('limit(sin(5\*x)/sin(2\*x),x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin \left(5\,x\right)}{\sin \left(2\,x  \right)}}=\frac{5}{2}$$\>plot2d("sin(5\*x)/sin(2\*x)",-1,1); plot2d(0,2.5,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-031.png](images/TugasAplikom6Maria25030630018-031.png)

Pembahasan: hasilnya 3, 2, dan 5/2. Semuanya mengikuti
sin(kx)/x -&gt; k dan 1-cos(kx) ~ (kx)^2/2.


*** Contoh B6 - limit eksponensial dan logaritma
Soal: hitung lim (e^(3x)-1)/x, lim ln(1+x)/x, lim (1+2/x)^x untuk x-&gt;inf.


\>$showev('limit((exp(3\*x)-1)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{e^{3\,x}-1}{x}}=3$$\>$showev('limit(log(1+x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\log \left(x+1\right)}{x}}=1$$\>$showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>exp(2), (1+2/10000)^10000


    7.38905609893
    7.38757863245

Pembahasan: hasilnya 3, 1, dan e^2 = 7.389... Nilai numerik
pada x=10000 sudah dekat dengan e^2.


*** Contoh B7 - limit di tak hingga
Soal: hitung lim (4x^2+x)/(2x^2-5) dan lim (sqrt(x^2+x)-x).


\>$showev('limit((4\*x^2+x)/(2\*x^2-5),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{4\,x^2+x}{2\,x^2-5}}=2$$\>$showev('limit((4\*x^2+x)/(2\*x^2-5),x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{4\,x^2+x}{2\,x^2-5}}=2$$\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>xB=[10,100,1000,10000]; sqrt(xB^2+xB)-xB


    [0.488088,  0.498756,  0.499875,  0.499988]

Pembahasan: derajat pembilang sama dengan derajat penyebut,
limitnya perbandingan koefisien utama. Selisih akar menuju 1/2.


*** Contoh B8 - asimtot tegak
Soal: periksa 1/(x-1)^2 dan 1/(x-1) di x=1.


\>$showev('limit(1/(x-1)^2,x,1))


$$\lim_{x\rightarrow 1}{\frac{1}{\left(x-1\right)^2}}=\infty $$\>$showev('limit(1/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{1}{x-1}}= -\infty $$\>$showev('limit(1/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{1}{x-1}}=\infty $$\>plot2d("1/(x-1)^2",-1,0.9,0,50); plot2d("1/(x-1)^2",1.1,3,\>add):


![images/TugasAplikom6Maria25030630018-041.png](images/TugasAplikom6Maria25030630018-041.png)

Pembahasan: 1/(x-1)^2 menuju tak hingga dari dua sisi. Untuk
1/(x-1) limit kiri minus tak hingga dan limit kanan plus tak hingga.


*** Contoh B9 - teorema apit (squeeze)
Soal: hitung lim x^2 sin(1/x) di 0.


\>plot2d(["x^2\*sin(1/x)","x^2","-x^2"],-0.5,0.5,color=[black,red,blue],n=2000):


![images/TugasAplikom6Maria25030630018-042.png](images/TugasAplikom6Maria25030630018-042.png)

\>$showev('limit(x^2\*sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)\,x^2}=0$$Pembahasan: kurva hitam terapit di antara parabola merah dan biru
yang sama-sama menuju 0.


*** Contoh B10 - limit tidak ada karena osilasi
Soal: periksa cos(1/x) di x=0.


\>plot2d("cos(1/x)",0.01,0.3,n=2000):


![images/TugasAplikom6Maria25030630018-044.png](images/TugasAplikom6Maria25030630018-044.png)

\>$showev('limit(cos(1/x),x,0))


$$\lim_{x\rightarrow 0}{\cos \left(\frac{1}{x}\right)}={\it ind}$$Pembahasan: fungsi berosilasi antara -1 dan 1 tanpa mendekati
satu nilai tertentu, sehingga limit tidak ada.


## B.2 Kekontinuan

f kontinu di a jika f(a) ada, limit f di a ada, dan nilainya sama.


*** Contoh B11 - menentukan konstanta agar kontinu
Soal: tentukan k agar f kontinu di 1 bila f(x)=(x^2-1)/(x-1), x&lt;&gt;1; f(1)=k.


\>$showev('limit((x^2-1)/(x-1),x,1))


$$\lim_{x\rightarrow 1}{\frac{x^2-1}{x-1}}=2$$Pembahasan: dengan k=2 lubang di (1,2) tertutup dan fungsi kontinu.


*** Contoh B12 - teorema nilai antara
Soal: tunjukkan x^3+x-1=0 punya akar di (0,1) lalu hampiri.


\>function fnan(x) := x^3+x-1

\>fnan(0), fnan(1)


    -1
    1

\>solve("fnan(x)",0.5)


    0.682327803828

\>plot2d("fnan(x)",0,1); plot2d(solve("fnan(x)",0.5),0,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-047.png](images/TugasAplikom6Maria25030630018-047.png)

Pembahasan: tanda f berubah dari negatif ke positif, akar
ada di sekitar 0.6823278.


# C. TURUNAN FUNGSI

## C.1 Definisi turunan

Secara geometri f'(a) adalah gradien garis singgung di (a,f(a)),
secara fisika adalah laju perubahan sesaat.


*** Contoh C1 - definisi untuk polinom
Soal: turunkan f(x)=x^2+3x dengan definisi dan periksa di x=2.


\>$showev('limit(((x+h)^2+3\*(x+h)-(x^2+3\*x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2+3\,\left(x+h  \right)-3\,x}{h}}=2\,x+3$$\>hC=10^-(1:5); ((2+hC)^2+3\*(2+hC)-10)/hC


    [7.1,  7.01,  7.001,  7.0001,  7.00001]

Pembahasan: turunan 2x+3, di x=2 bernilai 7; tabel numerik
mendekati 7 saat h mengecil.


*** Contoh C2 - definisi untuk fungsi akar
Soal: turunkan sqrt(x) dengan definisi.


\>$showev('limit((sqrt(x+h)-sqrt(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sqrt{x+h}-\sqrt{x}}{h}}=\frac{1}{2\,  \sqrt{x}}$$\>(sqrt(4+hC)-2)/hC


    [0.248457,  0.249844,  0.249984,  0.249998,  0.25]

Pembahasan: pada x=4 turunannya 1/4 = 0.25, sesuai tabel numerik.


*** Contoh C3 - fungsi tidak terdiferensialkan
Soal: periksa f(x)=|x| di 0.


\>$showev('limit(abs(h)/h,h,0,minus))


$$\lim_{h\uparrow 0}{\frac{\left| h\right| }{h}}=-1$$\>$showev('limit(abs(h)/h,h,0,plus))


$$\lim_{h\downarrow 0}{\frac{\left| h\right| }{h}}=1$$\>plot2d("abs(x)",-2,2):


![images/TugasAplikom6Maria25030630018-052.png](images/TugasAplikom6Maria25030630018-052.png)

Pembahasan: gradien kiri -1 dan kanan 1 berbeda sehingga f'(0)
tidak ada walaupun f kontinu di 0 (ujung runcing).


*** Contoh C4 - terdiferensialkan tetapi turunan tidak kontinu
Soal: f(x)=x^2 sin(1/x), f(0)=0. Hitung f'(0).


\>$showev('limit(h\*sin(1/h),h,0))


$$\lim_{h\rightarrow 0}{\sin \left(\frac{1}{h}\right)\,h}=0$$\>$diff(x^2\*sin(1/x),x)


$$2\,\sin \left(\frac{1}{x}\right)\,x-\cos \left(\frac{1}{x}\right)$$Pembahasan: f'(0)=0, namun untuk x tak nol f'(x) memuat
-cos(1/x) yang berosilasi, sehingga f' tidak kontinu di 0.


## C.2 Aturan-aturan turunan

*** Contoh C5 - pangkat dan jumlah


\>$diff(5\*x^4-3\*x^2+7\*x-9,x)


$$20\,x^3-6\,x+7$$\>$diff(sqrt(x)+1/x,x)


$$\frac{1}{2\,\sqrt{x}}-\frac{1}{x^2}$$Pembahasan: 20x^3-6x+7 dan 1/(2 sqrt x)-1/x^2.


*** Contoh C6 - hasil kali dan hasil bagi


\>$diff(x^2\*exp(x),x)


$$x^2\,e^{x}+2\,x\,e^{x}$$\>$diff((x^2+1)/(x-1),x)


$$\frac{2\,x}{x-1}-\frac{x^2+1}{\left(x-1\right)^2}$$\>$ratsimp(diff((x^2+1)/(x-1),x))


$$\frac{x^2-2\,x-1}{x^2-2\,x+1}$$Pembahasan: (x^2+2x)e^x dan (x^2-2x-1)/(x-1)^2.


*** Contoh C7 - aturan rantai


\>$diff(sin(x^2+1),x)


$$2\,x\,\cos \left(x^2+1\right)$$\>$diff(sqrt(1+exp(2\*x)),x)


$$\frac{e^{2\,x}}{\sqrt{e^{2\,x}+1}}$$\>$diff(log(cos(3\*x)),x)


$$-\frac{3\,\sin \left(3\,x\right)}{\cos \left(3\,x\right)}$$Pembahasan: 2x cos(x^2+1); e^(2x)/sqrt(1+e^(2x)); dan -3 tan(3x).


*** Contoh C8 - turunan invers trigonometri dan logaritmik


\>$diff(atan(x),x)


$$\frac{1}{x^2+1}$$\>$diff(asin(x),x)


$$\frac{1}{\sqrt{1-x^2}}$$\>$diff(x^x,x)


$$x^{x}\,\left(\log x+1\right)$$\>$diff(sin(x)^x,x)


$$\sin ^{x}x\,\left(\log \sin x+\frac{x\,\cos x}{\sin x}\right)$$Pembahasan: 1/(1+x^2), 1/sqrt(1-x^2). Untuk x^x hasilnya
x^x(ln x+1). Teknik: ln y = x ln x lalu turunkan kedua ruas.


*** Contoh C9 - turunan implisit
Soal: cari dy/dx dari x^3+y^3=6xy di (3,3).


\>$-diff(x^3+y^3-6\*x\*y,x)/diff(x^3+y^3-6\*x\*y,y)


$$\frac{6\,y-3\,x^2}{3\,y^2-6\,x}$$\>-(3\*3^2-6\*3)/(3\*3^2-6\*3)


    -1

Pembahasan: titik (3,3) memenuhi 27+27=54=6*9, dan gradiennya -1.


*** Contoh C10 - turunan tingkat tinggi


\>$diff(x^5,x,3)


$$60\,x^2$$\>$diff(exp(2\*x),x,4)


$$16\,e^{2\,x}$$\>$diff(sin(x),x,5)


$$\cos x$$Pembahasan: 60x^2, 16e^(2x), dan cos x (turunan sin berulang
dengan periode empat).


## C.3 Garis singgung dan garis normal

Soal: y=sqrt(x) di x=4.


\>$diff(sqrt(x),x)


$$\frac{1}{2\,\sqrt{x}}$$\>plot2d(["sqrt(x)","2+(x-4)/4","2-4\*(x-4)"],0,9,-2,6,color=[blue,red,green]); ...  
\>     plot2d(4,2,\>points,\>add):


![images/TugasAplikom6Maria25030630018-072.png](images/TugasAplikom6Maria25030630018-072.png)

Pembahasan: garis merah menyinggung kurva di (4,2); garis hijau
tegak lurus terhadapnya karena hasil kali gradien -1.


## C.4 Analisis kurva

Soal: analisis f(x)=x^4-4x^3.


\>function fkv(x) := x^4-4\*x^3

\>$diff(x^4-4\*x^3,x)


$$4\,x^3-12\,x^2$$\>$factor(diff(x^4-4\*x^3,x,2))


$$12\,\left(x-2\right)\,x$$\>$solve(diff(x^4-4\*x^3,x)=0,x)


$$\left[ x=0 , x=3 \right] $$\>fkv(0), fkv(2), fkv(3)


    0
    -16
    -27

\>plot2d("fkv(x)",-1,4.2); plot2d([0,2,3],[0,-16,-27],\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-076.png](images/TugasAplikom6Maria25030630018-076.png)

Pembahasan: titik kritis x=0 dan x=3. Di x=3 terdapat minimum
lokal (3,-27). Di x=0 turunan tidak berganti tanda sehingga bukan
ekstrem. Titik belok di x=0 dan x=2. Cekung atas pada x&lt;0 dan x&gt;2,
cekung bawah pada 0&lt;x&lt;2.


## C.5 Optimasi

Soal: kaleng silinder bervolume 1000 cm^3. Cari r dan h yang
meminimumkan luas permukaan.


\>function Skal(r) := 2\*pi\*r^2+2000/r

\>rk=(500/pi)^(1/3), hk=1000/(pi\*rk^2), Skal(rk)


    5.41926070139
    10.8385214028
    553.581044593

\>solve("4\*pi\*x-2000/x^2",5)


    5.41926070139

\>plot2d("Skal(x)",2,10,0,900); plot2d(rk,Skal(rk),\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-077.png](images/TugasAplikom6Maria25030630018-077.png)

Pembahasan: r sekitar 5.419 cm dan h sekitar 10.838 cm, jadi h=2r.
Luas minimum sekitar 553.6 cm^2.


## C.6 Laju terkait

Soal: tangga 5 m bersandar pada dinding. Kaki tangga menjauhi
dinding 0.5 m/s. Seberapa cepat ujung atas turun saat kaki 3 m?


\>yT=sqrt(25-3^2), dydt=-3/yT\*0.5


    4
    -0.375

Pembahasan: saat x=3 diperoleh y=4 dan dy/dt=-0.375 m/s
(tanda negatif berarti turun).


## C.7 Linearisasi dan diferensial

Soal: hampiri sqrt(4.1) dengan linearisasi di a=4.


\>2+0.1/4, sqrt(4.1), abs(2+0.1/4-sqrt(4.1))


    2.025
    2.02484567313
    0.000154326868341

Pembahasan: hampiran 2.025 dan nilai sebenarnya 2.024846; galat
sekitar 1.5e-4.


## C.8 Metode Newton

Soal: hampiri sqrt(2) dengan akar f(x)=x^2-2.


\>newt=iterate("x-(x^2-2)/(2\*x)",1,n=6); newt


    [1,  1.5,  1.41667,  1.41422,  1.41421,  1.41421,  1.41421]

\>sqrt(2), abs(newt[7]-sqrt(2))


    1.41421356237
    0

Pembahasan: kekonvergenan kuadratik; jumlah digit benar kira-kira
berlipat dua pada tiap iterasi.


## C.9 Aturan L'Hopital

Soal: hitung lim (x-sin x)/x^3, lim x ln x (x-&gt;0+), lim e^x/x^2.


\>$showev('limit((x-sin(x))/x^3,x,0))


$$\lim_{x\rightarrow 0}{\frac{x-\sin x}{x^3}}=\frac{1}{6}$$\>$showev('limit(x\*log(x),x,0,plus))


$$\lim_{x\downarrow 0}{x\,\log x}=0$$\>$showev('limit(exp(x)/x^2,x,inf))


$$\lim_{x\rightarrow \infty }{\frac{e^{x}}{x^2}}=\infty $$Pembahasan: hasilnya 1/6, 0, dan tak hingga. Fungsi eksponensial
tumbuh lebih cepat daripada polinom.


## C.10 Teorema Nilai Rata-rata

Soal: cari c pada [0,2] untuk f(x)=x^3.


\>cMV=2/sqrt(3), 3\*cMV^2, (2^3-0^3)/2


    1.15470053838
    4
    4

\>plot2d(["x^3","4\*x"],0,2); plot2d(cMV,cMV^3,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-081.png](images/TugasAplikom6Maria25030630018-081.png)

Pembahasan: c=1.1547 menghasilkan gradien singgung 4, yang sama
dengan gradien tali busur dari (0,0) ke (2,8).


## C.11 Pemeriksaan numerik turunan

\>hn=0.0001; (exp(1+hn)-exp(1-hn))/(2\*hn), exp(1)


    2.71828183299
    2.71828182846

Pembahasan: beda pusat memberi galat orde h^2, lebih teliti
daripada beda maju.


# D. INTEGRAL TAK TENTU

## D.1 Antiturunan dan rumus dasar

F antiturunan f jika F'=f. Semua antiturunan berbeda konstanta.


Sifat linear: integral(af+bg)=a integral f + b integral g.


*** Contoh D1 - polinom dan verifikasi


\>$integrate(6\*x^2-4\*x+7,x)


$$2\,x^3-2\,x^2+7\,x$$\>$diff(2\*x^3-2\*x^2+7\*x,x)


$$6\,x^2-4\,x+7$$Pembahasan: hasilnya 2x^3-2x^2+7x+C. Turunannya mengembalikan integran.


*** Contoh D2 - trigonometri


\>$integrate(sin(x)+3\*cos(x)-sec(x)^2,x)


$$-\tan x+3\,\sin x-\cos x$$Pembahasan: -cos x + 3 sin x - tan x + C.


*** Contoh D3 - eksponensial


\>$integrate(exp(2\*x)+3^x,x)


$$\frac{e^{2\,x}}{2}+\frac{3^{x}}{\log 3}$$Pembahasan: e^(2x)/2 + 3^x/ln 3 + C.


*** Contoh D4 - logaritma


\>$integrate(1/(2\*x+1),x)


$$\frac{\log \left(2\,x+1\right)}{2}$$\>$integrate(log(x),x)


$$x\,\log x-x$$Pembahasan: (1/2)ln|2x+1| dan x ln x - x. Maxima menuliskan log tanpa
tanda mutlak; secara umum tanda mutlak diperlukan.


*** Contoh D5 - integral rasional dan akar


\>$integrate(1/(x^2+9),x)


$$\frac{\arctan \left(\frac{x}{3}\right)}{3}$$\>$integrate(1/sqrt(4-x^2),x)


$$\arcsin \left(\frac{x}{2}\right)$$Pembahasan: (1/3)arctan(x/3) dan arcsin(x/2).


## D.2 Substitusi

*** Contoh D6
Soal: integral x sqrt(x^2+1), tan x, dan e^x/(1+e^x).


\>$integrate(x\*sqrt(x^2+1),x)


$$\frac{\left(x^2+1\right)^{\frac{3}{2}}}{3}$$\>$integrate(tan(x),x)


$$\log \sec x$$\>$integrate(exp(x)/(1+exp(x)),x)


$$\log \left(e^{x}+1\right)$$Pembahasan: (x^2+1)^(3/2)/3; -ln|cos x|; ln(1+e^x).
Substitusi masing-masing: u=x^2+1, u=cos x, u=1+e^x.


## D.3 Integral parsial

*** Contoh D7


\>$integrate(x\*cos(x),x)


$$x\,\sin x+\cos x$$\>$integrate(x^2\*exp(x),x)


$$\left(x^2-2\,x+2\right)\,e^{x}$$\>$integrate(exp(x)\*cos(x),x)


$$\frac{e^{x}\,\left(\sin x+\cos x\right)}{2}$$Pembahasan: x sin x + cos x; (x^2-2x+2)e^x; dan e^x(sin x+cos x)/2.
Untuk integral terakhir, parsial dilakukan dua kali.


## D.4 Pecahan parsial

*** Contoh D8
Soal: integral (3x+5)/((x+1)(x+2)).


\>$partfrac((3\*x+5)/((x+1)\*(x+2)),x)


$$\frac{1}{x+2}+\frac{2}{x+1}$$\>$integrate((3\*x+5)/((x+1)\*(x+2)),x)


$$\log \left(x+2\right)+2\,\log \left(x+1\right)$$Pembahasan: 2 ln|x+1| + ln|x+2| + C.


## D.5 Integral trigonometri dan substitusi trigonometri

*** Contoh D9


\>$trigreduce(sin(x)^2)


$$\frac{1-\cos \left(2\,x\right)}{2}$$\>$integrate(sin(x)^2,x)


$$\frac{x-\frac{\sin \left(2\,x\right)}{2}}{2}$$\>$integrate(cos(x)^4,x)


$$\frac{\frac{\frac{\sin \left(4\,x\right)}{2}+2\,x}{8}+\frac{\sin   \left(2\,x\right)}{2}+\frac{x}{2}}{2}$$\>$integrate(sqrt(1-x^2),x)


$$\frac{\arcsin x}{2}+\frac{x\,\sqrt{1-x^2}}{2}$$Pembahasan: sin^2 x = (1-cos 2x)/2. Integral sqrt(1-x^2) memakai
x=sin t dan hasilnya (arcsin x + x sqrt(1-x^2))/2.


## D.6 Masalah nilai awal dan kurva antiturunan

Soal: F'(x)=6x-4 dan F(1)=3.


\>$integrate(6\*x-4,x)


$$3\,x^2-4\,x$$\>plot2d(["3\*x^2-4\*x","3\*x^2-4\*x+4","3\*x^2-4\*x-3"],-1,3,color=[blue,red,green]); ...  
\>     plot2d(1,3,\>points,\>add):


![images/TugasAplikom6Maria25030630018-103.png](images/TugasAplikom6Maria25030630018-103.png)

Pembahasan: keluarga kurva sejajar vertikal; yang melalui (1,3)
adalah kurva merah F(x)=3x^2-4x+4.


## D.7 Aplikasi gerak

Soal: bola dilempar vertikal dengan v0=20 m/s dan a=-9.8 m/s^2.


\>$integrate(20-9.8\*t,t)


$$20\,t-4.9\,t^2$$\>tm=20/9.8, 20\*tm-4.9\*tm^2


    2.04081632653
    20.4081632653

\>plot2d("20\*x-4.9\*x^2",0,4.1); plot2d(tm,20\*tm-4.9\*tm^2,\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-105.png](images/TugasAplikom6Maria25030630018-105.png)

Pembahasan: puncak pada t sekitar 2.04 s dengan tinggi maksimum
sekitar 20.41 m, tercapai saat v(t)=0.


# E. INTEGRAL TENTU

## E.1 Definisi dan Teorema Dasar Kalkulus

*** Contoh E1 - polinom
Soal: integral (x^2+1) dari 0 sampai 2.


\>$showev('integrate(x^2+1,x,0,2))


$$\int_{0}^{2}{x^2+1\;dx}=\frac{14}{3}$$\>integrate("x^2+1",0,2), 14/3


    4.66666666667
    4.66666666667

Pembahasan: integral eksak 14/3 = 4.6667 dan integral numerik EMT sama.


*** Contoh E2 - trigonometri


\>$showev('integrate(cos(x),x,0,pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\cos x\;dx}=1$$\>$showev('integrate(sin(x)^2,x,0,%pi))


$$\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi}{2}$$Pembahasan: 1 dan pi/2. Luas satu busur sin^2 sama dengan setengah
luas persegi panjang 1 kali pi.


*** Contoh E3 - eksponensial dan logaritma


\>$showev('integrate(exp(x),x,0,log(2)))


$$\int_{0}^{\log 2}{e^{x}\;dx}=1$$\>$showev('integrate(1/x,x,1,%e))


$$\int_{1}^{e}{\frac{1}{x}\;dx}=1$$Pembahasan: masing-masing bernilai 1.


*** Contoh E4 - Teorema Dasar Bagian 1
Soal: untuk G(x)=integral dari 1 sampai x dari ln t dt, hitung G'(x).


\>$diff(integrate(log(t),t,1,x),x)


    Answering "Is x-1 positive, negative or zero?" with "positive"

$$\log x$$Pembahasan: G'(x)=ln x, bukti numerik bahwa turunan integral
mengembalikan integran.


## E.2 Jumlah Riemann dan integrasi numerik

Soal: hampiri integral x^2 dari 0 sampai 2 dengan n=8.


\>aR=0; bR=2; nR=8; hR=(bR-aR)/nR; xR=aR+hR\*(0:nR);

\>kiriR=hR\*sum(xR[1:nR]^2)


    2.1875

\>kananR=hR\*sum(xR[2:nR+1]^2)


    3.1875

\>tengahR=hR\*sum(((xR[1:nR]+xR[2:nR+1])/2)^2)


    2.65625

\>trapR=(kiriR+kananR)/2


    2.6875

\>kiriR, kananR, tengahR, trapR, 8/3


    2.1875
    3.1875
    2.65625
    2.6875
    2.66666666667

\>plot2d("x^2",0,2); plot2d(xR[1:nR]+hR/2,xR[1:nR]^2,\>bar,\>add):


![images/TugasAplikom6Maria25030630018-112.png](images/TugasAplikom6Maria25030630018-112.png)

Pembahasan: L=2.1875 (kurang), R=3.1875 (lebih), titik tengah 2.6563
dan trapesium 2.6875 lebih dekat ke nilai eksak 8/3 = 2.6667.
Karena fungsi naik dan cembung, trapesium melebihi nilai eksak.


## E.3 Luas daerah antara dua kurva

Soal 1: antara y=sqrt(x) dan y=x^2.


\>$solve(sqrt(x)=x^2,x)


$$\left[ x=-x^{\frac{1}{4}} , x=x^{\frac{1}{4}} \right] $$\>$showev('integrate(sqrt(x)-x^2,x,0,1))


$$\int_{0}^{1}{\sqrt{x}-x^2\;dx}=\frac{1}{3}$$\>plot2d(["sqrt(x)","x^2"],0,1.2,color=[blue,red]):


![images/TugasAplikom6Maria25030630018-115.png](images/TugasAplikom6Maria25030630018-115.png)

Pembahasan: titik potong x=0 dan x=1, luas 1/3.
Soal 2: antara y=x dan y=x^3 pada [-1,1].


\>2\*integrate("x-x^3",0,1)


    0.5

Pembahasan: simetri titik asal sehingga luas total 2*(1/4)=1/2.


## E.4 Volume benda putar

Soal 1 (cakram): y=x^2, 0&lt;=x&lt;=1, diputar mengelilingi sumbu x.


\>$showev('%pi\*integrate(x^4,x,0,1))


$$\frac{\pi}{5}=\frac{\pi}{5}$$Pembahasan: pi/5.
Soal 2 (cincin): daerah antara y=x dan y=x^2, diputar mengelilingi sumbu x.


\>$showev('%pi\*integrate(x^2-x^4,x,0,1))


$$\frac{2\,\pi}{15}=\frac{2\,\pi}{15}$$Pembahasan: 2*pi/15.
Soal 3 (kulit tabung): y=x^2, 0&lt;=x&lt;=1, diputar mengelilingi sumbu y.


\>$showev('2\*%pi\*integrate(x\*x^2,x,0,1))


$$\frac{\pi}{2}=\frac{\pi}{2}$$Pembahasan: pi/2.


## E.5 Panjang busur

Soal: y=(2/3)x^(3/2), 0&lt;=x&lt;=3. Di sini y'=sqrt(x).


\>$showev('integrate(sqrt(1+x),x,0,3))


$$\int_{0}^{3}{\sqrt{x+1}\;dx}=\frac{14}{3}$$\>integrate("sqrt(1+x)",0,3), 14/3


    4.66666666667
    4.66666666667

Pembahasan: panjang kurva 14/3 = 4.6667.


## E.6 Nilai rata-rata

\>$showev('integrate(sin(x),x,0,%pi)/%pi)


$$\frac{\int_{0}^{\pi}{\sin x\;dx}}{\pi}=\frac{2}{\pi}$$\>2/pi


    0.636619772368

Pembahasan: nilai rata-rata sin x pada [0,pi] adalah 2/pi = 0.6366.


## E.7 Aplikasi fisika: usaha pegas

Soal: pegas k=200 N/m diregangkan dari 0.1 m ke 0.3 m.


\>$showev('integrate(200\*x,x,0.1,0.3))


$$200\,\int_{0.1}^{0.3}{x\;dx}=8$$Pembahasan: usaha 8 joule.


## E.8 Integral tak wajar

\>$showev('integrate(1/x^2,x,1,inf))


$$\int_{1}^{\infty }{\frac{1}{x^2}\;dx}=1$$\>$showev('integrate(1/sqrt(x),x,0,1))


$$\int_{0}^{1}{\frac{1}{\sqrt{x}}\;dx}=2$$\>$showev('integrate(exp(-2\*x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- 2\,x }\;dx}=\frac{1}{2}$$\>$limit(integrate(1/x,x,1,b),b,inf)


    Answering "Is b-1 positive, negative or zero?" with "positive"

$$\infty $$Pembahasan: 1, 2, dan 1/2 konvergen. Integral 1/x dari 1 sampai
tak hingga divergen (logaritma menuju tak hingga).


## E.9 Sifat integral tentu

\>$showev('integrate(x^3\*cos(x),x,-2,2))


$$\int_{-2}^{2}{x^3\,\cos x\;dx}=0$$\>$showev('integrate(x^2,x,-2,2))


$$\int_{-2}^{2}{x^2\;dx}=\frac{16}{3}$$\>2\*integrate("x^2",0,2)


    5.33333333333

Pembahasan: integran ganjil menghasilkan 0, integran genap sama
dengan dua kali integral dari 0.


## E.10 Integral tanpa antiturunan elementer

Soal: integral exp(-x^2) dari 0 sampai 1.


\>integrate("exp(-x^2)",0,1)


    0.746824132812

\>$showev('integrate(exp(-x^2),x,0,1))


$$\int_{0}^{1}{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(1  \right)}{2}$$\>plot2d("exp(-x^2)",-3,3):


![images/TugasAplikom6Maria25030630018-129.png](images/TugasAplikom6Maria25030630018-129.png)

Pembahasan: nilai sekitar 0.746824 (fungsi galat). Kurva berbentuk
lonceng Gauss.


# F. BARISAN DAN DERET

## F.1 Barisan dan limitnya

Barisan konvergen jika limit a_n ada dan berhingga. Barisan monoton
dan terbatas pasti konvergen.


*** Contoh F1
Soal: a_n=(2n+1)/(n+3).


\>nF=1:30; aF=(2\*nF+1)/(nF+3);

\>aF[[10,20,30]]


    [1.61538,  1.78261,  1.84848]

\>$showev('limit((2\*n+1)/(n+3),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{2\,n+1}{n+3}}=2$$\>plot2d(nF,aF,\>points); plot2d("2",\>add,color=red):


![images/TugasAplikom6Maria25030630018-131.png](images/TugasAplikom6Maria25030630018-131.png)

Pembahasan: barisan naik menuju 2 (garis merah).


*** Contoh F2
Soal: limit n sin(1/n), n^(1/n), dan (1+1/n)^n.


\>$showev('limit(n\*sin(1/n),n,inf))


$$\lim_{n\rightarrow \infty }{\sin \left(\frac{1}{n}\right)\,n}=1$$\>$showev('limit(n^(1/n),n,inf))


$$\lim_{n\rightarrow \infty }{n^{\frac{1}{n}}}=1$$\>$showev('limit((1+1/n)^n,n,inf))


$$\lim_{n\rightarrow \infty }{\left(\frac{1}{n}+1\right)^{n}}=e$$Pembahasan: 1, 1, dan e.


*** Contoh F3 - barisan rekursif monoton terbatas
Soal: a_1=sqrt(2), a_(n+1)=sqrt(2+a_n).


\>rekF=iterate("sqrt(2+x)",sqrt(2),n=12); rekF


    [1.41421,  1.84776,  1.96157,  1.99037,  1.99759,  1.9994,  1.99985,
    1.99996,  1.99999,  2,  2,  2,  2]

\>plot2d(0:12,rekF,\>points); plot2d("2",\>add,color=red):


![images/TugasAplikom6Maria25030630018-135.png](images/TugasAplikom6Maria25030630018-135.png)

Pembahasan: barisan naik dan terbatas atas oleh 2, konvergen ke 2.


## F.2 Rumus deret berhingga

\>$factor(ev(sum(k,k,1,n),simpsum))


$$\frac{n\,\left(n+1\right)}{2}$$\>$factor(ev(sum(k^2,k,1,n),simpsum))


$$\frac{n\,\left(n+1\right)\,\left(2\,n+1\right)}{6}$$\>$factor(ev(sum(k^3,k,1,n),simpsum))


$$\frac{n^2\,\left(n+1\right)^2}{4}$$\>kF=1:10; sum(kF), sum(kF^2), sum(kF^3)


    55
    385
    3025

Pembahasan: untuk n=10 diperoleh 55, 385, dan 3025 (=55^2).


*** Contoh F4 - aritmetika
Soal: suku pertama 5 dan beda 3. Hitung jumlah 10 suku pertama.


\>$factor(ev(sum(5+3\*(k-1),k,1,n),simpsum))


$$\frac{n\,\left(3\,n+7\right)}{2}$$\>sum(5+3\*(0:9))


    185

Pembahasan: S_10=185.


*** Contoh F5 - geometri
Soal: suku pertama 3 dan rasio 2. Hitung jumlah 8 suku.


\>sum(3\*2^(0:7))


    765

\>$ev(sum(3\*2^k,k,0,7),simpsum)


$$765$$Pembahasan: 765.


## F.3 Deret tak hingga

Deret konvergen jika barisan jumlah parsial S_n konvergen.


*** Contoh F6 - deret geometri
Soal: 6-2+2/3-... dan 0.333... = jumlah 3/10^k.


\>$ev(sum(6\*(-1/3)^k,k,0,inf),simpsum)


$$\frac{9}{2}$$\>$ev(sum(3/10^k,k,1,inf),simpsum)


$$\frac{1}{3}$$\>sum(6\*(-1/3)^(0:60))


    4.5

Pembahasan: 9/2 = 4.5 dan 1/3.


*** Contoh F7 - deret teleskopik
Soal: jumlah 1/(k(k+2)).


\>$partfrac(1/(k\*(k+2)),k)


$$\frac{1}{2\,k}-\frac{1}{2\,\left(k+2\right)}$$\>kT=1:2000; sum(1/(kT\*(kT+2)))


    0.749500374688

Pembahasan: jumlah parsial mendekati 0.75.


*** Contoh F8 - deret-p


\>kp=1:10000; sum(1/kp^2), pi^2/6


    1.64483407185
    1.64493406685

\>sum(1/kp), log(10000)+0.5772


    9.78760603604
    9.78754037198

\>plot2d(1:200,cumsum(1/(1:200)^2),\>points); plot2d("pi^2/6",\>add,color=red):


![images/TugasAplikom6Maria25030630018-144.png](images/TugasAplikom6Maria25030630018-144.png)

Pembahasan: deret p=2 menuju pi^2/6 = 1.6449. Deret harmonik
(p=1) divergen walaupun tumbuh lambat seperti ln n.


*** Contoh F9 - uji rasio dan uji akar


Soal: sum k/2^k, sum 2^k/k, sum 3^k/k!.


\>$showev('limit(((k+1)/2^(k+1))/(k/2^k),k,inf))


$$\frac{\lim_{k\rightarrow \infty }{\frac{k+1}{k}}}{2}=\frac{1}{2}$$\>$showev('limit((2^(k+1)/(k+1))/(2^k/k),k,inf))


$$2\,\left(\lim_{k\rightarrow \infty }{\frac{k}{k+1}}\right)=2$$\>$showev('limit((3/(k+1)),k,inf))


$$3\,\left(\lim_{k\rightarrow \infty }{\frac{1}{k+1}}\right)=0$$\>$showev('limit((k/(2\*k+1)),k,inf))


$$\lim_{k\rightarrow \infty }{\frac{k}{2\,k+1}}=\frac{1}{2}$$\>kr=1:60; sum(kr/2^kr)


    2

Pembahasan: rasio 1/2 sehingga sum k/2^k konvergen (jumlah 2);
rasio 2 sehingga sum 2^k/k divergen; rasio 3/(k+1) menuju 0 sehingga
sum 3^k/k! konvergen. Akar ke-k dari (k/(2k+1))^k menuju 1/2 (konvergen).


*** Contoh F10 - deret berselang-seling


\>ka=1:2000; sum((-1)^(ka+1)/ka), log(2)


    0.69289724306
    0.69314718056

\>sum((-1)^(ka+1)/ka^2), pi^2/12


    0.822466908487
    0.822467033424

\>plot2d(1:60,cumsum((-1)^(1:60+1)/(1:60)),\>points); plot2d("log(2)",\>add,color=red):


    Cannot combine a 1x61 and a 1x60 matrix for /!
    Error in:
    plot2d(1:60,cumsum((-1)^(1:60+1)/(1:60)),&gt;points); plot2d("log ...
                                           ^

Pembahasan: jumlah parsial berayun mengelilingi nilai limit. Deret
pertama konvergen bersyarat (deret harmonik divergen), kedua konvergen
mutlak.


## F.4 Deret pangkat dan jari-jari kekonvergenan

\>$showev('limit(abs((1/(k\*3^k))/(1/((k+1)\*3^(k+1)))),k,inf))


$$3\,\left(\lim_{k\rightarrow \infty }{\frac{\left| k+1\right| }{  \left| k\right| }}\right)=3$$Pembahasan: untuk sum x^k/(k 3^k) jari-jari R=3. Deret e^x
(koefisien 1/k!) memiliki R tak hingga, sedangkan sum k! x^k memiliki R=0.


## F.5 Deret Taylor dan Maclaurin

*** Contoh F11 - cos x dan ln(1+x)


\>$taylor(cos(x),x,0,6)


$$-\frac{x^6}{720}+\frac{x^4}{24}-\frac{x^2}{2}+1$$\>$taylor(log(1+x),x,0,5)


$$\frac{x^5}{5}-\frac{x^4}{4}+\frac{x^3}{3}-\frac{x^2}{2}+x$$\>$taylor(sqrt(1+x),x,0,3)


$$\frac{x^3}{16}-\frac{x^2}{8}+\frac{x}{2}+1$$\>$taylor(1/(1-x),x,0,5)


$$x^5+x^4+x^3+x^2+x+1$$\>function T2c(x) := 1-x^2/2

\>function T4c(x) := 1-x^2/2+x^4/24

\>function T6c(x) := 1-x^2/2+x^4/24-x^6/720

\>plot2d(["cos(x)","T2c(x)","T4c(x)","T6c(x)"],-5,5,-2,2,color=[black,red,blue,green]):


![images/TugasAplikom6Maria25030630018-154.png](images/TugasAplikom6Maria25030630018-154.png)

Pembahasan: makin tinggi orde makin lebar interval yang dihampiri
dengan baik di sekitar pusat 0.


*** Contoh F12 - galat hampiran


\>cos(0.8), T2c(0.8), T4c(0.8), T6c(0.8)


    0.696706709347
    0.68
    0.697066666667
    0.696702577778

\>abs(cos(0.8)-T2c(0.8)), abs(cos(0.8)-T4c(0.8)), abs(cos(0.8)-T6c(0.8))


    0.0167067093472
    0.000359957319501
    4.13156938761e-06

Pembahasan: galat mengecil cepat ketika orde dinaikkan.


## F.6 Aplikasi deret

*** Contoh F13 - hampiran pi


\>kL=0:999; 4\*sum((-1)^kL/(2\*kL+1)), pi


    3.14059265384
    3.14159265359

Pembahasan: seribu suku memberi 3.1406, galat sekitar 1/1000.


*** Contoh F14 - bola pantul
Soal: bola dijatuhkan dari 10 m dan memantul 3/4 tinggi sebelumnya.
Hitung total jarak lintasan.


\>10+2\*10\*(3/4)/(1-3/4)


    70

\>10+2\*10\*sum((3/4)^(1:200))


    70

Pembahasan: total jarak 70 m.


*** Contoh F15 - barisan Fibonacci


\>fibF=sequence("x[n-1]+x[n-2]",[1,1],14); fibF


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377]

\>fibF[14]/fibF[13], (1+sqrt(5))/2


    1.61802575107
    1.61803398875

Pembahasan: rasio suku berurutan menuju rasio emas 1.618....


# G. FUNGSI MULTIVARIABEL

## G.1 Fungsi dua variabel dan grafiknya

z=f(x,y) memetakan titik (x,y) pada bidang ke satu bilangan real.
Kurva level f(x,y)=c menunjukkan potongan horizontal permukaan.


*** Contoh G1 - paraboloid


\>function paraG(x,y) := x^2+y^2

\>paraG(0,0), paraG(1,2), paraG(-3,1)


    0
    5
    10

\>plot3d("x^2+y^2",r=2,\>hue,\>contour):


![images/TugasAplikom6Maria25030630018-155.png](images/TugasAplikom6Maria25030630018-155.png)

*** Contoh G2 - permukaan pelana


\>function pelG(x,y) := x\*y

\>pelG(1,1), pelG(-1,1), pelG(2,-3)


    1
    -1
    -6

\>plot3d("x\*y",r=2,\>hue,\>contour):


![images/TugasAplikom6Maria25030630018-156.png](images/TugasAplikom6Maria25030630018-156.png)

*** Contoh G3 - lonceng Gauss dua variabel


\>function gaG(x,y) := exp(-(x^2+y^2))

\>gaG(0,0), gaG(1,0), gaG(1,1)


    1
    0.367879441171
    0.135335283237

\>plot3d("exp(-(x^2+y^2))",r=2,\>hue,\>contour):


![images/TugasAplikom6Maria25030630018-157.png](images/TugasAplikom6Maria25030630018-157.png)

*** Contoh G4 - belahan bola


\>function bolG(x,y) := sqrt(4-x^2-y^2)

\>bolG(0,0), bolG(1,1), bolG(0,2)


    2
    1.41421356237
    0

\>plot3d("sqrt(4-x^2-y^2)",r=1.4,\>hue):


![images/TugasAplikom6Maria25030630018-158.png](images/TugasAplikom6Maria25030630018-158.png)

Pembahasan: domain adalah cakram jari-jari 2; grafik berupa
belahan bola atas.


*** Contoh G5 - kotak telur


\>plot3d("sin(x)\*cos(y)",a=-pi,b=pi,c=-pi,d=pi,\>hue,\>contour):


![images/TugasAplikom6Maria25030630018-159.png](images/TugasAplikom6Maria25030630018-159.png)

Pembahasan: ekstrem lokal berselang-seling pada pola kisi.


## G.2 Limit dua variabel

Limit harus sama untuk semua lintasan yang menuju titik.
Soal 1: xy/(x^2+y^2) di (0,0) sepanjang y=mx.


\>function lintG(m) := m/(1+m^2)

\>lintG([0,1,2,-1])


    [0,  0.5,  0.4,  -0.5]

Pembahasan: nilai bergantung pada m (0, 0.5, 0.4, -0.5) sehingga
limit tidak ada.
Soal 2: x^2 y/(x^2+y^2) di (0,0).


\>xG=0.001\*(1:3); xG^2\*xG/(xG^2+xG^2)


    [0.0005,  0.001,  0.0015]

Pembahasan: sepanjang y=x nilai x/2 menuju 0; batas |y| memastikan
limitnya 0 untuk semua lintasan.


## G.3 Turunan parsial, gradien, turunan berarah

*** Contoh G6
Soal: f(x,y)=x e^(xy). Hitung f_x, f_y, dan turunan campuran.


\>$diff(x\*exp(x\*y),x)


$$x\,y\,e^{x\,y}+e^{x\,y}$$\>$diff(x\*exp(x\*y),y)


$$x^2\,e^{x\,y}$$\>$diff(diff(x\*exp(x\*y),x),y)


$$x^2\,y\,e^{x\,y}+2\,x\,e^{x\,y}$$\>$diff(diff(x\*exp(x\*y),y),x)


$$x^2\,y\,e^{x\,y}+2\,x\,e^{x\,y}$$Pembahasan: f_x=e^(xy)(1+xy), f_y=x^2 e^(xy), dan f_xy=f_yx=e^(xy)(2x+x^2y)
(teorema Clairaut).
Gradien di (1,0) adalah (1,1). Turunan berarah ke u=(3,4)/5:


\>gradG=[1,1]; uG=[3,4]/5; sum(gradG\*uG)


    1.4

Pembahasan: D_u f(1,0)=7/5=1.4.


*** Contoh G7 - aturan rantai
Soal: z=x^2 y, x=cos t, y=sin t. Hitung dz/dt di t=pi/4.


\>$diff(cos(t)^2\*sin(t),t)


$$\cos ^3t-2\,\cos t\,\sin ^2t$$\>-sqrt(2)/4, -2\*cos(pi/4)\*sin(pi/4)\*sin(pi/4)+cos(pi/4)^3


    -0.353553390593
    -0.353553390593

Pembahasan: dz/dt = -sqrt(2)/4 = -0.3536 di t=pi/4.


## G.4 Bidang singgung dan hampiran linear

Soal: f(x,y)=sqrt(x^2+y^2) di (3,4).


\>function rG(x,y) := sqrt(x^2+y^2)

\>rG(3,4), 3/rG(3,4), 4/rG(3,4)


    5
    0.6
    0.8

\>5+0.6\*(3.1-3)+0.8\*(3.9-4), rG(3.1,3.9)


    4.98
    4.98196748283

Pembahasan: hampiran linear 4.98, nilai sebenarnya 4.98197.


## G.5 Nilai ekstrem

Soal: f(x,y)=x^3+y^3-3xy.


\>$solve([3\*x^2-3\*y=0,3\*y^2-3\*x=0],[x,y])


$$\left[ \left[ x=\frac{-\sqrt{3}\,i-1}{2} , y=\frac{\sqrt{3}\,i-1}{2  } \right]  , \left[ x=\frac{\sqrt{3}\,i-1}{2} , y=\frac{-\sqrt{3}\,i  -1}{2} \right]  , \left[ x=1 , y=1 \right]  , \left[ x=0 , y=0   \right]  \right] $$\>function eksG(x,y) := x^3+y^3-3\*x\*y

\>eksG(0,0), eksG(1,1)


    0
    -1

\>plot3d("x^3+y^3-3\*x\*y",a=-1.5,b=1.5,c=-1.5,d=1.5,\>hue,\>contour):


![images/TugasAplikom6Maria25030630018-166.png](images/TugasAplikom6Maria25030630018-166.png)

Pembahasan: Di (0,0) D=-9&lt;0 sehingga titik pelana. Di (1,1) D=27&gt;0
dan f_xx=6&gt;0 sehingga minimum lokal dengan nilai -1. Solusi kompleks
dari Maxima diabaikan karena hanya titik real yang relevan.


## G.6 Pengali Lagrange

Soal: maksimumkan xy dengan syarat x+y=10.


\>$solve([y-l,x-l,x+y-10],[x,y,l])


$$\left[ \left[ x=5 , y=5 , l=5 \right]  \right] $$\>5\*5


    25

Pembahasan: x=y=5 dan hasil kali maksimum 25.
Soal: minimumkan x^2+y^2 dengan syarat x+y=2.


\>$solve([2\*x-l,2\*y-l,x+y-2],[x,y,l])


$$\left[ \left[ x=1 , y=1 , l=2 \right]  \right] $$Pembahasan: titik (1,1) dengan nilai minimum 2.


## G.7 Integral lipat dua

*** Contoh G8 - persegi panjang


\>$showev('integrate(integrate(3\*x^2\*y,y,0,2),x,0,1))


$$6\,\int_{0}^{1}{x^2\;dx}=2$$Pembahasan: integral dalam 6x^2, integral luar 2.


*** Contoh G9 - daerah di antara y=x^2 dan y=x


\>$showev('integrate(integrate(x\*y,y,x^2,x),x,0,1))


$$\int_{0}^{1}{x\,\left(\frac{x^2}{2}-\frac{x^4}{2}\right)\;dx}=  \frac{1}{24}$$\>$showev('integrate(integrate(x\*y,x,y,sqrt(y)),y,0,1))


$$\int_{0}^{1}{y\,\left(\frac{y}{2}-\frac{y^2}{2}\right)\;dy}=\frac{1  }{24}$$\>1/24


    0.0416666666667

Pembahasan: kedua urutan integrasi menghasilkan 1/24 (teorema Fubini).


*** Contoh G10 - koordinat polar


\>$showev('integrate(integrate(exp(-r^2)\*r,r,0,2),t,0,2\*%pi))


$$2\,\left(\frac{1}{2}-\frac{e^ {- 4 }}{2}\right)\,\pi=2\,\left(  \frac{1}{2}-\frac{e^ {- 4 }}{2}\right)\,\pi$$\>pi\*(1-exp(-4))


    3.08405237701

Pembahasan: 3.0841; faktor r dari Jacobian wajib dituliskan.


*** Contoh G11 - volume di bawah paraboloid


\>$showev('integrate(integrate((4-r^2)\*r,r,0,2),t,0,2\*%pi))


$$8\,\pi=8\,\pi$$\>8\*pi


    25.1327412287

Pembahasan: volume benda di bawah z=4-x^2-y^2 dan di atas bidang xy
adalah 8 pi = 25.13.


*** Contoh G12 - jumlah Riemann ganda numerik
Soal: hampiri integral x^2+y^2 pada [0,1]x[0,1].


\>ngm=200; mid=((1:ngm)-0.5)/ngm; sum(mid'^2+mid^2)/ngm^2


    Real 200 x 1 matrix
    
       0.00166669 
       0.00166694 
       0.00166744 
       0.00166819 
       0.00166919 
       0.00167044 
       0.00167194 
       0.00167369 
       0.00167569 
       0.00167794 
       0.00168044 
       0.00168319 
       0.00168619 
       0.00168944 
       0.00169294 
       0.00169669 
       0.00170069 
       0.00170494 
       0.00170944 
       0.00171419 
        ...

Pembahasan: hasil mendekati 2/3, nilai eksaknya. Nilai rata-rata
fungsi pada persegi satuan juga 2/3 karena luas daerah 1.


## G.8 Integral lipat tiga

\>$showev('integrate(integrate(integrate(1,z,0,1-x-y),y,0,1-x),x,0,1))


$$\frac{\int_{0}^{1}{x^2-2\,x+1\;dx}}{2}=\frac{1}{6}$$Volume bola jari-jari 2 dengan koordinat bola:


\>$showev('integrate(integrate(integrate(rho^2\*sin(phi),rho,0,2),phi,0,%pi),t,0,2\*%pi))


$$\frac{32\,\pi}{3}=\frac{32\,\pi}{3}$$\>4\*pi\*2^3/3


    33.5103216383

Pembahasan: volume tetrahedron 1/6 dan volume bola 32 pi/3 = 33.51.


# H. PENGAYAAN

## H.1 Kurva parametrik

Soal: elips x=3cos t, y=2sin t. Hitung luasnya.


\>$showev('integrate(1/2\*(3\*cos(t)\*diff(2\*sin(t),t)-2\*sin(t)\*diff(3\*cos(t),t)),t,0,2\*%pi))


$$\frac{\int_{0}^{2\,\pi}{6\,\sin ^2t+6\,\cos ^2t\;dt}}{2}=6\,\pi$$\>tE=linspace(0,2\*pi,300); plot2d(3\*cos(tE),2\*sin(tE),square=1):


![images/TugasAplikom6Maria25030630018-177.png](images/TugasAplikom6Maria25030630018-177.png)

Pembahasan: luas 6 pi sama dengan pi*a*b.


## H.2 Kurva kutub

Soal: kardioid r=1+cos(theta). Hitung luas dan panjang.


\>$showev('1/2\*integrate((1+cos(t))^2,t,0,2\*%pi))


$$\frac{3\,\pi}{2}=\frac{3\,\pi}{2}$$\>integrate("sqrt((1+cos(x))^2+sin(x)^2)",0,2\*pi)


    8

\>tk=linspace(0,2\*pi,400); rk2=1+cos(tk); plot2d(rk2\*cos(tk),rk2\*sin(tk),square=1):


![images/TugasAplikom6Maria25030630018-179.png](images/TugasAplikom6Maria25030630018-179.png)

Pembahasan: luas 3 pi/2 = 4.712 dan panjang 8.


## H.3 Kelengkungan kurva

Soal: kurvatur y=sin x di x=pi/2 dan y=x^3 di x=1.


\>$diff(sin(x),x,2)


$$-\sin x$$\>function kapG(y1,y2) := abs(y2)/(1+y1^2)^(3/2)

\>kapG(0,-1), kapG(3,6)


    1
    0.18973665961

Pembahasan: kurvatur 1 (jari-jari lengkung 1) dan 0.1897 untuk
y=x^3 di x=1. Kurvatur lingkaran jari-jari r adalah 1/r.


## H.4 Persamaan diferensial sederhana

Soal: pertumbuhan dy/dx=2y dan dy/dx=xy.


\>$ode2('diff(y,x)=2\*y,y,x)


$$y={\it \%c}\,e^{2\,x}$$\>$ode2('diff(y,x)=x\*y,y,x)


$$y={\it \%c}\,e^{\frac{x^2}{2}}$$Metode Euler untuk dy/dx=y, y(0)=1, h=0.1:


\>yE=zeros(1,11); yE[1]=1; for i=1 to 10; yE[i+1]=yE[i]+0.1\*yE[i]; end;

\>yE[11], exp(1)


    2.5937424601
    2.71828182846

\>plot2d(0:0.1:1,yE,\>points); plot2d("exp(x)",0,1,\>add,color=red):


![images/TugasAplikom6Maria25030630018-183.png](images/TugasAplikom6Maria25030630018-183.png)

Pembahasan: Euler memberi 2.5937 sedangkan solusi eksak e=2.7183.
Galat mengecil bila h diperkecil.


# I. SOAL LATIHAN TERPADU BERGAYA BUKU KALKULUS

Soal dirancang sebagai latihan baku (jenis soal pada buku Kalkulus
Purcell, Stewart, dan Thomas), bukan kutipan langsung dari buku.


*** Latihan 1 - limit
Soal: hitung lim(x-&gt;0)(e^x-1-x)/x^2.


\>$showev('limit((exp(x)-1-x)/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{e^{x}-x-1}{x^2}}=\frac{1}{2}$$Pembahasan: dengan deret e^x = 1+x+x^2/2+..., hasilnya 1/2.


*** Latihan 2 - turunan
Soal: turunkan y=ln(x+sqrt(x^2+1)).


\>$ratsimp(diff(log(x+sqrt(x^2+1)),x))


$$\frac{\sqrt{x^2+1}+x}{x\,\sqrt{x^2+1}+x^2+1}$$Pembahasan: turunan tersebut adalah 1/sqrt(x^2+1).


*** Latihan 3 - optimasi
Soal: titik pada kurva y=x^2 yang terdekat ke (0,1.5).


\>function d2L(x) := x^2+(x^2-1.5)^2

\>$solve(diff(x^2+(x^2-1.5)^2,x)=0,x)


$$\left[ x=-1 , x=1 , x=0 \right] $$\>plot2d("d2L(x)",-2,2); plot2d([-1,1],d2L([-1,1]),\>points,\>add,color=red):


![images/TugasAplikom6Maria25030630018-187.png](images/TugasAplikom6Maria25030630018-187.png)

Pembahasan: x=0 maksimum lokal (d^2=2.25), sedangkan x=+/-1
meminimumkan jarak dengan d^2=1.25, jadi d=1.118.


*** Latihan 4 - integral parsial
Soal: integral x^2 ln x dx.


\>$integrate(x^2\*log(x),x)


$$\frac{x^3\,\log x}{3}-\frac{x^3}{9}$$Pembahasan: (x^3/3)ln x - x^3/9 + C.


*** Latihan 5 - integral tentu
Soal: integral dari 0 sampai 1 dari x/(1+x^2).


\>$showev('integrate(x/(1+x^2),x,0,1))


$$\int_{0}^{1}{\frac{x}{x^2+1}\;dx}=\frac{\log 2}{2}$$\>log(2)/2


    0.34657359028

Pembahasan: (1/2) ln 2 = 0.3466.


*** Latihan 6 - luas
Soal: luas daerah di antara y=sin x dan y=cos x dari x=pi/4 sampai 5pi/4.


\>$showev('integrate(sin(x)-cos(x),x,%pi/4,5\*%pi/4))


$$\int_{\frac{\pi}{4}}^{\frac{5\,\pi}{4}}{\sin x-\cos x\;dx}=2^{  \frac{3}{2}}$$\>2\*sqrt(2)


    2.82842712475

Pembahasan: 2 sqrt 2 = 2.828.


*** Latihan 7 - volume
Soal: putar daerah di bawah y=sin x, 0&lt;=x&lt;=pi, mengelilingi sumbu x.


\>$showev('%pi\*integrate(sin(x)^2,x,0,%pi))


$$\frac{\pi^2}{2}=\frac{\pi^2}{2}$$\>pi^2/2


    4.93480220054

Pembahasan: pi^2/2 = 4.935.


*** Latihan 8 - deret
Soal: jumlah sum 1/(4k^2-1), k=1..inf.


\>$partfrac(1/(4\*k^2-1),k)


$$\frac{1}{2\,\left(2\,k-1\right)}-\frac{1}{2\,\left(2\,k+1\right)}$$\>sum(1/(4\*(1:5000)^2-1))


    0.499950004999

Pembahasan: jumlah parsial menuju 0.5.


*** Latihan 9 - deret Taylor
Soal: hampiri integral exp(-x^2) dari 0 sampai 1 dengan deret.


\>1-1/3+1/10-1/42, integrate("exp(-x^2)",0,1)


    0.742857142857
    0.746824132812

Pembahasan: empat suku memberi 0.7429, dekat dengan 0.7468.


*** Latihan 10 - turunan parsial
Soal: tunjukkan z=ln(x^2+y^2) memenuhi persamaan Laplace.


\>$ratsimp(diff(log(x^2+y^2),x,2)+diff(log(x^2+y^2),y,2))


$$0$$Pembahasan: jumlahnya 0, jadi z fungsi harmonik.


*** Latihan 11 - integral lipat
Soal: massa lempeng cakram x^2+y^2&lt;=1 berkepadatan rho=1+x^2+y^2.


\>$showev('integrate(integrate((1+r^2)\*r,r,0,1),t,0,2\*%pi))


$$\frac{3\,\pi}{2}=\frac{3\,\pi}{2}$$\>3\*pi/2


    4.71238898038

Pembahasan: massa 3 pi/2 = 4.712.


*** Latihan 12 - Lagrange
Soal: nilai maksimum x+2y pada lingkaran x^2+y^2=5.


\>$solve([1-2\*l\*x,2-2\*l\*y,x^2+y^2-5],[x,y,l])


$$\left[ \left[ x=-1 , y=-2 , l=-\frac{1}{2} \right]  , \left[ x=1 ,   y=2 , l=\frac{1}{2} \right]  \right] $$Pembahasan: titik (1,2) memberi nilai 5 (maksimum), titik (-1,-2)
memberi -5 (minimum).


# J. RANGKUMAN RUMUS DAN PEMERIKSAAN SILANG

## J.1 Rumus kunci



Limit: sin x / x -&gt; 1, (1+1/x)^x -&gt; e, (e^x-1)/x -&gt; 1.


Turunan: (x^n)'=nx^(n-1), (sin x)'=cos x, (e^x)'=e^x, (ln x)'=1/x.


Integral: integral x^n = x^(n+1)/(n+1), integral 1/x = ln|x|.


Deret: geometri a/(1-r), p-deret konvergen jika p&gt;1.


Ganda: dA = r dr dtheta (polar), dV = rho^2 sin(phi) drho dphi dtheta.


## J.2 Pemeriksaan silang

\>$limit((x^2-4)/(x-2),x,2)


$$4$$\>$diff(x^3-3\*x,x)


$$3\,x^2-3$$\>$integrate(3\*x^2-4\*x+5,x)


$$x^3-2\,x^2+5\,x$$\>$integrate(sin(x),x,0,%pi)


$$2$$\>$integrate(integrate(x+y,y,0,1),x,0,2)


$$3$$Pembahasan: kelima hasil: 4, 3x^2-3, x^3-2x^2+5x+C, 2, dan 3.


# K. REFERENSI

1. EMT4Kalkulus (bahan kuliah kalkulus dengan EMT).
2. R. Grothmann, Euler Math Toolbox, euler-math-toolbox.de.
3. Purcell, Varberg, Rigdon, Kalkulus.
4. Stewart, Calculus.
5. Thomas, Calculus.
*** SELESAI ***


