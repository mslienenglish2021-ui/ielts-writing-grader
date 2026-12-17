# IELTS Writing Grader — Claude Skill

Skill cho Claude để chấm và chữa bài IELTS Writing Task 1 (Academic / General Training) và Task 2, dựa trên IELTS Writing Band Descriptors công khai (cập nhật tháng 5/2023, ielts.org).

## Skill làm gì

- Chấm 4 tiêu chí (TA/TR, CC, LR, GRA), tính band từng task và band Writing (Task 2 nhân đôi).
- Áp các lỗi "chặn trần" trước khi chấm: thiếu overview, đứng giữa không rõ lập trường, lạc đề, không chia đoạn, sai số liệu.
- Chữa bài tại chỗ với 3 loại đánh dấu: **Lỗi cần sửa**, **Nên nâng cấp**, **Dùng tốt (giữ lại)**, kèm nhãn lỗi `[Art] [Pl] [WF] [Prep] [SV] [Coll] [WW] [Data]`…
- Nhận xét ý tưởng như giáo viên ghi lề: lặp ý thay vì phát triển ý, ý chung chung, thông tin không liên quan.
- Đối chiếu từng dòng descriptor để chỉ ra chính xác cái gì đang kéo điểm.
- Lộ trình "Để lên band X" cho từng tiêu chí, đoạn viết lại mẫu giữ ý của học sinh, và vòng chấm lại bản sửa.

Phản hồi bằng tiếng Việt; câu sửa và ví dụ giữ tiếng Anh.

## Cài đặt

**Claude (claude.ai / app):** bấm **Code → Download ZIP** trên trang repo này, rồi tải file zip đó lên trong phần Skills của Claude (nếu tổ chức của bạn cho phép).

**Claude Code:** clone repo vào `~/.claude/skills/ielts-writing-grader/`.

## Cách dùng

Gõ `/ielts-writing-grader`, dán đề bài (Task 1 Academic: kèm ảnh biểu đồ) và bài làm. Có thể thêm band mục tiêu, ví dụ "mục tiêu 7.0".

## Lưu ý

Điểm chỉ là ước lượng tham khảo, không thay thế giám khảo IELTS chính thức. Nội dung descriptors trong skill được diễn giải tóm tắt; bản gốc xem tại ielts.org.
