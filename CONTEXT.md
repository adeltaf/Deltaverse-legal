---
type: context
universe: live
status: verified
verified_at: 2026-12-26
commit: 8906d03
description: Публичный статический сайт DeltaVerse на GitHub Pages (лендинг, Privacy Policy, Terms of Service, скриншоты)
---

# `Deltaverse-legal/` — Контракт сайта GitHub Pages (CONTEXT.md)

Одно назначение: публичный лендинг, юридические страницы (`Privacy Policy`, `Terms of Service`) и витринные скриншоты DeltaVerse, публикуемые автоматически на `https://adeltaf.github.io/Deltaverse-legal/` из ветки `main`.

## Inputs

- Reference (every run): [`../CONTEXT.md`](../CONTEXT.md) (правила синхронизации с ботом)
- Reference (при сверке фактов): [`../Release DV/ARCHITECTURE.md`](../Release%20DV/ARCHITECTURE.md) (раздел 2 — публичный профиль бота)

Do NOT load: `../_secrets/`, `../_backups/`, приватные модули `../Release DV/nexus/` и `../Release DV/data/commands/owner.js`.

## Структура репозитория (`adeltaf/Deltaverse-legal`, ветка `main`)

| Путь | Назначение |
| --- | --- |
| [`index.html`](index.html) | Главный лендинг (тёмная тема, мета-теги OG/Twitter, витрина фич, все 38 публичных команд на 5 языках — 131 i18n-ключ, Top.gg Vote CTA и 9 скриншотов) |
| [`privacy.html`](privacy.html) | Privacy Policy (Application ID `1099036316882186341`, лимиты памяти Неон 15 личных / 25 серверных) |
| [`terms.html`](terms.html) | Terms of Service (fair-play, Neon AI disclaimer, виртуальная валюта) |
| `.nojekyll` | Отключает сборку Jekyll на GitHub Pages, чтобы отдавать чистую статику без рендера `CONTEXT.md` в HTML |
| `images/` | `avatar.png`, `banner.png` (`2560×1098` PNG), 9 витринных скриншотов (`01_rpg_hub.png`, `02_dungeon_combat.png`, `03_neon_ai_chat.png`, `04_neon_minigames.png`, `06_pets_expeditions.png`, `07_pvp_server_wars.png`, `08_economy_shop_votes.png`, `09_social_mod_tickets.png`, `10_multilang_setup.png`) |

## Правила

1. **Публичный репозиторий:** никаких токенов, приватных ID серверов, `nexus/*`, `/owner` и удалённой музыки.
2. **Стабильность URL:** не удалять и не переименовывать `images/avatar.png`, `images/banner.png` и активные скриншоты без обновления `index.html` и ссылок в `../Release DV/marketing/README.md`.
3. **Публикация:** после проверок коммить и пушить в `main` (`git push origin main`, без `--force`) — GitHub Pages обновит сайт автоматически.
4. **Чистая статика:** никаких тяжёлых сборщиков и npm-зависимостей — обычные HTML/CSS/JS и PNG.

## Check

1. Открыть изменённые `index.html` / `privacy.html` / `terms.html` и проверить отсутствие битых путей в `images/` и соответствие фактов разделу 2 `../Release DV/ARCHITECTURE.md`.
2. Проверить `git status` на отсутствие лишних файлов перед пушем в `main`.
