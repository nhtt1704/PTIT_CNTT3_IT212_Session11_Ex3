**Thông tin sinh viên:**
- Họ và tên: [Điền tên của bạn]
- Mã sinh viên: [Điền mã sinh viên của bạn]
- Lớp: [Điền lớp của bạn]

---

# BÀI 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

### 1. Lý do thất bại của cách tiếp cận "giao phó hoàn toàn cho AI"
Việc sử dụng prompt thô sơ *"Tìm lỗi và sửa code giúp tôi"* mà không cung cấp Context (ngữ cảnh nghiệp vụ) sẽ thất bại vì:
* **AI không có khả năng thấu cảm nghiệp vụ (Domain Ignorance):** Biểu thức `> 500000` hoàn toàn hợp lệ về mặt cú pháp (Syntax) và không gây ra lỗi khi biên dịch hay trong quá trình chạy (Runtime). AI không thể tự đoán được chính sách kinh doanh của hệ thống là `>=` (từ 500k trở lên) hay `>` (trên 500k).
* **Xu hướng tối ưu hóa hình thức:** Khi không tìm thấy lỗi cú pháp, AI sẽ mặc định bạn đang muốn làm sạch mã nguồn (Clean Code) và sẽ chỉ tập trung vào việc thu gọn cấu trúc `if-else` thành toán tử 3 ngôi (Ternary Operator) mà bỏ qua việc kiểm chứng logic tính toán đằng sau.

### 2. Nội dung Prompt nâng cao đã thiết kế

**Prompt:**
> **[Role]** Hãy đóng vai trò là một Senior Java Developer chuyên review code và tối ưu hóa hệ thống.
> **[Context]** Tôi có một hàm `isEligibleForFreeship` dùng để kiểm tra điều kiện Freeship của hệ thống TechShop. 
> Luật nghiệp vụ (Business Rule) quy định rõ: "Đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (lớn hơn hoặc bằng) mới được áp dụng Freeship".
> Tuy nhiên, mã nguồn hiện tại đang bị khách hàng khiếu nại vì đơn hàng tròn 500.000 VNĐ vẫn bị tính phí vận chuyển:
> `public boolean isEligibleForFreeship(Order order) { if (order.getTotalAmount() > 500000) { return true; } else { return false; } }`
> **[Goal & Constraints]** Nhiệm vụ của bạn là:
> 1. Đối chiếu mã nguồn với Luật nghiệp vụ để chỉ ra chính xác lỗi sai toán tử logic đang mắc phải.
> 2. Refactor (tái cấu trúc) lại toàn bộ hàm trên theo chuẩn Clean Code: sửa lại toán tử cho đúng và loại bỏ hoàn toàn khối `if-else` thừa thãi (hãy trả về trực tiếp kết quả của biểu thức logic).
> **[Format]** Trình bày lời giải thích ngắn gọn và cung cấp mã nguồn Java hoàn chỉnh trong một khối code block.

### 3. Kết quả Refactor của AI (Minh chứng chạy thực tế)

**Phân tích lỗi logic:**
Dựa trên luật nghiệp vụ "từ 500.000 VNĐ trở lên", mã nguồn hiện tại đang sử dụng sai toán tử logic. Toán tử `>` (lớn hơn hẳn) khiến các đơn hàng có giá trị chính xác bằng 500.000 VNĐ bị đánh giá là `false` (không được Freeship). Để đúng với quy tắc kinh doanh, cần chuyển thành toán tử `>=` (lớn hơn hoặc bằng).
Đồng thời, cấu trúc `if (condition) return true; else return false;` là một Anti-pattern (lỗi thiết kế) gây dài dòng. Trong Java, bạn hoàn toàn có thể trả về trực tiếp kết quả của biểu thức điều kiện.

**Mã nguồn Java sau khi Refactor:**

```java
public boolean isEligibleForFreeship(Order order) {
    // Trả về trực tiếp kết quả của biểu thức logic (Clean Code)
    // Đã sửa toán tử thành '>=' để bao gồm cả các đơn hàng tròn 500.000 VNĐ
    return order.getTotalAmount() >= 500000;
}