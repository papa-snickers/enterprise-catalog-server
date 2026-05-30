# Enterprise Catalog — Server

Бэкенд для приложения «Каталог предприятий». REST API на Ktor с JWT-авторизацией и поддержкой PostgreSQL / SQLite.

---

## Стек технологий

| Компонент | Технология |
|-----------|-----------|
| Фреймворк | Ktor 3.0.3 (Netty) |
| ORM | Exposed 0.55.0 |
| База данных | SQLite (локально) / PostgreSQL (Docker) |
| Аутентификация | JWT HMAC256 + BCrypt |
| Контейнеризация | Docker + Docker Compose |

---

## Структура проекта

```
enterprise_catalog_server/
├── Dockerfile
├── docker-compose.yml
├── build.gradle.kts
└── src/main/kotlin/com/example/server/
    ├── Application.kt
    ├── DatabaseFactory.kt
    ├── models/
    │   ├── Tables.kt        # Exposed-таблицы (Users, Enterprises, Favorites)
    │   └── Dtos.kt          # DTO-модели запросов и ответов
    ├── plugins/
    │   ├── Authentication.kt
    │   ├── Cors.kt
    │   ├── Serialization.kt
    │   └── StatusPages.kt
    └── routes/
        ├── AuthRoutes.kt
        ├── EnterpriseRoutes.kt
        └── FavoriteRoutes.kt
```

---

## Запуск

### С Docker (PostgreSQL + сервер)

```bash
./gradlew shadowJar
docker compose up --build
```

Сервер будет доступен на `http://localhost:8080`.

При первом запуске автоматически создаются таблицы и загружаются тестовые данные (2 пользователя, 12 предприятий).

### Локально (SQLite, без Docker)

```bash
./gradlew run
```

---

## Переменные окружения

| Переменная | Описание |
|-----------|----------|
| `DB_URL` | JDBC-строка подключения (если не задана — используется SQLite) |
| `DB_USER` | Пользователь БД |
| `DB_PASSWORD` | Пароль БД |

---

## База данных

### Таблица `users`

| Поле | Тип | Описание |
|------|-----|----------|
| id | VARCHAR(36) | UUID пользователя |
| name | VARCHAR(255) | Полное имя |
| login | VARCHAR(100) | Логин (уникальный) |
| email | VARCHAR(255) | Email (уникальный) |
| password_hash | VARCHAR(255) | BCrypt-хеш пароля |
| role | VARCHAR(20) | Роль: USER или ADMIN |

### Таблица `enterprises`

| Поле | Тип | Описание |
|------|-----|----------|
| id | VARCHAR(36) | UUID предприятия |
| name | VARCHAR(255) | Наименование |
| specialization | VARCHAR(100) | Категория |
| description | TEXT | Описание деятельности |
| address | VARCHAR(500) | Адрес |
| phone | VARCHAR(50) | Телефон |
| email | VARCHAR(255) | Email |
| website | VARCHAR(255) | Сайт |
| created_at | VARCHAR(50) | Дата создания |

### Таблица `favorites`

| Поле | Тип | Описание |
|------|-----|----------|
| id | VARCHAR(36) | UUID записи |
| user_id | VARCHAR(36) | FK → users.id |
| enterprise_id | VARCHAR(36) | FK → enterprises.id |

---

## API

| Метод | Эндпоинт | Авторизация | Описание |
|-------|----------|-------------|----------|
| POST | `/auth/register` | — | Регистрация |
| POST | `/auth/login` | — | Вход |
| GET | `/enterprises` | — | Список (`?query=`, `?category=`) |
| GET | `/enterprises/{id}` | — | Детали предприятия |
| POST | `/enterprises` | ADMIN | Создать предприятие |
| PUT | `/enterprises/{id}` | ADMIN | Обновить предприятие |
| DELETE | `/enterprises/{id}` | ADMIN | Удалить предприятие |
| GET | `/categories` | — | Список специализаций |
| GET | `/favorites` | USER/ADMIN | Список избранных предприятий |
| POST | `/enterprises/{id}/favorite` | USER/ADMIN | Добавить в избранное |
| DELETE | `/enterprises/{id}/favorite` | USER/ADMIN | Убрать из избранного |

---

## Тестовые аккаунты

| Логин | Пароль | Роль |
|-------|--------|------|
| `admin` | `admin123` | ADMIN |
| `user` | `user123` | USER |
