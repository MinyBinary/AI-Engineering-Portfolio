# Product quality gates

**Тип:** case-study synthesis по сохраненным результатам исследований KidSpeech. Показатели разных этапов не суммируются и не заменяют проверки текущей версии.

## Разделение проверок

Быстрые regression tests выполняются без загрузки весов и сетевых обращений. Heavy tests требуют явного разрешения и проверяют реальные модели. Машинные отчеты сохраняют статусы проверок, ошибки, длительность и доступный диагностический вывод. Исторические результаты и исходные аудио защищены от перезаписи.

## Фактические результаты

| Этап | Проверка | Результат |
|---|---|---|
| Study #001 | Быстрые тесты | 20 passed, 2 deselected |
| Study #001 | Heavy с двумя реальными моделями | 2 passed |
| Study #001A final | Regression | 55 passed, 2 deselected |
| Study #001A final | QUICK / FULL | 7/7 и 9/9 обязательных проверок, exit 0 |
| Study #002A final | Regression / heavy | 97 passed / 4 passed |
| Study #002A final | Browser и specification | 9/9 checks; strict valid |
| LAB01.3 VPS feasibility | Jobs и frozen gates | 1,037 jobs, 0 технических отказов, 29/29 gates |
| LAB02 initial | Regression и browser | 148 passed, 4 deselected; browser acceptance успешна |
| LAB02 Corrective | Regression и browser | 158 passed, 4 deselected; 28 browser checks |
| LAB03 | Regression | **173 passed, 4 deselected** |
| LAB03 | Specification и implementation | strict valid; 14/14 tasks |
| LAB03 | Browser | 24 checks: три режима, model repeat, import/export, failure/retry, cancel, mobile и static replay |
| LAB03 real ASR | Функциональные эксперименты | 6: 3 режима × 2 модели на одном FLEURS input |

Шесть LAB03-экспериментов не являются расширенным качественным benchmark. Browser microphone automation использует тестовое media device; физическая приемка оборудования отдельно проверяет HS Broker.

## Смысл проверок

- Проверяется наблюдаемый контракт и фактический результат, а не только отсутствие исключения.
- Reference для WER/CER должен принадлежать текущему input SHA-256.
- Ошибки и неуспешные эксперименты сохраняются; failed/cancelled не получает фиктивные метрики.
- При corrective добавляется regression test на воспроизведенный дефект, затем повторяются профильные проверки и независимое ревью AI Publisher.
- Пользовательские данные и необработанные журналы не становятся публичными доказательствами.

[LAB02 Corrective](../code-review/lab02-corrective.md) · [Cloud Compute Feasibility](../case-studies/cloud-compute-feasibility.md) · [KidSpeech Studio](../case-studies/kidspeech.md)
