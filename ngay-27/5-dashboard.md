# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 theo đợt · hiện 20% ở đợt 3 (mốc 35,5%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L2 | Giữ chân tuần 4 theo đợt | Đợt 3: 20%; mốc = (37 + 34) ÷ 2 = 35,5%; 20 < 35,5 − 5 = 30,5 | ≥ mốc − 2 / mốc − 5 đến mốc − 2 / < mốc − 5 điểm % | TỰ ĐO | G2 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 34% (4.080 ÷ 12.000) cả tháng, chưa tách theo đợt nên chưa có mốc | ≥ mốc − 2 / mốc − 5 đến mốc − 2 / < mốc − 5 điểm % | TỰ ĐO | L2, O1 · trễ 2–4 tuần | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm 10% dùng nặng nhất | Khối 2 không có chi phí theo từng người | ≤ 85.000đ / 85.000–95.000đ / > 95.000đ | TỰ TÍNH | O2 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Chi phí AI gộp mỗi người trả tiền | (610 × 28.000 + 9.000 × 2.500) ÷ 610 = 39.580.000 ÷ 610 ≈ 64.900đ | ≤ 22.600đ / 22.600–29.000đ / > 29.000đ | TỰ TÍNH | G1 · trễ 4 tuần | ĐỎ |
| VẬN HÀNH | O1 | Dùng thử → trả tiền 30 ngày | 5,1% cả tháng, chưa tách theo đợt nên chưa có mốc | ≥ mốc / 90–100% mốc / < 90% mốc | TỰ ĐO + TỰ TÍNH | O3, G1 | XÁM |
| VẬN HÀNH | O3 | CAC theo đợt | Khối 2 không có chi quảng cáo theo đợt | ≤ 390.000đ / 390.000–426.000đ / > 426.000đ | TỰ TÍNH | G1 · trễ 4–6 tuần | XÁM |
| KẾT QUẢ | G1 | Thời gian hoàn vốn CAC | 420.000 (CAC Khối 1) ÷ (99.000 − 64.900) ≈ 12,3 tháng | ≤ 5,5 / 5,5–6 / > 6 tháng | TỰ TÍNH | | ĐỎ |
| KẾT QUẢ | G2 | Tỷ lệ rời bỏ người trả tiền mỗi tháng | Chưa qua kỳ gia hạn đầu tiên | ≤ 4,8% / 4,8–5,6% / > 5,6% | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 của một đợt < mốc − 5 điểm % TRONG 1 đợt đủ W0–W4 VÀ đợt ≥ 1.000 người THÌ dừng kênh quảng cáo mang đợt đó về, gọi 10 người đã bỏ KHÔNG THÌ tăng ngân sách quảng cáo hay mở chiến dịch mới để bù đăng ký.
2. ⏹ NẾU O2 > 29.000đ TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ cắt AI cho tài khoản miễn phí không hoạt động 30 ngày, giới hạn bản ghi miễn phí 30 phút KHÔNG THÌ tăng giá giữa kỳ hay âm thầm đổi mô hình rẻ hơn cho người trả tiền.
3. NẾU L3 > 95.000đ TRONG 2 tuần liên tiếp VÀ nhóm ≥ 30 người THÌ giới hạn gói 99.000đ ở 30 giờ/tháng, tách gói Pro, gọi 10 người nặng nhất KHÔNG THÌ khoá tài khoản hay hạ chất lượng âm thầm.
4. NẾU L1 < mốc − 5 điểm % TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 1.000 người THÌ gọi 15 người không kích hoạt, sửa bước chặn lớn nhất trong sprint sau KHÔNG THÌ gửi thêm email nhắc để kéo số.
5. ⏹ NẾU O3 của một kênh > 426.000đ TRONG 2 đợt tuần liên tiếp VÀ ≥ 50 người trả tiền THÌ cắt 50% ngân sách kênh, dừng mẫu quảng cáo đắt nhất KHÔNG THÌ chạy mã giảm giá tháng đầu.

- GUARDRAIL: Khi cắt chi phí AI để kéo O2 xuống (Luật 2, 3), L2 của người trả tiền không được giảm quá 2 điểm % so với mốc trong 4 tuần; khi đẩy O1 lên, G2 tháng thứ 2 của đợt không được vượt 5,6%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì đợt 3 (sau chiến dịch quảng cáo lớn) có W4 = 20% < 30,5% (mốc 35,5% − 5), đã đủ W0–W4, và đợt ước khoảng 4.000 người (12.000 đăng ký ÷ 3 đợt, giả định vì Khối 2 không ghi cỡ đợt) ≥ 1.000. Luật 2 cũng đỏ (O2 ≈ 64.900đ > 29.000đ) nhưng Khối 2 chỉ cho một ảnh chụp cuối tháng, chưa đủ "2 tuần liên tiếp", nên chạy sau khi có số tuần thứ hai.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 · giữ chân tuần 4 của đợt đầu tiên sau khi dừng kênh quảng cáo | W4 ≥ 33,5% (mốc 35,5% − 2 điểm) | File `cohort_w4_theo_kenh.csv` xuất từ bảng sự kiện, có cỡ đợt và nguồn kênh | FIX: tắt luôn kênh còn lại có W4 thấp nhất, giữ nguồn tự nhiên; không FIX lần hai cho L2 |
| Ngày 60 (12/02/2027) | O2 · chi phí AI gộp mỗi người trả tiền | ≤ 29.000đ/tháng | Hoá đơn tháng 1/2027 của nhà cung cấp nhận giọng nói và mô hình ngôn ngữ + số người trả tiền từ báo cáo cổng thanh toán | PIVOT: bỏ gói miễn phí vĩnh viễn, chuyển sang dùng thử 14 ngày rồi bắt buộc trả tiền |
| Ngày 90 (14/03/2027) | G1 · thời gian hoàn vốn CAC của đợt tháng 2/2027 | ≤ 6 tháng | Bảng tính `payback_dot_02-2027.xlsx`: chi quảng cáo tháng 2 từ báo cáo tài khoản quảng cáo, người trả tiền từ cổng thanh toán, O2 từ hoá đơn | KILL: ngân sách quảng cáo trả tiền về 0, chỉ giữ tăng trưởng tự nhiên |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 thời gian hoàn vốn CAC (G1) của đợt tháng 2/2027 vẫn > 12 tháng (gấp đôi mục tiêu 6 tháng), dừng hẳn mọi quảng cáo trả tiền và đóng gói miễn phí của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt ngày đầu | Tách 34% của cả tháng theo đợt tuần đăng ký (bảng sự kiện có sẵn, chỉ cần truy vấn nhóm theo tuần) để có mốc 2 đợt | 29/12/2026 |
| L3 · Chi phí AI nhóm 10% dùng nặng nhất | Gắn user id vào mỗi lần gọi API nhận giọng nói và mô hình ngôn ngữ, gộp chi phí theo người mỗi tuần | 28/12/2026 |
| O1 · Dùng thử → trả tiền 30 ngày | Tách 5,1% theo đợt tuần đăng ký, nối cổng thanh toán với ngày đăng ký; chờ 2 đợt đủ 30 ngày | 27/01/2027 |
| O3 · CAC theo đợt | Gắn UTM vào mọi link quảng cáo, lưu nguồn khi đăng ký, xuất chi quảng cáo theo tuần | 27/01/2027 |
| G2 · Tỷ lệ rời bỏ người trả tiền mỗi tháng | Chờ hết kỳ gia hạn đầu tiên của 610 người trả tiền; tách thanh toán thất bại được khôi phục trong 7 ngày | 15/01/2027 |
