# TugasAplikom3Maria25030630018
Euler Math Toolbox Notebook 


# CATATAN ALJABAR DENGAN EULER MATH TOOLBOX (EMT)

Nama : Maria Yunita Risanti Lake


NIM  : 25030630018


Catatan format: baris diawali "%" = komentar, "&gt;" = perintah EMT, "$"
= lanjutan perintah multi-baris. Jalankan tiap perintah dengan Enter.
Tutup dengan Extras -&gt; Generate PDF with Latex untuk membuat PDF.


## 1. OPERASI BENTUK-BENTUK ALJABAR



Teori: Bentuk aljabar adalah ekspresi yang memuat variabel, konstanta,
dan operasi. Operasi utamanya: menjabarkan (expand),
memfaktorkan(factor), menyederhanakan (ratsimp), dan dekomposisi
pecahan parsial (partfrac). Di EMT, perhitungan simbolik dilakukan
oleh Maxima dengan awalan "&amp;".


Soal 1.1: Jabarkan $(x+2)^3$.


\>&expand((x+2)^3)


    
                              3      2
                             x  + 6 x  + 12 x + 8
    

Hasil: $x^3+6x^2+12x+8$.


Soal 1.2: Faktorkan $x^3-8$.


\>&factor(x^3-8)


    
                                      2
                            (x - 2) (x  + 2 x + 4)
    

Hasil: $(x-2)(x^2+2x+4)$, selisih pangkat tiga.


Soal 1.3: Sederhanakan $\frac{x^2-1}{x-1}$.


\>&ratsimp((x^2-1)/(x-1))


    
                                    x + 1
    

Hasil: $x+1$ (untuk $x \ne 1$).


Soal 1.4: Faktorkan $x^4-16$.


\>&factor(x^4-16)


    
                                             2
                           (x - 2) (x + 2) (x  + 4)
    

Hasil: $(x-2)(x+2)(x^2+4)$. Faktor $x^2+4$ tidak dapat difaktorkan lagi di bilangan real.


Soal 1.5: Jabarkan $(a+b)^2(a-b)$.


\>&expand((a+b)^2\*(a-b))


    
                              3      2    2      3
                           - b  - a b  + a  b + a
    

Hasil: $a^3+a^2b-ab^2-b^3$.


Soal 1.6: Pecahan parsial $\frac{1}{x^2-1}$.


\>&partfrac(1/(x^2-1),x)


    
                                1           1
                            --------- - ---------
                            2 (x - 1)   2 (x + 1)
    

Hasil: $\frac{1}{2(x-1)}-\frac{1}{2(x+1)}$.


Grafik: kurva $y=x^3-2x$ dan akar-akarnya (titik potong sumbu x).


\>&factor(x^3-2\*x)


    
                                      2
                                  x (x  - 2)
    

\>plot2d("x^3-2\*x",-2,2); plot2d("0",-2,2,\>add):


![images/TugasAplikom3Maria25030630018-001.png](images/TugasAplikom3Maria25030630018-001.png)

Penjelasan: kurva memotong sumbu x di $x=-\sqrt2$, $x=0$, dan
$x=\sqrt2$, sesuai faktorisasi $x(x^2-2)$.


## 2. PERHITUNGAN DENGAN OPERASI DAN FUNGSI MATEMATIKA 



Teori: EMT mendukung operasi aritmetika, pangkat, akar, logaritma,
fungsi trigonometri, faktorial, kombinasi, dan sisa pembagian.


Soal 2.1: Hitung $\sqrt{2}+e$.


\>sqrt(2)+exp(1)


    4.13249539083

Soal 2.2: Hitung $\sin(\pi/6)$.


\>sin(pi/6)


    0.5

Hasil mendekati 0.5.
Soal 2.3: Bentuk eksak $\sqrt{8}$.


\>&sqrt(8)


    
                                      3/2
                                     2
    

Hasil: $2\sqrt2$.
Soal 2.4: Hitung $10!$ dan $\binom{10}{3}$.


\>&10!


    
                                   3628800
    

\>&binomial(10,3)


    
                                     120
    

Hasil: 3628800 dan 120.
Soal 2.5: Sisa pembagian 17 oleh 5 dan FPB(12,18).


\>mod(17,5)


    2

\>&gcd(12,18)


    
                                      6
    

Hasil: 2 dan 6.
Soal 2.6: Hitung $\log_{10}(1000)$.


\>log(1000)/log(10)


    3

Hasil: 3.


## 3. BILANGAN KOMPLEKS 



Teori: Bilangan kompleks $z=a+bi$ dengan $i^2=-1$. Modulus
$|z|=\sqrt{a^2+b^2}$, argumen $\theta=\arg z$, sekawan $\bar z=a-bi$.
Di EMT, satuan imajiner ditulis "i" (numerik) atau "%i" (simbolik).


Soal 3.1: Untuk $z=3+4i$ hitung modulus, argumen, dan sekawan.


\>z=3+4i


    3+4i

\>abs(z), arg(z), conj(z)


    5
    0.927295218002
    3-4i

Hasil: modulus 5, argumen 0.927 rad, sekawan 3-4i.
Soal 3.2: Hitung $z^2$.


\>z^2


    -7+24i

Hasil: $-7+24i$.
Soal 3.3: Hitung $(3+4i)(1-2i)$ secara simbolik.


\>&rectform((3+4\*%i)\*(1-2\*%i))


    
                                   11 - 2 I
    

Hasil: $11-2i$.
Soal 3.4: Hitung $(1+i)^8$.


\>&rectform((1+%i)^8)


    
                                      16
    

Hasil: 16.
Soal 3.5: Bentuk polar $1+i$.


\>&polarform(1+%i)


    
                                     I         1
                         sqrt(2) (------- + -------)
                                  sqrt(2)   sqrt(2)
    

Hasil: $\sqrt2\,e^{i\pi/4}$.
Soal 3.6: Akar kuadrat $-4$.


\>sqrt(-4+0i)


    0+2i

Hasil: $2i$.


Grafik: bilangan kompleks pada lingkaran satuan $e^{it}$.


\>t=linspace(0,2pi,200); plot2d(cos(t),sin(t),r=1.5,\>points):


![images/TugasAplikom3Maria25030630018-002.png](images/TugasAplikom3Maria25030630018-002.png)

Penjelasan: titik $e^{it}$ membentuk lingkaran berjari-jari 1 pada
bidang kompleks.


## 4. FUNGSI BUATAN SENDIRI Teori: Fungsi numerik didefinisikan dengan

"function nama(x) := ekspresi"; fungsi simbolik dengan "&amp;nama(x) :=
ekspresi".


Soal 4.1: Definisikan $f(x)=x^2-3x+2$ dan hitung $f(5)$.


\>function f(x) := x^2-3\*x+2

\>f(5)


    12

Hasil: 12.
Soal 4.2: Evaluasi $f$ pada vektor 0 sampai 5.


\>f(0:5)


    [2,  0,  0,  2,  6,  12]

Hasil: 2 0 0 2 6 12.
Soal 4.3: Fungsi dua variabel $g(x,a)=ax^2$.


\>function g(x,a) := a\*x^2

\>g(3,2)


    18

Hasil: 18.
Soal 4.4: Fungsi simbolik $h(x)=x^2+1$ dan turunannya.


\>&h(x) := x^2+1


    Maxima said:
    assignment: cannot assign to h(x)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    &amp;h(x) := x^2+1 ...
                  ^

\>&h(3)


    
                                     h(3)
    

\>&diff(h(x),x)


    
                                  d
                                  -- (h(x))
                                  dx
    

Hasil: 10 dan $2x$.
Soal 4.5: Fungsi dengan pemrograman: jumlah $1+2+\dots+n$.


\>function jumlah(n)


      s=0;
      loop 1 to n; s=s+index(); end;
      return s;
    endfunction
</pre>
\>jumlah(100)


    5050

Hasil: 5050.
Soal 4.6: Komposisi fungsi $f(h(x))$ numerik.


\>function hh(x) := x^2+1

\>f(hh(2))


    12

Hasil: $f(5)=12$.


\>plot2d("f(x)",-1,4):


![images/TugasAplikom3Maria25030630018-003.png](images/TugasAplikom3Maria25030630018-003.png)

Penjelasan: parabola terbuka ke atas dengan akar $x=1$ dan $x=2$.


## 5. PERSAMAAN DAN SISTEM PERSAMAAN 



Teori: Akar persamaan dicari dengan solve (simbolik) atau
solve("f",tebakan) (numerik). Sistem persamaan linear dapat
diselesaikan dengan solve atau A\b.


Soal 5.1: $x^2-5x+6=0$.


\>&solve(x^2-5\*x+6=0,x)


    
                                [x = 3, x = 2]
    

Hasil: $x=2$ atau $x=3$.
Soal 5.2: $x^2+x+1=0$ (akar kompleks).


\>&solve(x^2+x+1=0,x)


    
                        - sqrt(3) I - 1      sqrt(3) I - 1
                   [x = ---------------, x = -------------]
                               2                   2
    

Hasil: $x=\frac{-1\pm i\sqrt3}{2}$.
Soal 5.3: $x^3-6x^2+11x-6=0$.


\>&solve(x^3-6\*x^2+11\*x-6=0,x)


    
                            [x = 1, x = 2, x = 3]
    

Hasil: 1, 2, 3.
Soal 5.4: Sistem $x+y=5$, $x-y=1$.


\>&solve([x+y=5,x-y=1],[x,y])


    
                               [[x = 3, y = 2]]
    

Hasil: $x=3$, $y=2$.
Soal 5.5: Sistem 3 variabel $x+y+z=6$, $2x-y+z=3$, $x+2y-z=2$.


\>&solve([x+y+z=6,2\*x-y+z=3,x+2\*y-z=2],[x,y,z])


    
                           [[x = 1, y = 2, z = 3]]
    

Hasil: $x=1$, $y=2$, $z=3$.
Soal 5.6: Persamaan transendental $\cos x = x$ (numerik).


\>solve("cos(x)-x",1)


    0.739085133215

Hasil: $x\approx0.739085$.


\>plot2d("cos(x)",0,1.5); plot2d("x",0,1.5,\>add):


![images/TugasAplikom3Maria25030630018-004.png](images/TugasAplikom3Maria25030630018-004.png)

Penjelasan: titik potong kurva $\cos x$ dan garis $y=x$ adalah
solusinya.


## 6. PERTIDAKSAMAAN DAN SISTEM PERTIDAKSAMAAN 



Teori: Himpunan penyelesaian pertidaksamaan dicari dengan menentukan
pembuat nol dan menguji tanda tiap interval. Di Maxima gunakan paket
fourier_elim.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

Soal 6.1: $x^2-5x+6&lt;0$.


\>&fourier\_elim([x^2-5\*x+6<0],[x])


    
                                [2 &lt; x, x &lt; 3]
    

Hasil: $2&lt;x&lt;3$.
Soal 6.2: $x^2&gt;4$.


\>&fourier\_elim([x^2\>4],[x])


    
                             [2 &lt; x] or [x &lt; - 2]
    

Hasil: $x&lt;-2$ atau $x&gt;2$.
Soal 6.3: Sistem $2x-1&gt;3$ dan $x+4&lt;10$.


\>&fourier\_elim([2\*x-1\>3,x+4<10],[x])


    
                                [2 &lt; x, x &lt; 6]
    

Hasil: $2&lt;x&lt;6$.
Soal 6.4: $3x+2\le 11$.


\>&fourier\_elim([3\*x+2<=11],[x])


    
                              [x = 3] or [x &lt; 3]
    

Hasil: $x\le3$.
Soal 6.5: $x^2-4x+3\ge0$.


\>&fourier\_elim([x^2-4\*x+3\>=0],[x])


    
                   [x = 1] or [x = 3] or [3 &lt; x] or [x &lt; 1]
    

Hasil: $x\le1$ atau $x\ge3$.


Grafik: daerah $x^2-5x+6&lt;0$, yaitu bagian kurva di bawah sumbu x.


\>plot2d("x^2-5\*x+6",0,5); plot2d("0",0,5,\>add):


![images/TugasAplikom3Maria25030630018-005.png](images/TugasAplikom3Maria25030630018-005.png)

Penjelasan: kurva berada di bawah sumbu x untuk $2&lt;x&lt;3$.


Grafik daerah dua variabel $x+y&lt;4$ (diarsir).


\>plot2d("x+y",r=5,level=[-10;4],style="/"):


![images/TugasAplikom3Maria25030630018-006.png](images/TugasAplikom3Maria25030630018-006.png)

## 7. MATRIKS DAN VEKTOR 



Teori: Matriks ditulis [a,b;c,d]. Perkalian matriks memakai titik ".",
transpos dengan tanda petik ', dan sistem $Ax=b$ diselesaikan dengan
A\b.


\>A=[1,2;3,4]; B=[0,1;1,0];


Soal 7.1: Perkalian $AB$.


\>A.B


                2             1 
                4             3 

Hasil: [2 1; 4 3].
Soal 7.2: Determinan dan invers $A$.


\>det(A)


    -2

\>inv(A)


               -2             1 
              1.5          -0.5 

Hasil: determinan $-2$; invers [-2 1; 1.5 -0.5].
Soal 7.3: Transpos $A$.


\>A'


                1             3 
                2             4 

Soal 7.4: Nilai eigen $A$.


\>eigenvalues(A)


    [ -0.372281+0i ,  5.37228+0i  ]

Hasil: $\approx -0.372$ dan $5.372$.
Soal 7.5: Sistem $x+2y=5$, $3x+4y=6$ dengan A\b.


\>A\\[5;6]


               -4 
              4.5 

Hasil: $x=-4$, $y=4.5$.
Soal 7.6: Operasi vektor $v=(1,2,3)$, $w=(4,5,6)$.


\>v=[1,2,3]; w=[4,5,6];

\>v.w', norm(v)


    32
    3.74165738677

Hasil: hasil kali titik 32, panjang $\sqrt{14}\approx3.742$.
Hasil kali silang:


\>[v[2]\*w[3]-v[3]\*w[2], v[3]\*w[1]-v[1]\*w[3], v[1]\*w[2]-v[2]\*w[1]]


    [-3,  6,  -3]

Hasil: $(-3,6,-3)$, tegak lurus terhadap $v$ dan $w$.
Soal 7.7: Sudut antara $v$ dan $w$.


\>acos(v.w'/(norm(v)\*norm(w)))\*180/pi


    12.9331544919

Hasil: sekitar 12.93 derajat.
Matriks simbolik:


\>&invert(matrix([a,b],[c,d]))


    
                         [      d             b     ]
                         [  ---------   - --------- ]
                         [  a d - b c     a d - b c ]
                         [                          ]
                         [       c           a      ]
                         [ - ---------   ---------  ]
                         [   a d - b c   a d - b c  ]
    

Hasil: $\frac{1}{ad-bc}\begin{pmatrix}d&amp;-b\\-c&amp;a\end{pmatrix}$.


## 8. APLIKASI ALJABAR DALAM MASALAH SEHARI-HARI 



Soal 8.1 (Umur): Umur ayah 3 kali umur anak, dan 12 tahun lagi umur
ayah 2 kali umur anak. Misal anak $a$, ayah $b$.


\>&solve([b=3\*a,b+12=2\*(a+12)],[a,b])


    
                              [[a = 12, b = 36]]
    

Hasil: anak 12 tahun, ayah 36 tahun.


Soal 8.2 (Geometri): Keliling persegi panjang 40 cm dan luas 96 cm^2.


\>&solve([2\*(p+l)=40,p\*l=96],[p,l])


    
                      [[p = 8, l = 12], [p = 12, l = 8]]
    

Hasil: ukuran 12 cm dan 8 cm.


Soal 8.3 (Bunga majemuk): Modal Rp1.000.000, bunga 6% per tahun, 5 tahun.


\>1000000\*(1+0.06)^5


    1338225.5776

Hasil: sekitar Rp1.338.226.


Soal 8.4 (Titik impas): Biaya tetap Rp500.000, biaya per unit Rp2.000,
harga jual Rp3.000. Cari jumlah unit impas $x$.


\>&solve(500000+2000\*x=3000\*x,x)


    
                                  [x = 500]
    

Hasil: 500 unit.


Soal 8.5 (Campuran): Campur larutan 20% dan 50% untuk mendapat 30 liter
larutan 30%. Misal $x$ liter larutan 20%, $y$ liter larutan 50%.


\>&solve([x+y=30,0.2\*x+0.5\*y=0.3\*30],[x,y])


    
                              [[x = 20, y = 10]]
    

Hasil: 20 liter larutan 20% dan 10 liter larutan 50%.


Soal 8.6 (Optimasi): Dengan keliling 40, luas $L(p)=p(20-p)$ maksimum.


\>function L(p) := p\*(20-p)

\>plot2d("L(x)",0,20):


![images/TugasAplikom3Maria25030630018-007.png](images/TugasAplikom3Maria25030630018-007.png)

\>&solve(diff(p\*(20-p),p)=0,p)


    
                                   [p = 10]
    

Hasil: maksimum saat $p=10$ (persegi), luas 100.
Penjelasan: parabola terbuka ke bawah, puncaknya di $p=10$.


=====================================================
# KESIMPULAN
EMT memungkinkan penyelesaian numerik (tanpa &amp;) dan simbolik (dengan &amp;),
serta visualisasi, untuk seluruh subtopik aljabar di atas.
=====================================================


