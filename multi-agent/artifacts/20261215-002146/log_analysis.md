# Анализ логов (run_id: 20261215-002146)

## Краткое описание логов
- Источник: Confluence, страница "Logs export #6" (id 3506186)
- Период: 2026-12-14T21:02:45.330Z – 2026-12-14T21:03:22.105Z
- Приложение: com.example.mobileapp, build=2.15.0, platform=Android, os=11, device="Xiaomi Redmi 9A", ram_total_mb=2048, heap_max_mb=192
- Чувствительные данные (имя, email, IP, user_id, session_id) заменены метками: `<USER_NAME>`, `<EMAIL>`, `<IP>`, `<USER_ID>`, `<SESSION_ID>`
- Найдено ошибок: 1 (записи WARN, ERROR, CRASH объединены в одну ошибку)

## ERR-20261215-002146-01

- **Тип:** crash (предшествующие записи: WARN Memory, ERROR OutOfMemoryError)
- **Шаги пользователя перед ошибкой:**
  1. Вход в приложение (POST /api/v3/auth/login, status=200)
  2. Открыт экран Product sku=SKU-30561
  3. Открыт экран WriteReview sku=SKU-30561
  4. Tap: AttachPhotos source=device_gallery selected=4 (выбрано 4 фото)
  5. Приложение декодирует изображения 4000x3000 (ARGB_8888, 48000000 байт каждое, scale=1)
  6. Приложение аварийно завершается через uptime_s=36
- **Место сбоя:** клиент (Android-приложение, `PhotoAttachAdapter`)
- **Предполагаемая причина (предположение, не подтверждённый факт):** при прикреплении фото к отзыву превью загружается полноразмерной декодировкой (scale=1, ARGB_8888, ~48 МБ на изображение) без уменьшения; на устройстве с heap_max_mb=192 куча исчерпывается и возникает OutOfMemoryError в `PhotoAttachAdapter.loadPreview`, что приводит к crash.
- **Строки логов, подтверждающие вывод:**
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
- **Недостающие данные для точного вывода:**
  - Код `PhotoAttachAdapter` (используется ли даунсэмплинг/inSampleSize, кеширование, освобождение bitmap)
  - Воспроизводимость на других устройствах/с другим числом фото (в логе только 1 устройство и selected=4)
  - Минимальное число фото/объём памяти, при котором происходит сбой (залогировано 3 декодирования из 4 выбранных)
  - Использование `largeHeap` и объём других аллокаций в приложении (в логе только heap_used_mb=176 на момент WARN)
