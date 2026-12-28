# Лабораторная работа №8. Xano

**Выполнила:** Korostelkina, группа SDP-UIR-241
**Workspace в Xano:** `lab8-korostelkina-api` (бесплатный тариф Free Plan)
**API-группа:** `lab8-korostelkina-api`
**Swagger:** https://x8ki-letl-twmt.n7.xano.io/api:N3b8nGGk

## 1. Предметная область и модель данных

В качестве предметной области выбран **трекер задач студенческой команды**: бэкенд для ведения учебных проектов, задач внутри проектов и комментариев к задачам. Модель состоит из трёх связанных таблиц.

- **projects** — проекты команды.
- **tasks** — задачи, относящиеся к проектам.
- **comments** — комментарии к задачам.

Связи (тип Table Reference):

1. **tasks.project_id → projects.id** (многие к одному): в проекте много задач.
2. **comments.task_id → tasks.id** (многие к одному): у задачи много комментариев.

Кроме трёх учебных таблиц, Xano автоматически создал таблицу `user` и группу эндпоинтов `Authentication`; они в работе не использовались.

## 2. Промпт для ИИ, ответ ИИ и исправления

### Промпт

> «Придумай уникальную предметную область для учебного бэкенда на Xano: трекер задач. Нужно 3 связанные таблицы, минимум 2 связи reference, поля типов text, integer, decimal, boolean, timestamp, enum, reference. Опиши модель данных и предложи минимум 4 REST-эндпоинта: список, получение по id, создание, обновление. Укажи, где нужны path- и query-параметры».

### Ответ ИИ (сгенерированная модель)

**projects**

| Поле | Тип |
|---|---|
| id | integer (авто) |
| name | text |
| description | text |
| budget | decimal |
| created_at | timestamp |

**tasks**

| Поле | Тип |
|---|---|
| id | integer (авто) |
| title | text |
| priority | integer |
| estimated_hours | decimal |
| is_done | boolean |
| status | enum (`todo` / `doing` / `done`) |
| due_date | timestamp |
| created_at | timestamp |
| project_id | reference → projects |

**comments**

| Поле | Тип |
|---|---|
| id | integer (авто) |
| text | text |
| author_name | text |
| created_at | timestamp |
| task_id | reference → tasks |

**Предложенные эндпоинты:**

| Метод и путь | Действие | Параметры |
|---|---|---|
| `GET /tasks` | список задач | query: `status`, `project_id`, `page`, `per_page` |
| `GET /tasks/{task_id}` | задача по id | path: `task_id` |
| `POST /tasks` | создание задачи | body |
| `PATCH /tasks/{task_id}` | обновление задачи | path: `task_id`, body |
| `DELETE /tasks/{task_id}` | удаление задачи | path: `task_id` |
| `GET /projects/{project_id}/tasks` | задачи проекта | path: `project_id` |

### Что исправлено после проверки

- Все три таблицы и связи реализованы в соответствии с ответом ИИ; служебные поля `id` и `created_at` Xano добавляет автоматически.
- Path-параметры в Xano именуются по имени таблицы (`tasks_id`, `projects_id`, `comments_id`), поэтому вместо предложенного `{task_id}` используется `{tasks_id}`.
- Из query-параметров реализован `status` (фильтр по статусу задачи). Параметры `project_id`, `page` и `per_page` оставлены за рамками работы (пагинация не делалась как ачивка).
- Отдельный эндпоинт `GET /projects/{project_id}/tasks` не создавался: достаточно набора CRUD по каждой таблице, автоматически созданного Xano.
- Поле `status` реализовано типом Enum со значениями `todo`, `doing`, `done`.

## 3. Реализация в Xano

### Workspace

Создан workspace с фамилией в названии (`lab8-korostelkina-api`), тариф Free.

### Таблицы и данные

Созданы таблицы `projects`, `tasks`, `comments` с типами полей: text, integer, decimal, boolean, timestamp, enum, Table Reference. Данные подготовлены в CSV и импортированы функцией **Import data from a CSV file** (сначала `projects`, затем `tasks` и `comments`, чтобы связи reference подтянулись корректно).

| Таблица | Записей |
|---|---|
| projects | 10 |
| tasks | 12 |
| comments | 12 |

### API-группа и эндпоинты

Создана API-группа `lab8-korostelkina-api`; для каждой таблицы создан набор из 5 эндпоинтов (CRUD), всего **15 эндпоинтов**. Для таблицы `tasks`:

| Метод и путь | Действие |
|---|---|
| `GET /tasks` | список задач (`Query All Records`), query-параметр `status` |
| `GET /tasks/{tasks_id}` | получение задачи по id (path-параметр `tasks_id`) |
| `POST /tasks` | создание задачи |
| `PATCH /tasks/{tasks_id}` | обновление задачи (path-параметр `tasks_id`) |
| `DELETE /tasks/{tasks_id}` | удаление задачи |

Аналогичные эндпоинты есть для `projects` и `comments`. Все эндпоинты публичные (Authentication: not required).

### Query-параметр `status`

В эндпоинт `GET /tasks` добавлен необязательный вход `status` (text). В шаге `Query All Records From tasks` на вкладке **Filter** (By custom query) задано условие `db:tasks.status == input:status`.

Проверка в панели Run & Debug:

- вход `{"status": "done"}` — возвращаются только задачи со статусом `done` (4 записи, id 1, 2, 6, 10);
- вход `{}` или пустой `status` — возвращаются все 12 задач.

### Swagger

Для группы включена документация Swagger UI (OAS 3.0, версия 0.0.1): https://x8ki-letl-twmt.n7.xano.io/api:N3b8nGGk. В ней отображаются все 15 эндпоинтов, разбитые по разделам `comments`, `projects`, `tasks`. Через **Try it out** выполнен запрос `GET /tasks` с параметром `status=done`; сервер вернул код 200 и отфильтрованный список задач.

## 4. Дополнительные возможности (ачивки)

Ачивки не реализованы, выполнена только обязательная базовая часть.

## 5. Использованные AI-промпты

1. Промпт для генерации модели данных и эндпоинтов (см. раздел 2).
2. «Как в Xano создать API-группу и эндпоинты для таблицы, чтобы получить CRUD?» — объяснено, что при создании таблицы можно получить набор эндпоинтов, а группа создаётся в разделе APIs.
3. «Как добавить в эндпоинт `GET /tasks` необязательный query-параметр `status` и отфильтровать по нему записи?» — предложено добавить вход `status` и условие `status == $input.status` на вкладке Filter шага `Query All Records`.
4. «Как импортировать данные в таблицы Xano из CSV, чтобы заполнились поля reference?» — объяснено, что таблицы нужно импортировать по порядку (projects → tasks → comments), указав id связанных записей.
5. «Как открыть Swagger-документацию для API-группы и получить ссылку?» — объяснено, что Swagger включается для API-группы и открывается по ссылке Swagger Docs, а перед этим нужно опубликовать изменения (Publish).

## 6. Освоенные возможности Xano

- создание workspace и таблиц, типы полей: text, integer, decimal, boolean, timestamp, enum, Table Reference;
- связи между таблицами через reference;
- импорт данных из CSV;
- API-группы и CRUD-эндпоинты, path-параметры (`{tasks_id}`);
- входы эндпоинта (Inputs), query-параметр `status`;
- шаг `Query All Records` и фильтр по условию (`By custom query`);
- тестирование эндпоинтов в панели Run & Debug;
- публикация изменений (Publish) и Swagger UI с Try it out.

## 7. Скриншоты

### Dashboard и модель

Workspace с фамилией в названии:

![Dashboard](../screenshots/01-dashboard.png)

Схема из ответа ИИ:

![Модель данных](../screenshots/02-entity-model.png)

### База данных

Список таблиц с количеством записей:

![Таблицы](../screenshots/03-database.png)

Поля таблицы `tasks` (reference `project_id`):

![Поля tasks](../screenshots/03-database-fields.png)

Данные таблицы `tasks`:

![Данные tasks](../screenshots/03-database-data.png)

### Эндпоинты

Список эндпоинтов API-группы:

![Эндпоинты](../screenshots/04-endpoints.png)

Запуск `GET /tasks` в Run & Debug:

![Запуск GET /tasks](../screenshots/04-endpoint-run.png)

Вход `status` и фильтр в шаге `Query All Records`:

![Фильтр по status](../screenshots/04-endpoint-filter.png)

Результат при `status = done`:

![Результат status=done](../screenshots/04-endpoint-run-done.png)

### Swagger

Swagger UI группы `lab8-korostelkina-api`:

![Swagger](../screenshots/05-swagger.png)

`GET /tasks` с параметром `status=done` в Swagger (Try it out):

![Swagger Try it out](../screenshots/05-swagger-try.png)

## 8. Экспорт

Экспорт проекта сохранён в репозитории: [`exports/lab8-korostelkina.zip`](../exports/lab8-korostelkina.zip).

## 9. Выводы

В ходе работы освоена платформа Xano как инструмент создания бэкенда без написания кода: спроектирована модель трекера задач из трёх связанных таблиц, данные импортированы из CSV, создана API-группа с набором CRUD-эндпоинтов, настроены path-параметр и query-параметр с фильтрацией, API проверен в Run & Debug и в Swagger UI. Xano позволяет быстро получить рабочее REST API: эндпоинты по таблице генерируются автоматически, а логика обработки запроса собирается из шагов (function stack). Обязательно нужно помнить о публикации изменений (Publish): пока правка остаётся черновиком, она не попадает в Swagger и во внешние запросы.
