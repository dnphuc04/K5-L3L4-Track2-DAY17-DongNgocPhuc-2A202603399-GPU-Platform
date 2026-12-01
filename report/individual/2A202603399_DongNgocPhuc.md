# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Đồng Ngọc Phúc
- MSSV: 2A202603399
- Lớp: L3A / Track 2
- Email: 26ai.phucdn@vinuni.edu.vn
- Link repo bài nộp: https://github.com/dnphuc04/K5-L3L4-Track2-DAY17-DongNgocPhuc-2A202603399-GPU-Platform
- Ngày học Day17 theo lịch lớp: 1/12/2026
- Môi trường S1 và laptop S2: S1 dùng Google Colab, S2 dùng laptop Windows
- Nguồn S1: Số đo thực hiện trên Google Colab với GPU NVIDIA Tesla T4.

## 2. Tóm tắt cách làm

S1 đo baseline, đọc profile và thử ba cấu hình. S2 dự đoán trước khi đo matrix, sửa lỗi spawn, chia shard và so sánh hai policy. S3 dùng bằng chứng S1/S2 để thiết kế dịch vụ phân loại ảnh kiện hàng.

## 3. Kết quả và bằng chứng

### S1 — GPU

- [Môi trường Colab Tesla T4](../../results/env.json), [STACK.md](../../submission/s1/STACK.md) và [OPTIMISE.md](../../submission/s1/OPTIMISE.md).
- [Benchmark baseline](../../results/s1/bench_baseline.json) và [profile baseline](../../results/s1/profile_baseline_summary.json).
- Ba lượt thử: [workers2](../../results/s1/bench_workers2.json), [amp-train](../../results/s1/bench_amp-train.json) và [amp-infer32](../../results/s1/bench_amp-infer32.json). Tag export: [amp-infer32 trong s1.json](../../results/s1.json).

### S2 — Cụm worker

- [Dự đoán ban đầu](../../submission/s2/predictions.yaml) được commit ở `dc00db1`, trước khi đo [matrix](../../results/s2/matrix.json).
- [Scaling W1](../../results/s2/scale_w1_processes.json), [phân shard](../../results/s2/shard.json), mô phỏng [CPU](../../results/s2/autoscale_cpu_sim.json) và [hàng đợi](../../results/s2/autoscale_queue_sim.json).
- [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json).

### S3 — Thiết kế scale

- [Thiết kế dịch vụ phân loại ảnh kiện hàng](../../submission/s3/DESIGN.md) và [design.yaml](../../submission/s3/design.yaml).
- Manifest [Deployment](../../submission/s3/manifests/inference-deployment.yaml), [Service](../../submission/s3/manifests/inference-service.yaml) và [HPA](../../submission/s3/manifests/inference-hpa.yaml).

## 4. Quyết định kỹ thuật

Cấu hình export `amp-infer32` đạt 1.749,43 ảnh/s khi inference, cao hơn baseline 10,3%, với agreement 100%. p95 theo batch tăng từ 4,34 lên 6,48 ms. Cấu hình này ưu tiên throughput. p95 của ứng dụng triển khai còn phụ thuộc vào thời gian xếp hàng và chờ gom batch. [Đối chiếu các lượt tối ưu](../../submission/s1/OPTIMISE.md)

## 5. Khó khăn và cách xử lý

Ở lượt chạy S2 đầu tiên trên Windows, matrix hoàn thành 8/12 ô. Ba ô processes lỗi vì `spawn` không pickle được `lambda` cục bộ. Ô W3 async lỗi vì runner chưa được cài đặt. Sau khi chuyển hàm gọi tác vụ lên cấp module và thêm runner async giới hạn số tác vụ đồng thời, lượt chạy lại hoàn thành 12/12 ô. [Matrix sau khi sửa](../../results/s2/matrix.json)

## 6. Tự đánh giá

Kết quả tự kiểm: `status` 14/14, `s3 check` 19/19 và `grade` 60/67 điểm script ước tính. Manifest S3 chưa chạy trên cụm Kubernetes. Điểm phần TA chưa được chấm.

Codex hỗ trợ kiểm tra môi trường Colab, sửa mã, đối chiếu số liệu, và chuẩn bị hoặc chỉnh tài liệu. Các lượt benchmark S1 và các lệnh đo S2 được chạy trực tiếp trong Colab và PowerShell. [Kết quả tự kiểm phần script](../../results/score_public.json)

## 7. Tài liệu tham khảo

- [Hướng dẫn S1](../../docs/s1-gpu.md) và [notebook Colab](../../notebooks/s1_colab.ipynb) cho quy trình benchmark và profile GPU.
- [Hướng dẫn S2](../../docs/s2-cluster.md) cho matrix, Amdahl, phân shard và autoscale.
- [Hướng dẫn S3](../../docs/s3-design.md) cho sizing, kiến trúc, tình huống hỏng và chi phí.
