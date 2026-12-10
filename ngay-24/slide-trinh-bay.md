# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ trong 3 tháng trên 10 trung tâm (gồm ít nhất 3 trung tâm lớn chấm trên 1.500 bài/tháng), giá gói kết hợp 3.900.000 đồng/tháng (gồm 600 bài) cộng 5.500 đồng/bài vượt hạn mức, vì kịch bản cơ sở đạt NPV +3.513,1 triệu đồng nhưng kịch bản xấu lỗ -3.233,8 triệu và 55,1% doanh thu phụ thuộc vào nhóm trung tâm lớn.

- **Vì sao dùng mô hình đắt (Claude Sonnet 5.5) vẫn lãi cao:** Chi phí mỗi bài là 1.619 đồng (769 đồng gọi AI + 600 đồng giáo viên kiểm tra + 250 đồng hạ tầng/đánh giá/khác), thấp hơn nhiều mức thu bình quân 6.513 đồng/bài, giúp biên gộp trước chia đạt 75,1% và sau chia đối tác 20% còn 55,1% (mức ổn > 50%; trần chia tối đa 39,3%).
- **Ba phép thử giá:** Gói không giới hạn 3.900.000 đồng lỗ -3,8% trên trung tâm lớn; gói kết hợp giúp trung tâm lớn trả 14.350.000 đồng/tháng (57,4% chi phí giáo viên 25 triệu, đúng vùng neo 50–70%) và tỷ lệ AI/doanh thu chỉ 28,2% (< 0,3).

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.233,8 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 17 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất:** **Doanh thu bình quân giảm** (sheet 5, B66) — khi giảm 20%, NPV 24 tháng giảm 2.906,2 triệu đồng (còn 606,9 triệu). Đặc biệt, nếu các trung tâm lớn bỏ đi và thay bằng khách thường, NPV giảm 3.570,9 triệu xuống **-57,7 triệu đồng** (lỗ).
- **Lý do dễ xảy ra:** 55,1% doanh thu tập trung ở 25% trung tâm lớn; đồng thời phụ thuộc đối tác phân phối (nếu đối tác đòi chia trên trần 39,3% thì dự án âm NPV).
- **Luật xử lý:** **NẾU** doanh thu bình quân thuần dưới 3.950.400 đồng/trung tâm/tháng hoặc tỷ lệ chia đối tác vượt 39,3% **TRONG** 2 tháng liên tiếp trên ít nhất 10 trung tâm **THÌ** dừng mở rộng qua kênh đối tác hiện tại, đàm phán lại hoa hồng hoặc chuyển sang bán trực tiếp cho chuỗi trung tâm lớn. **KHÔNG THÌ** không hạ giá gói cố định và không bán gói không giới hạn.
- **Ngưỡng cảnh báo theo dõi hằng tuần (phụ trách tài chính & sản phẩm):** doanh thu thuần < 3.950.400 đồng/tháng, biên gộp < 44,7%, CAC > 16.453.008 đồng, khách mới < 6 trung tâm/tháng, chi phí cố định > 330.340.409 đồng/tháng, tỷ lệ chia đối tác > 39,3%.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
