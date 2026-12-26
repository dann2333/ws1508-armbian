# WS1508 硬件说明

## 规格

| 项目 | 参数 | 依据 |
|---|---|---|
| SoC | Amlogic S805（meson8b），4 核 Cortex-A5 @1.5GHz，ARMv7 32 位 | 官方规格 / 拆机照片 |
| GPU | Mali-450 | S805 规格 |
| 内存 | **512MB** DDR3，单颗 x16 颗粒，**16 bit 位宽** | 拆机照片 + 串口日志 |
| 内置存储 | **4GB**（32Gb），裸 NAND **或** eMMC，视批次而定 | 拆机照片 + 社区反馈 |
| 网口 | 100Mbps，RMII 接口，PHY 复位接 GPIOH_4 | 设备树 / OpenWrt 移植 |
| USB | USB 2.0 × 1，OTG | 官方规格 |
| 无线 | 无 | 官方规格 |
| 显示输出 | **无**（主板不带 HDMI） | 拆机 / 社区反馈 |
| TF 卡槽 | **无**（一代有，二代砍掉了） | 社区反馈 |
| 指示灯 | 红 GPIOAO_2 / 绿 GPIOAO_3 / 蓝 GPIOAO_4 | 设备树 |
| 按键 | 1 个，GPIOAO_5 | 设备树 |
| 电源 | 12V / 1A | 官方规格 |
| 串口 | 主板焊盘，115200 8N1，3.3V | 社区 TTL 教程 |

### 内存为什么确定是 512MB

网上流传的 `meson8b-ws1508.dts` 里写的是 1GB，那是错的 —— 它是从玩客云
（WS1608，确实是 1GB）的设备树复制过来时忘了改。同一份文件里还留着玩客云的
`Realtek RTL8211F` 注释和 `ETH_RGMII_TX_CLK` 引脚名，而 WS1508 是 RMII 百兆，
可见作者只改了 model/compatible/LED/phy-mode，其余原样保留。

实机证据：

1. **串口日志**（社区 TTL 教程里的截图）：
   ```
   DDR mode: 16 bit mode lane0+1
   DDR size: 512MB (auto)
   DDR check: Pass!
   ...
   DRAM:  512 MiB
   ```
   `(auto)` 表示这是 Amlogic `ddr_size_auto_detect()` 实测出来的，不是编译时写死的。

2. **拆机照片**：两块不同的 WS1508 v1.1 主板，都只焊了**一颗** NANYA DDR3
   （96 球 FBGA，x16），旁边还有一个**完全空着的同款焊盘**，背面没有内存颗粒。
   单颗 x16 = 16 bit 位宽，正好对上串口里的 `16 bit mode lane0+1`。
   玩客云则是两颗都焊上，所以是 1GB。

3. 包装盒丝印、爱搞机评测、百度百科、天极产品库等约 10 份公开资料
   全部写 512MB，**没有一份**说 WS1508 是 1GB。

本项目的设备树已经改成 512MB。不过实际生效的值来自 U-Boot：
Amlogic 的 BSP U-Boot 开了 `CONFIG_DDR_SIZE_AUTO_DETECT`，
会自动探测出真实容量，并在进内核前用 `fdt_fixup_memory_banks()`
覆盖设备树里的 `memory` 节点。

> ⚠️ 改设备树时注意：那个 `memory` 节点**不能**改名成 `memory@40000000`。
> U-Boot 是用 `fdt_path_offset(blob, "/memory")` 精确匹配路径去找它的，
> 一旦带上单元地址就找不到，U-Boot 会另外插一个空的 `memory` 节点然后直接返回，
> 探测到的内存大小就被丢掉了。`dtc` 会为此报一个
> `unit_address_vs_reg` 警告 —— 那个警告是**故意留着**的。

---

## 怎么分辨自己是 NAND 版还是 eMMC 版

WS1508 的闪存位置是**一个二合一焊盘**：外圈是 TSOP-48 的引脚焊盘，
中间是一片 BGA 球阵。迅雷两种都用过，**同一个 v1.1 主板版本都存在两种**。

### 方法一：开机后用软件看（最省事）

如果机器已经能跑本项目的系统（U 盘启动也行）：

```bash
ws1508-info
```

它会直接告诉你是 eMMC 还是 NAND。手动看也行：

```bash
lsblk                      # 有 mmcblk1 → eMMC 版
ls /dev/mmcblk*
dmesg | grep -i mmc
```

- 能看到 **`/dev/mmcblk1`**（约 3.6GiB）→ **eMMC 版**
- 一个 `mmcblk*` 都没有 → **NAND 版**（这机器没有 TF 卡槽，所以正常情况下
  `mmcblk0` 本来就不存在，能出现的只有 eMMC 的 `mmcblk1`）

> 注意：默认设备树里 NAND 控制器是关掉的，所以 NAND 版机器上默认
> **不会**出现 `/dev/mtd*`，看不到不等于没有闪存。本项目现在带了一个
> 实验性的 meson8b 裸 NAND 驱动，需要手动切设备树才生效，
> 见下面「裸 NAND：能做什么、不能做什么」。

### 方法二：拆机看闪存芯片

看主板上靠近边缘的那颗闪存：

| 封装 | 长相 | 结论 |
|---|---|---|
| TSOP-48 | 长方形，**两条长边各有 24 条向外伸的鸥翼引脚** | **NAND 版** |
| BGA | 一小块方形芯片，**没有外露引脚**，坐在焊盘中间，上下两排引脚焊盘空着 | **eMMC 版** |

eMMC 不存在 TSOP-48 封装，所以看到引脚就一定是裸 NAND。
NAND 版上那颗芯片一般印的是迅雷自己的料号（例如 `WS1508CRA10L`），
查不到容量，属正常。

### 方法三：看 U-Boot 的探测结果（不用拆机、不用串口）

本项目的 U-Boot 会把自己探测到的存储类型通过内核命令行传给系统，
所以 SSH 进去就能看到：

```bash
cat /proc/cmdline | tr ' ' '\n' | grep ws1508.store
# ws1508.store=1  → 裸 NAND
# ws1508.store=2  → eMMC
# ws1508.store=3  → 没探测到（不正常，见 development.md）
```

`ws1508-info` 会直接把它翻译成人话。

如果你确实接了串口，通电时也能看到对应的
`try nand boot` / `try emmc boot` 字样。

---

## 裸 NAND：能做什么、不能做什么

主线的 `drivers/mtd/nand/raw/meson_nand.c` 原本只认 `amlogic,meson-gxl-nfc`
和 `amlogic,meson-axg-nfc`。本项目在
`userpatches/kernel/archive/meson-6.12/` 下带了 **9 个** NAND 补丁
（`ws1508-0100` 到 `ws1508-0108`），把 meson8/meson8b 加了进去：
寄存器映射和命令编码和 GXL 完全一样，差别在时钟树、启动页的 BCH 码、
加扰器、大页的「new OOB」模式以及 MLC 配对页的 SLC 模拟。

| 补丁 | 动的文件 |
|---|---|
| `0100` | `meson_nand.c`：给 DMA info 缓冲区定尺，并给 ECC 完成轮询加超时 |
| `0101` | `meson_nand.c`：加 meson8/meson8b 两个 compatible 和它们的差异项 |
| `0102` | `meson_nand.c`：厂商引导区写保护（单独一个补丁，免得被顺手丢掉） |
| `0103` | `Documentation/devicetree/bindings/mtd/amlogic,meson-nand.yaml` |
| `0104` | `arch/arm/boot/dts/amlogic/meson8b.dtsi`：NFC 节点和 nand 引脚组 |
| `0105` | `nand_ids.c`：按完整 ID 收录海力士 H27UBG8T2C（主线的解码把它算成 4KB 页） |
| `0106` | `meson_nand.c`：ECC 满足不了芯片要求时一律只读；日志打印芯片完整 ID |
| `0107` | `meson_nand.c`：实现 M8「new OOB」模式（`3 << 26`，支持大于 4KB 页）并修正读前 info DMA 清零/缓存方向 |
| `0108` | `nand_base.c` / `nand_hynix.c` / `ofpart_core.c`：加海力士 20nm `dist6` 配对页表并给 DT `slc-mode` 加安全守卫 |

审查或 rebase 的时候请数够 9 个 —— 尤其是 `0102` 和 `0106`，
它们是 `meson_nand.allow_write=1` 和厂商引导区之间仅有的东西。

### 先说清楚：引导程序怎么读 NAND，以及为什么两边不能共用区域

不会，但理由不是「引导程序读不到 NAND」——那句话本仓库早先版本写过，是错的。
准确的分界线是：

- 引导程序**没有文件系统层**。`CONFIG_NEXT_NAND`
  （`uboot/configs/m8b_ws1508.h:153`）让 Amlogic 的 `Makefile` 把
  `drivers/mtd/libmtd.o` 和 `drivers/mtd/nand/libnand.o` 从构建里踢掉
  （`Makefile:216-226`），所以 `fatload` 不可能从 NAND 上的某个文件系统里
  读出 uImage。
- 但引导程序**能读 NAND**。同一个宏把 `common/store_interface.o`
  编了进去（`common/Makefile:173-176`）：`store read <名字> <地址> <偏移> <长度>`
  在探测到 NAND 时转成 `amlnf read_byte`（`common/store_interface.c:293-311`）。
  厂商 3.10 固件就是靠这条路从内置 NAND 启动的。
- **但那不是裸偏移。** 命令自带的用法说明写着「off|partition」，
  是从 `cmd_nand` 抄来的、已经不成立的话：偏移永远按十六进制数解析
  （`get_off_size()`，`store_interface.c:84-100`），而第一个参数
  `<名字>` 是拿去 `aml_nftl_get_dev()` 按名字查 **NFTL** 设备的
  （`drivers/amlnf/dev/cmd_amlnf.c:304-328`）。这一层只有编译好的二进制
  （`drivers/amlnf/logic/libamlnf_logic_150311.z`，目录里没有源码），
  映射表存在页的 OOB 里，所以 Linux 永远算不出它的逻辑→物理映射。
  **两边不能共用同一块区域。**

本项目为此做了一条「从内置 NAND 启动」的路：按物理位置把芯片切开，
厂商栈拿前 384MiB（引导页 + 元数据窗口 + 它要读的 NFTL 分区），Linux 拿剩下的
做 UBI；引导程序用 `imgread kernel boot` 从厂商 `boot` 分区读 Android boot.img，
写在 U-Boot 环境变量 `boot_nand` 里。对于实测的海力士 H27UBG8T2C（MLC、8KB 页），
`ws1508-0107` 补上了 M8 的 `new OOB` 布局，`ws1508-0108` 补上了 `dist6` 配对页表
并在 `ubi` 分区启用 `slc-mode`（只写下页，可用空间减半至约 1.7GB，UBI 允许挂载）。
由于完整读写与启动尚未在实机验证，NAND 安装包目前仍仅作为 Actions Artifacts 提供，
暂不随 Release 发布。

内核这边，驱动挂载成功时会给出两个 MTD：`/dev/mtd0`（`vendor`，前 384MiB，
设备树里就写死只读）和 `/dev/mtd1`（`ubi`，剩下的；在 H27UBG8T2C 上运行于 SLC 模拟模式，
暴露容量和擦除块大小减半）。页+OOB 超过 16383 字节的芯片（如 16KB 页）仍会被拒绝。

### 怎么开

**先确认你这台是 NAND 版。** 跑 `ws1508-info`，只有它报
`store: raw NAND` 才往下走。

> 加错了不会把机器搞成起不来：`boot-ws1508.cmd` 会拿 U-Boot 自己的探测结果
> `${store}` 卡一道，只有 `store=1`（裸 NAND）才放行这个设备树，否则打一行
> `... needs a raw-NAND unit (store=...) - falling back to meson8b-ws1508.dtb`
> 然后退回 eMMC 设备树照常启动。`store=3`（U-Boot 什么都没探测到）也一样挡回去。
>
> 这道闸没法用 `armbianEnv.txt` 绕开：启动脚本在 `env import` **之前**就先把
> U-Boot 的探测值抄进 `${ws1508_store}`，而 `env import` 不带 `-d` 是覆盖式的
> （`common/cmd_nvedit.c:710`）—— 在 `armbianEnv.txt` 里写 `store=1` 只改得掉
> `${store}`，改不掉判断用的那一份，传给内核的 `ws1508.store=` 也仍然是硬件
> 的真实结果。
>
> 之所以要有这道闸：这个设备树把 `&sdhc` 关了，`mmcblk1` 会整个消失，
> 而 eMMC 上装了系统的机器根文件系统就在那上面，内核会一直卡在 `rootwait`；
> 那行 `fdtfile=` 又写在 eMMC 的 boot 分区里，系统起不来就改不了。
> 现在这条路走不到了，代价是「设备树被忽略」而不是「机器不启动」。
>
> 注意这道闸在**本项目的 `boot.scr`** 里。用别的启动脚本（比如社区的
> 玩客云底包）就没有这层保护，那时上面那段仍然成立：救法是做一张启动 U 盘
> 插上（U-Boot 是 USB 优先），从 U 盘进系统挂上 `/dev/mmcblk1p1` 把那行删掉。
> SD 卡槽走的是另一个控制器（`&sdio`），这个设备树不动它，所以 SD 卡也能救。

确认是 NAND 版之后，在 `/boot/armbianEnv.txt` 里加一行，然后重启：

```
fdtfile=meson8b-ws1508-nand.dtb
```

这个设备树会**关掉 eMMC 控制器 `&sdhc`**（BOOT_0..BOOT_10 这组焊盘是
NAND 总线和 sdxc_c 总线共用的，两个控制器不可能同时开），并打开 NAND 控制器。
在 NAND 版机器上关掉 eMMC 没有任何损失，它本来就找不到卡。
SD 卡槽在 `&sdio` 上，不受影响。

开起来之后跑 `ws1508-nand-probe`：它只读，会打印几何参数、时钟频率、
以及 `/proc/interrupts` 里有没有这个控制器（**预期是没有**，设备树里
根本没写 `interrupts`，见下面「已知没验证过的地方」）。
它也可以 dump 一段出来：长度按芯片自报的擦除块大小算，至少盖满
驱动写保护的那 16MiB，块数太少时兜底 100 个块。
如果压根没有 `/dev/mtd0`，那也是一种结果，见下面「已知没验证过的地方」。

默认是**只读**的。要写必须显式加 `meson_nand.allow_write=1`，
而且即便加了，驱动仍然会挡掉落在厂商引导区里的擦写请求。
边界取两个值里大的那个：按芯片自己上报的页/块大小算出来的
「前 1024 页 + 64 个块」，和一个写死的 **16MiB 下限**
（`MESON8_VENDOR_MIN_BYTES`，见 `ws1508-0102-*.patch`）。
另外，芯片要求的 ECC 强度这个控制器满足不了时，整个 MTD 一律只读，
`allow_write=1` 也不放行（`ws1508-0106`）。地址闸是按驱动认出的几何算的，
几何认错时它会失效 —— issue #2 就是这样，所以 ECC 这一道才是主防线。

> ⚠️ 镜像里装了 `mtd-utils`（`ws1508-nand-probe` 要用它的 `nanddump`）。
> Debian / Ubuntu 是一个合并的包，所以 `flash_erase`、`nandwrite`、
> `nandtest`、`ubiformat` 也一并装进来了。`MTD_UBI` 现在是开的
> （`MTD_UBI=m`，NAND 根文件系统要用），不过就算不开也挡不住
> `ubiformat` —— 它是直接对 `/dev/mtdN` 发 `MEMERASE` / `MEMWRITE`。
> **别把这些工具指向 `/dev/mtd0`。** 拦着它们的只有驱动里那几道：
> 不加 `meson_nand.allow_write=1` 时整个 MTD 是只读的，
> ECC 对不上时无论如何都只读，以及厂商引导区那道地址闸
> （几何认错时会失效，见下面「已知没验证过的地方」）。要读就只用 `nanddump`。

### 开之前

1. 确认 Amlogic USB Burning Tool 那条路是通的（见 `flashing.md`）。
   它是唯一的救砖通道。
2. 想清楚 `nkey` / `nsec` 这件事。厂商保留区里有一份一机一份的
   `nkey` / `nsec`，烧录包里没有、工具也生成不出来 —— 覆盖掉就是永久丢失。

关于第 2 条，有一件事必须说清楚，因为本文档早先版本把它写反了：

> **`ws1508-nand-probe` dump 出来的东西不是备份，是诊断样本。**
> 它的用途是和厂商 U-Boot 读出来的同一段做对照，判断驱动读得对不对。
> 三条理由：
>
> - ECC 强度和加扰器设置**还没被证实**和厂商一致（设备树里 ECC 是故意
>   没写死的），所以 dump 出来的内容本身就可能是错的；
> - `nanddump` 不加 `--omitoob` / `--noecc` 时**不含 OOB**，
>   而这块区域的元数据就在 OOB 里；
> - 本项目**没有任何**能把这块区域写回去的东西：驱动会挡掉落在
>   厂商引导区里的擦写请求，加 `meson_nand.allow_write=1` 也不放行。
>
> 换句话说：拿着这个 dump 不等于 `nkey` / `nsec` 安全了。
> 如果你要的是真能写回去的备份，得用厂商 U-Boot 的
> `amlnf` / `store` 命令去读（需要串口），
> 而且**怎么写回去、写回去管不管用，本项目没有验证过**。

关于内存踩踏：2019 年那次移植是靠 `CONFIG_SLUB_DEBUG_ON=y` 才发现 DMA
越界的，不开的话内存被踩了也不报，要等到某个不相干的 `kfree()` 炸掉才知道。
**但发布镜像的内核没有开这个选项**。两条现实的路：

- 自己本地编译，带上 `WS1508_NAND_SLUB_DEBUG=yes`：

  ```bash
  sudo -E WS1508_NAND_SLUB_DEBUG=yes bash scripts/build-armbian.sh build
  ```

  `userpatches/extensions/ws1508-nand.sh` 认这个变量，会顺手打开
  `SLUB_DEBUG` 和 `SLUB_DEBUG_ON`。注意它是**编译主机上的环境变量**，
  走的不是 `WS1508_ROOT_PASSWORD` 那些经 `overlay/ws1508-build.conf`
  传进 chroot 的通道 —— 所以得让它一路传到 `compile.sh`（上面的 `sudo -E` 就是干这个的）。
  **不要自己去改那个函数体**：
  扩展同时把这两个符号塞进了 `kernel_config_modifying_hashes`，
  Armbian 靠它算内核产物的版本哈希 —— 手改函数体绕过这一步，
  debug 内核就可能直接复用普通内核缓存好的 `.deb`，白编一遍。
  这条路本项目没有实际跑过。
- 用发布镜像：那就把判据换掉 —— 开了这个设备树之后，
  内核**任何**莫名其妙的 oops（哪怕调用栈里和 NAND 毫无关系）
  都先按 DMA 越界处理并反馈，别当成不相干的问题排查。

### 闪存是哪颗：实测结果

NAND 版上那颗芯片印的是迅雷自己的料号（例如 `WS1508CRA10L`），查不到规格。
第一份实测（[issue #2](https://github.com/dann2333/ws1508-armbian/issues/2)）的 dmesg
加上厂商驱动里的芯片表，把它定位到了：

| 项目 | 值 |
|---|---|
| 型号 | 海力士 **H27UBG8T2C**（20nm，Amlogic 表里写作「C revision 20nm NAND 4GiB」） |
| ID | `ad d7 94 91 60 44` |
| 容量 / 类型 | 32Gbit（4GiB），**MLC** |
| 页 / OOB | **8192** 字节 / 640 字节 |
| 擦除块 | 2MiB = 256 页 |
| ECC 要求 | 芯片 ID 里编码的是 32bit/1KB |

依据：厂商 u-boot 的 `drivers/amlnf/phy/id_table.c` 对这个 ID 记的就是
8192/640/2MiB，盒子出厂固件就是在这套参数上跑的。主线的海力士 ID 解码
（`nand_hynix.c` 的 `hynix_nand_decode_id()`）对这颗 20nm 料算错：
把它的六个 ID 字节原样喂进去，得到的是页 4096、OOB 128、块 2048KiB、
ECC 32b/1024B —— 和报告里的 dmesg **四个数一模一样**。同一张表里的 A 版
（`ad d7 94 9a 74 42`）和 B 版（`ad d7 94 da 74 c3`）主线都算得对，只有 C 版错。
`ws1508-0105` 按完整 ID 把它收进了 `nand_ids.c`。

另一台 S805 盒子（MXQ，[issue #1](https://github.com/dann2333/ws1508-armbian/issues/1)）
上是 SanDisk SDTNRGAMA：64Gbit MLC，16KB 页 + 1280 字节 OOB。
这一代盒子用的基本都是大页 MLC。

**以后想知道自己这颗是什么**，不用串口了：驱动挂载时打的那行（或者拒绝时的那行）
现在带芯片完整 ID：

```bash
dmesg | grep -i meson-nand
```

`ws1508-info` 也会显示 MTD 类型是 `nand`（SLC）还是 `mlc-nand`。
用串口在 U-Boot 里跑 `amlnf chipinfo` 也行（本项目的 U-Boot 保留了 `amlnf` 命令），
能看到厂商那边的料号。

几何参数一出来，有三个判断可以立刻做——驱动在 attach 时会打印一行
`page ... oob ... erase ... ecc ... bch ... scramble ... new_oob ... clk ... id ...`，照着看：

| 看到什么 | 结论 |
|---|---|
| `page` > 4096 | 驱动自动启用 M8 的 `AML_NAND_NEW_OOB` 模式（`new_oob 1`，`ws1508-0107`）；H27UBG8T2C 会选出 `BCH40/1K` + 加扰器，并在 `ubi` 分区进入 SLC 模拟（`ws1508-0108`） |
| `page` + `oob` > 16383 | `meson_nand_attach_chip()` 直接拒绝，raw 模式一次传不完一页（例如 16KB 页的芯片） |
| `oob` 大小 | 决定能选多强的 ECC：厂商的规则是 `oobsize / 步数 >= ecc_bytes + 2`（new OOB 模式下预留 16 字节用户 OOB） |

设备树里 ECC 是**故意没写死**的，让内核按芯片要求和 OOB 容量自动匹配（H27UBG8T2C 上
自动落到 `40b/1KB`，与厂商 U-Boot 的 `BCH40_1K` 一致）。

### 已知没验证过的地方

这一节是整个 NAND 部分里最重要的一节。**本项目没有 WS1508 实机**，
现在有的是两份用户报告（issue #1、#2）。

- **已经确认的：** 驱动在 S805 芯片上能跑起来。两台机器上时钟、引脚复用、
  复位、读 ID 都正确；WS1508 那台上擦除和写入命令也都在命令层面执行成功了
  （可惜是在错误的几何参数下，见下一条）。
- **几何认错会让写保护失效，这一条已经实际发生过。** 旧内核把 H27UBG8T2C
  认成 4KB 页，驱动就带着错的参数挂了上去；用户加了 `meson_nand.allow_write=1`
  跑安装脚本，擦写命令落到了别的物理块上，超出芯片的地址还可能绕回芯片开头。
  厂商区写保护是按同一套错误参数算地址的，拦不住。现在的对策是两道：
  `0105` 让这颗芯片被正确识别为 8KB 页，`0106` 在「芯片要求的 ECC 强度
  这个控制器在报出来的 OOB 里放不下」时一律只读 —— 页大小报小了，OOB 也会跟着
  报小，这个矛盾就是误识别最常见的外在症状。
- **M8 `new OOB` 数据通路和 `dist6` SLC 模拟尚未在实机跑过完整读写。**
  `ws1508-0107` 和 `ws1508-0108` 严格按 Amlogic 厂商驱动（`hw_controller.c`、
  `boot_operation.c`、`new_nand.c` 的 `pagelist_hynix256`）实现，但还没有人拿它在
  S805 实机上做过 ECC 读写、坏块扫描和 UBI/UBIFS 挂载启动验证。因此驱动依然保持
  默认关闭设备树、默认只读。
- **没有 `/dev/mtd0` 仍是可能结果。** 页 + OOB 超过 16383 字节的芯片（如 16KB 页）
  驱动会拒绝，`dmesg | grep -i meson-nand` 会说明原因并打印芯片 ID。
- **就算出来了，读厂商写过的页也可能报错。** 厂商写过的页用硬件 ECC 读回来
  纠不动，可能是 ECC/加扰器/OOB 细节仍未完全对齐，也可能是坏块或擦除页状态，
  不能直接当成「闪存坏了」。建议先在只读模式下跑 `ws1508-nand-probe` 并反馈日志。
- **中断号是个未知数，所以设备树里干脆没写。** `ws1508-0104` 给
  `meson8b.dtsi` 加的那个 nfc 节点**没有 `interrupts` 属性**，
  于是 `platform_get_irq_optional()` 返回 `-ENXIO`，`use_soft_waitrdy`
  保持为真，驱动用软件轮询等 ready —— 厂商自己的 m8 驱动也是无条件走这条路的，
  这是目前唯一有依据的行为。
  跟着来的一条：在本项目发的 dtb 上加 `meson_nand.use_irq_rb=1`
  **什么都不会发生**，没有中断号可用，那个参数只在设备树里真有
  `interrupts` 时才起作用。想试中断，得先在自己的 `.dts` 里把属性加上，
  再带这个参数启动，然后看 `/proc/interrupts` 里的计数涨不涨。
- **info DMA 缓冲区到底该多大，没有官方说法。** 已知的只有一件事：
  Amlogic 自己的 m8 驱动给这个缓冲区留了余量 ——
  `buf_size = (pagesize / ecc_unit) * PER_INFO_BYTE; buf_size += 16;`
  （`work/uboot-nand/drivers/amlnf/phy/chip.c:233-234`）。
  厂商在自己的硅片上给自己的分配打了 16 字节的补丁，这正是 M8 `new OOB` 模式
  在 `info_buf` 开头多塞 16 字节用户 OOB 所需的空间。
  `ws1508-0100` 就照抄这个尺寸：按最小 ECC 单元（512 字节）算出的最大扇区数
  乘 `PER_INFO_BYTE`，再加厂商那 16 字节。8K 页的话是 `16*8+16 = 144` 字节。
  另有一串**转述的二手信息**（「2019 年在 Meson8m2 上移植时报给 Amlogic、
  其 NFC 作者转给了内部 VLSI 团队、一直没有回音，256 字节够用、
  512 字节看不到更多」）：本项目没有复现过，也没有找到可引用的邮件列表存档，
  而且它和 Amlogic 自己的代码互相矛盾，所以**故意没有**写进分配里。
  真在 M8 硅片上撞到 slab 破坏，这里是第一个该看的地方。
- 厂商引导区写保护的边界按芯片**自报**的页/块大小算（前 1024 页 + 64 个块），
  几何认小了它就会跟着缩水 —— 所以 `ws1508-0102` 给它加了
  `MESON8_VENDOR_MIN_BYTES = 16MiB` 的下限。但 issue #2 说明这还不够：
  页大小认错时，问题不只是边界缩水，而是**每一个地址都指向别的物理位置**，
  高处的地址还会绕回芯片开头。所以真正的防线是 `0106` 的「ECC 对不上就只读」，
  这道下限只是第二层。

---

## 串口（大多数情况下你不需要它）

先说结论：**正常刷机、验证、日常使用都不用接串口。**
只有"机器完全不响应，且想知道卡在哪一步"时才需要。

### 不用串口怎么诊断

| 你想知道的 | 不用串口的办法 |
|---|---|
| 系统起来了吗 | 蓝灯在**心跳式闪烁** = 内核活着；红灯常亮 = 通电 |
| 拿到 IP 了吗 | 路由器 DHCP 列表里找 `ws1508`，或 `ping ws1508.local` |
| 是 NAND 版还是 eMMC 版 | SSH 进去跑 `ws1508-info` |
| **U-Boot 探测到内置闪存了吗** | 同上。U-Boot 会把探测结果通过内核命令行 `ws1508.store=` 传进系统，`ws1508-info` 直接解码；也可以 `cat /proc/cmdline` 自己看：`1`=NAND，`2`=eMMC，`3`=没探测到 |
| 从哪个介质启动的 | `ws1508-info` 会打印当前根设备 |

也就是说：**只要机器能拿到 IP，你就不需要串口。**
真正绕不过串口的只有两种情况：刷完完全不亮、也不上网（那时候串口是唯一
能看到 U-Boot 说了什么的手段），以及想用 `amlnf chipinfo` 问 U-Boot
内置闪存到底是哪一颗（见上文「裸 NAND」）。

### 焊盘位置

⚠️ **以下信息来自社区资料，本项目没有实机核实过，动手前请自己确认。**

- 拆机：用吹风机吹软正面/背面的贴纸，取下薄的上壳，露出 4 颗螺丝；
- TTL 焊盘是 **4 个圆形过孔**，在 **PCB 背面**；
- 顺序（**从靠近 USB 口的那一端往外数**）：**RX、TX、GND、VCC**；
- 主板 **V1.2** 有丝印标注，**V1.1** 没有丝印但顺序相同。

### 接之前先用万用表确认（强烈建议）

不要照着上面的顺序盲接——认错脚可能把 USB-TTL 或主板烧了。用万用表通断档：

1. **先找 GND**：黑表笔接电源座外壳（或网口金属屏蔽壳），红表笔逐个点 4 个焊盘，
   **响的那个是 GND**。
2. **再找 VCC**：不通电时对 GND 测电阻，VCC 对地通常有几百欧到几千欧；
   通电后对 GND 应该是 **3.3V**。
3. 剩下两个就是 TX / RX。接反了不会烧，只是没输出——**对调再试即可**。

接线：**只接 3 根**（GND↔GND、设备 TX↔适配器 RX、设备 RX↔适配器 TX），
**VCC 那根绝对不要接**（设备自己有 12V 供电，接上去可能反灌烧毁）。

参数：**115200 8N1，3.3V 电平**。内核里是 `ttyAML0`。

镜像默认 `console="both"`，Armbian 的启动脚本把串口放最后，
所以串口就是主控制台（systemd 用最后一个）。这机器没有 HDMI，
`tty1` 那一路没意义，想干净点可以在 `/boot/armbianEnv.txt` 里改成 `console="serial"`。

> 串口是有密码保护的：本镜像删掉了 Armbian 构建时装的 `agetty --autologin root`
> 覆盖文件，所以接串口也需要输入 root 密码。

---

## 引脚 / 外设速查

| 外设 | 位置 |
|---|---|
| 串口 | `uart_AO`，`ttyAML0`，115200 |
| 网口 MAC | `ethmac`，RMII，`eth_rmii_pins` |
| 网口 PHY 复位 | GPIOH_4，低有效 |
| eMMC | `sdhc`（`meson-mx-sdhc`），BOOT bank 8 线，别名 `mmc1` → `/dev/mmcblk1` |
| SD 卡槽 | `sdio`（`meson-mx-sdio`），别名 `mmc0` —— **节点从玩客云继承，实际机器一般没有卡槽**，留着无害 |
| USB | `usb0` @ 0xC9040000，OTG（默认 host 模式） |
| CPU 调压 | PWM_D 上的 `pwm-regulator`，860mV~1140mV |
| 红灯 | GPIOAO_2，触发器 `default-on`（电源指示） |
| 绿灯 | GPIOAO_3，触发器 `mmc1`（**只反映内置 eMMC 读写**；NAND 版或 U 盘启动时不亮） |
| 蓝灯 | GPIOAO_4，触发器 `heartbeat`（内核活着就闪，没串口时很有用） |
| 按键 | GPIOAO_5，中断号 5，上报 `KEY_RESTART` |

---

## 主线内核支持情况（meson8b / 6.12）

| 功能 | 状态 |
|---|---|
| CPU + 调频 | ✅ `pwm-regulator` + cpufreq |
| 网口 | ✅ `dwmac-meson`，RMII 100M |
| USB | ✅ `dwc2`，含 USB 存储 |
| SD / eMMC | ✅ `meson-mx-sdio` / `meson-mx-sdhc` |
| 裸 NAND | ⚠️ **实验性**。本项目自带补丁把 meson8/meson8b 加进 `meson_nand.c`，并针对海力士 H27UBG8T2C 补齐了 M8 `new OOB`（8KB 页）与 `dist6` SLC 模拟（`slc-mode`，UBI 可用 ~1.7GB）；默认关闭、默认只读，完整读写与 NAND 启动仍待实机验证。见上文「裸 NAND：能做什么、不能做什么」 |
| HDMI | — 内核有 `drm/meson`，但**这块板子没有视频输出**，用不上 |
| 温度传感 | ⚠️ meson8b 支持有限 |
| GPU (Mali-450) | ⚠️ lima 驱动，对这机器没什么意义 |
