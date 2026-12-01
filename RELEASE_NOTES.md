## LSP Nova v2.1.0 · 双版本共存版

基于官方 https://github.com/LSPosed/LSPosed.git 源码 master `df74d83eb03a`（v1.9.2）完整编译。
框架核心未改动，保留全部模块管理功能。

### 本次修复

「已安装更高版本，无法安装」→ 包名换成全新的 `com.lyu323.lspnova.manager`，
versionCode 固定 17000，versionName 2.1.0。系统视为独立新应用，可与官方原版、旧版 LSP Nova、
Pro 版同时安装，互不覆盖。

### 新增

首页环境体检卡（系统 / ABI / 框架状态 / 版本线建议）、帮助中心 FAQ、双版本说明卡、
一键诊断增强（含包名、versionCode、API、ABI）、6 个快捷按钮、品牌紫主题。

### 四个产物

| 文件 | 适用 |
| :-- | :-- |
| `LSP-Nova-Manager.apk` | 经典版管理器，Android 8.1~14 |
| `LSP-Nova-Framework.zip` | 经典版框架，模块 id `zygisk_lsposed` |
| `LSP-Nova-Pro-Manager.apk` | Pro 管理器，Android 8.1~17 |
| `LSP-Nova-Pro-Framework.zip` | Pro 框架，模块 id `zygisk_vector` |

直链前缀：https://github.com/lyu323/LSPosed-Nova/releases/latest/download/

### 互不干扰

三个包名不同，数据目录与桌面图标独立，原来的管理器不用卸载。两个框架模块 id 不同，
可分别刷入启用，两个管理器各连各的 daemon、都能显示已激活。
⚠️ 同时启用会双注入 zygote，建议按系统版本只启用匹配的那一个，另一个禁用后重启。

### 4 步上手

1. Magisk v24+ 开 Zygisk
2. Root 管理器 → 模块 → 从本地安装 → 选对应系统版本的框架 zip → 重启
3. 装对应 APK，首页环境体检显示「已连接」
4. 模块页启用模块 → 选作用域 → 勾目标 App

### 注意

官方源码停更于 2024-01-07，经典版框架最高 Android 14；最低 Android 8.1（依赖 minSdk 27 服务库与 java.nio.file，
不做「装得上但一开就崩」的假适配）；Android 7 请用 EdXposed / Riru 老方案，15/16/17 请用 Pro 版。管理器为 debug 签名，两个 zip 内的 manager.apk 与对应 APK 签名一致。
GPL-3.0，与 LSPosed 官方无关联。
