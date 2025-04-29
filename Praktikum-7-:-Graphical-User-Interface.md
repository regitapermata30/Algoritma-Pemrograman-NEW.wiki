# 1. Graphical User Interface

## Apa Itu GUI?
GUI atau Graphical User Interface adalah antarmuka pengguna yang memungkinkan interaksi antara pengguna dan perangkat lunak melalui elemen-elemen visual seperti tombol, ikon, menu, jendela, dan gambar. Dengan GUI, pengguna tidak perlu mengetikkan perintah secara manual, melainkan cukup menggunakan mouse atau sentuhan untuk menjalankan perintah yang diinginkan.


---

# 2. Pengenalan TTKBootstrap

## Apa Itu TTKBootstrap?

- `ttkbootstrap` adalah **library Python** berbasis **Tkinter**.
- Tujuannya: membuat tampilan GUI **lebih modern, keren, dan responsif**.
- Terinspirasi dari framework web **Bootstrap**.
- Sangat cocok untuk membuat aplikasi desktop Python yang terlihat **profesional**.

---

# 2. Instalasi TTKBootstrap

## Cara Instal:

Buka terminal/cmd, lalu ketik:

```python
pip install ttkbootstrap
```

Atau kalau pakai Conda:

```python
conda install -c conda-forge ttkbootstrap
```

---

# 3. Struktur Dasar Program

Template sederhana pakai `ttkbootstrap`:

```python
import ttkbootstrap as ttk

app = ttk.Window(themename="flatly")  # Membuat window dengan tema
app.mainloop()
```

Keterangan:
- `Window()` ganti `Tk()` dari tkinter.
- `themename` pilih dari tema-tema keren bawaan.

---

## Mengenal Thema

Contoh tema yang bisa kamu pakai:
- flatly
- superhero
- darkly
- cosmo
- solar
- vapor
- morph
- minty
- journal
- pulse

Cara cek semua tema:

```python
import ttkbootstrap as ttk
print(ttk.Style().theme_names())
```

---

# 4. Membuat Widget Dasar

## 4.1 Label

Menampilkan teks.

```python
label = ttk.Label(app, text="Halo Dunia")
label.pack()
```

## 4.2 Button

Tombol untuk klik.

```python
def klik():
    print("Tombol Diklik!")

btn = ttk.Button(app, text="Klik Aku", command=klik, bootstyle="success")
btn.pack()
```

## 4.3 Entry (Input 1 baris)

Kotak input teks.

```python
entry = ttk.Entry(app)
entry.pack()
```

## 4.4 Text (Input Multi Baris)

```python
text = ttk.Text(app, width=30, height=5)
text.pack()
```

---

# 5. Widget Pilihan

## 5.1 Combobox (Dropdown)

```python
combo = ttk.Combobox(app, values=["Apel", "Jeruk", "Mangga"])
combo.pack()
```

## 5.2 Spinbox (Angka Naik Turun)

```python
spin = ttk.Spinbox(app, from_=0, to=10)
spin.pack()
```

## 5.3 Checkbutton (Centang)

```python
cek_var = ttk.IntVar()
cek = ttk.Checkbutton(app, text="Saya setuju", variable=cek_var)
cek.pack()
```

## 5.4 Radiobutton (Pilihan 1)

```python
gender = ttk.StringVar()

pria = ttk.Radiobutton(app, text="Pria", variable=gender, value="pria")
wanita = ttk.Radiobutton(app, text="Wanita", variable=gender, value="wanita")

pria.pack()
wanita.pack()
```

---

# 6. Widget Tambahan Keren

## 6.1 Progressbar

```python
progress = ttk.Progressbar(app, length=200)
progress.pack()
progress.start()
```

## 6.2 Scale (Slider Geser)

```python
scale = ttk.Scale(app, from_=0, to=100)
scale.pack()
```

---

# 7. Membuat Layout Rapi

## 7.1 Frame

Wadah untuk ngelompokkan widget.

```python
frame = ttk.Frame(app)
frame.pack(padx=10, pady=10)
```

## 7.2 Separator

Buat garis pembatas.

```python
sep = ttk.Separator(app, orient="horizontal")
sep.pack(fill="x", pady=10)
```

## 7.3 PanedWindow (Panel Geser)

```python
paned = ttk.PanedWindow(app, orient="horizontal")
frame1 = ttk.Frame(paned, width=100)
frame2 = ttk.Frame(paned, width=100)

paned.add(frame1)
paned.add(frame2)
paned.pack(fill="both", expand=True)
```

## 7.4 Labelframe (Frame Berjudul)

```python
labelframe = ttk.LabelFrame(app, text="Data Diri", bootstyle="info")
labelframe.config(width=200, height=100)
labelframe.pack(padx=10, pady=10)
```

```python
# Membuat LabelFrame
labelframe = ttk.LabelFrame(app, text="Data Diri", bootstyle="primary")
labelframe.pack(padx=10, pady=10, fill=X)

# Menambahkan widget di dalam LabelFrame
ttk.Label(labelframe, text="Nama:").pack(anchor=W, padx=5, pady=2)
ttk.Entry(labelframe).pack(fill=X, padx=5, pady=2)

ttk.Label(labelframe, text="Umur:").pack(anchor=W, padx=5, pady=2)
ttk.Entry(labelframe).pack(fill=X, padx=5, pady=2)
```
---

# 8. Widget Lanjutan

## 8.1 Notebook (Tab Menu)

```python
notebook = ttk.Notebook(app)
tab1 = ttk.Frame(notebook)
tab2 = ttk.Frame(notebook)

notebook.add(tab1, text="Tab 1")
notebook.add(tab2, text="Tab 2")
notebook.pack(expand=True, fill="both")
```

## 8.2 Treeview (Tabel Data)

```python
tree = ttk.Treeview(app, columns=("Nama", "Umur"), show="headings")
tree.heading("Nama", text="Nama")
tree.heading("Umur", text="Umur")
tree.insert("", "end", values=("Rizal", 22))
tree.pack()
```

---

# 9. Fitur Tambahan Widget

Semua widget mendukung opsi tambahan:
- `bootstyle` → untuk warna/style
- `state="disabled"` → nonaktifkan
- `padding` → jarak dalam frame
- `cursor="hand2"` → ganti kursor
- `command=` → untuk aksi klik (khusus Button, Checkbutton, dll)

---

# 10. Project Mini: Aplikasi Form Pendaftaran

Yuk langsung praktek kecil!

```python
import ttkbootstrap as ttk
from ttkbootstrap.constants import *

def kirim():
    nama = entry_nama.get()
    email = entry_email.get()
    label_hasil.config(text=f"Terima kasih, {nama}! Email: {email}")

app = ttk.Window(themename="minty", title="Form Pendaftaran", size=(400, 300))

frame = ttk.Frame(app, padding=20)
frame.pack()

ttk.Label(frame, text="Nama:").grid(row=0, column=0, pady=5, sticky="w")
entry_nama = ttk.Entry(frame, width=30)
entry_nama.grid(row=0, column=1, pady=5)

ttk.Label(frame, text="Email:").grid(row=1, column=0, pady=5, sticky="w")
entry_email = ttk.Entry(frame, width=30)
entry_email.grid(row=1, column=1, pady=5)

btn = ttk.Button(frame, text="Kirim", command=kirim, bootstyle="success")
btn.grid(row=2, columnspan=2, pady=10)

label_hasil = ttk.Label(app, text="")
label_hasil.pack(pady=10)

app.mainloop()
```

---

# 11. Tips dan Trik

✅ Pilih `theme` sesuai mood aplikasi.  
✅ Gunakan kombinasi `frame` + `grid()` untuk layout rapi.  
✅ Jangan takut pakai warna dengan `bootstyle`.  
✅ Pakai `pack(fill="both", expand=True)` untuk aplikasi responsif.  
✅ Pelajari dokumentasi resmi: [[ttkbootstrap.readthedocs.io](https://ttkbootstrap.readthedocs.io/)](https://ttkbootstrap.readthedocs.io)

---

# PENUTUP

Dengan `ttkbootstrap`, kamu **gak perlu pusing** mikirin desain GUI dari nol.  
Tinggal pakai widget yang sudah disiapkan → atur tema → buat aplikasi kerenmu! ✨

Selamat mencoba dan berkarya! 🚀  
Kalau mau lanjut dibuatkan juga **project nyata** kayak:
- Aplikasi To-Do List
- Sistem Login User
- Mini Kasir
- atau bahkan Dashboard Data

