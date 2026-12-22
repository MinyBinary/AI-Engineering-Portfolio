# KidSpeech Studio — Interactive ASR Laboratory

**Тип:** case-study synthesis. Источники самостоятельного KidSpeech: Study #001–#002A, LAB01.3 `5d6f3a2`, LAB01.4 `6759a1c`, LAB02 `c7a17fa`, LAB02 Corrective `6fe60ca`, LAB03 `0399434`, LAB03.5 `71a88d97`.

## Публичная версия LAB03.5

В [KidSpeech Studio](https://kidspeech.ru/) можно сравнить две модели на одной записи. Запишите короткую фразу или загрузите аудиофайл до 30 секунд и 10 МиБ. Выберите GigaAM и faster-whisper, запустите распознавание и введите фактически произнесённый текст.

Сервер выполняет распознавание на CPU. При правке эталона сервис заново оценивает готовые расшифровки без повторного запуска моделей. Можно увидеть, где модель заменила, пропустила или добавила слово, сопоставить время обработки и экспортировать результат в JSON.

Далее показаны развитие продукта, архитектура и экраны ранней локальной версии LAB03. Изображения — verbatim extracts из LAB03 без кадрирования и изменения показателей.

## Развитие продукта

1. **Research baseline:** единый WAV-интерфейс, GigaAM и faster-whisper, WER/CER/RTF, ресурсы и машинные результаты.
2. **Audio Ingress:** WAV, MP3, M4A/AAC, FLAC, OGG/Opus и MP4; нормализация в моно `float32` 16 кГц и контроль ограничений.
3. **Local Laboratory:** browser upload, playback, waveform, model cache, Cold/Warm, реальный локальный inference и JSON export.
4. **Interactive ASR Studio:** микрофон, три режима работы, 80 заданий, prompt comparison, versioned experiment contract и повтор эксперимента.

## Архитектура локальной версии LAB03

```mermaid
flowchart LR
    B["Browser<br/>Web Audio API + MediaRecorder"] --> F["Interactive frontend<br/>free / catalog / custom"]
    F -->|"microphone / upload / demo"| L["Local Python LabService<br/>ingress + model cache"]
    L --> G["GigaAM v4 RNN-T"]
    L --> W["faster-whisper small INT8"]
    F -->|"user elapsed"| M["Measurements<br/>WER / CER / RTF / timing"]
    L -->|"text + measurements"| M
    M --> F
    L --> X["Versioned experiment JSON<br/>input SHA-256 + activity + identity"]
    X --> F
    L -. "temporary cleanup" .-> T["Ephemeral runtime"]
    X -. "curated saved results" .-> P["Static Public Replay"]
```

Локальный Python backend и две модели выполняют распознавание без сторонних ASR API. Browser отвечает за запись, playback, waveform, визуальное сравнение и user elapsed от нажатия до render. Static Public Replay использует сохраненные результаты отдельно от живого локального сценария.

## Возможности локальной версии LAB03

### Вход и взаимодействие

- браузерная запись с микрофона через Web Audio API и MediaRecorder;
- permission flow, start/stop, timer, live level, playback, cancel и повторная запись;
- upload/drag-and-drop поддерживаемых аудиоформатов и существующая FLEURS demo;
- повтор одного входа на другой модели с сохранением корректного reference;
- временная обработка и cleanup при cancel/discard/pagehide/restart.

### Три режима

- **Свободная речь:** произвольная запись, upload или demo, выбор модели и достоверный WER/CER при наличии reference.
- **Интерактивный диктант:** категория, сложность и задание, случайный/следующий/повторный выбор, ASR и визуальный diff.
- **Собственный текст:** пользовательская фраза, совпадение с заданием и текстовые различия.

Каталог содержит **80 оригинальных заданий в 8 категориях**: обычная речь, команды, числа/даты/время/суммы, математические выражения, скороговорки, фонетические сочетания, техническая терминология и похожие по звучанию слова. Для чисел и выражений предусмотрены `spoken_variants`.

### Эксперимент и измерения

- WER, CER, RTF и визуальное сопоставление нормализованных текстов;
- раздельные model load, inference, load+inference и browser user elapsed;
- versioned experiment contract с input SHA-256, activity, model/backend/Git identity;
- sanitized export, import, повтор эксперимента после повторного предоставления входа и проверки hash;
- явные succeeded/failed/cancelled состояния без фиктивных метрик.

[Корректность метрик и различие reference/задания](../research/asr-metrics.md)

## Визуальная демонстрация LAB03

### Главный экран и микрофон

![Главный экран KidSpeech Studio с тремя режимами и тремя источниками входа](../assets/kidspeech-studio/01-main-screen.png)

Свободная речь, диктант и собственный текст; микрофон, upload и demo на одном основном экране.

### Интерактивный диктант

![Диктант: оригинальное задание, ASR-текст и визуальное сопоставление](../assets/kidspeech-studio/02-dictation.png)

Задание и ASR-текст разделены. Нулевое совпадение в этом демонстрационном сценарии показывает механику diff и не интерпретируется как процент ошибок модели.

### Результат распознавания

![Результат GigaAM: транскрипция, inference, RTF, model load и user elapsed](../assets/kidspeech-studio/03-recognition-result.png)

Фактический результат GigaAM с раздельными измерениями и сохраненным FLEURS reference.

### Mobile

![Мобильный результат: транскрипция, метрики и повтор на другой модели](../assets/kidspeech-studio/04-mobile-result.png)

Мобильная компоновка результата без горизонтального overflow.

*Атрибуция demo-контента на трех последних изображениях: Google FLEURS, CC BY 4.0. Пользовательское аудио не публикуется; показатели и тексты изображений не изменены. Ссылки на лицензии: [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).*

## Проверка результата

| Этап | Фактические проверки |
|---|---|
| LAB01.3 | 1,037 jobs, 0 технических отказов, 29/29 gates; CPU-only VPS feasibility |
| LAB02 initial | 148 passed, browser acceptance успешна; независимое ревью затем выявило дефект reference |
| LAB02 Corrective | 158 passed, 28 browser checks; reference привязан к input SHA-256 |
| LAB03 | **173 passed, 4 deselected**, strict specification valid, **14/14 implementation tasks**, **24 browser checks** |
| LAB03 real ASR | **6 экспериментов:** free/catalog/custom × GigaAM/faster-whisper на одном FLEURS input |
| LAB03.5 на сайте | 54 браузерные проверки, 7 результатов распознавания. При изменении эталона и импорте дополнительных запусков ASR не было |

Шесть экспериментов LAB03 являются функциональной приемкой трех режимов и двух моделей, а не расширенным benchmark качества. Browser acceptance использовал тестовое media device и естественный 30-секундный recording limit. Физическая приемка микрофона не заявляется.

[LAB02 Corrective](../code-review/lab02-corrective.md) · [Cloud Compute Feasibility](cloud-compute-feasibility.md) · [Quality gates](../workflows/quality-gates.md)

## Личный вклад Артура

Артур определил продуктовую цель, приоритет локальных технологий и microphone-first сценарий, исследовательские задачи, состав дорожной карты и ограничения публичности. Он выбирал архитектурные направления, организовывал независимые проверки AI Publisher и принимал решения по результатам измерений. AI Subscriber выполнял реализацию, вычислительные эксперименты, тесты и техническую документацию.

## Границы и ограничения

- **Local Interactive Studio:** реализован и принят локально на зафиксированных сценариях.
- **Static Public Replay:** отдельная статическая демонстрация сохраненных результатов.
- **VPS compute:** техническая пригодность измерена, но public web SLA не установлен.
- **Публичная версия LAB03.5** обрабатывает запись после завершения ввода. Кнопка «Прервать» прекращает ожидание в браузере. Сервер может закончить уже начатые вычисления.
- FLEURS-пилоты не являются детской или классной речью; production readiness и Raspberry Pi deployment не подтверждены.
- Native streaming и завершенный A/B constructor не входят в LAB03.
