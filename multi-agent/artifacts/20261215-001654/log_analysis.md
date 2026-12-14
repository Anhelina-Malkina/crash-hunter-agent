# Анализ логов — run_id 20261215-001654

## Краткое описание логов
- Источник: Confluence, страница "Logs export #4" (id 3407873)
- Период: 2026-12-14T19:05:11.402Z — 2026-12-14T19:10:04.398Z
- Приложение: com.example.mobileapp, build=2.15.0, platform=Android, os=14, device="Samsung Galaxy A54"
- Чувствительные данные заменены метками: <USER_NAME>, <EMAIL>, <IP>, <USER_ID>, <SESSION_ID_1> (первая сессия), <SESSION_ID_2> (вторая сессия)
- Найдено записей: ERROR — 1, WARN — 1 (связана с той же ошибкой). Crash и exception отсутствуют.
- Всего найдено ошибок: 1

## Ошибки

### ERR-20261215-001654-01
- **Тип:** error (связанная запись: warn)
- **Шаги пользователя перед ошибкой:**
  1. Вход в приложение (POST /api/v3/auth/login, status=200)
  2. Открыт экран Catalog
  3. Добавлен товар sku=SKU-10442 qty=1 (cart_size=1)
  4. Добавлен товар sku=SKU-20817 qty=2 (cart_size=3, total=247.90 PLN)
  5. Приложение свернуто (App moved to background)
  6. Через ~4 мин 18 с система запросила освобождение памяти (onTrimMemory TRIM_MEMORY_COMPLETE), процесс приложения завершён (reason=process_death)
  7. Приложение запущено заново (cold_start=true), открыт экран Cart
- **Место сбоя:** клиент (основное: CartRepository); серверная часть вернула пустую корзину, так как синхронизации не было
- **Предполагаемая причина (предположение, не подтверждённый факт):** корзина хранится только в памяти (storage=memory) и синхронизируется с сервером только при оформлении заказа (sync_on_checkout=true). При завершении процесса в фоне (process death) состояние корзины потеряно, на сервере корзины нет (items=0), поэтому восстановить её нельзя, и пользователь видит пустую корзину.
- **Строки логов, подтверждающие вывод:**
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
- **Недостающие данные для точного вывода:**
  - нет информации, предусмотрено ли в дизайне хранение корзины на диске или на сервере до checkout (ожидаемое поведение)
  - нет логов о сохранении состояния (onSaveInstanceState) и его восстановлении после process death
  - неизвестно, воспроизводится ли проблема на других устройствах/версиях ОС и без process death (например, при обычном возврате из фона)
  - нет сообщения пользователю об очистке корзины (в логах только empty_state=true)
