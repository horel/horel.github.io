---
title: Arch Linux指南
comment: false
weight: 1
categories: ["Linux"]
tags:
  - Linux
sticky: true
date: 2021-04-26 22:50:04
---

## 安装前的准备工作

### 下载镜像
可以去[教育网联合镜像站](https://mirrors.cernet.edu.cn/os/archlinux)选择更合适的站点更快地获取最新的ISO
推荐北京外国语(bfsu)大学的镜像站，地址如下：[广度优先搜索(bfsu)大学开源镜像站](https://mirrors.bfsu.edu.cn/)

### 准备一个U盘
任意品牌，最好是USB3.0以上的，大于8G

### 制作启动盘
- win10/11系统
  - 使用ventoy软件做启动盘：[ventoy](https://www.ventoy.net)
  - 使用rufus软件烧录：[rufus](https://rufus.ie/zh)
- linux系统：
  - 先使用```lsblk```查看自己的U盘，找到对应的设备名称，例如 /dev/sdX（其中 X 是具体字母，如 sdb），然后直接使用dd命令烧录
    ```bash
    sudo dd if=/path/to/archlinux.iso of=/dev/sdX bs=4M status=progress conv=fsync
    ```

### 安装方案简述
- 分区时创建独立于 Windows 的启动分区（ESP）并挂载到 /efi，剩下的所有空间创建为一个大分区
- 文件系统使用 Btrfs，创建 @ 和 @home 子卷
- Bootloader 使用最常用的 GRUB；Swap（交换空间）使用 ZRAM（内存压缩）配合硬盘 Swap
- 联网工具使用最常用的 NetworkManager
- 桌面环境采用KDE Plasma
- 未开启32位源

## 连接SSH远程安装
### 联网
- 有线插网线直接连接
- 无线使用iwctl命令行工具连接wifi（此工具由 iwd 提供）
  - 启动，此时会进入 iwctl，提示符会产生变化。
    ```bash
    iwctl
    ```
  - 连接 
    ```bash
    device list #列出设备
    station wlan0 scan #扫描网络
    station wlan0 get-networks #列出所有扫描的wifi
    station wlan0 connect 【此处是你的wifi名字（不能是中文）】
    ```
  - 退出 iwctl
    ```bash
    exit
    ```

### 修改root密码
默认root密码为空，不允许使用ssh连接
```bash
passwd
```
### 开启SSH服务
```bash
systemctl start sshd
```
### 查看ip
```bash
ip a
```
### 远程连接
```bash
ssh root@192.168.0.xxx
```
## 基础系统安装
### 确认是否为 UEFI 模式

```bash
ls /sys/firmware/efi/efivars
```
若输出了一堆东西，即 efi 变量，则说明已在 UEFI 模式。否则请确认你的启动方式是否为 UEFI

### 更新系统时间

```bash
timedatectl set-ntp true
```
```bash
timedatectl status
```

### 硬盘分区(Btrfs方案)
> 新建分区
```bash
lsblk -pf  #查看当前分区情况
cfdisk /dev/nvme0n1 #选择自己要使用的硬盘进行分区
```
1. 如果是新硬盘的话会弹出选项，选 GPT
2. EFI 分区
上下方向键选中空闲空间，左右方向键选择 NEW 创建 512MB 的分区，类型（type）选择 EFI System
3. 根分区
其余空间全部分到一个分区里，类型 linux filesystem 不需要更改
4. 保存
选择 write，输入 yes 保存。quit 退出

> 格式化分区
1. 格式化 EFI 分区
```bash
mkfs.fat -F 32 /dev/nvme0n1p1  #EFI分区名
```
2. 格式化 Btrfs 根分区
```bash
mkfs.btrfs /dev/nvme0n1p2  #根分区名
```
加上 -f 参数可以强制格式化

> 创建 Btrfs 子卷
1. 挂载
```shell
mount -t btrfs /dev/nvme0n1p2 /mnt
  ```
2. 创建子卷
```shell
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
```
3. 确认
```shell
btrfs subvolume list /mnt
```
4. 取消挂载
```shell
umount /mnt
```

> 正式挂载
1. 挂载 root 子卷
```bash
mount -t btrfs -o subvol=/@,noatime,compress=zstd /dev/nvme0n1p2 /mnt
```
2. 挂载 home 子卷
```bash
mount --mkdir -t btrfs -o subvol=/@home,noatime,compress=zstd /dev/nvme0n1p2 /mnt/home
```
3. 挂载 EFI 分区（ESP）
```bash
mount --mkdir /dev/nvme0n1p1 /mnt/efi
```

### ~~硬盘分区(XFS方案)~~
<details>
<summary>[展开/收起]</summary>
先使用```lsblk```查看自己的硬盘，找到对应的设备名称
我在/dev/nvme0n1这块硬盘上分了三个区

- /boot   1024M	   ef00
- /       200G     8304
- /home   300G     8302
> 使用以下命令分区

```bash
lsblk
gdisk /dev/nvme0n1
用d删除旧分区
用n按上面列出的新建分区
用w确定并退出
```

> 格式化分区并挂载(XFS)
```bash
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.xfs /dev/nvme0n1p2
mkfs.xfs /dev/nvme0n1p3
```
```bash
mount /dev/nvme0n1p2 /mnt
mkdir /mnt/boot
mkdir /mnt/home
mount /dev/nvme0n1p1 /mnt/boot
mount /dev/nvme0n1p3 /mnt/home
```
</details>

### 选择镜像
> 手动设置镜像源
```bash
vim /etc/pacman.d/mirrorlist
# 最上面填入一个连接足够好的镜像站：
Server = https://mirrors.bfsu.edu.cn/archlinux/$repo/os/$arch
```
> 自动设置镜像源
```bash
reflector -p https -a 12 -c cn --v --sort rate --save /etc/pacman.d/mirrorlist
```
> 同步软件列表数据
```bash
pacman -Sy
```

### 安装必须软件包
> 基础软件包
```bash
pacstrap /mnt \
  base base-devel archlinux-keyring \
  linux-lts linux-headers linux-firmware \
  linux-zen linux-zen-headers \
  man man-db man-pages texinfo words \
  grub efibootmgr os-prober \
  networkmanager bluez openssh sudo \
  gcc gdb clang llvm cmake nodejs pnpm python pyright uv \
  zsh zsh-completions bash-completion exa zoxide \
  git git-delta wget fastfetch run-parts \
  vim neovim python-neovim xsel lua lua-language-server luarocks tree-sitter-cli \
  nvidia-open-dkms nvidia-utils libva-nvidia-driver \
  mesa xf86-video-amdgpu vulkan-radeon \
  amd-ucode btrfs-progs zram-generator
```

> 根据实际需求替换
```bash
  nvidia-open-dkms nvidia-utils libva-nvidia-driver #NVIDIA显卡驱动
  mesa xf86-video-amdgpu vulkan-radeon #AMD显卡驱动
  mesa vulkan-intel intel-media-driver #INTEL显卡驱动
  amd-ucode intel-ucode #ucode
  btrfs-progs xfsprogs xfsdump #文件系统工具
  zram-generator #ZRAM工具
```

### ~~硬盘Swap交换空间~~

<details>
<summary>[展开/收起]</summary>

- 如果内存大于等于 16G 且不需要休眠到硬盘功能，不做大型项目的话跳过硬盘 Swap，后面会配置更适合现代设备的内存 Swap（ZRAM）
- 硬盘 Swap 有 Swap 分区或者 Swap 文件两种方式，前者配置更简单，后者配置稍复杂，但是更加灵活。这里采用交换文件的方式。

1. 创建 Swap 文件

  > Btrfs方式

  ```bash
  btrfs filesystem mkswapfile --size 8g --uuid clear /mnt/swapfile
  ```
  ```bash
  swapon /mnt/swapfile
  ```

  > XFS方式
  ```bash
  dd if=/dev/zero of=/swapfile bs=1M count=16384 status=progress #创建16G的交换空间 大小根据需要自定 休眠需要大于等于内存
  chmod 600 /swapfile #设置正确的权限
  mkswap /swapfile #格式化swap文件
  swapon /swapfile #启用swap文件
  ```
  ```bash
  #在生成Fstab后向/etc/fstab 中追加如下内容
  /swapfile none swap defaults 0 0
  ```

</details>

### 生成Fstab

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

### Chroot至新系统

```bash
arch-chroot /mnt
```

### 本地化

```bash
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
hwclock --systohc
```
```bash
vim /etc/locale.gen
# 取消注释zh_CN.UTF-8和en_US.UTF-8
locale-gen
```
```bash
vim /etc/locale.conf
# 填入LANG=en_US.UTF-8
```

### 网络配置

```bash
vim /etc/hostname
```

填入自己的主机名，例如AORUS

```bash
vim /etc/hosts
```

填入如下，要注意主机名相同

```
127.0.0.1	localhost
::1		localhost
127.0.1.1	AORUS.localdomain	AORUS
```

### 设置密码

```bash
passwd
```
### 新建用户并授权

```bash
useradd -m -G wheel 用户名(horel)
EDITOR=vim visudo
取消注释 %wheel ALL=(ALL:ALL) ALL
passwd 用户名(horel)
```

### 安装grub
1. 安装必要的软件包
```bash
pacman -S --needed grub efibootmgr os-prober
```
2. 安装引导

注意此时 ESP 分区的位置在 /efi
```bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=Arch --recheck --removable
```
> 上面这段命令在 /efi/EFI/BOOT 目录生成 BOOTx64.efi 文件，把 grub 安装到了 /boot/grub，同时在主板的存储芯片（NVRAM）中生成对应的启动项。

3. 编辑 GRUB 的源文件
```bash
vim /etc/default/grub
```
这是生成 GRUB 的配置文件时需要用到的东西。

- 启动项记忆功能
  GRUB_DEFAULT=0 改成 =saved，再取消 GRUB_SAVEDEFAULT=true 的注释。
- 禁用 watchdog
  - GRUB_CMDLINE_LINUX_DEFAULT 里添加 nowatchdog 以及 modprobe.blacklist=sp5100_tco。
  - Intel CPU 用户把 sp5100_tco 换成 iTCO_wdt。
- 允许使用 os-prober 搜索其他系统
  取消最后一行 GRUB_DISABLE_OS_PROBER=false 的注释。

4. 生成启动流程 grub.cfg
```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

5. 初始化 Btrfs 环境块

通常环境变量会存储在 /boot/grub/grubenv 中，这与启动项记忆等实用功能相关，但 Btrfs 文件系统的特殊性导致了写入异常。从 GRUB 2.14 版本开始，可以初始化 Btrfs Header 中的部分区域用于 grubenv 相关功能。
```bash
grub-editenv - set ok=0
```
- grub-editenv 编辑 grubenv
- 短横杠代表 /boot/grub/grubenv 
- ok=0随便设置的，仅用来初始化Btrfs环境块

再删除ok变量
```bash
grub-editenv - unset ok
```
可以使用如下命令验证
```bash
grub-editenv - list
```
应该会看到类似下面这样的输出
```bash
env_block=512+1
```
若开启了```GRUB_SAVEDEFAULT=true```和```GRUB_DEFAULT=saved```，请重新生成配置文件：
```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

### ZRAM
ZRAM 将内存的部分空间用作交换空间。整理内存中的闲置数据，提高运行速度，扩大可用内存

1. 安装 zram-generator

   ```bash
   pacman -S --needed zram-generator
   ```

2. 编辑配置文件

   ```bash
   vim /etc/systemd/zram-generator.conf
   ```

   ```ini
   [zram0]
   zram-size = ram/2
   compression-algorithm = zstd
   ```

3. 禁用 zswap

   zswap 是 Swap 的缓存。需要交换的数据在存入交换空间之前会先被 zswap 压缩后暂时放进内存里。和 ZRAM 功能重复且引入了复杂性，故禁用。

   ```bash
   vim /etc/default/grub
   ```

   在 `GRUB_CMDLINE_LINUX_DEFAULT=""` 里写入 `zswap.enabled=0`。

   ```ini
   GRUB_CMDLINE_LINUX_DEFAULT="... zswap.enabled=0 ..."
   ```

4. 重新生成 GRUB 的配置文件

   ```bash
   grub-mkconfig -o /boot/grub/grub.cfg
   ```

### 启用网络和蓝牙服务

开启新系统的 NetworkManager 服务，注意大小写。

```bash
systemctl enable NetworkManager
```
开启蓝牙服务
```bash
systemctl enable bluetooth
```

### 更换shell
```bash
chsh -s /bin/zsh
chsh -s /bin/zsh horel
```

### 退出Chroot重启
```bash
exit
reboot
```

## 安装桌面环境前的准备

### 开启ssh服务
```bash
sudo systemctl enable sshd --now
```
此时ssh不允许使用root账户登录
```bash
ssh horel@192.168.0.xxx
```

### 配置CN源
```bash
sudo vim /etc/pacman.conf
```
文件底部写入
```bash
[archlinuxcn]
Server = https://mirrors.bfsu.edu.cn/archlinuxcn/$arch
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
```
同步数据库并安装 archlinuxcn 密钥
```bash
sudo pacman -Sy archlinuxcn-keyring
sudo pacman -Syu 
```

### pacman配置
修改添加带颜色、吃豆人、升级前后对比版本
```bash
sudo vim /etc/pacman.conf	
```
- Color
- ILoveCandy
- VerbosePkgLists

### AUR助手和降级工具
```bash
sudo pacman -S paru downgrade
```

### 字体
```bash
sudo pacman -S \
  noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra \
  ttf-nerd-fonts-symbols wqy-zenhei \
  ttf-jetbrains-mono-nerd ttf-maplemononormalnl-nf-cn-unhinted
```

### Snapper快照
1. 安装
```bash
sudo pacman -S snapper btrfs-assistant
```
2. 重启电脑用新的 initramfs 进入系统
```bash
reboot
```
3. 创建快照配置
```bash
sudo snapper -c root create-config /
sudo snapper -c home create-config /home
```

> 具体如何创建/管理/回滚/删除快照请查看这篇[文章](https://horel.github.io/btrfs%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97/)

4. 生成 GRUB 菜单入口
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## KDE桌面安装

### 安装KDE桌面
```bash
sudo pacman -S plasma-meta konsole dolphin qt6-multimedia-ffmpeg #安装plasma-meta元软件包以及终端和文件管理器
```

### 开启显示管理器
```bash
sudo systemctl enable plasmalogin
```
自 6.5 版本开始，plasma 同时提供 sddm 和 plasmalogin，推荐使用 plasmalogin。

### 安装软件
```bash
sudo pacman -S --needed \
  alacritty chromium flclash \
  ark 7zip unzip \
  mission-center imagemagick haruna flameshot gwenview
```
```bash
paru -S google-chrome visual-studio-code-bin
```

## 软件安装配置

### 恢复dotfiles

[我个人的dotfiles，请根据自身情况修改](https://github.com/horel/dotfiles.git)
```bash
git clone --bare https://github.com/horel/dotfiles.git $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir="$HOME/.dotfiles/" --work-tree="$HOME"'
dotfiles checkout -f
dotfiles config --local status.showUntrackedFiles no
dotfiles submodule update --init --recursive
dotfiles submodule update --remote --merge
```

### 自动恢复的配置

- 环境变量
  - .zprofile
  - .config/environment.d/envvars.conf
- NeoVim
  - .config/nvim
  - 运行一遍nvim，会自动恢复配置，网络错误执行.clean_nvim.sh重试
- fontconfig
  - .local/share/fontconfig 
  - 在设置里除等宽设置为等宽Monospace外，其余设置为无衬线Sans Serif
- Alacritty
- ZSH
  - .config/zsh
  - .cache/zsh/history


### Fcitx5输入法
> RIME 中州韵引擎+雾凇拼音
1. 安装
```bash
sudo pacman -S fcitx5-im fcitx5-rime rime-ice-git fcitx5-nord
```

1. 调整系统设置
- 打开 系统设置 > 键盘 > 虚拟键盘，选择 fcitx5 wayland 启动器，记得 应用。
- 系统设置 > 语言和时间 > 输入法，添加 rime（中州韵）。
- 中州韵配置
  - 切换输入法时提交原始字符串。
- 配置全局选项 可以设置切换输入法的快捷键。
  - 删除临时切换输入法。
- 配置附加选项 可以进行一些自定义设置。
  - 经典用户界面


<details>
<summary>[传统chinese-addons]</summary>

```bash
sudo pacman -S fcitx5-im fcitx5-chinese-addons fcitx5-pinyin-{zhwiki,moegirl} fcitx5-qt fcitx5-gtk fcitx5-material-color
```
> 主题配置参考：[fcitx5-material-color](https://github.com/hosxy/Fcitx5-Material-Color)
</details>

### hugo博客启动
```bash
hugo
hugo server --disableFastRender
```

### Tampermonkey
可以在实用工具导出再导入

### VSCode
直接登录github账号同步

## kde美化(推荐)
### 壁纸
在桌面右键，选择配置桌面。在新出现的窗口中右下角选择添加图片可以选择你想要的图片。
### 系统主题
系统设置 > 外观 > 全局主题 > 获取新的全局主题 ，搜索主题 layan，进行设置即可。
### 颜色
设置 LayanLight
### 窗口装饰
在 系统设置 > 外观 > 窗口装饰 中，获取新窗口装饰，搜索 layan，并应用即可。
### 系统图标
系统设置 > 外观 > 图标 > 获取新图标主题 ，搜索图标名 Tela-icon-theme，进行安装设置即可。
### SDDM 主题
系统设置 > 开机和关机 > 登录屏幕(SDDM) > 获取新登录屏幕 ，搜索 SDDM 主题 layan 并设置即可。
### 欢迎屏幕
设置 Kuro
### Grub
使用 [CRT-Amber GRUB Theme](https://www.gnome-look.org/p/1727268), 切换到英文, 注销再安装grub
```text
Installation:
Download and extract folder from zip.
Copy entire folder to your /boot/grub/themes directory.
Edit the /etc/default/grub file with Root permissions and change the #GRUB_THEME= line to #GRUB_THEME=/boot/grub/themes/crt-amber-theme/theme.txt
Run the command sudo update grub : sudo grub-mkconfig -o /boot/grub/grub.cfg
Theme will be in use next time you reboot your system.
```
### 其他设置
- 系统设置 > 鼠标和触摸板 > 鼠标，光标速度-0.60
- 系统设置 > 鼠标和触摸板 > 屏幕边缘，取消左上角屏幕边界的配置
- 系统设置 > 键盘 > 虚拟键盘，Fcitx 5 Wayland
- 系统设置 > 键盘 > 快捷键，火焰截图->进行截图Meta+F1
- 系统设置 > 键盘 > 快捷键，Alacritty->Meta+回车->Ctrl+Alt+T
- 系统设置 > 键盘 > 快捷键，KWin->窗口移动到下一桌面->Meta+Tab
- 系统设置 > 默认应用程序
- 系统设置 > 窗口管理 > 虚拟桌面 > 2行添加桌面
- 系统设置 > 会话 > 桌面会话，启动为空会话
- 系统设置 > 无障碍辅助 > 抖动后放大光标

## 作为虚拟机的额外配置
> 如果是在PVE这样的QEMU中安装的archlinux，推荐如下设置

```bash
sudo pacman -S qemu-guest-agent
```
在PVE中设置虚拟机的QEMU Guest Agent为启用。

## Btrfs快照创建/查看/删除/回滚

<details>
<summary>[展开/收起]</summary>

### 创建手动快照
```bash
sudo snapper -c root create -d "快照描述"
sudo snapper -c home create -d "快照描述"
```

### 管理快照
- 查看
```bash
sudo snapper -c root list
sudo snapper -c home list
```
- 删除
```bash
sudo snapper -c root delete 数字
sudo snapper -c home delete 数字
```

### 回滚快照
- btrfs-assistant 图形界面
- btrfs-assistant cli
```bash
sudo btrfs-assistant -l 
sudo btrfs-assistant -r 数字
reboot
```
- snapper
```bash
# 左边的数字6代表要使用的快照
# 右边的数字0代表当前状态
# undochange 回滚立刻生效，可能会导致系统异常，故不建议用它回滚 root
sudo snapper -c root undochange 6..0
```

</details>

## XFS备份和恢复

<details>
<summary>[展开/收起]</summary>

### 准备工作
```bash
sudo pacman -S xfsprogs
sudo mkdir -p /nas/xfs_backup
```
### 备份
```bash
sudo xfsdump -l 0 -L "root_backup_$(date +%Y%m%d)" -M "root_backup" -f /nas/xfs_backup/root_backup.dump /
```
```bash
sudo xfsdump -l 0 -L "home_backup_$(date +%Y%m%d)" -M "root_backup" -f /nas/xfs_backup/home_backup.dump /home
```
### 验证
```bash
sudo xfsdump -I
```
### 还原
1. 进入Live环境
2. 分区并格式化
3. 挂载目标分区
- 挂载/和/home
```bash
mount /dev/nvme1n1p2 /mnt
mkdir /mnt/home
mount /dev/nvme1n1p3 /mnt/home
```
- 开启交换分区
```bash
mkswap /dev/nvme0n1p1
swapon /dev/nvme0n1p1
```
4. 还原根分区（/）和家目录分区（/home）
```bash
sudo xfsrestore -f /nas/xfs_backup/root_backup.dump /mnt
sudo xfsrestore -f /nas/xfs_backup/home_backup.dump /mnt/home
```
5. 重建引导和配置文件
- 生成fstab：
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```
- 重新配置引导：
```bash
arch-chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=Arch --recheck
grub-mkconfig -o /boot/grub/grub.cfg
exit
```
- 卸载并重启：
```bash
umount -R /mnt
reboot
```

</details>

## ISSUES(常见的问题及解决方法)

<details>
<summary>[展开/收起]</summary>

### 启动Live后显示黑屏/花屏
若正常启动后花屏,说明显卡驱动有问题(例如NVIDIA显卡太新还没有开源驱动)
启动项按e添加```modprobe.blacklist=nouveau```以禁用开源驱动

### home下目录不存在或为中文
```bash
LANG=en_US.UTF-8 xdg-user-dirs-update --force
```

### 在sddm中不会自启numlock
- 创建文件并添加下列内容
```bash
sudo nvim /etc/sddm.conf.d/numlock.conf
```
```Numlock=on```
- 设置->键盘->Numlock打开

### efibootmgr里面有超级多启动项
这是之前其他系统和网络设备的残留的 NVRAM。用 efibootmgr 清理。

用这条命令列出所有的启动项：
```bash
sudo efibootmgr -v
```
找到无用的项目对应的编号删除：
```bash
sudo efibootmgr -b 0001 -B
```
此处的 0001 是编号。
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

隐藏 GRUB 中多出来的 EFI BootNext 菜单项
```bash
sudo vim /etc/default/grub
添加GRUB_DISABLE_BOOTNEXT=true
```

### Plasmalogin分辨率不对
设置里登陆屏幕选择应用Plasma设置

### Alacritty的行间距不对
重新装一遍nerd字体，如果是1080p的屏幕装微调过的字体版本
```bash
sudo pacman -S ttf-maplemononormalnl-nf-cn
```

### Grub问题
- 修复Grub引导项目为中文
```bash
sudo vim /etc/default/grub
LANG=en
```
- Grub的分辨率太小
  - 在 GRUB 启动菜单界面按 c 进入命令行。
  - 输入 videoinfo（部分老版本可用 vbeinfo）查看显卡和显示器支持的分辨率列表。
```bash
sudo vim /etc/default/grub
修改为GRUB_GFXMODE=1920x1080,auto
```

</details>