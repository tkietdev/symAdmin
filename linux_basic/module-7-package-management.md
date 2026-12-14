# Module 7. Package Management

**Mức ưu tiên:** Cao

**Mục tiêu học tập:** Sau module này bạn có thể:

- Hiểu package, repository, dependency và vai trò của package manager.
- Phân biệt công cụ cấp thấp (`dpkg`, `rpm`) và cấp cao (`apt`, `dnf`).
- Cài, cập nhật, gỡ, truy vấn, khóa phiên bản package trên cả hai họ distro.
- Cấu hình repository an toàn (có kiểm tra chữ ký GPG).
- Xử lý các lỗi thường gặp: lock, dependency hỏng, lỗi key.

> ⚠️ **An toàn:** Thực hành trên VM. Trước khi nâng cấp lớn (`full-upgrade`, `dist-upgrade`) hãy **snapshot** VM. Không thêm repository/PPA không rõ nguồn gốc vào máy production, và không dùng `curl ... | sudo bash` với script chưa kiểm tra.

---

## 7.1. Khái niệm

### Package manager là gì?

Package manager (trình quản lý gói) giúp **cài đặt, cập nhật, gỡ bỏ và theo dõi** phần mềm một cách nhất quán, thay vì tự tải về và chép file thủ công.

### Package chứa gì?

| Thành phần | Ví dụ |
|------------|-------|
| File chương trình, thư viện | `/usr/sbin/nginx` |
| File cấu hình mặc định | `/etc/nginx/nginx.conf` |
| Tài liệu, man page | `/usr/share/man/...` |
| Metadata | Tên, phiên bản, kiến trúc, mô tả, **dependency** |
| Script cài đặt | `preinst`, `postinst`, `prerm`, `postrm` (deb) / `%pre`, `%post` (rpm) |
| Unit systemd | `/lib/systemd/system/nginx.service` |

### Hai họ distro

| Họ | Distro tiêu biểu | Định dạng | Công cụ cấp thấp | Công cụ cấp cao |
|----|------------------|-----------|-------------------|------------------|
| **Debian** | Debian, Ubuntu, Mint | `.deb` | **dpkg** | **APT** (`apt`, `apt-get`, `apt-cache`) |
| **Red Hat** | RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora | `.rpm` | **rpm** | **DNF** (`dnf`; trước đây là `yum`) |

### Cấp thấp vs cấp cao

| | Cấp thấp (`dpkg`, `rpm`) | Cấp cao (`apt`, `dnf`) |
|---|--------------------------|------------------------|
| Làm việc với | **File gói cục bộ** (`.deb`, `.rpm`) | **Repository** trên mạng |
| Giải quyết dependency | **Không** (chỉ báo lỗi thiếu) | **Có**, tự tải và cài kèm |
| Cập nhật | Không | Có |
| Dùng khi | Cài file gói tải về, truy vấn thông tin gói | Việc quản lý hằng ngày |

### Repository

- **Repository (kho)** là nơi lưu trữ package kèm **chỉ mục (index)** để package manager tra cứu.
- Có mirror công khai (`archive.ubuntu.com`) hoặc kho nội bộ.
- Package manager tải **danh sách** package từ repo về máy (cache cục bộ). Nếu không làm mới danh sách, nó chỉ biết các phiên bản cũ.
- Repo được **ký bằng GPG**; package manager dùng khóa công khai để xác minh tính toàn vẹn và nguồn gốc.

### Dependency

- Package A cần package B (thư viện/công cụ) mới chạy được → **A phụ thuộc B**.
- Package manager tự động giải quyết (resolve) và cài toàn bộ chuỗi phụ thuộc.
- **Dependency hỏng / xung đột** xảy ra khi hai gói yêu cầu phiên bản khác nhau của cùng một thư viện, hoặc thiếu gói.

### Các nhóm gói trên Debian/Ubuntu

| Loại | Ý nghĩa |
|------|---------|
| `main` | Phần mềm tự do, do Canonical/Debian hỗ trợ |
| `universe` | Phần mềm tự do do cộng đồng duy trì |
| `restricted` | Driver độc quyền |
| `multiverse` | Phần mềm không tự do |
| `-security`, `-updates`, `-backports` | Các nhánh cập nhật bảo mật, sửa lỗi, bản mới backport |

---

## 7.2. Lệnh cần biết

### APT (Debian / Ubuntu)

```bash
sudo apt update                      # làm mới DANH SÁCH package từ repo (không nâng cấp gì)
sudo apt upgrade                     # nâng cấp các package đã cài (không gỡ package nào)
sudo apt full-upgrade                # nâng cấp, có thể cài thêm/gỡ để giải quyết dependency
sudo apt install nginx               # cài
sudo apt install nginx=1.24.0-2ubuntu7   # cài phiên bản cụ thể
sudo apt install ./pkg.deb           # cài file .deb cục bộ, TỰ giải quyết dependency
sudo apt remove nginx                # gỡ package, GIỮ file cấu hình
sudo apt purge nginx                 # gỡ package VÀ xóa file cấu hình
sudo apt autoremove                  # gỡ dependency không còn ai cần
sudo apt autoclean                   # xóa cache .deb cũ không còn dùng
sudo apt clean                       # xóa toàn bộ cache .deb đã tải
sudo apt reinstall nginx             # cài lại
```

**Truy vấn:**

```bash
apt show nginx                       # thông tin chi tiết gói (phiên bản, dependency, mô tả)
apt search nginx                     # tìm theo từ khóa
apt list --installed                 # các package đã cài
apt list --upgradable                # các package có bản mới
apt policy nginx                     # phiên bản cài / có sẵn, từ repo nào
apt-cache depends nginx              # package này cần gì
apt-cache rdepends nginx             # ai cần package này
apt download nginx                   # chỉ tải file .deb về thư mục hiện tại
```

**Khóa phiên bản (không cho nâng cấp):**

```bash
sudo apt-mark hold nginx
apt-mark showhold
sudo apt-mark unhold nginx
```

### dpkg (cấp thấp)

```bash
dpkg -l                              # liệt kê mọi package đã cài
dpkg -l | grep nginx
dpkg -L nginx                        # các FILE mà package đã cài
dpkg -S /usr/sbin/nginx              # file này thuộc package nào?
dpkg -s nginx                        # trạng thái và thông tin
dpkg -i pkg.deb                      # cài file .deb (KHÔNG tự giải quyết dependency)
dpkg -r nginx                        # gỡ (giữ config)
dpkg -P nginx                        # purge
dpkg --configure -a                  # hoàn tất cấu hình các gói bị dang dở
dpkg -c pkg.deb                      # xem nội dung file .deb
dpkg -I pkg.deb                      # xem thông tin file .deb
```

Ý nghĩa cột trạng thái ở `dpkg -l`:

| Ký hiệu | Ý nghĩa |
|---------|---------|
| `ii` | Đã cài đặt bình thường |
| `rc` | Đã gỡ nhưng còn file cấu hình (remove, chưa purge) |
| `un` | Chưa cài |
| `iU`, `iF` | Đang dang dở / lỗi |

### DNF / RPM (RHEL, Rocky, Alma, Fedora)

```bash
sudo dnf check-update                # kiểm tra bản mới (tương đương apt update + list --upgradable)
sudo dnf upgrade                     # nâng cấp (dnf update là bí danh)
sudo dnf install nginx
sudo dnf install ./pkg.rpm
sudo dnf remove nginx                # gỡ (config do rpm quyết định)
sudo dnf autoremove
sudo dnf clean all

dnf info nginx
dnf search nginx
dnf list installed
dnf provides /usr/sbin/nginx         # file này thuộc package nào (kể cả chưa cài)
dnf repolist                         # danh sách repo
dnf history                          # lịch sử giao dịch
sudo dnf history undo <ID>           # hoàn tác một giao dịch
sudo dnf versionlock add nginx       # khóa phiên bản (cần plugin versionlock)

rpm -qa                              # mọi package đã cài
rpm -qi nginx                        # thông tin
rpm -ql nginx                        # các file của package
rpm -qf /usr/sbin/nginx              # file thuộc package nào
rpm -qc nginx                        # các file cấu hình
rpm -ivh pkg.rpm                     # cài rpm cấp thấp
rpm -K pkg.rpm                       # kiểm tra chữ ký
```

### Bảng đối chiếu nhanh

| Tác vụ | APT / dpkg | DNF / rpm |
|--------|------------|-----------|
| Làm mới danh sách | `apt update` | tự làm mới; `dnf check-update` |
| Nâng cấp tất cả | `apt upgrade` | `dnf upgrade` |
| Cài | `apt install X` | `dnf install X` |
| Gỡ | `apt remove X` | `dnf remove X` |
| Gỡ + xóa cấu hình | `apt purge X` | (xử lý theo `.rpmsave`) |
| Gỡ phụ thuộc thừa | `apt autoremove` | `dnf autoremove` |
| Tìm | `apt search X` | `dnf search X` |
| Thông tin | `apt show X` | `dnf info X` |
| Đã cài | `dpkg -l`, `apt list --installed` | `rpm -qa`, `dnf list installed` |
| File của gói | `dpkg -L X` | `rpm -ql X` |
| File thuộc gói nào | `dpkg -S /path` | `rpm -qf /path` |
| Cài file cục bộ | `apt install ./x.deb` | `dnf install ./x.rpm` |
| Khóa phiên bản | `apt-mark hold X` | `dnf versionlock add X` |
| Xóa cache | `apt clean` | `dnf clean all` |
| Lịch sử | `/var/log/apt/history.log` | `dnf history` |

### `apt` và `apt-get`

- `apt` là giao diện **thân thiện cho người dùng tương tác** (có thanh tiến trình, màu sắc).
- `apt-get`/`apt-cache` **ổn định, ít thay đổi đầu ra** nên **nên dùng trong script**.

---

## 7.3. Kiến thức cần học

### Cấu hình Repository

**Debian/Ubuntu:**

| Đường dẫn | Nội dung |
|-----------|----------|
| `/etc/apt/sources.list` | Danh sách repo kiểu cũ (một dòng một repo) |
| `/etc/apt/sources.list.d/*.list` | Repo bổ sung kiểu cũ |
| `/etc/apt/sources.list.d/*.sources` | **Định dạng deb822** (Ubuntu 24.04 dùng `ubuntu.sources`) |
| `/etc/apt/keyrings/` | Nơi lưu khóa GPG của repo bên thứ ba (khuyến nghị) |
| `/var/lib/apt/lists/` | Danh sách package đã tải về |
| `/var/cache/apt/archives/` | File `.deb` đã tải |
| `/var/log/apt/history.log` | Lịch sử cài/gỡ |
| `/var/log/dpkg.log` | Log dpkg chi tiết |

Dòng kiểu cũ:

```
deb http://archive.ubuntu.com/ubuntu noble main universe
│   │                              │     └─ các component
│   │                              └─ codename (suite)
│   └─ URL mirror
└─ loại (deb = binary, deb-src = source)
```

Định dạng deb822 (`.sources`):

```
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

**Thêm repo bên thứ ba an toàn (ví dụ):**

```bash
# 1. Tải khóa GPG vào /etc/apt/keyrings (KHÔNG dùng apt-key, đã lỗi thời)
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://example.com/repo/key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/example.gpg
sudo chmod a+r /etc/apt/keyrings/example.gpg

# 2. Khai báo repo, gắn khóa bằng signed-by
echo "deb [signed-by=/etc/apt/keyrings/example.gpg] https://example.com/repo stable main" \
  | sudo tee /etc/apt/sources.list.d/example.list

# 3. Làm mới danh sách
sudo apt update
```

> `signed-by` chỉ cho phép khóa đó ký **riêng repo này**, an toàn hơn khóa toàn cục.

**RHEL-family:**

| Đường dẫn | Nội dung |
|-----------|----------|
| `/etc/yum.repos.d/*.repo` | Định nghĩa repo |
| `/etc/dnf/dnf.conf` | Cấu hình DNF |
| `/etc/pki/rpm-gpg/` | Khóa GPG |

```ini
[example]
name=Example Repo
baseurl=https://example.com/el9/$basearch/
enabled=1
gpgcheck=1
gpgkey=https://example.com/RPM-GPG-KEY-example
```

```bash
dnf repolist all
sudo dnf config-manager --set-enabled crb       # bật repo (cần dnf-plugins-core)
sudo dnf install epel-release                    # EPEL: gói bổ sung cho RHEL-family
```

### Các khái niệm cần nắm

| Khái niệm | Điểm chính |
|-----------|-----------|
| **Package installation** | Tải gói + dependency, giải nén file vào hệ thống, chạy script `postinst`, đăng ký trong database (`/var/lib/dpkg/`, `/var/lib/rpm/`) |
| **Package upgrade** | `update` làm mới danh sách; `upgrade` thực sự nâng phiên bản. Service thường được restart (hoặc chờ restart) |
| **Package removal** | `remove` giữ config; `purge` xóa cả config. Dependency thừa cần `autoremove` |
| **Local package** | Cài từ file `.deb`/`.rpm` đã tải. Ưu tiên `apt install ./x.deb` (giải quyết dependency) thay vì `dpkg -i` |
| **Repository configuration** | Thêm/bật/tắt repo, gắn khóa GPG, ưu tiên (pinning) |
| **Pinning / Hold** | Giữ phiên bản, ưu tiên repo (`/etc/apt/preferences.d/`) |
| **Cache** | `/var/cache/apt`, `/var/lib/apt/lists` có thể tốn dung lượng |
| **Tự động cập nhật bảo mật** | `unattended-upgrades` (Debian/Ubuntu), `dnf-automatic` (RHEL) |

### `apt update` và `apt upgrade`: khác nhau thế nào?

| | `apt update` | `apt upgrade` |
|---|--------------|---------------|
| Làm gì | **Tải danh sách** (metadata) package mới nhất từ repo về cache | **Nâng cấp** các package đã cài lên bản mới có trong danh sách |
| Thay đổi phần mềm đã cài? | **Không** | **Có** |
| Cần mạng? | Có | Có (tải file `.deb`) |
| Thứ tự | **Chạy trước** | Chạy **sau** `update` |
| Phân biệt | "Cập nhật *thông tin*" | "Cập nhật *phần mềm*" |
| `apt upgrade` có gỡ package không? | **Không**: không cài mới/gỡ để giải quyết dependency | `full-upgrade` mới làm được |

> Chạy `apt upgrade` mà không `apt update` trước = nâng cấp dựa trên danh sách **cũ**.

---

## 7.4. Bài tập thực hành (Lab)

> Dùng Ubuntu/Debian. Nội dung ghi chú RHEL ở cuối mỗi lab.

### Lab 1: Cập nhật package list

```bash
sudo apt update
apt list --upgradable | head
ls /var/lib/apt/lists | head
```

**Kết quả mong đợi:** Thấy dòng `Hit:`/`Get:` (kết nối tới repo) và cuối cùng báo "N packages can be upgraded". Danh sách upgradable được tạo ra mà chưa cài gì.
*RHEL:* `sudo dnf check-update`.

### Lab 2: Cài đặt Nginx

```bash
apt policy nginx                    # xem phiên bản sẽ cài và từ repo nào
apt show nginx
sudo apt install nginx
systemctl status nginx
curl -I http://localhost
```

**Kết quả mong đợi:** Nginx được cài, service tự chạy (trên Debian/Ubuntu), `curl` trả `HTTP/1.1 200 OK`. Thấy danh sách dependency kèm theo trong lúc cài.
*RHEL:* `sudo dnf install nginx && sudo systemctl enable --now nginx`.

### Lab 3: Kiểm tra package đã cài

```bash
dpkg -l | grep nginx
dpkg -s nginx
apt list --installed 2>/dev/null | grep nginx
apt policy nginx                    # Installed: ... / Candidate: ...
nginx -v
```

**Kết quả mong đợi:** Thấy trạng thái `ii`, phiên bản đã cài.
*RHEL:* `rpm -q nginx`, `dnf list installed nginx`.

### Lab 4: Xem các file được cài bởi Nginx

```bash
dpkg -L nginx | head -n 40
dpkg -L nginx | grep -E "^/etc"          # file cấu hình
dpkg -L nginx | grep -E "bin/"           # file thực thi
dpkg -S /usr/sbin/nginx                  # file này thuộc gói nào
dpkg -S /etc/nginx/nginx.conf
dpkg-query -W -f='${Conffiles}\n' nginx  # liệt kê conffiles
```

**Kết quả mong đợi:** Biết các thư mục package ghi vào: `/usr/sbin`, `/etc/nginx`, `/usr/share`, `/var/log/nginx`, `/lib/systemd/system/nginx.service`.
*RHEL:* `rpm -ql nginx`, `rpm -qc nginx`, `rpm -qf /usr/sbin/nginx`.

> Lưu ý: `dpkg -L nginx` có thể chỉ liệt kê gói meta (`nginx`) với ít file; các file thực tế nằm ở gói như `nginx-core` hoặc `nginx-common`. Dùng `apt-cache depends nginx` để lần theo.

### Lab 5: Gỡ cài đặt Nginx

**Gỡ nhưng giữ cấu hình (`remove`):**

```bash
sudo apt remove nginx
dpkg -l | grep nginx             # trạng thái rc (còn config)
ls /etc/nginx                    # còn
```

**Gỡ sạch (`purge`) và dọn dependency:**

```bash
sudo apt purge nginx nginx-common nginx-core
sudo apt autoremove
ls /etc/nginx                    # không còn (hoặc rỗng)
dpkg -l | grep nginx
```

**Kết quả mong đợi:** Phân biệt `remove` (giữ config, trạng thái `rc`) và `purge` (xóa config), hiểu vai trò của `autoremove`.
*RHEL:* `sudo dnf remove nginx`.

### Lab 6: Giải thích sự khác nhau giữa `apt update` và `apt upgrade`

Thực nghiệm:

```bash
sudo apt update
apt list --upgradable             # thấy danh sách, CHƯA có gì thay đổi
dpkg -l | wc -l                   # số gói đã cài (ghi lại)
sudo apt upgrade
dpkg -l | wc -l
apt list --upgradable             # còn lại những gói cần full-upgrade (nếu có)
tail -n 20 /var/log/apt/history.log
```

Viết bằng lời của bạn: `update` làm gì, `upgrade` làm gì, vì sao phải `update` trước, và `full-upgrade` khác `upgrade` ở điểm nào.

### Lab bổ sung

**1. Khóa phiên bản:**

```bash
sudo apt install nginx
sudo apt-mark hold nginx
apt-mark showhold
sudo apt upgrade                  # nginx bị giữ lại ("kept back")
sudo apt-mark unhold nginx
```

**2. Tìm gói chứa lệnh/tệp:**

```bash
dpkg -S $(which ls)               # ls thuộc coreutils
sudo apt install apt-file && sudo apt-file update
apt-file search bin/htop          # tìm gói chứa file chưa cài
```

**3. Cài từ file `.deb` cục bộ:**

```bash
cd /tmp && apt download htop
sudo apt install ./htop_*.deb       # nên dùng cách này thay vì dpkg -i
dpkg -c htop_*.deb | head
```

**4. Xem lịch sử và hoàn tác ý tưởng:**

```bash
less /var/log/apt/history.log
zcat -f /var/log/apt/history.log* | grep -E "Start-Date|Commandline|Install|Remove"
```

**5. Dọn cache:**

```bash
du -sh /var/cache/apt/archives /var/lib/apt/lists
sudo apt clean
```

**6. Kiểm tra repo đang dùng:**

```bash
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d/
cat /etc/apt/sources.list.d/ubuntu.sources 2>/dev/null
apt policy | head -n 30
```

---

## 7.5. Xử lý sự cố nhanh

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|-----------|
| `Could not get lock /var/lib/dpkg/lock-frontend` | Tiến trình khác đang dùng apt (cập nhật tự động) | Đợi; kiểm tra `ps aux \| grep -E 'apt\|dpkg\|unattended'`. Chỉ xóa lock khi **chắc chắn** không còn tiến trình |
| `dpkg was interrupted, you must manually run 'dpkg --configure -a'` | Lần cài trước bị ngắt | `sudo dpkg --configure -a` |
| `Unmet dependencies` / `broken packages` | Thiếu/xung đột dependency | `sudo apt --fix-broken install` |
| `E: Unable to locate package X` | Chưa `apt update`, sai tên, thiếu component (`universe`) | `sudo apt update`; kiểm tra `apt search`; bật component cần thiết |
| `NO_PUBKEY` / `The following signatures couldn't be verified` | Thiếu khóa GPG của repo | Thêm khóa đúng cách vào `/etc/apt/keyrings/` và dùng `signed-by` |
| `Release file is not valid yet` | Giờ hệ thống sai | `timedatectl`, bật NTP |
| `404 Not Found` khi tải | Mirror lỗi thời, phiên bản distro hết hỗ trợ (EOL) | Đổi mirror; kiểm tra distro còn hỗ trợ |
| `Hash Sum mismatch` | Cache hỏng hoặc mirror đang đồng bộ | `sudo rm -rf /var/lib/apt/lists/*; sudo apt update` |
| Hết dung lượng khi cài | `/var` hoặc `/boot` đầy (nhiều kernel cũ) | `sudo apt autoremove --purge`; `sudo apt clean` |
| `held broken packages` | Gói bị hold/pin xung đột | `apt-mark showhold`, bỏ hold hoặc điều chỉnh pinning |
| `dnf`: `Failed to download metadata` | Repo lỗi/mạng | `dnf clean all`, kiểm tra `baseurl`, proxy |
| `dnf`: `GPG check FAILED` | Khóa chưa import | `sudo rpm --import <khóa>`, kiểm tra `gpgkey=` |

**Quy trình gỡ lỗi dependency:**

```bash
sudo apt update
sudo apt --fix-broken install
sudo dpkg --configure -a
sudo apt -f install
apt policy <gói>             # xem phiên bản và repo nào cung cấp
apt-cache depends <gói>
```

---

## 7.6. Checklist tự đánh giá

- [ ] Giải thích package, repository, dependency.
- [ ] Phân biệt `dpkg` với `apt`, `rpm` với `dnf`.
- [ ] Giải thích chính xác `apt update` và `apt upgrade` khác nhau.
- [ ] Phân biệt `upgrade` với `full-upgrade`.
- [ ] Phân biệt `remove` với `purge`, và vai trò `autoremove`.
- [ ] Liệt kê file của một gói và tìm file thuộc gói nào (`dpkg -L`/`-S`, `rpm -ql`/`-qf`).
- [ ] Biết các file cấu hình repo ở cả hai họ distro.
- [ ] Thêm được repo bên thứ ba với khóa GPG đúng cách (`signed-by`).
- [ ] Cài file `.deb` cục bộ với dependency đầy đủ (`apt install ./x.deb`).
- [ ] Khóa phiên bản bằng `apt-mark hold` / `dnf versionlock`.
- [ ] Xử lý được lỗi lock, dependency hỏng, thiếu khóa GPG.

---

## 7.7. Lưu ý quan trọng

1. **Luôn `apt update` trước khi cài/nâng cấp.** Nếu không, bạn có thể cài phiên bản cũ hoặc gặp lỗi 404.
2. **Không bao giờ chạy hai package manager cùng lúc**; sẽ bị lock hoặc hỏng database.
3. **Không xóa file lock thủ công** (`/var/lib/dpkg/lock*`) trước khi chắc chắn không có tiến trình apt/dpkg nào đang chạy.
4. **Cẩn thận với repo/PPA bên thứ ba:** có thể thay thế gói hệ thống bằng bản không đáng tin. Chỉ thêm từ nguồn tin cậy, luôn dùng GPG và `signed-by`.
5. **Không dùng `apt-key`** (đã lỗi thời); dùng `/etc/apt/keyrings/` + `signed-by`.
6. **Ưu tiên `apt install ./file.deb`** thay vì `dpkg -i` để tự giải quyết dependency. Nếu đã dùng `dpkg -i` và lỗi: `sudo apt -f install`.
7. **Đọc kỹ danh sách gói sẽ bị gỡ** trước khi xác nhận `Y`, nhất là với `full-upgrade`, `autoremove`, `remove`.
8. **Trên production:** thử nâng cấp ở môi trường staging, snapshot trước, lên lịch cập nhật bảo mật (`unattended-upgrades`), và theo dõi service cần restart (`needrestart`).
9. **`purge` có thể xóa cấu hình quan trọng**; sao lưu `/etc/<gói>` nếu cần.
10. **Dọn dẹp định kỳ:** `autoremove --purge` (đặc biệt kernel cũ) và `clean` để tránh đầy `/boot`, `/var`.
11. Gỡ gói có thể kéo theo gỡ gói khác (do `Depends`); chú ý khi gỡ meta-package như `ubuntu-desktop`, `sudo`, `openssh-server`.

---

## Tài liệu tham khảo

- `man apt`, `man apt-get`, `man dpkg`, `man sources.list`, `man apt_preferences`
- `man dnf`, `man rpm`, `man dnf.conf`
- Ubuntu Server Guide: *Package management*
