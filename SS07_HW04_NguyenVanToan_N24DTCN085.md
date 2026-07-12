# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án

**Chọn: Phương án B**

---

# 2. Phân tích

Phương án **B** là lựa chọn tối ưu nhất vì áp dụng đầy đủ các thành phần của một prompt kiểm thử chuyên nghiệp:

- **Role (Vai trò):** Yêu cầu AI đóng vai Senior QA Engineer giúp tập trung vào góc nhìn kiểm thử.
- **Goal (Mục tiêu):** Viết unit test cho `PasswordValidator`.
- **Constraint (Ràng buộc):**
  - Sử dụng JUnit 5.
  - Dùng `@ParameterizedTest`.
  - Bao phủ toàn bộ các trường hợp biên (Edge Cases).
- **Format (Định dạng):** Trả về mã nguồn Java hoàn chỉnh kèm giải thích.

Prompt này giúp AI tạo bộ test đầy đủ, dễ mở rộng và có khả năng phát hiện lỗi logic trong nhiều trường hợp khác nhau.

---

## 3. Vì sao không chọn A?

Prompt A quá chung chung:

- Không yêu cầu sử dụng JUnit 5.
- Không yêu cầu Parameterized Test.
- Không chỉ rõ các trường hợp biên cần kiểm thử.
- AI có thể chỉ viết vài test đơn giản và bỏ sót nhiều trường hợp quan trọng.

---

## 4. Vì sao không chọn C?

Prompt C đi sai mục tiêu của đề bài.

Đề yêu cầu **viết unit test**, nhưng Prompt C lại yêu cầu viết lại `PasswordValidator`.

Ngoài ra, việc rút gọn regex không thể thay thế việc kiểm thử. Unit test vẫn cần thiết để đảm bảo mã nguồn hoạt động đúng trong mọi trường hợp.

---

# 5. Mã nguồn JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

class PasswordValidatorTest {

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc@1234",
            "Password@1",
            "Java#2024",
            "Strong$Pass9"
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldReturnFalseForNullOrEmptyPassword(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@",          // quá ngắn
            "Abcdefg",       // thiếu số và ký tự đặc biệt
            "abcdefg1@",     // thiếu chữ hoa
            "ABCDEFG1@",     // thiếu chữ thường
            "Abcdefgh@",     // thiếu số
            "Abcdefg12",     // thiếu ký tự đặc biệt
            "Abc 123@",      // chứa khoảng trắng
            "Abcdefghijklmnopqrstu1@" // quá dài (21 ký tự)
    })
    void shouldReturnFalseForInvalidPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }
}
```

---

## 6. Kết luận

Phương án **B** là lựa chọn tốt nhất vì:

- Xác định rõ vai trò của AI.
- Đưa ra mục tiêu và ràng buộc cụ thể.
- Yêu cầu sử dụng **JUnit 5 Parameterized Test**.
- Bao phủ đầy đủ các **Edge Cases** như `null`, chuỗi rỗng, khoảng trắng, quá ngắn, quá dài và thiếu từng thành phần bắt buộc.

Nhờ đó AI có thể sinh ra bộ test đầy đủ, chính xác và phù hợp với tiêu chuẩn kiểm thử trong các dự án Java thực tế.