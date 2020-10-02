- Multi-thread trong Python chưa giúp cải thiện hiệu suất nhiều bởi tiến trình GIL(Global Interpreter Lock) đảm bảo chỉ cho một thread trong chương trình truy xuất dữ liệu. Điều này gây chặn các hoạt động của thread khác trong chương trình (Blocking I/O) (Muốn hiểu chi tiến hơn xem tại:https://www.quantstart.com/articles/Parallelising-Python-with-Threading-and-Multiprocessing/)
- Cải thiện hiệu suất chương trình Python đẻ khai thác hết core CPU xử lý bằng cách dùng Multi-process(đa tiến trình).Lúc này, chương trình sẽ tạo ra nhiều tiến trình con để độc lập xử lý các tác vụ.
- Trong Python có thư viện multiprocessing hỗ trợ việc này. Tốc độ xử lý multi-process thực sự **nhanh hơn** và **hiệu suất cao hơn** multi-thread.
### Thực hiện tác vụ xử lý.
- Thực hiện tác vụ xử lý (operation) tốn nhiều tài nguyên CPU. 
- Một phép convolution này mặc định sẽ convolve ma trận 3x3 với một ảnh kích thước 128x128. Như vậy, số phép tính cần thiện hiện: 126 * 126 * (3 * 3 + 1) = 158760 phép toán (nhân và cộng). Vậy ta chỉ cần 10 operation này để có hơn 1 triệu phép tính.

refer: https://minhng.info/python/so-sanh-hieu-suat-multi-thread-va-multi-process-python.html