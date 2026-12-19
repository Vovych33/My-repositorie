# Готовый образ Portainer в Docker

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

## 2. Проверка доступности портов 9000 и 9443
Проверил, что порты `9000` (HTTP) и `9443` (HTTPS), которые будут использоваться для веб-интерфейса Portainer, не заняты другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep -E ':(9000|9443)'
```

![Проверка портов 9000 и 9443](2.png)

---

## 3. Загрузка образа и запуск контейнера Portainer
Скачал образ `portainer/portainer-ce:latest` и запустил контейнер `portainer` в фоновом режиме с пробросом портов, монтированием сокета Docker и созданием именованного тома `portainer_data`.

Выполненные команды:
```bash
docker run -d --name portainer -p 9000:9000 -p 9443:9443 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data --restart unless-stopped portainer/portainer-ce:latest
docker ps
docker images portainer/portainer-ce
docker volume ls
```

![Запуск контейнера Portainer](3.png)

---

## 4. Получение токена первичной настройки
Просмотрел журнал работы контейнера и получил токен `setup_token`, необходимый для регистрации первого администратора.

Выполненная команда:
```bash
docker logs portainer
```

![Логи контейнера с токеном setup_token](4.png)

---

## 5. Настройка и работа в веб-интерфейсе Portainer
Открыл в браузере адрес `http://localhost:9000`, ввёл токен из логов, создал учётную запись администратора (`admin`) и подключил локальное окружение `local`.

![Создание администратора в Portainer](5.png)

Проверил сводную статистику на странице **Dashboard** и список запущенных контейнеров в разделе **Containers**.

![Сводка Dashboard в Portainer](6.png)

![Список контейнеров в веб-интерфейсе](7.png)

---

## 6. Мониторинг, остановка и удаление
Проверил потребление ресурсов контейнером и политику перезапуска (`unless-stopped`).

Выполненные команды:
```bash
docker stats --no-stream
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' portainer
```

![Мониторинг ресурсов и проверка политики перезапуска](8.png)

Остановил и удалил контейнер `portainer`, удалил именованный том `portainer_data` и скачанный образ.

Выполненные команды:
```bash
docker stop portainer
docker rm portainer
docker volume ls
docker volume rm portainer_data
docker rmi portainer/portainer-ce:latest
docker ps -a
docker images
```

![Остановка и удаление контейнера, тома и образа](9.png)