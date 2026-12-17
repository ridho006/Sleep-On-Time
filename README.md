# Sistem Rekomendasi Durasi Jam Tidur dengan Case-Based Reasoning

Proyek ini mengimplementasikan **Case-Based Reasoning (CBR)** untuk merekomendasikan durasi tidur dalam satuan jam berdasarkan profil individu. Implementasi dibuat dalam notebook Jupyter dan menggunakan **Cosine Similarity** untuk mencari kasus yang paling mirip pada basis kasus.

Notebook utama: [`CBR_Rekomendasi_Durasi_Jam_Tidur.ipynb`](CBR_Rekomendasi_Durasi_Jam_Tidur.ipynb)

## Gambaran Proyek

Setiap individu direpresentasikan oleh tujuh atribut:

- Gender
- Usia
- Pekerjaan
- Tingkat aktivitas fisik
- Tingkat stres
- Kategori BMI
- Jumlah langkah harian

Solusi dari setiap kasus adalah **durasi tidur rata-rata** yang diperoleh dari observasi dengan kombinasi atribut yang sama.

## Struktur Direktori

```text
rekomendasi_jam_tidur/
|-- CBR_Rekomendasi_Durasi_Jam_Tidur.ipynb
|-- Dataset_Rekomendasi_Durasi_Jam_Tidur.csv
|-- Basis_Kasus_CBR_Terbaru.csv
`-- README.md
```

## Dataset

### Dataset sumber

`Dataset_Rekomendasi_Durasi_Jam_Tidur.csv` berisi **374 baris dan 13 kolom**. Kolom penting yang digunakan pada proses CBR adalah:

- `Gender`
- `Age`
- `Occupation`
- `Physical Activity Level`
- `Stress Level`
- `BMI Category`
- `Daily Steps`
- `Sleep Duration`

Rentang durasi tidur pada dataset sumber adalah **5.8 sampai 8.5 jam**.

### Basis kasus

Basis kasus dibentuk dengan mengelompokkan observasi berdasarkan tujuh atribut profil. Untuk setiap kelompok, notebook menghitung:

- `Durasi_Tidur_Rata_rata`: rata-rata `Sleep Duration`
- `Jumlah_Observasi`: jumlah observasi dalam kelompok

Pembentukan kelompok menghasilkan **77 profil kasus**.

Basis kasus hasil tahap _retain_ disimpan pada [`Basis_Kasus_CBR_Terbaru.csv`](Basis_Kasus_CBR_Terbaru.csv). File tersebut berisi 78 kasus, termasuk satu kasus baru yang ditambahkan pada tahap _retain_.

## Alur Case-Based Reasoning

1. **Retrieve**: mengubah atribut kasus menjadi vektor numerik dan menghitung kemiripan dengan setiap kasus pada basis kasus menggunakan Cosine Similarity.
2. **Reuse**: mengambil solusi dari kasus dengan kemiripan tertinggi.
3. **Revise**: memilih sampai lima kasus yang memiliki kemiripan minimal `0.80`, kemudian menghitung rata-rata durasi tidur berbobot terhadap nilai kemiripan. Hasil revisi harus berada dalam rentang durasi tidur dataset agar dinyatakan layak.
4. **Retain**: menyimpan kasus baru beserta solusi akhir ke basis kasus apabila hasil validasi terpenuhi.

## Representasi Fitur

Nilai kategorikal dikodekan secara numerik sebagai berikut:

| Atribut | Representasi |
|---|---|
| Gender | Female = 1, Male = 2 |
| Age | Nilai usia dibagi 10 |
| Occupation | Accountant sampai Teacher dikodekan 1 sampai 11 |
| Physical Activity Level | Nilai aktivitas dibagi 10 |
| Stress Level | Digunakan langsung |
| BMI Category | Normal = 1, Normal Weight = 2, Overweight = 3, Obese = 4 |
| Daily Steps | Jumlah langkah dibagi 1000 |

Notebook juga menyediakan eksperimen representasi _one-hot encoding_ sebagai pembanding untuk atribut Gender, Occupation, dan BMI Category.

## Persamaan Cosine Similarity

```text
cosine_similarity(X, Y) = (X · Y) / (|X| × |Y|)
```

Nilai mendekati 1 berarti dua vektor memiliki kemiripan arah yang lebih tinggi.

## Contoh Kasus Baru

Notebook menggunakan contoh kasus berikut:

| Atribut | Nilai |
|---|---:|
| Gender | Female |
| Age | 35 |
| Occupation | Nurse |
| Physical Activity Level | 45 |
| Stress Level | 5 |
| BMI Category | Normal |
| Daily Steps | 6500 |

Untuk contoh kasus tersebut:

- Kasus lama paling mirip adalah **ID Kasus 67**
- Nilai Cosine Similarity **0.9863**
- Solusi durasi tidurnya **7.10 jam**
- Jumlah observasi pada profil tersebut **1**
- Rekomendasi hasil revisi berbobot adalah **6.99 jam** dan dinyatakan layak pada rentang dataset

Nilai pada README dihitung dari data dan parameter yang digunakan dalam notebook.

## Cara Menjalankan

### 1. Masuk ke direktori proyek

```powershell
cd C:\project-python\rekomendasi_jam_tidur
```

### 2. Pasang dependensi

Notebook menggunakan `pandas` dan `math` dari pustaka bawaan Python:

```powershell
py -m pip install pandas jupyter
```

### 3. Jalankan notebook

```powershell
py -m jupyter notebook CBR_Rekomendasi_Durasi_Jam_Tidur.ipynb
```

Urutan eksekusi disarankan dari sel pertama sampai sel terakhir agar:

- basis kasus terbentuk,
- similarity dihitung,
- hasil revisi diperoleh,
- serta `Basis_Kasus_CBR_Terbaru.csv` diperbarui.

## Catatan

- Notebook mengandung eksperimen one-hot encoding, tetapi hasil utama di bagian _retrieve_ menggunakan vektor numerik berbobot manual.
- Tahap _retain_ menambah kasus baru ke basis kasus. Menjalankan sel tersebut berulang kali dapat menambah baris kasus baru yang berbeda atau dengan ID baru.
- Rekomendasi adalah hasil pemodelan kasus historis dan bukan pengganti saran tenaga kesehatan.