# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

**Số dùng (Khối 1, bài A · Keeply):** giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · chi phí AI của 10% người trả tiền dùng nặng nhất 85.000đ/tháng · chi phí AI mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3, hoàn vốn CAC ≤ 6 tháng.

Không dùng nguồn NGÀNH: repo không có số của deck Day 27, và tôi không chép benchmark từ trí nhớ khi không kiểm được ngày và nguồn. Chỉ số nào chưa có số để tự tính thì dùng TỰ ĐO.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | ≥ mốc − 2 điểm % | mốc − 5 đến mốc − 2 điểm % | < mốc − 5 điểm % | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026 (đợt tuần 14/12 và 21/12), dự kiến có mốc ngày 29/12/2026 | Không có số trong Khối 1 để suy ra mức tuyệt đối, nên lấy trung bình 2 đợt đầu làm mốc; đỏ ở −5 điểm vì chênh lệch giữa hai đợt ≥ 1.000 người do nhiễu ngẫu nhiên tới khoảng 4,4 điểm (xem mục Biên độ nhiễu). |
| L2 | Giữ chân tuần 4 theo đợt | ≥ mốc − 2 điểm % | mốc − 5 đến mốc − 2 điểm % | < mốc − 5 điểm % | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026 (W4 của 2 đợt đầu), dự kiến có mốc ngày 31/01/2027 | Mốc là trung bình W4 của 2 đợt đầu; một đợt mới thấp hơn mốc quá 5 điểm là vượt biên nhiễu 4,4 điểm, nghĩa là người mới thật sự kém ở lại hơn chứ không phải xui. |
| L3 | Chi phí AI nhóm 10% dùng nặng nhất | ≤ 85.000đ/người/tháng | 85.000–95.000đ | > 95.000đ | TỰ TÍNH: xem phép tính L3 | 85.000đ là mức Khối 1 đã giả định; trên 95.000đ thì riêng nhóm này đã kéo chi phí AI trung bình lên quá 29.000đ, tức hoàn vốn CAC vượt 6 tháng. |
| O1 | Dùng thử → trả tiền 30 ngày | ≥ mốc | 90–100% mốc | < 90% mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 27/01/2027 · TỰ TÍNH: xem phép tính O1 | Mốc phải tự đo; biên đỏ 90% mốc là tự tính: chuyển đổi giảm 10% thì CAC tăng từ 420.000đ lên ≈ 466.700đ, vượt ngưỡng đỏ của O3. |
| O2 | Chi phí AI gộp mỗi người trả tiền | ≤ 22.600đ/tháng | 22.600–29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O2 | Trên 29.000đ thì lãi gộp mỗi người dưới 70.000đ và hoàn vốn CAC 420.000đ vượt 6 tháng; dưới 22.600đ thì hoàn vốn ≤ 5,5 tháng, còn nửa tháng đệm. |
| O3 | CAC theo đợt | ≤ 390.000đ | 390.000–426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ/tháng, CAC trên 426.000đ là hoàn vốn quá 6 tháng; dưới 390.000đ giữ hoàn vốn ≤ 5,5 tháng. |
| G1 | Thời gian hoàn vốn CAC | ≤ 5,5 tháng | 5,5–6 tháng | > 6 tháng | TỰ TÍNH: xem phép tính G1 | 6 tháng là mục tiêu công ty trong Khối 1; Khối 1 hiện đã ở 5,9 tháng nên vàng là nửa tháng cuối trước khi trượt mục tiêu. |
| G2 | Tỷ lệ rời bỏ người trả tiền mỗi tháng | ≤ 4,8%/tháng | 4,8–5,6% | > 5,6% | TỰ TÍNH: xem phép tính G2 | Rời bỏ trên 5,6%/tháng thì LTV (theo lãi gộp) < 3 × CAC, trượt mục tiêu LTV/CAC ≥ 3; dưới 4,8% thì LTV/CAC ≥ 3,5. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O2

- Lãi gộp mỗi người trả tiền theo Khối 1 = 99.000 − 28.000 = 71.000đ/tháng.
- Hoàn vốn hiện tại = 420.000 ÷ 71.000 ≈ 5,92 tháng (sát mục tiêu 6 tháng).
- Muốn hoàn vốn ≤ 6 tháng thì lãi gộp ≥ 420.000 ÷ 6 = 70.000đ/tháng.
- Vậy chi phí AI gộp tối đa = 99.000 − 70.000 = 29.000đ → **Đỏ > 29.000đ**.
- Muốn hoàn vốn ≤ 5,5 tháng thì lãi gộp ≥ 420.000 ÷ 5,5 ≈ 76.364đ → chi phí AI ≤ 99.000 − 76.364 ≈ 22.636đ → **Xanh ≤ 22.600đ** (làm tròn xuống).
- Hệ quả: vì chi phí AI riêng người trả tiền đã là 28.000đ, phần trợ giá người miễn phí chỉ còn 29.000 − 28.000 = 1.000đ mỗi người trả tiền, tức tối đa 1.000 ÷ 2.500 = 0,4 người miễn phí hoạt động trên mỗi người trả tiền.

### O3

- Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng.
- Hoàn vốn ≤ 6 tháng ⇒ CAC ≤ 71.000 × 6 = 426.000đ → **Đỏ > 426.000đ**.
- Hoàn vốn ≤ 5,5 tháng ⇒ CAC ≤ 71.000 × 5,5 = 390.500đ → **Xanh ≤ 390.000đ** (làm tròn xuống).
- CAC hiện tại 420.000đ nằm trong vùng VÀNG: Khối 1 đã sát mục tiêu.

### L3

- Gọi chi phí AI của 90% người trả tiền còn lại là x: 0,1 × 85.000 + 0,9 × x = 28.000 ⇒ x = (28.000 − 8.500) ÷ 0,9 ≈ 21.667đ.
- Nếu nhóm nặng tăng lên H, chi phí trung bình = 0,1 × H + 0,9 × 21.667 = 0,1 × H + 19.500.
- Chi phí trung bình ≤ 29.000đ (trần ở O2) ⇒ 0,1 × H ≤ 9.500 ⇒ H ≤ 95.000đ → **Đỏ > 95.000đ**.
- **Xanh ≤ 85.000đ**: mức Khối 1 dùng để tính giá; vượt mức này là kinh tế đơn vị đang trôi khỏi kế hoạch.
- Lưu ý: ở 95.000đ, một người dùng nặng chỉ còn 99.000 − 95.000 = 4.000đ lãi gộp mỗi tháng.

### O1

- CAC = chi quảng cáo cho mỗi người đăng ký ÷ tỷ lệ chuyển đổi; chi mỗi người đăng ký giữ nguyên thì CAC tỷ lệ nghịch với chuyển đổi.
- Chuyển đổi còn 90% mốc ⇒ CAC = 420.000 ÷ 0,9 ≈ 466.700đ > 426.000đ (ngưỡng đỏ O3) → **Đỏ < 90% mốc**.
- Chuyển đổi chỉ cần giảm xuống 420.000 ÷ 426.000 ≈ 98,6% mốc là CAC đã chạm 426.000đ, nên **vàng bắt đầu ngay khi dưới mốc**.
- Đặt đỏ ở 90% chứ không ở 98,6% vì tỷ lệ khoảng 5% dao động ngẫu nhiên vài phần trăm (tương đối) giữa các đợt; dưới 90% thì khó là nhiễu.

### G1

- Mục tiêu Khối 1: hoàn vốn CAC ≤ 6 tháng → **Đỏ > 6 tháng**.
- Hiện tại = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → đang VÀNG trước khi tính trợ giá người miễn phí.
- **Xanh ≤ 5,5 tháng**: giữ nửa tháng đệm, đủ cho một chu kỳ tháng phát hiện và xử lý trước khi trượt mục tiêu.

### G2

- LTV (theo lãi gộp) = 71.000 ÷ c, với c là tỷ lệ rời bỏ mỗi tháng.
- LTV/CAC ≥ 3 ⇒ 71.000 ÷ c ≥ 3 × 420.000 = 1.260.000 ⇒ c ≤ 71.000 ÷ 1.260.000 ≈ 5,63% → **Đỏ > 5,6%**.
- LTV/CAC ≥ 3,5 ⇒ c ≤ 71.000 ÷ (3,5 × 420.000) = 71.000 ÷ 1.470.000 ≈ 4,83% → **Xanh ≤ 4,8%**.
- Dùng lãi gộp 71.000đ, không dùng giá 99.000đ: tính LTV trên doanh thu sẽ cho ngưỡng lỏng 99.000 ÷ 1.260.000 ≈ 7,9%, sai.

### Biên độ nhiễu cho L1, L2 (không phải ngưỡng TỰ TÍNH, chỉ giải thích biên 2 và 5 điểm)

- Hai đợt, mỗi đợt n = 1.000 người, tỷ lệ p xấu nhất 50%: sai số chuẩn của hiệu = √(2 × 0,5 × 0,5 ÷ 1.000) ≈ 0,0224 = 2,24 điểm.
- Khoảng 95% = 1,96 × 2,24 ≈ 4,4 điểm → đỏ ở mốc − 5 điểm là vượt nhiễu; xanh ở mốc − 2 điểm là trong khoảng 1 sai số chuẩn.
- Vì vậy luật dùng L1, L2 đòi mỗi đợt ≥ 1.000 người; đợt nhỏ hơn thì biên nhiễu rộng hơn và chưa được kết luận.
