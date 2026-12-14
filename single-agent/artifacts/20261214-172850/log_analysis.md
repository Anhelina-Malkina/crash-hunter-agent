# Log Analysis — run 20261214-172850

## Описание логов
- Источник: страница Confluence 2850817 «Logs export #2» (имитация Grafana)
- Период: 2026-12-12T09:15:40Z — 2026-12-12T09:21:05Z (~5,5 мин)
- Приложение: com.example.mobileapp, build 2.14.1 (обновление с 2.14.0), iOS 18.1, «iPhone 13»
- Сервис: auth-service, API v3
- Чувствительные данные заменены метками: `<USER_ID>`, `<USER_NAME>`, `<USER_EMAIL>`, `<USER_PHONE>`, `<IP>`, `<SESSION>`
- Найдено записей WARN/ERROR: 11 → объединены в 2 ошибки

## Анонимизированный фрагмент лога (только строки, связанные с ошибками, с контекстом)
```
L2  09:15:40.031Z INFO  [client] <SESSION> App updated: previous_build=2.14.0 build=2.14.1
L3  09:15:41.210Z INFO  [client] <SESSION> Opened screen: Loading
L4  09:15:41.744Z INFO  [server] POST /api/v3/auth/refresh ip=<IP> user_id=<USER_ID> client_build=2.14.1
L5  09:15:41.802Z ERROR [server] auth-service: Token validation failed: unknown signing key kid=k-2026-12 (known keys: k-2026-11)
L6  09:15:41.803Z INFO  [server] POST /api/v3/auth/refresh user_id=<USER_ID> status=401 duration_ms=59
L7  09:15:41.990Z WARN  [client] <SESSION> Auth refresh failed: 401 Unauthorized, retry 1/3
L8  09:15:44.020Z WARN  [client] <SESSION> Auth refresh failed: 401 Unauthorized, retry 2/3
L9  09:15:48.051Z WARN  [client] <SESSION> Auth refresh failed: 401 Unauthorized, retry 3/3
L10 09:15:48.112Z ERROR [client] <SESSION> Auth failed after 3 retries, redirect to login screen
L11 09:15:49.300Z INFO  [client] <SESSION> Opened screen: Login
L12 09:15:58.640Z INFO  [client] <SESSION> Tap: LoginWithApple
L13 09:15:59.410Z INFO  [server] POST /api/v3/auth/login provider=apple ip=<IP> user_id=<USER_ID> status=200 issued_kid=k-2026-12
L14 09:15:59.702Z ERROR [server] auth-service: Token validation failed: unknown signing key kid=k-2026-12 (known keys: k-2026-11)
L15 09:15:59.703Z INFO  [server] GET /api/v3/profile user_id=<USER_ID> status=401 duration_ms=14
L16 09:15:59.890Z ERROR [client] <SESSION> Profile load failed: 401 Unauthorized
L17 09:16:00.105Z INFO  [client] <SESSION> Opened screen: Loading
L18 09:17:30.110Z WARN  [client] <SESSION> Loading screen timeout: 90s, no profile data
L19 09:17:42.330Z INFO  [client] <SESSION> App moved to background
L20 09:21:05.118Z WARN  [server] auth-service: 1284 failed token validations in last 5 min, kid=k-2026-12
```
(L1 — INFO с данными устройства и пользователя. Номера L — порядковые в выборке выше.)

## Ошибки

### ERR-20261214-172850-01 — ERROR (с сопутствующими WARN)
- **Тип:** error (записи ERROR на сервере и клиенте + WARN retry; объединены: L5–L10, L13–L16, L20)
- **Шаги пользователя перед ошибкой:**
  1. Обновление приложения 2.14.0 → 2.14.1 и запуск (экран Loading) — L2–L3
  2. Клиент автоматически вызывает `POST /auth/refresh` — L4
  3. После 3 неудачных retry пользователь перенаправлен на экран Login — L10–L11
  4. Пользователь нажимает «LoginWithApple» — L12
  5. Сервер отвечает 200 и выдаёт токен с `kid=k-2026-12` — L13
  6. Клиент запрашивает профиль (`GET /profile`) — L15
- **Место сбоя:** сервер (auth-service)
- **Предполагаемая причина:** (предположение) auth-service знает только ключ подписи `k-2026-11`, а токены подписываются/выдаются ключом `k-2026-12` — рассинхрон ротации ключей подписи между сервисом выдачи токенов и сервисом валидации. Из-за этого токены отклоняются и при refresh, и сразу после успешного логина.
- **Подтверждающие строки:** L5, L13, L14 (одинаковое «unknown signing key kid=k-2026-12 (known keys: k-2026-11)»), L6, L15 (401), L20 (1284 неудачных валидаций за 5 мин с `kid=k-2026-12` — масштаб больше одного пользователя)
- **Недостающие данные для точного вывода:**
  - конфигурация/история ротации ключей auth-service, время деплоя ключа k-2026-12
  - какой сервис подписал токен и почему выдан kid, неизвестный валидатору
  - затронуты ли пользователи других билдов/платформ (L20 не разбит по билдам/платформам) и только ли токены с k-2026-12
  - связана ли ошибка с обновлением клиента до 2.14.1 (в логе нет данных о пользователях без обновления)
  - ожидаемое поведение при неудаче refresh после 3 retry (спецификация)

### ERR-20261214-172850-02 — WARN
- **Тип:** warn (экран Loading, таймаут 90 с)
- **Шаги пользователя перед ошибкой:**
  1. Логин через Apple (сервер 200) — L12–L13
  2. Запрос профиля вернул 401, клиент залогировал ошибку — L15–L16
  3. Клиент открывает экран Loading — L17
  4. Ожидание ~90 с без данных профиля — L18
  5. Приложение уходит в фон (действие пользователя/системы по логу неизвестно) — L19
- **Место сбоя:** клиент
- **Предполагаемая причина:** (предположение) после ошибки загрузки профиля (401) клиент не показывает ошибку и не возвращает на Login/повторяет авторизацию, а остаётся на Loading до таймаута 90 с; триггером является ERR-01.
- **Подтверждающие строки:** L16 (Profile load failed), L17 (переход на Loading), L18 (timeout 90s, no profile data), L19
- **Недостающие данные для точного вывода:**
  - логика клиента при ошибке загрузки профиля (ретраи, обработка 401)
  - что видит пользователь в течение 90 с (индикатор, сообщение об ошибке)
  - причина ухода приложения в фон (действие пользователя или систем)
  - поведение клиента при таймауте (после L18 нет записей о переходе/повторе)
  - ожидаемое поведение (спецификация таймаута и показа ошибки)

## Противоречия в логах
Не обнаружены.

## Log Analysis Gate
- [x] Ошибки обнаружены и описаны (2)
- [x] Чувствительные данные (имя, email, телефон, user_id, IP, session_id) заменены метками
- [x] Результат сохранён в log_analysis.md
