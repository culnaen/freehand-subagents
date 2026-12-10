# Freehand Subagents

Skill для запуска субагентов Freehand в отдельных сессиях tmux и получения результата в основной сессии. Нужны установленные `tmux` и CLI-команда `freehand`.

## Установка

```bash
npx skills add evgenyigumnov/freehand-subagents --skill tmux-subagent
```

## Запуск

1. В терминале создайте основную tmux-сессию:

   ```bash
   tmux new -s freehand-main
   ```

2. В открывшейся сессии запустите Freehand:

   ```bash
   freehand
   ```

3. Дождитесь интерфейса Freehand и попросите его применить skill `tmux-subagent`, указав задачу для субагента. Skill создаст отдельную tmux-сессию, запустит в ней Freehand и вернёт короткий результат в основную сессию.

Чтобы отключиться от tmux, нажмите `Ctrl+B`, отпустите клавиши и нажмите `D`. Сессия продолжит работать. Вернуться можно командой:

```bash
tmux attach -t freehand-main
```
