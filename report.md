# Отчет по ДЗ 5

Я нарешал на **8**

Все шаги выполнены на моем ноутбуке (Ubuntu 24.04), а не на учебной ВМ: ВМ из ДЗ № 4 удалена, а в условии для уровня 8 разрешен локальный ПК/ноутбук. Поэтому `127.0.0.1` в командах из раздела 8 означает мой ноутбук, на котором в Docker запущен контейнер.

## 4. Готовый инструмент на localhost

Сервер запущен командой `.venv/bin/python server.py --host 127.0.0.1 --port 8000` (Python 3.14.11, зависимости из `requirements.txt`).

- `initialize`: моя команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:51:51 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул версию протокола `2025-11-25`, ее я передаю в заголовке `MCP-Protocol-Version` в следующих запросах.

- `notifications/initialized`: моя команда и HTTP-статус

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:52:46 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Статус 202, тело пустое. В запросе нет `id`, потому что это уведомление.

- `tools/list`: моя команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:54:22 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

В ответе `tools/list` у инструмента `ping` в `inputSchema` указано `"properties":{}` и нет списка `required`. Значит, у `ping` нет ни обязательных, ни необязательных аргументов, поэтому в `tools/call` я передал пустой объект `"arguments":{}`. Имя инструмента для поля `name` взял из поля `name` того же ответа.

## 6. Поиск аудитории на localhost

Код в `starter/tools.py`:

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

Регистрация в `starter/server.py` (изменения из `git diff`):

```diff
-from tools import ping
+from tools import lookup_club_room, ping
 ...
     mcp.tool()(ping)
-    # TODO: Импортируйте функцию поиска из tools.py и зарегистрируйте её здесь
+    mcp.tool()(lookup_club_room)
```

- Вывод тестов (`.venv/bin/python -m unittest discover -s tests -v`):

```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска (`tools/list`, та же команда, что и выше):

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:05:07 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Теперь в списке два инструмента: `ping` и `lookup_club_room` с обязательным строковым аргументом `club_id`.

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:05:07 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:05:07 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Для `orbit` получено `Б-204`, для `ORBIT` получено `Клуб не найден` (поиск чувствителен к регистру), в обоих случаях `"isError":false`.

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

`starter/Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Внутри контейнера сервер слушает `0.0.0.0:8000`, а порт опубликован только на `127.0.0.1` хоста.

Сборка (из каталога `starter`):

```bash
docker build -t club-mcp .
```

Последние строки вывода сборки:

```
[+] Building 35.5s (10/10) FINISHED                              docker:default
 => [2/5] WORKDIR /app                                                     0.2s
 => [3/5] COPY requirements.txt .                                          0.1s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt              19.7s
 => [5/5] COPY server.py tools.py schedule.json ./                         0.1s
 => exporting to image                                                     0.5s
 => => exporting layers                                                    0.5s
 => => naming to docker.io/library/club-mcp                                0.0s
```

Запуск:

```bash
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

```
21a1e35ca529cbd4402b00fa3c41c49cdc272dcdec7d362059e852d47a737eb9
```

- Вывод одного сеанса: `docker ps`, список инструментов и вызов поиска с результатом:

(Запущено на ноутбуке, см. примечание в начале отчета. Команды `curl` те же, что в разделах 4 и 6.)

```
--- docker ps ---
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
21a1e35ca529   club-mcp   "python server.py --…"   54 seconds ago   Up 53 seconds   127.0.0.1:8000->8000/tcp   club-mcp

--- initialize ---
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:14:28 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
--- notifications/initialized ---
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 17:14:28 GMT
server: uvicorn
content-type: application/json
content-length: 0

--- tools/list ---
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:14:28 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
--- lookup_club_room orbit ---
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:14:28 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

В `docker ps` контейнер `club-mcp` в статусе `Up`, порт привязан только к `127.0.0.1`. В списке инструментов оба инструмента, поиск для `orbit` вернул `Б-204`.

## 10. Вопрос ассистенту

Не выполнялось (работа сдается на 8).
