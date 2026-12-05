# Monica Plus 移除 — 1.0.334（未发布）

2026-12-05。普通版与 F-Droid 共用的界面、资源与门控改动。

## 改动范围

- 删除 Monica Plus 概览页、打赏付款页、Plus 卡片与功能列表（`MonicaPlusScreen`、`PaymentScreen`、`MonicaPlusCard`、`PlusFeatureCard`、`PlusSupportContent`、`data/PlusFeature`），以及 `Screen.MonicaPlus`、`Screen.Payment` 路由和 `MainActivity` 中的对应目的地。
- 删除入口：设置页顶部卡片、扩展页顶部卡片、快速设置中的「Monica Plus」步骤、设置搜索项 `Setting.MONICA_PLUS_TITLE`。
- 删除 `AppSettings.isPlusActivated`、`SettingsManager` 中的 `is_plus_activated` 键与 `updatePlusActivated`、`SettingsViewModel.updatePlusActivated`。旧偏好键保留在磁盘上但不再读取，不影响其他设置。
- 原本由 Plus 控制的界面恢复为对所有人可用：附件单条数量上限（`AttachmentQuotaPolicy` 及 `AttachmentError.QuotaExceeded` 整体删除）、同步与备份页的 Bitwarden 入口及其「Plus」徽章和提示卡、验证器震动与「复制下一个验证码」开关、配色中的 Monet 与 Catppuccin 分组、Steam 迷你资料背景。
- 移除 `PLUS_ONLY_COLOR_SCHEMES` 与 `effectiveColorSchemeForPlusAccess`，配色直接使用已保存值；已激活 Plus 的用户保存的配色不再被重置回默认。
- 资源：删除 `strings_plus_support.xml`、`plus_payment_confirmation.xml`（22 个语言目录）以及各 `values*/strings.xml` 中的 Plus/付款条目，清理 `lint-baseline.xml` 中已失效的条目，裁剪多语言 contract JSON，删除已无引用的 `support_author_qr_free.webp`。

## 保留项

- 「支持作者」页（`SupportAuthorScreen`）与其打赏链接、二维码不在本次范围，行为未变。
- Bitwarden 附件相关的 `bitwardenPremium`、KeePass 软上限 `kdbxSoftLimitAccepted` 与附件大小校验保持不变。
- 附件、同步和配色数据不做迁移或删除；旧安装升级后原文件、附件和云端修订保持原样。

## 验证状态

本机（aarch64，仅 JDK 21）无法完成 Gradle 构建：`:kotpass` 要求 JDK 17 工具链，`build-tools/36.0.0` 的 `aidl` 为 x86-64 二进制。因此本轮只做了静态检查：

- 全仓库检索确认无 `isPlusActivated`、`MonicaPlus*`、`AttachmentQuotaPolicy`、`QuotaExceeded`、`plusOnly`、`Screen.Payment` 残留引用（历史断言字符串除外）。
- 所有 `values*` XML 通过解析校验，被删资源名在 25 个语言目录中均已不存在；括号/花括号平衡相对于 HEAD 无变化。
- 未执行：`:app:assembleDebug`、`:app:testDebugUnitTest`、`:app:assembleDebugAndroidTest`、设备测试，均待 GitHub 工作流完成。
- 未验证：升级安装后附件数量上限放开、Bitwarden 同步入口可达、验证器开关与配色分组在真实设备上的显示，以及多语言 contract 测试（阈值已随条目数下调）。
