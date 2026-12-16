# AI Engineering Portfolio — Артур

**Human-directed, research-driven, spec-governed AI-assisted engineering.**

## English summary

This portfolio presents **KidSpeech Studio**, an interactive local ASR product developed through AI-assisted implementation under my product and research direction. It combines two local models, microphone and file input, three exercise modes, 80 original tasks, reproducible experiment contracts and measured CPU-only VPS feasibility. Evidence includes 173 regression tests, 24 browser checks, 1,037 benchmark jobs and 29/29 infrastructure gates.

## Созданные системы и измеренные результаты

### KidSpeech Studio — Interactive ASR Laboratory

**Research baseline → Audio Ingress → Local Laboratory → Interactive ASR Studio.**

Локальный продукт для реальных экспериментов с русской речью без сторонних ASR API:

- **GigaAM v4 RNN-T и faster-whisper small INT8:** распознавание, повтор одного входа на другой модели, раздельные model load и inference.
- **Микрофон и файлы:** Web Audio API, MediaRecorder, playback, waveform, повторная запись и upload различных аудиоформатов.
- **Три режима:** свободная речь, интерактивный диктант и собственный текст; 80 оригинальных заданий в 8 категориях.
- **Интерпретация результата:** WER/CER/RTF, визуальное сопоставление текстов, допустимые варианты произнесения и browser user elapsed.
- **Воспроизводимость:** versioned experiment contract, SHA-256 identity, export/import/repeat и временная обработка аудио.

[Продуктовый кейс и скриншоты](case-studies/kidspeech.md) · [Методика метрик](research/asr-metrics.md)

| Проверка | Фактический результат |
|---|---|
| LAB03 regression | **173 passed, 4 deselected** |
| LAB03 OpenSpec | **strict valid**, 14/14 implementation tasks |
| Desktop/mobile browser | **24 checks** с тестовым media device |
| Реальная функциональная приемка ASR | **6 экспериментов:** 3 режима × 2 модели на одном FLEURS input |
| CPU-only VPS feasibility | **1,037 jobs, 0 технических отказов, 29/29 gates** |

Шесть LAB03-экспериментов проверяют функциональность, а не расширенное качество распознавания. Автоматизация микрофона не заменяет приемку физического оборудования. Показатели этапов не объединяются в общую статистику.

![Главный экран KidSpeech Studio: свободная речь, диктант, собственный текст, микрофон, upload и demo](assets/kidspeech-studio/01-main-screen.png)

*LAB03: три режима и три источника входа в локальном интерфейсе.*

#### Границы реализации

| Контур | Статус |
|---|---|
| Local Interactive Studio | **Реализован и проверен локально** |
| Static Public Replay | **Статическая демонстрация сохраненных результатов** |
| VPS compute | **Измерена техническая пригодность конфигурации** |
| Public Interactive Deployment | **Планируется отдельно; не выполнен** |

[Cloud Compute Feasibility](case-studies/cloud-compute-feasibility.md): Ubuntu 24.04, 2 vCPU / 4 GB RAM / 40 GB NVMe. Для 30-секундного входа warm p50: **GigaAM 2,672 с**, **faster-whisper 8,185 с**, **sequential A/B wall 11,253 с**.

### QUIK Robot — Algorithmic Trading System

Многокомпонентная Python/QUIK-система с историческим replay, адаптивными рекомендациями, durable state, reconciliation, мониторингом и operator-gated риск-контуром. Публичный кейс описывает только архитектуру и исследовательский процесс; стратегии, параметры, финансовые результаты и execution-детали исключены.

[Кейс Algorithmic Trading](case-studies/algorithmic-trading.md)

## Доказательства инженерного процесса

- [LAB02 Corrective](code-review/lab02-corrective.md): успешная автоматическая приемка, независимое ревью смысла WER и привязка reference к input SHA-256.
- [Study #001A Corrective](code-review/corrective-case-study.md): исторический цикл implementation → independent review → corrective → acceptance.
- [Завершенный OpenSpec change](openspec/examples/study-001a/README.md): proposal, design, tasks и specification deltas.
- [ASR baseline](research/benchmark-example/README.md): одинаковый вход, фактические метрики и ограничения пилота.
- [Research protocol](research/experiment-protocol.md): заранее определенные этапы и решения CONTINUE / REVISE / STOP.
- [Multi-agent development](workflows/multi-agent-development.md) и [quality gates](workflows/quality-gates.md): роли, handoff, regression и browser acceptance.

Метки `verbatim extract`, `sanitized extract` и `case-study synthesis` различают происхождение материалов. Правила отбора: [PUBLICATION.md](PUBLICATION.md).

## Human-directed AI-assisted engineering

**Research-Driven Development** связывает гипотезу, данные, метрики и decision gate до дорогой реализации. **Spec-Driven Development** переводит решения в OpenSpec requirements и сценарии приемки. Координация идет через `AGENTS.md`, канонический backlog, версионируемые эксперименты, отчеты ревью и commit SHA.

```mermaid
flowchart LR
    H["Human / Project Owner<br/>цели, гипотезы, ограничения, приемка"] --> A["Architect / Reviewer<br/>протокол и спецификация"]
    A --> I["Implementation Agent<br/>код, тесты, эксперименты"]
    I --> V["Independent Audit<br/>проверка доказательств"]
    V --> D{"Decision gate"}
    D -->|"ACCEPT / CONTINUE"| H
    D -->|"REVISE"| I
    D -->|"STOP"| H
```

## My Personal Contribution

Лично я:

- формулирую продуктовые и исследовательские задачи, гипотезы и критерии полезности;
- выбираю направления и архитектурные решения, управляю дорожной картой и ограничениями;
- организую независимое ревью и принимаю решения по результатам экспериментов;
- утверждаю переходы между этапами, публикацию и production-действия.

AI-агенты выполняют программную реализацию, вычислительные эксперименты, автоматизированные тесты, техническую документацию и дополнительные независимые проверки. Мой вклад — product/research direction, управление контекстом и acceptance.

## Границы автоматизации

Подтвержденный контур — интерактивные агенты, субагенты с отдельными worktrees и file/Git-based handoff. Merge и production-действия требуют проверок и решения оператора. Agent-managed CI/CD, автономная Codex ↔ Kimi orchestration и расширенные выводы за пределами зафиксированных протоколов не заявляются.
