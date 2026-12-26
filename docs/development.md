# 开发说明

这份文档记录移植过程中的关键决定和依据，方便后来者维护。

---

## 启动链

```
S805 片内 ROM
  └─ 从内置闪存（NAND 或 eMMC）读 bootloader 分区
       └─ DDR.USB (ddr_init)  ← 自动探测 DDR 位宽与容量
            └─ UBOOT_COMP.USB (UCL 压缩的 u-boot)
                 └─ u-boot
                      ├─ update 1000        留 1 秒给 USB 烧录工具
                      ├─ get_device_boot_flag()  探测 NAND → eMMC
                      └─ bootcmd: usb → sd → emmc → nand
                           ├─ 前三档：fatload ${bootdev} boot.scr && autoscr
                           │    └─ Armbian boot.scr（由 boot-ws1508.cmd 编译而来）
                           └─ nand（boot_nand，仅 ${store}=1）：不经过 boot.scr
                                └─ imgread kernel boot ${addr} && bootm ${addr}
                                     └─ Android boot.img：uImage + 裸 initrd + dtb
                                     ├─ 读 armbianEnv.txt 拿 rootdev
                                     ├─ fatload uImage / uInitrd / dtb/${fdtfile}
                                     └─ bootm
                                          └─ u-boot 用实测 DDR 容量重写 /memory 节点
                                               └─ Linux 6.12
```

关键点：`${bootdev}` 由 u-boot 设置，`boot.scr` 之后所有的加载都用同一个
`${bootdev}`。所以**同一个镜像**从 U 盘、SD 卡还是 eMMC 启动都不用改。

---

## 为什么要自己编 U-Boot，而不是直接用玩客云的

社区现有的 WS1508 方案都是「刷玩客云 hzyitc 的 U-Boot 底包 + 改 dtb 和启动脚本」。
那样能用，但有两个问题：

### 1. NAND 版机器刷不了（这是最主要的原因）

`arch/arm/lib/board.c` 里的 `get_device_boot_flag()` 长这样：

```c
#ifdef CONFIG_CMD_NAND
    if (failed || POR_NAND_BOOT()) {
        ...
        if (amlnf_init(0x5) == 0) { device_boot_flag = NAND_BOOT_FLAG; return; }
        failed = true;
    }
#endif
#ifdef CONFIG_CMD_MMC
    if (failed || POR_EMMC_BOOT()) {
        ...
        if (emmc_init() == 0) { device_boot_flag = EMMC_BOOT_FLAG; return; }
        failed = true;
    }
#endif
```

玩客云是纯 eMMC 机器，`m8b_onecloud.h` 里**没有** `CONFIG_CMD_NAND`
（`build/include/autoconf.mk` 里只有 `CONFIG_CMD_MMC=y`），
整个 NAND 分支被编译掉了。于是 NAND 版 WS1508 永远探测不到自己的存储，
`device_boot_flag` 停在 `CARD_BOOT_FLAG`，U-Boot 既读不了闪存也没法接受烧录。

这正是恩山上那些直刷包统一写着「只支持 emmc 的」「nand 的刷不了」
「写入也没用，启动不了的」的根本原因。

`m8b_ws1508.h` 加了一行 `#define CONFIG_CMD_NAND 1` 就解决了 ——
amlnf 驱动本来就因为 `CONFIG_NEXT_NAND=y` 编进去了，缺的只是这个开关。
USB 烧录路径（`drivers/usb/gadget/v2_burning/`）用的也是运行期的
`device_boot_flag`，所以同一个 U-Boot 二进制能给两种机器烧录。

编译产物里可以直接验证：

```console
$ strings build/u-boot-orig.bin | grep "try .* boot"
try emmc boot
try nand boot
```

`scripts/build-uboot.sh` 会做这个检查，缺任何一个就拒绝出包。

### 2. `CONFIG_CMD_NAND` 本身还不够

只开这个宏还是不行 —— 这一点是代码审查抓出来的，我一开始漏了。
`get_device_boot_flag()` 是这么写的：

```c
device_boot_flag = CARD_BOOT_FLAG;     // ← 先设成 CARD
...
    if(amlnf_init(0x5) == 0) {
        device_boot_flag = NAND_BOOT_FLAG;   // ← 想在成功后再设成 NAND
```

而 `amlnf_init()` 第一件事就是 `get_boot_device()`
（`drivers/amlnf/dev/amlnf_dev.c`），它读的正是这个全局变量：

```c
if(device_boot_flag == CARD_BOOT_FLAG){
    boot_device_flag = -1;
    aml_nand_msg("CARD BOOT: not init nand");
    return -1;
}
```

于是 `amlnf_init()` 在真正碰 NAND 之前就返回 -1，那句
`device_boot_flag = NAND_BOOT_FLAG` **永远执行不到**。表现是串口打出
`try nand boot` 紧接着 `CARD BOOT: not init nand`，然后什么都没发生。

`uboot/patches/0001-board-set-NAND_BOOT_FLAG-before-probing-NAND.patch`
把顺序改过来：探测前先认领 `NAND_BOOT_FLAG`，失败再还回 `CARD_BOOT_FLAG`。
eMMC 那一支不用改，`emmc_init()` 不看这个变量（这也是为什么玩客云一直没事）。

反汇编可以验证补丁生效（`mov r6,#1` 存进去，然后才 `bl amlnf_init`）：

```console
$ arm-none-eabi-objdump -d build/arch/arm/lib/board.o | sed -n '/<get_device_boot_flag>:/,/^$/p'
 11c: mov r3, #3     ← 初始 CARD_BOOT_FLAG
 1b8: mov r6, #1     ← NAND_BOOT_FLAG，补丁加的
 1c0: mov r0, #5     ← amlnf_init(0x5)
 1dc: mov r3, #3     ← 失败还回 CARD_BOOT_FLAG
```

`scripts/build-uboot.sh` 会检查补丁是否在位，不在就拒绝出包。

### 3. 启动顺序

玩客云的 `CONFIG_BOOTCOMMAND` 只有 `run boot_emmc_armbian`，
NAND 机器无路可走。本项目改成 `usb → sd → emmc → nand`，
既让 NAND 机器能从 U 盘跑，也给所有机器留了一条不用拆机的救砖通道。
NAND 那一档排在最后是故意的：插着 U 盘就一定优先 U 盘，
所以内置系统装挂了也总有退路。

---

## DDR：一份时序覆盖两种容量

`uboot/m8b_ws1508/firmware/timming.c` 是从玩客云**原样复制**的，
只改了 `#error` 里的板子名。这是有意的：

- `CONFIG_DDR_MODE_AUTO_DETECT` → `ddr_mode_auto_detect()` 依次试
  32bit、16bit lane0+2、16bit lane0+1，哪个能初始化成功用哪个；
- `CONFIG_DDR_SIZE_AUTO_DETECT` → `ddr_size_auto_detect()` 依次试
  256MB / 512MB / 1GB。

WS1508（单颗 x16，512MB）实测落在 `16 bit mode lane0+1` + `512MB`，
玩客云（双颗，1GB）落在 32bit + 1GB，同一份时序都能跑。

`m8b_ws1508.h` 里只把 `PHYS_MEMORY_SIZE` 改成 `0x20000000`，
那个宏不参与 DDR 初始化，只用来定 `CONFIG_SYS_BOOTMAPSZ`。

**没有**定义 `CONFIG_DDR_MODE_AUTO_DETECT_SKIP_32BIT`：
它能省掉一次注定失败的 32bit 尝试，但万一真有哪批 WS1508 焊了两颗内存，
跳过 32bit 就直接起不来了。省的那点时间不值这个风险。

---

## 设备树

`userpatches/kernel/archive/meson-6.12/dt/meson8b-ws1508.dts`
基于 hzyitc / lunatickochiya 的社区版本，主要改了以下几处：

| 改动 | 原因 |
|---|---|
| `memory` 节点 1GB → 512MB | 原版是从玩客云复制时漏改的，见 `hardware.md` |
| `memory` 基址 `0x40000000` → `0x00000000` | 所有主线 meson8b 板子都写 0x40000000，但那个值从来没生效过（引导总会重写）。真实基址是 0，见下 |
| `&usb0` 加 `dr_mode = "otg"` + `usb-role-switch` + `role-switch-default-mode = "host"` | 原版把 `dr_mode` 错写在 `&usb0_phy` 上，导致 `&usb0` 走默认 host 模式并在浮空 ID 脚上触发 `phy-meson8b-usb2` 的 ACA 检测报错 `-EINVAL`（issue #3 / PR #4，感谢 `@kqkq`） |
| 蓝灯触发器换成 `heartbeat` | 原版是 `usb-host`；`heartbeat` 让没串口时也能看出内核死没死 |
| 去掉 `RTL8211F` 注释 | 那是玩客云的千兆 PHY，WS1508 是 RMII 百兆，注释会误导人 |

保留不动的：RMII 网口配置、`&sdhc` eMMC、`&sdio` SD 卡槽、
PWM 调压 —— 这些社区版本是对的。

### 接入 Armbian 与固定 6.12 LTS 版本的方式

没有写 `.patch` 文件，而是用 Armbian 自带的设备树自动打补丁器：

```
userpatches/kernel/archive/meson-6.12/
├── 0000.patching_config.yaml
└── dt/meson8b-ws1508.dts
```

`0000.patching_config.yaml` 里的 `dts-directories` 让 Armbian 把 `dt/` 下的
所有 `.dts` 拷进 `arch/arm/boot/dts/amlogic/`，
`auto-patch-dt-makefile` 让它往那个目录的 Makefile 追加
`dtb-$(CONFIG_MACH_MESON8) += meson8b-ws1508.dtb`。

好处是**没有上下文可冲突** —— 上游怎么改 amlogic 的 Makefile 都不用 rebase。

> 注意 config 变量是 `CONFIG_MACH_MESON8` 而不是 `MESON8B`：
> 内核里 meson8b 的板子全挂在 MESON8 这个符号下面。

Armbian 上游的 `meson_common.inc` 目前把 `meson` 家族的 `current` 分支钉在较旧的
`tag:v6.12.28`。本项目在 `userpatches/config/boards/ws1508.conf` 里通过
`post_family_config_branch_current__ws1508_kernel()` 把内核升级到更新的 6.12 LTS 标签
（当前 `tag:v6.12.123`），并在 `userpatches/kernel/archive/meson-6.12/` 下提供对应的
同名补丁覆盖（刷新随上游 Hz 单位改造冲突的 `0052` / `0057`，并用 0 字节覆盖文件跳过已合入
主线的 `fix-CVE-2026-98432.patch`）。

`KERNELPATCHDIR` 是 Armbian 按 `archive/${LINUXFAMILY}-${KERNEL_MAJOR_MINOR}`
推出来的，也就是 `archive/meson-6.12`。
如果哪天 Armbian 把 meson 家族的内核换了版本，这个目录就不会被读到，
dtb 会**悄无声息地**从镜像里消失。`scripts/build-armbian.sh` 会检测
上游实际配置的版本，把 `0000.patching_config.yaml` 和
`dt/meson8b-ws1508.dts` 镜像到新目录，同时打印警告。
**只搬这两样**：`meson-6.12/` 下的 `.patch` 文件和 NAND 版 dts 都留在原地，
理由见下面「镜像里做的验证」。

---

## 加载地址：512MB 板子最容易踩的雷

`boot-ws1508.cmd` 一开始是照抄 Armbian 的 `boot-onecloud.cmd` 的，
它把 `armbianEnv.txt` / uImage / dtb / uInitrd 加载到
`0x20800000` / `0x21800000` / `0x22000000`。
玩客云有 1GB，这些地址（520~544MB）都在内存里，没问题。
**WS1508 只有 512MB，内存到 `0x20000000` 就结束了。**

而且后果比"地址没有内存"更直接：`CONFIG_ACS` 会让 `dram_init()` 调用
`update_ddr_mmu_table()`，它按运行期实测出来的容量
（`CONFIG_DDR_SIZE_IND_ADDR` 里的 512）把**超出部分每个 1MB 段的一级页表项清零**。
U-Boot 此时 MMU 是开着的（`cpu_init_crit` → `cache_init` 无条件置位 SCTLR.M），
所以往 `0x20800000` 写就是**翻译错误 → data abort → U-Boot 直接挂掉**。
第一个踩雷的其实是 `armbianEnv.txt` 那一行，内核都还没轮到。

（注意：这跟我改的 `PHYS_MEMORY_SIZE` 无关。开了
`CONFIG_DDR_SIZE_AUTO_DETECT` 之后 `cpu.h` 会 `#undef CONFIG_MMU_DDR_SIZE`
并强制成 2GB，页表是运行期按实测容量裁的。）

DRAM 基址是 `0x00000000`，不是设备树里写的 `0x40000000`：
`arch/arm/include/asm/arch-m8b/cpu.h` 里 `CONFIG_SYS_SDRAM_BASE 0x00000000`，
`dram_init_banksize()` 拿它填 `gd->bd->bi_dram[0].start`，
再由 `fdt_fixup_memory_banks()` 写进设备树。

低 512MB 里已经有主的区域：

| 地址 | 占用者 |
|---|---|
| `0x10000000` (256MB) | U-Boot 自己（`CONFIG_SYS_TEXT_BASE`）+ 12MB malloc |
| `0x12000000` (288MB) | `${loadaddr}`：`boot.scr` 本体，脚本跑完之前一直在用 |
| `0x13000000` (304MB) | `${loadaddr_logo}`，`imgread pic resource` 用 |
| `0x15100000` (337MB) | `${fb_addr}`，framebuffer（1280x720x24 约 2.7MB） |

所以现在的布局全部避开它们：

| 地址 | 用途 |
|---|---|
| `0x11000000` (272MB) | `armbianEnv.txt` 暂存 |
| `0x16000000` (352MB) | `uImage`，留了 64MB |
| `0x1a000000` (416MB) | `dtb` |
| `0x1a800000` (424MB) | `uInitrd`，下面还有约 88MB |

移植到其它内存更小的 S805 板子时，这是第一个要改的地方。

---

## 镜像里做的验证

出错要在构建期炸掉，不能等用户刷进去才发现：

| 脚本 | 检查 |
|---|---|
| `build-uboot.sh` | 编出来的 U-Boot 里同时有 `try nand boot` 和 `try emmc boot`；NAND 探测顺序补丁在位 |
| `build-armbian.sh` | 镜像 boot 分区里有 `dtb/meson8b-ws1508.dtb`、`boot.scr` 和 `uInitrd`（启动脚本无条件加载 uInitrd，缺了就起不来）；另外有 `dtb/meson8b-ws1508-nand.dtb`，且至少一个 `linux-image-*.deb` 里带 `meson_nand.ko` |
| `build-armbian.sh` | 板级支持包里有 5 个 `ws1508-*` 工具、postinst 会写 apt pin、不依赖 `base-files`、包版本等于这次的 `REVISION`；镜像根分区里有更新通道的源文件、pin 和 `/usr/sbin/ws1508-apt-setup`，装的是 Armbian 的 base-files，且没有会挡住工具的 `/usr/local/sbin/ws1508-info` |
| `make-apt-repo.sh` | 内核、设备树、板级包都在；每个包的版本都带 `.ws1508.<时间戳>`；文件名不会被 GitHub 改写 |
| `make-burn-image.sh` | 打好的 burn 包能被 AmlImg 原样解回来，且 5 个必需成员齐全 |

后两项是 NAND 变体加的。它是**运行期 opt-in** 的：设备树或驱动悄无声息地
没编进去，启动时不会有任何东西抱怨，用户只会在很久以后发现
`fdtfile=meson8b-ws1508-nand.dtb` 加载失败。所以只能在构建期查。

> 内核版本被上游改掉时，那条镜像分支只搬两样东西：
> `0000.patching_config.yaml` 和 `dt/meson8b-ws1508.dts`。
>
> - `meson-6.12/` 下的 `.patch` 不搬：6.12 的上下文套到别的内核上，Armbian 的打补丁工具
>   会把打不上当致命错误，整个构建挂掉。
> - `dt/meson8b-ws1508-nand.dts` 也不搬，而且这一条是**必须**的：那个文件开头
>   就引用 `&nfc`，而这个 label 是 `ws1508-0104` 打进 `meson8b.dtsi` 才有的 ——
>   正是这条分支不往前搬的那个补丁。搬了它，dt-makefile 自动补丁器会给它
>   生成一行 `dtb-`，然后 dtc 找不到 label 直接失败，这是硬失败，
>   跟这条分支想给的「降级」正好相反。
>
> 所以内核这一侧的降级现在是真的：eMMC 的 dtb 有，NAND 的 dtb 没有，
> NAND 驱动也没有，和那几行警告说的一致。
>
> **但构建整体仍然会失败**，因为编完之后那两道检查照查不误：
> boot 分区里没有 `dtb/meson8b-ws1508-nand.dtb` 会 `die`，
> 没有哪个 `linux-image-*.deb` 带 `meson_nand.ko` 也会 `die`。
> 意图仍然对不上——警告说会降级，检查说不许降级——净效果是 fail safe，
> 只是报错信息指向缺失的 dtb / 扩展，不是版本变更本身。

---

## 包版本与 apt 更新通道

装好的机器靠 `apt` 升级（用户文档见 [`upgrading.md`](upgrading.md)），
这件事依赖几个不太显眼的机制，改动相关代码前先读这一节。

**版本号必须单调递增。** Armbian 给它构建的所有包打同一个版本号 `REVISION`，
默认取 Armbian 仓库的 `VERSION` 文件 —— `26.11.0-trunk` 这种，几个月不变。
两次内容不同的构建版本号一样，apt 就永远不会认为有更新。
`build-armbian.sh` 因此在后面追加构建时间：`26.11.0-trunk.ws1508.<UTC 时间戳>`，
CI 传入的时间戳和 Release 标签是同一个时刻。用 `dpkg --compare-versions` 核对过：
它比之前所有镜像里的 `26.11.0-trunk` 大，比更早的时间戳大，跨 Armbian `VERSION`
升级（如到 `27.2.0-trunk`）仍然递增。

`make-apt-repo.sh` 拒绝不带 `.ws1508.` 后缀的包，所以绕过 `build-armbian.sh`
的构建发不出一个「看起来正常、其实什么都不更新」的仓库。

**板级支持包不能依赖 `base-files`。** Armbian 给板级包加了
`Depends: base-files (>= REVISION)`，保证装上的是它改过的 base-files；在 Armbian
自己的仓库里两者一起发布，这条依赖总能满足。本项目的通道发不了 base-files：
它按发行版分别构建，而一个通道要同时服务 bookworm、trixie 和 Ubuntu 的机器
（内核、设备树、头文件和板级包在 Armbian 里都与发行版无关）。老镜像的
`26.11.0-trunk-13.8+deb13u6-trixie` 碰巧还满足 `>= 26.11.0-trunk.ws1508.*`，
可一旦跟进到 `VERSION` 变了的 Armbian（如 `27.2.0-trunk`），所有机器上的板级包
都会被 apt 卡住。所以 `ws1508.conf` 设了 `KEEP_ORIGINAL_OS_RELEASE=yes` ——
Armbian 去掉这条依赖的唯一开关。它的另一个作用是镜像里不装 Armbian 的
base-files，由 `ws1508-bsp.sh` 的 `pre_install_distribution_specific` 钩子装回去，
所以镜像本身不变。`build-armbian.sh` 两头都检查。

**Armbian 框架钉在一个提交上。** `common.sh` 的 `ARMBIAN_REF` 是完整提交号，
不是 `main`。以前每个 Release 只是一个新镜像，跟着 main 走无所谓；现在每个
Release 都会经 apt 推到所有在跑的机器上，Armbian main 在测试构建和正式发布之间
混进来的回归会直接落到用户机器上。升级它是例行维护：用 `ARMBIAN_REF=main`
（或想要的提交号）在分支上跑一次 CI、验证产物，再把构建日志里
`Armbian build framework at <提交号>` 那个提交号写进 `common.sh`。
每个 Release 的说明里也会写明它用的是哪个提交。跨 `VERSION` 升级时注意
上一段：板级包不依赖 base-files 这件事要继续成立。

**仓库就是 Release 附件。** 每个 Release 带一份完整的平铺仓库
（`Packages`、`Packages.gz`、`Release`、内核 / 设备树 / 头文件 / 板级包），
机器上的源指向 `releases/latest/download/`。GitHub 对这个路径下的任何文件名
先 302 到最新 Release 的同名地址，存在就再 302 到资产服务器，不存在就 404 ——
apt 先要的 `InRelease`、`Release.gpg` 正好是 404，按 `Trusted: yes` 继续。
所以发布时必须 `make_latest: true`，资产文件名必须只含 `[A-Za-z0-9._-]`
（否则 GitHub 会改名，和索引里的 `Filename` 对不上）。

**pin 比源更重要。** Armbian 官方源有同名的 `linux-image-current-meson` /
`linux-dtb-current-meson`，不带 WS1508 设备树。`/etc/apt/preferences.d/ws1508`
按 `Origin: Armbian` 把它们定成 -1。在沙箱 apt 里验证过：没有 pin 时一个
`26.11.1` 的官方包会成为候选；有 pin 时真实 apt.armbian.com 上的各版本全是 -1。

**谁在什么时候写什么。** `ws1508-apt-setup` 是 pin 和源文件内容的唯一来源：

- pin：板级支持包的 postinst 每次安装 / 升级都写（镜像构建时也会跑到）；
- 源：镜像构建最后的 `post_post_debootstrap_tweaks` 钩子写入，晚于 Armbian
  在构建里做的最后一次 `apt-get update`。放进板级包会让构建中途就去拉本项目的
  仓库，在最新 Release 还没有索引时直接失败；
- 老设备：从 Release 下载 `ws1508-apt-setup.sh` 跑一次。

postinst 里的函数体是被 `declare -f` 摘出来直接贴进脚本顶层的
（`artifact_package_hook_helper_board_side_functions`），所以里面不能用 `local`，
也不要用 heredoc。

---

## 踩过的坑

**`set -o pipefail` + `grep -q`**
`strings foo | grep -q x` 里 grep 匹配到就退出，上游 `strings` 吃 SIGPIPE 挂掉，
pipefail 让整条管道报错 —— 明明找到了却判定成没找到。改用 `grep -c`，
并且把计数单独取出来再判断。
这个坑踩过两次：`build-uboot.sh` 的引导探测检查，和 `build-armbian.sh` 里
`dpkg-deb -c ... | grep meson_nand.ko` 那道检查 —— 后者用 `grep -q` 的时候，
**每一次成功的构建**都会被判成「没有这个模块」然后 `die`。
GitHub Actions 的 `run:` 默认就带 `-o pipefail`，同样要注意 `| head -1`。

**容器里没有 udev**
`losetup --partscan` 依赖 udev 创建 `/dev/loopNpM`，容器里通常没有，
于是分区设备节点根本不出现，而且不报错。
`make-burn-image.sh` 改成自己解析 MBR，然后用
`losetup --offset/--sizelimit` 给每个分区单独挂一个 loop 设备。

**`memory` 节点不能带单元地址**
见 `hardware.md`。`dtc` 的 `unit_address_vs_reg` 警告是故意留的。

**给 chroot 传参数**
Armbian 用 `chroot ... /usr/bin/env bash -c` 调 `customize-image.sh`，
环境变量能不能传过去属于实现细节。改成写
`userpatches/overlay/ws1508-build.conf`，Armbian 会把 `userpatches/overlay`
绑定挂载到 chroot 里的 `/tmp/overlay`，这是有文档保证的通道。

---

## eMMC 直刷：一个没能静态确认的环节

`.burn.img` 把 Armbian 镜像的 p1 / p2 写进 U-Boot 分区表里的 `boot` / `rootfs`
两个分区，但**没有**写 LBA 0 的 MBR（那块地方属于 `bootloader` 分区）。

而 U-Boot 这边，`fatload mmc 1 ...` 的解析路径是
`fat_register_device()`（`fs/fat/fat.c`）：它先读第 0 扇区，检查 0x55AA 签名，
再走 `get_partition_info()` → `get_partition_info_dos()`。本板只开了
`CONFIG_DOS_PARTITION`，`disk/part.c` 里也没有 Amlogic 的特殊分支，
`mmc_bread()` 也没有给块地址加任何基址偏移。

照这个链路推，eMMC 上没有 MBR 的话 `fatload mmc 1` 应该找不到分区。
但玩客云那边**同样的流水线**（hzyitc / suwei8 / lunatickochiya，都是
`img2simg p1/p2` + `PARTITION:boot` / `PARTITION:rootfs`，U-Boot 默认环境也是
`fatload mmc 1 boot.scr`）是公认能从 eMMC 启动的。也就是说这中间还有一环
我没能只靠读代码确认 —— 大概率是烧录工具写 `bootloader` 分区时的实际落盘位置，
和我推断的分区偏移不一样。

**对使用者的意义，以及怎么在没有串口的情况下判断**：

eMMC 版刷完 `.burn.img`、拔掉 U 盘、通电，等 2 分钟：

- **能在路由器里看到 `ws1508` / 能 SSH 进去** → 这一环没问题，直刷可用；
- **完全没上网** → 大概率就是这个原因。不用接串口，直接走
  `ws1508-install-to-emmc` 那条路（刷 `ws1508-uboot.burn.img` →
  U 盘启动 → 跑脚本），它自己写 MBR，绕开整个问题。

只有在你**想知道具体卡在哪**的时候才需要串口，那时的特征是
`** Partition 1 not valid on device 1 **` 或 `fatload` 失败。

请把结果反馈回来，确认后我会把写 MBR 这一步固化进构建流程。

---

## 还没验证的部分

本项目**没有 WS1508 实机**。以下是照着资料和上游代码做的，需要实机确认：

- U-Boot 的 RMII 网口初始化（`uboot/m8b_ws1508/eth.c`）照抄 Amlogic
  m8b 参考板 `m8b_m201_v1`。只影响 U-Boot 自己的 tftp/dhcp，
  Linux 会按设备树重新配置 `PREG_ETHERNET_ADDR0`，所以就算不对也不影响系统；
- `usb0` / `usb1` 两个控制器都在 U-Boot 里初始化了（照抄玩客云）。
  WS1508 只有一个 USB 口，多初始化一个不存在的控制器无害，
  这样也不用赌到底哪个是对的；
- eMMC 的 `max-frequency = <200000000>` 和 `mmc-hs200-1_8v` 沿用社区设备树。
  如果实机 eMMC 不稳定，先把这两项降下来试；
- 完整 `.burn.img` 在 NAND 版机器上的行为。不勾擦除时它根本刷不进去
  （`store init 1` 过不了分区表校验）；勾了擦除，`boot` / `rootfs` 两个分区镜像
  经 NFTL 写进去，Linux 读不回来，纯属白写。见 flashing.md 的 FAQ ——
  **NAND 版不要刷这个包**。

### meson8b 裸 NAND 驱动：现在知道了什么、还不知道什么

单独列一节，因为它比上面几条加起来都大。涉及的文件：

```
userpatches/kernel/archive/meson-6.12/ws1508-0100..0108-*.patch
userpatches/kernel/archive/meson-6.12/dt/meson8b-ws1508-nand.dts
userpatches/extensions/ws1508-nand.sh
userpatches/overlay/ws1508-nand-probe
userpatches/overlay/ws1508-install-to-nand
```

**两份用户报告之后已经知道的：**

- 驱动在 S805 上**能跑**：issue #1（MXQ，SanDisk 16KB 页 MLC）和 issue #2
  （WS1508）上时钟、引脚复用、复位、读 ID 都正确，WS1508 那台上擦写命令也执行成功。
- WS1508 NAND 版的闪存是海力士 **H27UBG8T2C**：MLC、8KB 页、640 字节 OOB
  （ID `ad d7 94 91 60 44`，厂商 `amlnf/phy/id_table.c` 的 C revision 条目）。
  `ws1508-0107` 已按厂商 `hw_controller.c` / `boot_operation.c` 实现 M8 大于 4KB 页的
  `new OOB` 布局（`NFC_REG_CFG` 的 `3 << 26`，`info_buf[0..1]` 存 16 字节用户 OOB、
  ECC 状态从 `info_buf[2]` 起，读前清零 `info_buf` 并用 `DMA_BIDIRECTIONAL` 刷出非一致 ARM
  缓存）；`ws1508-0108` 补上了海力士 20nm MLC 的 `dist6` 配对页表（与厂商
  `pagelist_hynix256` 逐页一致）和 `ofpart_core.c` 的 `slc-mode` 安全守卫，使 `ubi` 分区在
  H27UBG8T2C 上进入 `MTD_SLC_ON_MLC_EMULATION`（容量/擦除块减半，UBI 可用 ~1.7GB）。
- 主线 `nand_hynix.c` 原本把这颗芯片解码成 4KB 页 / 128 OOB（把 ID 原样喂进
  `hynix_nand_decode_id()` 的逐行转写能复现报告里的全部四个数）。
  这个误识别绕过了驱动「页大于 4KB 就拒绝」的检查，也让厂商区写保护失效：
  内核按 4KB 页算的行地址，芯片按 8KB 页理解，擦除块 E 实际落在 2E，
  一半以上的地址越过芯片末尾。用户在 `allow_write=1` 下跑了安装脚本，
  擦写就落在了这些位置上。`ws1508-0105` 按完整 ID 修正识别，
  `ws1508-0106` 在 ECC 满足不了芯片要求时（误识别的典型症状）一律只读，
  `ws1508-install-to-nand` 擦除前先拒绝未启用 SLC 模拟的 MLC 和只读 MTD。

**还不知道的：**

- **M8 `new OOB` 的完整读写与 `dist6` SLC 模拟尚未经实机验证** —— 没人拿
  `ws1508-0107` / `ws1508-0108` 在 S805 实机上对比过驱动读出的页和厂商栈读出的同一页，
  也没有实机完成过 `ws1508-install-to-nand` + `ws1508-nand.burn.img` 从内置 NAND 启动。
- **中断号是未知的，所以设备树里根本没写。** `ws1508-0104` 加进
  `meson8b.dtsi` 的 nfc 节点没有 `interrupts` 属性：没有任何主线、
  非主线或厂商设备树给过这个控制器一个 GIC 号，厂商 m8 驱动无条件
  设 `NAND_CTRL_NONE_RB`、`request_irq()` 是注释掉的，所以也没有实机见它响过。
  运行时的后果是确定的：`platform_get_irq_optional()` 返回 `-ENXIO`，
  `use_soft_waitrdy` 保持为真，驱动软件轮询等 ready，`devm_request_irq()`
  压根不调用——**不存在「误占别人的中断线」这个风险，因为没有认领任何一条线**。
  相应地，在本项目发的 dtb 上加 `meson_nand.use_irq_rb=1` 也不起任何作用。
  想把这个号定下来的人，路径是：在自己的 `.dts` 里给 nfc 节点加一条
  `interrupts`，再带 `meson_nand.use_irq_rb=1` 启动，然后看
  `/proc/interrupts` 的计数——涨了才算证据。
- **ECC 强度和加扰器设置有没有和厂商写进去的完全一致，仍待实机确认。**
  按推算，H27UBG8T2C（8KB 页 / 640B OOB）在 `meson_nand` 和厂商 `hw_controller.c`
  两边都会选出 `BCH40/1K` + `ran_mode = 1` + `new_oob = 1`，但是否能无误纠出厂商写过的页
  仍需实机验证。在对上之前，用硬件 ECC 读厂商写过的页返回不可纠正错误不能直接当成「闪存坏了」。
- **`ws1508-0100` 处理的那个 info DMA 写越界，至今没有官方解释。**
  能拿出来的证据只有一条，而且是 Amlogic 自己的代码：他们的 m8 驱动给这个
  缓冲区留了 16 字节余量 ——
  `buf_size = (flash->pagesize / controller->ecc_unit) * PER_INFO_BYTE;`
  紧跟着 `buf_size += 16;`（`work/uboot-nand/drivers/amlnf/phy/chip.c:233-234`）。
  这 16 字节正是 M8 `new OOB` 模式前置 16 字节用户 OOB 所需的空间。
  所以补丁照抄这个尺寸，不多不少：按最小 ECC 单元 512 字节算出的最大扇区数
  乘 `PER_INFO_BYTE`，再加那 16 字节。8K 页是 `16*8+16 = 144` 字节。
  另有一串**转述的二手信息**（「2019 年在 Meson8m2 上移植时报给 Amlogic、
  其 NFC 作者转给了内部 VLSI 团队、一直没有回音，256 字节够用、
  512 字节看不到更多」）：本项目没有复现过，找不到可引用的邮件列表存档，
  而且它和 Amlogic 自己的分配尺寸互相矛盾，所以**故意没有**编进代码。
  补丁头里把它作为「未经证实的报告」记了一笔，真在 M8 硅片上撞到 slab 破坏，
  那是第一个该看的地方（也是 `WS1508_NAND_SLUB_DEBUG=yes` 存在的理由）。
- 厂商引导区写保护的边界按芯片**自报**的页/块大小算（前 1024 页 + 64 个块），
  几何认小了它就跟着缩水。`ws1508-0102` 为此加了
  `MESON8_VENDOR_MIN_BYTES = 16MiB` 的下限并取较大值。issue #2 说明这只能算
  第二层：页大小认错时每个地址都指向别处，高处的地址还会绕回芯片开头，
  下限管不到。主防线是 `ws1508-0106` 的 ECC 检查。
- 从内置 NAND 启动这条路（芯片按物理位置切开：厂商 NFTL 拿前 384MiB，
  Linux 拿剩下的做 UBI；依据是 blob 的 `amlnf_logic_init()` 在 flag=0 时
  跳过 `nfdata`）已经随 `ws1508-0107/0108` 打通了 H27UBG8T2C 所需的软件链路，
  但在有实机验证完整读写和启动前，NAND 安装包暂只保留在 Actions Artifacts，
  不随 Release 发布。

这就是为什么这部分**默认关闭、默认只读**，而且需要用户在
`armbianEnv.txt` 里手动加一行才生效。

**这些都不需要串口就能反馈。** U-Boot 的存储探测结果会通过内核命令行
`ws1508.store=`（1=NAND / 2=eMMC / 3=没探测到）传进系统，
SSH 进去跑 `ws1508-info` 就能看到，机器能上网就够了。

欢迎有实机的同学反馈。
