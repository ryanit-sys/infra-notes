# Proxmox Virtual Enviroment

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


### Mô hình Network Cluster

> Hình nguồn chưa xuất bản: cần kiểm tra thông tin riêng tư trước khi bổ sung.

#### Upgrade
```
#8to9
pve8to9 --full
apt update
apt dist-upgrade -y
pveversion
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*
apt update
apt full-upgrade --download-only -y

#Issue
dpkg --configure -a #Khi đang cài mà local disk full không cài được package tiếp thì reboot, chọn kernel cũ để update lại


#Chuyển version NFS=3 nếu lỗi không connect được NFS Server sau khi upgrade
pvesm set ISO --options vers=3
pvesm set Template --options vers=3
```
