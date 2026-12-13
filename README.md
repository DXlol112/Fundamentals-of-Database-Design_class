# Основы проектирования баз данных

Этот репозиторий заменяет тетрадь: здесь собраны конспекты занятий, домашние работы и материалы по предмету **«Основы проектирования баз данных»**.

## Оглавление

| Занятие | Конспект | Домашняя работа |
| :---: | --- | --- |
| 1 | — | [Домашнее задание № 1](lesson_01/hw/hw_01.md) |
| 2 | — | [Домашнее задание № 2 — PostgreSQL и pgAdmin](lesson_02/hw/install-PostgreSQL.md) |
| 3 | — | [Домашнее задание № 3 — Основы баз данных](lesson_03/hw/hw-03.md) |
| 4 | — | [Домашняя работа № 4 — Взаимосвязи и реляционные модели](lesson_04/hw/hw.md) |
| 5 | [Этап 1 — Сбор и анализ требований](lesson_05/class/stage-1-requirements.md) | [Стоматологическая клиника — этап 1](lesson_05/hw/stage-1.md) |
| 6 | [Этап 2 — Концептуальное проектирование](lesson_06/class/stage-2-conceptual-design.md) | [Стоматологическая клиника — этап 2](lesson_06/hw/stage-2.md) |
| 7 | [Этап 3 — Логическое проектирование](lesson_07/class/stage-3-logical-design.md) | [Стоматологическая клиника — этап 3](lesson_07/hw/stage-3.md) |
| 8 | [Этап 4 — Физическое проектирование](lesson_08/class/stage-4-physical-design.md) | [Стоматологическая клиника — этап 4](lesson_08/hw/stage-4.md) |
| 9 | [Этап 5 — Реализация](lesson_09/class/stage-5-implementation.md) | [Стоматологическая клиника — этап 5](lesson_09/hw/stage-5.md) |

[Требования к проекту](.github/assignment/project-requirements.md)

## Структура

```text
.
├── .github/
│   ├── assets/
│   │   ├── lesson_01/
│   │   │   └── .gitkeep
│   │   ├── lesson_02/
│   │   │   ├── 00-intsalling.png
│   │   │   ├── 01-tree.png
│   │   │   ├── 02-create-db.png
│   │   │   ├── 03-create-table.png
│   │   │   ├── 04-auto-increment.png
│   │   │   ├── 05-add-records.png
│   │   │   ├── 06-edit-record.png
│   │   │   ├── 07-delete-record.png
│   │   │   └── 08-create-second-table.png
│   │   ├── lesson_03/
│   │   │   ├── groups-table.png
│   │   │   ├── students-table-keys.png
│   │   │   └── students-table.png
│   │   ├── lesson_06/
│   │   │   ├── library-p01-diagram-1.png
│   │   │   ├── stage-2-er.png
│   │   │   ├── theory-p03-diagram-1.png
│   │   │   ├── theory-p05-diagram-1.png
│   │   │   ├── theory-p05-diagram-2.png
│   │   │   ├── theory-p05-diagram-3.png
│   │   │   └── theory-p07-diagram-1.png
│   │   ├── lesson_07/
│   │   │   ├── library-p05-diagram-1.png
│   │   │   ├── stage-3-er.svg
│   │   │   ├── theory-p10-diagram-1.png
│   │   │   ├── theory-p10-diagram-2.png
│   │   │   └── theory-p10-diagram-3.png
│   │   └── lesson_09/
│   │       ├── stage-5-database-created.png
│   │       ├── stage-5-ddl-success.png
│   │       ├── stage-5-doctor-appointments.png
│   │       ├── stage-5-erd-table-layout.png
│   │       ├── stage-5-erd.png
│   │       ├── stage-5-error-check.png
│   │       ├── stage-5-error-foreign-key.png
│   │       ├── stage-5-error-overlap.png
│   │       ├── stage-5-error-unique.png
│   │       ├── stage-5-free-appointment-slots.png
│   │       ├── stage-5-material-stock.png
│   │       ├── stage-5-patients.png
│   │       ├── stage-5-procedure-cost.png
│   │       ├── stage-5-query-tool.png
│   │       ├── stage-5-row-counts.png
│   │       └── stage-5-tables.png
│   ├── assignment/
│   │   └── project-requirements.md
│   ├── data/
│   │   └── lesson_03/
│   │       └── Дз-бд.xlsx
│   └── templete/
│       ├── stage-1-library.md
│       ├── stage-2-library.md
│       ├── stage-3-library.md
│       ├── stage-4-library.md
│       └── stage-5-library.md
├── lesson_01/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw_01.md
├── lesson_02/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── install-PostgreSQL.md
├── lesson_03/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw-03.md
├── lesson_04/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw.md
├── lesson_05/
│   ├── class/
│   │   └── stage-1-requirements.md
│   └── hw/
│       └── stage-1.md
├── lesson_06/
│   ├── class/
│   │   └── stage-2-conceptual-design.md
│   └── hw/
│       └── stage-2.md
├── lesson_07/
│   ├── class/
│   │   └── stage-3-logical-design.md
│   └── hw/
│       └── stage-3.md
├── lesson_08/
│   ├── class/
│   │   └── stage-4-physical-design.md
│   └── hw/
│       └── stage-4.md
├── lesson_09/
│   ├── class/
│   │   └── stage-5-implementation.md
│   └── hw/
│       └── stage-5.md
├── .gitignore
├── LICENSE.md
└── README.md
```
