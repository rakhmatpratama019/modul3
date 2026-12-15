<a id="top"></a>

<div align="center">

# 🧩 Laporan Praktikum Struktur Data
## Modul 3 — Abstract Data Type (ADT)

![C++](https://img.shields.io/badge/Bahasa-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Modul](https://img.shields.io/badge/Modul-03-8A2BE2?style=for-the-badge)
![Materi](https://img.shields.io/badge/Materi-ADT-2EA44F?style=for-the-badge)

| 👤 Nama | 🆔 NIM | 🏫 Kelas |
|:---:|:---:|:---:|
| **Rakhmat Pratama** | **109082530037** | **S1IF-13-01** |

**Fakultas Informatika — Telkom University**

</div>

---

## 📑 Daftar Isi

| No | Bagian |
|:--:|---|
| 1 | [Pendahuluan](#pendahuluan) |
| 2 | [Tujuan Praktikum](#tujuan) |
| 3 | [Dasar Teori](#teori) |
| 4 | [Struktur Direktori](#direktori) |
| 5 | [Bagian A — Guided](#guided) |
| 6 | [Bagian B — Unguided / Laprak](#unguided): [Soal 1](#soal1) · [Soal 2](#soal2) · [Soal 3](#soal3) |
| 7 | [Kesimpulan](#kesimpulan) |
| 8 | [Penutup](#penutup) |
| 9 | [Daftar Pustaka](#pustaka) |

---

<a id="pendahuluan"></a>
## 📌 Pendahuluan

Semakin besar sebuah program, semakin sulit mengelolanya jika seluruh tipe data, fungsi, dan program utama ditulis dalam satu file. *Abstract Data Type* (ADT) membantu mengatasinya dengan mengelompokkan sebuah tipe data bersama operasi-operasinya, lalu memisahkan **spesifikasi** (apa yang dapat dilakukan) dari **implementasi** (bagaimana cara melakukannya).

Pada praktikum ini, konsep ADT diterapkan pada data mahasiswa dan mata pelajaran, serta pada operasi array dua dimensi dan pointer. Bagian **Guided** mengikuti contoh pada modul, sedangkan bagian **Unguided** mengerjakan tiga soal latihan di akhir modul.

<a id="tujuan"></a>
## 🎯 Tujuan Praktikum

1. Memahami konsep *Abstract Data Type* (ADT) dan penggunaannya dalam pemrograman.
2. Memisahkan deklarasi tipe data dan prototype fungsi ke dalam file header (`.h`).
3. Memisahkan realisasi fungsi/prosedur ke dalam file `.cpp`.
4. Menggunakan `main.cpp` sebagai *driver* untuk menguji ADT.
5. Mengolah data menggunakan `struct`, array, fungsi, dan pointer.

---

<a id="teori"></a>
## 📘 Dasar Teori

### 1. Pengertian ADT

**ADT** adalah sebuah **TYPE** beserta sekumpulan **PRIMITIF** (operasi dasar) terhadap TYPE tersebut. ADT yang lengkap juga menyertakan definisi **invarian** (kondisi yang harus selalu benar) dan **aksioma** (aturan yang berlaku pada operasinya). ADT merupakan definisi **statik** [1].

Sebuah ADT dapat tersusun dari ADT lain, contohnya:

| ADT | Tersusun dari |
|---|---|
| Waktu | ADT Jam dan ADT Date |
| Garis | Dua buah ADT Point |
| Segi empat | Dua buah Point: *(Top, Left)* dan *(Bottom, Right)* |

Dalam C/C++, TYPE umumnya diwujudkan dengan `struct`, sedangkan PRIMITIF diwujudkan sebagai fungsi atau prosedur.

### 2. Kelompok Primitif ADT

| No | Kelompok | Kegunaan |
|:--:|---|---|
| 1 | Konstruktor / Kreator | Membentuk nilai suatu tipe, biasanya diawali `Make` |
| 2 | Selector | Mengakses komponen tipe, biasanya diawali `Get` |
| 3 | Pengubah (*Mutator*) | Mengubah nilai komponen, umumnya diawali `Set` |
| 4 | Validator | Menguji apakah nilai komponen memenuhi batasan tipe |
| 5 | Destruktor / Dealokator | Menghapus objek sekaligus memori penyimpanannya |
| 6 | Baca / Tulis | Antarmuka dengan perangkat input/output |
| 7 | Operator relasional | Membandingkan nilai (lebih besar, lebih kecil, sama dengan) |
| 8 | Aritmatika | Operasi hitung terhadap tipe tersebut |
| 9 | Konversi | Mengubah tipe ADT ke tipe dasar dan sebaliknya |

### 3. Pembagian Modul Program

ADT biasanya terdiri dari dua modul utama dan satu program *driver* [1][2].

```mermaid
flowchart LR
    H["📘 file .h<br/>Spesifikasi type &<br/>prototype primitif"]
    C["⚙️ file .cpp<br/>Realisasi / body<br/>primitif"]
    M["▶️ main.cpp<br/>Driver / program utama"]
    H -->|include| C
    H -->|include| M
    C -->|link| E["🖥️ Program .exe"]
    M -->|compile| E
```

*Include guard* (`#ifndef`, `#define`, `#endif`) mencegah isi header dimasukkan lebih dari sekali dalam satu unit kompilasi [2].

### 4. Struct

`struct` adalah tipe data bentukan yang menggabungkan beberapa variabel, boleh berbeda tipe, dalam satu nama [3]. Anggotanya diakses dengan operator titik (`.`).

```cpp
struct mahasiswa {
    char nim[10];        // menampung maksimal 9 karakter + '\0'
    int nilai1, nilai2;
};
```

### 5. Fungsi, Prosedur, dan Parameter

**Fungsi** mengembalikan sebuah nilai, sedangkan **prosedur** (fungsi `void` dalam C++) menjalankan proses tanpa nilai balik [4].

| Cara melewatkan | Contoh | Pengaruh ke variabel asal |
|---|---|---|
| *Pass by value* | `float rata2(mahasiswa m)` | Tidak berubah, fungsi menerima salinan |
| *Pass by reference* | `void inputMhs(mahasiswa &m)` | Berubah, parameter merujuk ke objek asal |
| *Pass by pointer* | `void tukarPointer(int *p1, int *p2)` | Berubah jika diubah melalui `*p` |

### 6. Array

Array adalah kumpulan elemen bertipe sama yang menempati memori secara berurutan [5]. Indeksnya dimulai dari `0`. Array dua dimensi dapat dibayangkan sebagai tabel berisi baris dan kolom, misalnya `int arr[3][3]`.

### 7. Pointer

Pointer adalah variabel yang menyimpan **alamat memori** suatu objek [6].

| Operator | Arti | Contoh |
|:--:|---|---|
| `&` | Mengambil alamat variabel | `int *p = &a;` |
| `*` | *Dereferensi*, mengakses nilai pada alamat tersebut | `*p = 50;` |

---

<a id="direktori"></a>
## 🗂️ Struktur Direktori

```text
📁 Kode program
├── 📁 LatihanWeek3
│   ├── mahasiswa.h
│   ├── mahasiswa.cpp
│   └── main.cpp
└── 📁 LaprakModul3
    ├── 📁 Soal1   → mahasiswa.h, mahasiswa.cpp, main.cpp
    ├── 📁 Soal2   → pelajaran.h, pelajaran.cpp, main.cpp
    └── 📁 Soal3   → arraypointer.h, arraypointer.cpp, main.cpp

📁 Folder laporan
├── README.md
├── guided_week3.png
├── soal1.png
├── soal2.png
└── soal3.png
```

---

<a id="guided"></a>
# 🟦 Bagian A — Guided

### 📝 Deskripsi
Program ADT mahasiswa sesuai contoh modul. Pengguna memasukkan NIM dan dua nilai, lalu program menghitung rata-ratanya:

$$\text{rata-rata} = \frac{nilai1 + nilai2}{2}$$

### 💻 Source Code

<details open>
<summary><b>📄 mahasiswa.h</b></summary>

```cpp
#ifndef MAHASISWA_H_INCLUDED
#define MAHASISWA_H_INCLUDED

struct mahasiswa {
    char nim[10];
    int nilai1, nilai2;
};

void inputMhs(mahasiswa &m);
float rata2(mahasiswa m);

#endif // MAHASISWA_H_INCLUDED
```

</details>

<details open>
<summary><b>📄 mahasiswa.cpp</b></summary>

```cpp
#include <iostream>
#include "mahasiswa.h"

using namespace std;

void inputMhs(mahasiswa &m) {
    cout << "input nim ";
    cin >> m.nim;

    cout << "input nilai1 = ";
    cin >> m.nilai1;

    cout << "input nilai2 = ";
    cin >> m.nilai2;
}

float rata2(mahasiswa m) {
    return float(m.nilai1 + m.nilai2) / 2;
}
```

</details>

<details open>
<summary><b>📄 main.cpp</b></summary>

```cpp
#include <iostream>
#include "mahasiswa.h"

using namespace std;

int main() {
    mahasiswa mhs;

    inputMhs(mhs);
    cout << "rata-rata = " << rata2(mhs);

    return 0;
}
```

</details>

### 🔍 Penjelasan

| Bagian | Fungsi |
|---|---|
| `struct mahasiswa` | Menyimpan `nim`, `nilai1`, dan `nilai2` |
| `inputMhs(mahasiswa &m)` | Prosedur input; referensi `&` membuat data tersimpan di objek asal |
| `rata2(mahasiswa m)` | Fungsi penghitung rata-rata; `float()` menjaga angka desimal |
| `main()` | Membuat objek `mhs`, mengisinya, lalu menampilkan rata-rata |

> [!NOTE]
> `char nim[10]` mengikuti contoh modul dan hanya aman untuk NIM sepanjang maksimal 9 karakter.

### ▶️ Cara Menjalankan
```powershell
cd .\LatihanWeek3
g++ .\main.cpp .\mahasiswa.cpp -o guided
.\guided.exe
```

### 🖥️ Contoh Output
```text
input nim 123456789
input nilai1 = 80
input nilai2 = 90
rata-rata = 85
```

### 📸 Screenshot
<p align="center">
  <img src="guided_week3.png" alt="Screenshot Guided Week 3" width="750"><br>
  <em>Gambar 1. Screenshot program Guided</em>
</p>

---

<a id="unguided"></a>
# 🟩 Bagian B — Unguided / Laprak

<a id="soal1"></a>
## 1️⃣ Soal 1 — Data Mahasiswa

### 📝 Deskripsi
Program menyimpan maksimal **10 data mahasiswa** dalam array dengan field nama, NIM, UTS, UAS, tugas, dan nilai akhir. Nilai akhir diperoleh dari **fungsi** dengan rumus:

$$\text{Nilai Akhir} = 0{,}3 \times UTS + 0{,}4 \times UAS + 0{,}3 \times Tugas$$

### 💻 Source Code

<details open>
<summary><b>📄 Soal1/mahasiswa.h</b></summary>

```cpp
#ifndef MAHASISWA_H_INCLUDED
#define MAHASISWA_H_INCLUDED

#include <string>
using namespace std;

const int MAX_MHS = 10;

struct mahasiswa {
    string nama;
    string nim;
    float uts;
    float uas;
    float tugas;
    float nilaiAkhir;
};

void inputMhs(mahasiswa &m);
float hitungNilaiAkhir(mahasiswa m);
void tampilMhs(mahasiswa m);

#endif // MAHASISWA_H_INCLUDED
```

</details>

<details open>
<summary><b>📄 Soal1/mahasiswa.cpp</b></summary>

```cpp
#include <iostream>
#include "mahasiswa.h"

using namespace std;

void inputMhs(mahasiswa &m) {
    cout << "Nama       : ";
    getline(cin, m.nama);

    cout << "NIM        : ";
    getline(cin, m.nim);

    cout << "Nilai UTS  : ";
    cin >> m.uts;

    cout << "Nilai UAS  : ";
    cin >> m.uas;

    cout << "Nilai Tugas: ";
    cin >> m.tugas;
    cin.ignore(1000, '\n');

    m.nilaiAkhir = hitungNilaiAkhir(m);
}

float hitungNilaiAkhir(mahasiswa m) {
    return 0.3f * m.uts + 0.4f * m.uas + 0.3f * m.tugas;
}

void tampilMhs(mahasiswa m) {
    cout << "Nama        : " << m.nama << endl;
    cout << "NIM         : " << m.nim << endl;
    cout << "Nilai UTS   : " << m.uts << endl;
    cout << "Nilai UAS   : " << m.uas << endl;
    cout << "Nilai Tugas : " << m.tugas << endl;
    cout << "Nilai Akhir : " << m.nilaiAkhir << endl;
}
```

</details>

<details open>
<summary><b>📄 Soal1/main.cpp</b></summary>

```cpp
#include <iostream>
#include "mahasiswa.h"

using namespace std;

int main() {
    mahasiswa dataMhs[MAX_MHS];
    int n;

    do {
        cout << "Jumlah mahasiswa (1-" << MAX_MHS << "): ";
        cin >> n;
        cin.ignore(1000, '\n');
    } while (n < 1 || n > MAX_MHS);

    cout << "\n=== INPUT DATA MAHASISWA ===" << endl;
    for (int i = 0; i < n; i++) {
        cout << "\n=== Data Mahasiswa ke-" << i + 1 << " ===" << endl;
        inputMhs(dataMhs[i]);
    }

    cout << "\n========== DAFTAR MAHASISWA ==========" << endl;
    for (int i = 0; i < n; i++) {
        cout << "\nMahasiswa ke-" << i + 1 << endl;
        tampilMhs(dataMhs[i]);
    }

    return 0;
}
```

</details>

### 🔍 Penjelasan
- `mahasiswa dataMhs[MAX_MHS]` membuat array berkapasitas 10 mahasiswa.
- Perulangan `do-while` memastikan jumlah data berada pada rentang 1–10.
- `hitungNilaiAkhir()` menerapkan bobot UTS 30%, UAS 40%, dan tugas 30%.
- `getline()` memungkinkan nama mengandung spasi, sedangkan `cin.ignore()` membersihkan *newline* setelah input angka.

### ▶️ Cara Menjalankan
```powershell
cd .\LaprakModul3\Soal1
g++ .\main.cpp .\mahasiswa.cpp -o soal1
.\soal1.exe
```

### 🖥️ Contoh Output
```text
Jumlah mahasiswa (1-10): 2

=== INPUT DATA MAHASISWA ===

=== Data Mahasiswa ke-1 ===
Nama       : Andi Saputra
NIM        : 12345
Nilai UTS  : 80
Nilai UAS  : 90
Nilai Tugas: 85

=== Data Mahasiswa ke-2 ===
Nama       : Budi Santoso
NIM        : 12346
Nilai UTS  : 75
Nilai UAS  : 80
Nilai Tugas: 90

========== DAFTAR MAHASISWA ==========

Mahasiswa ke-1
Nama        : Andi Saputra
NIM         : 12345
Nilai UTS   : 80
Nilai UAS   : 90
Nilai Tugas : 85
Nilai Akhir : 85.5

Mahasiswa ke-2
Nama        : Budi Santoso
NIM         : 12346
Nilai UTS   : 75
Nilai UAS   : 80
Nilai Tugas : 90
Nilai Akhir : 81.5
```

**Verifikasi perhitungan:**

| Nama | Perhitungan | Nilai Akhir |
|---|---|:--:|
| Andi | 0,3(80) + 0,4(90) + 0,3(85) | **85,5** |
| Budi | 0,3(75) + 0,4(80) + 0,3(90) | **81,5** |

### 📸 Screenshot
<p align="center">
  <img src="soal1.png" alt="Screenshot output Soal 1" width="750"><br>
  <em>Gambar 2. Screenshot program Soal 1</em>
</p>

---

<a id="soal2"></a>
## 2️⃣ Soal 2 — ADT Pelajaran

### 📝 Deskripsi
Membuat ADT `pelajaran` dengan atribut `namaMapel` dan `kodeMapel`, fungsi `create_pelajaran()` untuk membentuk objek, serta prosedur `tampil_pelajaran()` untuk menampilkannya.

### 💻 Source Code

<details open>
<summary><b>📄 Soal2/pelajaran.h</b></summary>

```cpp
#ifndef PELAJARAN_H_INCLUDED
#define PELAJARAN_H_INCLUDED

#include <string>
using namespace std;

struct pelajaran {
    string namaMapel;
    string kodeMapel;
};

pelajaran create_pelajaran(string namapel, string kodepel);
void tampil_pelajaran(pelajaran pel);

#endif // PELAJARAN_H_INCLUDED
```

</details>

<details open>
<summary><b>📄 Soal2/pelajaran.cpp</b></summary>

```cpp
#include <iostream>
#include "pelajaran.h"

using namespace std;

pelajaran create_pelajaran(string namapel, string kodepel) {
    pelajaran pel;

    pel.namaMapel = namapel;
    pel.kodeMapel = kodepel;

    return pel;
}

void tampil_pelajaran(pelajaran pel) {
    cout << "Nama Mata Pelajaran : " << pel.namaMapel << endl;
    cout << "Kode Mata Pelajaran : " << pel.kodeMapel << endl;
}
```

</details>

<details open>
<summary><b>📄 Soal2/main.cpp</b></summary>

```cpp
#include <iostream>
#include "pelajaran.h"

using namespace std;

int main() {
    string namapel = "Struktur Data";
    string kodepel = "STD";

    pelajaran pel = create_pelajaran(namapel, kodepel);
    tampil_pelajaran(pel);

    return 0;
}
```

</details>

### 🔍 Penjelasan
- `struct pelajaran` mendefinisikan tipe dengan dua atribut bertipe `string`.
- `create_pelajaran()` berperan sebagai **konstruktor** ADT: mengisi atribut lalu mengembalikan objek.
- `tampil_pelajaran()` termasuk primitif **baca/tulis** untuk menampilkan data.

### ▶️ Cara Menjalankan
```powershell
cd .\LaprakModul3\Soal2
g++ .\main.cpp .\pelajaran.cpp -o soal2
.\soal2.exe
```

### 🖥️ Contoh Output
```text
Nama Mata Pelajaran : Struktur Data
Kode Mata Pelajaran : STD
```

### 📸 Screenshot
<p align="center">
  <img src="soal2.png" alt="Screenshot output Soal 2" width="750"><br>
  <em>Gambar 3. Screenshot program Soal 2</em>
</p>

---

<a id="soal3"></a>
## 3️⃣ Soal 3 — Array 2D dan Pointer

### 📝 Deskripsi
Program menggunakan dua array integer 2D berukuran 3×3 dan dua pointer integer, dengan prosedur untuk:
1. menampilkan isi array 2D;
2. menukar elemen dua array pada posisi tertentu;
3. menukar nilai variabel yang ditunjuk oleh dua pointer.

### 💻 Source Code

<details open>
<summary><b>📄 Soal3/arraypointer.h</b></summary>

```cpp
#ifndef ARRAYPOINTER_H_INCLUDED
#define ARRAYPOINTER_H_INCLUDED

const int BARIS = 3;
const int KOLOM = 3;

void tampilArray(int arr[BARIS][KOLOM]);

void tukarArray(int arr1[BARIS][KOLOM],
                int arr2[BARIS][KOLOM],
                int baris,
                int kolom);

void tukarPointer(int *p1, int *p2);

#endif // ARRAYPOINTER_H_INCLUDED
```

</details>

<details open>
<summary><b>📄 Soal3/arraypointer.cpp</b></summary>

```cpp
#include <iostream>
#include "arraypointer.h"

using namespace std;

void tampilArray(int arr[BARIS][KOLOM]) {
    for (int i = 0; i < BARIS; i++) {
        for (int j = 0; j < KOLOM; j++) {
            cout << arr[i][j] << "\t";
        }
        cout << endl;
    }
}

void tukarArray(int arr1[BARIS][KOLOM],
                int arr2[BARIS][KOLOM],
                int baris,
                int kolom) {
    int temp = arr1[baris][kolom];
    arr1[baris][kolom] = arr2[baris][kolom];
    arr2[baris][kolom] = temp;
}

void tukarPointer(int *p1, int *p2) {
    int temp = *p1;
    *p1 = *p2;
    *p2 = temp;
}
```

</details>

<details open>
<summary><b>📄 Soal3/main.cpp</b></summary>

```cpp
#include <iostream>
#include "arraypointer.h"

using namespace std;

int main() {
    int array1[BARIS][KOLOM] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    int array2[BARIS][KOLOM] = {
        {10, 11, 12},
        {13, 14, 15},
        {16, 17, 18}
    };

    int a = 100;
    int b = 200;

    int *p1 = &a;
    int *p2 = &b;

    cout << "=== ARRAY SEBELUM DITUKAR ===" << endl;
    cout << "\nArray 1:" << endl;
    tampilArray(array1);
    cout << "\nArray 2:" << endl;
    tampilArray(array2);

    // Menukar elemen pada baris indeks 1, kolom indeks 1.
    tukarArray(array1, array2, 1, 1);

    cout << "\n=== ARRAY SETELAH DITUKAR ===" << endl;
    cout << "\nArray 1:" << endl;
    tampilArray(array1);
    cout << "\nArray 2:" << endl;
    tampilArray(array2);

    cout << "\n=== POINTER SEBELUM DITUKAR ===" << endl;
    cout << "Nilai a = " << a << endl;
    cout << "Nilai b = " << b << endl;

    tukarPointer(p1, p2);

    cout << "\n=== POINTER SETELAH DITUKAR ===" << endl;
    cout << "Nilai a = " << a << endl;
    cout << "Nilai b = " << b << endl;

    return 0;
}
```

</details>

### 🔍 Penjelasan
- `tampilArray()` menampilkan elemen array dengan perulangan bersarang.
- `tukarArray()` memakai variabel sementara `temp`. Pemanggilan dengan indeks `(1, 1)` menukar elemen tengah, yaitu `5` dan `14`.
- `p1` menunjuk ke `a` dan `p2` menunjuk ke `b`.
- `tukarPointer()` menukar **nilai** yang ditunjuk, bukan alamat yang disimpan pointer.

### ▶️ Cara Menjalankan
```powershell
cd .\LaprakModul3\Soal3
g++ .\main.cpp .\arraypointer.cpp -o soal3
.\soal3.exe
```

### 🖥️ Contoh Output
```text
=== ARRAY SEBELUM DITUKAR ===

Array 1:
1   2   3
4   5   6
7   8   9

Array 2:
10  11  12
13  14  15
16  17  18

=== ARRAY SETELAH DITUKAR ===

Array 1:
1   2   3
4   14  6
7   8   9

Array 2:
10  11  12
13  5   15
16  17  18

=== POINTER SEBELUM DITUKAR ===
Nilai a = 100
Nilai b = 200

=== POINTER SETELAH DITUKAR ===
Nilai a = 200
Nilai b = 100
```

### 📸 Screenshot
<p align="center">
  <img src="soal3.png" alt="Screenshot output Soal 3" width="750"><br>
  <em>Gambar 4. Screenshot program Soal 3</em>
</p>

---

<a id="kesimpulan"></a>
## ✅ Kesimpulan

1. **ADT** menyatukan tipe data dengan operasi dasarnya sehingga program lebih terstruktur.
2. Pemisahan ke file **`.h`**, **`.cpp`**, dan **`main.cpp`** membuat spesifikasi, implementasi, dan pengujian memiliki peran yang jelas, sehingga kode lebih mudah dibaca, dipelihara, dan digunakan kembali.
3. Pada **Guided**, ADT mahasiswa digunakan untuk menerima data dan menghitung rata-rata dua nilai.
4. Pada **Soal 1**, array of `struct` menyimpan hingga 10 data mahasiswa, dan fungsi menghitung nilai akhir berbobot.
5. Pada **Soal 2**, ADT pelajaran menunjukkan penerapan konstruktor dan prosedur tampil.
6. Pada **Soal 3**, perulangan bersarang menampilkan array 2D, sedangkan variabel sementara dan dereferensi pointer digunakan untuk menukar nilai.

<a id="penutup"></a>
## 🙏 Penutup

Demikian laporan praktikum Modul 3 tentang *Abstract Data Type* ini disusun. Melalui praktikum ini, penulis mempelajari cara merancang tipe data beserta operasinya serta membagi program C++ ke dalam beberapa file. Laporan ini masih memiliki kekurangan, sehingga kritik dan saran yang membangun sangat diharapkan. Semoga laporan ini bermanfaat sebagai bahan belajar Struktur Data.

<a id="pustaka"></a>
## 📚 Daftar Pustaka

1. Modul Praktikum Struktur Data. *Modul 3: Abstract Data Type (ADT)*. Fakultas Informatika, Telkom University.
2. Microsoft Learn. *Header files (C++)*. https://learn.microsoft.com/en-us/cpp/cpp/header-files-cpp
3. Microsoft Learn. *struct (C++)*. https://learn.microsoft.com/en-us/cpp/cpp/struct-cpp
4. cppreference.com. *Functions*. https://en.cppreference.com/w/cpp/language/functions
5. Microsoft Learn. *Arrays (C++)*. https://learn.microsoft.com/en-us/cpp/cpp/arrays-cpp
6. Microsoft Learn. *Raw pointers (C++)*. https://learn.microsoft.com/en-us/cpp/cpp/raw-pointers

---

<div align="center">

[⬆️ Kembali ke atas](#top)

</div>
