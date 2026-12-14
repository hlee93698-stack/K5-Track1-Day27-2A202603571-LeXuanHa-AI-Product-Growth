# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5) chạy trong VS Code, đọc repo và soạn bản nháp các file trong `ngay-27/`. Tôi chọn bài, duyệt và chịu trách nhiệm từng con số trước khi nộp.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Đọc đề, RUBRIC, script kiểm và tóm tắt việc cần làm | AI | Đối chiếu tóm tắt với README, RUBRIC.md và CHECKPOINTS.md |
| **Khai trung thực về thứ tự:** khi quét repo lúc bắt đầu, AI đọc cả thư mục `docs/` trong một lệnh, nên đã thấy Khối 2 (docs/08) trước khi đặt ngưỡng | AI (sự cố) | Mọi ngưỡng chỉ suy từ Khối 1 hoặc từ công thức nhiễu thống kê, không dùng số nào của Khối 2; `3-thresholds.md` vẫn được commit (96ca45c) trước commit tô màu dashboard. Coach có thể soát lại từng phép tính TỰ TÍNH để thấy chúng chỉ dùng số Khối 1 |
| Chốt mô hình B2C và bảng đo được / chưa đo được | AI soạn, tôi duyệt | Kiểm ba câu: ai trả tiền, ai dùng, có trung gian không. Repo không có slide "Bộ chỉ số B2C" của deck, nên bảng cần đối chiếu lại với deck trên LMS |
| Chọn 8 chỉ số, phân tầng, viết `definition`, `not_counted`, `predicts` | AI soạn, tôi duyệt | Đếm tầng: 3 báo sớm, 3 vận hành, 2 kết quả (không quá nửa là kết quả); mỗi chỉ số báo sớm có id đích và độ trễ |
| Gợi ý thêm NPS và "tỷ lệ người miễn phí trên người trả tiền" làm chỉ số riêng | AI gợi ý, **từ chối** | NPS không viết được `predicts` có độ trễ; tỷ lệ miễn phí / trả tiền đã nằm sẵn trong công thức O2 (O2 = 28.000 + 2.500 × tỷ lệ), thêm vào là trùng |
| Dùng benchmark NGÀNH (RevenueCat, ICONIQ) chép từ trí nhớ của AI | AI có thể đưa, **từ chối** | Không có deck để kiểm số và ngày kiểm tra; số không truy được nguồn bị chấm như không có nguồn, nên dùng TỰ TÍNH và TỰ ĐO thay thế |
| Phép tính TỰ TÍNH cho O2, O3, L3, O1, G1, G2 | AI tính | Chạy lại bằng Python: 420.000 ÷ 71.000 ≈ 5,92; 99.000 − 70.000 = 29.000; 71.000 × 6 = 426.000; (28.000 − 8.500) ÷ 0,9 ≈ 21.667 → H ≤ 95.000; 71.000 ÷ 1.260.000 ≈ 5,63%. Kiểm riêng lỗi hay gặp: LTV tính trên lãi gộp 71.000đ, không trên giá 99.000đ (nếu tính trên giá thì ra 7,9%, sai) |
| Biên nhiễu 4,4 điểm cho L1, L2 | AI tính | 1,96 × √(2 × 0,25 ÷ 1.000) ≈ 4,38 điểm, kiểm lại bằng Python |
| Viết 5 luật, KHÔNG THÌ, guardrail | AI soạn, tôi duyệt | Soát: vế THÌ bắt đầu bằng động từ, không có "xem xét / cân nhắc"; KHÔNG THÌ chặn phản xạ B2C (đổ thêm quảng cáo, chạy mã giảm giá); 3 luật ⏹ |
| Tô màu dashboard bằng Khối 2 | AI tính, tôi duyệt | O2 = (610 × 28.000 + 9.000 × 2.500) ÷ 610 ≈ 64.885đ; G1 = 420.000 ÷ (99.000 − 64.885) ≈ 12,3 tháng; mốc L2 = (37 + 34) ÷ 2 = 35,5%. Không sửa ngưỡng sau khi thấy số; chỉ số không tính được từ Khối 2 để XÁM |
| Chọn luật chạy đầu tiên | AI đề xuất, tôi duyệt | Luật 2 cũng đỏ nhưng **giữ nguyên** Luật 1 là luật đầu: Khối 2 chỉ có một ảnh chụp cuối tháng, chưa đủ điều kiện "2 tuần liên tiếp" của Luật 2 |
| Kiểm hình thức trước khi nộp | Script `kiem_nop_bai.py` | Chạy script, sửa hết dòng ✗ |
