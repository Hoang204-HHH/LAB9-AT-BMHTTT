# Lab 9 — Phòng thủ DNS với pfSense

Repo lưu phần cấu hình phòng thủ của Lab 9. Tệp [firewall_policy_block_log.csv](pfSense/firewall_policy_block_log.csv) chứa sáu quy tắc chặn và ghi log được trích từ tài nguyên lab.

Các quy tắc cô lập hai phân đoạn `DNSLAB` và `ATTACKNET`, chặn truy cập sang mạng LAN và mạng quản trị, đồng thời ghi lại lưu lượng bị từ chối. Tên phân đoạn và địa chỉ mạng trong bảng theo mô hình lab gốc.

CSV là bảng tham chiếu. Trong pfSense, đối chiếu giao diện và subnet với mô hình đang dùng, sau đó kiểm tra trạng thái chặn và nhật ký ở **Status → System Logs → Firewall**.

Bản đăng này chỉ gồm cấu hình phòng thủ. Gói thực hành gốc có thêm các thành phần mô phỏng tấn công DNS.

## Báo cáo và minh chứng

- [Báo cáo Word phần phòng thủ](Bao-cao-Lab09-Phong-thu.docx).
- [Ảnh minh chứng cấu hình và nhật ký pfSense](Minh-chung/).
