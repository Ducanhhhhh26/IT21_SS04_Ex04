# Bài tập 4

## BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

### 1. Đáp án lựa chọn
**Phương án B** là phương án phản hồi (Iterative Prompt) tối ưu nhất.

### 2. Giải thích lý do lựa chọn Phương án B
Phương án B là một mẫu prompt lặp (iterative prompt) cực kỳ chất lượng vì nó hội tụ đầy đủ các yếu tố định hướng kỹ thuật chuyên sâu:
- **Xác định chính xác Vấn đề (Context/Problem):** Chỉ ra rõ ràng lý do sập hệ thống là do hàm đệ quy có độ phức tạp thời gian theo hàm mũ `O(2^N)`.
- **Định hướng Giải pháp chuyên môn (Solution Direction):** Gọi đích danh kỹ thuật tối ưu cần dùng là **Quy hoạch động (Dynamic Programming)** kèm theo phương pháp cụ thể (Tabulation hoặc Memoization).
- **Ràng buộc các Thông số Thuật toán (Metrics Target):** Đặt mục tiêu KPI rõ ràng cho AI: Độ phức tạp thời gian phải giảm xuống `O(N)` và không gian là `O(1)` hoặc `O(N)`.
- **Bảo toàn Tính tương thích (Backward Compatibility):** Ràng buộc "Giữ nguyên kiểu trả về `long`" giúp đoạn code sinh ra có thể lắp ráp liền mạch vào hệ thống cũ mà không làm vỡ các hàm đang gọi nó.

### 3. Phân tích nhược điểm của các phương án còn lại

**Phương án A:** *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*
- **Nhược điểm:** Đây là một prompt "lười biếng", quá mù mờ và chung chung.
- **Nguy cơ:** Do không có định mức đánh giá (benchmark) thế nào là "tối ưu", AI có thể sẽ đưa ra một thuật toán khác phức tạp không cần thiết (ví dụ: Nhân ma trận với độ phức tạp `O(log N)` nhưng code rất cồng kềnh), hoặc đưa ra giải pháp tốn quá nhiều bộ nhớ. Ngoài ra, việc không có ràng buộc tương thích dễ làm AI tự ý đổi tên hàm hoặc kiểu trả về.

**Phương án C:** *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."*
- **Nhược điểm:** Mắc lỗi trầm trọng về lý thuyết thuật toán và thiết kế hệ thống (Anti-pattern).
- **Nguy cơ:** Dãy Fibonacci mang bản chất **tuần tự (sequential)** nghiêm ngặt, tức là kết quả bước `n` phụ thuộc hoàn toàn vào quá trình tính toán của bước `n-1` và `n-2`. Nó hoàn toàn không phù hợp để chia để trị bằng xử lý song song. Việc cố tình ép dùng Parallel Stream cho bài toán này không những không đem lại hiệu năng, mà còn làm cạn kiệt tài nguyên CPU do chi phí cấp phát và quản lý luồng (thread overhead), làm code chạy chậm hơn rất nhiều so với cách xử lý tuần tự thông thường.
