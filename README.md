# LSP Nova · 官方 LSPosed 源码定制管理器

> 基于你指定的 **https://github.com/LSPosed/LSPosed.git** 官方仓库源码（master `df74d83eb03a`，
> 对应 v1.9.2 / 2024-01-07 最后一次提交）制作的完整管理器，**不是演示壳**。
> 保留官方全部模块管理能力，新增新手向界面与实用功能，GPL-3.0。

## 📦 下载（只下这两个）

| 文件 | 直链 | 用途 |
| :-- | :-- | :-- |
| 管理器 APK | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Manager.apk** | 手机安装，管模块 |
| 激活模块 zip | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Framework.zip** | Root 管理器里刷入，框架才激活 |

Release 页：https://github.com/lyu323/LSPosed-Nova/releases/latest

## ✅ 完整功能（官方原样保留）

| 功能 | 说明 |
| :-- | :-- |
| 模块管理 | 列出已装模块、启用 / 停用、查看版本与更新 |
| 作用域 | 逐模块勾选「对哪些 App 生效」，支持搜索、批量选、推荐作用域 |
| 框架状态 | 已激活 / 未安装 / 部分激活，逐项检查 SELinux、系统框架注入、dex2oat |
| 日志 | 详细日志、 verbose 开关、日志导出与分享、清空 |
| 模块仓库 | 在线仓库浏览、Release 说明、模块下载安装、更新提醒 |
| 框架安装/更新 | 从管理器内下载并刷入框架、Flash 对话框、更新检查 |
| 设置 | 主题色（19 色预设）、深浅色 / 纯黑、语言、寄生管理器、快捷方式、备份恢复 |
| 其他 | 拨号盘暗码入口、通知栏入口、崩溃上报、多用户支持 |

源码目录：`app/`（管理器，Java + ViewBinding + Material 3）、`core/` `daemon/` `magisk-loader/` `dex2oat/` `hiddenapi/` `services/`（框架本体）。

## ✨ 这次新增 / 优化

- **首页「LSP Nova · 新手向导」卡片**：品牌描边圆角卡，中文一句话讲清流程
- **4 个快捷按钮**：新手 4 步（弹窗逐条白话说明）、复制诊断信息、打开模块仓库、检查更新
- **一键诊断**：复制 Android 版本、机型、框架连接状态、源码来源，方便求助
- **应用名 / 品牌色**：`LSPosed` → `LSP Nova`，启动图标底色改为紫 `#7C6CFF`
- **中文新手 README**，把「刷 zip → 重启 → 装模块 → 选作用域」写成大字步骤
- 框架核心、注入链路、模块 id、包名 `org.lsposed.manager` **一行未动**，兼容官方模块

## 🚀 新手 4 步

1. **准备 Root**：Magisk v24+ 并开启 Zygisk（或 KernelSU / APatch 配 Zygisk 模块）
2. **刷框架**：下载 `LSP-Nova-Framework.zip` → Root 管理器 → 模块 → 从本地安装 → 选中 → **重启**
3. **装管理器**：安装 `LSP-Nova-Manager.apk`，打开首页显示「已激活」即可
4. **启用模块**：模块页打开开关 → 进入模块 → 选「作用域」→ 勾选目标 App

⚠️ 只装 APK 不刷 zip 会显示「未激活」，这是正常的——zip 才是框架本体。

## ⚠️ 版本边界（务必看）

- 官方仓库自 **2024-01-07 起无新提交**，v1.9.2 是最后一版，官方声明支持 **Android 8.1 ~ 14**
- 因此本定制版同样只覆盖到 Android 14；Android 15/16/17 请用活跃续作 JingMatrix/Vector
- 官方 issues 仅接受英语标题；本项目为个人定制，与原项目无关联
- 管理器使用 debug 签名（fork 无官方签名密钥），zip 内 `manager.apk` 与单独 APK **同一签名**，可配套使用；不要与官方原版管理器混装

## 🔧 自己构建

Actions 页手动运行 `Nova Build (APK + Framework Zip)` 即可，会自动编译并把两个产物发到 Releases。

本地（需 JDK 17 / Android SDK 34 / NDK 26.1.10909125 / CMake 3.22.1）：

```bash
git clone --recurse-submodules https://github.com/lyu323/LSPosed-Nova.git
./gradlew :app:assembleRelease zipAll
```

## 📄 改动清单与协议

见 [NOVA.md](NOVA.md)。协议 GPL-3.0，保留官方 LICENSE 与全部版权声明。
