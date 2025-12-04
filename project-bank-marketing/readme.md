# Bank Marketing Dataset — End-to-End Data Analysis & Machine Learning

Proyek ini merupakan analisis komprehensif yang mencakup proses pembersihan data, eksplorasi data, preprocessing, dan baseline modeling menggunakan dataset **Bank Marketing** dari UCI Machine Learning Repository.

Notebook ini dirancang sebagai pipeline lengkap untuk mempersiapkan dataset sebelum digunakan dalam model Machine Learning tingkat lanjut.

---

## 📌 **Tujuan Proyek**
- Membersihkan data dari missing values, outliers, dan duplikasi.
- Melakukan eksplorasi data (EDA) untuk memahami pola dan distribusi.
- Melakukan encoding fitur kategorikal dan scaling fitur numerik.
- Membangun model baseline Machine Learning menggunakan Logistic Regression.
- Menyiapkan dataset untuk modeling lanjutan (Random Forest, XGBoost, dll).

---

## 🧹 **Tahapan Utama**

### **1. Data Cleaning**
- Missing values diidentifikasi dan ditangani.
- Outliers dibersihkan menggunakan metode IQR.
- Duplicate rows dihapus dari dataset.

### **2. Exploratory Data Analysis (EDA)**
- Visualisasi distribusi fitur numerik.
- Analisis hubungan antar variabel.
- Identifikasi fitur paling berpengaruh, seperti:
  - `duration`
  - `contact`
  - `poutcome`

### **3. Data Preprocessing**
- Encoding fitur kategorikal (One-Hot Encoding).
- Scaling fitur numerik (StandardScaler).
- Dataset disiapkan sepenuhnya untuk modeling.

### **4. Baseline Modeling**
Model pertama yang dibangun:
- **Logistic Regression**

Model ini memberikan gambaran awal performa dan menjadi pembanding untuk model lanjutan.

---

## ✅ **Kesimpulan Akhir**
- Dataset berhasil dibersihkan dari missing values, outliers, dan duplikasi.
- Proses encoding dan scaling berjalan dengan baik sehingga fitur siap digunakan oleh model.
- Beberapa fitur ditemukan memiliki pengaruh kuat terhadap hasil kampanye marketing.
- Model Logistic Regression berhasil dibuat sebagai baseline.
- Notebook kini menjadi pipeline end-to-end yang siap untuk pengembangan model machine learning lanjutan.

---

## 📂 **Struktur Project**
bank_marketing_project/
│
├── bank_marketing_project.ipynb # Notebook utama
├── data/ # Dataset mentah atau hasil preprocessing
├── models/ # Model ML yang disimpan (opsional)
└── README.md # Dokumentasi project