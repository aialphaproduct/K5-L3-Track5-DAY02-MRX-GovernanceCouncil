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
- **DPO** (căn cứ pháp lý cho từng phần): Phần A — xử lý nội bộ dữ liệu chuyến đi và vị trí cho mục đích mới cần xác minh hiệu lực đồng ý (Điều 9 k.2.a, b, c Luật 91/2025/QH15 — trường đồng ý nhận khuyến mãi chưa chắc đã nêu rõ việc dùng điểm đón/trả), thông báo dùng dữ liệu vị trí (Điều 31 k.1, k.3.b), lập hồ sơ đánh giá tác động trong 60 ngày từ ngày đầu xử lý (Điều 21 k.1) và kiểm tra điểm đón/trả lặp lại theo Nghị định 356/2025/NĐ-CP. Phần B — Điều 7 khoản 6 Luật 91/2025/QH15 nghiêm cấm mua, bán dữ liệu cá nhân (chế tài phạt tối đa 10 lần khoản thu theo Điều 8 k.3); cung cấp dữ liệu cho bên khác còn cần đồng ý theo Điều 15 k.2.b và Điều 9 k.2; dữ liệu chuyến đi sân bay có thuộc dữ liệu nhạy cảm theo Nghị định 356/2025/NĐ-CP hay không thì chưa xác định, cần Pháp chế tra cứu.
- **Data Engineering** (phương án kỹ thuật): Có thể tạo phân khúc ngay trong công cụ SMS, không cần xuất bảng thô. Lọc được chỉ khách đã bật đồng ý. Mất khoảng 3 ngày triển khai.
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): Hỗ trợ tăng trưởng nhưng không gánh rủi ro thay Marketing. Lưu ý tháng trước có 40 khiếu nại về tin nhắn quảng cáo không mong muốn.
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): Phần A có yếu tố rủi ro pháp lý nội bộ nhưng dữ liệu không rời công ty, chỉ chạm một owner và không cần ngân sách mới — owner quyết với điều kiện kiểm tra được (xác minh đồng ý, chuẩn hóa SĐT <1% lỗi, ngưỡng dừng opt-out/khiếu nại, đánh giá tác động Điều 21 k.1). Phần B có hai tín hiệu leo thang rõ: dữ liệu rời công ty và rủi ro pháp lý nghiêm trọng (Điều 7 khoản 6 cấm mua bán) — hội đồng quyết từ chối.
- **Chủ tịch chốt:** Phần A: Chấp thuận có điều kiện, do Trưởng khối Vận hành ký. Phần B: Từ chối, do Chủ tịch hội đồng dữ liệu ký.

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | I | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | C | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | I | C | C | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Phần A ở tầng owner (không rời công ty, chỉ một owner, rủi ro pháp lý kiểm soát được bằng điều kiện); Phần B ở tầng hội đồng (dữ liệu rời công ty, rủi ro pháp lý nghiêm trọng) |
| Mỗi quyết định một người ký | 2 | 0002: Trưởng khối Vận hành; 0003: Chủ tịch hội đồng dữ liệu |
| Căn cứ pháp lý cho Phần B | 2 | Điều 7 khoản 6 Luật 91/2025/QH15 cấm mua, bán dữ liệu cá nhân (Điều 8 k.3, k.5 quy định mức phạt); Điều 15 k.2.b và Điều 9 k.2 về sự đồng ý khi cung cấp cho bên ngoài; nêu rõ Nghị định 356/2025/NĐ-CP chưa xác định và giao Pháp chế, DPO tra cứu |
| Điều kiện cho Phần A | 2 | 4 điều kiện kiểm tra được (ai làm, thước đo, ngưỡng cụ thể và ngày hạn) cùng ngày xem lại 2027-03-31 |
| RACI 5 quyết định | 2 | Cả 5 dòng đúng một A, A đúng tầng, không giao A cho DE và khớp biên bản 0002, 0003 |
| Tổng | 10/10 | |
