# Task design — run_id 20261215-001654

Режим: подготовка (в Jira ничего не создано). Jira project: TMS.

## Итог
- Новых баг-репортов: 1
- Комментариев в существующие задачи: 0
- Спорных случаев: 0

## Результаты поиска дублей в Jira
Поиск по cart / корзина / process death / CartRepository в проекте TMS:
- TMS-12 — SQLiteFullException при сохранении корзины на заполненном диске (Android 2.14.0, ERR-20261214-173334-03). Другая ошибка: причина — нехватка места на диске при локальном сохранении. В текущем случае ошибка другая (storage=memory, нет персистентного хранилища, process_death), build 2.15.0. Не дубль, связанная задача.
- TMS-11 — сбой распаковки каталога (ENOSPC). Не относится к корзине.

## Баг-репорты (сортировка по Severity: Major)

### Баг-репорт 1
- **ID ошибки:** ERR-20261215-001654-01
- **Summary:** [Android 2.15.0] Корзина становится пустой после завершения процесса в фоне (process_death): CartRepository не находит сохранённую корзину (storage=memory), на сервере корзины нет
- **Precondition:** Пользователь авторизован (POST /api/v3/auth/login, status=200); в корзине 2 позиции (SKU-10442 qty=1, SKU-20817 qty=2, cart_size=3, total=247.90 PLN); корзина хранится в памяти и синхронизируется с сервером только при оформлении заказа (storage=memory, sync_on_checkout=true)
- **Steps:**
  1. Войти в приложение
  2. Открыть экран Catalog
  3. Добавить товар SKU-10442 qty=1
  4. Добавить товар SKU-20817 qty=2
  5. Свернуть приложение
  6. Дождаться завершения процесса системой (в логе через ~4 мин 18 с: onTrimMemory TRIM_MEMORY_COMPLETE, reason=process_death). Как стабильно воспроизвести process death вручную — неизвестно (требует уточнения)
  7. Запустить приложение заново (cold_start=true) и открыть экран Cart
- **Actual result:** После process death и холодного старта экран Cart показывает пустое состояние (empty_state=true), хотя в корзине было 3 единицы товара. CartRepository: restore failed, no persisted cart found (storage=memory), restored_items=0; сервер на GET /api/v3/cart вернул items=0, так как синхронизации не было. Вероятная причина (предположение): корзина хранится только в памяти и синхронизируется только при checkout, поэтому состояние потеряно вместе с процессом.
- **Фрагмент лога:**
  ```
  2026-12-14T19:05:33.875Z DEBUG [client] session_id=<SESSION_ID_1> Cart sync skipped: storage=memory sync_on_checkout=true
  2026-12-14T19:05:40.112Z INFO  [client] session_id=<SESSION_ID_1> App moved to background
  2026-12-14T19:09:58.640Z WARN  [client] session_id=<SESSION_ID_1> onTrimMemory level=TRIM_MEMORY_COMPLETE
  2026-12-14T19:10:02.003Z INFO  [client] session_id=<SESSION_ID_2> user_id=<USER_ID> Session started: cold_start=true reason=process_death build=2.15.0 platform=Android
  2026-12-14T19:10:02.711Z INFO  [server] GET /api/v3/cart user_id=<USER_ID> status=200 items=0
  2026-12-14T19:10:04.390Z INFO  [client] session_id=<SESSION_ID_2> Opened screen: Cart
  2026-12-14T19:10:04.395Z ERROR [client] session_id=<SESSION_ID_2> CartRepository: restore failed, no persisted cart found (storage=memory) expected_from_state=true restored_items=0
  2026-12-14T19:10:04.398Z INFO  [client] session_id=<SESSION_ID_2> Cart screen shown: empty_state=true
  ```
- **Expected result:** Требует уточнения. В логах есть expected_from_state=true (клиент ожидал восстановить корзину), но нет данных, предусмотрено ли дизайном хранение корзины на диске или на сервере до checkout.
- **Блокер для пользователя:** Нет — по логам приложение не падает, экран Cart открывается (пустой), пользователь может добавить товары заново. Вывод основан на отсутствии crash/exception в логах.
- **Severity:** Major — потеря собранной корзины (данные пользователя) после ухода приложения в фон; обходной путь есть (добавить товары заново), но пользователь теряет результат своих действий и может отказаться от покупки.
- **Priority:** заполняет QA
- **Environment:** Android 14, Samsung Galaxy A54, com.example.mobileapp build=2.15.0; окружение (prod/stage) — не указано в логах
- **Attachments:** заполняет QA
- **Assign:** QA team
- **Связанные задачи (для информации):** TMS-12 (потеря локального сохранения корзины, другая причина)

## Результат публикации
Режим: публикация. Повторная проверка дублей (text ~ ERR-20261215-001654-01) — совпадений нет.
Созданные задачи:
- TMS-13 — https://malkinaqai.atlassian.net/browse/TMS-13 — [Android 2.15.0] Корзина становится пустой после завершения процесса в фоне (process_death): CartRepository не находит сохранённую корзину (storage=memory), на сервере корзины нет (ERR-20261215-001654-01, Severity: Major)
Задачи с добавленным комментарием: нет.
Примечание: Priority, Attachments и Assignee не заполнены (заполняет QA).

## Комментарии в существующие задачи
Нет.

## Спорные случаи (требуют решения человека)
Нет.
