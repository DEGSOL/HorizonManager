# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **简体中文** · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** 是一款 Android 应用，用于在自己的 VPS 上安装和管理 [Horizon](https://github.com/Thysrael/Horizon)。它通过 SSH 或已配置的 HTTPS 连接服务器，安装 Horizon 和管理代理，或连接已有代理。用户可配置信息源、AI 服务和处理配置文件，手动或定时采集新闻并阅读摘要。

Horizon 在 VPS 上收集、评分和筛选内容，按需补充信息、去重，并以所选语言生成新闻摘要。

[下载 APK](https://github.com/DEGSOL/HorizonManager/releases/latest) · [全部版本](https://github.com/DEGSOL/HorizonManager/releases)

## 功能

- VPS 管理：SSH 密码或密钥、SHA-256 指纹验证、代理安装和更新。
- RSS、Telegram、Reddit、Hacker News 等信息源及处理配置文件。
- AI 服务商、模型、API 密钥、OpenRouter/UnoRouter 模型目录；账号支持时可登录 ChatGPT。
- 手动或定时任务、信息流、归档、搜索、筛选、收藏和离线阅读。
- 任务日志、诊断、服务商提供的 Token 统计、任务取消、配置回滚和加密备份。

## 工作原理

Hovq 验证 SSH 指纹后，默认通过隧道访问 VPS 的 `127.0.0.1:18777`，无需公开代理端口。代理（FastAPI/SQLite）管理 API、配置、密钥、日志、任务队列和计划，并在独立 worker 中运行 Horizon。Hovq 同步完成的摘要并缓存页面以供离线阅读。也可通过自行配置的反向代理和 TLS 使用 HTTPS。

## 要求和安装

- Android 8.0 或更高版本。
- Ubuntu Server 24.04 LTS 或 Debian 12 VPS，x86_64/ARM64，systemd 和 SSH。
- 可访问系统软件源、GitHub 和 PyPI。安装程序检查至少 432 MiB RAM 和 1.5 GiB 空闲空间，但不保证实际性能。
- 使用 SSH 隧道不需要 Docker 或域名。

1. 从[最新版本](https://github.com/DEGSOL/HorizonManager/releases/latest)安装 APK。
2. 在 Hovq 中添加 VPS 地址、SSH 端口和用户名，选择密码或私钥。
3. 将 SSH SHA-256 指纹与 VPS 服务商控制面板中的值核对，不要接受未知指纹。
4. 确认安装，按需输入 sudo 密码。Hovq 通过 SFTP 传输文件并配置 systemd、Horizon 和依赖项。SSH 必须允许转发至 `127.0.0.1:18777`。也可连接现有代理而不重新安装。
5. 在**设置 → AI 处理**中选择服务商和模型，添加 API 密钥，或在账号支持时登录 ChatGPT，然后测试模型。
6. 在**新闻和信息源**中添加 RSS、Telegram 等来源并选择处理配置文件。
7. 手动启动采集，在日志中查看进度，完成后在信息流中打开摘要。
8. 设置星期或间隔。计划在 VPS 上执行，无需保持应用开启。

## AI、通知和备份

文章文本可设为详细版或一句话版。初始评分最多使用 2,000 个字符，信息补充最多使用 8,000 个字符。只有服务商返回统计时才显示 Token 数量。

在**设置 → 界面 → 通知**启用通知并授予 Android 权限。断线后 Hovq 会重新连接，WorkManager 会执行备用检查。

1.0.1 APK 可覆盖安装在使用相同证书签名的 0.4.5–1.0.0 版本上；更早版本需要全新安装。1.0.0/1.0.1 内置代理 0.1.26。本地备份和 VPS 备份分别加密，VPS 备份不是完整系统镜像。不要公开 18777 端口。

## 构建

需要 JDK 17 或 21、Android SDK 36 和 Build Tools 36.0.0：

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

签名变量：`HM_RELEASE_KEYSTORE`、`HM_RELEASE_KEY_ALIAS`、`HM_RELEASE_STORE_PASSWORD`、`HM_RELEASE_KEY_PASSWORD`。

[架构](../../docs/ARCHITECTURE.md) · [测试](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [验证](../../docs/VERIFICATION.md)
