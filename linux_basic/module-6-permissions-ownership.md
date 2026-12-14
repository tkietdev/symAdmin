# Module 6. Linux Permissions & Ownership

**Mức ưu tiên:** Rất quan trọng

**Mục tiêu học tập:** Sau module này bạn có thể:

- Đọc và đặt quyền bằng cả dạng ký hiệu (`rwx`) và dạng số (octal).
- Hiểu quyền trên **file** khác với quyền trên **thư mục**.
- Dùng `chmod`, `chown`, `chgrp`, `umask` đúng cách.
- Hiểu SUID, SGID, Sticky Bit và rủi ro bảo mật của chúng.
- Dùng ACL khi mô hình owner/group/others không đủ linh hoạt.
- Chẩn đoán lỗi `Permission denied`.

> ⚠️ **An toàn:** **Không bao giờ** chạy `chmod -R 777` hoặc `chown -R` trên `/`, `/etc`, `/usr`, `/home`... Đặc biệt `chmod -R` với đường dẫn sai có thể phá hỏng hệ thống. Thực hành trong thư mục thử nghiệm trên VM.

---

## 6.1. Permission cơ bản

### Ba nhóm đối tượng

| Nhóm | Ký hiệu | Ý nghĩa |
|------|---------|---------|
| **Owner** (user) | `u` | Chủ sở hữu file |
| **Group** | `g` | Group sở hữu file |
| **Others** | `o` | Tất cả những người còn lại |
| (Tất cả) | `a` | u + g + o |

Kiểm tra theo thứ tự: nếu bạn là owner → áp dụng quyền owner; **nếu không**, nếu thuộc group → áp dụng quyền group; còn lại → others. Hệ thống **dừng ở nhóm đầu tiên khớp**: owner bị `---` thì không được vào dù group có `rwx`. Riêng **root bỏ qua hầu hết kiểm tra này**.

### Ba quyền cơ bản

| Quyền | Ký hiệu | Giá trị | Trên **file** | Trên **thư mục** |
|-------|---------|---------|---------------|------------------|
| Read | `r` | **4** | Đọc nội dung | **Liệt kê** tên file bên trong (`ls`) |
| Write | `w` | **2** | Sửa nội dung | **Tạo, xóa, đổi tên** file bên trong (cần kèm `x`) |
| Execute | `x` | **1** | Chạy như chương trình/script | **Đi vào** (`cd`) và truy cập file bên trong theo tên |

> 🔑 **Điểm hay nhầm về thư mục:**
> - Quyền **xóa** một file phụ thuộc vào quyền `w` + `x` của **thư mục chứa nó**, **không** phải quyền của file.
> - Thư mục có `r` nhưng không có `x`: xem được tên file nhưng không đọc được nội dung/thuộc tính.
> - Thư mục có `x` nhưng không có `r`: không `ls` được, nhưng nếu biết chính xác tên file vẫn truy cập được.
> - Để truy cập `/a/b/c.txt` cần quyền `x` trên **mọi thư mục** `/`, `/a`, `/a/b`.

### Đọc output `ls -l`

```
-rwxr-xr-- 1 alice developers 1024 Dec 14 10:00 file.txt
│└┬┘└┬┘└┬┘   │     │
│ │  │  │    │     └─ group sở hữu
│ │  │  │    └─ owner
│ │  │  └─ others: r-- = 4
│ │  └─ group:  r-x = 5
│ └─ owner:  rwx = 7
└─ loại file
```

| Ký tự đầu | Loại |
|-----------|------|
| `-` | File thường |
| `d` | Thư mục |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `s` | Socket |
| `p` | Named pipe |

Ví dụ:

```
-rwxr-xr--   =  7 5 4   →   chmod 754 file.txt
```

### Bảng quy đổi nhanh

| Số | Ký hiệu | Số | Ký hiệu |
|----|---------|----|---------|
| 0 | `---` | 4 | `r--` |
| 1 | `--x` | 5 | `r-x` |
| 2 | `-w-` | 6 | `rw-` |
| 3 | `-wx` | 7 | `rwx` |

### Các mức quyền hay gặp

| Số | Dùng cho |
|----|----------|
| `644` | File thường (owner đọc/ghi, còn lại chỉ đọc) |
| `600` | File riêng tư (SSH private key, file chứa mật khẩu) |
| `755` | Script, chương trình, thư mục thông thường |
| `700` | Thư mục riêng tư (`~/.ssh`) |
| `750` | Thư mục dùng chung trong group, cấm others |
| `775` | Thư mục chia sẻ ghi trong group |
| `1777` | Thư mục dùng chung kiểu `/tmp` |

---

## 6.2. Các lệnh

### `chmod`

**Dạng số (octal):**

```bash
chmod 754 file.txt
chmod 600 ~/.ssh/id_rsa
chmod 700 ~/.ssh
chmod -R 750 /srv/project         # đệ quy (cẩn thận!)
```

**Dạng ký hiệu:**

```bash
chmod u+x script.sh               # thêm x cho owner
chmod g-w file.txt                # bớt w của group
chmod o-rwx file.txt              # bỏ mọi quyền của others
chmod a+r file.txt                # thêm r cho tất cả
chmod u=rwx,g=rx,o=r file.txt     # đặt chính xác
chmod g+s dir/                    # SGID
chmod +t dir/                     # sticky
```

**Mẹo: `X` (X hoa)** chỉ đặt `x` cho **thư mục** (và file đã có `x`), rất hữu ích khi đệ quy:

```bash
chmod -R u=rwX,g=rX,o= /srv/project    # thư mục có x, file thường không có x
```

### `chown` và `chgrp`

```bash
sudo chown alice file.txt              # đổi owner
sudo chown alice:developers file.txt   # đổi cả owner và group
sudo chown :developers file.txt        # chỉ đổi group
sudo chown -R alice:developers project/
chgrp developers file.txt              # đổi group (owner phải thuộc group đó, hoặc root)
```

| Ai được làm gì |  |
|---|---|
| Đổi **owner** | Chỉ **root** |
| Đổi **group** | Root, hoặc owner (nếu owner thuộc group đích) |
| Đổi **quyền** (`chmod`) | Root hoặc owner |

### `umask`

`umask` quyết định quyền **mặc định bị bỏ bớt** khi tạo file/thư mục mới.

- Quyền gốc: file `666`, thư mục `777`.
- Quyền kết quả = quyền gốc **trừ** umask (theo từng bit).

| umask | File mới | Thư mục mới | Dùng khi |
|-------|----------|-------------|----------|
| `022` (phổ biến) | `644` | `755` | Others đọc được |
| `002` | `664` | `775` | Làm việc nhóm (group ghi được); mặc định Ubuntu cho user có group riêng |
| `027` | `640` | `750` | Cấm others |
| `077` | `600` | `700` | Riêng tư tuyệt đối |

```bash
umask                    # xem giá trị hiện tại
umask 027                # đặt cho shell hiện tại
umask -S                 # dạng ký hiệu
# Đặt lâu dài: ~/.bashrc, /etc/profile, /etc/login.defs (UMASK)
```

> File thường **không** tự có `x` khi tạo mới, vì quyền gốc là `666` chứ không phải `777`.

### ACL

```bash
getfacl file                 # xem ACL
setfacl -m u:alice:rwx dir/  # thêm/sửa
setfacl -x u:alice dir/      # gỡ một mục
setfacl -b dir/              # xóa toàn bộ ACL
```

Cần gói `acl` (`sudo apt install acl`). Filesystem phải hỗ trợ ACL (ext4, XFS, Btrfs mặc định hỗ trợ).

### Công cụ chẩn đoán

```bash
namei -l /srv/project/data/file.txt     # quyền của TỪNG thành phần đường dẫn
id                                       # uid/gid/groups hiện tại
stat -c '%A %a %U:%G %n' file            # quyền dạng ký hiệu + số + owner:group
ls -ld /srv/project
find /srv -perm 777 -type f              # tìm file quyền 777
sudo -u alice test -r file && echo OK    # kiểm tra quyền của user khác
```

---

## 6.3. Special Permissions

| Permission | Số | Chức năng |
|------------|----|-----------|
| **SUID** (Set User ID) | `4` | File thực thi chạy với **effective UID của chủ sở hữu file** (không phải của người chạy) |
| **SGID** (Set Group ID) | `2` | File thực thi chạy với **effective GID của group sở hữu**. Trên **thư mục**: file/thư mục mới tạo bên trong **kế thừa group của thư mục** |
| **Sticky Bit** | `1` | Trên thư mục: chỉ **owner của file**, **owner của thư mục** hoặc root mới được xóa/đổi tên file trong đó |

### Cách hiển thị trong `ls -l`

| Vị trí | Ký hiệu | Ý nghĩa |
|--------|---------|---------|
| Ở chỗ `x` của owner | `s` | SUID + có `x` |
| | `S` | SUID nhưng **không có** `x` (thường là cấu hình sai/vô tác dụng) |
| Ở chỗ `x` của group | `s` / `S` | SGID tương tự |
| Ở chỗ `x` của others | `t` | Sticky + có `x` |
| | `T` | Sticky nhưng không có `x` |

```
-rwsr-xr-x 1 root root  /usr/bin/passwd      ← SUID (mọi user đổi được mật khẩu mình dù /etc/shadow chỉ root ghi)
drwxrwsr-x 2 alice developers  project/       ← SGID thư mục
drwxrwxrwt 15 root root  /tmp                 ← Sticky
```

### Đặt special permission

```bash
chmod 4755 file          # SUID  + 755
chmod u+s file
chmod 2755 directory     # SGID  + 755
chmod g+s directory
chmod 1777 directory     # Sticky + 777
chmod +t directory
chmod 6755 file          # SUID + SGID
```

Chữ số **đầu tiên** (thêm vào trước 3 chữ số thường) là special bits: `4` = SUID, `2` = SGID, `1` = sticky (cộng lại nếu nhiều bit).

### Ví dụ thực tế

| Ví dụ | Giải thích |
|-------|-----------|
| `/usr/bin/passwd` (SUID root) | User thường chạy nó và tạm có quyền root để ghi `/etc/shadow` |
| `/usr/bin/sudo` (SUID root) | Cho phép leo thang quyền có kiểm soát |
| `/tmp` (`1777`) | Ai cũng tạo file được, nhưng không xóa file của người khác |
| Thư mục dự án chung (`2775`, group `developers`) | File mới tự mang group `developers` |

### Tìm file SUID/SGID (kiểm tra bảo mật)

```bash
sudo find / -xdev -perm -4000 -type f 2>/dev/null     # SUID
sudo find / -xdev -perm -2000 -type f 2>/dev/null     # SGID
sudo find / -xdev -perm -1000 -type d 2>/dev/null     # sticky
```

> ⚠️ **Rủi ro:** SUID root trên chương trình có lỗi (hoặc cho phép thoát shell như `vim`, `find`, `bash`) = **leo thang đặc quyền**. Hãy rà soát định kỳ. Hệ điều hành **bỏ qua SUID trên script** (shell script), chỉ có hiệu lực với binary.

---

## 6.4. ACL (Access Control List)

ACL cho phép **cấp quyền chi tiết cho từng user/group cụ thể** mà không cần đổi owner/group chính, giải quyết hạn chế của mô hình chỉ có một owner, một group.

### Ví dụ

```bash
setfacl -m u:alice:rwx project/
getfacl project/
```

Kết quả:

```
# file: project/
# owner: root
# group: root
user::rwx
user:alice:rwx
group::r-x
mask::rwx
other::---
```

Dấu `+` xuất hiện ở cuối chuỗi quyền trong `ls -l` (`drwxrwx---+`) báo hiệu file có ACL.

### Các thao tác thường dùng

```bash
setfacl -m u:alice:rwx dir/               # user alice rwx
setfacl -m g:auditors:r-x dir/            # group auditors r-x
setfacl -m u:alice:rwx,g:ops:rx dir/      # nhiều mục
setfacl -R -m u:alice:rX dir/             # đệ quy
setfacl -d -m u:alice:rwx dir/            # DEFAULT ACL: áp dụng cho file MỚI tạo trong dir
setfacl -x u:alice dir/                   # gỡ mục của alice
setfacl -b dir/                           # gỡ toàn bộ ACL
getfacl -R dir/
getfacl a | setfacl --set-file=- b        # sao chép ACL
```

### Mask

- **Mask** là quyền **tối đa hiệu lực** cho mọi mục *ngoài owner và others* (user/group có tên và group sở hữu).
- Quyền hiệu lực = quyền mục ACL **AND** mask. Ví dụ `user:alice:rwx` nhưng `mask::r--` → alice chỉ có `r--` (`getfacl` ghi chú `#effective:r--`).
- Chạy `chmod g=...` trên file có ACL **thay đổi mask**, không phải quyền group thật. Đây là bẫy phổ biến.

### Default ACL

- Đặt trên **thư mục** bằng `-d`.
- File/thư mục tạo mới bên trong **kế thừa** ACL này.
- Khác với SGID (chỉ kế thừa group), default ACL kế thừa cả quyền cho user/group cụ thể.

### So sánh `chmod` và ACL

| Tiêu chí | `chmod` (owner/group/others) | ACL |
|----------|------------------------------|-----|
| Mức độ chi tiết | 3 đối tượng (một owner, một group, others) | Không giới hạn user/group cụ thể |
| Cấp riêng cho 1 user mà không đổi owner/group | Không | **Có** |
| Kế thừa cho file mới | Chỉ qua SGID (group) và umask | **Default ACL** |
| Độ phức tạp | Đơn giản, dễ kiểm tra | Phức tạp hơn, dễ quên ("quyền ẩn") |
| Hỗ trợ | Mọi filesystem Unix | Cần filesystem/mount hỗ trợ; một số công cụ sao lưu/copy có thể làm mất ACL (`cp -a`, `rsync -A`, `tar --acls`) |
| Hiển thị | `ls -l` đủ | Cần `getfacl` (`ls -l` chỉ báo `+`) |
| Khi nào dùng | Đa số trường hợp | Nhu cầu chia sẻ phức tạp, nhiều đối tượng khác nhau |

> Nguyên tắc: **dùng `chmod` + group trước**; chỉ dùng ACL khi thực sự cần ngoại lệ.

---

## 6.5. Bài tập thực hành (Lab)

> Chuẩn bị: tài khoản `alice`, `bob` và group `developers` từ Module 5; thêm `carol` làm user không thuộc `developers`:
>
> ```bash
> sudo useradd -m -s /bin/bash carol
> sudo apt install -y acl
> ```

### Lab 1: Tạo thư mục project

```bash
sudo mkdir /srv/project
ls -ld /srv/project
stat -c '%A %a %U:%G' /srv/project
```

**Kết quả mong đợi:** Thấy `drwxr-xr-x root root` (do umask 022).

### Lab 2: Chỉ owner có quyền đọc, ghi và thực thi

```bash
sudo chown alice:alice /srv/project
sudo chmod 700 /srv/project
ls -ld /srv/project             # drwx------ alice alice

# Kiểm tra bằng các user khác
sudo -u alice ls /srv/project && echo "alice: OK"
sudo -u bob   ls /srv/project   # Permission denied
```

**Kết quả mong đợi:** Chỉ alice truy cập được.

### Lab 3: Cấp quyền đọc cho group

```bash
sudo chgrp developers /srv/project
sudo chmod 750 /srv/project
ls -ld /srv/project             # drwxr-x--- alice developers

echo "tai lieu" | sudo -u alice tee /srv/project/readme.txt
sudo chmod 640 /srv/project/readme.txt

sudo -u bob cat /srv/project/readme.txt              # OK (bob thuộc developers)
sudo -u bob touch /srv/project/bob.txt               # Permission denied (group chỉ có r-x)
```

**Kết quả mong đợi:** bob đọc được, không tạo được file (thiếu `w` trên thư mục).

### Lab 4: Cấm others truy cập

```bash
sudo -u carol ls /srv/project              # Permission denied (others = ---)
sudo -u carol cat /srv/project/readme.txt  # Permission denied
namei -l /srv/project/readme.txt           # xem quyền từng cấp
```

**Kết quả mong đợi:** carol bị chặn ở thư mục `/srv/project` (thiếu `x`).

### Lab 5: Thay đổi owner và group

```bash
sudo chown bob /srv/project/readme.txt
sudo chown :alice /srv/project/readme.txt
sudo chown alice:developers /srv/project/readme.txt
ls -l /srv/project

# Thử đổi owner bằng user thường: sẽ thất bại
sudo -u alice chown bob /srv/project/readme.txt     # Operation not permitted
```

**Kết quả mong đợi:** Hiểu rằng chỉ root mới đổi được owner; xem cú pháp `owner:group`.

### Lab 6: Cấu hình SGID cho thư mục dùng chung

**Trước khi đặt SGID:**

```bash
sudo chmod 770 /srv/project
sudo -u alice touch /srv/project/a.txt
ls -l /srv/project/a.txt        # group = alice (primary group của alice)
```

**Đặt SGID:**

```bash
sudo chmod 2770 /srv/project
ls -ld /srv/project             # drwxrws--- (chữ s ở group)
sudo -u alice touch /srv/project/b.txt
sudo -u bob   touch /srv/project/c.txt
sudo -u alice mkdir /srv/project/sub
ls -l /srv/project              # file mới có group = developers
ls -ld /srv/project/sub         # thư mục con cũng có SGID (kế thừa 's')
```

**Kết quả mong đợi:** File/thư mục mới tạo mang group `developers`, thư mục con kế thừa SGID. Để cả group **ghi** được file của nhau, đặt thêm `umask 002` cho các user.

### Lab 7: Dùng ACL để cấp quyền riêng cho một user

carol không thuộc `developers`, cấp cho carol quyền đọc/ghi riêng:

```bash
sudo setfacl -m u:carol:rwx /srv/project
getfacl /srv/project
ls -ld /srv/project             # thấy dấu '+'

sudo -u carol touch /srv/project/carol.txt    # OK
sudo -u carol ls /srv/project                  # OK

# Default ACL: file mới tự có ACL cho carol
sudo setfacl -d -m u:carol:rwx /srv/project
sudo -u alice touch /srv/project/new.txt
getfacl /srv/project/new.txt

# Minh họa mask
sudo setfacl -m m::r-- /srv/project
getfacl /srv/project            # thấy "#effective:r--"
sudo setfacl -m m::rwx /srv/project

# Gỡ ACL
sudo setfacl -x u:carol /srv/project
sudo setfacl -b /srv/project
```

**Kết quả mong đợi:** carol truy cập được mà không phải đổi owner/group hay thêm vào `developers`. Hiểu mask và default ACL.

### Lab 8: Giải thích khác biệt giữa `chmod` và ACL

Viết lại bằng lời của bạn (3–5 câu), dựa trên các thực nghiệm ở Lab 6–7. Gợi ý ý chính:

1. `chmod` chỉ có 3 nhóm đối tượng; muốn thêm một user ngoại lệ phải đổi owner/group hoặc tạo group mới.
2. ACL cho thêm quyền cho **user/group cụ thể** mà không đổi sở hữu.
3. ACL có **mask** và **default ACL**; `chmod` lên group sẽ đổi mask.
4. ACL khó nhìn hơn (`ls -l` chỉ có dấu `+`), cần `getfacl`.

### Lab bổ sung

**Sticky bit:**

```bash
sudo mkdir /srv/shared && sudo chmod 777 /srv/shared
sudo -u alice touch /srv/shared/alice.txt
sudo -u bob rm /srv/shared/alice.txt          # bob XÓA ĐƯỢC (không có sticky)
sudo -u alice touch /srv/shared/alice.txt
sudo chmod +t /srv/shared
ls -ld /srv/shared                             # drwxrwxrwt
sudo -u bob rm /srv/shared/alice.txt           # Operation not permitted
```

**SUID (quan sát, không tạo SUID tự chế):**

```bash
ls -l /usr/bin/passwd /usr/bin/sudo
sudo find / -xdev -perm -4000 -type f 2>/dev/null | head -n 20
```

**umask:**

```bash
umask 077 && touch t1 && mkdir d1 && ls -ld t1 d1     # 600 / 700
umask 022 && touch t2 && mkdir d2 && ls -ld t2 d2     # 644 / 755
rm -r t1 t2 d1 d2
```

**Dọn dẹp:**

```bash
sudo rm -rf /srv/project /srv/shared
sudo userdel -r carol
```

---

## 6.6. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| `Permission denied` khi truy cập file sâu | Thiếu `x` trên một thư mục trong đường dẫn | `namei -l <đường-dẫn>` để tìm cấp bị chặn |
| Không `ls` được thư mục | Thiếu `r` trên thư mục | `chmod g+r dir` hoặc ACL |
| Không `cd` được | Thiếu `x` | `chmod +x dir` |
| Không tạo/xóa được file trong thư mục | Thiếu `w` (và `x`) trên **thư mục** | Cấp `w` cho thư mục, không phải cho file |
| Script `Permission denied` khi chạy | Thiếu `x`, hoặc mount `noexec` | `chmod +x`; kiểm tra `findmnt -o OPTIONS` |
| Vừa thêm vào group vẫn bị từ chối | Group chưa áp dụng ở phiên hiện tại | Đăng nhập lại hoặc `newgrp` |
| File mới tạo mang sai group trong thư mục chung | Thiếu SGID | `chmod g+s dir` |
| Thành viên group không sửa được file của nhau | umask 022 → file 644 | Dùng `umask 002` hoặc default ACL |
| ACL "không có hiệu lực" | Mask quá hẹp | `getfacl` xem `#effective`, `setfacl -m m::rwx` |
| ACL mất sau khi copy/backup | Công cụ không giữ ACL | `cp -a`, `rsync -aA`, `tar --acls` |
| SELinux/AppArmor chặn dù quyền đúng | Lớp bảo vệ bổ sung (RHEL: SELinux) | `ls -Z`, `ausearch -m avc -ts recent`, `restorecon`; xem `journalctl` |
| `Operation not permitted` dù là root | Thuộc tính `immutable` | `lsattr file`, `chattr -i file` |

---

## 6.7. Checklist tự đánh giá

- [ ] Đọc được `-rwxr-xr--` và đổi qua `754` và ngược lại.
- [ ] Giải thích đúng ý nghĩa `r`, `w`, `x` trên **thư mục**.
- [ ] Biết vì sao quyền xóa file phụ thuộc vào thư mục chứa nó.
- [ ] Dùng được `chmod` dạng số và dạng ký hiệu, biết `X` hoa.
- [ ] Dùng `chown`, `chgrp`; biết chỉ root đổi được owner.
- [ ] Tính được quyền kết quả từ `umask`.
- [ ] Giải thích SUID, SGID, Sticky và ví dụ thực tế (`passwd`, thư mục chung, `/tmp`).
- [ ] Nhận biết `s`/`S`, `t`/`T` trong `ls -l`.
- [ ] Dùng `setfacl`/`getfacl`, hiểu mask và default ACL.
- [ ] Giải thích khi nào chọn `chmod`, khi nào chọn ACL.
- [ ] Dùng `namei -l` để gỡ lỗi `Permission denied`.

---

## 6.8. Lưu ý quan trọng

1. **Không bao giờ `chmod 777`** như cách "sửa nhanh". Hãy tìm đúng quyền tối thiểu cần thiết.
2. **Cẩn thận với `-R`** (đệ quy), đặc biệt `chown -R`/`chmod -R` ở thư mục gốc, `/etc`, `/usr`, `/var`, home. Kiểm tra đường dẫn và biến trước khi chạy.
3. **File bí mật** (SSH key, token, `.env`): `600`; thư mục chứa: `700`. SSH từ chối key quá "mở" (`~/.ssh` phải `700`, private key `600`).
4. **Giảm thiểu SUID/SGID:** rà soát định kỳ (`find / -perm -4000`), không đặt SUID cho script, không đặt cho chương trình cho phép thoát ra shell.
5. **Dùng group** để chia sẻ, thay vì mở quyền cho others.
6. **SGID + umask 002** là cặp đôi chuẩn cho thư mục làm việc nhóm.
7. **Ghi chép ACL:** ACL là "quyền ẩn", cần tài liệu hóa để người sau không bỏ sót.
8. Trên RHEL-family, **SELinux** có thể chặn truy cập dù quyền Unix đúng. Hãy kiểm tra trước khi nới quyền.
9. `chmod` trên symlink có tác dụng với **đích**, không phải bản thân link.

---

## Tài liệu tham khảo

- `man chmod`, `man chown`, `man umask`, `man acl`, `man setfacl`, `man getfacl`
- `man 7 credentials`, `man namei`, `man chattr`
