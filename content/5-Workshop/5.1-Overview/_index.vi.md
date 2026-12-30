---
title : "Tổng quan và kiến trúc"
date : 2026-12-24
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Hệ thống trả lời câu hỏi gì

+ **Ngay lúc này:** AQI ở tỉnh tôi là bao nhiêu, thuộc mức nào, tỉnh nào đang cao nhất cả nước?
+ **Vài ngày gần đây:** AQI và PM2.5 thay đổi theo giờ ra sao, giờ nào trong ngày thường cao nhất?
+ **Dài hạn:** trong 90 ngày, mỗi tỉnh có bao nhiêu ngày PM2.5 trung bình vượt khuyến cáo WHO (15 µg/m³)?

Hai câu đầu do dashboard trả lời. Câu thứ ba chạy bằng SQL trên Athena.

Nguồn dữ liệu là [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), một API miễn phí trả về **kết quả mô hình CAMS** của châu Âu. Vì đây là dữ liệu mô hình, số liệu có thể khác với trạm quan trắc gần nhà. Mỗi tỉnh dùng một toạ độ đại diện, thường là trung tâm hành chính.

#### Sơ đồ kiến trúc

![Kiến trúc hệ thống 34 điểm tại Sydney](/images/5-Workshop/5.1-Workshop-overview/architecture.png)

Đây là sơ đồ kỹ thuật dùng để giải thích hệ thống đang chạy. Nhóm còn cần chốt bản sơ đồ dùng để nộp FCAJ. [Tệp draw.io](/images/5-Workshop/5.1-Workshop-overview/architecture.drawio) · [XML kỹ thuật](/images/5-Workshop/5.1-Workshop-overview/architecture.xml)

| Bước | Diễn ra ở đâu | Việc xảy ra |
|---|---|---|
| ① | EventBridge Scheduler | Phút 05 mỗi giờ (giờ Việt Nam) gọi Lambda với `{"mode":"hourly"}` |
| ② | Lambda ↔ Open-Meteo | Lấy số liệu 34 điểm theo 5 đợt, mỗi đợt tối đa 8 điểm song song |
| ③ | Lambda → S3 data bucket | Ghi lại trọn ngày hôm qua và hôm nay của từng điểm dưới dạng JSON Lines |
| ④ | Lambda → S3 web bucket | Ghi một tệp `data/dashboard.json` chứa số liệu 7 ngày của cả 34 điểm |
| ⑤ | CloudFront → trình duyệt | Phục vụ HTML/CSS/JS và tệp JSON qua HTTPS. Bucket không mở công khai |
| — | Athena + Glue | Đọc thẳng data bucket bằng SQL |
| — | CloudWatch + SNS | Nhận log và metric, bật alarm, gửi email |

#### Dữ liệu được tổ chức thế nào

```text
raw/air_quality/city=hanoi/dt=2026-12-20/data.jsonl   ← 24 dòng, mỗi dòng một giờ
raw/air_quality/city=hanoi/dt=2026-12-21/data.jsonl
...
data/dashboard.json                                    ← web bucket, ghi đè mỗi giờ
```

Mỗi lượt chạy ghi đè **cả ngày** thay vì nối thêm một dòng. Chạy lại bao nhiêu lần cũng không bị trùng dữ liệu. Nếu một giờ bị lỡ, lượt sau tự lấp chỗ trống. Cách đặt tên `city=`/`dt=` để Athena dùng partition projection ở trang 5.6.

#### Vai trò của tôi trong dự án

| Hạng mục | Phần mình phụ trách |
|---|---|
| Phạm vi và frontend | Chọn phạm vi 34 tỉnh, thành, mỗi nơi một điểm đại diện. Góp ý cách bố trí điều hướng, nhận diện dashboard và chỗ đặt cảnh báo dữ liệu cũ. Duyệt bản cập nhật giao diện. [Nhật ký công việc](../../1-worklog/) |
| Triển khai AWS | Giữ lượt triển khai và duyệt change set của stack Sydney. [Biên bản triển khai](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-2-CHECKLIST.md) |
| Kiểm thử và nghiệm thu | Xác nhận đăng ký SNS và đã nhận đủ hai email thử ALARM, OK. Duyệt thử lại T11 trên QA và duyệt thay đổi Heartbeat trên production. [Biên bản kiểm thử](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |

Bạn cùng nhóm phụ trách thiết kế giao diện Sky và phân tích nguyên nhân alarm Heartbeat. Các số liệu chạy lệnh, kiểm thử và đo hiệu năng trong Workshop là kết quả của dự án.
