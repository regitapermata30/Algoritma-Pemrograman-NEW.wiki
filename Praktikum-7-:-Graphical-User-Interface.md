# Graphical User Interface

## 1. Apa Itu GUI?
GUI atau Graphical User Interface adalah antarmuka pengguna yang memungkinkan interaksi antara pengguna dan perangkat lunak melalui elemen-elemen visual seperti tombol, ikon, menu, jendela, dan gambar. Dengan GUI, pengguna tidak perlu mengetikkan perintah secara manual, melainkan cukup menggunakan mouse atau sentuhan untuk menjalankan perintah yang diinginkan.

## 2. Library GUI dalam Python
| Library| Kegunaan |
   |--------|----------|
   | `Tkinter` | Bawaan Python, mudah dipelajari |
   | `PyQt / PySide` | Tampilan lebih modern, cocok untuk aplikasi besar |
   | `Kivy` | Untuk aplikasi mobile dan touch |
   | `customtkinter` | Versi modern dari Tkinter dengan dark mode |

## 3. Struktur Datar Tkinter
```python
import tkinter as tk

# Buat window utama
window = tk.Tk()
window.title("Judul Aplikasi")
window.geometry("300x200")

# Tambah widget (misal label)
label = tk.Label(window, text="Halo Dunia!")
label.pack()

# Jalankan aplikasi
window.mainloop()

```