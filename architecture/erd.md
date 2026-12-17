# JobMatch — принципиальная ERD

**Версия:** 0.2 от 18 декабря 2026 года.

**Основание:** [MVP](../requirements/mvp.md).

**Основание схемы БД:** миграция `20260921115804_InitialCreate` и конфигурации EF Core в backend `fbfe480`. Служебные таблицы ASP.NET Core Identity описаны в [словаре данных](data-dictionary.md#user).

## Диаграмма

```mermaid
erDiagram
    USERS ||--o| CANDIDATE_PROFILE : "имеет"
    USERS ||--o| COMPANY_MEMBER : "состоит как работодатель"
    CANDIDATE_PROFILE ||--o| RESUME : "ведёт"
    RESUME ||--o{ WORK_EXPERIENCE : "содержит"
    RESUME ||--o{ EDUCATION : "содержит"
    RESUME ||--o{ RESUME_SKILL : "включает"
    SKILL ||--o{ RESUME_SKILL : "указан в"
    COMPANY ||--o| COMPANY_MEMBER : "имеет владельца"
    COMPANY ||--o{ VACANCY : "публикует"
    VACANCY ||--o{ VACANCY_SKILL : "требует"
    SKILL ||--o{ VACANCY_SKILL : "указан в"
    CANDIDATE_PROFILE ||--o{ APPLICATION : "отправляет"
    RESUME ||--o{ APPLICATION : "снимок при отправке"
    VACANCY ||--o{ APPLICATION : "получает"
    CANDIDATE_PROFILE ||--o| CREDIT_ACCOUNT : "имеет"
    CREDIT_ACCOUNT ||--o{ CREDIT_TRANSACTION : "учитывает"
    APPLICATION o|--o| CREDIT_TRANSACTION : "порождает списание"

    USERS {
        uuid id PK
        citext email UK
        varchar password_hash
        varchar role
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    CANDIDATE_PROFILE {
        uuid id PK
        uuid user_id FK,UK
        varchar full_name
        varchar phone
        varchar city
        timestamptz created_at
        timestamptz updated_at
    }

    RESUME {
        uuid id PK
        uuid candidate_profile_id FK,UK
        varchar desired_position
        text summary
        varchar contact_email
        varchar contact_phone
        timestamptz created_at
        timestamptz updated_at
    }

    WORK_EXPERIENCE {
        uuid id PK
        uuid resume_id FK
        varchar company_name
        varchar position
        date started_on
        date ended_on
        text description
    }

    EDUCATION {
        uuid id PK
        uuid resume_id FK
        varchar institution
        varchar specialty
        varchar degree
        smallint graduation_year
    }

    SKILL {
        uuid id PK
        citext name UK
    }

    RESUME_SKILL {
        uuid resume_id PK,FK
        uuid skill_id PK,FK
    }

    COMPANY {
        uuid id PK
        varchar name
        text description
        varchar city
        timestamptz created_at
        timestamptz updated_at
    }

    COMPANY_MEMBER {
        uuid id PK
        uuid company_id FK,UK
        uuid user_id FK,UK
        varchar member_role
        timestamptz created_at
    }

    VACANCY {
        uuid id PK
        uuid company_id FK
        varchar title
        text description
        text requirements
        varchar city
        varchar work_format
        integer salary_from
        integer salary_to
        varchar status
        timestamptz published_at
        timestamptz closed_at
        timestamptz created_at
        timestamptz updated_at
    }

    VACANCY_SKILL {
        uuid vacancy_id PK,FK
        uuid skill_id PK,FK
    }

    APPLICATION {
        uuid id PK
        uuid candidate_profile_id FK
        uuid resume_id FK
        uuid vacancy_id FK
        varchar idempotency_key
        varchar status
        text cover_letter
        jsonb resume_snapshot
        integer snapshot_version
        timestamptz submitted_at
        timestamptz updated_at
    }

    CREDIT_ACCOUNT {
        uuid id PK
        uuid candidate_profile_id FK,UK
        date period_date
        integer balance
        integer daily_limit
        integer version
        timestamptz updated_at
    }

    CREDIT_TRANSACTION {
        uuid id PK
        uuid credit_account_id FK
        uuid application_id FK
        varchar type
        integer amount
        varchar reason
        timestamptz created_at
    }
```

## Кардинальности и назначение

- `User` имеет ровно одну пользовательскую роль. Роль `Candidate` допускает один `CandidateProfile`, роль `Employer` — одно членство `CompanyMember`.
- У соискателя не более одного актуального `Resume`. До заполнения его нет. Опыт, образование и навыки — дочерние записи.
- `ResumeSkill` и `VacancySkill` разрешают связь многие-ко-многим со справочником `Skill`.
- В MVP у компании ровно один работодатель-владелец. Таблица `CompanyMember` оставлена явно, чтобы права проверялись через принадлежность, а расширение до команды рекрутеров не меняло связи вакансий.
- Компания имеет много вакансий. Закрытие вакансии меняет статус, а не удаляет запись.
- Соискатель может иметь много откликов, но не больше одного на конкретную вакансию. Отклик ссылается на исходное резюме и хранит неизменяемый снимок данных в `resume_snapshot`.
- Регистрация соискателя создаёт один `CreditAccount`. БД гарантирует максимум один счёт на профиль. Журнал `CreditTransaction` хранит обновления дневного лимита и списания.
- Успешный отклик связан максимум с одной транзакцией списания. Создание отклика, уменьшение баланса и запись транзакции выполняются атомарно.

## Ограничения уровня БД

Ограничения действующей миграции:

| Правило | Ограничение |
|---|---|
| Уникальный email без учёта регистра | `UNIQUE(users.email)`, столбец типа `citext` |
| Одна профильная сущность на аккаунт | `UNIQUE(candidate_profile.user_id)` и `UNIQUE(company_member.user_id)` |
| Одно резюме | `UNIQUE(resume.candidate_profile_id)` |
| Одна компания на работодателя в MVP | `UNIQUE(company_member.company_id)` и `UNIQUE(company_member.user_id)` |
| Один отклик на вакансию | `UNIQUE(application.candidate_profile_id, application.vacancy_id)` |
| Защита повторного запроса | `UNIQUE(application.candidate_profile_id, application.idempotency_key)` |
| Неотрицательный остаток | `CHECK(credit_account.balance >= 0)` |
| Корректный лимит | `CHECK(credit_account.daily_limit > 0 AND balance <= daily_limit)` |
| Положительная сумма операции | `CHECK(credit_transaction.amount > 0)` |
| Корректная зарплата | значения неотрицательны; `salary_from <= salary_to`, если заданы оба |
| Корректные даты опыта | `ended_on IS NULL OR ended_on >= started_on` |
| Допустимые состояния | `CHECK` для ролей, статусов вакансий и откликов, формата работы и видов операций |

Для конкурентного списания EF Core использует `credit_account.version` как токен оптимистической конкуренции. Частичный уникальный индекс по `credit_transaction.application_id` ограничивает списание одним на отклик. Для обновления дневного лимита `application_id` равен `NULL`.

## Удаление и история

- Пользователи, компании, вакансии и отклики не удаляются каскадно в обычных сценариях MVP. Деактивация пользователя и закрытие вакансии выполняются сменой признака или статуса.
- Внешние ключи от `Application` к `Vacancy`, `CandidateProfile` и `Resume` используют `RESTRICT`. При закрытии вакансии заявки остаются доступны, потому что операция меняет её статус.
- `resume_snapshot` содержит только данные, необходимые работодателю: ФИО, контакты, желаемую должность, описание, навыки, опыт и образование. Пароль, служебные роли и баланс в снимок не входят.
- Формат снимка имеет `snapshot_version`, чтобы старые заявки оставались читаемыми после изменения структуры резюме.

## Каталог и дневной лимит

Для каталога миграция создаёт индексы по городу, формату работы и паре «статус, дата публикации». Поиск по части названия выполняет запрос к опубликованным вакансиям.

На новом московском дне чтение остатка показывает дневной лимит. При первом успешном отклике в этот день backend сохраняет обновление счёта и списание в одной транзакции.
