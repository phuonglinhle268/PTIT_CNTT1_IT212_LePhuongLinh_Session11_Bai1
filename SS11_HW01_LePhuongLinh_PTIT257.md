# Bài 1: PHÂN TÍCH & LỰA CHỌN PHƯƠNG ÁN TẠO MÃ NGUỒN

## Đáp án lựa chọn

**Lựa chọn: Phương án B.**

# Phân tích lý do lựa chọn

Phương án B là lựa chọn tối ưu vì prompt được xây dựng đầy đủ theo cấu trúc 5 thành phần của Prompt Engineering,
giúp AI hiểu chính xác yêu cầu và giảm khả năng tạo ra kết quả sai lệch.

## 1. Role (Vai trò)

Prompt quy định rõ:

> **"Đóng vai Senior Java Developer."**

Việc gán vai trò giúp AI đưa ra lời giải theo tư duy của một lập trình viên có kinh nghiệm, 
chú trọng vào chất lượng mã nguồn, tính rõ ràng và khả năng áp dụng trong dự án thực tế.

## 2. Task (Nhiệm vụ)

Prompt xác định rõ nhiệm vụ:

* Viết class `PaymentValidator`.
* Kiểm tra tính hợp lệ của số thẻ tín dụng.
* Áp dụng thuật toán Luhn.

Nhiệm vụ cụ thể giúp AI tập trung vào đúng yêu cầu thay vì sinh thêm các chức năng không cần thiết

## 3. Context (Ngữ cảnh)

Prompt bổ sung ngữ cảnh:

> **"Hệ thống E-commerce, cần validate trước khi gửi API thanh toán."**

Thông tin này giúp AI hiểu mục đích sử dụng của đoạn mã, từ đó lựa chọn cách xử lý phù hợp với môi trường nghiệp vụ 
thay vì viết theo ví dụ học thuật.

## 4. Constraints (Ràng buộc)

Prompt đưa ra các ràng buộc rõ ràng:

* Sử dụng Java 17.
* Triển khai thuật toán Luhn.
* Ném `IllegalArgumentException` nếu chuỗi rỗng hoặc chứa ký tự chữ.

Các ràng buộc này giúp:

* Đảm bảo mã nguồn thống nhất với chuẩn dự án.
* Hạn chế AI bỏ sót yêu cầu.
* Giảm nguy cơ sinh mã nguồn không phù hợp.

## 5. Output Format (Định dạng đầu ra)

Prompt quy định:

* Chỉ trả về mã nguồn Java.
* Chỉ một code block.
* Không giải thích.

Điều này giúp kết quả dễ sao chép trực tiếp vào dự án, không cần chỉnh sửa hay loại bỏ phần mô tả dư thừa.

# Kết luận về phương án B

Phương án B đáp ứng đầy đủ cả năm thành phần của Prompt Engineering:

* **Role**: Senior Java Developer.
* **Task**: Viết class `PaymentValidator`.
* **Context**: Hệ thống E-commerce.
* **Constraints**: Java 17, thuật toán Luhn, xử lý ngoại lệ theo yêu cầu.
* **Output Format**: Chỉ trả về mã nguồn Java.

Nhờ đó AI có đủ thông tin để sinh mã nguồn chính xác, đầy đủ và phù hợp với môi trường phát triển thực tế

# Phân tích phương án A

Prompt:

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. 
Code thật ngắn gọn"

## Ưu điểm

* Ngắn gọn.
* Dễ sử dụng.
* AI vẫn có thể sinh được thuật toán Luhn.

## Hạn chế

* Không chỉ định vai trò của AI.
* Không có ngữ cảnh dự án.
* Không quy định phiên bản Java.
* Không yêu cầu xử lý ngoại lệ.
* Không quy định định dạng đầu ra.

## Nguy cơ Hallucination

Do thiếu ràng buộc, AI có thể:

* Sử dụng Java phiên bản cũ.
* Không kiểm tra chuỗi rỗng.
* Không xử lý ký tự không hợp lệ.
* Sinh thêm hàm `main()` hoặc ví dụ sử dụng.
* Thêm giải thích dài ngoài yêu cầu.

Những sai lệch này làm giảm khả năng sử dụng trực tiếp trong dự án.

# Phân tích phương án C

Prompt:

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. 
Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC"

## Hạn chế

Prompt đã mở rộng phạm vi vượt xa yêu cầu ban đầu.

Ngoài việc sinh class Java, AI còn được yêu cầu:

* Thiết kế cơ sở dữ liệu.
* Viết SQL.
* Hướng dẫn cài đặt Database.
* Hướng dẫn JDBC.

Đây đều là các nội dung không nằm trong yêu cầu của bài toán.

## Nguy cơ Hallucination

Do phạm vi quá rộng, AI có thể:

* Thiết kế bảng lưu thông tin thẻ tín dụng không phù hợp với thực tế hoặc vi phạm yêu cầu bảo mật.
* Sinh cấu trúc SQL không cần thiết.
* Tập trung nhiều vào Database hơn thuật toán Luhn.
* Làm câu trả lời dài, khó kiểm soát và khó tái sử dụng.

Prompt này còn tiềm ẩn nguy cơ tạo ra thông tin ngoài phạm vi nghiệp vụ, làm giảm độ chính xác của kết quả.

# So sánh ba phương án

| Tiêu chí              | Phương án A | Phương án B | Phương án C       |
| --------------------- | ----------- | ----------- | ----------------- |
| Xác định Role         | Không       | Có          | Không             |
| Xác định Task         | Có          | Có          | Có nhưng quá rộng |
| Có Context            | Không       | Có          | Không rõ          |
| Có Constraints        | Rất ít      | Đầy đủ      | Không tập trung   |
| Có Output Format      | Không       | Có          | Không             |
| Nguy cơ Hallucination | Trung bình  | Thấp        | Cao               |
