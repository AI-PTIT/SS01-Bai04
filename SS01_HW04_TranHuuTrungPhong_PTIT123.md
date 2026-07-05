## BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

### 1. Đáp án lựa chọn
**Prompt 2** là prompt sẽ mang lại kết quả tối ưu và chính xác nhất theo kiến thức đã học ở Lesson 2.

### 2. Lý do chọn và Phân tích
Prompt 2 tuân thủ nghiêm ngặt nguyên tắc thiết kế prompt hiện đại nhờ cung cấp đầy đủ **Mục tiêu rõ ràng** (ngắn gọn, dễ bảo trì), **Bối cảnh/Kỹ thuật cụ thể** (chuyển đổi từ vòng lặp for sang Java Stream API), và **Ràng buộc đầu ra** (yêu cầu giải thích lý do tối ưu). Điều này giúp AI định hình chính xác giải pháp cần cung cấp mà không bị lan man.

**Lý do Prompt 1 chưa tốt:**
* **Quá mơ hồ và thiếu định hướng:** Cụm từ "chạy nhanh hơn" không mang lại giá trị thực tế trong bối cảnh này, vì với một danh sách số thông thường, việc chuyển sang Stream API chủ yếu phục vụ mục đích làm sạch code (Clean Code) chứ không chắc chắn làm tăng tốc độ xử lý phần cứng.
* **Không có ràng buộc kỹ thuật:** Do không chỉ định công cụ (như Stream API), AI có thể đưa ra các giải pháp không phù hợp với mong muốn của lập trình viên, ví dụ như đề xuất chạy song song (Parallel Stream) một cách không cần thiết, gây lãng phí tài nguyên hệ thống.