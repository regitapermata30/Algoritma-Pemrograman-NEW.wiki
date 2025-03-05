# Outline
 
1. Definisi Rekursif dan Subprogram 
2. Konsep Rekursi  
3. Rekursi dalam Python  
4. Fungsi sebagai subprogram 
5. Latihan dan Studi Kasus  

## 1. Definisi Rekursif dan Subprogram

*Apa Itu Rekursi?*
---
Rekursi adalah teknik pemrograman di mana suatu fungsi memanggil dirinya sendiri untuk menyelesaikan masalah yang lebih kecil dari masalah awalnya. Rekursi sering digunakan dalam penyelesaian masalah yang bersifat hierarkis atau berulang, seperti perhitungan faktorial dan deret Fibonacci. 

Contoh konsep rekursi: 
- Matematika :  Faktorial dari n didefisinisikan sebagai 𝑛! = 𝑛 𝑋 (𝑛-1)!, di mana (𝑛 −1)!, Adalah pemanggilan fungsi yang sama dengan input yang lebih kecil 
- Struktur Data: Pohon biner dapat diproses menggunakan rekursi karena setiap simpul (node) memiliki subpohon yang dapat diproses dengan cara yang sama. 

*Apa itu Subprogram?* 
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

**1. Rekursi Langsung**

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
```
#Output
5 
4 
3 
2 
1 
Selesai! 
```
**2. Rekursi Tidak Langsung**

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
```
#Output
A memanggil B dengan n=4 
B memanggil A dengan n=3 
A memanggil B dengan n=2 
B memanggil A dengan n=1 
```
## 2.2. Basis Kasus dan Rekursi Berhingga 

**1. Basis Kasus**

Basis kasus adalah kondisi yang menghentikan rekursi, sehingga fungsi tidak akan terus menerus memanggil dirinya sendiri tanpa akhir. Tanpa basis kasus, rekursi akan berjalan tak terbatas dan menyebabkan error (stack overflow).

**2. Rekursi Berhingga**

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

**1. Faktorial dari n (ditulis sebagai n!) didefinisikan sebagai :** 

Dengan basis kasus: 

![image](https://github.com/user-attachments/assets/c0ff70df-f8ab-4b4a-99b1-d2ced7722b1d)

Contoh:
```python
def faktorial(n): 
    if n == 0:  # Basis kasus 
        return 1 
    else: 
        return n * faktorial(n - 1)  # Pemanggilan rekursif 
 
print(faktorial(5))  # Output: 120
```

Fungsi faktorial_iteratif(n) digunakan untuk menghitung faktorial dari bilangan n secara iteratif. Faktorial dari n, yang ditulis sebagai n!, didefinisikan sebagai hasil perkalian semua bilangan dari 1 hingga n. Dalam fungsi ini, variabel hasil diinisialisasi dengan nilai 1, kemudian perulangan for digunakan untuk mengalikan hasil dengan setiap bilangan dari 1 hingga n. Setelah perulangan selesai, nilai hasil dikembalikan sebagai output. Sebagai contoh, jika kita memanggil faktorial_iteratif(5), maka hasilnya adalah 5! = 5 × 4 × 3 × 2 × 1 = 120. Pendekatan iteratif ini lebih efisien dibandingkan dengan rekursi dalam hal penggunaan memori karena tidak memerlukan pemanggilan fungsi berulang kali.

**2. Deret Fibonacci dengan Rekursi**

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

Fungsi fibonacci_iteratif(n) digunakan untuk menghitung bilangan Fibonacci ke-n secara iteratif. Deret Fibonacci didefinisikan dengan F(0) = 0, F(1) = 1, dan untuk n ≥ 2, berlaku rumus F(n) = F(n-1) + F(n-2). Jika n adalah 0 atau 1, fungsi langsung mengembalikan nilai tersebut. Untuk n ≥ 2, dua variabel a dan b digunakan untuk menyimpan dua bilangan Fibonacci sebelumnya, yang diperbarui dalam perulangan for hingga mencapai n. Sebagai contoh, jika kita memanggil fibonacci_iteratif(6), hasilnya adalah 8, karena urutan Fibonacci hingga n = 6 adalah 0, 1, 1, 2, 3, 5, 8. Pendekatan iteratif ini lebih efisien dibandingkan dengan rekursi karena tidak menyebabkan tumpukan pemanggilan fungsi yang berlebihan.

## 3.2. Perbandingan Rekursi dan Iterasi

Beberapa masalah yang dapat diselesaikan dengan rekursi juga bisa diselesaikan dengan iterasi (pengulangan for atau while). 

**Faktorial dengan Iterasi**

```python
def faktorial_iteratif(n): 
    hasil = 1 
    for i in range(1, n + 1): 
        hasil *= i 
    return hasil 
 
print(faktorial_iteratif(5))  # Output: 120 
```

**Fibonacci dengan Iterasi**

```python
def fibonacci_iteratif(n): 
    if n == 0: 
        return 0 
    elif n == 1: 
        return 1 
    a, b = 0, 1 
    for _ in range(2, n + 1): 
        a, b = b, a + b 
    return b 
 
print(fibonacci_iteratif(6))  # Output: 8
```

## 4. Fungsi sebagai Subprogram

## 4.1. Apa itu Subprogram?

Subprogram adalah bagian dari kode yang memiliki tugas tertentu dan dapat dipanggil dari bagian lain dalam program. Subprogram membuat kode lebih modular, mudah dibaca, dan dapat digunakan kembali. 
Di Python,  Subprogram dapat berbentuk fungsi yang didefinisikan dengan def.

## 4.2. Menggunakan Fungsi sebagai Subprogram

Fungsi dalam Python bisa digunakan sebagai subprogram untuk membagi kode menjadi bagianbagian yang lebih kecil dan lebih terorganisir. 

**Contoh 1:  Fungsi sebagai Subprogram**
```python
#Input 
def luas_persegi(sisi): 
    return sisi * sisi  # Menghitung luas persegi 
def cetak_hasil(sisi): 
    luas = luas_persegi(sisi)  # Memanggil subprogram lain 
    print(f"Luas persegi dengan sisi {sisi} adalah {luas}") 
cetak_hasil(4) 
```
```
Output
Luas persegi dengan sisi 4 adalah 16
```
Pada contoh ini, luas_persegi() berfungsi sebagai subprogram yang dipanggil oleh cetak_hasil().

## 4.3. Subprogram dengan Parameter dan Return Value

Fungsi dapat menerima parameter sebagai input dan mengembalikan nilai output menggunakan return.

**Contoh 2 : Subprogram dengan Parameter**

```python
#Input 
def hitung_total(harga, jumlah): 
    return harga * jumlah  # Mengembalikan total harga 
def cetak_total(nama_barang, harga, jumlah): 
    total = hitung_total(harga, jumlah)  # Memanggil fungsi lain 
    print(f"Total harga {jumlah} {nama_barang} adalah Rp{total}") 
cetak_total("Buku", 20000, 3)  
```
```
Output
Total harga 3 Buku adalah Rp60000 
```

Di sini, hitung_total() berfungsi sebagai subprogram yang membantu cetak_total().

## 4.4. Subprogram dalam Rekursi

Subprogram juga bisa digunakan untuk membantu proses rekursi dengan memecah masalah ke dalam beberapa fungsi.

**Contoh 3: Rekursi dengan Subprogram**

```python
#Input 
def pangkat(a, b):  # Rekursi menghitung a^b 
    if b == 0: 
        return 1 
    return a * pangkat(a, b - 1) 
def cetak_pangkat(a, b): 
    hasil = pangkat(a, b)  # Memanggil fungsi rekursif 
    print(f"{a}^{b} = {hasil}") 
cetak_pangkat(2, 3) 
```
```
Output
2^3 = 8
```

Pada contoh ini, pangkat() adalah fungsi rekursif yang dipanggil dalam cetak_pangkat().


# Latihan Soal
## Study Case 1

**Mencetak Bilangan Mundur**

Gunakan rekursi untuk mencetak angka dari n ke 1.

catatan: 
- Gunakan fungsi rekursif untuk menyelesaikan soal ini.
- Pastikan ada kondisi dasar untuk menghentikan rekursi.
- Parameter n adalah bilangan bulat positif.

**Sample Output**

```
5
4
3
2
1
```

## Study Case 2

**Mencari Bilangan Terbesar dalam List dengan Rekursi**

Buatlah fungsi rekursif yang mencari bilangan terbesar dalam sebuah list.

catatan: 
- Gunakan rekursi untuk menemukan bilangan terbesar dalam list.
- Pastikan ada kondisi dasar untuk menghentikan rekursi.
- List berisi bilangan bulat positif.

**Sample Output**

```
8
```

## Study Case 3

**Penyusunan Kata dari Kombinasi Huruf (Anagram)**

Buatlah fungsi rekursif untuk menghasilkan semua kemungkinan anagram dari sebuah kata.

catatan: 
- Gunakan rekursi untuk menyusun semua kemungkinan anagram dari sebuah kata.
- Pastikan ada kondisi dasar untuk menghentikan rekursi.
- Kata yang diberikan hanya terdiri dari huruf unik.

**Sample Output**

```
abc
acb
bac
bca
cab
cba
```



