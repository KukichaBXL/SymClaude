# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The project's agent conventions (Flex over hand-wiring, attributes, autowiring, `#[MapRequestPayload]`, `symfony/lock`, migrations-only schema changes, testing rules, "ask before generating") live in AGENTS.md and apply here in full:

@AGENTS.md

## Current state

A fresh Symfony **8.1** webapp skeleton on **PHP >= 8.4**. `src/` holds only `Kernel.php` plus empty `Controller/`, `Entity/`, `Repository/`; `tests/` has only `bootstrap.php`; `migrations/` is empty. There's no README and no application code yet, so architecture decisions are still open.

What is already installed (so the "ask before generating" questions in AGENTS.md are partly answered):

- **Persistence**: Doctrine ORM 3 + Migrations, configured for **PostgreSQL 16** (`DATABASE_URL` in `.env`). `compose.yaml` provides the `database` service; start it with `docker compose up -d`.
- **Front end**: Twig, Form, AssetMapper with importmap (no Node/Webpack build step), Stimulus (`assets/controllers/`) and Turbo.
- **API pieces**: Serializer, Validator, and PropertyInfo are installed; API Platform is not.
- **Security**: SecurityBundle with only the placeholder `users_in_memory` provider and no authenticator. Still ask which user provider and authenticator to use.
- **Async**: Messenger uses the Doctrine transport (`MESSENGER_TRANSPORT_DSN=doctrine://default?auto_setup=0`) with a `failed` transport. Mailer `SendEmailMessage` and Notifier chat/SMS messages are routed to `async`, so emails only go out while a worker runs: `symfony console messenger:consume async`. `MAILER_DSN` defaults to `null://null`.
- **Dev tools**: maker-bundle, web-profiler, debug-bundle. php-cs-fixer is **not** installed.
- Routing: `config/routes.yaml` imports attribute routes from controllers only.

## Commands

```bash
symfony serve -d                         # or bin/console when the Symfony CLI is missing
docker compose up -d                     # Postgres
symfony console doctrine:migrations:migrate
symfony console importmap:install        # also runs automatically on composer install
php bin/phpunit                          # full suite
php bin/phpunit tests/Path/To/SomeTest.php
php bin/phpunit --filter testMethodName
symfony console lint:container && symfony console lint:twig templates/ && symfony console lint:yaml config/
```

## Testing gotchas

- `phpunit.dist.xml` sets `failOnDeprecation`, `failOnNotice`, and `failOnWarning`, so a deprecation coming from `src/` fails the build.
- Tests run with `APP_ENV=test`. `.env.test` doesn't override `DATABASE_URL`, and Doctrine's test config adds a `_test` suffix to the database name, so DB-backed tests need that database: `symfony console --env=test doctrine:database:create`, then `doctrine:migrations:migrate --env=test`.
- `symfony/test-pack` isn't installed, but PHPUnit 13, browser-kit, and css-selector are, so `WebTestCase` works.

## Environment

The repo sits on a WSL filesystem (`\\wsl.localhost\Ubuntu\...`) and is opened from Windows. Run PHP, composer, and `symfony` commands inside WSL (for example `wsl -d Ubuntu -- bash -lc 'cd ~/SymClaude && ...'`) rather than with a Windows PHP.
