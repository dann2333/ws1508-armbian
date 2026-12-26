# ws1508-armbian

给 **迅雷赚钱宝二代 / 赚钱宝 Pro（型号 WS1508）** 移植的 Armbian，
基于官方 [armbian/build](https://github.com/armbian/build) 框架 + 主线 6.12 内核，
由 GitHub Actions 全自动编译，**开机自启 SSH**。

- **eMMC 版机器**：可以直刷内置存储，拔掉 U 盘照样开机。
- **NAND 版机器**：直刷引导（U-Boot），系统跑在 U 盘上（已验证用法）。
  内置 NAND（实测海力士 H27UBG8T2C，MLC 8KB 页）现已补齐 M8 new-OOB 与
  SLC 模拟支持，但尚未经实机读写验证，见下面「NAND 版：内置 NAND 的现状」。
- **已经装好的机器**：用 `apt` 升级，内核和设备树一起更新，**不用重刷**，
  见 [`docs/upgrading.md`](docs/upgrading.md)。

> WS1508 同时存在 **NAND** 和 **eMMC** 两种版本（连同一块 v1.1 主板都有两种），
> 本项目对两种都做了适配：eMMC 版可以完全跑在内置存储上，
> NAND 版推荐使用本项目的引导从 U 盘启动（内置 NAND 支持仍处实验验证阶段）。

---

## 硬件

| 项目 | 参数 |
|---|---|
| SoC | Amlogic S805（meson8b），4 核 Cortex-A5 @ 1.5GHz，32 位 ARMv7 |
| 内存 | **512MB** DDR3（单颗 x16 颗粒，16 bit 位宽） |
| 内置存储 | **4GB**，早期批次是裸 NAND，后期批次是 eMMC |
| 网口 | 100Mbps，RMII |
| USB | USB 2.0 × **1**（OTG，同时也是刷机口） |
| 指示灯 | 红 / 绿 / 蓝，分别接 GPIOAO_2 / 3 / 4 |
| 按键 | 1 个，接 GPIOAO_5 |
| 串口 | 主板 4 个焊盘，115200 8N1，3.3V |

⚠️ **别和 WS1608 搞混**：WS1608 是赚钱宝三代 / 玩客云（OneCloud），
它是 **1GB 内存 + 8GB eMMC**，硬件不一样。
网上流传的 `meson8b-ws1508.dts` 是从玩客云的设备树改的，
**内存节点忘了改**，一直写着 1GB —— 本项目已经修正为 512MB。

各代对比：

| 代 | 型号 | SoC | 存储 | 内存 |
|---|---|---|---|---|
| 一代 | WS1408 | S805 | 1Gb NAND | 256MB |
| **二代 / Pro** | **WS1508** | **S805** | **4GB NAND 或 eMMC** | **512MB** |
| 三代 / 玩客云 | WS1608 | S805 | 8GB eMMC | 1GB |

详见 [`docs/hardware.md`](docs/hardware.md)，里面有**怎么分辨自己的机器是 NAND 还是 eMMC**。

---

## 下载与刷机

到 [Releases](../../releases) 下载，然后按你的机器类型选：

| 你的机器 | 下载文件 | 刷入方式 | 结果 |
|---|---|---|---|
| **eMMC 版** | `Armbian-*.burn.img` | Amlogic USB Burning Tool | ✅ 直刷内置存储，完全脱离 U 盘 |
| **NAND 版** | `ws1508-uboot.burn.img` | Amlogic USB Burning Tool | ⚠️ 只刷引导，系统在 U 盘上 |
| **先试试看** | `Armbian-*.img.xz` | 解压后写入 U 盘 / SD 卡 | 不动内置存储 |

> 🔴 **NAND 版第一次刷本项目的引导，必须在烧录工具里勾上「擦除 flash」**
> —— `ws1508-uboot.burn.img` 也一样。本项目改了 NAND 分区表，不勾擦除时
> 烧录工具用 `store init 1` 初始化存储，分区表对不上会直接失败，一个分区
> 都写不进去。代价是一机一份的 `nkey`/`nsec` 永久丢失、本项目无法恢复。
> 详见 [`docs/flashing.md`](docs/flashing.md)。eMMC 版不受这条影响。

完整步骤（含进入刷机模式、救砖）见 [`docs/flashing.md`](docs/flashing.md)。

eMMC 版还有一条**更稳妥的备选路线**：只刷 `ws1508-uboot.burn.img`，
U 盘启动后 SSH 进去跑 `ws1508-install-to-emmc`，由它自己在 eMMC 上写标准
MBR 并把系统装进去。不依赖烧录工具的分区行为，失败了插回 U 盘就复原。

### 已经装好了？用 apt 升级，不用重刷

```bash
curl -fLO https://github.com/dann2333/ws1508-armbian/releases/latest/download/ws1508-apt-setup.sh
sudo bash ws1508-apt-setup.sh      # 只需一次：开启更新通道，并把内核升到最新
sudo reboot
```

之后就是普通的 `apt update && apt full-upgrade`。这一版起刷的新镜像已经自带更新通道。

> ⚠️ **之前发布的所有镜像都建议尽快跑一次上面的脚本**（不想升级就用
> `sudo bash ws1508-apt-setup.sh pin`）。Armbian 官方源里有和本项目内核同名、
> 但不带 WS1508 设备树的包；Armbian 发布 26.11.1 之后，老镜像上一次普通的
> `apt upgrade` 就会装上它，机器随即无法启动。原因和细节见
> [`docs/upgrading.md`](docs/upgrading.md)。

### 首次登录

刷完插网线通电，等约 1 分钟，然后：

```bash
ssh root@<设备IP>        # 也可以试 ssh root@ws1508.local
```

- 用户名：`root`
- 密码：`1234`（可在编译时通过 workflow 参数改，或直接填自己的 SSH 公钥）

**不需要接显示器，也不需要接串口。** 镜像里已经：

- 开机自启 `sshd`，允许 root 登录；
- 去掉了 Armbian 首次登录必须交互设置密码 / 建用户的向导；
- SSH 主机密钥在**首次开机时由 `armbian-firstrun` 重新生成**，
  所以不会所有人的机器长期共用同一份密钥。
  （镜像里保留了构建时的密钥：Armbian 的 `armbian-firstrun.service` 是
  `After=ssh.service`，构建期就删掉密钥的话，首次开机 sshd 会因为
  `sshd -t` 失败而根本起不来。）

> 🔒 刷完请立刻 `passwd` 改密码。默认密码是为了让你能进得去，不是为了长期用。
> 如果这台机器会暴露在公网上，建议编译时直接填 SSH 公钥并把
> `root_password_login` 关掉。

登录后可以运行 `ws1508-info`，它会告诉你这台机器是 NAND 还是 eMMC、
内存多大、根文件系统在哪、以及 **U-Boot 到底探测到了什么存储**
（这一项通过内核命令行 `ws1508.store=` 传进来）。

> **不需要串口。** 刷机、验证、日常使用全程只靠网线和 SSH。
> 蓝灯心跳闪 = 内核活着，红灯常亮 = 通电，机器拿到 IP 就说明一切正常。
> 串口只在"刷完完全不亮也不上网、想知道卡在哪"时才有用，
> 焊盘位置和安全接法见 [`docs/hardware.md`](docs/hardware.md#串口大多数情况下你不需要它)。

---

## NAND 版：内置 NAND 的现状

**结论：目前推荐且已验证的正式用法仍是「刷引导 + 从 U 盘启动」。**
内置 NAND 的两处硬阻塞已补齐驱动代码，但完整读写和内置启动尚未经过实机验证，
因此仍属于实验性功能。

第一份来自真实 WS1508 NAND 版的报告（[issue #2](../../issues/2)）给出了芯片：
海力士 **H27UBG8T2C**（ID `ad d7 94 91 60 44`），32Gbit **MLC**，
**8KB 页** + 640 字节 OOB，2MB 擦除块。此前这颗芯片卡死了两条路，现在已经按厂商源码补齐：

- **M8 控制器的「new OOB」模式（`ws1508-0107`）**：
  厂商驱动对大于 4KB 页的芯片置位 `NFC_REG_CFG` 的 `3 << 26`，将 16 字节用户 OOB 放在
  `info_buf` 开头并把各扇区 ECC 状态往后偏移 16 字节。现在主线 `meson_nand` 已实现该模式，
  可以驱动 8KB 页（`BCH40/1K` + 加扰器），不再因 `page > 4096` 直接拒绝。
  16KB 页芯片（如 issue #1 的 SanDisk，页+OOB 超过 16383 字节硬件 raw 上限）仍然拒绝。
- **MLC 的 SLC 模拟模式（`ws1508-0108`）**：
  UBI 拒绝直接挂载原始 MLC，但允许挂载启用 `MTD_SLC_ON_MLC_EMULATION`（`slc-mode`）的分区
  —— 只写配对页中的下页，容量减半。`ws1508-0108` 补上了海力士 20nm MLC 的 `dist6` 配对页表
  （与厂商 `pagelist_hynix256` 逐页一致），并在 `ofpart_core.c` 里做了保护（仅对有配对表的 MLC
  生效，不影响 SLC 或未知 MLC 芯片）。在 H27UBG8T2C 上，`ubi` 分区会以 SLC 模拟运行，可用空间约 **1.7GB**。

另一台 S805 盒子（MXQ，[issue #1](../../issues/1)）和 WS1508（[issue #2](../../issues/2)）
两份实机报告已确认驱动在 S805 上能跑通时钟、引脚复用、复位和读 ID。

### 安全防线（全部保留）

旧版本曾因主线海力士 ID 解码误把 H27UBG8T2C 算成 4KB 页，导致在 `meson_nand.allow_write=1`
下擦写落到错误的物理块上。以下防线全部保留：

- 默认设备树不启用 NAND 控制器；切换到 `meson8b-ws1508-nand.dtb` 后驱动默认**只读**
  （需显式加 `meson_nand.allow_write=1` 才放行写入）；
- `ws1508-0105` 按完整 ID 正确识别 H27UBG8T2C（8KB 页 / 640B OOB）；
- `ws1508-0106` 在芯片要求的 ECC 强度控制器放不下时一律只读，`allow_write=1` 也不放行；
- `ws1508-0102` 强制保护厂商引导与保留区，`vendor` 分区（前 384MiB）在设备树里也写死只读；
- `ws1508-install-to-nand` 在擦除前仍会检查分区是否已进入 SLC 模拟（`0x4000`）且可写，遇到未配对 MLC 或只读 MTD 直接退出。

**如果你在更早的旧版本上跑过 `ws1508-install-to-nand`：** 内置 NAND 的厂商区可能被写坏了一部分。
机器只要还能正常进 U-Boot 从 U 盘启动，就不影响使用；如果引导坏了，
按 [`docs/flashing.md`](docs/flashing.md) 用 USB Burning Tool（勾「擦除 flash」）重刷引导即可。

### 「从内置 NAND 启动」的现状

U-Boot 里的 `boot_nand`、`scripts/make-nand-image.sh`、`ws1508-install-to-nand` 都在仓库里，
每次 CI 构建也会把实验性的 `ws1508-nand.burn.img` 传到 Actions Artifacts。
但在有实机确认 `new OOB` 读写、ECC 和 UBIFS 启动全部正常之前，**NAND 安装包暂不随 Release 发布**。
有实机愿意测试的同学可以先切到 `meson8b-ws1508-nand.dtb`（保持默认只读），
跑 `ws1508-info` 和 `ws1508-nand-probe` 把 `dmesg` 贴到 issue 里。
设计细节和未验证项见 [`docs/hardware.md`](docs/hardware.md) 和 [`docs/development.md`](docs/development.md)。

### 为什么社区的直刷包说「只支持 eMMC」

它们用的是玩客云的 U-Boot，而玩客云是纯 eMMC 机器，那份 U-Boot **没有开
`CONFIG_CMD_NAND`**，于是 `get_device_boot_flag()` 压根不会去探测 NAND，
NAND 机器自然启动不了。本项目的 U-Boot 打开了这个选项，
NAND 和 eMMC 两种机器都能识别、都能刷、都能从 U 盘启动。

---

## 针对 512MB 内存做的事

这机器只有 512MB，跑通用镜像很容易一开机就被 OOM 教做人。镜像里默认：

- **zram 交换**：lz4 算法，disksize 为内存的 200%，压缩数据最多占用内存的 50%
  （即最多 ~1GB 交换空间，实际最多吃掉 ~256MB 真实内存）；
- `vm.swappiness=100`、`vm.page-cluster=0`（zram 是随机访问，预读邻页纯属浪费）、
  `vm.vfs_cache_pressure=200`、更小的 dirty 比例；
- systemd journal 只放内存，上限 16MB；`armbian-ramlog` 缩到 32MB；
- 屏蔽掉这机器用不上或会在后台吃内存的服务：
  `ModemManager`、`bluetooth`、`wpa_supplicant`（没有无线硬件）、
  `apt-daily*` 定时器、`unattended-upgrades`、`man-db` 索引；
- 默认编译 `minimal` 镜像（可在 workflow 里改成 `cli`）。

具体见 [`userpatches/customize-image.sh`](userpatches/customize-image.sh)。

---

## 自己编译

### 用 GitHub Actions（推荐）

1. Fork 本仓库；
2. Actions → **Build WS1508 Armbian** → **Run workflow**；
3. 可选参数：
   - `release`：`trixie`(Debian 13，默认) / `bookworm`(Debian 12) / `noble`(Ubuntu 24.04) / `resolute`(Ubuntu 26.04)
   - `build_type`：`minimal`（推荐）/ `cli`
   - `root_password`：默认 root 密码
   - `ssh_authorized_key`：直接塞一把 SSH 公钥进去
4. 跑完在 Releases / Artifacts 里下载。手动触发且勾了 `publish_release` 的构建会发布 Release，
   同时也发布这一版的 apt 仓库（见 [`docs/upgrading.md`](docs/upgrading.md)）。

### 本地编译

需要 x86_64 的 Ubuntu 22.04/24.04 或 Debian 12/13，以及 root 权限：

```bash
# u-boot 用的是厂商自带的 32 位 x86 工具链，所以要开 i386 multiarch
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install -y build-essential git curl xz-utils python3 apt-utils \
    android-sdk-libsparse-utils device-tree-compiler \
    libc6:i386 zlib1g:i386 libstdc++6:i386

git clone https://github.com/dann2333/ws1508-armbian
cd ws1508-armbian

bash scripts/build-uboot.sh                    # 引导（约 3 分钟）
sudo -E bash scripts/build-armbian.sh build    # Armbian 镜像（较慢）
sudo -E bash scripts/make-burn-image.sh        # 打包直刷镜像
sudo -E bash scripts/make-apt-repo.sh          # 可选：把内核 / 板级包排成 apt 仓库
```

产物在 `output/` 下。

---

## 仓库结构

```
uboot/
  configs/m8b_ws1508.h        U-Boot 板级配置（开了 CONFIG_CMD_NAND，改了启动顺序）
  m8b_ws1508/                 板级代码：LED / 按键 / SD / USB / RMII 网口 / DDR 时序 / 分区表
  boards.cfg.append           注册到 U-Boot 板列表
userpatches/
  config/boards/ws1508.conf   Armbian 板级定义
  bootscripts/boot-ws1508.cmd 启动脚本
  bootenv/ws1508.txt          /boot/armbianEnv.txt 模板
  kernel/archive/meson-6.12/
    0000.patching_config.yaml 让 Armbian 自动把 dts 塞进内核并改 Makefile
    dt/meson8b-ws1508.dts     设备树（512MB 内存 / 基址 0、RMII 网口、USB OTG/Host 修复）
    dt/meson8b-ws1508-nand.dts  裸 NAND 版设备树（实验性，默认不用；ubi 分区带 slc-mode）
    0052-*.patch / 0057-*.patch / fix-CVE-2026-98432.patch
                              适配 Linux 6.12.123 的 Armbian 同名补丁覆盖
    ws1508-0100..0102-*.patch 给 meson_nand.c 加 meson8/meson8b 支持的内核补丁
                              （DMA info 缓冲区定尺 / SoC 支持 / 厂商区写保护）
    ws1508-0103-*.patch       dt-bindings: amlogic,meson-nand.yaml 加两个 compatible
    ws1508-0104-*.patch       arch/arm/boot/dts/amlogic/meson8b.dtsi 加 NFC 节点和引脚
    ws1508-0105-*.patch       nand_ids.c 按完整 ID 收录海力士 H27UBG8T2C（主线把它误认成 4KB 页）
    ws1508-0106-*.patch       ECC 满足不了芯片要求时强制只读；日志打印芯片完整 ID
    ws1508-0107-*.patch       meson_nand.c 实现 M8「new OOB」模式（支持 >4KB 页）并修正读前 info DMA 清零
    ws1508-0108-*.patch       海力士 20nm MLC dist6 配对页表 + ofpart slc-mode 安全守卫
  extensions/ws1508-nand.sh   打开 MTD / 裸 NAND 的内核配置
                              （编译时带 WS1508_NAND_SLUB_DEBUG=yes 可加 SLUB 调试）
  extensions/ws1508-bsp.sh    把 ws1508-* 工具放进板级支持包，写 apt pin，给镜像开更新通道
  customize-image.sh          SSH 自启 + 512MB 调优
  overlay/ws1508-info         报告机器型号、存储类型、更新通道状态
  overlay/ws1508-apt-setup    开启 / 修复 apt 更新通道和 pin（老设备从 Release 下载 .sh 版）
  overlay/ws1508-install-to-emmc  在机器上把系统装进 eMMC（自己写 MBR）
  overlay/ws1508-install-to-nand  装进内置 NAND（实验性；未配对 MLC 会直接拒绝）
  overlay/ws1508-nand-probe   裸 NAND 只读诊断 / dump 工具
scripts/
  common.sh                   共用配置（U-Boot 与 Armbian 均固定到验证过的 commit）
  build-uboot.sh              编译 U-Boot 并打包引导刷机包
  build-armbian.sh            调用 armbian/build 编译镜像（给每次构建的包打上递增版本号）
  make-burn-image.sh          合成完整直刷镜像
  make-apt-repo.sh            把内核 / 设备树 / 板级包排成 apt 仓库，随 Release 发布
  make-nand-image.sh          NAND 内核包（实验性，只作为构建产物，不随 Release 发布）
docs/
  flashing.md                 刷机、救砖
  upgrading.md                不重刷的 apt 升级
  hardware.md                 硬件细节、NAND / eMMC 分辨、串口
  development.md              开发笔记、已验证 / 未验证的东西
```

---

## 来源与致谢

- [armbian/build](https://github.com/armbian/build) —— Armbian 编译框架
- [syb999/uboot-onecloud](https://github.com/syb999/uboot-onecloud) —— 玩客云的 Amlogic BSP U-Boot，
  本项目的 `m8b_ws1508` 板级由它的 `m8b_onecloud` 派生
- [hzyitc/AmlImg](https://github.com/hzyitc/AmlImg) —— 打包 / 解包晶晨刷机镜像
- hzyitc —— 最早的玩客云主线移植与 `meson8b-ws1508.dts` 原始作者
- [lunatickochiya/Matrix-Action-Openwrt](https://github.com/lunatickochiya/Matrix-Action-Openwrt)
  —— WS1508 的 OpenWrt 移植与设备树
- [@kqkq](https://github.com/kqkq)（[#3](../../issues/3) / [#4](../../pull/4)）——
  定位并修复了 WS1508 的 USB OTG / Host 模式设备树配置问题
- [@SoraKasvgano](https://github.com/SoraKasvgano)（[#2](../../issues/2)）——
  第一份真实 WS1508 NAND 版的数据，查出了内核对海力士 H27UBG8T2C 的误识别
- [@eloirotava](https://github.com/eloirotava)（[#1](../../issues/1)）——
  在另一台 S805 上实测了本项目的 NAND 驱动
- 恩山无线论坛与各位折腾赚钱宝的网友

## 许可

设备树与 U-Boot 板级代码沿用上游许可（GPL-2.0）。
其余脚本与文档以 GPL-2.0 发布。
