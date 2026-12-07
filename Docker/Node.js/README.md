# Готовый образ Node.js в Docker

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

## 2. Работа в интерактивной консоли Node.js (REPL)
Скачал образ `node:alpine`, запустил интерактивную консоль Node.js во временном контейнере (`--rm`) и протестировал выполнение JavaScript-кода, работу с массивами, шаблонными строками и системным модулем `os`.

Выполненные команды:
```bash
docker run -it --rm node:alpine node
```
```js
console.log('Hello from Docker!');
process.version
const nums = [5, 3, 8, 1];
nums.map(n => n * 2)
nums.sort((a, b) => a - b)
`Привет, ${'Vladimir'}! Сегодня ${new Date().toLocaleDateString('ru-RU')}`
os.hostname()
.exit
```

![Работа в интерактивной консоли Node.js](2.png)

---

## 3. Выполнение однострочных команд
Запустил выполнение JavaScript-кода напрямую без входа в интерактивную консоль с помощью флага `-e`.

Выполненные команды:
```bash
docker run --rm node:alpine node -e "console.log('Hello')"
docker run --rm node:alpine node -e "console.log('Node', process.version, 'on', process.platform, process.arch)"
docker ps -a
```

![Выполнение однострочных команд Node.js](3.png)

---

## 4. Запуск собственного скрипта
Создал каталог `my_node_script` со скриптом `hello.js` и запустил его во временном контейнере с монтированием текущей папки в `/app` (`-v`) и назначением её рабочей директорией (`-w`).

Выполненные команды:
```bash
mkdir node_app && cd node_app
cat > hello.js << 'EOF'
const students = ['Vladimir', 'Anna', 'Ivan'];

console.log(`Node.js ${process.version} в контейнере ${require('os').hostname()}`);
students.forEach((name, i) => console.log(`${i + 1}. Привет, ${name}!`));
console.log('Всего студентов:', students.length);
EOF
docker run --rm -v "$(pwd)":/app -w /app node:alpine node hello.js
docker ps -a
```

![Запуск собственного скрипта hello.js в контейнере](4.png)

---

## 5. Удаление образа
Удалил скачанный образ `node:alpine` и проверил итоговый список образов.

Выполненные команды:
```bash
docker rmi node:alpine
docker images
```

![Удаление образа node:alpine](5.png)