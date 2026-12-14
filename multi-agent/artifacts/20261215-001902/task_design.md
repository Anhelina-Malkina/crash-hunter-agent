# Task design — run_id 20261215-001902

Режим: публикация выполнена (создана TMS-14).
Jira project key: TMS

## Итог
- Новых баг-репортов: 1
- Комментариев в существующие задачи: 0
- Спорных случаев: 0

## Поиск дублей в Jira
JQL: `project = TMS AND (text ~ "ORD-88213" OR text ~ "idempotency" OR text ~ "списание" OR text ~ "payment" OR text ~ "оплата")` — найдено 0 задач. Похожих задач нет, нужен новый баг-репорт.

## Баг-репорты (сортировка по Severity)

### 1. ERR-20261215-001902-01 (Severity: Critical)

- **ID ошибки:** ERR-20261215-001902-01
- **Summary:** Двойное списание за один заказ (ORD-88213, 2 × 129.99 PLN): клиент повторяет POST /api/v3/payments без idempotency_key после таймаута 10000ms на плохой сети, сервер обрабатывает оба запроса как независимые платежи
- **Precondition:** Пользователь авторизован (POST /api/v3/auth/login, status=200). Сеть: cellular, quality=poor, rtt_ms=1800. Открыт экран Checkout, заказ order_id=ORD-88213, amount=129.99 PLN, способ оплаты card.
- **Steps:** неизвестны. Воспроизведение не подтверждено, в логах один случай. Последовательность из логов:
  1. Вход в приложение
  2. Открыт экран Checkout, order_id=ORD-88213
  3. Нажата кнопка Pay, способ оплаты card (сеть cellular, poor)
  4. Клиент отправил POST /api/v3/payments (attempt=1, idempotency_key=null)
  5. Через 10000ms таймаут, клиент автоматически отправил повторный POST /api/v3/payments (attempt=2, idempotency_key=null)
  6. Клиент показал Payment success: payment_id=pay_7f22, открыт экран OrderConfirmation
- **Actual result:** По одному заказу ORD-88213 захвачено 2 платежа (pay_7f21 и pay_7f22), всего списано 259.98 PLN при ожидаемых 129.99 PLN. Вероятная причина (предположение): клиент повторил платёж без idempotency_key, первый запрос не был отменён и завершился на сервере успешно (duration_ms=11180, дольше таймаута клиента), а payment-service не отклонил дубль. Какая сторона первична, по логам определить нельзя. Пользователь видит успех только по pay_7f22. В логах нет записей о возврате или отмене платежей.
- **Фрагмент лога:**
```
2026-12-14T20:14:20.010Z INFO  [client] session_id=<SESSION_ID> Network: type=cellular quality=poor rtt_ms=1800
2026-12-14T20:14:24.420Z INFO  [client] session_id=<SESSION_ID> POST /api/v3/payments order_id=ORD-88213 amount=129.99 idempotency_key=null attempt=1
2026-12-14T20:14:34.421Z WARN  [client] session_id=<SESSION_ID> Payment request timeout after 10000ms, retry 1/2
2026-12-14T20:14:34.430Z INFO  [client] session_id=<SESSION_ID> POST /api/v3/payments order_id=ORD-88213 amount=129.99 idempotency_key=null attempt=2
2026-12-14T20:14:35.602Z INFO  [server] payment-service: payment_id=pay_7f21 order_id=ORD-88213 amount=129.99 status=captured duration_ms=11180
2026-12-14T20:14:36.915Z INFO  [server] payment-service: payment_id=pay_7f22 order_id=ORD-88213 amount=129.99 status=captured duration_ms=2480
2026-12-14T20:14:37.020Z INFO  [client] session_id=<SESSION_ID> Payment success: payment_id=pay_7f22
2026-12-14T20:30:00.118Z ERROR [server] billing-reconciler: order_id=ORD-88213 captured_payments=2 expected=1 total_charged=259.98 PLN payments=[pay_7f21, pay_7f22]
```
- **Expected result:** требует уточнения. Из логов следует только, что за заказ ORD-88213 должен быть захвачен 1 платёж (billing-reconciler: expected=1) на сумму 129.99 PLN.
- **Блокер для пользователя:** нет. Пользователь дошёл до экрана OrderConfirmation (Payment success), основан на логах клиента. При этом пользователю причинён финансовый ущерб (лишние 129.99 PLN).
- **Severity:** Critical. Пользователю дважды списаны деньги за один заказ (259.98 PLN вместо 129.99 PLN), возврат в логах не зафиксирован. Основной сценарий оплаты завершается, поэтому не Blocker. Проблема затрагивает деньги пользователя и без исправления может повторяться при таймаутах.
- **Priority:** заполняет QA
- **Environment:** iOS 18.1, iPhone 13, com.example.mobileapp build 2.15.0, окружение не указано в логах (источник: Confluence "Logs export #5", 2026-12-14)
- **Attachments:** заполняет QA
- **Assign:** QA team

**Недостающие данные (для уточнения в задаче):** логи payment-service о получении запросов; причина задержки 11180ms; отменяется ли первый запрос при таймауте на клиенте; есть ли серверная проверка дублей по order_id; был ли возврат средств; воспроизводимость на стабильной сети.

## Комментарии в существующие задачи
Нет.

## Спорные случаи (требуют решения человека)
Нет.

## Результат публикации
Режим публикации выполнен. Повторная проверка дублей (`project = TMS AND (text ~ "ERR-20261215-001902-01" OR text ~ "ORD-88213")`) — 0 задач.

### Созданные задачи
- TMS-14 — https://malkinaqai.atlassian.net/browse/TMS-14 — [ERR-20261215-001902-01] Двойное списание за один заказ (ORD-88213, 2 × 129.99 PLN): повторный POST /api/v3/payments без idempotency_key после таймаута 10000ms на плохой сети (Severity: Critical, тип Bug, label ERR-20261215-001902-01)

### Комментарии в существующие задачи
Нет.

Примечание: Priority, Attachments и Assignee не заданы (заполняет QA).
