# K-Means Clustering

Repository ini berisi implementasi algoritma K-Means Clustering pada dua dataset yang berbeda, yaitu GPS Trajectories dan Country Data. Proyek ini bertujuan untuk mengeksplorasi penerapan teknik clustering dalam mengelompokkan data berdasarkan kemiripan karakteristik yang dimiliki.

## Tentang K-Means Clustering

K-Means merupakan algoritma unsupervised learning yang digunakan untuk membagi data ke dalam sejumlah cluster. Algoritma ini bekerja dengan mengelompokkan data berdasarkan jaraknya terhadap pusat cluster (centroid) dan melakukan pembaruan centroid secara iteratif hingga diperoleh hasil yang stabil.

Pada implementasi ini digunakan 3 cluster (K = 3).

## Dataset

### GPS Trajectories

Dataset GPS Trajectories berisi data perjalanan yang direkam menggunakan perangkat GPS. Implementasi pada dataset ini digunakan untuk menganalisis pola data perjalanan melalui proses clustering.

Sumber: https://archive.ics.uci.edu/dataset/354/gps+trajectories

### Country Data

Dataset Country Data memuat berbagai indikator sosial dan ekonomi dari sejumlah negara. Clustering dilakukan untuk mengelompokkan negara-negara yang memiliki karakteristik yang serupa berdasarkan atribut yang tersedia.

Sumber: https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data

## Library

- pandas
- numpy
- matplotlib
- scikit-learn

## Kesimpulan

Implementasi K-Means Clustering pada kedua dataset menunjukkan bahwa metode ini dapat digunakan untuk mengelompokkan data berdasarkan kemiripan karakteristik tanpa memerlukan label kelas. Hasil clustering kemudian divisualisasikan untuk membantu proses analisis dan interpretasi data.
