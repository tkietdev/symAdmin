# Lab 07: Quản lý log: từ "xem log" đến "phân tích log"

**Mục tiêu:** Lọc log chính xác bằng `journalctl` (theo mức ưu tiên, lần khởi động, thời gian), hiểu sự phối hợp giữa `rsyslog` và `logrotate` để log không làm đầy đĩa, và trích xuất thông tin hữu ích từ log xác thực.

> **Môi trường:** Ubuntu 22.04 / 24.04. Trên bản cài tối giản, `rsyslog` có thể chưa được cài và `/var/log/auth.log` có thể không tồn tại; xem ghi chú ở mục 3.

---

## 1. Lọc nâng cao với `journalctl`

### Lọc theo mức ưu tiên

Mức syslog: `0 emerg`, `1 alert`, `2 crit`, `3 err`, `4 warning`, `5 notice`, `6 info`, `7 debug`.

```bash
# Từ err trở lên (err, crit, alert, emerg)
journalctl -p err --no-pager -n 50

# Một khoảng mức: từ warning đến err
journalctl -p warning..err --no-pager

# Kết hợp với dịch vụ và thời gian
journalctl -u nginx -p err --since "today"
```

Khi chỉ định **một mức đơn lẻ**, `-p` hiển thị mức đó **và mọi mức nghiêm trọng hơn** (số nhỏ hơn). Ví dụ `-p err` gồm 3, 2, 1, 0.

### Lọc theo lần khởi động

```bash
journalctl -b --no-pager          # lần khởi động hiện tại
journalctl -b -1 --no-pager       # lần khởi động trước
journalctl --list-boots           # liệt kê các lần khởi động
```

Rất hữu ích để chẩn đoán "vì sao lần khởi động trước bị treo".

> Nếu `--list-boots` chỉ có một dòng, journal đang lưu tạm trong RAM. Để lưu bền vững: `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald`.

### Lọc theo thời gian

```bash
journalctl --since "1 hour ago"
journalctl --since "2026-12-14 08:00" --until "2026-12-14 09:00"
```

### Định dạng đầu ra

```bash
journalctl -u nginx -o short-iso --no-pager    # dấu thời gian ISO 8601
journalctl -u nginx -o json-pretty --no-pager  # JSON, dùng với jq
journalctl -u nginx -o cat --no-pager          # chỉ nội dung tin nhắn
```

### Theo dõi theo thời gian thực

```bash
journalctl -f -u myservice
```

Giống `tail -f` nhưng lọc theo đơn vị systemd, gọn hơn `tail -f /var/log/syslog | grep ...`.

### Kiểm soát dung lượng journal

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=200M     # giữ tối đa 200 MB
sudo journalctl --vacuum-time=2weeks   # giữ 2 tuần gần nhất
```

---

## 2. `rsyslog` và `logrotate`

Trên Ubuntu, `rsyslog` ghi các tệp như `/var/log/syslog`, `/var/log/auth.log`; `logrotate` luân chuyển và nén chúng. Không có `logrotate`, các tệp này tăng vô hạn.

```bash
systemctl status rsyslog --no-pager
sudo systemctl restart rsyslog          # nếu không hoạt động
```

### Cấu hình logrotate

Cấu hình nằm trong `/etc/logrotate.d/`. Bản tối giản cho `/var/log/syslog`:

```text
/var/log/syslog
{
    rotate 7
    daily
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

| Chỉ thị | Ý nghĩa |
|---|---|
| `rotate 7` | Giữ 7 bản sao lưu |
| `daily` | Luân chuyển hằng ngày |
| `compress` | Nén bản cũ bằng gzip |
| `delaycompress` | Chỉ nén từ lần luân chuyển kế tiếp (an toàn nếu tiến trình còn ghi vào tệp vừa xoay) |
| `missingok` | Bỏ qua nếu tệp không tồn tại |
| `notifempty` | Không xoay tệp rỗng |
| `postrotate ... endscript` | Chạy lệnh sau khi xoay |

**Vì sao cần `postrotate`:** sau khi xoay, `rsyslog` vẫn giữ mô tả tệp của tệp **cũ** và tiếp tục ghi vào đó. Khối `postrotate` báo cho `rsyslog` mở lại tệp mới. Cấu hình có sẵn của Ubuntu trong `/etc/logrotate.d/rsyslog` đã có khối này, hãy đọc nó:

```bash
cat /etc/logrotate.d/rsyslog
```

### Kiểm tra cấu hình

```bash
sudo logrotate -d /etc/logrotate.conf      # chế độ debug: chỉ in ra, không thực thi
sudo logrotate -f /etc/logrotate.d/rsyslog # ép xoay ngay (chỉ trên VM thực hành)
ls -lh /var/log/syslog*
```

---

## 3. Phân tích log xác thực: từ "grep" đến "đếm"

> **Ghi chú về nguồn log:** Nếu hệ thống không có `/var/log/auth.log` (chưa cài rsyslog), dùng journal. Tên dịch vụ SSH trên Ubuntu là `ssh`:
> ```bash
> sudo journalctl -u ssh --no-pager | grep "Failed password"
> ```
> Các lệnh dưới đây dùng `auth.log`; muốn dùng journal, thay phần đầu của đường ống bằng lệnh trên.

Một dòng log mẫu có hai dạng:

```text
Failed password for root from 203.0.113.5 port 52144 ssh2
Failed password for invalid user admin from 203.0.113.5 port 52144 ssh2
```

### Top địa chỉ IP tấn công

```bash
sudo grep "Failed password" /var/log/auth.log | \
  grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | \
  sort | uniq -c | sort -rn | head -10
```

### Top tên người dùng bị thử

Phải xử lý cả dạng `invalid user` để không đếm nhầm chữ "invalid":

```bash
sudo grep "Failed password" /var/log/auth.log | \
  sed -E 's/.*Failed password for (invalid user )?([^ ]+) from.*/\2/' | \
  sort | uniq -c | sort -rn | head -10
```

### Các lần đăng nhập thành công

```bash
sudo grep "Accepted" /var/log/auth.log | tail -20
```

Đối chiếu IP lạ trong danh sách này để phát hiện khả năng bị xâm phạm.

### Lọc theo ngày

Dòng log truyền thống dùng ngày **căn lề bằng dấu cách** (`Dec  4`, không phải `Dec 04`), nên `grep "Dec 4"` bị sai. Dùng `date` với `%e` để sinh đúng định dạng:

```bash
sudo grep "Failed password" /var/log/auth.log | grep "^$(date '+%b %e') "
```

Trên các bản dùng dấu thời gian ISO (ví dụ `2026-12-14T08:01:02...`), dùng:

```bash
sudo grep "Failed password" /var/log/auth.log | grep "^$(date +%F)"
```

### Tìm trong tệp đã nén

```bash
sudo zgrep "Failed password" /var/log/auth.log.*.gz
```

---

## 4. Bài tập tự kiểm tra

1. Tìm mọi log mức `err` trở lên của lần khởi động trước.
2. Hiển thị log của `ssh` trong 30 phút gần đây dưới dạng `json-pretty` và dùng `jq` lấy ra trường `MESSAGE`.
3. Tạo vài lần đăng nhập SSH thất bại với user sai (từ máy khác hoặc `ssh invaliduser@localhost`), rồi dùng các lệnh ở mục 3 để đếm.
4. Viết cấu hình logrotate cho tệp `/var/log/myapp.log`: xoay hằng tuần, giữ 4 bản, nén. Kiểm tra bằng `logrotate -d`.
5. Giải thích vì sao thiếu `postrotate` có thể khiến log tiếp tục ghi vào tệp cũ.

---

## 5. Dọn dẹp

```bash
sudo rm -f /etc/logrotate.d/myapp /var/log/myapp.log*
# Nếu đã bật journal bền vững chỉ để thực hành và muốn hoàn tác:
# sudo rm -rf /var/log/journal && sudo systemctl restart systemd-journald
```
