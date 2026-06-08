# Статус проекта AgentTechnika

Обновлено: 2026-06-06

## Готово

- [x] Workspace: IDENTITY.md, SOUL.md, AGENTS.md, TOOLS.md, USER.md
- [x] Skill `price-evaluator` + reference.md (коэффициенты состояния)
- [x] Skill `avito-finder`
- [x] Skill `scam-guard` + checklist.md
- [x] Skill `buy-checklist` + checklists.md
- [x] Skill `sell-advisor`
- [x] Skill `device-compare`
- [x] Пример конфигурации `config/openclaw.example.json5`
- [x] Eval-сценарии в `docs/evals/`
- [x] Документация: README, PROJECT.md, setup-windows.md
- [x] `openclaw setup` — workspace привязан к `~/.openclaw/openclaw.json`
- [x] Агент `electronics-consultant` создан (MiniMax-M2.7)
- [x] Skills обнаружены OpenClaw (`openclaw skills list` → ready)
- [x] Tool policy в `openclaw.json` (web + message + memory)

## Требует действий на вашем ПК

- [ ] Задать `MINIMAX_API_KEY` в переменных окружения Windows (сейчас не задан)
- [ ] `openclaw configure --section model` — привязать MiniMax auth
- [ ] `openclaw onboard --install-daemon` или `openclaw gateway start` — запустить Gateway
- [x] Установить `vk-plugin` (сборка из GitHub — npm без dist)
- [x] VK token в secrets, канал добавлен
- [x] `openclaw agents bind electronics-consultant vk` — routing VK → агент
- [x] Gateway: VK ON, connected
- [x] Pairing: vk user 228380692 одобрен
- [ ] Smoke-тест в VK (оценка цены / подбор на Авито)

## Следующий шаг

```powershell
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

См. [setup-windows.md](../setup-windows.md).
