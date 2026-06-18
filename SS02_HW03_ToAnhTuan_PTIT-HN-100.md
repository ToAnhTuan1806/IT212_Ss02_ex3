# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## 1. Phân tích nguyên lý sinh lỗi ảo giác (Hallucination) của AI

AI có thể tạo ra lỗi ảo giác (Hallucination) khi người dùng đưa vào prompt các thông tin sai lệch hoặc giả định chưa được kiểm chứng.

Trong trường hợp này, người dùng yêu cầu AI sử dụng phương thức:

StringUtils.hasSpecialCharacters()

của thư viện Apache Commons Lang.

Tuy nhiên trong thực tế, lớp `StringUtils` của Apache Commons Lang không cung cấp phương thức `hasSpecialCharacters()`.

Khi nhận được prompt này, AI có xu hướng ưu tiên tạo ra câu trả lời phù hợp với yêu cầu của người dùng thay vì tự động kiểm tra lại sự tồn tại của API. Vì vậy AI có thể:

- Tin rằng phương thức trên tồn tại.
- Sinh ra code sử dụng phương thức không hợp lệ.
- Tạo import thư viện đúng nhưng gọi sai hàm.
- Sinh code nhìn có vẻ hợp lý nhưng gây lỗi biên dịch.

Nguyên nhân chính:

- AI học từ lượng lớn dữ liệu lập trình, trong đó có nhiều mẫu code tương tự.
- AI dự đoán câu trả lời dựa trên xác suất, không phải lúc nào cũng xác minh được tính đúng đắn của API.
- Prompt chứa thông tin sai có thể "dẫn hướng" AI đi theo giả định sai.

Vì vậy khi sử dụng AI hỗ trợ lập trình, cần thiết kế prompt có yêu cầu kiểm chứng:

- Không sử dụng API chưa chắc chắn tồn tại.
- Ưu tiên thư viện chính thức.
- Giải thích cơ sở lựa chọn phương thức.
- Cung cấp nguồn tài liệu hoặc lý do xác thực.

---

# 2. Prompt tối ưu mới

```text
Bạn là một lập trình viên Java có kinh nghiệm.

Hãy viết một hàm Java để kiểm tra một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không.

Yêu cầu:

1. Không sử dụng các phương thức hoặc API không chắc chắn tồn tại.

2. Chỉ sử dụng:
- Java Standard Library.
- Hoặc thư viện phổ biến có tài liệu chính thức.

3. Không sử dụng phương thức giả định:
StringUtils.hasSpecialCharacters()

nếu phương thức đó không tồn tại trong tài liệu chính thức.

4. Hãy giải thích:
- Phương thức hoặc API được sử dụng.
- Vì sao API đó tồn tại và phù hợp.
- Cơ sở tài liệu chính thống chứng minh API có thật.

5. Code Java phải:
- Dễ hiểu.
- Có thể chạy được.
- Xử lý chuỗi null.
- Có ví dụ kiểm thử.

Hãy trả về:
1. Phần giải thích.
2. Code Java trong khối markdown.


# 3. Code

```text
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    /**
     * Kiểm tra chuỗi có chứa ký tự đặc biệt hay không
     *
     * @param input Chuỗi cần kiểm tra
     * @return true nếu có ký tự đặc biệt, false nếu không
     */
    public static boolean hasSpecialCharacters(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        // Regex tìm ký tự không phải chữ cái hoặc chữ số
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");

        return pattern.matcher(input).find();
    }


    public static void main(String[] args) {

        String text1 = "HelloWorld";
        String text2 = "Hello@World";


        System.out.println(
                text1 + " contains special character: "
                + hasSpecialCharacters(text1)
        );


        System.out.println(
                text2 + " contains special character: "
                + hasSpecialCharacters(text2)
        );
    }
}
```