# Configuration

Файл: `plugins/LagWarden/config.yml`. После правок: `/lag reload`.

**Не меняй** `config-version` руками.

| Ключ | Смысл |
|---|---|
| `language` | `ru` или `en` |
| `disabled-worlds` | миры, где плагин выключен |
| `metrics` | статистика bStats |
| `monitor.low-tps.threshold` | с какого TPS писать предупреждение |
| `cleaner.enabled` | автоочистка дропа |
| `limits.enabled` | лимит сущностей в чанке |
| `detector.enabled` | детектор лаг-машин |

Пороги детектора завышены специально. Если молчит на реальной лаг-машине — снижай `chunk-rate-per-second`, не `sustain-seconds`.

В Lite реакция детектора — только сообщение. Гасить: `/lag throttle`.

Тексты чата: `plugins/LagWarden/messages_ru.yml`. Цвета: `&a`, `&c`, `&#RRGGBB`.