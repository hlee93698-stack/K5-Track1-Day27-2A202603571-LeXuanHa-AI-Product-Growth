# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự bấm thanh toán gói tháng 99.000đ trong app (Khối 1). Không có doanh nghiệp hay đối tác nào ký hợp đồng hoặc chia doanh thu.
- Ai dùng: Chính người trả tiền: họ tự cài app, tự bật ghi cuộc họp của mình và đọc biên bản. Người trả tiền và người dùng là một người.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm người dùng trực tiếp qua app của mình (đăng ký, ghi âm, biên bản, thông báo, thanh toán) và có toàn bộ dữ liệu sự kiện của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân bấm thanh toán 99.000đ/tháng, người mở app ghi họp hằng tuần cũng là người đó, và không có bên trung gian nào đứng giữa: chúng tôi chạm người dùng trực tiếp qua app và dữ liệu sự kiện của chính mình.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

> Ghi chú: bảng dưới là bộ chỉ số B2C theo cách tôi hiểu (kích hoạt, giữ chân, nhịp dùng, chuyển đổi, rời bỏ, CAC, hoàn vốn, LTV/CAC, chi phí AI). **Cần đối chiếu lại với slide "Bộ chỉ số B2C" trong deck Day 27** và thêm dòng còn thiếu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu (ghi xong 1 biên bản thật trong 24 giờ) | Đo được hôm nay | Bảng sự kiện của app: sự kiện `bien_ban_tao_xong` nối với `dang_ky` theo user id |
| Giữ chân theo đợt tuần (W1, W4, W8) | Đo được hôm nay | Bảng sự kiện của app, nhóm người theo tuần đăng ký, đếm người còn ghi ≥ 1 biên bản trong tuần |
| Nhịp dùng tự nhiên (số cuộc họp thật mỗi người mỗi tuần) | Chưa đo được, làm được trong 2 tuần | Cần gắn thời lượng ghi âm vào sự kiện để tách cuộc họp thật (≥ 5 phút) khỏi bản ghi thử; rồi đo 2 tuần |
| Dùng thử → trả tiền (30 ngày) | Đo được hôm nay | Cổng thanh toán nối với user id và ngày đăng ký |
| Tỷ lệ rời bỏ của người trả tiền mỗi tháng | Chưa đo được, làm được trong 2 tuần | Cần một kỳ gia hạn đầy đủ trên cổng thanh toán; tách thanh toán thất bại được khôi phục khỏi huỷ thật |
| CAC theo kênh / theo chiến dịch | Chưa đo được, làm được trong 2 tuần | Hiện chỉ có CAC trung bình 420.000đ (Khối 1). Cần gắn UTM vào link quảng cáo và lưu nguồn khi đăng ký |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Khối 1: CAC 420.000đ ÷ lãi gộp 71.000đ/tháng ≈ 5,9 tháng (số trung bình, chưa theo đợt) |
| LTV / CAC | Chưa biết cách đo | LTV cần tỷ lệ rời bỏ ổn định qua nhiều tháng; app mới chạy nên LTV hôm nay chỉ là ước tính, chưa đo được thật |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng); hằng tuần lấy từ hoá đơn nhà cung cấp mô hình chia số người trả tiền |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng); cùng hoá đơn nhà cung cấp, tách theo loại tài khoản |
| Chi phí AI của nhóm 10% dùng nặng nhất | Chưa đo được, làm được trong 2 tuần | Khối 1 có số ước tính 85.000đ; để đo hằng tuần cần gắn user id vào mỗi lần gọi API nhận giọng nói và mô hình ngôn ngữ |
| Chất lượng biên bản (tỷ lệ biên bản bị người dùng sửa tay nhiều) | Chưa biết cách đo | Chưa có định nghĩa "biên bản tốt"; sửa tay có thể là dấu hiệu dùng nhiều chứ không phải chất lượng kém |
| Lan truyền (người mới đến từ biên bản được chia sẻ) | Chưa biết cách đo | App chưa có link mời hay dấu nguồn trên biên bản chia sẻ, nên chưa phân biệt được người đến tự nhiên và người được giới thiệu |
