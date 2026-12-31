# Modul 9 - Operator Overloading di Python

Folder ini berisi contoh praktikum tentang **operator overloading**. Materinya menunjukkan cara membuat operator seperti `+`, `-`, `*`, dan `/` dapat digunakan pada objek dari class yang kita buat sendiri.

## Apa itu operator overloading?

Python sudah tahu cara menjumlahkan angka, misalnya `2 + 3`. Tetapi Python belum tahu apa arti `objek1 + objek2` jika kedua objek itu dibuat dari class buatan kita.

Kita dapat menentukan artinya dengan **magic method** (metode khusus), yaitu metode yang namanya diawali dan diakhiri dua garis bawah. Contohnya:

| Operator | Magic method |
| --- | --- |
| `a + b` | `a.__add__(b)` |
| `a - b` | `a.__sub__(b)` |
| `a * b` | `a.__mul__(b)` |
| `a / b` | `a.__truediv__(b)` |

Sebagai contoh, ketika Python membaca `v1 + v2`, Python menjalankan `v1.__add__(v2)`. Di dalam metode, `self` adalah objek di sebelah kiri operator (`v1`), sedangkan `other` adalah objek di sebelah kanan (`v2`).

## Isi folder

| Berkas | Yang dipelajari |
| --- | --- |
| `ObjekMenggunakanOperator.py` | Mengalikan dan membagi objek `Matrix`, serta menangani pembagian dengan nol. |
| `MagicMethodsOverloadOperator.py` | Menjumlahkan dan mengurangkan dua vektor 2D menggunakan `+` dan `-`. |
| `StudiKasus.py` | Menggunakan operator pada bilangan kompleks. |
| `Latihan_OperatorOverloadingVektor3D.py` | Mengoperasikan vektor 3D dan mengalikan vektor dengan angka (*scalar*). |
| `Tugas_KelasBilanganRasional.py` | Menambah, mengurangi, mengalikan, dan membagi bilangan rasional (pecahan), termasuk menyederhanakan hasilnya. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu berkas, misalnya:

```bash
python MagicMethodsOverloadOperator.py
```

Jika perintah `python` tidak tersedia, pada Windows biasanya bisa memakai:

```powershell
py MagicMethodsOverloadOperator.py
```

Ganti nama berkas sesuai contoh yang ingin dicoba. Semua contoh dapat dijalankan satu per satu dan tidak memerlukan paket tambahan.

## Contoh singkat

Di `MagicMethodsOverloadOperator.py`, dua objek vektor dibuat seperti ini:

```python
v1 = Vector(2, 3)
v2 = Vector(1, 5)
v3 = v1 + v2
```

Metode `__add__` menjumlahkan komponen yang seposisi: `(2 + 1, 3 + 5)`. Maka `v3` berisi `Vector(3, 8)`.

Metode `__str__` pada contoh-contoh ini menentukan bagaimana objek ditampilkan ketika diberikan ke `print()`. Misalnya, objek vektor dapat tampil sebagai `Vector(3, 8)`, bukan sebagai informasi teknis objek.

## Catatan untuk dipahami

- Biasanya operasi pada objek menghasilkan **objek baru**, sehingga nilai objek awal tetap seperti semula.
- Nama dan rumus di dalam magic method menentukan perilaku operator. Operator tidak otomatis mengetahui aturan matematika dari class kita.
- Di `ObjekMenggunakanOperator.py`, class bernama `Matrix` hanya membungkus satu nilai dan mengoperasikannya. Contoh itu belum melakukan perkalian matriks sungguhan.
- Contoh-contoh ini dibuat untuk mempelajari konsep. Sebagian metode mengharapkan operand dengan tipe objek yang sesuai, misalnya penjumlahan `Vector` dengan `Vector`.

## Urutan belajar yang disarankan

1. Mulai dari `MagicMethodsOverloadOperator.py` untuk memahami `__add__`, `__sub__`, dan `__str__`.
2. Lanjutkan ke `Latihan_OperatorOverloadingVektor3D.py` untuk melihat pola yang sama pada tiga komponen dan perkalian dengan angka.
3. Pelajari `StudiKasus.py` untuk melihat bagaimana rumus bilangan kompleks diterapkan ke magic method.
4. Baca `Tugas_KelasBilanganRasional.py` untuk latihan yang lebih lengkap, termasuk penyederhanaan pecahan dan validasi pembagian dengan nol.

## Tujuan praktikum

Setelah mencoba materi ini, diharapkan kamu dapat:

- Menjelaskan hubungan antara operator dan magic method.
- Membuat class yang mendefinisikan perilaku operator.
- Menggunakan operator untuk objek seperti vektor, bilangan kompleks, dan pecahan.
- Membuat objek lebih mudah dibaca melalui `__str__`.
