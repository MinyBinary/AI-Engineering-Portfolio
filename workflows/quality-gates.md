# Automated quality gates

**Тип:** case-study synthesis с verbatim test extract.

## Разделение проверок

В KidSpeech быстрые тесты запускаются без весов моделей и сетевых загрузок. Heavy-тесты помечены `heavy` и требуют явного разрешения. Preflight добавляет два режима:

- `QUICK`: Python, `pip check`, точные версии, VCS SHA, FFmpeg, SHA-256 пилотных WAV и быстрые тесты;
- `FULL`: все проверки `QUICK`, затем реальный независимый smoke одного клипа каждой моделью.

Машинный JSON сохраняет статус каждой проверки, длительность, ошибку и доступный вывод. Обязательная ошибка дает ненулевой exit code. Отчет нового исследования не может перезаписать исторические результаты или исходные аудио.

## Regression test — verbatim extract

Источник: MyAudioProject `tests/test_preflight.py`, commit `893defe`. Тест появился в corrective после независимого ревью. Импорты опущены; тело теста сохранено.

```python
def test_diagnostic_timeout_preserves_reason_and_output(tmp_path, monkeypatch):
    def fake_run(command, **kwargs):
        raise subprocess.TimeoutExpired(
            command,
            kwargs["timeout"],
            output=b"partial stdout",
            stderr=b"partial stderr",
        )

    monkeypatch.setattr(preflight.subprocess, "run", fake_run)
    result = preflight._run_check("pip_check", lambda: preflight.check_pip(tmp_path))

    assert result["status"] == "failed"
    assert "timed out" in result["error"]["message"]
    assert result["details"] == {
        "command": [sys.executable, "-m", "pip", "check"],
        "returncode": None,
        "timeout_seconds": preflight.DIAGNOSTIC_TIMEOUT_SECONDS,
        "stdout": "partial stdout",
        "stderr": "partial stderr",
        "cause": "TimeoutExpired",
    }
    assert "partial stdout" in json.dumps(result)
```

Проверяется наблюдаемый контракт: timeout становится диагностическим результатом, частичный вывод сохраняется, статус отражает ошибку.

## Фактические исторические результаты

| Этап | Проверка | Результат |
|---|---|---|
| Study #001 | Быстрые тесты | 20 passed, 2 deselected |
| Study #001 | Heavy с двумя реальными моделями | 2 passed |
| Study #001A final | Быстрые тесты | 55 passed, 2 deselected |
| Study #001A final | QUICK | 7/7 checks passed, exit 0 |
| Study #001A final | FULL | 9/9 checks/smoke passed, exit 0 |
| Study #002A final | Regression | 97 passed, 4 deselected |
| Study #002A final | Heavy | 4 passed |
| Study #002A final | Browser acceptance | 9/9 final checks true |
| Study #002A final | OpenSpec strict validation | valid |

Это зафиксированные результаты исходных исследований, а не повторный прогон в портфолио. Study #002A дополнительно сверил SHA-256 28 исторических research-файлов до/после проверок.

## Acceptance gate

Минимальная последовательность перед интеграцией:

1. regression и профильные integration tests;
2. heavy smoke при затрагивании реального inference;
3. strict OpenSpec validation;
4. проверка машинных результатов и неизменности истории;
5. `git diff --check`, staged diff и secret scan;
6. независимое ревью конкретного SHA;
7. corrective и повторная проверка при замечаниях;
8. решение оператора об archive/merge.

Эти команды запускались агентами в интерактивном workflow. Наличие agent-managed CI/CD из них не следует.
