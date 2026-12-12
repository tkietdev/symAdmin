# Làm quen với KVM / libvirt qua dòng lệnh

Tài liệu này giúp bạn làm quen với các lệnh quản lý máy ảo KVM bằng `libvirt` (`virsh`, `virt-install`, `qemu-img`, ...). Các ví dụ viết cho Ubuntu/Debian và RHEL/Fedora.

---

## 1. Khái niệm cơ bản

| Thành phần | Vai trò |
|---|---|
| **KVM** | Module nhân Linux cung cấp ảo hóa phần cứng (Intel VT-x / AMD-V) |
| **QEMU** | Giả lập thiết bị, chạy máy ảo cùng KVM |
| **libvirt** | Lớp quản lý chung (daemon `libvirtd`, API, công cụ `virsh`) |
| **virsh** | Công cụ dòng lệnh để quản lý domain (VM), network, storage |
| **virt-install** | Tạo VM mới từ dòng lệnh |
| **virt-manager** | Giao diện đồ họa (tùy chọn) |

Thuật ngữ: trong libvirt, **domain** = máy ảo (VM).

Hai kiểu kết nối (URI):

- `qemu:///system` – VM cấp hệ thống (chạy bằng root, mặc định khi dùng `sudo virsh`)
- `qemu:///session` – VM cấp người dùng (không cần root, hạn chế mạng)

```bash
virsh -c qemu:///system list --all
```

---

## 2. Kiểm tra và cài đặt

### 2.1 Kiểm tra CPU hỗ trợ ảo hóa

```bash
# Số > 0 nghĩa là CPU hỗ trợ
egrep -c '(vmx|svm)' /proc/cpuinfo

# Công cụ kiểm tra chi tiết
sudo apt install cpu-checker && kvm-ok          # Ubuntu/Debian
lscpu | grep -i virtualization
```

### 2.2 Cài đặt

**Ubuntu / Debian**

```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients \
    bridge-utils virtinst virt-manager
```

**RHEL / Rocky / AlmaLinux / Fedora**

```bash
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager
```

### 2.3 Bật dịch vụ và phân quyền

```bash
sudo systemctl enable --now libvirtd        # một số bản mới: libvirtd.socket
sudo systemctl status libvirtd

# Cho phép user hiện tại dùng virsh không cần sudo (đăng nhập lại sau đó)
sudo usermod -aG libvirt,kvm $USER
```

### 2.4 Kiểm tra nhanh

```bash
virsh version
virsh nodeinfo
virt-host-validate        # kiểm tra cấu hình host cho QEMU/KVM
```

---

## 3. Quản lý vòng đời máy ảo (virsh)

### 3.1 Liệt kê

```bash
virsh list                # VM đang chạy
virsh list --all          # tất cả VM (kể cả đã tắt)
virsh list --inactive     # chỉ VM đang tắt
virsh dominfo <vm>        # thông tin tổng quan
virsh domstate <vm>       # trạng thái
```

### 3.2 Bật / tắt / khởi động lại

```bash
virsh start <vm>          # bật
virsh shutdown <vm>       # tắt êm (gửi ACPI shutdown)
virsh reboot <vm>         # khởi động lại êm
virsh destroy <vm>        # tắt cưỡng bức (như rút điện, KHÔNG xóa VM)
virsh suspend <vm>        # tạm dừng (giữ trong RAM)
virsh resume <vm>         # tiếp tục
virsh reset <vm>          # reset cứng
```

> ⚠️ `destroy` chỉ **dừng** VM, không xóa. Xóa VM dùng `undefine` (xem mục 3.4).

### 3.3 Tự khởi động cùng host

```bash
virsh autostart <vm>              # bật
virsh autostart --disable <vm>    # tắt
```

### 3.4 Xóa VM

```bash
virsh destroy <vm>                          # dừng nếu đang chạy
virsh undefine <vm>                         # xóa định nghĩa, GIỮ ổ đĩa
virsh undefine <vm> --remove-all-storage    # xóa cả ổ đĩa
virsh undefine <vm> --nvram                 # VM dùng UEFI cần thêm --nvram
```

### 3.5 Kết nối vào VM

```bash
virsh console <vm>        # console serial (thoát: Ctrl + ])
virsh domdisplay <vm>     # xem URI SPICE/VNC
virsh vncdisplay <vm>     # cổng VNC
```

---

## 4. Tạo máy ảo bằng virt-install

### 4.1 Từ file ISO

```bash
sudo virt-install \
  --name ubuntu-server \
  --memory 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=20,format=qcow2 \
  --cdrom /var/lib/libvirt/images/ubuntu-24.04-live-server-amd64.iso \
  --os-variant ubuntu24.04 \
  --network network=default \
  --graphics vnc,listen=0.0.0.0
```

- Tra danh sách `--os-variant`: `virt-install --osinfo list` (hoặc `osinfo-query os`)
- Không có giao diện (headless): thay `--graphics` bằng `--graphics none --console pty,target_type=serial` (cần ISO/kernel hỗ trợ console serial)

### 4.2 Từ cloud image (nhanh nhất)

```bash
# Tạo ổ đĩa dựa trên image gốc (backing file)
qemu-img create -f qcow2 -F qcow2 \
  -b /var/lib/libvirt/images/jammy-server-cloudimg-amd64.img \
  /var/lib/libvirt/images/vm1.qcow2 20G

sudo virt-install \
  --name vm1 --memory 2048 --vcpus 2 \
  --disk /var/lib/libvirt/images/vm1.qcow2 \
  --import \
  --os-variant ubuntu22.04 \
  --network network=default \
  --cloud-init user-data=./user-data.yaml \
  --noautoconsole
```

### 4.3 Cài qua mạng (PXE/URL)

```bash
sudo virt-install --name vm-net --memory 2048 --vcpus 2 \
  --disk size=20 --os-variant debian12 \
  --location http://deb.debian.org/debian/dists/bookworm/main/installer-amd64/ \
  --extra-args "console=ttyS0" --graphics none
```

---

## 5. Xem và chỉnh sửa cấu hình VM

```bash
virsh dumpxml <vm>                 # xem XML cấu hình
virsh dumpxml <vm> > vm.xml        # sao lưu cấu hình
virsh edit <vm>                    # sửa XML (áp dụng ở lần khởi động tiếp theo)
virsh define vm.xml                # tạo VM từ file XML
```

Đổi tài nguyên:

```bash
# RAM (đơn vị KiB mặc định, có thể ghi 4G)
virsh setmaxmem <vm> 4G --config
virsh setmem <vm> 4G --config            # --config: lưu lâu dài; --live: áp dụng ngay

# vCPU
virsh setvcpus <vm> 4 --maximum --config
virsh setvcpus <vm> 4 --config
```

Đổi tên VM (VM phải tắt):

```bash
virsh domrename <vm> <ten-moi>
```

---

## 6. Lưu trữ (storage / disk)

### 6.1 Storage pool

```bash
virsh pool-list --all
virsh pool-info default
virsh pool-dumpxml default

# Tạo pool kiểu thư mục
virsh pool-define-as mypool dir --target /data/vms
virsh pool-build mypool
virsh pool-start mypool
virsh pool-autostart mypool
```

### 6.2 Volume

```bash
virsh vol-list default
virsh vol-create-as default disk1.qcow2 20G --format qcow2
virsh vol-delete disk1.qcow2 --pool default
virsh vol-info /var/lib/libvirt/images/disk1.qcow2
```

### 6.3 qemu-img

```bash
qemu-img info disk.qcow2                       # thông tin ổ đĩa
qemu-img create -f qcow2 disk.qcow2 20G        # tạo ổ đĩa mới
qemu-img resize disk.qcow2 +10G                # phóng to (VM tắt; sau đó mở rộng phân vùng trong guest)
qemu-img convert -f vmdk -O qcow2 in.vmdk out.qcow2   # chuyển định dạng
qemu-img convert -O qcow2 -c in.qcow2 small.qcow2     # nén
```

### 6.4 Gắn / gỡ ổ đĩa

```bash
# Gắn ổ đĩa mới vào VM đang chạy và lưu lâu dài
virsh attach-disk <vm> /var/lib/libvirt/images/data.qcow2 vdb \
  --driver qemu --subdriver qcow2 --persistent

# Gỡ
virsh detach-disk <vm> vdb --persistent

# Xem danh sách ổ đĩa của VM
virsh domblklist <vm>
```

### 6.5 Gắn / đổi ISO

```bash
virsh change-media <vm> sda /path/to/new.iso --insert --config --live
virsh change-media <vm> sda --eject --config --live
```

---

## 7. Mạng (network)

### 7.1 Mạng ảo của libvirt

```bash
virsh net-list --all
virsh net-info default
virsh net-dumpxml default
virsh net-dhcp-leases default        # xem IP đã cấp cho VM

virsh net-start default
virsh net-autostart default
virsh net-destroy default            # dừng mạng
virsh net-undefine default           # xóa định nghĩa
virsh net-edit default
```

Mạng `default` mặc định là NAT (`virbr0`, dải `192.168.122.0/24`): VM ra internet được, nhưng máy ngoài không truy cập trực tiếp VM.

### 7.2 Tìm IP của VM

```bash
virsh domifaddr <vm>                         # qua DHCP lease
virsh domifaddr <vm> --source agent          # qua qemu-guest-agent (chính xác hơn)
virsh domiflist <vm>                         # danh sách card mạng, MAC
```

### 7.3 Gắn / gỡ card mạng

```bash
virsh attach-interface <vm> network default --model virtio --persistent
virsh detach-interface <vm> network --mac 52:54:00:xx:xx:xx --persistent
```

### 7.4 Bridge (VM cùng dải mạng LAN với host)

Ví dụ Netplan (Ubuntu), `/etc/netplan/01-br0.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp3s0: {}
  bridges:
    br0:
      interfaces: [enp3s0]
      dhcp4: true
```

```bash
sudo netplan apply
# Tạo VM dùng bridge
virt-install ... --network bridge=br0
```

---

## 8. Snapshot

```bash
virsh snapshot-create-as <vm> snap1 --description "Truoc khi nang cap"
virsh snapshot-list <vm>
virsh snapshot-info <vm> snap1
virsh snapshot-dumpxml <vm> snap1
virsh snapshot-revert <vm> snap1        # quay về snapshot
virsh snapshot-delete <vm> snap1
virsh snapshot-current <vm>
```

Snapshot chỉ ổ đĩa (không lưu RAM), phù hợp VM đã tắt:

```bash
virsh snapshot-create-as <vm> snap-disk --disk-only --atomic
```

> Snapshot **không thay thế** backup. Hãy sao lưu file qcow2 và XML riêng.

---

## 9. Clone, sao lưu, di chuyển

### 9.1 Clone

```bash
virsh shutdown <vm>
virt-clone --original <vm> --name <vm-clone> --auto-clone
```

### 9.2 Sao lưu thủ công

```bash
virsh shutdown <vm>
virsh dumpxml <vm> > <vm>.xml
cp /var/lib/libvirt/images/<vm>.qcow2 /backup/
# Khôi phục
virsh define /backup/<vm>.xml
```

### 9.3 Migrate sang host khác

```bash
# Di chuyển nóng (cần storage dùng chung hoặc thêm --copy-storage-all)
virsh migrate --live --persistent --undefinesource \
  <vm> qemu+ssh://user@host2/system
```

### 9.4 Quản lý host từ xa

```bash
virsh -c qemu+ssh://user@192.168.1.10/system list --all
virt-manager -c qemu+ssh://user@192.168.1.10/system
```

---

## 10. Giám sát và gỡ lỗi

```bash
virsh domstats <vm>                 # thống kê tổng hợp
virsh cpu-stats <vm>
virsh dommemstat <vm>
virsh domblkstat <vm> vda           # I/O đĩa
virsh domifstat <vm> vnet0          # lưu lượng mạng
virsh vcpuinfo <vm>
virsh nodememstats                  # RAM của host
virsh nodecpustats
```

Log:

```bash
sudo journalctl -u libvirtd -f
sudo tail -f /var/log/libvirt/qemu/<vm>.log
```

Một số lỗi hay gặp:

| Triệu chứng | Hướng xử lý |
|---|---|
| `Permission denied` khi chạy virsh | Thêm user vào nhóm `libvirt`, đăng nhập lại, hoặc dùng `sudo` |
| `Cannot access storage file ... Permission denied` | Kiểm tra quyền/AppArmor/SELinux; đặt ổ đĩa trong `/var/lib/libvirt/images` |
| `network 'default' is not active` | `virsh net-start default` và `virsh net-autostart default` |
| `/dev/kvm` không tồn tại | Bật VT-x/AMD-V trong BIOS; nạp `kvm_intel` hoặc `kvm_amd` |
| VM không lấy được IP | Kiểm tra `virsh net-dhcp-leases default`, firewall, dịch vụ `dnsmasq` |
| `virsh shutdown` không tắt được | Cài/chạy ACPI trong guest hoặc dùng `virsh destroy` |

---

## 11. Mẹo hữu ích

- Dùng **virtio** cho đĩa và card mạng để có hiệu năng tốt nhất (guest Linux hỗ trợ sẵn; Windows cần driver virtio-win).
- Cài **qemu-guest-agent** trong guest để `virsh domifaddr --source agent`, `shutdown` và snapshot nhất quán hơn:
  ```bash
  sudo apt install qemu-guest-agent && sudo systemctl enable --now qemu-guest-agent
  ```
- Bật tab-completion: cài gói `bash-completion`.
- Chế độ tương tác: gõ `virsh` để vào shell, dùng `help` để xem lệnh, `help <lệnh>` để xem chi tiết.
- Đặt URI mặc định để khỏi gõ `sudo`:
  ```bash
  echo 'export LIBVIRT_DEFAULT_URI="qemu:///system"' >> ~/.bashrc
  ```

---

## 12. Bảng tra nhanh

| Mục đích | Lệnh |
|---|---|
| Liệt kê VM | `virsh list --all` |
| Bật VM | `virsh start <vm>` |
| Tắt êm | `virsh shutdown <vm>` |
| Tắt cưỡng bức | `virsh destroy <vm>` |
| Xóa VM + ổ đĩa | `virsh undefine <vm> --remove-all-storage` |
| Xem cấu hình | `virsh dumpxml <vm>` |
| Sửa cấu hình | `virsh edit <vm>` |
| Autostart | `virsh autostart <vm>` |
| Console | `virsh console <vm>` |
| Tìm IP | `virsh domifaddr <vm>` |
| Danh sách mạng | `virsh net-list --all` |
| Danh sách pool | `virsh pool-list --all` |
| Danh sách ổ đĩa VM | `virsh domblklist <vm>` |
| Tạo snapshot | `virsh snapshot-create-as <vm> <ten>` |
| Quay lại snapshot | `virsh snapshot-revert <vm> <ten>` |
| Clone | `virt-clone --original <vm> --name <moi> --auto-clone` |
| Tạo đĩa | `qemu-img create -f qcow2 d.qcow2 20G` |
| Cài VM mới | `virt-install --name ... --cdrom ... --os-variant ...` |

---

## 13. Bài tập thực hành gợi ý

1. Cài KVM/libvirt và chạy `virt-host-validate` để chắc chắn host sẵn sàng.
2. Tạo một VM Ubuntu Server bằng `virt-install` từ file ISO.
3. Dùng `virsh domifaddr` lấy IP, rồi SSH vào VM.
4. Gắn thêm một ổ đĩa 5 GB bằng `qemu-img` + `virsh attach-disk`, định dạng và mount trong VM.
5. Tạo snapshot, thay đổi vài file trong VM, rồi `snapshot-revert`.
6. Clone VM bằng `virt-clone`, đặt autostart cho bản clone.
7. Tạo một bridge `br0` và chạy VM cùng dải mạng LAN với host.

---

## Tài liệu tham khảo

- libvirt: https://libvirt.org/docs.html
- virsh man page: `man virsh`
- virt-install man page: `man virt-install`
- KVM: https://www.linux-kvm.org
