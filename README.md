# Blueprint Skillset

[Blueprint](blueprint/SKILL.md) собирает требования, решения и план разработки в `.dep/.blueprint/`.
[Project Docs](project-docs/SKILL.md) оформляет рабочую спецификацию в `docs/` и историю решений, этапы и задачи в `handbook/`.

## Пример Dependra

Начните с [Blueprint](blueprint/example/.dep/.blueprint/README.md), затем откройте
[рабочую спецификацию](blueprint/example/docs/README.md) и [handbook](blueprint/example/handbook/README.md).
[Трассировка](blueprint/example/handbook/roadmap/traceability.md) связывает требования с контрактами, критериями приёмки и задачами.

Проверка структуры примера из корня репозитория

```sh
python3 project-docs/scripts/check_docs.py --root blueprint/example
```
