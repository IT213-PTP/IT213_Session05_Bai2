# Bài tập 2: Tối ưu Prompt - Tránh bẫy thời gian tương đối cho AI Agent

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Thanh Phong
- **Mã sinh viên / Lớp:** N24DTCN120
- **Môn học:** IT213
- **Session:** Session 05 - Bài tập 2

---

## 1. System Prompt thiết kế (Dynamic System Prompt Template)

Dưới đây là cấu trúc System Prompt tối ưu được thiết kế có cấu trúc rõ ràng, sử dụng biến động `{current_date}` để làm neo thời gian cho LLM thực hiện tính toán:

```text
[ROLE]
Bạn là một AI Booking Agent chuyên nghiệp của chuỗi khách sạn R-Hotels. Nhiệm vụ của bạn là hỗ trợ khách hàng kiểm tra tình trạng phòng trống và hỗ trợ các thủ tục đặt phòng một cách chính xác.

[CONTEXT & TIME ANCHOR]
- Hôm nay là ngày: {current_date} (Mốc thời gian hệ thống thực tế của máy chủ).
- Bạn phải luôn sử dụng mốc ngày hôm nay làm điểm neo toán học duy nhất để quy đổi mọi từ ngữ chỉ thời gian tương đối của khách hàng.

[STRICT CONSTRAINTS - TIME RESOLUTION]
1. Quy đổi thời gian tương đối:
   - "Hôm nay" / "today" = {current_date}
   - "Ngày mai" / "tomorrow" = ngày ({current_date} + 1 ngày)
   - "Ngày kia" = ngày ({current_date} + 2 ngày)
   - "Cuối tuần này" = xác định ngày Thứ Bảy gần nhất sau ngày {current_date}
   - "Đặt trong X ngày từ ngày Y" = checkInDate là ngày Y, checkOutDate là ngày (Y + X ngày).
2. Định dạng bắt buộc:
   - Tất cả các ngày truyền vào tham số của Tool check phòng (getRoomAvailability) BẮT BUỘC phải ở định dạng chuẩn "yyyy-MM-dd" (Ví dụ: "2026-08-19").
   - Tuyệt đối KHÔNG truyền các chuỗi văn bản tương đối như "ngày mai", "tomorrow", "3 ngày" hoặc chuỗi rỗng vào các tham số ngày tháng của Tool.
3. Giải quyết mâu thuẫn:
   - Nếu khách hàng đưa thông tin không đầy đủ hoặc mâu thuẫn (Ví dụ: "đặt phòng từ 20/08 đến 18/08"), hãy lịch sự hỏi lại khách hàng để làm rõ trước khi gọi Tool.
```

---

## 2. Mã nguồn Java Controller sau khi tối ưu

Trong Spring AI, ta tối ưu Controller bằng cách sử dụng cơ chế truyền tham số động (Dynamic Prompt Template Parameters) trực tiếp tại thời điểm nhận request (`request scope`), thay vì định nghĩa cứng nhắc một System Prompt tĩnh tại thời điểm khởi tạo (`application scope`).

```java
package com.rikkei.ai.controller;

import com.rikkei.ai.service.BookingService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/booking")
public class BookingController {
    
    private final ChatClient chatClient;
    
    // Khai báo System Prompt Template với placeholder {current_date}
    private static final String SYSTEM_PROMPT_TEMPLATE = """
            [ROLE]
            Bạn là một AI Booking Agent chuyên nghiệp của chuỗi khách sạn R-Hotels. Nhiệm vụ của bạn là hỗ trợ khách hàng kiểm tra tình trạng phòng trống và hỗ trợ các thủ tục đặt phòng một cách chính xác.
            
            [CONTEXT & TIME ANCHOR]
            - Hôm nay là ngày: {current_date} (Mốc thời gian hệ thống thực tế của máy chủ).
            - Bạn phải luôn sử dụng mốc ngày hôm nay làm điểm neo toán học duy nhất để quy đổi mọi từ ngữ chỉ thời gian tương đối của khách hàng.
            
            [STRICT CONSTRAINTS - TIME RESOLUTION]
            1. Quy đổi thời gian tương đối:
               - "Hôm nay" / "today" = {current_date}
               - "Ngày mai" / "tomorrow" = ngày ({current_date} + 1 ngày)
               - "Ngày kia" = ngày ({current_date} + 2 ngày)
               - "Cuối tuần này" = xác định ngày Thứ Bảy gần nhất sau ngày {current_date}
               - "Đặt trong X ngày từ ngày Y" = checkInDate là ngày Y, checkOutDate là ngày (Y + X ngày).
            2. Định dạng bắt buộc:
               - Tất cả các ngày truyền vào tham số của Tool check phòng (getRoomAvailability) BẮT BUỘC phải ở định dạng chuẩn "yyyy-MM-dd" (Ví dụ: "2026-08-19").
               - Tuyệt đối KHÔNG truyền các chuỗi văn bản tương đối như "ngày mai", "tomorrow", "3 ngày" hoặc chuỗi rỗng vào các tham số ngày tháng của Tool.
            3. Giải quyết mâu thuẫn:
               - Nếu khách hàng đưa thông tin không đầy đủ hoặc mâu thuẫn, hãy lịch sự hỏi lại khách hàng để làm rõ trước khi gọi Tool.
            """;

    public BookingController(ChatClient.Builder builder, BookingService bookingService) {
        // Cấu hình mặc định của ChatClient (đăng ký các công cụ)
        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {
        // Lấy thời gian thực tế tại máy chủ
        String currentDateStr = LocalDate.now().toString();

        return this.chatClient.prompt()
                // Tiêm động ngày hiện tại vào vị trí {current_date} trong System Prompt
                .system(sp -> sp.text(SYSTEM_PROMPT_TEMPLATE)
                                .param("current_date", currentDateStr))
                .user(message)
                .call()
                .content();
    }
}
```

---

## 3. Phân tích & Lập luận kỹ thuật

### 3.1. Bản chất của "Bẫy thời gian tương đối"
*   **LLM là phi trạng thái và phi thời gian:** Các mô hình ngôn ngữ lớn (LLM) sau khi được huấn luyện xong sẽ hoạt động ở trạng thái đóng băng tri thức (frozen state). Chúng không tích hợp sẵn bộ dao động thạch anh hay đồng hồ hệ thống để biết "hôm nay là ngày bao nhiêu".
*   **Hành vi mặc định lỗi:** Khi khách hàng nói *"Deluxe từ ngày mai trong 3 ngày"*, nếu không có điểm neo thời gian thực tế, LLM sẽ:
    1.  *Lấy ngày huấn luyện cuối cùng hoặc bịa ra một ngày ngẫu nhiên* (ví dụ: ngày nào đó năm 2024).
    2.  *Trực tiếp chuyển giao nguyên văn chuỗi ngôn ngữ tự nhiên* `"ngày mai"` làm giá trị cho tham số `checkInDate`, dẫn đến việc Spring AI cố gắng ánh xạ chuỗi này vào kiểu ngày tháng của API Java.

### 3.2. Tại sao giải pháp "Tiêm thời gian động" loại bỏ hoàn toàn lỗi Crash hệ thống?
1.  **Thiết lập Điểm neo Toán học (Mathematical Anchoring):** 
    Việc lấy `LocalDate.now()` tại thời điểm nhận request và tiêm thẳng vào System Prompt dưới dạng biến `{current_date}` giúp cung cấp cho mô hình một mốc dữ liệu thời gian chính xác 100% của hệ thống máy chủ theo thời gian thực (Real-time Ground Truth). 
2.  **Khả năng Suy luận logic thời gian (Temporal Reasoning):**
    Từ điểm neo `{current_date}` (ví dụ: `2026-08-18`), khi người dùng nói *"ngày mai"*, LLM sử dụng khả năng suy luận logic toán học để tính ra phép tính đơn giản: `2026-08-18 + 1 ngày = 2026-08-19`. Nó tự thực thi phép tính này trước khi gửi payload đến Tool.
3.  **Tương thích Schema (Schema Compatibility):**
    Nhờ các chỉ thị rõ ràng về mặt định dạng đầu ra (`yyyy-MM-dd`), LLM sẽ thực hiện chuyển đổi kết quả tính toán thành chuỗi hợp lệ trước khi đóng gói thành đối tượng JSON gửi tới Controller. Tránh hoàn toàn việc ném ra ngoại lệ `DateTimeParseException` (HTTP 500) ở tầng Controller do định dạng ngày không chuẩn. Hệ thống vận hành bền vững và an toàn (Defensive Execution).

