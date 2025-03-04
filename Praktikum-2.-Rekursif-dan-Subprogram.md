# Outline
 
1. Definisi Rekursif dan Subprogram 
2. Konsep Rekursi  
3. Rekursi dalam Python  
4. Fungsi sebagai subprogram 
5. Latihan dan Studi Kasus  

## 1. Definisi Rekursif dan Subprogram

**Apa Itu Rekursi?**
---
Rekursi adalah teknik pemrograman di mana suatu fungsi memanggil dirinya sendiri untuk menyelesaikan masalah yang lebih kecil dari masalah awalnya. Rekursi sering digunakan dalam penyelesaian masalah yang bersifat hierarkis atau berulang, seperti perhitungan faktorial dan deret Fibonacci. 

Contoh konsep rekursi: 
- Matematika :  Faktorial dari n didefisinisikan sebagai 𝑛! = 𝑛 𝑋 (𝑛-1)!, di mana (𝑛 −1)!, Adalah pemanggilan fungsi yang sama dengan input yang lebih kecil 
- Struktur Data: Pohon biner dapat diproses menggunakan rekursi karena setiap simpul (node) memiliki subpohon yang dapat diproses dengan cara yang sama. 

Apa itu Subprogram? 
--- 
Subprogram adalah bagian dari program yang dapat dipanggil secara terpisah untuk menjalankan tugas tertentu. Subprogram membantu modularitas kode, memudahkan pemeliharaan, dan meningkatkan keterbacaan program. 

Dalam Python, subprogram dapat berupa: 
- Fungsi: Didefinisikan dengan def dan bisa dipanggil berulang kali.  
- Prosedur: Fungsi yang tidak mengembalikan nilai (dapat disebut "fungsi tanpa return"). 

Contoh Subprogram dalam python: 
```python
def sapa(nama):   
    print(f"Halo, {nama}!")   
sapa("Ayu")
```

## 2. Konsep Rekursi

Rekursi adalah teknik pemrograman di mana suatu fungsi memanggil dirinya sendiri untuk menyelesaikan tugas tertentu. Agar rekursi berjalan dengan benar, diperlukan kondisi yang menghentikan rekursi, yang disebut basis kasus.

## 2.1. Rekursi Langsung dan Tidak Langsung
1. Rekursi Langsung
Rekursi langsung terjadi ketika sebuah fungsi memanggil dirinya sendiri secara langsung.  
Contoh: 
```python
#input
def hitung_mundur(n): 
    if n <= 0:  # Basis kasus 
        print("Selesai!") 
    else: 
        print(n) 
        hitung_mundur(n - 1)   
 
hitung_mundur(5)
```
```python
#Output
5 
4 
3 
2 
1 
Selesai! 
```
2. Rekursi Tidak Langsung
Rekursi tidak langsung terjadi ketika sebuah fungsi memanggil fungsi lain, dan fungsi lain tersebut kembali memanggil fungsi pertama. 
Contoh: 
```python
#Input
def fungsi_A(n): 
    if n > 0: 
        print(f"A memanggil B dengan n={n}") 
        fungsi_B(n - 1) 
 
def fungsi_B(n): 
    if n > 0: 
        print(f"B memanggil A dengan n={n}") 
        fungsi_A(n - 1) 
fungsi_A(4) 
```
```python
#Output
A memanggil B dengan n=4 
B memanggil A dengan n=3 
A memanggil B dengan n=2 
B memanggil A dengan n=1 
```
## 2.2. Basis Kasus dan Rekursi Berhingga 
1. Basis Kasus 
Basis kasus adalah kondisi yang menghentikan rekursi, sehingga fungsi tidak akan terus menerus memanggil dirinya sendiri tanpa akhir. Tanpa basis kasus, rekursi akan berjalan tak terbatas dan menyebabkan error (stack overflow).
2. Rekursi Berhingga
Rekursi harus memiliki batasan agar tidak berjalan tanpa henti. Pastikan ada kondisi yang memastikan setiap pemanggilan rekursif mendekati basis kasus. 

Contoh rekursi tanpa basis kasus (akan menyebabkan error): 
```python
def tanpa_henti(n): 
    print(n) 
tanpa_henti(n + 1)  # Tidak ada basis kasus 
# tanpa_henti(1)  # Jangan dijalankan, ini akan menyebabkan error! 
```
Program di atas akan terus berjalan tanpa henti dan akhirnya mengalami error karena kehabisan memori. 
Dengan memahami rekursi langsung, tidak langsung, basis kasus, dan rekursi berhingga, kita bisa menggunakannya dengan lebih aman dan efisien dalam menyelesaikan masalah.

## 3. Rekursi Dalam Bahasa Python

Python mendukung rekursi sebagai salah satu teknik pemrograman untuk menyelesaikan masalah secara bertahap dengan cara memanggil fungsi itu sendiri. Namun, rekursi harus digunakan dengan bijak agar tidak menyebabkan error atau inefisiensi. 

## 3.1. Contoh Sederhana Rekursi
1. Faktorial dari n (ditulis sebagai n!) didefinisikan sebagai : 

Dengan basis kasus: 

![image](https://github.com/user-attachments/assets/c0ff70df-f8ab-4b4a-99b1-d2ced7722b1d)
Contoh
```python
def faktorial(n): 
    if n == 0:  # Basis kasus 
        return 1 
    else: 
        return n * faktorial(n - 1)  # Pemanggilan rekursif 
 
print(faktorial(5))  # Output: 120
```
2. Deret Fibonacci dengan Rekursi
Deret Fibonacci adalah urutan angka di mana setiap angka merupakan jumlah dari dua angka sebelumnya:

Dengan Basis Kasus: 
![image](https://github.com/user-attachments/assets/b6121709-6edb-467a-88a8-dc5575eb0c7d)
Contoh: 
```python
def fibonacci(n): 
    if n == 0: 
        return 0 
    elif n == 1: 
        return 1 
    else: 
        return fibonacci(n - 1) + fibonacci(n - 2)  # Pemanggilan rekursif 
 
print(fibonacci(6))  # Output: 8 
```
## 3.2. Perbandingan Rekursi dan Iterasi
Beberapa masalah yang dapat diselesaikan dengan rekursi juga bisa diselesaikan dengan iterasi (pengulangan for atau while). 

```python
def sapa():
    print("Halo, Selamat Datang!")

sapa()  # Output: Halo, Selamat Datang!
```
Fungsi sapa() hanya mencetak teks tanpa menerima parameter.

## 3.3. Prosedur Dengan Parameter Default (Opsional)

```python
def sapa_waktu(nama, waktu="Pagi"):
    print(f"Selamat {waktu}, {nama}!")

sapa_waktu("Siti")  # Output: Selamat Pagi, Siti!
sapa_waktu("Rudi", "Malam")  # Output: Selamat Malam, Rudi!
```
Jika parameter `waktu` tidak diisi, maka nilai default `"Pagi"` akan digunakan.

## 3.4. Prosedur dengan Banyak Parameter (Variadic Function)

```python
def cetak_nama(*nama):
    for n in nama:
        print(f"Halo, {n}!")

cetak_nama("Andi", "Budi", "Cici")  
# Output:
# Halo, Andi!
# Halo, Budi!
# Halo, Cici!
```
`*args` memungkinkan fungsi menerima banyak parameter dalam satu kali pemanggilan.

## 4. Fungsi Lambda

Fungsi lambda adalah fungsi anonim (tanpa nama) dalam Python yang digunakan untuk mendefinisikan fungsi sederhana dalam satu baris. Lambda umumnya digunakan untuk operasi yang cepat dan sederhana tanpa harus membuat fungsi dengan `def`.

```python
lambda argumen: ekspresi

# lambda → Kata kunci untuk mendefinisikan fungsi lambda.
# argumen → Input yang diterima oleh fungsi.
# ekspresi → Operasi atau perhitungan yang akan dikembalikan sebagai output.
```

## 4.1. Lambda Dengan Argumen

```python
kuadrat = lambda x: x ** 2
print(kuadrat(4))  # Output: 16

tambah = lambda a, b: a + b
print(tambah(3, 5))  # Output: 8
```
Lambda dengan satu atau lebih argumen seperti contoh diatas dapat digunakan dalam perhtungan matematika sederhana

## 4.2. Lambda dengan Kondisional

Dalam fungsi lambda, kita tidak hanya bisa menuliskan operasi matematika sebagai tubuh fungsinya. Kita juga dapat melakukan percabangan, walaupun formatnya sedikit berbeda dan tricky daripada menggunakan percabangan biasa tanpa fungsi lambda. Perhatikan contoh berikut:

```python
cek_genap = lambda x: "Genap" if x % 2 == 0 else "Ganjil"
print(cek_genap(7))  # Output: Ganjil
```
Fungsi lambda yang menggunakan `if-else` untuk menentukan apakah suatu angka `ganjil` atau `genap`. Jika angka habis dibagi 2, fungsi mengembalikan `"Genap"`, jika tidak, mengembalikan `"Ganjil"`.

Syntax `elif` tidak di-support dalam fungsi `lambda`, namun kita bisa mengakalinya dengan menggunakan format berikut:

```python
var = lambda parameter : ekspresi_1 if kondisi_2 else (ekspresi_2 if kondisi_2 else ekspresi_3)
```
Karena syntax `elif` tidak ada, kita bisa mengakalinya dengan menggunakan syntax `else`. Pada saat masuk ke kondisi `else`, masukkan kondisi `if` untuk menggantikan kegunaan dari `elif`. Perhatikan contoh pengembangan kelulusan mahasiswa di bawah ini:

```python
lulusOrNot = lambda nilai : print("A") if nilai <= 100 and nilai > 80 else (print("B") if nilai <= 80 and nilai > 60 else print("C"))

nilaiFaisal = 67
lulusOrNot(nilaiFaisal)
```

# Latihan Soal
## Study Case 1

Ada urutan angka dari 1-500, buatlah fungsi untuk menentukan bilangan yang memiliki digit _n<sub>1</sub>_ yang tidak habis dibagi _n<sub>2</sub>_ dan habis dibagi _n<sub>3</sub>_

catatan: _n<sub>1</sub>_, _n<sub>2</sub>_,  dan _n<sub>3</sub>_ merupakan inputan user

**Kriteria**:

**Input Format**: Berupa 3 kali inputan secara berurutan 

**Output Format**: Terdapat 2 output. Baris pertama menampilakan bilangan-bilangan yang sesuai dengan study case dengan dipisahkan tanda spasi " ". Baris kedua berisi banyak bilangan-bilangan yang muncul.

**Sample Input**

```
8
6
9
```

**Sample Output**

```
81 189 387 
3
```

## Study Case 2

Sebuah bioskop ingin mencetak tiket dengan sistem sederhana berdasarkan nama pelanggan, judul film, dan jumlah tiket yang dipesan. Buatlah sistem sederhana dengan prosedur python.

**Kriteria**:

**Input Format**: Berupa 3 kali inputan secara berurutan 

**Sample Input**

```
Budi
Rumah Melayang
6
```

**Sample Output**

```
Nama pemesan : Budi
Film yang dipilih : Rumah Melayang
Jumlah tiket : 6
```

## Study Case 3

Gunakan fungsi lambda untuk mengecek sebuah angka, pengecekan terdiri dari 3 tipe yaitu, positif, negatif dan nol.

**Kriteria**:

**Input Format**: Inputan angka 

**Sample Input 1**

```
3
```

**Sample Output 1**

```
Positif
```

**Sample Input 2**

```
-9
```

**Sample Output 2**

```
Positif
```

**Sample Input 3**

```
0
```

**Sample Output 3**

```
Nol
```



