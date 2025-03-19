**Pencarian Nilai Ekstrem**, **Sequential Search**, dan **Binary Search**.

---

## **1. Pencarian Nilai Ekstrem (Extreme Value Search)**
### **Definisi**
Pencarian nilai ekstrem adalah proses untuk menemukan elemen dengan nilai terbesar (maksimum) atau terkecil (minimum) dalam suatu kumpulan data.

### **Konsep**
- **Nilai maksimum** adalah elemen terbesar di antara semua elemen dalam data.  
- **Nilai minimum** adalah elemen terkecil di antara semua elemen dalam data.  

### **Cara Kerja**
- Bandingkan setiap elemen dengan nilai maksimum/minimum sementara.  
- Jika elemen yang diperiksa lebih besar dari nilai maksimum sementara, perbarui nilai maksimum.  
- Jika elemen yang diperiksa lebih kecil dari nilai minimum sementara, perbarui nilai minimum.  

### 🔹 Metode Iterasi Manual (Dasar)
```python
def find_extreme(data):
    maksimum = data[0]
    minimum = data[0]

    for nilai in data:
        if nilai > maksimum:
            maksimum = nilai
        if nilai < minimum:
            minimum = nilai

    return maksimum, minimum

data = [34, 12, 89, 23, 67, 34]
maks, mins = find_extreme(data)

print(f"Nilai Maksimum: {maks}")
print(f"Nilai Minimum: {mins}")
```

---

### 🔹 Menggunakan `max()` dan `min()` (Cara Praktis)
```python
data = [15, 42, 8, 99, 23]

print("Nilai Maksimum:", max(data))
print("Nilai Minimum:", min(data))
```

---

### 🔹 Pencarian Nilai Ekstrem pada Array Multidimensi (Numpy)
```python
import numpy as np

data = np.array([
    [4, 9, 2],
    [6, 1, 8],
    [5, 3, 7]
])

print("Nilai Maksimum:", np.max(data))
print("Nilai Minimum:", np.min(data))

# Posisi indeks nilai ekstrem
print("Indeks Maksimum:", np.unravel_index(np.argmax(data), data.shape))
print("Indeks Minimum:", np.unravel_index(np.argmin(data), data.shape))
```

---

## **2. Sequential Search (Pencarian Berurutan)**
### **Definisi**
Sequential search adalah metode pencarian yang dilakukan dengan memeriksa elemen satu per satu secara berurutan hingga ditemukan elemen yang sesuai atau hingga semua elemen telah diperiksa.

![hippo](https://miro.medium.com/v2/resize:fit:810/1*mSRDuXonYS3-hjPQe0RAVQ.gif)
### **Konsep**
- Mulai dari elemen pertama, periksa setiap elemen satu per satu.  
- Jika elemen yang diperiksa sama dengan elemen yang dicari, pencarian selesai.  
- Jika sudah mencapai akhir data tanpa menemukan elemen tersebut, berarti elemen tidak ada di dalam data.  


### **Kelebihan dan Kekurangan**
✅ Cocok untuk data yang **tidak terurut**.  
✅ Sederhana dan mudah dipahami.  
❌ Kurang efisien untuk data besar karena harus memeriksa semua elemen.  

### 🔹 Contoh Implementasi:
```python
def sequential_search(data, target):
    for i in range(len(data)):
        if data[i] == target:
            return i  # Indeks ditemukan
    return -1  # Jika tidak ditemukan

data = [10, 25, 30, 45, 50]
target = 30

hasil = sequential_search(data, target)
if hasil != -1:
    print(f"Data {target} ditemukan di indeks {hasil}")
else:
    print(f"Data {target} tidak ditemukan")
```

**Output:**  
```
Data 30 ditemukan di indeks 2
```
---

## **3. Binary Search (Pencarian Biner)**
### **Definisi**
Binary search adalah metode pencarian yang lebih efisien dengan prinsip **membagi data menjadi dua bagian** pada setiap langkah pencarian. Metode ini hanya bisa digunakan pada **data yang sudah terurut**.

![hippo](https://codepumpkin.com/wp-content/uploads/2017/10/binary-search.gif)

### **Konsep**
- Tentukan batas awal (kiri) dan akhir (kanan).  
- Temukan elemen tengah.  
- Bandingkan elemen tengah dengan target:  
  - Jika nilai tengah = target → Data ditemukan.  
  - Jika target < nilai tengah → Pencarian berlanjut di bagian kiri.  
  - Jika target > nilai tengah → Pencarian berlanjut di bagian kanan.  
- Ulangi hingga data ditemukan atau batas pencarian habis.  

### **Kelebihan dan Kekurangan**
✅ **Jauh lebih cepat** dibanding sequential search pada dataset besar.  
✅ Efektif untuk dataset yang **sudah terurut**.  
❌ Hanya berfungsi jika data dalam keadaan **terurut**.  


## 📌 **Studi Kasus**
Misalkan kita memiliki data berikut:

```
Data: [3, 8, 15, 20, 27, 35, 42] 
```

Kita akan mencari angka **27** menggunakan metode **Binary Search**.

---

## 🔎 **Langkah-Langkah Perhitungan Manual Binary Search**  

### 🟠 **Langkah 1: Tentukan Batas Awal dan Akhir**
- Batas awal (**left**) = Indeks 0  
- Batas akhir (**right**) = Indeks 6  
- Cari elemen tengah:  

$\text{mid} = \frac{\text{left} + \text{right}}{2} = \frac{0 + 6}{2} = 3$

➡️ **Elemen tengah** adalah **20** (data pada indeks 3).  

### 🟠 **Langkah 2: Bandingkan Elemen Tengah dengan Target**
- Target = 27  
- Elemen tengah = 20  
Karena **27 > 20**, lanjut ke **sebelah kanan**.

**Update batas baru:**  
- Batas awal (**left**) = 4  
- Batas akhir (**right**) = 6  

---

### 🟠 **Langkah 3: Cari Elemen Tengah Baru**

$\text{mid} = \frac{4 + 6}{2} = 5$

➡️ **Elemen tengah** adalah **35** (data pada indeks 5).  

### 🟠 **Langkah 4: Bandingkan Elemen Tengah dengan Target**
- Target = 27  
- Elemen tengah = 35  
Karena **27 < 35**, lanjut ke **sebelah kiri**.

**Update batas baru:**  
- Batas awal (**left**) = 4  
- Batas akhir (**right**) = 4  

---

### 🟠 **Langkah 5: Cari Elemen Tengah Baru**

$\text{mid} = \frac{4 + 4}{2} = 4 $

➡️ **Elemen tengah** adalah **27** (data pada indeks 4).

✅ **Data ditemukan di indeks 4**.  

---

## 📋 **Ringkasan Langkah**
| Langkah | Left | Right | Mid | Elemen Tengah | Tindakan |
|:---------|:-----|:-------|:----|:---------------|:-----------|
| 1          | 0    | 6      | 3  | 20             | Geser ke kanan |
| 2          | 4    | 6      | 5  | 35             | Geser ke kiri |
| 3          | 4    | 4      | 4  | 27             | **Ditemukan** |

---

## 💻 **Implementasi Python**
```python
def binary_search(data, target):
    left, right = 0, len(data) - 1

    while left <= right:
        mid = (left + right) // 2

        if data[mid] == target:
            return mid
        elif data[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1

# Data yang sudah diurutkan
data = [3, 8, 15, 20, 27, 35, 42]
target = 27

hasil = binary_search(data, target)

if hasil != -1:
    print(f"Data {target} ditemukan di indeks {hasil}")
else:
    print(f"Data {target} tidak ditemukan")
```

### ✅ **Output**
```
Data 27 ditemukan di indeks 4
```


---

## 📋 **Perbandingan Metode Pencarian**

| Aspek                | Pencarian Nilai Ekstrem | Sequential Search | Binary Search |
|:---------------------|:-----------------------:|:------------------:|:--------------:|
| **Data Harus Terurut** | ❌ Tidak perlu           | ❌ Tidak perlu       | ✅ Harus terurut |
| **Efisiensi**          | Kurang efisien untuk data besar | Kurang efisien untuk data besar | Sangat efisien untuk data besar |
| **Cocok untuk**        | Semua jenis data         | Dataset kecil hingga sedang   | Dataset besar dan terurut |

---

## 📚 **Contoh Kasus Penggunaan**
1. **Pencarian Nilai Ekstrem** → Mencari suhu tertinggi atau terendah dalam data cuaca.  
2. **Sequential Search** → Mencari data siswa dalam daftar absen yang belum diurutkan.  
3. **Binary Search** → Mencari harga saham tertentu dalam daftar harga yang sudah terurut.  