# Báo cáo Day 18

Mã số: 2A202603263

Link fork GitHub: https://github.com/thuythu0312/K5-L2-DAY18-DangThuThuy-2A202603263-DomainGapAugmentation

Nơi train và thiết bị (CPU/GPU): Windows, NVIDIA T1200 Laptop GPU, Ultralytics 8.4.214, seed 0.

## 1. Dữ liệu và rà nhãn

Theo thống kê của lệnh labels, test_real giữ 130 box, chỉnh 0, thêm 4 và xóa 13. real_train giữ 145 box, chỉnh 1, thêm 7 và xóa 31. Ở r031.jpg, biển hiệu ven đường bị gán car và người đi xe đạp bị gán person. Cả hai box được bỏ. Ở r053.jpg, xe tải phía trái bị cây và cột che một phần. Box mới dựa trên phần xe còn thấy được. [Ảnh soát test](results/test_labels.jpg) · [Ảnh soát train](results/train_labels.jpg)

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 53.8 | 62.3 | 45.2 | 80.4 |
| synth_only | 35.6 | 48.0 | 23.2 | 99.8 |

Lượt real_only dùng 30 ảnh thật đã rà trong khi synth_only dùng 448 ảnh CARLA. Hiệu số trên lấy từ cùng lượt synth_only khi đo trên 24 ảnh CARLA và 24 ảnh thật. Trong r026.jpg, box đỏ cạnh hàng rào đánh dấu người đi bộ trong bóng cây mà mô hình bỏ sót. Ở ảnh CARLA g001.jpg, người đi bộ nằm giữa đường trống, được chiếu sáng rõ và có màu áo nổi bật. Sự khác biệt về tương phản và vị trí vật thể là một giả thuyết giải thích lỗi này. [Các ảnh bị bỏ sót](results/synth_only_misses.jpg)

## 3. Quá trình thử nghiệm

Cả năm lượt giữ 30 ảnh train thật, seed 0, 400 iterations theo cấu hình, kích thước 480 và freeze: 10. Lấy ảnh CARLA theo thứ tự cố định của seed. Với các lượt giữ mọi điều kiện thời tiết và ngày đêm, nhóm 100 ảnh nằm trong nhóm 200 ảnh, vì vậy lượt sau có thể đo tác động của việc giảm số ảnh trên cùng cách lấy mẫu.

-mix200. Thêm 200 ảnh để thử xem đa dạng cảnh và vật thể có giúp AP50 trên ảnh thật. AP50 thật là 50.3, chênh -3.5 điểm so với real_only (53.8). AP50 car tăng từ 62.3 lên 68.3, còn person giảm từ 45.2 xuống 32.3. Lượt tiếp theo giảm xuống 100 ảnh để kiểm tra ảnh hưởng của số lượng ảnh CARLA. [Batch](results/mix200_batch.jpg)
-mix100. Giảm còn 100 ảnh để tăng tỷ lệ ảnh thật trong tập huấn luyện. AP50 thật là 55.6, chênh +5.3 điểm so với mix200 (50.3). Giữ danh sách ảnh này cho lượt lật ngang để có một đối chiếu trực tiếp. [Batch](results/mix100_batch.jpg)
-flip100. Lật ngang với xác suất 0,5 để bổ sung hướng xuất hiện của người và xe. AP50 thật là 57.4, chênh +1.8 điểm so với mix100 (55.6). Trong r046.jpg của batch, chiếc xe đỗ bên phải trong ảnh gốc xuất hiện bên trái sau khi lật, và box di chuyển theo xe. Lượt sau giữ phép lật và thêm bản sao CARLA đổi màu. [Batch](results/flip100_batch.jpg)
-hist100. Mỗi ảnh CARLA có thêm một bản sao đổi phân bố màu theo ảnh train thật. Lượt này có 30 ảnh thật, 100 ảnh CARLA gốc và 100 bản sao. AP50 thật là 53.0, chênh -4.4 điểm so với flip100 (57.4). Trong cặp ban đêm ở hàng giữa, ánh đèn chuyển xanh lam và phần mặt đường gần camera sáng mạnh. Vị trí và hình dáng người, xe giữ nguyên. Màu có thể trở nên gắt khi dùng ảnh ban ngày làm tham chiếu cho cảnh đêm. Hiệu số đo đồng thời tác động của việc thêm bản sao và đổi phân bố màu. [Ảnh trước và sau biến đổi](results/hist100_augmented.jpg) · [Batch](results/hist100_batch.jpg)
- day100. Trong mix100, có 54 ảnh CARLA mô phỏng cảnh ban đêm. Các ảnh thật dùng để so cấu hình chụp ban ngày, dù có vùng bóng cây sâu. Vì vậy lượt này giữ 100 ảnh và chỉ thêm bộ lọc night: 0 để kiểm tra tác động của việc ưu tiên điều kiện ánh sáng gần ảnh thật. AP50 thật là 50.7, chênh -4.9 điểm so với mix100 (55.6). [Batch](results/day100_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 53.8 | 62.3 | 45.2 | 53.0 | 74.0 | 80.4 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 35.6 | 48.0 | 23.2 | 31.3 | 89.4 | 99.8 |
| flip100 | 30+100+0 | 400 | 480 | 10 | 57.4 | 69.1 | 45.8 | 54.5 | 75.3 | 100.0 |
| mix100 | 30+100+0 | 400 | 480 | 10 | 55.6 | 66.5 | 44.7 | 58.2 | 71.6 | 99.5 |
| hist100 | 30+100+100 | 400 | 480 | 10 | 53.0 | 67.1 | 38.9 | 53.0 | 69.6 | 99.8 |
| day100 | 30+100+0 | 400 | 480 | 10 | 50.7 | 64.8 | 36.6 | 53.7 | 72.7 | 98.0 |
| mix200 | 30+200+0 | 400 | 480 | 10 | 50.3 | 68.3 | 32.3 | 54.5 | 68.9 | 99.8 |

Chọn flip100 vì đạt AP50 thật cao nhất trong bảy lượt. AP50 thật là 57.4, chênh +3.6 điểm so với real_only (53.8). Điểm theo lớp là 69.1 cho car và 45.8 cho person. Cả việc so sánh và chọn cấu hình đều dùng cùng 24 ảnh thật, nên điểm của cấu hình được chọn có thể cao hơn kết quả trên một tập ảnh thật độc lập. Thử nghiệm này dùng một seed nên chưa đo biến động giữa các lần lấy mẫu và huấn luyện.
