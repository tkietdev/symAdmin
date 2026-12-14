# Lab 02: Quản lý người dùng và nhóm người dùng

**Mục tiêu:** Tạo, sửa, xóa người dùng và nhóm; quản lý thành viên nhóm; thiết lập chính sách mật khẩu; phân biệt khóa mật khẩu với vô hiệu hóa tài khoản; cấp quyền sudo an toàn.

> **Môi trường:** Ubuntu 22.04 / 24.04. Hãy thực hành trên **máy ảo (VM)**, không thực hành trên máy làm việc thật vì lab có thao tác sửa cấu hình sudo và tài khoản.

---

## 1. Tạo người dùng: `adduser` và `useradd`

Ubuntu/Debian có hai lệnh tạo người dùng với hành vi khác nhau:

| Lệnh | Đặc điểm | Khi nào dùng |
|---|---|---|
| `adduser` | Tương tác; tự tạo thư mục home, sao chép `/etc/skel`, tạo nhóm cùng tên, hỏi mật khẩu | Tạo thủ công hằng ngày |
| `useradd` | Lệnh cấp thấp; mặc định **không** tạo home, **không** đặt mật khẩu, phải chỉ định tham số | Script, tự động hóa |

### Cách 1: `adduser`

```bash
sudo adduser alice
# Nhập mật khẩu và thông tin GECOS theo hướng dẫn
# Tự tạo /home/alice và nhóm alice
```

### Cách 2: `useradd`

Tạo nhóm bổ sung trước, vì `-G` yêu cầu nhóm phải tồn tại:

```bash
sudo groupadd developers
sudo useradd -m -s /bin/bash -c "Pham Van Giap" -G developers bob
sudo passwd bob
```

Ý nghĩa tham số: `-m` tạo thư mục home, `-s` chỉ định shell, `-c` ghi chú (GECOS), `-G` nhóm bổ sung.

**Điểm kiểm tra:**

```bash
id alice
id bob
ls -ld /home/alice /home/bob
```

---

## 2. Nhóm chính và nhóm bổ sung

Mỗi người dùng có **một nhóm chính** và có thể thuộc **nhiều nhóm bổ sung**.

- Tệp mới tạo sẽ mang GID của **nhóm chính**.
- Nhóm bổ sung chỉ cấp thêm quyền truy cập, không ảnh hưởng đến nhóm sở hữu tệp mới.

```bash
# Xem nhóm của người dùng
id alice
groups alice

# Tạo nhóm
sudo groupadd developers            # (bỏ qua nếu đã tạo ở mục 1)
sudo groupadd -g 2000 qa            # chỉ định GID
sudo groupadd --system myapp        # nhóm hệ thống (GID < 1000)

# Thêm vào nhóm bổ sung
sudo usermod -aG developers alice
sudo gpasswd -a alice qa            # cách thay thế

# Xóa khỏi nhóm
sudo gpasswd -d alice developers

# Đổi nhóm chính (cẩn thận: ảnh hưởng nhóm của tệp mới tạo)
sudo usermod -g qa alice
```

> ⚠️ **Quan trọng:** `usermod -G` **không có `-a`** sẽ ghi đè toàn bộ nhóm bổ sung hiện có. Luôn dùng `-aG` khi chỉ muốn thêm nhóm.

---

## 3. Chính sách mật khẩu và thời hạn tài khoản

```bash
# Buộc đổi mật khẩu sau tối đa 90 ngày
sudo chage -M 90 alice

# Xem thông tin thời hạn
sudo chage -l alice

# Đặt ngày hết hạn tài khoản (sau ngày này không đăng nhập được)
sudo chage -E "$(date -d '+1 year' +%F)" alice
# Hoặc đặt ngày cụ thể (nhớ chọn ngày ở tương lai)
sudo usermod -e 2027-12-31 alice

# Buộc đổi mật khẩu ở lần đăng nhập đầu tiên
sudo chage -d 0 alice
```

**Điểm kiểm tra:** `chage -l alice` hiển thị: lần đổi mật khẩu gần nhất, thời hạn tối thiểu/tối đa, thời gian cảnh báo, thời gian vô hiệu hóa và ngày hết hạn tài khoản.

---

## 4. Khóa mật khẩu và vô hiệu hóa tài khoản

Đây là điểm dễ nhầm:

- `passwd -l` chỉ **khóa xác thực bằng mật khẩu** (thêm `!` trước mật khẩu mã hóa). Người dùng vẫn có thể đăng nhập bằng **khóa SSH**.
- Để thực sự vô hiệu hóa tài khoản, cần đặt **ngày hết hạn** đã qua.

```bash
# Khóa mật khẩu
sudo passwd -l alice
sudo passwd -S alice        # chữ L nghĩa là đã khóa

# Mở khóa mật khẩu
sudo passwd -u alice

# Vô hiệu hóa tài khoản thật sự (hết hạn từ 1970-01-02)
sudo usermod --expiredate 1 alice

# Khôi phục (bỏ ngày hết hạn)
sudo usermod --expiredate -1 alice
# hoặc: sudo usermod --expiredate "" alice
```

**Kết luận:** `passwd -l` chỉ chặn đăng nhập bằng mật khẩu; `usermod --expiredate 1` mới vô hiệu hóa tài khoản.

---

## 5. Cấp quyền sudo

Trên Ubuntu, thành viên nhóm `sudo` có toàn quyền quản trị.

### Cách 1: Thêm vào nhóm `sudo`

```bash
sudo usermod -aG sudo alice
```

### Cách 2: Cấp quyền theo lệnh cụ thể

```bash
sudo visudo -f /etc/sudoers.d/alice
```

Thêm dòng:

```text
alice ALL=(ALL) /usr/bin/systemctl, /usr/bin/apt
```

- Muốn không hỏi mật khẩu, thêm `NOPASSWD:` trước danh sách lệnh: `alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl, /usr/bin/apt`.
- Luôn dùng `visudo`: nó kiểm tra cú pháp trước khi lưu, tránh làm hỏng sudo.

> ⚠️ **Cảnh báo bảo mật:** Cho phép `systemctl` hoặc `apt` gần như tương đương quyền root, vì người dùng có thể thoát ra shell qua pager (ví dụ `systemctl status` rồi gõ `!sh`) hoặc cài/chạy gói tùy ý. Chỉ dùng cách này để học; trong thực tế hãy giới hạn lệnh và tham số chặt hơn.

**Xác minh:**

```bash
su - alice
sudo whoami        # phải in ra: root
```

---

## 6. Xóa người dùng và nhóm

```bash
# Trước khi xóa: kiểm tra tiến trình đang chạy của người dùng
ps -u alice

# Chỉ xóa tài khoản, giữ thư mục home
sudo userdel alice

# Xóa tài khoản và thư mục home
sudo userdel -r alice
# hoặc
sudo deluser --remove-home alice

# Xóa nhóm (nhóm không được là nhóm chính của ai)
sudo groupdel developers
```

**Điểm kiểm tra:** `id alice` báo "no such user"; `ls /home/alice` báo không tồn tại.

---

## 7. Dữ liệu người dùng được lưu ở đâu?

| Tệp | Nội dung |
|---|---|
| `/etc/passwd` | Tên, UID, GID chính, GECOS, home, shell |
| `/etc/shadow` | Mật khẩu đã băm, thông tin thời hạn (chỉ root đọc) |
| `/etc/group` | Danh sách nhóm và thành viên |
| `/etc/gshadow` | Mật khẩu nhóm, quản trị viên nhóm |

```bash
getent passwd alice
getent group developers
```

---

## 8. Bài tập tự kiểm tra

1. Tạo nhóm `devteam` và hai người dùng `u1`, `u2` bằng `useradd`, cả hai có home và shell bash, đều thuộc `devteam`.
2. Thêm `u1` vào nhóm `sudo` mà không làm mất nhóm `devteam`. Xác nhận bằng `id u1`.
3. Đặt mật khẩu của `u2` hết hạn sau 30 ngày và buộc đổi ở lần đăng nhập đầu.
4. Khóa mật khẩu `u2` rồi dùng `passwd -S`. Sau đó vô hiệu hóa hẳn tài khoản và giải thích khác biệt giữa hai thao tác.
5. Cho `u1` quyền chạy `systemctl` qua `/etc/sudoers.d/u1` (dùng `visudo`).

<details>
<summary>Gợi ý đáp án</summary>

```bash
sudo groupadd devteam
sudo useradd -m -s /bin/bash -G devteam u1
sudo useradd -m -s /bin/bash -G devteam u2
sudo usermod -aG sudo u1 && id u1
sudo chage -M 30 -d 0 u2
sudo passwd -l u2 && sudo passwd -S u2
sudo usermod --expiredate 1 u2
sudo visudo -f /etc/sudoers.d/u1    # u1 ALL=(ALL) /usr/bin/systemctl
```
</details>

---

## 9. Dọn dẹp

```bash
sudo userdel -r alice 2>/dev/null
sudo userdel -r bob 2>/dev/null
sudo userdel -r u1 2>/dev/null
sudo userdel -r u2 2>/dev/null
sudo groupdel developers 2>/dev/null
sudo groupdel qa 2>/dev/null
sudo groupdel myapp 2>/dev/null
sudo groupdel devteam 2>/dev/null
sudo rm -f /etc/sudoers.d/alice /etc/sudoers.d/u1
```
