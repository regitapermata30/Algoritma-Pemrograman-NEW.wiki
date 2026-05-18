### 🔍 Apa itu Insertion Sort?
**Insertion Sort** adalah salah satu algoritma sorting (pengurutan) sederhana yang bekerja seperti saat kita **menyusun kartu di tangan**. Kita ambil satu per satu elemen, lalu kita tempatkan pada posisi yang tepat di bagian yang sudah terurut.

### ⚙️ Cara Kerja
1. Mulai dari elemen kedua (indeks 1).
2. Bandingkan elemen tersebut dengan elemen-elemen sebelumnya.
3. Geser elemen yang lebih besar ke kanan.
4. Masukkan elemen ke posisi yang tepat.
5. Ulangi hingga semua elemen terurut.

![hippo](https://upload.wikimedia.org/wikipedia/commons/9/9c/Insertion-sort-example.gif)

### 💡 Ilustrasi Singkat
Misal kita punya data:  
`[5, 3, 4, 1, 2]`

Langkah-langkahnya:
- Ambil `3`, bandingkan dengan `5` → 3 < 5 → geser `5` → jadi `[3, 5, 4, 1, 2]`
- Ambil `4`, bandingkan dengan `5` → 4 < 5 → geser `5` → 4 > 3 → tempatkan → `[3, 4, 5, 1, 2]`
- Ambil `1`, bandingkan mundur → 1 < 5, 4, 3 → tempatkan di depan → `[1, 3, 4, 5, 2]`
- Ambil `2`, tempatkan setelah `1` → `[1, 2, 3, 4, 5]`

---

## 🧪 Contoh Program Insertion Sort (Python)

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]  # Elemen yang akan dibandingkan
        j = i - 1
        while j >= 0 and key < arr[j]:  # Geser elemen yang lebih besar ke kanan
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key  # Tempatkan elemen di posisi yang benar
    return arr

# Contoh penggunaan
data = [5, 3, 4, 1, 2]
sorted_data = insertion_sort(data)
print("Hasil setelah diurutkan:", sorted_data)
```

**Output:**
```
Hasil setelah diurutkan: [1, 2, 3, 4, 5]
```

---

### ✅ Kelebihan:
- Mudah dipahami dan diimplementasikan
- Bagus untuk data yang hampir terurut

### ❌ Kekurangan:
- Kurang efisien untuk dataset besar (kompleksitas waktu O(n²))



## Latihan Soal

Susi belanja untuk kebutuhan kuliah di Mr. DIY, urutkan struk belanja sesuai dengan tanggalnya

1. 12/05/2025 Buku, Pensil dan Kertas Lipat
2. 1/05/2025 Lem dan Gunting
3. 8/05/2025 Kertas Hvs
4. 11/05/2025 Pensil Warna
5. 13/05/2025 Penghapus dan Cutter
6. 9/05/2025 Cat Air, Kuas dan Kanvas
7. 15/05/2025 Buku Gambar dan Boneka Nailong

