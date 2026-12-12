# 📚 Bộ tài liệu Bash cho Linux — Từ cơ bản đến Sysadmin

Bộ tài liệu gồm **2 phần** được biên soạn công phu, dành cho người học Bash từ con số 0 đến khi có thể vận hành server Linux an toàn. Mỗi lệnh đều có ví dụ chạy được ngay, các thao tác rủi ro được đánh dấu ⚠️ rõ ràng.

> **Đặc điểm nổi bật:**
> - ✅ Đối chiếu **Debian/Ubuntu ↔ RHEL/CentOS/Rocky/Alma** xuyên suốt
> - ✅ Hệ thống cảnh báo an toàn chi tiết, có bảng tổng hợp
> - ✅ Quy trình xử lý sự cố thực chiến, không chỉ liệt kê lệnh
> - ✅ Lộ trình luyện tập từng bước trên máy ảo
> - ✅ Viết bằng tiếng Việt, dễ hiểu, có ví dụ cụ thể

---

## 📖 Giới thiệu hai phần

### Phần 1 — `Huong-dan-cac-lenh-Bash-thong-dung.md`

**Dành cho:** Người mới bắt đầu đến trung cấp, developer cần dùng terminal hằng ngày.

**Nội dung:** 9 chương đi từ lệnh cơ bản đến scripting.

| Chương | Nội dung chính |
|--------|----------------|
| 1. Lệnh cơ bản | `ls`, `cd`, `pwd`, `echo`, `cat`, `cp`, `mv`, `rm`, `touch`, `mkdir`, `find`, `man`, `alias` |
| 2. Pipe và Redirection | 3 luồng chuẩn, `>`, `>>`, `2>`, `\|`, `tee`, `xargs`, `&&`, `\|\|`, biến môi trường, `history` |
| 3. Xử lý văn bản | `grep`, `awk`, `sed`, `cut`, `sort`, `head`, `tail`, `wc`, `uniq`, `tr`, `diff` |
| 4. Giám sát hệ thống | `ps`, `top`, `df`, `du`, `free`, `uptime`, `kill` |
| 5. Mạng | `ping`, `curl`, `wget`, `ssh`, `scp`, `rsync` |
| 6. Nén và giải nén | `zip`, `unzip`, `tar` (kèm bài tập thực hành) |
| 7. Phân quyền file | `chmod`, `chown`, `chgrp`, hiểu `rwx` và dạng số |
| 8. Scripting | Biến, toán tử, `if`, `case`, vòng lặp, hàm, mảng, `trap`, cron, `set -euo pipefail` |
| 9. Tổng hợp cảnh báo | Bảng 15+ lệnh nguy hiểm và cách phòng tránh |

**Bạn sẽ học được gì sau Phần 1:**
- Thành thạo các lệnh terminal dùng hằng ngày
- Viết được script Bash từ đơn giản đến có xử lý lỗi
- Hiểu cách pipe và redirection hoạt động
- Biết các bẫy nguy hiểm cần tránh (`rm -rf`, `>`, `sed -i`...)

👉 **Bắt đầu với Phần 1 nếu bạn chưa quen terminal Linux.**

---

### Phần 2 — `Bash-cho-Sysadmin-Phan-2.md`

**Dành cho:** Sysadmin tập sự đến trung cấp, developer muốn tự quản trị VPS, sinh viên học quản trị hệ thống.

**Nội dung:** 12 chương, chia 2 nhóm ưu tiên rõ ràng.

**🔥 Nhóm ưu tiên cao (dùng gần như mỗi ngày):**

| Chương | Nội dung chính |
|--------|----------------|
| 1. Quản lý dịch vụ và log | `systemctl`, `journalctl`, `dmesg`, `/var/log`, `logrotate` |
| 2. Quản lý người dùng và nhóm | `useradd`, `usermod`, `userdel`, `passwd`, `chage`, `visudo`, `/etc/sudoers` |
| 3. Quản lý gói phần mềm | `apt`, `dpkg`, `dnf`, `rpm` + **bảng đối chiếu** Debian ↔ RHEL |
| 4. Mạng chi tiết | `ip`, `ss`, `dig`, `traceroute`, `mtr`, `tcpdump`, `nmap` + quy trình gỡ lỗi 7 bước |
| 5. Firewall | `ufw`, `firewalld`, `iptables`, `nftables` + mẹo an toàn khi chỉnh từ xa |

**⚙️ Nhóm ưu tiên trung bình:**

| Chương | Nội dung chính |
|--------|----------------|
| 6. Ổ đĩa và lưu trữ | `lsblk`, `df`, `du`, `fdisk`, `parted`, `mkfs`, `mount`, `/etc/fstab`, **LVM**, swap |
| 7. Quản lý tiến trình nâng cao | `htop`, `jobs`, `nohup`, `tmux`/`screen`, `nice`, `lsof`, `strace`, `vmstat`, `iostat`, `sar` |
| 8. Bảo mật SSH và hệ thống | `ssh-keygen`, `sshd_config`, `fail2ban`, ACL, SUID/SGID/sticky, `umask`, SELinux, AppArmor |
| 9. Thông tin hệ thống | `uname`, `hostnamectl`, `timedatectl`, `lscpu`, `dmidecode` |
| 10. Lập lịch hiện đại | So sánh cron ↔ systemd timer ↔ at, cú pháp `OnCalendar`, `systemd-analyze calendar` |
| 11. Xử lý sự cố nhanh | 4 kịch bản: server chậm, dịch vụ không chạy, đĩa đầy, không SSH được |
| 12. Tổng hợp cảnh báo | Bảng 25+ thao tác nguy hiểm + 9 thói quen sysadmin cẩn thận |

**Bạn sẽ học được gì sau Phần 2:**
- Quản trị server Linux từ A đến Z (service, user, package, network, firewall, disk)
- Áp dụng thay đổi an toàn trên production (backup, kiểm tra cú pháp, đường lui)
- Gỡ lỗi hệ thống theo quy trình thay vì đoán mò
- Cấu hình bảo mật nhiều lớp (SSH key, fail2ban, SELinux/AppArmor, ACL)
- Lên lịch tác vụ bằng systemd timer (hiện đại hơn cron)

👉 **Chuyển sang Phần 2 khi bạn đã quen terminal và muốn quản trị server thực sự.**

---

## 🗺️ Lộ trình học đề xuất
