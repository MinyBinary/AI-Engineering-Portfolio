# OpenSpec example — Study #001A Environment Preflight

**Происхождение:** verbatim extracts завершенного change из MyAudioProject. Источник: `openspec/changes/archive/2026-12-10-study-001a-openspec-preflight/`, archive commit `2e6e3af7108248da2b8be4806ac45378917513d7`.

## Задача

Зафиксировать ASR baseline в OpenSpec и добавить неразрушающую проверку среды: QUICK без весов и сети, FULL с реальным smoke обеих моделей.

## Состав change

- [Proposal](proposal.md) — мотивация, объем и impact.
- [Design](design.md) — альтернативы, решения, риски и migration plan.
- [Tasks](tasks.md) — фактический implementation checklist, включая Final Review Corrective.
- [ASR Baseline spec delta](specs/asr-baseline/spec.md) — вход, инференс, метрики, результаты и пилотный манифест.
- [Environment Preflight spec delta](specs/environment-preflight/spec.md) — QUICK/FULL, ошибки, exit codes и изоляция результатов.

## Роли и проверка

Человек определил дорожную карту, неизменность исторических данных и обязательное независимое ревью. Агенты подготовили спецификацию, реализацию, тесты и исследовательские отчеты. Independent GPT review выявил corrective items; после исправлений и повторных проверок оператор принял результат.

Финальные фактические результаты исходного исследования: 55 regression tests, QUICK 7/7, FULL 9/9, strict validation valid; SHA-256 исторических Study #001 results не изменились. Change архивирован, specs синхронизированы, ветка интегрирована в `main`.

[Разбор implementation → review → corrective → acceptance](../../../code-review/corrective-case-study.md)
