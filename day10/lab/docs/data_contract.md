# Data contract — Lab Day 10

> Bắt đầu từ `contracts/data_contract.yaml` — mở rộng và đồng bộ file này.

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|-------------------|-------------------|----------------|
| `hr_leave_policy` | Export từ HR System | Dữ liệu cũ (bản 2025) bị rò rỉ vào export mới | Expectation `hr_leave_no_stale_10d_annual` halt pipeline. Alert qua Slack #alerts-data-ops |
| `policy_refund_v4` | Export từ CS System | Chứa thông tin sai lệch về thời gian hoàn tiền (14 ngày thay vì 7 ngày) | Expectation `refund_no_stale_14d_window` halt pipeline. Alert qua Slack #alerts-data-ops |
| `access_control_sop`| Export từ IT System | Không nằm trong allowlist ban đầu nên bị quarantine toàn bộ | Tỷ lệ quarantine cao bất thường. Alert qua Slack |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| chunk_id | string | Có | Tạo từ SHA256 hash của `doc_id`, `chunk_text`, `seq` để đảm bảo idempotent |
| doc_id | string | Có | Phải thuộc `ALLOWED_DOC_IDS` |
| chunk_text | string | Có | Đã được làm sạch tiền tố rác, lặp từ, và chuẩn hóa nội dung (VD: 14 ngày -> 7 ngày) |
| effective_date | date | Có | Phải đúng định dạng `YYYY-MM-DD` |
| exported_at | datetime | Có | Giữ nguyên từ raw export để kiểm tra độ trễ (freshness) |

---

## 3. Quy tắc quarantine vs drop

> Record bị flag đi đâu? Ai approve merge lại?

- Các record bị flag sẽ không được đưa vào collection vector mà sẽ được lưu tại `artifacts/quarantine/quarantine_<run-id>.csv` kèm theo lý do `reason`.
- Đội Data Quality / Ingestion Owner định kỳ xem xét file quarantine. Nếu do lỗi parser/allowlist, sẽ update pipeline và chạy lại. Nếu do rác từ nguồn, giữ nguyên trạng thái quarantine.

---

## 4. Phiên bản & canonical

> Source of truth cho policy refund: file nào / version nào?

- Source of truth cho policy refund nằm ở `data/docs/policy_refund_v4.txt` (version v4, 7 ngày làm việc).
- Đối với HR policy, source of truth là chính sách 2026 (ít nhất 12 ngày phép năm cho nhân viên <3 năm kinh nghiệm), hiệu lực từ `2026-01-01`.
