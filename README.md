# Tugas Operasi Riset: Teori Antrian, Shortest Path, dan Maximum Flow

**Nama:** Kayla Aprilia  
**NIM:** 52250057  
**Program Studi:** Sains Data, Institut Teknologi Sains Bandung  

## Isi folder

| Berkas | Keterangan |
|---|---|
| `Laporan_Operasi_Riset.pdf` | Laporan akhir (BAB I–VI, daftar pustaka, lampiran, dan deklarasi AI) |
| `Laporan_Operasi_Riset.docx` | Laporan dalam format Word yang dapat diedit |
| `01_Analisis_Operasi_Riset.ipynb` | Notebook Python berisi seluruh perhitungan ketiga studi kasus beserta output |
| `lampiran/Tabel_Hasil_Teori_Antrian.xlsx` | Tabel kedatangan, λ per slot, dan kinerja M/M/2 dan M/M/3 |
| `lampiran/Tabel_Hasil_Shortest_Path.xlsx` | Iterasi Dijkstra, seluruh jalur, dan daftar sisi |
| `lampiran/Tabel_Hasil_Maximum_Flow.xlsx` | Kapasitas koridor, iterasi Edmonds-Karp, residual, min-cut, dan pembanding kg |

## Sumber data

Dataset tersedia di repositori GitHub: https://github.com/kayieeela/Dataset-Riset-Operasi

1. `1_Dataset_Teori_Antrian_Setiawannie_2025.xlsx` (Setiawannie, 2025)
2. `2_Dataset_Shortest_Path_Silaban_2025.xlsx` (Silaban dkk., 2025)
3. `3_Dataset_Maximum_Flow_Mustiko_2022.xlsx` (Mustiko dkk., 2022)

Seluruh data bersifat data sekunder. Tidak ada observasi lapangan yang dilakukan penulis.

## Cara menjalankan notebook

1. Buka `01_Analisis_Operasi_Riset.ipynb` di Jupyter Notebook atau Google Colab.
2. Jalankan semua cell dari atas ke bawah (Run All).
3. Notebook akan mengunduh ketiga dataset dari GitHub secara otomatis. Tidak perlu mengunggah file terpisah.

**Library yang dibutuhkan:** `pandas`, `numpy`, `matplotlib`, `networkx`, `openpyxl`.  
Di Colab, seluruh library di atas sudah tersedia. Di Jupyter lokal, instal dengan:

```
pip install pandas numpy matplotlib networkx openpyxl
```

## Catatan

- Parameter μ = 157 motor/jam diturunkan dari jurnal dan diperlakukan sebagai asumsi. Analisis sensitivitasnya ada pada BAB III dan notebook.
- Graf shortest path dimodelkan berarah sesuai urutan Tabel 2 jurnal. Rute optimal tetap sama jika jaringan dibuat dua arah.
- Kapasitas utama pada maximum flow menggunakan volume (m³/hari). Kapasitas berat (kg) hanya sebagai pembanding karena nilai total di jurnal tidak dapat direproduksi.
