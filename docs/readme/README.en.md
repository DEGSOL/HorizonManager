# Hovq 1.0.1

[Русский](../../README.md) · **English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** is an Android client for installing and managing [Horizon](https://github.com/Thysrael/Horizon) on your own VPS. It connects over SSH or configured HTTPS, installs Horizon and its management agent, or connects to an existing agent. Configure sources, AI providers and processing profiles, run collection manually or on a schedule, read digests, and maintain the server.

Horizon runs on the VPS: it collects content, scores and filters items, enriches them when configured, removes duplicates, and creates digests in the selected language. Hovq is the mobile control panel and reader.

[Download APK](https://github.com/DEGSOL/HorizonManager/releases/latest) · [All releases](https://github.com/DEGSOL/HorizonManager/releases)

## Features

- VPS management: SSH password or key, SHA-256 host fingerprint verification, agent installation, connection and updates.
- Sources including RSS, Telegram, Reddit and Hacker News; processing profiles and collection rules.
- AI provider, model and API-key settings; OpenRouter and UnoRouter catalogs; ChatGPT subscription sign-in when available to the account.
- Manual or scheduled digests, feed, archive, search, filters, favorites and offline reading.
- Job journal, source diagnostics, cancellation, configuration rollback and encrypted backups.
- Article text formatting and token usage statistics when returned by the provider.

## How it works

Hovq verifies the SSH host fingerprint and normally tunnels to `127.0.0.1:18777` on the VPS. The agent port does not need to be public. The VPS agent (FastAPI and SQLite) manages the API, configuration, secrets, logs, job queue and schedule, then runs Horizon in a separate worker. Hovq syncs completed digests and caches pages for offline reading. HTTPS is also possible through your own reverse proxy and TLS.

## Requirements

- Android 8.0 or later.
- Ubuntu Server 24.04 LTS or Debian 12 VPS, x86_64 or ARM64, systemd and SSH.
- Access from the VPS to OS repositories, GitHub and PyPI.
- The installer checks for at least 432 MiB RAM and 1.5 GiB free disk space. These are minimum checks, not a performance guarantee.

Docker and a domain are not required for the standard SSH setup.

## Installation and first digest

1. Install the APK from the [latest release](https://github.com/DEGSOL/HorizonManager/releases/latest).
2. Add your VPS in Hovq with its address, SSH port and username. Choose password or private-key authentication.
3. Compare the SSH SHA-256 fingerprint with the value in your VPS provider's control panel. Do not accept an unknown fingerprint.
4. Confirm installation and enter the sudo password if requested. Hovq transfers files over SFTP and configures systemd, Horizon and dependencies. SSH must allow forwarding to `127.0.0.1:18777`. You can connect to an existing agent instead of reinstalling it.
5. Under **Settings → AI Processing**, select a provider and model, add an API key, or sign in with ChatGPT if your account supports it. Load the OpenRouter or UnoRouter catalog and test the saved model.
6. Under **News and Sources**, add an RSS feed, Telegram channel or another supported source. Choose a processing profile.
7. Run collection manually. The journal shows job stages, source status and available token statistics. Open the finished digest in the Feed.
8. Set weekdays or an interval and start time. The schedule runs on the VPS even when the Android app is closed.

## AI, notifications and backups

Processing profiles support detailed article text or a one-sentence format. Initial scoring uses up to 2,000 characters; enrichment uses up to 8,000 characters. Token counts appear only when returned by the provider.

Enable **Settings → Interface → Notifications** and grant Android permission. Hovq reconnects after connection loss; WorkManager performs fallback checks when Android restricts background activity.

The 1.0.1 APK can be installed over 0.4.5–1.0.0 signed with the same certificate; 0.4.4 and earlier require a clean install. App versions 1.0.0 and 1.0.1 bundle agent 0.1.26. Local-device and VPS backups are separate and encrypted. A VPS settings backup is not a full system image. Do not expose port 18777 publicly.

## Build from source

Use JDK 17 or 21, Android SDK 36 and Build Tools 36.0.0:

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

For signing, set `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD` and `HM_RELEASE_KEY_PASSWORD`. Never commit keystores or secrets.

[Architecture and API](../../docs/ARCHITECTURE.md) · [Testing](../../docs/TESTING.md) · [Upstream research](../../docs/UPSTREAM.md) · [Verification](../../docs/VERIFICATION.md)
