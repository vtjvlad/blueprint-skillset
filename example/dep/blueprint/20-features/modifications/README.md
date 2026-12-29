---
title: Подсистема модификации
source: prompt.md
source_lines: [464, 713]
status: draft
---

# Подсистема модификации файлов

Операции автоматической модификации файлов и проекта. Отдельная подсистема, не относящаяся к анализу.

**По умолчанию Dependra никогда не изменяет файлы.** Модификация — только по явному запросу пользователя.

## Содержание

- [environment-operations.md](example/dep/blueprint/20-features/modifications/environment-operations.md) — установка зависимостей, пакетных менеджеров
- [code-operations.md](example/dep/blueprint/20-features/modifications/code-operations.md) — форматирование, нормализация
- [imports-exports-operations.md](example/dep/blueprint/20-features/modifications/imports-exports-operations.md) — корректировка импортов/экспортов
- [functions-variables-operations.md](example/dep/blueprint/20-features/modifications/functions-variables-operations.md) — функции и переменные
- [comments-operations.md](example/dep/blueprint/20-features/modifications/comments-operations.md) — работа с комментариями
- [other-operations.md](example/dep/blueprint/20-features/modifications/other-operations.md) — расширяемость операций
- [composition.md](example/dep/blueprint/20-features/modifications/composition.md) — комбинирование, переиспользование анализа
- [safety.md](example/dep/blueprint/20-features/modifications/safety.md) — preview, backup, undo, отчёты
- [ai-integration.md](example/dep/blueprint/20-features/modifications/ai-integration.md) — использование ИИ

## Связанные разделы

- [../unified-project-model.md](../unified-project-model.md)
- [../../30-architecture/principles/operation-composition.md](../../30-architecture/principles/operation-composition.md)
