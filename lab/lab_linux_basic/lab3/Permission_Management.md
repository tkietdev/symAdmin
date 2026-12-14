# Lab 03: Quản lý quyền hạn: từ lệnh cơ bản đến chia sẻ nhóm an toàn

**Mục tiêu:** Xây dựng thư mục chia sẻ `/srv/teamshare` sao cho:

- Thành viên nhóm `devteam` đọc/ghi được tệp của nhau.
- Thành viên **không thể xóa** tệp của nhau.
- Người ngoài nhóm (ví dụ `carol`) chỉ **đọc** được một tệp cụ thể thông qua ACL.
- Hiểu tác dụng và rủi ro của SUID, SGID, Sticky Bit.

> **Môi trường:** Ubuntu 22.04 / 24.04, chạy trên VM. Cần gói `acl` (`sudo apt install acl`).

## 0. Chuẩn bị

```bash
sudo groupadd devteam
sudo useradd -m -s /bin/bash -G devteam alice
sudo useradd -m -s /bin/bash -G devteam bob
sudo useradd -m -s /bin/bash carol          # carol KHÔNG thuộc devteam
```

---

## 1. Thư mục chia sẻ nhóm: SGID + Sticky Bit

**Kịch bản:** Tệp tạo trong thư mục tự thuộc nhóm `devteam` (không phải nhóm chính của người tạo), và thành viên không xóa được tệp của nhau.

```bash
sudo mkdir -p /srv/teamshare
sudo chown root:devteam /srv/teamshare

# 2 = SGID, 770 = rwx cho owner và group, other không có quyền
sudo chmod 2770 /srv/teamshare

# Thêm Sticky Bit (có thể gộp: chmod 3770)
sudo chmod +t /srv/teamshare

stat -c '%A %a %U:%G %n' /srv/teamshare
# Mong đợi: drwxrws--T 3770 root:devteam /srv/teamshare
```

Giải thích:

- `s` ở vị trí quyền nhóm: SGID đã bật, tệp mới kế thừa nhóm `devteam`.
- `T` ở vị trí quyền other: Sticky Bit đã bật nhưng other không có quyền `x` (nếu có `x` sẽ hiển thị `t` thường).
- Sticky Bit: chỉ **chủ tệp, chủ thư mục hoặc root** mới xóa/đổi tên được tệp trong thư mục.

**Xác minh kế thừa nhóm:**

```bash
sudo -u bob touch /srv/teamshare/bob-file.txt
stat -c '%U:%G %A' /srv/teamshare/bob-file.txt
# Mong đợi: bob:devteam -rw-r--r--
```

### Làm cho thành viên ghi được tệp của nhau

Lưu ý kết quả trên: tệp có quyền `644`, nghĩa là **nhóm chỉ đọc**. Với `umask 022` mặc định, `alice` đọc được nhưng **không ghi** được tệp của `bob`. Có hai cách khắc phục:

**Cách A: default ACL (khuyến nghị, áp dụng cho mọi tệp mới trong thư mục)**

```bash
sudo setfacl -d -m g:devteam:rwx /srv/teamshare
sudo getfacl /srv/teamshare        # có dòng default:group:devteam:rwx

sudo -u bob touch /srv/teamshare/bob2.txt
sudo -u alice bash -c 'echo hi >> /srv/teamshare/bob2.txt'   # thành công
```

**Cách B: umask 002** cho các thành viên (đặt trong `~/.profile` hoặc `/etc/login.defs`). Cách này phụ thuộc cấu hình từng người nên kém chắc chắn hơn.

**Kiểm tra cách ly xóa:**

```bash
sudo -u alice touch /srv/teamshare/alice-file.txt
sudo -u bob rm /srv/teamshare/alice-file.txt
# Mong đợi: rm: cannot remove ...: Operation not permitted
```

> Nếu bỏ Sticky Bit (`sudo chmod -t /srv/teamshare`), lệnh `rm` trên sẽ thành công vì `bob` có quyền ghi thư mục. Hãy thử để thấy sự khác biệt, rồi bật lại.

---

## 2. ACL: ngoại lệ cho người ngoài nhóm

**Kịch bản:** `carol` không thuộc `devteam` nhưng cần **đọc** `/srv/teamshare/roadmap.txt`.

```bash
sudo -u bob bash -c 'echo "Q3 roadmap" > /srv/teamshare/roadmap.txt'

# Cấp quyền đọc cho carol trên tệp
sudo setfacl -m u:carol:r /srv/teamshare/roadmap.txt

# carol còn cần quyền đi qua (x) thư mục chứa tệp
sudo setfacl -m u:carol:x /srv/teamshare

getfacl /srv/teamshare/roadmap.txt     # có dòng user:carol:r--
ls -l /srv/teamshare/roadmap.txt        # có dấu + sau quyền
```

> ⚠️ **Lỗi hay gặp:** Thư mục `/srv/teamshare` có `other` = `---`. Nếu chỉ cấp ACL trên tệp, `carol` vẫn bị `Permission denied` vì không đi qua được thư mục. Phải cấp thêm quyền `x` trên thư mục như trên (không cấp `r` để carol không liệt kê được các tệp khác).

**Xác minh:**

```bash
sudo -u carol cat /srv/teamshare/roadmap.txt                    # thành công
sudo -u carol bash -c 'echo x >> /srv/teamshare/roadmap.txt'    # Permission denied
sudo -u carol ls /srv/teamshare                                 # Permission denied (không có r)
```

### Mask của ACL

`getfacl` có dòng `mask::`: đây là **quyền tối đa thực tế** của mọi mục được đặt tên (người dùng/nhóm) và nhóm sở hữu. Nếu quyền của carol "không có hiệu lực", kiểm tra mask:

```bash
sudo setfacl -m m::rwx /srv/teamshare/roadmap.txt
```

Lưu ý: chạy `chmod g=...` trên tệp có ACL sẽ **thay đổi mask**, nên có thể vô tình thu hẹp quyền của các mục ACL.

**Xóa ACL:**

```bash
sudo setfacl -x u:carol /srv/teamshare/roadmap.txt    # xóa một mục
sudo setfacl -b /srv/teamshare/roadmap.txt            # xóa toàn bộ ACL
```

---

## 3. SUID

SUID cho phép người dùng thường, khi chạy tệp nhị phân, mang **UID hiệu lực của chủ tệp** (thường là root). Ví dụ: `passwd` cần ghi vào `/etc/shadow`.

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x  (s ở vị trí x của owner)
```

### Demo quan sát tác dụng

Dùng bản sao của `id`, vì `id` in ra `euid` khi khác `uid`:

```bash
sudo cp /usr/bin/id /usr/local/bin/suid-demo
sudo -u bob /usr/local/bin/suid-demo
# uid=1001(bob) gid=... groups=...          (chưa có SUID)

sudo chmod u+s /usr/local/bin/suid-demo
ls -l /usr/local/bin/suid-demo               # -rwsr-xr-x
sudo -u bob /usr/local/bin/suid-demo
# uid=1001(bob) gid=... euid=0(root) ...    (đã có euid=root)
```

### Cảnh báo bảo mật

- **Không bao giờ** để tệp SUID-root cho phép người khác ghi (ví dụ `chmod 4777`): ai cũng có thể sửa nội dung rồi chạy để lấy quyền root.
- Thiết lập đúng: `chmod 4755` (chỉ root ghi).
- SUID **không có hiệu lực trên script** (shebang): Linux bỏ qua vì lý do bảo mật. Cần logic tương tự thì dùng chương trình biên dịch hoặc `sudo`.

### Kiểm kê SUID trên hệ thống

```bash
sudo find / -xdev -perm -4000 -type f 2>/dev/null
```

Hệ thống tệp có thể được mount với tùy chọn `nosuid` để vô hiệu hóa SUID trên đó (hữu ích cho `/home`, `/tmp`, ổ USB).

---

## 4. SGID

- **Trên thư mục:** tệp mới kế thừa nhóm của thư mục (đã dùng ở mục 1).
- **Trên tệp thực thi:** tiến trình chạy với **GID hiệu lực của nhóm sở hữu tệp**. Ví dụ: một số chương trình mail dùng SGID để ghi vào hàng đợi thư thuộc nhóm `mail`.

```bash
sudo chmod g+s /usr/local/bin/suid-demo
ls -l /usr/local/bin/suid-demo
# -rwsr-sr-x   (vì u+s đã đặt từ mục 3; nếu chỉ có g+s sẽ là -rwxr-sr-x)
```

---

## 5. Sticky Bit: không chỉ cho `/tmp`

```bash
ls -ld /tmp
# drwxrwxrwt  (t ở vị trí other)
```

Ai cũng tạo được tệp trong `/tmp`, nhưng chỉ xóa được tệp của chính mình. Trong `/srv/teamshare`, nếu không có Sticky Bit thì `bob` xóa được tệp của `alice` (vì có quyền ghi thư mục). Khi có Sticky Bit, thao tác xóa/đổi tên bị giới hạn ở **chủ tệp, chủ thư mục hoặc root**.

---

## 6. Bài tập tự kiểm tra

1. Tạo `/srv/projects` thuộc `root:devteam` sao cho tệp mới luôn thuộc `devteam` và thành viên **ghi được** tệp của nhau nhưng **không xóa được**. Chứng minh bằng ba lệnh kiểm tra.
2. Cho `carol` quyền **đọc và ghi** một tệp cụ thể mà không thêm vào nhóm. Sau đó thu hồi.
3. Tìm toàn bộ tệp SUID trên máy và chọn ra ba tệp, giải thích vì sao chúng cần SUID.
4. Giải thích vì sao `chmod 4755 script.sh` không cho script chạy với quyền root.

---

## 7. Dọn dẹp

```bash
sudo rm -rf /srv/teamshare /srv/projects
sudo rm -f /usr/local/bin/suid-demo
sudo userdel -r alice; sudo userdel -r bob; sudo userdel -r carol
sudo groupdel devteam
```
