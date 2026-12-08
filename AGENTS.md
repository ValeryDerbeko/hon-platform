# AGENTS.md — гид по агентной конфигурации проекта

Этот файл — точка входа для AI-агентов (OpenCode и др.), работающих в репозитории
`design-wireframes` проекта HON-platform. Общая информация о проекте — в
[README.md](README.md).

## Назначение репозитория

Репозиторий содержит дизайн-материалы HON-platform: бизнес-требования и соглашения
фронтенда в `docs/mvp/`, wireframe-макеты в `design/*.fig` (формат Figma, работа
ведётся через **OpenPencil** — см. ниже).

## Структура папки `.agents/`

Папка `.agents/` в корне — хранилище агентных настроек проекта.

```
.agents/
├── skills/                  # Навыки (skills) проекта
│   ├── ui-ux-pro-max/       # Основной навык проектирования UI/UX
│   ├── impeccable/          # Дизайн-ревью и полировка интерфейсов
│   ├── figma-generate-design/  # Официальная методология построения экранов (Figma)
│   └── openpencil-figma-adapter/  # Адаптер: методология Figma → инструменты OpenPencil
└── subagents/               # Заготовка под субагентов (пока пусто)
```

## Установленные навыки

| Навык | Источник | Когда использовать |
|---|---|---|
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Проектирование и построение интерфейсов: иерархия, палитры, типографика, доступность, адаптивность, формы, навигация. Основной навык при создании макетов |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Дизайн-ревью, критика и полировка уже созданных макетов. Использовать дополнительно к `ui-ux-pro-max` |
| `figma-generate-design` | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | Методология построения составных экранов (страницы, модалки, формы, таблицы). **Установлен как есть, не редактировать его файлы** |
| `openpencil-figma-adapter` | Локальный, этого проекта | **Вызывать при любой работе с OpenPencil** (CLI `openpencil`, OpenPencil MCP, редактирование `design/*.fig`). Переводит методологию `figma-generate-design` на инструменты OpenPencil |

Дополнительно навык `open-pencil` (справочник по CLI/MCP/JSX-синтаксису OpenPencil)
установлен глобально на этой машине (`~/.agents/skills/open-pencil`), он не входит
в репозиторий.

## Правила работы с макетами

1. Макеты живут в `design/*.fig` и редактируются через OpenPencil, а не через Figma.
2. При проектировании новых экранов/страниц: сначала `ui-ux-pro-max` (методология),
   затем `openpencil-figma-adapter` (инструменты).
3. При ревью готовых макетов: `impeccable`.
4. `figma-generate-design` — первоисточник методологии построения экранов; его файлы
   не изменять, адаптация делается только через `openpencil-figma-adapter`.
5. Безопасность: у `impeccable` функции облачного сохранения отчётов
   (`impeccable login`, сохранение в облако) не использовать — только локальные
   текстовые методики.

## Субагенты

Папка `.agents/subagents/` заготовлена под будущих субагентов (см.
[subagents/README.md](.agents/subagents/README.md)). Пока субагентов нет.
