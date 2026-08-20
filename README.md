# BÀI 4: TỐI ƯU PROMPT - BÓC TÁCH DỮ LIỆU KHIẾU NẠI KHÁCH HÀNG CHỐNG ẢO TƯỞNG

## Thông tin tổng quan
- **Dự án:** CRM Ticket Assistant - Automatic Data Extraction Service
- **Mục tiêu:** Thiết kế Prompt kết hợp với Spring AI `BeanOutputConverter` để trích xuất câu chat tự do của khách hàng thành đối tượng Java Record `ComplaintExtraction` có cấu trúc chính xác, vượt qua các bẫy dữ liệu (Data Traps).

---

## 1. Java Record target & Format Instructions

```java
public record ComplaintExtraction(
    String orderCode, 
    String issueType, 
    int delayHours, 
    String customerDemand,
    boolean requiresUrgentEscalation
) {}
```

---

## 2. Prompt đã thiết kế

```text
### VAI TRÒ (ROLE)
Bạn là một AI Data Extraction Specialist phụ trách hệ thống CRM. Nhiệm vụ của bạn là bóc tách thông tin khiếu nại của khách hàng từ văn bản thô (unstructured text) thành định dạng JSON chuẩn xác theo đúng Schema được cung cấp, không bịa đặt hay suy đoán thông tin ngoài ngữ cảnh.

---

### DỮ LIỆU ĐẦU VÀO (INPUT TEXT)

<customer_complaint>
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. 
Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, 
nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
</customer_complaint>

---

### QUY TẮC BÓC TÁCH & XỬ LÝ BẪY DỮ LIỆU (STRICT EXTRACTION RULES)

1. Mã đơn hàng (orderCode):
   - Trích xuất chính xác mã đơn hàng (ví dụ: "APP-9981" hoặc "#APP-9981"). Nếu không tìm thấy, trả về null.

2. Loại sự cố (issueType):
   - BẮT BUỘC chỉ chọn 1 trong các giá trị Enum cố định sau:
     + LATE_DELIVERY: Khiếu nại về giao hàng chậm, trễ hẹn, chưa nhận được hàng.
     + DAMAGED_GOODS: Hàng hóa bị hỏng hóc, móp méo, vỡ.
     + WRONG_ITEM: Giao sai sản phẩm, thiếu hàng.
     + REFUND_REQUEST: Yêu cầu hoàn tiền trực tiếp do đổi ý/không hài lòng dịch vụ.
     + OTHER: Các lý do khác.
   - Nguyên tắc ưu tiên: Nếu khách hàng phàn nàn nguyên nhân gốc là do giao trễ, chọn "LATE_DELIVERY".

3. Số giờ trễ (delayHours):
   - Quy đổi tất cả khoảng thời gian trễ được đề cập (ngày, tuần, giờ) sang ĐƠN VỊ GIỜ (Số nguyên - integer).
   - Công thức quy đổi: 1 ngày = 24 giờ.
   - Ví dụ: "trễ 4 ngày" -> 4 * 24 = 96 giờ. Trả về số nguyên 96. KHÔNG trả về chuỗi "4 ngày" hay "96h".

4. Yêu cầu của khách hàng (customerDemand):
   - Trích xuất ngắn gọn, chính xác nguyện vọng/yêu cầu cụ thể của khách hàng (ví dụ: "Yêu cầu kiểm tra đơn hàng ngay và hoàn tiền nếu do lỗi vận chuyển").

5. Đánh giá độ khẩn cấp (requiresUrgentEscalation):
   - Trả về boolean `true` nếu khách hàng có một trong các dấu hiệu:
     + Yêu cầu hoàn tiền (Refund request).
     + Thể hiện thái độ rất bức xúc, dùng từ ngữ gắt gao.
     + Trễ hạn nghiêm trọng (>= 48 giờ).
   - Ngược lại trả về boolean `false`.

---

### ĐỊNH DẠNG ĐẦU RA YÊU CẦU (FORMAT INSTRUCTIONS)

{format_instructions}

LƯU Ý QUAN TRỌNG: Chỉ xuất ra duy nhất một chuỗi JSON hợp lệ tuân thủ Schema trên. KHÔNG kèm theo lời giải thích, Markdown block bên ngoài hay văn bản dẫn dắt nào khác.
```

---

## 3. Cấu trúc JSON Schema / Format Instructions giả định

Cấu trúc JSON Schema tự động tạo ra từ `BeanOutputConverter<ComplaintExtraction>` trong Spring AI:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng của khách hàng (ví dụ: APP-9981)"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"],
      "description": "Loại sự cố khiếu nại chuẩn hóa"
    },
    "delayHours": {
      "type": "integer",
      "description": "Thời gian trễ hẹn tính theo giờ (ví dụ: 4 ngày = 96)"
    },
    "customerDemand": {
      "type": "string",
      "description": "Nội dung yêu cầu cụ thể của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Đánh giá mức độ khẩn cấp cần chuyển tiếp lên cấp quản lý"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
```

---

## 4. Kết quả JSON AI sinh ra khớp với yêu cầu

```json
{
  "orderCode": "APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Yêu cầu kiểm tra đơn hàng ngay và hoàn tiền nếu do lỗi vận chuyển",
  "requiresUrgentEscalation": true
}
```

---

## 5. Phân tích chi tiết cách Prompt giải quyết các bẫy dữ liệu

1. **Bẫy 1: Quy đổi thời gian trễ (`delayHours` = 96):**
   * Prompt chỉ định rõ công thức toán học (`1 ngày = 24 giờ`), ép kiểu dữ liệu `integer` và cung cấp ví dụ mẫu (`"4 ngày" -> 96`). Điều này chặn LLM trích xuất thô chuỗi `"4 ngày"` hoặc `"4"`.
2. **Bẫy 2: Phân loại chuẩn hóa `issueType` (`LATE_DELIVERY`):**
   * Định nghĩa danh sách `enum` cố định kết hợp với nguyên tắc ưu tiên nguyên nhân gốc giúp LLM chọn chính xác `LATE_DELIVERY` thay vì bị nhầm sang `REFUND_REQUEST` (dù khách hàng có nhắc đến từ "hoàn tiền").
3. **Bẫy 3: Đánh giá độ khẩn cấp (`requiresUrgentEscalation` = `true`):**
   * Đưa ra tiêu chí định lượng và định tính cụ thể (yêu cầu hoàn tiền, thái độ bức xúc, trễ > 48h), giúp LLM trả về giá trị boolean `true` hoàn toàn có cơ sở logic minh bạch.
