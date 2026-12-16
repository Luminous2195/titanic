# Phân tích dữ liệu hành khách Titanic

Bài tập nhóm của Nguyễn Trần Phi Anh, Võ Minh Tiến và Nguyễn Trương Cao Sơn trên bộ [Titanic của Kaggle](https://www.kaggle.com/competitions/titanic/data). Bản fork này lưu phần chuẩn bị dữ liệu và phân tích khám phá. [Kho chính của nhóm](https://github.com/tp1454/titanic) có thêm quy trình huấn luyện Random Forest.

## Notebook tiền xử lý

[Notebook của Võ Minh Tiến](titanic_preprocessing_data.ipynb) kiểm tra giá trị thiếu, điền tuổi bằng trung vị, điền cảng lên tàu bằng giá trị phổ biến nhất và so sánh tỷ lệ sống sót theo giới tính và hạng vé. Các bước cuối mã hóa biến phân loại, chuẩn hóa tuổi và giá vé, rồi xuất `processed/titanic_clean.csv`.

Mở notebook từ thư mục gốc với Jupyter, pandas, NumPy, Matplotlib, seaborn và scikit-learn. Notebook giả định biến `df` đã có trong phiên làm việc. Sau ô import đầu tiên, chạy đoạn sau trước khi tiếp tục:

```python
df = pd.read_csv("data/train.csv")
```

Các phép chuẩn hóa trong notebook phục vụ khảo sát toàn bộ bảng. Khi đánh giá mô hình dự đoán, cần chia tập trước và ước lượng tham số chuẩn hóa trên tập huấn luyện.
