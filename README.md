# Đánh giá độ bất đồng giữa các phương pháp xAI trong dự báo kết quả học tập của sinh viên

Kho này chứa mã nguồn, hệ suy diễn mờ và kết quả tổng hợp của bài báo:

> Đoàn Thị Hồng, Trần Văn Lăng. *Đánh giá độ bất đồng giữa các phương pháp xAI trong dự báo kết quả học tập của sinh viên.*

**Dữ liệu gốc không được công bố** do quy định bảo vệ dữ liệu cá nhân của sinh viên. Kho có kèm một tệp dữ liệu giả (`data/du_lieu_mau.xlsx`) cùng cấu trúc để chạy thử mã. Kết quả chạy trên tệp này **không** trùng với số liệu trong bài.

## Cấu trúc thư mục

```
├── README.md
├── LICENSE
├── requirements.txt
├── code/
│   └── nb8.ipynb          # toàn bộ quy trình: đọc dữ liệu, hệ mờ, huấn luyện, đánh giá, xAI, xuất kết quả
├── fuzzy/
│   ├── ham_thuoc.md       # hàm thuộc của hệ suy diễn mờ Mamdani hai tầng
│   └── luat_mo.csv        # 24 luật (R1–R24)
├── data/
│   ├── README_data.md     # mô tả cấu trúc dữ liệu đầu vào
│   └── du_lieu_mau.xlsx   # dữ liệu GIẢ (300 sinh viên × 6 học kỳ), chỉ để chạy thử
└── results/
    └── kq.xlsx            # kết quả tổng hợp dùng trong bài (không có dữ liệu theo từng sinh viên)
```

## Cách chạy

1. Cài đặt môi trường (Python 3.13):
   ```
   pip install -r requirements.txt
   ```
2. Mở `code/nb8.ipynb` và đặt đường dẫn dữ liệu ở mục 1:
   - Dữ liệu thật (nếu được cấp quyền): `FILE_PATH_GOC = "../data/du_lieu.xlsx"`
   - Chạy thử: `FILE_PATH_GOC = "../data/du_lieu_mau.xlsx"`
3. Chạy toàn bộ notebook theo thứ tự. Notebook gồm hai giai đoạn, điều khiển bằng `CHAY_TEST` và `GHI_CHOT` ở mục 1:
   - **Giai đoạn 1** (`CHAY_TEST = False`): chạy kiểm định chéo, chọn cấu hình và ghi tệp chốt `cau_hinh_chot.json`.
   - **Giai đoạn 2** (`CHAY_TEST = True`): đối chiếu với tệp chốt rồi mới đánh giá trên tập kiểm tra (HK5→HK6).
4. Kết quả được xuất ra `KetQua.xlsx` (mục 16). Tệp `results/kq.xlsx` là bản xuất dùng cho bài báo.

Notebook có thêm một số thực nghiệm không trình bày trong bài, như so sánh các phương án tăng cường dữ liệu và mô hình triển khai. Phần dùng cho bài báo là mục 2–3 (hệ mờ, dữ liệu), mục 7, 12 và 13 (chọn cấu hình, kiểm tra) và mục 15–15d (xAI).

## Đối chiếu bảng trong bài với sheet trong `results/kq.xlsx`

| Nội dung trong bài | Sheet |
|---|---|
| Bảng 2. Phân bố nhãn | `B1 Phan bo nhan` (do notebook tạo) |
| Bảng 3. Hiệu năng ba cấu hình và baseline | `B14c Test top3 song song`, `B14 Test moi ho va baseline` |
| Bảng 5. Tỷ trọng và hạng của ba cấu hình (seed 42) | `B19 XAI top3 chi tiet` |
| Bảng 6. Chỉ số bất đồng qua 5 seed | `B22 Ba cau hinh 5 seed`, `B34 Spearman tung seed` |
| Mức ngẫu nhiên có điều kiện | `B27 Muc ngau nhien` |
| Bảng 7. Tỷ trọng và hạng trung bình ± độ lệch chuẩn của V1 qua 5 seed | `B20 XAI cau hinh chot`, `B24 V1 hang TB DLC` |
| Tỷ trọng và hạng của V2, V3 qua 5 seed | `B32 V2 ty trong hang`, `B32 V3 ty trong hang` |
| Cố định mô hình, chỉ đổi seed giải thích | `B25 Co dinh mo hinh V1`, `B33 Co dinh mo hinh V3` |
| Bảng 8. Chỉ số cục bộ và khoảng tin cậy | `B21 XAI cuc bo`, `B28 Cuc bo bootstrap` |
| Độ nhạy của LIME và PI điều chỉnh | `B26 Do nhay LIME va PI`, `B31 V1 tham chieu chung P5` |
| Hiệu năng lớp CĐ, so sánh với GPA | `B29 Hieu nang CD bootstrap`, `B35 Mo hinh TB vs GPA` |
| Phiên bản thư viện | `Phien ban` |

## Giấy phép

Mã nguồn được phát hành theo giấy phép MIT (xem `LICENSE`).

## Liên hệ

Yêu cầu sử dụng dữ liệu thật xin gửi đến tác giả liên hệ của bài báo. Việc cấp dữ liệu phụ thuộc vào sự chấp thuận của cơ sở cung cấp dữ liệu.
