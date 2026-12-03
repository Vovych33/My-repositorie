# Готовый образ Metasploitable2 в Docker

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

## 2. Проверка доступности порта 8086
Проверил, что порт `8086`, который будет использоваться для веб-интерфейса контейнера, не занят другими приложениями.

Выполненная команда:
```bash
ss -tuln | grep ':8086'
```

![Проверка порта 8086](2.png)

---

## 3. Загрузка образа Metasploitable2
Скачал образ `tleemcjr/metasploitable2` с Docker Hub и проверил список загруженных образов.

Выполненные команды:
```bash
docker pull tleemcjr/metasploitable2
docker images
```

![Загрузка образа Metasploitable2](3.png)

---

## 4. Запуск контейнера и изучение сервисов
Запустил контейнер `metasploitable2` в интерактивном режиме с автоматическим запуском уязвимых сервисов через скрипт `/bin/services.sh`.

Выполненная команда:
```bash
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

![Запуск контейнера и старт сервисов](4.png)

Проверил текущего пользователя и информацию об операционной системе (Ubuntu 8.04) внутри контейнера.

Выполненные команды:
```bash
whoami
cat /etc/lsb-release
uname -a
```

![Информация о системе внутри контейнера](5.png)

Проверил список прослушиваемых сетевых портов (FTP, SSH, Telnet, HTTP, Samba, MySQL, PostgreSQL, VNC, Tomcat и др.) и содержимое каталога `/var/www` с учебными веб-приложениями.

Выполненные команды:
```bash
netstat -tlnp
ls /var/www
```

![Открытые порты и веб-приложения внутри контейнера](6.png)

---

## 5. Запуск веб-интерфейса и мониторинг
Вышел из первого контейнера и запустил второй экземпляр `metasploitable2-web` в фоновом режиме с привязкой порта `8086` строго к локальному адресу `127.0.0.1`.

Выполненные команды:
```bash
exit
docker run -dit --name metasploitable2-web -p 127.0.0.1:8086:80 tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
docker ps -a
```

![Запуск второго контейнера с пробросом порта](7.png)

Открыл в браузере адрес `http://localhost:8086` и убедился, что главная страница Metasploitable2 со ссылками на веб-приложения (TWiki, phpMyAdmin, Mutillidae, DVWA, WebDAV) успешно загружается.

![Главная страница Metasploitable2 в браузере](8.png)

Проверил потребление ресурсов контейнером и последние строки журнала запуска сервисов.

Выполненные команды:
```bash
docker stats --no-stream
docker logs metasploitable2-web | tail -n 25
```

![Мониторинг ресурсов и логи контейнера](9.png)

---

## 6. Удаление контейнеров и образа
Остановил и удалил оба созданных контейнера, а также удалил скачанный образ `tleemcjr/metasploitable2`.

Выполненные команды:
```bash
docker stop metasploitable2-web
docker rm metasploitable2 metasploitable2-web
docker rmi tleemcjr/metasploitable2
docker ps -a
docker images
```

![Остановка и удаление контейнеров и образа](10.png)