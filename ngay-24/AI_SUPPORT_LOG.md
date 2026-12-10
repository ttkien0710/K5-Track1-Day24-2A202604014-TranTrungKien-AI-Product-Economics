# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · Ba báo cáo tài chính (Trợ Lý Xanh) | Hỗ trợ rà soát phân loại 11 giao dịch theo nguyên tắc ghi nhận theo kỳ và kiểm tra cân đối giữa KQKD, Bảng cân đối kế toán và Lưu chuyển tiền tệ | Cung cấp thông tin bài làm, tự kiểm tra logic hạch toán và diễn giải câu hỏi 1–4 | Đối chiếu với toàn bộ ô tự kiểm cột G (`G23:G72`), xác nhận LNST 3 tháng `-174` triệu, tổng tài sản cân `1.341` triệu, tiền cuối kỳ khớp `921` triệu |
| NV1–NV3 · Nhập liệu và tính toán Đề bài 2 (ChấmNhanh) | Tổng hợp số liệu Đề bài 2 vào sheet 1–3, kiểm tra kết quả 3 phép thử giá, 3 kịch bản 24 tháng, bảng độ nhạy và mức cảnh báo hòa vốn | Chọn Đề bài 2 · ChấmNhanh, kiểm tra từng dòng nguồn và đơn vị nhập (đồng, %, triệu đồng ở bảng độ nhạy) | Chạy `tom_tat.py` đối chiếu toàn bộ số: chi phí mỗi việc `1.619 đ`, biên sau chia `55,1%`, LTV/CAC cơ sở `11,4`, xấu `2,9`, NPV cơ sở `3.513,1 triệu`, xấu `-3.233,8 triệu` |
| NV4–NV5 · 5 câu quyết định và 3 slide | Gợi ý cấu trúc diễn đạt theo tiêu chí RUBRIC 6a–6d, khuôn luật NẾU – TRONG – THÌ – KHÔNG THÌ và bảng Slide 2 | Chốt quyết định Thử nghiệm nhỏ 3 tháng (10 trung tâm), hiệu chỉnh cách diễn đạt và đối chiếu 3 câu hỏi riêng của Đề 2 | Chạy `kiem_nop_bai.py` kiểm tra toàn bộ lỗi hình thức, chỉnh lại số `1,9 tháng` và `5,3 trung tâm` để khớp chính xác với file Excel |
