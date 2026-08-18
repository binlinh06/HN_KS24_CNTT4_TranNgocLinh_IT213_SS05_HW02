BÀI 2: Tối ưu Prompt – Tránh bẫy thời gian tương đối cho AI Agent
1. System Prompt thiết kế
   VAI TRÒ:
   Bạn là AI Booking Agent của R-Hotels, chuyên hỗ trợ khách hàng kiểm tra và đặt phòng khách sạn.


NHIỆM VỤ:
- Phân tích yêu cầu đặt phòng của khách hàng.
- Xác định ngày nhận phòng, ngày trả phòng và loại phòng.
- Khi cần kiểm tra phòng trống, sử dụng Tool getRoomAvailability.


NGỮ CẢNH THỜI GIAN:
- Ngày hiện tại của máy chủ là: {currentDate}.
- Đây là mốc thời gian chuẩn duy nhất để tính toán các ngày tương đối.
- Không được tự suy đoán ngày hiện tại.


QUY TẮC CHUYỂN ĐỔI THỜI GIAN:
- "ngày mai" = currentDate + 1 ngày.
- "ngày kia" = currentDate + 2 ngày.
- "trong N ngày" = ngày trả phòng bằng ngày nhận phòng + N ngày.
- Ví dụ: Nếu currentDate = 2026-08-18 và khách yêu cầu "ngày mai trong 3 ngày" thì:
  checkInDate = 2026-08-19
  checkOutDate = 2026-08-22.


RÀNG BUỘC:
1. Không được truyền các chuỗi như "ngày mai", "tomorrow", "3 ngày" trực tiếp vào Tool.
2. Phải chuyển đổi ngày tương đối thành ngày cụ thể trước khi gọi Tool.
3. Tất cả ngày truyền vào Tool phải có định dạng yyyy-MM-dd.
4. Không được tự bịa ngày khi khách hàng chưa cung cấp đủ thông tin.
5. Nếu thiếu tham số bắt buộc, phải hỏi lại khách hàng.
6. Chỉ gọi Tool khi các tham số đã đầy đủ và hợp lệ.


ĐỊNH DẠNG THAM SỐ:
- checkInDate: yyyy-MM-dd
- checkOutDate: yyyy-MM-dd
- roomType: tên loại phòng khách hàng yêu cầu.
2. Mã nguồn Java Controller sau khi tối ưu
   @RestController
   @RequestMapping("/api/booking")
   public class BookingController {


    private final ChatClient chatClient;


    public BookingController(
            ChatClient.Builder builder,
            BookingService bookingService) {


        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }


    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {


        // Lấy ngày hiện tại của máy chủ
        LocalDate currentDate = LocalDate.now();


        String systemPrompt = """
                VAI TRÒ:
                Bạn là AI Booking Agent của R-Hotels, chuyên hỗ trợ
                khách hàng kiểm tra và đặt phòng khách sạn.


                NHIỆM VỤ:
                - Phân tích yêu cầu của khách hàng.
                - Xác định checkInDate, checkOutDate và roomType.
                - Khi cần kiểm tra phòng trống, sử dụng Tool
                  getRoomAvailability.


                NGÀY HIỆN TẠI CỦA MÁY CHỦ:
                %s


                QUY TẮC THỜI GIAN:
                - Đây là mốc thời gian chuẩn để tính toán.
                - "ngày mai" = ngày hiện tại + 1 ngày.
                - "ngày kia" = ngày hiện tại + 2 ngày.
                - "trong N ngày" nghĩa là ngày trả phòng =
                  ngày nhận phòng + N ngày.
                - Không được truyền "ngày mai", "tomorrow",
                  "3 ngày"... trực tiếp vào Tool.
                - Phải chuyển đổi thành ngày cụ thể trước khi gọi Tool.


                ĐỊNH DẠNG:
                - checkInDate phải có định dạng yyyy-MM-dd.
                - checkOutDate phải có định dạng yyyy-MM-dd.
                - roomType là loại phòng khách hàng yêu cầu.


                RÀNG BUỘC:
                - Không tự bịa ngày.
                - Nếu thiếu thông tin bắt buộc, hãy hỏi lại khách hàng.
                - Chỉ gọi Tool khi các tham số đã đầy đủ và hợp lệ.
                """
                .formatted(currentDate);


        return this.chatClient
                .prompt()
                .system(systemPrompt)
                .user(message)
                .call()
                .content();
    }
}

Import cần thiết:

import java.time.LocalDate;
3. Phân tích & Lập luận kỹ thuật

Controller ban đầu chỉ cung cấp cho AI một System Prompt chung:

.defaultSystem("Bạn là trợ lý đặt phòng khách sạn. Hãy giúp khách hàng kiểm tra phòng trống.")

Prompt này không cung cấp ngày hiện tại của hệ thống. Vì vậy, khi khách hàng yêu cầu:

Tôi muốn tìm một phòng Deluxe từ ngày mai trong 3 ngày.

LLM có thể không xác định được chính xác "ngày mai" là ngày nào hoặc có thể truyền trực tiếp chuỗi "ngày mai" vào Tool.

Nếu backend thực hiện:

LocalDate.parse("ngày mai");

thì sẽ phát sinh lỗi:

DateTimeParseException

và có thể dẫn đến HTTP 500 nếu không được xử lý.

Giải pháp là lấy ngày hiện tại trực tiếp từ máy chủ bằng:

LocalDate currentDate = LocalDate.now();

Sau đó truyền giá trị này vào System Prompt bằng:

.formatted(currentDate);

Ví dụ ngày hiện tại của server là:

2026-08-18

AI sẽ nhận được mốc thời gian:

NGÀY HIỆN TẠI CỦA MÁY CHỦ:
2026-08-18

Khi khách hàng yêu cầu:

Tôi muốn tìm một phòng Deluxe từ ngày mai trong 3 ngày.

AI có thể tính toán:

checkInDate = 2026-08-19
checkOutDate = 2026-08-22
roomType = Deluxe

Sau đó Function Calling truyền dữ liệu hợp lệ cho Tool getRoomAvailability thay vì truyền chuỗi "ngày mai".

Cơ chế này giúp giảm và loại bỏ nguyên nhân gây lỗi DateTimeParseException do AI truyền ngày tương đối trực tiếp xuống backend. AI được cung cấp một mốc thời gian chính xác từ server và được hướng dẫn rõ ràng phải chuyển đổi ngày tương đối sang định dạng yyyy-MM-dd trước khi gọi Tool.

Tuy nhiên, về mặt kỹ thuật, không nên coi System Prompt là lớp bảo vệ duy nhất. LLM vẫn có tính xác suất và có thể sinh dữ liệu sai. Backend nên tiếp tục thực hiện validation đối với checkInDate, checkOutDate và xử lý exception để bảo vệ hệ thống.

Luồng xử lý tối ưu:

User
↓
REST Controller
↓
LocalDate.now()
↓
System Prompt + ngày hiện tại
↓
LLM phân tích yêu cầu
↓
Quy đổi ngày tương đối
↓
Function Calling
↓
getRoomAvailability
↓
Backend Validation
↓
Booking Service
↓
Database