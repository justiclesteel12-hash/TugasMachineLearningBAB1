# TugasMachineLearningBAB1
# Praktikum Machine Learning - Bab 1: Klasifikasi Bunga Iris (KNN)

Implementasi alur kerja Machine Learning sederhana (end-to-end) menggunakan Python di Google Colab.

## Isi Praktikum

| Praktikum | Materi |
|---|---|
| 1.1 | Persiapan library |
| 1.2 | Import dataset |
| 1.3 | Preprocessing (eksplorasi awal) |
| 1.4 | Training model |
| 1.5 | Evaluasi |
| 1.6 | Visualisasi |

## Library

- pandas
- numpy
- matplotlib
- scikit-learn

## Dataset

Dataset Iris bawaan Scikit-learn: 150 data, 4 fitur numerik, dan 3 kelas (setosa, versicolor, virginica), masing-masing 50 data.

## Model

K-Nearest Neighbors (KNN) dengan n_neighbors=3. Data dibagi 80% latih (120 data) dan 20% uji (30 data) dengan random_state=42 dan stratify=y.

## Hasil

Akurasi pada data uji: *100.00%*
