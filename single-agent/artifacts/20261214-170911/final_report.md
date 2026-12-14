# Final Report — run 20261214-170911

**Статус: выполнено частично.** Анализ логов и Jira — завершены; Qase — не выполнено (ошибка авторизации).

## 1. Ошибки, найденные в логах (источник: Confluence 2752513, 2026-12-11 18:41–18:42Z, Android 2.14.0)
| ID | Тип | Место | Суть |
|---|---|---|---|
| ERR-20261214-170911-01 | crash | клиент / контент | Claim бонуса day=7: купон `coupon_winter_2026` выдан сервером, но нет в bundle 2026.12.05 → NullReferenceException в BonusPopup.ShowCoupon → SIGABRT |
| ERR-20261214-170911-02 | warn | контент | После рестарта купон пропускается в Wallet («Unknown coupon skipped»), хотя claimed=true |

Причины — предположения (возможный общий рассинхрон серверного и клиентского контента); недостающие данные перечислены в log_analysis.md.

## 2. Jira (проект TMS)
Похожих задач не найдено → созданы новые:
| Severity | ID ошибки | Задача |
|---|---|---|
| Critical | ERR-…-01 | [TMS-6](https://malkinaqai.atlassian.net/browse/TMS-6) |
| Major | ERR-…-02 | [TMS-7](https://malkinaqai.atlassian.net/browse/TMS-7) |

Комментарии в существующие задачи не добавлялись.

## 3. Qase (проект CH)
Тестовая модель спроектирована (2 сьюта, 4 тест-кейса, 1 чек-лист; граничные проверки неприменимы) — см. test_design.md. **В Qase не создано**: все вызовы Qase MCP вернули `QASE_API_TOKEN environment variable is required...`. Не проверены дубли и активность проекта; Test Design Gate и Qase Gate не пройдены. ID в Qase отсутствуют.

## Требуется решение человека
- Задать `QASE_API_TOKEN` (или Bearer-токен) для Qase MCP, после чего продолжить с шага 10 (поиск дублей) → 12 → 13 → 14 по test_design.md (идемпотентно: Jira повторно не трогать).
- Quality Gate «тестовые артефакты в Qase» не пройден.

## ОБНОВЛЕНИЕ: Qase выполнен (после установки QASE_API_TOKEN)
Разделы «Статус», 3 и «Требуется решение человека» выше устарели. Проект CH активен, дублей не было (0 кейсов/сьютов). Созданы и подтверждены:
- Сьюты: 1 (ERR-01), 2 (ERR-02)
- Кейсы: [CH-1](https://app.qase.io/case/CH-1), [CH-2](https://app.qase.io/case/CH-2), [CH-3](https://app.qase.io/case/CH-3) (чек-лист) — ERR-01; [CH-4](https://app.qase.io/case/CH-4), [CH-5](https://app.qase.io/case/CH-5) — ERR-02
Test Design Gate и Qase Gate пройдены; все Quality Gates выполнены. Jira не повторялась (TMS-6, TMS-7 без изменений). Подробности и ID — test_design.md.

## Артефакты
artifacts/20261214-170911/: log_analysis.md, task_design.md, test_design.md, final_report.md
