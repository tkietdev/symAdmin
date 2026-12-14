# Bài tập tổng hợp quản trị Linux (Ubuntu)
 
Bộ 5 nhiệm vụ thực hành kết hợp các kiến thức về người dùng, phân quyền, cài đặt phần mềm, systemd và quản lý đĩa.
 
> **Môi trường:** Ubuntu 22.04 / 24.04, chạy trên **máy ảo (VM)**. Nhiệm vụ 5 thao tác trực tiếp trên đĩa nên cần một đĩa ảo phụ `/dev/sdb`. Hãy xác nhận bằng `lsblk` trước khi ghi.
 
| # | Nhiệm vụ | Kiến thức chính |
|---|---|---|
| 1 | Tạo tài khoản nhân viên | `adduser`, `usermod`, nhóm `sudo` |
| 2 | Phân quyền thư mục chia sẻ | SGID, Sticky Bit, nhóm |
| 3 | Cài đặt Nginx | `apt`, `systemctl`, `ss`, `ufw` |
| 4 | Service chạy ứng dụng | systemd, `Restart`, `User=` |
| 5 | Mount ổ đĩa | `fdisk`, `mkfs`, UUID, `fstab`, `nofail` |
 
---
 
## Nhiệm vụ 1: Tạo tài khoản nhân viên
 
### Đề bài
Công ty có hai nhân viên mới. Quản trị viên cần tạo tài khoản cho họ, một người là quản trị, một người là người dùng thông thường.
 
### Yêu cầu
- Tạo hai tài khoản `alice` và `bob`.
- `alice` thuộc nhóm `sudo`; `bob` chỉ là người dùng thông thường (không có `sudo`).
- Cả hai phải có thư mục home và shell hợp lệ.
 
### Mục đích
- Biết tạo người dùng bằng `adduser` (tự tạo home, nhóm cùng tên, shell mặc định).
- Biết cấp quyền quản trị bằng cách thêm vào nhóm `sudo` mà không làm mất các nhóm khác (`-aG`).
- Biết kiểm tra kết quả bằng `id`, `getent`.
 
### Thực hiện
 
```bash
# Tạo người dùng (tương tác: hỏi mật khẩu và thông tin GECOS)
sudo adduser alice
sudo adduser bob
 
# Cấp quyền sudo cho alice (-a rất quan trọng: thêm chứ không ghi đè)
sudo usermod -aG sudo alice
```
 
### Xác minh
 
```bash
id alice                         # phải thấy nhóm sudo
id bob                           # không được có nhóm sudo
ls -ld /home/alice /home/bob     # thư mục home phải tồn tại
getent passwd alice bob          # kiểm tra home và shell (ví dụ /bin/bash)
```
 
### Điểm dễ sai
- `adduser` hỏi mật khẩu và thông tin GECOS. Muốn tạo hàng loạt không tương tác, dùng `useradd` kết hợp `chpasswd`:
  ```bash
  sudo useradd -m -s /bin/bash carol
  echo 'carol:MatKhauTam123' | sudo chpasswd
  ```
- Thiếu `-a` trong `usermod -aG` sẽ xóa người dùng khỏi các nhóm bổ sung khác.
- `useradd` không có `-m` sẽ không tạo thư mục home; không có `-s` có thể nhận shell `/bin/sh`.
 
---
 
## Nhiệm vụ 2: Phân quyền thư mục
 
### Đề bài
Nhóm phát triển `devteam` cần một thư mục dùng chung để cộng tác, nhưng không được để thành viên xóa nhầm tệp của nhau.
 
### Yêu cầu
- Tạo thư mục `/srv/teamshare`.
- Nhóm `devteam` đọc ghi được; người dùng khác **không có quyền** gì.
- Tệp mới tạo trong thư mục tự động thuộc nhóm `devteam`.
- Thành viên nhóm **không thể xóa** tệp của nhau.
 
### Mục đích
- Hiểu SGID trên thư mục: tệp mới kế thừa nhóm của thư mục thay vì nhóm chính của người tạo.
- Hiểu Sticky Bit: chỉ chủ tệp, chủ thư mục hoặc root mới xóa được tệp.
- Biết kết hợp quyền nhóm `770` với hai bit đặc biệt để tạo thư mục chia sẻ an toàn.
 
### Thực hiện
 
```bash
sudo groupadd devteam
sudo usermod -aG devteam alice
sudo usermod -aG devteam bob
 
sudo mkdir -p /srv/teamshare
sudo chown root:devteam /srv/teamshare
sudo chmod 2770 /srv/teamshare    # SGID + rwx cho owner và group
sudo chmod +t /srv/teamshare      # Sticky Bit (có thể gộp: chmod 3770)
```
 
### Xác minh
 
```bash
stat -c '%A %a %U:%G' /srv/teamshare
# Kỳ vọng: drwxrws--T 3770 root:devteam
# (mã 3770 = SGID 2 + Sticky 1; chữ T vì other không có quyền x)
 
# Kiểm tra kế thừa SGID
sudo -u alice touch /srv/teamshare/test.txt
stat -c '%U:%G' /srv/teamshare/test.txt
# Kỳ vọng: alice:devteam (không phải alice:alice)
 
# Kiểm tra cách ly xóa bằng Sticky Bit
sudo -u bob rm /srv/teamshare/test.txt
# Kỳ vọng: rm: cannot remove ...: Operation not permitted
```
 
### Điểm dễ sai
- Quên `chmod +t`: `bob` xóa được tệp của `alice`.
- Quên SGID: nhóm của tệp mới là nhóm chính của người tạo.
- Tệp mới mặc định có quyền `644`, tức nhóm chỉ **đọc**. Muốn thành viên **ghi được** tệp của nhau, cần default ACL:
  ```bash
  sudo setfacl -d -m g:devteam:rwx /srv/teamshare
  ```
- Nhóm mới chỉ có hiệu lực với phiên đăng nhập mới. Dùng `sudo -u alice ...` để kiểm tra, hoặc đăng xuất rồi đăng nhập lại.
 
---
 
## Nhiệm vụ 3: Cài đặt Nginx
 
### Đề bài
Máy chủ cần chạy web server để phục vụ trang web.
 
### Yêu cầu
- Cài đặt Nginx.
- Dịch vụ hoạt động bình thường và tự khởi động cùng hệ thống.
- Cổng 80 đang lắng nghe.
- Trang mặc định truy cập được.
 
### Mục đích
- Biết quy trình cài gói: `apt update` rồi `apt install`.
- Biết bật dịch vụ bằng `systemctl enable --now`.
- Biết kiểm tra theo ba lớp: trạng thái dịch vụ, cổng lắng nghe, phản hồi HTTP.
 
### Thực hiện
 
```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```
 
### Xác minh
 
```bash
systemctl status nginx --no-pager    # Active: active (running)
ss -lntp | grep ':80'                # nginx đang lắng nghe cổng 80
curl -I http://127.0.0.1             # HTTP/1.1 200 OK
```
 
### Điểm dễ sai
- Nếu `curl` từ máy khác thất bại, kiểm tra tường lửa trước:
  ```bash
  sudo ufw status
  sudo ufw allow 'Nginx Full'     # chỉ cần khi ufw đang bật
  ```
- Nếu cổng 80 đã bị dịch vụ khác chiếm (ví dụ Apache), Nginx sẽ không khởi động được. Xem lỗi bằng `journalctl -u nginx -n 30 --no-pager`.
- Lưu ý: `curl` tới `127.0.0.1` chỉ kiểm tra trên chính máy, không chứng minh tường lửa đã cho phép truy cập từ bên ngoài.
 
---
 
## Nhiệm vụ 4: Tạo service chạy ứng dụng
 
### Đề bài
Cần chạy một ứng dụng web nhỏ như một dịch vụ hệ thống, tự phục hồi khi gặp sự cố và không chạy bằng quyền root.
 
### Yêu cầu
- Tạo ứng dụng web đơn giản (ví dụ Python HTTP server) tại `/opt/myapp`.
- Quản lý bằng systemd.
- Tự khởi động lại khi thoát **bất thường**.
- Chạy bằng người dùng **không phải root**.
 
### Mục đích
- Biết viết file unit systemd đúng cấu trúc `[Unit]`, `[Service]`, `[Install]`.
- Hiểu `Restart=on-failure` kết hợp `RestartSec` để tránh khởi động lại điên cuồng.
- Hiểu nguyên tắc đặc quyền tối thiểu với `User=`.
- Nhớ `daemon-reload` sau khi tạo hoặc sửa file unit.
 
### Thực hiện
 
Ứng dụng mẫu:
 
```bash
sudo mkdir -p /opt/myapp
echo '<h1>My App</h1>' | sudo tee /opt/myapp/index.html
sudo chown -R www-data:www-data /opt/myapp
```
 
Tạo `/etc/systemd/system/myapp.service`:
 
```ini
[Unit]
Description=My Python Web App
After=network.target
 
[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 -m http.server 8080
Restart=on-failure
RestartSec=5
 
[Install]
WantedBy=multi-user.target
```
 
Nạp và chạy:
 
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
```
 
### Xác minh
 
```bash
systemctl status myapp --no-pager       # active (running)
curl -I http://127.0.0.1:8080           # 200 OK
journalctl -u myapp -n 20 --no-pager    # không có lỗi
ps -o user,pid,cmd -C python3           # user phải là www-data
 
# Thử khả năng tự phục hồi
sudo kill -KILL $(systemctl show -p MainPID --value myapp)
sleep 7
systemctl status myapp --no-pager       # đã được khởi động lại
```
 
### Điểm dễ sai
- `ExecStart` phải dùng **đường dẫn tuyệt đối** (`/usr/bin/python3`, không phải `python3`) vì systemd không kế thừa `PATH` của shell. Kiểm tra bằng `which python3`.
- Quên `daemon-reload` sau khi sửa file unit.
- `Restart=on-failure` chỉ khởi động lại khi thoát bất thường. Nếu tiến trình thoát với mã 0, hoặc bạn chủ động `systemctl stop`, nó sẽ không tự chạy lại.
- Thư mục `/opt/myapp` phải đọc được bởi `www-data`, nếu không sẽ lỗi `Permission denied`.
 
---
 
## Nhiệm vụ 5: Cấu hình mount ổ đĩa
 
### Đề bài
Máy chủ được gắn thêm một ổ đĩa dữ liệu mới `/dev/sdb`, cần đưa vào sử dụng ổn định, tự mount mỗi lần khởi động.
 
### Yêu cầu
- Tạo phân vùng trên `/dev/sdb`, định dạng ext4.
- Mount vào `/data`.
- Tự động mount khi khởi động bằng `/etc/fstab`.
- Thêm `nofail` để ổ đĩa hỏng hoặc thiếu không làm máy treo lúc khởi động (tránh mất kết nối SSH vào máy).
 
### Mục đích
- Nắm quy trình đầy đủ: phân vùng → tạo filesystem → mount → ghi `fstab`.
- Hiểu vì sao dùng **UUID** thay cho tên thiết bị (`/dev/sdb1` có thể đổi sau khi khởi động lại).
- Hiểu vai trò của `nofail` trong môi trường production.
- Biết kiểm tra `fstab` an toàn trước khi khởi động lại.
 
> ⚠️ **Cảnh báo:** `mkfs` xóa toàn bộ dữ liệu trên phân vùng. Chỉ làm trên đĩa trống của VM, và kiểm tra tên thiết bị bằng `lsblk` trước khi chạy.
 
### Thực hiện
 
```bash
# 0. Xác nhận đúng đĩa
lsblk
 
# 1. Phân vùng (trong fdisk: n -> p -> Enter -> Enter -> Enter -> w)
sudo fdisk /dev/sdb
 
# 2. Định dạng ext4
sudo mkfs.ext4 /dev/sdb1
 
# 3. Tạo điểm mount và lấy UUID
sudo mkdir -p /data
UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "$UUID"
 
# 4. Sao lưu rồi ghi vào fstab (với nofail)
sudo cp /etc/fstab /etc/fstab.bak
echo "UUID=$UUID /data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
 
# 5. Kiểm tra cú pháp và mount thử
sudo findmnt --verify
sudo mount -a
```
 
### Xác minh
 
```bash
findmnt /data                 # xác nhận đã mount
df -h /data                   # thấy dung lượng phân vùng
grep '/data' /etc/fstab       # cấu hình tồn tại, dùng UUID và nofail
sudo mount -a                 # chạy lại, không báo lỗi
```
 
Bước kiểm tra cuối cùng trên VM: `sudo reboot`, đăng nhập lại và chạy `findmnt /data` để chắc chắn ổ tự mount.
 
### Điểm dễ sai
- Dùng `/dev/sdb1` thay vì UUID: tên thiết bị có thể thay đổi sau khi khởi động lại.
- Không có `nofail`: nếu ổ đĩa bị hỏng hoặc bị tháo, hệ thống có thể rơi vào chế độ khẩn cấp và không khởi động được.
- `mount -a` không báo lỗi chưa chắc đã mount thành công, luôn xác nhận bằng `findmnt` hoặc `df -h`.
- Quên `mkfs.ext4` trước khi mount sẽ gặp lỗi `wrong fs type`.
- Phân vùng mới tạo có thể thuộc `root`. Muốn người dùng thường ghi được, cần `chown` hoặc đặt quyền cho `/data`.
 
---
 
## Dọn dẹp sau khi thực hành
 
```bash
# Nhiệm vụ 5
sudo umount /data
sudo sed -i '\|/data|d' /etc/fstab
sudo rmdir /data
 
# Nhiệm vụ 4
sudo systemctl disable --now myapp
sudo rm -f /etc/systemd/system/myapp.service
sudo rm -rf /opt/myapp
sudo systemctl daemon-reload
 
# Nhiệm vụ 3
sudo apt purge -y nginx nginx-common
sudo apt autoremove -y
 
# Nhiệm vụ 2
sudo rm -rf /srv/teamshare
sudo groupdel devteam
 
# Nhiệm vụ 1
sudo userdel -r alice
sudo userdel -r bob
```
 
