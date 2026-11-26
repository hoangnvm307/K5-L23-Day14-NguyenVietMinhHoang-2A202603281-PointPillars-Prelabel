# Báo cáo Day 14 — Nguyễn Viết Minh Hoàng — 2A202603281

- Mã học viên dùng với `--student`: `2A202603281`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi dự đoán sẽ giảm công sửa nhiều nhất là `score_thr`. Tôi dự đoán tăng ngưỡng từ `0.1` lên `0.3` sẽ lọc bớt hộp thừa và giảm tổng chi phí sửa trên tập A.
- Ảnh BEV và ảnh camera của `s01f12`, `s02f04`, `s03f46` cho thấy nhiều hộp dự đoán nằm dọc hàng cây, bụi cây và dải phân cách. Đối chiếu `pred_A.json` với `ref_A.json` hiện tại, cấu hình gốc cần xóa 60 hộp, thêm 4 hộp và sửa 4 hộp, tương ứng chi phí `0.3 × 60 + 1.0 × 4 + 0.5 × 4 = 24.0` điểm. Số hộp cần xóa trên từng frame lần lượt là 22, 12 và 26.
- Tôi kỳ vọng ngưỡng `0.3` giảm được một phần hộp thừa có độ tin cậy thấp. Tuy nhiên, tăng ngưỡng cũng có thể loại mất vật thể thật. Mỗi vật bị sót thêm tốn 1 điểm, nên cần giảm ít nhất 4 hộp thừa để bù chi phí đó. Tôi sẽ dùng kết quả sweep và leave-one-out để kiểm tra giả thuyết này.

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
