# Анализ логов — run_id 20261215-001902

## Краткое описание логов
- Источник: Confluence, страница "Logs export #5" (id 3506177)
- Период: 2026-12-14T20:14:03.550Z — 2026-12-14T20:30:00.118Z
- Приложение: com.example.mobileapp, build 2.15.0, iOS 18.1, iPhone 13
- Чувствительные данные (имя, email, телефон, IP, user_id, session_id) заменены метками: <USER_NAME>, <EMAIL>, <PHONE>, <IP>, <USER_ID>, <SESSION_ID>. Данные карты в анализ не включены.
- Найдено записей WARN/ERROR: 2 (объединены в 1 ошибку). Всего ошибок: 1.

## Ошибки

### ERR-20261215-001902-01 — Двойное списание за один заказ при повторе запроса оплаты по таймауту

- **Тип:** error (первичный сигнал: warn — таймаут запроса оплаты; итоговая запись: error от billing-reconciler)
- **Шаги пользователя перед ошибкой:**
  1. Вход в приложение (POST /api/v3/auth/login, status=200)
  2. Открыт экран Checkout, order_id=ORD-88213, amount=129.99 PLN
  3. Сеть: cellular, quality=poor, rtt_ms=1800
  4. Нажата кнопка Pay, способ оплаты card
  5. Клиент отправил POST /api/v3/payments (attempt=1, idempotency_key=null)
  6. Через 10000ms таймаут, клиент автоматически отправил повторный POST /api/v3/payments (attempt=2, idempotency_key=null)
  7. Клиент показал Payment success: payment_id=pay_7f22, открыт экран OrderConfirmation
- **Место сбоя:** сервер (payment-service не защищён от дублей) и клиент (повтор платежа без idempotency_key). Какая сторона первична, по логам определить нельзя.
- **Предполагаемая причина (предположение, не подтверждённый факт):** клиент повторил платёж без idempotency_key после таймаута 10000ms. Первый запрос не был отменён и завершился на сервере успешно (duration_ms=11180, дольше таймаута клиента). Сервер обработал оба запроса как независимые платежи, поэтому списал деньги дважды.
- **Строки логов, подтверждающие вывод:**
  - `2026-12-14T20:14:20.010Z INFO  [client] session_id=<SESSION_ID> Network: type=cellular quality=poor rtt_ms=1800`
  - `2026-12-14T20:14:24.420Z INFO  [client] session_id=<SESSION_ID> POST /api/v3/payments order_id=ORD-88213 amount=129.99 idempotency_key=null attempt=1`
  - `2026-12-14T20:14:34.421Z WARN  [client] session_id=<SESSION_ID> Payment request timeout after 10000ms, retry 1/2`
  - `2026-12-14T20:14:34.430Z INFO  [client] session_id=<SESSION_ID> POST /api/v3/payments order_id=ORD-88213 amount=129.99 idempotency_key=null attempt=2`
  - `2026-12-14T20:14:35.602Z INFO  [server] payment-service: payment_id=pay_7f21 order_id=ORD-88213 amount=129.99 status=captured duration_ms=11180`
  - `2026-12-14T20:14:36.915Z INFO  [server] payment-service: payment_id=pay_7f22 order_id=ORD-88213 amount=129.99 status=captured duration_ms=2480`
  - `2026-12-14T20:14:37.020Z INFO  [client] session_id=<SESSION_ID> Payment success: payment_id=pay_7f22`
  - `2026-12-14T20:30:00.118Z ERROR [server] billing-reconciler: order_id=ORD-88213 captured_payments=2 expected=1 total_charged=259.98 PLN payments=[pay_7f21, pay_7f22]`
- **Недостающие данные для точного вывода:**
  - логи payment-service о получении запросов (время получения и идентификатор запроса), чтобы подтвердить, какому запросу соответствует pay_7f21 и pay_7f22
  - причина задержки 11180ms первого запроса (нагрузка, платёжный шлюз, сеть)
  - поведение клиента: отменяется ли первый запрос при таймауте, и результат обработки ответа на attempt=1
  - наличие на сервере проверки дублей по order_id
  - возврат средств: в логах нет записей о возврате или отмене pay_7f21 или pay_7f22
  - воспроизводимость только на плохой сети или и на стабильной (в логах только один случай)
