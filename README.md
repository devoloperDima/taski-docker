# Taski в Docker

Учебный проект: Django + Gunicorn, React, PostgreSQL и Nginx.

## Локальный запуск

1. Скопировать `.env.example` в `.env` и задать свой `POSTGRES_PASSWORD`.
2. Выполнить `docker compose up -d --build`.
3. Выполнить миграции: `docker compose exec backend python manage.py migrate`.
4. Собрать статику: `docker compose exec backend python manage.py collectstatic --noinput`.
5. Скопировать её в общий том:
   `docker compose exec backend sh -c 'mkdir -p /backend_static/static && cp -r /app/collected_static/. /backend_static/static/'`.

Приложение: http://127.0.0.1:8000/; API: `/api/tasks/`; админка: `/admin/`.
Суперпользователь создаётся командой `docker compose exec backend python manage.py createsuperuser`.

`frontend` завершает работу с кодом 0 после копирования сборки — это ожидаемо.
Внешний порт есть у Nginx; бэкенд и БД доступны внутри сети Compose.
БД хранится в `pg_data`, статика — в `static`. Команда `docker compose down`
сохраняет тома, а `docker compose down -v` удаляет данные.

## Выполненные проверки

- Запущены hello-world и Nginx, проверен HTTP-ответ на порту 8080.
- Проверено сохранение файла после остановки и запуска контейнера.
- Собраны отдельные образы бэкенда и фронтенда.
- В контейнере выполнены миграции, проверены создание и чтение задачи через API.
- Проверено сохранение задачи в SQLite volume после удаления и пересоздания контейнера.
- Django подключён к PostgreSQL через Docker network, создано 11 таблиц миграций.
- Полный стек Compose запущен: Nginx и Gunicorn работают, PostgreSQL healthy,
  frontend завершился с кодом 0 после копирования статики.
- Главная страница и CSS админки возвращают HTTP 200; `nginx -t` проходит.
- Задача создана через интерфейс браузера; после `docker compose down` и
  повторного `up -d` обе задачи сохранились в PostgreSQL.

Публикация образов требует аккаунта Docker Hub. Развёртывание на удалённом
сервере требует данных подключения к нему.

## CI/CD (учебная тема «Автоматизация. Деплой на сервер»)

Workflow `.github/workflows/main.yml` запускается при push в `main` и
`codex/cicd-course`, при pull request в `main` и вручную через Actions.
Он проверяет Python с Ruff 0.8.0, выполняет два API-теста Django с PostgreSQL
13.10 и тест React. После успешных проверок собирает образы `taski_backend`,
`taski_frontend`, `taski_gateway`.

Для публикации добавьте в **Settings → Secrets and variables → Actions**:

- `DOCKER_USERNAME` — имя аккаунта Docker Hub;
- `DOCKER_PASSWORD` — токен Docker Hub с правом записи в эти репозитории.

Образы публикуются с тегами `latest` и SHA коммита. Без этих секретов workflow
проверяет сборку и явно сообщает, что публикация не выполнена. Для pull request
выполняются только тесты. После добавления секретов перезапустите workflow.

Уведомления в личный Telegram включаются отдельно: добавьте секреты
`TELEGRAM_TO` (ID чата) и `TELEGRAM_TOKEN` (токен своего бота), начните диалог
с ботом и установите repository variable `ENABLE_TELEGRAM_NOTIFICATIONS=true`.
Это включает отправку сообщения после успешной публикации всех трёх образов.
По умолчанию отправка выключена.

Текущая версия учебной темы не требует удалённого сервера: практика
заканчивается публикацией образов. `docker-compose.yml` запускает локальный
стек; удалённое развёртывание в workflow не настроено.
