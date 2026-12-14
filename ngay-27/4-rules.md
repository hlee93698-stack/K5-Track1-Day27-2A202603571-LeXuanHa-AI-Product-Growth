# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L2 ⏹
- NẾU: L2 (giữ chân tuần 4) của một đợt < mốc − 5 điểm % (mốc = trung bình W4 của 2 đợt đầu)
- TRONG: 1 đợt đã quan sát đủ 5 tuần W0–W4 (một đợt đã là 4 tuần dữ liệu của cùng một nhóm người, không phải một tuần lẻ)
- VÀ: đợt đó ≥ 1.000 người đăng ký (dưới mức này biên nhiễu > 4,4 điểm)
- THÌ: Dừng chiến dịch / kênh quảng cáo đã mang đợt đó về ngay thứ Hai (ngân sách kênh về 0), và gọi cho 10 người của đợt đã bỏ để hỏi họ cài app vì lời hứa nào trong quảng cáo.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo hay mở chiến dịch mới để bù số đăng ký; không đổi cách đếm đợt (ví dụ bỏ người đến từ quảng cáo ra khỏi mẫu số) để L2 trông đẹp hơn.

## Luật 2 · O2 ⏹
- NẾU: O2 (chi phí AI gộp mỗi người trả tiền) > 29.000đ/tháng
- TRONG: 2 tuần đo liên tiếp (O2 đã là số cuốn chiếu 4 tuần)
- VÀ: có ≥ 300 người trả tiền cuối kỳ (mẫu số đủ lớn để một vài tài khoản lạ không làm méo số)
- THÌ: Cắt chi phí người miễn phí trong tuần sau: dừng xử lý AI cho tài khoản miễn phí không ghi biên bản nào trong 30 ngày, và giới hạn bản ghi miễn phí ở 30 phút mỗi cuộc họp (vẫn giữ 3 cuộc/tháng).
- KHÔNG THÌ: Không tăng giá gói 99.000đ giữa kỳ để bù chi phí; không âm thầm đổi sang mô hình AI rẻ hơn cho người trả tiền khi chưa đo chất lượng biên bản (xem guardrail).

## Luật 3 · L3
- NẾU: L3 (chi phí AI nhóm 10% người trả tiền dùng nặng nhất) > 95.000đ/người/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 30 người
- THÌ: Giới hạn gói 99.000đ ở 30 giờ ghi âm mỗi tháng (đặt mức sao cho người dùng trung bình không chạm tới), tách gói "Pro dùng nặng" cho người vượt, và gọi cho 10 người nặng nhất trước khi áp dụng để chào gói mới.
- KHÔNG THÌ: Không khoá tài khoản hay hạ chất lượng biên bản âm thầm với người trả tiền; không áp giới hạn chung cho mọi người dùng để chặn một nhóm 10%.

## Luật 4 · L1
- NẾU: L1 (kích hoạt ngày đầu) < mốc − 5 điểm %
- TRONG: 2 đợt tuần liên tiếp
- VÀ: mỗi đợt ≥ 1.000 người đăng ký
- THÌ: Gọi cho 15 người đăng ký mà không tạo được biên bản đầu tiên, tìm bước chặn lớn nhất (quyền micro, kết nối lịch, ngôn ngữ cuộc họp) và sửa đúng bước đó trong sprint tuần sau.
- KHÔNG THÌ: Không gửi thêm email / thông báo nhắc để kéo số; không tính biên bản từ cuộc họp mẫu trong onboarding vào L1.

## Luật 5 · O3 ⏹
- NẾU: O3 (CAC của một kênh quảng cáo) > 426.000đ
- TRONG: 2 đợt tuần liên tiếp đã đủ 30 ngày
- VÀ: kênh đó có ≥ 50 người trả tiền trong 2 đợt (ít hơn thì CAC quá nhiễu)
- THÌ: Cắt 50% ngân sách kênh đó từ thứ Hai, và dừng hẳn mẫu quảng cáo có CAC cao nhất trong kênh.
- KHÔNG THÌ: Không chạy mã giảm giá tháng đầu để kéo chuyển đổi (giảm lãi gộp, kéo dài hoàn vốn); không chuyển ngân sách sang kênh mới chưa có số CAC.

## Guardrail

- Khi cắt chi phí AI để kéo O2 xuống (Luật 2, Luật 3), L2 của người trả tiền không được giảm quá 2 điểm % so với mốc trong 4 tuần sau thay đổi; giảm quá mức đó thì thay đổi không tính là thắng và phải hoàn lại.
- Khi đẩy O1 (dùng thử → trả tiền) lên, G2 (rời bỏ người trả tiền) của đợt đó ở tháng thứ 2 không được vượt 5,6%; vượt thì người trả tiền mới là người trả nhầm, không phải chuyển đổi thật.
