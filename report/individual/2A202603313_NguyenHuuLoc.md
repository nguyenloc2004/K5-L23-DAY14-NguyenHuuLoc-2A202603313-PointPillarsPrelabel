# Báo cáo Day 14 — Nguyễn Hữu Lộc — 2A202603313


- Mã học viên dùng với `--student`: `313`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.4. `min_points` (5 hoặc 10) chỉ giúp thêm rất ít.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box **thừa** nhiều hơn hẳn box sót. Cấu hình gốc ra 86 box cho 3 frame, trong khi nhãn tham chiếu chỉ có 42 box. Frame `s01f36` thừa nặng nhất: 42 box dự đoán, trong đó 25 Cyclist, nhưng thực tế chỉ có 12 vật (7 Cyclist). Phần lớn box thừa có score thấp, khoảng 0.27–0.4 (30 trên 86 box có score < 0.4). Xóa một box chỉ tốn 0.3, nhưng số box thừa lớn nên ngưỡng score là đòn bẩy chính. Tôi không chọn ngưỡng cao hơn 0.4–0.5 vì sẽ mất các xe ở xa có score trung bình, mà thêm một box tốn tới 1.0. `min_points` ít tác dụng vì gần như mọi box đều có trên 10 điểm. Ngoài ra, model KITTI không có lớp Truck, nên 2 xe tải ở `s05f16` vẫn phải sửa hoặc thêm tay dù đổi tham số nào.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
