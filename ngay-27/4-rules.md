# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md).

Năm luật dưới đây ưu tiên hai chỉ số báo sớm của Keeply là Activation Rate (L1) và Weekly Retention (L2), tiếp theo là chi phí AI và hiệu quả thu hút khách hàng.

## Luật 1 · L1 ⏹
- NẾU: Activation Rate < 30%.
- TRONG: 2 cohort đăng ký mới liên tiếp.
- VÀ: Mỗi cohort có ít nhất 100 tài khoản đăng ký hợp lệ.
- THÌ: Dừng mở rộng ngân sách quảng cáo trả phí, kiểm tra luồng đăng ký, hướng dẫn sử dụng lần đầu và quy trình tạo biên bản để khắc phục điểm khiến người dùng không hoàn thành biên bản đầu tiên.
- KHÔNG THÌ: Không tiếp tục đổ thêm ngân sách quảng cáo để tăng lượt đăng ký khi người dùng mới chưa kích hoạt được sản phẩm.

## Luật 2 · L2 ⏹
- NẾU: Weekly Retention W1 < 45%.
- TRONG: 2 cohort liên tiếp.
- VÀ: Mỗi cohort có ít nhất 100 người dùng đã đăng ký.
- THÌ: Tạm dừng mở rộng chiến dịch thu hút người dùng mới, triển khai email nhắc sử dụng và cải thiện trải nghiệm tạo biên bản để tăng khả năng quay lại sử dụng.
- KHÔNG THÌ: Không dùng khuyến mãi hoặc giảm giá đại trà để che lấp tình trạng người dùng không quay lại sử dụng sản phẩm.

## Luật 3 · O3
- NẾU: Heavy User AI Cost > 69.300đ/người/tháng.
- TRONG: 1 kỳ báo cáo tháng.
- VÀ: Nhóm phân tích có ít nhất 61 người trả phí.
- THÌ: Giới hạn mức sử dụng AI của nhóm người dùng có chi phí cao, tách các tác vụ tiêu tốn nhiều tài nguyên và thiết lập giới hạn sử dụng phù hợp với gói thuê bao.
- KHÔNG THÌ: Không mở rộng không giới hạn lượt sử dụng AI cho nhóm người dùng có mức tiêu thụ tài nguyên cao.

## Luật 4 · O2 ⏹
- NẾU: Average AI Cost per Paying User > 35.000đ/người/tháng.
- TRONG: 2 kỳ báo cáo tháng liên tiếp.
- VÀ: Dữ liệu chi phí được tổng hợp từ toàn bộ người dùng trả phí có phát sinh sử dụng trong kỳ.
- THÌ: Đóng băng việc tăng ngân sách quảng cáo trả phí, phân tích chi phí theo từng loại tác vụ AI và tối ưu quy trình xử lý trước khi tiếp tục mở rộng.
- KHÔNG THÌ: Không tăng ngân sách marketing để bù đắp tăng trưởng khi chi phí phục vụ mỗi người trả phí đang vượt ngưỡng đỏ.

## Luật 5 · G1
- NẾU: CAC Payback Period > 8 tháng.
- TRONG: 2 kỳ đánh giá tháng liên tiếp.
- VÀ: CAC và phần đóng góp được tính trên cùng một cohort khách hàng.
- THÌ: Cắt ngân sách các kênh quảng cáo có CAC cao, chuyển ngân sách sang các kênh có khả năng thu hút người dùng trả phí với thời gian hoàn vốn ngắn hơn.
- KHÔNG THÌ: Không tiếp tục mở rộng các chiến dịch chỉ dựa trên số lượt đăng ký mà không kiểm tra khả năng hoàn vốn.

## Guardrail

Khi cải thiện Activation Rate (L1), chi phí AI trung bình mỗi người trả phí (O2) không được vượt 29.000đ/người/tháng. Nếu tỷ lệ kích hoạt tăng nhưng chi phí AI vượt ngưỡng này, thay đổi đó không được coi là tăng trưởng bền vững.

Khi cải thiện Weekly Retention (L2), chi phí AI của nhóm 10% người trả phí sử dụng nhiều nhất (O3) không được vượt 69.300đ/người/tháng. Việc tăng tỷ lệ quay lại không được đánh đổi bằng mức tiêu thụ AI gây mất cân đối kinh tế đơn vị.

## Thứ tự ưu tiên xử lý

1. Luật 1 – L1: Khắc phục vấn đề người dùng mới không hoàn thành biên bản đầu tiên.
2. Luật 2 – L2: Khắc phục vấn đề người dùng không quay lại sử dụng.
3. Luật 3 – O3: Kiểm soát chi phí AI của nhóm người dùng sử dụng nhiều.
4. Luật 4 – O2: Kiểm soát chi phí AI trung bình của người trả phí.
5. Luật 5 – G1: Kiểm soát hiệu quả thu hút khách hàng và thời gian hoàn vốn CAC.