# ⚡ Romster Flash

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <a href="README.tr.md">🇹🇷 Türkçe</a> &nbsp;|&nbsp; <strong>🇨🇳 简体中文</strong>
</p>

**面向小米（澎湃 OS / MIUI / Xiaomi.eu）的现代化 Windows 10/11 桌面刷机工作台 — 附实验性高通 9008 (EDL) 与联发科 (MTK) 支持。**

> **English / Türkçe / 简体中文** | Windows 10 / 11 (x64) | 内置运行环境（自包含 .NET 10）| 哑光板岩灰界面（深色 / 浅色 + 可选微磨砂质感）

<p align="center">
  <img src="docs/screenshot-catalog.jpg" alt="Romster Flash — 小米 / 澎湃 OS 官方 ROM 目录" width="880" />
</p>

> [!WARNING]
> **持续开发 / Beta 测试阶段 — 使用风险自负：**
> 刷写系统固件、引导程序或基带分区始终存在数据丢失、丢信号或设备变砖风险。**操作前请务必备份重要数据。**
> - **IMEI 改串 / 修复提醒：** 若您的设备曾做过 **IMEI 串号修复** 或自定义 modem/EFS/NVDATA 修改，刷入 ROM、切换 A/B 槽位（含反槽位方案）或刷写基带分区可能覆盖相关数据，导致**无信号 / IMEI 丢失**或报错 **`NV Data is corrupted`**。
> - **EDL 与 MTK 属于实验性功能：** 高通 9008 (EDL) 与联发科 (MTK) 刷机流程**尚未在真机上完成实测**，且绝大多数新款小米机型需要官方**小米授权账号（Auth）**。

---

## 🚀 快速上手

1. 从 **[Releases](../../releases/latest)** 页面下载 **`RomsterFlash_Setup_v1.1.5.exe`** 并通过 `SHA256SUMS.txt` 校验文件完整性。
2. 运行 Windows 安装程序（内置刷机工具位于 `Tools/`；已下载的 ROM 与备份保存在 `文档\Romster Flash`）。
3. 通过 USB 连接小米手机（Fastboot 若出现 `no link` 建议改接主板后置 USB 2.0 接口）；如系统缺少驱动，可在 **USB 驱动** 页面一键安装 WinUSB 驱动。
4. 在 **新手向导**（或 **线刷与 ROM 下载**）中搜索并下载匹配的官方线刷包，确认刷前安全校验（机型代号、防回滚 ARB、BL 锁状态、区域提示）无误后，使用 **`Clean All`（全部清除，不锁 BL）** 开始刷机。

---

## ✨ 为什么选择 Romster Flash？

- **🛡️ 后端与刷前双重安全防护：** 严格校验硬件机型代号（绝不按营销名称模糊匹配）；所有模式下强制拦截明确的**防回滚（ARB）**降级违规（`设备 > ROM`）；代号不匹配/未验证或国行刷国际版时强制拦截 **`Clean All & Lock`（回锁 BL）**，并醒目标注国行（`_cn_`）与国际版 ROM 差异。
- **⚡ 官方 ROM 目录 & Xiaomi.eu 工作台：** 支持检索最新正式版与全机型历史归档，8 线程断点续传下载（支持暂停/继续/取消）、一键复制直链或发送至 **IDM** / 浏览器、MD5 校验、实时进度解压 `.tgz`/`.zip`，并自动识别本地已下载 / 已解压 / 未完成的刷机包。
- **🔧 新手向导 + 智能 USB/救砖诊断 + 触控模式：** 提供隐藏回锁选项的三步新手向导与专家工具箱（单分区队列、官方 TWRP/橙狐自动查找 + ADB Sideload、槽位/高危命令二次确认），配备自动弹出的 USB/缺驱动/软砖诊断条（9 项真实硬件信号）与防误触缩放锁定的 **Windows 触控屏模式**（自动 / 开启 / 关闭）。
- **📡 只读基带诊断、无信号修复与加密关键分区备份：** 严格只读的基带 / IMEI 可见性 / A/B 槽位 / 分区状态诊断；不清数据的智能基带修复；以及面向专家模式的 AES-256-GCM 关键分区加密备份与恢复（仅限 TWRP/橙狐 Recovery ADB 或已 Root ADB，绑定设备指纹校验）。
- **🔒 隐私脱敏日志与内置自检更新：** 复制或导出日志及 `getvar all` 时自动脱敏序列号、IMEI/MEID、Token 与 MAC 地址；内置 Google Platform-Tools 37.0.3；支持通过 `SHA256SUMS.txt` 校验 GitHub 更新，并在设置页实时展示当前运行程序的 SHA-256 与 VirusTotal 验证入口。

👉 详细功能文档请参阅 **[docs/FEATURES.md](docs/FEATURES.md)**；刷机中断恢复、EDL/MTK 授权限制与故障排查请参阅 **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**。

---

## 📱 已实测设备兼容表

以下仅列出**已在实际真机上亲测验证**的机型与功能：

| 机型 | 代号 / 区域 | 已验证功能 | 备注 |
| :--- | :--- | :--- | :--- |
| **Xiaomi 17** | `pudding`（国行） | 官方 ROM 下载、Fastboot 线刷 | 真机验证通过 |
| **Xiaomi 11T Pro** | `vili` | 官方 ROM 下载、Fastboot 线刷 | 真机验证通过 |
| **Redmi Note 17 Pro** | 国行 | 基带刷写（手动选择镜像） | 从线刷包手动提取/选择基带镜像刷入成功；自动解包未能匹配该机目录结构 |
| **高通 9008 (EDL)** | — | **尚未真机实测** | 实验性功能；绝大多数新款小米机型需要官方小米授权账号 |
| **联发科 (MTK)** | — | **尚未真机实测** | 实验性功能；多数新款小米联发科机型需要授权账号或有效 `.auth` |

---

## ⚠️ 校验、限制与 SmartScreen 说明

### SHA-256 与 VirusTotal
- 从 **[Releases](../../releases/latest)** 下载 **`RomsterFlash_Setup_v1.1.5.exe`** 后，可使用 PowerShell 对照 **`SHA256SUMS.txt`** 校验：
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.1.5.exe -Algorithm SHA256
  ```
- **VirusTotal（`2026-12-18`，0/63 零报毒）：** [查看公开扫描报告（`c37bb347...0d797da9`）](https://www.virustotal.com/gui/file/c37bb3470018ed1ffea5b4cd7a57facb21061337c0563a1ab60419530d797da9)
- **Windows SmartScreen：** 本软件为独立免费工具，暂无商业 EV 代码签名证书，Windows 首次运行时可能提示“Windows 已保护你的电脑”。核对 SHA-256 一致后，点击 **更多信息 → 仍要运行** 即可。

### 重要边界说明（不保证事项）
- **MD5：** 仅用于排查下载文件是否损坏，不提供镜像服务器的加密身份背书。
- **SHA-256（`SHA256SUMS.txt`）：** 用于确认安装包与当前发布版本一致，不等同于商业 EV 数字签名。
- **防回滚（ARB）拦截：** 当 `设备 anti > ROM anti` 时强制阻止刷入、无法读取时弹窗确认，但无法克服被修改后上报错误 `getvar anti` 值的非官方 Bootloader。

---

## 📦 系统要求

- Windows 10 或 Windows 11（64 位）
- **Microsoft Edge WebView2 Runtime**（Windows 11 及已更新的 Windows 10 默认预装）
- 无需额外安装 `.NET`（已内置自包含 `.NET 10`）

---

## 📄 许可与第三方组件

- **Romster Flash：** **闭源免费软件 — 保留所有权利（Closed-Source Freeware — All Rights Reserved）。** 编译版 Windows 安装包通过 GitHub Releases 免费分发，源代码未以开源协议公开发布。
- **合规声明：** 仅限合法的刷机、诊断与备份用途。**不包含**任何 IMEI/MEID 写入修改、FRP/小米账号锁绕过或未授权 EDL/MTK 验证绕过功能。
- **商标声明：** Xiaomi、Redmi、POCO、HyperOS（澎湃 OS）与 MIUI 均为小米集团注册商标。Romster Flash 为独立社区工具，与小米公司无官方隶属关系。
