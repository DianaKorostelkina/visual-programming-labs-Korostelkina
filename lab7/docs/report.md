# Лабораторная работа №7. Notion

**Выполнила:** Korostelkina, группа SDP-UIR-241
**Рабочее пространство:** `Korostelkina's Workspace — lab7-korostelkina-SDP-UIR-241-notion`

## 1. Предметная область и модель данных

В качестве предметной области выбран **планировщик путешествий**. Модель состоит из трёх связанных сущностей (в Notion — три базы данных): поездки (Trips), активности (Activities) и расходы (Expenses).

- **Trips** — поездки: страна, статус, даты, бюджет, длительность.
- **Activities** — места и занятия внутри поездки (музеи, прогулки, транспорт, еда).
- **Expenses** — траты по поездке с пересчётом в белорусские рубли.

Связи:

1. **Trips ↔ Activities** (Relation, один ко многим): одна поездка включает много активностей; позволяет видеть программу поездки и строить календарь по датам.
2. **Trips ↔ Expenses** (Relation, один ко многим): все траты привязаны к поездке; позволяют сравнивать фактические расходы с плановым бюджетом.

## 2. Промпт для ИИ, ответ ИИ и исправления

### Промпт

> «Придумай уникальную предметную область для учебного проекта в Notion: планировщик путешествий. Нужно 3 связанные сущности, минимум 2 связи Relation, свойства типов Title, Select, Date, Number, Formula. Для каждой сущности перечисли свойства с типами. Объясни, зачем нужна каждая связь. Добавь идею для простой кнопки».

### Ответ ИИ (сгенерированная схема)

**Trips**

| Свойство | Тип |
|---|---|
| Name | Title |
| Country | Select |
| Status | Select (Планируется / В пути / Завершена) |
| Start date | Date |
| End date | Date |
| Budget (BYN) | Number |
| Days | Formula: `dateBetween(prop("End date"), prop("Start date"), "days") + 1` |
| Activities | Relation → Activities |
| Expenses | Relation → Expenses |

**Activities**

| Свойство | Тип |
|---|---|
| Name | Title |
| Type | Select (Museum / Nature / Food / Transport / Entertainment) |
| Priority | Select (High / Medium / Low) |
| Date | Date |
| Duration (hours) | Number |
| Trip | Relation → Trips |

**Expenses**

| Свойство | Тип |
|---|---|
| Item | Title |
| Category | Select (Housing / Food / Transport / Tickets / Other) |
| Date | Date |
| Amount | Number |
| Currency | Select (EUR / USD / BYN) |
| Exchange rate to BYN | Number |
| Amount in BYN | Formula: `prop("Amount") * prop("Exchange rate to BYN")` |
| Trip | Relation → Trips |
| Activity | Relation → Activities (необязательная) |

**Идея кнопки (из ответа ИИ):** кнопка «Завершить поездку», меняющая Status на «Завершена».

### Что исправлено после проверки

- Названия свойств упрощены, чтобы они совпадали с формулами и были короткими: `Budget (BYN)` → `Budget`, `Duration (hours)` → `Duration hours`, `Exchange rate to BYN` → `Exchange rate`, поле `Item` в Expenses заменено на стандартное `Name` (Title).
- Значения Status оставлены на английском для единообразия с остальными Select: `Planned`, `Active`, `Done`. Названия статусов в кнопке переведены соответственно.
- Необязательная третья связь Expenses → Activities не реализована: двух обязательных связей достаточно, третья усложняла бы модель без необходимости.
- Обе связи сделаны двусторонними (Two-way relation), чтобы колонка-обратная связь автоматически появлялась в Activities и Expenses.
- Подставлены формулы с точными названиями колонок в `prop("...")`; формулы проверены на данных (поездка 10–20 июня даёт `Days = 11`).

## 3. Реализация в Notion

### Главная страница

Создана страница с заголовком, содержащим фамилию на английском: `Korostelkina's Workspace — lab7-korostelkina-SDP-UIR-241-notion`.

### Базы данных

На главной странице созданы три inline-базы данных:

- `lab7-korostelkina Trips` — 10 записей;
- `lab7-korostelkina Activities` — 11 записей;
- `lab7-korostelkina Expenses` — 11 записей.

Данные подготовлены в виде CSV и импортированы командой **Merge with CSV** (сначала Trips, затем Activities и Expenses, чтобы связи по названию поездки подтянулись автоматически). Курсы валют в Expenses условные.

### Свойства и типы

Использованы типы: Title (Name), Select (Country, Status, Type, Priority, Category, Currency), Date (Start date, End date, Date), Number (Budget, Duration hours, Amount, Exchange rate), Relation (Activities, Expenses, Trip), Formula (Days, Amount in BYN), Button (Finish trip), Rollup (Expenses total).

### Связи Relation

- Trips.Activities ↔ Activities.Trip;
- Trips.Expenses ↔ Expenses.Trip.

### Формулы

- `Days` (Trips): `dateBetween(prop("End date"), prop("Start date"), "days") + 1`.
- `Amount in BYN` (Expenses): `prop("Amount") * prop("Exchange rate")`.

### Представления базы Trips

- **Table** — основное табличное представление;
- **Board** — канбан с группировкой по свойству `Status`;
- **Calendar** — календарь по свойству `Start date`.

### Кнопка

В базе Trips создано свойство-кнопка **Finish trip**. Триггер — нажатие кнопки, действие — `Edit property → This page → Status = Done`. После нажатия кнопки статус выбранной поездки меняется на Done.

### Публикация

Главная страница опубликована в вебе (Share → Publish → Publish to web).
Ссылка: https://florentine-hallway-fce.notion.site/Korostelkina-s-Workspace-lab7-korostelkina-SDP-UIR-241-notion-443cf9e6a0ed806dbf4cd708595f2a02

Дополнительно страница экспортирована в формате Markdown & CSV: [`exports/lab7-korostelkina.zip`](../exports/lab7-korostelkina.zip).

## 4. Дополнительные возможности (ачивки)

**Ачивка 1: Rollup** — в базе Trips добавлено свойство `Expenses total` типа Rollup. Настройки: Relation — `Expenses`, Property — `Amount in BYN`, Calculate — `Sum`. Свойство суммирует расходы по каждой поездке в белорусских рублях, что позволяет сравнивать фактические траты с плановым бюджетом (`Budget`).

![Ачивка 1: Rollup](../screenshots/09-achievement-1-rollup.png)

## 5. Использованные AI-промпты

1. Промпт для генерации модели данных (см. раздел 2).
2. «Как в Notion превратить обычную таблицу в базу данных и как создать вид Table view внутри страницы?» — объяснено, что нужно использовать команду `/table` → Table view или пункт **Turn into database** в меню блока.
3. «Как в Notion настроить Relation между базами и что значит Two-way relation?» — объяснено, что двусторонняя связь создаёт обратное свойство во второй базе.
4. «Как импортировать данные из CSV в существующую базу Notion, чтобы подтянулись связи?» — предложено использовать **Merge with CSV** и импортировать базы в порядке зависимости.
5. «Как создать кнопку в базе Notion, которая меняет значение свойства Status?» — объяснено, что нужно создать свойство типа Button и добавить действие **Edit property** для этой страницы.

## 6. Освоенные компоненты и настройки Notion

- создание страниц и inline-баз данных (`/table`, Table view, Turn into database);
- типы свойств: Title, Select, Date, Number, Relation (двусторонняя), Formula, Button;
- формулы с функцией `dateBetween` и арифметикой над свойствами;
- импорт данных из CSV (Merge with CSV), в том числе со связями по названию;
- несколько представлений одной базы: Table, Board (Group by), Calendar (Show by);
- кнопка с действием Edit property;
- Rollup для агрегации данных по связанной базе (сумма расходов по поездке);
- публикация страницы в вебе и экспорт в Markdown & CSV.

## 7. Скриншоты

### Базовая часть

Главная страница с фамилией:

![Главная страница](../screenshots/01-main-page.png)

Сгенерированная ИИ схема (сущности, свойства, связи):

![Схема данных](../screenshots/02-entity-model.png)

Три базы данных с данными:

![Базы данных](../screenshots/03-databases.png)

Связи Relation между базами:

![Связи](../screenshots/04-relations.png)

Представление Board (группировка по Status):

![Представление Board](../screenshots/05-views.png)

Представление Calendar (по Start date):

![Представление Calendar](../screenshots/05-views-calendar.png)

Формула `Days` и результат:

![Формула](../screenshots/06-formula.png)

Настройки кнопки Finish trip:

![Кнопка: настройки](../screenshots/07-button.png)

Результат нажатия кнопки:

![Кнопка: результат](../screenshots/07-button-result.png)

Настройки публикации страницы:

![Публикация](../screenshots/08-publish.png)

## 8. Выводы

В ходе работы освоена платформа Notion как инструмент для построения небольшой информационной системы без программирования. Создана модель планировщика путешествий из трёх баз данных с двумя связями Relation, формулами, несколькими представлениями, кнопкой для автоматического изменения статуса и Rollup для подсчёта суммы расходов по поездке. Notion удобен для быстрого прототипирования баз данных и их наполнения (особенно через импорт CSV), но модель данных нужно продумывать заранее: связи и типы свойств лучше задавать сразу, а не переделывать на заполненных данных.
