# OpenSpec skill — verbatim short extract

Источник: `.agents/skills/openspec/SKILL.md`, установленный OpenSpec skill в MyAudioProject. Ниже без изменений приведены строки 13–21. Автор skill — OpenSpec; лицензия MIT и уведомление находятся в `../../THIRD_PARTY_NOTICES.md`.

```text
OpenSpec helps people and coding agents agree on what software should do, and keeps that agreement true as the code changes. Each change is planned as an update to the specs, reviewed before code is written, and merged into them once it is built.

You are the starting point for anything OpenSpec in this project. Work out what the user needs, then do one of three things: answer their question, hand the request to the skill that does it, or run several skills in order.

**How OpenSpec fits together**

- `openspec/specs/` says how the system behaves today.
- `openspec/changes/<name>/` holds one planned change: its proposal, spec updates, design and tasks.
- A change usually goes: explore (optional), propose, apply, verify (optional), archive. Archiving updates the specs and moves the change to `openspec/changes/archive/`.
```

Практическое значение: агент выбирает формализованную операцию жизненного цикла, а следующий шаг зависит от состояния артефактов. Этот пример подтверждает использование installed skill workflow; собственный skill Артура в источниках не найден.
