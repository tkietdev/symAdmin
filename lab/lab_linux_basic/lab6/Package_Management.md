# Lab 06: Quản lý gói phần mềm: từ "cài đặt được" đến "quản lý đúng cách"

**Mục tiêu:** Nắm các lệnh `apt` cơ bản, hiểu khác biệt giữa `upgrade` và `full-upgrade`, `remove` và `purge`; chẩn đoán và sửa lỗi cài đặt (xung đột phụ thuộc, gói bị giữ lại, nguồn không nhất quán); quản lý kho lưu trữ và khóa GPG an toàn.

> **Môi trường:** Ubuntu 20.04 / 22.04 / 24.04, chạy trên VM. Lưu ý khác biệt về định dạng nguồn apt ở Ubuntu 24.04 (mục 3, bước 5).

---

## 1. `update` và `upgrade`

```bash
sudo apt update && sudo apt upgrade -y
```

- **`apt update`:** chỉ tải **chỉ mục gói** từ các kho đã cấu hình, không cài hay nâng cấp gì. Giống việc cập nhật "danh mục".
- **`apt upgrade`:** nâng cấp các gói đã cài lên bản mới, nhưng **không bao giờ xóa gói hiện có** hay cài thêm gói thay thế phức tạp. Nếu cần xóa gói khác để nâng cấp, gói đó bị bỏ qua và liệt kê trong mục "kept back".
- **`apt full-upgrade`:** như `upgrade` nhưng **được phép xóa gói** để hoàn tất nâng cấp (dùng khi thay đổi phụ thuộc).

> Trước khi `full-upgrade`, hãy đọc danh sách "sẽ bị gỡ bỏ" mà apt hiển thị, tránh mất gói ngoài ý muốn.

Mô phỏng an toàn, không thực thi: `apt -s full-upgrade` (`-s` = simulate).

---

## 2. `remove` và `purge`

- **`apt remove nginx`:** xóa chương trình, **giữ lại tệp cấu hình** (ví dụ `/etc/nginx/`). Cài lại sẽ có sẵn cấu hình cũ.
- **`apt purge nginx`:** xóa chương trình **và** cấu hình. Dùng khi muốn bắt đầu lại từ đầu hoặc không dùng nữa.
- **`apt autoremove`:** gỡ các gói phụ thuộc không còn ai cần.

**Kịch bản:** cấu hình nginx bị hỏng không sửa nổi. Làm sạch và cài lại nhanh hơn sửa mò:

```bash
sudo apt purge -y nginx nginx-common
sudo apt install -y nginx
```

---

## 3. Chẩn đoán khi cài đặt thất bại

Khi gặp `Unmet dependencies` hoặc `held broken packages`, làm lần lượt:

**Bước 1: Đọc đúng thông báo lỗi**

```bash
sudo apt install <package> 2>&1 | tee /tmp/apt-error.log
grep -E "^E:|^W:" /tmp/apt-error.log
```

Dòng bắt đầu bằng `E:` thường là nguyên nhân gốc.

**Bước 2: Sửa phụ thuộc tự động**

```bash
sudo apt --fix-broken install
```

**Bước 3: Kiểm tra gói bị giữ (hold)**

```bash
sudo apt-mark showhold
apt-cache policy <package-name>
# Nếu không cần giữ nữa:
sudo apt-mark unhold <package-name>
sudo apt install <package-name>
```

**Bước 4: Dùng aptitude cho phụ thuộc phức tạp**

```bash
sudo apt install aptitude
sudo aptitude install <package-name>
```

Aptitude đưa ra nhiều phương án giải quyết để bạn chọn (đọc kỹ trước khi đồng ý), thay vì chỉ từ chối.

**Bước 5: Kiểm tra tính nhất quán của nguồn**

Ubuntu 20.04/22.04 dùng định dạng cũ:

```bash
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d/
```

**Ubuntu 24.04** chuyển sang định dạng deb822, nguồn chính nằm ở `/etc/apt/sources.list.d/ubuntu.sources` và `sources.list` có thể gần như trống:

```bash
cat /etc/apt/sources.list.d/ubuntu.sources
```

Nếu trộn các nguồn của nhiều bản phát hành khác nhau (ví dụ cùng lúc có `focal` và `jammy`), rất dễ gây xung đột. Đảm bảo mọi nguồn trỏ về **cùng một codename** (kiểm tra bằng `lsb_release -cs`).

---

## 4. Quản lý kho lưu trữ

### Thêm PPA

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
```

PPA không được Ubuntu hỗ trợ chính thức; chỉ thêm PPA của nhà phát triển đáng tin cậy.

### Thêm kho bên thứ ba thủ công

```bash
# Nhập khóa GPG (cách hiện đại, thay cho apt-key đã lỗi thời)
curl -fsSL https://example.com/key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/example.gpg

# Tạo tệp nguồn
sudo nano /etc/apt/sources.list.d/example.list
```

Nội dung tệp `example.list` (đây là nội dung tệp, không phải lệnh shell):

```text
deb [signed-by=/usr/share/keyrings/example.gpg] https://example.com/repo stable main
```

```bash
sudo apt update
```

### Xóa PPA

```bash
sudo add-apt-repository -r ppa:user/ppa-name
sudo apt update
```

---

## 5. `apt` và `apt-get`: dùng cái nào trong script?

Ubuntu khuyến nghị: **`apt` cho tương tác trực tiếp, `apt-get` cho script**. Hai lệnh có cú pháp gần giống nhau, nhưng `apt` có đầu ra có thể thay đổi giữa các phiên bản (nó cảnh báo "does not have a stable CLI interface" khi dùng trong script).

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -q nginx
```

Hai tùy chọn có ý nghĩa **khác nhau**:

- `-y`: tự động trả lời "yes" cho các câu hỏi xác nhận.
- `-q` / `--quiet`: giảm lượng thông tin in ra (dùng `-qq` để giảm hơn nữa).

---

## 6. "kept back": có hai nguyên nhân khác nhau

Khi chạy `apt upgrade` đôi khi thấy:

```text
The following packages have been kept back:
```

**Nguyên nhân 1: thay đổi phụ thuộc.** Bản cập nhật cần cài gói mới hoặc gỡ gói cũ, mà `upgrade` không được phép. Giải pháp: xem trước bằng `apt -s full-upgrade`, rồi chạy `sudo apt full-upgrade` nếu chấp nhận thay đổi.

**Nguyên nhân 2: cập nhật theo giai đoạn (phased updates).** Ubuntu đẩy bản cập nhật cho một phần nhỏ máy trước, kiểm tra ổn định rồi mới mở rộng. Trường hợp này **không cần làm gì**: gói sẽ tự được nâng cấp khi đến lượt máy bạn. Cố cài ép bằng `apt install <package>` sẽ khiến bạn thành "người thử nghiệm" sớm.

Phân biệt: `apt -s full-upgrade` thấy gói được nâng cấp bình thường thì thường là nguyên nhân 1; nếu `full-upgrade` vẫn không đụng tới gói đó, nhiều khả năng là nguyên nhân 2.

Tắt phased updates (chỉ cho môi trường thử nghiệm). Tạo tệp `/etc/apt/apt.conf.d/99-Phased-Updates` với **nội dung** sau:

```text
Update-Manager::Always-Include-Phased-Updates true;
APT::Get::Always-Include-Phased-Updates true;
```

---

## 7. Bài tập tự kiểm tra

1. Cài `nginx`, sửa `/etc/nginx/nginx.conf` cố ý sai, `remove` rồi cài lại: cấu hình hỏng còn không? Lặp lại với `purge`.
2. Dùng `apt -s upgrade` và `apt -s full-upgrade`, so sánh danh sách.
3. Dùng `apt-mark hold nginx`, thử `apt upgrade`, sau đó `unhold`.
4. Chạy `apt-cache policy nginx` và đọc ý nghĩa các trường `Installed`, `Candidate`, bảng phiên bản.
5. Dùng `apt list --upgradable` để xem gói nào có bản mới.

---

## 8. Dọn dẹp

```bash
sudo apt purge -y nginx nginx-common aptitude
sudo apt autoremove -y
sudo apt-mark unhold nginx 2>/dev/null
sudo rm -f /etc/apt/apt.conf.d/99-Phased-Updates
```
