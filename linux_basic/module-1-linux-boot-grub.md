# PHẦN I — KIẾN THỨC NỀN TẢNG

## Module 1. Linux Boot Process & GRUB

**Mức ưu tiên:** Cao

**Mục tiêu học tập:** Sau module này bạn có thể:

- Mô tả chính xác trình tự từ lúc bật máy đến khi đăng nhập.
- Phân biệt BIOS/UEFI, MBR/GPT, runlevel/systemd target.
- Cấu hình GRUB và truyền tham số cho kernel.
- Xác định boot đang hỏng ở giai đoạn nào và khôi phục.

> ⚠️ **An toàn:** Mọi bài lab sửa GRUB, `grub-install` hay can thiệp `/boot` **chỉ làm trên máy ảo** (VirtualBox, VMware, KVM...). Chụp **snapshot** trước khi bắt đầu.

---

## 1.1. Quá trình khởi động Linux

### Sơ đồ tổng quan

```
Bật nguồn
   │
   ▼
[1] BIOS / UEFI          → POST, khởi tạo phần cứng, tìm thiết bị boot
   │
   ▼
[2] Boot sector / ESP    → BIOS đọc MBR; UEFI đọc file .efi trong ESP
   │                        (Secure Boot: shim → GRUB)
   ▼
[3] GRUB                 → hiện menu, nạp kernel + initramfs vào RAM
   │
   ▼
[4] Linux Kernel         → khởi tạo CPU, bộ nhớ, driver cơ bản
   │
   ▼
[5] Initramfs            → nạp driver, mở khóa LUKS/LVM/RAID,
   │                        mount root fs thật, switch_root
   ▼
[6] systemd (PID 1)      → chạy service, đạt target mặc định
   │
   ▼
[7] Login                → console (getty), SSH, hoặc display manager
```

### Chi tiết từng giai đoạn

| # | Giai đoạn | Việc chính | Thành phần liên quan |
|---|-----------|-----------|----------------------|
| 1 | **BIOS / UEFI** | Chạy POST, khởi tạo phần cứng, chọn thiết bị boot theo thứ tự ưu tiên | Firmware, NVRAM (UEFI lưu các mục boot) |
| 2 | **Boot sector / ESP** | BIOS: đọc 446 byte boot code trong MBR rồi nhảy vào GRUB. UEFI: đọc trực tiếp file `.efi` từ ESP | MBR, GPT, ESP (`/boot/efi`), `shim`, `grubx64.efi` |
| 3 | **GRUB** | Đọc `grub.cfg`, hiện menu, nạp kernel và initramfs vào RAM, truyền tham số kernel | `/boot/grub/grub.cfg` |
| 4 | **Kernel** | Giải nén, khởi tạo bộ nhớ, scheduler, driver built-in, mount initramfs làm root tạm | `vmlinuz-*` |
| 5 | **Initramfs** | Chạy script sớm: nạp module (driver đĩa, filesystem), giải mã LUKS, kích hoạt LVM/RAID, **mount root fs thật**, rồi **`switch_root`** sang root fs đó và exec init | `initrd.img-*`, dracut/initramfs-tools |
| 6 | **systemd (PID 1)** | Đọc unit file, khởi chạy service song song, đạt `default.target` | `/lib/systemd/system`, `/etc/systemd/system` |
| 7 | **Login** | `getty` hiện prompt trên tty, `sshd` nhận kết nối, hoặc display manager hiện màn hình đồ họa | `getty@tty1`, `sshd`, `gdm`/`lightdm` |

> 💡 **Điểm hay hiểu sai:** Initramfs không chỉ "tìm" root filesystem. Nó mount root thật, chuyển quyền điều khiển sang đó bằng `switch_root`, rồi mới khởi chạy systemd. Nếu lỗi xảy ra *trước* `switch_root`, bạn sẽ rơi vào shell `(initramfs)`; nếu *sau*, bạn sẽ thấy lỗi từ systemd (emergency mode).

---

## 1.2. Kiến thức cần học

### A. Khái niệm

| Khái niệm | Giải thích ngắn |
|-----------|-----------------|
| **Firmware** | Phần mềm nằm trên bo mạch chủ (BIOS hoặc UEFI), chạy đầu tiên khi bật máy |
| **Bootloader** | Chương trình nhỏ được firmware nạp, có nhiệm vụ nạp hệ điều hành. Ví dụ: GRUB2, systemd-boot, rEFInd |
| **GRUB** | Bootloader phổ biến nhất trên Linux: hiện menu, đọc được nhiều filesystem, cho phép sửa tham số kernel lúc boot, có dòng lệnh riêng |
| **Kernel** | Lõi hệ điều hành: quản lý CPU, RAM, thiết bị, tiến trình, mạng, filesystem |
| **Initramfs** | Hệ thống file tạm nằm trong RAM, chứa driver và script cần thiết để mount root fs thật |
| **ESP** | EFI System Partition, phân vùng FAT32 chứa bootloader `.efi`, thường mount ở `/boot/efi` |

### B. Cơ chế

| Khái niệm | Giải thích ngắn |
|-----------|-----------------|
| **PID 1** | Tiến trình đầu tiên kernel chạy sau khi mount root thật. Là tổ tiên của mọi tiến trình, nhận các tiến trình mồ côi. Nếu PID 1 chết, kernel panic |
| **Init system** | Chương trình chạy làm PID 1, quản lý khởi chạy và dừng service. Các loại: SysV init, Upstart, **systemd** (hiện là chuẩn trên hầu hết distro) |
| **Unit** | Đơn vị quản lý của systemd: `.service`, `.target`, `.mount`, `.timer`, `.socket`... |

### C. So sánh

**BIOS vs UEFI**

| Tiêu chí | BIOS (Legacy) | UEFI |
|----------|---------------|------|
| Cách tìm bootloader | Đọc 446 byte boot code trong MBR | Đọc file `.efi` trong ESP, theo mục trong NVRAM |
| Bảng phân vùng | MBR (tối đa 2 TB, 4 primary) | GPT (hỗ trợ đĩa rất lớn, 128 phân vùng mặc định) |
| Giao diện | Văn bản, hạn chế | Có thể đồ họa, hỗ trợ chuột |
| Secure Boot | Không | Có (kiểm tra chữ ký bootloader/kernel) |
| Tốc độ | Chậm hơn | Nhanh hơn |
| Công cụ quản lý | — | `efibootmgr` |

**SysV runlevel vs systemd target**

| Runlevel | systemd target | Ý nghĩa |
|----------|----------------|---------|
| 0 | `poweroff.target` | Tắt máy |
| 1 / S | `rescue.target` | Chế độ đơn người dùng (cứu hộ) |
| 2, 3, 4 | `multi-user.target` | Nhiều người dùng, không đồ họa |
| 5 | `graphical.target` | Nhiều người dùng, có đồ họa |
| 6 | `reboot.target` | Khởi động lại |
| — | `emergency.target` | Shell tối thiểu, root fs mount read-only |

Khác biệt cốt lõi: SysV chạy script tuần tự; systemd chạy song song dựa trên phụ thuộc giữa các unit.

---

## 1.3. GRUB

### Cấu trúc và vai trò các file

| Đường dẫn | Vai trò | Có sửa trực tiếp được không? |
|-----------|---------|------------------------------|
| `/etc/default/grub` | Biến cấu hình chính (timeout, tham số kernel, hình nền...) | ✅ Có |
| `/etc/grub.d/` | Các script sinh menu (`10_linux`, `30_os-prober`, `40_custom`...) | ✅ Có (thường chỉ sửa `40_custom`) |
| `/boot/grub/grub.cfg` | File cấu hình cuối cùng GRUB đọc lúc boot | ❌ **Không**, file này được sinh tự động và sẽ bị ghi đè |
| `/boot/` | Chứa `vmlinuz-*`, `initrd.img-*`, `System.map-*`, `config-*` | Không |
| `/boot/grub/` | Module GRUB, font, theme, `grub.cfg` | Không |
| `/boot/efi/` | Điểm mount ESP (chỉ trên UEFI) | Không |

**Quy trình đúng:** sửa `/etc/default/grub` (hoặc `/etc/grub.d/`) → chạy lệnh cập nhật → `grub.cfg` được sinh lại.

### Các biến quan trọng trong `/etc/default/grub`

```bash
GRUB_DEFAULT=0                          # mục menu mặc định (0 = đầu tiên)
GRUB_TIMEOUT_STYLE=menu                 # luôn hiện menu
GRUB_TIMEOUT=5                          # số giây chờ
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"   # tham số cho boot thường
GRUB_CMDLINE_LINUX=""                   # tham số cho mọi chế độ boot (kể cả recovery)
```

### Cập nhật cấu hình GRUB theo distro

| Distro | Lệnh |
|--------|------|
| Ubuntu / Debian | `sudo update-grub` (thực chất là `grub-mkconfig -o /boot/grub/grub.cfg`) |
| RHEL / CentOS / Rocky / Alma / Fedora | `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` (đường dẫn UEFI có thể khác tùy phiên bản) |
| RHEL-family (đổi tham số kernel) | `sudo grubby --update-kernel=ALL --args="..."` |

### Kernel boot parameters thường gặp

Xem tham số kernel đang chạy: `cat /proc/cmdline`

| Tham số | Tác dụng |
|---------|----------|
| `quiet` | Giảm thông báo khi boot |
| `splash` | Hiện màn hình splash |
| `nomodeset` | Tắt kernel mode setting (hữu ích khi lỗi card đồ họa, màn hình đen) |
| `single` hoặc `1` | Vào chế độ single-user |
| `systemd.unit=rescue.target` | Boot vào rescue target |
| `systemd.unit=emergency.target` | Boot vào emergency target |
| `systemd.unit=multi-user.target` | Boot không giao diện đồ họa |
| `init=/bin/bash` | Chạy thẳng bash thay vì systemd (cứu hộ, reset mật khẩu root). Root fs đang read-only, cần `mount -o remount,rw /` |
| `root=/dev/sdXN` hoặc `root=UUID=...` | Chỉ định root filesystem |
| `ro` / `rw` | Mount root ở chế độ chỉ đọc / đọc ghi |
| `console=ttyS0,115200` | Xuất log ra serial console |
| `debug`, `loglevel=7` | Tăng mức chi tiết log kernel |

**Sửa tạm thời (không lưu):** tại menu GRUB nhấn `e` → thêm tham số vào cuối dòng bắt đầu bằng `linux` → `Ctrl+X` hoặc `F10` để boot.

**Sửa vĩnh viễn:** sửa `GRUB_CMDLINE_LINUX_DEFAULT` trong `/etc/default/grub` → chạy `update-grub`.

---

## 1.4. Khôi phục GRUB

Chia theo mức độ hỏng, từ nhẹ đến nặng.

### Mức 1: Vào được prompt `grub>` (menu mất nhưng GRUB còn chạy)

Nhấn `c` tại menu để vào dòng lệnh GRUB, rồi boot thủ công:

```
grub> ls                                   # liệt kê ổ/phân vùng, ví dụ (hd0,gpt2)
grub> ls (hd0,gpt2)/boot                   # tìm vmlinuz và initrd
grub> set root=(hd0,gpt2)
grub> linux /boot/vmlinuz-<phiên-bản> root=/dev/sda2 ro
grub> initrd /boot/initrd.img-<phiên-bản>
grub> boot
```

Boot được rồi thì chạy `sudo update-grub` để sửa cấu hình vĩnh viễn.

### Mức 2: Rơi vào `grub rescue>` (GRUB không tìm thấy thư mục chứa module)

```
grub rescue> ls
grub rescue> ls (hd0,gpt2)/boot/grub       # tìm phân vùng có thư mục này
grub rescue> set root=(hd0,gpt2)
grub rescue> set prefix=(hd0,gpt2)/boot/grub
grub rescue> insmod normal
grub rescue> normal
```

Sau khi vào được hệ thống:

```bash
sudo update-grub
sudo grub-install /dev/sda          # BIOS
# UEFI: sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
```

### Mức 3: Không boot được hoàn toàn → Live USB + chroot

**Bước 1.** Boot từ Live USB (Ubuntu), mở terminal.

**Bước 2.** Xác định phân vùng:

```bash
lsblk -f
sudo fdisk -l
```

**Bước 3.** Mount hệ thống (giả sử root là `/dev/sda2`, ESP là `/dev/sda1`):

```bash
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi        # chỉ khi UEFI
for i in /dev /dev/pts /proc /sys /run; do sudo mount --bind $i /mnt$i; done
```

Nếu có `/boot` là phân vùng riêng, mount nó vào `/mnt/boot` trước khi mount ESP.

**Bước 4.** Chroot:

```bash
sudo chroot /mnt
```

**Bước 5.** Cài lại và sinh cấu hình:

```bash
# BIOS / MBR
grub-install /dev/sda

# UEFI
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu

update-grub
```

**Bước 6.** Thoát và khởi động lại:

```bash
exit
sudo umount -R /mnt
sudo reboot
```

> Trên RHEL-family, thay `update-grub` bằng `grub2-mkconfig -o ...` và dùng `dnf reinstall grub2-efi-x64 shim-x64` cho UEFI thay vì `grub-install`.

---

## 1.5. Initramfs (thực hành thêm)

| Việc cần làm | Debian / Ubuntu | RHEL-family |
|--------------|-----------------|-------------|
| Tạo lại initramfs | `sudo update-initramfs -u` | `sudo dracut -f` |
| Xem nội dung | `lsinitramfs /boot/initrd.img-$(uname -r)` | `lsinitrd /boot/initramfs-$(uname -r).img` |
| Giải nén ra thư mục | `unmkinitramfs /boot/initrd.img-$(uname -r) /tmp/initrd` | `lsinitrd` hoặc `dracut --list-modules` |

Khi nào cần tạo lại initramfs: sau khi đổi driver/module, đổi cấu hình LVM/RAID/LUKS, hoặc initramfs bị hỏng.

---

## 1.6. Lệnh thực hành

### Nhóm A: Xem cấu hình GRUB

```bash
cat /etc/default/grub                    # cấu hình chính
ls /etc/grub.d/                          # các script sinh menu
ls /boot                                 # kernel, initramfs
ls /boot/grub                            # module, grub.cfg
sudo update-grub                         # sinh lại grub.cfg (Debian/Ubuntu)
```

### Nhóm B: Quan sát trạng thái boot

```bash
cat /proc/cmdline                        # tham số kernel đang chạy
uname -r                                 # phiên bản kernel
ls /sys/firmware/efi                     # tồn tại → đang boot UEFI; không có → BIOS
lsblk -f                                 # phân vùng, filesystem, điểm mount (ESP, /boot, /)
efibootmgr -v                            # các mục boot UEFI (cần root)
```

### Nhóm C: Phân tích boot với systemd

```bash
systemctl get-default                    # target mặc định
systemctl list-units --type=target       # các target đang hoạt động
systemd-analyze                          # tổng thời gian boot (firmware, loader, kernel, userspace)
systemd-analyze blame                    # service nào khởi động chậm nhất
systemd-analyze critical-chain           # chuỗi phụ thuộc gây chậm
```

### Nhóm D: Đọc log boot

```bash
journalctl -b                            # log lần boot hiện tại
journalctl -b -1                         # log lần boot trước
journalctl -b -p err                     # chỉ lỗi
journalctl --list-boots                  # danh sách các lần boot
dmesg | less                             # log kernel
dmesg --level=err,warn                   # chỉ lỗi và cảnh báo của kernel
```

### Nhóm E: Initramfs

```bash
lsinitramfs /boot/initrd.img-$(uname -r) | head -30
lsinitramfs /boot/initrd.img-$(uname -r) | grep -i ext4
```

---

## 1.7. Bài tập thực hành (Lab)

> Làm trên **VM**, có **snapshot** trước mỗi lab.

### Lab 1: Xác định kiểu boot (BIOS hay UEFI)

1. Chạy `ls /sys/firmware/efi`.
2. Chạy `lsblk -f` và tìm phân vùng FAT32 mount ở `/boot/efi`.
3. Chạy `efibootmgr -v` (nếu UEFI).

**Kết quả mong đợi:** Ghi lại được máy đang dùng BIOS hay UEFI, và liệt kê các phân vùng liên quan.

### Lab 2: Chỉnh timeout GRUB

1. Backup: `sudo cp /etc/default/grub /etc/default/grub.bak`
2. Sửa `GRUB_TIMEOUT=10` và đặt `GRUB_TIMEOUT_STYLE=menu`.
3. Chạy `sudo update-grub`.
4. Reboot và quan sát menu GRUB hiện 10 giây.

**Kết quả mong đợi:** Hiểu quy trình sửa file cấu hình → sinh lại `grub.cfg` → có hiệu lực.

### Lab 3: Quan sát log boot

1. Ghi lại `cat /proc/cmdline`.
2. Bỏ `quiet splash` khỏi `GRUB_CMDLINE_LINUX_DEFAULT`, chạy `update-grub`, reboot.
3. Quan sát log chạy trên màn hình.
4. So sánh `cat /proc/cmdline` trước và sau.

**Kết quả mong đợi:** Thấy được thông điệp kernel và systemd chi tiết.

### Lab 4: Sửa tham số kernel tạm thời

1. Tại menu GRUB nhấn `e`.
2. Thêm `systemd.unit=rescue.target` vào cuối dòng `linux`.
3. Nhấn `Ctrl+X` để boot.
4. Trong shell, chạy `systemctl get-default` và `systemctl list-units --type=target`.
5. Reboot lại bình thường.

**Kết quả mong đợi:** Hiểu thay đổi này không lưu lại, và cách vào chế độ cứu hộ.

### Lab 5: Boot vào `init=/bin/bash`

1. Tại menu GRUB nhấn `e`, thêm `init=/bin/bash` vào dòng `linux`.
2. Boot, chạy `mount -o remount,rw /` rồi thử tạo file.
3. Thoát: `exec /sbin/init` hoặc reboot cưỡng bức (`reboot -f`).

**Kết quả mong đợi:** Hiểu vì sao có quyền truy cập vật lý là có thể vượt qua đăng nhập, và vì sao cần đặt mật khẩu GRUB / mã hóa đĩa trong môi trường thực.

### Lab 6: Khám phá initramfs

1. `lsinitramfs /boot/initrd.img-$(uname -r) | head -50`
2. `unmkinitramfs /boot/initrd.img-$(uname -r) /tmp/initrd`
3. `ls /tmp/initrd` rồi tìm file `init`.
4. Đọc script `init` để hiểu trình tự.

**Kết quả mong đợi:** Thấy được initramfs thực chất chứa gì.

### Lab 7: Phân tích thời gian boot

1. `systemd-analyze`
2. `systemd-analyze blame | head -15`
3. `systemd-analyze critical-chain`
4. Xác định 3 service chậm nhất và giải thích mục đích của chúng.

### Lab 8: Mô phỏng hỏng GRUB và khôi phục (nâng cao)

1. Chụp snapshot VM.
2. Trong VM (BIOS/MBR): `sudo dd if=/dev/zero of=/dev/sda bs=446 count=1` (xóa boot code MBR, **không** xóa bảng phân vùng).
3. Reboot, quan sát lỗi.
4. Boot Live USB, thực hiện quy trình **chroot** ở mục 1.4 (Mức 3).
5. Reboot và xác nhận boot lại bình thường.

> ⚠️ Lệnh `dd` sai tham số có thể hủy dữ liệu. Chỉ chạy trên VM đã snapshot, kiểm tra kỹ tên thiết bị.

---

## 1.8. Xử lý sự cố nhanh

| Triệu chứng | Giai đoạn nghi ngờ | Hướng xử lý |
|-------------|--------------------|-------------|
| "No bootable device" / không vào GRUB | Firmware / boot sector / ESP | Kiểm tra thứ tự boot, `efibootmgr`, cài lại GRUB bằng chroot |
| `grub rescue>` | GRUB không tìm thấy `prefix` | Mức 2 ở mục 1.4 |
| Menu GRUB không hiện kernel mới | `grub.cfg` cũ | `sudo update-grub` |
| Màn hình đen sau khi chọn kernel | Kernel / driver đồ họa | Thêm `nomodeset` |
| `(initramfs)` shell, "cannot find root" | Initramfs / root fs | Kiểm tra `root=` hoặc UUID, `blkid`, tạo lại initramfs |
| `You are in emergency mode` | systemd (sau switch_root) | `journalctl -xb`, kiểm tra `/etc/fstab` |
| Boot rất chậm | systemd service | `systemd-analyze blame` |
| Kernel panic | Kernel / initramfs / driver | Boot kernel cũ từ "Advanced options", xem `dmesg`/`journalctl -b -1` |

---

## 1.9. Checklist tự đánh giá

Bạn đã nắm module khi có thể trả lời được mà không cần tra tài liệu:

- [ ] Vẽ lại được sơ đồ boot và nói mỗi giai đoạn làm gì.
- [ ] Giải thích BIOS khác UEFI ở chỗ nào, ESP là gì.
- [ ] Giải thích vì sao cần initramfs và `switch_root` làm gì.
- [ ] Nói được file nào nên sửa, file nào do hệ thống sinh ra (`/etc/default/grub` so với `/boot/grub/grub.cfg`).
- [ ] Biết ít nhất 5 tham số kernel và tác dụng của chúng.
- [ ] Phân biệt `grub>` và `grub rescue>`, biết cách xử lý mỗi loại.
- [ ] Biết cách khôi phục GRUB bằng Live USB + chroot.
- [ ] Biết dùng `systemd-analyze` và `journalctl -b` để điều tra boot.
- [ ] Biết lệnh cập nhật GRUB trên cả Debian/Ubuntu và RHEL-family.

---

## 1.10. Lưu ý quan trọng

1. **Không sửa trực tiếp `/boot/grub/grub.cfg`.** Mọi thay đổi sẽ bị ghi đè ở lần `update-grub` tiếp theo.
2. **Luôn backup** `/etc/default/grub` trước khi sửa.
3. **`update-grub` chỉ dùng trên Debian/Ubuntu.** Distro khác dùng `grub2-mkconfig` hoặc công cụ riêng.
4. **Không xóa kernel cũ cuối cùng** còn boot được. Giữ ít nhất một kernel dự phòng.
5. **Secure Boot:** trên UEFI có bật Secure Boot, bootloader và kernel module phải có chữ ký hợp lệ; tự biên dịch module hoặc kernel có thể bị chặn.
6. **Bảo mật vật lý:** `init=/bin/bash` và chỉnh sửa menu GRUB cho thấy ai có quyền truy cập console đều có thể vào hệ thống. Cân nhắc đặt mật khẩu GRUB và mã hóa đĩa (LUKS).

---

## Tài liệu tham khảo

- `man grub-install`, `man grub-mkconfig`, `man kernel-command-line`
- `man bootup` (mô tả quá trình boot của systemd)
- `man systemd-analyze`, `man journalctl`
- GNU GRUB Manual: https://www.gnu.org/software/grub/manual/grub/
- Ubuntu Wiki: *Grub2* và *Boot Repair*
