# ImmortalWrt for Youhua PT1570-H10-CT (RTL9617C) — Enhanced Edition

基于 **ImmortalWrt / Linux 6.18** 的友华 **PT1570-H10-CT 2.5G**（中国电信版）原生固件项目。本项目在 `crysister/rtl9617c-immortalwrt` 基础上，新增了 **PT1570-H10-CT（1×2.5G + 3×1G，Wi-Fi 6）** 的完整设备适配与无线支持，并提供 GitHub Actions 云编译。

> 硬件平台来自开源社区对 Realtek **RTL9617C (Taurus)** 的原生 Linux 移植（lyq1996 / crysister 等），本项目只负责 PT1570-H10-CT 机型的设备树、Wi-Fi 适配与云编译流水线。

## 🎯 项目特色

### 核心改进
- ✅ **PT1570-H10-CT 原生设备树** — 1×2.5G（RTL8221B，MDIO 6 / 2500base-x）+ 3×1G（外部 RTL8211，MDIO 2/3/4），PON、USB 3.0、面板 LED 与按键按原厂 DTB 对齐
- ✅ **Wi-Fi 6 双频完整适配** — RTL8852CE（5G，eFEM rfe54）+ RTL8192XBE（2.4G，iFEM rfe50），AP 固件 + factory 校准自动加载
- ✅ **PT1570 专属无线修复** — 5G XTAL SI 0x08 复位值保持、2.4G eFuse 晶振 trim 保持、AP 固件 TX Power 重下发（解决 2.4G 被压 15 dBm）
- ✅ **原生 PON 控制面** — 10G EPON（非对称）/ XG-PON 认证、OAM/OMCI、光模块 DDMI（`rtl9617c-pon-control` + LuCI）
- ✅ **双核 PE 硬件卸载** — 有线转发卸载、QoS v2（`rtl9617c-pe-offload` + LuCI 看板）
- ✅ **GitHub Actions 云编译** — 推送到 `main` 或手动 Run workflow 即可产出 sysupgrade / recovery 固件，并自动发布 Release

### 设备支持

| 型号 | SoC | 内存 | 闪存 | 网口 | Wi-Fi | PON | USB |
|------|-----|------|------|------|-------|-----|-----|
| **Youhua PT1570-H10-CT 2.5G** | RTL9617C | 512MB | 256MB SPI-NAND | 1×2.5G + 3×1G | ✅ RTL8852CE + RTL8192XBE | ✅ 10G EPON / XG-PON | ✅ USB 3.0 |

> 上游同平台已支持：友华 PT1500-H10 / H01 2.5G、天邑 TYFZA1 2.5G。本仓库新增的 CT 机型与 PT1570-H10-CU 为同板兄弟版本，差异主要在面板灯序与原厂固件。

## 📦 固件特性

### 预装 LuCI 应用
- **ONU / PON** — 线路协议（10G EPON 非对称 / XG-PON）、LOID / ITU-T SN / MAC 认证、DDMI 光功率、OMCI
- **PE 卸载看板** — 双核 Taroko PE0/PE1 实时利用率与在线自检
- **QoS v2** — 首包七层 DPI + 硬件流控 / 审计
- **主题** — luci-theme-argon，中英文界面

### 技术亮点
1. **原生 Linux 6.18** — 无闭源 SDK 驱动，标准 mac80211 / rtw89 + 标准网络栈
2. **Wi-Fi 校准从 factory 卷读取** — 64 KiB factory（MAC / PON SN / 5G 校准 @0x2000 / 2.4G 校准 @0x3000）
3. **无线驱动补丁 107/108/109** — 见 `package/kernel/mac80211/patches/rtl/`
4. **sysupgrade 前校验 fit UBI 卷** — 防止误刷 / 不丢 factory
5. **默认 1000 MHz 定频** — 老化硅片稳定优先，可进 LuCI 调频

## 🚀 快速开始

### 下载固件
访问 [Releases 页面](../../releases) 下载最新固件：
- `immortalwrt-rtl9617c-pt1570-h10-ct-sysupgrade-<时间戳>.itb` — 系统升级固件
- `immortalwrt-rtl9617c-pt1570-h10-ct-recovery-<时间戳>.itb` — U-Boot 恢复/首次刷写固件

### ⚠️ 刷机前置（重要）

PT1570 系列需要 **U-Boot + factory.bin** 才能刷入本固件：

1. **U-Boot**：使用 `rtl9617c-uboot` Release 中对应机型的 `youhua-pt1570-h10-ct-2p5g.boot.bin`，通过 `rtl9617c-migration-tools` 在原厂系统内刷入；
2. **factory.bin（本机身份与校准）**：目前 `rtl9617c-factory` **还没有 PT1570-H10-CT 模板**，可先用 CU 模板从原厂 `mtd4(ubi_device)` 提取：
   ```bash
   rtl9617c-factory dump  --model youhua-pt1570-h10-cu-2p5g --device mtd4-ubi_device.bin
   rtl9617c-factory build --model youhua-pt1570-h10-cu-2p5g --device mtd4-ubi_device.bin -o pt1570-factory.bin
   ```
   确认 `dump` 输出的 BASE_MAC / EPON_MAC / PON_SN / 5G、2.4G 校准都非空；
3. 断电重启按住 Reset 进 U-Boot Web Failsafe（`http://192.168.0.1/`，网线插 **千兆口**），依次刷入 factory.bin 与 sysupgrade.itb；
4. 首次刷写后 `fit` UBI 卷建立，之后可直接网页/SSH `sysupgrade` 升级。

**从 OpenWrt/ImmortalWrt 升级：**
```bash
sysupgrade -n /tmp/immortalwrt-rtl9617c-pt1570-h10-ct-sysupgrade-*.itb
```

### 中文语言包（Vantage 主题）

LuCI 把每个包的翻译拆成独立的 `luci-i18n-<名字>-<语言>` 包，而主题自己的两本词典
（`vantage-theme.po` 158 条、`vantage.po` 660 条）并不在 `luci-theme-vantage` /
`luci-app-vantage` 里。所以这两个语言包**不进镜像**（装进去会改变 rootfs 尺寸），
由 CI 在编译完成后单独构建，随 Release 一起发布。两种装法，效果完全相同：

**A. 有 `.apk` 时（优先）**
```bash
scp luci-i18n-vantage*.apk root@192.168.1.1:/tmp/
ssh root@192.168.1.1
apk add --allow-untrusted /tmp/luci-i18n-vantage*.apk
```

**B. 只有 `.lmo` 时（`.apk` 里装的就是这两个文件）**
```bash
scp vantage.zh-cn.lmo vantage-theme.zh-cn.lmo root@192.168.1.1:/tmp/
ssh root@192.168.1.1
cp /tmp/vantage.zh-cn.lmo /tmp/vantage-theme.zh-cn.lmo /usr/lib/lua/luci/i18n/
```

装完刷新浏览器就是全中文。两种方式都写在可写的 overlay 上，重启后仍然有效；
但 `sysupgrade` 会重建 rootfs，升级后需要重装一次。

语言包由 workflow 的 “Build Vantage zh-cn language packs” 步骤生成：
luci.mk 把它们定义成 `HIDDEN:=1` 的隐藏包，`make defconfig` 会丢掉
`CONFIG_PACKAGE_...=m`（run #13 实测），所以用
`make package/luci-theme-vantage/install` 显式构建；找不到 `.apk` 时回退到用
host 的 `po2lmo` 直接从 `.po` 生成 `.lmo`。

### 默认配置
- **管理地址：** http://192.168.1.1
- **用户名：** root
- **密码：** 无（首次登录后请设置）
- **Wi-Fi：** 开机后进 LuCI「网络 → 无线」配置 2.4G / 5G SSID；国家码已自动设为 CN

## 🛠️ 云编译（推荐）

### GitHub Actions 自动构建
1. 向 `main` 推送以下路径的改动会自动触发：
   `target/linux/rtl9617c/**`、`package/kernel/mac80211/patches/rtl/**`、`configs/**`、`feeds.conf.default`、工作流文件本身
2. 或手动触发：**Actions → Build PT1570-H10-CT Firmware → Run workflow**
   - `upload_release`：是否发布到 Releases
   - `cache_mode`：使用缓存 / 重新编译 / 不使用缓存
3. 产物：运行页 **Artifacts**；`main` 分支构建成功会自动创建 `v<时间戳>` Release
4. 耗时：首次冷编译约 2.5~4 小时；命中缓存后约 40~90 分钟
5. 失败时构建日志会推送到 `ci-logs` 分支的 `build.log`，便于公开排错

> 说明：本仓库是 **SHA-256 对象格式**，`actions/checkout` 不兼容，工作流使用 `git clone`；如果你用老版本 git（< 2.29）克隆会失败。

## 🧑‍💻 本地构建

### 依赖安装（Debian/Ubuntu）
```bash
sudo bash -c 'bash <(curl -s https://build-scripts.immortalwrt.org/init_build_environment.sh)'
# 无线固件包 rtl9617c-pon-control 需要 Rust musl target
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
rustup target add aarch64-unknown-linux-musl
```

### 构建步骤
```bash
git clone https://github.com/chkdsk228/pt1570-h10-ct.git
cd pt1570-h10-ct

./scripts/feeds update -a
./scripts/feeds install -a
./scripts/feeds/rtl9617c/apply-luci-patches.sh   # 可选：LuCI 首页温度/熵源

cp configs/pt1570-h10-ct.config .config
make defconfig        # 展开默认包
make download -j8
make -j$(nproc)       # 需 25GB+ 磁盘空间
```

产物位于：
```
bin/targets/rtl9617c/generic/immortalwrt-*-youhua_pt1570_h10_ct_2p5g-*-sysupgrade.itb
```

## 📋 已知问题与待验证

### ⚠️ 待真机验证（当前为合理推断）
| 项目 | 说明 |
|------|------|
| LAN PHY 地址 | 沿用 PT1570-H10-CU / PT1500-H10 的 MDIO 2/3/4 + 2.5G MDIO 6，如某口不亮请核对 |
| WPS / Wi-Fi 按键 | 沿用 CU 设备树（bank3 bit7 / bit3），`evtest` 确认；R10 上同脚为灯光/射频键 |
| 无线 PCI ID | 拆机资料有 RTL8832CR / RTL8192XBR 说法，如不识别请 `lspci -nn` 核对并改 DTS compatible |
| FEM 批次 | 原厂固件标签为 `MIX_FEM`，若某批 5G/2.4G 前端的 rfe 不同，按 dmesg 的 efuse 值改 `realtek,rfe-type` |
| 2.5G 口灯 | 由 RTL8221B LED 引擎驱动，DTS 里同脚 GPIO 灯可能与预期不同 |

### ❌ 未启用
- `kmod-rtl9617c-wfo`（Wi-Fi 硬件卸载）暂未加入，与基础 Wi-Fi 功能无关；如需开启还要在 `ni_qm.c` 中把本机型加入 WFO 判断
- `rtl9617c-fxs` 电话口驱动（CT 版是否有 RJ11 待确认）
- `rtl9617c-factory` 的 PT1570-H10-CT 机型模板（当前用 CU 模板提取）

## 🏗️ 项目结构

| 路径 | 说明 |
|------|------|
| `target/linux/rtl9617c/dts/rtl9617c-pt1570-h10-ct-2p5g.dts` | **本机型设备树**（网口/Wi-Fi/USB/LED/按键/factory nvmem） |
| `target/linux/rtl9617c/image/Makefile` | 固件机型配置与预装包（`youhua_pt1570_h10_ct_2p5g`） |
| `target/linux/rtl9617c/base-files/` | board.d（LED/网络/无线）、sysupgrade、按键脚本 |
| `package/kernel/mac80211/patches/rtl/` | rtw89 无线驱动补丁（含 107/108/109 PT1570 专属修复） |
| `configs/pt1570-h10-ct.config` | 云编译 / 本地构建配置种子 |
| `.github/workflows/build-pt1570-h10-ct.yml` | GitHub Actions 云编译流水线 |
| `target/linux/rtl9617c/`（其余） | RTL9617C 平台驱动、内核 6.18 补丁、PON/以太网驱动 |

## 🙏 致谢

本项目整合了以下开源项目的成果：

| 项目 | 作者 | 贡献 |
|------|------|------|
| [rtl9617c-openwrt](https://github.com/lyq1996/rtl9617c-openwrt) | lyq1996 | RTL9617C 原生 Linux 6.18 平台、rtw89 无线驱动、PT1570-H10-CU 设备树与 XTAL 修复 |
| [rtl9617c-uboot / migration-tools / factory](https://github.com/lyq1996) | lyq1996 | 免拆刷机三件套、原厂 DTB 读回、factory 镜像工具 |
| [rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt) | crysister | ImmortalWrt 主线移植 |
| [rtl9617c-packages](https://github.com/crysister/rtl9617c-packages) | crysister | PON / PE / QoS / WFO 软件包与 LuCI |
| [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) | immortalwrt | 上游固件 |
| [Actions-OpenWrt](https://github.com/VIKINGYFY/Actions-OpenWrt) | VIKINGYFY | GitHub Actions CI 框架参考 |

## 📜 许可证

- 固件代码：GPL-2.0
- CI 脚本：MIT
- 硬件文档：保留原作者版权

## 🔗 相关链接

- [ImmortalWrt 官方文档](https://immortalwrt.org/)
- [RTL9617C 开源生态总帖（恩山论坛）](https://www.right.com.cn/forum/thread-8500456-1-1.html)
- [友华 PT1570 产品页](https://www.youhuatech.com/products/show-5.html)
