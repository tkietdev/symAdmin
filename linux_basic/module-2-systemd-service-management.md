# Module 2. Systemd & Service Management

**Mức ưu tiên:** Rất quan trọng, đây là một trong những phần quan trọng nhất đối với Linux Sysadmin.

**Mục tiêu học tập:** Sau module này bạn có thể:

- Giải thích systemd làm gì và các loại unit.
- Điều khiển service thành thạo (`start`, `stop`, `enable`, `mask`...) và phân biệt từng lệnh.
- Viết, nạp, gỡ lỗi một service file cho ứng dụng của riêng mình.
- Hiểu dependency (`After`, `Requires`, `Wants`) và cơ chế tự khởi động lại (`Restart`).
- Dùng timer thay cho cron ở mức cơ bản.

> ⚠️ **An toàn:** Nếu bạn đang đăng nhập qua SSH, **đừng `stop`/`disable` SSH** trên máy từ xa quan trọng. Hãy thực hành trên VM và dùng console của VM.

---

## 2.1. Systemd là gì?

Systemd là **init system và service manager** chạy với **PID 1** trên hầu hết distro hiện đại (Ubuntu, Debian, RHEL, Rocky, Alma, Fedora, openSUSE, Arch...).

### Nhiệm vụ chính

| Nhiệm vụ | Giải thích |
|----------|-----------|
| Quản lý service | Khởi động, dừng, giám sát, tự khởi động lại |
| Khởi chạy tiến trình hệ thống | Mọi thứ sau kernel/initramfs đều do systemd bắt đầu |
| Quản lý dependency | Biết service nào cần chạy trước/sau, chạy **song song** những gì không phụ thuộc nhau |
| Quản lý target | Nhóm unit để định nghĩa trạng thái hệ thống (thay cho runlevel) |
| Quản lý timer | Lập lịch thực thi (thay thế cron trong nhiều trường hợp) |
| Thu thập log (journald) | Gom log stdout/stderr của service và log hệ thống |
| Quản lý cgroup | Mỗi service nằm trong một cgroup, kiểm soát/dọn dẹp toàn bộ tiến trình con khi stop |

### Các công cụ đi kèm

| Công cụ | Vai trò |
|---------|---------|
| `systemctl` | Điều khiển systemd và các unit |
| `journalctl` | Truy vấn log từ journald |
| `systemd-analyze` | Phân tích thời gian boot, kiểm tra unit file |
| `loginctl` | Quản lý session đăng nhập |
| `timedatectl` | Quản lý thời gian/múi giờ |
| `hostnamectl` | Quản lý hostname |

### Ưu và nhược

- **Ưu:** boot song song nhanh, theo dõi service chính xác bằng cgroup, cấu hình khai báo thống nhất, tích hợp log.
- **Nhược/tranh cãi:** phạm vi lớn, phức tạp; khác với triết lý Unix "mỗi công cụ làm một việc".

---

## 2.2. Các loại Unit

| Unit | Chức năng | Ví dụ |
|------|-----------|-------|
| `.service` | Quản lý dịch vụ/tiến trình | `ssh.service`, `nginx.service` |
| `.target` | Nhóm các unit, xác định trạng thái hệ thống | `multi-user.target`, `graphical.target` |
| `.socket` | Socket activation: systemd lắng nghe cổng, khi có kết nối mới khởi động service | `ssh.socket`, `docker.socket` |
| `.timer` | Lập lịch thực thi một unit khác | `apt-daily.timer` |
| `.mount` | Quản lý mount point | `home.mount` |
| `.automount` | Tự động mount khi có truy cập | `mnt-nfs.automount` |
| `.path` | Theo dõi thay đổi filesystem để kích hoạt unit | `cups.path` |
| `.slice` | Nhóm cgroup để giới hạn tài nguyên | `user.slice`, `system.slice` |

### Vị trí unit file (thứ tự ưu tiên giảm dần)

| Đường dẫn | Ý nghĩa |
|-----------|---------|
| `/etc/systemd/system/` | Unit do **admin** tạo/ghi đè. **Ưu tiên cao nhất** |
| `/run/systemd/system/` | Unit tạo lúc runtime, mất khi reboot |
| `/lib/systemd/system/` hoặc `/usr/lib/systemd/system/` | Unit do **package** cài. **Không sửa trực tiếp** |

> 💡 Muốn thay đổi unit của package: dùng `systemctl edit <unit>` (tạo drop-in override), không sửa file trong `/lib/systemd/system/` vì sẽ bị ghi đè khi cập nhật gói.

### Tên service SSH theo distro

| Distro | Tên unit |
|--------|----------|
| Ubuntu / Debian | `ssh.service` |
| RHEL / Rocky / Alma / Fedora | `sshd.service` |

> Từ Ubuntu 22.10/24.04, SSH có thể chạy theo **socket activation** (`ssh.socket`). Khi đó chỉ `stop ssh.service` có thể bị socket kích hoạt lại khi có kết nối mới. Kiểm tra bằng `systemctl status ssh.socket`.

---

## 2.3. Các lệnh phải biết

### Điều khiển service

```bash
systemctl status ssh        # trạng thái chi tiết + vài dòng log cuối
systemctl start ssh         # chạy ngay
systemctl stop ssh          # dừng ngay
systemctl restart ssh       # dừng rồi chạy lại
systemctl reload ssh        # nạp lại cấu hình, không ngắt tiến trình (nếu service hỗ trợ)
systemctl reload-or-restart ssh   # reload nếu được, không thì restart

systemctl enable ssh        # bật tự khởi động khi boot
systemctl disable ssh       # tắt tự khởi động
systemctl enable --now ssh  # enable và start cùng lúc
systemctl disable --now ssh # disable và stop cùng lúc
```

### Kiểm tra trạng thái (dùng được trong script)

```bash
systemctl is-active ssh     # active / inactive / failed (exit code 0 nếu active)
systemctl is-enabled ssh    # enabled / disabled / masked / static
systemctl is-failed ssh
```

### Liệt kê

```bash
systemctl list-units --type=service              # unit đang được nạp
systemctl list-units --type=service --state=failed   # chỉ service lỗi
systemctl --failed                               # viết tắt
systemctl list-unit-files --type=service         # tất cả unit file và trạng thái enable
systemctl list-timers                            # các timer
systemctl get-default                            # target mặc định
systemctl list-dependencies ssh                  # cây phụ thuộc
```

### Xem và sửa unit

```bash
systemctl cat ssh                # in nội dung unit (kể cả drop-in)
systemctl show ssh               # tất cả thuộc tính
systemctl show -p MainPID --value ssh   # lấy riêng một thuộc tính
sudo systemctl edit ssh          # tạo drop-in override
sudo systemctl edit --full ssh   # sửa toàn bộ bản sao unit
sudo systemctl daemon-reload     # BẮT BUỘC sau khi tạo/sửa unit file
```

### Chặn hẳn một service

```bash
sudo systemctl mask ssh      # liên kết unit tới /dev/null, không thể start (kể cả do dependency)
sudo systemctl unmask ssh
```

### Xử lý service lỗi

```bash
sudo systemctl reset-failed            # xóa trạng thái failed / start-limit-hit
sudo systemctl reset-failed myapp
```

### Phân biệt các lệnh

| Lệnh | Tác dụng | Ảnh hưởng lúc boot? |
|------|----------|---------------------|
| `start` | Chạy service **ngay bây giờ** | Không |
| `stop` | Dừng ngay | Không |
| `restart` | Dừng rồi chạy lại (ngắt kết nối hiện có) | Không |
| `reload` | Yêu cầu service nạp lại cấu hình, giữ tiến trình (cần `ExecReload` hoặc service hỗ trợ SIGHUP) | Không |
| `enable` | Tạo symlink để tự chạy khi boot | **Có** |
| `disable` | Xóa symlink | **Có** |
| `mask` | Chặn hoàn toàn, không thể start | Có |

> 🔑 **Ghi nhớ:** `start/stop` quyết định trạng thái **hiện tại**; `enable/disable` quyết định trạng thái **lần boot sau**. Hai việc độc lập nhau.

### Đọc output `systemctl status`

```
● myapp.service - My Python Application
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-14 10:00:00 UTC; 5min ago
   Main PID: 1234 (python3)
      Tasks: 1 (limit: 4545)
     Memory: 9.1M
        CPU: 120ms
     CGroup: /system.slice/myapp.service
             └─1234 /usr/bin/python3 /opt/myapp/app.py
```

| Dòng | Ý nghĩa |
|------|---------|
| `Loaded` | Đường dẫn unit, enabled/disabled |
| `Active` | `active (running)`, `inactive (dead)`, `failed`, `activating (auto-restart)` |
| `Main PID` | PID tiến trình chính |
| `CGroup` | Toàn bộ tiến trình thuộc service |
| Các dòng log cuối | Gợi ý nguyên nhân khi lỗi |

---

## 2.4. Systemd Service File

### Ví dụ chuẩn

```ini
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Mục `[Unit]`: mô tả và phụ thuộc

| Directive | Ý nghĩa |
|-----------|---------|
| `Description=` | Mô tả hiển thị ở `status`/log |
| `Documentation=` | Link tài liệu |
| `After=` | **Thứ tự**: unit này chạy **sau** các unit được liệt kê |
| `Before=` | Chạy **trước** các unit được liệt kê |
| `Wants=` | Phụ thuộc **mềm**: muốn có unit kia, nhưng nó lỗi thì vẫn chạy tiếp |
| `Requires=` | Phụ thuộc **cứng**: unit kia lỗi/dừng thì unit này cũng bị ảnh hưởng |
| `BindsTo=`, `PartOf=` | Gắn chặt hơn vòng đời với unit khác |
| `Conflicts=` | Không chạy cùng lúc với unit kia |
| `StartLimitIntervalSec=`, `StartLimitBurst=` | Giới hạn số lần start trong một khoảng thời gian (mặc định 5 lần/10 giây) |

> 🔑 **Điểm hay nhầm:** `After=` chỉ quy định **thứ tự**, **không** kéo unit kia vào chạy. Muốn vừa kéo vào vừa đúng thứ tự, dùng cả `Wants=`/`Requires=` **và** `After=`.

**`network.target` vs `network-online.target`:**

| Target | Ý nghĩa |
|--------|---------|
| `network.target` | Stack mạng đã được khởi động (chưa chắc đã có IP) |
| `network-online.target` | Mạng đã sẵn sàng, đã có địa chỉ. Dùng với `Wants=network-online.target` + `After=network-online.target` nếu app cần kết nối ngay |

### Mục `[Service]`: cách chạy

| Directive | Ý nghĩa |
|-----------|---------|
| `Type=` | Cách systemd biết service đã "sẵn sàng" (xem bảng dưới) |
| `User=`, `Group=` | Chạy dưới user/group nào. **Không nên chạy ứng dụng bằng root** nếu không cần |
| `WorkingDirectory=` | Thư mục làm việc |
| `Environment=` | Đặt biến môi trường: `Environment=APP_ENV=prod` |
| `EnvironmentFile=` | Nạp biến từ file: `EnvironmentFile=/etc/myapp/myapp.env` |
| `ExecStartPre=` | Lệnh chạy **trước** `ExecStart` (kiểm tra cấu hình...) |
| `ExecStart=` | Lệnh chính. **Phải dùng đường dẫn tuyệt đối** |
| `ExecStartPost=` | Chạy sau khi start |
| `ExecReload=` | Lệnh xử lý `systemctl reload`, ví dụ `/bin/kill -HUP $MAINPID` |
| `ExecStop=` | Lệnh dừng tùy chỉnh (mặc định gửi SIGTERM) |
| `Restart=` | Chính sách tự khởi động lại (xem bảng) |
| `RestartSec=` | Chờ bao lâu trước khi restart (mặc định 100ms) |
| `TimeoutStartSec=`, `TimeoutStopSec=` | Thời gian chờ start/stop, quá hạn thì coi là lỗi/SIGKILL |
| `StandardOutput=`, `StandardError=` | Mặc định đi vào journal |
| `LimitNOFILE=` | Giới hạn số file mở |

**Các giá trị `Type=`:**

| Type | Khi nào dùng |
|------|--------------|
| `simple` (mặc định khi có `ExecStart`) | Tiến trình trong `ExecStart` chính là tiến trình chính, chạy foreground |
| `exec` | Như `simple` nhưng systemd chờ tới khi `exec()` thành công (phát hiện lỗi đường dẫn sớm hơn) |
| `forking` | Daemon tự `fork()` rồi cha thoát; thường kèm `PIDFile=` |
| `oneshot` | Chạy một việc rồi kết thúc (script cấu hình); thường kèm `RemainAfterExit=yes` |
| `notify` | Service báo "sẵn sàng" qua `sd_notify` |
| `idle` | Trì hoãn đến khi các job khác xong |

**Các giá trị `Restart=`:**

| Giá trị | Restart khi... |
|---------|----------------|
| `no` (mặc định) | Không bao giờ |
| `on-success` | Thoát sạch (exit 0) |
| `on-failure` | Exit code khác 0, bị kill bởi tín hiệu "không sạch", timeout, watchdog |
| `on-abnormal` | Bị signal, timeout, watchdog (không tính exit code khác 0) |
| `always` | Luôn luôn, kể cả khi thoát sạch (trừ khi do `systemctl stop`) |

> 💡 Với `on-failure`: thoát bằng **SIGTERM, SIGINT, SIGHUP, SIGPIPE** được coi là "sạch" (không restart), còn **SIGKILL**, **SIGSEGV**, **SIGABRT** được coi là lỗi (có restart). `systemctl stop` không bao giờ kích hoạt restart.

### Mục `[Install]`: tích hợp khi `enable`

| Directive | Ý nghĩa |
|-----------|---------|
| `WantedBy=multi-user.target` | Khi `enable`, tạo symlink trong `multi-user.target.wants/`. Service sẽ chạy khi hệ thống đạt target này (chế độ nhiều người dùng không đồ họa), cách dùng phổ biến nhất cho service server |
| `RequiredBy=` | Như trên nhưng phụ thuộc cứng |
| `Alias=` | Tên thay thế |

> Mục `[Install]` **chỉ** có tác dụng với lệnh `enable`/`disable`. `start` không đọc nó.

### Một số tùy chọn bảo mật (hardening) nên biết

```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true
```

Kiểm tra mức độ an toàn của unit: `systemd-analyze security myapp.service`

### Drop-in override (cách sửa unit đúng)

```bash
sudo systemctl edit ssh
```

Nhập (ví dụ) phần cần ghi đè:

```ini
[Service]
Restart=always
RestartSec=5
```

File được lưu tại `/etc/systemd/system/ssh.service.d/override.conf`. Hoàn tác bằng `sudo systemctl revert ssh`.

---

## 2.5. Timer (thay thế cron cơ bản)

Một timer cần **hai file**: `.timer` và `.service` cùng tên.

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Backup job

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers
systemd-analyze calendar "*-*-* 02:00:00"    # kiểm tra cú pháp lịch
```

| Directive | Ý nghĩa |
|-----------|---------|
| `OnCalendar=` | Lịch theo thời gian thực (giống cron) |
| `OnBootSec=` | Sau khi boot bao lâu |
| `OnUnitActiveSec=` | Sau lần chạy trước bao lâu |
| `Persistent=true` | Bù chạy nếu máy tắt đúng lúc đến hạn |

Lưu ý: **enable timer** (`backup.timer`), không enable service.

---

## 2.6. Target

```bash
systemctl get-default                                  # xem target mặc định
sudo systemctl set-default multi-user.target           # đặt mặc định (không GUI)
sudo systemctl isolate rescue.target                   # chuyển ngay sang target khác
systemctl list-units --type=target                     # target đang hoạt động
```

| Target | Ý nghĩa |
|--------|---------|
| `multi-user.target` | Nhiều người dùng, không GUI |
| `graphical.target` | Có GUI |
| `rescue.target` | Cứu hộ, đơn người dùng |
| `emergency.target` | Tối thiểu nhất |
| `network-online.target` | Mạng đã sẵn sàng |
| `timers.target` | Chứa các timer |

---

## 2.7. Bài tập thực hành (Lab)

> Làm trên VM Ubuntu/Debian. Với RHEL-family, thay `ssh` bằng `sshd`.

### Lab 1: Kiểm tra SSH service

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
systemctl cat ssh
systemctl list-dependencies ssh
```

Nếu chưa cài: `sudo apt install openssh-server`.

**Kết quả mong đợi:** Biết SSH đang `active/enabled`, unit file nằm ở đâu, và đọc được các mục `[Unit]`, `[Service]`, `[Install]`.

### Lab 2: Dừng và khởi động SSH

```bash
sudo systemctl stop ssh
systemctl status ssh
ss -tlnp | grep :22          # không còn lắng nghe cổng 22 (nếu không có socket activation)
sudo systemctl start ssh
systemctl status ssh
ss -tlnp | grep :22
```

**Kết quả mong đợi:** Thấy trạng thái chuyển `inactive (dead)` rồi `active (running)`. Nếu cổng 22 vẫn mở sau khi stop, đó là do `ssh.socket`.

### Lab 3: Cấu hình SSH tự khởi động khi boot

```bash
sudo systemctl disable ssh
systemctl is-enabled ssh           # disabled
ls -l /etc/systemd/system/multi-user.target.wants/ | grep ssh
sudo systemctl enable ssh
systemctl is-enabled ssh           # enabled
ls -l /etc/systemd/system/multi-user.target.wants/ | grep ssh
```

**Kết quả mong đợi:** Thấy rõ `enable` chỉ là tạo/xóa **symlink**. Việc này không đổi trạng thái đang chạy.

### Lab 4: Tạo service chạy Python

**Bước 1.** Tạo user chạy ứng dụng và thư mục:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser
sudo mkdir -p /opt/myapp
```

**Bước 2.** Tạo ứng dụng `/opt/myapp/app.py`:

```bash
sudo tee /opt/myapp/app.py > /dev/null <<'EOF'
import time, datetime
print("App started", flush=True)
while True:
    print(f"heartbeat {datetime.datetime.now().isoformat()}", flush=True)
    time.sleep(5)
EOF
sudo chown -R appuser:appuser /opt/myapp
```

> `flush=True` giúp log xuất hiện ngay trong journal. Python buffer stdout khi không chạy trên terminal. Cách khác là dùng `python3 -u` hoặc `Environment=PYTHONUNBUFFERED=1`.

**Bước 3.** Tạo `/etc/systemd/system/myapp.service`:

```bash
sudo tee /etc/systemd/system/myapp.service > /dev/null <<'EOF'
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

**Bước 4.** Nạp và chạy:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service   # kiểm tra cú pháp
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
journalctl -u myapp -f          # Ctrl+C để thoát
```

**Kết quả mong đợi:** Service `active (running)`, journal in dòng `heartbeat` mỗi 5 giây.

### Lab 5: Tự khởi động khi ứng dụng lỗi

```bash
# Giết bằng SIGKILL → coi là lỗi → sẽ restart
sudo kill -9 $(systemctl show -p MainPID --value myapp)
sleep 4
systemctl status myapp              # PID mới, "Active: active (running)"

# Dừng bằng SIGTERM → coi là thoát sạch → KHÔNG restart (với on-failure)
sudo kill -15 $(systemctl show -p MainPID --value myapp)
sleep 4
systemctl status myapp              # inactive (dead)

sudo systemctl start myapp
```

Thử đổi sang `Restart=always`, chạy `sudo systemctl daemon-reload && sudo systemctl restart myapp`, rồi lặp lại `kill -15`, lần này service được chạy lại.

**Kết quả mong đợi:** Hiểu khác biệt `on-failure` và `always`, và vì sao `systemctl stop` không bị restart.

### Lab 6: Cố tình làm sai `ExecStart`

```bash
sudo sed -i 's#/usr/bin/python3#/usr/bin/python99#' /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
sudo systemctl restart myapp
systemctl status myapp
journalctl -u myapp -n 20 --no-pager
```

Quan sát:

- `status=203/EXEC` nghĩa là systemd không thực thi được lệnh trong `ExecStart`.
- Do `Restart=on-failure`, service có thể bị lặp lại vài lần rồi báo `start-limit-hit`.

**Kết quả mong đợi:** Đọc được nguyên nhân từ `status` và `journalctl`.

### Lab 7: Khắc phục và xác nhận

```bash
sudo sed -i 's#/usr/bin/python99#/usr/bin/python3#' /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
sudo systemctl reset-failed myapp
sudo systemctl restart myapp
systemctl status myapp
systemctl is-active myapp
```

**Kết quả mong đợi:** `active (running)`. Đây là quy trình chuẩn: **sửa → daemon-reload → reset-failed → restart → kiểm tra**.

### Lab bổ sung (tùy chọn)

1. Thử `reload` một service không hỗ trợ và xem thông báo lỗi.
2. Tạo drop-in override cho `myapp` bằng `systemctl edit` để đặt `Environment=APP_ENV=prod`, kiểm tra bằng `systemctl show myapp -p Environment`.
3. Tạo timer chạy mỗi phút ghi một dòng vào file, xem bằng `systemctl list-timers`.
4. Chạy `systemd-analyze security myapp` và thêm 2 tùy chọn hardening.

---

## 2.8. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|-------------|------------------------|-----------|
| `Unit myapp.service could not be found` | Sai tên/đường dẫn, quên `daemon-reload` | Kiểm tra `/etc/systemd/system/`, chạy `daemon-reload` |
| `status=203/EXEC` | Sai đường dẫn, file không có quyền thực thi, sai shebang | Kiểm tra `ExecStart` bằng đường dẫn tuyệt đối, `ls -l`, `chmod +x` |
| `status=200/CHDIR` | `WorkingDirectory` không tồn tại | Tạo thư mục hoặc sửa đường dẫn |
| `status=217/USER` | `User=` không tồn tại | Tạo user hoặc sửa `User=` |
| `status=1/FAILURE` | Ứng dụng tự thoát với lỗi | Xem `journalctl -u myapp` để đọc lỗi của chính ứng dụng |
| `start-limit-hit` | Restart quá nhanh vượt giới hạn | Sửa lỗi gốc, `systemctl reset-failed`, tăng `RestartSec` |
| Sửa unit mà không có tác dụng | Chưa `daemon-reload` | `sudo systemctl daemon-reload` rồi restart |
| `enable` được nhưng không chạy sau reboot | Thiếu `[Install]`, sai target, lỗi dependency | `systemctl cat`, `journalctl -b -u myapp` |
| `Job for X failed because the control process exited` | Lỗi ở `ExecStartPre`/`ExecStart` | `systemctl status X` và `journalctl -xeu X` |
| Log Python không hiện ngay | Buffer stdout | `flush=True`, `python3 -u` hoặc `PYTHONUNBUFFERED=1` |
| Tiến trình còn sót sau stop | Tiến trình con thoát khỏi cgroup | Dùng `KillMode=control-group` (mặc định), kiểm tra `ExecStop` |

**Quy trình gỡ lỗi chuẩn:**

```bash
systemctl status myapp
journalctl -xeu myapp
systemctl cat myapp
sudo systemd-analyze verify /etc/systemd/system/myapp.service
```

---

## 2.9. Checklist tự đánh giá

- [ ] Phân biệt `start`/`enable`/`restart`/`reload`/`disable`/`mask` và nói được ví dụ cho từng lệnh.
- [ ] Biết unit do package và do admin nằm ở đâu, và vì sao không sửa trực tiếp trong `/lib/systemd/system/`.
- [ ] Viết được service file hoàn chỉnh từ đầu và giải thích từng dòng.
- [ ] Phân biệt `After=` với `Requires=`/`Wants=`.
- [ ] Giải thích được `Type=simple`, `forking`, `oneshot`.
- [ ] Biết khi nào dùng `Restart=on-failure` và `always`.
- [ ] Nhớ phải `daemon-reload` sau khi sửa unit.
- [ ] Đọc được `status` và `journalctl -u` để tìm nguyên nhân lỗi.
- [ ] Biết tạo timer cơ bản và liệt kê bằng `list-timers`.

---

## 2.10. Lưu ý quan trọng

1. **Không sửa trực tiếp** file trong `/lib/systemd/system/`. Dùng `systemctl edit` hoặc đặt file ở `/etc/systemd/system/`.
2. **Luôn `daemon-reload`** sau khi tạo/sửa unit file.
3. `ExecStart` phải dùng **đường dẫn tuyệt đối**, và systemd **không phải shell**: pipe, `&&`, `$VAR` không hoạt động trừ khi bọc bằng `/bin/bash -c "..."`.
4. **Không chạy ứng dụng bằng root** nếu không bắt buộc. Tạo user riêng.
5. `enable` ≠ `start`. Dùng `enable --now` nếu muốn cả hai.
6. Cẩn thận với `mask`/`disable` trên service quan trọng (sshd, networking) khi đang quản trị từ xa.

---

## Tài liệu tham khảo

- `man systemd.unit`, `man systemd.service`, `man systemd.exec`, `man systemd.timer`
- `man systemctl`, `man systemd-analyze`
- Tài liệu chính thức: https://www.freedesktop.org/software/systemd/man/
