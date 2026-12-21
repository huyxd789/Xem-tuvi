# Tử Vi Đẩu Số & Mai Hoa Dịch Số — Web App

Ứng dụng web tĩnh chạy 100% trên trình duyệt (không cần server, không phụ thuộc CDN ngoài), sẵn sàng triển khai miễn phí trên **GitHub Pages**.

## Tính năng chính

1. **Bước 1 — Nhập thông tin:**
   - Họ tên, ngày/tháng/năm sinh **Dương lịch** → tự động quy đổi **Âm lịch Việt Nam (UTC+7)** theo thuật toán thiên văn Hồ Ngọc Đức và hiển thị Tứ Trụ Can Chi.
   - Hỗ trợ nhập giờ/phút chính xác (kèm tùy chọn quy ước Tý muộn / Tý sớm 23:00–23:59) hoặc chọn trực tiếp 12 Giờ Địa Chi.
   - Tích hợp lưu/nạp hồ sơ JSON và lịch sử tra cứu cục bộ (`localStorage`).

2. **Bước 2 — Tính toán & Đồ hình:**
   - **Tử Vi Đẩu Số (Nam Phái):** Lưới 4×4 truyền thống, 14 chính tinh kèm độ sáng (M/V/Đ/B/H), Lục Cát, Lục Sát, Vòng Thái Tuế, Vòng Bác Sĩ, Vòng Tràng Sinh, Tứ Hóa gốc & Lưu Tứ Hóa, 14 sao Lưu năm xem, Tuần/Triệt, Lai Nhân Cung, Đại Vận, Tiểu Hạn, Đẩu Quân Lưu Niên (`LN.`) và Nguyệt Hạn (`Th.1`–`Th.12`). Bấm vào từng cung để chiếu đường SVG **Tam Hợp – Xung Chiếu – Nhị Hợp**.
   - **Mai Hoa Dịch Số (Thiệu Khang Tiết):** Lập quẻ theo ngày giờ sinh + năm xem, thời điểm động tâm hiện tại hoặc 2 số tự nhập; vẽ SVG 6 hào cho **Quẻ Chủ – Quẻ Hỗ – Quẻ Biến** (đánh dấu Hào Động), kèm bảng tương quan Ngũ Hành **Thể – Dụng**.

3. **Bước 3 — Kiến giải chi tiết:**
   - Bản đồ cân bằng 5 năng lực cốt lõi (SVG Radar + thanh điểm).
   - Quét tự động **35+ cách cục cổ điển & tín hiệu trùng phùng năm xem**.
   - Chi tiết từng cung trong 12 cung kèm gợi ý thực tế.
   - Biểu đồ đường vận mệnh SVG & bình luận theo từng **Đại Vận (độ tuổi)** gắn nhãn chiến lược (`Tấn công mở rộng` / `Tích lũy nâng chất` / `Phòng thủ giữ gốc`).
   - Phân tích **12 tháng Âm lịch** trong năm xem và Từ điển giải nghĩa thuật ngữ cổ học.
   - Giải mã chi tiết **64 Quẻ Kinh Dịch**, vị trí Hào Động (1–6) và định Ứng Kỳ.

4. **Bước 4 — Kết luận, kiến nghị & Tiện ích:**
   - Chấm điểm tổng hợp, điểm sáng, rủi ro trọng điểm, chiến lược hành động.
   - Sao chép báo cáo dạng **Markdown**, In / Xuất PDF trực tiếp.

## Cách đưa lên GitHub Pages (3 bước)

1. Tạo một Repository mới trên GitHub (ví dụ: `tuvi-maihoa`), chọn chế độ **Public**.
2. Vào **Add file → Upload files**, tải lên cả 3 tệp:
   - `index.html`
   - `README.md`
   - `.nojekyll`
   Sau đó nhấn **Commit changes**.
3. Vào **Settings → Pages** → mục *Build and deployment / Branch* chọn `main` và `/ (root)` → nhấn **Save**. Chờ ~1 phút để GitHub xuất bản đường dẫn `https://<ten-tai-khoan>.github.io/<ten-repo>/`.

## Lưu ý
Nội dung luận giải chỉ mang tính chất tham khảo văn hóa truyền thống và hỗ trợ tự nhận thức; các quyết định tài chính, pháp lý và y tế quan trọng cần dựa trên dữ liệu và chuyên gia thực tế.
