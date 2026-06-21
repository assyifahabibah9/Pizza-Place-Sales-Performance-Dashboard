# Pizza Place Sales Performance Dashboard

## 📌 Project Overview
Proyek ini bertujuan untuk menganalisis data transaksi penjualan restoran pizza sepanjang tahun 2015 guna mengekstrak *business insights* yang berharga. Fokus utama dari analisis ini adalah memahami tren waktu penjualan, performa profitabilitas produk, dan perilaku konsumen guna memberikan rekomendasi strategi operasional serta pemasaran yang berbasis data (*data-driven marketing & operations*).

Melalui proyek ini, seluruh proses diolah menggunakan **Microsoft Excel**, mulai dari tahapan *Data Preprocessing & Cleaning*, *Feature Engineering*, *Exploratory Data Analysis (EDA)* menggunakan Pivot Table, hingga penyusunan *Interactive Executive Dashboard*.

---

## 📂 Dataset Documentation
Dataset yang digunakan berisi informasi detail dari setiap item pizza yang dipesan dalam transaksi penjualan. Berikut adalah kamus data (*data dictionary*) dari atribut yang tersedia:

| Nama Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `order_id` | Integer | ID unik untuk setiap struk transaksi/pesanan. |
| `pizza_id` | String | ID unik untuk setiap varian spesifik pizza. |
| `pizza_name_id` | String | ID penghubung untuk nama varian pizza. |
| `quantity` | Integer | Jumlah unit pizza yang dibeli dalam satu baris pesanan. |
| `order_date` | Date | Tanggal saat pesanan dibuat. |
| `order_time` | Time | Jam saat pesanan dibuat. |
| `unit_price` | Currency | Harga satuan untuk satu unit pizza. |
| `total_price` | Currency | Total harga dari akumulasi unit yang dibeli (Quantity x Unit Price). |
| `pizza_size` | String | Ukuran pizza (S, M, L, XL, XXL). |
| `pizza_category` | String | Kategori kelompok pizza (Classic, Supreme, Veggie, Chicken). |
| `pizza_ingredients` | String | Daftar bahan baku (*ingredients*) penyusun pizza. |
| `pizza_name` | String | Nama lengkap komersial dari varian pizza. |

---

## 🛠️ Data Preprocessing & Feature Engineering
Sebelum melakukan analisis, dilakukan tahap pembersihan data (*data cleaning*) dan manipulasi data untuk memperkaya dimensi analisis:

1. **Initial EDA & Missing Value Check:** Hasil pemeriksaan awal menunjukkan tidak terdapat *missing value* (data kosong) pada berkas mentah.
2. **Standarisasi Format Tanggal (`order_date`):** Ditemukan inkonsistensi penulisan pemisah tanggal (penggunaan tanda hubung `-` dan garis miring `/`). Proses penyeragaman dilakukan menggunakan fitur **Data > Text to Columns > Date (MDY)** di Excel agar seluruh baris terbaca sebagai tipe data *Date* yang valid.
3. **Ekstraksi Hari (`Day of Week`):** Menambahkan kolom baru untuk analisis tren harian menggunakan formula:
   ```excel
   =TEXT([@[order_date]], "dddd")
   ```
4. **Ekstraksi Jam (`Hour`):** Menambahkan kolom baru untuk membedakan waktu sibuk berdasarkan jam bulat. Karena format default-nya sempat memunculkan menit/detik kosong (`0:00:00`), solusinya adalah menggunakan formula berikut dan mengubah format sel (*Cell Formatting*) menjadi **General** atau **Number**:
    ```excel
    =HOUR([@[order_time]])

    ```
---

## 📊 Business Questions & Data Answers

Berdasarkan analisis menggunakan **Pivot Table**, berikut adalah jawaban komprehensif atas pertanyaan bisnis utama yang diajukan:

### 1. Berapa total pendapatan dari penjualan?

* **Jawaban:** Total pendapatan (*Total Revenue*) yang berhasil dibukukan sepanjang periode data berjalan adalah sebesar **$817,860**.

### 2. Berapa total pesanan yang diterima?

* **Jawaban:** Restoran berhasil memproses total sebanyak **21,350** pesanan (*Total Orders*).

### 3. Berapa rata-rata pendapatan per pesanan?

* **Jawaban:** Nilai rata-rata pengeluaran pelanggan per transaksi (*Average Order Value* / AOV) adalah sebesar **$38.31**.

### 4. Berapa jumlah pizza terjual per kategori pizza?

* **Jawaban:** Kelompok pizza **Classic** mencetak volume penjualan fisik tertinggi secara total kuantitas unit terjual:
* **Classic:** 14,888 unit (30%)
* **Veggie:** 11,649 unit (24%)
* **Supreme:** 11,987 unit (24%)
* **Chicken:** 11,050 unit (22%)



### 5. TOP 5 Varian pizza apa yang menyumbang pendapatan terbesar dan TOP 5 terkecil?

* **Top 5 Revenue-Generating Pizzas:** Didominasi kuat oleh varian berbasis daging ayam (*Chicken category*).
1. *The Thai Chicken Pizza* ($43,434.25)
2. *The Barbecue Chicken Pizza* ($42,768.00)
3. *The California Chicken Pizza* ($41,409.50)
4. *The Classic Deluxe Pizza* ($38,180.50)
5. *The Spicy Italian Pizza* ($34,831.25)


* **Bottom 5 Revenue-Contributing Pizzas:**
1. *The Brie Carre Pizza* ($11,588.50)
2. *The Green Garden Pizza* ($13,955.75)
3. *The Spinach Supreme Pizza* ($15,277.75)
4. *The Mediterranean Pizza* ($15,360.50)
5. *The Spinach Pesto Pizza* ($15,596.00)



### 6. Bagaimana tren pendapatan per bulan?

* **Jawaban:** Grafik bulanan menunjukkan pendapatan bulanan yang relatif stabil di kisaran $64k - $72k. Puncak pendapatan tertinggi dicapai pada bulan **Juli** ($72,557.90), sedangkan titik penjualan terendah berada di bulan **Oktober** ($64,027.60).

### 7. Di jam berapa pesanan melonjak tajam?

* **Jawaban:** Lonjakan pesanan harian terfokus sangat ekstrem pada dua waktu *peak hours*, yaitu **jam makan siang (12:00 - 13:00)** dengan puncak tertinggi mencapai 6,776 pesanan, dan diikuti oleh **jam makan malam (17:00 - 18:00)** sebesar 5,417 pesanan. Informasi ini sangat bermanfaat untuk melakukan optimasi pembagian giliran kerja (*shift*) staf di dapur.

### 8. Hari apa yang mencetak penjualan tertinggi? Apakah *weekend* selalu lebih ramai daripada *weekday*?

* **Jawaban:** Volume penjualan harian tertinggi diraih pada hari **Jumat** (8,242 unit terjual) disusul hari **Sabtu** (7,493 unit). Hal ini membuktikan bahwa akhir pekan (*weekend*) cenderung menggerakkan volume transaksi lebih masif dibanding awal pekan (*weekday*).

### 9. Bagaimana pendapatan per kategori pizza berdasarkan ukurannya?

* **Jawaban:** Ukuran **Large (L)** secara konsisten memberikan kontribusi finansial terbesar di hampir semua kategori produk. Pada kategori *Veggie*, ukuran L menyumbang $104,202.70, dan pada kategori *Chicken* menyumbang $102,339.00. Sebaliknya, ukuran XL dan XXL hanya tersedia eksklusif pada kategori *Classic* dengan kontribusi yang sangat kecil.

---

## 📈 Dashboard Interface & Layout

![alt text](Dashboard.png)

### Desain & Fitur Utama Dashboard:

* **KPI Metrics Block:** Menampilkan informasi agregat *Total Revenue*, *Total Orders*, dan *AOV* di bagian paling atas untuk mempermudah pimpinan memantau kondisi kesehatan bisnis secara instan.
* **Interactive Slicers:** Dilengkapi dengan slicer dinamis *Day of Week* dan *Pizza Category* yang terhubung ke seluruh grafik, memungkinkan pengguna melakukan *deep-dive filter* secara fleksibel.

---

## 💡 Strategic Executive Summary

### Business Findings

* **Top Product:** Kategori *Chicken* mendominasi pendapatan tertinggi restoran, sedangkan varian *The Brie Carre* mencatatkan performa terendah (*low revenue*).
* **Peak Hours:** Penjualan mencapai puncak pada hari **Jumat** dan jam makan siang (**12:00 - 13:00**), yang berpotensi memicu *bottleneck* antrean operasional dapur.
* **Key Metric:** Rata-rata nilai transaksi per pelanggan (*Average Order Value*) stabil di angka **$38.31**.

### Actionable Solutions

* **Early Bird Promo:** Berikan diskon khusus atau menu paket pada pukul 11:00 - 11:45 guna memecah penumpukan antrean pada jam makan siang dan mengoptimalkan kapasitas dapur.
* **Menu Optimization:** Terapkan strategi *cross-selling* atau *bundling* (memadukan varian *Bottom 5* yang kurang laku dengan menu populer) untuk menghabiskan stok bahan baku, serta batasi suplai bahan baku varian rendah peminat demi menekan *food waste*.

---

## 🛠️ Tech Stack & Tools Used

* **Software:** Microsoft Excel
* **Features:** Text to Columns, Structured References, Pivot Table, Cell Formatting, Calculated Fields, Slicers, Dashboard Design.
