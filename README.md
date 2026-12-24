# Артур Казарин · AI Engineering Portfolio

[**Открыть KidSpeech Studio**](https://kidspeech.ru/) · [QUIK Robot](quik-robot/) · [Task Docker](task-docker/)

Я определяю, какую задачу решает продукт, формулирую проверяемые гипотезы и принимаю решения по результатам испытаний. В каждом кейсе показываю, как работает система, что удалось измерить и где проходят границы выводов.

## KidSpeech Studio · распознавание русской речи

[Запишите фразу на kidspeech.ru](https://kidspeech.ru/) и запустите GigaAM. Затем добавьте faster-whisper. Сервис сохранит первую расшифровку и запустит только вторую модель. Введите произнесённый текст, чтобы увидеть замены, пропуски и вставки.

[![Одна запись и две расшифровки в KidSpeech Studio. В слове «религией» видна разница между результатами моделей.](kidspeech/screenshots/desktop.png)](kidspeech/)

На сервере с **2 vCPU и 4 ГБ памяти** медианное время распознавания 30-секундной записи составило **3,52 с у GigaAM** и **10,91 с у faster-whisper**. Измерения охватывают пять парных запусков и исключают ожидание в очереди и передачу файла.

[Разбор эксперимента и мобильный интерфейс](kidspeech/) · [Как считаются ошибки](kidspeech/asr-metrics.md) · [Испытания сервера](kidspeech/cloud-compute-feasibility.md)

## QUIK Robot · торговая система на Python

Полноценная торговая система для работы в терминале QUIK (Lua-скрипты) на Мосбирже с двумя независимыми контурами принятия решений, контуром управления рисками, адаптивными контурами, автоматически изменяющими параметры принятия торговых решений на основании анализируемых окон. Настроена обработка всевозможных событий, наступающих в результате потери соединения на любых стадиях совершения сделок. При перезапуске система сверяет сохранённые события с состоянием терминала QUIK. Отдельный исследовательский контур воспроизводит события по историческим данным. Исторические архивы закачиваются в свободные временные окна.

[Архитектура и восстановление состояния](quik-robot/) · [Как проверяются гипотезы](quik-robot/experiment-protocol.md)

## Task Docker · трекер задач для Windows

Карточка проходит путь от постановки задачи до архива. При переносе между колонками сервер проверяет права пользователя. Если соединение прервётся, приложение запросит фактический статус задачи.

[Доска, роли и работа с API](task-docker/) · [Скачать ознакомительную версию для Windows](https://github.com/MinyBinary/AI-Engineering-Portfolio/releases/tag/taskdocker-evaluation-1.1.0)

## Продуктовые лендинги

Я продумал структуру обоих сайтов, написал все тексты и сверстал страницы. На каждый лендинг ушло около суток. Для сайта Цифровой опоры разработал бренд и товарный знак (в процессе регистрации заказчиком).

| [Цифровая Опора](digitalpole/) | [Smart Gym Platform](sgplatform/) |
| --- | --- |
| [![Цифровая Опора](digitalpole/landing.jpg)](https://digitalpole.ru/) | [![Smart Gym Platform](sgplatform/landing.jpg)](https://sgplatform.ru/) |
| Как по истории осмотров оценить остаточный ресурс опоры ЛЭП. | Как тренажёр меняет нагрузку по мере утомления спортсмена. |
| [Сайт](https://digitalpole.ru/) · [Статья об опорах](https://digitalpole.ru/article.html) | [Сайт](https://sgplatform.ru/) · [Варианты поставки](https://sgplatform.ru/#products) |

## In English

Try [KidSpeech Studio](https://kidspeech.ru/) to compare two Russian speech recognition models on the same recording. The [QUIK Robot](quik-robot/) case covers event replay and recovery after a restart. [Task Docker](task-docker/) demonstrates a role-based task board with a Windows desktop client.

[Правила публикации и роли](publication/) · [Источники и лицензии](publication/THIRD_PARTY_NOTICES.md)
