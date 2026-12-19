# Готовый образ LibreDB Studio в Docker

## 1. Проверка состояния среды и доступности порта 3000
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что порт `3000` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':3000'
```

![Проверка состояния Docker и порта 3000](1.png)

---

## 2. Первый запуск в интерактивном режиме
Скачал образ `ghcr.io/libredb/libredb-studio:latest` из реестра GitHub Container Registry и запустил контейнер без фонового режима, проследив за автоматической генерацией данных администратора и демонстрационной базы в логах.

Выполненная команда:
```bash
docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest
```

![Первый запуск LibreDB Studio в консоли](2.png)

Остановил контейнер сочетанием клавиш `Ctrl+C`, проверил его статус (`Exited (130)`), точечно удалил по сгенерированному имени и убедился, что порт `3000` снова свободен.

Выполненные команды:
```bash
docker ps -a
docker rm имя_контейнера
ss -tuln | grep ':3000'
```

![Проверка статуса и удаление первого контейнера](3.png)

---

## 3. Запуск в фоновом режиме со своими учётными данными
Запустил контейнер `libredb-studio` в фоновом режиме (`-d`) с пробросом порта `3000` и передачей логина, пароля администратора и секретного ключа `JWT_SECRET` через переменные окружения.

Выполненные команды:
```bash
docker run -d --name libredb-studio -p 3000:3000 -e ADMIN_EMAIL=admin@example.com -e ADMIN_PASSWORD=YourStrongPassword -e JWT_SECRET=your-random-32-char-secret-string ghcr.io/libredb/libredb-studio:latest
sleep 5 && docker ps
docker logs libredb-studio | grep -v '^\$'
```

![Запуск контейнера libredb-studio в фоне](4.png)

---

## 4. Вход в веб-интерфейс и выполнение SQL-запросов
Открыл в браузере адрес `http://localhost:3000`, авторизовался под учётной записью `admin@example.com` и проверил панель администратора (**Admin Dashboard**) с подключёнными демонстрационными базами данных.

![Страница входа в LibreDB Studio](5.png)

![Панель администратора Admin Dashboard](6.png)

Перешёл во встроенный SQL-редактор (**Editor**), выбрал базу `Sample (Employees)` и выполнил запрос с объединением таблиц (`JOIN`) и группировкой (`GROUP BY`) для подсчёта количества сотрудников по отделам.

Выполненный SQL-запрос:
```sql
SELECT d.dept_name, COUNT(*) AS employees
FROM dept_emp de
JOIN department d ON d.dept_no = de.dept_no
GROUP BY d.dept_name
ORDER BY employees DESC;
```

![Выполнение SQL-запроса в редакторе LibreDB Studio](7.png)

---

## 5. Остановка и удаление учебного контейнера и образа
Остановил и точечно удалил контейнер `libredb-studio` и скачанный образ `ghcr.io/libredb/libredb-studio:latest`, сохранив остальные проекты нетронутыми.

Выполненные команды:
```bash
docker stop libredb-studio
docker rm libredb-studio
docker image rm ghcr.io/libredb/libredb-studio:latest
docker ps -a
docker images
```

![Остановка и удаление контейнера и образа LibreDB Studio](8.png)