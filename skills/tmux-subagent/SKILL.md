---
name: tmux-subagent
description: Launch an interactive Freehand subagent in tmux, send it a prompt through tmux, and receive its result in the main session.
---

# Freehand tmux subagent

## 1. Find the main session

```bash
my_session="$(tmux display-message -p '#{session_name}')"
if [[ -z "$my_session" ]]; then
  printf 'Run from the main Freehand tmux session\n' >&2
  exit 1
fi
```

Run this in the main Freehand pane. Keep `my_session` as the report destination;
continue once it contains the main session name.

## 2. Build the prompt file

Save the task as `subagents/prompt-<slug>.md`. Append this reporting
instruction, replacing `<MY_SESSION>` and `<slug>` with their values:

> When the work is finished, run
> `tmux send-keys -t <MY_SESSION> "SUBAGENT-DONE <slug>: <short result>" Enter`
> Use a short, single-line result.

The prompt file is ready when it contains both the requested task and this
report destination. Give each worker a unique slug.

## 3. Launch Freehand, then send the prompt through tmux

Start the interactive Freehand UI in the worker session and wait until its
`Ask anything` input is visible. If a folder-trust screen appears, confirm only
after its displayed path matches the intended project directory. Then paste
the prompt file into the Freehand input and submit it. Run from the project
directory so the worker can edit the project.

```bash
slug="<slug>"
worker="subagent-$slug"
prompt_path="$PWD/subagents/prompt-$slug.md"
if [[ ! -f "$prompt_path" ]]; then
  printf 'Prompt file not found: %s\n' "$prompt_path" >&2
  exit 1
fi
tmux new-session -d -s "$worker" -c "$PWD" freehand

expected_path="$(pwd -P)"
ready=0
attempt=0
while [[ "$attempt" -lt 50 ]]; do
  pane="$(tmux capture-pane -pt "$worker" -p)"
  if [[ "$pane" == *"Ask anything"* ]]; then
    ready=1
    break
  fi
  if [[ "$pane" == *"Do you trust the files in this folder?"* ]]; then
    pane_path="$(tmux display-message -t "$worker" -p '#{pane_current_path}')"
    if [[ "$pane_path" == "$expected_path" ]]; then
      tmux send-keys -t "$worker" Enter
    else
      printf 'Freehand is asking to trust an unexpected path: %s\n' "$pane_path" >&2
      exit 1
    fi
  fi
  attempt=$((attempt + 1))
  sleep 0.2
done
if [[ "$ready" != 1 ]]; then
  printf 'Freehand input did not become ready in %s\n' "$worker" >&2
  tmux capture-pane -pt "$worker" -p >&2
  exit 1
fi

buffer="prompt-$slug"
tmux load-buffer -b "$buffer" "$prompt_path"
tmux paste-buffer -d -b "$buffer" -t "$worker"
tmux send-keys -t "$worker" Enter
```

After the prompt is submitted, report `Subagent started: <slug>` and end your
turn. Let the worker send its completion message to `my_session`; do not poll
or tail its pane while waiting for that message.

## 4. Handle the result when it arrives

The Freehand worker sends `SUBAGENT-DONE <slug>: <result>` to the main tmux
session. When that message arrives in a later turn, review the result and decide
whether to start the next subagent.
