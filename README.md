# Домашнее задание 05: Оптимизация производительности через кеширование и rate limiting

Выполнил: Губенков Илья, 105 гр.

## Описание проекта

Проект реализует REST API библиотечной системы по варианту 15.

Основные сущности:

- пользователь;
- книга;
- выдача книги.

В рамках предыдущих лабораторных работ в проект уже были добавлены:

- REST API сервис на C++ userver;
- PostgreSQL для хранения основной реляционной модели;
- MongoDB для документной модели;
- Dockerfile и docker-compose.yaml для запуска проекта.

В рамках пятой лабораторной работы добавлены:

- кеширование часто вызываемых GET endpoint-ов;
- инвалидация кеша при изменении данных;
- rate limiting для endpoint-а поиска книг;
- документация по производительности в файле performance_design.md.

## Реализованные оптимизации

### Кеширование

Кеширование реализовано для следующих endpoint-ов:

- GET /users?login=...
- GET /users?name_mask=...
- GET /books?title=...
- GET /books?author=...

Используется стратегия Cache-Aside / Lazy Loading.

Логика работы:

1. Клиент отправляет GET-запрос.
2. Сервис сначала проверяет наличие готового ответа в кеше.
3. Если ответ найден и TTL не истёк, сервис возвращает ответ из кеша.
4. Если ответа нет, сервис обращается к PostgreSQL.
5. Полученный ответ сохраняется в кеш.
6. Клиент получает ответ.

В ответ добавляется заголовок:

- X-Cache: MISS — данные получены из БД;
- X-Cache: HIT — данные получены из кеша.

Файл реализации:

- src/performance/simple_performance.hpp

### TTL кеша

Для пользователей используется TTL 60 секунд.

Для книг используется TTL 120 секунд.

### Инвалидация кеша

Инвалидация выполняется при изменении данных:

- после POST /users очищается кеш пользователей;
- после POST /books очищается кеш книг;
- после POST /loans очищается кеш книг;
- после PATCH /loans/{loan_id}/return очищается кеш книг.

Это нужно, чтобы после создания пользователя, добавления книги, выдачи или возврата книги клиент не получал устаревшие данные из кеша.

## Rate limiting

Rate limiting реализован для endpoint-а:

- GET /books

Выбран алгоритм:

- Fixed Window Counter

Лимит:

- 100 запросов в минуту.

При превышении лимита сервис возвращает:

- HTTP 429 Too Many Requests

Также возвращаются заголовки:

- X-RateLimit-Limit
- X-RateLimit-Remaining
- X-RateLimit-Reset
- Retry-After

Файл реализации:

- src/performance/simple_performance.hpp

## Структура проекта

Основные файлы пятой лабораторной работы:

- performance_design.md — описание стратегии кеширования и rate limiting;
- src/performance/simple_performance.hpp — реализация кеша и rate limiter;
- src/handlers/users_get.cpp — кеширование поиска пользователей;
- src/handlers/books_get.cpp — кеширование поиска книг и rate limiting;
- src/handlers/users_create.cpp — инвалидация кеша пользователей;
- src/handlers/books_create.cpp — инвалидация кеша книг;
- src/handlers/loans_create.cpp — инвалидация кеша книг после выдачи;
- src/handlers/loans_return.cpp — инвалидация кеша книг после возврата;
- Dockerfile — сборка приложения;
- docker-compose.yaml — запуск приложения, PostgreSQL и MongoDB.

## Запуск проекта

Склонировать репозиторий:

    git clone https://github.com/sTredwod/Mai_arch_lab5.git
    cd Mai_arch_lab5

Запустить проект:

    docker compose up --build -d

Проверить контейнеры:

    docker compose ps

Остановить проект:

    docker compose down -v

## Проверка кеширования для книг

Первый запрос должен вернуть X-Cache: MISS:

    curl -s -D - -o /tmp/books_1.json "http://localhost:8080/books?title=%D0%B0" | grep -Ei "HTTP/|X-Cache|X-RateLimit"
    cat /tmp/books_1.json

Повторный такой же запрос должен вернуть X-Cache: HIT:

    curl -s -D - -o /tmp/books_2.json "http://localhost:8080/books?title=%D0%B0" | grep -Ei "HTTP/|X-Cache|X-RateLimit"
    cat /tmp/books_2.json

Ожидаемый результат:

    X-Cache: MISS
    X-Cache: HIT

Также для endpoint-а GET /books должны возвращаться заголовки rate limiting:

    X-RateLimit-Limit
    X-RateLimit-Remaining
    X-RateLimit-Reset

## Проверка кеширования для пользователей

Первый запрос должен вернуть X-Cache: MISS:

    curl -s -D - -o /tmp/users_1.json "http://localhost:8080/users?name_mask=%D0%B0" | grep -Ei "HTTP/|X-Cache"
    cat /tmp/users_1.json

Повторный такой же запрос должен вернуть X-Cache: HIT:

    curl -s -D - -o /tmp/users_2.json "http://localhost:8080/users?name_mask=%D0%B0" | grep -Ei "HTTP/|X-Cache"
    cat /tmp/users_2.json

Ожидаемый результат:

    X-Cache: MISS
    X-Cache: HIT

## Проверка rate limiting

Для endpoint-а GET /books установлен лимит 100 запросов в минуту.

Проверка:

    for i in $(seq 1 105); do curl -s -o /dev/null -w "$i -> %{http_code}\n" "http://localhost:8080/books?title=rate_test"; done

В начале должны возвращаться ответы 200, а после превышения лимита — 429.

Пример ожидаемого результата:

    1 -> 200
    2 -> 200
    ...
    100 -> 200
    101 -> 429
    102 -> 429

После превышения лимита можно отдельно посмотреть заголовки ответа:

    curl -i "http://localhost:8080/books?title=rate_test"

Ожидаемые заголовки:

    HTTP/1.1 429 Too Many Requests
    X-RateLimit-Limit: 100
    X-RateLimit-Remaining: 0
    X-RateLimit-Reset: ...
    Retry-After: 60

Если при проверке сразу возвращается 429, значит лимит уже был израсходован в текущем минутном окне. Нужно подождать около минуты и повторить запрос.

## Документация по производительности

Подробное описание стратегии кеширования, rate limiting, hot paths, TTL, инвалидации кеша и метрик мониторинга находится в файле:

- performance_design.md
