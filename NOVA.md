# LSP Nova 定制清单（v2.1.0）

基准源码：`LSPosed/LSPosed` @ `df74d83eb03a`（master，2024-01-07，v1.9.2 之后无提交）。

| 文件 | 改动 |
| :-- | :-- |
| `build.gradle.kts` | `defaultManagerPackageName` → `com.lyu323.lspnova.manager`；`verCode` 固定 17000；`verName` → 2.1.0 |
| `app/build.gradle.kts` | `applicationId` 跟随新包名；`minSdk` 保持 27；`namespace` 固定 `org.lsposed.manager` |
| `app/src/main/res/values/strings*`、`values-zh-rCN/strings.xml` | 新增新手向导 + 环境体检 + 双版本 + 帮助中心文案（中英分开） |
| `app/src/main/res/layout/fragment_home.xml` | 首页新增 3 张卡：新手向导、环境体检、双版本说明，共 6 个快捷按钮 |
| `app/src/main/java/.../HomeFragment.java` | 绑定 6 按钮；新增 4 步引导弹窗、环境体检填充、帮助中心弹窗、增强诊断复制 |
| `app/src/main/res/values/colors.xml` | 启动图标底色 → 品牌紫 `#7C6CFF` |
| `app/src/main/res/values/strings_untranslatable.xml` | `app_name` → `LSP Nova` |
| `.github/workflows/nova.yml` | 完整云端构建，产出 4 个产物并发布 Release |
| `.github/workflows/core.yml`、`crowdin.yml` | 改为仅手动触发，避免自动跑失败 |
| `README.md` / `RELEASE_NOTES.md` | 中文新手向文档与四个下载直链 |

**未改动**：`core/` `daemon/` `magisk-loader/` `dex2oat/` `hiddenapi/` `services/`（框架与注入链路）、
`settings.gradle.kts` 的 `rootProject.name`、AIDL 接口、模块 id `zygisk_lsposed`。

### 为什么 namespace 不能跟着包名改

app 的 Java 源码、R 类、BuildConfig、ViewBinding 全部生成在 `org.lsposed.manager` 下。
把 `namespace` 固定回原值，只让 `applicationId`（最终 APK 包名）变新，就能在**不改 219 个 Java 文件一行 import**
的前提下实现包名隔离。`magisk-loader` 的 `DEFAULT_MANAGER_PACKAGE_NAME` 仍从 root extra 读取，
会自动指向新包名，框架能正确识别并启动这个管理器。

### 构建依赖锁定

官方 `core.yml` 默认从 `libxposed/api`、`libxposed/service` 的 master 构建依赖，但这两个仓库的
master 与 tag `100` 都是后来重构过的 102 风格（`XposedInterface` 泛型数量不同）。
`nova.yml` 把两个依赖仓库锁到 2023-10-09 的历史提交
（`libxposed/api@a42f85d`、`libxposed/service@4351a73`），这才是 LSPosed 1.9.2 core 代码
实际编译所依据的 API 100 快照。

### 版本边界

官方源码停更于 2024-01-07，框架支持 Android 8.1~14。minSdk 保持 27：app 依赖
`:services:manager-service`（minSdk 27），源码使用 `java.nio.file`（API 26+），降到 24 会
装得上但打开即崩，因此不做假适配。Android 15/16/17 由 Pro 线（JingMatrix/Vector）覆盖。
