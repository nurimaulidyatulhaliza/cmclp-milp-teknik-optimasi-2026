# "Analisis Perbandingan Formulasi Model Replikasi dan Pengembangan pada Capacitated Maximal Covering Location Problem (CMCLP) Menggunakan Pendekatan Mixed Integer Linear Programming (MILP)"

Proyek Ujian Akhir Semester (UAS) Mata Kuliah **Teknik Optimasi**  
Program Studi **S1 Sains Data (Angkatan 2024)** — Universitas Negeri Surabaya  
**Dosen Pengampu:** Moh. Khoridatul Huda, S.Pd., M.Si., Ph.D.

---

## Anggota Kelompok 8
| No | Nama Lengkap | NIM |
| :--- | :--- | :--- |
| 1 | Naila Alya Furqon | 24031554069 |
| 2 | Maris Alsabina Azzahra | 24031554188 |
| 3 | Nuri Maulidyatul Haliza | 24031554160 |

---

## Deskripsi Proyek
Repositori ini berisi implementasi komputasi untuk menyelesaikan permasalahan penentuan lokasi gudang distribusi (*Capacitated Maximal Covering Location Problem* / CMCLP) menggunakan pendekatan *Mixed Integer Linear Programming* (MILP) dengan solver `PuLP` (CBC).

## Ringkasan Eksperimen
- **Model A (Replikasi):** Memaksimalkan total alokasi distribusi tanpa pembatas atas permintaan maupun filter radius jarak pada fungsi tujuan.
- **Model B (Pengembangan):** Meminimalkan total jarak pengiriman berbobot dengan kendala pemenuhan permintaan tepat ($= D_i$) dan matriks cakupan biner ($h_{ij}$), menghasilkan konfigurasi gudang optimal **DC1, DC3, DC4** dengan total jarak **26.170 unit-km** tanpa pelanggaran kapasitas maupun radius jarak.

## Isi Repositori
- `Kelompok 8_Project Teknik Optimasi UAS.ipynb` — Notebook Google Colab berisi formulasi model matematis, kode solver MILP, analisis sensitivitas, dan evaluasi perbandingan model.

## Cara Menjalankan
1. Buka file `Kelompok 8_Project Teknik Optimasi UAS.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook**.
2. Instal library `pulp` dengan menjalankan `!pip install pulp` pada sel pertama.
3. Jalankan seluruh sel (*Run all*) secara berurutan.

## Referensi Utama
- Jurnal Ilmiah Teknik Industri (Universitas Muhammadiyah Malang): [Tautan Artikel Referensi](https://ejournal.umm.ac.id/index.php/industri/article/view/4976/pdf)
