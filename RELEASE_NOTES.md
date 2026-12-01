## LSP Nova · 官方源码定制版

基于 https://github.com/LSPosed/LSPosed.git 官方仓库 master `df74d83eb03a`（v1.9.2）完整源码。
保留全部模块管理功能，新增首页新手向导卡片、4 步引导弹窗、一键复制诊断、模块仓库与更新入口，
应用名改为 LSP Nova，图标换品牌紫。框架核心未改动。

### 直接下载

- 管理器 APK：https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Manager.apk
- 激活模块 zip：https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Framework.zip

### 4 步上手

1. Magisk v24+ 开启 Zygisk
2. Root 管理器 → 模块 → 从本地安装 → 选 `LSP-Nova-Framework.zip` → 重启
3. 安装 `LSP-Nova-Manager.apk`，首页显示「已激活」
4. 模块页启用模块 → 选作用域 → 勾选目标 App

### 注意

官方源码停更于 2024-01-07，支持 Android 8.1~14。管理器为 debug 签名，
请勿与官方原版管理器混装。只装 APK 不刷 zip 会显示未激活。GPL-3.0。
