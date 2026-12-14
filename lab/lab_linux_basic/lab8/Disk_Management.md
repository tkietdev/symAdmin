# Lab 08: Quản lý đĩa: từ "gắn được" đến "gắn đúng và an toàn"

**Mục tiêu:** Thêm đĩa mới đúng quy trình (phân vùng → tạo filesystem → mount → ghi `/etc/fstab`), tránh các lỗi phổ biến trong production (dùng UUID, `nofail`), xác minh sau khi mount, và cấu hình swap đúng cách.

> ⚠️ **Cảnh báo:** Lab này thao tác trực tiếp trên đĩa và có thể **làm mất dữ liệu** hoặc khiến máy không khởi động nếu nhầm thiết bị hay sai `fstab`. Chỉ thực hành trên **VM** với một đĩa ảo phụ (ví dụ `/dev/sdb`) thêm vào cho mục đích học. Luôn xác nhận tên thiết bị bằng `lsblk` trước khi ghi.

> **Môi trường:** Ubuntu 22.04 / 24.04. Trong các ví dụ, đĩa mới là `/dev/sdb`; hãy thay bằng tên đúng trên máy của bạn.

---

## 1. Phân vùng với `fdisk`

**Trước khi thao tác**, xác định đúng đĩa mục tiêu, tránh nhầm với đĩa hệ thống:

```bash
lsblk
sudo fdisk -l /dev/sdb
```

Quy trình trong `fdisk`:

```bash
sudo fdisk /dev/sdb
```

| Phím | Tác dụng |
|---|---|
| `p` | Xem bảng phân vùng hiện có (luôn làm trước) |
| `n` | Tạo phân vùng mới (chọn `p` primary, số 1, mặc định cho các mốc đầu/cuối) |
| `w` | Ghi thay đổi và thoát |
| `q` | Thoát **không lưu** (dùng khi phát hiện thao tác sai) |

Mọi thay đổi chỉ có hiệu lực khi bấm `w`.

**Xác minh:**

```bash
lsblk /dev/sdb
# Phải thấy /dev/sdb1
```

---

## 2. Tạo filesystem (bước không được bỏ qua)

Phân vùng mới **chưa có filesystem** nên chưa thể mount. Tạo filesystem ext4:

```bash
sudo mkfs.ext4 /dev/sdb1
```

> ⚠️ Lệnh này xóa dữ liệu trên phân vùng. Kiểm tra lại tên thiết bị trước khi chạy.

Lấy UUID để dùng cho `fstab`:

```bash
sudo blkid /dev/sdb1
# /dev/sdb1: UUID="xxxxxxxx-xxxx-..." TYPE="ext4" ...
```

Mount thử bằng tay:

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
df -h /mnt/data
```

---

## 3. `/etc/fstab`: ý nghĩa sáu trường

Một dòng mẫu:

```text
UUID=xxxx-xxxx /mnt/data ext4 defaults,nofail 0 2
```

| Trường | Ví dụ | Ý nghĩa |
|---|---|---|
| 1. Thiết bị | `UUID=...` | Định danh duy nhất. Nên dùng UUID thay `/dev/sdb1` vì tên thiết bị có thể đổi sau khi khởi động lại |
| 2. Điểm mount | `/mnt/data` | Thư mục đích (phải tồn tại) |
| 3. Loại filesystem | `ext4` | Loại hệ thống tệp |
| 4. Tùy chọn | `defaults,nofail` | Tùy chọn mount |
| 5. dump | `0` | `0` = không dùng công cụ `dump` cũ |
| 6. fsck | `2` | Thứ tự kiểm tra khi khởi động: `1` cho phân vùng gốc, `2` cho phân vùng khác, `0` = không kiểm tra |

### Tùy chọn `nofail` (rất khuyến nghị)

Nếu đĩa khai báo trong `fstab` bị thiếu hoặc hỏng, hệ thống có thể rơi vào chế độ khẩn cấp và không khởi động được. Thêm `nofail` để máy vẫn khởi động bình thường:

```text
UUID=xxxx-xxxx /mnt/data ext4 defaults,nofail 0 2
```

Có thể thêm `x-systemd.device-timeout=10s` để giới hạn thời gian chờ đĩa.

Sao lưu trước khi sửa:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

---

## 4. Kiểm tra sau khi cấu hình `fstab`

Nếu đang mount tay từ mục 2, hãy `sudo umount /mnt/data` trước, để thử đúng bằng `fstab`.

```bash
# Kiểm tra cú pháp và tính hợp lệ của fstab
sudo findmnt --verify

# Mount mọi mục trong fstab
sudo mount -a

# Xác nhận thật sự đã mount
findmnt /mnt/data
df -h /mnt/data
```

`mount -a` không báo lỗi **chưa chắc** đã mount thành công. Nếu `df -h` không thấy phân vùng, kiểm tra lại UUID, đường dẫn và định dạng dòng trong `fstab`.

> Khuyến nghị: sau khi sửa `fstab`, hãy `sudo reboot` thử trên VM để chắc chắn máy khởi động bình thường và đĩa tự mount.

---

## 5. Swap

### Tạo swap file

```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

> Trên một số filesystem (btrfs, XFS đời cũ), `fallocate` tạo ra tệp không dùng làm swap được. Khi đó dùng `dd`:
> ```bash
> sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 status=progress
> ```
> rồi tiếp tục `chmod 600`, `mkswap`, `swapon`.

Ghi vào `fstab` để swap tự bật khi khởi động lại:

```text
/swapfile none swap sw 0 0
```

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Xác minh

```bash
swapon --show
free -h
# Dòng Swap trong free -h phải tăng thêm dung lượng
```

### Swappiness

Giá trị mặc định của Ubuntu là `60`: kernel khá sẵn sàng dùng swap. Máy chủ đủ RAM thường giảm xuống `10–30` để hạn chế I/O không cần thiết.

```bash
# Xem giá trị hiện tại
cat /proc/sys/vm/swappiness

# Đặt tạm thời (mất khi khởi động lại)
sudo sysctl vm.swappiness=10

# Đặt vĩnh viễn
echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

---

## 6. Bài tập tự kiểm tra

1. Thêm một đĩa ảo 2 GB vào VM, tạo phân vùng, filesystem ext4, mount vào `/mnt/data` và cấu hình tự mount bằng UUID với `nofail`.
2. Cố ý sửa sai một ký tự trong UUID của `fstab`, chạy `sudo findmnt --verify` và `sudo mount -a`. Quan sát thông báo. Sửa lại.
3. Tạo swap file 512 MB, xác minh bằng `swapon --show`, rồi gỡ ra.
4. Giải thích vì sao nên dùng UUID thay cho `/dev/sdb1` và vì sao nên thêm `nofail`.
5. (Tùy chọn, an toàn hơn đĩa thật) Luyện lại toàn bộ quy trình bằng tệp ảnh đĩa và loop device:
   ```bash
   truncate -s 1G /tmp/disk.img
   sudo losetup -fP --show /tmp/disk.img     # in ra /dev/loopN
   ```

---

## 7. Dọn dẹp

```bash
# Gỡ swap
sudo swapoff /swapfile
sudo rm -f /swapfile
sudo sed -i '\|^/swapfile |d' /etc/fstab

# Gỡ đĩa dữ liệu
sudo umount /mnt/data
sudo sed -i '\|/mnt/data|d' /etc/fstab
sudo rmdir /mnt/data

# Gỡ cấu hình swappiness
sudo rm -f /etc/sysctl.d/99-swappiness.conf
sudo sysctl vm.swappiness=60

# Nếu dùng loop device ở bài tập 5
# sudo losetup -d /dev/loopN && rm -f /tmp/disk.img
```

Cuối cùng kiểm tra lại: `sudo findmnt --verify` và đảm bảo `/etc/fstab` không còn dòng thừa (có bản sao lưu ở `/etc/fstab.bak`).
