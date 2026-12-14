# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo thực tế hôm nay, không theo kế hoạch tương lai.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự đăng ký và thanh toán gói thuê bao hằng tháng của Keeply với giá 99.000đ/tháng.

- Ai dùng: Chính cá nhân đăng ký tài khoản sử dụng ứng dụng AI để ghi âm cuộc họp và tạo biên bản. Người trả tiền và người sử dụng là cùng một người.

- Chạm người dùng cuối: Không có bên trung gian. Keeply tiếp cận trực tiếp người dùng thông qua ứng dụng di động/web, tài khoản đăng ký và hệ thống thanh toán.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply hoạt động theo mô hình B2C vì cá nhân trực tiếp đăng ký, sử dụng và thanh toán dịch vụ AI ghi biên bản cuộc họp, không thông qua doanh nghiệp hoặc đối tác trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Activation Rate – tỷ lệ hoàn thành biên bản đầu tiên | Chưa đo được, làm được trong 2 tuần | Cần ghi nhận sự kiện đăng ký và hoàn thành biên bản đầu tiên trong 24 giờ trên hệ thống analytics. |
| Weekly Retention – tỷ lệ giữ chân theo tuần | Chưa đo được, làm được trong 2 tuần | Cần theo dõi cohort đăng ký và sự kiện hoàn thành ít nhất một biên bản mỗi tuần. |
| Trial-to-Paid Conversion – tỷ lệ chuyển từ dùng thử sang trả phí | Chưa đo được, làm được trong 2 tuần | Cần kết nối dữ liệu dùng thử với trạng thái thanh toán thành công từ cổng thanh toán. |
| Average AI Cost per Paying User – chi phí AI trung bình mỗi người trả phí | Đo được hôm nay | Khối 1: 28.000đ/người/tháng. |
| Heavy User AI Cost – chi phí AI của nhóm 10% người trả phí dùng nhiều nhất | Đo được hôm nay | Khối 1: 85.000đ/người/tháng. |
| Free User AI Cost – chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/người/tháng. |
| CAC Payback Period – thời gian hoàn vốn chi phí thu hút khách hàng | Đo được hôm nay | Khối 1: CAC 420.000đ, giá 99.000đ và chi phí AI trung bình 28.000đ/người/tháng. Có thể tính từ phần đóng góp trước các chi phí khác. |
| Monthly Contribution per Paying User – phần đóng góp mỗi người trả phí | Đo được hôm nay | Khối 1: giá gói tháng trừ chi phí AI trung bình = 71.000đ/người/tháng. |

## Nhận định mô hình

Keeply cần ưu tiên khả năng giữ chân người dùng thay vì chỉ tập trung tăng số lượt đăng ký mới. Với sản phẩm ghi biên bản họp, người dùng cần tiếp tục có nhu cầu sử dụng sau lần trải nghiệm đầu tiên.

Bên cạnh đó, chi phí AI phải được theo dõi riêng cho nhóm người dùng có tần suất sử dụng cao. Nếu nhóm này tăng nhanh, doanh thu thuê bao có thể không đủ bù đắp chi phí xử lý AI.

Vì vậy, dashboard cần kết hợp chỉ số báo sớm về kích hoạt và giữ chân, chỉ số vận hành về chi phí AI và chỉ số kết quả về hiệu quả kinh tế của khách hàng.