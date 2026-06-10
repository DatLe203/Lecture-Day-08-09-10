# Kiến trúc pipeline — Lab Day 10

**Nhóm:** Lê Đạt (Cá nhân tự thực hiện)  
**Cập nhật:** 2026-06-10

---

## 1. Sơ đồ luồng (ASCII / Mermaid diagram)

```mermaid
graph TD
    A[Raw Export: CSV] -->|Read & Parse| B(Ingestion)
    B -->|Check ALLOWED_DOC_IDS| C{Cleaning & Transform}
    C -->|Normal - Valid| D[Deduplication & Cleaned Rows]
    C -->|Invalid date / Unknown Doc / Repetition / Stale HR| E[Quarantine CSV]
    
    D -->|Validate Quality| F{Expectation Suite}
    F -->|Halt if FAIL| G[Pipeline Halted / SysExit]
    F -->|Pass / Skip| H[Embed & Vector DB: ChromaDB]
    
    H -->|Upsert by stable chunk_id| I[(Collection: day10_kb)]
    H -->|Prune stale IDs| I
    
    I -->|Serve Context| J[RAG Agent / serving Day 09]
    
    %% Monitoring & Metadata points
    B -.->|Logs & Freshness SLA check| K[Manifest JSON]
    D -.->|Assign Run ID| K
    H -.->|Record run_timestamp| K
```

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner nhóm |
|------------|-------|--------|--------------|
| Ingest | `data/raw/policy_export_dirty.csv` | List các records thô dưới dạng python dictionary | Lê Đạt |
| Transform | List records thô | Cleaned rows (34 dòng) & Quarantine list (213 dòng) | Lê Đạt |
| Quality | Cleaned rows | Expectation results (Pass/Fail) & Halt signal | Lê Đạt |
| Embed | Cleaned rows, `CHROMA_DB_PATH` | Vector store ChromaDB (`day10_kb`) & Prune count | Lê Đạt |
| Monitor | Manifest JSON, SLA hours (24h) | Trạng thái Freshness (PASS/WARN/FAIL) | Lê Đạt |

---

## 3. Idempotency & rerun

- **Cơ chế Idempotency:** Mỗi chunk văn bản được gán một `chunk_id` duy nhất dựa trên hàm băm SHA256: `f"{doc_id}|{chunk_text}|{seq}"`.
- **Rerun safety:** Khi chạy lại pipeline nhiều lần, ChromaDB sẽ thực hiện thao tác **upsert** (nếu `chunk_id` đã tồn tại thì cập nhật vector, nếu chưa thì thêm mới). Do đó không xảy ra hiện tượng nhân đôi (duplicate) vector.
- **Pruning:** Để tránh rác dữ liệu từ các bản chạy trước còn sót lại, hệ thống sẽ thực hiện quét toàn bộ `ids` hiện có trong collection, so sánh với danh sách `chunk_id` của bản chạy sạch hiện tại và xóa các id thừa (`embed_prune_removed`).

---

## 4. Liên hệ Day 09

- Pipeline này cung cấp cơ sở tri thức sạch (Gold Dataset) cho các Agent ở Day 09.
- Thay vì truy xuất trực tiếp từ file văn bản tĩnh hoặc các file export thô chứa nhiều bản cũ (mâu thuẫn thông tin hoàn tiền, ngày nghỉ phép, v.v.), Agent Day 09 sẽ truy vấn qua ChromaDB (collection `day10_kb`) đã qua xử lý ETL. Việc này đảm bảo Agent luôn nhận được context chính xác và có hiệu lực mới nhất để trả lời user.

---

## 5. Rủi ro đã biết

- **Độ trễ dữ liệu nguồn:** Hệ thống thô export dữ liệu không đều đặn khiến kiểm tra `freshness` thường xuyên cảnh báo FAIL nếu hệ thống nguồn bị treo.
- **Lỗi mạng khi tải model nhúng:** Nếu môi trường chạy offline, thư viện `SentenceTransformers` sẽ không tải được weights cho model `all-MiniLM-L6-v2`, gây crash pipeline ở bước Embed.
- **Tiền tố rác phát sinh mẫu mới:** Các quy tắc regex/content match hiện tại đang dựa trên các pattern đã biết (`"Nội dung không rõ ràng:"`, `"!!!"`). Nếu nguồn xuất hiện các tiền tố lỗi mới, chúng sẽ lọt qua lưới lọc vào Vector DB.
