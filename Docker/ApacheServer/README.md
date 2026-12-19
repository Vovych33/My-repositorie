# Сервер для раздачи файлов на Apache в Docker

## 1. Проверка состояния среды и доступности порта 8084
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `8084` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':8084'
```

![Проверка состояния Docker и порта 8084](1.png)

---

## 2. Создание каталога проекта и файлов
Создал каталог `file-server` с подпапками `docs` и `scripts`, разместил в них тестовые документы, файл с последовательностью чисел и скрипты из прошлых работ.

Выполненные команды:
```bash
mkdir -p file-server/docs file-server/scripts && cd file-server
echo "Файл для скачивания через Apache" > readme.txt
cp ~/my_python_script/*.py scripts/ && cp ~/my_node_script/hello.js scripts/
echo "# Конспект по Docker" > docs/docker.md && seq 1 1000 > docs/numbers.txt
ls -lR
```

![Создание каталога file-server и файлов](2.png)

---

## 3. Запуск файлового сервера Apache
Запустил контейнер `my-apache-server` на базе образа `httpd:alpine` в фоновом режиме с пробросом порта `8084` на внутренний порт `80` и монтированием текущей директории в `/usr/local/apache2/htdocs/`.

Выполненные команды:
```bash
docker run -d --name my-apache-server -p 8084:80 -v "$(pwd):/usr/local/apache2/htdocs/" httpd:alpine
docker ps
docker images httpd
```

![Запуск контейнера my-apache-server](3.png)

---

## 4. Просмотр директорий и файлов в браузере
Открыл в браузере адрес `http://localhost:8084` и убедился, что при отсутствии `index.html` Apache автоматически формирует интерактивный список файлов (**Index of /**).

![Список файлов Index of в браузере](4.png)

Перешёл в подкаталог `scripts/` и открыл файл `info.py`, убедившись, что навигация по папкам и просмотр содержимого файлов работают корректно.

![Содержимое папки scripts в браузере](5.png)

![Просмотр файла info.py в браузере](6.png)

---

## 5. Скачивание файлов и проверка обновления через curl
Скачал файл `numbers.txt` через `curl -O`, проверил количество строк, прочитал `readme.txt` и убедился, что новый файл `new.txt` сразу появляется в списке ссылок сервера без перезапуска контейнера.

Выполненные команды:
```bash
cd /tmp
curl -O http://localhost:8084/docs/numbers.txt
wc -l numbers.txt && tail -n 3 numbers.txt
curl -s http://localhost:8084/readme.txt
cd ~/file-server && echo 'new file' > new.txt
curl -s http://localhost:8084/ | grep -o 'href="[^"]*"'
```

![Скачивание файлов и проверка автообновления через curl](7.png)

---

## 6. Просмотр логов и удаление учебного контейнера
Проверил журнал HTTP-запросов в логах контейнера.

Выполненная команда:
```bash
docker logs my-apache-server 2>/dev/null | grep HTTP | awk '{print \$4, \$6, \$7, \$9}'
```

![Логи запросов Apache](8.png)

Остановил и точечно удалил контейнер `my-apache-server` и временные файлы, сохранив образ `httpd:alpine` и исходные файлы на диске.

Выполненные команды:
```bash
docker stop my-apache-server
docker rm my-apache-server
docker ps -a
rm /tmp/numbers.txt new.txt && ls
```

![Остановка и удаление контейнера my-apache-server](9.png)