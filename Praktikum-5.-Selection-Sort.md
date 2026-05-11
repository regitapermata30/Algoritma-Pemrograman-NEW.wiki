# Selection Sort dalam Python

## 1. Definisi Selection Sort
Selection Sort adalah algoritma pengurutan yang bekerja dengan cara memilih elemen terkecil (atau terbesar) dari daftar yang belum diurutkan, lalu menukarnya dengan elemen di posisi saat ini. Proses ini diulang untuk seluruh elemen dalam list hingga semua elemen terurut.

## 2. Cara Kerja Selection Sort
Prosesnya seperti ini :
1. Cari nilai terkecil dalam list.
2. Tukar nilai terkecil tersebut dengan elemen pertama.
3. Ulangi langkah 1 dan 2 untuk elemen-elemen berikutnya (dari indeks ke-1 dan seterusnya), hingga list terurut sepenuhnya.

![hippo](https://codingconnect.net/wp-content/uploads/2016/09/Selection-Sort.gif)
## 3. Ilustrasi Langkah demi Langkah
```python
[11, 25, 12, 22, 64]
```
**Langkah-langkahnya:**

1. Temukan elemen terkecil dari indeks 0 sampai akhir → 11
Tukar dengan elemen di indeks 0 → [11, 25, 12, 22, 64]
2. Temukan elemen terkecil dari indeks 1 sampai akhir → 12
Tukar dengan elemen di indeks 1 → [11, 12, 25, 22, 64]
3. Temukan elemen terkecil dari indeks 2 sampai akhir → 22
Tukar dengan elemen di indeks 2 → [11, 12, 22, 25, 64]
4. Temukan elemen terkecil dari indeks 3 sampai akhir → 25
Tukar dengan elemen di indeks 3 → [11, 12, 22, 25, 64]
5. Selesai! List sudah terurut.

## 4. Kelebihan dan Kekurangan Selection Sort
### Kelebihan
1. Sederhana dan Mudah Dipahami
2. Cocok untuk pemula karena algoritmanya mudah dimengerti tanpa perlu struktur data tambahan.
3. Tidak Membutuhkan Memori Tambahan (In-Place Sort)
4. Proses sorting dilakukan langsung di dalam array/lists, jadi tidak butuh array lain.
→ Space Complexity = O(1)
5. Performa Konsisten Jumlah perbandingan selalu sama, tak peduli data sudah terurut atau tidak.

### Kekurangan
1. Tidak Efisien untuk Data Besar
2. Jumlah Penukaran (swap) Tidak Optimal
3. Tidak Adaptif

## 5. Implementasi Selection Sort di Python
**Versi Ascending (Kecil ke Besar)**
```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_idx = i  # anggap elemen ke-i adalah yang terkecil
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        # Tukar posisi elemen terkecil ke posisi i
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr

# Contoh
data = [64, 25, 12, 22, 11]
print("Sebelum diurutkan:", data)
print("Setelah diurutkan:", selection_sort(data))
```
Output:
```
Sebelum diurutkan: [64, 25, 12, 22, 11]
Setelah diurutkan: [11, 12, 22, 25, 64]
```

**Versi Descending (Besar ke Kecil)**
```python
def selection_sort_desc(arr):
    n = len(arr)
    for i in range(n):
        max_idx = i
        for j in range(i + 1, n):
            if arr[j] > arr[max_idx]:
                max_idx = j
        arr[i], arr[max_idx] = arr[max_idx], arr[i]
    return arr

data = [64, 25, 12, 22, 11]
print("Descending:", selection_sort_desc(data))
```
Output:
```
Descending: [64, 25, 22, 12, 11]
```
## Latihan Soal
Urutkan nilai ulangan mahasiswa dari yang terkecil

Budi : 80,
Ica : 95,
Astuti : 87,
Dion : 90,
Joni : 70,
Susi : 88,
Ella : 82,
Edi : 96