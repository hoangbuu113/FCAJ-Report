# Bài blog để đăng (bản nháp)

File này không hiện trên site. Đọc lại, sửa câu chữ theo giọng của bạn, rồi đăng lên nhóm AWS Study Group (Facebook) bằng tài khoản tên thật. Đăng xong, điền link và ngày đăng vào trang Blog 1 (`content/3-BlogsPosted/`) và lưu ảnh chụp bài đăng vào `static/images/3-Blog/blog1.png`.

Bài này viết về phần **bạn** làm (deploy, kiểm chứng, chi phí, dọn dẹp). Nó khác chủ đề với bài của bạn cùng nhóm (alarm Heartbeat), nên hai bài không trùng nhau.

Ảnh đính kèm: **`static/images/3-Blog/blog1-diagram.png`** (sơ đồ minh hoạ, đặt làm ảnh đầu bài). Có thể thêm `static/images/5-Workshop/5.7-Cost-and-security/billing.png` (Cost Explorer) và ảnh dashboard `static/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png`.

---

## Chạy pipeline serverless cho 34 tỉnh, thành cả tuần trên AWS hết 0,065 USD: deploy, kiểm chứng và dọn dẹp

Chào mọi người, mình là Lâm Hoàng Bửu, thực tập sinh First Cloud AI Journey (FCAJ). Trong dự án cuối kỳ của nhóm, mình là người giữ lượt deploy: stack chạy trên chính tài khoản AWS của mình. Bài này chia sẻ cách nhóm đưa hệ thống lên AWS, kiểm tra nó chạy đúng và giữ chi phí gần như bằng 0.

### Hệ thống làm gì?

Mỗi giờ, EventBridge Scheduler gọi một hàm Lambda (Node.js 22, Arm64). Hàm lấy chỉ số chất lượng không khí của 34 tỉnh, thành từ Open-Meteo, ghi dữ liệu thô vào S3 và tạo một tệp `dashboard.json`. Trang web tĩnh trên S3 đọc tệp đó và được phục vụ qua CloudFront. Athena dùng để truy vấn lịch sử. CloudWatch và SNS lo giám sát và gửi email cảnh báo.

Không có EC2, không có database, không có API Gateway.

### 1. Deploy bằng một lệnh

Toàn bộ hạ tầng (26 tài nguyên) nằm trong một template AWS SAM:

```bash
sam build
sam deploy --guided --profile fcaj-workshop --region ap-southeast-2
```

Trước khi deploy, mình làm ba việc:

- **Đặt AWS Budget 10 USD**, cảnh báo ở mức 5 và 10 USD.
- **Dùng thông tin đăng nhập ngắn hạn** (`aws login`), không tạo access key lâu dài.
- **Giữ lượt deploy**: nhóm chỉ có một stack dùng chung, ai deploy thì ghi tên vào file trạng thái trên nhánh chính, để hai người không ghi đè template của nhau.

Stack lên `CREATE_COMPLETE` ngày 14/12. Hai lượt chạy đầu tiên (21:05 và 22:05) ghi đủ 34 điểm, và lệnh backfill nạp 3.060 phân vùng dữ liệu cũ.

### 2. Deploy xong chưa phải là xong: kiểm chứng từng phần

Mình lập danh sách và kiểm tra lần lượt:

| Kiểm tra | Cách làm |
|---|---|
| Email cảnh báo tới được | Xác nhận subscription SNS, rồi `aws cloudwatch set-alarm-state` để thử email ALARM và OK |
| Dashboard chạy qua CloudFront | Mở link, kiểm tra header bảo mật bằng `curl -sI` |
| Bucket không lộ ra ngoài | Gọi thẳng S3 và đường dẫn `raw/` qua CloudFront, đều phải trả `403` |
| Lambda không có quyền thừa | Thử cho Lambda đọc dữ liệu thô, xoá tệp, ghi `index.html`: đều phải `AccessDenied` |

Những ca cần **phá hệ thống** (tắt lịch, làm hỏng nguồn dữ liệu) mình chạy trên một **stack QA riêng**, xong thì xoá, không đụng vào production. Nhờ thử thật như vậy mà nhóm phát hiện alarm "pipeline ngừng chạy" báo trễ khoảng 4 giờ. Lỗi được sửa, mình thử lại thì alarm bật sau 2 giờ 15 phút như thiết kế, rồi đưa bản sửa lên production.

Bài học ở đây: `set-alarm-state` chỉ chứng minh email gửi được. Muốn biết alarm có đúng hay không thì phải tắt nguồn dữ liệu thật.

### 3. Chi phí thật so với dự toán

| | Giá trị |
|---|---:|
| Dự toán 30 ngày bằng AWS Pricing Calculator (giá niêm yết) | ≈ 7,19 USD |
| Quy ra 7 ngày | ≈ 1,68 USD |
| **Cost Explorer 15–21/12, cả tài khoản, trước credits** | **0,06514 USD** |

Số thật thấp hơn dự toán rất nhiều, vì dự toán tính theo giá niêm yết với tải giả định, còn ở quy mô này phần lớn Lambda, S3, CloudFront và CloudWatch nằm trong Free Tier. Vài lựa chọn giúp giữ chi phí thấp:

- Lambda Arm64, mỗi giờ chỉ chạy vài giây.
- Athena giới hạn 10 MB mỗi truy vấn, dữ liệu chia phân vùng theo tỉnh và ngày.
- Log CloudWatch giữ 14 ngày, kết quả Athena tự xoá sau 7 ngày.
- `dashboard.json` được cache 5 phút ở CloudFront, ít request về S3.

Trong cả đợt chạy, CloudWatch ghi nhận **218/218 khung giờ** đủ 34 điểm, không lượt nào thiếu.

### 4. Dọn dẹp cũng cần kiểm chứng

Stack QA được xoá ngay sau khi thử xong. Mình không chỉ chạy lệnh xoá mà còn kiểm tra CloudFormation báo đủ 26 tài nguyên `DELETE_COMPLETE`, hai bucket và tám alarm đều đã mất. Bucket có dữ liệu sẽ làm lệnh xoá stack thất bại, nên script dọn dẹp làm rỗng bucket trước.

Stack production sẽ được xoá theo cùng quy trình sau khi nhóm nộp bài.

### Điều mình rút ra

- **Đặt Budget trước khi deploy**, không phải sau.
- **Tách stack QA** cho mọi phép thử có thể làm hỏng hệ thống.
- **Ghi bằng chứng ngay lúc làm**: mốc thời gian, log, ảnh Cost Explorer. Cuối kỳ viết báo cáo nhanh hơn rất nhiều.
- **Đối chiếu chi phí thật với dự toán.** Con số thật mới cho biết kiến trúc có thật sự rẻ không.

Cảm ơn mọi người đã đọc. Nếu mọi người có mẹo kiểm chứng hay dọn dẹp stack SAM, chia sẻ dưới bình luận nhé!

**Tài liệu tham khảo**

- AWS SAM CLI `sam deploy`: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html
- AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- Mã nguồn dự án: https://github.com/thiujt/AWS-Project

#AWS #Serverless #AWSSAM #CostOptimization #FCAJ #AWSStudyGroup
