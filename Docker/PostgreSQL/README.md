# Готовый образ PostgreSQL в Docker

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

## 2. Проверка доступности порта 5432
Проверил, что стандартный порт PostgreSQL `5432` не занят другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep ':5432'
```

![Проверка порта 5432](2.png)

---

## 3. Загрузка образа и запуск контейнера PostgreSQL
Скачал образ `postgres:alpine` и запустил контейнер `my-postgres` в фоновом режиме с пробросом порта `5432` и передачей пароля суперпользователя через переменную окружения `POSTGRES_PASSWORD`.

Выполненные команды:
```bash
docker run -d --name my-postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword postgres:alpine
docker ps
docker images
```

![Запуск контейнера PostgreSQL](3.png)

---

## 4. Подключение к базе данных через psql и работа с таблицами
Подключился к запущенному серверу баз данных через консольный клиент `psql`, проверил список существующих баз и версию PostgreSQL.

Выполненные команды:
```bash
docker exec -it my-postgres psql -U postgres
```
```sql
\l
SELECT version();
```

![Подключение через psql и проверка версии](4.png)

Создал таблицу `students`, заполнил её тестовыми записями и проверил результат выборки.

Выполненные SQL-запросы:
```sql
CREATE TABLE students (id SERIAL PRIMARY KEY, name TEXT, grade INT);
INSERT INTO students (name, grade) VALUES ('Vladimir', 5), ('Anna', 4), ('Ivan', 3);
SELECT * FROM students;
\dt
exit
```

![Создание и заполнение таблицы students](5.png)

---

## 5. Управление и мониторинг контейнера

### Мониторинг и логи
Проверил потребление ресурсов контейнером и последние записи журнала работы сервера баз данных.

Выполненные команды:
```bash
docker stats --no-stream
docker logs my-postgres 2>&1 | tail -n 8
```

![Мониторинг ресурсов и логи PostgreSQL](6.png)

### Работа внутри контейнера и изучение ОС
Подключился к интерактивной оболочке контейнера, проверил текущего пользователя, информацию об операционной системе (Alpine Linux), каталог хранения данных и запущенные процессы СУБД.

Выполненные команды:
```bash
docker exec -it my-postgres sh
whoami
cat /etc/os-release
ls /var/lib/postgresql
ps aux
exit
```

![Работа внутри контейнера PostgreSQL](7.png)

### Остановка и перезапуск контейнера
Проверил сохранность данных в базе после остановки и повторного запуска контейнера.

Выполненные команды:
```bash
docker stop my-postgres
docker ps -a
docker start my-postgres
docker exec -it my-postgres psql -U postgres -c 'SELECT * FROM students;'
```

![Проверка сохранности данных после перезапуска](8.png)

---

## 6. Удаление контейнера, образа и тома
Остановил и удалил контейнер, скачанный образ `postgres:alpine`, а также очистил оставшийся безымянный том с данными.

Выполненные команды:
```bash
docker stop my-postgres
docker rm my-postgres
docker rmi postgres:alpine
docker volume ls
docker volume prune -f
docker ps -a
docker images
```

![Удаление контейнера, образа и тома](9.png)