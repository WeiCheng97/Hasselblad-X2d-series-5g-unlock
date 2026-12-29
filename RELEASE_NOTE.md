# Release Notes

**[English](#english)** | [中文](#中文)

---

## 中文

# v1.4.0 — X2D II 100C 1.4.18.2 双场景 CN 固件（实验）

新增基于官方 **1.4.18.2** 的单一 CN / 5GHz universal 修改包，同时覆盖“低版本升级”与“正式系统 / 同版本重刷”。**1.4.18.2 只推荐刷入此固件，不推荐 USB/WiFi 直改。该包只完成离线验证，尚未真机刷写，仍属实验候选。**

> **本工具完全免费开源，任何收费行为皆为倒卖。** 官方明确 1.4.18.2 升级后不支持降级，请勿回刷旧版。

## 本版更新

- ✅ 官方基线 SHA256：`886160207ddcb7be0342cebc1cae6d8a59b1fb7345688611ae617c875b70c0ab`
- ✅ 单一 `universal` 包：旧版升级器直接执行外层脚本；正式升级器在脚本恢复标准 `.sig` 名称前不覆盖它，两条路径随后都回到官方双阶段流程
- ✅ 在桥接第一阶段写入 CN=6，第二阶段继续安装官方正式 1.4.18.2
- ✅ 单包保持官方 `ota.zip`、正式加密载荷和 MCU 内容不变，不伪造签名、不开 ADB
- ✅ 全局 Checksum、全部条目 MD5、载荷隔离、脚本语法、执行顺序和逐字节复现检查通过；默认构建回归不变
- ⚠️ USB RNDIS 与 native USB 最终仍进入 `camera-test`，正式 1.4.18.2 上没有已证明的 USB/WiFi 地区写入路径
- ⚠️ 正式加密系统无法离线完整审计；secure-boot、MCU、TEE、A/B slot 和第二阶段接续仍须真机验证

## 固件下载

| 当前状态 | 文件 | SHA256 |
|---|---|---|
| 低版本升级 / 正式加密链 / 同版本重刷（实验） | `X2DII_100C_v1_4_18_2_regionCN_universal.cim` | `b66eacb7e312fe829c19b8e1b5620543769128cffccb7ecd3965c1f6b456ad52` |

## 完整发行资产

v1.4.0 是完整下载入口，共发布 **12 个附件**：

- **7 份固件**：新 universal，以及 X2D 4.2.3、X2D 4.2.0、X2D II 1.3.16.2 各自的 ADB / CN 包。旧基线文件与 v1.3.0 逐字节一致，只能用于各自标明的版本。
- **3 个免刷机工具**：`X2D_WiFi_Region_win.exe`、`X2D_WiFi_Region_mac.zip`、`X2D_WiFi_Region_mac.command`。它们仅用于兼容旧基线；**X2D II 1.4.18.2 只推荐固件刷入**。
- **新版中文 PDF**：`X2D_WiFi_Region_Guide_CN.pdf`，包含 universal 单包双路径、版本兼容性和刷写风险说明。
- **全量 `SHA256SUMS`**：覆盖上述 11 个文件。

完整文档：[1.4.18.2 双场景兼容性分析](firmware/X2DII_1.4.18.2_COMPATIBILITY.md) / [固件模块](firmware/README.md)。

---

# v1.3.0 — X2D 100C 4.2.3 固件与兼容性更新 🎉

新增 X2D 100C **4.2.3** 的 ADB-only 与 CN / 5GHz 修改固件，并公布免刷机通道在该版本上的重要兼容性限制。

> **本工具完全免费开源，任何收费行为皆为倒卖。** 4.2.3 请优先使用 CN 直刷包；不要把旧免刷机通道当作该版本的通用兼容路径。

## 本版更新

- ✅ 基于官方 `X2D_100C_v4_2_3.cim`（SHA256 `695f7c6a…1166`）重新生成两个独立修改包
- ✅ 官方 CIM 全部条目、全局 Checksum、OTA ZIP 与 SignApk whole-file 签名验证通过；修改包保持官方 OTA 不变
- ✅ 4.2.3 新包通过全局 Checksum、全部条目 MD5、载荷隔离、脚本语法、SSD 升级逻辑保留和逐字节复现检查
- ⚠️ 静态分析确认 4.2.3 的 `camera-test::onTestRx` 新增门禁：默认 `USER(0)` 且剩余 ADB 次数为 0 时，免刷机 ProdConfig(49) 会被拒绝
- ✅ CN 直刷包由 root 后升级脚本直接执行 `prodconfig-tool --wifi-region 6`，不经过上述测试消息入口；普通 USB ADB 路径未发现行为变化
- ⚠️ **4.2.3 官方不支持降级，不要回刷 4.2.0；4.2.3 两个新包尚未实机刷写**

## 新增 4.2.3 固件下载

| 用途 | 文件 | SHA256 |
|---|---|---|
| 仅普通 USB ADB，不改地区、不绕过 SUTT | `X2D_100C_v4_2_3_adb.cim` | `73f813508c7567188e109c4a815722ada33ff95ff760ea374777f2d5a8c4d341` |
| 仅 CN / 5GHz，不开 ADB | `X2D_100C_v4_2_3_regionCN_v2.cim` | `241665214aea46e969c47231110f37f16fda42bce93f3fd9732462d97712c181` |

v1.2.0 的四个旧基线包和三个免刷机工具也以相同 SHA256 附在本 Release，另附 `SHA256SUMS`。旧包不能用于 4.2.3。

完整文档：[4.2.3 兼容性分析](firmware/X2D_4.2.3_COMPATIBILITY.md) / [固件模块](firmware/README.md) / [使用说明与问题指南](使用说明与问题指南.md)

---

# v1.2.0 — X2D / X2D II 固件解锁模块（历史）

新增可选的修改固件与完整重打包工具；原有免刷机地区设置工具继续保留，且三个成品 SHA256 不变。

> **本工具完全免费开源，任何收费行为皆为倒卖。** 默认仍推荐免刷机方式；修改固件仅适用于指定机型和基线版本。

## 本版更新

- ✅ 新增 X2D 100C v4.2.0 与 X2D II 100C v1.3.16.2 的**纯 ADB 开启固件**，不改 WiFi 地区
- ✅ 新增两代的 **CN / 5GHz 预写入固件**，不混入 ADB 修改
- ✅ 公开 CIM 解包、ADB 重打包、地区重打包和独立校验脚本，以及中英文格式与刷写文档
- ✅ 四个固件均通过全局 Checksum、全部条目 MD5、载荷隔离与脚本语法检查；X2D ADB 包已于 2026-10-28 真机确认可连接并获得 root shell
- 📦 固件与桌面工具均通过 Release 分发，大型 `.cim` 文件不进入 Git 历史

## 修改固件下载

| 机型 | 用途 | 文件 | SHA256 |
|---|---|---|---|
| X2D 100C | 仅 ADB | `X2D_100C_v4_2_0_adb.cim` | `51ecadd29e93f304e4386bc86cc73bf89e55f4f545c0c09fac9d583e68007b07` |
| X2D 100C | 仅 CN / 5GHz | `X2D_100C_v4_2_0_regionCN_v2.cim` | `6360ebf33685b2e02cd76815103bfe8948164c7592f93f7b5368cc5a10d69f45` |
| X2D II 100C | 仅 ADB | `X2DII_100C_v1_3_16_2_adb.cim` | `f917578a71876ae54a234001bdefa378c6ee4daca32b72312b0c39f4e17696ec` |
| X2D II 100C | 仅 CN / 5GHz | `X2DII_100C_v1_3_16_2_regionCN_v2.cim` | `30ca98ff0c7726e5f98274030366e4c9e0b2ae0b4ff5f18be076625f2655240f` |

另附 `SHA256SUMS`。**X2D 与 X2D II 不可混刷；ADB 包不改地区，CN 包不开 ADB。** 刷写前备份数据并阅读[固件模块文档](firmware/README.md)。

X2D II 热点密码需要先用手机连接相机，再在手机的 WiFi 界面查看；找不到或操作不方便时，可直接刷入本版的 CN / 5GHz 包。

## 原免刷机工具下载（不变）

| 文件 | 平台 | SHA256 |
|---|---|---|
| `X2D_WiFi_Region_mac.zip` | macOS 12+（Intel / Apple Silicon） | `b7ea2bb2c664b2f7fa26866ce81682b8d7776be10134e7ab30f11064505b5d3f` |
| `X2D_WiFi_Region_win.exe` | Windows 10/11 x64 | `cee2d70a2a631983acc504746b826be74e22e2c96d4776db2715a5d057c257c5` |
| `X2D_WiFi_Region_mac.command` | macOS（无需安装任何依赖） | `db111d5d64bf59be36460c33b7d69447136ab25fbfc49d02296c0121f4be00c7` |

完整文档：[README.md](README.md) / [README_EN.md](README_EN.md) / [固件模块](firmware/README.md) / [Firmware module](firmware/README_EN.md)

---

# v1.1.0 — 支持 907X & CFV 100C（历史）

哈苏 X2D / X2D II / 907 WiFi 地区设置工具：解除日版相机的 5GHz WiFi 限制，完全本地运行，不刷机、不改固件、随时可逆。

> **本工具完全免费开源，任何收费行为皆为倒卖。**

## 本版更新

- ✅ **新增支持 Hasselblad 907X & CFV 100C**（社区实测固件 v4.0.0；热点名形如 `CFV 100C xxxxxx`）。感谢 [@hugo00618](https://github.com/hugo00618) 实测并反馈
- ✅ Mac 版热点自动识别兼容 `CFV …` 命名（此前版本扫描过滤已兼容，本版补齐全部界面文案与文档）
- ✅ 界面标题、热点名示例、全部文档同步为三机型（X2D / X2D II / 907）
- 📦 **成品改到 GitHub Releases 分发**，源码仓库不再内置二进制

## 下载

| 文件 | 平台 | SHA256 |
|---|---|---|
| `X2D_WiFi_Region_mac.zip` | macOS 12+（Intel / Apple Silicon） | `b7ea2bb2c664b2f7fa26866ce81682b8d7776be10134e7ab30f11064505b5d3f` |
| `X2D_WiFi_Region_win.exe` | Windows 10/11 x64 | `cee2d70a2a631983acc504746b826be74e22e2c96d4776db2715a5d057c257c5` |
| `X2D_WiFi_Region_mac.command` | macOS（无需安装任何依赖） | `db111d5d64bf59be36460c33b7d69447136ab25fbfc49d02296c0121f4be00c7` |

## 快速上手

1. 相机打开 WiFi 热点（菜单 → WiFi → 热点；密码显示在相机 WiFi 界面）
2. 电脑连上该热点（GUI 会自动识别热点名；首次输密码后本机记住）
3. 点「设为 CN 解锁 5GHz」→ 相机自动重启 → 完成

## 注意

- ⚠️ **Windows 版 GUI 未经真机测试**；如遇问题请改用 Python 脚本（`python3 src/x2d_wifi_region.py --set 6 --reboot`），跨平台零依赖
- macOS 首次打开未签名 app：右键 → 打开，或「隐私与安全性」里允许
- macOS 首次运行会请求"本地网络"与"位置"权限（扫描相机热点所需），允许即可
- 实测机型：X2D 100C（v4.2.0）、X2D II 100C（v1.3.16.2）、907X & CFV 100C（v4.0.0，社区实测）

**完整文档**：[README.md](README.md)（中文）/ [README_EN.md](README_EN.md)（English）/ [使用说明与问题指南.md](使用说明与问题指南.md)

<details>
<summary>v1.0.0 — 首次发布（历史）</summary>

- 三端三形态：Mac GUI（universal 双架构）、Windows GUI（单文件）、macOS 双击极简版（系统自带 Perl）、跨平台 Python 命令行
- 完全本地：无服务器、无授权码、无配额、无遥测
- 中英双语：界面默认跟随系统语言，右上角一键切换；README 中英对照
- 自动体验：热点名自动扫描进下拉、密码输一次本机永记、写入后相机自动重启、执行后自动切回日常网络
- 协议全公开：帧格式 / 通道 / 地区值 / 重启命令全部文档化，三种实现逐字节交叉验证一致

</details>

---

## English

# v1.4.0 — X2D II 100C 1.4.18.2 Dual-Scenario CN Firmware (Experimental)

This release adds one universal CN / 5GHz package based on official **1.4.18.2**, covering both upgrades from older systems and reflashes on the formal encrypted chain. **Firmware flashing is the only recommended method for 1.4.18.2; USB/WiFi direct modification is not recommended. The package has only passed offline verification, has not been flashed on hardware, and remains experimental.**

> **Free and open source — anyone charging for it is reselling.** Hasselblad does not support downgrading from 1.4.18.2.

## What's New

- ✅ Official baseline SHA256: `886160207ddcb7be0342cebc1cae6d8a59b1fb7345688611ae617c875b70c0ab`
- ✅ One `universal` package: old daemons run the outer script directly; formal daemons do not overwrite it before it restores the standard `.sig` names, so both paths rejoin the official dual-stage flow
- ✅ Writes CN=6 during the first bridge stage, then continues into official formal 1.4.18.2
- ✅ Preserves the official plaintext OTA, encrypted formal payloads, and MCU contents; no forged signatures and no ADB payload
- ✅ Passed global-checksum, per-entry MD5, payload-isolation, shell-syntax, execution-order, and byte-for-byte reproducibility checks; the default build remains unchanged
- ⚠️ USB RNDIS and native USB still converge on `camera-test`; no USB/WiFi region-write path is proven on formal 1.4.18.2
- ⚠️ The encrypted formal system cannot be fully audited offline; secure-boot, MCU, TEE, A/B slot behavior, and second-stage continuation still require hardware validation

## Firmware Downloads

| Current system | File | SHA256 |
|---|---|---|
| Older-system upgrade / formal encrypted chain / same-version reflash (experimental) | `X2DII_100C_v1_4_18_2_regionCN_universal.cim` | `b66eacb7e312fe829c19b8e1b5620543769128cffccb7ecd3965c1f6b456ad52` |

## Complete Release Assets

v1.4.0 is the complete download entry point with **12 attachments**:

- **7 firmware packages**: the new universal package plus ADB/CN packages for X2D 4.2.3, X2D 4.2.0, and X2D II 1.3.16.2. Legacy files are byte-identical to v1.3.0 and remain valid only for their stated baselines.
- **3 no-flash tools**: `X2D_WiFi_Region_win.exe`, `X2D_WiFi_Region_mac.zip`, and `X2D_WiFi_Region_mac.command`. Use them only on compatible older baselines; **firmware flashing is the only recommended method for X2D II 1.4.18.2**.
- **Updated Chinese PDF**: `X2D_WiFi_Region_Guide_CN.pdf`, covering the universal dual-path package, version compatibility, and flashing risks.
- **Complete `SHA256SUMS`**: covers all 11 payload files above.

Docs: [1.4.18.2 dual-scenario analysis](firmware/X2DII_1.4.18.2_COMPATIBILITY.md) (Chinese) / [Firmware module](firmware/README_EN.md).

---

# v1.3.0 — X2D 100C 4.2.3 Firmware and Compatibility Update 🎉

This release adds ADB-only and CN / 5GHz packages for the X2D 100C **4.2.3** baseline and documents an important no-flash compatibility restriction.

> **Free and open source — anyone charging for it is reselling.** Prefer the direct-flash CN package on 4.2.3; the legacy no-flash path is not generally compatible with this baseline.

## What's New

- ✅ Rebuilt two independent packages from official `X2D_100C_v4_2_3.cim` (SHA256 `695f7c6a…1166`)
- ✅ Verified the official CIM entries, global checksum, OTA ZIP, and SignApk whole-file signature; modified packages preserve the official OTA
- ✅ New packages passed global-checksum, per-entry MD5, payload-isolation, shell-syntax, SSD-upgrade-retention, and byte-for-byte reproducibility checks
- ⚠️ Static analysis confirmed a new `camera-test::onTestRx` gate: in the default `USER(0)` state with zero remaining ADB count, no-flash ProdConfig(49) commands are rejected
- ✅ The CN package runs `prodconfig-tool --wifi-region 6` directly from the root post-upgrade script and does not traverse that gate; the normal USB ADB path is unchanged in the inspected firmware
- ⚠️ **Hasselblad does not support downgrading from 4.2.3. Do not flash 4.2.0 back. The two new packages have not been tested on hardware.**

## New 4.2.3 Firmware

| Purpose | File | SHA256 |
|---|---|---|
| Normal USB ADB only; no region or SUTT change | `X2D_100C_v4_2_3_adb.cim` | `73f813508c7567188e109c4a815722ada33ff95ff760ea374777f2d5a8c4d341` |
| CN / 5GHz only; no ADB | `X2D_100C_v4_2_3_regionCN_v2.cim` | `241665214aea46e969c47231110f37f16fda42bce93f3fd9732462d97712c181` |

The four v1.2.0 baseline packages and three no-flash tools are also attached with unchanged SHA256 hashes, plus `SHA256SUMS`. Older packages must not be used on 4.2.3.

Docs: [4.2.3 compatibility analysis](firmware/X2D_4.2.3_COMPATIBILITY.md) (Chinese) / [Firmware module](firmware/README_EN.md) / [中文指南](使用说明与问题指南.md)

---

# v1.2.0 — X2D / X2D II Firmware Unlock Module (History)

This release adds optional modified firmware and complete repacking tools. The original no-flash region tool remains available with unchanged SHA256 hashes.

> **Free and open source — anyone charging for it is reselling.** The no-flash method remains recommended; modified firmware is only for the exact models and baseline versions listed below.

## What's New

- ✅ Added **ADB-only firmware** for X2D 100C v4.2.0 and X2D II 100C v1.3.16.2, with no WiFi-region change
- ✅ Added **CN / 5GHz firmware** for both models, with no ADB payload
- ✅ Published CIM extraction, ADB repacking, region repacking, and independent verification scripts plus bilingual format and flashing documentation
- ✅ All four packages passed global-checksum, per-entry MD5, payload-isolation, and shell-syntax checks; X2D ADB and root shell were confirmed on hardware on 2026-10-28
- 📦 Firmware and desktop tools ship through Releases; large `.cim` files stay out of Git history

## Modified Firmware Downloads

| Camera | Purpose | File | SHA256 |
|---|---|---|---|
| X2D 100C | ADB only | `X2D_100C_v4_2_0_adb.cim` | `51ecadd29e93f304e4386bc86cc73bf89e55f4f545c0c09fac9d583e68007b07` |
| X2D 100C | CN / 5GHz only | `X2D_100C_v4_2_0_regionCN_v2.cim` | `6360ebf33685b2e02cd76815103bfe8948164c7592f93f7b5368cc5a10d69f45` |
| X2D II 100C | ADB only | `X2DII_100C_v1_3_16_2_adb.cim` | `f917578a71876ae54a234001bdefa378c6ee4daca32b72312b0c39f4e17696ec` |
| X2D II 100C | CN / 5GHz only | `X2DII_100C_v1_3_16_2_regionCN_v2.cim` | `30ca98ff0c7726e5f98274030366e4c9e0b2ae0b4ff5f18be076625f2655240f` |

`SHA256SUMS` is attached as well. **Do not swap packages between X2D and X2D II. ADB packages do not change region; CN packages do not enable ADB.** Back up data and read the [firmware module documentation](firmware/README_EN.md) before flashing.

For X2D II, connect a phone to the camera first and find the hotspot password in the phone's WiFi interface. If that is difficult or inconvenient, flash the CN / 5GHz package directly instead.

## Original No-Flash Tools (Unchanged)

| File | Platform | SHA256 |
|---|---|---|
| `X2D_WiFi_Region_mac.zip` | macOS 12+ (Intel / Apple Silicon) | `b7ea2bb2c664b2f7fa26866ce81682b8d7776be10134e7ab30f11064505b5d3f` |
| `X2D_WiFi_Region_win.exe` | Windows 10/11 x64 | `cee2d70a2a631983acc504746b826be74e22e2c96d4776db2715a5d057c257c5` |
| `X2D_WiFi_Region_mac.command` | macOS (zero dependencies) | `db111d5d64bf59be36460c33b7d69447136ab25fbfc49d02296c0121f4be00c7` |

Docs: [README.md](README.md) (中文) / [README_EN.md](README_EN.md) (English) / [固件模块](firmware/README.md) / [Firmware module](firmware/README_EN.md)

---

# v1.1.0 — 907X & CFV 100C Support (History)

WiFi region tool for Hasselblad X2D / X2D II / 907: lift the 5GHz restriction on Japanese-region cameras. Fully local, no flashing, no firmware changes, fully reversible.

> **Free and open source — anyone charging for it is reselling.**

## What's New

- ✅ **Added support for Hasselblad 907X & CFV 100C** (community-tested on firmware v4.0.0; hotspot name looks like `CFV 100C xxxxxx`). Thanks to [@hugo00618](https://github.com/hugo00618) for testing and reporting
- ✅ Mac hotspot auto-detection works with `CFV …` names (the scan filter already matched; this release updates all UI text and docs)
- ✅ Titles, SSID examples and docs updated for all three models (X2D / X2D II / 907)
- 📦 **Binaries now ship via GitHub Releases** instead of living in the source repo

## Downloads

| File | Platform | SHA256 |
|---|---|---|
| `X2D_WiFi_Region_mac.zip` | macOS 12+ (Intel / Apple Silicon) | `b7ea2bb2c664b2f7fa26866ce81682b8d7776be10134e7ab30f11064505b5d3f` |
| `X2D_WiFi_Region_win.exe` | Windows 10/11 x64 | `cee2d70a2a631983acc504746b826be74e22e2c96d4776db2715a5d057c257c5` |
| `X2D_WiFi_Region_mac.command` | macOS (zero dependencies) | `db111d5d64bf59be36460c33b7d69447136ab25fbfc49d02296c0121f4be00c7` |

## Quick Start

1. Open the WiFi hotspot on the camera (menu → WiFi → Hotspot; password shown on the camera screen)
2. Connect your computer to it (the GUI auto-detects the hotspot name; password remembered after first entry)
3. Click "Set CN (unlock 5GHz)" → camera reboots automatically → done

## Notes

- ⚠️ **Windows GUI is untested on real hardware** — use the Python CLI if you hit issues (`python3 src/x2d_wifi_region.py --set 6 --reboot`)
- macOS unsigned app: right-click → Open, or allow in Privacy & Security
- macOS will ask for Local Network and Location permissions (needed to scan for the camera hotspot)
- Tested on: X2D 100C (v4.2.0), X2D II 100C (v1.3.16.2), 907X & CFV 100C (v4.0.0, community-tested)

**Docs**: [README.md](README.md) (中文) / [README_EN.md](README_EN.md) (English) / [使用说明与问题指南.md](使用说明与问题指南.md)

<details>
<summary>v1.0.0 — Initial release (history)</summary>

- Three platforms, three forms: Mac GUI (universal), Windows GUI (single file), double-click macOS minimal tool (stock Perl), cross-platform Python CLI
- Fully local: no servers, no accounts, no codes, no telemetry
- Bilingual 中/EN: UI follows system language with one-click toggle; README in both languages
- Smooth flow: hotspot auto-detection into dropdown, password remembered after first entry, camera auto-reboots after writing, auto-switch back to your regular network afterwards
- Fully documented protocol: frame format / channel / region values / reboot command — three independent implementations verified byte-identical

</details>
