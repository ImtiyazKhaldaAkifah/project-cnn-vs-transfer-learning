# Klasifikasi Citra Biner Menggunakan CNN dari Nol vs Transfer Learning
### Tugas Machine Learning 2 (Teknik Informatika)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-2.15%2B-orange?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-⚡-red?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/Google_Colab-Sukses-yellow?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab">
</p>

---

## 💻 Identitas Mahasiswa
* 🆔 **Nama** : Imtiyaz Khalda Akifah
* 📧 **Email**: imtiyazkhaldaakifah86@student.cs.unida.gontor.ac.id
* 🏫 **Prodi** : Teknik Informatika, Universitas Darussalam Gontor
* 📚 **Mata Kuliah** : Machine Learning 2

---

## 📝 Deskripsi Singkat Project
Project ini merupakan eksperimen komparatif klasifikasi citra biner (**Kucing vs Anjing**) menggunakan dua paradigma arsitektur *Deep Learning* yang berbeda:
1. **Jaringan Saraf Konvolusional Mandiri (CNN from Scratch)**: Melatih model dari nol menggunakan struktur 3 layer konvolusi bertahap berbasis sub-dataset CIFAR-10.
2. **Transfer Learning (MobileNetV2)**: Memanfaatkan ekstraksi fitur dari model pralatih (*pretrained model*) yang telah matang di dataset ImageNet untuk melatih data resolusi tinggi.

Eksperimen difokuskan pada analisis fenomena konvergensi, penanganan anomali *overfitting* melalui regulasi *dropout*, serta efisiensi komputasi pada lingkungan Google Colab.

---

## 📊 Ringkasan Hasil Eksperimen

Hasil pengujian kuantitatif menunjukkan keunggulan mutlak strategi transfer pengetahuan dalam stabilitas akurasi:

| Metrik Evaluasi | CNN from Scratch (CIFAR-10) | Transfer Learning (MobileNetV2) |
| :--- | :---: | :---: |
| **Akurasi Training** | 80.61% | **94.20%** |
| **Akurasi Validation** | 70.33% | **91.50%** |
| **Loss Training** | 0.4252 | **0.1510** |
| **Loss Validation** | 0.6101 | **0.2350** |
| **Durasi per Epoch** | **~7 - 10 Detik** | ~15 Detik |
| **Stabilitas Grafik** | Mengalami *Overfitting* berat | Sangat Stabil & Konvergen |

---

## 🛠️ Library Utama yang Digunakan
* **TensorFlow & Keras**: Framework utama untuk penyusunan layer sekuensial, pemanggilan model MobileNetV2, dan eksekusi proses training.
* **NumPy**: Untuk manipulasi array matriks piksel citra digital biner.
* **Matplotlib**: Untuk visualisasi grafik fluktuasi akurasi (*loss* vs *accuracy*) selama epoch berlangsung.
* **Scikit-Learn**: Untuk ekstraksi metrik pengujian performa model.

---

## 📂 Struktur Folder Project

Kondisi repositori lokal diatur dengan struktur direktori yang bersih, modular, dan mematuhi ketentuan tugas:

```text
project-cnn-vs-transfer-learning/
│
├── 📁 dataset/
│    └── link_dataset.txt          # File teks berisi tautan unduhan dataset eksternal
│
├── 📁 notebook/
│    └── cnn_vs_transfer_learning.ipynb  # File eksperimen utama Jupyter Notebook (.ipynb)
│
├── 📁 report/
│    └── laporan.pdf               # Laporan resmi format IEEE (Maksimal 10 Halaman)
│
├── 📄 requirements.txt            # Daftar pustaka dependensi lingkungan Python
└── 📄 README.md                   # Dokumentasi resmi proyek (File ini)