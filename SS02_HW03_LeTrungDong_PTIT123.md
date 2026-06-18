## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

### 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination) của AI

Hiện tượng AI bị ảo giác và tự bịa ra phương thức `StringUtils.hasSpecialCharacters()` khi bị "mớm mồi" xuất phát từ các nguyên lý kỹ thuật sau:

* **Bản chất của Mô hình ngôn ngữ lớn (LLM):** AI hoạt động dựa trên cơ chế xác suất thống kê để dự đoán từ tiếp theo (Next-token prediction). Nó không thực sự "suy nghĩ" hay có một trình biên dịch ngầm để kiểm tra xem code có chạy được hay không.
* **Tác động của kỹ thuật "Mớm mồi" (Biased Prompting):** Khi cấu trúc prompt khẳng định chắc chắn rằng *"hãy viết code sử dụng phương thức `StringUtils.hasSpecialCharacters()`"*, AI sẽ ưu tiên tuân thủ chỉ thị của người dùng hơn là tính xác thực của dữ liệu. Do từ khóa `StringUtils` thường đi kèm với các hàm kiểm tra chuỗi, AI sẽ tự động "nối chuỗi" các token có xác suất cao và sinh ra một hàm trông có vẻ rất hợp lý để làm hài lòng người dùng.
* **Sự thiếu hụt trong tập dữ liệu huấn luyện:** Thư viện Apache Commons Lang có hàng trăm hàm, và AI có thể ghi nhớ cấu trúc chung của thư viện nhưng không thể nhớ toàn bộ danh sách API một cách chính xác tuyệt đối. Khi gặp một yêu cầu quá chi tiết nhưng sai lệch, cơ chế tự động điền khuyết thông tin của AI (Pattern Matching) sẽ kích hoạt và tạo ra thông tin giả lập (Ảo giác).

---

### 2. Nội dung Prompt sau khi tối ưu

> **Prompt tối ưu:**
> "Tôi cần viết một hàm bằng Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không (ký tự đặc biệt được định nghĩa là các ký tự không phải là chữ cái từ a-z, A-Z và không phải là chữ số từ 0-9).
>
> **Yêu cầu nghiêm ngặt chống ảo giác:**
> 1. Chỉ sử dụng các API **chính thức, đã được kiểm chứng** và có sẵn trong thư viện chuẩn JDK (Java Development Kit) hoặc các hàm thực sự tồn tại của các thư viện phổ biến (như Apache Commons Lang, Google Guava). Tuyệt đối không tự bịa ra tên phương thức.
> 2. Yêu cầu giải thích rõ ràng cơ sở giải pháp và **dẫn nguồn tài liệu chính thống** (như Javadoc của Oracle) để chứng minh giải pháp/phương thức đó thực sự tồn tại.
> 3. Hãy sinh mã nguồn Java hoàn chỉnh, sạch sẽ và tối ưu hiệu năng."

---

### 3. Đoạn mã nguồn Java hoàn chỉnh do AI sinh ra sau khi chạy thử Prompt mới

#### Cơ sở giải pháp & Dẫn nguồn tài liệu:
Giải pháp tối ưu nhất trong Java chuẩn (JDK) mà không cần phụ thuộc thư viện ngoài là sử dụng **Biểu thức chính quy (Regular Expression - Regex)** kết hợp với lớp `java.util.regex.Matcher` và `java.util.regex.Pattern`. 
* Theo tài liệu Javadoc chính thức từ Oracle dành cho lớp `Pattern`, biểu thức `[^a-zA-Z0-9]` đại diện cho một phép phủ định: tìm bất kỳ ký tự nào **không phải** là chữ cái hoặc chữ số (tức là ký tự đặc biệt).
* Phương thức `Matcher.find()` là API chính thống được Oracle cung cấp để quét chuỗi dữ liệu và tìm kiếm sự xuất hiện của biểu thức cấu hình.

#### Mã nguồn Java thực thi:

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class StringValidator {

    // Ký tự đặc biệt: Không phải chữ cái (a-z, A-Z) và không phải chữ số (0-9)
    // Biểu thức [^a-zA-Z0-9] đã được kiểm chứng theo đặc tả Javadoc của Oracle
    private static final String SPECIAL_CHAR_REGEX = "[^a-zA-Z0-9]";
    private static final Pattern PATTERN = Pattern.compile(SPECIAL_CHAR_REGEX);

    /**
     * Kiểm tra chuỗi đầu vào có chứa ký tự đặc biệt hay không.
     *
     * @param input Chuỗi văn bản cần kiểm tra
     * @return true nếu chuỗi chứa ít nhất một ký tự đặc biệt, ngược lại trả về false.
     */
    public static boolean hasSpecialCharacters(String input) {
        // Kiểm tra trường hợp biên nếu chuỗi rỗng hoặc null
        if (input == null || input.isEmpty()) {
            return false;
        }

        // Sử dụng lớp Matcher chính thức của Java chuẩn để quét chuỗi
        Matcher matcher = PATTERN.matcher(input);
        
        // Matcher.find() trả về true ngay khi phát hiện ký tự đặc biệt đầu tiên (Tối ưu hiệu năng)
        return matcher.find();
    }

    public static void main(String[] args) {
        // Thử nghiệm các ca kiểm thử (Test cases)
        String test1 = "LeTrungDongB24DTCN419";
        String test2 = "Dong_PTIT_2026!";

        System.out.println("Chuỗi 1 có ký tự đặc biệt không? " + hasSpecialCharacters(test1)); // Output: false
        System.out.println("Chuỗi 2 có ký tự đặc biệt không? " + hasSpecialCharacters(test2)); // Output: true (chứa '_' và '!')
    }
}