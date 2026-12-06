> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_ivm` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_ivm/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_ivm — Windows x64 バイナリ

[English](README.md) | 日本語

[pg_ivm](https://github.com/sraoss/pg_ivm)の**非公式Windows x64バイナリ**です。ビューを差分更新する増分ビュー保守機能を提供します。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/pg_ivm/releases/latest)から、PostgreSQLメジャーバージョンに一致するZIPを選んでください。[過去のReleases](https://github.com/pgextwin/pg_ivm/releases)も確認できます。PostgreSQL **14〜18**向けの配布状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)を参照してください。PostgreSQL 14のコミュニティサポートは2026年11月12日に終了します。

## インストール

1. バックアップを取り、[上流のpg_ivmドキュメント](https://github.com/sraoss/pg_ivm)で必要条件を確認します。
2. 既存ファイルの置き換え前にPostgreSQLを停止します。対応するZIP内のlib/とshare/extension/以下を、PostgreSQLの同名ディレクトリへ配置します。
3. 利用方法に合わせて、上流ドキュメントに従い共有またはセッション単位の事前ロードを設定してください。共有の事前ロード設定を変更した場合はPostgreSQLの再起動が必要です。ファイルの配置と必要な設定を終えてからPostgreSQLを起動します。
4. 利用するデータベースで`CREATE EXTENSION pg_ivm;`を実行します。

ダウンロードしたZIPを、Releaseに掲載された`SHA256SUMS.txt`と照合してください。SPDX形式のSBOM、脆弱性レポート、署名付き証明の有無はReleaseで確認できます。本番環境に導入する前に、検証環境で動作を確認してください。

## ライセンス

機能、設定、制限事項は上流プロジェクトのドキュメントを参照してください。本配布は非公式のWindows版です。再配布条件は同梱のライセンス表記に従います。
