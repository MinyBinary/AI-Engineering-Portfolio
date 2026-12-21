# AI Engineering Portfolio — Артур

**Продукты, реальные интерфейсы и измеряемые инженерные результаты.**

Здесь можно посмотреть локальные приложения, публичный replay и проверенные сценарии. **KidSpeech Studio: [открыть сайт kidspeech.ru](https://kidspeech.ru/).**

## English summary

This portfolio presents three engineering products: **QUIK Robot**, **KidSpeech Studio** and **Task Docker**. It emphasizes working interfaces, reproducible experiments, isolated Windows acceptance and clearly stated limitations. My role as **HS Broker** covers product decisions, priorities and acceptance; **AI Publisher** covers architecture and independent review, **AI Subscriber** covers implementation and testing, and **AI Advisor** provides second opinions and risk review when needed.

## QUIK Robot — Algorithmic Trading System

Многокомпонентная Python/QUIK-система с историческим replay, адаптивными рекомендациями, durable state, reconciliation, мониторингом и риск-контуром, решения в котором принимает HS Broker. Публичный кейс описывает только архитектуру и исследовательский процесс; стратегии, параметры, финансовые результаты и execution-детали исключены.

[Кейс Algorithmic Trading](case-studies/algorithmic-trading.md)

## KidSpeech Studio — Interactive ASR Laboratory

**Research baseline → Audio Ingress → Local Laboratory → Interactive ASR Studio.**

**Публичная демонстрация: [kidspeech.ru](https://kidspeech.ru/).** На сайте доступен replay сохраненных результатов; live inference не заявляется.

Локальный продукт для экспериментов с русской речью без сторонних ASR API:

- GigaAM v4 RNN-T и faster-whisper small INT8, повтор одного входа на другой модели;
- микрофон, Web Audio API, MediaRecorder, playback, waveform и upload;
- свободная речь, интерактивный диктант и собственный текст;
- 80 оригинальных заданий в 8 категориях, визуальное сопоставление и допустимые варианты произнесения;
- WER/CER/RTF, model load, inference, user elapsed и versioned experiment contract с SHA-256.

[Продуктовый кейс и скриншоты](case-studies/kidspeech.md) · [Методика метрик](research/asr-metrics.md)

| Проверка | Фактический результат |
|---|---|
| LAB03 regression и specification | **173 passed, 4 deselected; strict valid; 14/14 tasks** |
| Desktop/mobile browser | **24 checks** с тестовым media device |
| Функциональная приемка ASR | **6 экспериментов:** 3 режима × 2 модели на одном FLEURS input |
| CPU-only VPS feasibility | **1,037 jobs, 0 технических отказов, 29/29 gates** |

Шесть экспериментов не являются расширенным качественным benchmark. Физическая приемка микрофона и публичный interactive deployment не заявляются.

[Cloud Compute Feasibility](case-studies/cloud-compute-feasibility.md): warm p50 для 30-секундного входа — **GigaAM 2,672 с**, **faster-whisper 8,185 с**, **sequential A/B wall 11,253 с**.

## Task Docker — трекер задач и Windows-приложение

Локальный трекер с доской из четырех статусов, исполнителем и наблюдателями, комментариями, сроками, архивом, управлением пользователями и HTTP API. Самостоятельная версия работает в собственном окне с локальным SQLite и не требует установленного Python при наличии WebView2 Runtime.

- **67/67 тестов исходного проекта** и управляемая проверка 16 реплик Арчибальда.
- Перенос задач мышью между статусами с серверной проверкой прав и сохранением через API.
- Пять тем и индивидуальные настройки пользователя, сохраняемые в SQLite при смене порта.
- Изолированная Windows Evaluation: создание, срок, статус, комментарий, архив и перенос мышью — **PASS**.
- Повторная распаковка сохраняет первую активацию и локальные данные.
- Evaluation: **168 часов**, Windows x64, подпись отсутствует.

[Кейс Task Docker и инструкции](case-studies/task-docker.md)

![Доска Task Docker с портовой панорамой, Арчибальдом и четырьмя статусами](assets/task-docker/01-board.png)

**Статус загрузки:** [Task Docker Evaluation 1.1.0](https://github.com/MinyBinary/AI-Engineering-Portfolio/releases/tag/taskdocker-evaluation-1.1.0) — актуальная версия с темами оформления. [Прямой ZIP по конкретному тегу](https://github.com/MinyBinary/AI-Engineering-Portfolio/releases/download/taskdocker-evaluation-1.1.0/TaskDocker-Evaluation.zip). SHA-256 и CRC проверены анонимным скачиванием.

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
