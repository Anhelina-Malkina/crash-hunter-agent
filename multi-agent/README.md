# 📚 Crash Hunter: Multi Agent

Мультиагентная система в OpenCode для разбора логов приложения. Agent Instructions из Single Agent декомпозированы на четыре специализированных агента: оркестратор управляет агентами и контролирует Quality Gates, а три сабагента анализируют логи, проектируют задачи в Jira и создают тестовую модель в Qase.

Ранее разработанные Skills подключены без изменений: у каждого сабагента теперь свой Skill и свои Tools. Агенты взаимодействуют через артефакты: каждый следующий этап получает проверенный результат предыдущего, а не историю диалога.

## Агенты

| Агент | Режим | Что делает | Навык | Инструменты |
|---|---|---|---|---|
| `qa-orchestrator` | primary | управляет агентами, контролирует Quality Gates, формирует отчёт | нет | Artifacts |
| `log-analyzer` | subagent | анализирует логи: получает их, маскирует данные, находит ошибки | `log-analysis` | Confluence, Artifacts |
| `task-designer` | subagent | проектирует и создаёт задачи в Jira | `task-design` | Jira, Artifacts |
| `test-designer` | subagent | создаёт тестовую модель в Qase | `test-design` | Qase, Artifacts |

## Структура

```
multi-agent/
├── .opencode/
│   ├── agents/
│   │   ├── qa-orchestrator.md
│   │   ├── log-analyzer.md
│   │   ├── task-designer.md
│   │   └── test-designer.md
│   ├── plugins/confluence.ts    # Custom Tool: чтение страниц Confluence (REST API)
│   └── skills/
│       ├── log-analysis/
│       ├── task-design/
│       └── test-design/
├── artifacts/<run_id>/          # результаты каждого запуска
├── AGENTS.md                    # общие правила для всех агентов
└── opencode.json                # MCP: Jira, Qase
```

## 📖 Флоу

1. `qa-orchestrator` создаёт `run_id` и папку запуска
2. `log-analyzer` анализирует логи → **Log Analysis Gate**

Ветка Jira:

3. `task-designer` в режиме подготовки → **Task Design Gate**
4. `task-designer` в режиме публикации → **Jira Gate**

Ветка Qase (параллельно):

5. `test-designer` в режиме подготовки → **Test Design Gate**
6. `test-designer` в режиме публикации → **Qase Gate**

7. **Final Gate** и итоговый отчёт `final_report.md`

Каждый сабагент, который пишет во внешнюю систему, вызывается дважды: сначала готовит артефакт, потом, после проверки Gate, публикует. Так проектирование отделено от публикации.

Ветки Jira и Qase независимы: ошибка в одной не останавливает другую. Итоговый статус: SUCCESS, PARTIAL, FAILED или REQUIRES_HUMAN_DECISION.

## Трассируемость

`log-analyzer` присваивает каждой ошибке ID вида `ERR-<run_id>-<номер>`. Этот ID проходит по всей цепочке:

`log_analysis.md` → баг-репорт в Jira → тест-кейс в Qase

## Артефакты

| Файл | Кто создаёт |
|---|---|
| `log_analysis.md` | log-analyzer |
| `task_design.md` | task-designer |
| `test_design.md` | test-designer |
| `final_report.md` | qa-orchestrator |

Результаты прогонов лежат в `artifacts/`: каждая папка `<run_id>` соответствует одному запуску по одной странице с логами.

## 🔖 Запуск

1. Перейти в папку:
   ```
   cd multi-agent
   ```
2. Создать файл `.env`:
   ```
   CONFLUENCE_URL=https://<site>.atlassian.net
   CONFLUENCE_EMAIL=<email>
   CONFLUENCE_API_TOKEN=<token>
   QASE_API_TOKEN=<token>
   ```
3. Загрузить переменные (Windows PowerShell):
   ```
   Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=]+)=(.*)$') { [Environment]::SetEnvironmentVariable($matches[1].Trim(), $matches[2].Trim(), 'Process') } }
   ```
4. Запустить OpenCode:
   ```
   opencode
   ```
5. Выбрать главного агента: `Shift+Tab`, пока внизу не появится **qa-orchestrator**
6. Отправить запрос:
   ```
   выполни полное флоу для страницы confluence <pageId>
   ```

Для каждой страницы с логами лучше открывать новую сессию (`/new`), чтобы контекст прошлого запуска не влиял на новый.

## Требования

- OpenCode
- Node.js (Qase MCP запускается через `npx`)
- Доступ к Confluence, Jira и Qase

## Версии

- `multi-agent-v1`: тег с версией Multi Agent
