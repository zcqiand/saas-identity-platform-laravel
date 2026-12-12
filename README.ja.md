# SaaS マルチテナント・マルチアプリ ID プラットフォーム Laravel 版

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

SaaS マルチテナント・マルチアプリ ID プラットフォームの Laravel 版（`saas-identity-platform-laravel`）——システム位置づけの一文（未定）。

本リポジトリは『（書籍情報未定）』のケーススタディ（未定）の実行可能な付属プロジェクトであり、書籍コードブロックの **source of truth** です。

## クイックスタート

```bash
# 前提: php 8.3+ と composer
composer install                                     # 依存関係のインストール（composer.lock でピン留め）
php vendor/laravel/pint/builds/pint --test           # L1 フォーマット
php vendor/phpstan/phpstan/phpstan analyse --memory-limit=1G   # L2 静的解析（larastan）
php vendor/phpunit/phpunit/phpunit                   # L4 テスト
php artisan octane:start --host=127.0.0.1 --port=5110   # ローカルサーバー起動（octane、.env SERVER_PORT=5110）
```

## 機能特性

コア機能を機能ごとに箇条書きで記述します（`docs/functions/function-tree.md` 参照）。

## 技術スタック

| 技術 | バージョン |
| :--- | :--- |
| PHP / Laravel | ^8.3 / ^12.0（composer.lock でピン留め、octane でホスト） |

> 依存バージョンは `version-lock.json` の `version_lock` と一致させ、lock 外のライブラリは導入しません。

## 関連書籍と章マッピング

| 章 | 主題 | 対応ソースファイル |
| :--- | :--- | :--- |
| （未定） | | |

## クイックリンク

- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
- [システムアーキテクチャ](docs/ARCHITECTURE.md) — 構造 / 境界 / データフロー / 意思決定
- [機能仕様](docs/functions/function-tree.md) — 機能名・説明・受け入れ基準
- [今後の開発計画](PLAN.md) — TODO と反復の方向性
- [更新履歴](CHANGELOG.md) — バージョン変更履歴
