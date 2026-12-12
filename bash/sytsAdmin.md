# Bash cho Sysadmin: Phần 2

Phần 2 nối tiếp tài liệu *Hướng dẫn các lệnh Bash thông dụng* (phần 1). Phần này tập trung vào các công cụ quản trị server Linux hằng ngày. Mỗi lệnh đều có ví dụ, các thao tác dễ gây sự cố được đánh dấu ⚠️.

> **Phạm vi:** ví dụ viết cho Ubuntu/Debian và RHEL/CentOS/Rocky/AlmaLinux. Khi hai họ khác nhau, tài liệu ghi rõ cả hai.
> **Cách thực hành an toàn:** hãy thử trên máy ảo (VM) hoặc server thử nghiệm, không thử lần đầu trên production.

## Mục lục

**Nhóm ưu tiên cao (dùng gần như mỗi ngày)**

1. [Quản lý dịch vụ và log](#1-quản-lý-dịch-vụ-và-log)
2. [Quản lý người dùng và nhóm](#2-quản-lý-người-dùng-và-nhóm)
3. [Quản lý gói phần mềm](#3-quản-lý-gói-phần-mềm)
4. [Mạng chi tiết](#4-mạng-chi-tiết)
5. [Firewall](#5-firewall)

**Nhóm ưu tiên trung bình**

6. [Ổ đĩa và lưu trữ](#6-ổ-đĩa-và-lưu-trữ)
7. [Quản lý tiến trình nâng cao](#7-quản-lý-tiến-trình-nâng-cao)
8. [Bảo mật SSH và hệ thống](#8-bảo-mật-ssh-và-hệ-thống)
9. [Thông tin hệ thống](#9-thông-tin-hệ-thống)
10. [Lập lịch hiện đại: systemd timers và at](#10-lập-lịch-hiện-đại-systemd-timers-và-at)

**Tổng kết**

11. [Quy trình xử lý sự cố nhanh](#11-quy-trình-xử-lý-sự-cố-nhanh)
12. [Tổng hợp cảnh báo an toàn](#12-tổng-hợp-cảnh-báo-an-toàn)

---

# NHÓM ƯU TIÊN CAO

## 1. Quản lý dịch vụ và log

### 1.1 systemctl: điều khiển dịch vụ

Hầu hết distro hiện đại dùng **systemd** để quản lý dịch vụ (service). `systemctl` là công cụ chính.

```bash
systemctl status nginx              # trạng thái, PID, vài dòng log gần nhất
sudo systemctl start nginx          # khởi động
sudo systemctl stop nginx           # dừng
sudo systemctl restart nginx        # dừng rồi chạy lại (có gián đoạn)
sudo systemctl reload nginx         # nạp lại cấu hình, không ngắt kết nối (nếu dịch vụ hỗ trợ)

sudo systemctl enable nginx         # tự chạy khi khởi động máy
sudo systemctl disable nginx        # bỏ tự chạy khi khởi động
sudo systemctl enable --now nginx   # bật tự chạy và khởi động ngay

systemctl is-active nginx           # in "active" hoặc "inactive" (hữu ích trong script)
systemctl is-enabled nginx          # in "enabled" hoặc "disabled"
```

Liệt kê và tìm lỗi:

```bash
systemctl list-units --type=service              # các service đang nạp
systemctl list-units --type=service --state=running
systemctl --failed                               # các service bị lỗi
systemctl list-unit-files --type=service         # tất cả service và trạng thái enable
systemctl cat nginx                              # xem nội dung unit file
```

Chặn hẳn một dịch vụ và nạp lại cấu hình systemd:

```bash
sudo systemctl mask cups            # chặn không cho khởi động (kể cả thủ công)
sudo systemctl unmask cups
sudo systemctl daemon-reload        # bắt buộc sau khi sửa file unit
```

> ⚠️ `restart` làm gián đoạn dịch vụ. Trên production, ưu tiên `reload` nếu có hỗ trợ, và kiểm tra cấu hình trước (ví dụ `sudo nginx -t`) rồi mới nạp lại.
> ⚠️ Đừng `stop` hoặc `disable` dịch vụ như `sshd` khi đang kết nối SSH từ xa, bạn có thể tự khóa mình ra ngoài.

**Ví dụ tạo service riêng:** file `/etc/systemd/system/myapp.service`

```ini
[Unit]
Description=My App
After=network.target

[Service]
User=deploy
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/run.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

> Chạy dịch vụ bằng user riêng (`User=deploy`) thay vì root để giảm rủi ro.

### 1.2 journalctl: đọc log của systemd

`journalctl` đọc nhật ký (journal) do systemd thu thập, gồm log của mọi service.

```bash
journalctl                          # toàn bộ log (cũ nhất trước)
journalctl -u nginx                 # chỉ log của service nginx
journalctl -u nginx -f              # theo dõi thời gian thực (như tail -f)
journalctl -u nginx -n 50           # 50 dòng gần nhất
journalctl -u nginx --no-pager | grep error

journalctl -p err                   # chỉ mức error trở lên
journalctl -p warning -b            # từ warning trở lên, trong lần boot hiện tại

journalctl --since "1 hour ago"
journalctl --since "2026-12-12 08:00" --until "2026-12-12 09:00"

journalctl -b                       # log của lần boot hiện tại
journalctl -b -1                    # log của lần boot trước (hữu ích khi máy bị treo/khởi động lại)
journalctl --list-boots             # liệt kê các lần boot
journalctl -k                       # log kernel (tương tự dmesg)
```

Quản lý dung lượng journal:

```bash
journalctl --disk-usage                      # xem journal chiếm bao nhiêu
sudo journalctl --vacuum-time=14d            # xóa log cũ hơn 14 ngày
sudo journalctl --vacuum-size=500M           # giữ tối đa 500 MB
```

> ⚠️ `--vacuum-*` xóa log vĩnh viễn. Hãy xuất log cần giữ trước: `journalctl -u nginx --since today > nginx-today.log`.
> Mặc định, một số distro (như Debian cũ) không lưu journal sau khi reboot. Bật lưu lâu dài bằng `sudo mkdir -p /var/log/journal` rồi `sudo systemctl restart systemd-journald`.

### 1.3 dmesg: log của kernel

`dmesg` hiển thị các thông điệp từ kernel: phần cứng, driver, ổ đĩa, lỗi bộ nhớ.

```bash
sudo dmesg                       # toàn bộ buffer kernel
sudo dmesg -T                    # dấu thời gian dễ đọc (ngày giờ thật)
sudo dmesg -l err,warn           # chỉ lỗi và cảnh báo
sudo dmesg -w                    # theo dõi liên tục (ví dụ khi cắm USB)
sudo dmesg -T | grep -i "out of memory"   # kiểm tra OOM killer
sudo dmesg -T | grep -iE "i/o error|ext4|xfs"   # lỗi ổ đĩa/filesystem
```

> `-T` chỉ gần đúng sau khi máy ngủ/treo nhiều lần. Một số hệ thống giới hạn `dmesg` cho root (`kernel.dmesg_restrict`).

### 1.4 Đọc log trong /var/log

Ngoài journal, nhiều dịch vụ vẫn ghi log ra file văn bản trong `/var/log`.

| File/thư mục | Nội dung | Ghi chú |
|--------------|----------|---------|
| `/var/log/syslog` | Log hệ thống chung | Debian/Ubuntu |
| `/var/log/messages` | Log hệ thống chung | RHEL/CentOS |
| `/var/log/auth.log` | Đăng nhập, sudo, SSH | Debian/Ubuntu |
| `/var/log/secure` | Đăng nhập, sudo, SSH | RHEL/CentOS |
| `/var/log/kern.log` | Log kernel | Debian/Ubuntu |
| `/var/log/dpkg.log`, `/var/log/apt/` | Lịch sử cài gói | Debian/Ubuntu |
| `/var/log/dnf.log`, `/var/log/yum.log` | Lịch sử cài gói | RHEL/CentOS |
| `/var/log/nginx/`, `/var/log/apache2/` hoặc `httpd/` | Log web server (`access.log`, `error.log`) | |
| `/var/log/wtmp`, `/var/log/btmp` | Lịch sử đăng nhập thành công/thất bại | Đọc bằng `last`, `lastb` |

Các lệnh đọc log thực tế:

```bash
sudo tail -f /var/log/syslog                     # theo dõi log hệ thống
sudo tail -n 100 /var/log/auth.log               # 100 dòng gần nhất
sudo grep "Failed password" /var/log/auth.log    # các lần đăng nhập SSH sai mật khẩu
sudo grep "sudo" /var/log/auth.log | tail        # ai đã dùng sudo

last -n 20                                       # 20 lần đăng nhập gần nhất
sudo lastb -n 20                                 # 20 lần đăng nhập thất bại
who                                              # ai đang đăng nhập
w                                                # ai đang đăng nhập và đang làm gì
```

Thống kê nhanh với pipe:

```bash
# 10 IP gửi nhiều request nhất tới nginx
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head

# Đếm các mã trạng thái HTTP
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# 10 IP thử SSH sai nhiều nhất
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head
```

> Vị trí cột trong `awk` phụ thuộc vào định dạng log. Hãy xem vài dòng thật bằng `head` trước khi tin vào kết quả.
> ⚠️ Đừng xóa file log đang được dịch vụ ghi bằng `rm`: dịch vụ vẫn giữ file đã mở nên dung lượng không được giải phóng. Dùng `: > file.log` hoặc `sudo truncate -s 0 file.log` để làm rỗng, hoặc dùng `logrotate`.

### 1.5 logrotate: xoay vòng log

`logrotate` tự động nén, đổi tên và xóa log cũ để file log không làm đầy ổ đĩa. Nó thường chạy hằng ngày qua cron hoặc systemd timer.

- Cấu hình chung: `/etc/logrotate.conf`
- Cấu hình theo từng ứng dụng: `/etc/logrotate.d/`

**Ví dụ:** file `/etc/logrotate.d/myapp`

```
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 deploy deploy
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}
```

| Chỉ thị | Ý nghĩa |
|---------|---------|
| `daily` / `weekly` / `monthly` | Tần suất xoay vòng |
| `rotate 14` | Giữ 14 bản cũ |
| `compress` / `delaycompress` | Nén (và hoãn nén bản vừa xoay một lượt) |
| `missingok` | Không báo lỗi nếu thiếu file |
| `notifempty` | Bỏ qua nếu file rỗng |
| `create 0640 user group` | Tạo file mới với quyền và chủ sở hữu này |
| `postrotate ... endscript` | Lệnh chạy sau khi xoay (ví dụ báo dịch vụ mở lại file log) |

```bash
sudo logrotate -d /etc/logrotate.d/myapp    # -d: chạy thử (debug), không thay đổi gì
sudo logrotate -f /etc/logrotate.d/myapp    # -f: ép xoay ngay lập tức
cat /var/lib/logrotate/status               # xem lần xoay gần nhất (đường dẫn có thể khác tùy distro)
```

> ⚠️ Luôn chạy `-d` trước khi áp dụng cấu hình mới. Cấu hình sai (`rotate 0`, glob quá rộng) có thể xóa log bạn cần.

---

## 2. Quản lý người dùng và nhóm

### 2.1 Các file cốt lõi

| File | Nội dung |
|------|----------|
| `/etc/passwd` | Danh sách tài khoản (mọi người đọc được) |
| `/etc/shadow` | Mật khẩu đã băm và thông tin hết hạn (chỉ root đọc được) |
| `/etc/group` | Danh sách nhóm và thành viên |
| `/etc/sudoers`, `/etc/sudoers.d/` | Ai được dùng `sudo` và được chạy gì |

**Định dạng `/etc/passwd`** (7 trường, ngăn cách bằng `:`):

```
an:x:1001:1001:An Nguyen:/home/an:/bin/bash
│  │  │    │     │         │        └─ shell đăng nhập
│  │  │    │     │         └────────── thư mục home
│  │  │    │     └──────────────────── ghi chú (tên đầy đủ)
│  │  │    └────────────────────────── GID (nhóm chính)
│  │  └─────────────────────────────── UID
│  └────────────────────────────────── "x" nghĩa là mật khẩu nằm trong /etc/shadow
└───────────────────────────────────── tên đăng nhập
```

**Định dạng `/etc/shadow`** (các trường chính):

```
an:$6$salt$hashdai...:20800:0:99999:7:::
│  │                   │     │ │     └─ số ngày cảnh báo trước khi hết hạn
│  │                   │     │ └─────── số ngày tối đa được dùng mật khẩu
│  │                   │     └───────── số ngày tối thiểu giữa hai lần đổi
│  │                   └─────────────── ngày đổi mật khẩu gần nhất (tính từ 1/1/1970)
│  └─────────────────────────────────── mật khẩu đã băm ($6$ = SHA-512, $y$ = yescrypt)
└────────────────────────────────────── tên đăng nhập
```

Nếu trường mật khẩu bắt đầu bằng `!` hoặc là `*`, tài khoản không đăng nhập được bằng mật khẩu (bị khóa hoặc là tài khoản hệ thống).

```bash
cat /etc/passwd | cut -d: -f1                  # liệt kê tên các tài khoản
awk -F: '$3 >= 1000 {print $1}' /etc/passwd    # chỉ tài khoản người dùng thường (UID >= 1000)
getent passwd an                               # tra cứu, kể cả tài khoản từ LDAP
```

> ⚠️ Đừng sửa `/etc/passwd`, `/etc/shadow` hoặc `/etc/group` bằng tay trừ khi bắt buộc. Nếu phải sửa, dùng `sudo vipw` và `sudo vigr` để có khóa file và kiểm tra cú pháp. Sai định dạng có thể khiến không ai đăng nhập được.

### 2.2 Xem thông tin người dùng

```bash
id                    # UID, GID và các nhóm của người dùng hiện tại
id an                 # của người dùng "an"
groups                # các nhóm của người dùng hiện tại
groups an
whoami                # tên người dùng hiện tại
who                   # ai đang đăng nhập
last -n 10            # lịch sử đăng nhập gần đây
```

### 2.3 useradd, adduser: tạo người dùng

```bash
# useradd: lệnh gốc, cần chỉ rõ các tùy chọn
sudo useradd -m -s /bin/bash -c "An Nguyen" an
#  -m: tạo thư mục home   -s: shell   -c: ghi chú

sudo useradd -m -s /bin/bash -G sudo,docker an   # thêm vào nhóm phụ ngay khi tạo
sudo passwd an                                   # đặt mật khẩu

# adduser (Debian/Ubuntu): bản thân thiện, hỏi từng bước
sudo adduser an

# Tài khoản dịch vụ, không đăng nhập được
sudo useradd -r -s /usr/sbin/nologin myapp
```

> **Lưu ý:** `useradd` **không** tự tạo home nếu thiếu `-m` (trên Debian có thể tùy cấu hình, trên RHEL thì thường có). Luôn ghi rõ `-m`.
> Nhóm quản trị là `sudo` trên Debian/Ubuntu và `wheel` trên RHEL/CentOS.

### 2.4 usermod: sửa người dùng

```bash
sudo usermod -aG docker an         # THÊM an vào nhóm docker (giữ nguyên các nhóm cũ)
sudo usermod -s /bin/zsh an        # đổi shell
sudo usermod -L an                 # khóa tài khoản
sudo usermod -U an                 # mở khóa
sudo usermod -l an_moi an          # đổi tên đăng nhập (chưa đổi tên thư mục home)
sudo usermod -e 2027-01-31 an      # đặt ngày hết hạn tài khoản
```

> ⚠️ **Luôn dùng `-aG`** khi thêm nhóm. Nếu quên `-a` (chỉ `-G`), người dùng sẽ bị **gỡ khỏi mọi nhóm phụ khác**, kể cả `sudo`, và có thể mất quyền quản trị.
> Thay đổi nhóm chỉ có hiệu lực ở phiên đăng nhập mới. Đăng xuất rồi đăng nhập lại, hoặc chạy `newgrp docker`.

### 2.5 userdel: xóa người dùng

```bash
sudo userdel an                # xóa tài khoản, GIỮ thư mục home
sudo userdel -r an             # xóa luôn thư mục home và mail spool
```

> ⚠️ `userdel -r` xóa vĩnh viễn dữ liệu của người dùng. Hãy sao lưu trước: `sudo tar -czf /backup/an-home.tar.gz /home/an`.
> Cân nhắc **khóa** (`usermod -L`) thay vì xóa nếu chưa chắc. Kiểm tra tiến trình đang chạy bằng `ps -u an` trước khi xóa.
> Tài khoản bị xóa để lại các file mồ côi có UID cũ. Tìm bằng `sudo find / -nouser 2>/dev/null`.

### 2.6 passwd và chage: mật khẩu

```bash
passwd                          # đổi mật khẩu của chính mình
sudo passwd an                  # đặt lại mật khẩu cho người khác
sudo passwd -l an               # khóa mật khẩu
sudo passwd -u an               # mở khóa
sudo passwd -e an               # bắt đổi mật khẩu ở lần đăng nhập tới

sudo chage -l an                # xem chính sách hết hạn mật khẩu
sudo chage -M 90 an             # tối đa 90 ngày phải đổi mật khẩu
sudo chage -E 2027-01-31 an     # ngày hết hạn tài khoản
```

### 2.7 Nhóm: groupadd, groupmod, groupdel, gpasswd

```bash
sudo groupadd developers             # tạo nhóm
sudo usermod -aG developers an       # thêm thành viên
sudo gpasswd -d an developers        # gỡ an khỏi nhóm
getent group developers              # xem thành viên
sudo groupdel developers             # xóa nhóm
```

Ví dụ dùng nhóm để chia sẻ thư mục:

```bash
sudo mkdir /srv/project
sudo chgrp developers /srv/project
sudo chmod 2775 /srv/project         # 2 = SGID: file mới kế thừa nhóm của thư mục
```

### 2.8 su và sudo

```bash
su - an                # chuyển sang người dùng an, nạp môi trường đăng nhập của an (cần mật khẩu của an)
su -                   # chuyển sang root (cần mật khẩu root)
sudo -i                # mở shell root bằng mật khẩu của CHÍNH BẠN (nếu có quyền sudo)
sudo -u deploy whoami  # chạy một lệnh với tư cách người dùng khác
sudo -l                # xem bạn được sudo những gì
exit                   # quay lại phiên trước
```

> `su -` (có dấu gạch) nạp môi trường đầy đủ. `su` không có dấu gạch giữ lại một phần môi trường cũ, dễ gây lỗi khó hiểu.
> Nên dùng `sudo` thay vì đăng nhập trực tiếp bằng root, vì `sudo` có ghi log (`/var/log/auth.log` hoặc `/var/log/secure`) cho từng lệnh.

### 2.9 visudo và /etc/sudoers

`sudoers` quyết định ai được chạy lệnh gì với quyền nào. Luôn sửa bằng `visudo`: lệnh này khóa file và **kiểm tra cú pháp** trước khi lưu.

```bash
sudo visudo                          # sửa /etc/sudoers
sudo visudo -f /etc/sudoers.d/deploy # sửa file riêng trong sudoers.d (nên dùng cách này)
sudo visudo -c                       # chỉ kiểm tra cú pháp
```

Cú pháp một dòng: `ai  máy=(chạy_như_ai)  lệnh`

```
# Cho phép an dùng sudo cho mọi lệnh
an      ALL=(ALL:ALL) ALL

# Cho cả nhóm
%sudo   ALL=(ALL:ALL) ALL
%wheel  ALL=(ALL)     ALL

# Chỉ cho deploy restart một dịch vụ, không cần mật khẩu
deploy  ALL=(root) NOPASSWD: /bin/systemctl restart myapp

# Chỉ cho đọc log
monitor ALL=(root) /usr/bin/tail /var/log/syslog
```

> ⚠️ **Không bao giờ sửa `/etc/sudoers` bằng `nano` hoặc `vim` trực tiếp.** Một lỗi cú pháp có thể khiến `sudo` ngừng hoạt động hoàn toàn.
> ⚠️ Hạn chế `NOPASSWD: ALL`, và đừng cho `sudo` các lệnh cho phép thoát ra shell (như `vim`, `less`, `find`, `awk`), vì chúng thực chất cho quyền root đầy đủ.
> Giữ một phiên root mở trong lúc chỉnh sudoers, để nếu sai còn sửa được.
> File trong `/etc/sudoers.d/` phải có quyền `0440` và tên không chứa dấu chấm.

---

## 3. Quản lý gói phần mềm

Hai họ distro dùng hai hệ thống gói khác nhau:

| | Debian / Ubuntu | RHEL / CentOS / Rocky / Alma / Fedora |
|--|-----------------|----------------------------------------|
| Định dạng gói | `.deb` | `.rpm` |
| Công cụ cấp thấp | `dpkg` | `rpm` |
| Công cụ cấp cao (tự xử lý phụ thuộc) | `apt` | `dnf` (hoặc `yum` trên bản cũ) |

> **Công cụ cấp cao** (`apt`, `dnf`) tải gói từ kho và tự cài các gói phụ thuộc. **Công cụ cấp thấp** (`dpkg`, `rpm`) chỉ làm việc với file gói cụ thể và không tự giải quyết phụ thuộc.

### 3.1 apt (Debian/Ubuntu)

```bash
sudo apt update                      # làm mới danh sách gói từ kho (chưa cài gì)
sudo apt upgrade                     # nâng cấp các gói đã cài
sudo apt full-upgrade                # nâng cấp, cho phép gỡ/cài gói khác để giải quyết phụ thuộc
apt list --upgradable                # xem gói nào có bản mới

sudo apt install nginx               # cài gói
sudo apt install nginx=1.24.0-1      # cài đúng phiên bản
sudo apt remove nginx                # gỡ gói, GIỮ file cấu hình
sudo apt purge nginx                 # gỡ gói và XÓA cấu hình
sudo apt autoremove                  # gỡ các gói phụ thuộc không còn ai cần

apt search "web server"              # tìm gói
apt show nginx                       # thông tin chi tiết một gói
apt list --installed | grep nginx    # xem gói đã cài
apt policy nginx                     # phiên bản cài đặt/khả dụng và kho nguồn

sudo apt-mark hold nginx             # giữ nguyên phiên bản, không nâng cấp
sudo apt-mark unhold nginx
sudo apt --fix-broken install        # sửa trạng thái gói bị hỏng, thiếu phụ thuộc
sudo apt clean                       # xóa gói đã tải trong cache
```

Quy trình cập nhật thông thường:

```bash
sudo apt update && sudo apt upgrade
```

> ⚠️ Đọc kỹ danh sách gói sẽ bị **gỡ** trước khi nhập `y`, đặc biệt với `autoremove`, `purge` và `full-upgrade`. Tránh thói quen gõ `-y` cho các lệnh này trên production.
> ⚠️ `purge` xóa cả cấu hình (ví dụ cấu hình `/etc/nginx`, hoặc dữ liệu một số gói database). Sao lưu trước.
> ⚠️ Nâng cấp kernel hoặc `libc` có thể cần khởi động lại. Kiểm tra bằng `ls /var/run/reboot-required` (Ubuntu).
> Dùng `apt` trong lệnh tương tác. Trong script, dùng `apt-get` vì giao diện của nó ổn định hơn.

### 3.2 dpkg (Debian/Ubuntu)

```bash
sudo dpkg -i package.deb             # cài file .deb (KHÔNG tự cài phụ thuộc)
sudo apt install ./package.deb       # cách tốt hơn: cài file .deb và xử lý phụ thuộc
dpkg -l                              # liệt kê mọi gói đã cài
dpkg -l | grep nginx
dpkg -s nginx                        # trạng thái và thông tin gói
dpkg -L nginx                        # liệt kê các file do gói cài ra
dpkg -S /usr/sbin/nginx              # file này thuộc gói nào?
sudo dpkg -r nginx                   # gỡ gói
sudo dpkg --configure -a             # hoàn tất cấu hình các gói đang dang dở
```

> Nếu `dpkg -i` báo thiếu phụ thuộc, chạy `sudo apt --fix-broken install`.

### 3.3 dnf / yum (RHEL/CentOS)

`dnf` là thế hệ mới của `yum`, cú pháp gần như giống nhau (trên bản mới `yum` thường chỉ là lệnh tắt trỏ tới `dnf`).

```bash
sudo dnf check-update                # xem gói nào có bản mới
sudo dnf upgrade                     # nâng cấp toàn bộ (hoặc: sudo dnf update)
sudo dnf upgrade nginx               # nâng cấp một gói

sudo dnf install nginx               # cài gói
sudo dnf install ./package.rpm       # cài file .rpm cục bộ, tự xử lý phụ thuộc
sudo dnf remove nginx                # gỡ gói
sudo dnf autoremove                  # gỡ gói phụ thuộc thừa

dnf search nginx                     # tìm gói
dnf info nginx                       # thông tin gói
dnf list installed                   # liệt kê đã cài
dnf provides /usr/bin/dig            # file này thuộc gói nào? (không có file thì tìm gói chứa nó)
dnf repolist                         # liệt kê kho đang bật

dnf history                          # lịch sử các lần cài/gỡ
sudo dnf history undo 15             # hoàn tác giao dịch số 15
sudo dnf clean all                   # xóa cache
sudo dnf makecache                   # làm mới metadata
```

> `dnf history undo` rất hữu ích để quay lại sau một lần cài/gỡ nhầm. Apt không có tính năng tương đương đơn giản như vậy.
> ⚠️ Cẩn thận khi thêm kho bên thứ ba (EPEL, kho riêng của hãng): gói trong đó có thể xung đột hoặc ghi đè gói hệ thống. Chỉ thêm kho bạn tin tưởng.

### 3.4 rpm (RHEL/CentOS)

```bash
rpm -qa                              # liệt kê mọi gói đã cài
rpm -qa | grep nginx
rpm -qi nginx                        # thông tin gói
rpm -ql nginx                        # liệt kê file của gói
rpm -qf /usr/sbin/nginx              # file này thuộc gói nào?
rpm -qc nginx                        # liệt kê file cấu hình của gói
rpm -V nginx                         # kiểm tra file của gói có bị sửa không
sudo rpm -ivh package.rpm            # cài (KHÔNG tự cài phụ thuộc)
sudo rpm -Uvh package.rpm            # nâng cấp
sudo rpm -e nginx                    # gỡ gói
```

> ⚠️ Tránh `rpm -e --nodeps` và `dpkg --force-all`: chúng bỏ qua kiểm tra phụ thuộc và dễ làm hỏng hệ thống.

### 3.5 Bảng đối chiếu nhanh

| Việc cần làm | Debian/Ubuntu | RHEL/CentOS |
|--------------|---------------|-------------|
| Làm mới danh sách gói | `apt update` | `dnf makecache` |
| Nâng cấp toàn bộ | `apt upgrade` | `dnf upgrade` |
| Cài gói | `apt install X` | `dnf install X` |
| Gỡ gói | `apt remove X` | `dnf remove X` |
| Gỡ gói thừa | `apt autoremove` | `dnf autoremove` |
| Tìm gói | `apt search X` | `dnf search X` |
| Thông tin gói | `apt show X` | `dnf info X` |
| Liệt kê đã cài | `dpkg -l` | `rpm -qa` |
| File thuộc gói nào | `dpkg -S /path` | `rpm -qf /path` |
| File trong gói | `dpkg -L X` | `rpm -ql X` |
| Cài file gói cục bộ | `apt install ./x.deb` | `dnf install ./x.rpm` |
| Giữ phiên bản | `apt-mark hold X` | `dnf install python3-dnf-plugin-versionlock` rồi `dnf versionlock add X` |

---

## 4. Mạng chi tiết

> **Công cụ cũ và mới:** `ifconfig`, `netstat`, `route`, `arp` thuộc gói `net-tools` đã ngừng phát triển, nhiều distro mới không cài sẵn. Hãy học bộ thay thế `ip` và `ss`.

| Công cụ cũ | Thay bằng | Ví dụ |
|------------|-----------|-------|
| `ifconfig` | `ip addr`, `ip link` | `ip -br addr` |
| `route -n` | `ip route` | `ip route` |
| `arp -a` | `ip neigh` | `ip neigh` |
| `netstat -tulpn` | `ss -tulpn` | `sudo ss -tulpn` |

### 4.1 ip: cấu hình và xem mạng

```bash
ip addr                          # địa chỉ IP của mọi card mạng (viết tắt: ip a)
ip -br addr                      # dạng gọn, mỗi card một dòng
ip addr show eth0                # chỉ card eth0
ip link                          # trạng thái các giao diện (UP/DOWN)
ip route                         # bảng định tuyến
ip route get 8.8.8.8             # gói tin tới 8.8.8.8 sẽ đi đường nào?
ip neigh                         # bảng ARP (các máy hàng xóm cùng mạng)
ip -s link show eth0             # thống kê gói tin, lỗi, bị rớt
```

Thay đổi tạm thời (sẽ **mất** sau khi reboot):

```bash
sudo ip addr add 192.168.1.50/24 dev eth0     # thêm địa chỉ IP
sudo ip addr del 192.168.1.50/24 dev eth0     # xóa địa chỉ IP
sudo ip link set eth0 up                       # bật giao diện
sudo ip link set eth0 down                     # tắt giao diện
sudo ip route add 10.10.0.0/16 via 192.168.1.1 # thêm route tĩnh
sudo ip route add default via 192.168.1.1      # đặt gateway mặc định
```

> ⚠️ **Không `ip link set ... down` hoặc xóa IP của card mạng bạn đang dùng để SSH.** Bạn sẽ mất kết nối và có thể cần truy cập console.
> Muốn giữ cấu hình sau khi reboot, hãy sửa file cấu hình mạng của distro: Netplan (`/etc/netplan/`) trên Ubuntu, NetworkManager (`nmcli`) hoặc `/etc/NetworkManager/` trên RHEL.

### 4.2 ss: xem socket và cổng đang mở

`ss` hiển thị các kết nối mạng và cổng đang lắng nghe (thay cho `netstat`).

```bash
sudo ss -tulpn                    # các cổng đang LẮNG NGHE, kèm tiến trình
#  -t TCP   -u UDP   -l listening   -p process   -n số (không phân giải tên)
ss -tn                            # các kết nối TCP đang có
ss -s                             # tóm tắt thống kê socket
ss -tn state established          # chỉ các kết nối đã thiết lập
ss -tn '( dport = :443 or sport = :443 )'    # lọc theo cổng 443
sudo ss -tulpn | grep :80         # cổng 80 do tiến trình nào chiếm?
ss -tn dst 10.0.0.5               # kết nối tới một IP cụ thể
```

> Cột **Local Address** có dạng `0.0.0.0:22` (mọi giao diện) hoặc `127.0.0.1:5432` (chỉ nội bộ). Dịch vụ database nghe `0.0.0.0` là điều cần kiểm tra ngay nếu không chủ ý.
> `-p` cần `sudo` mới thấy tiến trình của người dùng khác.

### 4.3 dig và nslookup: truy vấn DNS

```bash
dig example.com                    # truy vấn bản ghi A, hiện đầy đủ chi tiết
dig +short example.com             # chỉ in kết quả
dig example.com MX                 # bản ghi mail
dig example.com NS                 # name server
dig example.com TXT                # bản ghi TXT (SPF, xác thực domain...)
dig example.com AAAA               # IPv6
dig @8.8.8.8 example.com           # hỏi thẳng một DNS server cụ thể
dig -x 8.8.8.8                     # tra ngược IP ra tên
dig +trace example.com             # lần theo chuỗi phân giải từ root xuống

nslookup example.com               # công cụ cũ hơn nhưng vẫn phổ biến
nslookup example.com 1.1.1.1       # hỏi DNS server khác
```

Kiểm tra DNS của hệ thống:

```bash
resolvectl status                  # cấu hình DNS hiện tại (systemd-resolved)
cat /etc/resolv.conf               # nameserver đang dùng
getent hosts example.com           # phân giải theo đúng cách ứng dụng thực tế dùng
```

> Nếu `dig @8.8.8.8` chạy được mà `dig` thường lỗi, vấn đề nằm ở DNS server mặc định của máy bạn.
> Muốn biết bản ghi DNS vừa đổi đã lan truyền chưa, so sánh kết quả từ nhiều server (`@8.8.8.8`, `@1.1.1.1`) và xem trường TTL.
> `dig` và `nslookup` thuộc gói `dnsutils` (Debian/Ubuntu) hoặc `bind-utils` (RHEL).

### 4.4 traceroute và mtr: truy vết đường đi

```bash
traceroute example.com             # liệt kê từng chặng (hop) tới đích
traceroute -n example.com          # không phân giải tên (nhanh hơn)
tracepath example.com              # lựa chọn không cần quyền root

mtr example.com                    # kết hợp ping + traceroute, cập nhật liên tục
mtr -rwc 20 example.com            # báo cáo: -r report, -w tên đầy đủ, -c 20 lần gửi
```

Cách đọc kết quả `mtr`:

| Cột | Ý nghĩa |
|-----|---------|
| `Loss%` | Tỷ lệ mất gói tại chặng đó |
| `Avg` | Độ trễ trung bình (ms) |
| `Wrst` | Độ trễ tệ nhất |
| `StDev` | Độ dao động (jitter) |

> Chặng giữa có `Loss%` cao nhưng các chặng sau vẫn bình thường thường **không phải lỗi thật**: router đó chỉ hạn chế trả lời ICMP. Chỉ đáng lo khi mất gói **kéo dài tới các chặng cuối**.
> Dấu `???` trong `traceroute` nghĩa là chặng đó không trả lời, chưa chắc là đường bị hỏng.

### 4.5 tcpdump: bắt gói tin

`tcpdump` ghi lại gói tin đi qua card mạng, dùng để gỡ lỗi sâu khi log không đủ thông tin.

```bash
sudo tcpdump -D                                # liệt kê các giao diện có thể bắt
sudo tcpdump -i eth0 -nn                       # bắt trên eth0, không phân giải tên/cổng
sudo tcpdump -i eth0 -nn port 80               # chỉ cổng 80
sudo tcpdump -i eth0 -nn host 10.0.0.5         # chỉ gói tin của máy này
sudo tcpdump -i eth0 -nn src 10.0.0.5 and port 443
sudo tcpdump -i eth0 -nn port 53               # xem truy vấn DNS
sudo tcpdump -i any -nn icmp                   # xem ping (mọi giao diện)
sudo tcpdump -i eth0 -nn -c 100                # dừng sau 100 gói
sudo tcpdump -i eth0 -nn -A port 80            # in nội dung dạng ASCII
sudo tcpdump -i eth0 -nn -w capture.pcap port 443   # ghi ra file để mở bằng Wireshark
sudo tcpdump -nn -r capture.pcap               # đọc lại file đã ghi
```

> ⚠️ `tcpdump` có thể bắt được dữ liệu nhạy cảm (mật khẩu không mã hóa, cookie, token). Chỉ bắt trên hệ thống bạn được phép, giới hạn bằng bộ lọc, và **xóa file `.pcap` sau khi dùng xong**.
> ⚠️ Trên server tải cao, bắt không lọc có thể gây quá tải và đầy đĩa. Luôn dùng `-c` hoặc `-G`/`-W` để giới hạn, và lọc bằng `host`/`port`.
> Trước khi dùng, đảm bảo bạn không tự bắt chính phiên SSH của mình: thêm `not port 22`.

### 4.6 nmap: quét cổng

```bash
nmap 192.168.1.10                      # quét 1000 cổng phổ biến
nmap -p 22,80,443 192.168.1.10         # chỉ quét các cổng này
nmap -p- 192.168.1.10                  # quét tất cả 65535 cổng (rất lâu)
nmap -sV 192.168.1.10                  # dò phiên bản dịch vụ
nmap -sn 192.168.1.0/24                # chỉ liệt kê máy đang bật trong mạng (ping sweep)
nmap -O 192.168.1.10                   # đoán hệ điều hành (cần root)
```

> ⚠️ **Chỉ quét hệ thống bạn sở hữu hoặc có văn bản cho phép.** Quét trái phép vi phạm chính sách của nhiều tổ chức và có thể vi phạm pháp luật.
> Quét mạnh có thể làm một số thiết bị cũ hoặc dịch vụ nhạy cảm chạy chậm hoặc treo.

### 4.7 Các công cụ hỗ trợ khác

```bash
hostname -I                       # tất cả địa chỉ IP của máy
nc -zv example.com 443            # kiểm tra cổng có mở không (netcat)
nc -zv 10.0.0.5 22-25             # kiểm tra dải cổng
curl -I https://example.com       # kiểm tra HTTP header
curl -v telnet://10.0.0.5:3306    # kiểm tra kết nối TCP tới cổng 3306
curl ifconfig.me                  # xem IP public (dịch vụ bên ngoài)
```

### 4.8 Quy trình gỡ lỗi mạng từ dưới lên

Khi "không vào được mạng/dịch vụ", đi từ tầng thấp lên cao để khoanh vùng:

```bash
# 1. Card mạng có lên và có IP không?
ip -br addr
ip link

# 2. Gateway có thông không?
ip route
ping -c 3 $(ip route | awk '/default/ {print $3}')

# 3. Ra Internet bằng IP có được không? (loại trừ DNS)
ping -c 3 8.8.8.8

# 4. DNS có phân giải được không?
dig +short example.com
ping -c 3 example.com

# 5. Cổng dịch vụ đích có mở không?
nc -zv example.com 443

# 6. Dịch vụ có đang lắng nghe trên máy chủ không? (chạy trên server)
sudo ss -tulpn | grep :443

# 7. Firewall có chặn không? (xem mục 5)
```

---

## 5. Firewall

### 5.1 Tổng quan

Linux có nhiều tầng công cụ firewall. Chúng cùng điều khiển bộ lọc gói trong kernel (`netfilter`), nên **không nên dùng song song nhiều công cụ cho cùng một máy**.

| Công cụ | Phổ biến trên | Đặc điểm |
|---------|---------------|----------|
| `ufw` | Ubuntu/Debian | Giao diện đơn giản, đủ cho đa số nhu cầu server |
| `firewalld` | RHEL/CentOS/Rocky/Fedora | Quản lý theo "zone" và "service", có thể đổi quy tắc mà không cắt kết nối |
| `iptables` | Mọi distro (truyền thống) | Mạnh, chi tiết, cú pháp dài |
| `nftables` | Mọi distro mới | Thay thế `iptables`, cú pháp gọn và thống nhất |

> `ufw` và `firewalld` thực chất chỉ là lớp giao diện bên trên `iptables`/`nftables`. Hãy chọn **một** công cụ và dùng nhất quán.

> ⚠️ **QUY TẮC VÀNG: luôn cho phép SSH TRƯỚC khi bật firewall hoặc đặt chính sách mặc định chặn.** Nếu không, bạn sẽ tự khóa mình khỏi server khi đang kết nối từ xa và phải dùng console của nhà cung cấp để cứu.
> Trên server từ xa, hãy mở thêm một phiên SSH dự phòng trước khi đổi quy tắc, và kiểm tra bằng phiên **mới** trước khi đóng phiên cũ.

### 5.2 ufw (Ubuntu/Debian)

```bash
sudo ufw status                        # trạng thái và các quy tắc
sudo ufw status verbose                # chi tiết hơn, gồm chính sách mặc định
sudo ufw status numbered               # đánh số quy tắc (để xóa)
```

Thiết lập ban đầu (thứ tự quan trọng):

```bash
sudo ufw default deny incoming         # mặc định chặn kết nối vào
sudo ufw default allow outgoing        # mặc định cho phép kết nối ra
sudo ufw allow OpenSSH                 # CHO PHÉP SSH TRƯỚC (hoặc: sudo ufw allow 22/tcp)
sudo ufw allow 80/tcp                  # HTTP
sudo ufw allow 443/tcp                 # HTTPS
sudo ufw enable                        # chỉ bật SAU KHI đã cho phép SSH
```

Các quy tắc thường dùng:

```bash
sudo ufw allow 8080/tcp                              # cho phép một cổng
sudo ufw allow 60000:61000/tcp                       # cho phép dải cổng
sudo ufw allow from 203.0.113.5                      # cho phép toàn bộ từ một IP
sudo ufw allow from 10.0.0.0/24 to any port 3306     # chỉ mạng nội bộ vào MySQL
sudo ufw allow from 203.0.113.5 to any port 22 proto tcp   # SSH chỉ từ IP văn phòng
sudo ufw deny from 198.51.100.20                     # chặn một IP
sudo ufw limit ssh                                   # giới hạn tốc độ kết nối SSH (chống dò mật khẩu)

sudo ufw delete allow 8080/tcp                       # xóa theo nội dung
sudo ufw delete 3                                    # xóa theo số thứ tự (xem bằng status numbered)
sudo ufw reload                                      # nạp lại
sudo ufw disable                                     # tắt firewall
sudo ufw reset                                       # xóa SẠCH mọi quy tắc
```

> ⚠️ `ufw enable` khi chưa cho phép SSH sẽ ngắt kết nối. (ufw sẽ cảnh báo, đừng bỏ qua.)
> ⚠️ Khi xóa theo số thứ tự, **số sẽ dồn lại sau mỗi lần xóa**: chạy lại `status numbered` trước khi xóa quy tắc tiếp theo.
> ⚠️ `ufw reset` xóa mọi quy tắc và tắt firewall.
> Docker thường **bỏ qua ufw**: cổng được publish bằng `-p` vẫn mở ra ngoài dù ufw chặn. Cần xử lý riêng khi dùng Docker.

### 5.3 firewalld (RHEL/CentOS)

firewalld quản lý theo **zone** (vùng tin cậy) và **service** (dịch vụ có tên). Giao diện `ens3`/`eth0` thuộc một zone (thường là `public`).

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state                          # running hoặc not running
sudo firewall-cmd --get-active-zones               # zone nào đang áp dụng cho giao diện nào
sudo firewall-cmd --list-all                       # mọi quy tắc của zone mặc định
sudo firewall-cmd --get-services                   # các service có sẵn tên
```

**Hai chế độ quy tắc:**
- **Runtime** (mặc định): có hiệu lực ngay nhưng **mất sau khi reload/reboot**.
- **Permanent** (`--permanent`): được lưu lại nhưng chỉ có hiệu lực sau `--reload`.

```bash
# Cho phép dịch vụ, lưu vĩnh viễn rồi nạp lại
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Mở cổng cụ thể
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

# Gỡ bỏ
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload

# Kiểm tra
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports

# Cho phép nguồn cụ thể vào cổng cụ thể (rich rule)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.0/24" port port="3306" protocol="tcp" accept'
sudo firewall-cmd --reload

# Thử quy tắc tạm thời rồi lưu lại nếu ổn
sudo firewall-cmd --add-service=http                 # chỉ runtime
sudo firewall-cmd --runtime-to-permanent             # lưu mọi thay đổi runtime thành vĩnh viễn
```

> ⚠️ Quên `--permanent` thì quy tắc mất sau lần reload/reboot kế tiếp, còn quên `--reload` thì quy tắc vĩnh viễn chưa có hiệu lực.
> Mẹo an toàn: thêm quy tắc ở chế độ runtime trước, kiểm tra hoạt động ổn, rồi mới `--runtime-to-permanent`. Nếu có sự cố, `--reload` đưa về trạng thái cũ.
> Mặc định, zone `public` của RHEL đã cho phép `ssh`. Kiểm tra bằng `--list-services` trước khi chỉnh.

### 5.4 iptables (truyền thống)

`iptables` làm việc với **chain** (chuỗi): `INPUT` (vào máy), `OUTPUT` (ra khỏi máy), `FORWARD` (chuyển tiếp). Gói tin được so với các quy tắc theo thứ tự từ trên xuống, quy tắc đầu tiên khớp sẽ quyết định.

Xem quy tắc:

```bash
sudo iptables -L -n -v                    # liệt kê, số thay vì tên, kèm bộ đếm gói
sudo iptables -L INPUT -n --line-numbers  # chain INPUT kèm số thứ tự
sudo iptables -S                          # in dưới dạng lệnh, dễ sao chép
```

Một bộ quy tắc tối thiểu cho server (thứ tự quan trọng):

```bash
# 1. Cho phép các kết nối đã thiết lập và loopback (BẮT BUỘC, nếu thiếu mọi thứ sẽ hỏng)
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT

# 2. Cho phép SSH, HTTP, HTTPS
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# 3. Cho phép ping
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# 4. CUỐI CÙNG mới đặt chính sách mặc định chặn
sudo iptables -P INPUT DROP
```

Chỉnh sửa quy tắc:

```bash
sudo iptables -I INPUT 1 -s 203.0.113.5 -j ACCEPT    # chèn vào đầu chuỗi
sudo iptables -D INPUT 3                              # xóa quy tắc số 3
sudo iptables -A INPUT -s 198.51.100.20 -j DROP       # chặn một IP (thêm vào cuối)
sudo iptables -F                                      # xóa toàn bộ quy tắc (không đổi chính sách)
```

Lưu để giữ sau khi reboot:

```bash
# Debian/Ubuntu
sudo apt install iptables-persistent
sudo netfilter-persistent save

# RHEL (dịch vụ iptables-services)
sudo service iptables save
```

> ⚠️ **Đặt `iptables -P INPUT DROP` trước khi cho phép SSH là cách nhanh nhất để tự khóa mình.** Luôn thêm quy tắc `ACCEPT` trước, chính sách `DROP` sau cùng.
> ⚠️ `iptables -F` khi chính sách đang là `DROP` sẽ chặn toàn bộ truy cập. Hãy `-P INPUT ACCEPT` trước rồi mới `-F`.
> ⚠️ Quy tắc `iptables` **mất sau reboot** nếu không lưu.
> Cú pháp trên chỉ xử lý IPv4. IPv6 dùng `ip6tables` riêng.

### 5.5 nftables

`nftables` là thay thế hiện đại của `iptables` (là backend mặc định trên Debian 10+, RHEL 8+). Cú pháp gọn và dùng một công cụ chung cho IPv4/IPv6.

```bash
sudo nft list ruleset                 # xem toàn bộ quy tắc hiện tại
sudo nft list tables
sudo nft -f /etc/nftables.conf        # nạp cấu hình từ file
sudo nft flush ruleset                # xóa TẤT CẢ quy tắc
```

**Ví dụ cấu hình** `/etc/nftables.conf`:

```
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        ct state established,related accept
        iif "lo" accept

        tcp dport { 22, 80, 443 } accept
        icmp type echo-request accept
        icmpv6 type { echo-request, nd-neighbor-solicit, nd-router-advert, nd-neighbor-advert } accept
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

```bash
sudo nft -c -f /etc/nftables.conf     # -c: chỉ kiểm tra cú pháp, chưa áp dụng
sudo nft -f /etc/nftables.conf        # áp dụng
sudo systemctl enable --now nftables  # tự nạp khi khởi động
```

> ⚠️ File trên có `policy drop` và chỉ cho phép cổng 22, 80, 443. Sửa danh sách cổng cho đúng nhu cầu **trước** khi áp dụng trên máy từ xa.
> ⚠️ `nft flush ruleset` xóa cả quy tắc do `ufw`, `firewalld`, Docker tạo ra.
> Dùng `iptables-translate` để chuyển lệnh `iptables` cũ sang cú pháp `nft`.

### 5.6 Mẹo an toàn khi chỉnh firewall từ xa

Đặt "dây an toàn" tự hoàn tác sau vài phút, hủy đi nếu mọi thứ ổn:

```bash
# Hẹn giờ tắt ufw sau 5 phút (cần dịch vụ atd, xem mục 10)
echo "ufw disable" | sudo at now + 5 minutes

# ... áp dụng quy tắc mới, mở phiên SSH thứ hai để kiểm tra ...

# Nếu ổn, hủy lệnh hẹn giờ
atq                 # xem số thứ tự job
sudo atrm <số>      # hủy job
```

> Nếu mất kết nối, sau 5 phút firewall tự tắt và bạn vào lại được. Đừng quên bật lại.

---

# NHÓM ƯU TIÊN TRUNG BÌNH

## 6. Ổ đĩa và lưu trữ

> ⚠️ **Nhóm lệnh này là nơi dễ mất dữ liệu nhất.** Trước khi chạy `fdisk`, `parted`, `mkfs`, `dd`, luôn xác nhận đúng thiết bị bằng `lsblk`. Nhầm `/dev/sda` với `/dev/sdb` có thể xóa sạch ổ hệ điều hành.

### 6.1 Xem thông tin ổ đĩa

```bash
lsblk                         # cây các ổ đĩa và phân vùng
lsblk -f                      # kèm loại filesystem, nhãn, UUID, điểm mount
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT    # tự chọn cột
sudo blkid                    # UUID và loại filesystem của mọi thiết bị
sudo fdisk -l                 # bảng phân vùng chi tiết
df -h                         # dung lượng đã dùng/còn trống của từng filesystem
df -hT                        # thêm cột loại filesystem
findmnt                       # cây các điểm mount
findmnt /data                 # thông tin một điểm mount
```

### 6.2 df -i: kiểm tra inode

Mỗi file hoặc thư mục tốn một **inode**. Filesystem có thể hết inode dù còn dung lượng trống, khi đó không tạo được file mới và hệ thống báo `No space left on device`.

```bash
df -i                         # dung lượng inode (cột IUse%)
df -h                         # so sánh: còn dung lượng nhưng IUse% = 100% là hết inode

# Tìm thư mục chứa nhiều file nhỏ nhất
sudo find /var -xdev -type f | cut -d/ -f1-4 | sort | uniq -c | sort -rn | head
```

> Nguyên nhân thường gặp: hàng triệu file nhỏ (session PHP, file mail, cache). Dọn các file này sẽ giải phóng inode.

### 6.3 Tìm thứ đang chiếm dung lượng

```bash
sudo du -xh / --max-depth=1 2>/dev/null | sort -rh | head -15   # thư mục lớn ở cấp 1 (-x: không qua filesystem khác)
sudo du -xh /var --max-depth=2 2>/dev/null | sort -rh | head
sudo find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null   # file lớn hơn 500 MB
sudo lsof +L1                 # file đã bị xóa nhưng tiến trình vẫn đang mở (vẫn chiếm dung lượng)
```

> Trường hợp "đã xóa log mà `df` vẫn đầy": file đã xóa vẫn chiếm chỗ cho tới khi tiến trình giữ nó đóng lại. `lsof +L1` sẽ chỉ ra, sau đó khởi động lại dịch vụ đó.

### 6.4 Phân vùng: fdisk và parted

```bash
sudo fdisk /dev/sdb           # công cụ tương tác (MBR/GPT)
```

Trong `fdisk` (tương tác):

| Phím | Chức năng |
|------|-----------|
| `p` | In bảng phân vùng hiện tại |
| `g` | Tạo bảng phân vùng GPT mới (ổ lớn hơn 2 TB nên dùng GPT) |
| `n` | Tạo phân vùng mới |
| `d` | Xóa phân vùng |
| `w` | **Ghi** thay đổi và thoát |
| `q` | Thoát **không** lưu |

Mọi thay đổi chỉ nằm trong bộ nhớ cho tới khi bạn nhấn `w`. Nếu nhầm, nhấn `q`.

```bash
# parted: có chế độ không tương tác, hợp để viết script
sudo parted /dev/sdb print
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s /dev/sdb mkpart primary ext4 1MiB 100%
sudo partprobe /dev/sdb       # yêu cầu kernel đọc lại bảng phân vùng
```

> ⚠️ `parted` áp dụng thay đổi **ngay lập tức**, không có bước xác nhận `w` như `fdisk`.
> ⚠️ `mklabel` xóa bảng phân vùng cũ, dữ liệu trên ổ coi như mất.

### 6.5 mkfs: tạo filesystem

```bash
sudo mkfs.ext4 /dev/sdb1            # ext4 (phổ biến, ổn định)
sudo mkfs.ext4 -L data /dev/sdb1    # kèm nhãn
sudo mkfs.xfs /dev/sdb1             # XFS (mặc định của RHEL)
```

> ⚠️ **`mkfs` xóa toàn bộ dữ liệu trên phân vùng.** Kiểm tra `lsblk -f` trước: nếu cột `FSTYPE` đã có giá trị và phân vùng chứa dữ liệu, đừng chạy.
> Ví dụ nên kiểm tra: `lsblk -f /dev/sdb1`. Nếu rỗng (không có FSTYPE), thường là phân vùng mới.

### 6.6 mount và umount

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data                    # gắn phân vùng vào /data
sudo mount -o ro /dev/sdb1 /data              # gắn chỉ đọc
sudo mount -t nfs 10.0.0.5:/share /mnt/nfs    # gắn thư mục chia sẻ qua mạng

mount | grep /data                            # kiểm tra
sudo umount /data                             # gỡ (dùng điểm mount, hoặc tên thiết bị)
```

Nếu `umount` báo `target is busy`:

```bash
sudo lsof +f -- /data                         # ai đang dùng?
sudo fuser -vm /data                          # tiến trình nào?
cd ~                                          # thoát khỏi thư mục đó nếu chính bạn đang đứng trong
sudo umount -l /data                          # -l: gỡ "lười" (lazy), ngắt dần khi hết dùng
```

> ⚠️ Mount lên thư mục **đã có dữ liệu** sẽ che các file gốc đó đi (không xóa, nhưng không thấy cho tới khi `umount`). Hãy mount vào thư mục trống.
> ⚠️ Tránh `umount -f` (ép buộc) trên ổ đang ghi, dễ hỏng filesystem.

### 6.7 /etc/fstab: tự mount khi khởi động

Mỗi dòng gồm 6 trường:

```
# <thiết bị>                                <mount>  <loại>  <tùy chọn>       <dump> <fsck>
UUID=3f1c2e4a-1111-2222-3333-abcdef012345   /data    ext4    defaults,nofail  0      2
```

| Trường | Ý nghĩa |
|--------|---------|
| Thiết bị | Nên dùng `UUID=` (lấy từ `blkid`) vì tên `/dev/sdb1` có thể đổi giữa các lần boot |
| Mount | Thư mục điểm mount |
| Loại | `ext4`, `xfs`, `nfs`, `swap`... |
| Tùy chọn | `defaults`, `noatime`, `ro`, `nofail` (không dừng boot nếu thiếu ổ)... |
| dump | Thường để `0` |
| fsck | Thứ tự kiểm tra khi boot: `1` cho `/`, `2` cho ổ khác, `0` là bỏ qua |

Quy trình an toàn khi sửa `fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.bak     # 1. sao lưu
sudo blkid /dev/sdb1                  # 2. lấy UUID
sudo nano /etc/fstab                  # 3. thêm dòng mới (dùng nofail cho ổ phụ)
sudo mount -a                         # 4. KIỂM TRA: nạp lại toàn bộ fstab, lỗi sẽ hiện ngay
findmnt /data                         # 5. xác nhận đã mount
sudo systemctl daemon-reload          # 6. (systemd) nạp lại để đồng bộ
```

> ⚠️ **Dòng `fstab` sai có thể khiến máy không boot được** (rơi vào chế độ emergency). Luôn chạy `sudo mount -a` để kiểm tra trước khi reboot, và dùng `nofail` cho các ổ không thiết yếu.

### 6.8 LVM: quản lý ổ đĩa linh hoạt

LVM cho phép gộp nhiều ổ thành một vùng chung và thay đổi kích thước linh hoạt mà không cần phân vùng lại.

Ba tầng khái niệm:

```
Ổ vật lý / phân vùng  →  PV (Physical Volume)
Nhóm các PV           →  VG (Volume Group)
Phần cắt từ VG        →  LV (Logical Volume)  → tạo filesystem trên LV này
```

**Xem trạng thái:**

```bash
sudo pvs            # tóm tắt PV (hoặc pvdisplay để xem chi tiết)
sudo vgs            # tóm tắt VG (cột VFree: dung lượng còn trống)
sudo lvs            # tóm tắt LV
```

**Tạo mới từ một ổ trống:**

```bash
sudo pvcreate /dev/sdb                            # 1. tạo PV
sudo vgcreate vg_data /dev/sdb                    # 2. tạo VG
sudo lvcreate -L 20G -n lv_app vg_data            # 3. tạo LV 20 GB (hoặc -l 100%FREE để lấy hết)
sudo mkfs.ext4 /dev/vg_data/lv_app                # 4. tạo filesystem
sudo mkdir -p /app
sudo mount /dev/vg_data/lv_app /app               # 5. mount (rồi thêm vào fstab)
```

**Mở rộng khi sắp đầy (có thể làm khi đang chạy):**

```bash
# Trường hợp VG còn chỗ trống
sudo lvextend -L +10G -r /dev/vg_data/lv_app      # tăng thêm 10 GB; -r tự giãn luôn filesystem

# Trường hợp VG hết chỗ: thêm ổ mới vào VG trước
sudo pvcreate /dev/sdc
sudo vgextend vg_data /dev/sdc
sudo lvextend -l +100%FREE -r /dev/vg_data/lv_app
```

Nếu không dùng `-r`, giãn filesystem thủ công:

```bash
sudo resize2fs /dev/vg_data/lv_app                # cho ext4
sudo xfs_growfs /app                              # cho XFS (truyền điểm mount)
```

> ⚠️ **Việc mở rộng LVM thì an toàn, còn thu nhỏ (`lvreduce`) rất nguy hiểm.** Thu nhỏ LV trước khi thu nhỏ filesystem sẽ làm mất dữ liệu. XFS **không thể thu nhỏ**. Sao lưu đầy đủ trước khi thu nhỏ bất kỳ thứ gì.
> ⚠️ `lvremove`, `vgremove`, `pvremove` xóa cấu trúc LVM. Kiểm tra tên LV/VG thật kỹ.
> Trên Ubuntu cài đặt mặc định, LV gốc đôi khi chỉ dùng một phần VG. Chạy `vgs` để xem `VFree` trước khi nghĩ đến chuyện thêm đĩa.

### 6.9 Swap

```bash
swapon --show                 # xem swap đang bật
free -h                       # RAM và swap
sudo fallocate -l 2G /swapfile    # tạo file swap 2 GB
sudo chmod 600 /swapfile          # quyền bắt buộc
sudo mkswap /swapfile
sudo swapon /swapfile
# Giữ sau reboot: thêm dòng vào /etc/fstab
# /swapfile none swap sw 0 0
```

---

## 7. Quản lý tiến trình nâng cao

### 7.1 htop: theo dõi trực quan

```bash
htop                           # (cài bằng: sudo apt install htop / sudo dnf install htop)
```

Phím thường dùng trong `htop`:

| Phím | Chức năng |
|------|-----------|
| `F6` hoặc `<` `>` | Đổi cột dùng để sắp xếp (CPU, MEM...) |
| `F5` | Xem dạng cây (tiến trình cha/con) |
| `F4` | Lọc theo chuỗi |
| `F9` | Gửi tín hiệu (kill) cho tiến trình đang chọn |
| `u` | Lọc theo người dùng |
| `q` | Thoát |

Đọc **load average** (`uptime` hoặc `htop`): ba số là tải trung bình 1, 5, 15 phút. So với **số nhân CPU** (`nproc`): load xấp xỉ số nhân là đầy tải, vượt xa là quá tải.

### 7.2 Job và chạy nền: &, jobs, bg, fg

```bash
sleep 300 &                    # chạy ở nền ngay từ đầu
jobs                           # liệt kê các job của phiên shell hiện tại
Ctrl + Z                       # tạm dừng lệnh đang chạy ở foreground
bg %1                          # cho job số 1 chạy tiếp ở nền
fg %1                          # đưa job số 1 trở lại foreground
kill %1                        # kết thúc job số 1
```

### 7.3 nohup và disown: giữ tiến trình sống sau khi đóng terminal

Mặc định, đóng phiên SSH sẽ gửi tín hiệu `SIGHUP` và giết các tiến trình con. Có hai cách tránh:

```bash
nohup ./long_task.sh > task.log 2>&1 &     # chạy miễn nhiễm với SIGHUP, ghi output ra task.log
echo $!                                    # in PID của tiến trình vừa chạy nền

# Với tiến trình đã chạy sẵn:
./long_task.sh                             # đang chạy
# Ctrl + Z   rồi   bg   rồi   disown -h %1
```

> Với tác vụ quan trọng và chạy lâu (sao lưu, nâng cấp, import dữ liệu), dùng **`tmux` hoặc `screen`** (xem dưới) hoặc viết thành service systemd thay vì `nohup`, vì có thể quay lại xem và tương tác.

### 7.4 tmux và screen: phiên terminal bền vững

Cả hai cho phép chạy phiên shell **tách khỏi kết nối SSH**: mất mạng hay đóng máy, tiến trình vẫn chạy và bạn có thể quay lại.

**tmux** (khuyên dùng):

```bash
tmux new -s backup             # tạo phiên mới tên "backup"
# ... chạy lệnh dài ...
# Nhấn Ctrl+B rồi nhấn d       → tách (detach) khỏi phiên, tiến trình vẫn chạy
tmux ls                        # liệt kê các phiên
tmux attach -t backup          # quay lại phiên
tmux kill-session -t backup    # đóng phiên
```

| Phím tmux (sau `Ctrl+B`) | Chức năng |
|--------------------------|-----------|
| `d` | Tách khỏi phiên |
| `c` | Tạo cửa sổ mới |
| `n` / `p` | Cửa sổ kế tiếp / trước đó |
| `%` | Chia dọc màn hình |
| `"` | Chia ngang màn hình |
| `[` | Chế độ cuộn (nhấn `q` để thoát) |

**screen** (có sẵn trên nhiều hệ thống cũ):

```bash
screen -S backup               # tạo phiên mới
# Nhấn Ctrl+A rồi nhấn d       → tách khỏi phiên
screen -ls                     # liệt kê
screen -r backup               # quay lại
```

### 7.5 nice và renice: ưu tiên CPU

Giá trị **nice** từ -20 (ưu tiên cao nhất) đến 19 (thấp nhất). Mặc định là 0. Chỉ root mới được hạ nice xuống âm.

```bash
nice -n 10 ./heavy_job.sh              # chạy với ưu tiên thấp hơn
sudo renice -n 10 -p 1234              # đổi ưu tiên của tiến trình đang chạy (PID 1234)
ps -o pid,ni,cmd -p 1234               # xem giá trị nice
ionice -c3 tar -czf big.tar.gz /data   # ưu tiên I/O thấp (chạy khi đĩa rảnh)
```

> Dùng `nice -n 10` và `ionice -c3` cho các tác vụ nặng chạy nền (sao lưu, nén) trên server đang phục vụ để không làm chậm người dùng.
> ⚠️ Đặt nice âm cho nhiều tiến trình có thể làm treo hệ thống vì chúng tranh hết CPU.

### 7.6 lsof: ai đang mở file/cổng nào

```bash
sudo lsof -i :80                       # tiến trình nào dùng cổng 80?
sudo lsof -i -P -n                     # mọi kết nối mạng (số, không phân giải tên)
sudo lsof -u an                        # file đang mở của người dùng an
sudo lsof -p 1234                      # file đang mở của PID 1234
sudo lsof /var/log/syslog              # ai đang mở file này?
sudo lsof +D /data                     # ai đang dùng thư mục /data (chậm với thư mục lớn)
sudo lsof +L1                          # file đã xóa nhưng còn đang mở
sudo fuser -v 80/tcp                   # cách ngắn khác: cổng 80 do ai dùng?
```

### 7.7 strace: lần theo system call

`strace` theo dõi các lời gọi hệ thống của một tiến trình. Hữu ích khi một chương trình lỗi mà không có log rõ ràng (thiếu file, bị từ chối quyền, kết nối thất bại).

```bash
strace ls /khong-ton-tai                      # chạy một lệnh và in system call
sudo strace -p 1234                           # gắn vào tiến trình đang chạy
strace -f -o trace.log ./app                  # -f: theo cả tiến trình con, -o: ghi file
strace -e trace=openat ./app                  # chỉ xem lời gọi mở file
strace -e trace=network ./app                 # chỉ xem lời gọi liên quan mạng
strace -c ./app                               # thống kê tổng hợp theo loại system call
```

Mẹo đọc nhanh: tìm `ENOENT` (không có file), `EACCES` (không đủ quyền), `ECONNREFUSED` (kết nối bị từ chối).

```bash
strace -f -e trace=openat ./app 2>&1 | grep -E "ENOENT|EACCES"
```

> ⚠️ `strace` làm tiến trình chạy **chậm đi đáng kể** và output có thể chứa dữ liệu nhạy cảm (mật khẩu, token). Cẩn trọng khi gắn vào tiến trình production đang chịu tải, và không chia sẻ log thô.

### 7.8 vmstat, iostat, sar: đo hiệu năng

`iostat` và `sar` thuộc gói **sysstat** (`sudo apt install sysstat` hoặc `sudo dnf install sysstat`).

```bash
vmstat 2 5                    # lấy mẫu mỗi 2 giây, 5 lần
```

Các cột quan trọng của `vmstat`:

| Cột | Ý nghĩa | Dấu hiệu bất thường |
|-----|---------|---------------------|
| `r` | Số tiến trình đang chờ CPU | Lớn hơn số nhân CPU liên tục |
| `b` | Tiến trình bị chặn chờ I/O | Số cao kéo dài |
| `si` / `so` | Swap vào / ra | Khác 0 liên tục = thiếu RAM |
| `wa` | % CPU chờ I/O | Cao = nghẽn đĩa |
| `us` / `sy` | % CPU người dùng / hệ thống | |
| `id` | % CPU rảnh | Gần 0 = hết CPU |

```bash
iostat -x 2 5                 # thống kê đĩa chi tiết mỗi 2 giây (chú ý %util, await)
iostat -xz 2                  # -z: ẩn thiết bị không hoạt động
```

Với `iostat -x`: **`%util`** gần 100% nghĩa là đĩa bão hòa, còn **`await`** là thời gian chờ trung bình (ms) mỗi yêu cầu I/O.

```bash
sar -u 2 5                    # CPU
sar -r 2 5                    # bộ nhớ
sar -n DEV 2 5                # lưu lượng mạng theo card
sar -q 2 5                    # load average
sar -u -f /var/log/sysstat/sa11   # đọc dữ liệu lịch sử của ngày 11 (Debian/Ubuntu)
```

> `sar` hữu ích nhất khi **bật thu thập lịch sử** (`sysstat` chạy nền), cho phép xem lại "lúc 3 giờ sáng hôm qua server có quá tải không". Trên Debian/Ubuntu, bật bằng cách đặt `ENABLED="true"` trong `/etc/default/sysstat`.
> Đường dẫn dữ liệu lịch sử khác nhau: `/var/log/sysstat/` (Debian/Ubuntu), `/var/log/sa/` (RHEL).

### 7.9 Tìm và kết thúc tiến trình

```bash
pgrep -a nginx                 # tìm PID theo tên
pgrep -u an                    # tiến trình của người dùng an
ps aux --sort=-%mem | head     # tiến trình dùng nhiều RAM nhất
ps aux --sort=-%cpu | head     # tiến trình dùng nhiều CPU nhất
ps -ef --forest                # hiển thị dạng cây
kill -15 1234                  # SIGTERM: yêu cầu thoát nhẹ nhàng (mặc định)
kill -HUP 1234                 # SIGHUP: nhiều dịch vụ hiểu là "nạp lại cấu hình"
kill -9 1234                   # SIGKILL: ép dừng ngay, chỉ dùng khi không còn cách nào
```

Kiểm tra OOM killer (kernel giết tiến trình khi hết RAM):

```bash
sudo dmesg -T | grep -i -E "out of memory|killed process"
sudo journalctl -k | grep -i "killed process"
```

---

## 8. Bảo mật SSH và hệ thống

### 8.1 Khóa SSH: ssh-keygen và ssh-copy-id

Đăng nhập bằng cặp khóa an toàn hơn mật khẩu nhiều.

```bash
ssh-keygen -t ed25519 -C "an@laptop"              # tạo cặp khóa (nên đặt passphrase)
# Tạo ra: ~/.ssh/id_ed25519 (khóa RIÊNG) và ~/.ssh/id_ed25519.pub (khóa CÔNG KHAI)

ssh-copy-id user@192.168.1.10                     # đưa khóa công khai lên server
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 user@host   # chỉ định khóa và cổng

ssh user@192.168.1.10                             # thử đăng nhập bằng khóa
ssh-add ~/.ssh/id_ed25519                         # nạp khóa vào ssh-agent (nhập passphrase một lần)
```

Quyền file bắt buộc (SSH từ chối khóa nếu quyền quá rộng):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

**File `~/.ssh/config`:** đặt tên tắt cho các server

```
Host web1
    HostName 192.168.1.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

```bash
ssh web1               # tương đương ssh -p 2222 -i ~/.ssh/id_ed25519 deploy@192.168.1.10
```

> ⚠️ **Không bao giờ chia sẻ hay gửi khóa riêng** (`id_ed25519` không có `.pub`). Chỉ khóa `.pub` được phép chia sẻ.
> Dùng `-t ed25519` (hiện đại, ngắn, an toàn). Nếu cần tương thích hệ thống rất cũ, dùng `-t rsa -b 4096`.

### 8.2 sshd_config: cấu hình SSH server

File: `/etc/ssh/sshd_config` (và `/etc/ssh/sshd_config.d/*.conf` trên bản mới).

```
PermitRootLogin no              # cấm đăng nhập trực tiếp bằng root
PasswordAuthentication no       # chỉ cho phép đăng nhập bằng khóa
PubkeyAuthentication yes
MaxAuthTries 3                  # số lần thử tối đa mỗi kết nối
AllowUsers an deploy            # chỉ những người dùng này được SSH
ClientAliveInterval 300         # kiểm tra kết nối còn sống mỗi 300 giây
ClientAliveCountMax 2
# Port 2222                     # (tùy chọn) đổi cổng, chỉ giảm nhiễu, không phải biện pháp bảo mật chính
```

Quy trình áp dụng an toàn:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak   # 1. sao lưu
sudo nano /etc/ssh/sshd_config                           # 2. sửa
sudo sshd -t                                             # 3. KIỂM TRA cú pháp (không in gì là đúng)
sudo systemctl reload ssh                                # 4. nạp lại (Ubuntu/Debian: "ssh", RHEL: "sshd")
# 5. MỞ MỘT PHIÊN SSH MỚI để kiểm tra, vẫn GIỮ phiên cũ chưa đóng
```

> ⚠️ **Đừng đặt `PasswordAuthentication no` hoặc `PermitRootLogin no` trước khi chắc chắn đăng nhập bằng khóa SSH (và tài khoản có `sudo`) đã chạy tốt.** Nếu không bạn sẽ tự khóa mình khỏi server.
> ⚠️ Nếu đổi cổng SSH, hãy mở cổng mới trong firewall **trước** khi reload, và thử kết nối bằng cổng mới trước khi đóng phiên cũ.
> Dùng `reload` thay vì `restart`: `reload` không ngắt các phiên SSH đang mở.
> Xem cấu hình thực tế đang áp dụng: `sudo sshd -T | grep -iE "permitroot|passwordauth"`.

### 8.3 fail2ban: chặn tự động theo log

`fail2ban` đọc log, phát hiện hành vi đáng ngờ (đăng nhập SSH sai nhiều lần) và tự thêm quy tắc firewall để chặn IP đó trong một khoảng thời gian.

```bash
sudo apt install fail2ban              # hoặc: sudo dnf install fail2ban (cần kho EPEL trên RHEL)
sudo systemctl enable --now fail2ban
```

**Không sửa trực tiếp `jail.conf`**, tạo file ghi đè `/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 203.0.113.5     # IP không bao giờ bị chặn (IP văn phòng của bạn)

[sshd]
enabled = true
```

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status                    # liệt kê các jail
sudo fail2ban-client status sshd               # IP đang bị chặn trong jail sshd
sudo fail2ban-client set sshd unbanip 198.51.100.20   # gỡ chặn một IP
sudo fail2ban-client set sshd banip 198.51.100.20     # chặn thủ công
sudo tail -f /var/log/fail2ban.log             # xem log
```

> ⚠️ Luôn thêm IP của chính bạn vào `ignoreip` để tránh tự chặn khi gõ nhầm mật khẩu nhiều lần.
> `fail2ban` là lớp bảo vệ bổ sung, **không thay thế** việc tắt đăng nhập bằng mật khẩu.

### 8.4 ACL: phân quyền chi tiết

Quyền `rwx` truyền thống chỉ có chủ sở hữu, nhóm, và người khác. **ACL** (Access Control List) cho phép cấp quyền cho từng người dùng hoặc nhóm cụ thể.

```bash
getfacl file.txt                              # xem ACL
setfacl -m u:an:rw file.txt                   # cho người dùng an quyền đọc/ghi
setfacl -m g:developers:rx /srv/project       # cho nhóm developers quyền đọc/thực thi
setfacl -R -m u:an:rwx /srv/project           # đệ quy cho cả thư mục
setfacl -d -m g:developers:rwx /srv/project   # -d: ACL MẶC ĐỊNH cho file mới tạo trong thư mục
setfacl -x u:an file.txt                      # xóa ACL của một người dùng
setfacl -b file.txt                           # xóa toàn bộ ACL
ls -l file.txt                                # file có ACL sẽ có dấu "+" ở cuối quyền
```

> Cài bằng `sudo apt install acl` nếu chưa có. Filesystem cần hỗ trợ ACL (ext4 và XFS đều bật sẵn).
> ⚠️ ACL cũng chịu tác động của "mask". Nếu ACL không như mong muốn, kiểm tra dòng `mask::` trong `getfacl`.
> ⚠️ `setfacl -b -R` trên thư mục lớn sẽ xóa ACL hàng loạt, xem lại đường dẫn kỹ trước khi chạy.

### 8.5 SUID, SGID, sticky bit

Ba bit quyền đặc biệt, nằm ở chữ số đứng **trước** ba số quyền thông thường.

| Bit | Giá trị | Tác dụng | Ví dụ |
|-----|---------|----------|-------|
| **SUID** | 4 | File thực thi chạy với quyền của **chủ sở hữu** file | `/usr/bin/passwd` (chủ là root) |
| **SGID** | 2 | File chạy với quyền của **nhóm** file. Trên thư mục: file mới kế thừa nhóm của thư mục | Thư mục dùng chung |
| **Sticky** | 1 | Trên thư mục: chỉ chủ file mới xóa/đổi tên được file của mình | `/tmp` |

```bash
ls -l /usr/bin/passwd          # -rwsr-xr-x : chữ "s" ở vị trí x của user = SUID
ls -ld /tmp                    # drwxrwxrwt : chữ "t" ở cuối = sticky bit

chmod 4755 program             # đặt SUID (hoặc: chmod u+s program)
chmod 2775 /srv/project        # đặt SGID trên thư mục (hoặc: chmod g+s)
chmod 1777 /srv/shared         # đặt sticky bit (hoặc: chmod +t)
```

Kiểm tra bảo mật, tìm các file SUID/SGID trên hệ thống:

```bash
sudo find / -xdev -perm -4000 -type f 2>/dev/null     # file SUID
sudo find / -xdev -perm -2000 -type f 2>/dev/null     # file SGID
sudo find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null   # thư mục ai cũng ghi được mà không có sticky bit
```

> ⚠️ **SUID là rủi ro leo thang đặc quyền.** Một chương trình SUID root có lỗ hổng là cách tấn công phổ biến. Không đặt SUID cho script, trình soạn thảo, hay shell (`chmod u+s /bin/bash` gần như cho mọi người quyền root).
> Rà soát định kỳ danh sách SUID và điều tra những mục lạ.

### 8.6 umask: quyền mặc định của file mới

`umask` là mặt nạ **trừ bớt** quyền khỏi mặc định (file: 666, thư mục: 777).

| umask | File mới | Thư mục mới | Ý nghĩa |
|-------|----------|-------------|---------|
| `022` | 644 (`rw-r--r--`) | 755 (`rwxr-xr-x`) | Mặc định phổ biến: nhóm và người khác chỉ đọc |
| `027` | 640 (`rw-r-----`) | 750 (`rwxr-x---`) | Người khác không có quyền gì |
| `077` | 600 (`rw-------`) | 700 (`rwx------`) | Chỉ chủ sở hữu |

```bash
umask               # xem giá trị hiện tại
umask 027           # đặt cho phiên shell hiện tại
```

> Để đặt lâu dài, thêm `umask 027` vào `~/.bashrc` (cho một người dùng) hoặc `/etc/profile`, hoặc cấu hình `UMASK` trong `/etc/login.defs` (cho cả hệ thống). Với service systemd, dùng `UMask=0027` trong file unit.

### 8.7 SELinux (RHEL/CentOS)

SELinux là lớp kiểm soát truy cập bắt buộc (MAC), bổ sung cho quyền `rwx` thông thường. Nhiều lỗi kiểu "đã chmod đúng mà vẫn bị từ chối" trên RHEL xuất phát từ SELinux.

Ba chế độ: **Enforcing** (chặn và ghi log), **Permissive** (chỉ ghi log, không chặn), **Disabled**.

```bash
getenforce                         # chế độ hiện tại
sestatus                           # trạng thái chi tiết
sudo setenforce 0                  # chuyển sang Permissive TẠM THỜI (để chẩn đoán)
sudo setenforce 1                  # quay lại Enforcing

ls -Z /var/www/html                # xem nhãn (context) của file
ps -eZ | grep nginx                # nhãn của tiến trình
```

Khi bị chặn, tìm nguyên nhân thay vì tắt SELinux:

```bash
sudo ausearch -m avc -ts recent               # tìm các lần bị từ chối gần đây
sudo journalctl -t setroubleshoot             # gợi ý khắc phục (nếu cài setroubleshoot)
sudo grep denied /var/log/audit/audit.log | tail
sudo ausearch -m avc -ts recent | audit2why   # giải thích lý do (gói policycoreutils-python-utils)
```

Các cách khắc phục đúng:

```bash
# Sửa nhãn file về mặc định theo vị trí
sudo restorecon -Rv /var/www/html

# Gán nhãn đúng cho thư mục tùy biến (ví dụ web root ở /srv/web)
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"
sudo restorecon -Rv /srv/web

# Bật/tắt boolean (công tắc cho hành vi phổ biến), -P để lưu vĩnh viễn
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on

# Cho phép dịch vụ nghe một cổng không chuẩn
sudo semanage port -a -t http_port_t -p tcp 8080
```

> ⚠️ **Đừng tắt SELinux vĩnh viễn** (`SELINUX=disabled` trong `/etc/selinux/config`) chỉ vì gặp lỗi. Hãy dùng `setenforce 0` để **xác nhận** SELinux là nguyên nhân, rồi sửa nhãn/boolean thích hợp và bật lại `setenforce 1`.
> Chuyển từ `disabled` sang `enforcing` cần gắn lại nhãn toàn bộ hệ thống (`touch /.autorelabel` rồi reboot), có thể rất lâu.

### 8.8 AppArmor (Ubuntu/Debian)

AppArmor giới hạn từng chương trình theo "profile". Nó đơn giản hơn SELinux và là mặc định trên Ubuntu.

```bash
sudo aa-status                       # các profile đang nạp, ở chế độ enforce hay complain
sudo aa-complain /usr/sbin/nginx     # chuyển profile sang complain (chỉ ghi log, không chặn)
sudo aa-enforce /usr/sbin/nginx      # chuyển lại sang enforce
sudo systemctl reload apparmor       # nạp lại các profile
sudo journalctl -k | grep -i apparmor    # xem các lần bị từ chối
sudo dmesg | grep -i "apparmor=\"DENIED\""
```

Profile nằm tại `/etc/apparmor.d/`.

> ⚠️ Giống SELinux: dùng chế độ `complain` để chẩn đoán, sau đó bổ sung profile cho đúng, đừng tắt hoàn toàn (`systemctl disable apparmor`).

---

## 9. Thông tin hệ thống

```bash
uname -a                       # tên kernel, hostname, phiên bản, kiến trúc
uname -r                       # chỉ phiên bản kernel
cat /etc/os-release            # tên và phiên bản distro
lsb_release -a                 # tương tự (Debian/Ubuntu, có thể cần cài thêm)
uptime                         # thời gian chạy, số người dùng, load average
who -b                         # thời điểm boot gần nhất
```

### hostnamectl: hostname và thông tin máy

```bash
hostnamectl                                    # hostname, OS, kernel, kiểu ảo hóa, machine ID
sudo hostnamectl set-hostname web01            # đổi hostname (có hiệu lực vĩnh viễn)
```

### timedatectl: thời gian và múi giờ

```bash
timedatectl                                    # giờ hệ thống, múi giờ, trạng thái đồng bộ NTP
timedatectl list-timezones | grep -i ho_chi    # tìm múi giờ
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
sudo timedatectl set-ntp true                  # bật đồng bộ giờ tự động
```

> Giờ hệ thống lệch có thể làm hỏng xác thực (chứng chỉ TLS, TOTP, Kerberos) và làm log khó đối chiếu. Trên server nên bật NTP và nhất quán múi giờ (nhiều đội đặt server theo UTC).

### Phần cứng: lscpu, lsmem, dmidecode

```bash
lscpu                          # CPU: kiến trúc, số nhân, số luồng, tốc độ, cache
nproc                          # số nhân khả dụng (dùng để so với load average)
lsmem                          # các khối bộ nhớ và tổng dung lượng
free -h                        # RAM và swap đang dùng
sudo dmidecode -t system       # hãng, model, số serial của máy
sudo dmidecode -t memory       # chi tiết từng thanh RAM (khe cắm, dung lượng, tốc độ)
sudo dmidecode -t bios         # phiên bản BIOS
lspci                          # thiết bị PCI (card mạng, GPU, RAID...)
lsusb                          # thiết bị USB
lsblk                          # ổ đĩa
```

> `dmidecode` có thể không cho thông tin có ý nghĩa trên máy ảo hoặc VPS (thông tin do hypervisor cấp). Dùng `hostnamectl` hoặc `systemd-detect-virt` để biết máy có phải máy ảo không.

---

## 10. Lập lịch hiện đại: systemd timers và at

### 10.1 So sánh cron, systemd timer và at

| | `cron` | `systemd timer` | `at` |
|--|--------|-----------------|------|
| Dùng cho | Việc lặp lại theo lịch | Việc lặp lại, cần quản lý/log tốt | Việc chạy **một lần** vào thời điểm định trước |
| Log | Phải tự chuyển hướng | Tự vào `journalctl` | Gửi mail/tự quản lý |
| Chạy bù khi máy tắt | Không | Có (`Persistent=true`) | Không |
| Phụ thuộc/ưu tiên | Không | Có (`After=`, giới hạn tài nguyên) | Không |
| Độ phức tạp | Rất đơn giản (1 dòng) | Cần 2 file (`.service` + `.timer`) | Đơn giản |

> Cron vẫn rất phổ biến và đủ dùng cho việc đơn giản (xem phần 1). Timer đáng dùng khi cần log trong `journalctl`, chạy bù khi máy tắt đúng giờ, hoặc quản lý bằng `systemctl` thống nhất với service khác.

### 10.2 systemd timer

Một timer gồm hai file: `.service` (việc cần làm) và `.timer` (khi nào làm). Hai file cùng tên (`backup.service` và `backup.timer`) sẽ tự liên kết.

**File `/etc/systemd/system/backup.service`:**

```ini
[Unit]
Description=Daily backup

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/bin/backup.sh
```

**File `/etc/systemd/system/backup.timer`:**

```ini
[Unit]
Description=Run backup daily at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer       # bật TIMER (không phải service)
systemctl list-timers                          # xem các timer, lần chạy kế tiếp và lần trước
systemctl list-timers --all
systemctl status backup.timer
sudo systemctl start backup.service            # chạy thử service ngay lập tức
journalctl -u backup.service                   # xem log kết quả các lần chạy
```

**Cú pháp `OnCalendar`:** định dạng `Thứ Năm-Tháng-Ngày Giờ:Phút:Giây`

| Giá trị | Ý nghĩa |
|---------|---------|
| `daily` | Mỗi ngày lúc 00:00 |
| `hourly` | Mỗi giờ |
| `weekly` | Thứ Hai hằng tuần lúc 00:00 |
| `*-*-* 02:00:00` | Mỗi ngày lúc 02:00 |
| `Mon..Fri *-*-* 08:30:00` | 8:30 sáng, thứ Hai đến thứ Sáu |
| `*-*-01 00:00:00` | Ngày 1 hằng tháng |
| `*:0/15` | Mỗi 15 phút |

Có thể dùng kiểu "sau một khoảng thời gian":

```ini
[Timer]
OnBootSec=5min              # 5 phút sau khi boot
OnUnitActiveSec=1h          # 1 giờ sau lần chạy trước
```

Kiểm tra biểu thức lịch trước khi dùng:

```bash
systemd-analyze calendar "Mon..Fri *-*-* 08:30:00"
# In ra thời điểm chạy kế tiếp, giúp xác nhận biểu thức đúng ý
```

> ⚠️ Nhớ `enable` file **`.timer`**, không phải `.service`. Nếu enable nhầm service, việc sẽ không chạy theo lịch.
> ⚠️ Quên `sudo systemctl daemon-reload` sau khi sửa file là lý do phổ biến khiến thay đổi không có tác dụng.
> `Persistent=true` làm timer chạy bù ngay khi máy bật lại nếu đã lỡ giờ hẹn. `RandomizedDelaySec` rải ngẫu nhiên thời điểm chạy để tránh nhiều máy cùng làm một lúc.

### 10.3 at: chạy một lần

`at` chạy lệnh **một lần** vào thời điểm chỉ định. Cần dịch vụ `atd`.

```bash
sudo apt install at                  # (Debian/Ubuntu) hoặc: sudo dnf install at
sudo systemctl enable --now atd
```

```bash
at 14:30                             # nhập lệnh, kết thúc bằng Ctrl+D
at now + 10 minutes
at 02:00 tomorrow
at 09:00 2026-12-25

echo "/usr/local/bin/backup.sh" | at 23:00     # truyền lệnh qua pipe (hợp cho script)
at -f /home/user/job.sh 03:00                  # chạy từ file

atq                                  # xem hàng đợi (số job, thời gian, người dùng)
at -c 5                              # xem nội dung job số 5
atrm 5                               # hủy job số 5
```

> `at` rất hợp để đặt "dây an toàn" khi chỉnh firewall hoặc cấu hình từ xa (xem mục 5.6), hoặc lên lịch khởi động lại ngoài giờ.
> Nếu cần chạy tác vụ sau khi chương trình khác hoàn tất, `at` không phải công cụ phù hợp. Hãy dùng systemd service hoặc script có kiểm tra điều kiện.

---

# TỔNG KẾT

## 11. Quy trình xử lý sự cố nhanh

Khi có sự cố, đừng đoán mò, đi theo thứ tự: **quan sát → khoanh vùng → kiểm tra log → sửa → xác nhận.** Ghi lại những gì bạn đã đổi.

### Server chậm hoặc quá tải

```bash
uptime                                # load average so với nproc
top -o %CPU     # hoặc htop         # tiến trình nào ăn CPU/RAM?
free -h                               # còn RAM không? swap có bị dùng nhiều không?
vmstat 2 5                            # cột wa (chờ I/O), si/so (swap)
iostat -xz 2 3                        # đĩa có bão hòa (%util) không?
df -h && df -i                        # đĩa hoặc inode có đầy không?
sudo dmesg -T | grep -i -E "out of memory|error"   # OOM, lỗi phần cứng
ss -s                                 # số lượng kết nối có bất thường không?
```

### Dịch vụ không chạy

```bash
systemctl status nginx                 # trạng thái và dòng log cuối
journalctl -u nginx -n 100 --no-pager  # log chi tiết
sudo nginx -t                          # kiểm tra cấu hình (tùy dịch vụ: apachectl configtest...)
sudo ss -tulpn | grep :80              # cổng có bị chiếm bởi tiến trình khác không?
df -h                                  # đĩa đầy cũng làm dịch vụ không khởi động được
getenforce                             # (RHEL) SELinux có chặn không?
sudo ausearch -m avc -ts recent
sudo systemctl restart nginx
```

### Đĩa đầy

```bash
df -h                                  # filesystem nào đầy?
df -i                                  # có phải hết inode không?
sudo du -xh / --max-depth=1 2>/dev/null | sort -rh | head
sudo du -xh /var --max-depth=2 2>/dev/null | sort -rh | head
sudo lsof +L1                          # file đã xóa nhưng còn bị giữ
sudo journalctl --disk-usage           # journal chiếm bao nhiêu?
sudo apt clean    # hoặc: sudo dnf clean all
```

### Không SSH vào được

```bash
# Từ máy của bạn:
ping server_ip                         # máy còn sống không?
nc -zv server_ip 22                    # cổng 22 (hoặc cổng tùy chỉnh) có mở không?
ssh -v user@server_ip                  # -v: xem chi tiết bước nào thất bại

# Từ console của nhà cung cấp (nếu SSH hỏng):
sudo systemctl status ssh              # sshd có chạy không? (RHEL: sshd)
sudo ss -tulpn | grep sshd             # đang nghe ở cổng nào?
sudo sshd -t                           # cấu hình có lỗi cú pháp không?
sudo journalctl -u ssh -n 50           # log của sshd
sudo ufw status    # hoặc: sudo firewall-cmd --list-all   # firewall có chặn không?
sudo tail /var/log/auth.log            # xem lý do từ chối (RHEL: /var/log/secure)
```

### Dịch vụ chạy nhưng "không truy cập được từ ngoài"

Đi theo quy trình ở mục [4.8](#48-quy-trình-gỡ-lỗi-mạng-từ-dưới-lên): dịch vụ có đang nghe đúng giao diện (`ss -tulpn`) → firewall trên máy → firewall/security group của nhà cung cấp cloud → DNS.

---

## 12. Tổng hợp cảnh báo an toàn

| Lệnh / thao tác | Rủi ro | Cách phòng tránh |
|-----------------|--------|------------------|
| Bật firewall / `iptables -P INPUT DROP` | Tự khóa khỏi server | Cho phép SSH trước; giữ phiên dự phòng; hẹn giờ hoàn tác bằng `at` |
| `iptables -F`, `nft flush ruleset`, `ufw reset` | Mất toàn bộ quy tắc | Sao lưu quy tắc (`iptables-save`, `nft list ruleset`) trước |
| `usermod -G` (thiếu `-a`) | Người dùng mất hết nhóm phụ, kể cả `sudo` | Luôn dùng `usermod -aG` |
| `userdel -r` | Xóa vĩnh viễn thư mục home | Sao lưu trước; cân nhắc khóa (`usermod -L`) |
| Sửa `/etc/sudoers` bằng editor thường | Lỗi cú pháp làm hỏng `sudo` | Chỉ dùng `visudo` |
| Sửa `/etc/passwd`, `/etc/shadow` bằng tay | Không ai đăng nhập được | Dùng `vipw`/`vigr`, hoặc các lệnh `usermod`... |
| `apt purge`, `apt autoremove`, `dnf remove` | Gỡ nhầm gói và cấu hình/dữ liệu | Đọc danh sách trước khi nhập `y`; tránh `-y` trên production |
| `rpm -e --nodeps`, `dpkg --force-all` | Phá vỡ phụ thuộc | Dùng `apt`/`dnf` để giải quyết phụ thuộc |
| `fdisk`, `parted`, `mkfs`, `dd` | Mất toàn bộ dữ liệu trên thiết bị | Xác nhận thiết bị bằng `lsblk -f`; sao lưu |
| Sửa `/etc/fstab` sai | Máy không boot được | Sao lưu, dùng `nofail`, kiểm tra bằng `mount -a` trước khi reboot |
| `lvreduce`, `lvremove`, thu nhỏ filesystem | Mất dữ liệu | Sao lưu; XFS không thu nhỏ được; chỉ mở rộng nếu có thể |
| `umount -f`, rút ổ khi đang ghi | Hỏng filesystem | Dừng tiến trình dùng ổ, `umount` bình thường |
| `kill -9` | Mất dữ liệu chưa lưu, không dọn dẹp | Thử `kill` (TERM) trước |
| `systemctl stop sshd` / `ip link set eth0 down` qua SSH | Mất kết nối | Dùng console; không đụng vào đường kết nối của chính mình |
| `PasswordAuthentication no` / `PermitRootLogin no` khi chưa thử khóa | Tự khóa khỏi SSH | Kiểm tra khóa SSH + `sudo` bằng phiên mới trước; chạy `sshd -t` |
| Tắt SELinux/AppArmor vĩnh viễn | Mất lớp bảo vệ quan trọng | Dùng chế độ permissive/complain để chẩn đoán, sửa nhãn/profile |
| `chmod u+s` trên chương trình/script | Leo thang đặc quyền | Chỉ dùng khi thật cần, rà soát SUID định kỳ |
| `tcpdump` không lọc | Thu thập dữ liệu nhạy cảm, quá tải | Lọc và giới hạn (`-c`); xóa file `.pcap` sau khi dùng |
| `nmap` mạng không thuộc quyền | Vi phạm chính sách/pháp luật | Chỉ quét hệ thống được phép |
| `strace` trên tiến trình production | Chậm, lộ dữ liệu trong log | Dùng thận trọng, không chia sẻ log thô |
| `journalctl --vacuum-*`, `rm` log | Mất log điều tra | Xuất log cần giữ trước; dùng `logrotate` |
| `logrotate` cấu hình sai | Xóa log cần giữ | Thử bằng `logrotate -d` trước |
| `rsync --delete`, `find -delete` | Xóa hàng loạt | `--dry-run` và xem trước kết quả |

### Thói quen của một sysadmin cẩn thận

1. **Sao lưu trước khi đổi:** `cp file file.bak` cho cấu hình, bản sao lưu đầy đủ cho dữ liệu, và **thử khôi phục** định kỳ.
2. **Kiểm tra cú pháp trước khi áp dụng:** `sshd -t`, `nginx -t`, `visudo -c`, `nft -c`, `mount -a`, `logrotate -d`, `systemd-analyze calendar`.
3. **Giữ một đường lui:** phiên SSH dự phòng, console của nhà cung cấp, hoặc lệnh `at` hẹn giờ hoàn tác.
4. **Thay đổi từng bước nhỏ**, kiểm tra sau mỗi bước, tránh gộp nhiều thay đổi rủi ro cùng lúc.
5. **Dùng quyền tối thiểu:** tài khoản dịch vụ riêng, `sudo` giới hạn lệnh, không chạy mọi thứ bằng root.
6. **Đọc log trước khi đoán:** `journalctl`, `/var/log`, `dmesg` thường đã nói rõ nguyên nhân.
7. **Cập nhật định kỳ** nhưng thử trên môi trường staging trước khi áp dụng lên production.
8. **Tài liệu hóa:** ghi lại bạn đã đổi gì, khi nào, vì sao, để lần sau (hoặc đồng nghiệp) còn lần theo được.
9. **Thử trên máy ảo trước** những lệnh bạn chưa từng chạy, đặc biệt nhóm đĩa, firewall, SSH.

### Gợi ý lộ trình luyện tập

Dựng một VM Ubuntu Server (và nếu được, một VM Rocky/Alma) rồi tự làm lần lượt:

1. Tạo user `deploy`, cấp `sudo` giới hạn qua `/etc/sudoers.d/`.
2. Thiết lập đăng nhập bằng khóa SSH, sau đó tắt đăng nhập bằng mật khẩu và root.
3. Bật `ufw` (hoặc `firewalld`) chỉ cho phép SSH, HTTP, HTTPS; cài `fail2ban`.
4. Cài Nginx, viết một service systemd riêng, đọc log bằng `journalctl`.
5. Thêm ổ đĩa ảo thứ hai, tạo LVM, mount, thêm vào `fstab`, rồi thử mở rộng khi đang chạy.
6. Viết script sao lưu và chạy bằng systemd timer, rồi cấu hình `logrotate` cho log của nó.
7. Cố ý gây sự cố (đầy đĩa, dịch vụ lỗi, firewall chặn nhầm) rồi xử lý theo mục 11.
