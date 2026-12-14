# Module 5. User & Group Management

**Mức ưu tiên:** Rất quan trọng

**Mục tiêu học tập:** Sau module này bạn có thể:

- Phân biệt root, system user và normal user.
- Đọc và hiểu `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/sudoers`.
- Tạo, sửa, khóa, xóa user và group đúng cách.
- Cấp quyền `sudo` có kiểm soát theo nguyên tắc đặc quyền tối thiểu.

> ⚠️ **An toàn:** Sửa sai `/etc/sudoers` có thể **khóa mất quyền root**. Luôn dùng `visudo`, giữ một phiên root/sudo đang mở khi thử nghiệm. Không sửa trực tiếp `/etc/passwd`, `/etc/shadow` bằng editor thường (dùng `vipw`/`vigr` nếu bắt buộc). Làm trên VM.

---

## 5.1. User

### Các loại user

| Loại | UID | Đặc điểm |
|------|-----|----------|
| **Root** | `0` | Siêu quản trị, toàn quyền, bỏ qua kiểm tra permission |
| **System user** | `1–999` (Debian/Ubuntu); `1–999` (RHEL 7+, vùng 201–999 cho tài khoản tạo mới) | Dành cho service/daemon (`www-data`, `mysql`, `sshd`). Thường **không đăng nhập** (`nologin`), không có home hoặc home đặc biệt |
| **Normal user** | `1000+` | Người dùng thật, có home `/home/<tên>`, shell đăng nhập |

> Người dùng đặc biệt `nobody` (UID 65534) dùng cho quyền thấp nhất.

Dải UID cấu hình trong `/etc/login.defs` (`UID_MIN`, `UID_MAX`, `SYS_UID_MIN`, `SYS_UID_MAX`).

### Quy tắc khi làm việc với root

- **Không đăng nhập trực tiếp bằng root** (SSH root nên tắt: `PermitRootLogin no`).
- Dùng tài khoản thường + `sudo` khi cần. Mọi lệnh `sudo` được **ghi log** (`/var/log/auth.log` hoặc `/var/log/secure`), tạo dấu vết kiểm toán.
- Mỗi người **một tài khoản riêng**, không dùng chung.

### `su` và `sudo`

| Lệnh | Tác dụng |
|------|----------|
| `sudo <lệnh>` | Chạy **một lệnh** với quyền root, xác thực bằng **mật khẩu của chính user** |
| `sudo -i` | Mở shell login root |
| `sudo -u bob <lệnh>` | Chạy với tư cách user khác |
| `su - bob` | Chuyển sang user bob (login shell), cần **mật khẩu của bob** |
| `su -` | Chuyển sang root, cần mật khẩu root |

---

## 5.2. Group

Group giúp **quản lý quyền truy cập của nhiều người dùng** cùng lúc, thay vì cấp quyền từng người.

### Ví dụ

Một server có:

- User `alice`, user `bob`
- Group `developers`

Cả hai thuộc `developers`. Thư mục dự án có group sở hữu `developers` và quyền group `rwx` → cả hai cùng đọc/ghi được. Thêm người mới chỉ cần thêm vào group, không phải sửa quyền từng thư mục.

### Primary group và supplementary group

| Loại | Ý nghĩa |
|------|---------|
| **Primary group** | Một group chính của user (trường GID trong `/etc/passwd`). File mới tạo mang group này (trừ khi có SGID) |
| **Supplementary groups** | Các group phụ, user có thể thuộc nhiều group |

- Debian/Ubuntu/RHEL: mặc định mỗi user mới có **group riêng cùng tên** làm primary (**User Private Group**).
- Nhóm đặc biệt thường gặp: `sudo` (Debian/Ubuntu) hoặc `wheel` (RHEL) cho phép dùng sudo; `docker`; `adm` (đọc log); `www-data`.

---

## 5.3. Các file quan trọng

| File | Chức năng | Quyền điển hình |
|------|-----------|-----------------|
| `/etc/passwd` | Thông tin tài khoản | `644` (mọi người đọc được) |
| `/etc/shadow` | Mật khẩu đã băm + thông tin hết hạn | `640` root:shadow (Debian) / `000` (RHEL) |
| `/etc/group` | Thông tin group | `644` |
| `/etc/gshadow` | Mật khẩu/quản trị viên group | `640` |
| `/etc/sudoers` | Cấu hình sudo | `440` |
| `/etc/sudoers.d/` | Các file sudo bổ sung | `440` |
| `/etc/login.defs` | Mặc định: dải UID, thời hạn mật khẩu, umask | |
| `/etc/default/useradd` | Mặc định cho `useradd` (shell, home...) | |
| `/etc/skel/` | File mẫu sao chép vào home user mới (`.bashrc`, `.profile`) | |
| `/etc/shells` | Danh sách shell hợp lệ | |

### Cấu trúc `/etc/passwd`

```
alice:x:1001:1001:Alice Nguyen,,,:/home/alice:/bin/bash
 │    │  │    │        │            │            │
 │    │  │    │        │            │            └─ 7. Shell đăng nhập
 │    │  │    │        │            └─ 6. Thư mục home
 │    │  │    │        └─ 5. GECOS (họ tên, ghi chú)
 │    │  │    └─ 4. GID (primary group)
 │    │  └─ 3. UID
 │    └─ 2. Mật khẩu ('x' = lưu ở /etc/shadow)
 └─ 1. Tên đăng nhập
```

### Cấu trúc `/etc/shadow`

```
alice:$y$j9T$abc...$xyz...:20800:0:99999:7:::
```

| # | Trường | Ví dụ | Ý nghĩa |
|---|--------|-------|---------|
| 1 | Tên đăng nhập | `alice` | |
| 2 | Hash mật khẩu | `$y$j9T$...` | Xem bảng bên dưới |
| 3 | Ngày đổi mật khẩu gần nhất | `20800` | Số ngày kể từ 1970-01-01 |
| 4 | Số ngày tối thiểu giữa 2 lần đổi | `0` | |
| 5 | Số ngày tối đa trước khi phải đổi | `99999` | 99999 = gần như không hết hạn |
| 6 | Số ngày cảnh báo trước khi hết hạn | `7` | |
| 7 | Số ngày "ân hạn" sau khi hết hạn mật khẩu | (trống) | Sau đó tài khoản bị khóa |
| 8 | Ngày tài khoản hết hạn | (trống) | Số ngày từ 1970-01-01; `chage -E` đặt trường này |
| 9 | Dự phòng | (trống) | |

Trường hash:

| Giá trị | Ý nghĩa |
|---------|---------|
| `$6$...` | SHA-512 |
| `$y$...` | yescrypt (mặc định mới trên Debian 11+/Ubuntu 22.04+) |
| `$5$...` | SHA-256 |
| `!` hoặc `!!` đứng đầu | Mật khẩu **bị khóa** (hoặc chưa đặt) |
| `*` | Tài khoản không thể đăng nhập bằng mật khẩu (system user) |

### Cấu trúc `/etc/group`

```
developers:x:1002:alice,bob
    │      │  │      │
    │      │  │      └─ 4. Danh sách thành viên (phụ)
    │      │  └─ 3. GID
    │      └─ 2. Mật khẩu group (thường 'x')
    └─ 1. Tên group
```

### `/etc/sudoers` — cú pháp

```
user   HOST=(RUNAS)   COMMANDS
alice  ALL=(ALL:ALL)  ALL
```

| Phần | Ý nghĩa |
|------|---------|
| `alice` | User (hoặc `%developers` cho group) |
| `ALL` (HOST) | Áp dụng trên mọi máy |
| `(ALL:ALL)` | Được chạy với tư cách mọi user:group |
| `ALL` (COMMANDS) | Mọi lệnh |

Ví dụ cấp quyền **có kiểm soát**:

```
# Chỉ cho phép restart/status nginx, không cần mật khẩu:
bob ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx

# Cả nhóm developers được xem log:
%developers ALL=(root) /usr/bin/journalctl
```

---

## 5.4. Lệnh thực hành

### Quản lý user

```bash
# Tạo user
sudo useradd -m -s /bin/bash -c "Alice Nguyen" alice
sudo useradd -m -s /bin/bash -G developers -c "Bob" bob
sudo useradd -r -s /usr/sbin/nologin -M svc_app         # system user

# Debian/Ubuntu: lệnh thân thiện hơn, hỏi tương tác
sudo adduser alice

# Sửa user
sudo usermod -aG developers alice       # THÊM vào group phụ (nhớ -a!)
sudo usermod -s /bin/zsh alice          # đổi shell
sudo usermod -d /home/alice2 -m alice   # đổi home và di chuyển dữ liệu
sudo usermod -l alice_new alice         # đổi tên đăng nhập
sudo usermod -L alice                   # khóa
sudo usermod -U alice                   # mở khóa
sudo usermod -e 2027-01-01 alice        # tài khoản hết hạn ngày đó

# Xóa user
sudo userdel alice                      # giữ home
sudo userdel -r alice                   # xóa cả home và mail spool
```

| Tùy chọn `useradd` | Ý nghĩa |
|--------------------|---------|
| `-m` | Tạo thư mục home (bắt buộc nếu muốn có home trên Debian) |
| `-s` | Shell đăng nhập |
| `-G` | Danh sách group phụ |
| `-g` | Primary group |
| `-u` | Chỉ định UID |
| `-c` | Ghi chú (GECOS) |
| `-r` | Tạo system user |
| `-M` | Không tạo home |
| `-d` | Đường dẫn home |

> ⚠️ **Lỗi kinh điển:** `usermod -G developers alice` (thiếu `-a`) sẽ **thay thế** toàn bộ group phụ của alice, làm mất quyền ở group khác (ví dụ `sudo`). Luôn dùng **`-aG`**.

### Quản lý group

```bash
sudo groupadd developers
sudo groupadd -g 2000 ops               # chỉ định GID
sudo groupmod -n devs developers        # đổi tên
sudo groupdel devs
sudo gpasswd -a alice developers        # thêm thành viên
sudo gpasswd -d alice developers        # bỏ thành viên
```

### Mật khẩu

```bash
sudo passwd alice               # đặt/đổi mật khẩu của alice
passwd                          # đổi mật khẩu của chính mình
sudo passwd -l alice            # khóa mật khẩu
sudo passwd -u alice            # mở khóa
sudo passwd -e alice            # buộc đổi mật khẩu ở lần đăng nhập sau
sudo passwd -S alice            # trạng thái: P (có mật khẩu), L (khóa), NP (không có)
sudo chage -l alice             # xem chính sách hết hạn
sudo chage -M 90 -W 7 alice     # tối đa 90 ngày, báo trước 7 ngày
sudo chage -E 0 alice           # vô hiệu hóa tài khoản ngay (hết hạn)
```

### Xem thông tin

```bash
id                              # uid, gid, tất cả group của mình
id alice
groups
groups alice
whoami
getent passwd alice
getent passwd | awk -F: '$3>=1000 && $3<60000 {print $1}'    # liệt kê normal user
getent group developers
getent group | grep sudo
who ; w ; last -n 5 ; lastlog
```

> `getent` đọc từ **mọi nguồn** (file local, LDAP, SSSD...), tốt hơn `cat /etc/passwd` khi có xác thực tập trung.

### sudo

```bash
sudo -l                          # xem quyền sudo của mình
sudo -l -U bob                   # xem quyền sudo của bob (cần quyền)
sudo visudo                      # sửa /etc/sudoers an toàn (kiểm tra cú pháp)
sudo visudo -f /etc/sudoers.d/bob   # sửa file riêng
sudo visudo -c                   # kiểm tra cú pháp toàn bộ
```

### Công cụ khác

```bash
sudo vipw                        # sửa /etc/passwd an toàn (khóa file)
sudo vigr                        # sửa /etc/group
sudo pwck ; sudo grpck           # kiểm tra tính nhất quán
newgrp developers                # mở shell với primary group tạm đổi
sudo chsh -s /bin/bash alice     # đổi shell
```

---

## 5.5. Bài tập thực hành (Lab)

> Thực hiện trên VM Ubuntu/Debian. Với RHEL, nhóm sudo là `wheel`.

### Lab 1: Tạo user alice

```bash
sudo useradd -m -s /bin/bash -c "Alice" alice
getent passwd alice
ls -ld /home/alice
ls -la /home/alice
id alice
```

**Kết quả mong đợi:** Có dòng `alice` trong `/etc/passwd`, home `/home/alice` với các file lấy từ `/etc/skel`, có group riêng `alice`.

### Lab 2: Tạo user bob

```bash
sudo useradd -m -s /bin/bash -c "Bob" bob
getent passwd bob
```

### Lab 3: Tạo group developers

```bash
sudo groupadd developers
getent group developers
```

### Lab 4: Thêm cả hai user vào group

```bash
sudo usermod -aG developers alice
sudo usermod -aG developers bob
getent group developers
```

**Kết quả mong đợi:** `developers:x:<GID>:alice,bob`.

### Lab 5: Kiểm tra group của từng user

```bash
id alice
id bob
groups alice bob
```

**Kết quả mong đợi:** Cả hai thấy `developers` trong danh sách group. Thử đúng và sai:

```bash
# ĐÚNG: -aG giữ nguyên group cũ
sudo usermod -aG developers alice
# SAI (chỉ để quan sát, rồi sửa lại): -G không có -a thay thế toàn bộ group phụ
```

### Lab 6: Đặt mật khẩu

```bash
sudo passwd alice
sudo passwd bob
sudo passwd -S alice
sudo grep alice /etc/shadow        # thấy hash $y$... hoặc $6$...
sudo chage -l alice
```

**Kết quả mong đợi:** Trạng thái `P`, trường mật khẩu trong shadow là hash (không đọc được mật khẩu gốc).

### Lab 7: Khóa và mở khóa tài khoản

```bash
sudo passwd -l alice
sudo passwd -S alice               # L
sudo grep alice /etc/shadow        # hash bắt đầu bằng '!'
su - alice                         # từ tài khoản khác: sẽ bị từ chối khi nhập mật khẩu
sudo passwd -u alice
sudo passwd -S alice               # P

# Cách khóa mạnh hơn: vô hiệu hóa hoàn toàn tài khoản
sudo chage -E 0 alice
sudo chage -l alice                # Account expires: Jan 01, 1970
sudo chage -E -1 alice             # mở lại (không hết hạn)
```

> 🔑 **Quan trọng:** `passwd -l`/`usermod -L` chỉ khóa **mật khẩu**. Người đó **vẫn có thể đăng nhập bằng SSH key**. Muốn chặn hoàn toàn: `chage -E 0 <user>` (hoặc `usermod -e 1`) và/hoặc đổi shell sang `nologin`, kill session đang mở.

### Lab 8: Cấp quyền sudo có kiểm soát

**Cách A: thêm vào group sudo (toàn quyền)**, chỉ dùng cho admin thật sự:

```bash
sudo usermod -aG sudo alice        # Debian/Ubuntu (RHEL: wheel)
```

**Cách B (khuyến nghị): quyền hạn chế bằng file riêng** cho bob chỉ restart nginx:

```bash
sudo visudo -f /etc/sudoers.d/bob
```

Nhập nội dung:

```
bob ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

Kiểm tra:

```bash
sudo visudo -c
sudo ls -l /etc/sudoers.d/bob          # nên là 0440
sudo -l -U bob
su - bob
sudo systemctl status nginx             # được phép
sudo systemctl stop nginx               # bị từ chối
sudo cat /etc/shadow                    # bị từ chối
exit
```

**Kết quả mong đợi:** bob chỉ chạy được đúng các lệnh được liệt kê; lệnh khác báo `Sorry, user bob is not allowed to execute...`. Kiểm tra log: `sudo grep sudo /var/log/auth.log | tail` (Ubuntu) hoặc `/var/log/secure` (RHEL), hoặc `journalctl _COMM=sudo`.

### Lab 9: Xóa user và kiểm tra kết quả

```bash
sudo pkill -u alice                    # kết thúc process của alice (nếu đang đăng nhập)
sudo userdel -r alice
getent passwd alice                    # không còn
ls -d /home/alice                      # không còn
getent group developers                # alice đã bị bỏ khỏi danh sách
sudo find / -xdev -nouser 2>/dev/null | head   # file không còn chủ
```

**Kết quả mong đợi:** User, home, mail spool đã xóa. Dùng `find -nouser` để phát hiện file "mồ côi" ở nơi khác. Chạy `sudo pwck`/`sudo grpck` kiểm tra nhất quán.

### Lab bổ sung

1. Tạo system user `svc_app` với `-r -s /usr/sbin/nologin -M`, thử `su - svc_app` và quan sát.
2. Dùng `chage -M 30 -m 1 -W 5 bob` để đặt chính sách mật khẩu.
3. Dùng `newgrp developers`, tạo file và xem group sở hữu.
4. Sửa `/etc/skel` thêm file mẫu rồi tạo user mới, kiểm tra file xuất hiện.
5. Dùng `getent passwd | awk -F: '$3>=1000'` liệt kê toàn bộ user thường.

---

## 5.6. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| `user is not in the sudoers file` | User không có quyền sudo | Thêm vào `sudo`/`wheel`, hoặc tạo file trong `/etc/sudoers.d/` |
| Vừa thêm vào group nhưng chưa có hiệu lực | Group chỉ áp dụng ở **phiên đăng nhập mới** | Đăng xuất/đăng nhập lại, hoặc `newgrp <group>` |
| Mất quyền sudo sau `usermod -G` | Quên `-a`, ghi đè group phụ | `usermod -aG sudo <user>` từ root |
| `sudo: parse error in /etc/sudoers` | Cú pháp sai | Vào recovery/root (`pkexec visudo`, hoặc boot rescue) và sửa. Luôn dùng `visudo` để tránh |
| `userdel: user X is currently used by process` | User đang đăng nhập/chạy process | `pkill -u X` rồi xóa lại |
| Không đăng nhập được dù đúng mật khẩu | Tài khoản khóa/hết hạn, shell `nologin`, `pam_nologin`/`/etc/nologin` | `passwd -S`, `chage -l`, `getent passwd` |
| `useradd: group X exists - if you want to add this user to that group, use -g` | Tên group trùng tên user | Dùng `-g X` hoặc `-N` |
| User không có home | Quên `-m` | `sudo mkhomedir_helper user` hoặc `mkdir`, `cp -r /etc/skel`, `chown` |
| Bị khóa vì nhập sai mật khẩu nhiều lần | `pam_faillock`/`pam_tally2` | `faillock --user X --reset` |

---

## 5.7. Checklist tự đánh giá

- [ ] Phân biệt root, system user, normal user và dải UID.
- [ ] Đọc từng trường của `/etc/passwd`, `/etc/shadow`, `/etc/group`.
- [ ] Phân biệt primary group và supplementary group.
- [ ] Biết vì sao phải dùng **`usermod -aG`** thay vì `-G`.
- [ ] Phân biệt `useradd` và `adduser`.
- [ ] Khóa user bằng `passwd -l` và hiểu hạn chế so với SSH key; biết dùng `chage -E 0`.
- [ ] Biết dùng `visudo`, `/etc/sudoers.d/` và vì sao không sửa `/etc/sudoers` trực tiếp.
- [ ] Cấp được sudo hạn chế theo lệnh (nguyên tắc đặc quyền tối thiểu).
- [ ] Xóa user đúng cách và kiểm tra file mồ côi.

---

## 5.8. Lưu ý quan trọng

1. **Đặc quyền tối thiểu:** chỉ cấp đúng quyền cần thiết. Tránh `ALL=(ALL) NOPASSWD: ALL`.
2. **Luôn dùng `visudo`** để sửa sudoers; file trong `/etc/sudoers.d/` phải có quyền `0440`, và **không** chứa dấu `.` hay `~` trong tên (bị bỏ qua).
3. **Không dùng `sudo` kèm lệnh cho phép thoát shell** (như `vim`, `less`, `find`, `awk`) nếu muốn hạn chế quyền, vì có thể thoát ra shell root.
4. **Không dùng chung tài khoản;** mỗi người một user để kiểm toán.
5. **Khóa ≠ vô hiệu hóa hoàn toàn:** SSH key vẫn dùng được khi chỉ khóa mật khẩu.
6. **Xóa user cẩn thận:** sao lưu home nếu cần, kiểm tra cron, process, file ở ngoài `/home`.
7. **Không sửa trực tiếp** `/etc/passwd`, `/etc/shadow` bằng editor thường; dùng lệnh chuẩn hoặc `vipw`.
8. **Không để mật khẩu trên dòng lệnh** (`echo "pass" | passwd`, `chpasswd` trong script lưu trong history); dùng `passwd` tương tác hoặc `chpasswd` với stdin an toàn.
9. **Tắt đăng nhập root qua SSH** và dùng SSH key cho tài khoản quản trị.

---

## Tài liệu tham khảo

- `man useradd`, `man usermod`, `man userdel`, `man groupadd`, `man passwd`, `man chage`
- `man 5 passwd`, `man 5 shadow`, `man 5 group`, `man 5 sudoers`, `man visudo`
