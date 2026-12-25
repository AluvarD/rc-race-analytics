# RC Race Analytics

**RC Race Analytics** — веб-приложение для пилотов радиоуправляемых автомобилей. Первоначальная предметная область — туринг масштаба 1/28. Архитектура приложения допускает расширение на другие масштабы без перестройки предметной модели.

Проект является pet-проектом с образовательными и практическими целями: развитие навыков Java backend, системного дизайна, frontend-разработки и инфраструктуры.

## Ключевые компоненты

| Компонент | Назначение |
|---|---|
| `race-web` | SPA-приложение на TypeScript + React (сборка — Vite) |
| `race-core` | Java 25 LTS + Spring Boot 4, модульный монолит; бизнес-логика и проверка прав доступа |
| PostgreSQL | Хранение бизнес-данных |
| Nginx | Reverse proxy и раздача статических файлов frontend |
| Docker Compose | Локальная инфраструктура и первоначальное production-развёртывание |

Взаимодействие frontend и backend — через REST API; контракт описывается через OpenAPI (code-first, см. [ADR-004](docs/architecture/decisions/ADR-004-code-first-api.md)). Отдельный BFF не предусмотрен. Проект размещён в одном GitHub-репозитории `rc-race-analytics` (monorepo); приложения `race-core` и `race-web` имеют независимые зависимости, процессы сборки, тестирования и Docker-образы.

## Структура репозитория

Предварительная структура (каталоги `race-core` и `.github` созданы; остальные каталоги будут созданы по мере развития проекта):

```text
rc-race-analytics/
├── race-core/        # Java backend
├── race-web/         # TypeScript frontend (SPA)
├── infrastructure/   # конфигурация инфраструктуры
├── docs/             # документация
├── .github/          # конфигурация GitHub (backend CI workflow)
├── compose.yaml      # Docker Compose
├── AGENTS.md         # правила работы AI-агентов
└── README.md
```

## Документация

### Архитектура

- [Обзор архитектуры](docs/architecture/overview.md) — общая картина системы, границы, диаграммы контекста и High-Level.
- [Компоненты](docs/architecture/components.md) — ответственность компонентов, их взаимодействие и функциональные области.
- [Технологический стек](docs/architecture/technology-stack.md) — принятый стек приложений и инфраструктуры.
- [Безопасность](docs/architecture/security.md) — аутентификация, авторизация, защита и диаграммы потоков токенов.
- [Развёртывание](docs/architecture/deployment.md) — режимы локальной работы, CI/CD и схемы production-развёртывания.
- [ADR-001: SPA + Core API без BFF](docs/architecture/decisions/ADR-001-spa-core-api.md) — принятое архитектурное решение.
- [ADR-002: Monorepo](docs/architecture/decisions/ADR-002-monorepo.md) — принятое решение о размещении проекта в одном репозитории.
- [ADR-003: Модульный монолит](docs/architecture/decisions/ADR-003-modular-monolith.md) — организация `race-core`: Package by Feature и публичные контракты модулей.
- [ADR-004: Code-first OpenAPI](docs/architecture/decisions/ADR-004-code-first-api.md) — способ ведения REST-контракта.
- [ADR-005: Аутентификация](docs/architecture/decisions/ADR-005-authentication.md) — собственная аутентификация на Spring Security.

### Требования

- [Видение продукта](docs/requirements/vision.md) — концепция, цели и границы продукта.
- [MVP](docs/requirements/mvp.md) — состав MVP и критерий готовности.
- [Бэклог](docs/requirements/backlog.md) — дорожная карта (V0–V5) и перечень функциональности.

### Разработка

- [Соглашения backend](docs/development/backend-guidelines.md) — код и работа с БД в `race-core`.
- [Соглашения frontend](docs/development/frontend-guidelines.md) — организация кода и состояние в `race-web`.
- [Git workflow](docs/development/git-workflow.md) — ветки, коммиты, Pull Request и версионирование.
- [AI-assisted development](docs/development/ai-assisted-development.md) — распределение ответственности и правила работы агентов.
- [AGENTS.md](AGENTS.md) — общие правила работы AI-агентов в репозитории.

## Правила ведения документации

- Принятые решения, предварительные предложения, будущие улучшения и открытые вопросы помечаются явно в каждом документе.
- Основные версии зафиксированы: Java 25 LTS и Spring Boot 4; конкретные версии остальных зависимостей и PostgreSQL определяются при инициализации приложений (см. [technology-stack.md](docs/architecture/technology-stack.md)).
- Детальная схема БД, конкретные REST endpoints и программный код в эту документацию не входят.
- Новые обязательные инфраструктурные компоненты не добавляются без обоснования; Redis, Kafka, Kubernetes и прочие компоненты рассматриваются как потенциальное развитие, а не как стартовая архитектура.

## Статус проекта

Проект находится на стадии инициализации приложений (этап V0): архитектурные решения и технологический стек зафиксированы в документации, backend-приложение `race-core` инициализировано.

- Backend-приложение `race-core` инициализировано: Java 25, Spring Boot 4.2.1, Maven Wrapper, Spring MVC и Spring Boot Actuator.
- Сборка и базовый тест Spring-контекста успешно выполнены; endpoint `/actuator/health` возвращает статус `UP`.
- Backend CI реализован через GitHub Actions (workflow `.github/workflows/backend-ci.yml`, см. ниже); первый запуск в GitHub Actions ещё не выполнялся, работоспособность workflow не подтверждена.
- Frontend (`race-web`), база данных, бизнес-модули, Docker, frontend CI, публикация контейнерных образов и CD пока не реализованы.

### Backend CI

Backend CI реализован через GitHub Actions. Источник истины для конфигурации — сам workflow [`.github/workflows/backend-ci.yml`](.github/workflows/backend-ci.yml); ниже приведены только ключевые сведения.

- **Автоматический запуск**: push в `main` и Pull Request в `main` с фильтрацией по путям — workflow запускается только при изменениях в `race-core/**` или в файле самого workflow. Изменения других частей monorepo (например, `race-web` или документации) backend-сборку не запускают: backend CI независим от frontend-приложения.
- **Ручной запуск**: через `workflow_dispatch`.
- **Окружение сборки**: Linux-раннер (`ubuntu-latest`), JDK 25 (Temurin, `actions/setup-java`), Maven Wrapper из каталога `race-core`; включено кеширование Maven-зависимостей (`cache: maven`, `cache-dependency-path: race-core/pom.xml`).
- **Фактическая команда сборки**: `./mvnw --batch-mode --no-transfer-progress clean verify` (выполняется в рабочем каталоге `race-core`).
- **Безопасность и параллельность**: минимальные права `contents: read`; concurrency-группа с отменой устаревших запусков (`cancel-in-progress: true`).

Статус: workflow реализован, но в GitHub Actions ещё не запускался — утверждать, что CI успешно прошёл проверку, нельзя.

### Сборка и запуск `race-core`

Команды выполняются из директории `race-core` (необходима Java 25):

- `./mvnw clean verify` — сборка и тестирование.
- `./mvnw spring-boot:run` — запуск приложения.

Правила работы с `race-core` — в [race-core/AGENTS.md](race-core/AGENTS.md).
