# Outline
 
1. Definisi Fungsi
2. Struktur Penulisan Fungsi
3. Contoh Deklarasi Fungsi
4. Pemanggilan Fungsi

## 1. Definisi Fungsi

Fungsi (_function_) dalam bahasa pemrograman merupakan sebuah blok kode yang dirancang untuk melakukan tugas tertentu secara berulang-kali dengan cara memanggil namanya. Fungsi biasanya membutuhkan input (tapi tidak selalu), melakukan suatu proses, kemudian mengembalikan (return) atau menampilkan hasil prosesnya. Maka dari itu, fungsi juga biasanya disebut sub-program atau sub-routine karena memenuhi definisi dari program, hanya saja fungsi terletak di dalam program utama. Fungsi dapat bersifat **built-in** (bawaan bahasa pemrograman) atau **user-defined** (dibuat oleh pengguna).
![](https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/raw/master/images/function%20in%20programming.png)

Ada beberapa keuntungan mengunakan atau membuat fungsi:
1. Menghemat Waktu (Bisa Dipakai Berulang Kali)
2. Memudahkan Perbaikan (Gampang Diperbaiki Jika Ada Kesalahan)
3. Membantu Membagi Tugas (Lebih Terstruktur & Teratur)

## 2. Fungsi dalam  bahasa Python

Dalam Pyhton, fungsi dituliskan dengan statement <code>def</code>. Fungsi dapat ditulis sera diapnggil dalam format berikut:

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

