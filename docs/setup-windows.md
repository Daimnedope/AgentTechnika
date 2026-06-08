# Установка OpenClaw + VK на Windows

Пошаговая инструкция для агента «Консультант по вторичному рынку электроники».

## Предварительные требования

- Windows 10/11
- [Node.js 22+](https://nodejs.org/)
- [Git](https://git-scm.com/)
- API-ключ MiniMax
- Сообщество VK с правами на сообщения

---

## Шаг 1. OpenClaw

```powershell
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

На wizard:

| Шаг | Выбор |
|-----|-------|
| Model/Auth | Provider: **minimax**, ключ: `MINIMAX_API_KEY` |
| Model | **MiniMax-M2.7** |
| Web search | **MiniMax Search** |
| Workspace | `C:\Users\Emil\Desktop\КФУ 2025-2026\AgentTechnika\workspace` |

### Переменная окружения MiniMax

```powershell
[System.Environment]::SetEnvironmentVariable("MINIMAX_API_KEY", "ВАШ_КЛЮЧ", "User")
```

Перезапустите терминал после установки.

---

## Шаг 2. Агент и конфигурация

```powershell
openclaw agents add electronics-consultant --workspace "C:\Users\Emil\Desktop\КФУ 2025-2026\AgentTechnika\workspace"
```

Откройте `%USERPROFILE%\.openclaw\openclaw.json` и добавьте/обновите фрагменты из:

`AgentTechnika\config\openclaw.example.json5`

Ключевые поля:

- `agents.list[].model.id` = `MiniMax-M2.7`
- `agents.list[].skills` = `["price-evaluator", "avito-finder"]`
- `tools.allow` — только web + message + memory

Перезапуск Gateway:

```powershell
openclaw gateway restart
```

---

## Шаг 3. Тест в Dashboard (без VK)

```powershell
openclaw dashboard
```

Проверьте запросы из `docs/evals/`:

- «Оцени iPhone 13 128GB, батарея 87%, царапина на экране, Москва, продают за 35000»
- «Подбери ноутбук для учёбы до 40000 руб, Казань, SSD 512+»

---

## Шаг 4. VK-сообщество

1. Создайте сообщество VK
2. **Управление** → **Сообщения** → включите сообщения сообщества
3. **Работа с API** → создайте ключ с правом **Сообщения сообщества**
4. **Long Poll API** → включите, **обязательно** отметьте **«Входящее сообщение»** (`message_new`) — без этого бот молчит при `connected`

---

## Шаг 5. vk-plugin

> **Важно:** `openclaw plugins install vk-plugin` с npm сейчас падает — в пакете нет `dist/`. См. [docs/vk-setup.md](vk-setup.md) для сборки из GitHub.

```powershell
# После сборки из исходников (см. vk-setup.md):
openclaw plugins install C:\Users\Emil\AppData\Local\Temp\openclaw-vkbots-plugin
```

Сохраните токен (только ключ, одна строка):

```powershell
mkdir $env:USERPROFILE\.openclaw\workspace\secrets -Force
notepad $env:USERPROFILE\.openclaw\workspace\secrets\vk-token.txt
```

Подключите канал:

```powershell
openclaw channels add --channel vk --token-file $env:USERPROFILE\.openclaw\workspace\secrets\vk-token.txt
```

---

## Шаг 6. Pairing

1. Напишите боту в VK (личное сообщение сообществу)
2. Получите код привязки
3. В терминале:

```powershell
openclaw pairing approve vk КОД_ИЗ_VK
```

---

## Шаг 7. Routing

Убедитесь, что VK-сообщения идут агенту `electronics-consultant`:

```powershell
openclaw configure
```

Или добавьте в `openclaw.json`:

```json5
bindings: [
  { agentId: "electronics-consultant", channel: "vk" },
],
```

---

## Диагностика

| Команда | Назначение |
|---------|------------|
| `openclaw status` | Статус Gateway и каналов |
| `openclaw logs` | Логи |
| `/verbose on` | В чате — какие tools вызывает агент |
| `/compact` | Сжать длинную сессию (экономия токенов) |

---

## Troubleshooting

**Бот не отвечает в VK**

- Проверьте Long Poll и права токена
- `openclaw status` — канал vk должен быть active
- Pairing выполнен?

**Нет результатов с Авито**

- Avito может блокировать `web_fetch` — агент покажет ссылки из поиска
- Проверьте, что MiniMax Search включён в onboarding

**Высокий расход токенов**

- Используйте MiniMax-M2.7 (не M3)
- `/compact` в длинных диалогах
- Skills ограничены 3 `web_search` за ответ
