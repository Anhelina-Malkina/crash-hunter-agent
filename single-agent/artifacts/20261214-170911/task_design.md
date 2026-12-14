# Task Design — run 20261214-170911

Jira: проект TMS (Mobile App Sandbox), тип «Баг». Поле Severity/Priority/Assignee в форме создания отсутствуют — Severity и «Assign: QA team» указаны в описании; Priority и Attachments заполняет QA.

## Результаты поиска похожих задач в Jira
JQL по `NullReferenceException`, `coupon_winter_2026`, `BonusPopup`, `DailyBonus`, `SIGABRT`, а также summary ~ coupon/crash/bonus в проекте TMS: **задач не найдено** → оба бага новые. Спорных случаев нет.

Список отсортирован по Severity (Blocker → Critical → Major → Minor).

---

## Баг 1 — Critical
- **ID ошибки:** ERR-20261214-170911-01
- **Summary:** [Android 2.14.0] Краш приложения (NullReferenceException в BonusPopup.ShowCoupon) при получении ежедневного бонуса day=7, если купон выдан сервером, но отсутствует в content bundle
- **Precondition:** Пользователь авторизован; загружен content bundle 2026.12.05; на сервере для бонуса day=7 настроен купон `coupon_winter_2026`, которого нет в bundle
- **Steps:** неизвестны (по логам: Home → DailyBonus → тап ClaimBonus day=7). Воспроизводимость на других пользователях/днях не подтверждена
- **Actual result:** После ответа сервера 200 на claim клиент не находит купон в bundle (WARN), в `BonusPopup.ShowCoupon` возникает NullReferenceException, приложение завершается SIGABRT (uptime 9 с). Вероятная причина (предположение): отсутствие null-проверки конфига купона при рассинхроне серверного и клиентского контента.
- **Фрагмент лога:**
```
18:41:11.045Z INFO  [client] <SESSION_A> Tap: ClaimBonus day=7
18:41:11.389Z INFO  [server] POST /api/v3/bonus/claim user_id=<USER_ID> day=7 status=200 duration_ms=341
18:41:11.390Z DEBUG [server] Bonus granted: user_id=<USER_ID> items=[points:500, coupon_id=coupon_winter_2026]
18:41:11.402Z WARN  [client] <SESSION_A> Coupon not found in content bundle: coupon_id=coupon_winter_2026 content_version=2026.12.05
18:41:11.405Z ERROR [client] <SESSION_A> NullReferenceException: Object reference not set to an instance of an object
    at BonusPopup.ShowCoupon(CouponConfig config) BonusPopup.cs:88
    at DailyBonusController.OnClaimSuccess(ClaimResponse response) DailyBonusController.cs:142
18:41:11.611Z CRASH [client] <SESSION_A> Application terminated unexpectedly: signal=SIGABRT uptime_s=9
18:41:58.270Z INFO  [client] <SESSION_B> user_id=<USER_ID> Session started after crash: build=2.14.0 platform=Android
```
- **Expected result:** требует уточнения (очевидно, что приложение не должно падать; поведение при отсутствии купона в контенте не определено)
- **Блокер для пользователя:** да — приложение аварийно закрывается при выполнении основного действия (получение бонуса). Повторный краш для этого пользователя в логах не виден (после рестарта claimed=true), для других пользователей с тем же bundle — не известно.
- **Severity:** Critical — краш приложения в пользовательском сценарии получения награды; вероятно затрагивает всех, у кого bundle без купона; но воспроизводимость и масштаб не подтверждены, потери данных по логам нет → не Blocker.
- **Priority:** заполняет QA
- **Environment:** Android 14, Samsung Galaxy A54, build 2.14.0, content_version=2026.12.05, backend API v3
- **Attachments:** заполняет QA
- **Assign:** QA team

---

## Баг 2 — Major
- **ID ошибки:** ERR-20261214-170911-02
- **Summary:** [Android 2.14.0] Выданный купон coupon_winter_2026 пропускается в Wallet («Unknown coupon skipped») при claimed=true, т.к. отсутствует в content bundle
- **Precondition:** Бонус day=7 уже получен (сервер: claimed=true, купон выдан); у клиента content bundle 2026.12.05 без `coupon_winter_2026`
- **Steps:** неизвестны (по логам: рестарт приложения после краша → открыть Wallet)
- **Actual result:** При открытии Wallet клиент пропускает купон как неизвестный (WARN), без краша. Купон, начисленный пользователю, не отображается/недоступен. Вероятная причина (предположение): тот же рассинхрон контента, что в ERR-01.
- **Фрагмент лога:**
```
18:41:11.390Z DEBUG [server] Bonus granted: user_id=<USER_ID> items=[points:500, coupon_id=coupon_winter_2026]
18:41:11.611Z CRASH [client] <SESSION_A> Application terminated unexpectedly: signal=SIGABRT uptime_s=9
18:41:58.270Z INFO  [client] <SESSION_B> user_id=<USER_ID> Session started after crash: build=2.14.0 platform=Android
18:42:01.880Z INFO  [server] GET /api/v3/bonus/status user_id=<USER_ID> day=7 claimed=true
18:42:04.512Z INFO  [client] <SESSION_B> Opened screen: Wallet
18:42:04.530Z WARN  [client] <SESSION_B> Unknown coupon skipped in wallet: coupon_id=coupon_winter_2026
```
- **Expected result:** требует уточнения (вероятно, купон должен отображаться в Wallet или быть корректно обработан; в логах не определено)
- **Блокер для пользователя:** не известно — логи показывают лишь пропуск купона на клиенте; наличие купона на сервере у пользователя не подтверждено.
- **Severity:** Major — пользователь потенциально не может увидеть/использовать полученную награду; приложение не падает, обходной путь (обновление контента) не подтверждён.
- **Priority:** заполняет QA
- **Environment:** Android 14, Samsung Galaxy A54, build 2.14.0, content_version=2026.12.05
- **Attachments:** заполняет QA
- **Assign:** QA team

---

## Спорные случаи, требующие решения человека
Нет. (Замечание: ERR-02 может иметь общую первопричину с ERR-01; оформлены раздельно, т.к. разные симптомы и экраны — «одна проблема = один баг».)

## Task Design Gate
- [x] task_design.md создан
- [x] Completion Criteria task-design выполнены (все поля, Severity с обоснованием, фрагменты логов, без дублей)
- [x] У каждого бага есть ID ошибки
- [x] Нет чувствительных данных
- [x] Проект Jira определён: TMS (id 10001)

## Результаты публикации в Jira
Jira подтвердила создание обеих задач (Jira Gate пройден). Новых комментариев в существующие задачи нет (совпадений не найдено).

| Severity | ID ошибки | Задача | Ссылка | Название |
|---|---|---|---|---|
| Critical | ERR-20261214-170911-01 | TMS-6 | https://malkinaqai.atlassian.net/browse/TMS-6 | [Android 2.14.0] Краш приложения (NullReferenceException в BonusPopup.ShowCoupon) при получении ежедневного бонуса day=7, если купон выдан сервером, но отсутствует в content bundle |
| Major | ERR-20261214-170911-02 | TMS-7 | https://malkinaqai.atlassian.net/browse/TMS-7 | [Android 2.14.0] Выданный купон coupon_winter_2026 пропускается в Wallet («Unknown coupon skipped») при claimed=true, т.к. отсутствует в content bundle |

Примечание: в проекте TMS нет полей Severity/Priority/Assignee в форме создания бага — Severity указан в описании и метках (`severity-*`, `QA-team`).
