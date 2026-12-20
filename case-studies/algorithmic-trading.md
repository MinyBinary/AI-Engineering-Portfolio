# QUIK Robot — Algorithmic Trading System

**Тип:** sanitized case-study synthesis. Публикуются только архитектура и результаты инженерных проверок. Торговые алгоритмы, параметры, финансовые результаты, живые журналы и execution-механизмы исключены.

## Инженерная задача

Развивать многокомпонентную систему, связанную с локальным терминалом QUIK, при длительном цикле исследований и высокой цене ошибки состояния. Основная сложность — согласованность external callbacks, durable state, исторического replay, риск-ограничений и действий HS Broker.

## Общая архитектура

- Python asyncio runtime и интеграция с QUIK через QuikPy.
- Отдельные границы для market/event ingestion, чистых вычислений, broker adapter, position/risk, persistence и operations.
- Единый broker boundary для внешних действий; чистые функции отделены от I/O.
- Durable identity и append-only журналы для восстановления цепочки событий.
- Startup reconciliation, fail-closed обработка неопределенных состояний и non-destructive restart.
- Watchdog, heartbeat, connection monitoring и operational notifications.
- Historical replay и shadow observation как отдельные исследовательские контуры.

Проверенное дерево подтверждает Python/QUIK/QuikPy integration. Отдельная Lua-реализация в нем не найдена, поэтому Lua не включается в заявляемый стек кейса.

## Исследовательская разработка

Работы получают последовательные Study IDs. Для исследований фиксируются frozen archive, data lineage, causal chronology, независимые окна, holdout и машинные результаты. LIVE и HISTORICAL_REPLAY рассматриваются как разные источники доказательств.

Перед внедрением проверяется не только предметный результат, но и воспроизводимость baseline. В одном sanitized примере corrective validation обнаружила дефекты replay, изменила объяснение результата и оставила кандидата за frozen decision gate.

[Sanitized research protocol](../research/experiment-protocol.md)

## Адаптивные механизмы и надежность

Adaptive layer формирует рекомендации на основе зафиксированных окон и guards. Изменение профиля проходит register/approve/apply lifecycle, фиксируется durable transition и имеет rollback path. Применение решения остается за HS Broker.

- ownership и reconciliation отделяют состояние системы от внешних наблюдений;
- unknown/ambiguous состояния требуют разрешения, а не догадки;
- transient runtime восстанавливается из сохраненных identity и журналов;
- риск-ограничения размещены на отдельных границах и действуют независимо от исследовательских рекомендаций;
- characterization tests фиксируют поведение до refactoring;
- offline tests перенаправляют production paths во временную изоляцию.

## Результаты проверок

Главный результат AI Subscriber и AI Publisher — воспроизводимые research reports, diff и повторные профильные tests. В Study #190 повторная проверка выявила завышенный leave-one-out вывод; отдельный commit `c68d9120` исправил report. Это пример независимой проверки фактического смысла self-reported результата.

## Личный вклад Артура

Как HS Broker Артур задавал предметные гипотезы, допустимый риск, приоритеты исследований и границы production-изменений. Он выбирал архитектурные направления, утверждал переходы между replay/shadow/live этапами и принимал решения по результатам независимых проверок. AI Subscriber выполнял код, replay-анализ, тесты и документацию.

## Ограничения публичного примера

Кейс не содержит оценки доходности и не раскрывает воспроизводимую торговую систему. Наличие production-контуров в исходном проекте не используется как доказательство финансового результата.
