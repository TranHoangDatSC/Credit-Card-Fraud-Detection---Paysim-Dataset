ĐỒ ÁN PHÁT HIỆN GIAN LẬN THẺ TÍN DỤNG (CREDIT CARD FRAUD DETECTION)
Dự án này được thực hiện trong khuôn khổ học phần Học máy (Machine Learning) năm học 2025-2026 tại Trường Đại học Sư phạm TP.HCM.

1. GIỚI THIỆU DỰ ÁN
   Mục tiêu chính là phát hiện các hành vi gian lận tài chính trong bối cảnh dữ liệu bị mất cân bằng lớp cực đoan (chỉ 0.1291% giao dịch là gian lận). Dự án sử dụng bộ dữ liệu mô phỏng PaySim với hơn 6.3 triệu bản ghi giao dịch.

2. PHƯƠNG PHÁP LUẬN & FEATURE ENGINEERING
   Đóng góp quan trọng nhất của dự án là việc xây dựng các đặc trưng (features) mới giúp mô hình nắm bắt được sự bất thường vượt trội so với dữ liệu gốc:

Lỗi số dư người gửi (errorBalanceOrig): Tính bằng công thức (Số dư cũ - Số dư mới) - Số tiền giao dịch. Nếu giá trị khác 0, đây là chỉ báo mạnh mẽ cho gian lận.

Lỗi số dư người nhận (errorBalanceDest): Tương tự như trên đối với phía người nhận.

Cạn kiệt số dư (isOrigEmptyAfterTx): Biến nhị phân đánh dấu tài khoản bị rút hết tiền về mức 0 sau giao dịch.

Mã hóa One-Hot: Chuyển đổi các loại giao dịch quan trọng như TRANSFER và CASH-OUT thành dữ liệu số.

3. KẾT QUẢ THỰC NGHIỆM
   Chúng tôi đã thử nghiệm 4 thuật toán chính: Decision Tree, Naïve Bayes, Random Forest và XGBoost. Kết quả cho thấy:

Mô hình tối ưu: Decision Tree (Cây quyết định).

Chỉ số F1-Score: 0.9912 (đạt sự cân bằng tuyệt vời giữa độ chính xác và khả năng bao quát).

Khả năng phát hiện (Recall): 0.9970 (chỉ bỏ lọt 5 ca gian lận thực tế).

Độ tin cậy cảnh báo (Precision): 0.9856 (chỉ báo nhầm 24 giao dịch hợp lệ là gian lận trong tổng số hơn 1.2 triệu mẫu test).

4. HƯỚNG DẪN SỬ DỤNG
   Vì lý do dung lượng file vượt quá giới hạn của GitHub (file paysim.csv > 300MB), người dùng vui lòng:

Tải dataset từ link: https://www.kaggle.com/datasets/ealopezrojas/paysim1

Đặt file paysim.csv vào thư mục gốc của dự án.

Chạy file 'preprocessing.ipynb' để thực hiện Feature Engineering trước khi chạy các file huấn luyện mô hình (Train\_\*.ipynb).

5. THÀNH VIÊN THỰC HIỆN
   Trần Hoàng Đạt (4901104030@student.hcmue.edu.vn)

Ngô Lê Đức Duy (4901104020@student.hcmue.edu.vn)

Giảng viên hướng dẫn: Tiến sĩ Ngô Quốc Việt
