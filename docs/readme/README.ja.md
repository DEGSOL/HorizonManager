# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** は、自分の VPS に [Horizon](https://github.com/Thysrael/Horizon) をインストールして管理する Android アプリです。SSH または設定済み HTTPS で接続し、Horizon と管理エージェントをインストールするか、既存エージェントに接続します。ソース、AI 処理、プロファイルを設定し、手動またはスケジュールで収集して、ダイジェストを読めます。

Horizon は VPS 上で記事を収集・評価・フィルタリングし、必要に応じて補足し、重複を除去して選択言語のニュースダイジェストを作成します。

[APK をダウンロード](https://github.com/DEGSOL/HorizonManager/releases/latest) · [リリース一覧](https://github.com/DEGSOL/HorizonManager/releases)

## 機能

- VPS 管理：パスワード/鍵による SSH、SHA-256 フィンガープリント確認、エージェントのインストールと更新。
- RSS、Telegram、Reddit、Hacker News などのソースと処理プロファイル。
- AI プロバイダー、モデル、API キー、OpenRouter/UnoRouter カタログ、利用可能な場合の ChatGPT ログイン。
- 手動/予約実行、フィード、アーカイブ、検索、フィルター、お気に入り、オフライン閲覧。
- タスクログ、診断、利用統計、タスク停止、設定ロールバック、暗号化バックアップ。

## 仕組み

Hovq は SSH フィンガープリントを検証し、通常は VPS の `127.0.0.1:18777` へトンネル接続します。エージェントのポートを公開する必要はありません。エージェント（FastAPI/SQLite）は API、設定、秘密情報、ログ、タスクキュー、スケジュールを管理し、別 worker で Horizon を実行します。Hovq は完成したダイジェストを同期し、ページをキャッシュしてオフライン閲覧を可能にします。

## 要件とインストール

- Android 8.0 以降。
- Ubuntu Server 24.04 LTS または Debian 12、x86_64/ARM64、systemd、SSH の VPS。
- OS リポジトリ、GitHub、PyPI へのアクセス。インストーラーは RAM 432 MiB 以上、空き容量 1.5 GiB 以上を確認しますが、性能を保証しません。
- SSH トンネルなら Docker とドメインは不要です。

1. [最新リリース](https://github.com/DEGSOL/HorizonManager/releases/latest)から APK をインストールします。
2. Hovq で VPS のアドレス、SSH ポート、ユーザーを登録し、パスワードまたは秘密鍵を選択します。
3. SSH SHA-256 フィンガープリントを VPS プロバイダーの管理画面と照合します。不明な鍵は承認しないでください。
4. インストールを確認し、必要なら sudo パスワードを入力します。SFTP でファイルを転送し、systemd、Horizon、依存関係を設定します。SSH は `127.0.0.1:18777` への転送を許可する必要があります。既存エージェントにも接続できます。
5. **設定 → AI 処理**でプロバイダーとモデルを選び、API キーを追加するか、利用可能な ChatGPT にログインします。保存済みモデルをテストします。
6. **ニュースとソース**で RSS や Telegram などを追加し、プロファイルを選択します。
7. 手動収集を開始し、ログの段階を確認して、完成した号をフィードで開きます。
8. 曜日や間隔を設定します。スケジュールは VPS 上で動作するため、アプリを開いたままにする必要はありません。

## AI、通知、バックアップ

記事テキストは詳細版または一文形式に設定できます。初回評価は最大 2,000 文字、補足は最大 8,000 文字です。トークン統計はプロバイダーが返した場合に表示されます。

**設定 → インターフェース → 通知**を有効にし、Android で許可します。接続が切れると再接続し、WorkManager が予備チェックを行います。

1.0.1 APK は同じ証明書の 0.4.5～1.0.0 に上書きできます。それ以前はクリーンインストールが必要です。1.0.0/1.0.1 にはエージェント 0.1.26 が含まれます。ローカルバックアップと VPS バックアップは別々で暗号化されています。VPS バックアップは完全なシステムイメージではありません。ポート 18777 を公開しないでください。

## ビルド

JDK 17 または 21、Android SDK 36、Build Tools 36.0.0 が必要です。

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

署名変数：`HM_RELEASE_KEYSTORE`、`HM_RELEASE_KEY_ALIAS`、`HM_RELEASE_STORE_PASSWORD`、`HM_RELEASE_KEY_PASSWORD`。

[アーキテクチャ](../../docs/ARCHITECTURE.md) · [テスト](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [検証](../../docs/VERIFICATION.md)
