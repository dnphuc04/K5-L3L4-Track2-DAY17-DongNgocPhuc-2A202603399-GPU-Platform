# S1 — Môi trường GPU trên Colab

Chuỗi từ phần cứng đến framework của phiên đo:

```text
NVIDIA Tesla T4 (15.360 MiB, compute capability 7.5 / sm_75)
  → driver NVIDIA 580.82.07 trên Linux
  → CUDA runtime 13.0
  → cuDNN 9.28.0 (giá trị API 92800)
  → PyTorch 2.14.1+cu130 trên Python 3.13.16
```

**Wheel PyTorch dùng CUDA mới hơn khả năng của driver.** Nếu driver không đáp ứng yêu cầu tương thích của wheel, CUDA có thể báo `CUDA driver version is insufficient for CUDA runtime version`, hoặc PyTorch cảnh báo driver quá cũ khi khởi tạo CUDA. Lỗi nằm ở giao diện giữa CUDA runtime và driver NVIDIA.

**Image chỉ chứa mã máy GPU cho `sm_90`.** T4 cần mã tương thích với `sm_75`. Nếu image không có mã hoặc PTX phù hợp với T4, lỗi có thể xuất hiện khi gọi kernel, chẳng hạn `no kernel image is available for execution on the device`. GPU vẫn có thể được nhận diện trước khi kernel thất bại.

[Bằng chứng môi trường](../../results/env.json)
