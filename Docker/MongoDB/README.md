# Готовый образ MongoDB (NoSQL) в Docker

## 1. Подготовка и очистка среды
Перед началом работы проверил наличие существующих контейнеров, удалил остановленные контейнеры и неиспользуемые тома, чтобы начать проект с «чистого листа».

Выполненные команды:
```bash
docker ps -a
docker container prune -f
docker volume prune -f
docker ps -a
docker images
```

![Подготовка и очистка Docker](1.png)

---

## 2. Проверка доступности порта 27017
Проверил, что стандартный порт MongoDB `27017` не занят другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep ':27017'
```

![Проверка порта 27017](2.png)

---

## 3. Загрузка образа и запуск контейнера MongoDB
Скачал образ `mongo:latest` и запустил контейнер `my-mongo` в фоновом режиме с пробросом порта `27017`.

Выполненные команды:
```bash
docker run -d --name my-mongo -p 27017:27017 mongo:latest
docker ps
docker images mongo
```

![Запуск контейнера MongoDB](3.png)

---

## 4. Работа с оболочкой mongosh и CRUD-операции
Подключился к серверу баз данных через консольный клиент `mongosh`, переключился на базу `myapp` и добавил первый документ в коллекцию `users`.

Выполненные команды:
```bash
docker exec -it my-mongo mongosh
```
```js
show dbs
use myapp
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
db.users.find()
exit
```

![Подключение к mongosh и добавление первого документа](4.png)

Выполнил пакетную вставку документов, поиск с фильтрацией (`$gt`), обновление записи (`$set`) и удаление документа.

Выполненные команды:
```bash
docker exec -it my-mongo mongosh myapp --quiet
```
```js
db.users.insertMany([{ name: "Владимир", age: 20, city: "Казань" }, { name: "Анна", age: 22, city: "Москва" }])
db.users.find({ age: { $gt: 25 } })
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
db.users.find({ city: "Москва" }, { _id: 0, name: 1, age: 1 })
db.users.deleteOne({ name: "Иван" })
db.users.countDocuments()
show collections
show dbs
exit
```

![Выполнение CRUD-операций в mongosh](5.png)

---

## 5. Управление и мониторинг контейнера

### Мониторинг и логи
Проверил потребление ресурсов контейнером, журнал работы сервера и список созданных томов.

Выполненные команды:
```bash
docker stats --no-stream
docker logs my-mongo | wc -l
docker logs my-mongo | tail -n 1 | cut -c 1-130
docker volume ls
```

![Мониторинг ресурсов и логи MongoDB](6.png)

### Работа внутри контейнера и изучение ОС
Подключился к интерактивной оболочке контейнера, проверил информацию об операционной системе, версию `mongod`, каталог хранения данных `/data/db` и запущенные процессы.

Выполненные команды:
```bash
docker exec -it my-mongo bash
cat /etc/os-release | head -2
mongod --version | head -1
ls /data/db | head
ps aux
exit
```

![Работа внутри контейнера MongoDB](7.png)

---

## 6. Удаление контейнера, томов и образа
Остановил и удалил контейнер `my-mongo`, очистил оставшиеся анонимные тома и удалил образ `mongo:latest`.

Выполненные команды:
```bash
docker stop my-mongo
docker rm my-mongo
docker volume ls
docker volume prune -f
docker rmi mongo:latest
docker ps -a
docker images
```

![Удаление контейнера, томов и образа MongoDB](8.png)