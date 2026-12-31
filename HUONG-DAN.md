# Rà soát hồ sơ FCAJ · Lâm Hoàng Bửu

Bản duyệt gồm báo cáo VI/EN, nhật ký theo ngày và minh chứng đồ án. Xem [README](README.md) để mở từng phần.

## Trạng thái hồ sơ

| Mục | Trạng thái |
|---|---|
| Trang bìa | Có ảnh đại diện, mã số sinh viên, thông tin liên hệ, đơn vị FCAJ và vị trí Frontend Developer. |
| Worklog | Đối chiếu lịch FCAJ Portal, gồm 9 ngày Completed và 2 ngày Checked In (19/12 và 31/12). Tuần 12 ghi buổi lên văn phòng ngày 31/12 để rà soát báo cáo trước khi nộp. |
| Sự kiện | Hai buổi 12/12 và 19/12 ở tầng 26 Bitexco đều có ảnh check-in trong mục Sự kiện của cả hai ngôn ngữ. |
| Blog | Cả ba bài trong AWS Study Group VN có link, ngày đăng 26/12/2026 và ảnh chụp bài gốc trong mục Blog của bản Việt và bản Anh. |
| Tự đánh giá và góp ý | Đã hoàn thành tám tiêu chí kèm minh chứng, mức hài lòng 10/10 và góp ý về mẫu biên bản kiểm thử và ảnh Console. |
| Workshop | Hai ngôn ngữ có 11 chương. Các mục 5.1, 5.10 và 5.11 hiển thị thêm minh chứng Console từ bộ ảnh hiện có. Dự toán Phase 0 có bản xuất AWS Pricing Calculator. Mục 5.9 ghi nhận stack QA ở trạng thái `DELETE_COMPLETE`. Nhóm sẽ thống nhất thời điểm dọn production sau khi chấm. Sơ đồ khớp với bản trong repo dự án. |

Danh sách ảnh và đường dẫn đặt tệp ở [SCREENSHOTS.md](SCREENSHOTS.md). Phân công và trạng thái nhóm nằm trên [Task Board](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/docs/TASK-BOARD.md).

## Xem thử trên máy

Dùng Hugo Extended 0.134.3. Mỗi trang có hai bản `_index.vi.md` và `_index.md`.

```powershell
hugo server --bind 127.0.0.1 --port 5332 --baseURL http://127.0.0.1:5332/FCAJ-Workshop/
```

- [Tiếng Việt](http://127.0.0.1:5332/FCAJ-Workshop/vi/)
- [English](http://127.0.0.1:5332/FCAJ-Workshop/en/)

`config.toml` dùng địa chỉ GitHub Pages của báo cáo. Mã nguồn nằm trên nhánh `main`. Khi cập nhật báo cáo, build bằng Hugo 0.134.3 và đưa nội dung thư mục `public/` cùng tệp `.nojekyll` lên thư mục gốc của nhánh `gh-pages`. GitHub dùng workflow `pages build and deployment` để xuất bản nhánh này. Lệnh `hugo server` ở trên dùng để xem thử cục bộ.
