---
title : "Dọn dẹp và kết luận"
date : 2026-12-24
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

#### Xoá toàn bộ tài nguyên

```bash
node scripts/cleanup.mjs
```

Script bắt gõ lại tên stack để xác nhận, rồi:

1. Đặt reserved concurrency của Lambda về 0 để không còn lượt nào ghi thêm dữ liệu.
2. Làm rỗng hai bucket, vì CloudFormation không xoá được bucket còn object.
3. Xoá stack `aqi-pipeline` và chờ hoàn tất. Riêng CloudFront mất 5–15 phút.
4. Kiểm tra lại stack đã biến mất.

Nhóm đã chạy quy trình này trên stack QA (CloudFormation báo `DELETE_COMPLETE`):

![Dọn stack QA](/images/5-Workshop/cleanup-qa.png)

{{% notice info %}}
Stack production phục vụ demo. Nhóm dự kiến lưu báo cáo và video trước, rồi thống nhất thời điểm dọn production sau demo. Minh chứng `DELETE_COMPLETE` của production sẽ bổ sung sau khi thực hiện.
{{% /notice %}}

Kiểm tra thủ công sau khi xoá: CloudFormation không còn `aqi-pipeline`; S3 không còn hai bucket; CloudFront không còn distribution; CloudWatch không còn alarm `aqi-pipeline-*` và dashboard `aqi-pipeline-ops`. Nếu không dùng SAM nữa thì xoá cả stack `aws-sam-cli-managed-default`. Sau 24–48 giờ, mở **Billing → Bills** để chắc không còn phát sinh chi phí.

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ẩn Account ID và thông tin liên hệ khi lưu ảnh từ AWS Console.

1. **CloudFormation → Stacks**, bộ lọc **Deleted**: stack QA ở trạng thái `DELETE_COMPLETE`.

{{< console file="5.9-cfn-deleted.png" alt="CloudFormation dùng bộ lọc Deleted và hiển thị stack aqi-pipeline-qa ở trạng thái DELETE_COMPLETE" >}}

2. Sau khi nhóm dọn production sau demo, trên cùng màn hình: stack production `aqi-pipeline` ở trạng thái `DELETE_COMPLETE`.

{{< console file="5.9-cfn-deleted-prod.png" alt="Stack production aqi-pipeline đã xoá" >}}


#### Kết quả đạt được

+ Chạy liên tục **218/218 khung giờ** (14/12–23/12/2026) cho 34 điểm, không lượt nào thiếu điểm.
+ 3.060 phân vùng lịch sử, 7 truy vấn Athena chạy dưới giới hạn 10 MB.
+ 20 ca kiểm thử, trong đó một ca không đạt ở lần đầu, đã tìm ra nguyên nhân, sửa và kiểm chứng lại.
+ Chi phí thực tế tuần đầu 0,065 USD trước credits.

#### Hạn chế

+ Dữ liệu là mô hình CAMS, không phải số đo trạm. Mỗi tỉnh chỉ có một toạ độ đại diện.
+ Dữ liệu thô lưu dạng JSON Lines. Truy vấn 90 ngày cho 34 điểm phải chia nhóm để không vượt 10 MB.
+ Dashboard dùng tên miền mặc định của CloudFront.

#### Hướng phát triển

+ Chuyển dữ liệu thô sang **Parquet** để giảm lượng quét của Athena và bỏ việc chia nhóm.
+ Kết hợp số đo trạm thật (OpenAQ) để so sánh với mô hình.
+ Gửi cảnh báo qua Telegram hoặc Zalo cho người dùng cuối, không chỉ cho người vận hành.
+ Gắn tên miền riêng bằng Route 53 và ACM.

#### Điều tôi học được

Với tôi, deploy chỉ là bước đầu. Phần tốn công nhất là **chứng minh** từng thứ chạy đúng: email SNS phải được xác nhận, alarm phải được thử bằng cách tắt nguồn dữ liệu thật, chi phí phải đối chiếu bằng Cost Explorer, và stack QA phải xoá đến `DELETE_COMPLETE`. Ghi bằng chứng ngay khi làm giúp nhóm viết Workshop nhanh hơn nhiều ở cuối kỳ.
