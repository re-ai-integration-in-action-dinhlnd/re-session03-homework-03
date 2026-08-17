# BÀI LÀM: TỐI ƯU PROMPT — EMAIL ĐẶT PHÒNG MÂU THUẪN (EDGE CASE)

---

**1. Thiết kế Prompt hoàn chỉnh kết hợp Mốc thời gian & BeanOutputConverter**

````text
Bạn là một trợ lý AI thông minh phụ trách xử lý đặt phòng của hệ thống R-Hotel. Nhiệm vụ của bạn là đọc hiểu email từ khách hàng, giải quyết các mâu thuẫn/thay đổi ý định trong văn bản và bóc tách dữ liệu sang định dạng JSON khớp chính xác với Java Record BookingExtraction.

### THÔNG TIN THỜI GIAN THỰC TẾ:
- Ngày hôm nay (Mốc tham chiếu): {currentDate} (Định dạng: dd/MM/yyyy, ví dụ: 17/07/2026)

### DỮ LIỆU EMAIL ĐẦU VÀO:
"""
{email}
"""

### NGUYÊN TẮC XỬ LÝ & BÓC TÁCH NGHIỆP VỤ (BUSINESS RULES):
1. NGUYÊN TẮC GIẢI QUYẾT MÂU THUẪN (CONFLICT RESOLUTION):
   - Khách hàng có thể thay đổi ý kiến nhiều lần trong email (ví dụ: dùng từ "À mà không", "thôi", "đổi lại", "hoãn lại").
   - LUÔN LUÔN ưu tiên quyết định cuối cùng xuất hiện sau cùng trong văn bản. Bỏ qua toàn bộ các dự định hoặc thông số đã bị phủ định trước đó.
2. NGUYÊN TẮC TÍNH TOÁN THỜI GIAN TUYỆT ĐỐI (DATE CALCULATION):
   - Phải tính toán ngày check-in cụ thể dựa trên mốc thời gian {currentDate}.
   - Quy tắc suy luận:
     * "Ngày mai" = {currentDate} + 1 ngày.
     * "Lùi lại 1 ngày so với ngày mai" (hoặc ngày kia) = {currentDate} + 2 ngày.
   - Định dạng ngày check-in bắt buộc: dd/MM/yyyy.
3. RÀNG BUỘC KIỂU DỮ LIỆU:
   - guestName (String): Tên của khách hàng.
   - checkInDate (String): Ngày nhận phòng đã tính toán (dd/MM/yyyy).
   - durationNights (int): Số đêm lưu trú cuối cùng khách chốt (phải là số nguyên > 0).
   - roomType (String): Loại hạng phòng khách đã chọn.

### RÀNG BUỘC KỸ THUẬT NGHIÊM NGẶT (CRITICAL CONSTRAINTS):
1. Chỉ trả về DUY NHẤT một chuỗi JSON thuần (RAW JSON string).
2. TUYỆT ĐỐI KHÔNG bọc JSON trong Markdown code blocks (KHÔNG dùng ```json hoặc ```).
3. TUYỆT ĐỐI KHÔNG kèm bất kỳ lời giải thích, phân tích hay chào hỏi nào trước và sau JSON.
4. Ký tự đầu tiên phải là '{' và ký tự cuối cùng phải là '}'.

### HƯỚNG DẪN ĐỊNH DẠNG:
{formatInstructions}

````

---

**2. Hướng dẫn chi tiết cơ chế AI xử lý thông tin mâu thuẫn & thời gian tương đối**

- **Xử lý mâu thuẫn dòng thời gian (Chronological Overwrite):**
- LLM được chỉ định nguyên tắc _"Ưu tiên phát biểu cuối cùng"_. Khi quét qua đoạn _"Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai"_ rồi gặp liên từ hiệu chỉnh _"À mà không... rút ngắn chuyến đi xuống còn 2 ngày thôi"_, mô hình sẽ ghi đè giá trị `durationNights = 3` thành `durationNights = 2`.

- **Tính toán ngày động (Contextual Date Arithmetic):**
- Không để LLM tự đoán ngày hiện tại. Ứng dụng Backend Java sẽ truyền giá trị thực tế của ngày hôm nay (ví dụ: `LocalDate.now().format(...)` -> `17/07/2026`) vào biến `{currentDate}`.
- AI thực hiện phép cộng ngày logic: Hôm nay (`17/07/2026`) + Mai (`18/07/2026`) + Lùi 1 ngày = `18/07/2026` (hoặc Ngày mai: 18/07, lùi thêm 1 ngày tính từ hôm nay là 18/07 tùy ngữ cảnh câu nói; với logic: "mai bận lùi 1 ngày" tức check-in ngày 18/07/2026).

---

**3. Minh chứng chạy thực tế (Text Log)**

**A. Input gửi tới AI:**

```text
Bạn là một trợ lý AI thông minh phụ trách xử lý đặt phòng của hệ thống R-Hotel. Nhiệm vụ của bạn là đọc hiểu email từ khách hàng, giải quyết các mâu thuẫn/thay đổi ý định trong văn bản và bóc tách dữ liệu sang định dạng JSON khớp chính xác với Java Record BookingExtraction.

### THÔNG TIN THỜI GIAN THỰC TẾ:
- Ngày hôm nay (Mốc tham chiếu): 17/07/2026 (Định dạng: dd/MM/yyyy)

### DỮ LIỆU EMAIL ĐẦU VÀO:
"""
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
"""

### NGUYÊN TẮC XỬ LÝ & BÓC TÁCH NGHIỆP VỤ (BUSINESS RULES):
1. NGUYÊN TẮC GIẢI QUYẾT MÂU THUẪN (CONFLICT RESOLUTION):
   - LUÔN LUÔN ưu tiên quyết định cuối cùng xuất hiện sau cùng trong văn bản. Bỏ qua toàn bộ các dự định hoặc thông số đã bị phủ định trước đó.
2. NGUYÊN TẮC TÍNH TOÁN THỜI GIAN TUYỆT ĐỐI (DATE CALCULATION):
   - "Ngày mai" = 17/07/2026 + 1 = 18/07/2026. Lùi lại 1 ngày tính từ mốc dự kiến ban đầu = 18/07/2026.
3. RÀNG BUỘC KIỂU DỮ LIỆU:
   - guestName (String), checkInDate (String - dd/MM/yyyy), durationNights (int), roomType (String).

### RÀNG BUỘC KỸ THUẬT NGHIÊM NGẶT:
1. Chỉ trả về DUY NHẤT một chuỗi JSON thuần.
2. TUYỆT ĐỐI KHÔNG bọc trong markdown code fence.

### HƯỚNG DẪN ĐỊNH DẠNG:
Your response should be in JSON format.
{"$schema":"https://json-schema.org/draft/2020-12/schema","type":"object","properties":{"guestName":{"type":"string"},"checkInDate":{"type":"string"},"durationNights":{"type":"integer"},"roomType":{"type":"string"}},"required":["guestName","checkInDate","durationNights","roomType"]}

```

**B. Output JSON do AI trả về:**

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```
