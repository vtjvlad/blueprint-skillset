---
title: TUI-приложение
source: prompt.md
source_lines: [1686, 1918]
status: draft
---

# TUI-приложение

Дополнительный консольный интерфейс на базе ядра Dependra. Не заменяет CLI.

## Содержание

- [architecture-principle.md](example/dep/blueprint/50-user/tui/architecture-principle.md) — единое API ядра, без дублирования логики
- [capabilities.md](example/dep/blueprint/50-user/tui/capabilities.md) — доступ ко всем возможностям CLI
- [navigation.md](example/dep/blueprint/50-user/tui/navigation.md) — дерево каталогов, граф зависимостей
- [results-view.md](example/dep/blueprint/50-user/tui/results-view.md) — таблицы, панели, сворачиваемые разделы
- [operations.md](example/dep/blueprint/50-user/tui/operations.md) — запуск анализа и модификаций
- [configurator.md](example/dep/blueprint/50-user/tui/configurator.md) — встроенный конфигуратор
- [results-management.md](example/dep/blueprint/50-user/tui/results-management.md) — работа с результатами
- [output-presentation.md](example/dep/blueprint/50-user/tui/output-presentation.md) — представление вывода
- [results-saving.md](example/dep/blueprint/50-user/tui/results-saving.md) — сохранение результатов
- [interface-concept.md](example/dep/blueprint/50-user/tui/interface-concept.md) — минималистичный отзывчивый UI
- [api-usage.md](example/dep/blueprint/50-user/tui/api-usage.md) — только публичное API
- [future-interfaces.md](example/dep/blueprint/50-user/tui/future-interfaces.md) — Web UI, REST API, IDE plugins

## Связанные разделы

- [../cli-flags.md](../cli-flags.md)
- [../../35-configurations/tui-future.md](../../35-configurations/tui-future.md)
