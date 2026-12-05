# Привет! Я Python Backend-разработчик 👋

![Анимированная плата](assets/board.svg)

Специализируюсь на проектировании отказоустойчивых веб-сервисов, REST API и событийно-ориентированных систем на **FastAPI** и **Django / DRF**.

### 🛠 Основной стек
* **Backend:** Python 3.12+, FastAPI, Django, Django REST Framework, SQLAlchemy 2.0 (async), Alembic, Pydantic v2
* **Базы данных и брокеры:** PostgreSQL (оптимизация запросов, блокировки, индексы), RabbitMQ (`aio-pika`)
* **Инфраструктура и качество кода:** Docker, Docker Compose, Nginx, GitHub Actions (CI), Ruff, uv, Pytest

---

### 🚀 Ключевые проекты

1. **[CFA-kit](https://github.com/GGeo-oeGG/CFA-kit) — Event-driven E-commerce система (9 контейнеров)**
   * **Стек:** FastAPI, SQLAlchemy 2.0 (async), PostgreSQL 17, RabbitMQ 4, Next.js, Streamlit, Nginx, Docker Compose.
   * **Архитектура:** реализован паттерн **Transactional Outbox** (без двойной записи), резервирование товаров через `SELECT ... FOR UPDATE SKIP LOCKED`, идемпотентный консьюмер (`at-least-once` доставка с дедупликацией), изоляция БД аналитики и возможность полного пересчёта витрин из лога событий.

2. **[Dia_Med](https://github.com/GGeo-oeGG/Dia_Med) — Офлайн-система для медицинского диагностического центра**
   * **Стек:** FastAPI, SQLAlchemy 2.0, PostgreSQL 16, React + TypeScript + Vite, Nginx, Docker Compose, локальная ML-модель (RuBERT).
   * **Архитектура:** работа в изолированной сети без интернета, ролевая модель доступа с подтверждением паролем для чужих карт, аудит действий, фоновые воркеры для бэкапов и автоочистки данных (retention), модуль подсказки диагнозов по симптомам.

3. **[RETAIL_CHAIN](https://github.com/GGeo-oeGG/RETAIL_CHAIN) — API управления торговой сети**
   * **Стек:** Django 5, DRF, PostgreSQL, SimpleJWT, drf-spectacular, GitHub Actions.
   * **Архитектура:** древовидная иерархия звеньев сети с проверкой на циклы, механизм **Soft Delete** с частичными уникальными индексами и восстановлением записей, кастомная авторизация по email, покрытие тестами и CI-пайплайн.

4. **[GRO_Store](https://github.com/GGeo-oeGG/GRO_Store) & [Frontend](https://github.com/GGeo-oeGG/gro-store-frontend) — Интернет-магазин (Fullstack)**
   * **Стек:** Django, DRF, PostgreSQL, SimpleJWT, Pillow / ImageKit | React 19, Zustand, Tailwind CSS.
   * **Архитектура:** каталог с ресайзом изображений, корзина с агрегацией на уровне БД, оптимизация N+1 запросов и авторефреш JWT-токенов на клиенте.



