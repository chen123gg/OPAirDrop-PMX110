# OPAirDrop PMX110

**作者 / 维护：搞机小白尘**

让 OPPO Find X10 Pro Max（PMX110 / MT6995 / ColorOS 17 / Android 17）通过 OPPO 原生互传界面，与附近开启隔空投送（所有人）的 iPhone、iPad、Mac 互传文件。

> 当前版本：**v0.3.5-alpha**　·　KSU 模块名 / LSPosed 模块显示名：**OPAirDrop PMX110**　·　作者：**搞机小白尘**

## 下载（GitHub Releases）

发布页：https://github.com/chen123gg/OPAirDrop-PMX110/releases/tag/v0.3.5-alpha

| 文件 | 说明 |
|---|---|
| [`OPAirDrop-PMX110-v0.3.5-alpha.zip`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/OPAirDrop-PMX110-v0.3.5-alpha.zip) | KernelSU / Hybrid Mount 主模块（含全部运行文件与伴随 LSPosed APK） |
| [`OPAirDrop-PMX110-v0.3.5-alpha.zip.sha256`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/OPAirDrop-PMX110-v0.3.5-alpha.zip.sha256) | 主模块 SHA-256 |
| [`OPAirDrop-PMX110.apk`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/OPAirDrop-PMX110.apk) | 单一 LSPosed 模块：隔空互传桥接 + OPPO 互传文案 Hook |
| [`Hybrid-Mount-6.2.6-2168.zip`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/Hybrid-Mount-6.2.6-2168.zip) | **必需前置**：Hybrid Mount 6.2.6 元模块安装包（上游原版，GPL-3.0-only，Hybrid Mount Developers） |
| [`Hybrid-Mount-6.2.6-2168.zip.sha256`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/Hybrid-Mount-6.2.6-2168.zip.sha256) | Hybrid Mount 安装包 SHA-256 |
| [`OPAirDrop-PMX110-v0.3.5-source.zip`](https://github.com/chen123gg/OPAirDrop-PMX110/releases/download/v0.3.5-alpha/OPAirDrop-PMX110-v0.3.5-source.zip) | 本项目脚本、文案 Hook 源码、品牌化打包脚本与文档快照 |

主模块 ZIP SHA-256：`8f746ba7f523387a2bb60031acba91e135d1e56383f2092753d07c4b2ce22533`


## 运行环境预检（v0.3.5 新增）

模块的 MoseyApp/FFI 必须由 Hybrid Mount 的 overlay 真正暴露。`v0.3.5-alpha` 会在启动原生服务前检查 `/system_ext/lib64/libmosey_daemon_ffi.so`（2,668,112 字节）与 `/system_ext/priv-app/MoseyApp/MoseyApp.apk`（5,143,339 字节）。若挂载缺失或版本不符，会保持桥接属性关闭、停止 Mosey 并写入 `/data/adb/opairshare_pmx110/env_error.txt`，不会再出现 `ajg is not an interface` 反复弹窗或 `mosey_server` 崩溃循环；按排查说明修好 Hybrid Mount 后重启即可恢复。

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

## 安装步骤（必须先装 Hybrid Mount）

> **不能跳过 Hybrid Mount。** 国行 PMX110 本身没有完整 Mosey 系统组件；只安装 OPAirDrop 会出现 `ajg is not an interface` 或 AirDrop 不启动。v0.3.5 检测到未挂载会自动安全休眠并写 `env_error.txt`。

### 第一步：安装并配置 Hybrid Mount 6.2.6

1. 在 KernelSU 管理器中安装本 Release 附带的 **`Hybrid-Mount-6.2.6-2168.zip`**（原版上游包，`id=hybrid_mount`，GPL-3.0-only，作者 Hybrid Mount Developers；上游项目 https://github.com/Hybrid-Mount/meta-hybrid_mount ）。不要解压，直接作为 KernelSU 元模块刷入。
2. 编辑 `/data/adb/hybrid-mount/config.toml`，至少确认：

```toml
moduledir = "/data/adb/modules"
overlay_mode = "ext4"
disable_umount = true
default_mode = "overlay"

[rules.opairshare_pmx110]
default_mode = "overlay"
```

   若 `[rules]` 段已存在，把 `[rules.opairshare_pmx110]` 放在该段下面，不要重复写 `[rules]`。
3. 在 root 终端执行以下命令并重启（让 KernelSU overlay 对应用命名空间可见）：

```sh
su -c '/data/adb/ksud feature set kernel_umount 0; /data/adb/ksud feature save'
su -c '/data/adb/ksu/bin/znctl enforce-denylist disabled'
```

4. 重启后先验证挂载；两条命令都应存在并输出相近大小：

```sh
su -c 'ls -l /system_ext/lib64/libmosey_daemon_ffi.so /system_ext/priv-app/MoseyApp/MoseyApp.apk'
su -c 'dumpsys package com.google.android.mosey | grep -E "versionName|versionCode|codePath"'
```

   正常值：FFI `2668112` 字节；MoseyApp APK `5143339` 字节；版本 `1.0.927074190 / 27391`；codePath 为 `/system_ext/priv-app/MoseyApp/MoseyApp.apk`。

### 第二步：安装 OPAirDrop PMX110

1. 用 KernelSU 安装 `OPAirDrop-PMX110-v0.3.5-alpha.zip`，按提示重启。
2. 安装并启用同一 ZIP 内 `companion/OPAirDrop-PMX110.apk`（LSPosed 中显示为“OPAirDrop PMX110”），作用域勾选 `com.coloros.oshare` 与 `com.google.android.mosey`。该 APK 由本项目自行签名；若之前装过不同签名版本需先卸载旧版再装。
3. 打开 OPPO 互传，接收范围选“所有人（10 分钟）”；在 iPhone / iPad / Mac 的隔空投送面板中选择 `OPPOFindX10ProMax`。

### 安装后仍报错的排查

- 查看 `/data/adb/opairshare_pmx110/env_error.txt` 与 `watchdog.log`。若出现 `BLOCKED preflight`，说明 Hybrid Mount 没把上述两个文件暴露出来，按第一步重新配置后重启；v0.3.5 不会在缺少挂载时反复启动崩溃进程。
- 若日志 `sharing controller captured:` 后面不是 `bpo@…` 而是其他类名（例如 `car@…`），说明系统仍在运行另一版 MoseyApp；检查是否安装了其它会覆盖 MoseyApp 的模块并移除冲突。
- 上游 Hybrid Mount 安装包的 SHA-256：`c2c91d098bf8f502ba9429b41dbb8b93e1e3685452d78fda204f837e2b2a7172`。

> 完整实现、目录、脚本、调试记录与风险说明见源码压缩包中的 `README.md` 与 `docs/`。

## 已验证 / 未覆盖

- 已验证：原生 OPPO 互传界面显示新版文案；单 LSPosed 模块同时加载桥接与文案入口；按“所有人 / 仅限联系人 / 接收关闭”自动启停；重启后按当前模式恢复；AirDrop 广播、`NATIVE_LEASE start accepted`、发现到 iPhone 目标（`Reporting target found`）。
- 合并迁移前已由作者实测 iPhone ↔ PMX110 双向传输成功。最终版新增了模式启停与品牌化，仍建议在“所有人（10 分钟）”下用真实设备复测双向文件收发；iPad、Mac 仅已支持目标类型与文案，未逐台实测。

## 署名与许可

- 本项目新增的移植、OPPO 互传文案 Hook、功耗控制、品牌化与文档：**搞机小白尘**。
- 隔空投送桥接基础来自 PME110 开源项目及其上游 OPAirDrop（GPL-3.0），版权归原作者；详见源码包 `LICENSE`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`。
- 包内含的 OPPO / Google / MediaTek 等原厂组件仅用于研究、互操作与自用移植，其权利归原权利人，不在本项目 GPL 授权范围内，请勿商用再分发。