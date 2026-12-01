# 0002 · Dùng dữ liệu chuyến đi cho SMS khuyến mãi

- Hồ sơ: MKT-07 · Phần A
- Ngày họp: 2026-12-01
- Tầng: owner
- Kết quả: Chấp thuận có điều kiện
- Quyết định: CaseCo cho phép Marketing dùng dữ liệu chuyến đi (điểm đón, điểm trả, giờ đi, số điện thoại) để gửi SMS khuyến mãi theo tuyến lặp lại, chỉ với hành khách đã có sự đồng ý hợp lệ, triển khai từ 2026-12-15.
- A (người ký, một chức danh): Trưởng khối Vận hành
- C: Chủ tịch hội đồng dữ liệu, DPO (nhân sự bảo vệ dữ liệu cá nhân), Steward dữ liệu chuyến đi, Trưởng Data Engineering
- I: Tổng giám đốc, Trưởng khối Marketing
- Căn cứ pháp lý: Điều 9 khoản 2 điểm a, b, c Luật 91/2025/QH15 — sự đồng ý của chủ thể dữ liệu chỉ có hiệu lực khi dựa trên sự tự nguyện và biết rõ loại dữ liệu được xử lý, mục đích xử lý, bên kiểm soát và quyền, nghĩa vụ của mình; trường "đồng ý nhận khuyến mãi" thu thập từ 03/2026 mới thể hiện đồng ý nhận tin khuyến mãi chung, chưa chắc đã thông báo rõ việc phân tích điểm đón/trả và giờ đi để suy tuyến nhà–công ty, nên phải rà soát thông báo và chỉ gửi cho hành khách có đồng ý hợp lệ. Điều 31 khoản 1 và khoản 3 điểm b Luật 91/2025/QH15 — điểm đón, điểm trả gắn với dữ liệu vị trí cá nhân; ứng dụng phải thông báo về việc sử dụng dữ liệu vị trí và cung cấp tùy chọn theo dõi vị trí cho người dùng. Điều 21 khoản 1 Luật 91/2025/QH15 — CaseCo (350 nhân sự, không thuộc ngoại lệ doanh nghiệp nhỏ) phải lập, lưu trữ hồ sơ đánh giá tác động xử lý dữ liệu cá nhân và gửi 01 bản chính cho cơ quan chuyên trách trong 60 ngày kể từ ngày đầu tiên xử lý dữ liệu (từ 2026-12-15, hạn chót 2027-02-13). Nghị định 356/2025/NĐ-CP — chưa xác định điểm đón/trả lặp lại (có thể lộ nhà và nơi làm việc) có thuộc danh mục dữ liệu cá nhân nhạy cảm hay không; giao DPO và Trưởng Pháp chế tra cứu và xác nhận bằng văn bản trước ngày triển khai.
- Ngày xem lại: 2027-03-31

## Vì sao ở tầng này

Tín hiệu có: rủi ro pháp lý nội bộ theo Luật 91/2025/QH15 (dùng dữ liệu chuyến đi và vị trí cho mục đích khuyến mãi mới, cần xác minh hiệu lực đồng ý theo Điều 9 k.2, thông báo theo Điều 31 và lập hồ sơ đánh giá tác động theo Điều 21 k.1), nhưng rủi ro này xử lý được trong nội bộ qua điều kiện ràng buộc có ý kiến tư vấn (C) của DPO và Chủ tịch hội đồng. Tín hiệu không có: (1) dữ liệu không rời công ty (lọc phân khúc ngay trong công cụ SMS nội bộ, không xuất bảng thô); (2) chỉ chạm một owner (bảng dữ liệu chuyến đi thuộc Trưởng khối Vận hành, không phát sinh tranh chấp giữa nhiều owner); (3) không cần ngân sách mới hay đổi ưu tiên cấp Ban chỉ đạo. Theo quy chế CaseCo, dùng dữ liệu trong công ty do owner quyết với ý kiến tư vấn của hội đồng nên đặt ở tầng owner là đúng thẩm quyền.

## Điều kiện

1. DPO và Trưởng khối Marketing rà soát nội dung màn hình "đồng ý nhận khuyến mãi" theo Điều 9 k.2.a và Điều 31 k.3.b Luật 91/2025/QH15, gửi văn bản xác nhận khách đã được thông báo rõ loại dữ liệu chuyến đi được dùng cho Trưởng khối Vận hành trước 2026-12-10; Trưởng Data Engineering tạo phân khúc trực tiếp trong công cụ SMS (không xuất bảng thô), lọc chỉ hành khách có trường "đồng ý nhận khuyến mãi" = true với tỷ lệ bản ghi ngoài danh sách đồng ý bằng 0% (xác nhận bằng báo cáo đếm bản ghi trước mỗi đợt gửi), hoàn thành đợt đầu trước 2026-12-14.
2. DPO phối hợp Trưởng Pháp chế đối chiếu Nghị định 356/2025/NĐ-CP, ban hành văn bản xác nhận điểm đón/trả lặp lại có thuộc dữ liệu cá nhân nhạy cảm hay không và hoàn thiện bản dự thảo đánh giá tác động nội bộ trước 2026-12-14; sau khi triển khai ngày 2026-12-15, DPO hoàn thiện và gửi 01 bản chính hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (Điều 21 k.1 Luật 91/2025/QH15) cho cơ quan chuyên trách trong 60 ngày, hạn chót 2027-02-13.
3. Steward dữ liệu chuyến đi phối hợp Trưởng Data Engineering chuẩn hóa 7% số điện thoại sai định dạng về chuẩn E.164, đưa tỷ lệ số sai định dạng trong tệp gửi xuống dưới 1% (các số không chuẩn hóa được thì gắn cờ và loại khỏi tệp gửi, không xóa bản ghi gốc); gửi báo cáo kết quả cho Trưởng khối Vận hành trước 2026-12-14.
4. Trưởng khối Marketing đo và gửi báo cáo tỷ lệ hủy đăng ký (opt-out) cùng số khiếu nại về Trưởng khối Vận hành trong vòng 24 giờ sau mỗi đợt gửi; nếu tỷ lệ opt-out vượt 5% trong một đợt hoặc phát sinh từ 10 khiếu nại trở lên trong một tháng, tạm dừng ngay chiến dịch và báo Trưởng khối Vận hành xem xét lại trong vòng 24 giờ.

## Bối cảnh

Trưởng khối Marketing đề xuất qua hồ sơ MKT-07 để đạt KPI tăng 10% chuyến lặp lại Q1/2027. Steward cho biết trường đồng ý nhận khuyến mãi chỉ có từ 03/2026 (khoảng 55% hành khách bật), 7% số điện thoại sai định dạng, điểm đón/trả lặp lại có thể lộ địa chỉ nhà và nơi làm việc. DPO lưu ý trường đồng ý hiện tại chưa chắc bao gồm việc dùng lịch sử chuyến đi và dữ liệu vị trí (Điều 9 k.2, Điều 31), cần kiểm tra Nghị định 356/2025/NĐ-CP và lập hồ sơ đánh giá tác động trong 60 ngày kể từ ngày đầu xử lý (Điều 21 k.1). Data Engineering xác nhận có thể lọc trực tiếp trong công cụ SMS, không cần xuất bảng thô, mất 3 ngày triển khai. Owner lo ngại 40 khiếu nại tháng trước về tin nhắn quảng cáo không mong muốn — chỉ chấp thuận khi có đủ điều kiện kiểm tra được, ngưỡng dừng rõ ràng và ngày xem lại cụ thể.
