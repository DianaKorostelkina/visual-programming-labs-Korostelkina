# Redis в n8n: создание и удаление ключа

Студентка: Коростелкина Диана, группа СДП-УИР-241

## 1. Запуск Redis

Redis запущен в Docker рядом с контейнером n8n одной командой:

```
docker run -d --name redis -p 6379:6379 redis:7
```

- `-d` запускает контейнер в фоне;
- `--name redis` задаёт имя контейнера;
- `-p 6379:6379` открывает стандартный порт Redis на хост-машине;
- `redis:7` образ Redis версии 7.

В Docker Desktop (раздел Containers) оба контейнера, `n8n` и `redis`, имеют статус Running.

![Контейнеры n8n и redis](../screenshots/17-redis-container.png)

## 2. Credentials в n8n

В ноде Redis создан credential `Redis account` со следующими параметрами:

| Параметр | Значение |
|---|---|
| Host | `host.docker.internal` |
| Port | `6379` |
| Database Number | `0` |
| User / Password | пусто |
| SSL | выключен |

Host `host.docker.internal` нужен потому, что n8n работает внутри своего контейнера, и адрес `localhost` для него означает сам контейнер n8n, а не компьютер, где проброшен порт Redis. Специальное имя `host.docker.internal` указывает на хост-машину, где опубликован порт 6379. После сохранения n8n показал сообщение Connection tested successfully.

![Credentials Redis](../screenshots/18-redis-credentials.png)

## 3. Workflow flow-09-redis: создание и чтение ключа

Цепочка: Manual Trigger → Redis (Set) → Redis (Get). Файл: `lab4/flows/flow-09-redis.json`.

1. **Redis (Set):** Operation `Set`, Key `korostelkina` (моя фамилия латиницей), Value `hello from Diana`, Key Type `String`. Нода записывает в Redis пару «ключ-значение».
2. **Redis (Get):** Operation `Get`, Key `korostelkina`, Name `value`, Key Type `String`. Нода читает значение ключа и кладёт его в поле `value` выходного item.

На выходе Get получено `value: hello from Diana`, то есть ключ действительно создан и читается.

![Redis Set](../screenshots/19-redis-set.png)
![Redis Get](../screenshots/20-redis-get.png)
![flow-09](../screenshots/21-flow-09-canvas.png)

## 4. Workflow flow-10-redis: удаление ключа и проверка

Цепочка: Manual Trigger → Redis (Delete) → Redis (Get). Файл: `lab4/flows/flow-10-redis.json`.

1. **Redis (Delete):** Operation `Delete`, Key `korostelkina`. Нода удаляет ключ. Она не возвращает данных, на выходе пустой item, и это нормально: успех виден по зелёной галочке выполнения.
2. **Redis (Get):** тот же ключ. Так как ключа больше нет, поле `value` пустое. В настройках ноды включён параметр Always Output Data, чтобы n8n показывал результат, даже когда данных нет.

![Redis Delete](../screenshots/22-redis-delete.png)
![Redis Get, ключа нет](../screenshots/23-redis-get-empty.png)
![flow-10](../screenshots/24-flow-10-canvas.png)

## 5. Проверка отсутствия ключа

В задании предлагалось проверить отсутствие ключа нодой Redis (Exists), но в n8n у ноды Redis такой операции нет. Доступны Delete, Get, Incr, Info, Keys, Llen, Pop, Publish, Push и Set. Поэтому отсутствие ключа проверено двумя способами:

1. нодой Get в `flow-10`: значение пустое;
2. напрямую в консоли Redis, командой `EXISTS`:

```
docker exec -it redis redis-cli
GET korostelkina
EXISTS korostelkina
```

| Момент | `GET korostelkina` | `EXISTS korostelkina` |
|---|---|---|
| После flow-09 (ключ создан) | `"hello from Diana"` | `(integer) 1` |
| После flow-10 (ключ удалён) | `(nil)` | `(integer) 0` |

`EXISTS` возвращает 1, если ключ есть, и 0, если его нет.

![redis-cli до и после удаления](../screenshots/25-redis-cli.png)

## 6. Вывод

Redis это хранилище «ключ-значение» в оперативной памяти. n8n обращается к нему через credentials по сети, а команды Set, Get и Delete соответствуют командам `SET`, `GET` и `DEL`. Два отдельных workflow показали полный цикл: создание ключа, чтение значения, удаление и подтверждение того, что ключа больше нет.
