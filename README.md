# AI Engineering Portfolio — Артур

**Продукты, реальные интерфейсы и измеряемые инженерные результаты.**

В [KidSpeech Studio](https://kidspeech.ru/) можно записать фразу и сравнить, как её распознают две модели.

## English summary

This portfolio presents three engineering products: **QUIK Robot**, **KidSpeech Studio** and **Task Docker**. It emphasizes working interfaces, reproducible experiments, isolated Windows acceptance and clearly stated limitations. My role as **HS Broker** covers product decisions, priorities and acceptance; **AI Publisher** covers architecture and independent review, **AI Subscriber** covers implementation and testing, and **AI Advisor** provides second opinions and risk review when needed.

## QUIK Robot — Algorithmic Trading System

Многокомпонентная Python/QUIK-система с историческим replay, адаптивными рекомендациями, durable state, reconciliation, мониторингом и риск-контуром, решения в котором принимает HS Broker. Публичный кейс описывает только архитектуру и исследовательский процесс; стратегии, параметры, финансовые результаты и execution-детали исключены.

[Кейс Algorithmic Trading](case-studies/algorithmic-trading.md)

## KidSpeech Studio — Interactive ASR Laboratory

**[Распознать речь на kidspeech.ru](https://kidspeech.ru/)**

Запишите фразу с микрофона или загрузите аудиофайл до 30 секунд и 10 МиБ. Сервис распознаёт русскую речь на сервере и позволяет сравнить GigaAM v4 RNN-T и faster-whisper small INT8 на одной записи.

- Добавьте эталонный текст, чтобы увидеть ошибки в словах и символах (WER и CER), замены, пропуски и вставки. При правке эталона метрики пересчитываются без повторного распознавания.
- Сравните время загрузки модели, время распознавания и RTF. Сохраните результат в JSON для воспроизведения эксперимента.

Опубликованная версия LAB03.5 прошла **54 браузерные проверки**. В ходе приёмки получено **7 результатов распознавания**. Для проверки микрофона использовалось виртуальное устройство.

[Продуктовый кейс и скриншоты](case-studies/kidspeech.md) · [Методика метрик](research/asr-metrics.md)

[Испытания VPS на CPU](case-studies/cloud-compute-feasibility.md) прошли без технических отказов на 1 037 заданиях. Для 30-секундной записи медианное время после прогрева составило **2,672 с** у GigaAM и **8,185 с** у faster-whisper. Медиана для последовательного сравнения двух моделей составила **11,253 с**.

## Task Docker — трекер задач и Windows-приложение

На командной доске видны статус каждой задачи, исполнитель и срок. При переносе карточки сервер проверяет права пользователя и сохраняет новый статус через API.

[Как работает доска](case-studies/task-docker.md) · [Версия для Windows](https://github.com/MinyBinary/AI-Engineering-Portfolio/releases/tag/taskdocker-evaluation-1.1.0)

## Доказательства инженерных результатов

- [LAB02 Corrective](code-review/lab02-corrective.md): независимое ревью смысла WER и привязка reference к input SHA-256.
- [Study #001A Corrective](code-review/corrective-case-study.md): implementation → review → corrective → acceptance.
- [ASR baseline](research/benchmark-example/README.md): одинаковый вход, фактические метрики и ограничения пилота.
- [Research protocol](research/experiment-protocol.md): заранее определенные этапы и решения CONTINUE / REVISE / STOP.
- [Product quality gates](workflows/quality-gates.md): regression, browser и изолированная приемка.

Метки `verbatim extract`, `sanitized extract` и `case-study synthesis` различают происхождение материалов. Правила публикации: [PUBLICATION.md](PUBLICATION.md).

## Роли

- **HS Broker (Артур):** продуктовые и исследовательские задачи, гипотезы, направления, архитектурные решения, дорожная карта, ограничения и приемка.
- **AI Publisher:** архитектура и независимое ревью доказательств.
- **AI Subscriber:** реализация, вычислительные эксперименты, автоматизированные тесты и техническая документация.
- **AI Advisor:** второе мнение, альтернативы и оценка рисков по необходимости; решение остаётся за HS Broker.

Вклад каждого участника описывается по фактическим материалам проекта. Публикуемые результаты не раскрывают внутреннюю конфигурацию или детали автоматизации разработки.
