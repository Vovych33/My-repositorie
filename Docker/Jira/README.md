# Готовый образ Jira в Docker

## 1. Проверка состояния среды и доступности порта 2990
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `2990` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':2990'
```

![Проверка состояния Docker и порта 2990](1.png)

---

## 2. Загрузка образа и запуск контейнера Jira
Скачал образ `atlassian/jira-software:latest` и запустил контейнер `jira` в фоновом режиме с пробросом порта `2990` на внутренний порт `8080`.

Выполненные команды:
```bash
docker run -d --name jira -p 2990:8080 atlassian/jira-software:latest
docker ps
docker images atlassian/jira-software
```

![Запуск контейнера Jira](2.png)

---

## 3. Отслеживание запуска в логах и проверка в браузере
Проследил за инициализацией сервера и запуском системы плагинов в реальном времени через `docker logs -f`.

Выполненная команда:
```bash
docker logs -f jira
```

![Отслеживание запуска Jira в логах](3.png)

Открыл в браузере адрес `http://localhost:2990` и убедился, что первый шаг мастера первичной настройки (**Database setup**) успешно загружается.

![Мастер первичной настройки Jira в браузере](4.png)

---

## 4. Мониторинг ресурсов и изучение окружения контейнера
Проверил потребление памяти контейнером, ключевые события запуска в логах и список созданных томов.

Выполненные команды:
```bash
docker stats --no-stream
docker logs jira 2>&1 | grep -E 'Server startup in|Jira Software|Starting the JIRA|You can now access' | cut -c 1-136
docker volume ls
```

![Мониторинг ресурсов и логи Jira](5.png)

Проверил версию операционной системы, версию среды выполнения Java (OpenJDK) и потребление памяти основным процессом внутри контейнера.

Выполненные команды:
```bash
docker exec jira cat /etc/os-release | head -2
docker exec jira java -version
docker exec jira ps -eo user,pid,rss,cmd --sort=-rss | head -3 | cut -c 1-120
```

![Информация об ОС, Java и процессах внутри контейнера](6.png)

---

## 5. Остановка и удаление учебного контейнера и образа
Остановил и точечно удалил контейнер `jira`, очистил оставшийся неиспользуемый том и удалил образ `atlassian/jira-software:latest`, сохранив остальные проекты нетронутыми.

Выполненные команды:
```bash
docker stop jira
docker rm jira
docker volume prune -f
docker rmi atlassian/jira-software:latest
docker ps -a
docker images
```

![Остановка и удаление контейнера Jira и образа](7.png)