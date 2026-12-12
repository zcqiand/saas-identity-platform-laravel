# SaaS Multi-Tenant Multi-App Identity Platform — Laravel

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

The Laravel component of the SaaS Multi-Tenant Multi-App Identity Platform (`saas-identity-platform-laravel`) — one-line system positioning (TBD).

This repository is the runnable companion project for the case study (TBD) of "(book info TBD)" and serves as the **source of truth** for the book's code blocks.

## Quick Start

```bash
# Prerequisites: php 8.3+ and composer
composer install                                     # Install dependencies (pinned by composer.lock)
php vendor/laravel/pint/builds/pint --test           # L1 formatting
php vendor/phpstan/phpstan/phpstan analyse --memory-limit=1G   # L2 static analysis (larastan)
php vendor/phpunit/phpunit/phpunit                   # L4 tests
php artisan octane:start --host=127.0.0.1 --port=5110   # Start local server (octane, .env SERVER_PORT=5110)
```

## Features

Core features are described point by point by feature (see `docs/functions/function-tree.md`).

## Tech Stack

| Technology | Version |
| :--- | :--- |
| PHP / Laravel | ^8.3 / ^12.0 (pinned by composer.lock, served by octane) |

> Dependency versions match the `version_lock` in `version-lock.json`; no libraries outside the lock are introduced.

## Companion Books and Chapter Mapping

| Chapter | Topic | Source Files |
| :--- | :--- | :--- |
| (TBD) | | |

## Quick Links

- [CLAUDE.md](CLAUDE.md) — Development conventions and coding standards
- [Architecture](docs/ARCHITECTURE.md) — Structure / Boundaries / Data Flow / Decisions
- [Function Spec](docs/functions/function-tree.md) — Feature names, descriptions, and acceptance criteria
- [Future Development Plan](PLAN.md) — TODOs and iteration roadmap
- [Changelog](CHANGELOG.md) — Version change history
