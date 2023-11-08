# SQL JOIN MODUL 8
by **Adisty Ningrum Dermawati - 225150600111004**

Terdapat dataset yang dapat digunakan untuk menyelesaikan studi kasus praktikum [Dataset Universitas](https://drive.google.com/drive/folders/1PP6tSH-XIAokt00jeOhxXxTc3rQ26Ra2)

Silakan download dan jalankan, kemudian lakukan perintah soal berikut :
1. Tampilkan semua nama Mahasiswa beserta nama department.
2. Tampilkan semua nama student beserta nama department yang memiliki total SKS
(total credit) lebih dari 100.
3. Tampilkan nama student dan nama instructor yang bekerja pada department yang
sama

## Tampilkan semua nama Mahasiswa beserta nama department.
Gunakan perintah berikut :
```
SELECT student.name as NAMA_MAHASISWA, department.dept_name as DEPARTEMEN
FROM student, department
WHERE student.dept_name = department.dept_name;
```
<img width="598" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/03d7c7c3-d410-4e29-9a4a-8484cda70989">

* **SELECT student.name as NAMA_MAHASISWA, department.dept_name as DEPARTEMEN** : memilih dua kolom dari dua tabel yang berbeda, dan memberi alias pada masing-masing kolom. Kolom "student.name" akan diubah menjadi "NAMA_MAHASISWA", dan kolom "department.dept_name" akan diubah menjadi "DEPARTEMEN". 
*  **FROM student, department** : Mendefinisikan dua tabel yang akan digunakan, yaitu "student" dan "department". Kedua tabel akan digunakan untuk mengambil data mahasiswa dan departemen. 
* **WHERE student.dept_name = department.dept_name** :  Menggabungkan data dari dua tabel dengan membandingkan nilai kolom "dept_name" di tabel "student" dengan nilai kolom "dept_name" di tabel "department"  dan memfilter baris-baris yang sesuai di kedua tabel dan menghasilkan hasil yang hanya mencakup mahasiswa yang terdaftar di departemen yang sesuai.

## Tampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100.
Gunakan perintah berikut : 
```
SELECT student.name as NAMA_MAHASISWA, department.dept_name as DEPARTEMEN, student.tot_cred as TOTAL_SKS
FROM student
JOIN department
ON student.dept_name = department.dept_name
WHERE student.tot_cred >= 100;
```
<img width="704" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/8db51243-0f35-4e30-a0a6-08c360e724df">

* **SELECT student.name as NAMA_MAHASISWA, department.dept_name as DEPARTEMEN, student.tot_cred as TOTAL_SKS** : Memilih tiga kolom dari tabel "student". Kolom "student.name" akan diberi alias "NAMA_MAHASISWA," kolom "department.dept_name" akan diberi alias "DEPARTEMEN," dan kolom "student.tot_cred" akan diberi alias "TOTAL_SKS." 
* **FROM student** : Mengidentifikasi tabel "student" sebagai sumber data utama. Data mahasiswa akan diambil dari tabel ini.
* **JOIN department ON student.dept_name = department.dept_name** : Menggabungkan data dari tabel "student" dengan data dari tabel "department." Penggabungan dilakukan dengan mengaitkan kolom "dept_name" dari kedua tabel yang harus sama. Hal ini memastikan bahwa mahasiswa terkait dengan departemen mereka.
* **WHERE student.tot_cred >= 100** : Menampilkan baris-baris yang mana total SKS mahasiswa (kolom "tot_cred" di tabel "student") lebih besar atau sama dengan 100 yang akan dimasukkan dalam hasil. 

## Tampilkan nama student dan nama instructor yang bekerja pada department yang sama
Gunakan perintah berikut : 
```
select  student.name as NAMA_MAHASISWA, instructor.name as NAMA_INSTRUCTOR, department.dept_name as DEPARTEMEN
FROM student, department, instructor
where department.dept_name = student.dept_name AND instructor.dept_name = department.dept_name;	
```
<img width="734" alt="image" src="https://github.com/adistyningrum/AdistyNingrumDermawati_Praktikum-DBDSQL/assets/147791586/f0c0dfc4-0ff4-4ca6-80af-73f643f2c894">

* **SELECT student.name as NAMA_MAHASISWA, instructor.name as NAMA_INSTRUCTOR, department.dept_name as DEPARTEMEN** : Memilih tiga kolom dengan memberikan alias pada masing-masing kolom. Kolom "student.name" akan diberi alias "NAMA_MAHASISWA," kolom "instructor.name" akan diberi alias "NAMA_INSTRUCTOR," dan kolom "department.dept_name" akan diberi alias "DEPARTEMEN." 
* **FROM student, department, instructor** : Mengidentifikasi tiga tabel sebagai sumber data utama yaitu tabel "student," "department," dan "instructor." 
* **WHERE department.dept_name = student.dept_name AND instructor.dept_name = department.dept_name** : Menghubungkan tabel "student" dan "department" dengan mencocokkan kolom "dept_name" di kedua tabel. Hal ini memastikan bahwa mahasiswa terkait dengan departemen mereka. Menghubungkan tabel "department" dan "instructor" dengan mencocokkan kolom "dept_name" di kedua tabel. Untuk memastikan bahwa instruktur terkait dengan departemen tempat mereka bekerja.

