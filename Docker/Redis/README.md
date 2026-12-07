# Готовый образ Redis в Docker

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

## 2. Проверка доступности порта 6379
Проверил, что стандартный порт Redis `6379` не занят другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep ':6379'
```

![Проверка порта 6379](2.png)

---

## 3. Загрузка образа и запуск контейнера Redis
Скачал образ `redis:alpine` и запустил контейнер `my-redis` в фоновом режиме с пробросом порта `6379`.

Выполненные команды:
```bash
docker run -d --name my-redis -p 6379:6379 redis:alpine
docker ps
docker images
```

![Запуск контейнера Redis](3.png)

---

## 4. Работа с консольным клиентом redis-cli
Подключился к серверу Redis через `redis-cli` и протестировал работу со строками, счётчиком (`INCR`) и списками (`RPUSH` / `LRANGE`).

Выполненные команды:
```bash
docker exec -it my-redis redis-cli
```
```redis
PING
SET name Vladimir
GET name
SET counter 10
INCR counter
INCR counter
GET counter
RPUSH students Vladimir Anna Ivan
LRANGE students 0 -1
KEYS *
DBSIZE
```

![Работа со строками, счётчиком и списком в redis-cli](4.png)

Проверил механизм ограниченного времени жизни ключей (`TTL` / `EX`) и удаление записей через `DEL`.

Выполненные команды:
```redis
SET code 1234 EX 10
TTL code
GET code
TTL code
GET code
DEL name
EXISTS name
INFO keyspace
exit
```

![Проверка времени жизни ключей TTL и удаление в redis-cli](5.png)

---

## 5. Управление и мониторинг контейнера

### Мониторинг и логи
Проверил потребление ресурсов контейнером и последние строки журнала запуска сервера Redis.

Выполненные команды:
```bash
docker stats --no-stream
docker logs my-redis | tail -n 4
```

![Мониторинг ресурсов и логи Redis](6.png)

### Работа внутри контейнера и изучение ОС
Подключился к интерактивной оболочке контейнера, проверил текущего пользователя, информацию об операционной системе (Alpine Linux), версию Redis, каталог данных `/data` и запущенные процессы.

Выполненные команды:
```bash
docker exec -it my-redis sh
whoami
cat /etc/os-release
redis-server --version
ls -la /data
ps aux
exit
```

![Работа внутри контейнера Redis](7.png)

### Остановка и перезапуск контейнера
Проверил сохранность данных и создание снимка базы `/data/dump.rdb` после остановки и повторного запуска контейнера.

Выполненные команды:
```bash
docker stop my-redis
docker ps -a
docker start my-redis
docker exec -it my-redis redis-cli KEYS '*'
docker exec -it my-redis redis-cli LRANGE students 0 -1
docker exec my-redis ls -la /data
```

![Проверка сохранности данных после перезапуска](8.png)

---

## 6. Удаление контейнера и образа
Остановил и удалил контейнер, скачанный образ `redis:alpine` и проверил отсутствие оставшихся томов.

Выполненные команды:
```bash
docker stop my-redis
docker rm my-redis
docker rmi redis:alpine
docker volume ls
docker volume prune -f
docker ps -a
docker images
```

![Удаление контейнера и образа Redis](9.png)