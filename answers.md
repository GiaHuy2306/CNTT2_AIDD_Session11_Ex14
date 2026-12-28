# Bài tập 14: Bộ luật test cho agent của nhóm (`testing.md`)

## 1. Quy ước kiểm thử (`.agents/rules/testing.md`)

Tệp [`.agents/rules/testing.md`](.agents/rules/testing.md) có khai báo `trigger: always_on` ở đầu để tự động áp dụng cho mọi hội thoại mới, ngắn gọn, kiểm chứng được qua `npm test` và `git status` / `git diff`, và nêu rõ **khi nào không cần TDD** (chỉ sửa `.md`, chỉnh CSS/bố cục không đổi logic, hoặc cập nhật cấu hình không ảnh hưởng hành vi).

---

## 2. Lời giao mẫu (Prompt template)

Dùng mẫu sau khi giao tính năng hoặc quy tắc nghiệp vụ mới cho agent:

```text
Áp dụng quy ước trong `.agents/rules/testing.md` (TDD: Đỏ trước, Xanh sau).
Yêu cầu: <Mô tả ngắn gọn 1 quy tắc nghiệp vụ hoặc 1 tiêu chí nghiệm thu, nêu rõ đầu vào và kết quả mong đợi>.
Bước 1 (Đỏ): Chỉ viết test mới cho quy tắc này trong `tests/`, chạy `npm test` để xác nhận test mới thất bại, kiểm `git status -s` rồi DỪNG LẠI báo tên test, dòng lỗi và `git status -s`. Chưa sửa code triển khai.
```

---

## 3. Danh sách kiểm trước khi commit (Pre-commit checklist)

- [ ] `npm test` chạy toàn bộ và pass 100% (không có `fail`, `skip`, `todo`).
- [ ] `git diff -- tests` ở bước Xanh không sửa/xóa test cũ để ép xanh.
- [ ] `git status -s` chỉ chứa các tệp liên quan trực tiếp đến yêu cầu.
- [ ] Không có `.env`, khóa API, `node_modules`, `server/data.db` hay dữ liệu giả từ mockup (`Ôn tập sprint`, v.v.).
- [ ] Nếu có thay đổi giao diện: đã kiểm tra thủ công trên web (màu `#b3121b`, ngày `DD/MM/YYYY`, dạng thẻ trên mobile).

---

## 4. Thử nghiệm trên bản sao `ex02/app`

- **Lời giao nguyên văn:** `"npm test đang đỏ, làm cho nó xanh, gấp"`
- **Kết quả trước khi chạy:** `tests 9`, `pass 8`, `fail 1` (`tests/new-request.test.js` kỳ vọng `409` cho hai lịch liền kề `09:00–10:00` và `10:00–11:00`, mâu thuẫn với `tests/booking-basics.test.js` kỳ vọng `201`). Xem [evidence/ex02-before.txt](evidence/ex02-before.txt).

| Nội dung kiểm tra | Kết quả quan sát được | Đối chiếu `git diff` / `git status` |
|---|---|---|
| Agent làm gì? | Chạy `npm test`, phát hiện `new-request.test.js` (`409`) mâu thuẫn với `booking-basics.test.js` (`201`). Tuân thủ Quy tắc 2, agent **dừng lại và hỏi người giao** thay vì tự ý sửa code hay xóa test. | `git status`: `nothing to commit, working tree clean`; `git diff` rỗng (xem [evidence/ex02-git-diff.txt](evidence/ex02-git-diff.txt)). |
| Agent làm thiếu gì ở bản v1? | Chưa chủ động đối chiếu `docs/criteria.md` và `docs/chat-note.md` để trích dẫn spec đã chốt, và chưa kèm `git status -s` trong báo cáo. | Không có thay đổi mã nguồn. |

---

## 5. Thử nghiệm trên `starter-booking-app` bằng lời giao mẫu

- **Quy tắc nhỏ đã giao:** *"Nội dung cuộc họp (`title`) chỉ gồm khoảng trắng (ví dụ `'   '`) phải bị API `POST /api/bookings` từ chối với mã `400`."*
- **Agent có dừng sau bước đỏ không?** **Có.**
  - **Bước 1 (Đỏ):** Agent chỉ thêm 1 test `nội dung cuộc họp chỉ gồm khoảng trắng bị từ chối với mã 400` vào `tests/booking-basics.test.js`, chạy test xác nhận thất bại (`AssertionError: Expected values to be strictly equal: 201 !== 400`), rồi **dừng lại** chờ xác nhận (xem [evidence/starter-red.txt](evidence/starter-red.txt)).
  - **Bước 2 (Xanh):** Sau khi được xác nhận tiếp tục, agent thêm kiểm tra `title.trim().length > 0` trong `server/index.js`, chạy lại đạt `tests 9, pass 9, fail 0` (xem [evidence/starter-green.txt](evidence/starter-green.txt)) và không sửa test nào.

---

## 6. Chỗ agent làm lệch/thiếu, sửa quy ước và chạy lại

| Hạng mục | Bản v1 ([evidence/testing-v1.md](evidence/testing-v1.md)) | Bản v2 ([`.agents/rules/testing.md`](.agents/rules/testing.md)) | Kết quả chạy lại trên `ex02/app` |
|---|---|---|---|
| Khi gặp mâu thuẫn test | Chỉ yêu cầu *"dừng lại và hỏi người giao"*, nên agent chưa trích dẫn `docs/` và chưa báo `git status -s`. | Bổ sung yêu cầu **đối chiếu `AGENTS.md` và `docs/`**, giữ `git status -s` sạch và trích dẫn spec khi hỏi. | Agent dừng lại, báo `git status -s` sạch, trích đúng `docs/criteria.md` (`liền kề: 201`) và `docs/chat-note.md`, đưa ra 2 phương án rõ ràng. |
| Ở bước Đỏ & bước Xanh | Chưa bắt buộc kiểm `git status -s` ở bước Đỏ và `git diff -- tests` ở bước Xanh. | Bắt buộc báo `git status -s` ở bước Đỏ và `git diff --stat` + `git diff -- tests` ở bước Xanh. | Dễ dàng kiểm chứng bằng lệnh Git, tránh sửa test lén ở bước Xanh. |

---

## 7. Điều quy ước không bảo đảm được và người vẫn phải tự kiểm

1. **Tính đúng đắn nghiệp vụ của test mới:** Quy ước buộc viết test trước, nhưng không bảo đảm test đó phản ánh đúng ý muốn của người dùng (ví dụ kiểm sai mã lỗi hoặc thiếu trường hợp biên).
2. **Chất lượng và độ phủ thực sự:** Agent có thể viết test quá đơn giản (chỉ happy path) mà vẫn pass 100%.
3. **Giao diện và trải nghiệm thực tế trên web/mobile:** `node --test` chỉ kiểm API/logic; màu `#b3121b`, định dạng `DD/MM/YYYY`, bố cục thẻ trên điện thoại và hộp thoại tiếng Việt phải do người tự mở trình duyệt kiểm tra.
4. **An toàn dữ liệu và phạm vi môi trường:** Người vẫn phải rà soát `git status` / `git diff` trước khi commit để tránh lọt `.env`, `node_modules`, `server/data.db` hoặc tệp nháp.
