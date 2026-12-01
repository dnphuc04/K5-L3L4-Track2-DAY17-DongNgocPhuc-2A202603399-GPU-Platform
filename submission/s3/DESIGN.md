# Dịch vụ phân loại ảnh kiện hàng tại trạm phân loại

## 1. Ứng dụng và tải
Ai dùng: Các trạm phân loại dùng camera để gửi ảnh kiện hàng và nhận nhãn phục vụ định tuyến.
Một request: Camera gửi một ảnh → tầng CPU kiểm tra và resize ảnh → tầng GPU phân loại → trả nhãn.
Quy mô 100×: Từ 1 camera lên 100 camera. Giả sử mỗi camera gửi 2 ảnh/giây vào giờ cao điểm, tải đỉnh là 200 request/giây. Giả sử tải trung bình là 50 request/giây, tương ứng đỉnh gấp 4 lần trung bình.
SLO: Đặt mục tiêu p95 toàn tuyến ≤ 150 ms, tính từ lúc dịch vụ nhận ảnh đến lúc trả nhãn. Đây là mục tiêu thiết kế cần kiểm chứng khi chạy thử.

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào
Ở tầng GPU, S1 đo được 1.749,43 ảnh/giây trên T4 với batch 32. Đây là mốc tham chiếu cho khả năng xử lý của mô hình. Tải thật còn có thời gian truyền ảnh, chờ hàng đợi và chờ gom batch, nên cần đo riêng công suất và p95 của dịch vụ.

Ở hàng đợi trước tầng inference, S2 cho thấy p95 chờ giảm từ 230 giây xuống 2 giây khi chuyển từ policy CPU sang policy hàng đợi trong mô phỏng IO. Kết quả này giải thích vì sao nên theo dõi backlog hoặc tuổi của request đang chờ. Mục tiêu 150 ms của ứng dụng vẫn cần được kiểm chứng riêng.

## 3. Sizing

Với 200 request/s qua cả hai tầng, tôi chọn cấu hình sau. Các con số công suất, thời gian xử lý và cold start dưới đây là giả định thiết kế, cần đo lại trên dịch vụ thực tế.

| Tầng | Công suất giả định mỗi replica | Utilization mục tiêu | Replica lúc đỉnh | `W` trung bình giả định | `L = λW` |
|---|---:|---:|---:|---:|---:|
| CPU kiểm tra và resize ảnh | 100 request/s | 70% | `ceil(200 / 70) = 3` | 20 ms | 4 request |
| GPU phân loại ảnh | 150 request/s | 70% | `ceil(200 / 105) = 2` | 40 ms | 8 request |

## 4. Kiến trúc

```text
Camera → Deployment CPU kiểm tra và resize ảnh → hàng đợi có giới hạn
       → Service inference → Deployment GPU phân loại → trả nhãn định tuyến
```

| Tầng | Replica tối thiểu → tải đỉnh | Tín hiệu scale | Cold start giả định | Request đến trong cold start ở tải đỉnh |
|---|---:|---|---:|---:|
| CPU | 1 → 3 | CPU | 2 s | 200 × 2 = 400 |
| GPU | 1 → 2 | Độ sâu hàng đợi inference | 10 s | 200 × 10 = 2.000 |

Cột cuối tính theo `λ × T_cold`. Backlog thực tế còn phụ thuộc vào công suất của các replica đang Ready.

Giữ SLO khi tải tăng và kiểm chứng 150 request/s/GPU
Khi tải tăng đột ngột: Một GPU giả định xử lý tối đa 150 request/s. Nếu tải nhảy lên 200 request/s và GPU thứ hai mất 10 giây để Ready, khoảng 500 request có thể tích lại trong thời gian đó, ngay cả khi GPU đầu tiên chạy hết công suất. HPA theo hàng đợi hữu ích khi tải tăng ngoài dự kiến, nhưng khó giữ một SLO 150 ms nếu chỉ bắt đầu scale sau khi backlog đã hình thành.
Cách xử lý: Bật GPU thứ hai trước giờ cao điểm đã biết. Với đợt tăng tải bất ngờ, giới hạn hàng đợi theo tuổi request và chuyển kiện sang làn kiểm tra thủ công khi không thể trả nhãn kịp. Theo dõi cả tỷ lệ chuyển thủ công và tỷ lệ request bị từ chối để biết hệ thống đang giữ p95 bằng cách nào.
Cách kiểm chứng: Load test trên một replica T4 bằng ảnh có kích thước gần với thực tế. Tăng tải quanh mốc 150 request/s, đo p95 toàn tuyến, tuổi request trong hàng đợi và tỷ lệ lỗi. Giả định 150 request/s chỉ được xác nhận nếu tải đó duy trì được và hàng đợi không tăng liên tục. Số 1.749,43 ảnh/s ở S1 dùng làm mốc cho benchmark batch 32.

## 5. GPU

Cấu hình dùng Tesla T4, mỗi replica inference yêu cầu một GPU riêng. Giữ một GPU thường trực và dùng hai GPU ở tải đỉnh.

Vì sao mỗi replica dùng một GPU riêng?
Lý do chọn: GPU riêng giúp dễ dự đoán độ trễ và khoanh vùng lỗi hết bộ nhớ. Với dịch vụ định tuyến cần p95 ổn định, mình sẽ ưu tiên khả năng cô lập tài nguyên. Đánh đổi là GPU có thể ít bận vào giờ thấp điểm.
Nếu dùng chung cụm: Đặt quota tối đa 2 GPU cho namespace của dịch vụ, tương ứng hai replica lúc đỉnh. Quota giới hạn số GPU dịch vụ được yêu cầu. Muốn có GPU thứ hai sẵn trước giờ cao điểm, cần bố trí đủ node hoặc khởi động sẵn replica theo lịch.

## 6. Manifest

- [Deployment inference](manifests/inference-deployment.yaml) yêu cầu 1 GPU mỗi pod. Endpoint `/readyz` phải chỉ báo sẵn sàng sau khi model đã tải và warm-up.
- [Service inference](manifests/inference-service.yaml) định tuyến đến các pod Ready.
- [HPA inference](manifests/inference-hpa.yaml) scale 1–2 replica theo độ sâu hàng đợi, với mục tiêu giả định 10 ảnh chờ mỗi replica.

Để triển khai cần image serving thật, node GPU với device plugin và adapter cung cấp metric hàng đợi. Manifest đã qua checker của lab. Chưa chạy trên cụm Kubernetes.

## 7. Khi nó hỏng

| Tình huống | Phát hiện | Xử lý |
|---|---|---|
| Camera mất nét hoặc bị che | Tỷ lệ ảnh mờ hoặc tối theo camera tăng | Yêu cầu chụp lại một lần rồi chuyển kiện sang làn kiểm tra thủ công |
| Camera gửi đồng loạt làm hàng đợi vượt ngân sách trễ | Độ sâu hàng đợi, tuổi ảnh cũ nhất và p95 toàn tuyến | Tăng replica theo HPA, giới hạn hàng đợi và trả tín hiệu thử lại khi quá tải |
| Pod GPU hết bộ nhớ hoặc không tải được model | CUDA OOM, pod restart hoặc readiness liên tục thất bại | Giữ pod lỗi ngoài Service, giảm batch khi thiếu bộ nhớ và rollback về model đã kiểm chứng |

## 8. Chi phí và một phương án rẻ hơn

| Kịch bản GPU | GPU-giờ/ngày | Chi phí giả định ở 0,50 USD/GPU-giờ |
|---|---:|---:|
| Một GPU cả ngày | 24 | 12 USD |
| Hai GPU cả ngày | 48 | 24 USD |
| Một GPU thường trực, thêm một GPU trong 4 giờ cao điểm | 28 | 14 USD |

Tải trung bình 50 request/s tương ứng 4.320.000 request/ngày. Với kịch bản 28 GPU-giờ, chi phí GPU là khoảng 0,00324 USD/1.000 request.

Nếu đo thực tế cho thấy tải vượt khả năng của một GPU chỉ trong 2 giờ thay vì 4 giờ, có thể rút lịch bật GPU thứ hai xuống còn 2 giờ. Khi đó, GPU-giờ giảm từ 28 xuống 26 mỗi ngày, chi phí từ 14 xuống 13 USD/ngày theo giá giả định. Đánh đổi là khi cao điểm đến sớm hoặc kéo dài hơn dự kiến, nguy cơ trễ hoặc chuyển kiện sang xử lý thủ công tăng.
