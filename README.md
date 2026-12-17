# Knotplane

**自分のサーバーで、Webアプリ・Bot・データベースをまとめて運用する。**

Knotplane は、1台の Docker ホストを使うセルフホスト型の運用基盤です。GitHub から Web アプリや Bot をデプロイし、PostgreSQL や Valkey と一緒に、プロジェクトと環境ごとに管理できます。

[公式サイト](https://knotplane.tah5882.dev/) · [ドキュメント](https://knotplane.tah5882.dev/docs/) · [本体のソースコード](https://github.com/Knotplane/core)

## できること

- **構成をまとめて管理**：管理画面の Canvas でサービスやデータベースを確認し、環境内のプライベートネットワークと Bindings で接続します。
- **GitHub からデプロイ**：指定ブランチの push で更新し、同じリポジトリの PR に Preview を作れます。
- **本番と検証を分ける**：保護された本番環境では変更内容を確認してから適用します。Preview に本番のデータベースの中身やシークレットの値はコピーしません。
- **CLI と MCP で操作**：CLI で構成を確認・管理できます。現在の MCP はローカルの標準入出力（stdio）方式で、既定では読み取り専用です。

## はじめる

1. Ubuntu 24.04（AMD64 / ARM64）のホストを用意します。公開 VPS に導入する場合は、公開 IPv4 と外部から到達できる TCP 80 / 443 が必要です。外部公開しないローカル専用モードもあります。
2. [インストールガイド](https://knotplane.tah5882.dev/docs/)に従ってセットアップします。実行前に [インストーラーのソース](https://github.com/Knotplane/installer)も確認できます。
3. 管理画面を開き、最初のプロジェクトと Web サービスを作成します。

まず検証用のホストで試してください。Knotplane は信頼できる管理者が単一ホストを運用する用途を想定しており、複数テナントの分離や高可用性を提供するものではありません。

## リポジトリ

| リポジトリ | 役割 |
| --- | --- |
| [core](https://github.com/Knotplane/core) | 管理画面、Control Plane、Docker Agent |
| [installer](https://github.com/Knotplane/installer) | Ubuntu への導入、更新、復旧 |
| [sdk](https://github.com/Knotplane/sdk) | TypeScript SDK、CLI、MCP |
| [site](https://github.com/Knotplane/site) | 公式サイトとドキュメント |
| [runtime](https://github.com/Knotplane/runtime) | コンテナ実行アダプター |
| [providers](https://github.com/Knotplane/providers) | 外部サービスとの連携 |
| [templates](https://github.com/Knotplane/templates) | サービスのスターターテンプレート |

不具合や改善提案は該当するリポジトリの Issues へ。脆弱性の報告は [Security Policy](https://github.com/Knotplane/core/security/policy) を参照してください。Knotplane 本体は Apache-2.0 で公開されています。
