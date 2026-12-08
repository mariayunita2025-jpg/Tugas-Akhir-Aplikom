# TugasAplikom8Maria25030630018
    

# EMT untuk Statistika

Pada notebook ini, kita mendemonstrasikan plot, uji, dan distribusi
statistika utama di Euler. Mari kita mulai dengan beberapa statistika
deskriptif. Ini bukan pengantar statistika, jadi Anda mungkin
memerlukan sedikit latar belakang untuk memahami detailnya. Misalkan
kita memiliki pengukuran berikut. Kita ingin menghitung nilai
rata-rata dan simpangan baku hasil pengukuran.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   mean(M), dev(M),


    999.9
    2.72641400622

 Kita dapat membuat plot kotak-garis (box-and-whiskers) untuk data  

tersebut. Pada kasus ini tidak ada pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/TugasAplikom8Maria25030630018-001.png](images/TugasAplikom8Maria25030630018-001.png)

<pre class="udf">    $normaldis(x,m,d)=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2} dt.$$
</pre>
Kita hitung peluang bahwa suatu nilai lebih besar dari 1005, dengan
mengasumsikan nilai-nilai terukur tersebut berdistribusi normal.


Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung
fungsi distribusi kumulatif (CDF).


\>printf("%.2f %%",(1-normaldis(1005,mean(M),dev(M)))\*100)


    3.07 %

Untuk contoh berikutnya, misalkan terdapat banyaknya pria pada rentang
tinggi badan tertentu.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];

\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasAplikom8Maria25030630018-002.png](images/TugasAplikom8Maria25030630018-002.png)

Data mentah seperti ini dapat kita masukkan ke dalam tabel. Tabel
adalah salah satu cara menyimpan data statistika. Tabel kita berisi
tiga kolom: batas bawah rentang, batas atas rentang, dan banyaknya
pria dalam rentang tersebut. Tabel dapat dicetak dengan judul kolom.
Kita gunakan vektor string untuk menentukan judulnya.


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

Jika kita memerlukan rata-rata dan statistika lain dari tinggi badan,
kita perlu menghitung titik tengah tiap rentang. Kita dapat memakai
dua kolom pertama tabel untuk ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dan opsi "labc" digunakan untuk
menentukan judul kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Tetapi lebih mudah jika kita melipat (fold) rentang tersebut dengan
vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

<pre class="udf">    $y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$
</pre>
Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
plot batang di atas. Rumus distribusi normal dengan rata-rata m dan
simpangan baku d adalah:




Karena nilainya berada di antara 0 dan 1, agar dapat digambar pada
plot batang, nilai tersebut harus dikalikan dengan 4 kali jumlah total
data (4 adalah lebar kelas).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasAplikom8Maria25030630018-003.png](images/TugasAplikom8Maria25030630018-003.png)

## Tabel



Pada direktori notebook ini terdapat sebuah file berisi tabel. Data
tersebut merupakan hasil suatu survei. Berikut empat baris pertama
file tersebut. Data berasal dari buku daring berbahasa Jerman
"EinfÃ¼hrung in die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel tersebut berisi 7 kolom berupa bilangan atau token (string).
Kita ingin membaca tabel dari file. Pertama, kita gunakan terjemahan
token kita sendiri.


Untuk itu, kita definisikan himpunan token. Fungsi strtokens()
menghasilkan vektor token dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita baca tabel dengan terjemahan token tersebut.


Argumen tok2, tok4, dan seterusnya adalah terjemahan untuk kolom-kolom
tabel. Argumen ini tidak ada dalam daftar parameter readtable(),
sehingga harus diberikan dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;

\>writetable(MT[1:4],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n

\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);

\>tok


    m
    n
    f
    y
    g
    vg

Tabel berisi entri dari file dengan token yang sudah diterjemahkan
menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (tidak
tersedia) dan menjadi NAN (bukan angka) dalam tabel. Terjemahan ini
dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

\>Table={{readtable("table.dat",ctok=ctok)}};

\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

\>{c,i}=tablecol(MT,[5,6]);

\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

\>MT=Table[1];


Kita juga dapat menggunakannya untuk menghitung rata-rata suatu kolom
atau nilai statistika lainnya.


\>mean(tablecol(MT,6))


    2.175

\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Hasilnya dapat dicetak dalam tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

\>v:=indexof(tok,["g","vg"])


    [5,  6]

\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);

\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

\>i=sortedrows(MT,[2,4]); ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);

\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

\>fileremove(filename);

\>p=normal(1,1000); //1000 sampel acak berdistribusi normal p

\>plot2d(p,distribution=20,style="\\/"); // plot sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan plot distribusi normal baku


![images/TugasAplikom8Maria25030630018-004.png](images/TugasAplikom8Maria25030630018-004.png)

Perhatikan perbedaan antara plot batang (sampel) dan kurva normal
(distribusi sebenarnya). Masukkan ulang ketiga perintah di atas untuk
melihat hasil sampling yang lain.


Berikut perbandingan 10 simulasi dari 1000 nilai berdistribusi normal
menggunakan apa yang disebut plot kotak (box plot). Plot ini
menunjukkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan.


\>p=normal(10,1000); boxplot(p):


    
    Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari kita simulasikan pelemparan dadu dan plot distribusinya.
    Kita gunakan fungsi getmultiplicities(v,x), yang menghitung seberapa sering elemen v muncul dalam x. Kemudian hasilnya diplot dengan columnsplot().
    

Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom.
Mari kita simulasikan pelemparan dadu dan plot distribusinya.


Kita gunakan fungsi getmultiplicities(v,x), yang menghitung seberapa
sering elemen v muncul dalam x. Kemudian hasilnya diplot dengan
columnsplot().


\>k=intrandom(1,6000,6); ...  
\>   columnsplot(getmultiplicities(1:6,k)); ...  
\>   ygrid(1000,color=red):


![images/TugasAplikom8Maria25030630018-005.png](images/TugasAplikom8Maria25030630018-005.png)

\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [404,  98,  498]

<pre class="udf">    $f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$
    $\lambda=\frac{1}{\mu},\quad \mu \text{ adalah rata-rata, dan dinotasikan } X\sim \text{Exponential}(\lambda).$$
</pre>
\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasAplikom8Maria25030630018-006.png](images/TugasAplikom8Maria25030630018-006.png)

\>plot2d("normaldis",-4,4):


![images/TugasAplikom8Maria25030630018-007.png](images/TugasAplikom8Maria25030630018-007.png)

\>plot2d("qnormal(x,1,1.5)",-4,6); ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasAplikom8Maria25030630018-008.png](images/TugasAplikom8Maria25030630018-008.png)

<pre class="udf">    $normaldis(x,m,d)=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2} dt.$$
</pre>
\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

<pre class="udf">    $\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2} dx.$$
</pre>
\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasAplikom8Maria25030630018-009.png](images/TugasAplikom8Maria25030630018-009.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari
kita periksa chidis() dengan integral.


Penamaannya dibuat konsisten. Misalnya,


 - distribusi khi-kuadrat adalah chidis(),


 - fungsi inversnya adalah invchidis(),


 - kepadatannya adalah qchidis().


Komplemen distribusi (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

\>function wrongdice (n,m) := find(wd,random(n,m))

\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasAplikom8Maria25030630018-010.png](images/TugasAplikom8Maria25030630018-010.png)

<pre class="udf">    $\left|f_i-\frac{1}{K}\right|<\frac{\delta}{\sqrt{n}}.$$
</pre>
\>function checkrandom (v, delta=1) ...


    
    endfunction
</pre>
\>checkrandom(wrongdice(1,1000000))

\>checkrandom(intrandom(1,1000000,6))

\>bindis(410,1000,0.4)


    0.751401349654

\>clopperpearson(410,1000)


    [0.37932,  0.441212]

\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

\>invbindis(0.75,1000,0.4)


    409.932733047

\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

\>randmultinomial(10,1000,[0.4,0.1,0.5])


              387           117           496 
              427            79           494 
              407           104           489 
              413            94           493 
              419           118           463 
              429            88           483 
              409            82           509 
              385           116           499 
              390           102           508 
              406            85           509 

## Memplot Data



Untuk memplot data, kita coba hasil pemilu Jerman sejak 1990, diukur
dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];

\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];

\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';

\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

\>statplot(YT,BT1,"b"):


![images/TugasAplikom8Maria25030630018-011.png](images/TugasAplikom8Maria25030630018-011.png)

\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];

\>figure(2,1); ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...  
\>   figure(0):


![images/TugasAplikom8Maria25030630018-012.png](images/TugasAplikom8Maria25030630018-012.png)

\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP); ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasAplikom8Maria25030630018-013.png](images/TugasAplikom8Maria25030630018-013.png)

\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30Â°,ccols=CP):


    Variable Â not found!
    Error in degree
    Error in:
    columnsplot3d(BT,scols=P,srows=YT,   angle=30Â°,ccols=CP): ...
                                                   ^

\>shrinkwindow(\>smaller); ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasAplikom8Maria25030630018-014.png](images/TugasAplikom8Maria25030630018-014.png)

\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasAplikom8Maria25030630018-015.png](images/TugasAplikom8Maria25030630018-015.png)

\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasAplikom8Maria25030630018-016.png](images/TugasAplikom8Maria25030630018-016.png)

\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasAplikom8Maria25030630018-017.png](images/TugasAplikom8Maria25030630018-017.png)

\>logimpulseplot(1:10,-log(random(1,10))\*10):


    
    Fungsi columnsplot() lebih mudah dipakai, karena hanya memerlukan vektor nilai. Selain itu, label-labelnya dapat diatur sesuka kita, seperti yang sudah kita tunjukkan dalam tutorial ini.
    Berikut aplikasi lain, yaitu menghitung huruf dalam sebuah kalimat dan memplot statistiknya.
    

Fungsi columnsplot() lebih mudah dipakai, karena hanya memerlukan
vektor nilai. Selain itu, label-labelnya dapat diatur sesuka kita,
seperti yang sudah kita tunjukkan dalam tutorial ini.


Berikut aplikasi lain, yaitu menghitung huruf dalam sebuah kalimat dan
memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasAplikom8Maria25030630018-018.png](images/TugasAplikom8Maria25030630018-018.png)

\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>  
Berikut cara memplot frekuensi bilangan dalam sebuah vektor. Kita buat
vektor bilangan bulat acak 1 sampai 10.


\>columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Distribusi binomial","dengan p=0.4"]):


![images/TugasAplikom8Maria25030630018-019.png](images/TugasAplikom8Maria25030630018-019.png)

\>v:=intrandom(1,10,10)


    [4,  4,  1,  10,  5,  6,  6,  4,  1,  10]

\>vu:=unique(v)


    [1,  4,  5,  6,  10]

\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasAplikom8Maria25030630018-020.png](images/TugasAplikom8Maria25030630018-020.png)

\>x=normal(1,20);

\>xs=sort(x);

\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar)); ...  
\>   figure(0):


![images/TugasAplikom8Maria25030630018-021.png](images/TugasAplikom8Maria25030630018-021.png)

\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasAplikom8Maria25030630018-022.png](images/TugasAplikom8Maria25030630018-022.png)

\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Maria25030630018-023.png](images/TugasAplikom8Maria25030630018-023.png)

\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));

\>x=random(1000); y=random(400); ...  
\>  
## Regresi dan Korelasi



Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai
fungsi fit lainnya.


Sebagai awal, kita cari garis regresi untuk data univariat dengan
polyfit(x,y,1).


\>plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Maria25030630018-024.png](images/TugasAplikom8Maria25030630018-024.png)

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

\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

\>figure(2,1); ...  
\>   figure(1); statplot(x,y,"b",xl="Regresi"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasAplikom8Maria25030630018-025.png](images/TugasAplikom8Maria25030630018-025.png)

\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/TugasAplikom8Maria25030630018-026.png](images/TugasAplikom8Maria25030630018-026.png)

\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

\>da:=mean(cs[2]-cs[1])


    3.65

\>plot2d(cs[1],cs[2],\>points); ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add); ...  
\>   plot2d("x+da",color=blue,\>add):


![images/TugasAplikom8Maria25030630018-027.png](images/TugasAplikom8Maria25030630018-027.png)

\>boxplot(cs,["ibu","ayah"]):


![images/TugasAplikom8Maria25030630018-028.png](images/TugasAplikom8Maria25030630018-028.png)

\>median(cs[2])-median(cs[1])


    1.5

\>correl(cs[1],cs[2])


    
    Korelasi peringkat (rank) merupakan ukuran kesamaan urutan pada kedua vektor. Nilainya juga cukup positif.
    

Korelasi peringkat (rank) merupakan ukuran kesamaan urutan pada kedua
vektor. Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

<pre class="udf">    $sk(x)=\frac{\sqrt{n}\sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$
</pre>
\>function skew (x:vector) ...


    
    endfunction
</pre>
\>data=normal(20); skew(normal(10))

\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.163200679462

## Simulasi Monte Carlo

 Euler dapat dipakai untuk mensimulasikan kejadian acak. Kita sudah  

melihat contoh sederhananya di atas. Berikut contoh lain, yang
mensimulasikan 1000 kali lemparan 3 dadu, lalu menanyakan distribusi
jumlahnya.


\>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)


    [7,  16,  26,  43,  79,  99,  98,  124,  135,  127,  83,  80,  36,  33,
    12,  2]

\>columnsplot(fs,lab=3:18):


![images/TugasAplikom8Maria25030630018-029.png](images/TugasAplikom8Maria25030630018-029.png)

\>function map countways (k; n, m) ...


    
    endfunction
</pre>
\>cw=countways(3:18,3,6)


    A function returned no value. Cannot assign this to a variable.
    Error in:
    cw=countways(3:18,3,6) ...
                          ^

\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


    Wrong argument.
    Cannot use a string matrix here.
    
    Error in:
    plot2d(cw/6^3*1000,&gt;add); plot2d(cw/6^3*1000,&gt;points,&gt;add): ...
                 ^

\>longformat; 1/sqrt(10)


    0.316227766017

\>M=normal(10000,10); dev(mean(M)')


    0.318689382133

\>plot2d(mean(M)',\>distribution):


![images/TugasAplikom8Maria25030630018-030.png](images/TugasAplikom8Maria25030630018-030.png)

\>dev(median(M)')


    0.376190817414

\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasAplikom8Maria25030630018-031.png](images/TugasAplikom8Maria25030630018-031.png)

\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga memiliki mode yang memakai simulasi Monte Carlo
untuk menguji statistiknya. Hasilnya seharusnya hampir sama. Parameter
&gt;p menafsirkan vektor y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.486

\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.331723947879

\>s=200+normal([1,100])\*10; ...  
\>  
Fungsi ttest() memerlukan rata-rata, simpangan baku, banyaknya data,
dan nilai rata-rata yang diuji.


Sekarang kita periksa apakah dua pengukuran memiliki rata-rata yang
sama. Kita tolak hipotesis bahwa rata-ratanya sama jika hasilnya
&lt;0,05.


\>ttest(mean(s),dev(s),100,200)


    0.325182323424

\>tcomparedata(normal(1,10),normal(1,10))


    0.304575886893

\>tcomparedata(normal(1,10),normal(1,10)+2)


    0.0190038680355

\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.25

\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasAplikom8Maria25030630018-032.png](images/TugasAplikom8Maria25030630018-032.png)

\>t=count(R,21);

\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;

\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);

\>chitest(t1,b1)


    0.302866011743

\>A=[23,37,43,52,64,74;27,39,41,49,63,76]; ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

\>tabletest(A)


    0.990701632326

\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

\>contingency(A)


    0.0427225484717

\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

\>ranktest(a,b)


    0.00199969612469

\>ranktest(random(1,100),random(1,50)\*3-1)


    0.092158104311

\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];

\>signtest(a,b)


    0.0546875

\>wilcoxon(a,b)


    0.0296680599405

\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0200218990361

\>wilcoxon(normal(1,20),normal(1,20))


    0.250795650813

\>n:=10000000; r:=random(1,n);

\>a:=0.05; d:=differences(nonzeros(r<a));

\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasAplikom8Maria25030630018-033.png](images/TugasAplikom8Maria25030630018-033.png)

\>remvalue n;


## Pengantar untuk Pengguna Proyek R

 Jelas, EMT tidak bersaing dengan R sebagai paket statistika. Namun,  

EMT juga menyediakan banyak prosedur dan fungsi statistika, sehingga
EMT dapat memenuhi kebutuhan dasar. Lagi pula, EMT dilengkapi paket
numerik dan sistem aljabar komputer.


 Notebook ini untuk Anda yang sudah mengenal R tetapi perlu mengetahui
perbedaan sintaks EMT dan R. Kami mencoba memberikan gambaran hal-hal
yang jelas maupun yang kurang jelas yang perlu Anda ketahui.


 Selain itu, kita melihat cara bertukar data antara kedua sistem.


 Perlu dicatat bahwa bagian ini masih dalam pengerjaan.


## Sintaks Dasar

 Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT,  

perbedaan utamanya adalah operator : dapat menerima ukuran langkah.
Selain itu operator ini memiliki daya ikat yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

\>125km -\> " miles"


    77.6713990297 miles

\>a=2; a<-4


    0

\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

\>u"&#169; Ren&eacute; Grothmann"


    Â© RenÃ© Grothmann

\>chartoutf([480])


    Ç 

\>"pi = "+pi


    pi = 3.14159265359

\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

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
    
    ## Tipe Data
    
    EMT memiliki tipe data yang lebih tetap daripada R. Di R terdapat vektor yang dapat bertambah. Anda dapat membuat vektor numerik kosong v dan menugaskan nilai pada elemen v[17]. Hal ini tidak mungkin di EMT.
    Cara berikut agak tidak efisien.
    

## Tipe Data

 EMT memiliki tipe data yang lebih tetap daripada R. Di R terdapat  

vektor yang dapat bertambah. Anda dapat membuat vektor numerik kosong
v dan menugaskan nilai pada elemen v[17]. Hal ini tidak mungkin di
EMT.


 Cara berikut agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;

\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;

\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

\>function tostr (v) ...


    
    endfunction
</pre>
\>tostr(linspace(0,1,10))

\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

 ## Faktor dan Tabel  

 Pada pengantar R terdapat contoh dengan apa yang disebut faktor.  
 Berikut daftar wilayah (negara bagian/teritori) dari 30 sampel.  

\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];

\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];

\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

\>function map tappl (i; f$:call, cat, x) ...


    
    endfunction
</pre>
\>tappl(auterr,"mean",austates,incomes)

\>tappl(["act","nsw"],"mean",austates,incomes)

\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
    Can only use one index for strings or string vectors!
    Try "trace errors" to inspect local variables after errors.
    writetable:
        if x[i,j]==NAval then

\>function makef (t) ...


    
    endfunction
</pre>
\>statef=makef(austates);


    A function returned no value. Cannot assign this to a variable.
    Error in:
    statef=makef(austates); ...
                          ^

\>statef[3]


    statef is not a variable!
    Error in:
    statef[3] ...
             ^

\>function tapply (t:vector,tf,f$:call) ...


    
    endfunction
</pre>
\>writetable(tapply(incomes,statef,"mean"),wc=7)


    Variable or function statef not found.
    Error in:
    writetable(tapply(incomes,statef,"mean"),wc=7) ...
                                    ^

 ## Array  

 EMT hanya memiliki dua dimensi untuk array. Tipe datanya disebut  

matriks. Namun akan mudah menulis fungsi untuk dimensi lebih tinggi
atau pustaka C untuk itu.


 R memiliki lebih dari dua dimensi. Di R, array adalah vektor dengan
bidang dimensi.


 Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah
menjadi matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

\>function setmatrixvalue (M, i, j, v) ...


    
    endfunction
</pre>
\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasAplikom8Maria25030630018-034.png](images/TugasAplikom8Maria25030630018-034.png)

\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

\>plot2d(q,distribution=11):


![images/TugasAplikom8Maria25030630018-035.png](images/TugasAplikom8Maria25030630018-035.png)

\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasAplikom8Maria25030630018-036.png](images/TugasAplikom8Maria25030630018-036.png)

 ## List  

 EMT memiliki dua jenis list. Yang pertama adalah list global yang  

dapat diubah (mutable), dan yang kedua adalah tipe list yang tidak
dapat diubah (immutable). Kita tidak membahas list global di sini.


 Tipe list yang immutable disebut koleksi di EMT. Koleksi berperilaku
seperti struct di C, tetapi elemen-elemennya hanya bernomor dan tidak
bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

\>(L[4])[2]


    1992

\>a=random(1,100); mean(a), dev(a),


    0.52058
    0.2914

\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


    0.52058
    0.2914

\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");

\>fileremove(filename);

\>s1:="f m m f m m m f f f m m f"; ...  
\>   s2:="f f f m m f f";

\>tok:=["f","m"]


    f
    m

\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();

\>printfile(file)


    A,B,C
    0.9500835285322274,0.2415115034805973,0.7251190858125325
    0.7541661849730302,0.9045759373758708,0.4851093754332033
    0.6567881325385493,0.9253290843465236,0.5139121584047254
    

\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)


             A         B         C
       0.95008   0.24151   0.72512
       0.75417   0.90458   0.48511
       0.65679   0.92533   0.51391

\>mean(L[1])


       0.6389 
      0.71462 
      0.69868 

\>file="test.csv"; ...  
\>   M=random(3,3); writematrix(M,file);

\>printfile(file)


    0.3647657362767903,0.2140561985758957,0.3644134038943515
    0.2644540683732349,0.03887717626269906,0.3741467347380111
    0.9666958587100487,0.2018104904116558,0.08809834927709759
    

\>readmatrix(file)


      0.36477   0.21406   0.36441 
      0.26445  0.038877   0.37415 
       0.9667   0.20181  0.088098 

\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasAplikom8Maria25030630018-037.png](images/TugasAplikom8Maria25030630018-037.png)

\>function myload (file) ...


    
    endfunction
</pre>
\>myload(file)

\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.36477   0.21406   0.36441 
      0.26445  0.038877   0.37415 
       0.9667   0.20181  0.088098 

\>v=random(1000); mean(v)


    0.50898

\>writematrix(v',file); mean(readmatrix(file)')


    0.50898

 ### Menggunakan Tabel  

 Tabel dapat dipakai untuk membaca atau menulis data numerik. Sebagai  

contoh, kita tulis tabel dengan judul baris dan kolom ke file.


\>file="test.tab"; M=random(3,3); ...  
\>   open(file,"w"); ...  
\>   writetable(M,separator=",",labc=["one","two","three"]); ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.69,      0.27,      0.46
          0.93,      0.54,      0.98
          0.57,      0.62,      0.72

\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.69      0.27      0.46
          0.93      0.54      0.98
          0.57      0.62      0.72

\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

\>day(vt[1]), ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


 Untuk mengekstraknya, kita gunakan ekspresi reguler yang mencari  
 - tanda kurung penutup &gt;,  
 - string apa pun tanpa tanda kurung dengan sub-pencocokan "(...)",  
 - tanda kurung pembuka dan penutup menggunakan solusi terpendek,  
 - sekali lagi string apa pun tanpa tanda kurung,  
 - dan tanda kurung pembuka &lt;.  

 Ekspresi reguler agak sulit dipelajari tetapi sangat kuat.  

\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;

\>function readtd (line) ...  
\>  
<pre class="udf">    
    
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


 ### Membaca dari Web  

 Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris  

demi baris.


 Pada contoh, kita membaca versi terkini dari situs EMT. Kita memakai
ekspresi reguler untuk mencari "Version ..." pada sebuah judul.


\>function readversion () ...  
\>   readversion

\>writevar(pi,"mypi");

\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)

\>load(file); show M,

\>writevar(M); writevar(inch$)

\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;

\>fileremove(file);

\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)

\>load(file); M

\>// tuliskan perintah EMT Anda di sini


