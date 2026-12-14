# Module 4. Linux Filesystem & FHS

**Mức ưu tiên:** Cao

**Mục tiêu học tập:** Sau module này bạn có thể:

- Phân biệt partition, filesystem, inode, block, journaling, mount point.
- Chọn filesystem phù hợp (ext4, XFS, Btrfs...).
- Hiểu cấu trúc thư mục chuẩn FHS và biết đặt/tìm file đúng chỗ.
- Phân biệt hard link và symbolic link.
- Chẩn đoán hết dung lượng và hết inode.

> ⚠️ **An toàn:** Các bài lab tạo/xóa file chỉ thực hiện trong thư mục thử nghiệm (ví dụ `~/lab4`). Không chạy `rm -rf` với đường dẫn có biến chưa kiểm tra.

---

## 4.1. Filesystem là gì?

**Filesystem (hệ thống tệp)** là cách hệ điều hành **tổ chức, lưu trữ và truy xuất dữ liệu** trên thiết bị lưu trữ. Nó quyết định: tên file, cấu trúc thư mục, quyền, thời gian, cách cấp phát không gian, cách khôi phục khi mất điện.

### Các loại filesystem cần biết

| Filesystem | Đặc điểm | Khi nào dùng |
|-----------|----------|--------------|
| **ext4** | Ổn định, trưởng thành, journaling, mặc định của Ubuntu/Debian. Có thể **grow và shrink** | Đa dụng, phổ biến nhất trên Linux |
| **XFS** | Hiệu năng tốt với file/volume lớn, nhiều luồng I/O. Mặc định RHEL/Rocky/Alma. Chỉ **grow, không shrink** | Server, lưu trữ dung lượng lớn, database |
| **Btrfs** | Copy-on-write, snapshot, subvolume, checksum, nén | Cần snapshot/quản lý volume linh hoạt (mặc định openSUSE, Fedora Workstation) |
| **FAT32** | Tương thích cực rộng (Windows, macOS, Linux, UEFI). Không có quyền Unix, file tối đa 4 GB | **ESP**, USB trao đổi |
| **exFAT** | Thay thế FAT32, không giới hạn 4 GB | USB/thẻ nhớ dung lượng lớn |
| **NTFS** | Của Windows; Linux đọc/ghi qua `ntfs-3g` hoặc driver kernel `ntfs3` | Đĩa dùng chung với Windows |
| **Swap** | **Không phải filesystem thông thường**; vùng hoán đổi bộ nhớ (xem Module 9) | Bộ nhớ ảo |

### Filesystem ảo (pseudo/virtual)

Không nằm trên đĩa, do kernel tạo trong RAM:

| Loại | Điểm mount | Nội dung |
|------|-----------|----------|
| `proc` | `/proc` | Thông tin process và kernel |
| `sysfs` | `/sys` | Thông tin thiết bị và driver |
| `devtmpfs` | `/dev` | File thiết bị |
| `tmpfs` | `/run`, `/dev/shm`, đôi khi `/tmp` | Dữ liệu tạm trong RAM, mất khi reboot |
| `cgroup2` | `/sys/fs/cgroup` | Giới hạn tài nguyên |

---

## 4.2. Các khái niệm

### Disk → Partition → Filesystem → Mount

```
Ổ đĩa vật lý (/dev/sda)
  └── Partition (/dev/sda1, /dev/sda2)       ← phân vùng
        └── Filesystem (ext4, xfs...)        ← định dạng
              └── Mount point (/, /home)     ← gắn vào cây thư mục
```

| Khái niệm | Giải thích |
|-----------|-----------|
| **Partition** | Một phần của đĩa được chia ra, kernel coi như thiết bị riêng (`/dev/sda1`) |
| **Filesystem** | Cấu trúc dữ liệu ghi lên partition để lưu file |
| **Mount point** | Thư mục dùng làm "cổng vào" của một filesystem. Linux **không dùng ký tự ổ đĩa** (C:, D:) mà tất cả hợp nhất trong **một cây thư mục** bắt đầu từ `/` |
| **Block** | Đơn vị cấp phát nhỏ nhất của filesystem (thường 4 KB). File 1 byte vẫn chiếm 1 block |
| **Inode** | Cấu trúc lưu **metadata** của file (xem bên dưới) |
| **Journaling** | Ghi nhật ký thay đổi trước khi áp dụng, giúp khôi phục nhanh và nhất quán sau mất điện |
| **Symbolic link** | File đặc biệt chứa **đường dẫn** trỏ tới file/thư mục khác |
| **Hard link** | **Tên thứ hai** cùng trỏ tới một inode |

### Inode

**Inode** (index node) là cấu trúc dữ liệu của filesystem, chứa mọi thông tin về một file **trừ tên file và nội dung**:

| Inode lưu | Ví dụ |
|-----------|-------|
| Loại file | thường, thư mục, link, socket, device |
| Quyền | `rwxr-xr--` |
| Chủ sở hữu | UID, GID |
| Kích thước | byte |
| Thời gian | atime, mtime, ctime |
| **Số hard link** | `link count` |
| Con trỏ tới block dữ liệu | vị trí nội dung |

- **Tên file** được lưu trong **thư mục** (thư mục là bảng ánh xạ *tên → số inode*).
- Mỗi inode có **số inode** duy nhất trong một filesystem.
- Số inode **cố định khi `mkfs`** (với ext4). Hết inode thì dù còn dung lượng vẫn **không tạo được file mới**.

```
Thư mục:   "a.txt" ─┐
           "b.txt" ─┴─► inode 1234 ──► [quyền, owner, size, link=2] ──► block dữ liệu
                        (hard link: 2 tên cùng inode)
```

### Journaling

| Chế độ ext4 | Ghi nhật ký gì | Đặc điểm |
|-------------|----------------|----------|
| `data=ordered` (mặc định) | Chỉ metadata, dữ liệu ghi trước | Cân bằng an toàn/hiệu năng |
| `data=writeback` | Chỉ metadata | Nhanh nhất, kém an toàn nhất |
| `data=journal` | Cả metadata và dữ liệu | An toàn nhất, chậm nhất |

Sau sự cố mất điện, filesystem có journal chỉ cần **replay journal** thay vì quét cả đĩa (`fsck` nhanh hơn rất nhiều).

### Hard link vs Symbolic link

| Tiêu chí | Hard link | Symbolic (soft) link |
|----------|-----------|----------------------|
| Bản chất | Thêm một tên trỏ tới **cùng inode** | File riêng (inode riêng) chứa **đường dẫn** |
| Lệnh | `ln file link` | `ln -s target link` |
| Khi xóa file gốc | Dữ liệu **vẫn còn** (chỉ giảm link count) | Link **bị hỏng** (dangling) |
| Qua filesystem khác | **Không** | **Có** |
| Link tới thư mục | **Không** (thông thường) | **Có** |
| Số inode | Giống file gốc | Khác file gốc |
| Kích thước | Bằng file gốc | Bằng độ dài đường dẫn |
| Dùng đường dẫn tương đối | Không áp dụng | Có, tính từ vị trí **của link** |

Dữ liệu chỉ thật sự bị giải phóng khi **link count = 0** và **không process nào còn mở nó**.

---

## 4.3. FHS: Filesystem Hierarchy Standard

FHS là chuẩn quy định **mỗi thư mục chứa loại dữ liệu gì**, giúp admin biết cần tìm/đặt file ở đâu.

| Đường dẫn | Chức năng | Ghi chú |
|-----------|-----------|---------|
| `/` | Root directory, gốc của cây thư mục | Khác với `/root` |
| `/etc` | File **cấu hình** của hệ thống và ứng dụng | Văn bản; nên backup |
| `/var` | Dữ liệu **thay đổi** khi hệ thống chạy | `/var/log`, `/var/lib`, `/var/cache`, `/var/spool`, `/var/www` |
| `/home` | Thư mục cá nhân của user | `/home/alice` |
| `/root` | Home của user root | Không nằm trong `/home` |
| `/boot` | File boot: kernel, initramfs, GRUB | Xem Module 1 |
| `/usr` | Chương trình, thư viện, tài liệu, **chỉ đọc** khi chạy bình thường | `/usr/bin`, `/usr/sbin`, `/usr/lib`, `/usr/share`, `/usr/local` |
| `/opt` | Phần mềm bổ sung/độc lập (thường của bên thứ ba) | `/opt/google/chrome` |
| `/tmp` | File tạm, **có thể bị xóa khi reboot** | Quyền `1777` (sticky bit) |
| `/dev` | File thiết bị | `/dev/sda`, `/dev/null`, `/dev/zero`, `/dev/tty` |
| `/proc` | Thông tin kernel và process (ảo) | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>` |
| `/sys` | Thông tin thiết bị và kernel (ảo) | `/sys/class/net` |
| `/run` | Dữ liệu runtime từ lúc boot (tmpfs) | PID file, socket |

### Các thư mục khác nên biết

| Đường dẫn | Chức năng |
|-----------|-----------|
| `/bin`, `/sbin`, `/lib`, `/lib64` | Trên distro hiện đại là **symlink** tới `/usr/bin`, `/usr/sbin`, `/usr/lib`... (**usr merge**) |
| `/usr/bin` | Lệnh cho mọi user |
| `/usr/sbin` | Lệnh quản trị hệ thống |
| `/usr/local` | Phần mềm admin tự cài (không do package manager) |
| `/mnt` | Mount tạm thủ công |
| `/media` | Mount tự động cho thiết bị rời (USB, CD) |
| `/srv` | Dữ liệu dịch vụ (web, FTP) |
| `/lost+found` | Nơi `fsck` đặt file phục hồi (ext4) |
| `/var/log` | Log (Module 8) |
| `/var/lib` | Dữ liệu trạng thái của ứng dụng (database, dpkg, docker...) |
| `/var/cache` | Cache có thể tạo lại |
| `/etc/systemd/system` | Unit file của admin (Module 2) |

### Các thiết bị đặc biệt trong `/dev`

| File | Ý nghĩa |
|------|---------|
| `/dev/null` | "Hố đen": mọi thứ ghi vào đều bị bỏ, đọc ra rỗng |
| `/dev/zero` | Nguồn vô hạn byte `0` |
| `/dev/random`, `/dev/urandom` | Nguồn số ngẫu nhiên |
| `/dev/tty`, `/dev/pts/*` | Terminal |
| `/dev/sdX`, `/dev/nvme0n1`, `/dev/vdX` | Ổ đĩa (SATA/SCSI, NVMe, virtio) |

### "Mọi thứ là file"

Trong Linux, thiết bị, socket, pipe, thông tin kernel đều được truy cập qua **giao diện file**. Vì vậy đọc `/proc/meminfo` hay ghi vào `/dev/null` dùng cùng lệnh như file thường.

### Vì sao `/proc` không giống thư mục thông thường?

- `/proc` là **filesystem ảo (procfs)**, **không nằm trên ổ đĩa**.
- Nội dung được **kernel tạo ra tức thời khi đọc**, không có dữ liệu lưu trữ. Hầu hết file có kích thước `0`.
- Phản ánh trạng thái **hiện tại** của kernel/process: mỗi process có thư mục `/proc/<PID>`; biến mất khi process kết thúc.
- Một số file cho phép **ghi để thay đổi tham số kernel** (`/proc/sys/...`, tương đương `sysctl`).
- Mất sạch sau reboot; không backup.

---

## 4.4. Lệnh thực hành

### Xem thiết bị, filesystem và dung lượng

```bash
lsblk                       # cây thiết bị khối
lsblk -f                    # kèm filesystem, UUID, điểm mount
df -h                       # dung lượng theo từng filesystem
df -hT                      # kèm loại filesystem
df -i                       # sử dụng INODE
du -sh /var/log             # tổng dung lượng một thư mục
du -h --max-depth=1 /var | sort -h      # dung lượng từng thư mục con
du -ah /var | sort -rh | head -n 10     # 10 mục lớn nhất
findmnt                     # cây mount
findmnt /                   # thông tin mount của /
findmnt -t ext4,xfs         # chỉ lọc theo loại
mount | column -t           # tất cả mount (ồn ào, gồm cả ảo)
```

### Xem thông tin file

```bash
stat /etc/passwd            # inode, quyền, thời gian, link count
file /etc/passwd            # xác định loại nội dung
ls -l /etc/passwd
ls -li /etc/passwd          # kèm số inode
ls -ld /tmp                 # thông tin chính thư mục (không liệt kê bên trong)
readlink -f /bin            # đường dẫn thật của symlink
realpath /bin/sh
```

Đọc output `stat`:

```
  File: /etc/passwd
  Size: 2800      Blocks: 8     IO Block: 4096   regular file
Device: 8,2       Inode: 1048695     Links: 1
Access: (0644/-rw-r--r--)  Uid: (0/root)   Gid: (0/root)
Access: 2026-12-14 ...   (atime: lần đọc cuối)
Modify: 2026-12-10 ...   (mtime: lần sửa nội dung)
Change: 2026-12-10 ...   (ctime: lần đổi metadata/inode)
```

### Tạo link

```bash
ln file.txt hard.txt        # hard link
ln -s file.txt soft.txt     # symbolic link
ln -s /etc/hosts ~/hosts    # symlink bằng đường dẫn tuyệt đối
```

### Thông tin chi tiết filesystem

```bash
sudo tune2fs -l /dev/sda2 | head -n 30    # ext4: block size, inode count, features
sudo xfs_info /                           # XFS (nếu / là xfs)
sudo dumpe2fs -h /dev/sda2                # ext4 (header)
```

### Tìm file

```bash
find / -xdev -type f -size +100M 2>/dev/null           # file > 100MB trên cùng filesystem
find /home -name "*.log"
find . -inum 1234                                      # theo số inode
find / -xdev -type l ! -exec test -e {} \; -print 2>/dev/null   # symlink hỏng
```

### Tìm kiếm trong hệ thống

```bash
which python3               # file thực thi trong PATH
type ls
whereis nginx
locate passwd               # cần mlocate/plocate
```

---

## 4.5. Bài tập thực hành (Lab)

### Lab 1: Liệt kê filesystem đang sử dụng

```bash
df -hT
lsblk -f
findmnt -t ext4,xfs,btrfs,vfat
findmnt -rn -o TARGET,FSTYPE,SOURCE | head
```

**Kết quả mong đợi:** Lập bảng: thiết bị → loại filesystem → điểm mount. Phân biệt filesystem thật (ext4/xfs) với ảo (tmpfs, proc, sysfs).

### Lab 2: Xác định phân vùng root

```bash
findmnt /
findmnt -n -o SOURCE /
df / 
lsblk -f | grep -E "/$"
```

**Kết quả mong đợi:** Biết root (`/`) nằm trên thiết bị nào (ví dụ `/dev/sda2` hoặc `/dev/mapper/vg-root`) và loại filesystem.

### Lab 3: Kiểm tra dung lượng ổ đĩa

```bash
df -h
df -i
free -h
```

**Kết quả mong đợi:** Đọc được `Size / Used / Avail / Use%` và phân biệt **dung lượng** (`df -h`) với **inode** (`df -i`).

### Lab 4: Xác định thư mục chiếm nhiều dung lượng

```bash
sudo du -h --max-depth=1 / 2>/dev/null | sort -rh | head -n 10
sudo du -h --max-depth=1 /var | sort -rh | head
sudo du -ah /var/log | sort -rh | head -n 10
```

Tùy chọn: `sudo apt install ncdu` rồi `sudo ncdu /var`.

**Kết quả mong đợi:** Tìm được "thủ phạm" chiếm dung lượng (thường là `/var/log`, `/var/lib`, `/home`). Dùng `-x` hoặc `--one-file-system` để không đi vào filesystem khác.

### Lab 5: Tạo hard link và symbolic link

```bash
mkdir -p ~/lab4 && cd ~/lab4
echo "hello" > original.txt
ln original.txt hard.txt
ln -s original.txt soft.txt
ls -li                              # so sánh số inode và link count
stat original.txt hard.txt soft.txt

# Sửa qua link
echo "them dong 2" >> hard.txt
cat original.txt soft.txt           # cả hai đều thấy thay đổi

# Xóa file gốc
rm original.txt
cat hard.txt                        # VẪN đọc được
cat soft.txt                        # LỖI: No such file or directory
ls -l                               # soft.txt hiển thị đỏ/hỏng

# Dọn dẹp
cd ~ && rm -r ~/lab4
```

**Kết quả mong đợi:**

- `original.txt` và `hard.txt` có **cùng số inode**, link count = 2.
- `soft.txt` có inode **khác**, trỏ tới tên `original.txt`.
- Sau khi xóa gốc: hard link còn dữ liệu, symlink hỏng.

### Lab 6: Giải thích inode (tự trình bày + chứng minh)

```bash
ls -i /etc/passwd
stat /etc/passwd
df -i /
sudo tune2fs -l $(findmnt -n -o SOURCE /) | grep -i -E "inode count|free inodes|block size"
```

Trả lời bằng lời của bạn:

1. Inode lưu những gì? (Gợi ý: metadata; **không** lưu tên file.)
2. Tên file nằm ở đâu? (Trong thư mục.)
3. Vì sao có thể hết chỗ dù `df -h` còn trống? (Hết inode.)

### Lab 7: Giải thích vì sao `/proc` không giống thư mục thường

```bash
findmnt /proc
ls -l /proc | head
cat /proc/meminfo | head -n 5
ls -l /proc/meminfo          # size = 0
cat /proc/self/status | head
echo $$ ; ls /proc/$$/       # thư mục của shell hiện tại
sleep 100 & ls /proc/$! ; kill $!; ls /proc/$!    # biến mất khi process chết
```

**Kết quả mong đợi:** Nhận ra loại filesystem là `proc`, file có size 0 nhưng đọc ra nội dung, thư mục `/proc/<PID>` biến mất khi process kết thúc.

### Lab bổ sung: Mô phỏng hết dung lượng/inode

**Hết inode** (dùng một ảnh đĩa nhỏ, không đụng filesystem thật):

```bash
dd if=/dev/zero of=/tmp/test.img bs=1M count=64
mkfs.ext4 -N 200 /tmp/test.img            # chỉ 200 inode
mkdir -p /tmp/testmnt
sudo mount -o loop /tmp/test.img /tmp/testmnt
df -h /tmp/testmnt ; df -i /tmp/testmnt
sudo bash -c 'cd /tmp/testmnt; for i in $(seq 1 300); do touch f$i || break; done'
df -h /tmp/testmnt ; df -i /tmp/testmnt    # IUse% = 100% nhưng dung lượng còn nhiều
sudo umount /tmp/testmnt
rm /tmp/test.img ; rmdir /tmp/testmnt
```

**File đã xóa nhưng dung lượng chưa giải phóng:**

```bash
sudo lsof +L1            # file đã xóa (link=0) nhưng còn process giữ mở
```

---

## 4.6. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| `No space left on device` nhưng `df -h` còn trống | **Hết inode** | `df -i`; tìm thư mục chứa nhiều file nhỏ: `for d in /*; do echo $d $(find $d -xdev \| wc -l); done` |
| `df` báo đầy nhưng `du` cộng lại ít hơn | File đã xóa còn process giữ mở | `sudo lsof +L1`, restart process đó |
| `df` đầy 100% ở `/var/log` | Log phình to | Xem Module 8: logrotate, `journalctl --vacuum-size` |
| `Read-only file system` | Lỗi đĩa làm kernel remount ro, hoặc mount `ro` | `dmesg -T \| tail`, `mount \| grep ' ro,'`, `fsck` khi unmounted |
| Symlink hiển thị đỏ | Đích không tồn tại | `readlink -f`, tạo lại đích hoặc sửa link |
| `Invalid cross-device link` | Hard link qua filesystem khác | Dùng `ln -s` |
| `Too many levels of symbolic links` | Symlink vòng | Kiểm tra bằng `namei -l` |
| File có tên kỳ lạ không xóa được | Ký tự đặc biệt | `ls -i` rồi `find . -inum N -delete` |

---

## 4.7. Checklist tự đánh giá

- [ ] Phân biệt disk, partition, filesystem, mount point.
- [ ] Nêu được 3 điểm khác nhau chính của ext4, XFS và Btrfs.
- [ ] Giải thích inode lưu gì, tên file lưu ở đâu.
- [ ] Giải thích journaling để làm gì.
- [ ] Phân biệt hard link và symlink và biết khi nào mỗi loại bị hỏng.
- [ ] Nói đúng chức năng của `/etc`, `/var`, `/usr`, `/opt`, `/tmp`, `/dev`, `/proc`, `/sys`, `/run`.
- [ ] Giải thích `/proc` là filesystem ảo.
- [ ] Dùng `df -h`, `df -i`, `du`, `lsblk -f`, `findmnt` thành thạo.
- [ ] Chẩn đoán được "hết dung lượng" so với "hết inode".

---

## 4.8. Lưu ý quan trọng

1. **Linux phân biệt chữ hoa/thường:** `File.txt` ≠ `file.txt`.
2. **Không `rm -rf` bừa.** Luôn kiểm tra đường dẫn và biến (`rm -rf "$DIR/"` khi `$DIR` rỗng sẽ thành `rm -rf /`).
3. **Không sửa/xóa thư mục hệ thống** (`/etc`, `/boot`, `/usr`, `/lib`) khi chưa hiểu tác dụng.
4. `/tmp` và `/run` **mất dữ liệu khi reboot**; không lưu dữ liệu quan trọng ở đó.
5. XFS **không thu nhỏ được**; cân nhắc trước khi chọn.
6. Không `fsck` trên filesystem **đang mount** (trừ khi chỉ đọc), có thể gây hỏng dữ liệu.
7. `du` chậm với thư mục khổng lồ, hãy giới hạn `--max-depth` và dùng `-x`.

---

## Tài liệu tham khảo

- `man hier` (mô tả cấu trúc thư mục), `man filesystems`, `man ln`, `man stat`, `man mount`
- Filesystem Hierarchy Standard: https://refspecs.linuxfoundation.org/fhs.shtml
