# TEAM · Track 5 · Day 02

- **Tên nhóm**: MRX
- **Lớp**: Track 5

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai đã thống nhất trong [hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md#bảy-vai-trong-phiên-hội-đồng).

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Vai trong phiên họp | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | aialphaproduct | Lưu Thanh Mỹ|2A202603532 | Chủ tịch hội đồng / Quan sát viên | Điều hành phiên, biên bản 0003 |
| 2 | hann1holic |Lê Huy Anh | 2A202603786| Trưởng Marketing | Trình bày đề xuất MKT-07 |
| 3 | kienHD03 | Hoàng Đăng Kiên| 2A202603636| Trưởng khối Vận hành (owner) | Biên bản 0002, ký Phần A |
| 4 | Thanhnt-da |Nguyễn Trường Thành | 2A202603512| Steward dữ liệu chuyến đi | Kiểm tra chất lượng dữ liệu |
| 5 | bngcVu |Bùi Ngọc Vũ |2A202603463 | DPO | Căn cứ pháp lý, Luật 91/2025 |
| 6 | dungtran16042003-afk |Nguyễn Tấn Dũng |2A202603734 | Trưởng Data Engineering | Phương án kỹ thuật, RACI |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài reflection cá nhân nộp riêng trên LMS.

### @aialphaproduct

- **Phần tôi đã đóng góp**: Làm Chủ tịch hội đồng, điều hành phiên họp và chốt quyết định cho 2 phần MKT-07
- **Điều tôi học được**: Hiểu tầng owner và hội đồng khác nhau ở tín hiệu leo thang, không phải cứ quan trọng là lên hội đồng

### @kienHD03

- **Phần tôi đã đóng góp**: Giữ vai Trưởng khối Vận hành (owner), công bố 40 khiếu nại tháng trước, đặt ranh giới rủi ro cho hội đồng, ký quyết định (A) Phần A với điều kiện kiểm tra được, giữ vai C ở Phần B
- **Điều tôi học được**: Owner ký (A) không có nghĩa là gánh rủi ro thay người khác — quyền của owner nằm ở chỗ đặt điều kiện kiểm tra được, ngưỡng dừng và ngày xem lại cụ thể; đưa quyết định đúng tầng giúp tổ chức không nghẽn và không né tránh trách nhiệm

### @bngcVu

- **Phần tôi đã đóng góp**: Soát căn cứ pháp lý cho cả 2 biên bản — phát hiện điểm đón/trả có thể là dữ liệu nhạy cảm theo NĐ 356/2025, trường đồng ý nhận khuyến mãi chưa đủ làm căn cứ nếu không nhắc đến dữ liệu chuyến đi, và mâu thuẫn về thời điểm lập hồ sơ đánh giá tác động trong biên bản 0002
- **Điều tôi học được**: Căn cứ pháp lý phải trích đúng điều khoản và giải thích vì sao điều đó áp dụng, không dừng ở "cần đồng ý"; dữ liệu vị trí từ GPS gần như chắc chắn thuộc dữ liệu nhạy cảm theo NĐ 356/2025

### @dungtran16042003-afk

- **Phần tôi đã đóng góp**: Soát toàn bộ PR theo SUBMISSION, RUBRIC và handout 04, 07, 08 — phát hiện PR trỏ sai repo, RACI lệch biên bản ở 5 ô, điều kiện thiếu ngưỡng và hạn cụ thể, Điều 7 thiếu khoản, Điều 8 bị viện dẫn sai
- **Điều tôi học được**: Mỗi điều kiện phải có người làm, thước đo, ngưỡng và hạn cụ thể mới kiểm tra được; RACI và biên bản phải nhất quán về vai trò của từng người

### @Thanhnt-da

- **Phần tôi đã đóng góp**:Trong vai trò Data Steward của dữ liệu chuyến đi, tôi rà soát và đánh giá mức độ sẵn sàng, tính hợp lệ cũng như các rủi ro tiềm ẩn của dữ liệu:Chất lượng dữ liệu: Phát hiện khoảng 7% số điện thoại sai định dạng.Tính đầy đủ theo thời gian:Trường “đồng ý nhận khuyến mãi” chỉ được ghi nhận từ 03/2026; hiện khoảng 55% hành khách đã bật tùy chọn này.Rủi ro quyền riêng tư:Dữ liệu điểm đón và trả lặp lại có thể tiết lộ địa chỉ nhà hoặc nơi làm việc của hành khách.
- **Điều tôi học được**: Data Steward là người nắm bắt tình trạng thực tế của dữ liệu, nhận diện các lỗi hiện hữu trong Database, đánh giá các rủi ro và Raise (đưa ra cảnh báo) đến những phòng ban hoặc vai trò có thẩm quyền xử lý.Steward không phải là người trực tiếp phê duyệt hay ra quyết định cuối cùng, mà là người theo dõi, duy trì và truyền đạt các chính sách, quy định cùng tình trạng dữ liệu hiện hành.Trong mô hình RACI, Steward có thể đảm nhận vai trò I (Informed) trong các quyết định thuộc thẩm quyền của Data Owner, đồng thời tham gia các hoạt động quản lý dữ liệu tùy theo phân công thực tế.

### @hann1holic

- **Phần tôi đã đóng góp**:Tôi đóng vai Trưởng Marketing và trình bày hai phần của đề xuất MKT-07. Với Phần A, tôi giải thích mục tiêu dùng SMS khuyến mãi để tăng 10% chuyến đi lặp lại trong quý I/2027. Với Phần B, tôi giải thích vì sao khoản đối tác bảo hiểm trả theo số khách trong danh sách được kỳ vọng giúp bù chi phí khuyến mãi.

- **Điều tôi học được**: Qua trao đổi với Steward, DPO và Data Engineering, tôi hiểu rằng lọc được khách đã bật nhận khuyến mãi mới xác nhận hệ thống có thể tạo danh sách gửi. Trước khi triển khai, Marketing còn phải xác nhận khách đã đồng ý cho dùng lịch sử chuyến đi để chọn người nhận và chỉ sử dụng thông tin cần thiết cho chiến dịch.
