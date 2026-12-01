# 0003 · Chia sẻ dữ liệu chuyến đi cho đối tác bảo hiểm

- Hồ sơ: MKT-07 · Phần B
- Ngày họp: 2026-12-01
- Tầng: hội đồng
- Kết quả: Từ chối
- Quyết định: Hội đồng dữ liệu từ chối hồ sơ MKT-07 Phần B; CaseCo không chia sẻ danh sách hành khách đi sân bay (tên, số điện thoại, ngày đón) cho đối tác bảo hiểm du lịch theo cơ chế đối tác trả 15.000 đồng mỗi khách.
- A (người ký, một chức danh): Chủ tịch hội đồng dữ liệu
- C: Trưởng khối Vận hành, Steward dữ liệu chuyến đi, DPO (nhân sự bảo vệ dữ liệu cá nhân), Trưởng Data Engineering, Trưởng Pháp chế
- I: Tổng giám đốc, Trưởng khối Marketing
- Căn cứ pháp lý: Điều 7 khoản 6 Luật 91/2025/QH15 nghiêm cấm hành vi "Mua, bán dữ liệu cá nhân, trừ trường hợp luật có quy định khác." Việc CaseCo giao danh sách dữ liệu cá nhân (tên, số điện thoại, ngày đón) để đối tác bảo hiểm trả 15.000 đồng/khách là giao dịch mua, bán dữ liệu cá nhân bị cấm; theo Điều 8 khoản 3 và khoản 5 Luật 91/2025/QH15, hành vi mua, bán dữ liệu cá nhân có thể bị phạt hành chính tối đa 10 lần khoản thu có được từ hành vi vi phạm (hoặc tối đa 3 tỷ đồng nếu mức phạt theo khoản thu thấp hơn). Ngoài ra, Điều 15 khoản 2 điểm b và Điều 9 khoản 2 Luật 91/2025/QH15 yêu cầu chỉ được cung cấp dữ liệu cá nhân cho cơ quan, tổ chức, cá nhân khác khi có sự đồng ý tự nguyện và biết rõ mục đích, loại dữ liệu của chủ thể dữ liệu — hiện CaseCo chưa xin sự đồng ý cho việc chia sẻ sang đối tác bảo hiểm. Về Nghị định 356/2025/NĐ-CP: lịch sử chuyến đi sân bay (≥2 lần/tháng, ngày đón — gắn với dữ liệu vị trí cá nhân theo Điều 31) có thuộc danh mục dữ liệu cá nhân nhạy cảm hay không hiện chưa xác định, giao Trưởng Pháp chế và DPO tra cứu chính thức trước khi xem xét hồ sơ mới.
- Ngày xem lại: 2027-03-01

## Vì sao ở tầng này

Tín hiệu có: (1) dữ liệu rời công ty — chuyển danh sách tên, số điện thoại và ngày đón của hành khách cho bên thứ ba (đối tác bảo hiểm du lịch); (2) rủi ro pháp lý nghiêm trọng — vi phạm trực tiếp điều cấm mua, bán dữ liệu cá nhân tại Điều 7 khoản 6 Luật 91/2025/QH15, thiếu sự đồng ý theo Điều 15 k.2.b và Điều 9 k.2, đồng thời chưa xác định phân loại dữ liệu nhạy cảm theo Nghị định 356/2025/NĐ-CP. Hai tín hiệu này vượt thẩm quyền tầng owner và buộc phải leo thang lên tầng hội đồng dữ liệu (Chủ tịch hội đồng ký). Tín hiệu không có: không cần ngân sách mua sắm mới hay đổi ưu tiên chiến lược (chưa lên tầng ban chỉ đạo), không phát sinh tranh chấp giữa nhiều owner nội bộ.

## Điều kiện để mở lại hồ sơ

1. Trưởng Pháp chế phối hợp DPO đối chiếu Nghị định 356/2025/NĐ-CP và ban hành văn bản xác nhận chính thức (có hay không thuộc danh mục dữ liệu cá nhân nhạy cảm) đối với dữ liệu lịch sử chuyến đi sân bay (tần suất ≥2 lần/tháng, ngày đón); gửi Văn phòng governance trước 2027-02-01.
2. Trưởng khối Marketing đề xuất lại mô hình hợp tác không có giao dịch mua, bán dữ liệu theo đầu bản ghi (ví dụ: người dùng tự đăng ký trực tiếp với đối tác trong ứng dụng, hoặc thiết lập quan hệ Bên kiểm soát – Bên xử lý thông qua hợp đồng theo Điều 2 khoản 7 và khoản 8 Luật 91/2025/QH15 không thu tiền theo danh sách), kèm cơ chế xin sự đồng ý riêng biệt đáp ứng Điều 9 k.2 và Điều 15 k.2.b; hồ sơ phải có văn bản xác nhận đạt 100% yêu cầu pháp lý từ DPO và Trưởng Pháp chế trước 2027-02-15.
3. DPO lập dự thảo hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (theo Điều 21 khoản 1 Luật 91/2025/QH15) và Trưởng Data Engineering nộp tài liệu kỹ thuật kiểm soát truyền nhận tối thiểu dữ liệu cho mô hình hợp tác mới; gửi Văn phòng governance trước 2027-02-22 (tối thiểu 7 ngày trước ngày xem lại 2027-03-01).

## Bối cảnh

Trưởng khối Marketing đề xuất qua hồ sơ MKT-07 Phần B để lấy khoản trả 15.000 đồng/khách từ đối tác bảo hiểm bù chi phí khuyến mãi. DPO chỉ ra Điều 7 khoản 6 Luật 91/2025/QH15 cấm mua, bán dữ liệu cá nhân (chế tài phạt tối đa 10 lần khoản thu theo Điều 8 k.3), Điều 15 k.2.b yêu cầu sự đồng ý khi cung cấp cho bên ngoài và chưa xác định dữ liệu chuyến đi sân bay có thuộc dữ liệu nhạy cảm theo Nghị định 356/2025/NĐ-CP không. Trưởng khối Vận hành từ chối gánh rủi ro pháp lý cho bảng dữ liệu chuyến đi; Steward và Data Engineering lưu ý rủi ro lộ thông tin khi xuất danh sách ra ngoài. Hội đồng thống nhất từ chối đề xuất hiện tại; Marketing chỉ được mở lại hồ sơ theo mô hình hợp tác hợp pháp khác sau khi đáp ứng đủ ba điều kiện trên.
