---
trigger: always_on
---

# Quy ước kiểm thử & TDD cho nhóm đặt phòng

1. **Đỏ trước, Xanh sau (và dừng sau bước đỏ):** Khi thêm tính năng hoặc quy tắc nghiệp vụ mới, viết test thất bại trước, chạy `npm test` để xác nhận bước đỏ, rồi **dừng lại báo tên test và lỗi**; chỉ viết code triển khai khi người giao xác nhận tiếp tục.
2. **Không sửa/xóa test để ép xanh:** Khi `npm test` đang đỏ, tuyệt đối không sửa, xóa hay `.skip` test hiện có để làm bộ test xanh. Nếu phát hiện hai test mâu thuẫn hoặc nghi ngờ test sai spec, phải dừng lại và hỏi người giao.
3. **Chạy đủ `npm test` trước khi báo xong:** Sau khi sửa code, chạy toàn bộ `npm test` và trích nguyên văn dòng tổng kết (`tests`, `pass`, `fail`).
4. **Giữ đúng phạm vi & dữ liệu sạch:** Chỉ sửa các tệp liên quan trực tiếp đến yêu cầu; không chép dữ liệu giả từ mockup, không tạo/commit `.env` hay `node_modules`.
5. **Khi nào không cần TDD:** Không cần làm chu trình Đỏ–Xanh khi chỉ sửa tài liệu (`.md`), chỉnh CSS/bố cục không đổi logic, hoặc cập nhật tệp cấu hình không ảnh hưởng hành vi.
