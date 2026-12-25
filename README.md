# TripPulse AI: Analisis Sentimen Ulasan Destinasi Wisata dan Hotel Menggunakan LSTM dan IndoBERT

## a. Deskripsi Proyek

Proyek ini merupakan aplikasi AI berbasis web yang dibuat untuk mengklasifikasikan sentimen ulasan wisatawan terhadap destinasi wisata dan hotel (*Positif*, *Netral*, atau *Negatif*) berdasarkan teks ulasan pengguna.

* **Tujuan:** Membandingkan performa model *Long Short-Term Memory (LSTM)* dan *IndoBERT* (atau *Bi-LSTM / Transformer*) pada data teks ulasan serta menyajikannya dalam antarmuka web interaktif berbasis Streamlit.
* **Sumber Dataset:** [Trip Advisor Hotel Reviews - Kaggle](https://www.kaggle.com/datasets/andrewmvd/trip-advisor-hotel-reviews)
  * Total data: 20.491 baris ulasan (`tripadvisor_hotel_reviews.csv`)
  * Pembagian data: 80% Data latih dan 20% Data uji *(sesuaikan jika nanti kamu ubah rasionya)*

## b. Langkah-langkah Instalasi

1. Clone repositori ini:
   ```bash
   git clone [https://github.com/USERNAME_KAMU/trippulse-ai.git](https://github.com/USERNAME_KAMU/trippulse-ai.git)
   cd trippulse-ai
