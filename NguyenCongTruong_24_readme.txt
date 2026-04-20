========================================================================
             DỰ ÁN: PHÂN TÍCH VÀ DỰ ĐOÁN UNG THƯ PHỔI
                   (LUNG CANCER PREDICTION)
========================================================================

1. THÔNG TIN THÀNH VIÊN VÀ PHÂN CÔNG CÔNG VIỆC
========================================================================

------------------------------------------------------------------------
1. Nguyễn Công Trường (Nhóm trưởng)
   - Mã sinh viên: 22000129
   - Nhiệm vụ:
     + Tiền xử lý dữ liệu (Data Preprocessing). (GK)
     + Thực hiện giảm chiều dữ liệu: PCA và LDA.
     + Xây dựng 03 mô hình cho bài toán Phân loại (Classification):
       1. Gaussian Naive Bayes. (GK)
       2. Logistic Regression. (GK)
       3. Support Vector Machine (SVM). 
     + Viết báo cáo dự án (Report).

------------------------------------------------------------------------
2. Nguyễn Văn Hưng (Thành viên)
   - Mã sinh viên: 24002023
   - Nhiệm vụ:
     + Thực hiện bài toán Phân cụm (Clustering): Sử dụng thuật toán K-Means.(GK)
     + Kiểm tra và xử lý vấn đề Overfitting.
     + Xây dựng 02 mô hình cho bài toán Hồi quy (Regression):
       1. Linear Regression.(GK)
       2. Random Forest.
     + Soạn thảo Slide.

========================================================================
2. HƯỚNG DẪN TẢI DỮ LIỆU VÀ CÀI ĐẶT MÔI TRƯỜNG
========================================================================

[A] NGUỒN DỮ LIỆU
    Bộ dữ liệu sử dụng: "Cancer Patients and Air Pollution: A New Link"
    Link tải: https://www.kaggle.com/datasets/thedevastator/cancer-patients-and-air-pollution-a-new-link

[B] HƯỚNG DẪN TẢI VÀ THIẾT LẬP
    Bước 1: Truy cập đường dẫn Kaggle ở trên.
    Bước 2: Nhấn nút "Download" (màu đen, góc phải) để tải file `archive.zip`.
    Bước 3: Giải nén file. Bạn sẽ nhận được file `cancer patient data sets.csv`.
    Bước 4: Copy file csv này vào thư mục `Data/` trong thư mục dự án (xem cấu trúc bên dưới).

[C] YÊU CẦU MÔI TRƯỜNG (LIBRARIES)
    Để chạy mã nguồn, cần cài đặt Python và các thư viện sau:
    - pandas, numpy: Xử lý dữ liệu và tính toán ma trận.
    - matplotlib, seaborn: Trực quan hóa dữ liệu (Vẽ biểu đồ).
    - scikit-learn: Thư viện máy học (Models, PCA, K-Means, Metrics...).

    Câu lệnh cài đặt nhanh:
    pip install pandas numpy matplotlib seaborn scikit-learn

========================================================================
3. TỔ CHỨC THƯ MỤC DỰ ÁN
========================================================================

Lung-Cancer-Prediction/              <-- Thư mục gốc dự án
|
|-- Data/                            <-- Thư mục chứa dữ liệu
|   |-- cancer patient data sets.csv
|
|-- Notebooks/                       <-- Thư mục chứa mã nguồn
|   |-- NguyenCongTruong_24_Lung-Cancer-Prediction-main.ipynb
|
|-- README.txt                       <-- File hướng dẫn này

========================================================================
4. KỊCH BẢN THỰC NGHIỆM (EXPERIMENTAL SCENARIO)
========================================================================

Quy trình thực nghiệm được chia thành các giai đoạn chính dựa trên phân công công việc:

GIAI ĐOẠN 1: KHÁM PHÁ VÀ TIỀN XỬ LÝ (PREPROCESSING)
    - Làm sạch dữ liệu: Xử lý missing values, loại bỏ cột thừa (Index, Patient Id).
    - Thống kê mô tả: Phân tích biên độ, phân phối dữ liệu.
    - Mã hóa (Encoding): Chuyển đổi biến phân loại (Level: Low/Medium/High, Gender...) sang dạng số.

GIAI ĐOẠN 2: GIẢM CHIỀU DỮ LIỆU (DIMENSION REDUCTION)
    - Áp dụng PCA (Principal Component Analysis) để nén dữ liệu (Unsupervised).
    - Áp dụng LDA (Linear Discriminant Analysis) để tìm không gian đặc trưng tối ưu (Supervised).

GIAI ĐOẠN 3: BÀI TOÁN PHÂN CỤM (CLUSTERING)
    - Sử dụng thuật toán K-Means để gom nhóm bệnh nhân dựa trên các đặc trưng sức khỏe mà không cần nhãn.

GIAI ĐOẠN 4: HUẤN LUYỆN MÔ HÌNH (MODELING)
    A. Bài toán Phân loại (Classification) - Dự đoán mức độ ung thư:
       1. Gaussian Naive Bayes.
       2. Logistic Regression.
       3. Support Vector Machine (SVM).
    
    B. Bài toán Hồi quy (Regression) & Ensemble:
       1. Linear Regression (Kiểm tra tính tuyến tính).
       2. Random Forest (Mô hình phi tuyến, độ phức tạp cao).

GIAI ĐOẠN 5: ĐÁNH GIÁ VÀ KIỂM TRA (EVALUATION)
    - Kiểm tra Overfitting: So sánh hiệu năng trên tập Train và Test.
    - Chỉ số đánh giá:
       + Phân loại: Accuracy, Confusion Matrix, Precision, Recall.
       + Hồi quy: MSE (Mean Squared Error), R2 Score.