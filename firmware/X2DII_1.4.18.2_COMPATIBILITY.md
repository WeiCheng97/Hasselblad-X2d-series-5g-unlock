# X2D II 100C 1.4.18.2 WiFi 解锁兼容性分析

分析日期：2026-12-30

官方固件：X2D II 100C v1.4.18.2（官方发布日期 2026-12-17）

> 本结论来自官方固件离线解包、文件比较、ARM64 反汇编与重打包验证。**单包尚未在真机上刷写，正式 1.4.18.2 系统上的 USB/WiFi 直改也未实测。**

## 官方基线与变更范围

- 官方文件：`X2DII_100C_v1_4_18_2.cim`
- 官方 SHA256：`886160207ddcb7be0342cebc1cae6d8a59b1fb7345688611ae617c875b70c0ab`
- 官方服务器 MD5：`97ec8cdf1d0e4e09441280525f235ad9`，本地下载一致
- CIM 内部版本：`10.00.12.04`；8 个条目与全局 Checksum 均通过
- 官方说明仅列出新增 XCD 1,7/65E 镜头支持，并明确 **Downgrade is not supported after the update**

与 1.4.15.7 比较：

| 条目 | 结果 | 含义 |
|---|---|---|
| `ota.zip` | 完全相同 | 明文桥接系统未变，ZIP 完整性通过 |
| `hbl-upgrade` / `hbl-post-upgrade` | 完全相同 | 外层双阶段编排可沿用分析 |
| 三个桥接 MCU 文件 | 完全相同 | 第一阶段载荷未变 |
| `ota.sig` | 不同 | 正式加密 OTA 更新，目标内部版本 `10.00.12.04` |
| `firmware.sig` | 不同 | 正式 MCU ZIP 与官方脚本容器更新 |

正式 `.sig` 仍为 IM*H v2、PRAK/TBIE，公开候选密钥不能解密。因此不能声称已经逐文件审计正式 1.4.18.2 的 `camera-test`、WiFi 或 USB 实现。

## 一个 universal 包覆盖两种当前状态

发布文件：`X2DII_100C_v1_4_18_2_regionCN_universal.cim`

- SHA256：`b66eacb7e312fe829c19b8e1b5620543769128cffccb7ecd3965c1f6b456ad52`
- 大小：736,346,720 字节
- 用途：低版本升级到 1.4.18.2，或正式加密链 / 同版本重刷时写入 CN=6
- 状态：全量离线校验通过；**未真机刷写，属实验候选**

单包将官方加密载荷暂命名为 `stage2-ota.sig/stage2-firmware.sig`，内容不变；在外层 `hbl-upgrade` 注入唯一恢复块，在进入官方 OTA、MCU 与 pending 保存流程前恢复标准文件名。`hbl-post-upgrade` 只写 CN=6。

### 低于 1.4.18.2

旧升级器本来就直接使用外层 `hbl-upgrade/hbl-post-upgrade`。对 1.3.18.1 的 `camera-upgrade` 符号与字符串检查均未发现 `processSigItemIfPresent`、`installVerifiedScripts`、`checkPendingSigUpgrade` 或正式 SIG 解密路径，因此延后文件名不会破坏旧版流程。恢复块执行后，标准 `.sig` 文件名已存在，官方第一阶段按原逻辑安装桥接 OTA、使用桥接 MCU 并保存 `/data/pending_upgrade`。桥接首次启动时写入 CN=6，第二阶段继续安装正式 1.4.18.2。

### 正式加密链 / 同版本

新版 `camera-upgrade` 会在全部 CIM 条目提取后检查标准 `ota.sig`。如果直接使用普通 bridge，官方加密包中的脚本会提前覆盖外层注入；universal 包此时只有延后文件名，因此不进入提前解密和官方脚本覆盖路径。外层 `hbl-upgrade` 开始执行后恢复名称，随后与旧版路径共用同一套官方第一阶段和第二阶段。

所以不需要发布两个文件让用户选择。普通 bridge 仅保留为构建与回归对照。

## 静态执行顺序证据

1. `checkCimPrivateHeader()` 在 VMA `0x78064` 对每个 CIM 条目调用 `Cim::ItemHeader::extractFile()`，没有只提取固定名称的过滤。
2. 全部条目提取后，`0x78284` 才调用 `processSigItemIfPresent()`。
3. 标准 `ota.sig` 不存在时，`processSigItemIfPresent()` 在 `0x78ac0` 返回成功，不进入提前解密和 `installVerifiedScripts()` 覆盖路径。
4. 外层 `hbl-upgrade` 开始执行后，先恢复标准 `.sig` 名称；官方脚本随后按原第一阶段逻辑安装桥接 OTA、保存 `/data/pending_upgrade`。
5. 桥接首次启动时写入 CN=6；第二阶段仍使用原始官方加密载荷和 TEE 流程。

桥接 `updater-script` 只检查 `eagle2_hb722` 机型与写后分区哈希，未发现版本/时间戳拒绝语句。以上仍是静态可行性，不排除真机上的 secure-boot、MCU 版本、slot 或第二阶段接续失败。

## USB / WiFi 直改研究边界（不是推荐使用方式）

**对正式 1.4.18.2，本项目只推荐刷入 universal 固件，不推荐 USB/WiFi 直改。** 以下内容仅说明研究证据和无法下结论的边界，不作为操作指南。

### 低于 1.4.18.2

- WiFi TCP 30303 → `msg2dbus` → `camera-test` → ProdConfig(49) → WifiRegion 在 X2D II 1.3.16.2 有真机成功记录。
- 若旧系统直改可用，可先设 CN=6 再升级；地区位于 `/factory_data/settings.ini`，官方升级脚本不重置该文件。
- USB RNDIS 向导实际也是连接 `192.168.42.2:30303`，不是独立的 native-USB 写入通道；仍依赖 ProdConfig(49) 和 HblShell(65)。

### 已经是正式 1.4.18.2

- 没有真机证据证明 ProdConfig SET=6 或 HblShell 仍可用，也没有离线正式系统代码可排除新增门禁。
- native USB 与 TCP 使用不同路由帧头，但最终都进入 `camera-test` 命令处理；USB 不是天然绕过 `onTestRx` 的独立路径。
- 已有 native-USB 资料只在 X2D II 1.3.16.2 记录过普通固件版本读取，没有健康的正式 1.4.18.2 地区写入证据。
- 后续研究若继续，只应先验证只读 ProdConfig GET，不能把旧版写入协议直接当作新版使用方案；GET 成功也不等于 SET 必然允许。

因此，1.4.18.2 的唯一推荐路径是刷入 universal 固件。USB/WiFi 内容仅作研究记录，固件候选本身也不能替代真机验收。

## 离线验证结果

- 官方基线哈希与 CIM 全局 Checksum、8 个条目 MD5 检查通过。
- 修改包独立解密回读、全局 Checksum、全部条目 MD5 与两份脚本 `bash -n` 通过。
- 除声明的两份脚本修改和加密载荷暂命名外，其余载荷与官方逐字节一致。
- 两个延后加密载荷与官方 `.sig` 逐字节一致。
- CN 载荷只注入一次，官方脚本其余内容保留。
- 恢复块位于官方 OTA、MCU 和 pending 保存逻辑之前。
- 重复构建逐字节一致；新增 `--rebridge` 后，默认构建仍与普通 bridge 对照包逐字节一致。
- universal 文件名由验证后的 rebridge 文件重命名而来，内容未变，SHA256 不变。

## 刷写与恢复边界

- 单包不开 ADB、不改 WiFi 驱动、不修改正式 OTA、不伪造 PRAK/TBIE 或 SignApk。
- 外层构建号调为 `.96`，与菜单功能版本号不是同一字段。
- 官方不支持从 1.4.18.2 降级；不要回刷旧版官方或修改包。
- 重入桥接可能因第二阶段未接续而停留在桥接系统或触发 A/B 回退；不能接受实验风险就不要刷写。
- 刷回官方固件不保证恢复原地区，JP=8 等原值需要另行写入。

## 复现

```bash
python firmware/tools/extract_cim.py /path/to/X2DII_100C_v1_4_18_2.cim work/x2d2_1.4.18.2
python firmware/tools/repack_cim_region.py /path/to/X2DII_100C_v1_4_18_2.cim work/x2d2_1.4.18.2 X2DII_100C_v1_4_18_2_regionCN_universal.cim 6 --rebridge
python firmware/tools/verify_cim.py X2DII_100C_v1_4_18_2_regionCN_universal.cim
```

## 官方来源

- [官方 1.4.18.2 固件](https://cdn.hasselblad.com/firmware/X2D_II_100C_Firmware/1.4.18.2/X2DII_100C_v1_4_18_2.cim)
- [官方发布说明](https://cdn.hasselblad.com/firmware/X2D_II_100C_Firmware/1.4.18.2/X2D_II_100C_Release_Notes_EN_20261217.pdf)
