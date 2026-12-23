# Безопасность: аутентификация и авторизация

Документ фиксирует принятую архитектуру аутентификации и авторизации. Решение о собственном механизме аутентификации без Keycloak зафиксировано в [ADR-005](decisions/ADR-005-authentication.md).

Смежные документы:

- [technology-stack.md](technology-stack.md) — стек безопасности (`Spring Security`).
- [components.md](components.md) — ответственность компонентов.
- [overview.md](overview.md) — общая картина системы.

## 1. Принятая архитектура

Статус: **принято**.

### 1.1. Access Token

- Формат — JWT.
- Хранение — только в оперативной памяти SPA; Local Storage и Session Storage не используются.
- Передача — заголовок `Authorization: Bearer`.
- Проверка — стандартные механизмы Spring Security OAuth2 Resource Server.

### 1.2. Refresh Token

- Формат — криптографически случайный opaque token (не JWT).
- Хранение на клиенте — HttpOnly Secure Cookie; JavaScript не имеет доступа к токену.
- Cookie ограничивается необходимым путём и использует подходящий SameSite (конкретная политика — открытый вопрос, см. раздел 4).
- На сервере хранится хеш Refresh Token в PostgreSQL; backend управляет refresh-сессиями.
- Используется Refresh Token Rotation: при каждом обновлении выпускается новый токен, старый отзывается.
- После перезагрузки страницы SPA восстанавливает аутентификацию через refresh-запрос.

### 1.3. Сессии и состояние

- Обычные API-запросы не требуют серверной HTTP-сессии.
- Spring HTTP Session не используется для аутентификации.
- Stateless-проверка Access JWT сочетается со stateful-управлением refresh-сессиями (гибридная модель).

### 1.4. Авторизация

- RBAC (роли) + проверка принадлежности ресурсов пользователю.
- Вся проверка прав выполняется в `race-core`; на frontend проверка прав возможна только как UX-улучшение.
- Ошибки аутентификации и авторизации (401, 403) возвращаются в согласованном формате RFC 9457: предусмотрены `AuthenticationEntryPoint` и `AccessDeniedHandler` (см. [ADR-004](decisions/ADR-004-code-first-api.md)).

### 1.5. Защита

- CSRF-защита для endpoints, использующих cookie, включая соответствующие операции аутентификации (детальные механизмы — открытый вопрос).
- Защита от XSS (в том числе HttpOnly для Refresh Cookie; полная защита от XSS при этом не обеспечивается — см. раздел 3).
- Production использует HTTPS.
- Пароли хешируются с помощью BCrypt или Argon2id (конкретный алгоритм — открытый вопрос).

## 2. Диаграммы потоков

### 2.1. Вход (login)

```mermaid
sequenceDiagram
    autonumber
    participant SPA as race-web (SPA)
    participant Nginx as Nginx
    participant Core as race-core
    participant DB as PostgreSQL

    SPA->>Nginx: POST /api/v1/auth/login (учётные данные)
    Nginx->>Core: proxy_pass /api/*
    Core->>Core: валидация учётных данных (Bean Validation)
    Core->>DB: поиск пользователя (хеш пароля BCrypt/Argon2id)
    DB-->>Core: данные пользователя
    Core->>Core: проверка пароля
    Core->>Core: выпуск Access JWT + Refresh Token
    Core->>DB: сохранение хеша Refresh Token (refresh-сессия)
    Core-->>Nginx: 200 OK: Access JWT (тело) + Refresh Token (HttpOnly Secure Cookie)
    Nginx-->>SPA: 200 OK: проксирование ответа
    SPA->>SPA: Access Token — только в оперативной памяти
```

### 2.2. Обычный API-запрос

```mermaid
sequenceDiagram
    autonumber
    participant SPA as race-web (SPA)
    participant Nginx as Nginx
    participant Core as race-core
    participant DB as PostgreSQL

    SPA->>Nginx: GET /api/v1/... (Authorization: Bearer <JWT>)
    Nginx->>Core: proxy_pass /api/*
    Core->>Core: проверка подписи и срока жизни Access JWT
    Core->>Core: проверка прав (RBAC, принадлежность ресурса)
    Core->>DB: чтение/запись данных
    DB-->>Core: результат
    Core-->>Nginx: 200 OK (JSON)
    Nginx-->>SPA: 200 OK (JSON)
    Note over SPA,Core: серверная HTTP-сессия не используется
```

### 2.3. Обновление токенов (Refresh Token Rotation)

```mermaid
sequenceDiagram
    autonumber
    participant SPA as race-web (SPA)
    participant Nginx as Nginx
    participant Core as race-core
    participant DB as PostgreSQL

    SPA->>Nginx: POST /api/v1/auth/refresh (Refresh Token в HttpOnly Cookie)
    Nginx->>Core: proxy_pass /api/*
    Core->>DB: поиск refresh-сессии по хешу токена
    DB-->>Core: данные refresh-сессии
    Core->>Core: проверка срока жизни и состояния токена
    Core->>DB: отзыв старого токена, сохранение хеша нового (rotation)
    Core-->>Nginx: 200 OK: новый Access JWT + новый Refresh Token (Cookie)
    Nginx-->>SPA: 200 OK: проксирование ответа
    SPA->>SPA: обновление Access Token в памяти
```

### 2.4. Восстановление аутентификации после перезагрузки страницы

```mermaid
sequenceDiagram
    autonumber
    participant SPA as race-web (SPA)
    participant Nginx as Nginx
    participant Core as race-core
    participant DB as PostgreSQL

    Note over SPA: страница перезагружена,<br/>оперативная память пуста
    SPA->>Nginx: POST /api/v1/auth/refresh (Refresh Token в HttpOnly Cookie)
    Nginx->>Core: proxy_pass /api/*
    Core->>DB: поиск refresh-сессии по хешу токена
    DB-->>Core: данные refresh-сессии
    Core->>Core: проверка токена (rotation)
    Core-->>Nginx: 200 OK: Access JWT + новый Refresh Token (Cookie)
    Nginx-->>SPA: 200 OK: проксирование ответа
    SPA->>SPA: Access Token в оперативной памяти, аутентификация восстановлена
```

Примечание: конкретные пути endpoints (`/api/v1/auth/...`) приведены как иллюстрация потока; детальный дизайн endpoints на данном этапе не проектируется (см. [ADR-004](decisions/ADR-004-code-first-api.md)).

## 3. Ограничения принятого подхода

Статус: **принято к сведению** (осознанные ограничения, не дефекты):

- Logout отзывает refresh-сессию, но уже выпущенный Access JWT может оставаться действительным до истечения срока жизни. Немедленный отзыв Access JWT — открытый вопрос (раздел 4).
- HttpOnly Cookie не обеспечивает полной защиты от XSS: токен недоступен JavaScript, но сам SPA-код, выполняющийся в браузере, при XSS может быть скомпрометирован.
- Stateless-проверка Access JWT сочетается со stateful-управлением refresh-сессиями: отзыв refresh-сессии не отзывает ранее выпущенные Access JWT.

## 4. Открытые вопросы

Статус: **открытые вопросы** — детализация откладывается до детального проектирования модуля аутентификации:

1. Сроки жизни токенов (Access и Refresh).
2. Алгоритм подписи JWT.
3. Управление ключами подписи и их ротация.
4. Выбор алгоритма хеширования паролей (BCrypt или Argon2id).
5. Конкретная политика SameSite и параметры Refresh Cookie (путь, домен, Secure, Expires).
6. Обработка конкурентных refresh-запросов.
7. Обнаружение повторного использования ротированных токенов.
8. Модель хранения refresh-сессий.
9. Немедленный отзыв Access JWT, если потребуется.
10. Детальные механизмы CSRF-защиты.
11. Восстановление пароля и подтверждение email.
12. Атомарность ротации Refresh Token (обработка конкурентных запросов в пределах одной транзакции).
13. Проверка claims Access JWT (обязательный набор проверяемых claims).
14. Ограничение попыток входа (защита от подбора, политика блокировки).
15. Запрет логирования токенов и паролей (маскирование в логах и фильтрах).
16. Запрет кеширования ответов с токенами (заголовки Cache-Control для endpoints аутентификации).
17. Ограничение доступа к чувствительным Actuator endpoints (открытость, отделение от публичного API).
