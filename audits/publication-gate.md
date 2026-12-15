# Publication gate — pre-publication audit

Дата: 2026-12-15. Область: 26 файлов, указанные в `publication-allowlist.txt`.

## Итог

| Проверка | Результат | Доказательство |
|---|---|---|
| Structure and internal links | PASS | 34 относительные ссылки разрешены в существующие файлы |
| Mermaid | PASS | Единый flowchart отрендерен Mermaid CLI в SVG и PNG; PNG визуально проверен |
| Verbatim provenance | PASS | 8/8 копий совпали с источниками после нормализации CRLF/LF |
| Privacy | PASS | Нет абсолютных пользовательских путей, email, operational hosts, account IDs и закрытых URL |
| Secrets | PASS | Нет private keys, GitHub/API tokens, bearer tokens, URL userinfo и присвоенных credential-значений |
| Confidential assignment | PASS | Нет материалов, текстов, аудио, результатов или производных агрегатов Chatty |
| Trading IP | PASS | Нет стратегии, торговых параметров, финансовых результатов, live logs или execution-механизмов |
| License / attribution | PASS | OpenSpec excerpt сопровождается полным MIT notice; модели и FLEURS атрибутированы без копирования данных/весов |
| File types and size | PASS | Только Markdown, TXT, YAML и CSV; общий размер около 120 КиБ; нет аудио, изображений, архивов или weights |
| Allowlist | PASS | Working tree сверен с 26 allowlist entries; staged comparison повторяется перед commit |

## Privacy и secret scanning

Проверены шаблоны локальных Windows/Unix-путей, email, FTP/FTPS и operational hostnames, известных credential variables, GitHub/OpenAI/AWS token formats, private keys, bearer tokens и URL userinfo. Совпадений с запрещенными значениями нет.

Все внешние URL ведут на публичные страницы OpenSpec, GigaAM, faster-whisper, Whisper small и FLEURS. Ссылки на приватные исходные репозитории отсутствуют.

Слова Chatty встречаются только в `AGENTS.md` и `PUBLICATION.md` как явный запрет публикации. Research transcripts, demo audio, screenshots, runtime JSON и environment process lists не включены.

## Intellectual property

Кейс QUIK Robot — новое обобщение архитектуры и process governance. Sanitized research protocol сохраняет только этапы исследования и типы решений. Исходные research reports, CSV, журналы, параметры, предметные формулы и код исполнения не копировались.

KidSpeech использует самостоятельные Study #001–#002A. Материалы более поздней конфиденциальной области не использовались.

## License review

Восемь verbatim-файлов происходят из проекта владельца и публикуются по его явному заданию. Единственная идентифицированная сторонняя verbatim-выдержка — короткий фрагмент OpenSpec skill. Его metadata указывает MIT; `THIRD_PARTY_NOTICES.md` содержит copyright FISSION AI INC и полный текст лицензии.

GigaAM, faster-whisper, Whisper small и FLEURS только упоминаются с публичными ссылками и исходными лицензионными сведениями. Их код, веса, аудио и текстовые датасеты в портфолио не воспроизводятся.

## Исключенные материалы

- вся конфиденциальная Chatty-область и ее агрегаты;
- исходный код и Git history обоих приватных проектов;
- торговые стратегии, параметры, financial metrics, tickers, execution details и live/runtime logs;
- аудио, transcripts пилота, screenshots, environment JSON и model weights;
- credentials, operational hosts, account IDs, email и абсолютные пути;
- неподтвержденные заявления о custom skill, MCP, agent CI/CD, API-cost comparison и автономной Codex ↔ Kimi orchestration.

## Предельные ограничения

Проверка охватывает опубликованный набор файлов и выбранные источники. Исторические test/benchmark результаты подтверждены research reports и Git history; они не запускались повторно в этом документационном репозитории. Публичная видимость и anonymous access проверяются после создания удаленного репозитория и push.
