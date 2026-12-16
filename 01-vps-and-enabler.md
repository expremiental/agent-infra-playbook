# Часть 1. Проектные боты на VPS и локальный Enabler на MacBook

Этот гайд описывает рабочий сетап из двух контуров: круглосуточный VPS и локальный MacBook.
Если хотите поручить настройку своему агенту, сразу откройте [`AGENT-SETUP.md`](./AGENT-SETUP.md).

## Как устроена Orca

[Orca](https://orca.dev) состоит из двух частей:

- **Сервер `orcad`** — крутится на VPS 24/7, хранит ботов, их память (`MEMORY.md`), роли (`SOUL.md`) и карточки задач.
- **Приложение Orca на MacBook и телефоне** — подключается к серверу по pairing-коду и даёт единый интерфейс управления.

### Структура папок ботов

На VPS папки ботов имеют вид `~/.orca/bots/<slug>-<uuid>/`, а на MacBook — `~/.orca/bots/<slug>/`.
Точное имя папки смотрите командой `ls ~/.orca/bots/`.

```text
~/.orca/bots/<bot-folder>/
├── SOUL.md        # роль, зона ответственности и запреты (## Never)
├── MEMORY.md      # одна строка на факт с датой, строго без секретов
├── memory/        # подробные заметки по темам (*.md)
└── skills/        # собственные навыки бота (<name>/SKILL.md)
```

## Роли ботов

| Бот | Где работает | Что делает |
|---|---|---|
| Проектный бот | VPS (24/7) | Ведёт один проект: код, ветки, PR и релизы |
| PM-бот | VPS (24/7) | Сводит задачи, сроки и статусы по всем проектам |
| `Enabler` | MacBook | Настраивает ботов, работает в Chrome, передаёт секреты на VPS и копирует файлы в `Downloads` |

## Требования к VPS (только Orca и боты)

Сам `orcad` занимает около 0.9 ГБ RAM, а каждый активный агент — 300–500 МБ:

- **1–2 бота:** **2 vCPU, 4 ГБ RAM** и **2–4 ГБ swap**.
- **4–6 ботов:** **4 vCPU, 8–16 ГБ RAM** и **4–8 ГБ swap**.
- **ОС и доступ:** Ubuntu 22.04 или 24.04 LTS, SSH по ключу под отдельным пользователем (например, `orca`).

Два обязательных правила стабильности на VPS:

- **Настройте swap 4–8 ГБ**, чтобы OOM-killer не убивал `orcad` на пиках памяти.
- **Запускайте `orca serve --supervise` под `systemd`** (например, `orca-serve.service`), иначе сервер остановится после закрытия SSH-сессии.

## Пример реального вызова: облачный бот → Enabler на MacBook

Сначала облачный бот на VPS узнаёт адреса сопряжённого MacBook и локального бота:

```bash
orca bot list
```

В выводе Orca печатает адрес компьютера (`--on-client <CLIENT_ID>`) и адрес бота (`bot:<ENABLER_BOT_ID>`).
Дальше облачный бот передаёт задачу локальному `Enabler`:

```bash
orca orchestration send \
  --on-client <CLIENT_ID> \
  --to bot:<ENABLER_BOT_ID> \
  --type handoff \
  --subject 'Забрать секрет из буфера на VPS' \
  --body-file /tmp/handoff.txt
```

### Передача секрета из буфера на VPS мимо чата (без скриптов)

Отдельный скрипт не нужен — `Enabler` выполняет один безопасный однострочник на MacBook через `stdin` (секрет не попадает ни в чат, ни в `ps`, ни в Git):

```bash
pbpaste | tr -d '\r\n' | ssh <VPS_USER>@<VPS_HOST> 'python3 -c "
import os, sys
p = os.path.expanduser(\"~/.config/bot-secrets/service.env\")
os.makedirs(os.path.dirname(p), mode=0o700, exist_ok=True)
val = sys.stdin.read().strip()
key = \"API_TOKEN\"
lines = [l for l in (open(p).read().splitlines() if os.path.exists(p) else []) if not l.startswith(key + \"=\")]
lines.append(f\"{key}={val}\")
with open(p, \"w\") as f: f.write(\"\n\".join(lines) + \"\n\")
os.chmod(p, 0o600)
"' && pbcopy < /dev/null
```

## Как файлы с VPS попадают в Downloads за 10 секунд

У VPS нет SSH-доступа к MacBook — файл забирает сам локальный `Enabler` командой `scp`:

```bash
scp <VPS_USER>@<VPS_HOST>:/path/to/report.pdf ~/Downloads/
```

## Ручная настройка за 5 шагов

1. **Поставьте Orca на VPS и MacBook** с [orca.dev](https://orca.dev), запустите `orca serve --supervise` под `systemd` и свяжите машины через pairing.
2. **Включите межкомпьютерные сообщения** на MacBook: **Settings → Bots → Messages from other computers**.
3. **Создайте папку секретов на VPS:** `mkdir -p ~/.config/bot-secrets && chmod 700 ~/.config/bot-secrets`.
4. **Заведите ботов** в UI Orca (**Bots → New bot**) и заполните `SOUL.md` и `MEMORY.md` по шаблонам из `templates/`.
5. **Проверьте связь с VPS:** выполните `orca bot list` — в списке появится ваш MacBook и бот `Enabler`.
