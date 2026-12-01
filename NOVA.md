# LSP Nova 定制清单

基准源码：`LSPosed/LSPosed` @ `df74d83eb03a`（master，2024-01-07，v1.9.2 之后无提交）。

| 文件 | 改动 |
| :-- | :-- |
| `app/src/main/res/values/strings_untranslatable.xml` | `app_name` → `LSP Nova` |
| `app/src/main/res/values/colors.xml` | 启动图标底色 `#F48FB1` → `#7C6CFF` |
| `app/src/main/res/values/strings.xml`、`values-zh-rCN/strings.xml` | 新增 9 条新手向导文案（中英一致） |
| `app/src/main/res/layout/fragment_home.xml` | 首页末尾新增「新手向导」MaterialCardView + 4 个按钮 |
| `app/src/main/java/org/lsposed/manager/ui/fragment/HomeFragment.java` | 绑定 4 个按钮；新增 4 步引导弹窗、一键复制诊断 |
| `.github/workflows/nova.yml` | 新增云端构建：产出 APK + zygisk zip 并发布 Releases |
| `README.md` / `RELEASE_NOTES.md` | 中文新手向文档与下载直链 |

**未改动**：`core/` `daemon/` `magisk-loader/` `dex2oat/` `hiddenapi/` `services/`（框架与注入链路）、
`settings.gradle.kts` 的 `rootProject.name`、模块 id、包名 `org.lsposed.manager`、AIDL 接口。

构建环境（与官方 core.yml 对齐）：Gradle 8.5、AGP 8.2.1、JDK 17、compileSdk 34、
build-tools 34.0.0、NDK 26.1.10909125、CMake 3.22.1、libxposed API 100。

## 构建要点

官方 `core.yml` 默认从 `libxposed/api`、`libxposed/service` 的 master 构建依赖，但这两个仓库的 master 现已升至 API 102，而 LSPosed 1.9.2 需要 `interface:100`。tag `100` 与 master 都是后来重构过的 102 风格，因此 `nova.yml` 把两个依赖仓库锁到
2023-10-09 的历史提交（`libxposed/api@a42f85d`、`libxposed/service@4351a73`），
这才是 LSPosed 1.9.2 core 代码实际编译所依据的 API 100 快照。
