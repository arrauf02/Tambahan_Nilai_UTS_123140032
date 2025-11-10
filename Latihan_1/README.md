
# Analisis Tutorial Pyramid: Aplikasi File Tunggal
## Extra Credit

<div style="text-align: justify;">

* **`print()` lawan `print`**
    Tutorial ini memakai `print('Incoming request')` (dengan tanda kurung). Ini adalah cara penulisan untuk **Python 3**. Cara lama di Python 2 adalah `print 'Incoming request'` (tanpa tanda kurung).

* **Kenapa harus `Response`?**
    Fungsi *view* (seperti `hello_world`) tidak bisa hanya mengembalikan teks HTML biasa atau angka. Jika Anda mencobanya, aplikasi akan gagal. Pyramid mengharuskan fungsi itu mengembalikan objek `Response` khusus (yang diimpor di baris 3) agar bisa bekerja dengan benar.

* **Error di dalam Fungsi (View):**
    Tutorial ini meminta Anda mencoba `print xyz`. Seperti yang Anda temukan, di Python 3, ini adalah **sintaks yang salah** karena `print` adalah fungsi dan *harus* memakai tanda kurung. Ini akan langsung menyebabkan `SyntaxError` saat aplikasi mencoba berjalan.

    <img width="300" height="300" alt="image" src=".\projects\quick_tutorial\img\Symtax_Error.png"/>
    
    (Jika Anda sebaliknya menulis `print(xyz)`—dengan sintaks yang benar tapi variabel yang tidak ada—*saat itulah* Anda akan mendapatkan `NameError` ketika memuat ulang browser.)

    <img width="300" height="300" alt="image" src=".\projects\quick_tutorial\img\Name_Error.png"/>

* **Asal-usul WSGI**
    "GI" di dalam WSGI adalah singkatan dari "Gateway Interface". Standar ini dibuat meniru standar web yang lebih lama bernama **CGI** (Common Gateway Interface).

</div>
