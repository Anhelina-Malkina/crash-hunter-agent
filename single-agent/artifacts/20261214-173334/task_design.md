# Task Design — run 20261214-173334

Проект Jira: TMS. Источник анализа: log_analysis.md (этого запуска).

## Результаты поиска похожих задач в Jira (только чтение)
Поиск по ENOSPC, "No space left", SQLiteFullException, "disk is full", storage, catalog/каталог, cart/корзин, Unpacking, Retry, Android.
Найдены только несвязанные задачи (совпадение лишь по слову «Android»/«Wallet»):
- TMS-6 — краш BonusPopup.ShowCoupon (ERR-20261214-170911-01)
- TMS-7 — купон пропускается в Wallet (ERR-20261214-170911-02)
- TMS-8 — auth-service отклоняет токены kid=k-2026-12 (ERR-20261214-172850-01)

Вывод: для ERR-01, ERR-02, ERR-03 текущего запуска дублей нет → заводятся 3 новые задачи. Комментарии в существующие задачи не нужны. Спорных ошибок нет.

## Баг-репорты (отсортированы по Severity)

### 1. ERR-20261214-173334-01 — Severity: Major
- **Summary:** [Android 2.14.0] Распаковка офлайн-каталога 2026.12.10 прерывается с ENOSPC на 7%: загрузка 380 MB начата при 412 MB свободных, а для обновления нужно ~1020 MB
- **Precondition:** Android 11, свободно 412 MB; доступно обновление каталога (скачать 380 MB, распаковать 640 MB)
- **Steps:** неизвестны (по логам: запуск приложения → доступно обновление каталога → загрузка → распаковка)
- **Actual result:** Загрузка завершается (свободно 31 MB), при распаковке свободное место падает до 12 MB, запись `images_winter_03.pack` падает с ENOSPC, распаковка прервана на 7%, открывается экран UpdateError. Вероятная причина (предположение): клиент не проверяет перед загрузкой, хватит ли места на архив и распакованные данные.
- **Фрагмент лога:**
```
20:06:20.871Z INFO  [client] <SESSION> Download completed: 380 MB, storage_free_mb=31
20:06:21.002Z INFO  [client] <SESSION> Unpacking started: catalog_version=2026.12.10
20:06:24.580Z WARN  [client] <SESSION> Low storage: storage_free_mb=12
20:06:25.117Z ERROR [client] <SESSION> IOException: write failed: ENOSPC (No space left on device) path=/data/user/0/com.example.mobileapp/files/catalog/2026.12.10/images_winter_03.pack
20:06:25.120Z ERROR [client] <SESSION> Unpacking failed at 7%: catalog_version=2026.12.10
20:06:25.900Z INFO  [client] <SESSION> Opened screen: UpdateError
```
- **Expected result:** требует уточнения (по логам: клиент должен не начинать загрузку/распаковку или сообщить о нехватке места — подтверждения спецификацией нет)
- **Блокер для пользователя:** не известно — обновление каталога не выполнено, но влияние на работу со старым каталогом по логам не видно
- **Severity:** Major — пользователь не может обновить офлайн-каталог, расходуется трафик и место; работа приложения в целом не заблокирована по логам
- **Priority:** заполняет QA
- **Environment:** Android 11, Xiaomi Redmi 9A (RAM 2048 MB), build 2.14.0, catalog_version=2026.12.10
- **Attachments:** заполняет QA
- **Assign:** QA team

### 2. ERR-20261214-173334-02 — Severity: Major
- **Summary:** [Android 2.14.0] После сбоя распаковки каталога неполные данные и архив (405 MB) остаются на устройстве, Retry снова скачивает при 9 MB свободных и падает с ENOSPC
- **Precondition:** Android 11; распаковка каталога 2026.12.10 прервана из-за ENOSPC (ERR-01); свободно ~9 MB
- **Steps:** неизвестны (по логам: сбой распаковки → экран UpdateError → Tap Retry)
- **Actual result:** Клиент оставляет неполный каталог и скачанный архив (405 MB). При нажатии Retry загрузка стартует при 9 MB свободных и сразу падает с ENOSPC. Вероятная причина (предположение): нет очистки неполных данных и проверки места при Retry.
- **Фрагмент лога:**
```
20:06:25.120Z ERROR [client] <SESSION> Unpacking failed at 7%: catalog_version=2026.12.10
20:06:25.402Z WARN  [client] <SESSION> Partial catalog and downloaded archive kept on device: size_mb=405
20:06:25.900Z INFO  [client] <SESSION> Opened screen: UpdateError
20:06:40.118Z INFO  [client] <SESSION> Tap: Retry
20:06:40.220Z INFO  [client] <SESSION> Download started: catalog_version=2026.12.10 storage_free_mb=9
20:06:41.003Z ERROR [client] <SESSION> Download failed: ENOSPC (No space left on device)
20:06:42.010Z ERROR [client] <SESSION> SQLiteFullException: database or disk is full (code 13) while saving cart
```
- **Expected result:** требует уточнения
- **Блокер для пользователя:** не известно — Retry не помогает, но влияние на остальные функции кроме ERR-03 по логам не видно
- **Severity:** Major — пользователь не может завершить обновление повторной попыткой, а оставленные 405 MB усугубляют нехватку места (см. ERR-03)
- **Priority:** заполняет QA
- **Environment:** Android 11, Xiaomi Redmi 9A, build 2.14.0, catalog_version=2026.12.10
- **Attachments:** заполняет QA
- **Assign:** QA team

### 3. ERR-20261214-173334-03 — Severity: Major
- **Summary:** [Android 2.14.0] SQLiteFullException при сохранении корзины на заполненном диске: корзина не сохранена локально (pending_sync=true)
- **Precondition:** Android 11; свободно ~9 MB после неудачного обновления каталога (ERR-01/02)
- **Steps:** неизвестны (действие пользователя, инициировавшее сохранение корзины, в логе отсутствует)
- **Actual result:** Запись в локальную БД падает с SQLiteFullException (code 13), приложение логирует «Cart not saved locally, pending_sync=true». Вероятная причина (предположение): диск заполнен данными обновления каталога. Потеряна ли корзина, по логам неизвестно.
- **Фрагмент лога:**
```
20:06:40.220Z INFO  [client] <SESSION> Download started: catalog_version=2026.12.10 storage_free_mb=9
20:06:41.003Z ERROR [client] <SESSION> Download failed: ENOSPC (No space left on device)
20:06:42.010Z ERROR [client] <SESSION> SQLiteFullException: database or disk is full (code 13) while saving cart
20:06:42.300Z WARN  [client] <SESSION> Cart not saved locally, pending_sync=true
```
- **Expected result:** требует уточнения (корзина должна сохраняться либо пользователь должен быть уведомлен)
- **Блокер для пользователя:** не известно — по логам не ясно, потеряна корзина или будет синхронизирована
- **Severity:** Major — возможна потеря корзины пользователя; подтверждения потери в логах нет, поэтому не Critical
- **Priority:** заполняет QA
- **Environment:** Android 11, Xiaomi Redmi 9A, build 2.14.0
- **Attachments:** заполняет QA
- **Assign:** QA team

## Комментарии в существующие задачи
Нет.

## Спорные ошибки (нужно решение человека)
Нет.

## Task Design Gate
- [x] task_design.md создан
- [x] Completion Criteria Skill task-design выполнены
- [x] У каждого баг-репорта есть ID ошибки
- [x] Чувствительных данных нет
- [x] Проект Jira определён: TMS

## Созданные задачи в Jira
Отсортировано по Severity (все Major). Подтверждено поиском в Jira (ровно 3 задачи, дублей нет).

| Номер | Ссылка | Название | ID ошибки | Severity |
|---|---|---|---|---|
| TMS-10 | https://malkinaqai.atlassian.net/browse/TMS-10 | [Android 2.14.0] Распаковка офлайн-каталога 2026.12.10 прерывается с ENOSPC на 7%... | ERR-20261214-173334-01 | Major |
| TMS-11 | https://malkinaqai.atlassian.net/browse/TMS-11 | [Android 2.14.0] После сбоя распаковки каталога неполные данные и архив (405 MB) остаются на устройстве, Retry падает с ENOSPC | ERR-20261214-173334-02 | Major |
| TMS-12 | https://malkinaqai.atlassian.net/browse/TMS-12 | [Android 2.14.0] SQLiteFullException при сохранении корзины на заполненном диске (pending_sync=true) | ERR-20261214-173334-03 | Major |

## Существующие задачи с добавленным комментарием
Нет.

## Jira Gate
- [x] Jira подтвердила создание каждой задачи (TMS-10, TMS-11, TMS-12)
- [x] ID каждой задачи сохранён в task_design.md
