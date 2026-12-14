# Lab 04: Quản lý tiến trình: từ thao tác cơ bản đến chẩn đoán sự cố

**Mục tiêu:** Xây dựng quy trình hoàn chỉnh để chẩn đoán và xử lý tiến trình bất thường; hiểu bản chất các tín hiệu (đặc biệt SIGTERM và SIGKILL), cơ chế job control của shell, và cách dùng `nice`/`renice`.

> **Môi trường:** Ubuntu 22.04 / 24.04. Các bài thực hành chỉ dùng tiến trình thử nghiệm (`sleep`, `ping`, `yes`), an toàn trên cả máy thật lẫn VM.

---

## 1. Xem tiến trình

```bash
# Tiến trình của một người dùng
ps -u root u

# Thông tin đầy đủ của một PID (bao gồm dòng lệnh và tham số)
ps -p <PID> -o pid,ppid,user,%cpu,%mem,ni,stat,args

# Cây tiến trình (ai khởi chạy ai)
pstree -p <PID>

# Tìm theo tên, in kèm dòng lệnh đầy đủ
pgrep -af "tên_tiến_trình"
```

**Điểm chính:**

- `ps aux | grep xyz` thường khớp luôn cả lệnh `grep` của chính nó. `pgrep -af` chính xác hơn.
- Trong `top`, nhấn **`c`** để bật/tắt hiển thị dòng lệnh đầy đủ. Đây là mẹo quan trọng: nhiều script bất thường chỉ hiện là `bash` ở cột COMMAND mặc định, bấm `c` mới thấy đường dẫn thật.

### Ý nghĩa cột STAT

| Mã | Ý nghĩa |
|---|---|
| `R` | Đang chạy hoặc sẵn sàng chạy |
| `S` | Ngủ, có thể bị đánh thức (interruptible) |
| `D` | Ngủ không thể ngắt (thường chờ I/O) |
| `T` | Bị dừng (Ctrl+Z hoặc SIGSTOP) |
| `Z` | Zombie (đã kết thúc, chờ tiến trình cha thu dọn) |

---

## 2. Job control: mô hình foreground/background

Job control của shell dựa trên khái niệm **nhóm tiến trình (process group)**.

- **Foreground:** nhóm tiến trình của nó là nhóm điều khiển terminal, nhận được tín hiệu bàn phím (Ctrl+C gửi SIGINT).
- **Background:** không phải nhóm điều khiển terminal, không nhận tín hiệu bàn phím. Nếu cố đọc từ terminal, kernel gửi SIGTTIN và tạm dừng nó.
- **Ctrl+Z** gửi SIGTSTP: tạm dừng tiến trình foreground và trả quyền điều khiển cho shell. Khác với Ctrl+C (SIGINT, yêu cầu chấm dứt).

```bash
sleep 300 &            # chạy nền ngay từ đầu
jobs                   # liệt kê công việc: [1]+ Running ...
fg %1                  # đưa công việc 1 lên foreground (gõ %1 cũng tương đương)
```

Thao tác thực tế: chạy foreground, tạm dừng, rồi chuyển nền:

```bash
ping localhost
# Nhấn Ctrl+Z  -> [1]+ Stopped
bg %1                  # tiếp tục chạy nền
jobs -l                # xem số hiệu công việc kèm PID
kill %1                # kết thúc theo số hiệu công việc
```

> Lưu ý: tiến trình nền vẫn in ra terminal. Dùng `ping -c 100 localhost > /dev/null &` nếu muốn yên tĩnh.

---

## 3. Tín hiệu: vì sao ưu tiên SIGTERM hơn SIGKILL

| Tín hiệu | Số (x86 Linux) | Bắt/bỏ qua được? | Hành vi |
|---|---|---|---|
| SIGTERM | 15 | Có | Yêu cầu kết thúc nhẹ nhàng; tiến trình có thể dọn dẹp (đóng tệp, nhả khóa) |
| SIGKILL | 9 | Không | Kernel kết thúc ngay, tiến trình không kịp dọn dẹp |
| SIGINT | 2 | Có | Giống Ctrl+C |
| SIGHUP | 1 | Có | Thường dùng để nạp lại cấu hình daemon |
| SIGSTOP | 19 | Không | Tạm dừng tiến trình |
| SIGCONT | 18 | Có | Tiếp tục tiến trình bị dừng |

> Số hiệu tín hiệu có thể khác theo kiến trúc CPU. Nên dùng **tên**: `kill -TERM`, `kill -KILL`, `kill -STOP`, `kill -CONT`. Xem danh sách bằng `kill -l`.

**Nguyên tắc thực tế:**

1. Gửi SIGTERM trước, chờ vài giây.
2. Chỉ dùng SIGKILL khi tiến trình đang chạy nhưng **không phản hồi SIGTERM**. Sau SIGKILL, tiến trình không giải phóng được tài nguyên (khóa tệp, tệp tạm, kết nối), có thể để lại trạng thái dở dang.

**Những trường hợp SIGKILL không giải quyết được:**

- **Zombie (`Z`):** tiến trình đã chết rồi, chỉ còn mục trong bảng tiến trình. Không thể "kill" zombie; cần xử lý **tiến trình cha** (cha phải gọi `wait()`; có thể thử `kill -CHLD <PPID>`, hoặc kết thúc cha để `init` thu dọn).
- **Trạng thái `D`:** đang chờ I/O trong kernel, tín hiệu chỉ có hiệu lực khi hết chờ. Cần xử lý nguyên nhân gốc (ổ đĩa, NFS...).

**Xác minh tín hiệu có hiệu lực:**

```bash
sleep 500 &
kill -TERM $!
sleep 2
ps -p $! || echo "Đã thoát"
# Nếu vẫn còn: kill -KILL <PID>
```

---

## 4. Nice và renice

- Phạm vi giá trị nice: **-20 đến 19**. Giá trị càng **cao**, tiến trình càng "lịch sự" (nhường CPU), ưu tiên càng **thấp**.
- Mặc định là 0.
- Chỉ **root** được đặt giá trị âm (tăng ưu tiên). Người dùng thường chỉ được **tăng** nice của tiến trình mình sở hữu, và không thể giảm lại.

```bash
# Khởi chạy với nice = 10
nice -n 10 sleep 500 &

# Xem giá trị NI
ps -o pid,ni,cmd -p $!

# Điều chỉnh tiến trình đang chạy
renice -n 15 -p <PID>

# Root: tăng ưu tiên
sudo renice -n -5 -p <PID>
```

Với tiến trình thường, `PRI = 20 + NI` (theo cách `top` hiển thị: `PR`). Lưu ý `ps -o pri` dùng thang khác, nên các số có thể không trùng với `top`. Cái cần nhớ là **NI càng lớn, ưu tiên càng thấp**.

---

## 5. Bài tập tổng hợp: chẩn đoán "sự cố" tiến trình

**Chuẩn bị tiến trình thử nghiệm** (mô phỏng tiến trình ngốn CPU):

```bash
bash -c 'while :; do :; done' &
echo "PID giả lập sự cố: $!"
```

**Các bước:**

1. Dùng `top`, nhấn `c`, tìm tiến trình dùng CPU cao nhất.
2. Dùng `pgrep -af` để xác nhận PID và dòng lệnh.
3. Gửi SIGTERM, chờ 3 giây, kiểm tra tiến trình đã thoát chưa.
4. Nếu chưa, gửi SIGKILL.
5. Tạo một tiến trình mới (`sleep 600 &`), xem NI, dùng `renice` tăng NI, xác nhận thay đổi.

```bash
# Bước 1-2
top                                   # bấm c, ghi lại PID
pgrep -af "while"

# Bước 3-4
kill -TERM <PID>
sleep 3
ps -p <PID> || echo "Đã thoát bình thường"
kill -KILL <PID>                      # chỉ chạy nếu bước trước vẫn còn tiến trình

# Bước 5
sleep 600 &
ps -o pid,ni,cmd -p $!
renice -n 10 -p $!
ps -o pid,ni,cmd -p $!                # NI phải đổi từ 0 sang 10
```

### Câu hỏi tự kiểm tra

1. Vì sao `kill -9` không xóa được tiến trình zombie?
2. Chạy `renice -n 5 -p <PID>` rồi `renice -n 0 -p <PID>` với tài khoản thường. Kết quả thế nào, vì sao?
3. Khác biệt giữa Ctrl+C, Ctrl+Z và Ctrl+\ (SIGQUIT)?

---

## 6. Dọn dẹp

```bash
jobs; kill %1 %2 2>/dev/null
pkill -x sleep
pkill -f "while :; do :; done"
```
