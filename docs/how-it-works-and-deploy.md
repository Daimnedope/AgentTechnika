# Как всё устроено и как запустить на другом ПК

## Два слоя: что в репозитории, что на машине

| Слой | Где | Что это |
|------|-----|---------|
| **Проект** | `AgentTechnika/` (git) | Личность агента, правила, 6 skills, документация |
| **Runtime** | `%USERPROFILE%\.openclaw\` | OpenClaw: конфиг, плагины, секреты, сессии, pairing |

Репозиторий — «мозг» консультанта. Папка `.openclaw` — «двигатель» на конкретном компьютере.

```
AgentTechnika/workspace/          ← что говорит и умеет бот
  AGENTS.md, SOUL.md, skills/

%USERPROFILE%\.openclaw/
  openclaw.json                   ← агенты, модель, tools, bindings
  extensions/vk/                  ← vk-plugin
  workspace/secrets/vk-token.txt  ← токен VK (не в git!)
  agents/                         ← сессии, pairing, память
```

---

## Полная схема (одно сообщение в VK)

```mermaid
sequenceDiagram
    participant U as Пользователь VK
    participant VK as VK Long Poll
    participant P as vk-plugin
    participant G as Gateway :18789
    participant A as electronics-consultant
    participant M as MiniMax M3
    participant W as web_search

    U->>VK: «Оцени iPhone 13…»
    VK->>P: message_new
    P->>G: входящее сообщение
    G->>G: bindings: vk → electronics-consultant
    G->>A: промпт + workspace + skills
    A->>M: запрос с tool use
    M->>W: web_search (рынок, Авито)
    W-->>M: сниппеты
    M-->>A: ответ на русском
    A-->>G: текст ответа
    G-->>P: deliver
    P->>VK: messages.send
    VK-->>U: диапазон цены
```

### Роли компонентов

1. **Gateway** — фоновый процесс (Windows Scheduled Task). Без него не работают ни VK, ни Dashboard.
2. **vk-plugin** — держит Long Poll, шлёт/принимает сообщения VK.
3. **bindings** — маршрут: канал `vk` → агент `electronics-consultant`.
4. **workspace** — `AGENTS.md` (правила), `SOUL.md` (тон), `skills/*/SKILL.md` (сценарии).
5. **MiniMax M3** — модель с нормальным tool use (M2.7 «протекает» XML в чат).
6. **Pairing** — первый контакт: бот шлёт код, владелец одобряет `openclaw pairing approve vk …`.

---

## Что лежит в `openclaw.json` (главное)

| Блок | Назначение |
|------|------------|
| `agents.list[]` | id, workspace, model, skills |
| `channels.vk` | токен, enabled |
| `bindings` | vk → electronics-consultant |
| `tools.deny` | запрет exec, browser, write… |
| `tools.web.search.provider` | `minimax` |
| `plugins.entries.vk` | включён vk-plugin |

Пример фрагментов: `config/openclaw.example.json5`.

---

## Секреты (никогда в git)

| Секрет | Где |
|--------|-----|
| MiniMax API | переменная `MINIMAX_API_KEY` (Windows User) + `openclaw configure` |
| VK token | `%USERPROFILE%\.openclaw\workspace\secrets\vk-token.txt` |
| Gateway token | в `openclaw.json` → `gateway.auth.token` (для Dashboard) |

---

## Запуск на другом Windows-ПК

### Вариант A: перенос (бот переезжает сюда)

> **Важно:** у одного VK-сообщества обычно **один активный Long Poll**. Два ПК с одним токеном — конфликт. На старом ПК: `openclaw gateway stop`.

**1. Скопировать проект**

```powershell
# USB / git / архив
AgentTechnika/
```

**2. Установить runtime**

```powershell
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

**3. Секреты на новой машине**

```powershell
[System.Environment]::SetEnvironmentVariable("MINIMAX_API_KEY", "ВАШ_КЛЮЧ", "User")
# новый терминал после этого

mkdir $env:USERPROFILE\.openclaw\workspace\secrets -Force
notepad $env:USERPROFILE\.openclaw\workspace\secrets\vk-token.txt
# одна строка: vk1.a...
```

**4. Агент и workspace** (путь подставьте свой)

```powershell
openclaw agents add electronics-consultant --workspace "D:\AgentTechnika\workspace" --model "minimax/MiniMax-M3"
```

Скопируйте в `%USERPROFILE%\.openclaw\openclaw.json` фрагменты из `config/openclaw.example.json5` + `tools`, `bindings`, `channels.vk`.

**5. vk-plugin** (npm-пакет сломан — сборка из GitHub)

См. [vk-setup.md](vk-setup.md) — clone → `npm install` → `npx tsc -p tsconfig.build.json` → правка `package.json` → `openclaw plugins install <путь>`.

**6. VK канал и routing**

```powershell
openclaw channels add --channel vk --token-file $env:USERPROFILE\.openclaw\workspace\secrets\vk-token.txt
openclaw agents bind --agent electronics-consultant --bind vk
```

**7. Long Poll `message_new`** — в VK или через API (см. vk-setup.md).

**8. Запуск и проверка**

```powershell
openclaw gateway start
openclaw status
openclaw dashboard
```

Написать боту → `openclaw pairing approve vk КОД` (pairing не переносится автоматически).

---

### Вариант B: второй ПК только для разработки (без VK)

Можно тестировать в Dashboard без vk-plugin:

```powershell
openclaw agents add electronics-consultant --workspace "...\AgentTechnika\workspace"
openclaw dashboard
```

VK остаётся на «боевом» ПК с Gateway.

---

## Чеклист «бот молчит»

| Проверка | Команда / действие |
|----------|-------------------|
| Gateway жив? | `openclaw status` → reachable |
| VK connected? | `openclaw channels status` |
| `message_new` = 1? | см. vk-setup.md |
| Pairing одобрен? | `openclaw pairing list vk` |
| Логи | `openclaw logs --follow` |

---

## Полезные команды

```powershell
openclaw status              # общий статус
openclaw dashboard           # тест-чат в браузере
openclaw gateway start       # если Dashboard «упал»
openclaw gateway restart     # после смены конфига
openclaw skills list         # 6 skills ready?
openclaw pairing approve vk КОД
```

---

## Что менять, когда дорабатываете бота

| Хотите изменить… | Файл / место |
|------------------|--------------|
| Тон, стиль ответов | `workspace/SOUL.md` |
| Правила, форматы | `workspace/AGENTS.md` |
| Оценка цены | `workspace/skills/price-evaluator/SKILL.md` |
| Подбор Авито | `workspace/skills/avito-finder/SKILL.md` |
| Модель / tools | `%USERPROFILE%\.openclaw\openclaw.json` |

После правок workspace — новая сессия в VK (`/new` в Dashboard) или просто новое сообщение; Gateway подхватывает skills автоматически.
