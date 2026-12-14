# Module 3. Process Management

**Mức ưu tiên:** Cao

**Mục tiêu học tập:** Sau module này bạn có thể:

- Giải thích process, PID/PPID, cây tiến trình, zombie, orphan.
- Quan sát tài nguyên (CPU, RAM) và tìm process "ngốn" tài nguyên.
- Gửi đúng signal cho process, phân biệt SIGTERM và SIGKILL.
- Quản lý job nền/tiền cảnh và điều chỉnh độ ưu tiên.

> ⚠️ **An toàn:** Không `kill -9` bừa các process hệ thống (`systemd`, `sshd`...). Không chạy `kill -9 -1` hay `pkill` với mẫu quá rộng. Luyện tập trên VM.

---

## 3.1. Khái niệm

### Process là gì?

**Process (tiến trình)** là một chương trình **đang chạy**. Chương trình (file trên đĩa) là thứ tĩnh; process là thực thể động có bộ nhớ, trạng thái, file descriptor đang mở, và định danh riêng.

### Các định danh

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| **PID** | Process ID, số định danh duy nhất của tiến trình |
| **PPID** | Parent PID, PID của tiến trình cha |
| **UID/GID** | User/group sở hữu process |
| **PGID** | Process group ID (nhóm tiến trình, ví dụ một pipeline) |
| **SID** | Session ID |
| **TTY** | Terminal gắn với process (`?` nếu không có) |

### Parent và child process

- Mọi process (trừ PID 1) đều do một process khác tạo ra bằng `fork()` rồi (thường) `exec()`.
- Tạo thành **cây tiến trình**, gốc là **PID 1** (`systemd`).
- Xem cây: `pstree -p`, `ps -ef --forest`.

### Foreground và background

| Loại | Đặc điểm |
|------|----------|
| **Foreground** | Chiếm terminal, nhận input từ bàn phím, Ctrl+C dừng được |
| **Background** | Chạy nền, terminal vẫn dùng được. Khởi chạy bằng `&` |

### Trạng thái process (cột STAT của `ps`)

| Ký hiệu | Trạng thái | Ý nghĩa |
|---------|-----------|---------|
| `R` | Running | Đang chạy hoặc sẵn sàng chạy |
| `S` | Sleeping | Ngủ chờ sự kiện (có thể bị ngắt) |
| `D` | Uninterruptible sleep | Chờ I/O (đĩa/NFS), **không thể kill**. Số lượng lớn báo hiệu vấn đề I/O |
| `T` | Stopped | Bị tạm dừng (Ctrl+Z hoặc SIGSTOP) |
| `Z` | Zombie | Đã kết thúc nhưng cha chưa đọc kết quả |
| `I` | Idle | Kernel thread nhàn rỗi |

Ký hiệu phụ: `s` (session leader), `+` (foreground), `l` (đa luồng), `<` (ưu tiên cao), `N` (ưu tiên thấp).

### Zombie process

- Là process **đã chết** nhưng còn một dòng trong bảng tiến trình, vì **tiến trình cha chưa gọi `wait()`** để lấy exit status.
- Hầu như **không tốn CPU/RAM**, chỉ chiếm một slot PID.
- **Không thể diệt bằng `kill`** (vì nó đã chết). Cách xử lý: làm cho cha gọi `wait()`, gửi `SIGCHLD` cho cha, hoặc **kết thúc tiến trình cha**. Khi đó zombie trở thành orphan và PID 1 sẽ dọn.
- Có quá nhiều zombie thường là lỗi lập trình ở tiến trình cha.

### Orphan process

- Là process **còn đang chạy** nhưng **cha đã chết**.
- Kernel gán cha mới là **PID 1** (hoặc một subreaper), PID 1 sẽ `wait()` khi nó kết thúc.
- Orphan không phải lỗi; daemon thường cố ý tạo ra orphan.

| | Zombie | Orphan |
|---|--------|--------|
| Còn chạy? | Không (đã chết) | Có |
| Cha | Còn sống, chưa wait | Đã chết |
| Diệt bằng kill? | Không | Có |

### Signal

Signal là cơ chế kernel/process gửi **thông báo bất đồng bộ** tới process. Process có thể bắt (handle), bỏ qua, hoặc để hành vi mặc định, **trừ SIGKILL và SIGSTOP không thể bắt hay bỏ qua**.

### Priority (độ ưu tiên)

- **Nice value:** từ **-20** (ưu tiên cao nhất) đến **19** (thấp nhất), mặc định **0**.
- Nice càng **cao**, process càng "nhường" người khác.
- Người dùng thường chỉ được **tăng** nice (giảm ưu tiên) cho process của mình. Muốn giảm nice (tăng ưu tiên) cần **root**.
- Cột `PR` của `top` là priority nội bộ, `NI` là nice value.

---

## 3.2. Các lệnh

| Lệnh | Chức năng |
|------|-----------|
| `ps` | Xem process (ảnh chụp tại một thời điểm) |
| `top` | Theo dõi process thời gian thực |
| `htop` | Theo dõi trực quan, tương tác dễ hơn |
| `pgrep` | Tìm PID theo tên/thuộc tính |
| `kill` | Gửi signal theo PID |
| `pkill` | Gửi signal theo tên |
| `killall` | Gửi signal tới tất cả process cùng tên |
| `nice` | Khởi chạy với nice value chỉ định |
| `renice` | Đổi nice của process đang chạy |
| `jobs` | Xem job nền của shell hiện tại |
| `bg` | Cho job đang dừng chạy nền |
| `fg` | Đưa job về foreground |
| `pstree` | Hiển thị cây tiến trình |
| `lsof` | Liệt kê file mở của process |

### `ps`

```bash
ps                          # chỉ process của terminal hiện tại
ps aux                      # tất cả process (kiểu BSD)
ps -ef                      # tất cả process (kiểu POSIX, có PPID)
ps -ef --forest             # hiển thị dạng cây
ps -p 1234 -o pid,ppid,stat,cmd
ps -u alice                 # process của user alice
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd
ps -eo pid,%mem,cmd --sort=-%mem | head -n 6    # top 5 ngốn RAM
ps -eo pid,%cpu,cmd --sort=-%cpu | head -n 6    # top 5 ngốn CPU
ps -eo stat,pid,ppid,cmd | awk '$1 ~ /^Z/'      # liệt kê zombie
```

Các cột của `ps aux`:

| Cột | Ý nghĩa |
|-----|---------|
| USER | Chủ sở hữu |
| PID | Process ID |
| %CPU, %MEM | Phần trăm CPU, RAM |
| VSZ | Bộ nhớ ảo (KB) |
| RSS | Bộ nhớ vật lý đang dùng (KB) |
| TTY | Terminal |
| STAT | Trạng thái |
| START, TIME | Thời điểm bắt đầu, tổng CPU time |
| COMMAND | Lệnh |

### `top`

```bash
top
top -u alice        # chỉ process của alice
top -p 1234         # theo dõi một PID
top -b -n 1 | head -n 15   # chế độ batch, dùng trong script
```

Phím tắt trong `top`:

| Phím | Tác dụng |
|------|----------|
| `P` | Sắp xếp theo CPU |
| `M` | Sắp xếp theo RAM |
| `T` | Sắp xếp theo thời gian CPU |
| `1` | Hiển thị từng core CPU |
| `k` | Kill (nhập PID, signal) |
| `r` | Renice |
| `u` | Lọc theo user |
| `c` | Hiện/ẩn đường dẫn đầy đủ lệnh |
| `q` | Thoát |

**Đọc phần đầu của `top`:**

```
top - 10:00:00 up 2 days,  load average: 0.50, 0.40, 0.30
Tasks: 150 total, 1 running, 148 sleeping, 0 stopped, 1 zombie
%Cpu(s): 5.0 us, 2.0 sy, 0.0 ni, 92.0 id, 1.0 wa, 0.0 hi, 0.0 si
MiB Mem : 4000 total, 500 free, 1500 used, 2000 buff/cache
MiB Swap: 2000 total, 2000 free, 0 used. 2200 avail Mem
```

| Trường | Ý nghĩa |
|--------|---------|
| load average | Tải trung bình 1/5/15 phút. So sánh với **số core CPU** (`nproc`): load > số core = quá tải |
| `us` / `sy` | CPU dành cho user space / kernel |
| `id` | CPU nhàn rỗi |
| `wa` | Chờ I/O (cao = nghẽn đĩa) |
| `avail Mem` | RAM thực sự còn dùng được (đừng chỉ nhìn `free`) |

### `htop`

```bash
sudo apt install htop      # Debian/Ubuntu
sudo dnf install htop      # RHEL-family (cần EPEL)
htop
```

Phím hữu ích: `F5` (cây), `F6` (sắp xếp), `F9` (kill), `F7/F8` (nice), `F4` (lọc), `/` (tìm), `Space` (đánh dấu nhiều process).

### `pgrep`, `pkill`, `killall`

```bash
pgrep sshd                  # PID của sshd
pgrep -a sshd               # kèm câu lệnh đầy đủ
pgrep -u alice              # PID các process của alice
pgrep -f "app.py"           # khớp toàn bộ dòng lệnh

pkill -15 myprocess         # gửi SIGTERM theo tên
pkill -u alice              # kill mọi process của alice (cẩn thận!)
killall -HUP nginx          # gửi SIGHUP cho mọi process tên nginx
```

> ⚠️ Kiểm tra trước bằng `pgrep -a <mẫu>` để chắc chắn `pkill` sẽ trúng đúng đối tượng.

### `kill`

```bash
kill 1234                   # gửi SIGTERM (mặc định)
kill -15 1234               # như trên
kill -SIGTERM 1234
kill -9 1234                # SIGKILL
kill -HUP 1234
kill -STOP 1234             # tạm dừng
kill -CONT 1234             # tiếp tục
kill -l                     # liệt kê mọi signal
kill -0 1234                # không gửi gì, chỉ kiểm tra process có tồn tại và có quyền gửi
```

### `nice` / `renice`

```bash
nice -n 10 ./heavy_job.sh           # chạy với nice 10 (ưu tiên thấp)
sudo nice -n -5 ./important.sh      # nice âm cần root
renice -n 5 -p 1234                 # đổi nice của PID 1234
sudo renice -n -5 -p 1234
renice -n 10 -u alice               # đổi cho mọi process của alice
```

### Điều khiển job trong shell

```bash
sleep 300 &                 # chạy nền
jobs                        # xem danh sách [1]+ Running ...
jobs -l                     # kèm PID
fg %1                       # đưa job 1 ra foreground
# Ctrl+Z                    # tạm dừng job đang ở foreground (SIGTSTP)
bg %1                       # cho job đã dừng chạy tiếp ở nền
kill %1                     # kill job số 1
```

Để job **không chết khi đóng terminal** (SIGHUP):

```bash
nohup ./script.sh > out.log 2>&1 &
./script.sh & disown        # tách job khỏi shell
```

> Với dịch vụ chạy lâu dài, nên dùng **systemd service** (xem Module 2) thay vì `nohup`.

### Quan sát qua `/proc`

```bash
ls /proc/1234/
cat /proc/1234/status       # trạng thái, PPID, bộ nhớ
cat /proc/1234/cmdline | tr '\0' ' '
ls -l /proc/1234/exe        # đường dẫn file thực thi
ls -l /proc/1234/fd         # các file đang mở
cat /proc/1234/limits
```

---

## 3.3. Signals

### Bảng signal quan trọng

Số hiệu dưới đây là của kiến trúc **x86/x86-64**; một số số khác nhau trên ARM, MIPS... Dùng **tên** signal để chắc chắn.

| Signal | Số | Mặc định | Ý nghĩa / cách dùng |
|--------|----|----------|---------------------|
| `SIGHUP` | 1 | Kết thúc | Terminal bị đóng; nhiều daemon dùng để **nạp lại cấu hình** |
| `SIGINT` | 2 | Kết thúc | **Ctrl+C**, ngắt từ bàn phím |
| `SIGQUIT` | 3 | Kết thúc + core dump | **Ctrl+\\** |
| `SIGKILL` | 9 | Kết thúc | **Buộc kết thúc**, không thể bắt/bỏ qua, process không kịp dọn dẹp |
| `SIGUSR1` | 10 | Kết thúc | Do ứng dụng tự định nghĩa |
| `SIGSEGV` | 11 | Kết thúc + core | Truy cập bộ nhớ sai |
| `SIGUSR2` | 12 | Kết thúc | Do ứng dụng tự định nghĩa |
| `SIGTERM` | 15 | Kết thúc | **Yêu cầu kết thúc lịch sự**, cho phép dọn dẹp. Mặc định của `kill` |
| `SIGCHLD` | 17 | Bỏ qua | Process con đã đổi trạng thái |
| `SIGCONT` | 18 | Tiếp tục | **Tiếp tục** process đang dừng |
| `SIGSTOP` | 19 | Dừng | **Tạm dừng**, không thể bắt/bỏ qua |
| `SIGTSTP` | 20 | Dừng | **Ctrl+Z**, tạm dừng từ terminal (có thể bắt) |

### SIGTERM vs SIGKILL

| | SIGTERM (15) | SIGKILL (9) |
|---|--------------|-------------|
| Bản chất | Lời **yêu cầu** | Lệnh **cưỡng chế** từ kernel |
| Process có bắt được không? | Có | Không |
| Dọn dẹp (đóng file, xóa tmp, flush) | Có thể | **Không** |
| Rủi ro | Thấp | Có thể mất dữ liệu, để lại file khóa/tmp |
| Khi nào dùng | **Luôn thử trước** | Khi SIGTERM không hiệu quả sau một thời gian chờ |

**Quy trình kill đúng chuẩn:**

1. `kill <PID>` (SIGTERM).
2. Đợi vài giây, kiểm tra `ps -p <PID>`.
3. Nếu còn: `kill -9 <PID>`.
4. Nếu **vẫn còn** (trạng thái `D`): tiến trình đang kẹt I/O, cần giải quyết thiết bị/mount gây kẹt, hoặc reboot.

---

## 3.4. Bài tập thực hành (Lab)

### Lab 1: Tìm PID của SSH

```bash
pgrep -a sshd
ps -ef | grep [s]shd            # [s] để loại dòng grep
systemctl show -p MainPID --value ssh
ps -o pid,ppid,user,cmd -p $(pgrep -o sshd)
```

**Kết quả mong đợi:** Thấy tiến trình `sshd` gốc (PPID = 1) và các tiến trình `sshd` con cho từng phiên. Hiểu mối quan hệ cha-con.

### Lab 2: Theo dõi CPU và RAM

```bash
uptime
nproc
top               # nhấn P rồi M để sắp xếp, nhấn q để thoát
free -h
vmstat 1 5
```

Tạo tải CPU thử nghiệm rồi quan sát:

```bash
yes > /dev/null &       # đốt một core CPU
top                     # thấy 'yes' ~100% CPU
kill %1
```

**Kết quả mong đợi:** Đọc được load average, `us/sy/id/wa`, và nhận ra `yes` chiếm CPU.

### Lab 3: Chạy process nền

```bash
sleep 600 &
jobs -l
ps -o pid,ppid,stat,cmd -p $!      # $! là PID của job nền gần nhất
sleep 700                          # chạy foreground
# nhấn Ctrl+Z
jobs
bg %2
jobs
```

**Kết quả mong đợi:** Phân biệt được foreground/background, thấy trạng thái chuyển `Stopped` → `Running`.

### Lab 4: Tạm dừng và tiếp tục process

```bash
sleep 1000 &
PID=$!
ps -o pid,stat,cmd -p $PID         # S (sleeping)
kill -STOP $PID
ps -o pid,stat,cmd -p $PID         # T (stopped)
kill -CONT $PID
ps -o pid,stat,cmd -p $PID         # S trở lại
```

**Kết quả mong đợi:** STAT đổi `S` → `T` → `S`.

### Lab 5: Kết thúc process bằng SIGTERM

```bash
sleep 1000 &
PID=$!
kill -15 $PID
sleep 1
ps -p $PID || echo "Process đã kết thúc"
```

**Kết quả mong đợi:** Process kết thúc, shell báo `Terminated`.

### Lab 6: So sánh SIGTERM và SIGKILL

Tạo script **bỏ qua** SIGTERM:

```bash
cat > /tmp/stubborn.sh <<'EOF'
#!/bin/bash
trap 'echo "Nhận SIGTERM nhưng bỏ qua"' TERM
echo "PID: $$"
while true; do sleep 1; done
EOF
chmod +x /tmp/stubborn.sh
/tmp/stubborn.sh &
PID=$!
kill -15 $PID ; sleep 2 ; ps -p $PID      # vẫn còn sống
kill -9 $PID  ; sleep 1 ; ps -p $PID      # đã chết
```

**Kết quả mong đợi:** Thấy SIGTERM có thể bị bắt (script in thông báo, không chết), còn SIGKILL thì không thể chặn.

### Lab 7: Tìm process chiếm nhiều RAM nhất

```bash
ps -eo pid,user,%mem,rss,cmd --sort=-%mem | head -n 6
top -o %MEM
```

**Kết quả mong đợi:** Liệt kê top 5 process ngốn RAM, hiểu cột RSS (KB RAM vật lý).

### Lab bổ sung: Quan sát zombie và orphan

**Zombie** (cha ngủ, không `wait()` con):

```bash
python3 - <<'EOF' &
import os, time
pid = os.fork()
if pid == 0:
    os._exit(0)          # con thoát ngay
time.sleep(300)          # cha không wait()
EOF
sleep 1
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
```

Con xuất hiện trạng thái `Z <defunct>`. Diệt cha để dọn: `kill %1`, rồi kiểm tra lại.

**Orphan:**

```bash
bash -c 'sleep 500 & echo "con: $!"; exit' 
ps -o pid,ppid,cmd -C sleep         # PPID = 1 (hoặc systemd --user)
```

**Renice:**

```bash
nice -n 10 sleep 800 &
ps -o pid,ni,cmd -p $!
renice -n 15 -p $!
sudo renice -n 0 -p $!              # tăng ưu tiên cần root
```

---

## 3.5. Xử lý sự cố nhanh

| Tình huống | Cách xử lý |
|-----------|-----------|
| Máy chậm, load cao | `uptime`, `top` (xem `us/sy/wa`), `ps -eo ... --sort=-%cpu` |
| CPU thấp nhưng máy vẫn chậm | Kiểm tra `wa` cao (I/O): `iostat`, `iotop`; hoặc cạn RAM: `free -h`, `vmstat` |
| Process không chết với SIGTERM | Chờ, thử `kill -9` |
| Process không chết với cả SIGKILL | Trạng thái `D` (kẹt I/O) hoặc zombie. Kiểm tra `ps -o stat` |
| Nhiều zombie | Tìm cha bằng PPID, xem lỗi ứng dụng cha, restart cha |
| Process bị kill bất ngờ | Có thể do **OOM killer**: `journalctl -k \| grep -i "out of memory"` hoặc `dmesg -T \| grep -i oom` |
| Không biết process nào mở cổng | `ss -tlnp` hoặc `sudo lsof -i :80` |
| Không biết process nào giữ file | `sudo lsof /path/to/file` hoặc `fuser -v /path` |

---

## 3.6. Checklist tự đánh giá

- [ ] Giải thích PID, PPID, cây tiến trình, vai trò PID 1.
- [ ] Phân biệt zombie và orphan, và cách xử lý từng loại.
- [ ] Đọc được cột STAT của `ps` (R, S, D, T, Z).
- [ ] Dùng `ps aux --sort` để tìm tiến trình ngốn CPU/RAM.
- [ ] Đọc được load average và so với số core.
- [ ] Gửi được SIGTERM, SIGKILL, SIGHUP, SIGSTOP, SIGCONT.
- [ ] Giải thích vì sao thử SIGTERM trước SIGKILL.
- [ ] Biết `nice` âm cần root, và nice cao = ưu tiên thấp.
- [ ] Dùng được `&`, `jobs`, `fg`, `bg`, `Ctrl+Z`, `nohup`.

---

## 3.7. Lưu ý quan trọng

1. **Thử SIGTERM trước, SIGKILL sau cùng.** SIGKILL không cho process dọn dẹp, có thể gây hỏng dữ liệu.
2. **Kiểm tra bằng `pgrep -a`** trước khi dùng `pkill`/`killall` để tránh kill nhầm.
3. **Không kill process hệ thống quan trọng** (PID 1, `sshd` chính, `journald`) khi đang quản trị từ xa.
4. Zombie **không thể kill**; hãy xử lý tiến trình cha.
5. Process trạng thái **D** không thể bị kill, hãy tìm nguyên nhân I/O.
6. `SIGHUP` được dùng để reload cấu hình ở nhiều daemon, nhưng **không phải tất cả**. Hãy đọc tài liệu của service trước khi gửi.
7. Dịch vụ chạy lâu dài nên quản lý bằng **systemd**, không dùng `nohup`/`&`.

---

## Tài liệu tham khảo

- `man ps`, `man top`, `man kill`, `man signal` (mục 7), `man nice`, `man proc`
- `man 7 signal` liệt kê đầy đủ số hiệu signal theo kiến trúc
