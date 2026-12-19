# Сервер Speedtest (LibreSpeed) в Docker

## 1. Проверка состояния среды и доступности порта 158
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `158` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':158 '
```

![Проверка состояния Docker и порта 158](1.png)

---

## 2. Загрузка образа и запуск контейнера Speedtest
Скачал образ `adolfintel/speedtest` и запустил контейнер `speedtest-server` в фоновом режиме с пробросом порта `158` на внутренний порт `80`.

Выполненные команды:
```bash
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
docker ps
docker images adolfintel/speedtest
```

![Запуск контейнера speedtest-server](2.png)

---

## 3. Проведение замера скорости в браузере
Открыл в браузере адрес `http://localhost:158/` и убедился, что стартовая страница LibreSpeed успешно загружается.

![Стартовая страница LibreSpeed в браузере](3.png)

Запустил тестирование кнопкой **Start**, замерил задержку (пинг и джиттер), скорость скачивания и отдачи внутри локальной виртуальной сети Docker.

![Результаты замера скорости в браузере](4.png)

---

## 4. Мониторинг, логи и удаление учебного контейнера
Проверил потребление ресурсов контейнером, объём переданного сетевого трафика (`NET I/O`), отфильтрованный журнал запросов и содержимое рабочей директории `/var/www/html`.

Выполненные команды:
```bash
docker stats --no-stream
docker logs speedtest-server 2>&1 | grep -v 'empty.php' | tail -n 8 | cut -c 1-136
docker exec speedtest-server ls /var/www/html
```

![Мониторинг ресурсов, логи и файлы внутри контейнера](5.png)

Остановил и точечно удалил контейнер `speedtest-server` и образ `adolfintel/speedtest`, сохранив остальные проекты нетронутыми.

Выполненные команды:
```bash
docker stop speedtest-server
docker rm speedtest-server
docker rmi adolfintel/speedtest
docker ps -a
docker images
```

![Остановка и удаление контейнера speedtest-server и образа](6.png)