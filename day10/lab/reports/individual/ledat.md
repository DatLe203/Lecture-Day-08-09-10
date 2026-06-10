# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Lê Đạt  
**Vai trò:** Ingestion / Cleaning / Embed / Monitoring (Cá nhân tự thực hiện)  
**Ngày nộp:** 2026-06-10  

---

## 1. Tôi phụ trách phần nào? (80–120 từ)

**File / module:**
Vì thực hiện bài lab một mình, tôi chịu trách nhiệm thiết lập và hoàn thiện toàn bộ các cấu phần của pipeline ETL:
- `transform/cleaning_rules.py`: Mở rộng allowlist và viết 3 quy tắc làm sạch dữ liệu (stale HR policy, junk prefix, word repetition).
- `quality/expectations.py`: Thiết lập thêm 2 Expectation kiểm tra chất lượng dạng "halt".
- `contracts/data_contract.yaml` & `docs/data_contract.md`: Đồng bộ sơ đồ dữ liệu và viết tài liệu source map.

**Kết nối với thành viên khác:**
Tôi làm việc độc lập, tự đóng vai trò quản lý toàn bộ các công đoạn từ xử lý dữ liệu thô (Ingestion), làm sạch & kiểm định chất lượng (Cleaning & Quality), đến nhúng dữ liệu vào vector store (Embed) và theo dõi độ trễ (Monitoring).

**Bằng chứng (commit / comment trong code):**
- Đã thêm các block mã xử lý từ dòng 109 đến 139 trong file `transform/cleaning_rules.py` định nghĩa các rule mới (`stale_hr_policy_text`, `junk_prefix_content`, `word_repetition`).
- Đã khai báo Expectation E7 và E8 từ dòng 115 đến 144 trong file `quality/expectations.py`.

---

## 2. Một quyết định kỹ thuật (100–150 từ)

Quyết định kỹ thuật quan trọng nhất của tôi là áp dụng mức độ nghiêm trọng **"halt"** (dừng pipeline lập tức) cho cả hai Expectation mới thêm vào là `no_junk_prefix_content` (kiểm tra tiền tố rác) và `no_word_repetition` (kiểm tra lặp từ) thay vì chỉ gắn nhãn cảnh báo ("warn").

**Lý do:**
1. Các tiền tố rác như `"Nội dung không rõ ràng:"` hay `"!!!"` và lỗi lặp từ vô nghĩa `"làm việc làm việc"` nếu l lọt vào Vector DB sẽ làm giảm chất lượng dữ liệu huấn luyện/nhúng (embeddings).
2. Khi Agent thực hiện truy vấn RAG, các ký tự rác này sẽ được đưa thẳng vào context của LLM, làm LLM bị bối rối và có xu hướng lặp lại các từ lỗi hoặc sinh câu trả lời thiếu chuyên nghiệp, trực tiếp vi phạm yêu cầu nghiêm ngặt của hệ thống CS và IT Helpdesk. Việc cấu hình "halt" buộc đội vận hành dữ liệu phải giải quyết triệt để lỗi từ nguồn trước khi xuất bản dữ liệu.

---

## 3. Một lỗi hoặc anomaly đã xử lý (100–150 từ)

**Triệu chứng:**
Khi chạy thử nghiệm pipeline lần đầu tiên, hệ thống thông báo lỗi nghiêm trọng và dừng lại: `expectation[hr_leave_no_stale_10d_annual] FAIL (halt) :: violations=2`.

**Phát hiện:**
Thông qua việc phân tích log và kiểm tra các dòng trong file `policy_export_dirty.csv`, tôi phát hiện ra có 2 bản ghi của tài liệu `hr_leave_policy` mang ngày hiệu lực là `2026-01-01` (đủ điều kiện vượt qua bộ lọc thời gian hiệu lực cơ bản `< 2026-01-01`), nhưng nội dung văn bản lại là `"Nhân viên dưới 3 năm kinh nghiệm được 10 ngày phép năm (bản HR 2025)"` (đây là chính sách cũ, chính sách mới phải là 12 ngày phép). Lỗi này xảy ra do copy-paste hoặc xuất bản sai phiên bản từ hệ thống quản lý nhân sự.

**Khắc phục:**
Tôi đã thêm một quy tắc làm sạch dựa trên nội dung (`stale_hr_policy_text`) trong `cleaning_rules.py`. Quy tắc này kiểm tra nếu `doc_id == "hr_leave_policy"` và trong chunk chứa cụm từ `"10 ngày phép năm"` thì lập tức chuyển bản ghi đó sang file `quarantine` với lý do tương ứng, nhờ đó giải quyết triệt để sự cố xung đột phiên bản.

---

## 4. Bằng chứng trước / sau (80–120 từ)

- **Trước khi xử lý (Lỗi halt):**
  ```text
  expectation[effective_date_iso_yyyy_mm_dd] OK (halt) :: non_iso_rows=0
  expectation[hr_leave_no_stale_10d_annual] FAIL (halt) :: violations=2
  PIPELINE_HALT: expectation suite failed (halt).
  ```
- **Sau khi xử lý (Chạy thành công hoàn toàn với run_id: `2026-06-10T08-51Z`):**
  ```text
  run_id=2026-06-10T08-51Z
  raw_records=247
  cleaned_records=34
  quarantine_records=213
  expectation[hr_leave_no_stale_10d_annual] OK (halt) :: violations=0
  expectation[no_junk_prefix_content] OK (halt) :: violations=0
  expectation[no_word_repetition] OK (halt) :: violations=0
  PIPELINE_OK
  ```

---

## 5. Cải tiến tiếp theo (40–80 từ)

Nếu có thêm 2 giờ làm việc, tôi sẽ tối ưu hóa quy tắc phát hiện lặp từ bằng cách sử dụng biểu thức chính quy (Regex) dạng tổng quát (ví dụ: phát hiện các từ/cụm từ lặp lại liên tiếp `\b(\w+)\b\s+\1\b`) thay vì chỉ hard-code cụm từ `"làm việc làm việc"`. Điều này giúp hệ thống tự động phát hiện mọi lỗi gõ phím lặp từ trên toàn bộ 5 nguồn tài liệu.
