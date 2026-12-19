# Мониторинг Docker-контейнеров с cAdvisor

## 1. Проверка состояния среды и доступности порта 8082
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `8082` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep :8082
```

![Проверка состояния Docker и порта 8082](1.png)

---

## 2. Запуск cAdvisor (v0.37.0) и проверка работы
Скачал образ `lagoudocker/cadvisor:v0.37.0` и запустил контейнер `cadvisor` в привилегированном режиме с пробросом порта `8082` на внутренний порт `8080` и монтированием системных директорий для чтения метрик.

Выполненные команды:
```bash
docker run -d --volume=//:/rootfs:ro --volume=//var/run:/var/run:ro --volume=//sys:/sys:ro --volume=//var/lib/docker/:/var/lib/docker:ro --volume=//dev/disk/:/dev/disk:ro --publish=8082:8080 --name=cadvisor --privileged --device=//dev/kmsg lagoudocker/cadvisor:v0.37.0
sleep 5 && docker ps
docker images lagoudocker/cadvisor
```

![Запуск контейнера cAdvisor v0.37.0](2.png)

Открыл в браузере адрес `http://localhost:8082` и убедился, что веб-интерфейс загружается, но метрики в разделе **Usage** не отображаются.

![Веб-интерфейс cAdvisor v0.37.0 в браузере](3.png)

Проверил журнал работы контейнера и выявил ошибку несовместимости старой версии `v0.37.0` с `cgroup v2`, после чего остановил и удалил контейнер.

Выполненные команды:
```bash
docker logs cadvisor
docker stop cadvisor && docker rm cadvisor
```

![Логи контейнера с ошибкой cgroup v2](4.png)

---

## 3. Запуск актуальной версии cAdvisor (v0.55.1)
Запустил тестовый контейнер `test-nginx` для нагрузки и развернул актуальную версию `gcr.io/cadvisor/cadvisor:v0.55.1` с поддержкой `cgroup v2`.

Выполненные команды:
```bash
docker run -d --name test-nginx -p 8083:80 nginx:latest
docker run -d --volume=//:/rootfs:ro --volume=//var/run:/var/run:ro --volume=//sys:/sys:ro --volume=//var/lib/docker/:/var/lib/docker:ro --volume=//dev/disk/:/dev/disk:ro --publish=8082:8080 --name=cadvisor --privileged --device=//dev/kmsg gcr.io/cadvisor/cadvisor:v0.55.1
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker logs cadvisor 2>&1 | grep -E 'Version:|docker container factory|Starting cAdvisor'
```

![Запуск и проверка статуса cAdvisor v0.55.1](5.png)

Обновил страницу `http://localhost:8082` в браузере и убедился, что индикаторы нагрузки и графики использования процессора и памяти успешно отображаются.

![Показатели Usage и графики CPU и памяти в браузере](6.png)

---

## 4. Остановка и удаление учебных контейнеров и образов
Остановил и точечно удалил контейнеры `cadvisor` и `test-nginx`, а также скачанные образы cAdvisor, сохранив остальные проекты нетронутыми.

Выполненные команды:
```bash
docker stop cadvisor test-nginx
docker rm cadvisor test-nginx
docker rmi lagoudocker/cadvisor:v0.37.0 gcr.io/cadvisor/cadvisor:v0.55.1
docker ps -a
docker images
```

![Остановка и удаление контейнеров и образов cAdvisor](7.png)