# Final Report — run 20261214-172850

**Статус: выполнено полностью.** Источник: Confluence 2850817 «Logs export #2», 2026-12-12 09:15–09:21Z, iOS 2.14.1.

## 1. Ошибки, найденные в логах
| ID | Тип | Место | Суть |
|---|---|---|---|
| ERR-20261214-172850-01 | error | сервер (auth-service) | Токены с kid=k-2026-12 отклоняются (known keys: k-2026-11): refresh 401 → 3 retry → Login; после логина через Apple `GET /profile` снова 401; 1284 отказа за 5 мин |
| ERR-20261214-172850-02 | warn | клиент | После 401 на загрузке профиля экран Loading висит 90 с без ошибки/перехода |

Причины — предположения (рассинхрон ротации ключей подписи); недостающие данные — в log_analysis.md.

## 2. Jira (проект TMS)
Похожих задач не найдено → созданы новые:
| Severity | ID ошибки | Задача |
|---|---|---|
| Blocker | ERR-…-01 | [TMS-8](https://malkinaqai.atlassian.net/browse/TMS-8) |
| Major | ERR-…-02 | [TMS-9](https://malkinaqai.atlassian.net/browse/TMS-9) |

## 3. Qase (проект CH)
Дублей нет (существующие 5 кейсов — про купоны). Создано:
- Сьют 3 (ERR-01): [CH-6](https://app.qase.io/case/CH-6) (негат.), [CH-7](https://app.qase.io/case/CH-7) (негат.), [CH-8](https://app.qase.io/case/CH-8) (поз.), [CH-9](https://app.qase.io/case/CH-9) (поз.), [CH-10](https://app.qase.io/case/CH-10) (гран.), [CH-11](https://app.qase.io/case/CH-11) (гран.)
- Сьют 4 (ERR-02): [CH-12](https://app.qase.io/case/CH-12) (негат.), [CH-13](https://app.qase.io/case/CH-13) (поз.), [CH-14](https://app.qase.io/case/CH-14) (гран., 89/90/91 с)

## Quality Gates
Все пройдены: ошибки со ссылками на строки логов, без чувствительных данных, Jira и Qase подтвердили создание, ID сохранены в task_design.md и test_design.md.

## Открытые вопросы
Ожидаемое поведение клиента при неудаче refresh/загрузки профиля и при таймауте Loading — «требует уточнения» (в логах не определено).

## Артефакты
artifacts/20261214-172850/: log_analysis.md, task_design.md, test_design.md, final_report.md
