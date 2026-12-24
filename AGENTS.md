# AGENTS.md — правила работы AI-агентов в проекте RC Race Analytics

Краткие правила для AI-агентов, работающих с репозиторием `rc-race-analytics`. Этот файл не дублирует архитектурную документацию — подробности по ссылкам ниже.

## Обязательный порядок работы

1. Перед началом работы прочитать этот файл и документацию, относящуюся к задаче (карта — ниже).
2. Проверить текущий рабочий каталог и ветку Git.
3. Сохранять ранее согласованные архитектурные и продуктовые решения; их изменение требует согласования с владельцем проекта.

## Основные правила

- Язык документации — русский; технические идентификаторы и устоявшиеся термины остаются на английском.
- Решения, предложения, будущие улучшения и открытые вопросы помечаются явно: **Принято** / **предложение** / **открытые вопросы** / **потенциальное развитие**.
- Владелец проекта принимает бизнес- и архитектурные решения (см. [ai-assisted-development.md](docs/development/ai-assisted-development.md)).
- Архитектурные изменения требуют согласования; новые зависимости требуют обоснования.
- Агент не изменяет backend-контракт исключительно ради удобства frontend без согласования.
- Сгенерированный код подлежит ревью и тестированию.
- Агент не выполняет `git commit`, `git push`, merge или создание Pull Request без явного разрешения владельца проекта.
- Документация актуализируется вместе с архитектурными изменениями.
- Агент работает строго в рамках поставленной задачи; изменения вне рамок задачи требуют отдельного согласования.

## Карта документации

### Архитектура

- [docs/architecture/overview.md](docs/architecture/overview.md) — общая картина системы, границы, диаграммы контекста и High-Level.
- [docs/architecture/components.md](docs/architecture/components.md) — ответственность компонентов и их взаимодействие.
- [docs/architecture/technology-stack.md](docs/architecture/technology-stack.md) — принятый технологический стек приложений и инфраструктуры.
- [docs/architecture/security.md](docs/architecture/security.md) — аутентификация, авторизация, защита и диаграммы потоков токенов.
- [docs/architecture/deployment.md](docs/architecture/deployment.md) — режимы локальной работы, CI/CD и развёртывание.
- ADR-001 — ADR-005: [docs/architecture/decisions/](docs/architecture/decisions/) — принятые архитектурные решения.

### Разработка

- [docs/development/backend-guidelines.md](docs/development/backend-guidelines.md) — соглашения разработки backend (`race-core`).
- [docs/development/frontend-guidelines.md](docs/development/frontend-guidelines.md) — соглашения разработки frontend (`race-web`).
- [docs/development/git-workflow.md](docs/development/git-workflow.md) — ветки, коммиты, Pull Request и версионирование.
- [docs/development/ai-assisted-development.md](docs/development/ai-assisted-development.md) — распределение ответственности и правила работы агентов.

### Требования

- [docs/requirements/vision.md](docs/requirements/vision.md) — концепция, цели и границы продукта.
- [docs/requirements/mvp.md](docs/requirements/mvp.md) — состав MVP и критерий готовности.
- [docs/requirements/backlog.md](docs/requirements/backlog.md) — дорожная карта и бэклог.

## Областные AGENTS.md

- [race-core/AGENTS.md](race-core/AGENTS.md) — создан при инициализации backend-приложения; уточняет правила работы с `race-core`.
- `race-web/AGENTS.md` будет создан при инициализации frontend-приложения и уточнит правила работы с `race-web`.
