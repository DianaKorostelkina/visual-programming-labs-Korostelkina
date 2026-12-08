# Лабораторная работа №4. n8n

Студентка: Коростелкина Диана, группа СДП-УИР-241
Предмет: Технологии визуального программирования

## 1. Краткое описание выполненного

В работе освоена low-code платформа автоматизации n8n:

- n8n установлен и запущен в Docker с двумя volume и портом 5678;
- собрано шесть учебных workflow на базовых нодах (Manual Trigger, Set, Code, IF, NoOp, HTTP Request, Schedule Trigger);
- поднят Redis в Docker, подключён к n8n через credentials, собраны два workflow: создание/чтение ключа и удаление/проверка ключа;
- каждый workflow экспортирован в JSON (`lab4/flows/`), по каждому сделаны скриншоты (`lab4/screenshots/`).

Структура папки `lab4`:

```
lab4/
├── docs/
│   ├── report.md
│   └── redis.md
├── flows/
│   ├── flow-01-manual-set.json
│   ├── flow-02-code.json
│   ├── flow-03-if.json
│   ├── flow-04-set.json
│   ├── flow-05-http.json
│   ├── flow-06-schedule.json
│   ├── flow-09-redis.json
│   └── flow-10-redis.json
└── screenshots/
```

Папка `lab4/n8n/` (данные n8n: база, ключ шифрования, credentials) добавлена в `.gitignore` и в репозиторий не попадает.

## 2. Часть 1. Установка и запуск n8n

n8n запущен в Docker Desktop (Windows) командой:

```
docker run -d --name n8n -p 5678:5678 -v "${PWD}\data:/home/node/.n8n" -v "${PWD}\files:/data" -e GENERIC_TIMEZONE=Europe/Moscow -e TZ=Europe/Moscow n8nio/n8n
```

Команда выполнялась из папки `lab4\n8n` репозитория. Параметры:

| Параметр | Назначение |
|---|---|
| `-d` | запуск контейнера в фоне |
| `--name n8n` | имя контейнера |
| `-p 5678:5678` | порт, по которому n8n открывается на `http://localhost:5678` |
| `-v ...\data:/home/node/.n8n` | первый volume: локальная папка `data` хранит базу, workflow и credentials n8n, поэтому данные переживают пересоздание контейнера |
| `-v ...\files:/data` | второй volume: локальная папка `files` доступна в контейнере как `/data` (для работы с файлами) |
| `GENERIC_TIMEZONE`, `TZ` | часовой пояс, нужен для корректной работы Schedule Trigger и функции `$now` |
| `n8nio/n8n` | официальный образ n8n |

После запуска открыта страница `http://localhost:5678`, выполнена регистрация владельца (email, имя, пароль).

![Версия n8n](../screenshots/01-version.png)
![Контейнер n8n запущен](../screenshots/02-docker-running.png)
![Главная страница n8n](../screenshots/03-n8n-home.png)

## 3. Часть 2. Ноды и workflow

Во всех workflow использованы мои данные: фамилия Korostelkina, группа СДП-УИР-241.

### 2.1. flow-01-manual-set: Manual Trigger → Set → Code

- **Set:** поля `payload` = `Korostelkina Diana, СДП-УИР-241` и `topic` = `lab4/korostelkina/basic`.
- **Code** (Run Once for All Items): выводит полученные данные в консоль и возвращает их дальше.

```js
const data = $input.first().json;
console.log('Получено:', data);
return [{ json: data }];
```

![flow-01, холст](../screenshots/04-flow-01-canvas.png)
![flow-01, данные ноды Code](../screenshots/05-flow-01-output.png)

### 2.2. flow-02-code: Manual Trigger → Code → NoOp

В Code использованы `const` и `let`, цикл `for`, массив, объект и `if/else`. Код считает, сколько раз буква `o` встречается в фамилии, и возвращает объект с полем `payload`.

```js
const surname = 'Korostelkina';
const group = 'СДП-УИР-241';
const letters = [];
let oCount = 0;
for (let i = 0; i < surname.length; i++) {
  letters.push(surname[i]);
  if (surname[i] === 'o') oCount++;
}
const info = { name: 'Diana', group: group, letters: letters };
let payload;
if (oCount >= 2) {
  payload = surname + '-OK';
} else {
  payload = surname + '-FAIL';
}
return [{ json: { payload: payload, info: info } }];
```

NoOp ничего не делает с данными и нужен как конечная точка цепочки.

![flow-02, холст](../screenshots/06-flow-02-canvas.png)
![flow-02, данные ноды Code](../screenshots/07-flow-02-output.png)

### 2.3. flow-03-if: Manual Trigger → Code → IF → NoOp / NoOp

Code тот же, что в flow-02. Нода **If** проверяет условие: `{{ $json.payload }}` **String → contains** `OK`. При выполнении условия данные идут в ветку true (NoOp `OK`), иначе в ветку false (NoOp `FAIL`). Чтобы показать обе ветки, для второго запуска условие в Code временно изменено на `oCount >= 5`.

![flow-03, ветка true](../screenshots/08-flow-03-true.png)
![flow-03, ветка false](../screenshots/09-flow-03-false.png)

### 2.4. flow-04-set: Manual Trigger → Set → Code

Нода **Set** задаёт три поля: `topic` = `lab4/korostelkina/set`, `timestamp` = выражение `{{ $now.toISO() }}` (текущее время) и `payload` = `Korostelkina Diana, СДП-УИР-241`. Нода **Code** выводит весь объект целиком, это аналог «полного msg-объекта» из Node-RED.

```js
const msg = $input.first().json;
console.log(JSON.stringify(msg, null, 2));
return [{ json: msg }];
```

![flow-04, холст](../screenshots/10-flow-04-canvas.png)
![flow-04, данные ноды Code](../screenshots/11-flow-04-output.png)

### 2.5. flow-05-http: Manual Trigger → HTTP Request → Code

Нода **HTTP Request**: метод GET, URL `https://catfact.ninja/fact` (публичный API без регистрации), формат ответа JSON. Нода **Code** берёт из ответа поле `fact` и возвращает его вместе с моей фамилией.

```js
const r = $input.first().json;
console.log(r);
return [{ json: { fact: r.fact, student: 'Korostelkina' } }];
```

![flow-05, холст](../screenshots/12-flow-05-canvas.png)
![flow-05, ответ HTTP Request](../screenshots/13-flow-05-http-output.png)

### 2.6. flow-06-schedule: Schedule Trigger → Code

**Schedule Trigger** настроен на запуск каждую минуту (Trigger Interval: Minutes, Minutes Between Triggers: 1). Нода **Code** возвращает текущее время.

```js
return [{ json: { time: new Date().toISOString(), student: 'Korostelkina', group: 'СДП-УИР-241' } }];
```

Workflow опубликован (Publish) и несколько минут запускался автоматически, затем отключён, чтобы не засорять список запусков. Запуски видны на вкладке Executions.

![flow-06, холст](../screenshots/14-flow-06-canvas.png)
![flow-06, список запусков](../screenshots/15-flow-06-executions.png)
![flow-06, данные одного запуска](../screenshots/16-flow-06-execution-detail.png)

## 4. Часть 3. Redis

Подробное описание, команды и скриншоты вынесены в отдельный файл: [redis.md](redis.md).

Кратко:

- **flow-09-redis:** Manual Trigger → Redis (Set) → Redis (Get). Ключ `korostelkina` со значением `hello from Diana` создаётся и читается.
- **flow-10-redis:** Manual Trigger → Redis (Delete) → Redis (Get). Ключ удаляется, повторное чтение возвращает пустое значение.
- Ноды Exists в n8n нет, поэтому отсутствие ключа проверено через пустой Get и командой `EXISTS` в `redis-cli`.

## 5. Освоенные ноды

| Нода | Для чего используется |
|---|---|
| Manual Trigger | ручной запуск workflow кнопкой Execute |
| Edit Fields (Set) | задание и изменение полей item, в том числе выражениями (`$now`) |
| Code (JavaScript) | произвольная логика: переменные, циклы, условия, массивы, объекты |
| If | ветвление по условию на true и false |
| No Operation (NoOp) | пустая нода, конечная точка ветки |
| HTTP Request | запрос к внешнему API (GET, ответ JSON) |
| Schedule Trigger | запуск по расписанию |
| Redis (Set, Get, Delete) | работа с ключами в Redis |

## 6. Выводы

В ходе работы я освоила n8n как low-code платформу автоматизации: вместо написания программы целиком workflow собирается из нод, а каждая нода получает от предыдущей набор items и передаёт дальше результат своей работы. Данные каждого item хранятся в поле `json`, и именно с ним работают ноды Set, Code, IF и остальные. Я научилась задавать поля и выражения (например, `{{ $now.toISO() }}`) в ноде Set, писать логику на JavaScript в ноде Code, ветвить поток нодой If, получать данные из внешнего API нодой HTTP Request и запускать workflow автоматически через Schedule Trigger (для этого workflow нужно опубликовать).

Отдельно я разобралась с запуском n8n и Redis в Docker. Volume нужны, чтобы данные n8n (workflow, credentials, база) не терялись при пересоздании контейнера. Для подключения n8n к Redis, запущенному на хост-машине, пришлось использовать адрес `host.docker.internal`, потому что `localhost` внутри контейнера указывает на сам контейнер. Redis оказался простым хранилищем «ключ-значение»: операции Set, Get и Delete в n8n соответствуют командам `SET`, `GET` и `DEL`. Отдельной ноды Exists в n8n не оказалось, поэтому отсутствие ключа я проверила через пустой Get и командой `EXISTS` в `redis-cli`.

Самым неочевидным оказалось различие между режимами Fixed и Expression в полях нод (выражение, вписанное не в то поле, приводит к пустому значению), а также то, что Manual Trigger не требует публикации, а Schedule Trigger требует.
