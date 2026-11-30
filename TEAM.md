# TEAM · Track 5 · Day 01

- **Tên nhóm:** HD
- **Lớp** L3 - Track 5
- **Ca được giao:** Robodebt

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai trò đã thống nhất trong [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md) và ghi rõ phần việc mỗi người phụ trách.

| STT | Họ và tên | MSSV | Vai trò | Phần việc phụ trách |
|---:|---|---|---|---|
| 1 | Nguyễn Văn Hùng | 2A202603816 | Trưởng nhóm, Steward dữ liệu | Timeline, câu 1–5 và thẻ 1 của `REPORT.md`; `cam-ket-nhom.md`; cột doanh thu theo kênh của `ban-do-vai-tro.md` |
| 2 | Phạm Duy Đức | 2A202603611 | Quyền riêng tư, rủi ro AI, trình bày | Câu 6–7 và thẻ 2–3 của `REPORT.md`; cột dữ liệu chuyến đi của `ban-do-vai-tro.md`; trình bày |

## INDIVIDUAL

Mỗi thành viên sao chép mẫu dưới đây và điền phần của mình. Nêu một việc cụ thể bạn đã làm và một điều bạn học được từ ca của nhóm.

### NguyenVanHung-2A202603816

- **Phần tôi đã đóng góp:** Phụ trách dòng thời gian, câu 1–5 và Thẻ kiểm soát 1 trong `REPORT.md`. Hoàn thiện cột Bảng doanh thu theo kênh và bản cam kết nhóm.
- **Điều tôi học được:** Lỗi dữ liệu không chỉ nằm ở cách tính. Một phương pháp tạo ra quyết định ảnh hưởng đến người dân cần được kiểm tra cả tính hợp pháp, độ chính xác của dữ liệu và trách nhiệm phê duyệt trước khi vận hành.


### PhamDuyDuc-2A202603611

- **Phần tôi đã đóng góp**
1. Phân loại kiểu hỏng, dấu hiệu đo được và tách 3 loại chi phí kèm giả định ở REPORT.md.
2. Thiết kế Thẻ kiểm soát 2 & 3 (kèm ngưỡng, chức danh ký, cơ chế tự động, bằng chứng và so sánh chi phí–rủi ro) ở REPORT.md.
3. Lập cột Bảng dữ liệu chuyến đi và đối chiếu Luật Dữ liệu 60/2024, Luật BVDLCN 91/2025 ở ban-do-vai-tro.md.
- **Điều tôi học được**
1. Từ cảnh báo trên giấy đến kiểm soát thực thi: Chính sách dạng văn bản hay cảnh báo qua email/cuộc họp không tự chặn được sự cố vì dễ bị bỏ qua khi không gắn với quyền dừng. Một kiểm soát quản trị dữ liệu có hiệu lực phải chuyển quy tắc thành cổng chặn tự động trong hệ thống, đáp ứng đủ 4 tiêu chí: có ngưỡng/điều kiện kiểm tra được, gắn đúng một chức danh ký duyệt, chạy tự động thay vì dựa vào nhắc nhở thủ công, và để lại bằng chứng (log, bản ghi phê duyệt) để truy vết.
2. Kỷ luật bằng chứng và giả định khi ước lượng thiệt hại: Khi tách thiệt hại thành 3 loại (trực tiếp, làm lại, cơ hội bị lỡ) và cân nhắc kiểm soát có đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại), cần phân biệt rõ số liệu có nguồn với ước đoán. Mọi con số ước đoán phải đi kèm khoảng giá trị và giả định đầu vào minh bạch, đồng thời kiểm tra ranh giới giữa các khoản để không tính trùng cùng một thiệt hại.
3. Ranh giới giữa quản trị dữ liệu, vai trò kỹ thuật và quyền riêng tư: Tổ chức tạo lập và lưu giữ dữ liệu không đồng nghĩa được tùy ý khai thác hay chia sẻ dữ liệu có thông tin cá nhân: cần tách bạch vai trò quản trị nội bộ (Owner / Steward / Custodian / Consumer) với thuật ngữ pháp lý theo Luật Dữ liệu 60/2024 và Luật BVDLCN 91/2025 (trong đó người dùng là chủ thể dữ liệu, không phải vai trò quản trị). Bộ phận kỹ thuật (Custodian) chỉ thực thi vận hành (Management), còn quyền quyết định mục đích sử dụng và chia sẻ dữ liệu thuộc về quản trị (Governance) do một chức danh Owner phía nghiệp vụ phê duyệt và chịu trách nhiệm giải trình.
