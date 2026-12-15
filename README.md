# AI Engineering Portfolio — Артур

**Human-directed, research-driven, spec-governed AI-assisted engineering.**

Портфолио показывает, как я организую разработку сложных систем с AI-агентами: от постановки гипотезы и спецификации до реализации, независимого ревью и корректировок. В центре — управляемый человеком инженерный процесс и проверяемые артефакты двух реальных проектов.

## English summary

I design and supervise AI-assisted engineering workflows for research-heavy software. My role covers goals, domain hypotheses, constraints, architecture decisions, roadmap approval and final acceptance; implementation agents develop code, tests, experiments and documentation. This portfolio contains sanitized evidence of OpenSpec planning, reproducible ASR benchmarks, staged research gates, delegated agent work and independent corrective review.

## Компетенции

- проектирование human-in-the-loop workflows для coding и research agents;
- Research-Driven Development с заранее заданными decision gates;
- Spec-Driven Development с OpenSpec: proposal → design → tasks → spec delta;
- воспроизводимые эксперименты, benchmarking и машинно-читаемые результаты;
- автоматизированные quality gates, regression tests и corrective workflow;
- разделение задач между главным агентом, субагентами и независимым reviewer;
- Python-интеграции, локальный inference, состояние, надежность и observability.

## Схема работы

```mermaid
flowchart TD
    H["Human / Project Owner<br/>цели, гипотезы, ограничения, приемка"]
    A["Architect / Reviewer Agent<br/>альтернативы, протокол, спецификация"]
    I["Implementation Agent<br/>код, тесты, эксперименты, документация"]
    V["Independent Audit Agent<br/>проверка доказательств и требований"]
    D{"Decision gate"}
    H --> A --> I --> V --> D
    D -->|"ACCEPT / CONTINUE"| H
    D -->|"REVISE"| I
    D -->|"STOP"| H
```

Координация идет через версионируемые артефакты: `AGENTS.md`, канонический backlog, OpenSpec change, конфигурацию эксперимента, JSON/CSV-результаты, отчет ревью и commit SHA. Подробнее: [Multi-agent development](workflows/multi-agent-development.md) и [Research & review cycle](workflows/research-and-review-cycle.md).

## Research-Driven и Spec-Driven Development

**Research-Driven Development** начинает работу с проверяемой гипотезы. Протокол фиксирует данные, метрики, правила нормализации, ограничения и условия `CONTINUE / REVISE / STOP` до дорогой реализации. Отрицательный результат сохраняется и может закрыть направление.

**Spec-Driven Development** переводит согласованное решение в требования и сценарии приемки. OpenSpec отделяет действующие требования от предлагаемого изменения; реализация, независимое ревью и архивация связаны конкретными коммитами.

[Sanitized research protocol](research/experiment-protocol.md) · [Завершенный OpenSpec change](openspec/examples/study-001a/README.md) · [Quality gates](workflows/quality-gates.md)

## Инженерные кейсы

### KidSpeech — Speech Engineering Lab

Локальная лаборатория русского ASR и исследовательский контур для образовательного робота. Реализованы единый audio ingress, адаптеры GigaAM и faster-whisper, WER/CER/RTF, раздельные замеры загрузки и инференса, RSS, model cache с Cold/Warm, JSON/CSV-результаты и browser acceptance.

В опубликованном пилоте обе модели обработали 12/12 записей. Малый набор FLEURS используется как инженерный baseline; качество на детской речи и промышленная готовность по нему не оцениваются.

[Кейс KidSpeech](case-studies/kidspeech.md) · [Benchmark и ограничения](research/benchmark-example/README.md)

### QUIK Robot — Algorithmic Trading System

Многокомпонентная Python/QUIK-система с историческим replay, адаптивными рекомендациями, durable state, reconciliation, мониторингом и operator-gated риск-контуром. Публичный кейс описывает только архитектуру и исследовательский процесс; стратегии, параметры, финансовые результаты и execution-детали исключены.

[Кейс Algorithmic Trading](case-studies/algorithmic-trading.md)

## Наиболее показательные артефакты

1. [Реальный AGENTS.md проекта KidSpeech](agent-configs/selected-examples/kidspeech/AGENTS.md) — исследования, воспроизводимость, данные и Git workflow.
2. [OpenSpec Study #001A](openspec/examples/study-001a/README.md) — полный завершенный change с двумя specification deltas.
3. [Corrective case study](code-review/corrective-case-study.md) — implementation → independent review → corrective → acceptance.
4. [ASR benchmark](research/benchmark-example/README.md) — одинаковый вход, фактические метрики и ограниченный вывод.
5. [Sanitized staged protocol](research/experiment-protocol.md) — заранее определенные этапы и фактическое решение STOP.

Метки `verbatim extract`, `sanitized extract` и `case-study synthesis` различают точные копии, безопасно адаптированные материалы и обобщающие описания. Правила отбора: [PUBLICATION.md](PUBLICATION.md).

## My Personal Contribution

Лично я:

- формулирую продуктовые цели, предметные гипотезы и критерии полезности;
- задаю ограничения по риску, конфиденциальности, данным и допустимым изменениям;
- выбираю архитектурные решения и утверждаю дорожную карту;
- определяю, когда требуется исследование, спецификация, corrective или остановка;
- утверждаю переходы между этапами и выполняю финальную приемку по доказательствам;
- принимаю решения о production-действиях и публикации.

Implementation agents создают код, тесты, исследовательские скрипты и большую часть технической документации. Мой вклад — direction, архитектурные и предметные решения, управление контекстом, независимая проверка через дополнительных агентов и ответственность за acceptance.

## Границы автоматизации

- Подтвержденный контур — интерактивные агенты, субагенты с отдельными worktrees и file/Git-based handoff между ролями.
- Merge, archive и production-действия требуют предусмотренных проектом проверок и решения оператора.
- Запуск тестов агентом является quality gate; интеграция агента в CI/CD в представленных материалах не подтверждена.
- Автономная двусторонняя оркестрация Codex ↔ Kimi Code в представленных материалах не подтверждена; используемый доказанный механизм — управляемая передача артефактов и коммитов.
- Экспериментальные результаты действительны только для зафиксированных данных, окружения и протокола.
