# Готовый образ MySQL 8 в Docker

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

## 2. Проверка доступности порта 3306
Проверил, что стандартный порт MySQL `3306` не занят другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep ':3306'
```

![Проверка порта 3306](2.png)

---

## 3. Загрузка образа и запуск контейнера MySQL
Скачал образ `mysql:8` и запустил контейнер `my-mysql` в фоновом режиме с пробросом порта `3306` и передачей параметров базы данных и пользователей через переменные окружения (`-e`).

Выполненные команды:
```bash
docker run -d --name my-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=rootpassword -e MYSQL_DATABASE=mydb -e MYSQL_USER=user -e MYSQL_PASSWORD=password mysql:8
docker ps
docker images mysql
```

![Запуск контейнера MySQL 8](3.png)

---

## 4. Работа с консольным клиентом mysql
Подключился к серверу баз данных под учётной записью `root`, проверил список баз данных, версию сервера и таблицу пользователей.

Выполненные команды:
```bash
docker exec -it my-mysql mysql -u root -p
```
```sql
SHOW DATABASES;
SELECT version();
SELECT user, host FROM mysql.user;
exit
```

![Подключение под root и проверка баз данных](4.png)

Подключился к базе `mydb` под обычным пользователем `user`, создал таблицу `students`, заполнил её записями и выполнил запросы с выборкой и группировкой.

Выполненные команды:
```bash
docker exec -it my-mysql mysql -u user -ppassword mydb
```
```sql
CREATE TABLE students (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), grp VARCHAR(10), score INT);
INSERT INTO students (name, grp, score) VALUES ('Vladimir', 'IS-21', 92), ('Anna', 'IS-21', 88), ('Ivan', 'IS-22', 75);
SELECT * FROM students;
SELECT grp, COUNT(*) AS cnt, AVG(score) AS avg_score FROM students GROUP BY grp;
SHOW TABLES;
exit
```

![Создание и заполнение таблицы students](5.png)

---

## 5. Управление и мониторинг контейнера

### Мониторинг и логи
Проверил потребление ресурсов контейнером, последние строки журнала работы сервера и список созданных томов.

Выполненные команды:
```bash
docker stats --no-stream
docker logs my-mysql 2>&1 | tail -n 5
docker volume ls
```

![Мониторинг ресурсов и логи MySQL](6.png)

### Перезапуск и проверка сохранности данных
Перезапустил контейнер и убедился, что данные в таблице `students` сохранились.

Выполненные команды:
```bash
docker restart my-mysql
sleep 10 && docker exec my-mysql mysql -u user -ppassword mydb -e 'SELECT * FROM students;'
```

![Проверка сохранности данных после перезапуска](7.png)

---

## 6. Удаление контейнера, тома и образа
Остановил и удалил контейнер `my-mysql`, очистил оставшийся анонимный том с данными и удалил образ `mysql:8`.

Выполненные команды:
```bash
docker stop my-mysql
docker rm my-mysql
docker volume ls
docker volume prune -f
docker rmi mysql:8
docker ps -a
docker images
```

![Удаление контейнера, тома и образа MySQL](8.png)