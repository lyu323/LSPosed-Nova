## 🩺 刷了 zip 还是「未激活」——先看这里

这是本仓库最高频的问题，**不是 zip 坏了，也不是没刷成功**。

### 现象

- Root 管理器里 `Vector` 模块已启用 ✔️
- 官方 `LSPosed 2.2.2 (7954)` 也已激活 ✔️
- 但 Pro / 经典版管理器首页显示「未激活」，系统状态页里
  「SELinux 策略 未加载」「系统框架 未注入」，唯独「Dex 优化器包装 支持」

### 根因（源码级）

1. `FileSystem.kt` 把 daemon 数据目录写死为 **`/data/adb/lspd`**：
   `modules_config.db`、`.cli_sock`、`lock`、`manager.apk` 全在这里。
   Vector 和 LSPosed 用的是**同一个目录**。
2. 两个 Zygisk 框架都要往 system_server 注册 `ILSPManagerService`，
   只有一个能成功。谁先激活谁占住，另一个的 daemon 起不来。
3. 原版 `customize.sh` 只检查固定目录 `/data/adb/modules/zygisk_lsposed`。
   闭源 LSPosed 2.2.x 换了模块 id，逃过了这个检查 → 两个框架都启用 →
   Vector daemon 没起来 → 管理器 binder 连不上 → 「未激活」。
4. 「Dex 优化器包装 支持」是**本地文件检查**，那个 wrapper 恰好是已激活的
   官方 LSPosed 注入的，所以看起来「部分正常」，特别容易误判。

### 立刻修好（不用重刷，3 步）

1. KernelSU / Magisk → 模块 → 找到官方 **`LSPosed 2.2.2 (7954)`** → **关闭开关（禁用）**
2. 保持 **`Vector v3.0.1`** 和 **`Zygisk Next`** 启用
3. **重启手机**（必须）→ 打开 Pro 管理器 → 显示「已激活」

> 此时官方原版管理器会变成「未激活」，这是正常的：框架归谁，谁的管理器才亮。

### 防止复发（v2.1.1 已修）

`LSP-Nova-Pro-Framework.zip` 的 `customize.sh` 改为扫描所有模块的 `module.prop`，
按 id 和名称禁用**每一种** LSPosed 框架（Zygisk / Riru / 闭源 2.2.x），
但**不会误伤 Zygisk Next**（它是 Zygisk 实现，必须保留）。
只创建 `disable` 标记、不删数据，随时能切回来。刷完会打印被禁用的模块列表并提醒重启。

### 想两个都用？

两个 **App** 能共存，但两个**框架**不能同时激活。按系统版本二选一：

| 系统 | 启用哪个框架 | 亮哪个管理器 |
| :-- | :-- | :-- |
| 8.1 ~ 14 | 经典版 `zygisk_lsposed` | 经典版 / 官方原版 |
| 15 / 16 / 17 | Pro `zygisk_vector` | Pro 版（`com.lyu323.lightclean.manager`） |

切换时：禁用 A、启用 B、重启。不用卸载任何东西。
