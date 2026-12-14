# Blog REST API (Контрольная работа DRF)

REST API для простого блога с публикацией постов, комментариями, токен-аутентификацией, правами доступа и автоматической документацией Swagger/ReDoc.

# Как запустить проект

1. **Клонируйте репозиторий:**
   ```bash
   git clone <ссылка-на-ваш-репозиторий>
   cd blog_api_exam
   ```

2. **Создайте и активируйте виртуальное окружение:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # для Linux/macOS
   # venv\Scripts\activate   # для Windows
   ```

3. **Установите зависимости:**
   ```bash
   pip install django djangorestframework drf-spectacular
   ```

4. **Примените миграции и создайте суперпользователя:**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

5. **Запустите сервер разработки:**
   ```bash
   python manage.py runserver
   ```

# Основные эндпоинты

- **Swagger UI (документация):** `/api/schema/swagger-ui/`
- **ReDoc (документация):** `/api/schema/redoc/`
- **Админ-панель:** `/admin/`
- **Регистрация пользователя:** `POST /api/v1/auth/register/` (`username`, `password`)
- **Получение токена:** `POST /api/v1/auth/login/` (`username`, `password`)
- **Список и создание постов:** `GET, POST /api/v1/posts/`
- **Детали, изменение и удаление поста:** `GET, PUT, DELETE /api/v1/posts/{id}/`
- **Список и добавление комментариев:** `GET, POST /api/v1/posts/{id}/comments/`
- **Изменение и удаление комментария:** `GET, PUT, DELETE /api/v1/comments/{id}/`

