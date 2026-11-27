# Mô tả dữ liệu đầu vào

Dữ liệu gốc **không được công bố** do quy định bảo vệ dữ liệu cá nhân của sinh viên. Tệp này mô tả cấu trúc dữ liệu mà `code/nb8.ipynb` cần, để người dùng có thể chạy mã trên dữ liệu của mình.

## Tệp và sheet

Một tệp Excel gồm 6 sheet `HK1`, …, `HK6`, mỗi sheet ứng với một học kỳ. Các sheet có cùng tập mã sinh viên. Trong dữ liệu của bài báo, mỗi sheet có 1.716 sinh viên, không có giá trị thiếu.

## Các cột trong mỗi sheet

| Cột | Kiểu | Miền giá trị / mã hóa | Ghi chú |
|---|---|---|---|
| `Mã SV` | chuỗi | mã ẩn danh | dùng để ghép học kỳ t với t + 1; không chứa thông tin định danh |
| `GPA` | số thực | 0–10 | điểm trung bình học kỳ |
| `Số môn trượt` | số nguyên | ≥ 0 | |
| `RL` | chuỗi | `CĐ`, `Đ`, `K`, `T` | kết quả rèn luyện; mã hóa 0–3 trong notebook |
| `Chuyên cần` | số | 0–100 | |
| `Hoàn cảnh gđ` | chuỗi | `Nghèo/Cận nghèo`, `Trung bình`, `Khá giả` | mã hóa 0–2 trong notebook |
| `GPA_change` | số thực | −10–10 | GPA học kỳ t trừ GPA học kỳ t − 1; bằng 0 ở HK1 |
| `KQHT` | chuỗi | `CĐ`, `Đ`, `K`, `T` | kết quả học tập do nhà trường xếp loại |

Notebook tự tính thêm các cột:

- `TB_truot`: số môn trượt trung bình mỗi học kỳ trước học kỳ t.
- `Co_HK_truoc`: 0 ở HK1, 1 ở các học kỳ sau.
- `Fuzzy_Risk_Score`: tính bằng hệ suy diễn mờ trong `fuzzy/`.

## Nhãn KQHT

Nhãn KQHT do nhà trường xếp loại theo Điều 9, khoản 2, Thông tư số 43/2021/TT-BGDĐT:

- **Tốt:** tất cả các môn có điểm trung bình môn từ 6,5 trở lên, trong đó ít nhất 5 môn từ 8,0 trở lên.
- **Khá:** tất cả các môn từ 5,0 trở lên, trong đó ít nhất 5 môn từ 6,5 trở lên.
- **Đạt:** có ít nhất 5 môn từ 5,0 trở lên và không môn nào dưới 3,5.
- **Chưa đạt:** các trường hợp còn lại.

Nhóm tác giả không tự tính lại nhãn.

## Chia dữ liệu theo thời gian

Mỗi mẫu gồm đặc trưng của học kỳ t và nhãn của học kỳ t + 1.

| Cặp | Học kỳ | Vai trò |
|---|---|---|
| P1–P3 | HK1→HK2, HK2→HK3, HK3→HK4 | huấn luyện |
| P4 | HK4→HK5 | kiểm định |
| P5 | HK5→HK6 | kiểm tra |

## Tệp `du_lieu_mau.xlsx`

Đây là dữ liệu **giả**, sinh ngẫu nhiên (seed 2026), gồm 300 sinh viên × 6 học kỳ, cùng tên cột và mã hóa như trên. Nhãn KQHT của tệp này được gán theo một quy tắc đơn giản dựa trên GPA và số môn trượt, không theo Thông tư, và tỷ lệ CĐ cao hơn dữ liệu thật. Tệp chỉ dùng để kiểm tra mã chạy được, không dùng để tái lập số liệu của bài.
