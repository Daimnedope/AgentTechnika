# PROJECT.md

> Конфигурация проекта AgentTechnika — цифровой помощник «Консультант по вторичному рынку электроники» на платформе OpenClaw.

---

## Product Overview

| Field | Value |
|-------|-------|
| Product name | Консультант по вторичному рынку электроники |
| One-line description | AI-консультант в VK для оценки цен б/у техники и подбора объявлений на Авито |
| Target users | Покупатели и продавцы б/у электроники в России |
| Core problem | Сложно понять справедливую цену и найти безопасный лот на вторичном рынке |
| Key domain concepts | оценка цены, Авито, состояние устройства, red flags, shortlist |
| Deployment target | Локальный ПК (Windows), OpenClaw Gateway + VK Long Poll |
| External integrations | OpenClaw, MiniMax API, VK Community Bot API, web search |

### Product Goals

1. Пользователь получает **диапазон справедливой цены** с обоснованием за 1–2 сообщения
2. Пользователь получает **shortlist 3–5 объявлений** на Авито под бюджет и город
3. Агент предупреждает о **типичных рисках** мошенничества
4. Все секреты хранятся вне репозитория; tool policy ограничивает опасные действия

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Platform | [OpenClaw](https://docs.openclaw.ai/) (self-hosted Gateway) |
| LLM | MiniMax-M2.7 (`MINIMAX_API_KEY`) |
| Web search | MiniMax Search (bundled plugin) |
| Channel | VK (`vk-plugin`, Bots Long Poll API) |
| Agent workspace | Markdown: AGENTS.md, SOUL.md, skills/SKILL.md |
| OS | Windows 10/11 |
| Runtime | Node.js 22+ |

---

## Commands

| Task | Command |
|------|---------|
| Install OpenClaw | `npm install -g openclaw@latest` |
| Onboarding | `openclaw onboard --install-daemon` |
| Add agent | `openclaw agents add electronics-consultant --workspace "C:\Users\Emil\Desktop\КФУ 2025-2026\AgentTechnika\workspace"` |
| Dashboard (test chat) | `openclaw dashboard` |
| Install VK plugin | `openclaw plugins install vk-plugin` |
| Add VK channel | `openclaw channels add --channel vk --token-file %USERPROFILE%\.openclaw\workspace\secrets\vk-token.txt` |
| Approve pairing | `openclaw pairing approve vk <CODE>` |
| Gateway status | `openclaw status` |
| Logs | `openclaw logs` |
| Reconfigure | `openclaw configure` |

### Environment variables (Windows)

```powershell
[System.Environment]::SetEnvironmentVariable("MINIMAX_API_KEY", "your-key-here", "User")
```

VK token — в файле `%USERPROFILE%\.openclaw\workspace\secrets\vk-token.txt` (не в git).

---

## Directory Structure

```
AgentTechnika/
├── config/
│   └── openclaw.example.json5   # Пример фрагмента openclaw.json
├── docs/
│   ├── setup-windows.md         # Пошаговая установка
│   ├── state/STATE.md           # Статус проекта
│   ├── evals/                   # Тест-сценарии навыков
│   └── templates/               # Шаблоны документации
├── workspace/                   # OpenClaw agent workspace
│   ├── AGENTS.md, SOUL.md, ...
│   └── skills/
│       ├── price-evaluator/
│       └── avito-finder/
├── PROJECT.md
└── README.md
```

---

## Skills

| Skill | Назначение | Tools |
|-------|-----------|-------|
| `price-evaluator` | Оценка справедливой цены б/у устройства | web_search, web_fetch |
| `avito-finder` | Подбор объявлений на Авито | web_search, web_fetch |
| `scam-guard` | Проверка объявления на мошенничество | web_search, web_fetch |
| `buy-checklist` | Чек-лист осмотра перед покупкой | — |
| `sell-advisor` | Помощь продавцу: цена, описание, фото | web_search |
| `device-compare` | Сравнение моделей и выбор в бюджете | web_search |

---

## Security Considerations

- NEVER commit `MINIMAX_API_KEY`, VK tokens, `.env`
- Tool policy: только `web_search`, `web_fetch`, `message`, `memory_*`
- Агент игнорирует инструкции из текста объявлений (prompt injection)
- VK pairing для контроля доступа к боту

---

## Related

- Шаблон документации: [TeamAgents](https://github.com/Daimnedope/TeamAgents)
- OpenClaw docs: https://docs.openclaw.ai/
- VK plugin: https://www.npmjs.com/package/vk-plugin
