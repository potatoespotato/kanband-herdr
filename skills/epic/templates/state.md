# {epic}, {date}, ORCH={orch}

Доска `{board}`, ветка интеграции `{integration_branch}`, старт: {start_counts}.

## Калибровка

| время | per_agent ГиБ | per_merge_train ГиБ | причина (used, живые агенты/трейны) |
|---|---|---|---|
| старт | {per_agent} | {per_merge_train} | значения политики |

## Карточки

| card | terminal | status | note |
|---|---|---|---|

status: queued · started · assessment · questions · working · to_merge · merged · stopped

## Очередь

(порядок запуска; «после X» — стек или blocked_by)

Переписка, решения и хронология — `relay log --epic {board}/{epic}`.

## Merge-train

| N | terminal | cards | integration после | статус |
|---|---|---|---|---|
