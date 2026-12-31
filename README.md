# Modul 9: Operator Overloading di Python

Selamat datang! README ini dibuat sebagai panduan belajar mandiri untuk memahami contoh-contoh Python di folder ini. Tidak perlu langsung hafal semua kode. Baca urutannya, coba jalankan programnya, lalu ubah angkanya untuk melihat apa yang terjadi.

## Daftar isi

1. [Tujuan belajar](#tujuan-belajar)
2. [Bekal yang perlu diketahui](#bekal-yang-perlu-diketahui)
3. [Apa itu operator overloading?](#apa-itu-operator-overloading)
4. [Magic method yang dipakai](#magic-method-yang-dipakai)
5. [Cara menjalankan program](#cara-menjalankan-program)
6. [Belajar dari setiap contoh](#belajar-dari-setiap-contoh)
7. [Kesalahan yang umum ditemui](#kesalahan-yang-umum-ditemui)
8. [Latihan mandiri](#latihan-mandiri)
9. [Ringkasan istilah](#ringkasan-istilah)

## Tujuan belajar

Setelah mempelajari materi ini, kamu diharapkan dapat:

- Menjelaskan hubungan antara operator dan *magic method*.
- Memahami peran `self`, `other`, `return`, dan `__str__`.
- Membuat objek yang bisa dijumlahkan, dikurangkan, dikalikan, atau dibagi.
- Membaca contoh penerapan pada vektor, bilangan kompleks, dan pecahan.
- Menangani kondisi yang tidak diperbolehkan, seperti pembagian dengan nol.

## Bekal yang perlu diketahui

Materi ini menggunakan beberapa konsep dasar pemrograman berorientasi objek.

### Class dan objek

**Class** adalah rancangan atau cetakan. **Objek** adalah sesuatu yang dibuat dari rancangan itu.

Contoh sederhana:

```python
class Kotak:
    def __init__(self, isi):
        self.isi = isi

kotak_saya = Kotak("buku")
```

`Kotak` adalah class. `kotak_saya` adalah objek yang dibuat dari class tersebut. Nilai `"buku"` disimpan pada atribut `isi`.

### `__init__`, `self`, dan atribut

`__init__` dijalankan ketika objek dibuat. Parameter `self` merujuk kepada objek yang sedang dibuat atau digunakan. Baris `self.isi = isi` menyimpan nilai ke dalam objek.

Contohnya, `Vector(2, 3)` membuat objek dengan atribut `x` bernilai `2` dan `y` bernilai `3`. Setiap objek dapat memiliki nilai atributnya sendiri.

### Metode dan `return`

**Metode** adalah fungsi yang ditulis di dalam class. Metode biasanya bekerja dengan data objek melalui `self`.

`return` mengirimkan hasil kembali kepada pemanggil. Ini berbeda dari `print()`, yang hanya menampilkan sesuatu ke layar. Pada operator overloading, metode seperti `__add__` perlu mengembalikan hasil agar hasil itu bisa disimpan atau dipakai lagi.

## Apa itu operator overloading?

Operator adalah simbol seperti `+`, `-`, `*`, dan `/`. Python sudah memiliki aturan untuk menggunakannya pada angka:

```python
hasil = 2 + 3
```

Hasilnya `5`. Namun, jika kita membuat objek sendiri, Python tidak otomatis tahu apa arti `objek1 + objek2`. Kita dapat menentukan aturannya di dalam class. Itulah yang disebut **operator overloading**.

Sebagai contoh, kita dapat memutuskan bahwa penjumlahan dua objek `Vector` berarti menjumlahkan komponen `x` dan komponen `y` masing-masing:

```text
Vector(2, 3) + Vector(1, 5)
               ↓
Vector(2 + 1, 3 + 5)
               ↓
Vector(3, 8)
```

Operatornya tetap `+`, tetapi maknanya ditentukan oleh class `Vector`.

## Magic method yang dipakai

**Magic method** (sering juga disebut *dunder method*) adalah metode khusus yang namanya diawali dan diakhiri dua garis bawah. Python akan memanggilnya pada situasi tertentu.

| Penulisan operator | Metode yang dipanggil | Kegunaan di modul |
| --- | --- | --- |
| `a + b` | `a.__add__(b)` | Penjumlahan |
| `a - b` | `a.__sub__(b)` | Pengurangan |
| `a * b` | `a.__mul__(b)` | Perkalian |
| `a / b` | `a.__truediv__(b)` | Pembagian biasa |
| `print(a)` | `a.__str__()` | Membuat tampilan objek yang mudah dibaca |

Nama metode harus ditulis persis. Misalnya, Python mengenali `__add__`, bukan `__addition__`.

### Membaca `self` dan `other`

Pada ekspresi:

```python
v3 = v1 + v2
```

Python menggunakan objek kiri sebagai `self` dan objek kanan sebagai `other`. Secara sederhana, ekspresi itu setara dengan:

```python
v3 = v1.__add__(v2)
```

Di dalam `__add__`, `self.x` berarti nilai `x` milik `v1`, sedangkan `other.x` berarti nilai `x` milik `v2`.

### Mengapa metode mengembalikan objek baru?

Contoh di modul membuat objek hasil yang baru, misalnya `return Vector(...)`. Jadi `v1 + v2` menghasilkan vektor baru dan tidak mengubah `v1` atau `v2`.

## Cara menjalankan program

Kamu perlu memasang Python 3. Buka terminal di folder Modul 9, lalu jalankan satu berkas pada satu waktu.

Di Windows, coba:

```powershell
py MagicMethodsOverloadOperator.py
```

Jika perintah `py` tidak tersedia tetapi `python` tersedia, coba:

```powershell
python MagicMethodsOverloadOperator.py
```

Nama berkas setelah perintah adalah program yang ingin dijalankan. Ganti nama itu untuk mencoba contoh lain. Program-program ini hanya memakai fitur bawaan Python; tidak perlu memasang paket tambahan.

## Belajar dari setiap contoh

Saran: jalankan programnya dahulu, cocokkan hasil dengan penjelasan, kemudian ubah angka input di bagian bawah berkas.

### 1. `MagicMethodsOverloadOperator.py` — vektor 2D

Vektor 2D menyimpan dua komponen, `x` dan `y`. Class `Vector` memiliki:

- `__init__(self, x, y)` untuk menyimpan kedua komponen.
- `__add__(self, other)` untuk menjumlahkan dua vektor.
- `__sub__(self, other)` untuk mengurangkan dua vektor.
- `__str__(self)` untuk menampilkan vektor dalam bentuk `Vector(x, y)`.

Program membuat:

```python
v1 = Vector(2, 3)
v2 = Vector(1, 5)
```

Penjumlahan dilakukan per komponen:

```text
v1 + v2 = Vector(2 + 1, 3 + 5) = Vector(3, 8)
```

Pengurangan juga dilakukan per komponen:

```text
v1 - v2 = Vector(2 - 1, 3 - 5) = Vector(1, -2)
```

Keluaran program:

```text
Vector(3, 8)
Vector(1, -2)
```

Perhatikan bahwa metode `__add__` membuat dan mengembalikan objek baru: `Vector(self.x + other.x, self.y + other.y)`.

### 2. `Latihan_OperatorOverloadingVektor3D.py` — vektor 3D dan angka pengali

Vektor 3D memiliki tiga komponen, yaitu `x`, `y`, dan `z`. Penjumlahan dan pengurangan bekerja seperti pada vektor 2D, tetapi dilakukan pada ketiga komponen.

Perkalian di contoh ini memiliki arti khusus: vektor dikalikan dengan sebuah angka (*scalar*):

```text
Vector(1, 2, 3) * 3 = Vector(1 × 3, 2 × 3, 3 × 3)
                    = Vector(3, 6, 9)
```

Di metode `__mul__(self, scalar)`, `scalar` adalah angka pengali, bukan objek vektor lain. Karena itu contoh ini menerima bentuk `v1 * 3`.

Keluaran program:

```text
Vector(5, 7, 9)
Vector(-3, -3, -3)
Vector(3, 6, 9)
```

### 3. `StudiKasus.py` — bilangan kompleks

Bilangan kompleks ditulis dalam bentuk `a + bi`. `a` adalah bagian nyata dan `b` adalah koefisien bagian imajiner. Class `ComplexNumber` menyimpan keduanya sebagai atribut `real` dan `imag`.

Penjumlahan dan pengurangan dilakukan dengan mengoperasikan bagian yang sama:

```text
(3 + 2i) + (1 + 7i) = (3 + 1) + (2 + 7)i = 4 + 9i
(3 + 2i) - (1 + 7i) = (3 - 1) + (2 - 7)i = 2 - 5i
```

Untuk perkalian, digunakan rumus:

```text
(a + bi)(c + di) = (ac - bd) + (ad + bc)i
```

Maka:

```text
(3 + 2i)(1 + 7i)
bagian nyata      = (3 × 1) - (2 × 7) = -11
koefisien imajiner = (3 × 7) + (2 × 1) = 23
hasil              = -11 + 23i
```

Keluaran program menampilkan:

```text
(4 + 9i)
(2 + -5i)
(-11 + 23i)
```

Tampilan pengurangan di program adalah `(2 + -5i)`. Nilainya sama dengan `2 - 5i`; itu terjadi karena `__str__` selalu menulis tanda `+` di antara kedua bagian.

### 4. `ObjekMenggunakanOperator.py` — perkalian dan pembagian objek

Class `Matrix` pada contoh ini menyimpan satu atribut bernama `value`. Metode `__mul__` mengalikan nilai dari dua objek, sementara `__truediv__` membaginya.

Jika penyebutnya nol, metode pembagian menghentikan operasi dengan:

```python
raise ValueError("Cannot divide by zero!")
```

`ValueError` adalah jenis kesalahan untuk nilai yang tidak sesuai. Dengan begitu program memberi tahu alasan operasi tidak bisa dilakukan, bukan menghasilkan jawaban pembagian yang keliru.

Untuk nilai `10` dan `5`, keluaran program:

```text
Matrix(50)
Matrix(2.0)
```

**Catatan penting:** nama class-nya `Matrix`, tetapi contoh ini hanya mengalikan atau membagi dua nilai tunggal. Ini belum merupakan operasi matriks yang sesungguhnya.

### 5. `Tugas_KelasBilanganRasional.py` — pecahan

Bilangan rasional adalah bilangan yang dapat ditulis sebagai pecahan:

```text
pembilang / penyebut
```

Contohnya, `Rational(1, 2)` mewakili `1/2`. Penyebut tidak boleh nol karena pecahan dengan penyebut nol tidak terdefinisi.

#### Menyederhanakan pecahan

Fungsi `gcd(a, b)` mencari faktor persekutuan terbesar menggunakan algoritma Euclid. Metode `simplify()` membagi pembilang dan penyebut dengan faktor tersebut.

Contoh: `Rational(2, 4)` disederhanakan menjadi `1/2`, sebab pembilang dan penyebut sama-sama dapat dibagi `2`.

#### Operasi pecahan

Untuk pecahan `a/b` dan `c/d`:

| Operasi | Rumus |
| --- | --- |
| Penjumlahan | `a/b + c/d = (a × d + c × b) / (b × d)` |
| Pengurangan | `a/b - c/d = (a × d - c × b) / (b × d)` |
| Perkalian | `a/b × c/d = (a × c) / (b × d)` |
| Pembagian | `a/b ÷ c/d = (a × d) / (b × c)` |

Program memakai `1/2` dan `3/4`:

```text
1/2 + 3/4 = (1 × 4 + 3 × 2) / (2 × 4) = 10/8 = 5/4
1/2 - 3/4 = (1 × 4 - 3 × 2) / (2 × 4) = -2/8 = -1/4
1/2 × 3/4 = (1 × 3) / (2 × 4) = 3/8
1/2 ÷ 3/4 = (1 × 4) / (2 × 3) = 4/6 = 2/3
```

Keluaran program:

```text
5/4
-1/4
3/8
2/3
```

Sebelum membagi, `__truediv__` memeriksa apakah pembilang pecahan pembagi adalah nol. Jika nol, program mengangkat `ValueError` karena pembagian dengan nol tidak diperbolehkan.

## Kesalahan yang umum ditemui

- **Nama magic method salah:** tulis `__add__` dengan dua garis bawah di awal dan akhir.
- **Lupa `self`:** metode instance biasanya menerima `self` sebagai parameter pertama.
- **Lupa `return`:** tanpa `return`, hasil operasi tidak dikirim kembali ke ekspresi pemanggil.
- **Mencampur jenis operand:** contoh `Vector + Vector` mengharapkan dua objek `Vector`, bukan `Vector + 3`.
- **Menjalankan perintah dari folder yang salah:** pastikan terminal sedang berada di folder yang berisi berkas `.py`, atau berikan lokasi berkas dengan benar.
- **Penyebut atau pembagi nol:** program pecahan dan pembagian `Matrix` menolak kasus ini dengan `ValueError`.

## Latihan mandiri

Coba jawab atau kerjakan latihan ini dengan mengubah salinan kode. Jalankan lagi program setiap kali selesai mengubahnya.

1. Pada contoh vektor 2D, ubah nilai `v1` dan `v2`. Hitung dahulu hasil yang kamu harapkan, lalu cocokkan dengan keluaran program.
2. Tambahkan metode `__add__` ke `Vector3D` yang menjumlahkan tiga komponen. Apakah metode itu sudah ada? Jelaskan bagian mana yang mengerjakannya.
3. Pada vektor 3D, coba ubah `v1 * 3` menjadi `v1 * 0`. Apa hasilnya dan mengapa?
4. Pada pecahan, ganti `r1` menjadi `Rational(2, 4)`. Mengapa hasil yang dicetak tetap disederhanakan?
5. Coba buat pecahan dengan penyebut nol atau membagi dengan pecahan bernilai nol. Amati jenis kesalahan dan pesannya.
6. Lihat metode `__str__` di `StudiKasus.py`. Bagaimana kamu akan mengubahnya supaya bilangan `2 + -5i` ditampilkan sebagai `2 - 5i`?

## Ringkasan istilah

| Istilah | Arti sederhana |
| --- | --- |
| Class | Cetakan untuk membuat objek. |
| Objek | Data yang dibuat dari sebuah class. |
| Atribut | Data yang disimpan di dalam objek, misalnya `x` atau `numerator`. |
| Metode | Fungsi yang berada di dalam class. |
| Operator | Simbol operasi seperti `+`, `-`, `*`, dan `/`. |
| Operator overloading | Menentukan arti operator saat dipakai pada objek buatan sendiri. |
| Magic method | Metode khusus yang dipanggil Python, seperti `__add__`. |
| `self` | Rujukan ke objek yang sedang menjalankan metode. |
| `other` | Nama parameter yang di contoh ini merujuk ke objek sebelah kanan operator. |
| `return` | Mengirimkan hasil kembali kepada pemanggil. |
| Scalar | Angka tunggal yang digunakan untuk mengalikan semua komponen vektor. |

## Isi folder

| Berkas | Materi utama |
| --- | --- |
| `MagicMethodsOverloadOperator.py` | Penjumlahan dan pengurangan vektor 2D. |
| `Latihan_OperatorOverloadingVektor3D.py` | Penjumlahan, pengurangan, dan perkalian vektor 3D dengan scalar. |
| `StudiKasus.py` | Operator pada bilangan kompleks. |
| `ObjekMenggunakanOperator.py` | Perkalian dan pembagian objek serta validasi pembagian nol. |
| `Tugas_KelasBilanganRasional.py` | Operasi pecahan dan penyederhanaan menggunakan FPB. |

Selamat belajar. Cara terbaik memahami operator overloading adalah membaca satu metode, menebak hasilnya, lalu menjalankan program untuk memeriksa tebakanmu.
