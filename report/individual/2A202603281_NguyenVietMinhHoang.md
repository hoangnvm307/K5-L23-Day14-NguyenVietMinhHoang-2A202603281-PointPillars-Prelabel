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
| Gốc | 60 | 4 | 4 | 24.0 |
| `best_config.json` | 40 | 7 | 4 | 21.0 |

- Sweep thử 15 cấu hình từ `score_thr=0.1,0.2,0.3,0.4,0.5` và `min_points=0,5,10`. Cấu hình có chi phí thấp nhất trên ba frame A là `score_thr=0.3`, `min_points=10`. Các tham số còn lại giữ theo cấu hình gốc.
- Với `score_thr=0.3`, tăng `min_points` từ 0 lên 10 giảm thêm một hộp thừa, tương ứng 0.3 điểm. Cấu hình `score_thr=0.5` có chi phí 25.6 điểm do số vật bị sót tăng lên 20.
- Kết quả leave-one-out do script in ra như sau.

```text
s01f12: cấu hình chọn {'score_thr': '0.2', 'min_points': '10'} → 7.5 (tốt nhất có thể 4.8)
s02f04: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 5.8 (tốt nhất có thể 5.1)
s03f46: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 10.4 (tốt nhất có thể 8.7)
```

- Cấu hình được chọn ở hai trong ba lượt leave-one-out. Chi phí trên frame giữ lại vẫn cao hơn mức tốt nhất có thể lần lượt 2.7, 0.7 và 1.7 điểm. Điều này cho thấy lựa chọn tham số còn phụ thuộc frame. Tôi dùng cấu hình thắng trên toàn bộ A cho tập B vì nó có chi phí tổng thấp nhất trong lưới đã thử, đồng thời giữ giới hạn ba frame tune khi diễn giải kết quả.
- Nhãn tham chiếu A có AI hỗ trợ rà ảnh và chỉnh sửa. Theo `review_A.json`, một số hộp thưa điểm, bị che khuất và hộp bổ sung còn cần người kiểm lại. Kết quả sweep phụ thuộc bản nhãn này.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên s01f12](../../d14_2A202603281/compare/s01f12.jpg)

- Chi phí trên A giảm từ 24.0 xuống 21.0 điểm, tương đương 12.5%. Script in 12% do định dạng phần trăm thành số nguyên. Đây là mức giảm theo công thức chi phí của lab.
- Dự đoán tăng `score_thr` từ 0.1 lên 0.3 đúng về hướng thay đổi trên tổng tập A. Riêng `score_thr=0.3`, `min_points=0` đạt 21.3 điểm. Khi kết hợp `min_points=10`, số hộp cần xóa giảm từ 60 xuống 40, tiết kiệm 6.0 điểm, trong khi số vật cần thêm tăng từ 4 lên 7, tốn thêm 3.0 điểm. Số hộp cần sửa giữ ở 4, nên tổng chi phí giảm 3.0 điểm.
- Kết quả từng frame khác nhau. `s01f12` giảm từ 8.1 xuống 4.8 điểm, `s02f04` tăng từ 5.1 lên 5.8 điểm và `s03f46` giảm từ 10.8 xuống 10.4 điểm. Mức giảm tổng chủ yếu đến từ `s01f12`, vì vậy cần kiểm tra riêng trên B.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:TỔNG (12 frame có nhãn): GT 202, dự đoán 287, khớp 183, xóa 104, thêm 19, sửa 12 → chi phí 56.2

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 104 | 19 | 12 | 56.2 |

- Theo công thức của lab, hộp thừa đóng góp chi phí lớn nhất với `0.3 × 104 = 31.2` điểm. Việc bổ sung 19 hộp bị sót đóng góp 19 điểm, còn sửa 12 hộp đóng góp 6 điểm. Những trường hợp cần xử lý gồm hộp trên cây, bụi cây, hàng rào hoặc xe ghi hình, vật bị sót và hộp sai lớp hoặc kích thước.

| Frame | Dự đoán | Nhãn hiện tại | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s01f03 | 24 | 21 | 6 | 3 | 1 | 5.3 |
| s01f20 | 23 | 13 | 10 | 0 | 2 | 4.0 |
| s01f52 | 28 | 15 | 13 | 0 | 2 | 4.9 |
| s02f10 | 26 | 23 | 8 | 5 | 0 | 7.4 |
| s02f25 | 31 | 12 | 21 | 2 | 0 | 8.3 |
| s02f41 | 27 | 8 | 20 | 1 | 0 | 7.0 |
| s04f20 | 24 | 24 | 2 | 2 | 0 | 2.6 |
| s04f39 | 14 | 12 | 2 | 0 | 1 | 1.1 |
| s04f56 | 10 | 9 | 3 | 2 | 1 | 3.4 |
| s05f06 | 24 | 19 | 5 | 0 | 2 | 2.5 |
| s05f22 | 33 | 24 | 9 | 0 | 2 | 3.7 |
| s05f44 | 23 | 22 | 5 | 4 | 1 | 6.0 |
| Tổng | 287 | 202 | 104 | 19 | 12 | 56.2 |


## 5. Giới hạn

- Tập A chỉ có ba frame. Kết quả leave-one-out cho thấy cấu hình được chọn còn phụ thuộc frame, nên mức giảm 12.5% trên A chưa chứng minh được hiệu quả trên dữ liệu rộng hơn.
- PointPillars được huấn luyện trên KITTI với ba lớp Car, Pedestrian và Cyclist. Truck và Bus trong công cụ lab được suy ra bằng quy tắc kích thước, nên dễ sai khi hộp ban đầu chỉ bao được một phần xe lớn.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là điểm quy ước. Bài này chưa đo thời gian thao tác thực tế.
