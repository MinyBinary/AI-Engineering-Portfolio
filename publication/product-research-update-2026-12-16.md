# Product & Research Update — сокращенная публичная редакция аудита

**Тип:** sanitized extract аудита от 2026-12-16. Редакция от 2026-12-20 сохраняет фактические результаты и исключает внутренние средства разработки и конфиденциальные детали.

Область исходного аудита: обновление Portfolio и 34 allowlist entries.

## Источники

- LAB01.3 — `5d6f3a2d200888dcb0bb19538576211201fed4ad`;
- LAB01.4 — `6759a1c1bc26ad95a150e05f0b252d2369e83c19`;
- LAB02 — `c7a17fa4c8e44cd29d33a78af40979151a91c342`;
- LAB02 Corrective — `6fe60cad81f40fab4e7bed6d9205edfdc26e316b`;
- LAB03 — `0399434fa4270ac2b6482f202f62a613e154af57`.

Дополнительно сверены `metrics.py`, `exercises.py`, спецификация, catalog и browser acceptance. Конфиденциальные задания и производные результаты не использовались. Последующий deployment-этап не начинался.

## Проверка фактических данных

| Утверждение | Первичное доказательство | Результат |
|---|---|---|
| VPS jobs и failures | `resources_all_jobs`: 1,037 total / 0 failed | PASS |
| Frozen gates | 29 entries `gate_results`, все `passed` | PASS |
| Warm p50 30 s | Первичные aggregates: 2,671522 / 8,185185 / 11,253486 | PASS, округлено до 2,672 / 8,185 / 11,253 |
| VPS environment | Ubuntu 24.04, 2 vCPU, 4 GB RAM, 40 GB NVMe | PASS |
| Sustained | 596 + 215 + 159 jobs в трех окнах по 1800 секунд | PASS |
| LAB02 initial | 148 passed; browser acceptance успешна | PASS |
| LAB02 Corrective | 158 passed, 28 browser checks; input SHA-256 reference binding | PASS |
| LAB03 regression | 173 passed, 4 deselected; strict specification valid | PASS |
| LAB03 tasks | 14 завершенных implementation checkboxes | PASS |
| LAB03 browser | 24/24 checks `passed`; fake media disclosure сохранен | PASS |
| LAB03 real ASR | 6 succeeded: 3 activity modes × 2 model IDs, один input SHA-256 | PASS |
| Catalog | 8 категорий, 80 уникальных ID и текстов; 20 заданий со spoken variants | PASS |

Показатели этапов представлены отдельно. Шесть LAB03-экспериментов названы функциональной приемкой. VPS runner не назван production web load test.

## Проверка изображений

Все четыре PNG побайтно совпадали с LAB03 commit и не имели текстовых или EXIF-метаданных.

| Публичный файл | Исходный LAB03 screenshot | SHA-256 |
|---|---|---|
| `01-main-screen.png` | `01-free-ready.png` | `99d7bb438feb986925422ec90d3c6cd48f254134660e54e5c9396b7e6086315e` |
| `02-dictation.png` | `04-catalog-result.png` | `d55009d1bc66ab15715ece9ef9d9b4c9489b7eb4f2b27f8963dc927103f06da5` |
| `03-recognition-result.png` | `02-free-gigaam.png` | `f193d310367fc3d2abf35294ff4e320bf9214e99ab9f1a0b13b73424d31dd84a` |
| `04-mobile-result.png` | `10-mobile-result.png` | `9c65dcdc515d6cbf3111aef03318853b7005370057f1f3c9322268b0eaadb832` |

Визуальный просмотр подтвердил отсутствие локальных путей, персональных данных и инфраструктурных идентификаторов. FLEURS-текст сопровождался атрибуцией Google FLEURS CC BY 4.0. Пользовательское аудио не публиковалось.

## Documentation и publication gate

- 42 относительные ссылки, включая пять image links, разрешались в существующие файлы.
- README workflow Mermaid и KidSpeech architecture Mermaid отрендерены и визуально проверены.
- QUIK Robot и исторический Study #001A corrective не изменялись.
- Первоначальный audit сохранялся; расширение screenshots зафиксировано в publication policy и allowlist.

Проверены абсолютные пути, email, operational hosts/accounts, IP/hostname, SSH-реквизиты, стоимость, credentials, private URLs и необработанные JSON. Внешние URL ограничены публичными страницами моделей и FLEURS. Обязательные лицензионные уведомления сохранены.

## Сознательно исключенные материалы

- конфиденциальные задания и производные результаты;
- последующий public interactive deployment;
- operational identifiers, SSH/account details и стоимость;
- исходники, Git history, runtime и необработанные JSON;
- пользовательское аудио и model weights;
- утверждения production readiness, public interactive ASR, native streaming, завершенного A/B constructor, физической microphone acceptance и Raspberry Pi deployment.

## Pre-commit status

Working tree содержал 34 разрешенных файла. Secret/IP scans, allowlist/staged comparison и `git diff --check` прошли. Anonymous README/images/new documents были проверены после push. Текущая редакция дерева и новые ограничения зафиксированы отдельным аудитом.
