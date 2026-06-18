# SS01 - Bài 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS01 - AI Application

---

## Đề bài

Cho hàm Java sau:

```java
import java.util.List;

public class NumberFinder {
    public static boolean hasLargeNumber(List<Integer> numbers) {
        for (int i = 0; i < numbers.size(); i++) {
            if (numbers.get(i) > 100) {
                return true;
            }
        }
        return false;
    }
}
```

Hai prompt được đưa ra để nhờ AI tối ưu:

- **Prompt 1:** "Tối ưu hóa code Java này giúp tôi chạy nhanh hơn."
- **Prompt 2:** "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

Hãy chọn prompt nào sẽ mang lại kết quả tối ưu và chính xác nhất theo kiến thức đã học ở Lesson 2.

---

## Đáp án lựa chọn

> **Prompt 2**

---

## Lý do lựa chọn

**Prompt 2 tốt hơn** vì nó đáp ứng đầy đủ tiêu chuẩn thiết kế prompt có **mục tiêu và ràng buộc rõ ràng**:

- **Mục tiêu cụ thể:** "chuyển đổi sang Java Stream API" — AI biết chính xác công nghệ / hướng tiếp cận cần dùng, không phải đoán mò.
- **Tiêu chí đầu ra rõ ràng:** "code ngắn gọn và dễ bảo trì hơn" — định nghĩa rõ thế nào là "tối ưu", không mơ hồ.
- **Ràng buộc kèm theo:** "Giải thích lý do tối ưu" — yêu cầu AI không chỉ đưa code mà còn phải giải trình, giúp người học hiểu được tư duy đằng sau.

**Prompt 1 chưa tốt** vì quá mơ hồ: "chạy nhanh hơn" không chỉ rõ tối ưu về mặt gì (tốc độ? bộ nhớ? cấu trúc code?). Với hàm đơn giản chỉ duyệt mảng một lần (`O(n)`), việc tối ưu "chạy nhanh hơn" gần như không có ý nghĩa — AI có thể trả lời lan man hoặc đưa ra các đề xuất vi mô không thực sự cần thiết, thậm chí làm code phức tạp hơn.
