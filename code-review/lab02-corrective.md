# LAB02 Corrective — reference integrity после успешной приемки

**Тип:** case-study synthesis. Источники: LAB02 `c7a17fa4c8e44cd29d33a78af40979151a91c342`, Corrective `6fe60cad81f40fab4e7bed6d9205edfdc26e316b`. Исторический [Study #001A corrective](corrective-case-study.md) сохранен как самостоятельный пример.

## Исходный успех

Первая LAB02-версия имела **148 passed, 4 deselected**, OpenSpec strict valid и успешную browser acceptance: demo/upload/record, повтор модели, export/import/repeat, cleanup и static replay.

Независимое GPT review затем проверило не только наличие зеленых проверок, но и смысл результата.

## Обнаруженный дефект

Reference мог переноситься между независимыми аудиовходами, например с demo на запись или upload. WER/CER затем вычислялись против текста другого аудио, и пользователь мог получить недостоверный WER.

Это семантический дефект: интерфейс и вычисления могли успешно завершаться, хотя эталон не принадлежал текущему input.

## Corrective

- Дефект воспроизведен на переходах между источниками.
- Reference привязан к **input SHA-256** и сохраняется при повторе только на том же аудио.
- Import reference появляется после совпадения hash; при новом независимом входе чужой reference и accuracy исчезают.
- Без reference WER/CER/diff равны `null`, а блок метрик не отображается.
- Добавлены поведенческие regression tests для reference lifecycle.
- Исправлена проверка фактического результата в API test: ранее некорректное выражение с `assert ... or ...` не проверяло тип источника.

Corrective дополнительно закрыл подтвержденные дефекты:

- microphone session lifecycle и освобождение tracks при stop/cancel/source change/error/limit;
- асинхронную отмену и игнорирование запоздалых `onstop` callbacks;
- отображение failed/cancelled: диагностика и `Недоступно` вместо фиктивной транскрипции, RTF 0 или ложного отсутствия diff;
- запрет stale copy/export и безопасный retry на том же входе;
- validation measurements/model identity и фактические Git annotations.

## Повторная проверка

- **158 passed, 4 deselected** после corrective.
- **28 browser checks**, включая reference lifecycle, cancel, source change, natural limit, pagehide cleanup, permission denial, failure/retry и mobile overflow.
- OpenSpec strict valid, WebM/Opus ingress, export/import/repeat, static replay и privacy checks — PASS.

## Инженерный вывод

Зеленый browser suite подтверждает выполнение сценариев, но сам по себе не гарантирует достоверность смысла результата. Независимое ревью должно проверять происхождение данных и соответствие метрик текущему входу. Regression gate усилен проверкой поведения и фактических значений, а не только отсутствия исключений.
