# Quality report — Lab Day 10 (Cá nhân)

**run_id:** `2026-06-10T08-35Z` (GOOD) / `inject-bad` (BAD)  
**Ngày:** 2026-06-10

---

## 1. Tóm tắt số liệu

| Chỉ số | Trước (BAD / Corrupted) | Sau (GOOD / Cleaned) | Ghi chú |
|--------|-------|-----|---------|
| raw_records | 247 | 247 | Số lượng dòng thô từ CSV không đổi |
| cleaned_records | 34 | 34 | Giữ nguyên do `--no-refund-fix` chỉ đổi nội dung chunk, không thay đổi số dòng bị quarantine |
| quarantine_records | 213 | 213 | Các dòng lỗi định dạng, trùng lặp và stale HR vẫn bị quarantine |
| Expectation halt? | FAIL (Bỏ qua qua `--skip-validate`) | PASS (Không lỗi halt) | BAD chạy thành công nhờ bypass validation kiểm tra |

---

## 2. Before / after retrieval (bắt buộc)

> Hai file kết quả chi tiết nằm tại `artifacts/eval/eval_after_fix.csv` (GOOD) và `artifacts/eval/after_inject_bad.csv` (BAD).

**Câu hỏi then chốt:** refund window (`q_refund_window`)  
- **Trước (BAD / Corrupt):** 
  `q_refund_window -> policy_refund_v4 | contains_expected: yes | hits_forbidden: yes`  
  *Ghi chú:* Kết quả trả về có chứa từ khóa cấm `"14 ngày làm việc"` (stale refund window) do không áp dụng fix.
- **Sau (GOOD / Cleaned):** 
  `q_refund_window -> policy_refund_v4 | contains_expected: yes | hits_forbidden: no`  
  *Ghi chú:* Đã thay thế thành công `"7 ngày làm việc"`, không còn chứa từ khóa cấm.

**Merit (khuyến nghị):** versioning HR — `q_hr_annual_leave_under3`
- **Trước (BAD / Corrupt):**
  `q_hr_annual_leave_under3 -> hr_leave_policy | contains_expected: yes | hits_forbidden: no`
- **Sau (GOOD / Cleaned):**
  `q_hr_annual_leave_under3 -> hr_leave_policy | contains_expected: yes | hits_forbidden: no`  
  *Ghi chú:* Cả hai phiên bản đều sạch lỗi phép năm 10 ngày (bản 2025) vì quy tắc `stale_hr_policy_text` hoạt động ở tầng cleaning độc lập với cờ validate.

---

## 3. Freshness & monitor

Kết quả chạy kiểm tra độ tươi mới của dữ liệu (`freshness_check`):
```json
freshness_check=FAIL {"latest_exported_at": "2026-04-11T00:00:00", "age_hours": 1448.825, "sla_hours": 24.0, "reason": "freshness_sla_exceeded"}
```
- **Trạng thái:** **FAIL**
- **Giải thích:** SLA được đặt trong `data_contract.yaml` là 24 giờ. Tuy nhiên, thời gian export gần nhất trong tệp dữ liệu thô của hệ thống là `2026-04-11T00:00:00`, cách thời điểm hiện tại hơn 1400 giờ, vượt xa ngưỡng cho phép.

---

## 4. Corruption inject (Sprint 3)

- **Cách thức làm hỏng dữ liệu:** Chạy pipeline với cờ `--no-refund-fix --skip-validate`. Cờ `--no-refund-fix` ngăn chặn pipeline sửa đổi chuỗi `"14 ngày làm việc"` thành `"7 ngày làm việc"` trong tài liệu `policy_refund_v4`. Cờ `--skip-validate` bỏ qua việc dừng pipeline khi expectation `refund_no_stale_14d_window` phát hiện vi phạm này.
- **Cách phát hiện:** Bộ kiểm tra chất lượng RAG (`eval_retrieval.py`) quét các kết quả truy xuất và gắn cờ `hits_forbidden=yes` cho các câu hỏi liên quan đến chính sách hoàn tiền vì chứa từ khóa `"14 ngày"`.

---

## 5. Hạn chế & việc chưa làm

- Chưa tự động hóa việc đồng bộ thời gian thực cho trường `exported_at` để vượt qua bài test freshness (hiện tại dữ liệu thô bị fix cứng ở mốc tháng 4/2026).
- Quy tắc kiểm tra lặp từ và định dạng thô còn đơn giản, chưa bắt được toàn bộ các trường hợp lặp ngẫu nhiên không phải cụm từ `"làm việc làm việc"`.
