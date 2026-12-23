# Cloud Compute Feasibility — LAB01.3 / LAB01.4

**Тип:** sanitized case-study synthesis по первичным агрегатам MyAudioProject. Источники: LAB01.3 `5d6f3a2d200888dcb0bb19538576211201fed4ad`, инфраструктурная консолидация LAB01.4 `6759a1c1bc26ad95a150e05f0b252d2369e83c19`. Operational identifiers, учетные записи, адреса, стоимость и необработанные JSON не публикуются.

## Практическая задача

Определить, способен ли небольшой CPU-only VPS выполнять реальный KidSpeech ASR и последовательное сравнение двух моделей без сторонних ASR API. Решение нужно было принять до разработки публичного compute-контура.

## Среда и frozen protocol

- Linux Ubuntu 24.04, x86_64;
- 2 vCPU, 4 GB RAM, 40 GB NVMe;
- один sequential worker с двумя CPU threads;
- GigaAM v4 RNN-T FP32 и faster-whisper small INT8;
- разрешенные FLEURS inputs длительностью 5,64 / 15 / 30 секунд;
- cold/network, cached после restart и warm resident;
- пять warm repetitions для каждого model/input;
- очереди одинаковых 30-second jobs при N=1/3/5;
- три sustained workloads по 1800 секунд;
- мониторинг CPU/RAM/swap, temporary cleanup и контролируемый restart.

Jobs одного N отправлялись одному worker одновременно, но исполнялись последовательно. Протокол измеряет runner и очередь вычислений, а не многопользовательский production web service.

## Фактические результаты

Агрегат `resources_all_jobs` содержит **1,037 jobs и 0 failed**. Набор `gate_results` содержит **29/29 passed**, включая N=1/3/5, sustained, cold/cached identity, RAM/swap, cleanup и restart. Все три конфигурации получили `FIT` для N=1/3/5.

### 30-секундный вход, warm p50

| Конфигурация | Измерение | Время |
|---|---|---:|
| GigaAM | single-model inference | **2,672 с** |
| faster-whisper | single-model inference | **8,185 с** |
| Sequential A/B | job wall, обе модели | **11,253 с** |

Для single-model p95 составил 2,875 с и 8,496 с соответственно. A/B preload выполняется до warm repetitions; его p50 измеряет полный последовательный job и не совпадает с усредненным model call.

Sustained завершили 596 GigaAM jobs, 215 faster-whisper jobs и 159 A/B jobs за три отдельных 30-минутных окна. Все temporary files удалены; restart и cached identity подтверждены. Максимальная system RAM utilization в агрегате — 66,9%, swap growth — 0.

## Инженерное решение

LAB01.4 зафиксировал:

- текущей конфигурации 2 vCPU / 4 GB достаточно для первого вычислительного контура;
- один двухпоточный worker и bounded queue;
- GigaAM как низколатентный default, faster-whisper как альтернатива;
- последовательный A/B для сравнения на одном входе;
- временные пользовательские данные с cleanup после success/error/cancel/restart;
- независимую статическую демонстрацию и отдельно подключаемый compute.

Дополнительные workers и увеличение ресурсов требуют новых измерений: активный inference уже почти насыщает два vCPU.

## Ограничения переноса

- Результат относится к конкретным VPS, models, runner, inputs и frozen protocol.
- N=1/3/5 не является web load test и не задает production SLA.
- Три 30-минутных sustained не доказывают стабильность за несколько суток.
- Host-level throttling и часть virtualization counters остаются неизвестными там, где среда их не предоставляет.
- FLEURS inputs не оценивают детскую или классную речь.
- Измеренный VPS compute не означает выполненный public deployment. HTTPS, security/abuse controls, remote browser acceptance и production operations относятся к отдельному этапу.

Практическая ценность кейса — решение принято по машинным агрегатам и заранее определенным gates, с явной границей между технической пригодностью compute и готовностью публичного сервиса.
