# Graphical User Interface

## 1. Apa Itu GUI?
GUI atau Graphical User Interface adalah antarmuka pengguna yang memungkinkan interaksi antara pengguna dan perangkat lunak melalui elemen-elemen visual seperti tombol, ikon, menu, jendela, dan gambar. Dengan GUI, pengguna tidak perlu mengetikkan perintah secara manual, melainkan cukup menggunakan mouse atau sentuhan untuk menjalankan perintah yang diinginkan.

### Apa Itu Tkinter dan TTK?
- tkinter: library GUI bawaan Python
- ttk: bagian dari tkinter dengan tampilan modern

## 2. Struktur Dasar Tkinter

```python
import tkinter as tk

# Buat window utama
import tkinter as tk
from tkinter import ttk

root = tk.Tk()
root.title("Contoh GUI")
root.geometry("300x200")

label = ttk.Label(root, text="Halo, Dunia!")
label.pack(pady=10)

root.mainloop()
```
### a. Contoh Widget Tkinter

* **Button**
```python
import tkinter as tk
from tkinter import ttk

# Membuat jendela utama
root = tk.Tk()
root.title("Contoh GUI dengan Button")
root.geometry("300x200")

# Label
label = ttk.Label(root, text="Ini label")
label.pack()

# Fungsi untuk tombol
def tombol_ditekan():
    print("Tombol ditekan!")

# Button
button = ttk.Button(root, text="Klik Aku", command=tombol_ditekan)
button.pack()

# Menjalankan aplikasi
root.mainloop()
```

* **Entry**
```python
import tkinter as tk
from tkinter import ttk

# Membuat jendela utama
root = tk.Tk()
root.title("Contoh Input dengan Entry")
root.geometry("300x200")

# Membuat widget Entry untuk input teks
entry = ttk.Entry(root)
entry.pack(pady=10)

# Fungsi untuk mencetak input dari Entry
def cetak_input():
    print("Isi:", entry.get())

# Membuat tombol untuk memanggil fungsi cetak_input
ttk.Button(root, text="Cek", command=cetak_input).pack()

# Menjalankan aplikasi
root.mainloop()

```

* **Chombobox**
```python
import tkinter as tk
from tkinter import ttk

# Membuat jendela utama
root = tk.Tk()
root.title("Contoh Combo dan Checkbox")
root.geometry("300x200")

# Combobox
combo = ttk.Combobox(root, values=["Pilihan 1", "Pilihan 2", "Pilihan 3"])
combo.pack(pady=10)
combo.set("Pilih salah satu")

# Checkbox
cek = tk.BooleanVar()
check = ttk.Checkbutton(root, text="Saya setuju", variable=cek)
check.pack(pady=10)

# Menjalankan aplikasi
root.mainloop()

```

* **Grid**
```python
import tkinter as tk
from tkinter import ttk

# Jendela utama
root = tk.Tk()
root.title("Contoh Grid Layout")
root.geometry("300x150")

# Label dan Entry untuk "Nama"
label1 = ttk.Label(root, text="Nama:")
label1.grid(row=0, column=0, padx=5, pady=5, sticky='W')

entry1 = ttk.Entry(root)
entry1.grid(row=0, column=1, padx=5, pady=5)

# Label dan Entry untuk "Email"
label2 = ttk.Label(root, text="Email:")
label2.grid(row=1, column=0, padx=5, pady=5, sticky='W')

entry2 = ttk.Entry(root)
entry2.grid(row=1, column=1, padx=5, pady=5)

# Tombol submit
def submit():
    print("Nama:", entry1.get())
    print("Email:", entry2.get())

submit_btn = ttk.Button(root, text="Submit", command=submit)
submit_btn.grid(row=2, column=1, padx=5, pady=10, sticky='E')

# Jalankan aplikasi
root.mainloop()
```

### b. Penerapan Tkinter

* **Form Input Nama**
```python
# Aplikasi 1: Form Input Nama
import tkinter as tk
from tkinter import ttk

root = tk.Tk()
root.title("Form Nama")
root.geometry("300x150")

# Label judul
judul = ttk.Label(root, text="Masukkan Nama:")
judul.pack(pady=5)

# Entry untuk input nama
entry_nama = ttk.Entry(root)
entry_nama.pack(pady=5)

# Label untuk hasil
label_hasil = ttk.Label(root, text="")
label_hasil.pack(pady=5)

# Fungsi untuk menampilkan nama
def tampilkan_nama():
    nama = entry_nama.get()
    label_hasil.config(text=f"Halo, {nama}!")

# Tombol untuk memicu fungsi tampilkan_nama
tombol = ttk.Button(root, text="Tampilkan", command=tampilkan_nama)
tombol.pack(pady=5)

# Menjalankan aplikasi
root.mainloop()
```

* **Kalkulator Sederhana**
```python
# Aplikasi 2: Kalkulator Penjumlahan
import tkinter as tk
from tkinter import ttk

root = tk.Tk()
root.title("Kalkulator Sederhana")
root.geometry("300x200")

# Label dan Entry untuk Angka 1
ttk.Label(root, text="Angka 1:").pack(pady=5)
angka1_entry = ttk.Entry(root)
angka1_entry.pack()

# Label dan Entry untuk Angka 2
ttk.Label(root, text="Angka 2:").pack(pady=5)
angka2_entry = ttk.Entry(root)
angka2_entry.pack()

# Label hasil
hasil_label = ttk.Label(root, text="Hasil = ")
hasil_label.pack(pady=10)

# Fungsi untuk menghitung jumlah
def hitung_jumlah():
    try:
        angka1 = float(angka1_entry.get())
        angka2 = float(angka2_entry.get())
        hasil = angka1 + angka2
        hasil_label.config(text=f"Hasil = {hasil}")
    except ValueError:
        hasil_label.config(text="Masukkan angka yang valid!")

# Tombol hitung
ttk.Button(root, text="Hitung", command=hitung_jumlah).pack()

# Jalankan aplikasi
root.mainloop()
```

