# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). Commit và push file này TRƯỚC khi mở Khối 2.

Các ngưỡng được xây dựng từ kinh tế đơn vị của Keeply trong Khối 1. Không sử dụng benchmark ngành khi chưa có dữ liệu xác thực từ deck Day 27.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Activation Rate | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: đo 2 cohort từ 14/12/2026, dự kiến có baseline ngày 28/12/2026 | Cần xác định tỷ lệ kích hoạt tự nhiên qua hai cohort trước khi đặt ngưỡng, tránh đặt mục tiêu cảm tính. |
| L2 | Weekly Retention | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: đo 2 cohort từ 14/12/2026, dự kiến có baseline ngày 28/12/2026 | Retention phụ thuộc nhịp sử dụng thực tế; cần quan sát hai cohort để phân biệt suy giảm nhất thời và xu hướng rời bỏ. |
| O1 | Trial-to-Paid Conversion | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: đo 2 cohort từ 14/12/2026, dự kiến có baseline ngày 28/12/2026 | Cần dữ liệu thanh toán thành công và số người kết thúc dùng thử đủ điều kiện để thiết lập baseline. |
| O2 | Average AI Cost per Paying User | ≤ 29.000đ | > 29.000đ đến 35.000đ | > 35.000đ | TỰ TÍNH: xem phép tính O2 | Mức 29.000đ bảo đảm thời gian hoàn vốn CAC không vượt 6 tháng. Vượt 35.000đ làm hiệu quả hoàn vốn suy giảm đáng kể. |
| O3 | Heavy User AI Cost | ≤ 59.400đ | > 59.400đ đến 69.300đ | > 69.300đ | TỰ TÍNH: xem phép tính O3 | Mức 59.400đ giữ phần đóng góp ít nhất 40% giá gói; mức 69.300đ tương ứng phần đóng góp 30%, dưới mức này cần hành động mạnh. |
| O4 | Free User AI Cost | ≤ 2.500đ | > 2.500đ đến 3.000đ | > 3.000đ | TỰ TÍNH: xem phép tính O4 | 2.500đ là ngân sách AI mỗi người miễn phí trong Khối 1. Mức 3.000đ là giới hạn cảnh báo khi chi phí vượt ngân sách 20%. |
| G1 | CAC Payback Period | ≤ 6 tháng | > 6 đến 8 tháng | > 8 tháng | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty là hoàn vốn CAC trong tối đa 6 tháng. Trên 8 tháng là mức rủi ro vì vốn bị thu hồi chậm hơn đáng kể so với mục tiêu. |
| G2 | Monthly Contribution per Paying User | ≥ 70.000đ | Từ 52.500đ đến dưới 70.000đ | < 52.500đ | TỰ TÍNH: xem phép tính G2 | 70.000đ giúp hoàn vốn CAC trong tối đa 6 tháng; 52.500đ tương ứng thời gian hoàn vốn 8 tháng. |

## Phép tính TỰ TÍNH

### O2

- Giá gói tháng = 99.000đ.
- CAC = 420.000đ.
- Mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Phần đóng góp tối thiểu mỗi tháng = 420.000đ / 6 = 70.000đ.
- Chi phí AI tối đa = 99.000đ - 70.000đ = 29.000đ.
- Ngưỡng xanh: chi phí AI ≤ 29.000đ.
- Ngưỡng vàng: 29.000đ < chi phí AI ≤ 35.000đ.
- Ngưỡng đỏ: chi phí AI > 35.000đ.

### O3

- Giá gói tháng = 99.000đ.
- Mức đóng góp tối thiểu để giữ biên đóng góp 40% = 99.000đ × 40% = 39.600đ.
- Chi phí AI tối đa = 99.000đ - 39.600đ = 59.400đ.
- Mức đóng góp tối thiểu ở ngưỡng cảnh báo 30% = 99.000đ × 30% = 29.700đ.
- Chi phí AI tương ứng = 99.000đ - 29.700đ = 69.300đ.
- Ngưỡng xanh: chi phí AI ≤ 59.400đ.
- Ngưỡng vàng: 59.400đ < chi phí AI ≤ 69.300đ.
- Ngưỡng đỏ: chi phí AI > 69.300đ.

### O4

- Chi phí AI mỗi người dùng miễn phí theo Khối 1 = 2.500đ/tháng.
- Mức cảnh báo = 2.500đ × 120% = 3.000đ/tháng.
- Ngưỡng xanh: chi phí AI ≤ 2.500đ.
- Ngưỡng vàng: 2.500đ < chi phí AI ≤ 3.000đ.
- Ngưỡng đỏ: chi phí AI > 3.000đ.

### G1

- CAC = 420.000đ.
- Giá thuê bao tháng = 99.000đ.
- Chi phí AI trung bình = 28.000đ.
- Phần đóng góp mỗi tháng = 99.000đ - 28.000đ = 71.000đ.
- Thời gian hoàn vốn = 420.000đ / 71.000đ ≈ 5,92 tháng.
- Mục tiêu công ty ≤ 6 tháng.
- Ngưỡng xanh: ≤ 6 tháng.
- Ngưỡng vàng: > 6 đến 8 tháng.
- Ngưỡng đỏ: > 8 tháng.

### G2

- Phần đóng góp trung bình = 99.000đ - 28.000đ = 71.000đ/tháng.
- Để hoàn vốn trong 6 tháng: 420.000đ / 6 = 70.000đ/tháng.
- Để hoàn vốn trong 8 tháng: 420.000đ / 8 = 52.500đ/tháng.
- Ngưỡng xanh: ≥ 70.000đ.
- Ngưỡng vàng: từ 52.500đ đến dưới 70.000đ.
- Ngưỡng đỏ: < 52.500đ.

## Ghi chú về giả định

Ngưỡng 40% và 30% của nhóm người dùng nặng là các mức biên đóng góp quản trị được lựa chọn để tạo vùng cảnh báo, không phải benchmark ngành hoặc mục tiêu đã được đề bài công bố.

Ngưỡng 20% của người dùng miễn phí là mức dung sai vận hành do người lập dashboard lựa chọn, không phải số liệu thực nghiệm.

Các chỉ số L1, L2 và O1 sẽ được xác lập baseline sau hai cohort đầu tiên. Không tự ý đổi thành màu xanh hoặc đỏ khi chưa có ngưỡng hợp lệ.