========================================
QEMU UINTR 模拟环境搭建指南（Ubuntu 24.04）
========================================

本仓库是带 x86 UINTR（用户态中断）模拟的 QEMU 6.2 分支。本文说明如何在
Ubuntu 24.04 上安装依赖、编译 QEMU、制作 guest rootfs，并给出启动脚本。

环境约定：

- QEMU 源码：``~/qemu-uintr-x86``
- 带 UINTR 补丁的内核：``~/uintr-linux-kernel``（产物 ``build/arch/x86/boot/bzImage``）
- rootfs 镜像：``~/rootfs.img``
- 启动脚本：``~/run.sh``


安装依赖
========

基础编译依赖（只需要这些即可编译 x86_64-softmmu）::

  sudo apt update
  sudo apt install -y build-essential ninja-build pkg-config git \
      python3 python3-venv meson \
      libglib2.0-dev libpixman-1-dev zlib1g-dev

VirtFS / 9p 共享依赖（``-virtfs`` 必需，缺一个 VirtFS 就会被禁用）::

  sudo apt install -y libcap-ng-dev libattr1-dev

可选特性依赖（按需，不装会自动关闭对应功能）::

  sudo apt install -y libusb-1.0-0-dev libaio-dev libgnutls28-dev \
      libcapstone-dev libslirp-dev

说明：

- 本仓库已启用 ``slirp`` 和 ``dtc`` 子模块，即使不装 ``libslirp-dev``
  也能用内置源码编译。
- ``libfdt-dev`` 对 x86_64 target 不是必需。
- 不需要 ``libxen-dev``：下面的 configure 会关闭 Xen 后端。


编译 QEMU
=========

QEMU 6.2 搭配 Ubuntu 24.04 的 GCC 13 时，会额外报出
``-Wenum-int-mismatch``（例如 ``replay_time.c``、``fpu/softfloat.c``
里 enum 与 unsigned int 的声明不一致）。在默认的 ``-Werror`` 下这类
警告会变成编译错误，用编译选项降级即可，不需要修改源码。任选其一：

1. ``--disable-werror``：关闭全部警告升级（本文采用，最省事）；
2. 只降级这一类警告::

     --extra-cflags="-Wno-error=enum-int-mismatch"

   注意是 ``-Wno-error=``，直接写 ``-Werror=enum-int-mismatch`` 反而会把
   它强制升级为错误。

编译命令::

  cd ~/qemu-uintr-x86
  mkdir -p build
  cd build
  ../configure --target-list=x86_64-softmmu \
      --enable-debug \
      --enable-trace-backends=log \
      --disable-xen \
      --disable-capstone \
      --disable-werror
  make -j$(nproc)

参数说明：

- ``--target-list=x86_64-softmmu``：只编译 x86_64 系统模拟，显著减少编译时间。
- ``--enable-debug``：带 ``-g`` 和断言，方便调试 UINTR 模拟。
- ``--enable-trace-backends=log``：trace 事件输出到日志，不依赖 tracefs。
- ``--disable-xen``：不链接 ``libxen*``（Ubuntu 24.04 只有 Xen 4.17，
  而原二进制需要 4.16，关闭最省事）。
- ``--disable-capstone``：不编译反汇编器，少一个依赖。
- ``--disable-werror``：GCC 13 下必须，否则 configure 自检都可能失败。

编译完成后确认 VirtFS 已启用::

  ./qemu-system-x86_64 -device help | grep 9p
  ./qemu-system-x86_64 --version

应能看到 ``virtio-9p-pci``，版本为 ``6.2.94``。


制作 rootfs
===========

下面用 ``debootstrap`` 制作一个 Ubuntu 22.04（jammy）的 ext4 根文件系统镜像。
需要 root 权限。

1. 创建并格式化镜像::

     cd ~
     truncate -s 4G rootfs.img
     mkfs.ext4 -F rootfs.img

2. 挂载并安装基础系统::

     sudo mkdir -p /mnt/rootfs
     sudo mount -o loop rootfs.img /mnt/rootfs
     sudo debootstrap --arch=amd64 \
         --include=openssh-server,iproute2 \
         jammy /mnt/rootfs http://mirrors.aliyun.com/ubuntu/

3. 准备 chroot 环境并设置 root 密码::

     sudo mount --bind /dev  /mnt/rootfs/dev
     sudo mount -t proc  proc /mnt/rootfs/proc
     sudo mount -t sysfs sys  /mnt/rootfs/sys
     sudo cp /etc/resolv.conf /mnt/rootfs/etc/resolv.conf
     sudo chroot /mnt/rootfs /bin/bash

   在 chroot 内执行::

     passwd root
     ssh-keygen -A
     sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
     apt update
     apt install -y openssh-server iproute2
     exit

4. 写入 ``/init``（本环境不使用 systemd，直接由内核启动脚本）::

     sudo tee /mnt/rootfs/init >/dev/null <<'EOF'
     #!/bin/sh
     mount -t proc none /proc
     mount -t sysfs none /sys
     echo -e "\nBoot took $(cut -d' ' -f1 /proc/uptime) seconds\n"
     /etc/rc.local
     export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
     mkdir -p /dev/pts
     mount -t devpts devpts /dev/pts
     exec setsid -c /bin/bash
     EOF
     sudo chmod +x /mnt/rootfs/init

   ``setsid -c`` 让 bash 成为会话首进程并取得控制终端，否则串口 shell 没有
   前台进程组，Ctrl-C / Ctrl-Z 都不会生效。

5. 写入 ``/etc/rc.local``（网络、9p 共享、sshd）::

     sudo tee /mnt/rootfs/etc/rc.local >/dev/null <<'EOF'
     #!/bin/sh
     ip link set lo up
     ip link set eth0 up
     ip addr add 10.0.2.15/24 dev eth0 2>/dev/null
     ip route add default via 10.0.2.2 2>/dev/null
     rm -f /etc/resolv.conf
     echo "nameserver 10.0.2.3" > /etc/resolv.conf

     # 挂载宿主机共享目录（对应 run.sh 的 mount_tag=host0）
     mkdir -p /host
     grep -q ' /host ' /proc/mounts || \
         mount -t 9p -o trans=virtio,version=9p2000.L,rw,noatime,cache=loose,msize=131072 \
             host0 /host

     # 启动 sshd（无 systemd）
     mkdir -p /run/sshd
     [ -x /usr/sbin/sshd ] && /usr/sbin/sshd

     exit 0
     EOF
     sudo chmod +x /mnt/rootfs/etc/rc.local

6. 卸载并检查::

     sudo umount /mnt/rootfs/dev /mnt/rootfs/proc /mnt/rootfs/sys
     sudo umount /mnt/rootfs

   注意：guest 内核必须支持 9p。若使用集群内的 UINTR 内核，需要打开::

     CONFIG_NET_9P=y
     CONFIG_NET_9P_VIRTIO=y
     CONFIG_9P_FS=y

   否则 ``mount -t 9p`` 会报 ``unknown filesystem type '9p'``。


启动脚本 run.sh
===============

脚本内容如下，保存为 ``~/run.sh`` 并 ``chmod +x``：

.. code-block:: bash

   #!/bin/bash

   # rootfs disk image built from debootstrap Ubuntu 22.04
   DISK=~/rootfs.img

   PORT=2333

   # qemu executable file
   QEMU=~/qemu-uintr-x86/build/qemu-system-x86_64

   # linux uintrd boot image
   KERNEL=~/uintr-linux-kernel/build/arch/x86/boot/bzImage

   # BIOS
   BIOS=~/qemu-uintr-x86/pc-bios/bios-256k.bin

   # VGA BIOS
   VGABIOS=~/qemu-uintr-x86/pc-bios/vgabios-stdvga.bin

   # firmware search path
   export QEMU_BIOS=~/qemu-uintr-x86/pc-bios

   $QEMU -smp 6  \
   -L $QEMU_BIOS \
   -machine q35,kernel_irqchip=split \
   -m 4096M   -nographic -cpu qemu64  \
   -kernel $KERNEL \
   -drive file=$DISK,if=virtio,format=raw \
   -virtfs local,path=/home/zwp,mount_tag=host0,security_model=mapped-xattr,id=host0 \
   -append "root=/dev/vda rw rootfstype=ext4 console=ttyS0 init=/init" \
   -netdev user,id=net,hostfwd=tcp::$PORT-:22 -device virtio-net-pci,netdev=net \
   -serial mon:stdio \
   -device VGA,romfile=$VGABIOS \
   -bios $BIOS

   # if log collection is needed, use -d
   # but booting speed will be slow.
   # -d cpu,exec \
   # -D qemu.log

要点：

- ``-cpu qemu64`` 需要能暴露 UINTR（本 fork 的模拟）。
- ``-virtfs local,path=/home/zwp,...`` 把宿主机 ``/home/zwp`` 共享为 9p，
  guest 内挂到 ``/host``。
- ``-netdev user`` + ``hostfwd tcp::2333-:22``：宿主机可用
  ``ssh -p 2333 root@127.0.0.1`` 登录 guest。
- 退出方式与关机流程见下一节，**不要直接关闭终端窗口或 kill QEMU**。


同步与关机
==========

``rootfs.img`` 以 virtio-blk（``if=virtio``）挂载，QEMU 默认使用 writeback
缓存：guest 的写操作先进内核页缓存，再由内核回写。直接关窗口、``kill``
QEMU 或 ``Ctrl-A X`` 强退，会丢掉尚未回写的元数据，导致下一次启动出现::

  EXT4-fs error (device vda) in ext4_free_inode: Corrupt filesystem

因此每次停止虚拟机都按下面的顺序操作。

1. 在 guest 内同步并关机::

     sync
     sync
     poweroff -f

   - ``sync`` 把页缓存和文件系统日志刷到磁盘；连续执行两次是为了覆盖
     “第一次 sync 期间仍有新写入”的情况。
   - 本 rootfs 没有 systemd/init 服务管理，``poweroff`` 需要 ``-f`` 才会
     直接调用 reboot(2) 并落盘关机；不加 ``-f`` 可能只是停止部分服务。
   - 如果 shell 已经卡死，可用 SysRq 兜底（需 ``/proc/sys/kernel/sysrq``
     非 0）::

       echo s > /proc/sysrq-trigger   # sync
       echo u > /proc/sysrq-trigger   # 重新挂载为只读
       echo o > /proc/sysrq-trigger   # 关机

2. 在宿主机确认 QEMU 进程已退出::

     pgrep -a qemu-system

   没有输出才表示镜像已完全释放，可以再次启动或对镜像做 ``e2fsck``。
   同一镜像被两个 QEMU 同时打开会直接损坏文件系统。

3. 只有在 guest 完全无响应时才强退：先 ``Ctrl-A C`` 进入 QEMU monitor，
   再执行 ``quit``（或直接 ``Ctrl-A X``）。这属于非正常关机，下次启动前
   建议先检查::

     sudo e2fsck -f -y ~/rootfs.img

如果希望进一步降低损坏概率，可以把 run.sh 里的 ``-drive`` 改成
``cache=writethrough``:

.. code-block:: bash

   -drive file=$DISK,if=virtio,format=raw,cache=writethrough

代价是写性能下降；``cache=none`` 介于两者之间，但要求 I/O 对齐，一般
场景用默认值 + 规范关机即可。
