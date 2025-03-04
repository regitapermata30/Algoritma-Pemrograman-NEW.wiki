# Outline
 
1. Definisi Rekursif dan Subprogram 
2. Konsep Rekursi  
3. Rekursi dalam Python  
4. Fungsi sebagai subprogram 
5. Latihan dan Studi Kasus  

## 1. Definisi Rekursif dan Subprogram

Apa Itu Rekursi?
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

## 2. Fungsi dalam  bahasa Python

Dalam Pyhton, fungsi dituliskan dengan statement `def`. Fungsi dapat ditulis serta dipanggil dalam format berikut:

```python
# Format pendefinisian fungsi
def nama_fungsi(parameterFormal1, parameterFormalN):
    # function body / process
    # function body / process
    # function body / process
    return returned_variable  # opsional, sesuai kebutuhan

# Format pemanggilan fungsi
var = nama_fungsi(parameterAktual1, parameterAktualN)  # jika ada return
nama_fungsi(parameterAktual1, parameterAktual)  # jika fungsi tidak mengembalikan nilai
```

Pada format di atas, dapat disimpulkan bahwa aturan dalam pendefinisian fungsi adalah sebagai berikut:

1. Gunakan statement `def` untuk mendefinisikan fungsi, diikuti dengan nama fungsi.
2. Setelah nama fungsi, tuliskan daftar nama parameter formal (nama variabel sebagai input fungsi) di dalam tanda kurung. Kemudian, diakhiri dengan tanda titik dua (:).
3. Badan fungsi (_function body_) adalah kode program untuk melakukan proses di dalam fungsi. Function body wajib terindentasi.
4. Pengembalian nilai (menggunakan statement `return`) dilakukan secara opsional (sesuaikan dengan proses apa yang ingin dilakukan). Statement return tidak selalu berada di akhir fungsi, namun perlu diingat bahwa fungsi akan langsung berhenti ketika mencapai syntax tersebut. Gunakan sesuai kebutuhan.

Sedangkan, aturan dalam pemanggilan fungsi adalah sebagai berikut:

1. Pemanggilan fungsi dilakukan dengan menuliskan nama fungsi (tanpa `def`), kemudian menuliskan daftar parameter aktual (nilai / variabel dari luar fungsi yang ingin di-passing ke fungsi).
2. Jika fungsi mengembalikan nilai, panggil fungsi untuk disimpan dalam variabel.
3. Jika fungsi tidak mengembalikan nilai, panggil fungsi tanpa disimpan dalam variabel.

Subbab-subbab selanjutnya menjelaskan jenis-jenis fungsi dalam Python.

## 2.1. Fungsi Dengan Pengembalian Nilai

Fungsi disebut sebagai fungsi dengan pengembalian nilai jika menggunakan kata kunci `return` untuk mengembalikan hasil dari suatu operasi. Berikut contohnya:

```python
# Fungsi untuk menghitung luas segitiga, jika diketahui panjang alas dan tingginya.
def luasSegitiga(alas, tinggi):
	result = 0.5*alas*tinggi
	return result
```
Pada fungsi tersebut, `result` memiliki arti bahwa fungsi `luasSegitiga` mengembalikan nilai dari variabel `result` ke program utama. Sehingga ketika memanggil fungsi tersebut, nilai dari variabel `result` perlu disimpan di dalam variabel di program utama seperti berikut:

```python
def luasSegitiga(alas, tinggi):
	result = 0.5*alas*tinggi
	return result

hasilLuas = luasSegitiga(10, 10)
print(f"Luas Segitiga: {hasilLuas}")
```

## 2.2. Fungsi Tanpa Pengembalian nilai

Fungsi tanpa pengembalian nilai adalah fungsi yang tidak memiliki `return` didalam body. Perhatikan conth beriku:

```python
def kategori_usia(umur):
    print(f"Usia Anda: {umur} tahun")

    # Menentukan kategori usia
    if umur < 0:
        print("Usia tidak valid!")
    elif 0 <= umur <= 5:
        print("Anda masih balita.")
        print("Jangan lupa banyak bermain dan belajar!")
    elif 6 <= umur <= 12:
        print("Anda masih anak-anak.")
        print("Tetap semangat belajar di sekolah!, jangan main aja")
    elif 13 <= umur <= 17:
        print("Anda seorang remaja.")
        print("Saatnya mengeksplorasi banyak hal baru.")
    elif 18 <= umur <= 25:
        print("Anda seorang dewasa muda.")
        print("Mulai bangun masa depan dan kembangkan keterampilan.")
    elif 26 <= umur <= 45:
        print("Anda seorang dewasa.")
        print("Fokus pada karier dan kehidupan keluarga.")
    elif 46 <= umur <= 60:
        print("Anda seorang paruh baya.")
        print("Perbanyak berdoa kepada tuhan yaa!")
    else:
        print("Anda seorang lansia.")
        print("Nikmati hidup dengan tenang dan sehat.")

    print("Terima kasih telah menggunakan layanan kami!\n")  

```
Perhatikan bahwa pada kode di atas, fungsi tidak mengembalikan nilai. Maka dari itu, tidak perlu disimpan dalam variabel. Namun, jika tetap memaksakan untuk menyimpannya ke variabel. Maka output yang ditampilkan akan ada dua, yaitu output dari fungsi itu sendiri dan `None`. Output `None` muncul karena fungsi tanpa pengembalian nilai sebenarnya masih mengembalikan nilai. Namun karena tidak ada nilai yang dikembalikan, maka fungsi tersebut mengembalikan nilai None (yangmana artinya adalah 'tidak ada').

## 2.3. Fungsi dengan Parameter dan Tanpa Parameter

Fungis dengan parameter adalah fungsi yang memiliki satau atau lebih paramter sebagai input dari fungsi tersebut (seperti beberapa contoh diatas). Namnu tidak semua fungsi memiliki parameter, ada saat dimana fungsi tidak perlu memiliki paramter yang disebut fungsitanpa parameter, berikut contohnya:

```python
def menuWarungWakJo():
    print("=======================")
    print("   Menu Warung Wak Jo  ")
    print("=======================")
    print("1. Kopi Hitam - Bikin Melek!")
    print("2. Es Kopi Susu - Bikin Adem!")
    print("3. Teh Manis - Bikin Senyum!")
    print("4. Roti Bakar - Temannya Ngopi!")
```
Fungsi di atas menggunakan fungsi tanpa pengembalian nilai. Fungsi tidaklah terbatas hanya di situ, fungsi tanpa parameter juga bisa mengembalikan nilai.

## 2.4. Fungsi dengan Parameter Wajib dan/atau Opsional

Parameter wajib adalah parameter yang harus diberikan nilai saat fungsi dipanggil dalam program utama. Sedangkan parameter opsional adalah parameter yang boleh tidak diisi, asalkan sudah memiliki nilai default saat fungsi didefinisikan. Jika parameter opsional tidak diberikan nilai saat pemanggilan fungsi, maka secara otomatis nilai default yang akan digunakan, perhatikan contoh program dibawah:

```python
def dataDiri(nama, nim, email="Belum punya, masih pakai surat merpati", kebangsaan="Warga Bumi Datar"):
    print("Data Diri Mahasiswa")
    print(f"Nama       : {nama}")
    print(f"NIM        : {nim}")
    print(f"Email      : {email}")
    print(f"Kebangsaan : {kebangsaan}")
    print()

# Pemanggilan fungsi dengan berbagai variasi
dataDiri("Ujang Saputra", 12345678) # boleh tidak diisi
dataDiri("Siti Aminah", 87654321, email="sitiaminah@mail.com") # boleh diisi
dataDiri("Budi Santoso", 11223344, kebangsaan="Indonesia", email="budi.santoso@kampus.ac.id") # posisinya boleh diubah
```
Pada kode di atas, `nama`, `nim` adalah parameter wajib, sedangkan `email`, dan `kebangsaan` adalah parameter opsional. Perhatikan bahwa:

Parameter opsional boleh tidak diisi.
Apabila parameter opsional diisi, maka wajib menuliskan nama parameter formal yang ingin diisi.
Ketika fungsi dipanggil, urutan posisi antar parameter opsional boleh diubah atau ditukar (namun, tidak antara parameter wajib).

## 3. Prosedur Dalam Bahasa Python

Dalam bahasa pemrograman Python, prosedur adalah fungsi tanpa nilai kembali (`return`) yang digunakan untuk menjalankan serangkaian instruksi tanpa mengembalikan hasil. Prosedur biasanya digunakan untuk mencetak output, mengubah data, atau menjalankan tugas tertentu dalam program. Prosedur dideklarasikan menggunakan kata kunci `def`, tetapi tidak menggunakan return untuk mengembalikan nilai.

## 3.1. Prosedur Dengan Parameter

```python
def sapa_nama(nama):
    print(f"Halo, {nama}! Selamat datang!")

sapa_nama("Budi")  # Output: Halo, Budi! Selamat datang!
```
Fungsi `sapa_nama(nama)` menerima satu parameter nama dan mencetak pesan yang sesuai.

## 3.2. Prosedur Tanpa Parameter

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



