# SaaS 多租戶多應用身份平臺 Laravel 端

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

SaaS 多租戶多應用身份平臺 Laravel 端（`saas-identity-platform-laravel`）——一句話系統定位（待補）。

本倉為《（書稿資訊待補）》案例（待補）的可執行配套工程，是書稿程式碼塊的 **source of truth**。

## 快速開始

```bash
# 前置：php 8.3+ 与 composer
composer install                                     # 安装依赖（composer.lock 钉版）
php vendor/laravel/pint/builds/pint --test           # L1 格式
php vendor/phpstan/phpstan/phpstan analyse --memory-limit=1G   # L2 静态（larastan）
php vendor/phpunit/phpunit/phpunit                   # L4 测试
php artisan octane:start --host=127.0.0.1 --port=5110   # 本地起服务（octane，.env SERVER_PORT=5110）
```

## 功能特性

按特性分點描述核心功能（見 `docs/functions/function-tree.md`）。

## 技術棧

| 技術 | 版本 |
| :--- | :--- |
| PHP / Laravel | ^8.3 / ^12.0（composer.lock 釘版，octane 承載） |

> 依賴版本與 `version-lock.json` 的 `version_lock` 一致，不引入 lock 外的庫。

## 配套書籍及章節對映

| 章 | 主題 | 對應原始檔 |
| :--- | :--- | :--- |
| （待補） | | |

## 快速連結

- [CLAUDE.md](CLAUDE.md) — 開發約定與編碼規範
- [系統架構.md](docs/ARCHITECTURE.md) — 結構 / 邊界 / 資料流 / 決策
- [功能規格.md](docs/functions/function-tree.md) — 功能名稱、描述與驗收標準
- [未來開發計劃](PLAN.md) — 待辦與迭代方向
- [更新日誌](CHANGELOG.md) — 版本變更記錄
