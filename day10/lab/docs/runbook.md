# Runbook — Lab Day 10 (Sự cố dữ liệu & Vận hành)

---

## Symptom (Triệu chứng)

- **Biểu hiện phía người dùng/Agent:**
  - Khách hàng phản ánh nhận được thông báo từ AI Agent rằng họ có tối đa "14 ngày làm việc" để hoàn tiền, trong khi chính sách mới nhất của công ty đã đổi thành "7 ngày làm việc".
  - Nhân viên dưới 3 năm kinh nghiệm được Agent tư vấn là có "10 ngày phép năm" (bản HR 2025 cũ) thay vì "12 ngày phép năm" (bản HR 2026 mới).
  - Câu trả lời của Agent bị lặp đi lặp lại một số từ vô nghĩa (ví dụ: `"làm việc làm việc"`) hoặc chứa các ký tự lỗi như `"!!!"`, `"Nội dung không rõ ràng:"`.

---

## Detection (Phát hiện)

- **Hệ thống Ingestion/ETL tự động:**
  - Quy trình chạy ETL hàng ngày bị ngắt giữa chừng (exit code 2) kèm thông báo lỗi Expectation FAIL (HALT), ví dụ: `expectation[refund_no_stale_14d_window] FAIL (halt)`.
- **Hệ thống Đánh giá Chất lượng (Data Observability):**
  - Chạy test kiểm thử tự động `python eval_retrieval.py` trả về dòng có cột `hits_forbidden = yes` cho câu hỏi `q_refund_window`.
  - Hệ thống kiểm tra độ tươi mới `python etl_pipeline.py freshness --manifest ...` báo cáo trạng thái `FAIL` (Độ trễ của tệp xuất bản vượt quá SLA 24 giờ).

---

## Diagnosis (Chẩn đoán)

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| 1 | Kiểm tra `artifacts/manifests/*.json` | Xác định `run_id` đang chạy, kiểm tra xem cờ `--skip-validate` có bị bật lên trong lịch sử chạy khiến dữ liệu bẩn lọt vào DB hay không. Kiểm tra trạng thái `freshness_check`. |
| 2 | Mở `artifacts/quarantine/*.csv` gần nhất | Xem danh sách các dòng bị quarantine và cột `reason`. Nếu có số lượng dòng bị cách ly tăng đột biến (ví dụ: do lý do `stale_hr_policy_text` hoặc `unknown_doc_id`), có thể hệ thống nguồn đang xuất sai file hoặc cấu trúc doc_id đã bị thay đổi ở nguồn. |
| 3 | Chạy `python eval_retrieval.py` | Kiểm tra xem các câu hỏi kiểm tra độ khớp thông tin (Golden Q&A) có vượt qua bài test hay không. Nếu `hits_forbidden` trả về `yes` thì chắc chắn Vector Store đang lưu trữ các chunks lỗi. |

---

## Mitigation (Khắc phục nhanh)

1. **Khắc phục lỗi Versioning/Format:**
   - Kiểm tra xem tệp `transform/cleaning_rules.py` có bị sửa đổi làm mất các rule làm sạch hay không.
   - Chạy lại pipeline chuẩn không kèm cờ bypass:
     ```bash
     .venv\Scripts\python etl_pipeline.py run
     ```
   - Nhờ cơ chế idempotency (upsert) và tự động dọn dẹp vector cũ (`embed_prune_removed`), quá trình này sẽ ghi đè dữ liệu sạch mới nhất lên ChromaDB và dọn sạch các vector lỗi.
2. **Khắc phục lỗi Freshness:**
   - Kiểm tra dịch vụ xuất dữ liệu ở hệ thống nguồn (HR, CS, IT). Nếu hệ thống nguồn bị chậm trễ, yêu cầu bộ phận Ingestion kích hoạt xuất thủ công dữ liệu thô mới nhất, ghi đè vào `data/raw/policy_export_dirty.csv` rồi rerun pipeline.

---

## Prevention (Phòng ngừa)

- **Duy trì Expectation nghiêm ngặt:** Luôn để cấu hình độ nghiêm trọng là `halt` đối với các Expectation liên quan đến chính sách kinh doanh cốt lõi (hoàn tiền, ngày nghỉ phép). Không lạm dụng cờ `--skip-validate` trên môi trường Production.
- **Giám sát tự động:** Tích hợp manifest output với webhook Slack (`#alerts-data-ops`) để đẩy thông báo lập tức cho Data Ops Team khi pipeline bị halt hoặc freshness bị FAIL.
