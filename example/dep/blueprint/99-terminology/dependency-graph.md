---
title: Граф зависимостей (Dependency Graph)
source: prompt.md
source_lines: [2530, 2533]
status: draft
---

# Граф зависимостей (Dependency Graph)

Граф зависимостей (Dependency Graph)
Ориентированный граф, отображающий связи между сущностями проекта. Вершинами графа являются файлы, модули или символы. Ребра графа описывают существующие зависимости между ними.
Граф используется для анализа архитектуры, поиска циклических зависимостей, оценки влияния изменений и визуализации структуры проекта.
Граф зависимостей строится на основе данных из Единой модели проекта, Семантической модели, AST, LSP и Индекса символов. Он особенно важен для Диагностики и Рефакторинга, поскольку позволяет оценивать последствия изменений.

## Связанные разделы

- [unified-project-model.md](example/dep/blueprint/99-terminology/unified-project-model.md)
- [dependency.md](example/dep/blueprint/99-terminology/dependency.md)
- [import.md](example/dep/blueprint/99-terminology/import.md)
- [export.md](example/dep/blueprint/99-terminology/export.md)
