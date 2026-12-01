# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm 3 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | aialphaproduct |
| Trưởng Marketing | hann1holic |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | kienHD03 |
| Steward dữ liệu chuyến đi | Thanhnt-da |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | bngcVu |
| Trưởng Data Engineering (custodian) | dungtran16042003-afk |
| Quan sát viên | aialphaproduct |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Mở phiên hội đồng dữ liệu ngày 2026-12-01, xem xét hồ sơ MKT-07. Quy chế: chia sẻ dữ liệu ra ngoài do hội đồng quyết; dùng dữ liệu trong công ty do owner quyết, hội đồng cho ý kiến.
- **Trưởng Marketing** (trình bày hai phần của đề xuất): Phần A — gửi SMS khuyến mãi cho hành khách đi tuyến lặp lại (nhà–công ty), dùng điểm đón/trả, giờ đi, số điện thoại, mục tiêu tăng 10% chuyến lặp lại Q1/2027. Phần B — chia sẻ danh sách khách đi sân bay ≥2 lần/tháng cho đối tác bảo hiểm du lịch, gồm tên, số điện thoại, ngày đón; đối tác trả 15.000đ/khách.
- **Steward** (dữ liệu có dùng được không): 7% số điện thoại sai định dạng. Trường "đồng ý nhận khuyến mãi" chỉ có từ 3/2026, khoảng 55% hành khách đã bật. Điểm đón/trả lặp lại có thể lộ địa chỉ nhà và nơi làm việc.
- **DPO** (căn cứ pháp lý cho từng phần): Phần A — dùng dữ liệu cho mục đích mới cần thông báo và sự đồng ý (Điều 9, Điều 15 Luật 91/2025); cần đánh giá tác động (Điều 21). Phần B — Điều 7 Luật 91/2025 cấm mua bán dữ liệu cá nhân; đây là hành vi đưa dữ liệu ra ngoài có thu tiền, cần kiểm tra kỹ; lịch sử chuyến đi có thể là dữ liệu nhạy cảm theo Nghị định 356/2025, chưa xác định.
- **Data Engineering** (phương án kỹ thuật): Có thể tạo phân khúc ngay trong công cụ SMS, không cần xuất bảng thô. Lọc được chỉ khách đã bật đồng ý. Mất khoảng 3 ngày triển khai.
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): Hỗ trợ tăng trưởng nhưng không gánh rủi ro thay Marketing. Lưu ý tháng trước có 40 khiếu nại về tin nhắn quảng cáo không mong muốn.
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): Phần A có tín hiệu leo thang: dùng dữ liệu cho mục đích mới (rủi ro pháp lý), nhưng không rời công ty — owner quyết với điều kiện chỉ gửi khách đã đồng ý. Phần B có tín hiệu leo thang rõ: dữ liệu rời công ty + rủi ro pháp lý (Điều 7 cấm mua bán) — hội đồng phải quyết.
- **Chủ tịch chốt:** Phần A: Chấp thuận có điều kiện, do Trưởng khối Vận hành ký. Phần B: Từ chối, do Chủ tịch hội đồng dữ liệu ký.

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | C | A | C | R | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | C | C | A | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | C | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | C | C | C | | | | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Phần A ở tầng owner (không rời công ty, không chạm nhiều owner, rủi ro pháp lý xử lý được với điều kiện); Phần B ở tầng hội đồng (dữ liệu rời công ty, rủi ro pháp lý nghiêm trọng) |
| Mỗi quyết định một người ký | 2 | 0002: Trưởng khối Vận hành; 0003: Chủ tịch hội đồng dữ liệu |
| Căn cứ pháp lý cho Phần B | 2 | Điều 7 Luật 91/2025 cấm mua bán dữ liệu cá nhân; Điều 15 k.2.b yêu cầu đồng ý khi cung cấp cho bên khác |
| Điều kiện cho Phần A | 2 | Ít nhất 2 điều kiện kiểm tra được với ngày xem lại |
| RACI 5 quyết định | 2 | Cả 5 dòng đúng một A |
| Tổng | 10/10 | |
