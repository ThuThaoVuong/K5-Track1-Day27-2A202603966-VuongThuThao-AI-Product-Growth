# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply – AI Meeting Notes
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Weekly Retention · hiện 49% ở cohort 3 · XÁM (chưa có baseline ngưỡng đã xác lập)

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Activation Rate | 4.080 / 12.000 = 34% | Chưa có mốc | Khối 2: 4.080 người hoàn thành biên bản ngày đầu | L2, O1 | XÁM |
| BÁO SỚM | L2 | Weekly Retention | Cohort 3 W1 = 49% | Chưa có mốc | Khối 2: bảng retention theo cohort | O1, G1 | XÁM |
| VẬN HÀNH | O1 | Trial-to-Paid Conversion | 5,1% | Chưa có mốc | Khối 2: tỷ lệ dùng thử chuyển sang trả tiền | G1, G2 | XÁM |
| VẬN HÀNH | O2 | Average AI Cost per Paying User | 28.000đ | Xanh ≤ 29.000đ; Vàng > 29.000đ đến 35.000đ; Đỏ > 35.000đ | Khối 1: 28.000đ/người/tháng | G2, G1 | XANH |
| VẬN HÀNH | O3 | Heavy User AI Cost | 85.000đ | Xanh ≤ 59.400đ; Vàng > 59.400đ đến 69.300đ; Đỏ > 69.300đ | Khối 1: 85.000đ/người/tháng | G2, G1 | ĐỎ |
| VẬN HÀNH | O4 | Free User AI Cost | 2.500đ | Xanh ≤ 2.500đ; Vàng > 2.500đ đến 3.000đ; Đỏ > 3.000đ | Khối 1: 2.500đ/người/tháng | G2 | XANH |
| KẾT QUẢ | G1 | CAC Payback Period | 420.000 / (99.000 - 28.000) ≈ 5,92 tháng | Xanh ≤ 6 tháng; Vàng > 6 đến 8 tháng; Đỏ > 8 tháng | TỰ TÍNH: CAC và phần đóng góp từ Khối 1 | | XANH |
| KẾT QUẢ | G2 | Monthly Contribution per Paying User | 99.000 - 28.000 = 71.000đ | Xanh ≥ 70.000đ; Vàng từ 52.500đ đến dưới 70.000đ; Đỏ < 52.500đ | TỰ TÍNH: giá và chi phí AI từ Khối 1 | | XANH |

## 5 luật (⏹ = luật ngừng)

1. NẾU O3 > 69.300đ trong một kỳ báo cáo tháng và mẫu ≥ 61 người THÌ giới hạn mức sử dụng AI của nhóm chi phí cao ⏹ KHÔNG THÌ không mở rộng quảng cáo để thu hút thêm người dùng nặng.

2. NẾU O2 > 35.000đ trong hai tháng liên tiếp THÌ tạm dừng mở rộng quảng cáo và tối ưu chi phí AI ⏹ KHÔNG THÌ không tăng ngân sách quảng cáo khi chi phí phục vụ vượt ngưỡng đỏ.

3. NẾU O4 > 3.000đ trong hai tháng liên tiếp THÌ giới hạn lượt xử lý AI miễn phí KHÔNG THÌ không mở rộng quyền sử dụng miễn phí khi chi phí chưa được kiểm soát.

4. NẾU G1 > 8 tháng trong hai kỳ đánh giá liên tiếp THÌ dừng các chiến dịch quảng cáo có CAC cao ⏹ KHÔNG THÌ không tăng ngân sách chỉ dựa trên lượt đăng ký.

5. NẾU G2 < 52.500đ trong hai tháng liên tiếp THÌ phân nhóm người dùng và điều chỉnh giới hạn sử dụng AI KHÔNG THÌ không giảm giá thuê bao đại trà để bù đắp phần đóng góp đang giảm.

- GUARDRAIL: Khi đẩy Activation Rate hoặc Trial-to-Paid Conversion, O2 không được vượt 29.000đ/người trả phí/tháng. Khi giảm chi phí O3, L2 không được suy giảm do giới hạn sử dụng quá mức.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 – O3 hiện là 85.000đ, cao hơn ngưỡng đỏ 69.300đ. Nhóm mẫu ước tính 61 người (10% của 610 người trả phí cuối tháng), nên đủ điều kiện kích hoạt luật trong kỳ báo cáo này.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 – Weekly Retention | Hoàn thành báo cáo W1 cho ít nhất 2 cohort, event coverage ≥ 95% | Báo cáo cohort retention và log sự kiện analytics | FIX: hoàn thiện tracking và đo lại hai cohort; không đặt mục tiêu doanh thu |
| Ngày 60 | O3 – Heavy User AI Cost | ≤ 69.300đ/người/tháng | Báo cáo phân bổ chi phí AI theo nhóm 10% người trả phí sử dụng nhiều nhất | PIVOT: chuyển sang giới hạn sử dụng và cơ cấu gói dịch vụ phù hợp |
| Ngày 90 | G1 – CAC Payback Period | ≤ 6 tháng | Báo cáo CAC theo kênh và phần đóng góp theo cohort | KILL: dừng các kênh thu hút không đạt khả năng hoàn vốn sau khi đã sử dụng FIX ở giai đoạn trước |

- KILL CRITERIA: Đến ngày 14/03/2027, nếu CAC Payback Period vẫn > 8 tháng trong hai kỳ đánh giá liên tiếp dù đã tối ưu chi phí AI và dừng các kênh CAC cao, Keeply sẽ dừng mở rộng mô hình thu hút khách hàng trả phí hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Activation Rate | Thiết lập event đăng ký và hoàn thành biên bản đầu tiên trong 24 giờ, phân chia cohort | 28/12/2026 |
| L2 · Weekly Retention | Theo dõi event hoàn thành biên bản theo tuần và cohort đăng ký | 28/12/2026 |
| O1 · Trial-to-Paid Conversion | Kết nối dữ liệu kết thúc dùng thử với giao dịch thanh toán thành công | 28/12/2026 |