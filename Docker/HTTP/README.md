# HTTP-сервер для раздачи файлов в Docker

## 1. Проверка состояния среды и доступности порта 8082
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `8082`, который будет использоваться для HTTP-сервера, свободен.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':8082'
```

![Проверка состояния Docker и порта 8082](1.png)

---

## 2. Создание каталога и тестовых файлов
Создал каталог `HTTPserver` и разместил в нём два текстовых файла (`test.txt` и `notes.txt`) для проверки раздачи по сети.

Выполненные команды:
```bash
mkdir HTTPserver && cd HTTPserver
echo "Hello from HTTP server" > test.txt
echo "Второй файл: notes" > notes.txt
ls -l
cat test.txt
```

![Создание каталога HTTPserver и тестовых файлов](2.png)

---

## 3. Запуск HTTP-сервера Nginx
Скачал образ `nginx:alpine` и запустил контейнер `http-server` в фоновом режиме с пробросом порта `8082` на внутренний порт `80` и монтированием текущей папки в `/usr/share/nginx/html` через флаг `-v`.

Выполненные команды:
```bash
docker run -d --name http-server -p 8082:80 -v $(pwd):/usr/share/nginx/html nginx:alpine
docker ps
docker images nginx
```

![Запуск контейнера http-server](3.png)

---

## 4. Проверка раздачи файлов через curl и браузер
Проверил доступность созданных файлов и заголовки ответа сервера через утилиту `curl`.

Выполненные команды:
```bash
curl http://localhost:8082/test.txt
curl http://localhost:8082/notes.txt
curl -I http://localhost:8082/test.txt
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8082/
```

![Проверка раздачи файлов через curl](4.png)

Открыл в браузере адрес `http://localhost:8082/test.txt` и убедился, что содержимое файла отображается, тогда как при переходе в корень `http://localhost:8082/` сервер возвращает ошибку `403 Forbidden` из-за отсутствия индексного файла.

![Содержимое test.txt в браузере](5.png)

![Ошибка 403 Forbidden при открытии корня без index.html](6.png)

---

## 5. Добавление индексной страницы со списком файлов
Создал в каталоге `HTTPserver` файл `index.html` со ссылками на размещённые файлы и проверил, что сервер начал отдавать код `200` без перезапуска контейнера.

Выполненные команды:
```bash
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="ru">
<head><meta charset="UTF-8"><title>Мой HTTP-сервер</title></head>
<body>
  <h1>Файлы на HTTP-сервере в Docker</h1>
  <ul>
    <li><a href="test.txt">test.txt</a></li>
    <li><a href="notes.txt">notes.txt</a></li>
  </ul>
</body>
</html>
EOF
ls
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8082/
```

![Создание файла index.html и проверка кода ответа](7.png)

Обновил главную страницу `http://localhost:8082/` в браузере и убедился, что меню со ссылками на файлы успешно загружается.

![Индексная страница со ссылками в браузере](8.png)

---

## 6. Просмотр логов и удаление учебного контейнера
Проверил журнал HTTP-запросов в логах контейнера и наличие файлов внутри примонтированной директории.

Выполненные команды:
```bash
docker logs http-server 2>/dev/null | grep HTTP | awk '{print \$1, \$4, \$6, \$7, \$9}'
docker exec http-server ls -l /usr/share/nginx/html
```

![Логи запросов и список файлов внутри контейнера](9.png)

Остановил и точечно удалил контейнер `http-server` и образ `nginx:alpine`, убедившись, что локальные файлы в папке `HTTPserver` сохранились.

Выполненные команды:
```bash
docker stop http-server
docker rm http-server
docker rmi nginx:alpine
docker ps -a
ls
```

![Остановка и удаление контейнера http-server и образа](10.png)