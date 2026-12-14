# Итоговый отчёт — run_id 20261215-001902

## Статус: SUCCESS

Источник: Confluence, страница 3506177 ("Logs export #5"). Jira: TMS. Qase: CH.

## Ошибки в логах
- ERR-20261215-001902-01 — двойное списание за заказ ORD-88213 (259.98 PLN вместо 129.99 PLN): на плохой сети запрос оплаты завис дольше 10 с, клиент повторил POST /api/v3/payments, оба раза с idempotency_key=null, сервер создал два платежа (pay_7f21, pay_7f22). Причина — предположение; возврат средств в логах не зафиксирован.

## Jira
- TMS-14 — https://malkinaqai.atlassian.net/browse/TMS-14 (ERR-20261215-001902-01, Severity Critical)
- Комментарии в существующие задачи: нет.

## Qase (проект CH)
- Сьют ID 9 — https://app.qase.io/project/CH?suite=9
- CH-27 (TC-1) — https://app.qase.io/case/CH-27
- CH-28 (TC-2) — https://app.qase.io/case/CH-28
- CH-29 (TC-3) — https://app.qase.io/case/CH-29
- CH-30 (TC-4, граничный) — https://app.qase.io/case/CH-30
- CH-31 (CL-1, чек-лист как тест-кейс) — https://app.qase.io/case/CH-31

## Спорные случаи и замечания
- Спорных случаев нет.
- Требует уточнения: ожидаемое поведение сервера на повтор с тем же ключом, поведение клиента на границе 10000 ms, способ эмуляции задержки.
- CL-1 создан как обычный тест-кейс (нет сущности чек-листа).
- Ожидаемые результаты кейсов дописаны сабагентом через обновление только что созданных кейсов.
- Ссылки Qase собраны по шаблону и не проверены.
- В TMS-14 Priority, Attachments, Assignee не заполнены (заполняет QA).

## Quality Gates
Log Analysis, Task Design, Jira, Test Design, Qase, Final — пройдены.
