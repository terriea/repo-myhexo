---
title: 制作一个Risc-v系统
date: 2025-03-14 14:30:22
tags:
    - Risc-v
    - Linux
categories:
    - 笔记
---
> 在没有Risc-v架构的开发板的情况下，想要使用risc-v架构的系统，这就可以用到qemu这个虚拟化工具。
> qemu工具可以使用-kernel选项来启动系统，所以我的计划如下。
> *不要直接复制！*
## 准备
1. qemu环境
2. Linux内核（Risc-v）
3. 系统的rootfs
## 环境的安装与下载
既然需要编译Linux的内核，我的建议还是在Linux的系统环境下完成这个任务最为方便。首先无论你的发行版是什么，在软件包管理器里面搜索qemu的包，再用grep过滤结果，将有关于risc-v的包，例如：qemu-system-riscv64等包安装好。
这里用Ubuntu举例：
```bash
sudo apt update
sudo apt install qemu-system-riscv64
```
接下来从镜像站下载编译riscv架构需要的gcc编译器，还是Ubuntu举例
```bash
sudo apt install riscv64-linux-gnu
```
## 编译内核
从镜像站下载Linux内核的源码包
```bash
wget https://mirrors.ustc.edu.cn/kernel.org/linux/kernel/v6.x/linux-6.13.tar.xz
wget https://mirrors.ustc.edu.cn/kernel.org/linux/kernel/v6.x/linux-6.13.tar.sign #用于验证文件的签名
xz -d linux-6.13.tar.xz #先解压，对tar包进行之后的校验
gpg --keyserver keyserver.ubuntu.com --recv-keys <key id> #获得公钥
gpg --verify linux-6.13.tar.sign
...
gpg: Good signature from ... #显示good signature即可
tar -xvf linux-6.13.tar
...
```
### 设置环境变量
设置环境变量方便确保配置和编译的目标架构为risc-v架构。
```bash
export ARCH=riscv
export CROSS_COMPILE=riscv64-linux-gnu-

sudo apt install flex bison libncurse-dev #menucofnig所需的运行环境
```
### 配置内核选项与编译
根据自己的需求来配置内核的选项，使用`make menuconfig`进入配置菜单。对于不懂的选项，个人建议Google，问Chatgpt等等。我只需保持默认，所以我只需运行`make defconfig`以及**将所有新特性关闭,因为我没有这个需求，ㄟ( ▔, ▔ )ㄏ**
配置完成之后就运行`make -j${nproc}`

编译完成后，可以在`arch/riscv/boot/`拿到Image文件
## 制作rootfs镜像
先下载Arch Linux Risc-V的tar包
```bash
wget https://mirrors.nju.edu.cn/archriscv/images/archriscv-latest.tar.zst
tar -xvf archriscv-latest.tar.zst #解压
```
使用`dd`命令制作块设备
```bash
mkdir qemu-riscv #创建一个目录
cd qemu-riscv
dd if=/dev/zero of=rootfs.ext4 bs=1G count=16G
mkfs.ext4 rootfs.ext4 #格式化后才能挂载
sudo mkdir /mnt/rootfs #创建一个挂载点
sudo mount -t ext4 -o loop rootfs.ext4 /mnt/rootfs #使用loop选项来挂在我们创建的块设备
sudo cp /path/to/archriscv-lastest /mnt/rootfs #把文件放在目录中 将路径换成你自己的路径
sudo umount /mnt/rootfs #卸载块设备
```
## 从qemu启动
将我们编译好的Image文件放到qemu-riscv文件夹下，然后编辑一个bash脚本`run-qemu.sh`
```bash
#! /bin/sh
qemu-system-riscv64 \
    -machine virt \   # 配置虚拟机类型
    -kernel ./Image \ # 配置从kernel启动 
    -nographic \
    -append "console=ttyS0 root=/dev/vda rw ip=dhcp " \  # kernel启动选项
    -drive file=./rootfs.ext4,format=raw,id=hd0 \        
    -device virtio-blk-device,drive=hd0 \                # 配置硬盘
    -netdev user,id=net0,hostfwd=tcp::10022-:22 \
    -device virtio-net-device,netdev=net0                # 配置网络
```
配置执行权限`chmod +x run-qemu.sh`,从本目录下运行`./run-qemu.sh`
### 注意事项
启动之后没有root的密码，也就进不去系统，这是只需要配置一下启动文件
```bash
#! /bin/sh
qemu-system-riscv64 \
    -machine virt \   # 配置虚拟机类型
    -kernel ./Image \ # 配置从kernel启动 
    -nographic \
    -append "console=ttyS0 root=/dev/vda rw single init=/bin/bash ip=dhcp " \  # kernel启动选项,使用single选项进入单用户模式修改启动密码
    -drive file=./rootfs.ext4,format=raw,id=hd0 \        
    -device virtio-blk-device,drive=hd0 \                # 配置硬盘
    -netdev user,id=net0,hostfwd=tcp::10022-:22 \
    -device virtio-net-device,netdev=net0                # 配置网络
```
设置完密码之后再将`single init=/bin/bash`选项删除，这样就能进入正常系统了