# Outline
 
1. Definisi Fungsi
2. Struktur Penulisan Fungsi
3. Contoh Deklarasi Fungsi
4. Pemanggilan Fungsi

## 1. Definisi Fungsi

Fungsi (_function_) dalam bahasa pemrograman merupakan sebuah blok kode yang dirancang untuk melakukan tugas tertentu secara berulang-kali dengan cara memanggil namanya. Fungsi biasanya membutuhkan input (tapi tidak selalu), melakukan suatu proses, kemudian mengembalikan (return) atau menampilkan hasil prosesnya. Maka dari itu, fungsi juga biasanya disebut sub-program atau sub-routine karena memenuhi definisi dari program, hanya saja fungsi terletak di dalam program utama. Fungsi dapat bersifat **built-in** (bawaan bahasa pemrograman) atau **user-defined** (dibuat oleh pengguna).

![](https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/raw/master/images/function%20in%20programming.png)

Ada beberapa keuntungan mengunakan atau membuat fungsi:
1. Menggunakan kembali kode program tanpa menulisnya ulang.
2. Mempermudah dalam membaca program.
3. Dapat memecah-mecah program yang kompleks, dimana setiap langkah-langkahnya dapat didefinisikan fungsinya sendiri-sendiri.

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

## 2.1 Fungsi Dengan Pengembalian Nilai

Fungsi disebut sebagai fungsi dengan pengembalian nilai jika menggunakan kata kunci `return` untuk mengembalikan hasil dari suatu operasi. Berikut contohnya:

```python
# Fungsi untuk menghitung luas segitiga, jika diketahui panjang alas dan tingginya.
def luasSegitiga(alas, tinggi):
	result = 0.5*alas*tinggi
	return result
```