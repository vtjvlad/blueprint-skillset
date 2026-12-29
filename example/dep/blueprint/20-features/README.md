---
title: Функционал
source: prompt.md
source_lines: [167, 713]
status: draft
---

# Функционал (то, что видит пользователь)

Dependra (fds) — утилита для получения и отображения расширенной информации о файле. Основа — анализ и удобное отображение зависимостей.

Все операции максимально независимы и комбинируемы: отдельно, совместно или как часть заранее определённого набора действий.

## Общие документы

- [priority-tags.md](example/dep/blueprint/20-features/priority-tags.md) — внутренние теги приоритета (-B, -M, -U, -P, -D, -F, -I)
- [operations-principles.md](example/dep/blueprint/20-features/operations-principles.md) — принципы независимости операций
- [unified-project-model.md](example/dep/blueprint/20-features/unified-project-model.md) — единая модель проекта

## Анализ файла

| Тег | Раздел |
|-----|--------|
| B | [basic-file-information---B/](example/dep/blueprint/20-features/basic-file-information---B/README.md) — базовая информация |
| B | [additional-file-information---B/](example/dep/blueprint/20-features/additional-file-information---B/README.md) — дополнительная информация |
| P | [file-environment-analysis---P/](example/dep/blueprint/20-features/file-environment-analysis---P/README.md) — окружение файла |
| U | [file-operations---U/](example/dep/blueprint/20-features/file-operations---U/README.md) — операции с файлами |
| M | [import-export-analysis---M/](example/dep/blueprint/20-features/import-export-analysis---M/README.md) — импорты и экспорты |
| M | [dependency-analysis---M/](example/dep/blueprint/20-features/dependency-analysis---M/README.md) — отображение зависимостей |
| M | [exported-entities---M/](example/dep/blueprint/20-features/exported-entities---M/README.md) — экспортируемые сущности |
| D | [validation---D/](example/dep/blueprint/20-features/validation---D/README.md) — проверка корректности |
| P | [commands---P/](example/dep/blueprint/20-features/commands---P/README.md) — доступные команды |
| U | [runtime-dependency-analysis---U/](example/dep/blueprint/20-features/runtime-dependency-analysis---U/README.md) — зависимости запуска |
| P | [environment-validation---P/](example/dep/blueprint/20-features/environment-validation---P/README.md) — проверка окружения |
| F | [code-quality-analysis---F/](example/dep/blueprint/20-features/code-quality-analysis---F/README.md) — качество кода |
| E | [visualization---E/](example/dep/blueprint/20-features/visualization---E/README.md) — визуализация |
| U | [metadata---U/](example/dep/blueprint/20-features/metadata---U/README.md) — метаданные |

## Модификация файлов

- [modifications/](example/dep/blueprint/20-features/modifications/README.md) — подсистема модификации (отдельно от анализа)
- [file-enhancement-functions---E--I--F/](example/dep/blueprint/20-features/file-enhancement-functions---E--I--F/README.md) — обзор функций усовершенствования

## Связанные разделы

- [../50-user/cli-flags.md](../50-user/cli-flags.md) — флаги CLI
- [../40-development-guidelines/analysis-levels.md](../40-development-guidelines/analysis-levels.md) — уровни анализа
