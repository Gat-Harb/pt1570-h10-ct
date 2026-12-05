# 原厂 mtd 备份分析（PT1570-H10-CT 2.5G）

本文件记录用户提供的 5 个原厂分区备份的解析结果，用于核对设备树与刷机前置条件。

## 备份清单

| 文件 | 大小 | sha256（前8位） | 内容 |
|------|------|-----------------|------|
| mtd0-boot | 2,097,152 | 8423ceff | U-Boot (BL33) + 2 份 2129 B 的 cortina 平台 DTB（偏移 977224 / 1763656，两份相同） |
| mtd1-env | 262,144 | a2e8cfec | U-Boot env（无 FDT） |
| mtd2-env2 | 262,144 | b398e1cf | U-Boot env 备份（无 FDT） |
| mtd3-static_conf | 262,144 | 10c1cc11 | 静态配置（无 FDT） |
| mtd4-ubi_device | 257,687,552 | 24659108 | UBI 主体（见下） |

## mtd4 UBI 结构

- PEB = 128 KiB（0x20000），VID 头偏移 2048，数据偏移 4096，LEB = 126976 字节
- 共 1966 个 PEB，其中 1228 个为空闲/损坏

| vol_id | LEB 数 | 内容 | 说明 |
|--------|--------|------|------|
| 2 | 38 | FIT 镜像 4,503,969 B | 系统 A 槽（kernel + dtb + rootfs 描述） |
| 3 | 219 | SQUASHFS | 根文件系统 A 槽 |
| **4** | **1** | **板级 DTB 28,367 B** | **本次分析的关键：原厂板级设备树** |
| 5 | 38 | FIT 镜像 4,503,969 B | 系统 B 槽 |
| 6 | 219 | SQUASHFS | 根文件系统 B 槽 |
| 7 / 8 | 58 / 58 | SQUASHFS | 应用/框架卷 |
| 9 / 10 / 11 | 10 / 69 / 10 | 私有格式（magic `0x31181006`） | 配置卷（含 MAC / SN / Wi-Fi 校准），非标准 UBIFS，需原厂工具解析 |

## 板级 DTB 的关键内容（vol_id 4）

反编译方式：

```bash
# 从 mtd4 中按 UBI 结构定位：PEB 260 数据区（文件偏移 260*0x20000+4096）
dd if=mtd4-ubi_device.bin of=board.dtb bs=1 skip=$((260*131072+4096)) count=28367
dtc -I dtb -O dts board.dtb > board.dts
```

GPIO phandle 映射（由 `gpio-ranges` 起始值确定）：

| phandle | GPIO bank | gpio-ranges 起始 |
|---------|-----------|------------------|
| 0x28 | bank 0 | 0x00 |
| (bank1) | bank 1 | 0x20 |
| (bank2) | bank 2 | 0x40 |
| 0x2a | bank 3 | 0x60 |
| 0x40 | bank 4 | 0x80 |

面板 LED（原厂 `rtk_gpio_led`，全部在 bank 0）：

| 标签 | GPIO | 极性 |
|------|------|------|
| LED_PPP_G | 2 | 低有效 |
| LED_LOS | 10 | 低有效 |
| LED_PON | 9 | 低有效 |
| LED_PWR_G | 11 | 高有效 |
| LED_FXS | 12 | 高有效 |
| LED_EPHY0 | 4 | 低有效 |
| LED_EPHY1 | 3 | 低有效 |
| LED_EPHY2 | 1 | 低有效 |
| LED_EPHY3 | 0 | 低有效 |
| LED_USB1 | 7 | 高有效 |
| LED_WPS_G | 5 | 高有效 |

按键与复位：

| 功能 | GPIO | 极性 |
|------|------|------|
| Reset | bank0 8 | 低有效 |
| WPS | bank3 7 | 低有效 |
| Wi-Fi | bank3 3 | 低有效 |
| PCIe0 复位 | bank3 5 | 低有效 |
| PCIe1 复位 | bank3 6 | 低有效 |
| USB VBUS | bank3 4 | 高有效 |
| PON TX disable | bank0 15（全局 15） | — |
| PON TX power | bank4 6（全局 134） | — |

以上与 `target/linux/rtl9617c/dts/rtl9617c-pt1570-h10-ct-2p5g.dts` 完全一致，全部为实机数据，不再是推断。

## 原厂 DTB 未覆盖的内容

- **LAN PHY 布线**：原厂使用私有的 `eth_cortina` 以太网节点，PHY 初始化写在厂商驱动内部，DTB 中没有 `ethernet-phy@`/`phy-handle`/`phy-mode` 节点。因此 Linux 侧仍沿用同平台 PT1570-H10-CU / PT1500-H10 的布局：3×GE 在 MDIO 2/3/4，2.5G PHY 在 MDIO 6。
- **Wi-Fi 校准来源**：原厂 DTB 不描述射频校准，校准数据在 factory 卷中（本项目使用 UBI static 卷 `factory`，5G 校准 @0x2000、2.4G 校准 @0x3000）。

## 未完成项

- 配置卷（vol_id 9/10/11）为私有/加密格式，未解析出 `config_hs.xml`，因此 **BASE_MAC / PON_SN / Wi-Fi 校准尚未从备份中导出**。生成 `factory.bin` 仍需在 Linux 环境用 `rtl9617c-factory`（`--model youhua-pt1570-h10-cu-2p5g --device mtd4-ubi_device.bin`）处理同一份备份。
