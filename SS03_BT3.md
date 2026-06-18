# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## Phân tích lý do thất bại của prompt thô

Prompt **"Code này có chạy được không?"** thất bại vì quá ngắn gọn và không xác định rõ mục tiêu kiểm tra. AI thường sẽ ưu tiên đánh giá các lỗi dễ nhận thấy như lỗi cú pháp hoặc lỗi biên dịch. Khi không được yêu cầu phân tích các trường hợp biên (edge cases), AI có thể kết luận rằng chương trình "chạy được" vì đoạn mã hoàn toàn hợp lệ về mặt cú pháp Java.

Ngoài ra, prompt này không cung cấp vai trò chuyên môn, không nêu bối cảnh kiểm thử và không yêu cầu AI tìm lỗi logic nghiệp vụ. Vì vậy AI dễ bỏ qua các trường hợp nguy hiểm như:

* `numbers == null` → gây `NullPointerException`.
* `numbers.isEmpty()` → phép chia cho 0 khi tính trung bình.
* Danh sách đầu vào không hợp lệ làm chương trình sập khi chạy thực tế.

Đây là ví dụ điển hình cho thấy một prompt thiếu ngữ cảnh và ràng buộc sẽ làm giảm khả năng phát hiện lỗi của AI.

## Prompt tối ưu mới

```text
Role:
Hãy đóng vai một Chuyên gia Kiểm thử phần mềm (QA/Tester) nhiều kinh nghiệm trong các dự án Java Enterprise.

Goal:
Phân tích đoạn mã Java dưới đây, xác định tất cả lỗi logic, lỗi xử lý dữ liệu đầu vào và các trường hợp biên có thể làm chương trình sập.

Context:
Đây là hàm tính giá trị trung bình của danh sách số nguyên. Hệ thống yêu cầu hàm phải hoạt động an toàn với mọi đầu vào và không được phát sinh lỗi ngoài ý muốn khi triển khai thực tế.

Constraint:
- Phải chỉ rõ các rủi ro có thể xảy ra.
- Phải phân tích trường hợp numbers == null.
- Phải phân tích trường hợp numbers.isEmpty().
- Sau khi phân tích, hãy sửa lại mã nguồn Java theo hướng phòng thủ (Defensive Programming).
- Nếu dữ liệu đầu vào không hợp lệ, hãy ném IllegalArgumentException với thông báo rõ ràng.
- Sinh thêm JUnit 5 test case để kiểm thử các trường hợp biên.

Format:
Trả lời theo thứ tự:
1. Danh sách lỗi phát hiện được.
2. Mã nguồn Java đã sửa.
3. Mã nguồn JUnit 5 test case.

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

## Mã nguồn Java đã sửa

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Numbers list must not be null");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Numbers list must not be empty");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

## JUnit 5 Test Case

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldCalculateAverageSuccessfully() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(10, 20, 30));

        assertEquals(20.0, result);
    }

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(null)
                );

        assertEquals(
                "Numbers list must not be null",
                exception.getMessage()
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(
                                Collections.emptyList())
                );

        assertEquals(
                "Numbers list must not be empty",
                exception.getMessage()
        );
    }

    @Test
    void shouldCalculateAverageForSingleElement() {

        double result =
                AverageCalculator.calculateAverage(
                        Collections.singletonList(100));

        assertEquals(100.0, result);
    }

    @Test
    void shouldCalculateAverageForNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(-10, -20, -30));

        assertEquals(-20.0, result);
    }
}
```
