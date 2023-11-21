## TUGAS 8 : UNION & SUBQUERY

Nama : Adisty Ningrum Dermawati
NIM : 225150600111004
Kelas : DBDSQL - A

### 1. Lakukan perintah Insert seperti yang ada pada Perintah 6.7 untuk menambahkan data pada table Mahasiswa
```
INSERT INTO AKADEMIK.MAHASISWA
VALUES('155150404', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','F'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','M');
```
<img width="773" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/fb318265-732c-478a-865d-81acd9587765">

* Pernyataan **`INSERT INTO`** di atas digunakan untuk menyisipkan data baru ke dalam tabel MAHASISWA di skema AKADEMIK. Dua baris data ditambahkan ke tabel, masing-masing mewakili informasi mahasiswa. Baris pertama mencakup **NIM '155150404'**, program studi dengan kode 1, kode jurusan 212, nama 'JESSY', tahun angkatan 2016, tanggal lahir 10 Februari 1999, kota lahir 'BANDUNG', dan jenis kelamin 'F' (perempuan). Baris kedua mencakup NIM '155150405', program studi dengan kode 2, kode jurusan 219, nama 'BAMBANG', tahun angkatan 2014, tanggal lahir 27 September 1996, kota lahir 'MAKASSAR', dan jenis kelamin 'M' (laki-laki). Dengan pernyataan ini, data mahasiswa baru ditambahkan ke dalam tabel AKADEMIK.MAHASISWA sesuai dengan nilai yang diberikan dalam pernyataan INSERT.

### 2. Lakukan perintah DDL seperti yang ada pada Perintah 6.8 untuk membuat sebuah table baru Mahasiswa_Pindahan
```
CREATE TABLE AKADEMIK.MAHASISWA_PINDAHAN(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('M','F'))
);
```
<img width="798" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/e9d3e14b-b587-4b2a-a2a0-1ed316fc5fbd">

* Perintah CREATE TABLE di atas digunakan untuk membuat sebuah tabel baru dengan nama **MAHASISWA_PINDAHAN** di dalam skema AKADEMIK. Tabel ini dibuat untuk menyimpan informasi mengenai mahasiswa yang melakukan pemindahan.

## 3. Lakukan perintah Insert seperti yang ada pada Perintah 6.9 untuk menambahkan data pada table Mahasiswa_Pindahan
```
INSERT INTO AKADEMIK.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','M'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','M'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','M'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','M');
```

<img width="799" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/a20b3ec1-0782-4a99-97b0-2efe4e81de3b">

* Pernyataan INSERT INTO, data mahasiswa pindahan  dimasukkan ke dalam tabel MAHASISWA_PINDAHAN di skema AKADEMIK. Keempat mahasiswa ini memilikI nim masing-masing, yaitu **'155150500', '155150501', '155150502', dan '155150503'**. Memilih program studi dengan kode '211' dan '212'. Nama-nama mahasiswa tersebut adalah 'BUDI', 'ANDI', 'DIMAS', dan 'DIDIN'. Tahun angkatan mereka adalah 2015, dengan tanggal lahir berturut-turut pada 3 Maret 1997, 21 Februari 1997, 11 April 1998, dan 26 Februari 1997. Kota kelahiran mereka meliputi 'BANYUWANGI', 'JAKARTA', 'SURABAYA', dan 'BANDUNG'. Jenis kelamin mereka semuanya adalah laki-laki ('M'). Dengan tambahan data ini, tabel MAHASISWA_PINDAHAN

## 4. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa yang memiliki Kota Lahir dengan inisial B dan dari Mahasiswa_Pindahan yang memiliki Nama dengan inisial D. Urutkan berdasarkan NIM.

```
select NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
from mahasiswa
where KOTA_LAHIR like 'b%'
union 
select NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
from mahasiswa_pindahan 
where nama like 'd%'
order by nim
```
<img width="745" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/f935500b-8948-4fc7-a1fa-4939ee2d19e9">

* Penggabungan data dari tabel MAHASISWA dan MAHASISWA_PINDAHAN. Kolom NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, dan ANGKATAN dari kedua tabel, dengan syarat bahwa kota kelahiran mahasiswa di tabel MAHASISWA dengan inisial huruf 'b' dan nama mahasiswa di tabel MAHASISWA_PINDAHAN dengan inisal huruf 'd'. Hasilnya disatukan menggunakan  UNION. Terakhir, hasilnya diurutkan berdasarkan NIM.

## 5. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa Angkatan 2015 dan dari Mahasiswa_Pindahan tetapi kecuali Mahasiswa_Pindahan yang memiliki Kota Lahir dengan inisial M urutkan berdasarkan NIM.

```
select NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
from mahasiswa
where angkatan = 2015 
union 
select NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
from mahasiswa_pindahan
where angkatan = 2015 and KOTA_LAHIR  not like 'm%' 
order by nim 
```
<img width="797" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/9022b1bf-6d88-494b-b988-cdb7014cbd44">

* Pemilihan data dari dua tabel, yaitu MAHASISWA dan MAHASISWA_PINDAHAN, dengan kriteria tahun angkatan 2015. Hasilnya disatukan menggunakan operasi UNION, yang menghasilkan satu set data berdasarkan kolom NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, dan ANGKATAN. Selanjutnya, dilakukan pemfilteran pada data dari tabel MAHASISWA_PINDAHAN, dimana hanya data dengan tahun angkatan 2015 dan kota kelahiran yang tidak dimulai dengan huruf 'm' yang disertakan. Terakhir, hasilnya diurutkan berdasarkan NIM.

## 6. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan Mahasiswa Pindahan dengan nama BUDI

```
SELECT NIM, NAMA, ANGKATAN
FROM mahasiswa
WHERE KOTA_LAHIR IN (
    SELECT KOTA_LAHIR
    FROM mahasiswa_pindahan
    WHERE nama = 'BUDI'
);
```

![image](https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/1846710c-4ee7-4694-9d67-674b96c064fc)

* menampilkan data mahasiswa yang terdiri dari kolom NIM, NAMA, dan ANGKATAN dipilih dari tabel MAHASISWA. Seleksi data ini berdasarkan kondisi bahwa kota kelahiran mahasiswa harus sama dengan kota kelahiran mahasiswa pindahan yang memiliki nama 'BUDI'. Dengan menggunakan subquery, terlebih dahulu dipilih kota kelahiran dari mahasiswa pindahan dengan nama 'BUDI', dan kemudian data mahasiswa dari tabel MAHASISWA yang memiliki kota kelahiran yang sesuai dengan hasil subquery tersebut diambil.

## 7. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan seluruh Mahasiswa Pindahan
```
select m.nim, m.nama, m.angkatan
from mahasiswa m 
where kota_lahir in(
	select mp.KOTA_LAHIR 
	from mahasiswa_pindahan mp 
	where m.KOTA_LAHIR = mp.KOTA_LAHIR 
);
```

![image](https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/44f37c4e-ec1f-4b21-bec6-108e3d7c8981)

* Menampilkan data mahasiswa yang terdiri dari kolom NIM, NAMA, dan ANGKATAN dipilih dari tabel MAHASISWA. Seleksi data ini dibatasi berdasarkan kondisi bahwa kota kelahiran mahasiswa harus sama dengan kota kelahiran mahasiswa pindahan yang terdapat dalam tabel MAHASISWA_PINDAHAN. Dengan menggunakan subquery, terlebih dahulu dipilih kota kelahiran dari mahasiswa pindahan (tabel MAHASISWA_PINDAHAN) yang sesuai dengan kota kelahiran mahasiswa (tabel MAHASISWA). Kemudian, data mahasiswa dari tabel MAHASISWA yang memiliki kota kelahiran yang sesuai dengan hasil subquery tersebut diambil.
