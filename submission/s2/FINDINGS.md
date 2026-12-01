# S2 — Phân tích kết quả

## Dự đoán và kết quả matrix

| Workload | Dự đoán | Kết quả đo |
|---|---|---|
| W1 — Python thuần | Threads `0,90×`, processes `5,50×`, async `1,00×` | Threads `0,77×`, processes `0,90×`, async `1,15×`. Ở 8 worker, chi phí tạo pool bằng `spawn` và phân phối tác vụ có thể đã lấn át lợi ích chạy song song. |
| W2 — SHA-256 | Threads `4,00×`, processes `3,00×`, async `1,00×` | Threads `6,73×`, processes `0,32×`, async `1,19×`. Kết quả threads phù hợp với việc `hashlib` nhả GIL khi băm dữ liệu đủ lớn. |
| W3 — Chờ IO | Threads `7,00×`, processes `5,50×`, async `7,50×` | Threads `9,02×`, processes `2,15×`, async `9,56×`. Threads và async có thể xử lý yêu cầu khác trong lúc chờ phản hồi. Chi phí khởi tạo và điều phối process có thể giải thích vì sao processes tăng tốc ít hơn dự đoán. |

Ở W1 và W2, chế độ async trong matrix chạy tuần tự. Chênh lệch ở hai ô này có thể do dao động giữa các lượt đo.

## Scaling W1 và Amdahl

2 process là cấu hình nhanh nhất trong các mức đã thử. Thời gian giảm từ 3,37 giây với 1 process xuống 2,30 giây với 2 process, sau đó tăng lên 2,41 giây với 4 và 3,63 giây với 8. Hiệu suất tương ứng là 100%, 73%, 35% và 12%.

Khớp `T(n)/T(1) = s + (1−s)/n` bằng bình phương tối thiểu trên các thời gian đã đo cho `s ≈ 0,81`. Đây là hệ số ước lượng cho toàn phép đo, gồm cả chi phí của process pool. Mô hình Amdahl cơ bản không giải thích được vì sao 8 process chậm hơn 1 process. Chi phí `spawn`, truyền tác vụ và tranh chấp tài nguyên là các nguyên nhân có thể giải thích sai lệch. Lượt đo này chưa tách riêng từng chi phí.

## Phân shard

Trước khi sửa, có 903 kiện bị xử lý trùng, 1.772 kiện bị bỏ sót và imbalance 2,45×. Dùng mã kho làm khóa khiến kiện từ cùng kho bị dồn vào một shard. hash() của Python có thể cho kết quả khác giữa các process, nên các worker có thể bất đồng về rank của cùng một kiện.

Sau khi dùng toàn bộ mã kiện và BLAKE2b, cả 6.000 kiện được xử lý đúng một lần. Worker bận nhất xử lý 1.547 kiện so với mức trung bình 1.500, nên imbalance là 1547 / 1500 ≈ 1,03×.

## So sánh hai policy autoscale

Cả hai policy xử lý 2.515 tác vụ trên cùng trace. Policy hàng đợi dùng 420 worker-giây so với 316 của policy CPU, nhưng giảm p95 chờ từ 230 xuống 2 giây. Điểm chi phí mô phỏng giảm từ 59.043,4 xuống 434 vì mức phạt chờ quá SLO giảm mạnh.

Trong mô phỏng, worker IO chạy hết công suất chỉ dùng khoảng 15% CPU. Policy CPU có mục tiêu 60%, nên giữ một worker dù backlog tăng. Policy hàng đợi phản ứng trực tiếp với backlog và chấp nhận thêm 104 worker-giây để giảm thời gian chờ. Điểm chi phí mô phỏng gồm worker-giây và phần phạt theo số tác vụ-giây vượt SLO: `cost = worker_seconds + 0,2 × late_task_seconds`. Với policy hàng đợi, `420 + 0,2 × 70 = 434`.