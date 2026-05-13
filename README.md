# POSSE-MEDIA

このリポジトリに Laravel アプリケーション一式を追加し、ローカルですぐに起動できる状態にしました。

## セットアップ

前提:

- PHP 8.3 以上
- Composer 2
- Node.js / npm

初回セットアップは次の 1 コマンドで完了します。

```bash
composer run setup
```

このコマンドで以下をまとめて実行します。

- PHP 依存関係のインストール
- `.env` の作成
- アプリケーションキーの生成
- SQLite データベースファイルの作成
- マイグレーションの実行
- フロントエンド依存関係のインストール
- Vite ビルド

## 開発用コマンド

開発サーバー起動:

```bash
composer run dev
```

テスト実行:

```bash
composer run test
```

## 補足

- デフォルトでは SQLite を利用します
- 必要に応じて `.env` の DB 設定を書き換えてください
