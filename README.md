# MalnutriScan AI

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Ready-orange?logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-Prototype-brightgreen)

> A modular AI-powered nutrition screening app for children, built with Streamlit, XGBoost, and interpretable clinical guidance.

## 🚀 Ringkasan Proyek
MalnutriScan AI membantu mendeteksi risiko malnutrisi dan stunting pada anak dengan cepat menggunakan data antropometrik dan status klinis. Proyek ini menggabungkan model prediksi XGBoost dengan dashboard visual analytics, sistem rekomendasi, dan antarmuka interaktif yang siap dijalankan.

## ✨ Fitur Utama
- **Prediksi Gizi Anak:** Menggunakan model XGBoost untuk memprediksi kategori nutrisi seperti normal, moderate, dan severe.
- **Dashboard Analitik:** Menampilkan ringkasan metrik, distribusi kategori, dan tren data historis.
- **UI Streamlit Modular:** Terdiri dari halaman utama, prediksi, analytics, dan dashboard yang terpisah.
- **Sistem Rekomendasi:** Memberikan nasihat nutrisi dan tindakan follow-up berdasarkan hasil prediksi.
- **Data History:** Menyimpan riwayat prediksi pada `data/prediction_history.csv` untuk analisis lebih lanjut.

## 📁 Struktur Proyek
- `app.py` – entrypoint Streamlit utama.
- `dashboard.py` – tampilan dashboard landing page dan statistik dataset.
- `prediction.py` – halaman input pengguna dan tampilan hasil prediksi.
- `analytics.py` – halaman analitik dan visualisasi data riwayat.
- `model.py` – utilitas pemuatan model dan tes evaluasi lokal.
- `navigation.py` – navigasi top bar antar halaman.
- `utils.py` – helper untuk pemuatan SVG dan utility lain.
- `yapayzeka.py` – notebook/script eksplorasi dan eksperimen model.
- `data/prediction_history.csv` – riwayat prediksi aplikasi.
- `model/` – model XGBoost dan artifact pendukung.
- `icon/` – aset ikon SVG untuk tampilan aplikasi.

## 📦 Persiapan & Jalankan
1. Buat virtual environment Python.
2. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan aplikasi Streamlit:
   ```bash
   streamlit run app.py
   ```

## 🧠 Dataset
Nama file dataset utama:
- `malnutrition_data.csv`

Dataset ini digunakan untuk analisis, pelatihan model, dan statistik pada dashboard.

## 💡 Tips
- Pastikan folder `model/` berisi `xgboost_model.pkl`, `scaler.pkl`, dan `label_encoder.pkl`.
- Jika model tidak ditemukan, aplikasi akan memberikan peringatan dan meminta file yang diperlukan.

## 🔧 Catatan Teknis
- Arsitektur aplikasi dibangun modular agar mudah dikembangkan.
- `app.py` menghubungkan halaman menggunakan `st.session_state` dan `navigation.py`.
- `analytics.py` dan `dashboard.py` menggunakan gaya CSS embedded untuk tampilan UI lebih rapi.

## 🎯 Tujuan
Proyek ini dirancang untuk menjadi prototipe solusi kesehatan digital yang membantu tenaga medis, peneliti, atau praktisi gizi mengevaluasi risiko malnutrisi secara cepat dan mudah.
