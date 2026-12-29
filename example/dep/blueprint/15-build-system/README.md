---
title: Build System
source: prompt.md
source_lines: [2083, 2436]
status: draft
---

# Build System

Система сборки Dependra: компиляция, проверка, упаковка и публикация компонентов проекта.

## Содержание раздела

- [README.md](example/dep/blueprint/15-build-system/README.md) — назначение (из prompt.md)
- [monorepo-structure.md](example/dep/blueprint/15-build-system/monorepo-structure.md) — структура каталогов монорепозитория
- [build-stages.md](example/dep/blueprint/15-build-system/build-stages.md) — этапы сборки (Clean → Publish)
- [build-graph.md](example/dep/blueprint/15-build-system/build-graph.md) — граф зависимостей пакетов
- [incremental-build.md](example/dep/blueprint/15-build-system/incremental-build.md) — инкрементальная сборка
- [artifacts.md](example/dep/blueprint/15-build-system/artifacts.md) — артефакты сборки
- [module-build.md](example/dep/blueprint/15-build-system/module-build.md) — независимая сборка модулей
- [task-system.md](example/dep/blueprint/15-build-system/task-system.md) — декларативный граф задач
- [build-profiles.md](example/dep/blueprint/15-build-system/build-profiles.md) — профили сборки
- [monorepo.md](example/dep/blueprint/15-build-system/monorepo.md) — управление монорепозиторием
- [release-system.md](example/dep/blueprint/15-build-system/release-system.md) — система релизов
- [development-workflow.md](example/dep/blueprint/15-build-system/development-workflow.md) — цикл локальной разработки

## Назначение

Система сборки Dependra отвечает за компиляцию, проверку, упаковку и публикацию всех компонентов проекта. Build System должна обеспечивать воспроизводимую сборку, инкрементальную и параллельную сборку, единый процесс разработки и CI/CD.

## Связанные разделы

- [../30-architecture/requirements/project-structure.md](../30-architecture/requirements/project-structure.md)
- [../80-roadmap/README.md](../80-roadmap/README.md)
