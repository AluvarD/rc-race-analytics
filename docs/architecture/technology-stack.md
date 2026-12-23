# Технологический стек RC Race Analytics

Документ фиксирует принятый технологический стек приложений и инфраструктуры.

Смежные документы:

- [overview.md](overview.md) — общая картина системы.
- [components.md](components.md) — ответственность компонентов.
- [security.md](security.md) — аутентификация и безопасность.
- [deployment.md](deployment.md) — инфраструктура и развёртывание.
- [backend-guidelines.md](../development/backend-guidelines.md) — соглашения backend.
- [frontend-guidelines.md](../development/frontend-guidelines.md) — соглашения frontend.

## 1. Backend: race-core

Статус: **принято**.

| Компонент | Технология |
|---|---|
| Язык | Java 25 LTS |
| Фреймворк | Spring Boot 4 |
| Web | Spring MVC |
| Сборка | Maven |
| Модульность | Spring Modulith |
| СУБД | PostgreSQL |
| ORM | Hibernate |
| Persistence API | Jakarta Persistence |
| Data Access | Spring Data JPA |
| Сложные запросы | Native SQL, JdbcClient (по необходимости) |
| Миграции | Liquibase |
| Master changelog | YAML |
| Миграции схемы | Liquibase formatted SQL |
| Hibernate DDL | validate |
| API | REST |
| Проектирование API | Code-first OpenAPI |
| Документирование API | springdoc-openapi |
| Интерактивная документация | Swagger UI |
| Маппинг | MapStruct |
| Безопасность | Spring Security |
| Валидация | Jakarta Bean Validation |
| Обработка ошибок | RFC 9457 Problem Details |
| Логирование | SLF4J + Logback |
| Unit-тестирование | JUnit, Mockito, AssertJ |
| Тестирование контроллеров | MockMvc |
| Интеграционное тестирование | Testcontainers + PostgreSQL |
| Архитектурные тесты | Spring Modulith |
| Покрытие кода | JaCoCo |

Примечания:

- Lombok не используется.
- Конкретные версии зависимостей, кроме согласованных основных версий Java (25 LTS) и Spring Boot (4), определяются при инициализации приложения после проверки совместимости — **открытый вопрос**.
- Внутренняя организация кода — Package by Feature (см. [ADR-003](decisions/ADR-003-modular-monolith.md)); соглашения по коду — [backend-guidelines.md](../development/backend-guidelines.md).

## 2. Frontend: race-web

Статус: **принято**.

| Компонент | Технология |
|---|---|
| Язык | TypeScript |
| UI | React |
| Сборка | Vite |
| UI-библиотека | Material UI |
| Пакетный менеджер | npm |
| Маршрутизация | React Router |
| Серверное состояние | TanStack Query |
| Формы | React Hook Form |
| Валидация | Zod |
| API-клиент | Генерация из OpenAPI |
| Unit-тестирование | Vitest |
| Тестирование компонентов | React Testing Library |
| E2E-тестирование | Playwright |
| Линтер | ESLint |
| Форматирование | Prettier |

Примечания:

- Библиотеки подключаются постепенно, по мере возникновения соответствующих задач.
- Redux не используется без обоснованной необходимости; локальное состояние первоначально управляется средствами React.
- Node.js используется для разработки и сборки; отдельный Node.js сервер в production не требуется.
- Детальная структура каталогов определяется при инициализации приложения.

## 3. Инфраструктура и CI/CD

Статус: **принято** (состав инструментов); конкретная настройка выполняется при инициализации (этап V0).

- Docker и Docker Compose — контейнеризация и локальная инфраструктура.
- Nginx — раздача статических файлов SPA и reverse proxy для `/api/*`.
- GitHub Actions — CI: сборка, тестирование и архитектурные проверки.
- GitHub Container Registry — публикация контейнерных образов (в дальнейшем).
- Spring Boot Actuator, Micrometer, SLF4J + Logback — наблюдательность и логирование.

Детали режимов локальной работы и развёртывания — [deployment.md](deployment.md).

## 4. Потенциальное развитие (не входит в стартовый стек)

Статус: **потенциальное развитие**, решения не приняты.

- Prometheus, Grafana, Kubernetes, Kafka, Redis — подключаются при появлении соответствующих требований.
- LLM-аналитика — отдельное будущее направление: локальный LLM worker может использовать Ollama на домашнем ПК; его недоступность не должна влиять на основную функциональность приложения.
