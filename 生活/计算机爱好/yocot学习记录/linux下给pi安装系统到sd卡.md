
1. 下载镜像文件到电脑，一般的镜像文件是压缩的.XZ文件
2. 将.XZ文件解压为img文件
```
xz -d rock-pi-4a_ubuntu_jammy_cli_b15.img.xz #xz -d + 文件名
```
3. 将img文件拷贝进入sd卡中
```
sudo dd if=rock-pi-4a_debian_bullseye_cli_b15.img of=/dev/sdX bs=4M status=progress conv=fsync

```