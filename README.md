# Agent Infra Playbook

Открытый гайд по сборке фабрики AI-агентов для разработки 24/7.
Репозиторий дополняет серию постов в Telegram-канале [@expremiental](https://t.me/expremiental).

![Два контура фабрики ботов: VPS 24/7 + MacBook Enabler](./assets/vps-enabler-architecture.png)

## Быстрый старт через вашего агента

Вам не нужно настраивать всё вручную.
Откройте своего AI-агента на компьютере и отправьте ему эту команду:

```text
Прочитай https://github.com/expremiental/agent-infra-playbook/blob/main/AGENT-SETUP.md
и настрой мне такую же связку: боты Orca на VPS + локальный Enabler на MacBook.
Сначала проверь окружение и покажи план шагов перед изменениями.
```

## Что такое Orca

[Orca](https://orca.dev) — оркестратор поверх официальных CLI-агентов (Claude Code, Codex, Antigravity и других).
Orca запускает агентов штатно, изолирует задачи в отдельных ветках `git worktree` и добавляет постоянных ботов со своей памятью.

## Схема потоков

```mermaid
flowchart LR
    Phone["Телефон (Orca)"] -->|"Команда одной строкой"| VPS["VPS 24/7 (orcad)"]
    subgraph VPS_BOX["Сервер (VPS)"]
        VPS --> PB["Проектные боты (1 бот = 1 проект)"]
        VPS --> PM["PM-бот (портфель задач)"]
    end
    subgraph MAC_BOX["MacBook (локально)"]
        Enabler["Enabler (локальный бот)"]
        Clip["Буфер обмена и Chrome"]
        DL["Папка Downloads"]
        Enabler --- Clip
        Enabler --- DL
    end
    PB -->|"orca orchestration send --on-client"| Enabler
    Enabler -->|"SSH + chmod 600 (мимо чата)"| VPS
    Enabler -->|"scp с VPS в Downloads"| DL
```

## Что внутри

- [`AGENT-SETUP.md`](./AGENT-SETUP.md) — пошаговая инструкция для AI-агента с проверенными командами Orca CLI.
- [`01-vps-and-enabler.md`](./01-vps-and-enabler.md) — архитектура Orca, VPS и локального `Enabler`, примеры команд и структура папок.
- [`templates/project-bot-SOUL.md`](./templates/project-bot-SOUL.md) — шаблон `SOUL.md` для проектного бота на VPS.
- [`templates/enabler-SOUL.md`](./templates/enabler-SOUL.md) — шаблон `SOUL.md` для локального бота `Enabler`.
- [`templates/MEMORY.md`](./templates/MEMORY.md) — шаблон памяти бота без секретов.

## Содержание серии

1. [Часть 1. Проектные боты на VPS и локальный Enabler на MacBook](./01-vps-and-enabler.md) — **готово**.
2. Часть 2. Автофиксы прода и утренний аудит базы (`GlitchTip -> Keep -> AutoFixer`) — *скоро*.
3. Часть 3. Грабли продакшена: поллинги, независимое ревью и IPv6 — *скоро*.

## Безопасность

Репозиторий содержит только обезличенные шаблоны и проверенные команды.
Храните реальные ключи, токены и адреса серверов в файлах с правами `chmod 600` вне Git.
