# Tasks

## 1. Ретроспективная фиксация baseline

- [x] 1.1 Сверить `specs/asr-baseline/spec.md` с текущими `audio.py`, `models.py`, `runner.py`, `metrics.py` и результатами Study #001; подтвердить исходными `20 passed`, что спецификация не требует переделки baseline.
- [x] 1.2 Проверить `openspec validate study-001a-openspec-preflight --strict`; исправить только найденные противоречия артефактов, не меняя исторические JSON/CSV Study #001.

## 2. QUICK: среда, данные и базовый результат

- [x] 2.1 Реализовать в `src/myaudio_asr/preflight.py` проверки Python, `pip check`, lock-версий, editable-пакета, VCS Git SHA и FFmpeg по design; покрыть unit-тестами успех, отсутствие пакета, расхождение версии, недоступность SHA и неподдерживаемую lock-строку.
- [x] 2.2 Добавить вызов существующего environment audit с output только в `research/study_001a/` и unit-тест пути, подтверждающий, что `research/study_001/environment.json` не выбирается.
- [x] 2.3 Реализовать проверку SHA-256 всех WAV манифеста и запуск быстрых pytest без heavy; исключить рекурсивный preflight через маркер дочернего процесса; покрыть unit-тестами успех, отсутствующий файл, неверный хеш, nonzero pytest и повторный вход, а также отсутствие model factory и сетевых вызовов.
- [x] 2.4 Добавить JSON schema 1.0, список checks, счетчики и timestamped output; unit-тестами проверить UTF-8, `ok/failed`, сохранение частичных результатов и уникальность путей двух запусков.

## 3. FULL: общий реальный model-smoke

- [x] 3.1 Вынести существующий heavy model-smoke в `run_model_smoke(...)` с замерами загрузки/инференса и структурированными ошибками; перевести `tests/test_models_heavy.py` на эту функцию и подтвердить `RUN_HEAVY_ASR_TESTS=1 python -m pytest -q -m heavy` двумя реальными успехами.
- [x] 3.2 Подключить обе модели из `configs/study_001.json` к FULL с одним общим клипом и файлами только в `runtime/study_001a/`; mocked unit-тестами проверить две транскрипции, независимость ошибки одной модели и запрет smoke при failed QUICK.
- [x] 3.3 Реализовать CLI `scripts/preflight.py` с QUICK по умолчанию, FULL, `--output` и exit codes; unit-тестами проверить режим без аргумента, отклонение неизвестного режима, `0` только при полном успехе и `1` при обязательной ошибке.

## 4. Дорожная карта и команды оператора

- [x] 4.1 Обновить `BACKLOG.md` согласованной последовательностью #001, #001A, #001B, #002, #002A, #003–#008, отметив принятый #001 и текущий #001A; сверить, что других roadmap-файлов не появилось. Последующие изменения дорожной карты выполняются только по решению оператора.
- [x] 4.2 Добавить в README команды QUICK/FULL, пути JSON и критерий сети/весов по режимам со ссылками на OpenSpec и research; выполнить документированные `--help` и QUICK без добавления новых зависимостей.
- [x] 4.3 Подготовить краткий шаблон фактического отчета `research/study_001a/README.md` со ссылками на OpenSpec, environment audit и результаты, не дублируя BACKLOG и не перенося исторические метрики Study #001.

## 5. Сквозная проверка Study #001A

- [x] 5.1 Выполнить `python -m pip check`, быстрые `python -m pytest -q` и `openspec validate study-001a-openspec-preflight --strict`; сохранить фактические итоги в отчете Study #001A.
- [x] 5.2 Выполнить `python scripts/preflight.py --mode QUICK`; проверить exit code `0`, успешные checks, отсутствие model smoke и валидный timestamped JSON.
- [x] 5.3 Выполнить `python scripts/preflight.py --mode FULL`; проверить exit code `0`, две независимо полученные реальные непустые транскрипции одного `clip_id` (совпадение текстов допустимо), раздельные тайминги и отсутствие искусственных результатов.
- [x] 5.4 Сравнить SHA-256 всех файлов `research/study_001/results/` до/после QUICK и FULL, проверить неизменность `.venv` по отсутствию install/uninstall в командах и убедиться, что новые отчеты находятся только в `research/study_001a/`.
- [x] 5.5 Проверить `git diff --check`, staged diff, игнорирование `.cache/data/runtime`, отсутствие секретов и больших файлов; создать commit и push `infra/study-001a-openspec-preflight`, указав SHA для независимого ревью GPT.

## 6. Final Review Corrective

- [x] 6.1 Восстановить утвержденную оператором дорожную карту BACKLOG с #001B Universal Audio Ingress и целевым сравнением моделей в #002; Clean Environment Reproducibility оставить отдельной отложенной инфраструктурной задачей без номера Study; актуализировать OpenSpec.
- [x] 6.2 Добавить разумные таймауты внешних диагностических subprocess с сохранением причины и доступного вывода в JSON; покрыть timeout узким regression test.
- [x] 6.3 Обеспечить diagnostic JSON и ненулевой exit code FULL при отсутствующем, пустом или поврежденном манифесте без запуска моделей; покрыть все три сценария regression tests.
- [x] 6.4 Запретить `--output` внутри `research/study_001/results/` и исходных аудиоданных `data/` до запуска проверок и записи; regression tests должны подтвердить неизменность целевых файлов и ненулевой exit code.
- [x] 6.5 Выполнить быстрые regression tests, QUICK, FULL, strict validation, сверку транскрипций с машинными результатами и SHA-256 Study #001; проверить diff, создать commit и push текущей ветки без archive/merge.

## Workflow follow-up

- После независимого ревью реализации GPT интегрировать Study #001A в `main`; до ревью merge не выполнять.
- После независимого ревью реализации GPT и принятия применить workflow архивации OpenSpec и проверить перенос capabilities в `openspec/specs/`; до ревью архивацию не выполнять.
