# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ SổSạch với 12 văn phòng trong 3 tháng, giá 1,99 triệu đồng/tháng gồm 1.000 hóa đơn và 2.200 đồng cho mỗi hóa đơn vượt hạn mức, vì cơ sở NPV dương 935 triệu nhưng kịch bản xấu hết tiền ở tháng 7.

Chỉ mở rộng khi doanh thu bình quân vượt 3,714 triệu đồng/văn phòng/tháng và có số đo về tỷ lệ rời bỏ. Văn phòng lớn trả 8,59 triệu/tháng, cao hơn lương một nhân viên nhập liệu giả định; cần hỏi khách liệu khối lượng 4.000 hóa đơn có thay được hơn một người.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

Chi phí gọi AI khoảng 254 đồng/hóa đơn, nhỉnh hơn chi phí người kiểm tra 250 đồng/hóa đơn. Hai khoản gần bằng nhau, nên không thể chỉ nhìn giá token khi định giá.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704,37 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,77% | Sheet 4, C7 |
| LTV ÷ CAC | 10,11 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,61 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,30 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,00 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,46 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,50 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Doanh thu bình quân giảm 20% làm NPV giảm 2.901 triệu đồng xuống âm 1.965 triệu. Chỉ 30% khách dùng nhiều đóng góp 64,9% doanh thu; nếu họ bỏ đi và được thay bằng khách thường, NPV còn âm 3.827 triệu. Kế toán và trưởng kinh doanh đối chiếu doanh thu từng văn phòng hằng tuần.

NẾU doanh thu bình quân dưới 3,714 triệu đồng/văn phòng/tháng TRONG 2 tháng liên tiếp trên ít nhất 12 văn phòng, THÌ dừng mở rộng và thiết kế lại gói giá trong 2 tuần. KHÔNG THÌ không giảm phí vượt hạn mức dưới giá sàn 2.113 đồng/hóa đơn.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
