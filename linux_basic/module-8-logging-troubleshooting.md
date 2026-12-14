# Module 8. Logging & Troubleshooting

**Mức ưu tiên:** Rất quan trọng

> Một Sysadmin không chỉ biết khởi động service mà còn phải biết **tìm nguyên nhân khi service lỗi**.

**Mục tiêu học tập:** Sau module này bạn có thể:

- Biết log nằm ở đâu và chứa gì, trên cả Debian/Ubuntu lẫn RHEL-family.
- Truy vấn journald thành thạo bằng `journalctl`.
- Đọc log kernel bằng `dmesg`.
- Dùng `tail`, `grep`, `less`, `awk` để phân tích log.
- Áp dụng quy trình chẩn đoán có hệ thống để khắc phục sự cố service.
- Hiểu logrotate và cách kiểm soát dung lượng log.

> ⚠️ **An toàn:** Log có thể chứa thông tin nhạy cảm (IP, tên user, đôi khi cả mật khẩu bị lộ trong tham số lệnh). Không gửi log nguyên bản lên diễn đàn công khai. Không `rm`/`truncate` log hệ thống một cách tùy tiện, hãy dùng logrotate hoặc `journalctl --vacuum-*`.

---

## 8.1. Các loại log

### Hai hệ thống log song song

| Hệ thống | Đặc điểm |
|----------|----------|
| **journald** (`systemd-journald`) | Lưu log **dạng nhị phân có cấu trúc**, có chỉ mục (theo unit, PID, mức ưu tiên, thời gian). Truy vấn bằng `journalctl` |
| **rsyslog** (syslog truyền thống) | Ghi log **dạng văn bản** vào `/var/log/*`. Đọc bằng `cat/grep/less` |

Trên Ubuntu/Debian, journald thu log rồi **chuyển tiếp** sang rsyslog để ghi vào file văn bản. Trên một số distro tối giản (hoặc Debian 12 cài mới), có thể **không có rsyslog**, chỉ có journal.

### Các file log quan trọng

| Đường dẫn | Nội dung | Distro |
|-----------|----------|--------|
| `/var/log/syslog` | Log hệ thống tổng hợp | Debian/Ubuntu |
| `/var/log/messages` | Log hệ thống tổng hợp | RHEL-family |
| `/var/log/auth.log` | Xác thực: đăng nhập, `sudo`, SSH | Debian/Ubuntu |
| `/var/log/secure` | Xác thực | RHEL-family |
| `/var/log/kern.log` | Log kernel | Một số hệ thống Debian/Ubuntu |
| `/var/log/dmesg` | Log kernel lúc boot (nếu có) | Một số hệ thống |
| `/var/log/boot.log` | Log khởi động service | RHEL, một số khác |
| `/var/log/dpkg.log`, `/var/log/apt/` | Lịch sử cài/gỡ package | Debian/Ubuntu |
| `/var/log/dnf.log` | Log DNF | RHEL-family |
| `/var/log/cron` / syslog | Log cron | RHEL / Debian |
| `/var/log/nginx/`, `/var/log/apache2/` | `access.log`, `error.log` của web server | |
| `/var/log/mysql/` | Log database | |
| `/var/log/journal/` | Journal **lưu bền** (nếu bật) | Mọi distro systemd |
| `/var/log/wtmp`, `/var/log/btmp`, `/var/log/lastlog` | Lịch sử đăng nhập (nhị phân) | |
| `/var/log/` | Thư mục chứa nhiều loại log | |

> **Lưu ý:** Tên và vị trí log có thể khác nhau tùy distro và cấu hình. Dùng `ls -lt /var/log | head` để xem file nào vừa được ghi gần đây.

### Mức ưu tiên (severity)

| Mã | Tên | Ý nghĩa |
|----|-----|---------|
| 0 | `emerg` | Hệ thống không dùng được |
| 1 | `alert` | Cần xử lý ngay |
| 2 | `crit` | Nghiêm trọng |
| 3 | `err` | Lỗi |
| 4 | `warning` | Cảnh báo |
| 5 | `notice` | Bình thường nhưng đáng chú ý |
| 6 | `info` | Thông tin |
| 7 | `debug` | Gỡ lỗi |

`journalctl -p err` hiển thị mức `err` **và nghiêm trọng hơn** (0–3).

### Facility (nguồn) của syslog

`auth`/`authpriv` (xác thực), `kern`, `daemon`, `cron`, `mail`, `user`, `local0`–`local7`...

### Cấu trúc một dòng log syslog

```
Dec 14 10:15:32 web01 sshd[1234]: Failed password for invalid user admin from 203.0.113.5 port 54321 ssh2
 │        │       │      │   │                          │
 │        │       │      │   │                          └─ nội dung thông điệp
 │        │       │      │   └─ PID
 │        │       │      └─ tên chương trình
 │        │       └─ hostname
 │        └─ giờ
 └─ ngày
```

---

## 8.2. Journald

### Lệnh cơ bản

```bash
journalctl                       # toàn bộ journal (cũ → mới), dùng pager
journalctl -xe                   # cuối journal, kèm giải thích (-x) và nhảy tới cuối (-e)
journalctl -b                    # từ lần boot hiện tại
journalctl -b -1                 # lần boot trước
journalctl --list-boots          # liệt kê các lần boot
journalctl -u ssh                # log của unit ssh
journalctl -u ssh -u nginx       # nhiều unit
journalctl -p err                # mức err trở lên
journalctl -p warning..err       # khoảng mức ưu tiên
journalctl --since today
```

### Lọc theo thời gian

```bash
journalctl --since "2026-12-14 09:00:00" --until "2026-12-14 10:00:00"
journalctl --since "1 hour ago"
journalctl --since yesterday --until today
journalctl --since "-30min"
```

### Theo dõi realtime và giới hạn kết quả

```bash
journalctl -f                    # follow (giống tail -f)
journalctl -fu ssh               # follow một unit
journalctl -n 50                 # 50 dòng cuối
journalctl -n 50 --no-pager      # không dùng pager (tiện pipe)
journalctl -r                    # đảo thứ tự (mới nhất trước)
```

### Lọc theo thuộc tính

```bash
journalctl _PID=1234
journalctl _UID=1000
journalctl _COMM=sudo            # theo tên chương trình
journalctl /usr/sbin/sshd        # theo đường dẫn file thực thi
journalctl -k                    # chỉ log kernel (như dmesg)
journalctl -g "error|fail"       # lọc bằng regex (cần systemd mới)
journalctl -u ssh -g "Failed"
```

### Định dạng đầu ra

```bash
journalctl -o short-iso          # timestamp ISO
journalctl -o verbose            # mọi trường
journalctl -o json-pretty -n 1   # JSON (cho script)
journalctl -o cat                # chỉ phần thông điệp
```

### Quản lý dung lượng journal

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=500M    # giữ tối đa 500 MB
sudo journalctl --vacuum-time=2weeks  # giữ 2 tuần
sudo journalctl --verify              # kiểm tra tính toàn vẹn
```

### Lưu journal bền vững (qua reboot)

Mặc định (`Storage=auto`): chỉ lưu bền **nếu thư mục `/var/log/journal` tồn tại**; nếu không, journal ở `/run/log/journal` và **mất khi reboot**.

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
journalctl --list-boots           # giờ thấy nhiều lần boot
```

Hoặc đặt cứng trong `/etc/systemd/journald.conf`:

```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
MaxRetentionSec=1month
```

```bash
sudo systemctl restart systemd-journald
```

> Đọc journal của user khác/hệ thống cần quyền: thêm user vào nhóm `systemd-journal` hoặc `adm`, hoặc dùng `sudo`.

### Ghi log từ script

```bash
logger "Backup bắt đầu"
logger -p user.err -t mybackup "Backup thất bại"
journalctl -t mybackup
```

---

## 8.3. Kernel logs

```bash
dmesg                            # vòng đệm (ring buffer) của kernel
dmesg -T                         # timestamp dễ đọc (ước lượng, có thể lệch sau suspend)
dmesg -w                         # follow
dmesg --level=err,warn
dmesg -H                         # định dạng dễ đọc, có pager
sudo dmesg | tail -n 30
journalctl -k                    # tương đương, nhưng có cả các lần boot trước
journalctl -k -b -1
```

Từ kernel 4.8+ nhiều bản phân phối hạn chế `dmesg` cho user thường (`kernel.dmesg_restrict`); dùng `sudo`.

### Những mẫu thường tìm trong kernel log

| Từ khóa | Ý nghĩa |
|---------|---------|
| `Out of memory: Killed process` | **OOM killer** diệt process vì hết RAM |
| `I/O error`, `EXT4-fs error`, `XFS ... corruption` | Lỗi đĩa/filesystem |
| `Remounting filesystem read-only` | Filesystem bị chuyển sang chỉ đọc do lỗi |
| `segfault at` | Chương trình bị crash do truy cập bộ nhớ sai |
| `link is Down/Up` | Card mạng mất/khôi phục kết nối |
| `usb ... new device` | Thiết bị USB cắm vào |
| `Call Trace`, `kernel BUG`, `Oops` | Lỗi kernel nghiêm trọng |
| `blocked for more than 120 seconds` | Tiến trình kẹt I/O |

---

## 8.4. Công cụ phân tích

### `tail`, `less`, `cat`

```bash
tail -n 100 /var/log/syslog          # 100 dòng cuối
tail -f /var/log/syslog              # theo dõi realtime
tail -F /var/log/nginx/error.log     # -F: tiếp tục theo dõi khi file bị xoay vòng (rotate)
tail -f /var/log/auth.log /var/log/syslog    # nhiều file
less /var/log/syslog                 # xem có phân trang
zcat /var/log/syslog.2.gz | less     # log đã nén
zless /var/log/syslog.2.gz
```

Phím trong `less`: `/từ-khóa` tìm xuôi, `?từ-khóa` tìm ngược, `n`/`N` kết quả kế/trước, `G` cuối, `g` đầu, `F` follow (Ctrl+C để thoát), `q` thoát.

### `grep`

```bash
grep "error" /var/log/syslog
grep -i "error" /var/log/syslog                 # không phân biệt hoa/thường
grep -iE "error|fail|critical" /var/log/syslog  # nhiều mẫu
grep -v "CRON" /var/log/syslog                  # loại trừ
grep -c "Failed password" /var/log/auth.log     # đếm
grep -n "error" /var/log/syslog                 # kèm số dòng
grep -B2 -A5 "error" /var/log/syslog            # kèm 2 dòng trước, 5 dòng sau
grep -r "error" /var/log/nginx/                 # đệ quy
zgrep "error" /var/log/syslog*.gz               # tìm cả file đã nén
```

### Kết hợp `awk`, `sort`, `uniq`, `cut`

```bash
# Top IP đăng nhập SSH thất bại
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head

# Số lỗi theo giờ
grep "error" /var/log/syslog | awk '{print $3}' | cut -d: -f1 | sort | uniq -c

# Top 10 URL được truy cập nhiều nhất (nginx)
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head

# Đếm HTTP status code
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Log nginx: các request 5xx
awk '$9 ~ /^5/' /var/log/nginx/access.log | tail
```

### Lịch sử đăng nhập

```bash
last -n 10                # các lần đăng nhập thành công (wtmp)
sudo lastb -n 10          # các lần đăng nhập THẤT BẠI (btmp)
lastlog                   # lần đăng nhập cuối của mọi user
who ; w
journalctl _COMM=sshd
```

### Logrotate (xoay vòng log)

Logrotate ngăn log tăng vô hạn bằng cách **đổi tên, nén, xóa log cũ**.

| File | Vai trò |
|------|---------|
| `/etc/logrotate.conf` | Cấu hình chung |
| `/etc/logrotate.d/` | Cấu hình riêng từng ứng dụng |
| `/var/lib/logrotate/status` | Trạng thái lần xoay gần nhất |

Ví dụ `/etc/logrotate.d/myapp`:

```
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 appuser adm
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}
```

```bash
sudo logrotate -d /etc/logrotate.d/myapp     # dry-run, chỉ mô phỏng
sudo logrotate -f /etc/logrotate.conf        # ép xoay ngay
```

---

## 8.5. Quy trình chẩn đoán sự cố

### Phương pháp 6 bước

```
1. Xác định triệu chứng   → Cái gì hỏng? Từ khi nào? Có gì thay đổi gần đây?
2. Xem trạng thái         → systemctl status, ps, ss, df, free, top
3. Đọc log                → journalctl -xeu <unit>, /var/log/...
4. Đặt giả thuyết         → Cấu hình? Quyền? Tài nguyên? Mạng? Phụ thuộc?
5. Kiểm chứng và sửa      → Mỗi lần chỉ thay đổi MỘT thứ, ghi lại
6. Xác nhận và ghi nhận   → Service chạy ổn, log sạch, tài liệu hóa nguyên nhân gốc
```

### Bộ lệnh "đầu tiên" khi service lỗi

```bash
systemctl status myapp                       # trạng thái và vài dòng log cuối
journalctl -xeu myapp                        # log chi tiết của unit
journalctl -u myapp --since "10 min ago"
systemctl cat myapp                          # xem file unit thực tế
systemd-analyze verify /etc/systemd/system/myapp.service
systemctl --failed                           # toàn bộ unit lỗi
journalctl -p err -b                         # mọi lỗi từ lúc boot
```

### Kiểm tra tài nguyên

```bash
df -h ; df -i                    # đầy đĩa / hết inode?
free -h                          # hết RAM / swap?
uptime ; top                     # tải CPU
dmesg -T | tail -n 30            # kernel có báo gì?
journalctl -k | grep -i oom      # bị OOM kill?
ss -tlnp                         # cổng nào đang lắng nghe, process nào giữ
```

### Kiểm tra mạng nhanh

```bash
ip -br a                         # IP các interface
ip route
ping -c 3 8.8.8.8                # có ra internet theo IP?
ping -c 3 google.com             # DNS có hoạt động?
ss -tlnp | grep :80
curl -I http://localhost
resolvectl status
```

### Mã thoát thường gặp trong `systemctl status`

| Mã | Ý nghĩa | Hướng xử lý |
|----|---------|-------------|
| `status=1/FAILURE` | Ứng dụng tự thoát với lỗi | Đọc log của chính ứng dụng |
| `status=200/CHDIR` | `WorkingDirectory` không tồn tại/không truy cập được | Kiểm tra đường dẫn, quyền |
| `status=203/EXEC` | Không thực thi được `ExecStart` | Sai đường dẫn, thiếu `x`, sai shebang, sai kiến trúc |
| `status=217/USER` | `User=` không tồn tại | Tạo user hoặc sửa unit |
| `status=226/NAMESPACE` | Lỗi cô lập (hardening) | Kiểm tra `ReadWritePaths=`, `ProtectSystem=` |
| `status=127` | Lệnh/shell không tìm thấy (từ trong script) | Kiểm tra PATH, đường dẫn tuyệt đối |
| `signal=KILL` / `status=9/KILL` | Bị kill (OOM, timeout) | Xem OOM, `TimeoutStopSec` |
| `signal=SEGV` | Crash bộ nhớ | Kiểm tra bản vá, core dump (`coredumpctl`) |
| `Result: start-limit-hit` | Khởi động lại quá nhanh | Sửa lỗi gốc, `systemctl reset-failed` |
| `Result: timeout` | Không sẵn sàng đúng hạn | Tăng `TimeoutStartSec`, kiểm tra `Type=` |

### Các nhóm nguyên nhân thường gặp khi service không chạy

| Nhóm | Ví dụ | Cách kiểm tra |
|------|-------|---------------|
| **Cấu hình** | Sai cú pháp config | `nginx -t`, `sshd -t`, `apachectl configtest` |
| **Quyền** | User không đọc được file/ghi được log | `namei -l`, `ls -l`, `sudo -u user ...`, SELinux/AppArmor |
| **Cổng/Địa chỉ** | Cổng đã bị chiếm | `ss -tlnp \| grep :PORT` |
| **Tài nguyên** | Đầy đĩa, hết RAM, hết inode, hết file descriptor | `df`, `free`, `ulimit -n` |
| **Phụ thuộc** | Database/mạng chưa sẵn sàng | `After=`, `Requires=`, `systemctl list-dependencies` |
| **Đường dẫn/Môi trường** | Biến môi trường thiếu, PATH khác | `Environment=`, `systemctl show -p Environment` |
| **Bảo mật** | SELinux/AppArmor/Firewall chặn | `getenforce`, `aa-status`, `ausearch -m avc`, `ufw status`, `nft list ruleset` |
| **Phần cứng/đĩa** | Lỗi I/O, filesystem ro | `dmesg -T`, `smartctl -a` |

---

## 8.6. Bài tập thực hành (Lab)

### Lab 1: Xem log của SSH

```bash
journalctl -u ssh -n 30 --no-pager          # RHEL: -u sshd
sudo grep sshd /var/log/auth.log | tail -n 20    # RHEL: /var/log/secure
journalctl -u ssh --since "1 hour ago"
journalctl _COMM=sshd -n 20
```

Tạo sự kiện để quan sát: mở một cửa sổ khác, thử `ssh wronguser@localhost` với mật khẩu sai, rồi xem:

```bash
journalctl -u ssh -n 10 --no-pager
sudo lastb | head
```

**Kết quả mong đợi:** Thấy dòng `Failed password for ...` hoặc `Invalid user ...`, và thông tin đăng nhập thành công (`Accepted ...`).

### Lab 2: Xem log boot hiện tại

```bash
journalctl -b | head -n 50
journalctl -b | wc -l
journalctl --list-boots
journalctl -b -p warning
systemd-analyze
```

**Kết quả mong đợi:** Thấy các thông điệp kernel và systemd lúc khởi động. Nếu `--list-boots` chỉ có một mục, journal chưa lưu bền (xem mục 8.2).

### Lab 3: Tìm lỗi trong hệ thống

```bash
journalctl -p err -b --no-pager | head -n 30
journalctl -p err --since today
dmesg --level=err,warn | head
sudo grep -iE "error|fail|critical" /var/log/syslog | tail -n 20
systemctl --failed
```

**Kết quả mong đợi:** Lập danh sách các lỗi (nếu có), phân loại: lỗi nào đáng quan tâm, lỗi nào vô hại (ví dụ cảnh báo thiết bị ảo hóa).

### Lab 4: Theo dõi log realtime

```bash
# Cửa sổ 1
journalctl -f
# hoặc
sudo tail -f /var/log/syslog

# Cửa sổ 2: sinh log
logger "Kiem tra log realtime"
sudo systemctl restart ssh
ssh wronguser@localhost
```

Theo dõi theo unit:

```bash
journalctl -fu ssh
```

**Kết quả mong đợi:** Dòng log xuất hiện ngay khi sự kiện xảy ra. Thoát bằng `Ctrl+C`.

### Lab 5: Tạo một systemd service bị lỗi

Dùng service từ Module 2 hoặc tạo mới. Ở đây tạo một service **lỗi cấu hình có chủ ý** (thiếu thư mục làm việc):

```bash
sudo tee /etc/systemd/system/brokenapp.service > /dev/null <<'EOF'
[Unit]
Description=Broken Demo App

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/khong-ton-tai
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=no

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl start brokenapp
```

(Nếu chưa có `appuser` và `/opt/myapp/app.py`, hãy làm Lab 4 của Module 2 trước.)

**Kết quả mong đợi:** `systemctl start` báo `Job for brokenapp.service failed`.

### Lab 6: Phân tích nguyên nhân từ journalctl

```bash
systemctl status brokenapp
journalctl -xeu brokenapp --no-pager | tail -n 20
journalctl -u brokenapp -o short-iso
systemctl show brokenapp -p Result,ExecMainStatus,ExecMainCode
```

Đọc kết quả: dấu hiệu `status=200/CHDIR` và thông báo *Changing to the requested working directory failed: No such file or directory*.

**Bảng suy luận:**

| Quan sát | Kết luận |
|----------|----------|
| `200/CHDIR` | `WorkingDirectory` có vấn đề |
| `ls -ld /opt/khong-ton-tai` → không có | Thư mục không tồn tại |

### Lab 7: Khắc phục service và xác nhận hoạt động

```bash
sudo sed -i 's#/opt/khong-ton-tai#/opt/myapp#' /etc/systemd/system/brokenapp.service
sudo systemctl daemon-reload
sudo systemctl reset-failed brokenapp
sudo systemctl start brokenapp
systemctl status brokenapp
journalctl -u brokenapp -n 5 --no-pager
```

Dọn dẹp:

```bash
sudo systemctl stop brokenapp
sudo rm /etc/systemd/system/brokenapp.service
sudo systemctl daemon-reload
```

**Kết quả mong đợi:** `active (running)`, log có dòng `App started`/`heartbeat`. Ghi lại: triệu chứng → nguyên nhân gốc → cách sửa → cách xác nhận.

### Lab bổ sung

**1. Thống kê đăng nhập SSH thất bại:**

```bash
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head
```

**2. Sinh và xoay vòng log thử:**

```bash
sudo mkdir -p /var/log/demo && sudo bash -c 'for i in $(seq 1 1000); do echo "line $i" >> /var/log/demo/app.log; done'
sudo tee /etc/logrotate.d/demo > /dev/null <<'EOF'
/var/log/demo/*.log {
    size 1k
    rotate 3
    compress
    missingok
    notifempty
}
EOF
sudo logrotate -d /etc/logrotate.d/demo
sudo logrotate -f /etc/logrotate.d/demo
ls -l /var/log/demo
# Dọn dẹp
sudo rm -rf /var/log/demo /etc/logrotate.d/demo
```

**3. Quan sát OOM (chỉ đọc):**

```bash
journalctl -k | grep -iE "oom|out of memory"
```

**4. Bật journal bền vững** (mục 8.2) và xác nhận bằng `journalctl --list-boots` sau một lần reboot.

**5. Viết "báo cáo sự cố" ngắn** (mẫu): Triệu chứng • Thời điểm • Log liên quan • Nguyên nhân gốc • Cách khắc phục • Biện pháp phòng ngừa.

---

## 8.7. Xử lý sự cố nhanh (về chính hệ thống log)

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| `journalctl` chỉ có log từ lần boot hiện tại | Journal chưa lưu bền | Tạo `/var/log/journal` hoặc `Storage=persistent` |
| `No journal files were found` / không đủ quyền | User thiếu quyền | Dùng `sudo` hoặc thêm vào `systemd-journal`/`adm` |
| Không thấy `/var/log/syslog` | Không cài rsyslog, hoặc RHEL (dùng `messages`) | Dùng `journalctl`, hoặc `apt install rsyslog` |
| `/var/log` đầy | Log phình, logrotate lỗi | `du -ah /var/log \| sort -rh \| head`, `journalctl --vacuum-size`, kiểm tra `logrotate -d` |
| Dung lượng chưa giải phóng sau khi xóa log | Process vẫn giữ file mở | `sudo lsof +L1`; restart service hoặc `truncate -s 0 file` |
| Log không xoay vòng | Cấu hình sai, quyền sai | `logrotate -d`, `/var/lib/logrotate/status` |
| Thời gian trong log sai | Giờ hệ thống lệch | `timedatectl`, bật `systemd-timesyncd`/`chrony` |
| Log quá ồn | Mức debug bật | Giảm mức log trong config ứng dụng, lọc bằng `-p` |

---

## 8.8. Checklist tự đánh giá

- [ ] Nêu đúng vị trí log xác thực, log hệ thống trên Debian/Ubuntu **và** RHEL.
- [ ] Phân biệt journald (nhị phân) với rsyslog (văn bản).
- [ ] Dùng `journalctl` với `-u`, `-b`, `-p`, `--since`, `-f`, `-k`, `-g`.
- [ ] Đưa journal vào chế độ lưu bền vững và giới hạn dung lượng.
- [ ] Đọc `dmesg` và nhận ra OOM, lỗi I/O, filesystem read-only.
- [ ] Dùng `tail -f`, `grep`, `less`, `awk`, `zgrep` để phân tích log.
- [ ] Đọc được mã thoát `200/CHDIR`, `203/EXEC`, `217/USER`, `start-limit-hit`.
- [ ] Thực hiện đúng quy trình: triệu chứng → status → log → giả thuyết → sửa → xác nhận.
- [ ] Cấu hình được logrotate cơ bản.
- [ ] Biết kiểm tra tài nguyên (đĩa, inode, RAM) khi gặp sự cố.

---

## 8.9. Lưu ý quan trọng

1. **Đọc log trước khi đoán.** Hầu hết nguyên nhân nằm sẵn trong `journalctl -xeu <unit>`.
2. **Chỉ thay đổi một thứ mỗi lần** và ghi lại. Nếu đổi nhiều thứ cùng lúc, bạn không biết cái nào đã sửa được lỗi.
3. **Tìm nguyên nhân gốc,** không chỉ xử lý triệu chứng (restart service để "hết lỗi" mà không biết vì sao nó chết).
4. **Không xóa log để "giải phóng dung lượng"** bằng `rm` khi service đang ghi; dùng `truncate -s 0`, logrotate, hoặc `journalctl --vacuum-*`. Xóa file mà process còn mở sẽ **không** giải phóng dung lượng.
5. **Bảo mật log:** giữ quyền chặt (`640`), không để lộ dữ liệu nhạy cảm, cân nhắc gửi log về server tập trung (rsyslog/Loki/ELK) để chống sửa/xóa khi bị xâm nhập.
6. **Giờ hệ thống phải chính xác** (NTP) để đối chiếu log giữa các máy.
7. **Dùng `journalctl -f` khi tái hiện lỗi** để thấy log đúng lúc sự kiện xảy ra.
8. **Cẩn thận khi chia sẻ log:** ẩn IP, tên user, token, đường dẫn nội bộ.
9. **Đừng bỏ qua cảnh báo (`warning`)**: chúng thường là dấu hiệu sớm của lỗi sắp xảy ra.

---

## Tài liệu tham khảo

- `man journalctl`, `man journald.conf`, `man systemd.exec`, `man dmesg`
- `man rsyslogd`, `man rsyslog.conf`, `man logrotate`, `man logger`
- `man systemd.service` (phần *Exit status*), `man systemd.journal-fields`
