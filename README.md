# AgentTechnika

Цифровой помощник **«Консультант по вторичному рынку электроники»** — AI-агент на платформе [OpenClaw](https://docs.openclaw.ai/), доступный через мессенджер **ВКонтакте**.

## Возможности

- **Оценка цены** — справедливый диапазон для б/у техники
- **Подбор на Авито** — shortlist объявлений под бюджет и город
- **Проверка на мошенничество** — анализ подозрительных объявлений
- **Чек-лист покупки** — что проверить при осмотре
- **Помощь продавцу** — цена, текст и фото для объявления
- **Сравнение моделей** — что выбрать в бюджете

## Стек

| Компонент | Технология |
|-----------|------------|
| Платформа | OpenClaw (self-hosted, Windows) |
| Модель | MiniMax-M2.7 |
| Канал | VK (`vk-plugin`) |
| Навыки | 6 кастомных skills (см. `workspace/skills/`) |

## Быстрый старт

1. Установите [Node.js 22+](https://nodejs.org/)
2. Следуйте инструкции: [docs/setup-windows.md](docs/setup-windows.md)
3. Протестируйте в Dashboard: `openclaw dashboard`
4. Подключите VK ([docs/vk-setup.md](docs/vk-setup.md)) и напишите боту
5. Как устроено и перенос на другой ПК — [docs/how-it-works-and-deploy.md](docs/how-it-works-and-deploy.md)

## Структура проекта

```
workspace/          ← OpenClaw agent workspace (личность + skills)
config/             ← Пример openclaw.json
docs/               ← Установка, eval-сценарии, статус
PROJECT.md          ← Полное описание продукта и команд
```

## Документация

- [PROJECT.md](PROJECT.md) — продукт, команды, безопасность
- [docs/setup-windows.md](docs/setup-windows.md) — пошаговая установка
- [docs/state/STATE.md](docs/state/STATE.md) — текущий статус настройки
- [config/openclaw.example.json5](config/openclaw.example.json5) — пример конфигурации

## Секреты

**Не коммитьте** API-ключи. Храните:

- `MINIMAX_API_KEY` — переменная окружения Windows
- VK token — `%USERPROFILE%\.openclaw\workspace\secrets\vk-token.txt`

## Лицензия

Учебный проект (КФУ 2025–2026).
