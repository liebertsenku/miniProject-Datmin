# 🚀 Web Scraping: Tugas Mandiri & Mini Project

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.12%2B-green.svg)](https://www.crummy.com/software/BeautifulSoup/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-orange.svg)](https://pandas.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Repositori ini berisi implementasi proyek **Web Scraping** untuk mata kuliah **Data Mining** yang mengintegrasikan tugas **Latihan Mandiri** dan **Mini Project** ke dalam satu Jupyter Notebook profesional (`.ipynb`). Seluruh proses pemrosesan dan ekstraksi struktur HTML dilakukan secara etis menggunakan pustaka **BeautifulSoup4** dan **Pandas**.

---

## 📂 Struktur Repositori

```text
miniProject-Datmin/
│
├── 📓 Tugas_Mandiri_dan_Mini_Project_Web_Scraping.ipynb  # Notebook utama (sudah dijalankan beserta output)
├── 📖 README.md                                          # Dokumentasi proyek
└── 📁 output/                                            # Folder hasil ekspor dataset
    ├── 📄 countries_of_the_world.csv                     # Dataset Negara, Ibukota, Populasi & Luas
    ├── 📄 hockey_teams.csv                               # Dataset Statistik Tim Hoki (Paginasi 5 Halaman)
    ├── 📄 oscar_winning_films.csv                        # Dataset Film Pemenang Oscar (2010 - 2015)
    ├── 📄 quotes_data.csv                                # Dataset Kutipan dari Quotes To Scrape (CSV)
    ├── 📊 quotes_data.xlsx                               # Dataset Kutipan dari Quotes To Scrape (Excel)
    └── 📄 quotes_categories.csv                          # Dataset Kategori / Tags Kutipan
```

---

## 🎯 Cakupan Tugas & Fitur Ekstraksi

### 📌 Bagian 1: Latihan Mandiri (`quotes.toscrape.com`)
- **Ekstraksi Kategori**: Mengambil *Top Ten Tags* pada halaman utama serta seluruh tag unik dari kutipan.
- **Scraping Multiple Pages**: Mengekstrak kutipan, penulis, dan tag dari **3 halaman pertama**.
- **Ethical Scraping (Polite Delay)**: Menambahkan jeda waktu **2 detik (`time.sleep(2)`)** setiap request antar halaman untuk menghindari beban berlebih pada server target.
- **Multi-Format Export**: Menyimpan dataset hasil ekstraksi ke dalam format **Excel (`.xlsx`)** dan **CSV (`.csv`)**.

### 📌 Bagian 2: Mini Project (`scrapethissite.com/pages/`)
Melakukan web scraping pada 3 sub-halaman dengan tingkat kompleksitas dan arsitektur web yang berbeda menggunakan **BeautifulSoup**:
1. **Countries of the World (A Simple Example)**
   - Ekstraksi elemen HTML statis standar (`<div class="country">`).
   - Membersihkan data teks dan melakukan konversi tipe data numerik pada kolom `Population` (int) dan `Area` (float).
2. **Hockey Teams (Forms, Searching and Pagination)**
   - Menangani navigasi paginasi tabel secara dinamis dengan parameter `?page_num={i}`.
   - Mengambil 5 halaman pertama (dapat disesuaikan hingga 24 halaman) dengan jeda waktu etis 1 detik.
   - Ekstraksi 9 kolom statistik pertandingan tim hoki secara lengkap.
3. **Oscar Winning Films (AJAX and Javascript)**
   - Mengombinasikan BeautifulSoup untuk memparsing struktur navigasi tahun penghargaan (`<a class="year-link">`) pada HTML utama.
   - Melakukan iterasi pengambilan data film tahun 2010 hingga 2015 dan menyusunnya ke dalam satu dataset terpadu.

---

## 🚀 Cara Menjalankan Notebook Secara Lokal

1. **Clone repositori ini**:
   ```bash
   git clone https://github.com/username/miniProject-Datmin.git
   cd miniProject-Datmin
   ```

2. **Install dependensi pustaka Python yang dibutuhkan**:
   ```bash
   pip install requests beautifulsoup4 pandas openpyxl jupyter
   ```

3. **Jalankan Jupyter Notebook**:
   ```bash
   jupyter notebook Tugas_Mandiri_dan_Mini_Project_Web_Scraping.ipynb
   ```

---
*Dibuat untuk memenuhi tugas mandiri & mini project mata kuliah Data Mining dengan standar penulisan kode industri yang bersih, modular, dan terdokumentasi.*