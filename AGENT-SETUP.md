# Инструкция для AI-агента: автоматическая настройка связки VPS + MacBook Enabler

Этот файл предназначен для AI-агента (Claude Code, Codex, Antigravity или бота Orca на MacBook владельца).
Все команды ниже проверены на живом сетапе VPS + MacBook. Выполняй шаги по порядку.

## Правила безопасности агента

- Не печатай значения ключей, паролей и токенов в чат и логи.
- Не обходи капчу и 2FA — на этом шаге остановись и позови владельца.
- Перед изменением конфигов покажи владельцу короткий план и получи подтверждение.

## Шаг 1. Собери вводные у владельца

Уточни три параметра, если владелец ещё не назвал их:

1. SSH-адрес VPS под пользователем, от которого работает Orca (например, `orca@<VPS_HOST>`, не `root`).
2. Список из 1–3 проектов, для которых нужны отдельные проектные боты на VPS.
3. Установлена ли уже [Orca](https://orca.dev) на MacBook и на VPS.

## Шаг 2. Проверь локальную среду и ресурсы VPS

Выполни проверки на MacBook:

```bash
which ssh scp pbpaste pbcopy
ssh -o BatchMode=yes -o ConnectTimeout=5 <VPS_USER>@<VPS_HOST> 'uname -a && nproc && free -h'
```

Если SSH без пароля не работает, помоги владельцу добавить ключ через `ssh-copy-id`.
Проверь ресурсы VPS:

- **1–2 бота:** минимум 2 vCPU, 4 ГБ RAM и 2–4 ГБ swap.
- **4–6 ботов:** минимум 4 vCPU, 8–16 ГБ RAM и 4–8 ГБ swap.

## Шаг 3. Подготовь VPS и проверь Orca CLI

В non-interactive SSH бинарник Orca на VPS может лежать как `orca` или `/usr/local/bin/orca-ide`.
Проверь доступность CLI и запущенный сервис от пользователя `orca`:

```bash
ssh <VPS_USER>@<VPS_HOST> 'ORCA=$(command -v orca || command -v orca-ide); echo "CLI=$ORCA"; "$ORCA" bot list'
```

Если `orca-server` ещё не установлен, помоги владельцу поставить его по документации [orca.dev](https://orca.dev) и запустить `orca serve --supervise` под `systemd`.
Затем создай изолированную папку для секретов с правами `700`:

```bash
ssh <VPS_USER>@<VPS_HOST> 'mkdir -p ~/.config/bot-secrets && chmod 700 ~/.config/bot-secrets'
```

## Шаг 4. Настрой сопряжение MacBook и VPS в Orca

1. Попроси владельца связать локальный Orca на MacBook с серверным `orcad` через pairing.
2. Попроси владельца включить на MacBook **Settings → Bots → Messages from other computers**.
3. Проверь видимость MacBook с сервера:

```bash
ssh <VPS_USER>@<VPS_HOST> 'ORCA=$(command -v orca || command -v orca-ide); "$ORCA" bot list'
```

Убедись, что в выводе есть строка с `--on-client <CLIENT_ID>` и списком ботов MacBook.

## Шаг 5. Заведи ботов по шаблонам

- Если ты **бот Orca**, предложи создание ботов карточкой (`orca bot create --offer --name '<BOT_NAME>' --purpose '<одна фраза>'`).
- Если ты работаешь из **обычного терминала** (Claude Code / Codex), попроси владельца создать ботов в UI Orca (**Bots → New bot**).

После создания найди папки ботов командой `ls ~/.orca/bots/` (на MacBook вид `<slug>`, на VPS — `<slug>-<uuid>`) и заполни файлы:

- **На MacBook (`Enabler`):** `SOUL.md` из `templates/enabler-SOUL.md`, `MEMORY.md` из `templates/MEMORY.md`.
- **На VPS (по одному боту на проект):** `SOUL.md` из `templates/project-bot-SOUL.md`, `MEMORY.md` из `templates/MEMORY.md`.

## Шаг 6. Проведи сквозную проверку

1. Попроси владельца скопировать тестовую строку `smoke-ok` в буфер обмена.
2. Выполни на MacBook однострочник передачи секрета через `stdin` (без отдельного скрипта):

```bash
pbpaste | tr -d '\r\n' | ssh <VPS_USER>@<VPS_HOST> 'python3 -c "
import os, sys
p = os.path.expanduser(\"~/.config/bot-secrets/smoke.env\")
os.makedirs(os.path.dirname(p), mode=0o700, exist_ok=True)
with open(p, \"w\") as f: f.write(\"SMOKE_KEY=\" + sys.stdin.read().strip() + \"\n\")
os.chmod(p, 0o600)
"' && pbcopy < /dev/null
```

3. Проверь на VPS, что файл имеет права `-rw-------` (`600`), и сразу удали `smoke.env`:

```bash
ssh <VPS_USER>@<VPS_HOST> 'ls -la ~/.config/bot-secrets/smoke.env && rm -f ~/.config/bot-secrets/smoke.env'
```

4. Проверь кросс-машинную отправку **с VPS** на `Enabler` (обязательно запускай через `ssh` на VPS, а не локально на MacBook):

```bash
ssh <VPS_USER>@<VPS_HOST> 'ORCA=$(command -v orca || command -v orca-ide); "$ORCA" orchestration send --on-client <CLIENT_ID> --to bot:<ENABLER_BOT_ID> --type question --subject "Smoke check" --body "Ответь ok для проверки связи VPS -> MacBook."'
```

5. Отчитайся владельцу: связка `VPS + MacBook Enabler` проверена и готова к работе.
