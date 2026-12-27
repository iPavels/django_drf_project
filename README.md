# Django REST Framework Project

REST API для образовательной платформы на Django REST Framework.

## Возможности проекта

- Регистрация и авторизация пользователей через JWT.
- Управление профилем пользователя.
- Создание, просмотр и управление курсами.
- Создание и просмотр уроков.
- Подписка пользователей на курсы.
- Создание платежей через Stripe.
- Фоновые задачи с помощью Celery.
- Кэширование и брокер задач Redis.
- Документация API через Swagger и OpenAPI.
- PostgreSQL в качестве базы данных.
- Контейнеризация с Docker и Docker Compose.
- Автоматическое тестирование, проверка кода и деплой через GitHub Actions.

## Технологии

- Python 3.14
- Django
- Django REST Framework
- PostgreSQL 17
- Redis 8
- Celery
- Stripe
- Simple JWT
- drf-spectacular
- Gunicorn
- Nginx
- Docker
- Docker Compose
- Poetry
- Pytest / Django Test Framework
- Ruff
- GitHub Actions

## Структура проекта

- `config/` — настройки Django и конфигурация проекта.
- `users/` — пользователи, регистрация и авторизация.
- `materials/` — курсы, уроки и подписки.
- `payments/` — платежи.
- `nginx/` — конфигурация Nginx.
- `.github/workflows/` — CI/CD workflow.
- `Dockerfile` — сборка Docker-образа приложения.
- `docker-compose.yml` — конфигурация сервисов.
- `.env.template` — пример переменных окружения.

## Запуск проекта через Docker Compose

### 1. Клонирование репозитория

```bash
git clone https://github.com/iPavels/django_drf_project.git
cd django_drf_project
```

### 2. Настройка переменных окружения

Создайте `.env` на основе шаблона:

```bash
cp .env.template .env
```

Укажите необходимые значения в `.env`:

- `SECRET_KEY` — секретный ключ Django.
- `DEBUG` — режим отладки.
- `DB_NAME` — имя базы данных.
- `DB_USER` — пользователь PostgreSQL.
- `DB_PASSWORD` — пароль PostgreSQL.
- `DB_HOST` — адрес сервера базы данных.
- `DB_PORT` — порт PostgreSQL.
- `REDIS_URL` — адрес Redis.
- `STRIPE_SECRET_KEY` — секретный ключ Stripe.

Не публикуйте `.env` и не добавляйте его в Git.

### 3. Запуск контейнеров

```bash
docker compose up --build -d
```

Команда собирает образы и запускает сервисы в фоновом режиме.

### 4. Проверка контейнеров

```bash
docker compose ps
```

### 5. Просмотр логов

```bash
docker compose logs -f
```

Логи отдельного сервиса:

```bash
docker compose logs -f web
```

### 6. Выполнение миграций

При запуске контейнера `web` миграции выполняются автоматически. При необходимости их можно выполнить вручную:

```bash
docker compose exec web python manage.py migrate
```

### 7. Сбор статических файлов

При запуске контейнера `web` статические файлы собираются автоматически. Вручную:

```bash
docker compose exec web python manage.py collectstatic --noinput
```

### 8. Запуск тестов

```bash
docker compose exec web python manage.py test
```

### 9. Остановка контейнеров

```bash
docker compose down
```

Команда останавливает и удаляет контейнеры и сеть, но сохраняет данные в Docker volumes.

**Важно:** не используйте `docker compose down -v`, если не хотите удалить данные PostgreSQL и Redis.

## Документация API

После запуска проекта через Docker Compose:

- Swagger UI: http://localhost/api/docs/
- OpenAPI Schema: http://localhost/api/schema/

## Основные API endpoints

| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/api/users/register/` | Регистрация |
| GET | `/api/users/me/` | Получение профиля |
| PATCH | `/api/users/me/update/` | Обновление профиля |
| DELETE | `/api/users/me/delete/` | Удаление профиля |
| POST | `/api/token/` | Получение JWT-токенов |
| POST | `/api/token/refresh/` | Обновление access-токена |
| GET, POST | `/api/courses/` | Список и создание курсов |
| GET | `/api/courses/{id}/` | Получение курса |
| POST | `/api/courses/{course_id}/subscribe/` | Подписка на курс |
| GET, POST | `/api/lessons/` | Список и создание уроков |
| GET | `/api/lessons/{id}/` | Получение урока |
| GET | `/api/payments/` | Список платежей |
| POST | `/api/payments/create/` | Создание платежа |

Для защищённых endpoints требуется JWT-аутентификация.

## CI/CD — GitHub Actions

В проекте настроен workflow `.github/workflows/ci.yml`.

При push и создании Pull Request запускаются следующие этапы:

1. **Tests** — установка зависимостей, запуск PostgreSQL и Redis, выполнение Django-тестов.
2. **Lint** — проверка качества и стиля кода с помощью Ruff.
3. **Build** — сборка Docker-образа приложения.
4. **Deploy** — автоматическое обновление приложения на VPS.

Этапы выполняются последовательно. Если тесты или проверка Ruff завершаются ошибкой, последующие этапы не запускаются.

Автоматический деплой выполняется при push в ветку `feature/ci-cd-deployment`. Для Pull Request выполняются проверки, но деплой не запускается.

## Деплой на VPS

Для автоматического деплоя необходимы:

- VPS с Ubuntu.
- Установленные Docker Engine и Docker Compose.
- Git.
- SSH-доступ к серверу.
- Клонированный репозиторий проекта на сервере.
- Настроенный серверный файл `.env`.

В GitHub Repository Secrets необходимо добавить:

| Secret | Назначение |
|---|---|
| `SERVER_HOST` | IP-адрес или хост сервера |
| `SERVER_USER` | Пользователь SSH |
| `SERVER_SSH_KEY` | Приватный SSH-ключ для деплоя |
| `DEPLOY_PATH` | Путь к проекту на VPS |

Приватный SSH-ключ и значения секретов нельзя хранить в репозитории.

После успешного прохождения CI GitHub Actions подключается к VPS, получает изменения из GitHub, пересобирает и запускает контейнеры, затем перезапускает Nginx.

## Безопасность

- Секретные данные хранятся в `.env` и GitHub Secrets.
- `.env` исключён из Git через `.gitignore`.
- Для проекта предусмотрен `.env.template` без реальных секретов.
- PostgreSQL и Redis не публикуются напрямую во внешний интернет.
- Публичный HTTP-трафик приложения проходит через Nginx.

## Автор

GitHub: https://github.com/iPavels