# **Tipe Bentukan Data dan Array dalam Python**

## **1. Definisi Tipe Data**

### **1.1 List**
#### **Definisi**
List adalah struktur data yang dapat menyimpan berbagai jenis data dalam satu variabel. List bersifat **mutable**, artinya elemen di dalamnya bisa diubah setelah dibuat.

#### **Macam-Macam Operasi pada List**
1. **Indexing** (Mengakses Elemen)
   - Elemen dalam list bisa diakses menggunakan indeks, mulai dari 0 untuk elemen pertama.
   ```python
   buah = ["apel", "mangga", "pisang"]
   print(buah[0])  # Output: apel
   ```
   
2. **Slicing** (Mengambil Potongan Data)
   - Kita bisa mengambil bagian tertentu dari list menggunakan slicing.
   ```python
   angka = [10, 20, 30, 40, 50]
   print(angka[1:4])  # Output: [20, 30, 40]
   ```
   
3. **Fungsi Built-in dalam List**
   | Fungsi | Kegunaan |
   |--------|----------|
   | `append(x)` | Menambahkan elemen `x` ke akhir list |
   | `insert(i, x)` | Menyisipkan elemen `x` pada indeks `i` |
   | `remove(x)` | Menghapus elemen `x` pertama yang ditemukan |
   | `pop(i)` | Menghapus elemen pada indeks `i` dan mengembalikannya |
   | `sort()` | Mengurutkan elemen list |
   | `reverse()` | Membalik urutan elemen list |
   
   **Contoh:**
   ```python
   data = [3, 1, 4, 1, 5]
   data.append(9)
   data.sort()
   print(data)  # Output: [1, 1, 3, 4, 5, 9]
   ```

---

### **1.2 Tuple**
#### **Definisi**
Tuple mirip dengan list, tetapi bersifat **immutable** (tidak bisa diubah setelah dibuat). Tuple lebih cepat dan lebih hemat memori dibandingkan list.

#### **Macam-Macam Operasi pada Tuple**
1. **Indexing**
   ```python
   angka = (10, 20, 30)
   print(angka[1])  # Output: 20
   ```
   
2. **Slicing**
   ```python
   data = (1, 2, 3, 4, 5)
   print(data[1:4])  # Output: (2, 3, 4)
   ```

3. **Fungsi Built-in dalam Tuple**
   | Fungsi | Kegunaan |
   |--------|----------|
   | `count(x)` | Menghitung jumlah kemunculan `x` dalam tuple |
   | `index(x)` | Mengembalikan indeks pertama dari `x` |
   
   **Contoh:**
   ```python
   data = (5, 10, 15, 10, 20)
   print(data.count(10))  # Output: 2
   print(data.index(15))  # Output: 2
   ```

---

### **1.3 Dictionary**
#### **Definisi**
Dictionary menyimpan data dalam bentuk **key-value** dan bersifat **mutable**.

#### **Macam-Macam Operasi pada Dictionary**
1. **Indexing (Mengakses Nilai dengan Key)**
   ```python
   mahasiswa = {"nama": "Budi", "umur": 20}
   print(mahasiswa["nama"])  # Output: Budi
   ```
   
2. **Menambahkan atau Mengubah Data**
   ```python
   mahasiswa["jurusan"] = "Informatika"
   ```
   
3. **Fungsi Built-in dalam Dictionary**
   | Fungsi | Kegunaan |
   |--------|----------|
   | `keys()` | Mengembalikan semua key dalam dictionary |
   | `values()` | Mengembalikan semua nilai dalam dictionary |
   | `items()` | Mengembalikan semua pasangan key-value |
   | `pop(x)` | Menghapus item dengan key `x` |
   
   **Contoh:**
   ```python
   print(mahasiswa.keys())  # Output: dict_keys(['nama', 'umur', 'jurusan'])
   ```

---

### **1.4 Set**
#### **Definisi**
Set adalah kumpulan elemen unik yang **tidak memiliki indeks** dan **tidak berurutan**.

#### **Macam-Macam Operasi pada Set**
1. **Menambahkan Elemen**
   ```python
   angka = {1, 2, 3}
   angka.add(4)
   ```
   
2. **Operasi Himpunan**
   ```python
   a = {1, 2, 3}
   b = {3, 4, 5}
   print(a.union(b))  # Output: {1, 2, 3, 4, 5}
   ```
   
---

## **2. Definisi Array**
Array dalam Python dapat dibuat menggunakan **NumPy**, yang lebih cepat dan efisien daripada list biasa.

#### **Macam-Macam Operasi pada NumPy Array**
1. **Indexing dan Slicing**
   ```python
   import numpy as np
   data = np.array([10, 20, 30, 40])
   print(data[2])  # Output: 30
   print(data[:3])  # Output: [10 20 30]
   ```
2. **Operasi Matematika**
   ```python
   data = np.array([1, 2, 3, 4])
   print(data + 2)  # Output: [3 4 5 6]
   print(data * 2)  # Output: [2 4 6 8]
   ```
3. **Fungsi Built-in dalam NumPy**
   | Fungsi | Kegunaan |
   |--------|----------|
   | `np.mean(x)` | Menghitung rata-rata dari array `x` |
   | `np.max(x)` | Mengembalikan nilai maksimum dari array `x` |
   | `np.min(x)` | Mengembalikan nilai minimum dari array `x` |
   | `np.sum(x)` | Menjumlahkan semua elemen dalam array `x` |
   
---
<h2><strong>Tabel Perbedaan Tipe Bentukan Data dalam Python</strong></h2>

Tipe Data | Mutable/Immutable | Mendukung Indexing | Mendukung Slicing | Mendukung Duplicate Data | Struktur Penyimpanan | Kelebihan | Kekurangan
-- | -- | -- | -- | -- | -- | -- | --
List | Mutable  ✅ | ✅ (Ya) | ✅ (Ya) | ✅ (Ya) | Berupa urutan elemen | Fleksibel, bisa diubah, banyak fungsi bawaan | Lebih lambat dibanding array NumPy
Tuple | Immutable  ❌ | ✅ (Ya) | ✅ (Ya) | ✅ (Ya) | Berupa urutan elemen | Lebih cepat dari list, lebih hemat memori | Tidak bisa diubah setelah dibuat
Dictionary | Mutable  ✅ | ❌ (Tidak, akses dengan key) | ❌ (Tidak) | ❌ (Tidak, key harus unik) | Key-Value Pair | Akses cepat, mudah digunakan untuk pencarian data | Tidak bisa diakses dengan indeks angka
Set | Mutable  ✅ | ❌ (Tidak) | ❌ (Tidak) | ❌ (Tidak, elemen harus unik) | Kumpulan elemen unik | Operasi himpunan cepat, otomatis menghapus duplikasi | Tidak bisa indexing dan slicing
Array (NumPy) | Mutable ✅ | ✅ (Ya) | ✅ (Ya) | ✅ (Ya) | Seperti list tetapi lebih efisien | Performa tinggi untuk perhitungan numerik | Harus mengimpor NumPy terlebih dahulu
---

## **3. Tipe Bentukan (User-Defined Data Type) di Python**

### 📌 3.1. Apa itu Tipe Bentukan?

Tipe bentukan adalah **tipe data yang didefinisikan sendiri oleh pengguna (programmer)**.  
Di Python, ini biasanya dibuat menggunakan **class**.  
Dengan class, kita bisa membuat struktur data yang sesuai kebutuhan, seperti `Mahasiswa`, `Produk`, `Titik2D`, dll.

---

### 🧱 3.2. Struktur Dasar Class di Python

```python
class NamaClass:
    def __init__(self, atribut1, atribut2):
        self.atribut1 = atribut1
        self.atribut2 = atribut2

    def method(self):
        # aksi/metode
        pass
```

---

###🎓 3.3. Contoh: Tipe Bentukan untuk Mahasiswa

```python
class Mahasiswa:
    def __init__(self, nama, nim, jurusan):
        self.nama = nama
        self.nim = nim
        self.jurusan = jurusan

    def tampilkan_info(self):
        print(f"Nama: {self.nama}")
        print(f"NIM: {self.nim}")
        print(f"Jurusan: {self.jurusan}")
```

#### ✅ Contoh Penggunaan:

```python
mhs1 = Mahasiswa("Rizal Rahman", "12345678", "Teknik Informatika")
mhs1.tampilkan_info()
```

---

### 📍 3.4. Contoh Lain: Tipe Bentukan untuk Titik 2D

```python
class Titik2D:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def hitung_jarak(self, titik_lain):
        return ((self.x - titik_lain.x)**2 + (self.y - titik_lain.y)**2)**0.5
```

#### ✅ Contoh Penggunaan:

```python
t1 = Titik2D(0, 0)
t2 = Titik2D(3, 4)
print("Jarak antar titik:", t1.hitung_jarak(t2))  # Output: 5.0
```

---

### 🔎 3.5. Keuntungan Menggunakan Tipe Bentukan

- Menyederhanakan program kompleks  
- Bisa digunakan ulang (reusable)  
- Mempermudah organisasi data  
- Dasar dari pemrograman berorientasi objek (OOP)  

---

### 📚 3.6. Istilah Penting

| Istilah     | Penjelasan                                  |
|-------------|----------------------------------------------|
| `class`     | Cetakan/kerangka untuk membuat objek         |
| `__init__`  | Fungsi khusus untuk inisialisasi (constructor) |
| `self`      | Merujuk pada objek itu sendiri               |
| atribut     | Variabel yang dimiliki oleh class            |
| method      | Fungsi yang dimiliki oleh class              |

---

## **4. Latihan Studi Kasus**
1. **Data Mahasiswa**: Budi adalah seorang mahasiswa yang ingin menyimpan data teman-temannya dalam bentuk dictionary. Dia ingin menambahkan nama, umur, dan jurusan teman-temannya, serta mengupdate data jika ada perubahan.
2. **Pengolahan Nilai Siswa**: Seorang guru memiliki daftar nilai siswa dalam list. Guru tersebut ingin mencari nilai rata-rata, nilai tertinggi, dan urutan nilai dari terkecil ke terbesar.
3. **Analisis Suhu Harian**: Sebuah stasiun cuaca mencatat suhu harian selama sebulan menggunakan array NumPy. Mereka ingin mengetahui suhu rata-rata, suhu tertinggi, dan tren suhu dalam beberapa hari terakhir.

