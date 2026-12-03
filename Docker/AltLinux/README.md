# Готовый образ Alt Linux в Docker

## 1. Подготовка и очистка среды
Перед началом работы остановил запущенные контейнеры от прошлых работ, удалил остановленные контейнеры и неиспользуемые тома, чтобы начать проект с «чистого листа».

Выполненные команды:
```bash
docker ps -a
docker stop $(docker ps -q)
docker container prune -f
docker volume prune -f
docker ps -a
docker images
```

![Подготовка и очистка Docker](1.png)

---

## 2. Загрузка образа Alt Linux
Скачал официальный образ `alt:sisyphus` с Docker Hub и проверил список загруженных образов.

Выполненные команды:
```bash
docker pull alt:sisyphus
docker images
```

![Загрузка образа alt:sisyphus](2.png)

---

## 3. Запуск контейнера и изучение ОС
Запустил контейнер в интерактивном режиме с флагом `--rm` (для автоматического удаления контейнера после завершения работы) и проверил информацию об операционной системе.

Выполненные команды:
```bash
docker run -ti --rm --name alt alt:sisyphus /bin/bash
cat /etc/os-release
uname -a
```

![Информация о системе внутри контейнера](3.png)

---

## 4. Настройка зеркала репозиториев
Отключил медленный стандартный репозиторий `alt.list` и активировал встроенное зеркало Яндекса `yandex.list` для быстрой загрузки пакетов.

Выполненные команды:
```bash
sed -i 's/^rpm/#rpm/' /etc/apt/sources.list.d/alt.list
sed -i 's|^#rpm \[alt\] http|rpm [alt] http|' /etc/apt/sources.list.d/yandex.list
grep -h '^rpm' /etc/apt/sources.list.d/*.list
```

![Переключение на зеркало Яндекса](4.png)

---

## 5. Установка и запуск Fastfetch
Обновил индекс пакетов менеджера `apt-get`, установил утилиту `fastfetch`, запустил её для отображения сводки о системе и вышел из контейнера.

Выполненные команды:
```bash
apt-get update && apt-get install -y fastfetch
fastfetch
exit
docker ps -a
```

![Установка и запуск fastfetch в Alt Linux](5.png)
