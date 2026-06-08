# VK: как устроена интеграция

## Схема

```mermaid
flowchart LR
    User[Пользователь VK] -->|ЛС сообществу| VKAPI[VK Long Poll API]
    VKAPI --> Plugin[vk-plugin]
    Plugin --> Gateway[OpenClaw Gateway :18789]
    Gateway --> Route[bindings: vk → electronics-consultant]
    Route --> Agent[Агент + workspace]
    Agent --> MiniMax[MiniMax M3]
    Agent --> Skills[6 skills]
    MiniMax --> WebSearch[web_search]
    Agent -->|Ответ текстом| Plugin
    Plugin -->|messages.send| VKAPI
    VKAPI --> User
```

## Компоненты

| Часть | Где живёт | Зачем |
|-------|-----------|-------|
| **Сообщество VK** | vk.com | Точка входа для пользователей |
| **Токен группы** | `%USERPROFILE%\.openclaw\workspace\secrets\vk-token.txt` | Доступ к API сообщений |
| **vk-plugin** | `%USERPROFILE%\.openclaw\extensions\vk\` | Long Poll + отправка ответов |
| **Gateway** | Windows Scheduled Task, порт 18789 | Фоновый процесс OpenClaw |
| **bindings** | `openclaw.json` | Маршрут: канал `vk` → агент `electronics-consultant` |
| **workspace** | `AgentTechnika/workspace/` | Личность, правила, skills |

## Long Poll: обязательно `message_new`

В настройках сообщества **Управление → Работа с API → Long Poll API** должно быть включено событие **Входящее сообщение** (`message_new`).

Если бот молчит, а `openclaw channels status` показывает `connected` — часто `message_new` выключен. Проверка через API:

```powershell
# message_new должен быть 1, не 0
node -e "const fs=require('fs');const t=fs.readFileSync(process.env.USERPROFILE+'/.openclaw/workspace/secrets/vk-token.txt','utf8').trim();fetch('https://api.vk.com/method/groups.getLongPollSettings?access_token='+t+'&v=5.131&group_id=ВАШ_GROUP_ID').then(r=>r.json()).then(j=>console.log('message_new:',j.response?.events?.message_new))"
```

Включить программно (если есть право `manage` у токена):

```powershell
node -e "const fs=require('fs');const t=fs.readFileSync(process.env.USERPROFILE+'/.openclaw/workspace/secrets/vk-token.txt','utf8').trim();const g=ВАШ_GROUP_ID;fetch('https://api.vk.com/method/groups.setLongPollSettings?access_token='+t+'&v=5.131&group_id='+g+'&enabled=1&api_version=5.199&message_new=1').then(r=>r.json()).then(console.log)"
```

После изменения — `openclaw gateway restart`.

## Pairing (безопасность)

По умолчанию бот **не отвечает незнакомым** пользователям, пока вы не одобрите их:

1. Напишите боту в личку сообщества (кнопка «Написать сообщение»)
2. Бот пришлёт **код привязки**
3. В терминале:

```powershell
openclaw pairing approve vk КОД_ИЗ_VK
```

После одобрения диалог работает как обычный чат.

## Команды диагностики

```powershell
openclaw status              # VK: ON, OK
openclaw channels status     # connected, token:configFile
openclaw pairing list vk     # ожидающие коды
openclaw logs --follow       # живые логи
```

## Установка vk-plugin (обход бага npm)

Пакет `vk-plugin@2026.1.1` на npm **без скомпилированного JS**. Сборка из исходников:

```powershell
git clone https://github.com/Perevalov/openclaw-vkbots-plugin.git $env:TEMP\openclaw-vkbots-plugin
cd $env:TEMP\openclaw-vkbots-plugin
# tsconfig.build.json: noEmit false, outDir dist (уже в репо после первой настройки)
npm install
npx tsc -p tsconfig.build.json
# В package.json: openclaw.extensions → ./dist/index.js, setupEntry → ./dist/setup-entry.js
openclaw plugins install $env:TEMP\openclaw-vkbots-plugin
openclaw channels add --channel vk --token-file $env:USERPROFILE\.openclaw\workspace\secrets\vk-token.txt
openclaw agents bind --agent electronics-consultant --bind vk
openclaw gateway restart
```
