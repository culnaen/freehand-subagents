
---

# Freehand subagents

Launch subagents from the main Freehand pane inside tmux, with the project directory as the working directory:

```bash
"$HOME/freehand-subagents/scripts/tmux-subagent" <slug> <prompt-file>
```

Optionally specify `--provider <provider>` and/or `--model <model>` before `<slug>`; otherwise Freehand's settings are used. For example, for Luna: `--provider openai-responses --model gpt-6-luna`.

The file contains the complete task; `slug` must be unique and contain only letters, digits, `_`, and `-`. The script starts Freehand in a separate tmux session with the current working directory, submits the task, and adds instructions to report back to the original pane. After launch, report `Subagent started: <slug>` and end your turn without polling the worker pane. When `SUBAGENT-DONE <slug>: <result>` arrives, review the result.
