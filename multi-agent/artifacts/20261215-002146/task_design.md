# Дизайн задач (run_id: 20261215-002146)

Режим: подготовка. В Jira ничего не создано.

## Результат поиска дублей (Jira, проект TMS)
Запрос: OutOfMemoryError / PhotoAttachAdapter / ID ошибки / OOM / crash.
Найдено: TMS-6 (NullReferenceException в BonusPopup.ShowCoupon), TMS-7 (Unknown coupon skipped в Wallet). Обе относятся к другой функциональности и другим ошибкам, дублями не являются.

## Сводка
- Новых баг-репортов: 1
- Комментариев в существующие задачи: 0
- Спорных случаев: 0

## Новые баг-репорты (по Severity)

### 1. ERR-20261215-002146-01 — Severity: Critical

- **ID ошибки:** ERR-20261215-002146-01
- **Summary:** [Android 2.15.0] Краш приложения (OutOfMemoryError в PhotoAttachAdapter.loadPreview) при прикреплении 4 фото 4000x3000 к отзыву на экране WriteReview [ERR-20261215-002146-01]
- **Precondition:** Пользователь авторизован (POST /api/v3/auth/login, status=200); устройство Xiaomi Redmi 9A, ram_total_mb=2048, heap_max_mb=192; в галерее есть фото 4000x3000.
- **Steps:**
  1. Войти в приложение
  2. Открыть экран Product sku=SKU-30561
  3. Открыть экран WriteReview sku=SKU-30561
  4. Нажать AttachPhotos (source=device_gallery) и выбрать 4 фото
  Воспроизводимость по этим шагам в логе зафиксирована один раз; на других устройствах и с другим числом фото — неизвестно.
- **Actual result:** При выборе 4 фото приложение декодирует изображения 4000x3000 (ARGB_8888, 48000000 байт каждое, scale=1) и падает с OutOfMemoryError в `PhotoAttachAdapter.loadPreview` (uptime_s=36). Вероятная причина (предположение): превью декодируется в полном размере без уменьшения, и куча (heap_max_mb=192) исчерпывается.
- **Фрагмент лога:**
  ```
  2026-12-14T21:03:19.870Z INFO  [client] session_id=<SESSION_ID> Tap: AttachPhotos source=device_gallery selected=4
  2026-12-14T21:03:20.015Z DEBUG [client] session_id=<SESSION_ID> Decoding image: size=4000x3000 config=ARGB_8888 bytes=48000000 scale=1
  2026-12-14T21:03:20.640Z DEBUG [client] session_id=<SESSION_ID> Decoding image: size=4000x3000 config=ARGB_8888 bytes=48000000 scale=1
  2026-12-14T21:03:21.288Z DEBUG [client] session_id=<SESSION_ID> Decoding image: size=4000x3000 config=ARGB_8888 bytes=48000000 scale=1
  2026-12-14T21:03:21.301Z WARN  [client] session_id=<SESSION_ID> Memory: heap_used_mb=176 heap_max_mb=192
  2026-12-14T21:03:21.940Z ERROR [client] session_id=<SESSION_ID> java.lang.OutOfMemoryError: Failed to allocate a 48000012 byte allocation with 12582912 free bytes and 12MB until OOM
  at android.graphics.BitmapFactory.decodeFile(BitmapFactory.java:512)
  at com.example.mobileapp.review.PhotoAttachAdapter.loadPreview(PhotoAttachAdapter.kt:57)
  at com.example.mobileapp.review.PhotoAttachAdapter.onBindViewHolder(PhotoAttachAdapter.kt:41)
  2026-12-14T21:03:22.105Z CRASH [client] session_id=<SESSION_ID> Application terminated unexpectedly: FATAL EXCEPTION main OutOfMemoryError uptime_s=36
  ```
- **Expected result:** Требует уточнения (из логов следует лишь, что приложение не должно аварийно завершаться при выборе фото).
- **Блокер для пользователя:** Да — приложение аварийно завершается при выборе 4 фото для отзыва, пользователь теряет сессию и не может прикрепить эти фото. Основано на записи CRASH; для меньшего числа фото неизвестно.
- **Severity:** Critical — краш приложения в пользовательском сценарии написания отзыва с потерей несохранённых данных; воспроизводимость на других устройствах не подтверждена, поэтому не Blocker.
- **Priority:** заполняет QA
- **Environment:** Android 11, com.example.mobileapp build=2.15.0, Xiaomi Redmi 9A (ram_total_mb=2048, heap_max_mb=192); окружение (prod/test) — не указано в логах
- **Attachments:** заполняет QA
- **Assign:** QA team

## Комментарии в существующие задачи
Нет.

## Результат публикации (режим публикации)
Повторная проверка дублей перед созданием: совпадений нет.

Созданные задачи:
- TMS-15 — https://malkinaqai.atlassian.net/browse/TMS-15 — [Android 2.15.0] Краш приложения (OutOfMemoryError в PhotoAttachAdapter.loadPreview) при прикреплении 4 фото 4000x3000 к отзыву на экране WriteReview [ERR-20261215-002146-01] (Severity: Critical, тип: Баг)

Задачи с добавленным комментарием: нет.
Примечание: Priority, Attachments и Assignee не заполнялись (заполняет QA).

## Спорные случаи (требуют решения человека)
Нет.
