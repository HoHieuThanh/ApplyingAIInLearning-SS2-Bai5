##### **1. Bối cảnh và ý đồ thiết kế quy trình**



Mục tiêu của quy trình là không chỉ dùng AI để sinh mã nguồn (Code Generation) mà còn dùng một AI thứ hai hoặc một lượt kiểm tra độc lập để kiểm toán (Audit) kết quả.



Quy trình gồm 2 bước:



Bước 1 (Code Generation): Yêu cầu AI sinh lớp TicketValidator theo đúng đặc tả nghiệp vụ.

Bước 2 (AI Auditing): Đóng vai kỹ sư kiểm thử độc lập, rà soát lại mã nguồn vừa sinh để phát hiện lỗi logic, lỗi biên, lỗi xử lý ngày tháng, lỗi NullPointerException và các rủi ro vận hành thực tế.



Cách làm này tuân thủ nguyên tắc AI Generate → Human/AI Verify đã học trong Lesson 5.



##### **2. Prompt sinh mã nguồn (Bước 1)**



Bạn là một Senior Java Developer.

Hãy viết lớp Java tên TicketValidator dùng để kiểm tra tính hợp lệ của mã vé xe khách GreenBus theo các quy tắc sau:

Mã vé phải bắt đầu bằng tiền tố "BUS-".

Sau đó là mã tỉnh gồm đúng 2 ký tự chữ in hoa A-Z.

Tiếp theo là dấu "-" và 6 chữ số biểu diễn ngày đi theo định dạng YYMMDD.

Ví dụ hợp lệ: BUS-HN-260615.

Yêu cầu kiểm tra đầy đủ:

Mã vé không được null.

Mã vé không được rỗng hoặc chỉ chứa khoảng trắng.

Định dạng tổng thể phải đúng.

Ngày trong mã vé phải là ngày thực tế hợp lệ.

Phải phát hiện các ngày sai như:

321332

250231

261399

Ngày đi không được nằm trong quá khứ.

Trả về boolean.

Viết đầy đủ phương thức validateTicketCode().

Viết thêm hàm main minh họa các trường hợp hợp lệ và không hợp lệ.

Giải thích ngắn gọn cách hoạt động của thuật toán.



##### **3. Prompt kiểm chứng độc lập (Bước 2)**



Bạn là một Software Auditor và Security Reviewer độc lập.

Hãy kiểm tra mã nguồn Java dưới đây với tư duy phản biện, không giả định rằng code là đúng.

Nhiệm vụ:

Tìm lỗi logic nghiệp vụ.

Tìm lỗi xử lý ngày tháng.

Tìm lỗi khi chuyển giao năm mới.

Tìm lỗi liên quan đến múi giờ hệ thống.

Tìm khả năng phát sinh NullPointerException.

Kiểm tra xem ngày 29/02 năm nhuận có được xử lý đúng không.

Kiểm tra xem code có sử dụng API ngày giờ cũ (Date, Calendar, SimpleDateFormat) hay không.

Đề xuất phiên bản tối ưu sử dụng java.time.LocalDate và DateTimeFormatter.

Nếu phát hiện lỗi, hãy giải thích nguyên nhân, ví dụ tái hiện lỗi và cung cấp mã nguồn đã sửa.

Không được chỉ nhận xét chung chung. Hãy chỉ ra chính xác vị trí có thể gây lỗi.



##### **4. Minh chứng thực tế**

4.1 Kết quả sinh mã nguồn lần đầu (Bước 1)

import java.text.SimpleDateFormat;

import java.util.Date;



public class TicketValidator {



&#x20;   public static boolean validateTicketCode(String ticketCode) {



&#x20;       if (ticketCode == null || ticketCode.trim().isEmpty()) {

&#x20;           return false;

&#x20;       }



&#x20;       if (!ticketCode.matches("^BUS-\[A-Z]{2}-\\\\d{6}$")) {

&#x20;           return false;

&#x20;       }



&#x20;       try {



&#x20;           String datePart = ticketCode.substring(7);



&#x20;           SimpleDateFormat sdf =

&#x20;                   new SimpleDateFormat("yyMMdd");



&#x20;           Date tripDate =

&#x20;                   sdf.parse(datePart);



&#x20;           Date today = new Date();



&#x20;           return !tripDate.before(today);



&#x20;       } catch (Exception e) {



&#x20;           return false;



&#x20;       }

&#x20;   }

}

4.2 Kết quả AI Auditing (Bước 2)



Các lỗi được phát hiện:



Lỗi 1: Sai vị trí cắt chuỗi

String datePart = ticketCode.substring(7);



Với:



BUS-HN-260615



substring(7) trả về:



260615



Hiện tại đúng nhưng phụ thuộc cứng vào chiều dài chuỗi.



Nên sử dụng:



String\[] parts = ticketCode.split("-");

String datePart = parts\[2];

Lỗi 2: SimpleDateFormat cho phép ngày không hợp lệ



Ví dụ:



BUS-HN-261332



có thể bị chuyển thành:



01/02/2027



thay vì báo lỗi.



Nguyên nhân:



SimpleDateFormat



mặc định là lenient.



Lỗi 3: So sánh ngày sai

Date today = new Date();



Nếu hiện tại là:



2026-06-15 15:30:00



và vé là:



2026-06-15



thì:



tripDate.before(today)



có thể trả về true.



Vé đi hôm nay bị đánh dấu là quá hạn.



Lỗi 4: Không xử lý năm nhuận chính xác



Ví dụ:



BUS-HN-240229



cần hợp lệ.



Một số cách parse cũ dễ gây lỗi khi cấu hình locale khác nhau.



Lỗi 5: API cũ



Code đang dùng:



Date

SimpleDateFormat



Đây là API legacy.



Java hiện đại khuyến nghị:



LocalDate

DateTimeFormatter

4.3 Mã nguồn cuối cùng sau kiểm duyệt

import java.time.LocalDate;

import java.time.format.DateTimeFormatter;

import java.time.format.DateTimeParseException;

import java.time.format.ResolverStyle;



public class TicketValidator {



&#x20;   private static final DateTimeFormatter FORMATTER =

&#x20;           DateTimeFormatter.ofPattern("uuMMdd")

&#x20;                   .withResolverStyle(ResolverStyle.STRICT);



&#x20;   public static boolean validateTicketCode(

&#x20;           String ticketCode

&#x20;   ) {



&#x20;       if (ticketCode == null ||

&#x20;               ticketCode.trim().isEmpty()) {

&#x20;           return false;

&#x20;       }



&#x20;       if (!ticketCode.matches(

&#x20;               "^BUS-\[A-Z]{2}-\\\\d{6}$"

&#x20;       )) {

&#x20;           return false;

&#x20;       }



&#x20;       try {



&#x20;           String\[] parts =

&#x20;                   ticketCode.split("-");



&#x20;           String datePart =

&#x20;                   parts\[2];



&#x20;           LocalDate tripDate =

&#x20;                   LocalDate.parse(

&#x20;                           datePart,

&#x20;                           FORMATTER

&#x20;                   );



&#x20;           LocalDate today =

&#x20;                   LocalDate.now();



&#x20;           return !tripDate.isBefore(today);



&#x20;       } catch (

&#x20;               DateTimeParseException |

&#x20;               ArrayIndexOutOfBoundsException e

&#x20;       ) {



&#x20;           return false;



&#x20;       }

&#x20;   }



&#x20;   public static void main(String\[] args) {



&#x20;       System.out.println(

&#x20;               validateTicketCode(

&#x20;                       "BUS-HN-260615"

&#x20;               )

&#x20;       );



&#x20;       System.out.println(

&#x20;               validateTicketCode(

&#x20;                       "BUS-SG-321332"

&#x20;               )

&#x20;       );



&#x20;       System.out.println(

&#x20;               validateTicketCode(

&#x20;                       "BUS-DN-250231"

&#x20;               )

&#x20;       );



&#x20;       System.out.println(

&#x20;               validateTicketCode(

&#x20;                       "BUS-HN-240229"

&#x20;               )

&#x20;       );

&#x20;   }

}

Kết luận



Quy trình Generate → Audit → Fix → Verify giúp phát hiện các lỗi mà AI sinh mã lần đầu thường bỏ sót, đặc biệt là lỗi ngày tháng, lỗi biên và các vấn đề liên quan đến API cũ. Việc sử dụng LocalDate, DateTimeFormatter và ResolverStyle.STRICT giúp giải pháp cuối cùng chính xác, dễ bảo trì và phù hợp với tiêu chuẩn Java hiện đại.

