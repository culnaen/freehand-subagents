# Freehand Subagents

**English** — A reusable skill for launching Freehand subagents in separate tmux sessions and receiving their results in the main session. Requires `tmux` and the `freehand` CLI.

**Русский** — Skill для запуска субагентов Freehand в отдельных сессиях tmux и получения результата в основной сессии. Нужны `tmux` и CLI-команда `freehand`.

## Install / Установка

```bash
npx skills add evgenyigumnov/freehand-subagents --skill tmux-subagent
```

## Use / Использование

Invoke `tmux-subagent` from the main Freehand tmux session and provide the task to delegate.

Запустите `tmux-subagent` из основной сессии Freehand в tmux и передайте задачу субагенту.
