Đáp án lựa chọn
Prompt 2

Phân tích và Giải thích
Prompt 2 là lựa chọn tối ưu vì nó tuân thủ chặt chẽ nguyên tắc thiết kế prompt: có mục tiêu cụ thể (chuyển sang Java Stream API để code ngắn gọn, dễ bảo trì) 
và ràng buộc đầu ra rõ ràng (yêu cầu giải thích lý do).

Lý do Prompt 1 chưa tốt: Prompt 1 quá chung chung và sai lệch về mặt định hướng. Yêu cầu code "chạy nhanh hơn" 
có thể khiến AI hiểu lầm và đưa ra các giải pháp tối ưu hóa hiệu năng phức tạp (ví dụ: chia luồng xử lý Parallel Stream hoặc tối ưu vi mô ở mức hệ thống),
thay vì tập trung vào tính dễ đọc và dễ bảo trì như mong muốn ban đầu của lập trình viên. 
Thực tế, Stream API thường tối ưu về mặt "đọc hiểu" hơn là tốc độ chạy thuần túy so với vòng lặp for truyền thống.
