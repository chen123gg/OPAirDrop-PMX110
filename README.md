# OPAirDrop PMX110

**作者 / 维护：搞机小白尘**

让 OPPO Find X10 Pro Max（PMX110 / MT6995 / ColorOS 17 / Android 17）通过 OPPO 原生互传界面，与附近开启隔空投送（所有人）的 iPhone、iPad、Mac 互传文件。

> 当前版本：**v0.3.4-alpha**　·　KSU 模块名 / LSPosed 模块显示名：**OPAirDrop PMX110**　·　作者：**搞机小白尘**

## 下载（GitHub Releases）

发布页：https://github.com/chen123gg/OPAirDrop-PMX110/releases/tag/v0.3.4-alpha

| 文件 | 说明 |
|---|---|
| [`OPAirDrop-PMX110-v0.3.4-alpha.zip`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.4-alpha/OPAirDrop-PMX110-v0.3.4-alpha.zip) | KernelSU / Hybrid Mount 主模块（含全部运行文件与伴随 LSPosed APK） |
| [`OPAirDrop-PMX110-v0.3.4-alpha.zip.sha256`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.4-alpha/OPAirDrop-PMX110-v0.3.4-alpha.zip.sha256) | 主模块 SHA-256 |
| [`OPAirDrop-PMX110.apk`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.4-alpha/OPAirDrop-PMX110.apk) | 单一 LSPosed 模块：隔空互传桥接 + OPPO 互传文案 Hook |
| [`OPAirDrop-PMX110-v0.3.4-source.zip`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.4-alpha/OPAirDrop-PMX110-v0.3.4-source.zip) | 本项目脚本、文案 Hook 源码、品牌化打包脚本与文档快照 |

主模块 ZIP SHA-256：`9d47bf0fd3fb79aff00366a637a12304f6c10ef32d414736755e782ec4d26019`

## 功能

- OPPO 互传 / 隔空投送原生界面与原生体验，不修改或重签系统 OShare APK。
- 单 LSPosed 模块同时完成 AirDrop 事件桥接与文案增强，不再单独安装第二个文案模块。
- 文案显示为：`与附近开启互传的 OPPO、一加、realme、小米、vivo，以及开启隔空投送（所有人）的 iPhone、iPad、Mac 快速传输文件。了解详情`。
- 按 OPPO 互传接收范围自动启停：

| OPPO 互传接收模式 | 内部值 `oshare_state` | AirDrop 原生栈 |
|---|---:|---|
| 所有人（10 分钟） | `1` | 启动广播、发现与接收 |
| 仅限联系人 | `2` | 休眠（Mosey 无 Apple 账号身份，无法校验 Apple 联系人；仅保留 OPPO 原生安卓互传） |
| 接收关闭 | `0` | 休眠并释放原生无线会话 |

- 休眠时停止 MoseyApp 与 `mosey_server`，消失 `mosey0` / `wondertap0`，让 Wi‑Fi 恢复；只有“所有人”模式才保持 AirDrop 活跃。
- 原作者自用验证设备：OPPO Find X10 Pro Max（PMX110），KernelSU + Zygisk Next + LSPosed + Hybrid Mount。

## 使用须知（协议限制）

- **iPhone / iPad / Mac 端请选择“隔空投送 → 所有人（10 分钟）”**。苹果的“仅限联系人”只认可 Apple 账号体系内的身份，Android 无法通过 Apple 联系人认证；即使在 iPhone 通讯录里存了 OPPO 号码也不会出现。
- OPPO 端“仅限联系人”不启用 Apple AirDrop，因此此模式下 iPhone 不会发现 OPPO，也不应向 OPPO 发送。
- OPPO 端“所有人（10 分钟）”倒计时结束自动转“仅限联系人”后，模块会自动让 AirDrop 休眠；再次需要时重新点“所有人”。
- 本项目为个人研究与自用移植，非 OPPO、一加、Google、Apple 或上游作者的官方产品。

## 安装概要

1. 前置：已 root 的 PMX110（KernelSU 3.3.x）、Zygisk Next、LSPosed、Hybrid Mount（overlay，`disable_umount=true`）。
2. 用 KernelSU 安装 `OPAirDrop-PMX110-v0.3.4-alpha.zip`，按提示重启。
3. 安装并启用同一 ZIP 内 `companion/OPAirDrop-PMX110.apk`（LSPosed 中显示为“OPAirDrop PMX110”），作用域 `com.coloros.oshare` 与 `com.google.android.mosey`。该 APK 已由本项目私钥签名；若之前装过其他签名版本，需先卸载旧签名版本再装。
4. 打开 OPPO 互传，接收范围选“所有人（10 分钟）”，在 iPhone 的隔空投送面板中选择 `OPPOFindX10ProMax` 即可。

> 完整实现、目录、脚本、调试记录与风险说明见源码压缩包中的 `README.md` 与 `docs/`。

## 已验证 / 未覆盖

- 已验证：原生 OPPO 互传界面显示新版文案；单 LSPosed 模块同时加载桥接与文案入口；按“所有人 / 仅限联系人 / 接收关闭”自动启停；重启后按当前模式恢复；AirDrop 广播、`NATIVE_LEASE start accepted`、发现到 iPhone 目标（`Reporting target found`）。
- 合并迁移前已由作者实测 iPhone ↔ PMX110 双向传输成功。最终版新增了模式启停与品牌化，仍建议在“所有人（10 分钟）”下用真实设备复测双向文件收发；iPad、Mac 仅已支持目标类型与文案，未逐台实测。

## 署名与许可

- 本项目新增的移植、OPPO 互传文案 Hook、功耗控制、品牌化与文档：**搞机小白尘**。
- 隔空投送桥接基础来自 PME110 开源项目及其上游 OPAirDrop（GPL-3.0），版权归原作者；详见源码包 `LICENSE`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`。
- 包内含的 OPPO / Google / MediaTek 等原厂组件仅用于研究、互操作与自用移植，其权利归原权利人，不在本项目 GPL 授权范围内，请勿商用再分发。