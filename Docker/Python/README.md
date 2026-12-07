# Готовый образ Python в Docker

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

## 2. Создание папки проекта и скриптов
Создал каталог `my_python_script` с двумя скриптами: базовым `script.py` и `info.py` для вывода версии Python, информации о системе и вычисления суммы чисел.

Выполненные команды:
```bash
mkdir my_python_script && cd my_python_script
echo "print('Hello from Python in Docker')" > script.py
cat > info.py << 'EOF'
import platform
import sys

print("Python:", sys.version.split()[0])
print("System:", platform.system(), platform.release())
print("Host:", platform.node())
print("Sum 1..100 =", sum(range(1, 101)))
EOF
ls -l
cat script.py
```

![Создание проекта и Python-скриптов](2.png)

---

## 3. Запуск скриптов в контейнере
Скачал образ `python:alpine` и запустил оба скрипта во временных контейнерах с монтированием текущей директории в `/app` через флаг `-v` и автоматическим удалением контейнера (`--rm`) после завершения выполнения.

Выполненные команды:
```bash
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
docker run --rm -v "$(pwd)":/app python:alpine python /app/info.py
docker ps -a
docker images python
```

![Запуск скриптов в контейнере Python](3.png)

---

## 4. Работа в интерактивной консоли Python (REPL)
Запустил интерактивный интерпретатор Python внутри временного контейнера и протестировал выполнение математических выражений, работу со строками, списками и системными модулями.

Выполненные команды:
```bash
docker run -it --rm python:alpine python
```
```python
2 ** 100
name = 'Vladimir'
f'Привет, {name}!'
[x * x for x in range(1, 11)]
import sys, platform
sys.version
platform.platform()
exit()
```

![Работа в интерактивной консоли Python](4.png)

---

## 5. Удаление образа
Удалил скачанный образ `python:alpine`, проверил список образов и убедился, что локальные файлы скриптов сохранились на диске.

Выполненные команды:
```bash
docker rmi python:alpine
docker images
ls
```

![Удаление образа python:alpine](5.png)