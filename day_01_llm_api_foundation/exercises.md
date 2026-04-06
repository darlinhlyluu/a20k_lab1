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
> Khi temperature thấp (0.0), phản hồi nhất quán, chính xác và ít sáng tạo hơn, tập trung vào sự thật cơ bản hay nổi bật. Khi temperature tăng (0.5 đến 1.5), phản hồi trở nên đa dạng hơn, sáng tạo hơn, kèm nhiều số liệu nhưng có thể kém chính xác và lạc đề. 
=> Quy luật chung là temperature cao tăng tính ngẫu nhiên, khiến nội dung sáng tạo, trong khi thấp thường cho thông tin chính xác.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature khoảng 0.5 đến 0.7 nhằm cân bằng giữa tính linh hoạt và tránh phản hồi sai lệch. Như vậy sẽ đảm bảo chatbot hỗ trợ khách hàng một cách đáng tin cậy mà không quá đơn điệu, có thể tăng sự thỏa mãn cho tính cách riêng của mỗi khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> GPT-4o đắt hơn GPT-4o-mini khoảng 16.67 lần (vì giá 0.010 USD/1K token so với 0.0006 USD/1K token). Với workload 10.000 user x 3 call x 350 token, chi phí GPT-4o khoảng 175 USD/ngày, GPT-4o-mini khoảng 10.5 USD/ngày.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Trường hợp xứng đáng: Chatbot tư vấn pháp lý phức tạp, cần lý luận sâu và chính xác cao. Khi đó, chi phí cao được bù đắp bởi chi phí bắt buộc cho các tình huống rủi ro pháp lý đồng thời uy tín của công ty sẽ được bảo toàn ở mức độ cao hơn. 
- Trường hợp GPT-4o-mini tốt hơn: Chatbot trả lời câu hỏi đơn giản như thời tiết hoặc lịch trình. Các yếu tố như tốc độ và tiết kiệm chi phí là yếu tố then chốt giữ cảm xúc khách hàng sẽ quan trọng hơn chất lượng cao cấp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các ứng dụng tương tác thời gian thực như chatbot trò chuyện dài, khi mà người dùng cần thấy phản hồi dần dần để cảm thấy trải nghiệm mượt mà và có thể dừng sớm nếu cần. Ngược lại, non-streaming phù hợp hơn cho các truy vấn đơn giản, nhanh chóng như tra cứu thông tin hoặc API nội bộ, nơi toàn bộ phản hồi được trả về cùng lúc để tối ưu tốc độ và giảm độ phức tạp của giao diện. Streaming cải thiện trải nghiệm người dùng trong ngữ cảnh động, trong khi non-streaming hiệu quả cho các tác vụ tĩnh và hiệu suất cao.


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
