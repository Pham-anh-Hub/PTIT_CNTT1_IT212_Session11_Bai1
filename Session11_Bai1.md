# BÀI TẬP 1

# Lựa chọn phương án tối ưu: **Phương án B**

## Vì sao phương án B tối ưu — phân tích theo 5 thành phần của Prompt

Cấu trúc chuẩn của một prompt hiệu quả gồm: **(1) Vai trò/Persona, (2) Nhiệm vụ, (3) Ngữ cảnh, (4) Ràng buộc, (5) Định dạng đầu ra**. Phương án B thỏa mãn đầy đủ cả 5 yếu tố:

| Thành phần | Nội dung trong Prompt B | Tác dụng |
|---|---|---|
| **1. Vai trò** | "Đóng vai Senior Java Developer" | Định hướng AI sinh code theo tư duy của lập trình viên có kinh nghiệm — chú trọng best practice, xử lý edge-case, không viết code "học sinh" |
| **2. Nhiệm vụ** | "Viết class PaymentValidator kiểm tra tính hợp lệ thẻ tín dụng" | Rõ ràng, không mơ hồ về mục tiêu cuối cùng |
| **3. Ngữ cảnh** | "Hệ thống E-commerce, validate trước khi gửi API thanh toán" | Giúp AI hiểu đây là code chạy trong luồng nghiệp vụ thật, cần an toàn, đáng tin cậy — không phải bài tập demo |
| **4. Ràng buộc** | Java 17, thuật toán Luhn cụ thể, ném `IllegalArgumentException` khi input rỗng/chứa chữ cái | Loại bỏ sự tùy tiện của AI, đảm bảo code khớp chuẩn coding convention và xử lý lỗi của dự án |
| **5. Định dạng** | "Chỉ trả về mã nguồn trong một code block, không giải thích" | Giúp output có thể copy-paste trực tiếp vào IDE/pipeline CI, tiết kiệm thời gian xử lý thủ công |

→ Kết quả: code sinh ra **có tính dự đoán được (predictable), tái lập được (reproducible)** và khớp với chuẩn review code của team — giảm tối đa công sức chỉnh sửa lại.

---

## Rủi ro của 2 phương án còn lại

### Phương án A — Prompt quá sơ sài
**Lỗ hổng:**
- **Thiếu ràng buộc kỹ thuật**: Không chỉ định phiên bản Java, không yêu cầu xử lý ngoại lệ → AI có thể tự chọn cách xử lý input rỗng/null tùy hứng (có thể trả `false` thay vì ném exception, gây khó khăn khi tích hợp vào luồng xử lý lỗi chung của hệ thống).
- **"Ngắn gọn thôi nhé"** dễ khiến AI bỏ qua validate input (null-check, non-digit check) — đây chính là lỗ hổng bảo mật vì đầu vào thẻ tín dụng luôn cần coi là **untrusted input**.
- **Thiếu ngữ cảnh nghiệp vụ**: AI không biết đây dùng cho hệ thống thanh toán thật nên có thể sinh code chỉ mang tính minh họa (ví dụ dùng `System.out.println` thay vì trả về đúng kiểu dữ liệu để tích hợp API).
- **Rủi ro hallucination thấp về mặt thuật toán** (Luhn là thuật toán chuẩn, ít bị bịa) nhưng **rủi ro sai lệch ngữ cảnh cao** — code sinh ra có thể không đạt chuẩn production.

### Phương án C — Prompt bị lệch phạm vi (scope creep) và tiềm ẩn rủi ro bảo mật nghiêm trọng
**Lỗ hổng nghiêm trọng nhất:**
- **Yêu cầu tạo database lưu thông tin thẻ tín dụng** là vi phạm trực tiếp chuẩn **PCI-DSS** (Payment Card Industry Data Security Standard) — tuyệt đối không được lưu trữ số thẻ đầy đủ (PAN), CVV dưới dạng plaintext trong database tự quản lý. Đây không phải vấn đề kỹ thuật mà là **rủi ro tuân thủ pháp lý và bảo mật ở mức doanh nghiệp**.
- **Sai lệch ngữ cảnh (context drift)**: Yêu cầu ban đầu chỉ là validate trước khi gửi API, nhưng prompt lại mở rộng sang lưu trữ + kết nối JDBC — hai việc không liên quan đến nhiệm vụ gốc, khiến AI "lạc đề" và có thể sinh ra kiến trúc không phù hợp với hệ thống hiện có của TechShop.
- **Rủi ro hallucination cao**: Khi prompt yêu cầu nhiều thứ cùng lúc (validate + schema SQL + hướng dẫn cài đặt + JDBC), AI dễ:
    - Bịa ra cấu trúc bảng không khớp với hệ thống thật (vì không có ngữ cảnh về schema hiện có).
    - Đưa ra hướng dẫn cài đặt DB chung chung, có thể sai với môi trường thực tế của dự án (phiên bản, driver, connection pool...).
    - Trộn lẫn nhiều tầng trách nhiệm (validation logic + persistence layer) trong cùng một class, vi phạm nguyên tắc Single Responsibility.
- **Hậu quả thực tế nếu áp dụng nguyên si**: Có thể dẫn đến vi phạm quy định bảo vệ dữ liệu (GDPR, PCI-DSS), rò rỉ thông tin thẻ nếu DB bị tấn công, và nợ kỹ thuật (technical debt) do kiến trúc bị lẫn lộn.

---

## Kết luận
**Phương án B** là lựa chọn đúng đắn vì nó biến AI thành một "lập trình viên tuân thủ đúng brief" thay vì để AI tự suy diễn — nguyên tắc cốt lõi: **prompt càng cụ thể về vai trò, ngữ cảnh và ràng buộc, độ lệch (drift) và hallucination càng giảm**. Phương án A rủi ro vì thiếu thông tin, phương án C rủi ro vì thừa yêu cầu không liên quan và chạm vào vùng nhạy cảm bảo mật (lưu trữ dữ liệu thẻ tín dụng).