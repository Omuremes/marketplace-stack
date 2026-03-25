# Marketplace Prototype

Это полноценный прототип маркетплейса, разработанный с использованием стека FastAPI (Backend), Vue 3 (Frontend), PostgreSQL и MinIO.

## Архитектура
Проект разделен на три части:
- `marketplace-backend`: API на Python (FastAPI).
- `marketplace-frontend`: SPA на Vue 3 + Vite.
- `marketplace-stack`: Конфигурация Docker Compose для запуска инфраструктуры.

## Быстрый запуск "с нуля"

### Требования
- Docker и Docker Compose
- Node.js 20+ (для локальной разработки фронтенда)
- Python 3.11+ (для локальной разработки бэкенда)

### Запуск через Docker (Рекомендуется)
1. Перейдите в папку стека:
   ```bash
   cd marketplace-stack
   ```
2. Подготовьте переменные окружения:
   ```bash
   cp .env.example .env
   ```
3. Запустите проект:
   ```bash
   docker compose up -d --build
   ```
4. После запуска:
   - **Frontend**: http://localhost:5173
   - **Backend API**: http://localhost:8000/docs (Swagger)
   - **MinIO Console**: http://localhost:9001 (логин/пароль: `minioadmin`/`minioadmin`)

### Инициализация базы данных
Миграции применяются автоматически при старте контейнера, но вы можете запустить их вручную:
```bash
docker compose exec backend alembic upgrade head
```

## Функциональные возможности
- **Каталог продукции**: Поиск, фильтрация, пагинация.
- **Админ-панель**: Полное управление товарами и предложениями.
- **S3 Интеграция**: Загрузка изображений с автоматической генерацией миниатюр (thumbnail) и использованием Presigned URLs для безопасности.
- **Аудит**: Логирование действий администратора (кто и что изменил).
- **CI/CD**: Готовые GitHub Actions для линтинга и тестирования.

## Разработка
Подробные инструкции по разработке находятся в соответствующих папках:
- [Backend README](../marketplace-backend/README.md)
- [Frontend README](../marketplace-frontend/README.md)
