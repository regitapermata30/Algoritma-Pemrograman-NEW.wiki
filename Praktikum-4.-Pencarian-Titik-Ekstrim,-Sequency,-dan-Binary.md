# Praktikum: Titik Ekstrem, Sequence, dan Binary dalam Python

Repositori ini berisi materi dan kode praktikum terkait Titik Ekstrem, Sequence, dan Binary dalam Python untuk mahasiswa Sains Data.

## 1. Titik Ekstrem dalam Python
### 1.1 Konsep
Titik ekstrem adalah titik di mana suatu fungsi mencapai nilai maksimum atau minimum dalam domain tertentu. Titik maksimum adalah titik di mana fungsi memiliki nilai terbesar dibandingkan titik-titik di sekitarnya, sedangkan titik minimum adalah titik di mana fungsi memiliki nilai terkecil dibandingkan titik-titik di sekitarnya.

Dalam analisis data, titik ekstrem sering digunakan untuk:
- Menentukan puncak atau lembah dalam grafik data.
- Mengidentifikasi perubahan tren dalam dataset.
- Menemukan nilai optimal dalam pemodelan matematis.

### 1.2 Implementasi dengan NumPy dan SciPy
```python
import numpy as np
from scipy.optimize import minimize

# Fungsi contoh f(x) = x^2 - 4x + 4
def f(x):
    return x**2 - 4*x + 4

# Mencari titik minimum
result = minimize(f, x0=0)  # x0 adalah tebakan awal
print(f"Titik minimum: x = {result.x[0]}, f(x) = {result.fun}")
```
#### Penjelasan:
- `import numpy as np` dan `from scipy.optimize import minimize` digunakan untuk mengimpor pustaka yang diperlukan.
- Fungsi `f(x)` mendefinisikan fungsi kuadrat.
- `minimize(f, x0=0)` mencari nilai minimum fungsi dengan tebakan awal `x0=0` menggunakan metode optimasi.
- `result.x[0]` menyimpan nilai x saat fungsi mencapai minimum.
- `result.fun` menyimpan nilai fungsi pada titik minimum.

## 2. Sequence dalam Python
### 2.1 Konsep
Sequence adalah struktur data yang menyimpan kumpulan elemen dalam urutan tertentu. Python memiliki beberapa tipe sequence utama:
- **List**: Struktur data yang dapat diubah (mutable) dan dapat menyimpan berbagai tipe data.
- **Tuple**: Mirip dengan list tetapi bersifat immutable (tidak dapat diubah setelah dideklarasikan).
- **Range**: Digunakan untuk menghasilkan urutan angka secara efisien.
- **String**: Sekumpulan karakter yang diindeks seperti sequence lainnya.

Sequence sering digunakan dalam pemrograman untuk menyimpan dan memproses data dalam bentuk daftar atau urutan elemen yang memiliki keteraturan.

### 2.2 Contoh Implementasi
```python
# List
my_list = [1, 2, 3, 4, 5]
print(my_list[2])  # Mengakses elemen ke-3

# Tuple
my_tuple = (10, 20, 30)
print(my_tuple[1])

# String
my_string = "Python"
print(my_string[:3])  # Mengambil substring "Pyt"
```
#### Penjelasan:
- `my_list = [1, 2, 3, 4, 5]` adalah list yang menyimpan beberapa angka yang dapat diubah atau dimanipulasi.
- `print(my_list[2])` mengakses elemen indeks ke-2 (nilai 3).
- `my_tuple = (10, 20, 30)` adalah tuple yang bersifat immutable, tidak dapat dimodifikasi setelah dibuat.
- `print(my_tuple[1])` mengakses elemen indeks ke-1 (nilai 20).
- `my_string = "Python"` adalah string yang merupakan sequence karakter.
- `print(my_string[:3])` mengambil substring dari indeks 0 hingga 2 (hasil: "Pyt").

## 3. Binary dalam Python
### 3.1 Konsep
Bilangan biner adalah sistem bilangan yang hanya menggunakan dua angka, yaitu 0 dan 1. Dalam Python, bilangan biner direpresentasikan dengan prefix `0b`. Python juga menyediakan operasi bitwise yang memungkinkan manipulasi langsung terhadap bit-bit dalam representasi biner angka.

Operasi bitwise meliputi:
- **AND (`&`)**: Menghasilkan 1 jika kedua bit bernilai 1, selain itu 0.
- **OR (`|`)**: Menghasilkan 1 jika salah satu atau kedua bit bernilai 1.
- **XOR (`^`)**: Menghasilkan 1 jika hanya salah satu bit yang bernilai 1.
- **Left Shift (`<<`)**: Menggeser bit ke kiri, mengalikan angka dengan 2.
- **Right Shift (`>>`)**: Menggeser bit ke kanan, membagi angka dengan 2.

### 3.2 Contoh Implementasi
```python
# Representasi biner
num = 10
print(bin(num))  # Output: 0b1010

# Operasi bitwise
print(10 & 4)  # AND
print(10 | 4)  # OR
print(10 ^ 4)  # XOR
print(10 << 1) # Left shift
print(10 >> 1) # Right shift
```
#### Penjelasan:
- `bin(num)` mengonversi angka desimal ke biner.
- `10 & 4` (AND): 1010 & 0100 = 0000 (hasil: 0), karena tidak ada bit yang bernilai 1 pada posisi yang sama.
- `10 | 4` (OR): 1010 | 0100 = 1110 (hasil: 14), karena salah satu bit memiliki nilai 1.
- `10 ^ 4` (XOR): 1010 ^ 0100 = 1110 (hasil: 14), karena hanya salah satu bit yang bernilai 1.
- `10 << 1` (left shift): Geser bit ke kiri satu posisi, hasilnya 10100 (20 dalam desimal).
- `10 >> 1` (right shift): Geser bit ke kanan satu posisi, hasilnya 0101 (5 dalam desimal).

## 4. Petunjuk Praktikum
### 4.1 Langkah-Langkah
1. Jalankan kode di atas pada Jupyter Notebook atau Python interpreter.
2. Modifikasi kode untuk memahami konsep lebih lanjut.
3. Terapkan titik ekstrem dalam analisis dataset nyata.
4. Gunakan sequence untuk menyimpan dan mengelola data dengan lebih efektif.
5. Gunakan operasi biner untuk manipulasi data tingkat rendah dalam proyek yang memerlukan efisiensi tinggi.

---

**Silakan fork dan eksplorasi lebih lanjut!**
