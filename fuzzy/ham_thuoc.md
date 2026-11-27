# Hệ suy diễn mờ Mamdani hai tầng — hàm thuộc

Hệ suy diễn mờ tính đặc trưng `Fuzzy_Risk_Score` (thang 0–100) từ các đặc trưng đầu vào của học kỳ t. Mã cài đặt nằm ở mục 2 và 2E của `code/nb8.ipynb`. Danh sách 24 luật nằm trong `luat_mo.csv`.

- Phép AND: tích
- Phép kéo theo: min
- Tổng hợp đầu ra các luật: max
- Giải mờ: trọng tâm
- Học kỳ 1: chưa có học kỳ trước nên tầng 2 chỉ dùng Học lực và Hành vi (luật R21–R24); hệ con Tiến trình không được dùng.

Ký hiệu: `trapmf[a, b, c, d]` là hàm thuộc hình thang; `trimf[a, b, c]` là hàm thuộc tam giác.

## 1. Tầng 1 — biến đầu vào

| Hệ con | Biến (tên trong mã) | Miền | Tập "Tốt" | Tập "Xấu" |
|---|---|---|---|---|
| Học lực | GPA (`gpa`) | [0; 10] | `cao` = trapmf[4, 7, 10, 10] | `thap` = trapmf[0, 0, 4, 7] |
| Học lực | Số môn trượt (`somontruot`) | [0; 20] | `it` = trapmf[0, 0, 0, 3] | `nhieu` = trapmf[0, 3, 20, 20] |
| Tiến trình | GPA_change (`gpachange`) | [−10; 10] | `tang` = trapmf[−1, 1, 10, 10] | `giam` = trapmf[−10, −10, −1, 1] |
| Tiến trình | Số môn trượt trung bình mỗi học kỳ trước (`tbtruot`) | [0; 20] | `it` = trapmf[0, 0, 0, 2] | `nhieu` = trapmf[0, 2, 20, 20] |
| Hành vi | Chuyên cần (`chuyencan`) | [0; 100] | `cao` = trapmf[70, 90, 100, 100] | `thap` = trapmf[0, 0, 70, 90] |
| Hành vi | Rèn luyện (`renluyen`; CĐ = 0, Đ = 1, K = 2, T = 3) | [0; 3] | `tot` = trapmf[0, 3, 3, 3] | `kem` = trapmf[0, 0, 0, 3] |

Với mỗi biến, độ thuộc tập "Tốt" và tập "Xấu" có tổng bằng 1.

## 2. Tầng 1 — biến đầu ra (thang [0; 1], 0 = tốt, 1 = xấu)

| Biến | Tập | Hàm thuộc |
|---|---|---|
| `hocluc_ra` (miền [−0,15; 1,15]) | `tot` / `trung_binh` / `yeu` / `xau` | trimf tâm 0 / 0,4 / 0,7 / 1, nửa đáy 0,15 |
| `tientrinh_ra`, `hanhvi_ra` (miền [−0,25; 1,25]) | `tot` / `trung_binh` / `xau` | trimf tâm 0 / 0,5 / 1, nửa đáy 0,25 |

Kết quả giải mờ được cắt về [0; 1].

## 3. Tầng 2 — biến đầu vào

Ba biến `hocluc`, `tientrinh`, `hanhvi` trên miền [0; 1] là đầu ra của tầng 1:

- `tot`(x) = 1 − x
- `xau`(x) = x

## 4. Tầng 2 — biến đầu ra `ruiro` (thang 0–100)

Tám tập tam giác có nửa đáy 5:

| Tập | Tâm |
|---|---|
| `rat_thap` | 0 |
| `thap` | 15 |
| `kha_thap` | 25 |
| `trung_binh` | 40 |
| `kha_cao` | 55 |
| `cao` | 70 |
| `rat_cao` | 90 |
| `nghiem_trong` | 100 |

Nhánh học kỳ 1 chỉ dùng bốn tập `rat_thap`, `kha_thap`, `cao`, `nghiem_trong`. Kết quả được cắt về [0; 100] và làm tròn đến 4 chữ số thập phân.

## 5. Thứ tự ưu tiên

Mức rủi ro đầu ra của các luật tầng 2 (R13–R20) thể hiện thứ tự ưu tiên Học lực > Tiến trình > Hành vi. Ví dụ:

- Chỉ Học lực xấu (R17): `kha_cao`, tâm 55.
- Cả Tiến trình và Hành vi xấu nhưng Học lực tốt (R16): `trung_binh`, tâm 40.

## 6. Kiểm thử (mục 3 của notebook)

- Tại mọi góc luật (đầu vào hoàn toàn Tốt hoặc Xấu), đầu ra trả về đúng tâm của tập kết luận.
- Đầu ra của mỗi hệ phủ đủ thang [0; 1] hoặc [0; 100].
- `Fuzzy_Risk_Score` không giảm khi một biến đầu vào xấu đi (các biến khác giữ cố định).
- Sai lệch so với `scikit-fuzzy` nhỏ hơn 0,1 điểm trên thang 0–100.
