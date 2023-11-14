## MODUL 4 DBDSQL FUNGSI SKALAR DAN FUNGSI AGREGASI
by **Adisty Ningrum Dermawati - 225150600111004**

Terdapat dataset yang dapat digunakan untuk menyelesaikan studi kasus praktikum [Dataset Universitas](https://drive.google.com/drive/folders/1PP6tSH-XIAokt00jeOhxXxTc3rQ26Ra2)

# Fungsi Concat 
Gunakan perintah berikut :
```
select CONCAT_WS(' ', ID,' ' , NAME) as NIM_dan_NAMA from STUDENT;
```
<img width="571" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/5fb10131-d296-49b7-bb4d-2d6ecfc7c9c5">

Fungsi **CONCAT_WS** untuk menggabungkan nilai dari kolom **ID dan NAME dalam tabel STUDENT** dan dipisahkan oleh spasi

# Fungsi SUBSTRING_INDEX
Gunakan perintah berikut :
```
select SUBSTRING_INDEX(DEPT_NAME, ' ',1) as KATA_PERTAMA_JURUSAN from department;
```
<img width="567" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/dfa4abc8-dde5-4cba-bf85-938d5e8e8470">

* Fungsi **SUBSTRING_INDEX** untuk mengambil kata pertama dari nilai dalam kolom **DEPT_NAME pada tabel department**
* **' ' (spasi)**: merupakan delimiter yang digunakan untuk memisahkan kata-kata dalam string DEPT_NAME. Dengan memberikan spasi sebagai delimiter, fungsi SUBSTRING_INDEX akan mengambil kata pertama dari string.
* **1** : merupakan nilai count yang menentukan berapa banyak bagian dari string yang ingin diambil sebelum delimiter. Nilai 1 menunjukkan bahwa kita hanya ingin mengambil bagian pertama dari string sebelum spasi.

# Fungsi SUBSTR
Gunakan perintah berikut : 
```
select SUBSTR(dept_name, 1, 3) as karakter from DEPARTMENT; 
```
<img width="546" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/0fe286c2-1e5d-42fe-ac65-e08425e1ff82">

* **Fungsi SUBSTR** untuk mengambil substring dari kolom dept_name pada tabel DEPARTMENT
* **1** : merupakan posisi awal dari substring yang ingin diambil. Dalam hal ini, kita memulai dari karakter pertama dalam string.
* **3** : merupakan panjang substring yang ingin diambil. Dalam hal ini, kita ingin mengambil tiga karakter pertama dari dept_name.

# Fungsi LENGTH
Gunakan perintah berikut : 
```
select length(DEPT_NAME) as JUMLAH_KARAKTER from DEPARTMENT;
```
<img width="554" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/26a9b79a-7a9a-4d6c-bfd4-eb8b40f31f34">

**Fungsi LENGTH** untuk menghitung panjang (jumlah karakter) dari setiap nilai dalam kolom DEPT_NAME pada tabel DEPARTMENT.

#Fungsi REPLACE
Gunakan perintan berikut : 
```
select NAME, replace (NAME, 'Lembr', 'Iga') as NAMA_BARU from INSTRUCTOR;
```
<img width="555" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/9c976091-84e6-496a-868d-87633d6ee7e7">

* **Fungsi REPLACE** untuk menggantikan substring tertentu dalam nilai kolom NAME pada tabel INSTRUCTOR. 
* **NAME** : Ini adalah kolom dalam tabel INSTRUCTOR yang berisi nama instruktur.
* **REPLACE(NAME, 'Lembr', 'Iga')** : Ini adalah bagian utama dari query yang menggunakan fungsi REPLACE. Fungsi ini memiliki tiga parameter: string awal (kolom NAME), substring yang ingin diganti ('Lembr'), dan substring pengganti ('Iga'). Fungsi ini menggantikan setiap kemunculan substring 'Lembr' dalam nilai kolom NAME dengan substring 'Iga'.

# Fungsi ABS
Gunakan perintah berikut : 
```
select ABS(TOT_CRED) from STUDENT;
```
<img width="604" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/1330e732-36e8-4163-8b7a-3c5df9bdef5a">

* **TOT_CRED** : Ini adalah kolom dalam tabel STUDENT yang mungkin berisi nilai kredit atau jumlah kredit yang dapat diambil oleh seorang siswa.
* **ABS(TOT_CRED)** : merupakan bagian utama dari query yang menggunakan fungsi ABS. Fungsi ini mengembalikan nilai absolut dari ekspresi yang diberika. Nilai absolut adalah jarak suatu nilai dari nol pada garis bilangan, tanpa memperhatikan apakah nilai tersebut positif atau negatif.

# Fungsi CEILING
Gunakan perintah berikut : 
```
select CEILING(TOT_CRED) from STUDENT;
```
<img width="610" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/5ef5b526-976a-45f8-9cd4-ea563f7ed87d">

* **CEILING(TOT_CRED):** Fungsi ini membulatkan nilai ke atas, sehingga mengembalikan nilai integer terkecil yang lebih besar atau sama dengan nilai yang diberikan kepadanya.

# Fungsi FLOOR
Gunakan perintah berikut : 
```
select FLOOR (TOT_CRED) from STUDENT;
```
<img width="551" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/d2771a3a-5b61-429c-be51-2db8af69f8c5">

* **FLOOR(TOT_CRED):** Fungsi ini membulatkan nilai ke bawah, sehingga mengembalikan nilai integer terbesar yang kurang atau sama dengan nilai yang diberikan.

# Fungsi ROUND
Gunakan perintah berikut : 
```
select ROUND(TOT_CRED) from STUDENT;
```
<img width="554" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/7d456efc-4668-4b2a-9772-d955d599954e">

* **ROUND(TOT_CRED)** : mengembalikan nilai bulat terdekat untuk setiap nilai dalam kolom TOT_CRED pada tabel STUDENT

# Fungsi SQRT
Gunakan perintah berikut : 
```
select SQRT (TOT_CRED) from STUDENT;
```
<img width="580" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/0cdf1632-27de-4bbc-80aa-7d5ccdb1a0ec">

* **Fungsi SQRT** untuk menghitung akar kuadrat dari nilai dalam kolom TOT_CRED pada tabel STUDENT

# Fungsi CURDATE
Gunakan perintah berikut : 
```
select CURDATE() as TANGGAL_SEKARANG;
```
<img width="545" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/af12d7a0-2768-4efc-addb-a539cc929993">

* **Fungsi CURDATE()** adalah untuk mengambil tanggal saat ini 

# Fungsi CURTIME
Gunakan perintah berikut : 
```
select CURTIME() as WAKTU_SEKARANG;
```
<img width="544" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/a4ad50b4-a7aa-4dfc-ae36-1ae3311c157a">

* **Fungsi CURTIME()** adalah untuk mengambil waktu saat ini

# Fungsi TIMESTAMP
Gunakan perintah berikut : 
```
select TIMESTAMP("2023-11-07") as WAKTU_SAAT_INI;
```
<img width="533" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/7c2e4271-6bca-4534-8c09-e4b5759e3def">

* **Fungsi TIMESTAMP** adalah untuk mengonversi string tanggal "2023-11-07" menjadi nilai waktu dan memberikan alias "WAKTU_SAAT_INI"

# Fungsi SUM dan AVG
Gunakan perintah berikut untuk SUM : 
```
select SUM(TOT_CRED) from STUDENT;
```
<img width="547" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/720ec6a6-b142-4106-aee5-382960c9ee27">

* **Fungsi SUM** untuk menghitung total (jumlah) dari nilai dalam kolom TOT_CRED pada tabel STUDENT.

Gunakan perintah berikut untuk AVG : 
```
select AVG(TOT_CRED) from STUDENT;
```
<img width="534" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/62bff213-8728-4be8-98f5-2552062b7538">

* **Fungsi AVG** adalah untuk menghitung nilai rata-rata (average) dari kolom TOT_CRED di dalam tabel STUDENT. 

```
select AVG(TOT_CRED) as RATA_RATA, SUM (TOT_CRED) as JUMLAH from STUDENT;
```
<img width="584" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/24961f9f-4905-4585-a47c-ed96704a6e14">

* **Fungsi AVG(TOT_CRED)** dihasilkan dengan memberikan rata-rata dari nilai dalam kolom. Hasilnya diberi alias "RATA_RATA". Sementara itu, fungsi **SUM(TOT_CRED)** digunakan untuk menghitung jumlah total dari seluruh nilai dalam kolom TOT_CRED, dan hasilnya diberi alias "JUMLAH". 

# Fungsi Count 
Gunakan perintah berikut : 
```
select COUNT(BUDGET) from DEPARTMENT;
```
<img width="596" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/c62818de-371c-4bde-8075-de3675b9fc25">

* **COUNT(BUDGET)** digunakan untuk menghitung jumlah baris di dalam kolom BUDGET dalam tabel DEPARTMENT. 

# Penggunaan fungsi agregasi menggunakan klausa group by dan klausa Having
Gunakan perintah berikut : 
```
select AVG(BUDGET) as RATA2_BUDGET, DEPT_NAME as NAMA_DEPARTMEN from department
group by DEPT_NAME having AVG(BUDGET)> 2;
```

<img width="646" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/c8c8434d-7725-48b8-a23e-b52bbc688395">

* Digunakan untuk menghitung tentang rata-rata budget dari setiap departemen dalam tabel DEPARTMENT. Perintah ini melakukan pengelompokan berdasarkan nama departemen menggunakan klausa GROUP BY DEPT_NAME. Untuk setiap kelompok departemen, rata-rata budget dihitung menggunakan fungsi agregasi AVG(BUDGET), yang hasilnya diberi nama alias "RATA2_BUDGET". Selain itu, nama departemen dari setiap kelompok disertakan dalam hasil dengan alias "NAMA_DEPARTMEN". Namun, hanya kelompok departemen yang memiliki rata-rata budget lebih besar dari 2 yang akan dimasukkan ke dalam hasil, dan ini dilakukan dengan klausa HAVING AVG(BUDGET) > 2.

