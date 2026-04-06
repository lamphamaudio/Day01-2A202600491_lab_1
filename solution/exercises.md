# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> Khi temperature tăng từ 0.0 đến 1.5, phản hồi chuyển từ trạng thái cực kỳ ổn định, súc tích (0.0) sang sáng tạo, đa dạng từ vựng hơn (0.5-1.0), và cuối cùng trở nên ngẫu nhiên, thiếu logic hoặc thậm chí là vô nghĩa (1.5). Ở mức 0.0, mỗi lần gọi hầu như đều cho kết quả giống hệt nhau.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Nên đặt khoảng 0.2 đến 0.4. Vì chatbot hỗ trợ khách hàng cần ưu tiên sự chính xác, trung thực và nhất quán thông tin hơn là tính sáng tạo hay sự bất ngờ trong lời nói.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> Dựa trên thông số chi tiêu (0.010 vs 0.0006), GPT-4o đắt gấp khoảng 16.67 lần so với GPT-4o-mini cho cùng một lượng token đầu ra.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> GPT-4o xứng đáng khi cần lập luận logic phức tạp, viết mã nguồn hoặc ra quyết định quan trọng. GPT-4o-mini là lựa chọn tốt hơn cho các tác vụ lặp đi lặp lại như gắn thẻ (tagging), phân loại ý định người dùng (intent classification) hoặc tóm tắt hội thoại đơn giản.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> Streaming quan trọng nhất trong trải nghiệm chatbot trực tiếp, giúp giảm bớt cảm giác chờ đợi của con người nhờ tốc độ phản hồi tức thời (Time to First Token). Ngược lại, non-streaming phù hợp cho các quy trình tự động hóa giữa các hệ thống (M2M), phân tích dữ liệu hàng loạt hoặc khi cần trích xuất dữ liệu có cấu trúc (như JSON) hoàn chỉnh trước khi xử lý tiếp.

## Danh Sách Kiểm Tra Nộp Bài

- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
