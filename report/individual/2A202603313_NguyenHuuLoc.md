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
| Gốc | 51 | 5 | 2 | 21.3 |
| `best_config.json` | 9 | 10 | 2 | 13.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.5. `min_points` vẫn là 0, các tham số khác giữ mặc định.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f36: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.5 (tốt nhất có thể 6.5)
    s04f53: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.3 (tốt nhất có thể 2.3)
    s05f16: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có. Bỏ ra frame nào thì 2 frame còn lại vẫn chọn `score_thr=0.5`, và trên frame bỏ ra nó đạt đúng chi phí tốt nhất có thể. `min_points` = 0, 5 hay 10 cho cùng chi phí 13.7 nên tôi giữ 0. Tuy vậy, 0.5 là giá trị lớn nhất trong lưới đã thử, nên ngưỡng tối ưu thật có thể còn cao hơn. Ngoài ra, chỉ có 3 frame nên mức ổn định này chưa chắc chắn. 

## 3. Trước/sau (bước 8)

![so sánh](../../d14_313/compare/s01f36.jpg)

| Frame | Chi phí gốc | `best_config.json` |
|---|---:|---:|
| s01f36 | 11.0 | 6.5 |
| s04f53 | 4.1 | 2.3 |
| s05f16 | 6.2 | 4.9 |
| **Tổng** | **21.3** | **13.7** |

- `scripts/pp_compare.py` báo giảm **36%** công sửa trên tập A (21.3 → 13.7).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng. Vì Sweep chỉ đổi score_thr, và nó đưa chi phí từ 21.3 xuống 13.7 (giảm 36%).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_313/frames_B.txt --config d14_313/best_config.json --gt d14_313/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 40 | 34 | 6 | 49.0 |

Tổng 12 frame: GT 140 box (trong 50 m), dự đoán 146 box, khớp 106 box. Theo từng frame:

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s01f11 | 3 | 3 | 2 | 4.9 |
| s01f30 | 1 | 1 | 0 | 1.3 |
| s01f50 | 2 | 3 | 2 | 4.6 |
| s02f18 | 5 | 2 | 0 | 3.5 |
| s02f36 | 3 | 4 | 0 | 4.9 |
| s02f51 | 3 | 1 | 0 | 1.9 |
| s03f05 | 1 | 8 | 0 | 8.3 |
| s03f25 | 2 | 0 | 0 | 0.6 |
| s03f43 | 4 | 2 | 1 | 3.7 |
| s05f00 | 5 | 0 | 1 | 2.0 |
| s05f22 | 6 | 4 | 0 | 5.8 |
| s05f46 | 5 | 6 | 0 | 7.5 |

- Loại box tốn công sửa nhất ở tập B: box **bị sót, phải thêm tay**. 34 lần thêm × 1.0 = 34.0, chiếm khoảng 69% chi phí. Phần xóa chỉ chiếm 40 × 0.3 = 12.0, phần sửa 6 × 0.5 = 3.0. Nhãn tham chiếu B có 5 Truck và 2 Bus, nhưng dự đoán không có box nào thuộc hai lớp này. Pedestrian cũng bị thiếu: tham chiếu có 6, dự đoán chỉ có 3. Frame `s03f05` tốn nhất (thêm 8 box, chi phí 8.3). Ngoài ra, nhiều box đúng vị trí nhưng ngược đầu xe 180° phải xoay lại trên CVAT. Công thức chi phí không tính các lần sửa này.

## 5. Giới hạn

- Chỉ có 3 frame để tune. Leave-one-out ổn định, nhưng mẫu quá nhỏ để chắc chắn `score_thr=0.5` cũng tốt nhất trên tập B.
- Lưới sweep dừng ở `score_thr=0.5`, cũng là cấu hình tốt nhất, nên chưa biết ngưỡng cao hơn có giảm chi phí thêm không.
- Model học trên KITTI (LiDAR 64 tia, chỉ phía trước, 3 lớp). Model không có lớp Truck/Bus và sót nhiều Pedestrian, nên phần lớn công sửa ở tập B là thêm box mà không tham số nào khắc phục được.
- Chi phí là công thức (0.3·xóa + 1.0·thêm + 0.5·sửa), chưa phải thời gian sửa thật. Cách đo so hướng theo modulo 180°, nên bỏ qua lỗi ngược đầu xe, và chỉ tính box trong 50 m.
- Ngưỡng cao giúp giảm số box phải xóa nhưng làm tăng số box bị sót (thêm 5 → 10 trên tập A). Thêm một box đắt hơn xóa một box (1.0 so với 0.3), nên cách đánh đổi này phụ thuộc trọng số của công thức.
