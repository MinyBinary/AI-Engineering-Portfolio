# Agent configurations

Здесь собраны небольшие примеры постоянного контекста и команд, которые реально использовались в проектах.

| Файл | Происхождение | Что демонстрирует |
|---|---|---|
| `selected-examples/kidspeech/AGENTS.md` | Verbatim extract из MyAudioProject, commit `1e675da` | Правила исследований, данных, Git и независимого ревью |
| `selected-examples/kidspeech/openspec-config.yaml` | Verbatim extract из того же проекта | Русский spec-driven schema, канонический backlog, обязательное GPT review |
| `selected-examples/trading-agent-rules.md` | Sanitized extract из CLAUDE.md Quik_Robot | Ownership, test isolation, backlog hygiene и критичность production-действий |
| `selected-examples/openspec-skill-excerpt.md` | Verbatim short extract из установленного OpenSpec skill | Skill-based маршрутизацию жизненного цикла change |

OpenSpec skill является сторонним MIT-компонентом, а не собственным skill Артура. Права и лицензия: [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

Scoped instructions в исходных проектах позволяют отделять общие правила от правил конкретной research-области. Пример из конфиденциальной области в публикацию не включен.
