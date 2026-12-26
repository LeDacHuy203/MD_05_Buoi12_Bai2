# Bài tập 2: Tối ưu Timeout cho Proxy (Khắc phục lỗi 504 Gateway Timeout)

## 1. Tình huống sự cố

Ứng dụng Spring Boot xử lý tác vụ export báo cáo mất khoảng **90 giây**. Tuy nhiên, khi gọi qua Nginx Reverse Proxy, request thường xuyên bị ngắt và trả về lỗi `504 Gateway Time-out` sau khoảng **60 giây**.

Đoạn cấu hình ban đầu:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;
        # Chưa có cấu hình timeout
    }
}
```

### Nguyên nhân gốc (Root Cause)
- Mặc định, Nginx thiết lập `proxy_read_timeout` là **60 giây**.
- Trong quá trình Spring Boot tính toán và sinh file báo cáo (90 giây), backend chưa gửi dữ liệu phản hồi về Nginx. Sau 60 giây chờ đợi không nhận được byte nào từ upstream, Nginx chủ động đóng kết nối và trả mã lỗi **504 Gateway Time-out** cho client.

---

## 2. Cấu hình Nginx đã cập nhật (`api.conf`)

Chỉ áp dụng tăng timeout trong phạm vi `location /api/export/` (không áp dụng toàn cục cho toàn bộ `server`) để tránh ảnh hưởng tới các API thông thường khác:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Cấu hình Timeout cho tác vụ export kéo dài (~90s -> nâng trần lên 120s)
        proxy_connect_timeout 60s;
        proxy_send_timeout    120s;
        proxy_read_timeout    120s;
    }
}
```

---

## 3. Giải thích ý nghĩa các thông số Timeout

| Chỉ thị (Directive) | Mặc định | Giá trị mới | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| **`proxy_read_timeout`** | `60s` | **`120s`** | **(Quan trọng nhất cho sự cố này)** Thời gian tối đa Nginx chờ để nhận dữ liệu từ upstream backend giữa **hai lần đọc liên tiếp** (không phải tổng thời gian truyền toàn bộ response). Nếu quá 120s mà Spring Boot không gửi thêm dữ liệu nào, Nginx sẽ ngắt kết nối và trả về `504 Gateway Time-out`. |
| **`proxy_send_timeout`** | `60s` | **`120s`** | Thời gian tối đa Nginx chờ upstream backend chấp nhận dữ liệu giữa **hai lần ghi liên tiếp** khi chuyển tiếp request từ client sang backend (hữu ích nếu request gửi kèm bộ lọc hoặc payload lớn). |
| **`proxy_connect_timeout`** | `60s` | **`60s`** *(khuyến nghị thực tế: `10s`)* | Thời gian tối đa để thiết lập kết nối TCP tới upstream server. Theo khuyến nghị của Nginx, thông số này **không nên vượt quá 75s**; nếu backend không thể bắt tay TCP trong vài giây nghĩa là server đã chết hoặc quá tải, chờ quá lâu sẽ gây nghẽn kết nối. |

---

## 4. Kiểm tra cấu hình và áp dụng

```bash
# 1. Kiểm tra cú pháp cấu hình
sudo nginx -t

# 2. Tải lại cấu hình không gián đoạn (Zero-downtime)
sudo systemctl reload nginx
```

---

## 5. Lưu ý kiến trúc cho môi trường Production (Best Practice)

- Tăng `proxy_read_timeout` lên `120s` là giải pháp xử lý nhanh (tactical fix) phù hợp với yêu cầu hiện tại.
- Về lâu dài, với các tác vụ nặng tốn nhiều chục giây đến hàng phút (export file lớn, tổng hợp báo cáo), không nên giữ kết nối HTTP đồng bộ vì dễ làm cạn kiệt Tomcat thread pool của Spring Boot khi nhiều user bấm export cùng lúc. Giải pháp bền vững là chuyển sang **Async Processing**: API trả ngay `202 Accepted` kèm `jobId`, xử lý nền (Message Queue / Worker), sau đó client kiểm tra trạng thái (polling/WebSocket) để tải file khi hoàn tất.
