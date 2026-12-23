# Publication gate — сокращенная публичная редакция

**Тип:** sanitized extract исторического аудита от 2026-12-15. Редакция от 2026-12-20 сохраняет дату и фактические выводы исходной проверки; внутренние средства разработки и конфиденциальные детали исключены.

Область исходного аудита: 26 файлов из тогдашнего allowlist.

## Итог

| Проверка | Результат | Доказательство |
|---|---|---|
| Structure and internal links | PASS | 34 относительные ссылки разрешались в существующие файлы |
| Mermaid | PASS | Flowchart отрендерен в SVG и PNG, PNG визуально проверен |
| Verbatim provenance | PASS | 8/8 копий совпали с источниками после нормализации CRLF/LF |
| Privacy | PASS | Нет абсолютных путей, email, operational hosts, account IDs и закрытых URL |
| Secrets | PASS | Нет private keys, API tokens, bearer tokens, URL userinfo и присвоенных credential-значений |
| Confidential materials | PASS | Конфиденциальные задания и производные результаты отсутствовали |
| Trading IP | PASS | Нет стратегии, параметров, финансовых результатов, live logs или execution-механизмов |
| License / attribution | PASS | Обязательные MIT notice и атрибуция моделей/FLEURS присутствовали |
| File types and size | PASS | Только текстовые форматы, около 120 КиБ; нет аудио, архивов или weights |
| Allowlist | PASS | Working tree и staged comparison совпали с 26 entries |

## Privacy и intellectual property

Проверены шаблоны локальных путей, email, operational hostnames, credential values и URL userinfo. Все внешние URL вели на публичные страницы используемых моделей, данных и обязательных лицензий.

Кейс QUIK Robot представлен обобщением архитектуры и process governance. Исходные research reports, журналы, параметры, формулы и код исполнения не копировались. KidSpeech использовал самостоятельные Study #001–#002A.

## License review

Восемь verbatim-файлов опубликованы по заданию владельца. Сторонняя выдержка сопровождалась полным лицензионным уведомлением. GigaAM, faster-whisper, Whisper small и FLEURS упоминались с исходными лицензионными сведениями без копирования кода, весов, аудио и datasets.

## Исключенные на дату аудита материалы

- конфиденциальные задания и производные результаты;
- исходный код и Git history исходных проектов;
- торговые стратегии, параметры, financial metrics, tickers и execution details;
- аудио, transcripts, screenshots, environment JSON и model weights;
- credentials, operational hosts, account IDs, email и абсолютные пути;
- неподтвержденные заявления о дополнительных инструментах и автоматизации.

Позднее screenshots были разрешены отдельным обновлением. Текущие правила и состав дерева описаны в актуальном аудите.

## Ограничения

Исторические test/benchmark результаты подтверждены research reports и Git history; они не запускались повторно в документационном репозитории. Публичная видимость и anonymous access были проверены после первоначального push.
