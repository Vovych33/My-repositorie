# Нейросеть Ollama в Docker

## 1. Проверка состояния среды и доступности порта 11434
Перед началом работы проверил текущие контейнеры, загруженные образы и убедился, что стандартный порт API Ollama `11434` не занят другими приложениями.

Выполненные команды:
```bash
docker ps -a
docker images
ss -tuln | grep ':11434'
```

![Проверка состояния Docker и порта 11434](1.png)

---

## 2. Загрузка образа и запуск контейнера Ollama
Скачал облегчённый образ `alpine/ollama` и запустил контейнер `ollama` в фоновом режиме с пробросом порта `11434`, созданием именованного тома `ollama_data` для хранения моделей и проверкой ответа сервера через `curl`.

Выполненные команды:
```bash
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama alpine/ollama
docker ps
docker images alpine/ollama
sleep 2; curl http://localhost:11434; echo
```

![Запуск контейнера Ollama и проверка ответа сервера](2.png)

---

## 3. Загрузка языковой модели Phi-4-mini
Загрузил локальную языковую модель `phi4-mini` внутрь контейнера и проверил список установленных моделей.

Выполненные команды:
```bash
docker exec -it ollama ollama pull phi4-mini
docker exec -it ollama ollama list
```

![Загрузка модели phi4-mini](3.png)

---

## 4. Чат с нейросетью в консоли и запрос через HTTP API
Запустил интерактивную сессию с моделью `phi4-mini`, проверил генерацию ответа на русском языке и завершил диалог командой `/bye`.

Выполненные команды:
```bash
docker exec -it ollama ollama run phi4-mini
```

![Интерактивный чат с моделью phi4-mini](4.png)

Отправил запрос к нейросети через локальный HTTP API (`/api/generate`) с помощью `curl` и проверил статус загруженной в оперативную память модели через `ollama ps`.

Выполненные команды:
```bash
curl -s http://localhost:11434/api/generate -d '{"model": "phi4-mini", "prompt": "Привет! Ответь одним предложением: что такое Docker?", "stream": false}' | grep -o '"response":"[^"]*"'
docker exec ollama ollama ps
```

![Запрос к модели через HTTP API и проверка статуса](5.png)

---

## 5. Мониторинг ресурсов и удаление учебного контейнера
Проверил потребление оперативной памяти контейнером, размер скачанной модели на диске и общую сводку использования дискового пространства Docker.

Выполненные команды:
```bash
docker stats --no-stream
docker exec ollama du -sh /root/.ollama/models
docker system df
```

![Мониторинг ресурсов и объёма модели на диске](6.png)

Остановил и точечно удалил контейнер `ollama`, именованный том `ollama_data` и образ `alpine/ollama`, сохранив остальные проекты нетронутыми.

Выполненные команды:
```bash
docker stop ollama
docker rm ollama
docker volume ls
docker volume rm ollama_data
docker rmi alpine/ollama
docker ps -a
docker images
```

![Остановка и удаление контейнера, тома и образа Ollama](7.png)