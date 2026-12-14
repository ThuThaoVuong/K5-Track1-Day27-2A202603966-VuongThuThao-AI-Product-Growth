# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md).

Sản phẩm: Keeply – AI Meeting Notes (B2C).

Các ngưỡng được xây dựng từ kinh tế đơn vị trong Khối 1 và số liệu quan sát ban đầu của Khối 2. Những mức do người lập dashboard lựa chọn được ghi rõ là ngưỡng quản trị, không phải benchmark ngành.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do |
|---|---|---|---|---|---|---|
| L1 | Activation Rate | ≥ 35% | Từ 30% đến dưới 35% | < 30% | TỰ TÍNH: xem phép tính L1 | Mức quan sát ban đầu là 34%; chọn 30% làm sàn cảnh báo, thấp hơn 4 điểm phần trăm. |
| L2 | Weekly Retention W1 | ≥ 55% | Từ 45% đến dưới 55% | < 45% | TỰ TÍNH: xem phép tính L2 | Mức quan sát ở cohort 3 là 49%; chọn 45% làm sàn cảnh báo, thấp hơn 4 điểm phần trăm. |
| O1 | Trial-to-Paid Conversion | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Cần theo dõi hai chu kỳ kết thúc dùng thử để xác định tỷ lệ chuyển đổi ổn định. |
| O2 | Average AI Cost per Paying User | ≤ 29.000đ | > 29.000đ đến 46.500đ | > 46.500đ | TỰ TÍNH: xem phép tính O2 | Mức 29.000đ bảo đảm hoàn vốn CAC trong 6 tháng; vượt 46.500đ khiến thời gian hoàn vốn vượt 8 tháng. |
| O3 | Heavy User AI Cost | ≤ 59.400đ | > 59.400đ đến 69.300đ | > 69.300đ | TỰ TÍNH: xem phép tính O3 | Ngưỡng xanh giữ phần đóng góp tối thiểu 40% giá gói; vượt 69.300đ làm phần đóng góp thấp hơn 30%. |
| O4 | Free User AI Cost | ≤ 2.500đ | > 2.500đ đến 3.000đ | > 3.000đ | TỰ TÍNH: xem phép tính O4 | Ngưỡng đỏ tương ứng chi phí vượt ngân sách hiện tại 20%, cần kiểm soát mức sử dụng miễn phí. |
| G1 | CAC Payback Period | ≤ 6 tháng | > 6 đến 8 tháng | > 8 tháng | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty là hoàn vốn trong 6 tháng; vượt 8 tháng cho thấy hiệu quả thu hút khách hàng suy giảm. |
| G2 | Monthly Contribution per Paying User | ≥ 70.000đ | Từ 52.500đ đến dưới 70.000đ | < 52.500đ | TỰ TÍNH: xem phép tính G2 | Mức 70.000đ đáp ứng hoàn vốn 6 tháng; dưới 52.500đ khiến thời gian hoàn vốn vượt 8 tháng. |


## Phép tính TỰ TÍNH

### L1
- Tỷ lệ Activation quan sát ban đầu: 34%.
- Chọn mức giảm cho phép trước khi cảnh báo: 4 điểm phần trăm (giả định quản trị).
- Ngưỡng đỏ: 34% - 4% = 30%.
- Ngưỡng xanh: từ 35% trở lên.
- Ngưỡng vàng: từ 30% đến dưới 35%.
- Ngưỡng đỏ: dưới 30%.

### L2
- W1 Retention quan sát ở cohort 3: 49%.
- Chọn mức giảm cho phép trước khi cảnh báo: 4 điểm phần trăm (giả định quản trị).
- Ngưỡng đỏ: 49% - 4% = 45%.
- Ngưỡng xanh: từ 55% trở lên.
- Ngưỡng vàng: từ 45% đến dưới 55%.
- Ngưỡng đỏ: dưới 45%.

### O2
- Giá gói thuê bao tháng: 99.000đ.
- CAC: 420.000đ.
- Để hoàn vốn trong 6 tháng, phần đóng góp tối thiểu mỗi tháng là: 420.000đ / 6 = 70.000đ.
- Chi phí AI tối đa để đạt mục tiêu trên: 99.000đ - 70.000đ = 29.000đ.
- Để hoàn vốn trong 8 tháng, phần đóng góp mỗi tháng là: 420.000đ / 8 = 52.500đ.
- Chi phí AI tương ứng: 99.000đ - 52.500đ = 46.500đ.
- Vì vậy, ngưỡng xanh là ≤ 29.000đ; vàng là > 29.000đ đến 46.500đ; đỏ là > 46.500đ.

### O3
- Giá gói thuê bao tháng: 99.000đ.
- Chọn mức đóng góp tối thiểu 40% giá gói cho vùng xanh (giả định quản trị): 99.000đ × 40% = 39.600đ.
- Chi phí AI tối đa ở vùng xanh: 99.000đ - 39.600đ = 59.400đ.
- Chọn mức đóng góp tối thiểu 30% giá gói cho vùng vàng (giả định quản trị): 99.000đ × 30% = 29.700đ.
- Chi phí AI tương ứng: 99.000đ - 29.700đ = 69.300đ.
- Vì vậy, ngưỡng xanh là ≤ 59.400đ; vàng là > 59.400đ đến 69.300đ; đỏ là > 69.300đ.

### O4
- Chi phí AI trung bình hiện tại của một người dùng miễn phí: 2.500đ/tháng.
- Chọn biên độ tăng chi phí cho phép 20% (giả định quản trị).
- Ngưỡng đỏ: 2.500đ × 120% = 3.000đ/tháng.
- Vì vậy, ngưỡng xanh là ≤ 2.500đ; vàng là > 2.500đ đến 3.000đ; đỏ là > 3.000đ.

### G1
- CAC: 420.000đ.
- Giá thuê bao tháng: 99.000đ.
- Chi phí AI trung bình mỗi người trả phí: 28.000đ/tháng.
- Phần đóng góp mỗi tháng: 99.000đ - 28.000đ = 71.000đ.
- Thời gian hoàn vốn CAC: 420.000đ / 71.000đ ≈ 5,92 tháng.
- Mục tiêu hoàn vốn của công ty là không quá 6 tháng; vùng vàng là trên 6 đến 8 tháng; vùng đỏ là trên 8 tháng.

### G2
- Giá thuê bao tháng: 99.000đ.
- Chi phí AI trung bình mỗi người trả phí: 28.000đ.
- Phần đóng góp hiện tại: 99.000đ - 28.000đ = 71.000đ.
- Phần đóng góp tối thiểu để hoàn vốn trong 6 tháng: 420.000đ / 6 = 70.000đ.
- Phần đóng góp tương ứng với thời gian hoàn vốn 8 tháng: 420.000đ / 8 = 52.500đ.
- Vì vậy, ngưỡng xanh là ≥ 70.000đ; vàng là từ 52.500đ đến dưới 70.000đ; đỏ là dưới 52.500đ.

## Ghi chú

- L1 và L2 sử dụng mức quan sát ban đầu để đặt sàn cảnh báo vận hành, không phải benchmark ngành.
- O3 sử dụng mức biên đóng góp 40% và 30% làm giả định quản trị.
- O4 sử dụng mức dung sai chi phí 20% làm giả định quản trị.
- O1 cần tiếp tục thu thập dữ liệu trong 2 chu kỳ trước khi xác lập ba mức đèn.
- Phần đóng góp chỉ trừ chi phí AI, chưa phải lợi nhuận ròng.