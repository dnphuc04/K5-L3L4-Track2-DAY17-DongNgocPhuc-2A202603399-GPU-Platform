# S1 — Các lượt tối ưu

## Baseline

Profile trên Tesla T4 ghi trung vị **7,33 ms chờ dữ liệu** và **19,60 ms truyền dữ liệu + tính toán** mỗi step. Hai mốc này lấy từ [profile baseline](../../results/s1/profile_baseline_summary.json).

| Tag | Train (ảnh/s) | Inference (ảnh/s) | p95 inference (ms) | Agreement |
|---|---:|---:|---:|---:|
| [baseline](../../results/s1/bench_baseline.json) | 669,62 | 1.585,78 | 4,34 | 100% |
| [workers2](../../results/s1/bench_workers2.json) | 694,16 | 1.392,92 | 12,74 | 100% |
| [amp-train](../../results/s1/bench_amp-train.json) | 691,04 | 1.385,80 | 5,63 | 100% |
| [amp-infer32](../../results/s1/bench_amp-infer32.json) | 693,95 | 1.749,43 | 6,48 | 100% |

## workers2

- Dấu hiệu trước khi sửa: Profile baseline ghi thời gian chờ dữ liệu trung vị 7,33 ms mỗi step. Tôi thử tăng số DataLoader worker để chuẩn bị batch song song và giảm thời gian chờ dữ liệu.
- Thay đổi: tăng `NUM_WORKERS` từ 0 lên 2.
- Nhận định: Train tăng từ 669,62 lên 694,16 ảnh/s, nhưng inference giảm từ 1.585,78 xuống 1.392,92 ảnh/s và p95 tăng từ 4,34 lên 12,74 ms. Chi phí điều phối và chuyển batch giữa các process có thể đã lấn át lợi ích khi inference. Benchmark chưa đo riêng chi phí này.

## amp-train

- Dấu hiệu trước khi sửa: aten::convolution_backward chiếm 47,61% Self CUDA time trong profile baseline. Tôi thử FP16 mixed precision để xem có giảm được chi phí tính toán khi train trên T4 không.
- Thay đổi: đưa `NUM_WORKERS` về 0 và bật FP16 mixed precision khi train.
- Nhận định: So với baseline, tốc độ train tăng từ 669,62 lên 691,04 ảnh/s, còn loss ghi ở step 600 giảm từ 1,980 xuống 1,847. Chỉ số `loss_tail_mean` trong JSON benchmark cũng giảm từ 1,97 xuống 1,83. Agreement vẫn đạt 100%. Lượt này chỉ bật AMP cho train, nên một lần đo chưa đủ để quy mức giảm throughput inference cho AMP.

## amp-infer32

- Giả thuyết trước khi sửa: Tôi dự đoán tăng batch inference từ 16 lên 32 sẽ tăng số ảnh xử lý mỗi giây vì chi phí cố định mỗi batch được chia cho nhiều ảnh hơn. Đổi lại, mỗi batch có thể mất nhiều thời gian hơn để hoàn tất, làm tăng p95.
- Thay đổi: giữ cấu hình `amp-train` và tăng `INFER_BATCH` từ 16 lên 32.
- Nhận định: So với amp-train, throughput inference tăng từ 1.385,80 lên 1.749,43 ảnh/s, còn p95 tăng từ 5,63 lên 6,48 ms. So với baseline, throughput cao hơn 10,3%, nhưng p95 cũng tăng từ 4,34 lên 6,48 ms. Agreement vẫn đạt 100%.

## Lượt export

`results/s1.json` dùng `amp-infer32` và ghi nhận 1.749,43 ảnh/s, p95 6,48 ms, batch 32 và cold start 0,244 s. [Bản export](../../results/s1.json)

Tôi chọn amp-infer32 vì đây là lượt có throughput inference cao nhất trong các kết quả đã lưu, với agreement 100%. Lựa chọn này phù hợp khi ưu tiên xử lý nhiều ảnh mỗi giây và chấp nhận p95 theo batch tăng. Để đánh giá p95 của request thực tế, còn cần tính thời gian chờ trong hàng đợi và chờ gom batch.
