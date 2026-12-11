# Freehand Subagents

Скрипт запускает интерактивного субагента Freehand в отдельной сессии tmux и направляет его результат в исходную панель. Нужны `bash`, `tmux` и CLI-команда `freehand`.

## Установка

```bash
git clone https://github.com/culnaen/freehand-subagents.git "$HOME/freehand-subagents"
cd /path/to/your/project
cat "$HOME/freehand-subagents/injected-instruction.md" >> AGENTS.md
```

## Запуск

В основной панели Freehand внутри tmux, из каталога проекта, подготовьте файл с заданием и выполните:

```bash
"$HOME/freehand-subagents/scripts/tmux-subagent" <slug> <prompt-file>
```

Чтобы выбрать модель и провайдер субагента независимо от настроек по умолчанию:

```bash
"$HOME/freehand-subagents/scripts/tmux-subagent" --provider openai-responses --model gpt-6-luna <slug> <prompt-file>
```

Оба параметра необязательны и передаются Freehand. Если их не указать, используются настройки Freehand; для модели другого провайдера может понадобиться указать оба параметра.

Для каждого работника используйте уникальный `slug` из букв, цифр, `_` и `-`. Скрипт отправит задание и выведет `Subagent started: <slug>`. По завершении работник отправит в исходную панель `SUBAGENT-DONE <slug>: <result>`. Если запуск не удался, сессия работника остаётся доступной для диагностики.
