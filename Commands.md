# Commands

Основная команда: `/lagwarden`. Короткие имена: `/lag`, `/lagw`.

## Lite

| Команда | Право | Что делает |
|---|---|---|
| `/lag` | `lagwarden.use` | TPS, MSPT, память, сущности |
| `/lag help` | `lagwarden.use` | Список команд |
| `/lag chunks` | `lagwarden.chunks` | Топ тяжёлых чанков |
| `/lag entities` | `lagwarden.entities` | Разбивка сущностей |
| `/lag tp <номер>` | `lagwarden.tp` | Телепорт к чанку из списка |
| `/lag inspect <номер>` | `lagwarden.inspect` | Карточка чанка |
| `/lag scan` | `lagwarden.scan` | Внеочередной проход сканера |
| `/lag clear` | `lagwarden.clear` | Ручная очистка дропа |
| `/lag throttle 1` | `lagwarden.throttle` | Замедлить найденную машину |
| `/lag unthrottle all` | `lagwarden.throttle` | Снять все замедления |
| `/lag throttles` | `lagwarden.throttle` | Что сейчас замедлено |
| `/lag self` | `lagwarden.self` | Нагрузка самого плагина |
| `/lag reload` | `lagwarden.reload` | Перечитать конфиг |

Сила троттлинга: 0–4 (x1 / x2 / x4 / x8 / x16). По умолчанию x8, 120 секунд. **Блоки не ломаются.**

## Pro

В Lite эти команды отвечают «только в Pro».

| Команда | Право |
|---|---|
| `/lagw history` | `lagwarden.history` |
| `/lagw profile` | `lagwarden.profile` |
| `/lagw ignore chunk` | `lagwarden.ignore` |
| `/lagw report` | `lagwarden.report` |
| `/lagw test` | `lagwarden.admin` |