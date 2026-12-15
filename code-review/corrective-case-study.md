# Study #001A — implementation → independent review → corrective → acceptance

**Тип:** case-study synthesis по OpenSpec, research report и Git history MyAudioProject.

## Задача

Зафиксировать ASR baseline в OpenSpec и добавить неразрушающий Environment Preflight с режимами QUICK/FULL, единым exit code и машинно-читаемым JSON.

## Что определил человек

- место Study #001A в дорожной карте;
- неизменность исторических результатов Study #001 и исходных WAV;
- отсутствие переустановки окружения и автоматического исправления зависимостей;
- обязательное независимое ревью до archive/merge;
- финальное acceptance-решение.

## Что выполнили агенты

1. Architect/Implementation Agent подготовил OpenSpec change и реализацию preflight.
2. Implementation Agent добавил тесты, QUICK/FULL JSON и research report.
3. Independent GPT reviewer проверил реализацию и сформировал corrective findings.
4. Implementation Agent исправил замечания, добавил regression tests и повторил проверки.
5. После независимого approval change был архивирован и интегрирован.

## Git evidence

| SHA | Этап |
|---|---|
| `e86b95fa9a0a7c3221bbed1d1f43fbb08807ee48` | OpenSpec plan |
| `8dbaeec155962718024cc02b4f25e45499863995` | Implementation |
| `893defede1e0330fc83987d95fb5ad1f45df7d08` | Final review corrections |
| `2e6e3af7108248da2b8be4806ac45378917513d7` | Archive/sync |
| `eeddf6835e0f448cf950c5629bfa6ad4b24eef66` | Merge |

## Review findings и corrective

### 1. Дорожная карта

Требовалось восстановить утвержденную оператором последовательность исследований и оставить clean-environment reproduction отдельной инфраструктурной задачей. OpenSpec и backlog были приведены к этому решению.

### 2. Таймауты диагностических subprocess

Для внешних диагностических команд добавлены ограничения времени. Timeout сохраняется в JSON вместе с причиной и доступным stdout/stderr; добавлен regression test.

### 3. Поврежденный или отсутствующий manifest

FULL должен сохранять diagnostic JSON, пропускать модели и возвращать ненулевой exit code для отсутствующего, пустого и поврежденного манифеста. Все три сценария покрыты regression tests.

### 4. Опасный output path

`--output` внутри исторических результатов или исходных аудио отклоняется до проверок и записи. Тесты подтверждают ненулевой exit code и неизменность целевых файлов.

Исправления реализованы отдельным commit `893defe`; раздел 6 в [tasks.md](../openspec/examples/study-001a/tasks.md) является фактическим чек-листом этого corrective.

## Повторная проверка

- `python -m pytest -q`: **55 passed, 2 deselected**.
- Strict OpenSpec validation: **valid**.
- QUICK: exit `0`, 7/7 checks passed, model smoke отсутствует.
- FULL: exit `0`, 9/9 обязательных проверок и smoke passed.
- Heavy: 2 реальных model smoke passed.
- SHA-256 всех восьми файлов Study #001 results совпали до и после QUICK/FULL.
- Первый failed QUICK из-за наследования environment marker в test fixtures сохранен в research archive; после исправления fixture повторный запуск прошел.

## Решение

Независимое финальное GPT review пройдено. Оператор принял результат; change архивирован и влит в `main`. **ACCEPT** относится к конкретной исправленной версии, а не к исходному implementation commit.

## Почему это демонстрирует процесс

Review выявил конкретные пробелы, corrective превратил их в требования и regression tests, а повторная приемка использовала машинные доказательства и новый SHA. Цепочка решений восстанавливается без доступа к исходному коду.
