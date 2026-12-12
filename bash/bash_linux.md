# Hướng dẫn các lệnh Bash thông dụng

Bash là shell mặc định trên hầu hết hệ thống Linux và macOS. Tài liệu này đi từ lệnh cơ bản đến scripting, mỗi lệnh đều có ví dụ để bạn chạy thử.

> **Ký hiệu cảnh báo:** các mục đánh dấu ⚠️ là lệnh có thể xóa dữ liệu, đổi quyền hoặc làm hỏng hệ thống nếu dùng sai. Hãy đọc kỹ trước khi chạy.

## Mục lục

1. [Lệnh cơ bản](#1-lệnh-cơ-bản)
2. [Pipe và Redirection](#2-pipe-và-redirection)
3. [Xử lý văn bản](#3-xử-lý-văn-bản)
4. [Giám sát hệ thống](#4-giám-sát-hệ-thống)
5. [Mạng](#5-mạng)
6. [Nén và giải nén](#6-nén-và-giải-nén)
7. [Phân quyền file](#7-phân-quyền-file)
8. [Scripting](#8-scripting)
9. [Tổng hợp cảnh báo an toàn](#9-tổng-hợp-cảnh-báo-an-toàn)

---

## 1. Lệnh cơ bản

Các lệnh dùng để thao tác với file và thư mục.

| Lệnh | Chức năng |
|------|-----------|
| `ls` | Liệt kê nội dung thư mục |
| `cd` | Chuyển thư mục hiện tại |
| `pwd` | In đường dẫn thư mục hiện tại |
| `echo` | In một dòng văn bản hoặc giá trị biến |
| `cat` | Nối và hiển thị nội dung file |
| `cp` | Sao chép file và thư mục |
| `mv` | Di chuyển hoặc đổi tên |
| `rm` | Xóa file hoặc thư mục |
| `touch` | Tạo file rỗng hoặc cập nhật thời gian file |
| `mkdir` | Tạo thư mục mới |

### ls: liệt kê nội dung thư mục

```bash
ls            # liệt kê file thường
ls -l         # dạng danh sách chi tiết (quyền, chủ sở hữu, dung lượng, ngày sửa)
ls -a         # hiện cả file ẩn (tên bắt đầu bằng dấu chấm)
ls -lah       # chi tiết + file ẩn + dung lượng dễ đọc (KB, MB)
```

### cd: chuyển thư mục

```bash
cd /var/log      # đường dẫn tuyệt đối
cd projects      # đường dẫn tương đối
```

Các tên thư mục đặc biệt (không phải option) có thể dùng làm đối số cho `cd`:

| Cách dùng | Ý nghĩa |
|-----------|---------|
| `cd ..` | Lên một cấp thư mục |
| `cd ~` | Về thư mục home |
| `cd -` | Quay lại thư mục trước đó |
| `cd /` | Về thư mục gốc |

### pwd: xem vị trí hiện tại

```bash
pwd                        # in đường dẫn đầy đủ, ví dụ /home/user/projects
basename "$(pwd)"          # chỉ lấy tên thư mục hiện tại, ví dụ projects
```

### echo: in văn bản hoặc biến

```bash
echo "Hello, World!"
echo -n "Hello, "          # -n: không xuống dòng ở cuối
echo "World!"
echo "Người dùng: $USER"   # in giá trị biến môi trường
echo -e "Dòng 1\nDòng 2"   # -e: diễn giải ký tự escape như \n
```

> **Lưu ý:** `echo -e` hoạt động trong Bash nhưng không nhất quán giữa các shell (ví dụ `sh` trên một số hệ thống). Nếu cần chạy ổn định, hãy dùng `printf "Dòng 1\nDòng 2\n"`.

### cat: xem và nối file

```bash
cat poem.txt                     # hiển thị nội dung file
cat part1.txt part2.txt > poem.txt   # nối hai file vào poem.txt
```

> ⚠️ `>` sẽ **ghi đè** `poem.txt` nếu file đã tồn tại. Xem thêm ở phần [Redirection](#2-pipe-và-redirection).

### cp: sao chép

```bash
cp cat.jpg kitten.jpg        # sao chép file
cp -r photos backup          # -r: sao chép cả thư mục và nội dung bên trong
cp -i a.txt b.txt            # -i: hỏi trước khi ghi đè
ls backup                    # kiểm tra kết quả
```

> ⚠️ `cp` ghi đè file đích mà không hỏi nếu bạn không dùng `-i`.

### mv: di chuyển và đổi tên

```bash
mv draft.txt final.txt       # đổi tên
mv final.txt archive/        # di chuyển vào thư mục archive
mv -i a.txt b.txt            # hỏi trước khi ghi đè
ls archive
```

> ⚠️ `mv` cũng ghi đè file đích mà không cảnh báo. Dùng `-i` để an toàn hơn.

### rm: xóa

```bash
rm old.txt            # xóa một file
rm -i *.tmp           # hỏi xác nhận từng file
rm -r tmp             # xóa thư mục và toàn bộ nội dung bên trong
rmdir empty_folder    # chỉ xóa được thư mục rỗng (an toàn hơn)
```

> ⚠️ **`rm` xóa vĩnh viễn, không có thùng rác.** Hãy luôn kiểm tra bằng `ls` trước.
> Ví dụ: chạy `ls *.log` để xem những file nào khớp, rồi mới chạy `rm *.log`.
> **Tuyệt đối không chạy** `rm -rf /` hoặc `rm -rf ~`, và hãy kiểm tra kỹ biến trong lệnh như `rm -rf "$DIR"/*` (nếu `$DIR` rỗng, lệnh sẽ thành `rm -rf /*`).

### touch: tạo file rỗng hoặc cập nhật thời gian

```bash
touch index.html style.css       # tạo hai file rỗng nếu chưa tồn tại
touch -c draft.txt               # -c: không tạo file mới nếu chưa tồn tại
touch notes/todo.txt             # thư mục notes phải tồn tại trước
```

### mkdir: tạo thư mục

```bash
mkdir notes
mkdir -p projects/web/css        # -p: tạo luôn các thư mục cha còn thiếu
touch notes/todo.txt notes/ideas.txt
ls notes
```

### find: tìm file

`find` tìm trong một thư mục và tất cả thư mục con của nó các file hoặc thư mục khớp với điều kiện.

```bash
find . -name "*.log" -type f          # tìm file .log trong thư mục hiện tại
find /var/log -name "*.log" -mtime -1 # file .log sửa trong vòng 1 ngày
find . -type d -name "node_modules"   # tìm thư mục tên node_modules
find . -size +100M                    # file lớn hơn 100 MB
```

> ⚠️ Tránh dùng `-delete` hoặc `-exec rm {} \;` khi chưa chạy thử lệnh `find` đó mà không có phần xóa để kiểm tra kết quả.

### man: đọc hướng dẫn

```bash
man ls          # xem hướng dẫn đầy đủ của lệnh ls (nhấn q để thoát)
ls --help       # xem tóm tắt nhanh
```

### alias: tạo lệnh tắt

Alias cho phép đặt một từ khóa ngắn thay cho lệnh dài hoặc hay dùng.

```bash
alias ll='ls -lah'
alias gs='git status'
alias           # xem tất cả alias hiện có
unalias ll      # xóa alias
```

Trong **script** (không phải terminal tương tác), alias mặc định bị tắt, cần bật bằng `shopt`:

```bash
#!/bin/bash
shopt -s expand_aliases
alias say='echo You said:'
say hello
unalias say
```

> Để alias được giữ lại sau khi đóng terminal, thêm dòng `alias ...` vào file `~/.bashrc`.

---

## 2. Pipe và Redirection

Đây là nền tảng của Bash: kết nối các lệnh nhỏ thành quy trình xử lý lớn.

### Ba luồng dữ liệu chuẩn

| Luồng | Số | Mô tả |
|-------|----|-------|
| `stdin` | 0 | Dữ liệu vào (mặc định là bàn phím) |
| `stdout` | 1 | Kết quả bình thường (mặc định là màn hình) |
| `stderr` | 2 | Thông báo lỗi (mặc định là màn hình) |

### Redirection: chuyển hướng luồng

```bash
ls > files.txt              # ghi stdout vào file (GHI ĐÈ)
ls >> files.txt             # nối thêm vào cuối file
sort < names.txt            # lấy stdin từ file
ls /khong-ton-tai 2> err.txt        # ghi riêng lỗi vào err.txt
ls /home /khong-ton-tai > out.txt 2> err.txt   # tách kết quả và lỗi
command > all.txt 2>&1      # gộp cả stdout và stderr vào một file
command > /dev/null 2>&1    # bỏ hết mọi output
```

> ⚠️ `>` ghi đè nội dung cũ mà không hỏi. Dùng `>>` nếu muốn nối thêm. Để Bash chặn ghi đè, bật `set -o noclobber`.

### Pipe `|`: đưa output của lệnh này làm input của lệnh kia

```bash
ls -l | less                          # xem danh sách dài, cuộn từng trang
cat access.log | grep "404" | wc -l   # đếm số dòng chứa "404"
ps aux | grep nginx                   # tìm tiến trình nginx
history | tail -n 20                  # 20 lệnh gần nhất
du -sh * | sort -h | tail -n 5        # 5 thư mục/file lớn nhất
```

### tee: vừa xem vừa lưu

```bash
ls -l | tee list.txt           # in ra màn hình và ghi vào list.txt
ls -l | tee -a list.txt        # -a: nối thêm thay vì ghi đè
```

### xargs: biến output thành đối số của lệnh khác

```bash
find . -name "*.tmp" | xargs ls -l          # xem trước các file .tmp
find . -name "*.log" -print0 | xargs -0 wc -l   # an toàn với tên file có khoảng trắng
```

> ⚠️ Không chạy `xargs rm` mà chưa kiểm tra danh sách bằng `xargs ls` hoặc `echo` trước.

### Nối lệnh có điều kiện

```bash
mkdir build && cd build        # && : chạy lệnh sau nếu lệnh trước thành công
cat config.txt || echo "Không tìm thấy file"   # || : chạy lệnh sau nếu lệnh trước thất bại
cd /tmp; ls                    # ; : chạy lần lượt, bất kể kết quả
```

### Biến môi trường, PATH và sudo

```bash
echo $HOME                    # thư mục home
echo $PATH                    # danh sách thư mục chứa lệnh thực thi
export EDITOR=nano            # tạo biến môi trường cho tiến trình con
export PATH="$PATH:$HOME/bin" # thêm thư mục vào PATH
env                           # liệt kê mọi biến môi trường
sudo apt update               # chạy lệnh với quyền quản trị
```

> ⚠️ `sudo` cho phép lệnh chạy với quyền root. Chỉ dùng với lệnh bạn hiểu rõ, và đừng dán lệnh `sudo` từ nguồn không đáng tin.

### history và less

```bash
history            # xem lịch sử lệnh
!!                 # chạy lại lệnh vừa rồi
Ctrl + R           # tìm kiếm ngược trong lịch sử
less file.txt      # đọc file dài (phím q thoát, / để tìm kiếm)
```

---

## 3. Xử lý văn bản

### grep: tìm mẫu văn bản

```bash
grep "error" app.log              # dòng chứa "error"
grep -rn "error" logs/            # -r: tìm đệ quy trong thư mục, -n: hiện số dòng
grep -i "warning" app.log         # -i: không phân biệt hoa thường
grep -v "DEBUG" app.log           # -v: loại các dòng khớp
grep -c "404" access.log          # -c: đếm số dòng khớp
grep -E "error|fail" app.log      # -E: dùng regex mở rộng
```

### awk: xử lý dữ liệu theo cột

`awk` là ngôn ngữ quét mẫu và xử lý văn bản.

```bash
awk '{print $1}' access.log                 # in cột đầu tiên của mỗi dòng
awk -F: '{print $1, $3}' /etc/passwd        # -F: đặt dấu phân cách là ':'
awk '$3 > 100 {print $1}' data.txt          # chỉ in dòng có cột 3 lớn hơn 100
awk '{sum += $2} END {print sum}' sales.txt # tính tổng cột 2
```

### sed: chỉnh sửa luồng văn bản

`sed` (stream editor) thực hiện biến đổi cơ bản trên dữ liệu đầu vào (file hoặc pipe).

```bash
sed 's/cat/dog/' pets.txt           # thay "cat" đầu tiên mỗi dòng bằng "dog"
sed 's/cat/dog/g' pets.txt          # g: thay tất cả
sed -n '5,10p' file.txt             # chỉ in dòng 5 đến 10
sed '/^#/d' config.txt              # xóa các dòng bắt đầu bằng #
sed -i.bak 's/old/new/g' file.txt   # sửa trực tiếp trong file, tạo bản sao lưu file.txt.bak
```

> ⚠️ `sed -i` sửa file tại chỗ. Hãy dùng `-i.bak` để giữ bản sao lưu.

### cut: cắt cột

```bash
cut -d',' -f1,3 data.csv        # lấy cột 1 và 3 của file CSV
cut -c1-10 file.txt             # lấy 10 ký tự đầu mỗi dòng
```

### sort: sắp xếp

```bash
sort names.txt            # sắp xếp theo thứ tự chữ cái
sort -n numbers.txt       # sắp xếp theo giá trị số
sort -r names.txt         # đảo ngược thứ tự
sort -u names.txt         # sắp xếp và loại dòng trùng
sort -t, -k2 -n data.csv  # sắp xếp CSV theo cột 2 (số)
```

### head và tail: xem đầu và cuối file

```bash
head file.txt             # 10 dòng đầu
head -n 5 file.txt        # 5 dòng đầu
tail file.txt             # 10 dòng cuối
tail -n 20 file.txt       # 20 dòng cuối
tail -f app.log           # theo dõi file log theo thời gian thực (Ctrl+C để dừng)
```

### wc: đếm

```bash
wc file.txt               # số dòng, số từ, số byte
wc -l file.txt            # chỉ đếm dòng
wc -w file.txt            # chỉ đếm từ
ls | wc -l                # đếm số file trong thư mục
```

### uniq: loại dòng trùng liên tiếp

`uniq` chỉ loại các dòng trùng **nằm cạnh nhau**, nên thường phải `sort` trước.

```bash
sort names.txt | uniq               # loại trùng
sort names.txt | uniq -c            # đếm số lần xuất hiện
sort names.txt | uniq -d            # chỉ in các dòng bị trùng
```

### tr: thay hoặc xóa ký tự

```bash
echo "hello" | tr 'a-z' 'A-Z'       # chuyển thành chữ hoa: HELLO
echo "a   b    c" | tr -s ' '       # -s: gộp các ký tự lặp thành một: a b c
echo "hello123" | tr -d '0-9'       # -d: xóa chữ số: hello
```

### diff: so sánh file

```bash
diff old.txt new.txt          # liệt kê các dòng khác nhau
diff -u old.txt new.txt       # định dạng unified, dễ đọc hơn
diff -r dir1 dir2             # so sánh hai thư mục
```

---

## 4. Giám sát hệ thống

```bash
ps                         # tiến trình của terminal hiện tại
ps aux                     # tất cả tiến trình đang chạy
ps aux | grep python       # tìm tiến trình Python

top                        # xem tiến trình theo thời gian thực (q để thoát)

df -h                      # dung lượng các ổ đĩa (-h: dễ đọc)
du -sh *                   # dung lượng từng file/thư mục trong thư mục hiện tại
du -sh /var/log            # tổng dung lượng một thư mục

free -h                    # bộ nhớ RAM đã dùng và còn trống
uptime                     # hệ thống đã chạy bao lâu, mức tải trung bình
```

### kill: kết thúc tiến trình

```bash
kill 1234            # gửi tín hiệu TERM (kết thúc nhẹ nhàng) tới PID 1234
kill -9 1234         # gửi SIGKILL, ép dừng ngay lập tức
pkill firefox        # dừng theo tên tiến trình
```

> ⚠️ `kill -9` không cho tiến trình cơ hội dọn dẹp hoặc lưu dữ liệu. Hãy thử `kill` thường trước. Kiểm tra kỹ PID bằng `ps` để tránh dừng nhầm tiến trình quan trọng.

---

## 5. Mạng

```bash
ping -c 4 google.com               # gửi 4 gói ICMP để kiểm tra kết nối
curl https://example.com           # in nội dung trang ra màn hình
curl -o page.html https://example.com   # lưu vào file
curl -I https://example.com        # chỉ lấy HTTP header
curl -X POST -d "name=An" https://example.com/api   # gửi request POST

wget https://example.com/file.zip  # tải file về
wget -c https://example.com/big.iso # -c: tiếp tục tải dở

ssh user@192.168.1.10              # kết nối tới máy từ xa
ssh -p 2222 user@example.com       # dùng cổng khác 22

scp file.txt user@host:/home/user/         # gửi file lên máy từ xa
scp user@host:/var/log/app.log ./          # tải file từ máy từ xa
scp -r folder user@host:/home/user/        # gửi cả thư mục

rsync -av source/ backup/                  # đồng bộ, chỉ chép phần thay đổi
rsync -avz folder/ user@host:/backup/      # đồng bộ qua mạng có nén
rsync -av --dry-run source/ backup/        # chạy thử, chưa thay đổi gì
```

> ⚠️ **Cẩn thận với `curl ... | bash`:** lệnh này tải script từ mạng và chạy ngay, không kiểm tra. Chỉ dùng với nguồn bạn hoàn toàn tin tưởng, hoặc tải về, đọc nội dung rồi mới chạy.
>
> ⚠️ `rsync --delete` sẽ xóa file ở đích nếu không có ở nguồn. Luôn chạy với `--dry-run` trước. Chú ý dấu `/` cuối đường dẫn nguồn (`source/` khác `source`).
>
> ⚠️ `scp` và `rsync` ghi đè file đích có cùng tên.

---

## 6. Nén và giải nén

### zip và unzip

```bash
zip archive.zip file1.txt file2.txt     # nén các file
zip -r project.zip project/             # -r: nén cả thư mục
unzip archive.zip                       # giải nén tại thư mục hiện tại
unzip archive.zip -d extracted/         # giải nén vào thư mục chỉ định
unzip -l archive.zip                    # chỉ liệt kê nội dung, không giải nén
```

### tar: đóng gói và giải nén

`tar` tạo, chỉnh sửa và giải nén các file lưu trữ.

| Option | Ý nghĩa |
|--------|---------|
| `c` | Tạo archive mới |
| `x` | Giải nén |
| `t` | Liệt kê nội dung |
| `z` | Dùng gzip (`.tar.gz`) |
| `v` | Hiện chi tiết quá trình |
| `f` | Chỉ định tên file archive (luôn đặt ngay trước tên file) |

```bash
tar -czf backup.tar.gz folder/          # nén thư mục thành backup.tar.gz
tar -tzf backup.tar.gz                  # xem nội dung mà không giải nén
tar -xzf backup.tar.gz                  # giải nén vào thư mục hiện tại
tar -xzf backup.tar.gz -C /tmp/restore  # giải nén vào thư mục khác
```

> ⚠️ Giải nén có thể ghi đè file trùng tên trong thư mục hiện tại. Hãy dùng `tar -tzf` để xem trước, hoặc giải nén vào một thư mục trống bằng `-C`.

### Thử thách nhỏ

Hãy thử tự làm: tạo thư mục `demo` chứa 3 file, nén thành `demo.tar.gz`, xem nội dung, rồi giải nén vào `/tmp/demo_restore`.

<details>
<summary>Xem đáp án</summary>

```bash
mkdir demo && touch demo/a.txt demo/b.txt demo/c.txt
tar -czf demo.tar.gz demo/
tar -tzf demo.tar.gz
mkdir -p /tmp/demo_restore
tar -xzf demo.tar.gz -C /tmp/demo_restore
ls /tmp/demo_restore/demo
```

</details>

---

## 7. Phân quyền file

### Hiểu về quyền và chủ sở hữu

Chạy `ls -l` sẽ thấy dòng như sau:

```
-rwxr-xr-- 1 an dev 1024 Dec 12 10:00 script.sh
```

Chuỗi `-rwxr-xr--` chia thành 4 phần:

| Vị trí | Ví dụ | Ý nghĩa |
|--------|-------|---------|
| 1 | `-` | Loại: `-` file, `d` thư mục, `l` liên kết |
| 2-4 | `rwx` | Quyền của **chủ sở hữu** (user) |
| 5-7 | `r-x` | Quyền của **nhóm** (group) |
| 8-10 | `r--` | Quyền của **người khác** (others) |

Ba ký hiệu quyền: `r` = đọc (4), `w` = ghi (2), `x` = thực thi (1). Cộng các giá trị lại sẽ ra dạng số:

| Số | Quyền | Ví dụ |
|----|-------|-------|
| 7 | `rwx` | 4+2+1 |
| 6 | `rw-` | 4+2 |
| 5 | `r-x` | 4+1 |
| 4 | `r--` | 4 |
| 0 | `---` | không có quyền |

Do đó `755` = chủ sở hữu `rwx`, nhóm `r-x`, người khác `r-x`. Còn `644` = chủ sở hữu `rw-`, nhóm `r--`, người khác `r--`.

### chmod: đổi quyền

```bash
chmod 755 script.sh          # dạng số: rwxr-xr-x
chmod 644 notes.txt          # rw-r--r--
chmod +x script.sh           # thêm quyền thực thi cho mọi người
chmod u+x,g-w file.txt       # dạng ký hiệu: thêm x cho user, bỏ w của group
chmod -R 755 folder/         # áp dụng đệ quy cho cả thư mục
```

> ⚠️ **Không bao giờ dùng `chmod 777`** (mọi người đều đọc, ghi, thực thi) trừ khi bạn hiểu rõ rủi ro bảo mật.
> ⚠️ `chmod -R` trên thư mục gốc hoặc thư mục hệ thống như `/etc`, `/usr` có thể làm hỏng hệ thống.

### chown: đổi chủ sở hữu

```bash
sudo chown an file.txt              # đổi chủ sở hữu thành "an"
sudo chown an:dev file.txt          # đổi cả chủ sở hữu và nhóm
sudo chown -R an:dev project/       # áp dụng đệ quy
```

> ⚠️ `chown -R` với đường dẫn sai (ví dụ `/`) có thể làm hệ thống không hoạt động được. Kiểm tra đường dẫn trước khi nhấn Enter.

### chgrp: đổi nhóm sở hữu

`chgrp` đặt nhóm nào sở hữu file.

```bash
sudo chgrp dev file.txt
sudo chgrp -R www-data /var/www/site
```

---

## 8. Scripting

Một script Bash là file văn bản chứa các lệnh. Dòng đầu tiên `#!/bin/bash` (gọi là shebang) cho hệ thống biết dùng Bash để chạy.

```bash
#!/bin/bash
echo "Xin chào từ script!"
```

Lưu thành `hello.sh`, rồi chạy:

```bash
chmod +x hello.sh
./hello.sh
```

### Biến

Biến trong Bash không có kiểu cố định, có thể chứa bất kỳ loại dữ liệu nào.

```bash
name="An"                    # KHÔNG có khoảng trắng quanh dấu =
age=25
echo "Tên: $name, tuổi: $age"
echo "Tên: ${name}_dev"      # dùng ${} khi cần tách tên biến

today=$(date +%F)            # lưu kết quả lệnh vào biến
echo "Hôm nay: $today"

readonly PI=3.14             # biến chỉ đọc
```

> Luôn đặt biến trong dấu nháy kép (`"$name"`) để tránh lỗi khi giá trị có khoảng trắng.

### Kiểu dữ liệu

Bash chủ yếu xử lý chuỗi, nhưng có thể dùng như số nguyên khi tính toán và có mảng.

```bash
str="Hello"              # chuỗi
num=42                   # số nguyên (thực chất vẫn là chuỗi, chỉ tính toán được khi dùng (( )))
arr=(táo cam xoài)       # mảng
declare -i count=5       # khai báo biến số nguyên
declare -A user=([name]="An" [age]=25)   # mảng kết hợp (Bash 4+)
echo "${user[name]}"
```

### Toán tử

```bash
# Số học
echo $((5 + 3))        # 8
echo $((10 / 3))       # 3 (chia nguyên)
echo $((10 % 3))       # 1 (chia lấy dư)
((count++))            # tăng biến

# So sánh số (trong [ ])
# -eq bằng, -ne khác, -lt nhỏ hơn, -le nhỏ hơn hoặc bằng, -gt lớn hơn, -ge lớn hơn hoặc bằng
[ "$a" -gt 5 ]

# So sánh chuỗi
[ "$s" = "abc" ]       # bằng
[ "$s" != "abc" ]      # khác
[ -z "$s" ]            # chuỗi rỗng
[ -n "$s" ]            # chuỗi không rỗng

# Kiểm tra file
[ -f file.txt ]        # là file thường và tồn tại
[ -d folder ]          # là thư mục và tồn tại
[ -r file.txt ]        # có quyền đọc
[ -x script.sh ]       # có quyền thực thi

# Logic
[ "$a" -gt 0 ] && [ "$a" -lt 10 ]    # AND
[ "$a" -lt 0 ] || [ "$a" -gt 10 ]    # OR
[ ! -f file.txt ]                    # NOT
```

### if...else

```bash
#!/bin/bash
read -p "Nhập điểm: " score

if [ "$score" -ge 80 ]; then
    echo "Giỏi"
elif [ "$score" -ge 50 ]; then
    echo "Đạt"
else
    echo "Chưa đạt"
fi

# Kiểm tra file tồn tại
if [ -f "config.txt" ]; then
    echo "Có file cấu hình"
fi
```

### case

`case` so sánh một giá trị với nhiều mẫu và chạy đoạn mã của mẫu đầu tiên khớp. Đây là cách viết gọn hơn so với chuỗi `if...elif...else` dài.

```bash
#!/bin/bash
read -p "Nhập lệnh (start/stop/restart): " action

case "$action" in
    start)
        echo "Đang khởi động..."
        ;;
    stop)
        echo "Đang dừng..."
        ;;
    restart)
        echo "Đang khởi động lại..."
        ;;
    *)
        echo "Lệnh không hợp lệ"
        ;;
esac
```

### Vòng lặp

```bash
# for: duyệt danh sách
for fruit in táo cam xoài; do
    echo "Trái cây: $fruit"
done

# for: duyệt file
for file in *.txt; do
    echo "Xử lý $file"
done

# for kiểu C
for ((i = 1; i <= 5; i++)); do
    echo "Lần $i"
done

# while: lặp khi điều kiện còn đúng
count=1
while [ "$count" -le 3 ]; do
    echo "Đếm: $count"
    ((count++))
done

# until: lặp cho đến khi điều kiện đúng
n=1
until [ "$n" -gt 3 ]; do
    echo "n = $n"
    ((n++))
done

# đọc file từng dòng
while IFS= read -r line; do
    echo "Dòng: $line"
done < input.txt
```

Dùng `break` để thoát vòng lặp và `continue` để bỏ qua lần lặp hiện tại.

### Hàm

Cú pháp: tên hàm, theo sau là cặp ngoặc đơn `()`, thân hàm nằm trong cặp ngoặc nhọn `{ }`.

```bash
#!/bin/bash

greet() {
    local name="$1"          # local: biến chỉ tồn tại trong hàm
    echo "Xin chào, $name!"
}

add() {
    echo $(($1 + $2))        # "trả về" giá trị bằng cách in ra
}

greet "An"
result=$(add 3 4)
echo "Tổng: $result"
```

### Đối số của script

Đối số là các giá trị bạn đưa vào khi chạy script, viết sau tên script. Bên trong script, đọc bằng các biến đặc biệt:

| Biến | Ý nghĩa |
|------|---------|
| `$0` | Tên script |
| `$1`, `$2`, ... | Đối số thứ nhất, thứ hai, ... |
| `$#` | Số lượng đối số |
| `$@` | Tất cả đối số (mỗi đối số là một từ riêng) |

```bash
#!/bin/bash
# file: greet.sh
if [ "$#" -lt 1 ]; then
    echo "Cách dùng: $0 <tên>"
    exit 1
fi
echo "Xin chào, $1!"
```

```bash
./greet.sh An      # in: Xin chào, An!
```

### read: nhận dữ liệu từ người dùng

`read` chờ người dùng gõ một dòng và nhấn Enter, rồi lưu vào biến.

```bash
read -p "Tên của bạn: " name
echo "Xin chào, $name"

read -s -p "Mật khẩu: " pass     # -s: không hiện ký tự khi gõ
echo
```

### Exit code (mã thoát)

Mỗi lệnh khi kết thúc trả về một số gọi là exit code (hay exit status):

- `0` nghĩa là lệnh thành công.
- Bất kỳ số nào từ 1 đến 255 nghĩa là có lỗi.

```bash
ls /tmp
echo "Exit code: $?"        # $? chứa exit code của lệnh vừa chạy

ls /khong-ton-tai 2> /dev/null
echo "Exit code: $?"        # khác 0

if grep -q "error" app.log; then
    echo "Tìm thấy lỗi"
fi

exit 0                       # kết thúc script, báo thành công
```

Nên thêm dòng sau vào đầu script để dừng ngay khi gặp lỗi:

```bash
set -euo pipefail
# -e: thoát khi một lệnh lỗi
# -u: báo lỗi khi dùng biến chưa khai báo
# -o pipefail: pipe thất bại nếu bất kỳ lệnh nào trong pipe thất bại
```

### Mảng

Mảng cho phép lưu nhiều giá trị trong một biến, giúp quản lý dữ liệu dễ hơn.

```bash
fruits=(táo cam xoài)

echo "${fruits[0]}"          # phần tử đầu tiên: táo
echo "${fruits[@]}"          # tất cả phần tử
echo "${#fruits[@]}"         # số phần tử: 3

fruits+=(nho)                # thêm phần tử
fruits[1]="bưởi"             # sửa phần tử

for f in "${fruits[@]}"; do
    echo "$f"
done
```

### Xử lý chuỗi

Bash có sẵn cách biến đổi chuỗi bằng cú pháp `${...}`.

```bash
s="Hello, World!"

echo "${#s}"                 # độ dài chuỗi: 13
echo "${s:0:5}"              # cắt 5 ký tự từ vị trí 0: Hello
echo "${s/World/Bash}"       # thay thế đầu tiên: Hello, Bash!
echo "${s^^}"                # chữ hoa: HELLO, WORLD!
echo "${s,,}"                # chữ thường: hello, world!

file="report.final.txt"
echo "${file%.txt}"          # bỏ đuôi ngắn nhất: report.final
echo "${file##*.}"           # lấy phần mở rộng: txt
echo "${undefined:-mặc định}"  # dùng giá trị mặc định nếu biến chưa có
```

### Here document (heredoc)

Heredoc cho phép viết nhiều dòng văn bản ngay trong script và gửi cho một lệnh làm input. Nó bắt đầu bằng `<<` kèm một từ bạn chọn (thường là `EOF`), và kết thúc bằng dòng chỉ chứa đúng từ đó.

```bash
#!/bin/bash
name="An"

cat <<EOF
Xin chào, $name!
Đây là nhiều dòng văn bản.
Hôm nay là $(date +%F).
EOF

# Ghi nhiều dòng vào file
cat > config.txt <<'EOF'
host=localhost
port=8080
EOF
# Dấu nháy quanh 'EOF' khiến Bash không thay thế biến bên trong
```

### trap: bắt tín hiệu và dọn dẹp

`trap` chạy một lệnh khi script nhận tín hiệu hoặc khi kết thúc. Thường dùng để dọn dẹp, ví dụ xóa file tạm, kể cả khi script bị dừng giữa chừng.

```bash
#!/bin/bash
tmpfile=$(mktemp)

cleanup() {
    echo "Đang dọn dẹp..."
    rm -f "$tmpfile"
}
trap cleanup EXIT           # chạy cleanup khi script kết thúc (kể cả bị lỗi)
trap 'echo "Bị ngắt!"; exit 1' INT   # khi nhấn Ctrl+C

echo "Làm việc với $tmpfile"
sleep 5
```

### Cron và crontab

Hệ thống **cron** là bộ lập lịch chạy tác vụ theo thời gian trên các hệ thống kiểu Unix. Các tác vụ này gọi là cron job. Cron là dịch vụ chạy nền, còn `crontab` là lệnh để quản lý các job. Không có lệnh `cron` trực tiếp, bạn dùng `crontab` để thiết lập và điều khiển.

```bash
crontab -e      # sửa lịch của bạn
crontab -l      # xem lịch hiện tại
crontab -r      # xóa toàn bộ lịch (cẩn thận!)
```

Cú pháp một dòng cron:

```
* * * * *  lệnh
│ │ │ │ │
│ │ │ │ └─ thứ trong tuần (0-7, 0 và 7 là Chủ nhật)
│ │ │ └─── tháng (1-12)
│ │ └───── ngày trong tháng (1-31)
│ └─────── giờ (0-23)
└───────── phút (0-59)
```

Ví dụ:

```
0 2 * * * /home/user/backup.sh                 # 2 giờ sáng mỗi ngày
*/15 * * * * /home/user/check.sh               # mỗi 15 phút
30 8 * * 1-5 /home/user/report.sh              # 8:30 sáng, thứ Hai đến thứ Sáu
0 0 1 * * /home/user/monthly.sh >> /tmp/m.log 2>&1   # ngày 1 hàng tháng, ghi log
```

> ⚠️ `crontab -r` xóa toàn bộ lịch mà **không hỏi xác nhận**. Dùng `crontab -ri` để được hỏi trước. Trong cron, dùng đường dẫn tuyệt đối vì môi trường (`PATH`) ít biến hơn terminal thường.

### Ví dụ hoàn chỉnh: script sao lưu

Ví dụ tổng hợp nhiều khái niệm ở trên.

```bash
#!/bin/bash
set -euo pipefail

# Cách dùng: ./backup.sh <thư_mục_nguồn> <thư_mục_đích>
if [ "$#" -ne 2 ]; then
    echo "Cách dùng: $0 <nguồn> <đích>" >&2
    exit 1
fi

src="$1"
dest="$2"

if [ ! -d "$src" ]; then
    echo "Lỗi: '$src' không phải thư mục" >&2
    exit 1
fi

mkdir -p "$dest"
timestamp=$(date +%Y%m%d_%H%M%S)
archive="$dest/backup_${timestamp}.tar.gz"

cleanup() {
    echo "Kết thúc script."
}
trap cleanup EXIT

echo "Đang nén $src ..."
tar -czf "$archive" -C "$(dirname "$src")" "$(basename "$src")"

echo "Hoàn tất: $archive"
ls -lh "$archive"

# Xóa bản sao lưu cũ hơn 7 ngày (xem trước bằng -print, đổi thành -delete khi đã chắc chắn)
find "$dest" -name "backup_*.tar.gz" -mtime +7 -print
```

---

## 9. Tổng hợp cảnh báo an toàn

| Lệnh | Rủi ro | Cách phòng tránh |
|------|--------|------------------|
| `rm -rf` | Xóa vĩnh viễn, không thể khôi phục | Chạy `ls` kiểm tra trước, dùng `rm -i`, kiểm tra biến không rỗng |
| `>` | Ghi đè file | Dùng `>>` hoặc bật `set -o noclobber` |
| `cp`, `mv` | Ghi đè file đích | Dùng `-i` |
| `sed -i` | Sửa file tại chỗ | Dùng `-i.bak` |
| `chmod 777`, `chmod -R` | Lỗ hổng bảo mật, hỏng hệ thống | Dùng quyền tối thiểu cần thiết (644, 755) |
| `chown -R` | Hỏng quyền sở hữu toàn bộ cây thư mục | Kiểm tra kỹ đường dẫn |
| `kill -9` | Mất dữ liệu chưa lưu | Thử `kill` thường trước |
| `sudo` | Chạy với quyền root | Chỉ dùng khi hiểu rõ lệnh |
| `curl ... \| bash` | Chạy mã không kiểm tra | Tải về, đọc, rồi mới chạy |
| `rsync --delete` | Xóa file ở đích | Chạy `--dry-run` trước |
| `find ... -delete` | Xóa hàng loạt | Chạy `find` không có `-delete` để xem trước |
| `xargs rm` | Xóa hàng loạt | Thử với `xargs ls` hoặc `echo` trước |
| `crontab -r` | Xóa toàn bộ lịch | Dùng `crontab -ri` hoặc sao lưu bằng `crontab -l > cron.bak` |
| `dd`, `mkfs` | Ghi đè hoặc xóa cả ổ đĩa | Kiểm tra kỹ thiết bị đích bằng `lsblk` |

### Thói quen tốt

1. **Kiểm tra trước khi xóa:** chạy `ls` hoặc `echo` với cùng mẫu (pattern) trước khi dùng `rm`.
2. **Luôn có bản sao lưu** trước khi thực hiện thay đổi hàng loạt.
3. **Đặt biến trong dấu nháy kép:** `"$var"` thay vì `$var`.
4. **Dùng `set -euo pipefail`** ở đầu script.
5. **Đọc kỹ lệnh lấy từ Internet** trước khi dán vào terminal, đặc biệt là lệnh có `sudo`.
6. **Dùng `man` và `--help`** khi không chắc về một option.
7. **Dùng ShellCheck** (`shellcheck script.sh`) để phát hiện lỗi phổ biến trong script.
