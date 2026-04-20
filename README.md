# 🫁 Dự Án: Phân Loại Mức Độ Ung Thư Phổi Bằng Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Mục Lục

- [Giới Thiệu](#giới-thiệu)
- [Thành Viên Nhóm](#thành-viên-nhóm)
- [Tính Năng](#tính-năng)
- [Yêu Cầu Hệ Thống](#yêu-cầu-hệ-thống)
- [Cài Đặt](#cài-đặt)
- [Cấu Trúc Dự Án](#cấu-trúc-dự-án)
- [Dữ Liệu](#dữ-liệu)
- [Phương Pháp](#phương-pháp)
- [Kết Quả](#kết-quả)
- [Sử Dụng](#sử-dụng)
- [Đóng Góp](#đóng-góp)

## 🎯 Giới Thiệu

Dự án này sử dụng các kỹ thuật Machine Learning để phân loại mức độ nguy cơ ung thư phổi (Low, Medium, High) dựa trên các đặc điểm sức khỏe và yếu tố nguy cơ của bệnh nhân.

### Bối Cảnh

- Việt Nam ghi nhận hơn **24,000 ca ung thư phổi mới** mỗi năm
- Khoảng **75% bệnh nhân** được phát hiện ở giai đoạn muộn
- Tỷ lệ sống sau 5 năm chỉ đạt **14.8%**

### Mục Tiêu

- Xây dựng mô hình phân loại với độ chính xác cao
- Hỗ trợ phát hiện sớm và chẩn đoán kịp thời
- So sánh hiệu quả của các thuật toán Machine Learning

## 👥 Thành Viên Nhóm

| STT | Họ và Tên | Mã Sinh Viên | Vai Trò | Nhiệm Vụ |
|-----|-----------|--------------|---------|----------|
| 1 | **Nguyễn Công Trường** | 22000129 | Nhóm trưởng | - Tiền xử lý dữ liệu<br>- Giảm chiều: PCA & LDA<br>- Mô hình phân loại: Naive Bayes, Logistic Regression, SVM<br>- Viết báo cáo |
| 2 | **Nguyễn Văn Hưng** | 24002023 | Thành viên | - Phân cụm: K-Means<br>- Kiểm tra Overfitting<br>- Mô hình hồi quy: Linear Regression, Random Forest<br>- Soạn thảo Slide |

## ✨ Tính Năng

- ✅ Phân loại 3 mức độ: Low, Medium, High
- ✅ Giảm chiều dữ liệu với PCA & LDA
- ✅ 3 mô hình phân loại: Naive Bayes, Logistic Regression, SVM
- ✅ Phân cụm dữ liệu với K-Means
- ✅ 2 mô hình hồi quy: Linear Regression, Random Forest
- ✅ Kiểm tra Overfitting
- ✅ Trực quan hóa kết quả

## 💻 Yêu Cầu Hệ Thống

- Python 3.8 trở lên
- Jupyter Notebook hoặc JupyterLab

### Thư Viện Cần Thiết

```txt
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=0.24.0
```

## 🚀 Cài Đặt

### Bước 1: Clone Repository

```bash
git clone https://github.com/your-username/Lung-Cancer-Prediction.git
cd Lung-Cancer-Prediction
```

### Bước 2: Tải Dữ Liệu

1. Truy cập: [Kaggle Dataset](https://www.kaggle.com/datasets/thedevastator/cancer-patients-and-air-pollution-a-new-link)
2. Tải file `archive.zip`
3. Giải nén và đặt file `cancer patient data sets.csv` vào thư mục `Data/`

### Bước 3: Cài Đặt Thư Viện

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Hoặc sử dụng file requirements:

```bash
pip install -r requirements.txt
```

## 📁 Cấu Trúc Dự Án

```
Lung-Cancer-Prediction/
│
├── Data/
│   └── cancer patient data sets.csv
│
├── Notebooks/
│   └── NguyenCongTruong_24_Lung-Cancer-Prediction-main.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Dữ Liệu

### Thông Tin Chung

- **Nguồn**: Kaggle
- **Số mẫu**: 1,000 bệnh nhân
- **Số thuộc tính**: 26 (24 đặc trưng + 1 nhãn + 1 ID)
- **Biến mục tiêu**: Level (Low, Medium, High)

### Phân Bố Dữ Liệu

| Mức Độ | Tỷ Lệ |
|--------|-------|
| Low | 30.3% |
| Medium | 33.2% |
| High | 36.5% |

### Đặc Trưng Chính

- **Thông tin cá nhân**: Age, Gender
- **Yếu tố nguy cơ**: Air Pollution, Smoking, Alcohol Use, Genetic Risk
- **Triệu chứng**: Chest Pain, Coughing of Blood, Shortness of Breath
- **Lối sống**: Balanced Diet, Obesity, Passive Smoker

## 🔬 Phương Pháp

### 1. Tiền Xử Lý

- Xử lý dữ liệu thiếu
- Loại bỏ cột không cần thiết (index, Patient Id)
- Mã hóa biến phân loại (Label Encoding)
- Chuẩn hóa dữ liệu (Z-score)

### 2. Giảm Chiều

- **PCA** (Principal Component Analysis): Giữ lại >95% thông tin
- **LDA** (Linear Discriminant Analysis): Tối ưu hóa phân tách giữa các lớp

### 3. Mô Hình

#### Phân Loại
- Gaussian Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)

#### Phân Cụm
- K-Means Clustering

#### Hồi Quy
- Linear Regression
- Random Forest Regression

## 📈 Kết Quả

### Hiệu Suất Mô Hình Phân Loại (Tỷ lệ 80:20)

| Mô Hình | Dữ Liệu Gốc | Dữ Liệu PCA |
|---------|-------------|-------------|
| **Naive Bayes** | 89.50% | 89.50% |
| **Logistic Regression** | **98.00%** | 89.00% |
| **SVM** | **100%** | **97.00%** |

### Hiệu Suất Mô Hình Hồi Quy

| Mô Hình | MSE (Gốc) | R² (Gốc) | MSE (PCA) | R² (PCA) |
|---------|-----------|----------|-----------|----------|
| **Linear Regression** | 0.0137 | 0.9370 | 0.0417 | 0.8078 |
| **Random Forest** | **0.00001** | **0.9999** | 0.0003 | 0.9988 |

### Phân Cụm K-Means

- **Silhouette Score**: 0.6443
- Phân tách rõ ràng giữa 3 cụm
- Tương quan tốt với nhãn thực tế

### Kết Luận Chính

✅ **SVM** đạt độ chính xác cao nhất (100%) trên dữ liệu gốc  
✅ **Random Forest** xuất sắc trong bài toán hồi quy  
✅ Không phát hiện hiện tượng overfitting  
✅ PCA hiệu quả trong việc giảm chiều mà vẫn giữ hiệu suất

## 🔧 Sử Dụng

### Chạy Notebook

```bash
jupyter notebook Notebooks/NguyenCongTruong_24_Lung-Cancer-Prediction-main.ipynb
```

### Ví Dụ Sử Dụng Mô Hình

```python
import pandas as pd
from sklearn.svm import SVC
from sklearn.preprocessing import StandardScaler

# Load dữ liệu
data = pd.read_csv('Data/cancer patient data sets.csv')

# Tiền xử lý
# ... (xem chi tiết trong notebook)

# Huấn luyện SVM
model = SVC(kernel='linear')
model.fit(X_train, y_train)

# Dự đoán
predictions = model.predict(X_test)
```

## 📝 Báo Cáo và Tài Liệu

- 📄 [Báo cáo chi tiết](NguyenCongTruong_24_report.pdf)
- 📊 [Slide thuyết trình](NguyenCongTruong_24_presentation.pdf)
- 📓 [Jupyter Notebook](Notebooks/NguyenCongTruong_24_Lung-Cancer-Prediction-main.ipynb)

## 🤝 Đóng Góp

Mọi đóng góp đều được hoan nghênh! Vui lòng:

1. Fork dự án
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## 📚 Tài Liệu Tham Khảo

1. Vũ Hữu Tiệp, *Machine Learning cơ bản*, 2020
2. Andreas C. Müller & Sarah Guido, *Introduction to Machine Learning with Python: A Guide for Data Scientists*, O'Reilly, 2020

## 📧 Liên Hệ

- **Nguyễn Công Trường** - 22000129
- **Nguyễn Văn Hưng** - 24002023

**Giảng viên hướng dẫn**: TS. Cao Văn Chung

---

**Trường Đại học Khoa học Tự nhiên - Đại học Quốc gia Hà Nội**

*Ngày 1 tháng 1 năm 2026*
