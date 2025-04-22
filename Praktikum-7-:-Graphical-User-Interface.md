# Graphical User Interface

## 1. Apa Itu GUI?
GUI atau Graphical User Interface adalah antarmuka pengguna yang memungkinkan interaksi antara pengguna dan perangkat lunak melalui elemen-elemen visual seperti tombol, ikon, menu, jendela, dan gambar. Dengan GUI, pengguna tidak perlu mengetikkan perintah secara manual, melainkan cukup menggunakan mouse atau sentuhan untuk menjalankan perintah yang diinginkan.

### Apa Itu Tkinter dan TTK?
- tkinter: library GUI bawaan Python
- ttk: bagian dari tkinter dengan tampilan modern

## 2. Struktur Datar Tkinter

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
### Contoh WIdget Tkinter

**Button**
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

**Entry**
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

**Chombox**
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

### Penerapan Tkinter
**Kalkulator Sederhana**
```python
```