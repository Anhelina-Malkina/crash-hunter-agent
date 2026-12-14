# Task Design — run 20261214-172850

Jira: проект TMS (Mobile App Sandbox), тип «Баг». Severity/Priority/Assignee в форме создания отсутствуют — Severity и «Assign: QA team» указываются в описании и метках; Priority и Attachments заполняет QA.

## Результаты поиска похожих задач в Jira
JQL по `signing key`, `k-2026-12`, `Token validation`, `auth refresh`, `401`; summary ~ auth/token/login/Loading/профиль в проекте TMS: **задач не найдено**. Существующие TMS-6 и TMS-7 относятся к купонам (другая функциональность) и не совпадают. → оба бага новые. Спорных случаев нет.

Список отсортирован по Severity (Blocker → Critical → Major → Minor).

---

## Баг 1 — Blocker
- **ID ошибки:** ERR-20261214-172850-01
- **Summary:** [iOS 2.14.1] Auth-service отклоняет токены с kid=k-2026-12 (unknown signing key): refresh и profile возвращают 401 даже сразу после успешного логина через Apple
- **Precondition:** Приложение обновлено с 2.14.0 до 2.14.1; на сервере токены выдаются с kid=k-2026-12, а auth-service знает только ключ k-2026-11
- **Steps:** неизвестны (по логам: запуск после обновления → автоматический refresh токена → 3 retry → экран Login → LoginWithApple → загрузка профиля). Воспроизводимость на других пользователях/платформах не подтверждена
- **Actual result:** `POST /auth/refresh` возвращает 401, клиент после 3 retry перенаправляет на Login. Повторный логин через Apple проходит (200, issued_kid=k-2026-12), но следующий `GET /profile` снова 401 с той же причиной. Вероятная причина (предположение): рассинхрон ротации ключей подписи — auth-service не знает ключ k-2026-12. По серверному логу за 5 минут 1284 неудачные валидации с этим kid.
- **Фрагмент лога:**
```
09:15:40.031Z INFO  [client] <SESSION> App updated: previous_build=2.14.0 build=2.14.1
09:15:41.744Z INFO  [server] POST /api/v3/auth/refresh ip=<IP> user_id=<USER_ID> client_build=2.14.1
09:15:41.802Z ERROR [server] auth-service: Token validation failed: unknown signing key kid=k-2026-12 (known keys: k-2026-11)
09:15:41.803Z INFO  [server] POST /api/v3/auth/refresh user_id=<USER_ID> status=401 duration_ms=59
09:15:48.112Z ERROR [client] <SESSION> Auth failed after 3 retries, redirect to login screen
09:15:59.410Z INFO  [server] POST /api/v3/auth/login provider=apple ip=<IP> user_id=<USER_ID> status=200 issued_kid=k-2026-12
09:15:59.702Z ERROR [server] auth-service: Token validation failed: unknown signing key kid=k-2026-12 (known keys: k-2026-11)
09:15:59.703Z INFO  [server] GET /api/v3/profile user_id=<USER_ID> status=401 duration_ms=14
09:15:59.890Z ERROR [client] <SESSION> Profile load failed: 401 Unauthorized
09:21:05.118Z WARN  [server] auth-service: 1284 failed token validations in last 5 min, kid=k-2026-12
```
- **Expected result:** токен, выданный при логине/refresh, успешно проходит валидацию; refresh и `GET /profile` возвращают 200
- **Блокер для пользователя:** да — пользователь не может получить авторизованный доступ: ни refresh, ни повторный логин не дают рабочего токена (профиль не загружается).
- **Severity:** Blocker — полная потеря доступа к авторизованной части приложения без обходного пути в логах; 1284 отказа за 5 мин указывают на массовость.
- **Priority:** заполняет QA
- **Environment:** iOS 18.1, iPhone 13, build 2.14.1 (с 2.14.0), backend API v3, auth-service (known keys: k-2026-11)
- **Attachments:** заполняет QA
- **Assign:** QA team

---

## Баг 2 — Major
- **ID ошибки:** ERR-20261214-172850-02
- **Summary:** [iOS 2.14.1] После ошибки загрузки профиля (401) экран Loading висит 90 с без данных и без перехода/сообщения об ошибке
- **Precondition:** Пользователь залогинился через Apple, но `GET /profile` возвращает 401 (см. ERR-20261214-172850-01)
- **Steps:** неизвестны (по логам: LoginWithApple → профиль 401 → экран Loading → ожидание)
- **Actual result:** После `Profile load failed: 401` клиент открывает экран Loading и остаётся на нём до таймаута 90 с (`no profile data`). Записей о показе ошибки, повторе или возврате на Login нет. Вероятная причина (предположение): клиент не обрабатывает ошибку загрузки профиля и ждёт данные до таймаута.
- **Фрагмент лога:**
```
09:15:59.703Z INFO  [server] GET /api/v3/profile user_id=<USER_ID> status=401 duration_ms=14
09:15:59.890Z ERROR [client] <SESSION> Profile load failed: 401 Unauthorized
09:16:00.105Z INFO  [client] <SESSION> Opened screen: Loading
09:17:30.110Z WARN  [client] <SESSION> Loading screen timeout: 90s, no profile data
09:17:42.330Z INFO  [client] <SESSION> App moved to background
```
- **Expected result:** требует уточнения (вероятно, сообщение об ошибке/повтор/возврат на Login без ожидания 90 с)
- **Блокер для пользователя:** не известно — приложение не падает, но 90 с пользователь без обратной связи; причина ухода в фон неизвестна.
- **Severity:** Major — пользователь на ~90 с застревает на экране загрузки без сообщения об ошибке; сопутствующий дефект к ERR-01, сам по себе данные не теряются.
- **Priority:** заполняет QA
- **Environment:** iOS 18.1, iPhone 13, build 2.14.1
- **Attachments:** заполняет QA
- **Assign:** QA team

---

## Спорные случаи, требующие решения человека
Нет. (ERR-02 вызвана ERR-01, но это отдельная проблема клиентской обработки ошибки — «одна проблема = один баг».)

## Task Design Gate
- [x] task_design.md создан
- [x] Completion Criteria task-design выполнены
- [x] У каждого бага есть ID ошибки
- [x] Нет чувствительных данных
- [x] Проект Jira определён: TMS (id 10001)

## Результаты публикации в Jira
Jira подтвердила создание обеих задач (Jira Gate пройден). Комментарии в существующие задачи не добавлялись (совпадений нет).

| Severity | ID ошибки | Задача | Ссылка | Название |
|---|---|---|---|---|
| Blocker | ERR-20261214-172850-01 | TMS-8 | https://malkinaqai.atlassian.net/browse/TMS-8 | [iOS 2.14.1] Auth-service отклоняет токены с kid=k-2026-12 (unknown signing key): refresh и profile возвращают 401 даже сразу после логина через Apple |
| Major | ERR-20261214-172850-02 | TMS-9 | https://malkinaqai.atlassian.net/browse/TMS-9 | [iOS 2.14.1] После ошибки загрузки профиля (401) экран Loading висит 90 с без данных и без сообщения об ошибке |
