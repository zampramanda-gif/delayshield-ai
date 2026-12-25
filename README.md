# delayshield-ai# DelayShield AI: Flight Delay Prediction ✈️ ff

Proyek tugas akhir untuk memprediksi potensi keterlambatan penerbangan menggunakan **Multilayer Perceptron (MLP)** dan **Random Forest** berdasarkan data historis penerbangan.

## 📌 Deskripsi Proyek
DelayShield AI bertujuan membantu penumpang dan penyedia layanan perjalanan mengantisipasi risiko keterlambatan jadwal penerbangan berdasarkan pola maskapai, rute, jarak tempuh, dan waktu keberangkatan.

📊 Dataset
- **Tipe Data:** Tabular (CSV)
- **Sumber:** [Kaggle - Airline Delay and Cancellation Data](https://www.kaggle.com/datasets/yuanyuwendymu/airline-delay-and-cancellation-data-2009-2018)

## 🛠️ Teknologi yang Digunakan
- Python 3.x
- Pandas & NumPy (Data Preprocessing)
- Scikit-Learn (Random Forest, Evaluasi, & Split Data)
- TensorFlow / Keras (Multilayer Perceptron)
- Streamlit (Opsional untuk Web App)

## 📂 Struktur Repositori
```text
delayshield-ai/
├── data/               # Dataset mentah & hasil preprocessing (tidak di-upload jika >100MB)
├── notebooks/          # Jupyter Notebook untuk EDA & training model
├── src/                # Script Python untuk preprocessing & prediksi
├── requirements.txt    # Daftar library yang dibutuhkan
├── .gitignore          # File yang diabaikan Git
└── README.md           # Dokumentasi proyek
