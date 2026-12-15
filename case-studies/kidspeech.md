# KidSpeech — Speech Engineering Lab

**Тип:** case-study synthesis. Источник: самостоятельный MyAudioProject до конфиденциального задания; использованы Study #001, #001A, #001B и #002A.

## Инженерная задача

Создать исследовательский контур для локальных речевых технологий образовательного робота: сопоставимый ASR baseline, воспроизводимые эксперименты и лабораторию с реальным локальным inference.

## Архитектура

- Python 3.12, изолированное окружение и точный lock-файл.
- Единый audio ingress: WAV, MP3, M4A/AAC, FLAC, OGG/Opus и MP4; нормализация в моно `float32` 16 кГц.
- Адаптеры GigaAM v4 RNN-T и faster-whisper small INT8.
- Раздельные model load, preprocessing и inference measurements; WER, CER, exact match, RTF, CPU time и peak RSS.
- Тонкий localhost backend на стандартном `HTTPServer` и статический HTML/CSS/JS frontend.
- Model cache с Cold/Warm, независимыми ошибками моделей и JSON export.
- Read-only Benchmarks/System поверх сохраненных research JSON.
- Loopback-only HTTP, Content-Length и timeout limits, Host/Origin checks, fixed roots и защита от path traversal/перезаписи.

Inference стек опубликованного сравнения: PyTorch для GigaAM и CTranslate2 для faster-whisper. ONNX Runtime 1.23.2 закреплен в окружении как доступная зависимость; отдельный ONNX benchmark в использованных исследованиях не проводился.

## Research-Driven Development

Study #001 зафиксировал данные FLEURS CC BY 4.0, revision, эталоны, SHA-256, конфигурацию, нормализацию текста и машинные результаты. Обе модели обработали 12/12 клипов. Результат интерпретируется как технический baseline, а не доказательство качества на детской речи.

[Benchmark](../research/benchmark-example/README.md) показывает разнонаправленные результаты: меньшие WER/RTF у GigaAM, меньшие CER/RSS и лучший exact match на небольшом числовом подмножестве у faster-whisper. Решением было сохранить обе модели для следующего целевого набора.

## Spec-Driven Development

Study #001A добавил preflight через полный OpenSpec change. Study #001B определил universal ingress и ограничения входа. Study #002A зафиксировал требования Local/Public Lab, безопасность, browser acceptance и static public fallback.

[Полный OpenSpec example](../openspec/examples/study-001a/README.md) · [Corrective review](../code-review/corrective-case-study.md)

## Реальная лаборатория

Локальный UI поддерживает upload/drag-and-drop, playback, waveform из фактических samples, выбор одной или обеих моделей, optional reference, WER/CER, Cold/Warm и JSON export. Browser acceptance проверил navigation, ingress, playback, waveform, inference, сравнение, export, ошибки и responsive layout.

В финальном browser smoke повторный запуск каждой модели использовал cache: `model_load_count=1`, warm load 0 с. Отдельно измерялись model load и inference time. Публичный static replay использует разрешенную FLEURS-запись и сохраненные результаты с атрибуцией.

## Quality gates

Финальный Study #002A зафиксировал 97 regression tests, 4 heavy tests, strict OpenSpec validation и 9/9 финальных browser checks. Исторические research-файлы сверялись по SHA-256. Подробнее: [quality gates](../workflows/quality-gates.md).

## Личный вклад Артура

Артур определил продуктовую цель KidSpeech, приоритет локальных технологий, состав дорожной карты, требования к данным и публичным границам. Он утверждал архитектурные решения и визуальную приемку, запрашивал независимые GPT reviews и принимал финальные результаты. AI-агенты выполняли реализацию, тестирование, исследования и техническую документацию.

## Ограничения

- FLEURS-пилот не является детским или классным корпусом.
- Потоковая latency, VAD, переспросы и production confidence не исследовались в опубликованном baseline.
- Local Lab последовательно обрабатывает запросы и не позиционируется как production server.
- Работа на Raspberry Pi в использованных материалах не подтверждена.
- Чистая пересборка окружения остается отдельной задачей воспроизводимости.
