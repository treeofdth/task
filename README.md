## Запуск

```bash
docker compose up --build
```

Сервис слушает `:8080`, provider-simulator — `:8081`. Проверка готовности:

```bash
curl -s http://localhost:8080/health
```

Остановка с сохранением данных: `docker compose down` (без `-v`, чтобы не
удалять volume `candidate-data`).

## Ручная проверка

```bash
# 1. Создать операцию
curl -s -X POST http://localhost:8080/operations \
  -H 'Content-Type: application/json' \
  -d '{"operationId":"op-demo-1","amount":"1000.00","currency":"RUB","description":"Оплата заказа"}'
# -> 201, status=CREATED

# Повторное создание -> 409
curl -i -X POST http://localhost:8080/operations \
  -H 'Content-Type: application/json' \
  -d '{"operationId":"op-demo-1","amount":"1000.00","currency":"RUB"}'

# 2. Отправить
curl -i -X POST http://localhost:8080/operations/op-demo-1/submit
# -> 202, status=PROCESSING

# Повторный submit -> 200, состояние не меняется, новый intent не создаётся
curl -i -X POST http://localhost:8080/operations/op-demo-1/submit

# 3. Дождаться callback от provider-simulator и проверить финальный статус
curl -s http://localhost:8080/operations/op-demo-1
# -> status=COMPLETED (или REJECTED), providerPaymentId заполнен

# 4. История переходов
curl -s http://localhost:8080/operations/op-demo-1/events
# -> [CREATED, SUBMITTED, PROVIDER_ACCEPTED, COMPLETED]

# 5. Конкурентные submit — ровно один 202, остальные 200
for i in $(seq 1 10); do
  curl -s -o /dev/null -w "%{http_code} " -X POST http://localhost:8080/operations/op-demo-1/submit
done
echo
```

### Проверка восстановления после перезапуска

```bash
curl -s -X POST http://localhost:8080/operations \
  -H 'Content-Type: application/json' \
  -d '{"operationId":"op-demo-2","amount":"250.00","currency":"RUB"}'
curl -i -X POST http://localhost:8080/operations/op-demo-2/submit

# Сразу же остановить сервис (эмулируя падение между сохранением intent и
# получением ответа провайдера) и поднять заново, не удаляя volume:
docker compose stop candidate-service
docker compose start candidate-service

# После старта сервис сам находит незавершённые PROCESSING-операции и
# продолжает отправку с тем же Idempotency-Key.
curl -s http://localhost:8080/operations/op-demo-2
```

## Модель состояний и главный инвариант

`CREATED -> PROCESSING -> {COMPLETED | REJECTED}`

Финальный статус выставляется **только** обработчиком `/receipts`. Ответ
провайдера на `POST /payments` (транспортный `202 Accepted`) используется
только чтобы сохранить `providerPaymentId` — он никогда не переводит
операцию в финальное состояние и никогда не возвращает её из финального
состояния обратно.

## Как обеспечивается атомарность и отсутствие дублей

- **Хранилище**: SQLite, `journal_mode=WAL`, файл на volume `/data`.
- **Критические секции** (`create`, `submit`, применение receipt,
  фиксация `providerPaymentId`) выполняются под общим `asyncio.Lock` +
  транзакцией `BEGIN IMMEDIATE ... COMMIT/ROLLBACK` в `app/repository.py`.
  Это гарантирует, что при конкурентных запросах ровно один запрос переводит
  операцию `CREATED -> PROCESSING` и создаёт `SUBMITTED`-событие; остальные
  видят уже сохранённое состояние и получают `200` с текущим телом.
- **Лок не удерживается на время внешнего HTTP-вызова**: `submit`
  фиксирует intent и коммитит транзакцию, после чего лок освобождается и
  только затем в фоне (`asyncio.create_task`) выполняется вызов провайдера.
  Поэтому callback, пришедший раньше HTTP-ответа провайдера, спокойно
  обрабатывается параллельно.
- **Idempotency-Key = operationId** во всех попытках вызова `/payments`,
  включая ретраи и восстановление после рестарта — провайдер всегда
  возвращает тот же `providerPaymentId`, второй платёж не создаётся.
- **Receipts** обрабатываются одной транзакцией (`process_receipt`):
  - первая валидная квитанция устанавливает связь `providerPaymentId`;
  - несовпадающий `providerPaymentId` после установления связи -> `409`;
  - повтор той же квитанции -> `204`, новый переход не создаётся;
  - поздняя квитанция с противоположным результатом -> `204`, фиксируется
    как `RECEIPT_IGNORED`-событие, финальный статус не меняется.
- **eventId** — монотонно возрастающий `AUTOINCREMENT`, возрастает в
  пределах каждой операции (как подмножество глобально возрастающей
  последовательности).

## Устойчивость к сетевым сбоям

- Провайдерный клиент (`app/provider_client.py`) различает:
  - `ProviderUnavailable` — сетевые ошибки/таймауты и `5xx` (включая `503`)
    -> ограниченный ретрай с exponential backoff + jitter
    (`app/worker.py`, настраивается через `SUBMIT_MAX_ATTEMPTS`,
    `SUBMIT_BASE_DELAY`, `SUBMIT_MAX_DELAY`);
  - `ProviderRejected` — неретраибл `4xx` -> операция остаётся `PROCESSING`
    и ждёт callback.
- После сетевой ошибки операция никогда не переводится в `REJECTED`
  локально — только callback решает финальный статус.
- **Периодический sweep** (`worker.sweep_loop`, интервал
  `SWEEP_INTERVAL`) повторно инициирует вызов провайдера для операций
  `PROCESSING`, у которых `providerPaymentId` всё ещё не известен локально
  (например, если ретраи исчерпались или процесс упал до сохранения
  ответа) — с тем же Idempotency-Key, поэтому повторный платёж не создаётся.
- **Восстановление при старте**: все операции в `PROCESSING` немедленно
  переотправляются на провайдер с тем же ключом.
- **Graceful shutdown**: фоновые задачи корректно отменяются
  (`worker.shutdown`) при остановке процесса, без потери персистентного
  состояния (сам intent уже был закоммичен раньше).

## Структурированные журналы

Все ключевые события (`provider accepted`, ретраи, ошибки, recovery, sweep)
логируются с `operationId`, `providerPaymentId` и номером попытки через
стандартный `logging` (см. `app/worker.py`, `app/main.py`).

## Переменные окружения

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `PROVIDER_URL` | адрес provider-simulator | `http://provider-simulator:8081` |
| `DB_PATH` | путь к файлу SQLite | `/data/payments.db` |
| `SUBMIT_MAX_ATTEMPTS` | макс. попыток вызова провайдера за один запуск воркера | `8` |
| `SUBMIT_BASE_DELAY` / `SUBMIT_MAX_DELAY` | базовая/макс. задержка backoff (сек.) | `0.5` / `20` |
| `SWEEP_INTERVAL` | период фонового sweep (сек.) | `30` |
| `PROVIDER_TIMEOUT` | таймаут HTTP-вызова провайдера (сек.) | `10` |

## Известные ограничения

- Один процесс `uvicorn` (без нескольких воркеров) — синхронизация внутри
  процесса через `asyncio.Lock` + SQLite `BEGIN IMMEDIATE`. Для
  горизонтального масштабирования потребовалась бы внешняя БД с
  row-level locking (Postgres) вместо SQLite.
