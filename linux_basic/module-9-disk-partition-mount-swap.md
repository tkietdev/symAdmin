# Module 9. Disk, Partition, Mount & Swap

**Mức ưu tiên:** Rất quan trọng

**Mục tiêu học tập:** Sau module này bạn có thể:

- Hiểu chuỗi: disk → partition table → partition → filesystem → mount.
- Phân biệt MBR và GPT, chọn công cụ phân vùng phù hợp.
- Tạo partition, format, mount thủ công và mount tự động qua `/etc/fstab`.
- Tạo và quản lý swap.
- Nắm LVM cơ bản và mở rộng logical volume cùng filesystem.
- Phòng tránh và khắc phục lỗi `fstab` làm máy không boot.

> 🚨 **CẢNH BÁO NGHIÊM TRỌNG:** Các thao tác phân vùng, `mkfs`, `dd`, `pvcreate`... **xóa dữ liệu không thể phục hồi**.
>
> - **Chỉ thực hành trên đĩa ảo mới thêm vào VM**, không đụng tới đĩa hệ thống (`/dev/sda` chứa `/`).
> - **Luôn xác nhận tên thiết bị** bằng `lsblk` ngay trước khi ghi. Tên đĩa có thể thay đổi giữa các lần boot (`sdb` hôm nay có thể là `sdc` ngày mai).
> - **Chụp snapshot VM** trước khi bắt đầu.
> - Kiểm tra `fstab` bằng `findmnt --verify` hoặc `mount -a` **trước khi reboot**.
>
> Trong tài liệu này, đĩa thử nghiệm là **`/dev/sdb`** (và `/dev/sdc`). Hãy thay bằng tên đĩa thật trên máy của bạn.

---

## 9.1. Kiến thức

### Chuỗi từ phần cứng đến dữ liệu

```
Ổ đĩa vật lý / ảo          /dev/sdb
   └─ Partition table      GPT hoặc MBR
        └─ Partition       /dev/sdb1
             └─ (tùy chọn) LVM / LUKS / RAID
                  └─ Filesystem   ext4, xfs...
                       └─ Mount point   /mnt/data
```

### Tên thiết bị

| Tên | Loại |
|-----|------|
| `/dev/sda`, `/dev/sdb`... | Đĩa SATA/SCSI/USB; `sda1`, `sda2` là partition |
| `/dev/vda`, `/dev/vdb`... | Đĩa virtio (KVM/QEMU) |
| `/dev/nvme0n1`, `/dev/nvme0n1p1` | NVMe (`p1` là partition 1) |
| `/dev/mapper/vg-lv`, `/dev/vg/lv` | Logical volume (LVM) |
| `/dev/loop0` | Loop device (file được mount như đĩa) |
| `/dev/sr0` | CD/DVD |

> Tên `sdX` có thể **đổi thứ tự**; vì vậy trong `fstab` nên dùng **UUID** hoặc **LABEL**, không dùng `/dev/sdb1`.

### Disk và Partition

- **Disk:** thiết bị lưu trữ nguyên khối.
- **Partition:** vùng được chia ra từ đĩa, hệ điều hành coi như thiết bị riêng.
- **Lý do phân vùng:** tách hệ điều hành và dữ liệu, giới hạn tác động khi đầy (`/var`, `/home` riêng), dùng filesystem khác nhau, swap, ESP, dễ sao lưu/khôi phục.

### Partition table: MBR và GPT

| Tiêu chí | **MBR** (msdos) | **GPT** |
|----------|-----------------|---------|
| Dung lượng đĩa tối đa | **2 TB** | Hầu như không giới hạn (zettabyte) |
| Số partition | 4 primary (hoặc 3 primary + 1 extended chứa nhiều logical) | **128** mặc định |
| Chế độ boot | BIOS (Legacy) | **UEFI** (và BIOS với phân vùng `bios_boot`) |
| Bản sao dự phòng | Không | Có (đầu và cuối đĩa) |
| Kiểm tra toàn vẹn | Không | CRC32 |
| Định danh partition | Chỉ có số | **PARTUUID** riêng cho từng partition |
| Công cụ | `fdisk`, `parted` | `fdisk`, `gdisk`, `parted` |

> Với đĩa mới, **luôn ưu tiên GPT** trừ khi bị ràng buộc bởi phần cứng BIOS cũ.

### Filesystem

Sau khi tạo partition, cần **định dạng (format)** bằng `mkfs.<loại>` để có filesystem. Xem chi tiết loại filesystem ở Module 4. Tóm tắt: **ext4** (đa dụng, có thể thu nhỏ), **XFS** (server, chỉ mở rộng), **Btrfs** (snapshot).

### Mount point

Mount là gắn filesystem vào một **thư mục** trong cây thư mục. Thư mục đích phải **tồn tại trước**. Nếu thư mục đích đã có file, chúng sẽ bị **che khuất** (không mất) trong lúc mount.

### Định danh ổn định cho thiết bị

| Định danh | Xem bằng | Ghi chú |
|-----------|----------|---------|
| **UUID** | `blkid`, `lsblk -f` | Gắn với **filesystem**, đổi khi format lại. **Khuyến nghị cho fstab** |
| **LABEL** | `blkid`, `e2label` | Tên do người dùng đặt |
| **PARTUUID** | `blkid` | Gắn với **partition** (GPT), không đổi khi format |
| `/dev/disk/by-id/`, `by-uuid/`, `by-path/` | `ls -l /dev/disk/by-*` | Symlink ổn định |

### Swap

**Swap** là vùng đĩa dùng làm **bộ nhớ ảo mở rộng** khi RAM không đủ, hoặc để đẩy các trang ít dùng ra khỏi RAM.

| Dạng | Đặc điểm |
|------|----------|
| **Swap partition** | Một partition riêng, truyền thống |
| **Swap file** | Một file trên filesystem, linh hoạt, dễ đổi kích thước (Ubuntu mặc định dùng `/swap.img`) |
| **zram / zswap** | Nén swap trong RAM |

- Kích thước tham khảo: RAM nhỏ (≤2 GB) thường 1–2× RAM; RAM trung bình (4–8 GB) khoảng bằng RAM hoặc 0.5×; RAM lớn thì ít hơn, trừ khi cần **hibernate** (swap ≥ RAM).
- `vm.swappiness` (0–100, mặc định 60) điều chỉnh mức độ ưu tiên dùng swap.
- **Swap không phải RAM:** chậm hơn RAM hàng nghìn lần; dùng swap nhiều liên tục là dấu hiệu thiếu RAM (thrashing).

### LVM cơ bản

LVM (Logical Volume Manager) thêm một **lớp trừu tượng** giữa đĩa và filesystem để mở rộng/thu nhỏ/gộp dung lượng linh hoạt.

```
Đĩa/partition vật lý        →   Physical Volume (PV)     pvcreate
Gộp nhiều PV                →   Volume Group (VG)        vgcreate
Cắt từ VG                   →   Logical Volume (LV)      lvcreate
Format và mount LV          →   Filesystem
```

| Thuật ngữ | Giải thích |
|-----------|-----------|
| **PV** | Đĩa/partition đã "khai báo" cho LVM |
| **VG** | "Bể dung lượng" gộp từ một hoặc nhiều PV |
| **LV** | Phần dung lượng cắt từ VG, dùng như partition |
| **PE** (Physical Extent) | Đơn vị cấp phát nhỏ nhất (mặc định 4 MiB) |
| **Snapshot** | Ảnh chụp thời điểm của LV |

**Ưu điểm:** mở rộng LV **trực tuyến** (không cần umount với ext4/XFS), thêm đĩa vào VG, snapshot, di chuyển dữ liệu giữa đĩa (`pvmove`).
**Nhược điểm:** thêm độ phức tạp; hỏng metadata LVM có thể nghiêm trọng nếu không có sao lưu.

---

## 9.2. Các lệnh

### Quan sát

```bash
lsblk                           # cây thiết bị khối
lsblk -f                        # kèm filesystem, UUID, mount
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS
blkid                           # UUID, loại filesystem, LABEL
sudo fdisk -l                   # bảng phân vùng của mọi đĩa
sudo fdisk -l /dev/sdb
sudo parted -l
df -h                           # dung lượng filesystem đã mount
du -sh /var/log                 # dung lượng một thư mục
mount | column -t               # mọi mount
findmnt                         # cây mount (dễ đọc)
findmnt /mnt/data
swapon --show                   # swap đang dùng
free -h                         # RAM và swap
cat /proc/swaps
cat /proc/partitions
```

### Phân vùng

```bash
sudo fdisk /dev/sdb             # tương tác (hỗ trợ cả MBR và GPT)
sudo gdisk /dev/sdb             # chuyên GPT
sudo parted /dev/sdb            # tương tác / script
sudo partprobe /dev/sdb         # yêu cầu kernel đọc lại bảng partition
```

**Các phím trong `fdisk`:**

| Phím | Chức năng |
|------|-----------|
| `m` | Trợ giúp |
| `p` | In bảng partition |
| `g` | Tạo bảng **GPT** mới |
| `o` | Tạo bảng **MBR (DOS)** mới |
| `n` | Tạo partition mới |
| `d` | Xóa partition |
| `t` | Đổi loại partition |
| `w` | **Ghi** thay đổi và thoát |
| `q` | **Thoát không ghi** (hủy) |

> Mọi thay đổi trong `fdisk` chỉ ở bộ nhớ cho đến khi nhấn `w`. Có thể nhấn `q` để hủy an toàn.

**Phân vùng không tương tác bằng `parted`:**

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 1MiB 100%
sudo parted /dev/sdb --script print
```

### Tạo filesystem

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.ext4 -L data /dev/sdb1          # kèm label
sudo mkfs.xfs /dev/sdb1
sudo mkfs.xfs -f /dev/sdb1                # -f: ép ghi đè
sudo mkfs.vfat -F 32 /dev/sdb1
sudo mkswap /dev/sdb2                     # tạo swap
```

### Mount / Umount

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
sudo mount -t ext4 -o noatime /dev/sdb1 /mnt/data
sudo mount -o ro /dev/sdb1 /mnt/data
sudo mount -o remount,rw /mnt/data        # đổi tùy chọn khi đang mount
sudo mount -a                             # mount mọi mục trong fstab chưa mount
findmnt /mnt/data
sudo umount /mnt/data                     # hoặc: sudo umount /dev/sdb1
sudo umount -l /mnt/data                  # lazy (dùng cuối cùng)
```

**Khi `umount` báo `target is busy`:**

```bash
sudo lsof +f -- /mnt/data
sudo fuser -vm /mnt/data
cd ~                                      # rời khỏi thư mục đang mount nếu shell của bạn đang ở trong đó
```

### Kiểm tra / sửa filesystem

```bash
sudo umount /dev/sdb1                     # BẮT BUỘC unmount trước
sudo fsck -n /dev/sdb1                    # chỉ kiểm tra, không sửa
sudo fsck.ext4 -f /dev/sdb1
sudo xfs_repair /dev/sdb1                 # XFS
sudo tune2fs -l /dev/sdb1                 # thông tin ext4
sudo e2label /dev/sdb1 data               # đổi label ext4
```

### Swap

```bash
swapon --show
free -h
sudo swapon /dev/sdb2
sudo swapoff /dev/sdb2
sudo swapon -a                            # bật mọi swap trong fstab
cat /proc/sys/vm/swappiness
sudo sysctl vm.swappiness=10              # tạm thời
```

### LVM

```bash
# Xem
sudo pvs ; sudo vgs ; sudo lvs
sudo pvdisplay ; sudo vgdisplay ; sudo lvdisplay
lsblk

# Tạo
sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -L 4G -n lv_data vg_data           # kích thước tuyệt đối
sudo lvcreate -l 100%FREE -n lv_data vg_data     # toàn bộ phần trống

# Mở rộng
sudo vgextend vg_data /dev/sdc1                  # thêm đĩa vào VG
sudo lvextend -L +2G /dev/vg_data/lv_data        # tăng thêm 2G
sudo lvextend -l +100%FREE /dev/vg_data/lv_data  # tăng hết phần trống
sudo lvextend -r -L +2G /dev/vg_data/lv_data     # -r: tự resize filesystem

# Resize filesystem (nếu không dùng -r)
sudo resize2fs /dev/vg_data/lv_data              # ext4
sudo xfs_growfs /mnt/data                        # XFS (truyền MOUNT POINT)

# Xóa (đảo ngược thứ tự)
sudo lvremove /dev/vg_data/lv_data
sudo vgremove vg_data
sudo pvremove /dev/sdb1
```

---

## 9.3. Mount

### Quy trình mount thủ công chuẩn

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
df -h /mnt/data
```

### Các tùy chọn mount thường gặp

| Tùy chọn | Ý nghĩa |
|----------|---------|
| `defaults` | Gói: `rw,suid,dev,exec,auto,nouser,async` |
| `ro` / `rw` | Chỉ đọc / đọc-ghi |
| `noatime` | Không cập nhật thời gian truy cập (giảm ghi, tăng hiệu năng) |
| `relatime` | Mặc định hiện đại: cập nhật atime có điều kiện |
| `noexec` | Cấm chạy chương trình trên mount (tăng bảo mật cho `/tmp`, đĩa dữ liệu) |
| `nosuid` | Bỏ qua SUID/SGID |
| `nodev` | Bỏ qua file thiết bị |
| `nofail` | **Không báo lỗi/không dừng boot nếu thiết bị vắng mặt** |
| `noauto` | Không tự mount khi boot / `mount -a` |
| `user` | Cho phép user thường mount |
| `x-systemd.automount` | Mount khi có truy cập đầu tiên |
| `x-systemd.device-timeout=10s` | Giới hạn thời gian chờ thiết bị |
| `discard` | Bật TRIM tức thời (SSD); thay vào đó thường dùng `fstrim.timer` |
| `_netdev` | Thiết bị mạng (NFS/iSCSI), mount sau khi mạng sẵn sàng |

---

## 9.4. Fstab

`/etc/fstab` khai báo các filesystem cần mount **tự động khi boot**. Systemd chuyển các dòng này thành các unit `.mount`/`.swap`.

### Cấu trúc 6 trường

```
UUID=xxxx-xxxx  /mnt/data  ext4  defaults  0  2
   │               │         │      │      │  │
   │               │         │      │      │  └─ 6. Thứ tự fsck khi boot
   │               │         │      │      └─ 5. Dump
   │               │         │      └─ 4. Tùy chọn mount
   │               │         └─ 3. Loại filesystem
   │               └─ 2. Mount point
   └─ 1. Thiết bị
```

| # | Trường | Ý nghĩa |
|---|--------|---------|
| 1 | **Thiết bị** | `UUID=...`, `LABEL=...`, `PARTUUID=...`, `/dev/mapper/vg-lv`. **Nên dùng UUID** (tên `/dev/sdX` có thể đổi) |
| 2 | **Mount point** | Thư mục đích; swap dùng `none` |
| 3 | **Loại filesystem** | `ext4`, `xfs`, `vfat`, `swap`, `nfs`... |
| 4 | **Tùy chọn** | `defaults`, `noatime`, `nofail`... |
| 5 | **Dump** | `0` = không sao lưu bằng `dump` (hầu như luôn là `0`) |
| 6 | **fsck order** | `0` = không kiểm tra; `1` = root (`/`); `2` = các filesystem khác. XFS dùng `0` |

### Ví dụ đầy đủ

```
# <file system>                            <mount point>  <type>  <options>          <dump> <pass>
UUID=1a2b3c4d-1111-2222-3333-444455556666  /              ext4    errors=remount-ro  0      1
UUID=ABCD-1234                             /boot/efi      vfat    umask=0077         0      1
UUID=5e6f7a8b-aaaa-bbbb-cccc-ddddeeeeffff  /mnt/data      ext4    defaults,nofail    0      2
UUID=9c8d7e6f-1111-2222-3333-aaaabbbbcccc  none           swap    sw                 0      0
/swapfile                                  none           swap    sw                 0      0
/dev/mapper/vg_data-lv_data                /data          xfs     defaults           0      0
tmpfs                                      /tmp           tmpfs   defaults,noexec,nosuid,size=1G  0 0
```

### Quy trình thêm một mục fstab an toàn

```bash
# 1. Lấy UUID
sudo blkid /dev/sdb1
lsblk -f /dev/sdb1

# 2. Sao lưu fstab
sudo cp /etc/fstab /etc/fstab.bak

# 3. Thêm dòng (dùng editor hoặc tee -a, cẩn thận dùng >> chứ không phải >)
echo 'UUID=<uuid-của-bạn>  /mnt/data  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab

# 4. Kiểm tra cú pháp và tính hợp lệ TRƯỚC khi reboot
sudo findmnt --verify              # kiểm tra fstab
sudo systemctl daemon-reload       # để systemd nạp lại fstab
sudo umount /mnt/data              # nếu đang mount
sudo mount -a                      # thử mount theo fstab; không lỗi = OK
findmnt /mnt/data

# 5. Chỉ sau khi OK mới reboot
```

> 🚨 Dòng fstab **sai** (UUID không tồn tại, sai loại filesystem) có thể khiến máy **rơi vào emergency mode khi boot**. Dùng `nofail` cho đĩa không thiết yếu, và **luôn chạy `mount -a` trước khi reboot**.

### Cần hiểu

| Khái niệm | Giải thích |
|-----------|-----------|
| **UUID** | Mã định danh duy nhất của filesystem. Ổn định hơn tên `sdX` |
| **Mount point** | Thư mục để truy cập filesystem; phải tồn tại |
| **Filesystem type** | Phải đúng với loại thực tế (`blkid`); `auto` để tự dò |
| **Mount options** | Điều khiển hành vi: `defaults`, `noatime`, `nofail`... |
| **Dump** | Cờ cho tiện ích `dump` cũ; thường `0` |
| **Filesystem check order** | Thứ tự `fsck` lúc boot: `1` cho root, `2` cho các phân vùng khác, `0` bỏ qua |

---

## 9.5. LVM cơ bản

### Mô hình tổng quát

```
   /dev/sdb1        /dev/sdc1          ← Physical Volume (PV)
        └──────┬──────────┘
          vg_data  (VG: gộp dung lượng)
        ┌──────┴───────┐
    lv_data         lv_logs            ← Logical Volume (LV)
   (ext4 → /data)  (xfs → /logs)       ← filesystem + mount
```

### Mở rộng một logical volume: quy trình chuẩn

**Trường hợp 1: VG còn dung lượng trống**

```bash
sudo vgs                                   # cột VFree
sudo lvextend -r -L +2G /dev/vg_data/lv_data
```

`-r` (`--resizefs`) tự động gọi `resize2fs` (ext4) hoặc `xfs_growfs` (XFS).

**Trường hợp 2: VG hết chỗ, thêm đĩa mới**

```bash
sudo pvcreate /dev/sdc1
sudo vgextend vg_data /dev/sdc1
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_data
```

**Nếu không dùng `-r`**, mở rộng hai bước:

```bash
sudo lvextend -L +2G /dev/vg_data/lv_data
sudo resize2fs /dev/vg_data/lv_data        # ext4 (có thể làm khi đang mount)
sudo xfs_growfs /data                      # XFS (truyền mount point)
```

**Kiểm tra:** `lvs`, `df -h`, `lsblk`.

### Thu nhỏ

| Filesystem | Thu nhỏ được? | Cách |
|------------|---------------|------|
| ext4 | **Có**, nhưng phải **unmount** | `umount` → `e2fsck -f` → `resize2fs <size nhỏ hơn>` → `lvreduce` |
| XFS | **Không** | Phải sao lưu, tạo lại LV nhỏ hơn, restore |

> Thu nhỏ là thao tác **rủi ro**; luôn sao lưu trước và thu filesystem **trước** khi thu LV (ngược với mở rộng). `lvreduce -r` hỗ trợ làm cả hai bước.

### Snapshot (giới thiệu)

```bash
sudo lvcreate -s -L 1G -n lv_data_snap /dev/vg_data/lv_data
sudo lvremove /dev/vg_data/lv_data_snap
```

---

## 9.6. Bài tập thực hành (Lab)

> **Chuẩn bị:** Tắt VM, thêm một **virtual disk 5–10 GB** (và tùy chọn thêm đĩa thứ hai 5 GB cho lab LVM), chụp snapshot, bật lại.

### Lab 1: Thêm một virtual disk vào VM

VirtualBox: *Settings → Storage → Controller SATA → Add Hard Disk → Create new (VDI, 10 GB, dynamically allocated)*. VMware/KVM tương tự. Bật VM.

### Lab 2: Kiểm tra disk mới

```bash
lsblk
sudo fdisk -l | grep -A3 "Disk /dev/sd"
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
dmesg | tail -n 15
```

**Kết quả mong đợi:** Thấy đĩa mới (ví dụ `sdb`, 10G), **không có partition và không có filesystem**. Ghi lại tên đĩa chính xác, **đây là thiết bị bạn sẽ thao tác** (trong các bước sau thay `sdb` nếu khác).

### Lab 3: Tạo partition

**Cách A: `fdisk` (tương tác)**

```bash
sudo fdisk /dev/sdb
```

Trong `fdisk`:

```
Command (m for help): g          ← tạo bảng GPT
Command (m for help): n          ← partition mới
Partition number: <Enter>        ← mặc định (1)
First sector: <Enter>            ← mặc định
Last sector: <Enter>             ← dùng hết đĩa (hoặc +5G để chỉ lấy 5 GB)
Command (m for help): p          ← kiểm tra lại
Command (m for help): w          ← GHI và thoát
```

**Cách B: `parted` (một lệnh)**

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 1MiB 100%
```

Kiểm tra:

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
sudo fdisk -l /dev/sdb
```

**Kết quả mong đợi:** Xuất hiện `/dev/sdb1`, loại GPT.

### Lab 4: Format bằng ext4

```bash
lsblk -f /dev/sdb              # xác nhận sdb1 chưa có filesystem
sudo mkfs.ext4 -L data /dev/sdb1
lsblk -f /dev/sdb1
sudo blkid /dev/sdb1
```

**Kết quả mong đợi:** `FSTYPE = ext4`, có UUID và LABEL `data`. **Ghi lại UUID** cho Lab 7.

### Lab 5: Mount vào `/mnt/data`

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
mount | grep /mnt/data
```

Thử ghi dữ liệu:

```bash
sudo touch /mnt/data/test.txt
echo "hello" | sudo tee /mnt/data/hello.txt
ls -l /mnt/data
```

**Kết quả mong đợi:** Mount thành công, thấy `lost+found` (đặc trưng ext4) và file vừa tạo.

### Lab 6: Kiểm tra dung lượng

```bash
df -h /mnt/data
df -hT /mnt/data
df -i /mnt/data
sudo du -sh /mnt/data
lsblk -f
```

**Kết quả mong đợi:** Nhận ra dung lượng "Size" nhỏ hơn đĩa một chút (ext4 dành riêng ~5% cho root, cộng metadata/journal). Giải thích được: `Size`, `Used`, `Avail`, `Use%`.

### Lab 7: Cấu hình tự động mount bằng UUID trong fstab

```bash
UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "$UUID"

sudo cp /etc/fstab /etc/fstab.bak
echo "UUID=$UUID  /mnt/data  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
tail -n 3 /etc/fstab

# KIỂM TRA TRƯỚC KHI REBOOT
sudo findmnt --verify
sudo systemctl daemon-reload
sudo umount /mnt/data
sudo mount -a
findmnt /mnt/data
```

Sau khi các bước kiểm tra đều đạt, reboot và xác nhận:

```bash
sudo reboot
# sau khi boot lại
findmnt /mnt/data
df -h /mnt/data
ls /mnt/data
```

**Kết quả mong đợi:** `/mnt/data` tự mount sau reboot, dữ liệu vẫn còn.

**Thử nghiệm lỗi (tùy chọn, trên VM đã snapshot):**

1. Sửa UUID thành giá trị sai, **chưa reboot**, chạy `sudo mount -a` để xem lỗi `can't find UUID=...`.
2. Quan sát tác dụng của `nofail`: với `nofail`, boot vẫn tiếp tục; bỏ `nofail` thì có thể bị rơi vào emergency mode khi thiết bị vắng mặt.
3. Khôi phục: `sudo cp /etc/fstab.bak /etc/fstab`.

### Lab 8: Kiểm tra swap hiện tại

```bash
swapon --show
free -h
cat /proc/swaps
cat /proc/sys/vm/swappiness
grep -i swap /etc/fstab
lsblk | grep -i swap
```

**Kết quả mong đợi:** Biết hệ thống đang dùng swap file (ví dụ `/swap.img`) hay swap partition, kích thước bao nhiêu và đã dùng bao nhiêu.

**Tạo thêm swap file (bổ sung):**

```bash
sudo fallocate -l 1G /swapfile2        # ext4. Với Btrfs/XFS hoặc COW: dùng dd
sudo chmod 600 /swapfile2
sudo mkswap /swapfile2
sudo swapon /swapfile2
swapon --show
echo '/swapfile2  none  swap  sw  0  0' | sudo tee -a /etc/fstab
sudo swapoff /swapfile2                # để dọn dẹp
sudo sed -i '\#/swapfile2#d' /etc/fstab
sudo rm /swapfile2
```

> Swap file phải có quyền `600` (nếu không, `swapon` cảnh báo). Không dùng `fallocate` cho swap file trên Btrfs/ZFS (cần cấu hình riêng); dùng `dd if=/dev/zero of=/swapfile bs=1M count=1024`.

### Lab 9: Giải thích cách mở rộng dung lượng một logical volume

**Phần lý thuyết:** Viết lại bằng lời của bạn quy trình theo mô hình PV → VG → LV → filesystem:

1. Kiểm tra VG còn dung lượng trống (`vgs`).
2. Nếu hết: thêm đĩa mới (`pvcreate` → `vgextend`).
3. Mở rộng LV (`lvextend`).
4. Mở rộng **filesystem** (`resize2fs` cho ext4, `xfs_growfs` cho XFS) hoặc dùng `lvextend -r`.
5. Kiểm tra (`lvs`, `df -h`).

**Phần thực hành (lab LVM đầy đủ):** dùng một đĩa thử nghiệm mới (`/dev/sdc`, 5 GB) và đĩa thứ hai (`/dev/sdd`, 5 GB) hoặc hai partition của `sdb` còn trống:

```bash
# 1. Khai báo PV và tạo VG, LV
sudo pvcreate /dev/sdc
sudo vgcreate vg_lab /dev/sdc
sudo lvcreate -L 2G -n lv_lab vg_lab
sudo mkfs.ext4 /dev/vg_lab/lv_lab
sudo mkdir -p /mnt/lab
sudo mount /dev/vg_lab/lv_lab /mnt/lab
sudo pvs ; sudo vgs ; sudo lvs ; df -h /mnt/lab

# 2. Ghi dữ liệu thử
sudo dd if=/dev/zero of=/mnt/lab/bigfile bs=1M count=500

# 3. Mở rộng LV thêm 1G khi VG còn trống, kèm resize filesystem
sudo lvextend -r -L +1G /dev/vg_lab/lv_lab
df -h /mnt/lab                          # tăng thêm ~1G, dữ liệu còn nguyên
ls -lh /mnt/lab/bigfile

# 4. Thêm đĩa mới vào VG rồi mở rộng hết phần trống
sudo pvcreate /dev/sdd
sudo vgextend vg_lab /dev/sdd
sudo lvextend -r -l +100%FREE /dev/vg_lab/lv_lab
sudo vgs ; sudo lvs ; df -h /mnt/lab

# 5. Dọn dẹp
sudo umount /mnt/lab
sudo lvremove -y /dev/vg_lab/lv_lab
sudo vgremove vg_lab
sudo pvremove /dev/sdc /dev/sdd
```

**Kết quả mong đợi:** Mở rộng được LV **khi filesystem đang mount**, dữ liệu không mất, `df -h` phản ánh dung lượng mới.

### Dọn dẹp sau khi hoàn thành các lab (đĩa thử nghiệm)

```bash
sudo umount /mnt/data
sudo sed -i '\#/mnt/data#d' /etc/fstab      # xóa dòng thử nghiệm khỏi fstab
sudo systemctl daemon-reload
sudo wipefs -a /dev/sdb                      # xóa chữ ký filesystem/partition (CHỈ trên đĩa thử nghiệm!)
```

---

## 9.7. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| Boot rơi vào **emergency mode** sau khi sửa fstab | Dòng fstab sai/thiết bị vắng mặt | Nhập mật khẩu root; `mount -o remount,rw /`; sửa/comment dòng lỗi trong `/etc/fstab`; `systemctl daemon-reload`; `reboot`. Dùng `nofail` cho đĩa phụ |
| `mount: wrong fs type, bad option, bad superblock` | Sai loại filesystem, chưa format, hỏng | `blkid`, `lsblk -f`, kiểm tra `mkfs`; `dmesg \| tail` |
| `mount: /mnt/data: mount point does not exist` | Thiếu thư mục đích | `mkdir -p /mnt/data` |
| `umount: target is busy` | Có process/shell đang dùng | `lsof +f -- /mnt/data`, `fuser -vm`, `cd ~` |
| Không thấy partition mới | Kernel chưa đọc lại bảng | `partprobe`, `udevadm settle`, kiểm tra `lsblk` |
| Tên đĩa đổi sau reboot (`sdb` ↔ `sdc`) | Thứ tự dò thiết bị | Dùng UUID/LABEL trong fstab |
| `df` báo 100% dù còn nhiều dung lượng | Hết inode, hoặc file xóa còn bị mở | `df -i`, `lsof +L1` |
| `No space left` dù `df -h` còn trống | Hết inode | `df -i` |
| Filesystem bị `read-only` | Lỗi đĩa, kernel remount ro | `dmesg -T`, `umount` rồi `fsck`; kiểm tra đĩa (`smartctl`) |
| `lvextend`: `Insufficient free space` | VG không còn extent trống | `vgs`; thêm PV bằng `vgextend` |
| LV đã tăng nhưng `df` không đổi | Chưa resize filesystem | `resize2fs`/`xfs_growfs`, hoặc dùng `lvextend -r` |
| Máy chậm, swap dùng nhiều | Thiếu RAM | `free -h`, `vmstat 1`, `top` (xem Module 3); tăng RAM hoặc giảm tải |
| `swapon: ... insecure permissions` | Swap file không phải `600` | `chmod 600` |
| `swapon: ... file has holes` | Tạo bằng `fallocate` trên filesystem không hỗ trợ | Dùng `dd` |
| `pvcreate`: `device excluded by a filter` / `Can't open exclusively` | Thiết bị còn chữ ký/đang dùng | `wipefs`, kiểm tra `lsblk`, `fuser` |
| Đĩa nhận 2 lần trong VM | Sai cấu hình đĩa ảo | Kiểm tra controller, UUID trùng khi clone đĩa |

### Quy trình cứu hộ lỗi `fstab` khi boot

```
1. Màn hình báo "You are in emergency mode" → nhập mật khẩu root (hoặc Ctrl+D để thử boot tiếp)
2. mount -o remount,rw /          # root thường đang read-only
3. journalctl -xb | tail          # xem dòng mount nào lỗi
4. nano /etc/fstab                # comment (#) dòng lỗi hoặc thêm nofail
5. systemctl daemon-reload
6. mount -a                       # kiểm tra
7. reboot
```

Nếu không vào được emergency shell, boot từ Live USB, mount root, sửa `/etc/fstab` (như quy trình chroot ở Module 1).

---

## 9.8. Checklist tự đánh giá

- [ ] Vẽ được chuỗi disk → partition table → partition → filesystem → mount.
- [ ] So sánh MBR và GPT (dung lượng, số partition, BIOS/UEFI).
- [ ] Tạo được partition bằng `fdisk` hoặc `parted` và biết `fdisk` chỉ ghi khi nhấn `w`.
- [ ] Format bằng `mkfs.ext4`/`mkfs.xfs` và đọc UUID bằng `blkid`/`lsblk -f`.
- [ ] Mount/umount thủ công và xử lý `target is busy`.
- [ ] Viết đúng một dòng fstab với 6 trường và giải thích từng trường.
- [ ] Biết vì sao dùng UUID thay vì `/dev/sdX`.
- [ ] Biết `nofail`, `findmnt --verify`, `mount -a` trước khi reboot.
- [ ] Kiểm tra swap (`swapon --show`, `free -h`) và tạo được swap file.
- [ ] Giải thích PV, VG, LV và vẽ sơ đồ.
- [ ] Mở rộng LV cùng filesystem (`lvextend -r`) và biết XFS chỉ mở rộng được.
- [ ] Cứu hộ khi boot lỗi vì fstab.

---

## 9.9. Lưu ý quan trọng

1. **Xác nhận tên thiết bị trước mỗi thao tác ghi** (`lsblk`, `lsblk -f`). Nhầm `sda` với `sdb` có thể xóa hệ điều hành.
2. **Không thử nghiệm trên đĩa hệ thống/đĩa chứa dữ liệu thật.** Dùng đĩa ảo thêm vào VM và snapshot trước.
3. **`fstab` sai có thể khiến máy không boot.** Luôn: sao lưu `fstab` → `findmnt --verify` → `mount -a` → rồi mới reboot.
4. **Dùng UUID/LABEL trong `fstab`**; thêm `nofail` cho đĩa phụ/đĩa rời/mạng.
5. **Không `fsck` filesystem đang mount** (trừ chế độ chỉ đọc `-n`).
6. **XFS không thu nhỏ được.** Cân nhắc kỹ trước khi chọn.
7. **Thu nhỏ LV/filesystem rất rủi ro:** luôn sao lưu; thu filesystem trước rồi mới thu LV.
8. **Mount lên thư mục đã có dữ liệu sẽ che khuất dữ liệu cũ** (không mất, chỉ ẩn đến khi umount). Hãy mount vào thư mục trống.
9. **`dd`, `mkfs`, `wipefs`, `pvcreate` là lệnh phá hủy.** Kiểm tra tham số `of=`/thiết bị đích hai lần.
10. **LVM không thay thế sao lưu và RAID.** Dữ liệu quan trọng vẫn cần backup độc lập.
11. **Giám sát dung lượng** (`df -h`, `df -i`, cảnh báo ở 80–85%) để tránh đầy đĩa đột ngột gây sập dịch vụ.
12. **SSD:** ưu tiên `fstrim.timer` (`systemctl status fstrim.timer`) thay vì mount option `discard`.

---

## Tài liệu tham khảo

- `man fdisk`, `man parted`, `man mkfs.ext4`, `man mount`, `man fstab`, `man findmnt`
- `man blkid`, `man lsblk`, `man swapon`, `man mkswap`
- `man lvm`, `man pvcreate`, `man vgcreate`, `man lvcreate`, `man lvextend`
- `man resize2fs`, `man xfs_growfs`, `man wipefs`
