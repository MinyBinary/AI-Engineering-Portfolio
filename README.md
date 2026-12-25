# somekazarin · AI Engineering Portfolio

[**Открыть KidSpeech Studio**](https://kidspeech.ru/) · [QUIK Robot](quik-robot/) · [Task Docker](task-docker/)

Я определяю, какую задачу решает продукт, формулирую проверяемые гипотезы и принимаю решения по результатам испытаний. В каждом кейсе показываю, как работает система, что удалось измерить и где проходят границы выводов.

## KidSpeech Studio · распознавание русской речи

[Запишите фразу на kidspeech.ru](https://kidspeech.ru/) и сравните, как её услышали GigaAM и faster-whisper. На примере ниже модели разошлись в одном окончании. В записи из семи слов одна замена дала **14,3 % ошибок по словам**.

[![Две расшифровки одной записи. GigaAM распознала «религией», faster-whisper — «религии».](kidspeech/screenshots/desktop.png)](kidspeech/)

Вторую модель можно добавить без повторного запуска первой. Исправьте эталонный текст, и сервис пересчитает ошибки по готовым расшифровкам. На телефоне сравнение открывается на весь экран, а запись продолжает звучать.

В пяти парных запусках на сервере с 2 vCPU медианное время обработки 30 секунд речи составило **3,52 с для GigaAM** и **10,91 с для faster-whisper**. Измеряли только распознавание.

[Как устроено сравнение](kidspeech/) · [Мобильный интерфейс](kidspeech/#сравнение-на-телефоне) · [Испытания сервера](kidspeech/cloud-compute-feasibility.md)

## QUIK Robot · торговая система на Python

Полноценная торговая система для работы в терминале QUIK (Lua-скрипты) на Мосбирже с двумя независимыми контурами принятия решений, контуром управления рисками, адаптивными контурами, автоматически изменяющими параметры принятия торговых решений на основании анализируемых окон. Настроена обработка всевозможных событий, наступающих в результате потери соединения на любых стадиях совершения сделок. При перезапуске система сверяет сохранённые события с состоянием терминала QUIK. Отдельный исследовательский контур воспроизводит события по историческим данным. Исторические архивы закачиваются в свободные временные окна.

[Архитектура и восстановление состояния](quik-robot/) · [Как проверяются гипотезы](quik-robot/experiment-protocol.md)

## Task Docker · доска задач для команды

В демоверсии можно переключаться между участником и администратором. У каждого посетителя своя доска на 48 часов.

[Открыть демодоску](https://taskdocker.ru/) · [О проекте](task-docker/) · [Версия для Windows](https://github.com/MinyBinary/AI-Engineering-Portfolio/releases/tag/taskdocker-evaluation-1.1.0)

## Продуктовые лендинги

Я продумал структуру обоих сайтов, написал все тексты и сверстал страницы. На каждый лендинг ушло около суток. Для сайта Цифровой опоры разработал бренд и товарный знак (в процессе регистрации заказчиком).

| [Цифровая Опора](digitalpole/) | [Smart Gym Platform](sgplatform/) |
| --- | --- |
| [![Цифровая Опора](digitalpole/landing.jpg)](https://digitalpole.ru/) | [![Smart Gym Platform](sgplatform/landing.jpg)](https://sgplatform.ru/) |
| Как по истории осмотров оценить остаточный ресурс опоры ЛЭП. | Как тренажёр меняет нагрузку по мере утомления спортсмена. |
| [Сайт](https://digitalpole.ru/) · [Статья об опорах](https://digitalpole.ru/article.html) | [Сайт](https://sgplatform.ru/) · [Варианты поставки](https://sgplatform.ru/#products) |

## In English

Try [KidSpeech Studio](https://kidspeech.ru/) to compare two Russian speech recognition models on the same recording. The [QUIK Robot](quik-robot/) case covers event replay and recovery after a restart. The [Task Docker demo](https://taskdocker.ru/) provides a personal team board for 48 hours with participant and admin roles; a Windows desktop client is also available.

[Правила публикации и роли](publication/) · [Источники и лицензии](publication/THIRD_PARTY_NOTICES.md)
