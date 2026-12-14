# Lab 05: Quản lý systemd: từ "chạy được" đến "quản lý đúng cách"

**Mục tiêu:** Viết file service đáng tin cậy trong môi trường production: hiểu `Type=`, tác động của `Restart=`, chạy service bằng quyền hạn chế, và có quy trình chẩn đoán khi service khởi động thất bại.

> **Môi trường:** Ubuntu 22.04 / 24.04 (systemd 249 trở lên), chạy trên VM.

---

## 0. Service tối thiểu để thực hành

```bash
sudo tee /usr/local/bin/myscript.sh > /dev/null <<'EOF'
#!/bin/bash
while true; do
  echo "myscript đang chạy lúc $(date)"
  sleep 10
done
EOF
sudo chmod 755 /usr/local/bin/myscript.sh
```

```bash
sudo tee /etc/systemd/system/myservice.service > /dev/null <<'EOF'
[Unit]
Description=My Custom Service
After=network.target

[Service]
ExecStart=/usr/local/bin/myscript.sh

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload          # BẮT BUỘC sau mỗi lần tạo/sửa file unit
sudo systemctl enable --now myservice
systemctl status myservice --no-pager
```

> ⚠️ Quên `daemon-reload` là lỗi người mới hay gặp: systemd vẫn dùng bản cấu hình cũ và sẽ cảnh báo "unit file changed on disk".

---

## 1. `Type=`: khi nào systemd coi service "đã khởi động xong"

Nếu không khai báo, `Type=simple` là mặc định: systemd coi service đã started ngay khi fork tiến trình, **bất kể chương trình có thực sự sẵn sàng hay không**. Nếu script cần khởi tạo lâu (ví dụ chờ cơ sở dữ liệu), `simple` có thể báo "thành công" sai.

| Type | Khi nào coi là đã khởi động | Dùng cho |
|---|---|---|
| `simple` (mặc định) | Ngay sau khi fork | Chương trình foreground đơn giản |
| `exec` | Sau khi `exec()` binary thành công | Như `simple` nhưng phát hiện sớm lỗi "binary không tồn tại / không chạy được" |
| `forking` | Khi tiến trình cha thoát, tiến trình con ở lại nền | Daemon kiểu cũ tự fork |
| `oneshot` | Khi tiến trình thoát hoàn toàn (thường kèm `RemainAfterExit=yes`) | Tác vụ chạy một lần |
| `notify` | Khi daemon gửi `READY=1` qua `sd_notify()` | Daemon hỗ trợ giao thức systemd |

**Khuyến nghị:** Với script shell, `Type=exec` thường tốt hơn `simple`. Nếu cần chờ sẵn sàng thật sự, thêm cơ chế kiểm tra trong script hoặc dùng `notify`.

---

## 2. `Restart=`: có thật sự muốn "chết là khởi động lại"?

- `Restart=always`: khởi động lại **mọi trường hợp** tiến trình kết thúc (lỗi, bị signal, thậm chí thoát sạch exit 0). **Ngoại lệ:** khi quản trị viên chủ động `systemctl stop` thì systemd **không** khởi động lại.
- Rủi ro: script lỗi cú pháp thoát ngay lập tức sẽ bị khởi động lại liên tục, log bị spam và che mất sự cố thật.

Cấu hình thực tế hơn:

```ini
[Service]
Restart=on-failure
RestartSec=5
```

- `on-failure`: chỉ khởi động lại khi thoát bất thường (exit code ≠ 0, bị signal, timeout). Exit 0 thì không.
- `RestartSec=5`: chờ 5 giây trước mỗi lần khởi động lại.

Nếu vẫn cần `Restart=always`, hãy giới hạn tần suất (đặt trong `[Unit]`):

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=3
```

Nghĩa là: nếu khởi động lại quá 3 lần trong 60 giây, systemd đánh dấu service `failed` và dừng thử, để bạn thấy được vấn đề.

---

## 3. File service hoàn chỉnh cho production

```ini
[Unit]
Description=My Custom Service
After=network.target
StartLimitIntervalSec=60
StartLimitBurst=3

[Service]
Type=exec
ExecStart=/usr/local/bin/myscript.sh
Restart=on-failure
RestartSec=5

# Chạy bằng quyền hạn chế để giảm thiệt hại nếu bị xâm phạm
DynamicUser=yes
# Hoặc dùng user riêng: User=myapp / Group=myapp

# Ghi log vào journal để tra cứu sau này
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Về quyền chạy:

- Mặc định service chạy bằng **root**. Nếu script không cần root, hãy chỉ định `User=` (và `Group=`).
- Nên tạo **user riêng cho từng service** (`sudo useradd --system --no-create-home --shell /usr/sbin/nologin myapp`) thay vì dùng chung `nobody`: dùng chung nhiều dịch vụ làm giảm khả năng cách ly.
- `DynamicUser=yes` để systemd tự cấp user tạm thời, tiện cho service không cần ghi dữ liệu lâu dài.

Áp dụng thay đổi:

```bash
sudo systemctl daemon-reload
sudo systemctl restart myservice
```

---

## 4. Quy trình chẩn đoán khi service lỗi

Quy trình: **xem trạng thái → xem log đầy đủ → định vị loại lỗi**.

```bash
# Bước 1: Trạng thái (chú ý "Active:" và "Result" / mã thoát)
systemctl status myservice --no-pager
systemctl show myservice -p Result,ExecMainStatus,NRestarts

# Bước 2: Log đầy đủ
journalctl -u myservice --no-pager -n 100
journalctl -u myservice -f                          # theo dõi thời gian thực
journalctl -u myservice -p err --no-pager -n 50     # chỉ mức error trở lên
```

Ý nghĩa `Result`:

| Result | Nghĩa |
|---|---|
| `exit-code` | Tiến trình tự thoát với mã khác 0 (xem logic script) |
| `timeout` | Khởi động hoặc dừng quá thời gian |
| `signal` | Tiến trình bị signal giết |
| `start-limit-hit` | Bị giới hạn tần suất khởi động lại |

Các lỗi thường gặp:

| Hiện tượng trong log | Nguyên nhân | Xử lý |
|---|---|---|
| `Permission denied` | Sai quyền tệp script hoặc thư mục log | Kiểm tra quyền của `ExecStart` và đường dẫn liên quan |
| `No such file or directory` | Sai đường dẫn script hoặc shebang | Dùng đường dẫn tuyệt đối; kiểm tra dòng `#!` |
| `Failed at step EXEC` | `Type=exec` phát hiện không thực thi được | Kiểm tra quyền `x` và sự tồn tại của tệp |
| Khởi động lại liên tục, log bị spam | `Restart=always` + script thoát ngay | Đổi sang `on-failure`, thêm giới hạn tần suất, sửa script |

Sau khi service rơi vào `start-limit-hit`, sửa lỗi rồi xóa trạng thái lỗi:

```bash
sudo systemctl reset-failed myservice
sudo systemctl start myservice
```

---

## 5. Bài tập tự kiểm tra

1. Sửa `myscript.sh` cho thoát với `exit 1` ngay khi chạy. Với `Restart=always` và không giới hạn, quan sát log; sau đó đổi sang `on-failure` + `StartLimit*` và so sánh.
2. Đổi `ExecStart` sang đường dẫn sai. Với `Type=simple` và `Type=exec`, trạng thái báo khác nhau thế nào?
3. Cho service chạy bằng `DynamicUser=yes`, xác nhận bằng `ps -o user,cmd -C myscript.sh`.
4. Dùng `journalctl -u myservice -o short-iso --since "10 min ago"` để xem log theo khung thời gian.

---

## 6. Dọn dẹp

```bash
sudo systemctl disable --now myservice
sudo rm -f /etc/systemd/system/myservice.service /usr/local/bin/myscript.sh
sudo systemctl daemon-reload
sudo systemctl reset-failed
```
