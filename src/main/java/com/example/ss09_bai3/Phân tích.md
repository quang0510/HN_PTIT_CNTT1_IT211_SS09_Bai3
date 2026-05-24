Dùng parameterized log với {} tối ưu hơn so với nối chuỗi bằng + vì:

- Nếu level log không được bật (ví dụ INFO bị tắt), SLF4J không cần render/format message,
nên tránh tạo chuỗi mới tốn CPU.

- Khi dùng {}, việc interpolate tham số có thể được trì hoãn cho đến khi chắc chắn log được ghi.

- Tránh phép nối chuỗi gây lãng phí tài nguyên và giảm độ trễ khi hệ thống chạy tải cao (nhiều class, nhiều request).