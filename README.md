# Freehand Subagents

Скрипт запускает Freehand в фоновом процессе без интерактивного терминала и tmux. Нужны `bash`, `nohup`, `jq` и CLI-команда `freehand`.

## Установка

```bash
git clone https://github.com/culnaen/freehand-subagents.git "$HOME/freehand-subagents"
cd /path/to/your/project
cat "$HOME/freehand-subagents/injected-instruction.md" >> AGENTS.md
```

## Запуск

Из каталога проекта подготовьте файл с заданием и выполните:

```bash
"$HOME/freehand-subagents/scripts/subagent" <slug> <prompt-file>
```

Чтобы выбрать модель и провайдер независимо от настроек по умолчанию:

```bash
"$HOME/freehand-subagents/scripts/subagent" --provider openai-responses --model gpt-6-luna <slug> <prompt-file>
```

Оба параметра необязательны и передаются Freehand. Если их не указать, используются настройки Freehand; для модели другого провайдера может понадобиться указать оба параметра. `slug` может содержать буквы, цифры, `_` и `-`. Каждый запуск создаёт отдельный временный каталог, путь к которому выводится после запуска.

В каталоге запуска находятся:

- `pid` — PID фонового процесса.
- `events.jsonl` — поток событий Freehand в формате JSON Lines.
- `stderr.log` — сообщения об ошибках и диагностика.
- `status` — появляется после завершения: `done` или описание ошибки.
- `result` — итоговый `result.summary` Freehand; появляется только при успешном завершении.
- `prompt` — копия задания с инструкцией о финальном резюме.

Проверяйте `status` с паузой, пока ожидаете результат. Если процесс из `pid` завершился без файла `status`, запуск аварийно прервался; для диагностики проверьте логи. Временный каталог сохраняется после завершения и удаляется вручную, когда больше не нужен.
