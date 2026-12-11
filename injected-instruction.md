
---

# Freehand subagents

From the project directory, create a prompt file containing the complete task and launch each subagent:

```bash
"$HOME/freehand-subagents/scripts/subagent" [--provider PROVIDER] [--model MODEL] <slug> <prompt-file>
```

The slug may contain letters, digits, `_`, and `-`. Each launch prints its own run directory; keep that path. The subagent runs in the background in the current project directory, independently of tmux. Provider and model are optional.

Continue independent work while subagents run. When their results are needed, check `<run-directory>/status`; if it does not exist, the worker may still be running. Use `<run-directory>/pid` to check the worker process and sleep between checks; if the process has exited without a status file, report a failure rather than waiting indefinitely. A `done` status means the final summary is in `<run-directory>/result`. For a failed status, inspect `<run-directory>/stderr.log` and `<run-directory>/events.jsonl` and report the failure. Do not treat partial JSON events as a completed result.
