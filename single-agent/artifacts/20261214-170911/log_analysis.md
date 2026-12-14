# Log Analysis — run 20261214-170911

## Описание логов
- Источник: страница Confluence 2752513 «Logs export #1» (имитация Grafana)
- Период: 2026-12-11T18:41:02Z — 2026-12-11T18:42:04Z (~1 мин)
- Приложение: com.example.mobileapp, build 2.14.0, Android 14, устройство «Samsung Galaxy A54»
- Content bundle: content_version=2026.12.05
- Две клиентских сессии одного пользователя: `<SESSION_A>` (до краша) и `<SESSION_B>` (после краша)
- Чувствительные данные заменены метками: `<USER_ID>`, `<USER_NAME>`, `<USER_EMAIL>`, `<IP>`, `<SESSION_A/B>`
- Найдено записей WARN/ERROR/CRASH: 4 → объединены в 2 ошибки

## Анонимизированный фрагмент лога (только строки, связанные с ошибками)
```
L9  2026-12-11T18:41:11.045Z INFO  [client] <SESSION_A> Tap: ClaimBonus day=7
L10 2026-12-11T18:41:11.389Z INFO  [server] POST /api/v3/bonus/claim user_id=<USER_ID> day=7 status=200 duration_ms=341
L11 2026-12-11T18:41:11.390Z DEBUG [server] Bonus granted: user_id=<USER_ID> items=[points:500, coupon_id=coupon_winter_2026]
L12 2026-12-11T18:41:11.402Z WARN  [client] <SESSION_A> Coupon not found in content bundle: coupon_id=coupon_winter_2026 content_version=2026.12.05
L13 2026-12-11T18:41:11.405Z ERROR [client] <SESSION_A> NullReferenceException: Object reference not set to an instance of an object
L14     at BonusPopup.ShowCoupon(CouponConfig config) BonusPopup.cs:88
L15     at DailyBonusController.OnClaimSuccess(ClaimResponse response) DailyBonusController.cs:142
L16 2026-12-11T18:41:11.611Z CRASH [client] <SESSION_A> Application terminated unexpectedly: signal=SIGABRT uptime_s=9
L17 2026-12-11T18:41:58.270Z INFO  [client] <SESSION_B> user_id=<USER_ID> Session started after crash: build=2.14.0 platform=Android
L18 2026-12-11T18:42:01.880Z INFO  [server] GET /api/v3/bonus/status user_id=<USER_ID> day=7 claimed=true
L19 2026-12-11T18:42:04.512Z INFO  [client] <SESSION_B> Opened screen: Wallet
L20 2026-12-11T18:42:04.530Z WARN  [client] <SESSION_B> Unknown coupon skipped in wallet: coupon_id=coupon_winter_2026
```
(Номера L — порядковые номера строк в логе с учётом многострочного stack trace; L1–L8 — INFO запуска, логина, загрузки bundle и навигации Home → DailyBonus.)

## Ошибки

### ERR-20261214-170911-01 — CRASH
- **Тип:** crash (цепочка WARN → ERROR NullReferenceException → CRASH SIGABRT, объединены)
- **Шаги пользователя перед ошибкой:**
  1. Запуск приложения, логин (сервер: `POST /auth/login` status=200) — L1–L2
  2. Загрузка content bundle `2026.12.05` — L3
  3. Экран Home → экран DailyBonus — L4–L5
  4. Тап «ClaimBonus» для day=7 — L9
  5. Сервер ответил 200 и выдал points:500 + coupon `coupon_winter_2026` — L10–L11
- **Место сбоя:** клиент (краш), с причиной в контенте (клиентский bundle не содержит купон, который выдал сервер)
- **Предполагаемая причина:** (предположение) клиентский content bundle `2026.12.05` не содержит конфиг купона `coupon_winter_2026`, выданного сервером; `CouponConfig` оказывается null и передаётся в `BonusPopup.ShowCoupon`, где без null-проверки происходит разыменование → NullReferenceException → необработанное исключение → SIGABRT.
- **Подтверждающие строки:** L11 (сервер выдал купон), L12 (купон не найден в bundle), L13–L15 (NRE в `BonusPopup.ShowCoupon` BonusPopup.cs:88, вызов из `DailyBonusController.OnClaimSuccess` DailyBonusController.cs:142), L16 (CRASH через ~200 мс после ошибки, uptime_s=9)
- **Недостающие данные для точного вывода:**
  - код `BonusPopup.cs` (строка 88) и `DailyBonusController.cs` (строка 142) — не подтверждено, что именно null (config или его поле)
  - содержимое bundle 2026.12.05 и версия bundle, где купон присутствует
  - воспроизводится ли краш на других пользователях/устройствах/билдах и для других day
  - ожидаемое поведение при отсутствии купона в контенте (спецификация)
  - причина, по которой сервер выдал купон, отсутствующий в клиентском bundle (рассинхрон версий контента)
  - полный crash dump / native stack trace для SIGABRT

### ERR-20261214-170911-02 — WARN
- **Тип:** warn
- **Шаги пользователя перед ошибкой:**
  1. Предшествующий краш при получении бонуса day=7 (ERR-01) — L16
  2. Повторный запуск приложения, новая сессия — L17
  3. Сервер подтверждает `claimed=true` для day=7 — L18
  4. Открытие экрана Wallet — L19
- **Место сбоя:** контент (клиентский bundle не знает `coupon_winter_2026`); клиент обработал штатно (купон пропущен без краша)
- **Предполагаемая причина:** (предположение) тот же рассинхрон контента, что и в ERR-01: купон начислен на сервере (claimed=true), но в bundle отсутствует конфиг, поэтому в Wallet он не отображается. Для пользователя это возможная потеря/недоступность выданного купона.
- **Подтверждающие строки:** L11, L12, L18, L20
- **Недостающие данные для точного вывода:**
  - наличие купона в серверном инвентаре пользователя (логи показывают только `claimed=true`)
  - отображается ли купон в Wallet после обновления bundle
  - ожидаемое поведение Wallet для неизвестного купона (скрыть / показать заглушку)
  - связь с ERR-01 как единой первопричиной подтверждена только косвенно (общий coupon_id)

## Противоречия в логах
Не обнаружены.

## Log Analysis Gate
- [x] Ошибки обнаружены и описаны (2)
- [x] Чувствительные данные (имя, email, user_id, IP, session_id) заменены метками
- [x] Результат сохранён в log_analysis.md
